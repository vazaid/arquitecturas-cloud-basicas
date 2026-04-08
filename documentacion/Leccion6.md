# Lección 6 – Disponibilidad de Contenidos en Cloud (Amazon CloudFront)

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. ¿Por qué una CDN?

Sin CDN, un usuario en Santiago de Chile que visita TechStore recibe las imágenes de productos desde el servidor en Virginia, USA (us-east-1). La latencia de esa petición puede ser de 150-200 ms solo por distancia física.

Con **Amazon CloudFront** (CDN de AWS), la imagen se sirve desde el **edge location** más cercano al usuario (São Paulo o Miami para Chile), reduciendo la latencia a 20-40 ms. Para una tienda online donde la velocidad de carga impacta directamente en la tasa de conversión, esto es crítico.

**Beneficios adicionales de CloudFront:**
- Reduce la carga sobre las instancias EC2 y el bucket S3 (el contenido cacheado no llega al origen).
- Primera línea de defensa contra ataques DDoS (AWS Shield Standard incluido).
- HTTPS gratuito con AWS Certificate Manager.
- Acceso al bucket S3 restringido solo a través de CloudFront (Origin Access Control).

---

## 2. Definición de Contenido a Distribuir

| Tipo de contenido | ¿Va por CloudFront? | Justificación |
|---|---|---|
| Imágenes de productos (S3) | ✅ Sí, con caché larga | Contenido estático, cambia raramente. Ideal para CDN. |
| Archivos CSS y JS (S3) | ✅ Sí, con caché larga | Estáticos, versioned por nombre de archivo. |
| Catálogos PDF (S3) | ✅ Sí, con caché media | Cambian mensualmente. |
| Respuestas de API REST (EC2) | ⚠️ Sin caché | Datos dinámicos por usuario. No deben cachearse. |
| Carrito de compras, sesión | ❌ No | Datos de usuario en tiempo real. |

---

## 3. Configuración de la Distribución CloudFront

| Parámetro | Valor | Justificación |
|---|---|---|
| Nombre | `dist-techstore` | Identificación |
| Origin | `techstore-produccion.s3.amazonaws.com` | Bucket S3 de contenido estático (Lección 1) |
| Origin Access | **OAC (Origin Access Control)** | El bucket S3 no es accesible públicamente. Solo CloudFront puede leerlo. |
| Viewer Protocol Policy | **Redirect HTTP to HTTPS** | Fuerza conexiones seguras. HTTP → redirige a HTTPS automáticamente. |
| Price Class | **Use only North America and Europe** | Incluye edge locations en São Paulo (Brasil), relevantes para Latinoamérica. Más económico que "All Locations". |
| Default Root Object | `index.html` | |
| WAF | Habilitado (si disponible en Academy) | Protección contra OWASP Top 10. |

---

## 4. Políticas de Caché por Tipo de Contenido (Cache Behaviors)

| Path Pattern | TTL | Justificación |
|---|---|---|
| `/images/*` | 86.400 s (24 h) | Las imágenes de productos raramente cambian. 24 h de caché reduce dramáticamente el tráfico a S3. |
| `/static/*` (CSS, JS) | 604.800 s (7 días) | Archivos con hash en el nombre (`app.abc123.js`). Se puede cachear por tiempo largo; el hash garantiza que un nuevo deploy use una URL diferente. |
| `/catalogos/*` (PDFs) | 3.600 s (1 h) | Se actualizan ocasionalmente. 1 hora es un balance razonable. |
| `/api/*` | 0 s (sin caché) | Respuestas dinámicas. CloudFront las reenvía directamente al ALB sin almacenar. |
| `*` (default) | 3.600 s (1 h) | Para el resto del contenido no especificado. |

---

## 5. Medidas de Seguridad

| Medida | Implementación | Beneficio |
|---|---|---|
| **HTTPS obligatorio** | Redirect HTTP → HTTPS en CloudFront | Todo el tráfico usuario-CDN va cifrado |
| **Origin Access Control (OAC)** | Bucket S3 solo acepta requests firmadas de CloudFront | El bucket S3 no puede accederse directamente por URL. Evita bypass de seguridad. |
| **AWS Shield Standard** | Incluido automáticamente en CloudFront | Protección contra ataques DDoS volumétricos básicos sin costo adicional |
| **WAF (Web Application Firewall)** | Reglas administradas OWASP | Bloquea SQL injection, XSS, LFI, y otros ataques del OWASP Top 10 |
| **Geo-restriction** | No configurado (TechStore opera en toda Latinoamérica) | Disponible si se necesita en el futuro |

---

## 6. Diagrama Técnico

```mermaid
flowchart LR
    U(["👤 Usuario\nChile/Latam"])
    EDGE["🌐 CloudFront\nEdge Location\nSão Paulo / Miami\n─────────────\nTTL Caché activo"]

    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        direction TB
        WAF["🛡️ AWS WAF\nOWASP Rules"]
        CF["📡 Distribución CloudFront\ndist-techstore\n─────────────\nHTTPS Only\nOAC habilitado\nShield Standard ✅"]

        subgraph VPC ["🔒 VPC-TechStore"]
            ALB["⚖️ ALB-TechStore"]
            EC["🖥️ EC2 (ASG)"]
            RDS[("🗄️ RDS MySQL")]
        end

        S3["🪣 techstore-produccion\n(solo acepta de CloudFront\nvía OAC)"]
    end

    U -->|"HTTPS :443"| EDGE
    EDGE -->|"caché HIT\n(imagen/CSS/JS)"| U
    EDGE -->|"caché MISS\n→ origen"| CF
    WAF --> CF
    CF -->|"contenido estático\nGET objeto"| S3
    CF -->|"/api/* sin caché\nreenvío dinámico"| ALB
    ALB --> EC
    EC --> RDS

    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style VPC fill:#E8F8F5,stroke:#1E6E3A,stroke-width:1.5px
    style EDGE fill:#F9E79F,stroke:#B8860B,stroke-width:2px
    style CF fill:#1A3C6E,color:#fff
    style WAF fill:#C0392B,color:#fff
    style S3 fill:#27ae60,color:#fff
    style ALB fill:#2E75B6,color:#fff
    style EC fill:#2E75B6,color:#fff
    style RDS fill:#C0392B,color:#fff
```


---

## 8. Integración con Lecciones Anteriores y Siguientes

- **Lección 1:** `techstore-produccion` es ahora el Origin de CloudFront. El OAC garantiza que nadie acceda al bucket directamente.
- **Lección 5:** Las peticiones dinámicas (`/api/*`) pasan por CloudFront sin caché y llegan al ALB, que las distribuye entre las EC2 del ASG.
- **Lección 7:** Las acciones del usuario que disparan eventos (ej: agregar al carrito, confirmar compra) pasan por la capa EC2 → SNS, no por CloudFront.

---

## 9. Registro de Costos – Lección 6 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1→5 | Acumulado anterior | | $255.73 |
| **6** | **CloudFront** | **1 TB transferido/mes desde edge NA+EU** | **$85.00** |
| **6** | **WAF** | **1 Web ACL + 2 reglas + 1M solicitudes** | **$6.00** |
| **6** | **AWS Certificate Manager (ACM)** | **Certificado SSL para HTTPS** | **$0.00 (gratuito)** |
| | **SUBTOTAL ACUMULADO L1→L6** | | **$346.73 USD/mes** |

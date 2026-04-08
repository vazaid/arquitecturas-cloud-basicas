# 🏗️ Proyecto ABP – Módulo 5: Arquitecturas Cloud Básicas

**Empresa ficticia:** TechStore Chile · E-commerce de electrónica  
**Plataforma:** AWS Academy Learner Lab  
**Región principal:** `us-east-1` (N. Virginia) · **Región de respaldo:** `us-west-2` (Oregon)  
**Proveedor:** Amazon Web Services (AWS) · **Modelo:** Nube Pública

---

## 📋 Índice

- [Contexto del Proyecto](#contexto-del-proyecto)
- [Arquitectura Completa](#arquitectura-completa)
- [Componentes por Lección](#componentes-por-lección)
- [Diagrama Integrador](#diagrama-integrador)
- [Esquema de Comunicación entre Servicios](#esquema-de-comunicación-entre-servicios)
- [Justificación de Decisiones Arquitectónicas](#justificación-de-decisiones-arquitectónicas)
- [Estimación Total de Costos](#estimación-total-de-costos)
- [Estructura del Repositorio](#estructura-del-repositorio)

---

## Contexto del Proyecto

**TechStore Chile** es una plataforma de e-commerce que comercializa productos de electrónica en Chile y Latinoamérica. La empresa está en proceso de modernizar su infraestructura y migrar todos sus servicios a la nube pública.

**Requerimientos clave identificados:**

| Requerimiento | Solución propuesta |
|---|---|
| Almacenamiento de imágenes y archivos del catálogo | Amazon S3 con múltiples clases de almacenamiento |
| Respaldo y recuperación de datos | AWS Backup + S3 Cross-Region Replication |
| Modelo de nube con escalabilidad inmediata | Nube Pública AWS, región us-east-1 |
| Escalado automático ante picos de demanda | EC2 Auto Scaling Group (2–10 instancias) |
| Alta disponibilidad sin punto único de fallo | ALB multi-AZ + RDS Multi-AZ |
| Distribución eficiente de contenido en Latinoamérica | Amazon CloudFront CDN |
| Integración asíncrona entre microservicios | Amazon SNS + Amazon SQS (patrón fan-out) |
| Control y optimización de costos | AWS Budgets + Reserved Instances + Lifecycle Policies |

---

## Arquitectura Completa

La arquitectura de TechStore se organiza en **7 capas funcionales**, cada una construida progresivamente sobre la anterior:

```
Capa 1 – Almacenamiento     → Amazon S3 (4 buckets, Lifecycle Policies)
Capa 2 – Respaldo           → AWS Backup + S3 Cross-Region Replication
Capa 3 – Red y Seguridad    → VPC, Subredes públicas/privadas, Security Groups
Capa 4 – Cómputo Escalable  → EC2 Auto Scaling Group (Launch Template + Target Tracking)
Capa 5 – Alta Disponibilidad→ Application Load Balancer + RDS MySQL Multi-AZ
Capa 6 – Distribución CDN   → Amazon CloudFront + WAF + Origin Access Control
Capa 7 – Mensajería         → Amazon SNS (fan-out) + Amazon SQS
```

---

## Componentes por Lección

| Lección | Tema | Componentes AWS | Entregable |
|---|---|---|---|
| [L1](./documentacion/leccion1.md) | Almacenamiento de Objetos | S3, Lifecycle Policies, Versionado | Buckets creados + Lifecycle configurada |
| [L2](./docuemntacion/leccion2.md) | Respaldo y Recuperación | AWS Backup, S3 CRR, Versioning | Plan de backup + bucket réplica us-west-2 |
| [L3](./documentacion/leccion3.md) | Modelo de Nube y Red | VPC, Subredes, IGW, NAT GW, SGs | VPC con 4 subredes en 2 AZs |
| [L4](./documentacion/leccion4.md) | Escalabilidad de Cómputo | EC2, Launch Template, ASG | 2 instancias EC2 con escalado automático |
| [L5](./documentacion/leccion5.md) | Alta Disponibilidad | ALB, Target Group, RDS Multi-AZ | ALB activo + RDS con failover automático |
| [L6](./documentacion/leccion6.md) | CDN y Distribución | CloudFront, WAF, ACM, OAC | Distribución CloudFront |
| [L7](./documentacion/leccion7.md) | Mensajería Asíncrona | SNS, SQS, DLQs | Tópico SNS con suscripciones SQS |
| [L8](./documentacion/leccion8.md) | Administración de Costos | Cost Explorer, Budgets, Tags | Tabla de costos + estrategias de optimización |

---

## Diagrama Integrador

> El siguiente diagrama muestra **toda la arquitectura en un único esquema**, integrando los componentes de las 8 lecciones.

```mermaid
flowchart TB
    USERS(["👥 Usuarios\nChile / Latinoamérica"])

    subgraph SHIELD ["🛡️ Capa de Protección y Distribución"]
        WAF["🛡️ AWS WAF\nOWASP Top 10"]
        CF["📡 Amazon CloudFront\ndist-techstore\n─────────────────\nHTTPS · OAC · Shield Standard\nEdge: São Paulo / Miami\nTTL: images=24h · static=7d"]
    end

    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        direction TB

        subgraph VPC ["🔒 VPC-TechStore · 10.0.0.0/16"]
            direction TB

            subgraph PUBSUB ["Subredes Públicas"]
                direction LR
                ALB["⚖️ Application Load Balancer\nALB-TechStore\n────────────────────\nInternet-facing · HTTP→HTTPS\nHealth check /index.html\nAZ: 1a + 1b"]
            end

            subgraph PRIVSUB ["Subredes Privadas"]
                direction LR
                subgraph ASG ["📦 Auto Scaling Group · ASG-TechStore\n────────────────────────────\nMin: 2 · Desired: 2 · Max: 10\nTarget Tracking: CPU 70%"]
                    EC1["🖥️ EC2 #1\nt3.medium\nus-east-1a"]
                    EC2_["🖥️ EC2 #2\nt3.medium\nus-east-1b"]
                    ECN["🖥️ EC2 #3...#10\n(pico de demanda)"]
                end

                subgraph RDS_GROUP ["🗄️ Amazon RDS · MySQL 8.0 · Multi-AZ"]
                    RDS_P[("PRIMARY\ndb.t3.medium\nus-east-1a")]
                    RDS_S[("STANDBY\nrepl. sincrónica\nus-east-1b")]
                end
            end

            NAT["🔁 NAT Gateway"]
        end

        subgraph S3_ESTE ["🪣 Amazon S3 — us-east-1 (fuera de VPC)"]
            direction LR
            SP[("🟢 techstore-\nproduccion\nStandard")]
            SF[("🟠 techstore-\nfacturas\nStandard-IA")]
            SB[("🔵 techstore-\nbackups\nStandard-IA\n→ Glacier")]
            SL[("🟣 techstore-\nlogs\nStandard-IA\n→ Deep Archive")]
        end

        subgraph MENSAJERIA ["📨 Mensajería Asíncrona"]
            direction TB
            SNS_N["📢 SNS\ntopic-nueva-orden"]
            subgraph SQS_COLAS ["Amazon SQS"]
                direction LR
                QP["📬 cola-pagos\n+ DLQ"]
                QN["📬 cola-notif\n+ DLQ"]
                QI["📬 cola-inv\n+ DLQ"]
            end
            subgraph WORKERS ["Microservicios"]
                direction LR
                WP["💳 Pagos"]
                WN["📧 Email/Push"]
                WI["📦 Inventario"]
            end
        end

        BACKUP["⚙️ AWS Backup\nDiario 02:00 AM\nSemanal Domingo"]
        GLACIER["🧊 S3 Glacier\nIR + Deep Archive"]
    end

    subgraph OESTE ["☁️ AWS — us-west-2 (Respaldo)"]
        SBR[("🔵 techstore-\nbackup-replica\nCross-Region")]
    end

    USERS -->|"HTTPS"| WAF
    WAF --> CF
    CF -->|"estático\n(caché)"| SP
    CF -->|"dinámico\n/api/*"| ALB
    ALB --> EC1 & EC2_
    EC1 & EC2_ -->|"MySQL :3306"| RDS_P
    RDS_P -->|"sync repl."| RDS_S
    RDS_S -.->|"failover\n1-2 min"| RDS_P
    EC1 & EC2_ -->|"PUT/GET"| SP
    EC1 & EC2_ -->|"PUT"| SF & SL
    EC1 & EC2_ -->|"publica\nevento"| SNS_N
    SNS_N -->|"fan-out"| QP & QN & QI
    QP --> WP
    QN --> WN
    QI --> WI
    WP & WI -->|"actualiza"| RDS_P
    NAT -->|"salida\nInternet"| EC1 & EC2_
    BACKUP -->|"orquesta"| SB & RDS_P
    SB -->|"Lifecycle\n90 días"| GLACIER
    SB -->|"CRR\nauto"| SBR

    style SHIELD fill:#FDEDEC,stroke:#C0392B,stroke-width:2px
    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style VPC fill:#E8F8F5,stroke:#1E6E3A,stroke-width:2px
    style PUBSUB fill:#D5F5E3,stroke:#27ae60,stroke-width:1.5px
    style PRIVSUB fill:#D6EAF8,stroke:#2E75B6,stroke-width:1.5px
    style ASG fill:#AED6F1,stroke:#2E75B6,stroke-width:2px,stroke-dasharray:8,4
    style RDS_GROUP fill:#FADBD8,stroke:#C0392B,stroke-width:1.5px
    style S3_ESTE fill:#D5F5E3,stroke:#27ae60,stroke-width:1.5px
    style MENSAJERIA fill:#FDEBD0,stroke:#e67e22,stroke-width:1.5px
    style SQS_COLAS fill:#FAD7A0,stroke:#e67e22,stroke-width:1px
    style WORKERS fill:#E8DAEF,stroke:#8E44AD,stroke-width:1px
    style OESTE fill:#FEF9E7,stroke:#e67e22,stroke-width:2px,stroke-dasharray:8,4
    style WAF fill:#C0392B,color:#fff
    style CF fill:#1A3C6E,color:#fff
    style ALB fill:#2E75B6,color:#fff
    style EC1 fill:#2E75B6,color:#fff
    style EC2_ fill:#2E75B6,color:#fff
    style ECN fill:#AED6F1,color:#1A3C6E
    style RDS_P fill:#C0392B,color:#fff
    style RDS_S fill:#E8DAEF,color:#4A235A
    style SNS_N fill:#e67e22,color:#fff
    style BACKUP fill:#F9E79F,stroke:#B8860B
    style GLACIER fill:#AED6F1,color:#1A3C6E
    style SBR fill:#FAD7A0,color:#333
```

---

## Esquema de Comunicación entre Servicios

```mermaid
sequenceDiagram
    actor Usuario
    participant CF as CloudFront
    participant ALB as Load Balancer
    participant EC2 as EC2 (App)
    participant RDS as RDS MySQL
    participant SNS as SNS Topic
    participant SQS_P as SQS Pagos
    participant SQS_N as SQS Notif.
    participant SQS_I as SQS Inventario

    Usuario->>CF: GET /products (HTTPS)
    CF-->>Usuario: Imagen cacheada desde Edge Location (< 40ms)

    Usuario->>CF: POST /orders (confirmar compra)
    CF->>ALB: Reenvía sin caché (/api/*)
    ALB->>EC2: Round-robin a instancia disponible
    EC2->>RDS: INSERT orden (estado: pendiente)
    EC2->>SNS: Publish evento nueva-orden JSON
    EC2-->>Usuario: 200 OK "Orden recibida ✅" (< 200ms)

    par Procesamiento asíncrono
        SNS->>SQS_P: Mensaje fan-out
        SNS->>SQS_N: Mensaje fan-out
        SNS->>SQS_I: Mensaje fan-out
    end

    SQS_P->>EC2: Worker procesa pago
    EC2->>RDS: UPDATE orden (estado: pagado)

    SQS_N->>EC2: Worker envía email
    Note over EC2: Amazon SES → email confirmación

    SQS_I->>EC2: Worker actualiza stock
    EC2->>RDS: UPDATE inventario (-1 unidad)
```

---

## Justificación de Decisiones Arquitectónicas

### ¿Por qué Nube Pública y no Híbrida o Privada?
TechStore no maneja datos regulados (salud, finanzas), no tiene infraestructura legacy y necesita escalar rápidamente en temporadas de alta demanda. La nube pública elimina el CAPEX inicial de infraestructura propia y permite escalar en minutos. Una nube privada costaría 10-20x más en infraestructura y personal de operaciones.

### ¿Por qué AWS y no GCP o Azure?
AWS tiene la mayor cobertura de servicios en AWS Academy Learner Lab, la documentación más extensa en español y la edge location más cercana a Chile (São Paulo) para CloudFront. La decisión también está alineada con el entorno del laboratorio del curso.

### ¿Por qué S3 con múltiples clases y no un único bucket?
Tener datos de acceso frecuente (imágenes de productos) junto con backups anuales en la misma clase sería costoso e ineficiente. Las Lifecycle Policies reducen los costos de almacenamiento en ~40% sin ningún cambio en el código de la aplicación.

### ¿Por qué RDS Multi-AZ y no RDS en una sola AZ?
La base de datos es el componente más crítico del e-commerce: sin ella no hay órdenes, ni inventario, ni usuarios. El costo adicional de Multi-AZ (~$55/mes) se justifica por reducir el RTO de base de datos de 4 horas (restaurar backup) a 1-2 minutos (failover automático). Una hora de downtime en CyberDay puede costar más que un año de Multi-AZ.

### ¿Por qué ALB y no NLB (Network Load Balancer)?
El ALB opera en capa 7 (HTTP/S) y permite enrutamiento basado en rutas (`/api/*` vs `/static/*`), integración nativa con WAF e inspección de headers. El NLB opera en capa 4 (TCP) y es más rápido, pero no tiene esas capacidades. Para una aplicación web, el ALB es la elección correcta.

### ¿Por qué CloudFront con Price Class NA+EU y no All Locations?
Las edge locations de "All Locations" incluyen Asia y Oceanía, que no son mercados de TechStore. La Price Class "North America and Europe" incluye São Paulo (Brasil), la edge location más cercana a Chile. Usar All Locations costaría ~30% más sin beneficio real para los usuarios de la empresa.

### ¿Por qué SNS + SQS (fan-out) y no llamadas directas entre servicios?
Las llamadas directas (sincrónicas) crean dependencias: si el servicio de emails cae, la orden completa falla. Con SNS + SQS, cada servicio es independiente. Los mensajes en cola sobreviven fallos temporales del consumidor (hasta 4 días de retención). Las DLQs garantizan que ningún mensaje se pierda silenciosamente.

---

## Estimación Total de Costos

### Resumen por Lección

| Lección | Componentes | Costo mensual (USD) |
|---|---|---|
| L1 | S3 (Standard + IA + Glacier) | $15.62 |
| L2 | AWS Backup + S3 CRR | $6.81 |
| L3 | VPC | $0.00 |
| L4 | EC2 Auto Scaling (t3.medium × 2) | $60.74 |
| L5 | ALB + RDS MySQL Multi-AZ | $131.35 |
| L6 | CloudFront + WAF | $91.00 |
| L7 | SNS + SQS | $2.50 |
| L8 | Cost Explorer, Budgets (monitoreo) | $0.00 |
| **TOTAL ON-DEMAND** | | **$308.02** |

### Proyección con Optimizaciones (Año 1)

```mermaid
xychart-beta
    title "Costos Mensuales: On-Demand vs Optimizado (USD)"
    x-axis ["Ene","Feb","Mar","Abr","May","Jun","Jul","Ago","Sep","Oct","Nov","Dic"]
    y-axis "USD/mes" 0 --> 450
    line [379, 379, 379, 379, 379, 379, 379, 379, 379, 379, 410, 410]
    line [302, 302, 302, 302, 302, 302, 302, 302, 302, 302, 332, 332]
```


---

## Estructura del Repositorio

```
modulo5/
├── README.md                    
├── documentacion/
│   └── leccion1.md               ← Almacenamiento S3
│   └── leccion2.md               ← Respaldo y Recuperación
│   └── leccion3.md               ← Modelo de Nube + VPC
│   └── leccion4.md               ← Auto Scaling EC2
│   └── leccion5.md               ← Alta Disponibilidad ALB + RDS
│   └── leccion6.md               ← CloudFront CDN
│   └── leccion7.md               ← Mensajería SNS + SQS
│   └── leccion8.md               ← Administración de Costos
└── capturas/
    └── captura1.md               
```

---

## Referencias

- [AWS Architecture Center](https://aws.amazon.com/architecture/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Pricing Calculator](https://calculator.aws)
- [Amazon S3 Storage Classes](https://aws.amazon.com/s3/storage-classes/)
- [Amazon CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
- [Amazon RDS Multi-AZ](https://aws.amazon.com/rds/features/multi-az/)
- [Amazon SQS Dead-Letter Queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)

---

*Proyecto desarrollado en el contexto del Módulo 5 – Arquitecturas Cloud Básicas · AWS Academy Learner Lab*

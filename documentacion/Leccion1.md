# Lección 1 – Arquitecturas de Almacenamiento de Objetos

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile – e-commerce de electrónica  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. Contexto de la Empresa

TechStore Chile es una plataforma de e-commerce que comercializa productos de electrónica en Chile y Latinoamérica. Cuenta con aproximadamente 10.000 usuarios activos mensuales, con picos de hasta 50.000 en temporadas de oferta (CyberDay, Black Friday).

**Necesidades de almacenamiento identificadas:**

| Tipo de dato | Volumen estimado | Frecuencia de acceso |
|---|---|---|
| Imágenes de productos | 500 GB | Alta (varias veces por hora) |
| Archivos estáticos del sitio (CSS, JS) | 20 GB | Alta |
| PDFs de facturas y boletas | 50 GB | Baja (una vez al mes aprox.) |
| Backups de base de datos | 200 GB | Muy baja (solo ante fallos) |
| Logs del sistema y auditoría | 100 GB | Muy baja (solo revisión puntual) |

---

## 2. Servicio Elegido: Amazon S3

**Justificación:** Se selecciona Amazon S3 (Simple Storage Service) como servicio de almacenamiento de objetos por las siguientes razones:

- **Disponibilidad nativa en AWS Academy:** S3 está completamente habilitado en el Learner Lab sin restricciones relevantes para este proyecto.
- **Durabilidad de 99,999999999%:** AWS replica cada objeto en múltiples dispositivos físicos dentro de la misma región, eliminando prácticamente el riesgo de pérdida de datos.
- **Integración nativa:** Se integra directamente con CloudFront (Lección 6), AWS Backup (Lección 2) y puede ser accedido desde EC2 sin salir de la red de AWS.
- **Clases de almacenamiento flexibles:** Permite optimizar costos moviendo datos automáticamente entre clases según el patrón de acceso, sin cambiar el código de la aplicación.
- **Escalabilidad automática:** No requiere aprovisionamiento de capacidad. Crece automáticamente con la demanda.

---

## 3. Estrategia de Clases de Almacenamiento

Se asigna una clase de S3 a cada tipo de dato según su frecuencia de acceso esperada:

| Bucket | Clase S3 | Justificación |
|---|---|---|
| `techstore-produccion-vd` | **S3 Standard** | Imágenes y archivos del sitio se acceden constantemente por usuarios y el CDN. Requiere máxima disponibilidad y baja latencia. |
| `techstore-facturas-vd` | **S3 Standard-IA** | Las facturas se emiten una vez y se consultan raramente (reclamos, auditorías). El costo por GB es ~45% menor que Standard. |
| `techstore-backups-vd` | **S3 Standard-IA → Glacier** | Los backups se necesitan solo ante fallos. Se inicia en Standard-IA y pasa a Glacier mediante Lifecycle Policy para máximo ahorro. |
| `techstore-logs-vd` | **S3 Standard-IA → Glacier Deep Archive** | Los logs históricos casi nunca se acceden. Glacier Deep Archive cuesta solo $0.00099/GB/mes, ideal para retención de largo plazo. |

---

## 4. Estructura de Buckets

```
techstore-produccion/
├── images/
│   ├── productos/
│   └── banners/
├── static/
│   ├── css/
│   └── js/
└── media/

techstore-facturas/
├── 2024/
│   ├── enero/
│   └── ...
└── 2025/

techstore-backups/
├── diarios/
├── semanales/
└── mensuales/

techstore-logs/
├── aplicacion/
├── acceso/
└── auditoria/
```

---

## 5. Configuraciones Implementadas

### 5.1 Versionado (Bucket Versioning)
Habilitado en `techstore-produccion-vd` y `techstore-backups-vd`.  
**Justificación:** Permite recuperar versiones anteriores de cualquier objeto ante modificaciones accidentales o corrupción de datos, sin necesidad de restaurar desde un backup completo.

### 5.2 Lifecycle Policy en `techstore-backups`

| Regla | Días desde creación | Acción |
|---|---|---|
| `BackupsAGlacierIR` | 90 días | Transición a S3 Glacier Instant Retrieval |
| `BackupsAGlacierDeep` | 365 días | Transición a S3 Glacier Deep Archive |
| `ExpiracionBackups` | 2555 días (7 años) | Eliminación permanente |

### 5.3 Lifecycle Policy en `techstore-logs`

| Regla | Días desde creación | Acción |
|---|---|---|
| `LogsAIA` | 30 días | Transición a S3 Standard-IA |
| `LogsAGlacier` | 365 días | Transición a S3 Glacier Deep Archive |

---

## 6. Diagrama Técnico

```mermaid
flowchart LR
    U(["👤 Usuario\nTechStore"])
    APP["🖥️ Aplicación Web\n(EC2 - us-east-1)"]

    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        direction TB

        subgraph S3_STD ["S3 Standard"]
            B1[("🟢 techstore-\nproduccion-vd\n─────────────\nimages/ · static/\nCSS · JS · media")]
        end

        subgraph S3_IA ["S3 Standard-IA"]
            B2[("🟠 techstore-\nfacturas-vd\n─────────────\nPDFs · Reportes\nFacturas electrónicas")]
            B3[("🔵 techstore-\nbackups-vd\n─────────────\nBackup DB diario\nArchivos del sistema")]
            B4[("🟣 techstore-\nlogs-vd\n─────────────\nLogs de app\nAuditoría")]
        end

        subgraph GLACIER ["S3 Glacier (Lifecycle automático)"]
            G1["🧊 Glacier Instant Retrieval\nBackups > 90 días"]
            G2["🧊 Glacier Deep Archive\nBackups > 365 días\nLogs > 365 días"]
        end

        B3 -->|"⚙️ Lifecycle Policy\n90 días"| G1
        G1 -->|"⚙️ Lifecycle Policy\n365 días"| G2
        B4 -->|"⚙️ Lifecycle Policy\n365 días"| G2
    end

    U -->|"HTTP/S"| APP
    APP -->|"PUT/GET\nimágenes"| B1
    APP -->|"PUT\nfacturas"| B2
    APP -->|"PUT\nbackups"| B3
    APP -.->|"logs de acceso"| B4

    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style S3_STD fill:#E8F8F5,stroke:#27ae60,stroke-width:1.5px
    style S3_IA fill:#FEF9E7,stroke:#e67e22,stroke-width:1.5px
    style GLACIER fill:#EBF5FB,stroke:#1A3C6E,stroke-width:1.5px
    style B1 fill:#27ae60,color:#fff
    style B2 fill:#e67e22,color:#fff
    style B3 fill:#2E75B6,color:#fff
    style B4 fill:#9b59b6,color:#fff
    style G1 fill:#AED6F1,color:#1A3C6E
    style G2 fill:#85C1E9,color:#1A3C6E
```

---

## 7. Pasos Realizados en AWS Academy

1. Se ingresó a **S3** → **Create bucket** × 4 (uno por cada bucket definido).
2. Se activó **Bucket Versioning** en `techstore-produccion-vd` y `techstore-backups-vd`.
3. Se crearon **Lifecycle Rules** en `techstore-backups-vd` y `techstore-logs-vd`.

![Creación de buckets en S3](../capturas/buckets-s3-creados.png)

---

## 9. Registro de Costos – Lección 1

> Estimación generada con [AWS Pricing Calculator](https://calculator.aws) para la región `us-east-1`.

| Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|
| S3 Standard | 500 GB almacenados + 100k GET + 10k PUT | $11.59 |
| S3 Standard-IA | 250 GB almacenados (facturas + backups activos) | $3.13 |
| S3 Glacier Instant Retrieval | 200 GB (backups > 90 días) | $0.80 |
| S3 Glacier Deep Archive | 100 GB (logs históricos) | $0.10 |
| **SUBTOTAL LECCIÓN 1** | | **$15.62 USD/mes** |



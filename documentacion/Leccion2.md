# Lección 2 – Estrategias de Almacenamiento y Respaldo en la Nube

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región principal: `us-east-1` · Región de respaldo: `us-west-2`

---

## 1. Objetivo de esta Lección

Incorporar políticas de respaldo (backup) y recuperación de datos a la arquitectura definida en la Lección 1, aplicando la regla 3-2-1 como estándar de la industria y definiendo procesos de recuperación ante fallos.

---

## 2. Regla 3-2-1 Aplicada a TechStore

La regla 3-2-1 establece que todo dato crítico debe existir en:

| Número | Significado | Implementación en TechStore |
|---|---|---|
| **3** | 3 copias del dato | Original en RDS + snapshot en S3 + réplica en us-west-2 |
| **2** | 2 tipos de almacenamiento distintos | RDS (base de datos) + S3 (objeto/archivo) |
| **1** | 1 copia en ubicación físicamente diferente | Bucket réplica en región `us-west-2` (Oregon) |

**Nota:** En AWS Academy Learner Lab solo está disponible la región `us-east-1`. La réplica mencionada a la región `us-west-2` es de forma supuesta para efectos de este proyecto.

---

## 3. Mecanismos de Respaldo Implementados

### 3.1 S3 Versioning (Lección 1 – ya habilitado)
Cada vez que se sobreescribe o elimina un objeto en `techstore-produccion-vd` o `techstore-backups-vd`, S3 conserva la versión anterior. Permite restaurar cualquier versión sin intervención de AWS Support.  
**Cuándo es útil:** Un desarrollador elimina accidentalmente las imágenes de 200 productos → se restaura la versión anterior en segundos desde la consola.

### 3.2 S3 Cross-Region Replication (CRR)
Replica automáticamente cada objeto nuevo o modificado en `techstore-backups-vd` (us-east-1) hacia `techstore-backup-replica` (us-west-2).

**Requisitos en AWS Academy:**
- Versionado habilitado en **ambos** buckets (origen y destino).
- Usar **LabRole** como IAM Role en la regla de replicación.

**Cuándo es útil:** Un evento catastrófico afecta toda la región us-east-1 → los datos de respaldo siguen disponibles en us-west-2.

### 3.3 AWS Backup
Servicio centralizado que automatiza y audita los respaldos de múltiples servicios AWS desde un único panel. Configurado con dos planes:

| Plan | Frecuencia | Hora | Retención | Recursos cubiertos |
|---|---|---|---|---|
| `PlanDiario` | Diaria | 02:00 AM UTC | 30 días | S3 `techstore-backups-vd`|
| `PlanSemanal` | Semanal (domingo) | 03:00 AM UTC | 90 días | Todos los recursos del proyecto |


![Creación del Plan de Respaldo en AWS Backup](../capturas/plan-backup.png)


### 3.4 Lifecycle Policies (Lección 1 – ya configuradas)
Mueven los backups a clases más económicas con el tiempo, complementando el respaldo sin costo adicional de gestión.

---

## 4. Plan de Recuperación ante Fallos

```
NIVEL 1 – Fallo de instancia EC2
  → Auto Scaling Group reemplaza la instancia automáticamente (Lección 4)
  → Tiempo de recuperación: 3-5 minutos | Sin intervención manual

NIVEL 2 – Pérdida de datos en S3 (eliminación accidental)
  → Restaurar versión anterior desde S3 Versioning
  → Tiempo de recuperación: < 5 minutos | Intervención: 1 operador

NIVEL 3 – Fallo de base de datos RDS (Lección 5)
  → Multi-AZ hace failover automático a la réplica standby
  → Tiempo de recuperación: 1-2 minutos | Sin intervención manual

NIVEL 4 – Fallo de región completa (us-east-1)
  → Activar bucket réplica en us-west-2 como fuente de datos
  → Restaurar infraestructura desde AWS Backup en us-west-2
  → Actualizar DNS para apuntar a la nueva región
  → Tiempo de recuperación: ~4 horas (RTO definido)
```

---

## 5. Diagrama Técnico

```mermaid
flowchart TB
    subgraph ESTE ["☁️ AWS — us-east-1 (Principal)"]
        direction TB
        APP["🖥️ Aplicación Web\n(EC2)"]
        RDS[("🗄️ RDS MySQL\n(Lección 5)")]

        subgraph S3_ESTE ["Amazon S3 — us-east-1"]
            BP[("🔵 techstore-backups-vd\nVersionado ✅")]
            BProd[("🟢 techstore-produccion-vd\nVersionado ✅")]
        end

        BACKUP["⚙️ AWS Backup\nPlan Diario 02:00 AM\nPlan Semanal domingo"]
    end

    subgraph OESTE ["☁️ AWS — us-west-2 (Respaldo)"]
        subgraph S3_OESTE ["Amazon S3 — us-west-2"]
            BR[("🔵 techstore-backup-\nreplica\nVersionado ✅")]
        end
        RDS_R[("🗄️ RDS Snapshot\n(restauración)")]
    end

    subgraph GLACIER ["🧊 Amazon S3 Glacier"]
        G["Glacier IR → Deep Archive\n(Lifecycle Policy)"]
    end

    APP -->|"PUT objetos\n& datos"| BProd
    APP -->|"PUT backups\ndiarios"| BP
    RDS -.->|"Snapshot\nautomático"| BP
    BACKUP -->|"Orquesta\nrespaldos"| BP
    BACKUP -->|"Orquesta\nrespaldos"| RDS

    BP -->|"🔄 Cross-Region\nReplication\n(automático)"| BR
    BR -.->|"Restauración\nante fallo regional"| RDS_R
    BP -->|"⚙️ Lifecycle Policy\n90 días → Glacier"| G

    style ESTE fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style OESTE fill:#FEF9E7,stroke:#e67e22,stroke-width:2px,stroke-dasharray:6,3
    style GLACIER fill:#EBF5FB,stroke:#1A3C6E,stroke-width:1.5px
    style S3_ESTE fill:#E8F8F5,stroke:#27ae60,stroke-width:1px
    style S3_OESTE fill:#FDEBD0,stroke:#e67e22,stroke-width:1px
    style BP fill:#2E75B6,color:#fff
    style BProd fill:#27ae60,color:#fff
    style BR fill:#e67e22,color:#fff
    style BACKUP fill:#F9E79F,stroke:#B8860B,stroke-width:1.5px
```

---

## 6. Pasos Realizados en AWS Academy

1. Creación de bucket destino `techstore-backup-replica` en **us-west-2** desde la consola S3. (En realidad, se creó en la región us-east-1)
2. Habilitar **Versioning** en el bucket destino (Properties → Bucket Versioning → Enable).
3. En `techstore-backups-vd` → Management → Replication rules → **Create replication rule**:
   - Source: Apply to all objects.
   - Destination: bucket `techstore-backup-replica` en us-west-2.
   - IAM Role: **LabRole**.
4. Navegar a **AWS Backup** → Create backup plan → Build a new plan.
5. Configurar regla `PlanDiario`: frecuencia Daily, hora 02:00, retención 30 días.
6. Asignar recursos al plan: bucket `techstore-backups-vd`.
7. Captura de pantalla: regla de replicación activa + plan de backup creado.

---

## 7. Registro de Costos – Lección 2 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1 | S3 Standard | 520 GB + solicitudes | $11.59 |
| 1 | S3 Standard-IA | 250 GB | $3.13 |
| 1 | S3 Glacier IR | 200 GB | $0.80 |
| 1 | S3 Glacier Deep Archive | 100 GB | $0.10 |
| **2** | **AWS Backup** | **200 GB respaldados/mes** | **$5.00** |
| **2** | **S3 Cross-Region Replication** | **50 GB transferidos/mes a us-west-2** | **$1.13** |
| **2** | **Bucket réplica us-west-2** | **50 GB S3 Standard-IA** | **$0.68** |
| | **SUBTOTAL ACUMULADO L1+L2** | | **$22.43 USD/mes** |

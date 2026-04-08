# Lección 5 – Disponibilidad de Aplicaciones en la Red

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. Concepto: Alta Disponibilidad

La Alta Disponibilidad garantiza que el sistema continúe operando aunque fallen componentes individuales. Se logra **eliminando puntos únicos de fallo (SPOF)**: si un servidor falla, otro toma su lugar de forma transparente para el usuario.

**Puntos únicos de fallo que esta lección resuelve:**

| SPOF anterior | Solución implementada |
|---|---|
| Una sola instancia EC2 | ASG con mínimo 2 instancias (Lección 4) |
| Una sola AZ para EC2 | ASG distribuido en 2 AZs |
| Sin balanceo de tráfico | Application Load Balancer (esta lección) |
| Base de datos en una sola AZ | RDS Multi-AZ (esta lección) |

---

## 2. Application Load Balancer (ALB)

### 2.1 Justificación del ALB

Se elige el **Application Load Balancer** (capa 7 del modelo OSI) sobre el Network Load Balancer (capa 4) porque:
- Entiende el protocolo HTTP/S y puede enrutar por ruta (ej: `/api/*` a un grupo, `/static/*` a otro).
- Soporta redirección automática de HTTP a HTTPS.
- Se integra nativamente con WAF de AWS (Lección 6).
- Tiene health checks a nivel de aplicación (no solo TCP).

---

## 3. Base de Datos: Amazon RDS Multi-AZ

### 3.1 Justificación de RDS y Multi-AZ

Se usa **Amazon RDS (Relational Database Service)** porque:
- Es un servicio de base de datos administrado: AWS gestiona parches, backups automáticos y failover.
- No se necesita instalar ni mantener el motor de base de datos manualmente.
- Disponible en AWS Academy Learner Lab.

**Motor elegido:** MySQL 8.0  
**Justificación:** MySQL es el motor relacional más usado en aplicaciones de e-commerce. Compatible con la mayoría de frameworks web (Laravel, Django, Express). Licencia open source, sin costo adicional.

**Multi-AZ:**  
AWS mantiene una instancia **primaria** (us-east-1a) y una **réplica standby sincrónica** (us-east-1b). Si la primaria falla:
1. AWS detecta el fallo automáticamente.
2. Promueve la réplica standby a primaria.
3. Actualiza el DNS endpoint de la base de datos.
4. La aplicación reconecta automáticamente al nuevo primario.
**Tiempo de failover:** 1-2 minutos. Sin pérdida de datos (replicación sincrónica).

### 3.2 Configuración de RDS

| Parámetro | Valor Lab | Valor Producción |
|---|---|---|
| Identificador | `db-techstore` | `db-techstore` |
| Motor | MySQL 8.0 | MySQL 8.0 |
| Clase de instancia | `db.t3.micro` | `db.t3.medium` |
| Multi-AZ | ✅ Sí | ✅ Sí |
| Almacenamiento | 20 GB gp2 | 100 GB gp3 |
| VPC | `VPC-TechStore` | `VPC-TechStore` |
| Subredes | Privadas (DB Subnet Group) | Privadas |
| Security Group | `SG-RDS` (:3306 desde SG-EC2) | `SG-RDS` |
| Backups automáticos | 7 días de retención | 30 días de retención |
| Maintenance window | Domingo 04:00 AM UTC | Domingo 04:00 AM UTC |


---

## 5. Diagrama Técnico

```mermaid
flowchart TB
    INET(["🌐 Internet\nUsuarios TechStore"])

    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        subgraph VPC ["🔒 VPC-TechStore · 10.0.0.0/16"]
            direction TB

            subgraph SUBPUB ["Subredes Públicas — ALB"]
                direction LR
                ALB1["⚖️ ALB-TechStore\nnodo us-east-1a\nsubnet-publica-1a"]
                ALB2["⚖️ ALB-TechStore\nnodo us-east-1b\nsubnet-publica-1b"]
            end

            TG["🎯 Target Group\nTG-TechStore\nHealth check: /index.html\nInterval: 30s · Threshold: 2/3"]

            subgraph ASG ["📦 Auto Scaling Group · ASG-TechStore"]
                direction LR
                subgraph AZ1P ["us-east-1a · subnet-privada-1a"]
                    EC1["🖥️ EC2 #1\nt3.micro · Apache\nState: HEALTHY ✅"]
                end
                subgraph AZ2P ["us-east-1b · subnet-privada-1b"]
                    EC2_["🖥️ EC2 #2\nt3.micro · Apache\nState: HEALTHY ✅"]
                end
            end

            subgraph RDS_GROUP ["Amazon RDS · MySQL 8.0 · Multi-AZ"]
                direction LR
                RDS_P[("🗄️ RDS Primary\ndb.t3.micro\nus-east-1a\nsubnet-privada-1a")]
                RDS_S[("🗄️ RDS Standby\nSíncronico\nus-east-1b\nsubnet-privada-1b")]
            end
        end
    end

    INET -->|"HTTP/S :443"| ALB1
    INET -->|"HTTP/S :443"| ALB2
    ALB1 & ALB2 --> TG
    TG -->|"HTTP :80"| EC1
    TG -->|"HTTP :80"| EC2_
    EC1 & EC2_ -->|"MySQL :3306"| RDS_P
    RDS_P -->|"replicación\nsincrónica"| RDS_S
    RDS_S -.->|"failover\nautomático\n1-2 min"| RDS_P

    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style VPC fill:#E8F8F5,stroke:#1E6E3A,stroke-width:2px
    style SUBPUB fill:#D5F5E3,stroke:#27ae60,stroke-width:1.5px
    style ASG fill:#D6EAF8,stroke:#2E75B6,stroke-width:2px,stroke-dasharray:8,4
    style AZ1P fill:#EBF5FB,stroke:#85C1E9,stroke-width:1.5px
    style AZ2P fill:#EBF5FB,stroke:#85C1E9,stroke-width:1.5px
    style RDS_GROUP fill:#FDEDEC,stroke:#C0392B,stroke-width:1.5px
    style TG fill:#FEF9E7,stroke:#B8860B
    style EC1 fill:#2E75B6,color:#fff
    style EC2_ fill:#2E75B6,color:#fff
    style RDS_P fill:#C0392B,color:#fff
    style RDS_S fill:#E8DAEF,color:#4A235A
```

---

## 7. Registro de Costos – Lección 5 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1→4 | Acumulado anterior | | $113.54 |
| **5** | **ALB** | **730 horas + 1 LCU promedio** | **$22.27** |
| **5** | **RDS MySQL db.t3.medium Multi-AZ** | **730 horas + 100 GB storage** | **$109.08** |
| | **SUBTOTAL ACUMULADO L1→L5** | | **$244.89 USD/mes** |

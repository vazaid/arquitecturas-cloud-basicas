# Lección 4 – Escalabilidad de Servicios de Cómputo

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. Tipos de Escalado y Decisión

| Tipo | Descripción | Ventaja | Limitación |
|---|---|---|---|
| **Vertical (scale up)** | Aumentar CPU/RAM del servidor existente | Simple de implementar | Tiene límite físico; requiere downtime para cambiar |
| **Horizontal (scale out)** | Agregar más servidores iguales | Sin límite práctico; sin downtime | Requiere que la aplicación sea stateless |

**Decisión:** Escalado **horizontal** con **Auto Scaling Groups (ASG)**.

**Justificación:** TechStore experimenta picos de demanda estacionales predecibles (CyberDay, Black Friday) pero también picos imprevistos por campañas de marketing. El escalado horizontal permite agregar instancias en minutos sin interrumpir el servicio. 

---

## 2. Servicio de Cómputo: Amazon EC2

**Tipo de instancia seleccionado:**

| Entorno | Tipo | vCPU | RAM | Justificación |
|---|---|---|---|---|
| **Lab (AWS Academy)** | `t3.micro` | 2 | 1 GB | Minimiza consumo de créditos. Suficiente para pruebas. |
| **Producción real** | `t3.medium` | 2 | 4 GB | Soporta una aplicación web Node.js/Python con tráfico moderado. |

**AMI:** Amazon Linux 2023 (gratuita, mantenida por AWS, incluye parches de seguridad automáticos).

---

## 3. Auto Scaling Group (ASG)

### 3.1 Política de Escalado: Target Tracking

| Métrica | Umbral | Comportamiento |
|---|---|---|
| CPU promedio del grupo | **70%** | Si el CPU supera 70% por 5 minutos → agrega instancias |
| CPU promedio del grupo | **< 30%** | Si el CPU baja del 30% por 10 minutos → elimina instancias |

**Justificación del 70%:** Dejar un margen del 30% de CPU libre garantiza que las instancias existentes puedan absorber el tráfico nuevo mientras las instancias adicionales se están iniciando (proceso que toma ~3 minutos).

### 3.2 Cooldown Period
**300 segundos (5 minutos):** Tiempo que el ASG espera después de una acción de escalado antes de evaluar si escalar nuevamente. Evita que el sistema agregue y elimine instancias en ciclos rápidos (thrashing).

---

## 4. Diagrama Técnico

```mermaid
flowchart TB
    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        direction TB

        subgraph VPC ["🔒 VPC-TechStore · 10.0.0.0/16"]
            ALB["⚖️ Application Load Balancer\n(Lección 5 — referencia)"]

            subgraph ASG ["📦 Auto Scaling Group · ASG-TechStore"]
                direction LR
                subgraph AZ1 ["us-east-1a · subnet-privada-1a"]
                    EC1["🖥️ EC2 #1\nt3.micro\nUser Data ✅"]
                end
                subgraph AZ2 ["us-east-1b · subnet-privada-1b"]
                    EC2_["🖥️ EC2 #2\nt3.micro\nUser Data ✅"]
                end
                EC3["🖥️ EC2 #3...#4\n(instancias adicionales\nal escalar)"]
            end

            LT["📋 AMI: Amazon Linux 2023\nType: t3.micro\nSG: SG-EC2\n"]

            CW["📊 CloudWatch\nMétricas de CPU"]
        end

        S3["🪣 Amazon S3\ntechstore-produccion-vd"]
    end

    ALB -->|"distribuye\ntráfico"| EC1
    ALB -->|"distribuye\ntráfico"| EC2_
    LT -.->|"define\nconfigu-\nración"| ASG
    CW -->|"CPU > 70%\n→ scale out"| ASG
    CW -->|"CPU < 30%\n→ scale in"| ASG
    EC1 & EC2_ -->|"GET/PUT\nobjetos"| S3
    ASG -.->|"agrega instancias\nhasta máx. 4 (lab)\n/ 10 (prod)"| EC3

    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style VPC fill:#E8F8F5,stroke:#1E6E3A,stroke-width:2px
    style ASG fill:#D6EAF8,stroke:#2E75B6,stroke-width:2px,stroke-dasharray:8,4
    style AZ1 fill:#EBF5FB,stroke:#85C1E9,stroke-width:1.5px
    style AZ2 fill:#EBF5FB,stroke:#85C1E9,stroke-width:1.5px
    style LT fill:#FEF9E7,stroke:#B8860B,stroke-width:1.5px
    style CW fill:#FDEBD0,stroke:#e67e22,stroke-width:1.5px
    style EC1 fill:#2E75B6,color:#fff
    style EC2_ fill:#2E75B6,color:#fff
    style EC3 fill:#AED6F1,color:#1A3C6E
    style S3 fill:#27ae60,color:#fff
```

---

## 5. Integración con Lecciones Siguientes

- **Lección 5:** El ALB se conectará a este ASG a través de un **Target Group**. El ASG registrará automáticamente cada instancia nueva en el Target Group y la eliminará cuando escale hacia abajo.
- La combinación ASG (Lección 4) + ALB (Lección 5) es el núcleo de la disponibilidad de la capa de aplicación.

---

## 6. Registro de Costos – Lección 4 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1+2+3 | S3, Backup, VPC | (ver lecciones anteriores) | $22.43 |
| **4** | **EC2 t3.medium × 2 (mínimo)** | **2 instancias 24/7** | **$60.74** |
| **4** | **EC2 t3.medium adicionales (pico)** | **2 instancias extra estimadas** | **$30.37** |
| | **SUBTOTAL ACUMULADO L1→L4** | **Escenario normal** | **$113.54 USD/mes** |

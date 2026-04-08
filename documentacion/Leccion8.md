# Lección 8 – Administración de Costos en la Nube

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. Resumen de la Arquitectura Completa

Esta lección consolida el análisis de costos de todos los componentes definidos en las Lecciones 1 a 7:

| Lección | Componentes incorporados |
|---|---|
| 1 | S3 (4 buckets, múltiples clases, Lifecycle Policies) |
| 2 | AWS Backup, S3 Cross-Region Replication |
| 3 | VPC |
| 4 | EC2 con Auto Scaling Group|
| 5 | Application Load Balancer, RDS MySQL Multi-AZ |
| 6 | CloudFront CDN, WAF, ACM |
| 7 | SQS (8 colas), SNS (2 tópicos) |

---

## 2. Tabla de Costos Consolidada (Producción)

> Estimación basada en [AWS Pricing Calculator](https://calculator.aws) para `us-east-1`. Precios on-demand de abril 2025.

| # | Componente | Servicio AWS | Configuración de producción | Costo mensual (USD) |
|---|---|---|---|---|
| 1 | Almacenamiento estático y media | S3 Standard | 520 GB + 500k GET + 50k PUT | $12.80 |
| 2 | Archivos de acceso infrecuente | S3 Standard-IA | 250 GB | $3.38 |
| 3 | Backups en Glacier | S3 Glacier Instant Retrieval | 200 GB | $4.00 |
| 4 | Logs históricos | S3 Glacier Deep Archive | 100 GB | $0.10 |
| 5 | Respaldo automatizado | AWS Backup | 200 GB/mes respaldados | $5.00 |
| 6 | Réplica entre regiones | S3 CRR + bucket us-west-2 | 50 GB transferidos | $1.81 |
| 7 | Red virtual privada | VPC, subredes, IGW, Route Tables | Incluido en AWS | $0.00 |
| 8 | Acceso a Internet desde privadas | NAT Gateway | 1 NAT GW + 100 GB tráfico | $36.55 |
| 9 | Servidores de aplicación (normal) | EC2 t3.medium × 2 | 730 horas × 2 instancias | $60.74 |
| 10 | Servidores adicionales (pico) | EC2 t3.medium × 2 extra | Estimado 50% del tiempo | $30.37 |
| 11 | Distribución de tráfico | Application Load Balancer | 730 horas + 1 LCU promedio | $22.27 |
| 12 | Base de datos | RDS MySQL db.t3.medium Multi-AZ | 730 horas + 100 GB storage | $109.08 |
| 13 | CDN y distribución de contenidos | Amazon CloudFront | 1 TB/mes transferido NA+EU | $85.00 |
| 14 | Firewall de aplicaciones web | AWS WAF | 1 Web ACL + 2 rules + 1M req | $6.00 |
| 15 | Certificado SSL | AWS Certificate Manager | 1 certificado público | $0.00 |
| 16 | Colas de mensajes | Amazon SQS | 8 colas + 5M solicitudes/mes | $2.00 |
| 17 | Notificaciones pub/sub | Amazon SNS | 2 tópicos + 1M notif/mes | $0.50 |
| | | | **TOTAL MENSUAL (escenario normal)** | **$379.60** |
| | | | **TOTAL MENSUAL (escenario pico)** | **$409.97** |
| | | | **TOTAL ANUAL (escenario normal)** | **$4.555,20** |

---

## 3. Escenarios de Costo

| Escenario | Descripción | Costo mensual |
|---|---|---|
| **Mínimo** | Solo 2 instancias EC2, sin pico de escalado, tráfico bajo | $349.23 |
| **Normal** | 2-3 EC2, tráfico estable, CloudFront activo | $379.60 |
| **Pico (CyberDay)** | 4 EC2, máximo tráfico CloudFront, RDS bajo carga alta | $409.97 |

---

## 4. Monitoreo de Costos en AWS Academy

### 4.1 Verificación de Créditos del Lab
En el panel del Learner Lab → **AWS Details** → verificar "AWS Credits Remaining".

**Captura de pantalla:** incluir al finalizar el módulo como evidencia.

### 4.2 AWS Cost Explorer
- Consola → **Billing and Cost Management** → **Cost Explorer**.
- Permite ver el gasto por servicio, por día y por región.
- Filtrar por tag `Proyecto=M5` para ver solo los costos de este proyecto.

### 4.3 AWS Budgets (configurado en el lab)
- Consola → **Billing** → **Budgets** → **Create budget**.
- Tipo: **Cost budget**.
- Nombre: `Presupuesto-TechStore`.
- Monto: $400 USD/mes.
- Alerta al 80% ($320): notificación por email.
- Alerta al 100% ($400): notificación por email.

### 4.4 Etiquetado (Resource Tagging)
Todos los recursos del proyecto deben tener el tag:

| Key | Value |
|---|---|
| `Proyecto` | `M5-TechStore` |
| `Ambiente` | `Produccion` o `Lab` |
| `Responsable` | `[tu nombre]` |

---

## 5. Estrategias de Optimización de Costos

### 5.1 Reserved Instances – Ahorro en EC2 y RDS

| Recurso | Precio On-Demand | Precio Reserved 1 año | Ahorro mensual |
|---|---|---|---|
| EC2 t3.medium × 2 | $60.74 | $36.80 | **$23.94** |
| RDS db.t3.medium Multi-AZ | $109.08 | $65.58 | **$43.50** |
| **Total ahorro Reserved** | | | **$67.44/mes** |

> Requisito: compromiso de uso por 12 meses. Recomendado para los componentes base que siempre estarán activos (mínimo del ASG y la base de datos).

### 5.2 VPC Endpoint para S3 – Ahorro en NAT Gateway

El tráfico de EC2 hacia S3 pasa por el NAT Gateway, generando costos de transferencia. Un **VPC Endpoint** para S3 enruta ese tráfico dentro de la red de AWS sin pasar por el NAT Gateway.

- Costo VPC Endpoint: $0.01/GB procesado.
- Costo NAT Gateway para tráfico a S3: $0.045/GB.
- **Ahorro estimado:** Si 100 GB/mes van a S3, el ahorro es $3.50/mes. Pequeño en aislamiento, pero relevante si el tráfico S3 es alto.

### 5.3 S3 Intelligent-Tiering para Facturas y Logs

En lugar de asignar manualmente S3 Standard-IA a `techstore-facturas`, activar **S3 Intelligent-Tiering** que mueve automáticamente los objetos entre clases según el acceso real.

- Costo monitoreo: $0.0025 por 1.000 objetos/mes.
- Potencial ahorro: si algunos archivos se acceden más de lo esperado, evita cargos de recuperación de S3-IA.

### 5.4 CloudFront Cache Optimization

Aumentar el TTL de `/images/*` de 24 horas a 72 horas reduciría las solicitudes al origen S3 en ~66%, ahorrando en solicitudes y potencialmente en el costo de CloudFront si se acerca al siguiente tier de precios.

### 5.5 RDS con Instancias Spot para Ambientes de Testing

Para ambientes de desarrollo y QA (no producción), usar instancias RDS en modo **Multi-AZ sin standby** o leer réplicas con instancias Spot puede reducir el costo de testing en ~70%.

---

## 6. Resumen de Optimizaciones y Ahorro Proyectado

| Optimización | Ahorro mensual estimado |
|---|---|
| Reserved Instances EC2 + RDS (1 año) | $67.44 |
| VPC Endpoint para S3 | $3.50 |
| S3 Intelligent-Tiering | $2.00 |
| CloudFront TTL optimizado | $5.00 |
| **Total ahorro con optimizaciones** | **$77.94/mes** |
| **Costo optimizado mensual** | **$301.66 USD/mes** |
| **Costo optimizado anual** | **$3.619,92 USD/año** |
| **Ahorro anual vs. on-demand** | **$935,28 USD/año (20%)** |

---

## 7. Diagrama: Distribución de Costos por Categoría

```mermaid
pie title Distribución de Costos Mensuales TechStore (Escenario Normal $379.60)
    "RDS MySQL Multi-AZ" : 109.08
    "CloudFront CDN" : 85.00
    "EC2 Auto Scaling" : 60.74
    "EC2 Pico Escala" : 30.37
    "ALB" : 22.27
    "S3 + Glacier" : 20.28
    "AWS Backup + CRR" : 6.81
    "WAF" : 6.00
    "SQS + SNS" : 2.50
```

---

## 8. Análisis de Eficiencia Costo-Beneficio

| Aspecto | Análisis |
|---|---|
| **Mayor costo:** RDS Multi-AZ ($109/mes) | Justificado: elimina el punto único de fallo más crítico (la base de datos). Un downtime de 4 horas en un e-commerce puede costar más que un mes de RDS Multi-AZ. |
| **Segundo mayor costo:** CloudFront ($85/mes) | Justificado: mejora la experiencia de usuario en Latinoamérica, reduce carga en EC2 y S3, y protege contra DDoS. |
| **Oportunidad de ahorro inmediata:** Reserved Instances | Implementar Reserved Instances en el primer año pagaría $67/mes → recuperación en 12 meses garantizada. |
| **Relación costo/uptime:** ~$380/mes | Por $380/mes, TechStore tiene una arquitectura con disponibilidad estimada de 99.9% (8.7 horas de downtime/año como máximo). Equivalente a contratar infraestructura propia costaría 10-20x más en CAPEX. |

---

## 10. Registro de Costos Final – Lección 8

| Escenario | Costo mensual | Costo anual |
|---|---|---|
| On-Demand sin optimización | $379.60 | $4.555,20 |
| **Con Reserved Instances + optimizaciones** | **$301.66** | **$3.619,92** |
| Ahorro anual | $77.94/mes | **$935,28** |

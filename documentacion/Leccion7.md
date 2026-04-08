# Lección 7 – Arquitecturas Básicas Orientadas a Mensajes

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. El Problema: Acoplamiento Sincrónico

En una arquitectura sincrónica tradicional, cuando un usuario confirma una compra, la aplicación web debe esperar a que se completen secuencialmente:
1. Procesar el pago → 2 segundos
2. Enviar email de confirmación → 1 segundo
3. Actualizar inventario → 1 segundo
4. Notificar al proveedor → 2 segundos

**Resultado:** El usuario espera 6 segundos. Si el servicio de emails está caído, la compra falla. Si el servicio de inventario es lento, todo el sistema se desacelera.

**Solución:** Mensajería asíncrona. La aplicación registra la orden y responde al usuario en **< 200 ms**. Los demás servicios procesan sus tareas de forma independiente, en segundo plano.

---

## 2. Servicios Elegidos: SQS + SNS (Patrón Fan-out)

| Servicio | Tipo | Cuándo usarlo |
|---|---|---|
| **Amazon SQS** (Simple Queue Service) | Cola punto-a-punto | Un mensaje → un consumidor. Para distribuir trabajo entre workers. |
| **Amazon SNS** (Simple Notification Service) | Publicación/suscripción | Un mensaje → múltiples consumidores simultáneos. Para eventos que disparan varias acciones. |

**Patrón elegido: Fan-out (SNS → múltiples SQS)**

La aplicación publica **un solo evento** en el tópico SNS. SNS lo distribuye automáticamente a **múltiples colas SQS**, cada una procesada por un servicio independiente. Esto garantiza:
- Desacoplamiento total entre servicios.
- Si un servicio falla, los demás siguen funcionando.
- Cada servicio escala de forma independiente.

---

## 3. Casos de Uso Propuestos

| Tópico SNS | Cola SQS suscrita | Microservicio consumidor | Acción |
|---|---|---|---|
| `topic-nueva-orden` | `cola-pagos` | Servicio de Pagos | Procesa el cobro con la pasarela de pago |
| `topic-nueva-orden` | `cola-notificaciones` | Servicio de Email | Envía email de confirmación al usuario |
| `topic-nueva-orden` | `cola-inventario` | Servicio de Inventario | Descuenta unidades del stock en RDS |
| `topic-actualizacion-producto` | `cola-cache` | Servicio de Caché | Invalida la caché de CloudFront para el producto modificado |

---

## 4. Configuración de las Colas SQS

| Parámetro | Valor | Justificación |
|---|---|---|
| Tipo | Standard | Entrega al menos una vez. Suficiente para estos casos de uso. FIFO solo si se necesita orden estricto. |
| Visibility Timeout | 30 segundos | Tiempo que el mensaje queda oculto mientras un consumidor lo procesa. Evita doble procesamiento. |
| Message Retention | 4 días | Tiempo máximo que SQS guarda un mensaje no procesado. 4 días da margen para corregir fallos del consumidor. |
| Receive Message Wait Time | 20 segundos | **Long Polling:** el consumidor espera hasta 20 s por un mensaje en lugar de preguntar continuamente. Reduce costos de solicitudes vacías. |
| **Dead Letter Queue (DLQ)** | Habilitada | Si un mensaje falla **3 veces**, va a la DLQ para análisis posterior. Evita que mensajes corruptos bloqueen la cola. |

**Colas creadas:**

| Cola | DLQ asociada | Propósito |
|---|---|---|
| `cola-pagos` | `cola-pagos-dlq` | Procesamiento de pagos |
| `cola-notificaciones` | `cola-notificaciones-dlq` | Envío de emails y notificaciones push |
| `cola-inventario` | `cola-inventario-dlq` | Actualización de stock |
| `cola-cache` | `cola-cache-dlq` | Invalidación de caché CDN |

---

## 5. Flujo Completo: "Nueva Orden de Compra"

```
1. Usuario hace clic en "Confirmar Compra" en el navegador
   └─> HTTPS → CloudFront → ALB → EC2

2. EC2 (Aplicación):
   ├─> Registra la orden en RDS MySQL (estado: "pendiente")
   ├─> Publica evento en SNS topic-nueva-orden:
   │     {
   │       "orderId": "ORD-2025-001",
   │       "userId": "USR-789",
   │       "productos": [{"id": "PROD-001", "qty": 1, "precio": 1200}],
   │       "total": 1200,
   │       "timestamp": "2025-04-07T14:30:00Z"
   │     }
   └─> Responde al usuario: "Orden recibida ✅" (< 200 ms)

3. SNS distribuye el mensaje a 3 colas SQS simultáneamente:
   ├─> cola-pagos
   ├─> cola-notificaciones
   └─> cola-inventario

4. En paralelo (asíncrono):
   ├─> Servicio de Pagos lee cola-pagos:
   │     → Llama a pasarela de pago (Transbank/MercadoPago)
   │     → Actualiza estado orden en RDS: "pagado"
   │     → Si falla 3 veces → mensaje va a cola-pagos-dlq → alerta al equipo
   │
   ├─> Servicio de Notificaciones lee cola-notificaciones:
   │     → Envía email de confirmación via Amazon SES
   │     → Envía push notification al app móvil
   │
   └─> Servicio de Inventario lee cola-inventario:
         → Descuenta 1 unidad de PROD-001 en RDS
         → Si stock llega a 0, publica alerta a proveedor
```

---

## 6. Diagrama Técnico

```mermaid
flowchart TB
    U(["👤 Usuario"])

    subgraph AWS ["☁️ AWS Cloud — us-east-1"]
        subgraph VPC ["🔒 VPC-TechStore"]
            APP["🖥️ EC2 (ASG)\nAplicación Web"]
            RDS[("🗄️ RDS MySQL\nEstado de órdenes")]
        end

        SNS["📢 SNS Topic\ntopic-nueva-orden"]

        subgraph COLAS ["Amazon SQS — Colas + DLQs"]
            direction TB
            subgraph PAGOS ["Pagos"]
                QP["📬 cola-pagos\nVisibility: 30s\nRetention: 4d\nLong Polling: 20s"]
                DLP["💀 cola-pagos-dlq\nMax receives: 3"]
            end
            subgraph NOTI ["Notificaciones"]
                QN["📬 cola-notificaciones"]
                DLN["💀 cola-notif-dlq"]
            end
            subgraph INV ["Inventario"]
                QI["📬 cola-inventario"]
                DLI["💀 cola-inv-dlq"]
            end
        end

        subgraph WORKERS ["Microservicios Consumidores"]
            direction LR
            WP["💳 Servicio\nPagos\n(Lambda/EC2)"]
            WN["📧 Servicio\nNotificaciones\n(SES)"]
            WI["📦 Servicio\nInventario\n(Lambda/EC2)"]
        end
    end

    U -->|"Confirmar\nCompra"| APP
    APP -->|"1. Registra orden\nen RDS"| RDS
    APP -->|"2. Publica evento\nJSON"| SNS
    APP -->|"3. Responde\n✅ < 200ms"| U

    SNS -->|"fan-out"| QP
    SNS -->|"fan-out"| QN
    SNS -->|"fan-out"| QI

    QP -->|"lee"| WP
    QN -->|"lee"| WN
    QI -->|"lee"| WI

    WP -->|"fallo × 3"| DLP
    WN -->|"fallo × 3"| DLN
    WI -->|"fallo × 3"| DLI

    WP -->|"actualiza\nestado"| RDS
    WI -->|"descuenta\nstock"| RDS

    style AWS fill:#EAF2FB,stroke:#2E75B6,stroke-width:2px
    style VPC fill:#E8F8F5,stroke:#1E6E3A,stroke-width:1.5px
    style COLAS fill:#FDEBD0,stroke:#e67e22,stroke-width:1.5px
    style WORKERS fill:#E8DAEF,stroke:#8E44AD,stroke-width:1.5px
    style SNS fill:#e67e22,color:#fff
    style APP fill:#2E75B6,color:#fff
    style RDS fill:#C0392B,color:#fff
    style QP fill:#F0B27A,color:#333
    style QN fill:#F0B27A,color:#333
    style QI fill:#F0B27A,color:#333
    style DLP fill:#FADBD8,color:#922B21
    style DLN fill:#FADBD8,color:#922B21
    style DLI fill:#FADBD8,color:#922B21
    style WP fill:#8E44AD,color:#fff
    style WN fill:#8E44AD,color:#fff
    style WI fill:#8E44AD,color:#fff
```

---

## 7. Beneficios de la Mensajería Asíncrona para TechStore

| Beneficio | Descripción |
|---|---|
| **Desacoplamiento** | Si el servicio de emails cae por 2 horas, los mensajes se acumulan en `cola-notificaciones`. Cuando el servicio vuelve, los procesa sin pérdida. Los pagos no se vieron afectados. |
| **Resiliencia** | Las DLQs garantizan que ningún mensaje se pierda. Los mensajes fallidos se retienen para análisis y reintento manual. |
| **Escalabilidad independiente** | En Black Friday, el servicio de pagos puede escalar a 20 workers sin afectar al servicio de notificaciones. |
| **Velocidad de respuesta** | El usuario recibe confirmación en < 200 ms. Sin mensajería, esperaría 6+ segundos. |
| **Trazabilidad** | Cada mensaje tiene un Message ID que permite rastrear el ciclo de vida de cada orden. |

---

## 8. Registro de Costos – Lección 7 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1→6 | Acumulado anterior | | $346.73 |
| **7** | **Amazon SQS** | **4 colas + 4 DLQs · ~5M solicitudes/mes** | **$2.00** |
| **7** | **Amazon SNS** | **2 tópicos · ~1M notificaciones/mes** | **$0.50** |
| | **SUBTOTAL ACUMULADO L1→L7** | | **$349.23 USD/mes** |



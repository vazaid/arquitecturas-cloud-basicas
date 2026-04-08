# Lección 3 – Arquitecturas de Nubes Públicas, Privadas e Híbridas

**Proyecto:** Arquitecturas Cloud Básicas · Módulo 5  
**Empresa ficticia:** TechStore Chile  
**Entorno:** AWS Academy Learner Lab · Región: `us-east-1`

---

## 1. Análisis de Modelos de Nube

| Modelo | Descripción | Ventaja principal | Desventaja principal |
|---|---|---|---|
| **Pública** | Infraestructura del proveedor (AWS). Se paga por uso. | Sin inversión inicial, escalabilidad inmediata, sin mantenimiento de hardware. | Menor control directo sobre la infraestructura física. |
| **Privada** | Datacenter propio o exclusivo para la empresa. | Máximo control, cumplimiento regulatorio estricto. | Costo elevado, requiere equipo de operaciones 24/7. |
| **Híbrida** | Combinación de nube pública + infraestructura propia. | Equilibrio control/escalabilidad. Ideal para datos regulados. | Mayor complejidad de gestión y conectividad (VPN/Direct Connect). |

---

## 2. Modelo Elegido: Nube Pública (AWS)

**Decisión:** Nube Pública con Amazon Web Services.

**Justificación según el contexto de TechStore Chile:**

| Criterio de análisis | Respuesta | Implicación |
|---|---|---|
| ¿Datos regulados (salud, finanzas)? | No. E-commerce de electrónica. | No requiere nube privada por regulación. |
| ¿Sistemas legacy que no pueden migrar? | No. Empresa nativa digital. | No necesita nube híbrida. |
| ¿Necesita escalar rápido por demanda? | Sí. Picos en CyberDay y Black Friday. | La nube pública es la opción idónea. |
| ¿Presupuesto limitado para infraestructura? | Sí. Startup mediana. | Nube pública elimina CAPEX inicial. |
| ¿Disponible en AWS Academy? | Sí, totalmente. | Confirma la elección para este proyecto. |

**Proveedor:** Amazon Web Services (AWS)  
**Región principal:** `us-east-1` (N. Virginia) – región más completa de AWS, disponible en Academy.  
**Región de respaldo:** `us-west-2` (Oregon) – ya configurada en Lección 2 para backups.  

> **Justificación de us-east-1:** Es la región con mayor cantidad de servicios disponibles en AWS y la única que garantiza acceso a todos los servicios habilitados en AWS Academy Learner Lab. Para una empresa latinoamericana en producción real, se evaluaría `sa-east-1` (São Paulo) por menor latencia, pero en el contexto del laboratorio, `us-east-1` es la opción correcta.

---

## 5. Registro de Costos – Lección 3 (Acumulado)

| Lección | Componente | Configuración | Costo mensual est. (USD) |
|---|---|---|---|
| 1+2 | S3, Backup, Replicación | (ver L1 y L2) | $22.43 |
| **3** | **VPC (subredes, IGW, route tables)** | **Incluido sin costo adicional** | **$0.00** |
| | **SUBTOTAL ACUMULADO L1+L2+L3** | | **$22.43 USD/mes** |



# 07. Análisis de Proveedores DIAN y Costos Cloud

> Este documento sirve como marco de decisión antes de elegir el proveedor tecnológico de Facturación Electrónica (DIAN) y la infraestructura Cloud para escalar el proyecto.

---

## 1. Estrategia de Despliegue por Etapas

1. **Etapa 1 (Actual — Local / Validación):** `docker-compose.yml` con PostgreSQL 16, pgAdmin, Backend Spring Boot y Frontend React. Costo de infraestructura: **\$0**.
2. **Etapa 2 (Escalamiento Cloud):** Gracias a la Arquitectura Hexagonal, el paso a la nube no requiere cambios en `domain` ni `application`; solo configuración de entorno y adaptadores si cambia algún servicio gestionado.

---

## 2. Comparativa Preliminar de Infraestructura Cloud (A Evaluar)

| Opción | Servicios Equivalentes | Ventajas | Puntos a Revisar en Costos |
| :--- | :--- | :--- | :--- |
| **AWS (Propuesta de Referencia)** | ECS Fargate + RDS PostgreSQL + S3/CloudFront + ALB | Estándar empresarial, alta escalabilidad, integración con Secrets Manager. | RDS PostgreSQL y ALB tienen costo fijo mensual aunque no haya tráfico (24/7). |
| **GCP** | Cloud Run + Cloud SQL (PostgreSQL) + Cloud Storage | Cloud Run escala a cero cuando no hay peticiones. | Cloud SQL tiene costo base por instancia activa. |
| **VPS + Docker (Etapa intermedia)** | DigitalOcean / Hetzner / Lightsail con Docker Compose | Costo fijo mensual predecible y muy bajo para primeros clientes. | Requiere gestión manual de backups, TLS y alta disponibilidad. |

---

## 3. Criterios para Elegir Proveedor DIAN (`ElectronicInvoicingPort`)

Opciones candidatas en Colombia: **MATIAS API**, **Factus**, **Alegra**. Antes de implementar el adaptador productivo en la Fase 7, debemos validar:

1. **Soporte nativo del Sector Salud (Resolución 2275 / CUV):** ¿Permite enviar los nodos XML del sector salud vinculando el `CUV` obtenido de MinSalud?
2. **Modelo de precios:** Costo por documento emitido vs. suscripción mensual fija (clave para márgenes en consultorios pequeños).
3. **Ambiente Sandbox / Pruebas DIAN:** Disponibilidad de entorno de habilitación gratuito para pruebas automatizadas.
4. **Multi-Tenancy / Emisión por terceros:** Cómo gestiona múltiples NITs/resoluciones (una por cada `tenant` de la plataforma) desde una misma integración API.

# 06. Roadmap de Implementación por Fases

El desarrollo se ejecuta de forma **estrictamente incremental**. Al finalizar cada fase, se detiene la ejecución para revisión, pruebas locales y aprobación explícita.

| Fase | Nombre | Entregables Clave |
| :--- | :--- | :--- |
| **Fase 1** | Infraestructura Local, Hexagonal y BD | `docker-compose.yml` (PostgreSQL 16 + pgAdmin), estructura de paquetes hexagonal (`domain`, `application`, `infrastructure`), `pom.xml` (Maven), migración Flyway `V1__init_schema.sql`, modelos de dominio puros, entidades JPA y mappers. |
| **Fase 2** | Seguridad JWT, Multi-Tenancy y Pacientes | `TenantContextPort` + `ThreadLocalTenantContextAdapter`, Spring Security + JWT (registro tenant/admin, login, refresh), `PatientRepositoryPort` + `PostgresPatientAdapter` + `PatientController`. |
| **Fase 3** | Motor de Agenda Mensual e Intensidad Semanal | Servicios de dominio puro (`WeeklyIntensityCalculator`, `ScheduleDomainService`) con pruebas JUnit 5 sin Spring, `ScheduleRepositoryPort`, matriz 1-31 (proyección vs. asistencia real, sesiones `1x`/`2x`, cancelaciones) y endpoints comparativos. |
| **Fase 4** | Liquidación, Facturación Interna y Pagos | `BillingCalculator` en dominio, consolidado global del consultorio, `InvoiceRepositoryPort` y `PaymentRepositoryPort`, registro de abonos/transferencias y estados `UNPAID`/`PARTIAL`/`PAID`. |
| **Fase 5** | Frontend Web React | React + TypeScript + Tailwind CSS: Login, gestión de pacientes (con alertas de datos RIPS faltantes), **Matriz Interactiva 1-31** (switch Proyección/Asistencia, badge de promedio semanal) y **Dashboard Financiero**. |
| **Fase 6** | Webhooks de Automatización (n8n) | Endpoints `/api/v1/webhooks/n8n/...` protegidos con `X-API-KEY` para cancelaciones vía WhatsApp y conciliación de pagos por OCR, más documentación de contratos JSON para n8n. |
| **Fase 7** | Interoperabilidad RIPS + DIAN | Generador JSON RIPS (Res. 2275/2023), `RipsValidatorPort` (`RipsMinSaludHttpAdapter` + `RipsSandboxMockAdapter`) para obtener `CUV`, y `ElectronicInvoicingPort` con adaptadores intercambiables para emitir FEV y obtener `CUFE`, XML y PDF. |

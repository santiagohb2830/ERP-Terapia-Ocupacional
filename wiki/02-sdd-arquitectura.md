# 02. SDD — Software Design Document (Arquitectura Hexagonal)

## 1. Principio Rector: Regla de Dependencia Hexagonal Inviolable

El sistema sigue estrictamente **Arquitectura Hexagonal (Ports & Adapters)**.

```text
infrastructure  --->  application  --->  domain
(adaptadores)         (casos de uso)     (núcleo puro)
```

**Regla estricta:**
- Las capas `domain` y `application` **JAMÁS** importan librerías de persistencia (`@Entity`, `jakarta.persistence`, `org.springframework.data`), librerías web (`jakarta.servlet`, `@RestController`), ni SDKs de terceros.
- Todo acceso hacia o desde el exterior ocurre exclusivamente mediante **Puertos (Interfaces)** definidos en `application/port/in` y `application/port/out`, implementados por **Adaptadores** en `infrastructure/adapter`.

---

## 2. Estructura de Paquetes del Backend (Java 21 + Maven)

```text
com.consultorio.platform
├── domain/                          # NÚCLEO PURO (Java 21 sin frameworks)
│   ├── model/                       # Entidades de dominio ricas, Value Objects y Enums
│   ├── service/                     # Servicios de dominio puro (WeeklyIntensityCalculator, BillingCalculator)
│   └── exception/                   # Excepciones de negocio (DomainException, TenantAccessDeniedException)
│
├── application/                     # CASOS DE USO Y PUERTOS (Orquestación pura)
│   ├── port/
│   │   ├── in/                      # Puertos de Entrada (Use Case Interfaces)
│   │   └── out/                     # Puertos de Salida (RepositoryPorts, RipsValidatorPort, ElectronicInvoicingPort, TenantContextPort)
│   └── usecase/                     # Implementaciones de los Casos de Uso
│
└── infrastructure/                  # ADAPTADORES (Detalles técnicos reemplazables)
    ├── config/                      # BeanConfiguration (wiring UseCases <-> Ports), SecurityConfig
    └── adapter/
        ├── in/                      # Adaptadores Primarios (Driving)
        │   ├── rest/                # Controladores REST UI + DTOs Request/Response
        │   └── webhook/             # Controladores REST para n8n (X-API-KEY)
        └── out/                     # Adaptadores Secundarios (Driven)
            ├── persistence/
            │   └── postgres/        # Spring Data JPA + Entities + Mappers Domain<->Entity
            ├── security/            # JWT Provider + ThreadLocalTenantContextAdapter
            ├── rips/                # RipsMinSaludHttpAdapter + RipsSandboxMockAdapter
            └── dian/                # Adaptadores intercambiables (Matias / Factus / Alegra / Mock)
```

---

## 3. Catálogo de Puertos Principales

### 3.1. Puertos de Entrada (`application/port/in`)
- `AuthUseCase`: Registro de tenant + admin, login, refresh token.
- `PatientUseCase`: Crear, actualizar, consultar y validar completitud RIPS de pacientes.
- `ScheduleUseCase`: Inicializar matriz mensual (1-31), registrar proyección, registrar asistencia (`1x`, `2x`, inasistencias, cancelaciones) y consultar resumen comparativo + media semanal.
- `BillingUseCase`: Liquidar factura mensual por paciente, consultar consolidado del consultorio, registrar pagos y emitir RIPS/DIAN.
- `N8nAutomationUseCase`: Procesar cancelación desde WhatsApp y conciliar pago extraído por OCR.

### 3.2. Puertos de Salida (`application/port/out`)
- `TenantContextPort`: Obtiene y valida el `tenantId` del contexto de ejecución actual.
- `TenantRepositoryPort`, `UserRepositoryPort`, `PatientRepositoryPort`
- `ScheduleRepositoryPort`, `InvoiceRepositoryPort`, `PaymentRepositoryPort`
- `RipsValidatorPort`: Envía el JSON RIPS (Res. 2275) y retorna el `CUV`.
- `ElectronicInvoicingPort`: Emite la Factura Electrónica con el `CUV` y retorna `CUFE`, XML y PDF.

---

## 4. Decisiones de Diseño (ADRs Resumidos)

| ID | Decisión | Justificación |
| :--- | :--- | :--- |
| **ADR-01** | **Maven** como herramienta de build en Java 21 | Ecosistema estándar y maduro para Spring Boot 3, gestión clara de dependencias y builds reproducibles en Docker. |
| **ADR-02** | **Monorepo** (`wiki/`, `backend/`, `frontend/`, `docker-compose.yml`) | Mantiene sincronizados los contratos API, migraciones SQL, documentación y despliegue local durante el desarrollo incremental. |
| **ADR-03** | **PostgreSQL 16 + Flyway** detrás de adaptadores | Permite iniciar con base relacional robusta en Docker local y migrar a RDS/Aurora o Cloud SQL en el futuro sin tocar `domain` ni `application`. |
| **ADR-04** | **Multi-Tenancy por columna `tenant_id`** + `TenantContextPort` | Balance óptimo entre aislamiento lógico, simplicidad operativa en etapa temprana y costos de infraestructura. |
| **ADR-05** | **Puerto `ElectronicInvoicingPort` agnóstico** | Evita acoplamiento a un único proveedor DIAN (MATIAS, Factus o Alegra) antes de cerrar el análisis de costos. |

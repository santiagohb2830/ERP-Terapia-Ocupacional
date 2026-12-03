# 04. Modelo de Datos y Diccionario de Datos

El esquema inicial se implementa en **PostgreSQL 16** y se versiona mediante **Flyway** (`V1__init_schema.sql`), aislado detrás de los puertos de repositorio en la capa `application/port/out`.

---

## 1. Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    TENANTS ||--o{ USERS : "tiene"
    TENANTS ||--o{ PATIENTS : "pertenece"
    TENANTS ||--o{ MONTHLY_SCHEDULES : "aisla"
    TENANTS ||--o{ INVOICES : "emite"
    TENANTS ||--o{ PAYMENT_TRANSACTIONS : "registra"

    USERS ||--o{ PATIENTS : "atiende"

    PATIENTS ||--o{ MONTHLY_SCHEDULES : "tiene"
    PATIENTS ||--o{ INVOICES : "genera"

    MONTHLY_SCHEDULES ||--o{ SCHEDULE_PROJECTIONS : "proyecta"
    MONTHLY_SCHEDULES ||--o{ ATTENDANCE_RECORDS : "registra"
    MONTHLY_SCHEDULES ||--o{ INVOICES : "liquida"

    INVOICES ||--o{ PAYMENT_TRANSACTIONS : "recibe"

    TENANTS {
        uuid id PK
        varchar business_name
        varchar nit
        varchar dv
        varchar reps_code
        enum tax_regime
        jsonb dian_provider_config
        boolean active
    }

    USERS {
        uuid id PK
        uuid tenant_id FK
        varchar full_name
        varchar email UK
        varchar password_hash
        varchar professional_card
        enum role
        boolean active
    }

    PATIENTS {
        uuid id PK
        uuid tenant_id FK
        uuid therapist_id FK
        enum document_type
        varchar document_number
        varchar first_name
        varchar last_name
        date birth_date
        enum biological_sex
        varchar municipality_code
        enum zone_type
        enum user_type
        varchar default_cups_code
        varchar default_cie10_code
        decimal target_weekly_sessions
        decimal session_price
        varchar guardian_name
        varchar guardian_document_type
        varchar guardian_document_number
        varchar guardian_email
        varchar guardian_phone
        boolean active
    }

    MONTHLY_SCHEDULES {
        uuid id PK
        uuid tenant_id FK
        uuid patient_id FK
        int year
        int month
        decimal applied_session_price
        text notes
    }

    SCHEDULE_PROJECTIONS {
        uuid id PK
        uuid monthly_schedule_id FK
        int day_of_month
        int projected_sessions
    }

    ATTENDANCE_RECORDS {
        uuid id PK
        uuid monthly_schedule_id FK
        int day_of_month
        int session_units
        enum status
        varchar cups_code
        varchar cie10_code
        text cancellation_reason
        enum source
        timestamp updated_at
    }

    INVOICES {
        uuid id PK
        uuid tenant_id FK
        uuid patient_id FK
        uuid monthly_schedule_id FK
        varchar invoice_number
        int total_attended_sessions
        decimal avg_weekly_sessions
        decimal unit_price
        decimal total_amount
        decimal paid_amount
        enum payment_status
        enum rips_status
        varchar rips_cuv
        jsonb rips_json_payload
        enum dian_status
        varchar dian_cufe
        varchar dian_xml_url
        varchar dian_pdf_url
        timestamp created_at
    }

    PAYMENT_TRANSACTIONS {
        uuid id PK
        uuid tenant_id FK
        uuid invoice_id FK
        decimal amount
        date payment_date
        varchar source_bank
        varchar destination_bank
        varchar reference_code
        varchar receipt_image_url
        enum recorded_by
        jsonb raw_ocr_metadata
    }
```

---

## 2. Diccionario de Tablas

### `tenants` (Consultorios / Clínicas)
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Identificador único del tenant. |
| `business_name` | `VARCHAR` | Razón social o nombre del consultorio. |
| `nit` | `VARCHAR` | NIT o documento tributario. |
| `dv` | `VARCHAR(1)` | Dígito de verificación del NIT. |
| `reps_code` | `VARCHAR` | Código de habilitación REPS del prestador de salud. |
| `tax_regime` | `ENUM` | `NO_RESPONSABLE_IVA`, `RESPONSABLE_IVA`. |
| `dian_provider_config` | `JSONB` | Configuración/credenciales encriptadas del proveedor DIAN y resolución vigente. |
| `active` | `BOOLEAN` | Estado del tenant. |
| `created_at`, `updated_at` | `TIMESTAMP` | Auditoría temporal. |

### `users` (Profesionales / Administradores)
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Identificador del usuario. |
| `tenant_id` | `UUID` (FK) | Referencia a `tenants.id`. |
| `full_name` | `VARCHAR` | Nombre completo. |
| `email` | `VARCHAR` (UNIQUE) | Correo electrónico de acceso. |
| `password_hash` | `VARCHAR` | Hash BCrypt de la contraseña. |
| `professional_card` | `VARCHAR` | Tarjeta profesional / registro médico. |
| `role` | `ENUM` | `ADMIN`, `THERAPIST`. |
| `active` | `BOOLEAN` | Estado del usuario. |

### `patients` (Pacientes y Datos Demográficos RIPS)
| Campo | Tipo | Descripción |
| :--- | :--- | :--- |
| `id` | `UUID` (PK) | Identificador del paciente. |
| `tenant_id` | `UUID` (FK) | Referencia a `tenants.id`. |
| `therapist_id` | `UUID` (FK) | Terapeuta asignado (`users.id`). |
| `document_type` | `ENUM` | `RC`, `TI`, `CC`, `CE`, `PA`, `PPT` (requerido RIPS/DIAN). |
| `document_number` | `VARCHAR` | Número de documento del paciente. |
| `first_name`, `last_name` | `VARCHAR` | Nombres y apellidos. |
| `birth_date` | `DATE` | Fecha de nacimiento (requerido RIPS). |
| `biological_sex` | `ENUM` | `M`, `F`, `I` (requerido RIPS). |
| `municipality_code` | `VARCHAR(5)` | Código DANE municipio residencia (ej. `11001`). |
| `zone_type` | `ENUM` | `URBANA`, `RURAL` (requerido RIPS). |
| `user_type` | `ENUM` | `PARTICULAR`, `CONTRIBUTIVO`, `SUBSIDIADO`. |
| `default_cups_code` | `VARCHAR` | Código CUPS habitual del procedimiento. |
| `default_cie10_code` | `VARCHAR` | Diagnóstico principal CIE-10. |
| `target_weekly_sessions` | `DECIMAL(4,2)` | Frecuencia semanal objetivo de referencia (ej. `2.0`). |
| `session_price` | `DECIMAL(12,2)` | Tarifa pactada por sesión individual. |
| `guardian_name` | `VARCHAR` | Nombre del acudiente responsable del pago. |
| `guardian_document_type` | `VARCHAR` | Tipo de documento del acudiente (DIAN). |
| `guardian_document_number` | `VARCHAR` | Número de documento fiscal del acudiente. |
| `guardian_email` | `VARCHAR` | Correo receptor de la factura electrónica DIAN. |
| `guardian_phone` | `VARCHAR` | WhatsApp vinculado (clave para cruce con n8n). |
| `active` | `BOOLEAN` | Estado del paciente. |

### `monthly_schedules` (Cabecera Mensual por Paciente)
- `id` (`UUID`, PK), `tenant_id` (`UUID`, FK), `patient_id` (`UUID`, FK)
- `year` (`INT`), `month` (`INT`, 1-12)
- `applied_session_price` (`DECIMAL(12,2)`): Snapshot de la tarifa vigente ese mes.
- `notes` (`TEXT`)

### `schedule_projections` (Tabla de Estimación / Agenda Proyectada)
- `id` (`UUID`, PK), `monthly_schedule_id` (`UUID`, FK)
- `day_of_month` (`INT`, 1-31)
- `projected_sessions` (`INT`, default `1`; soporta `1` simple, `2` doble)

### `attendance_records` (Tabla de Asistencia Real)
- `id` (`UUID`, PK), `monthly_schedule_id` (`UUID`, FK)
- `day_of_month` (`INT`, 1-31)
- `session_units` (`INT`, `1` = sesión normal, `2` = doble franja)
- `status` (`ENUM`): `ATTENDED`, `CANCELLED_BY_PATIENT`, `CANCELLED_BY_THERAPIST`, `NO_SHOW`, `PENDING`
- `cups_code` (`VARCHAR`), `cie10_code` (`VARCHAR`)
- `cancellation_reason` (`TEXT`, nullable)
- `source` (`ENUM`): `MANUAL_UI`, `N8N_WHATSAPP`
- `updated_at` (`TIMESTAMP`)

### `invoices` (Facturación Mensual, Liquidación y Datos Fiscales)
- `id` (`UUID`, PK), `tenant_id` (`UUID`, FK), `patient_id` (`UUID`, FK), `monthly_schedule_id` (`UUID`, FK)
- `invoice_number` (`VARCHAR`, nullable): Consecutivo DIAN.
- `total_attended_sessions` (`INT`)
- `avg_weekly_sessions` (`DECIMAL(4,2)`): Snapshot del promedio semanal real alcanzado.
- `unit_price` (`DECIMAL(12,2)`), `total_amount` (`DECIMAL(12,2)`), `paid_amount` (`DECIMAL(12,2)`, default `0`)
- `payment_status` (`ENUM`): `UNPAID`, `PARTIAL`, `PAID`
- `rips_status` (`ENUM`): `NOT_GENERATED`, `VALIDATED`, `ERROR`
- `rips_cuv` (`VARCHAR`, nullable), `rips_json_payload` (`JSONB`, nullable)
- `dian_status` (`ENUM`): `DRAFT`, `SENT`, `ACCEPTED`, `REJECTED`
- `dian_cufe` (`VARCHAR`, nullable), `dian_xml_url` (`VARCHAR`, nullable), `dian_pdf_url` (`VARCHAR`, nullable)
- `created_at` (`TIMESTAMP`)

### `payment_transactions` (Conciliación de Pagos y Comprobantes)
- `id` (`UUID`, PK), `tenant_id` (`UUID`, FK), `invoice_id` (`UUID`, FK)
- `amount` (`DECIMAL(12,2)`), `payment_date` (`DATE`)
- `source_bank` (`VARCHAR`), `destination_bank` (`VARCHAR`)
- `reference_code` (`VARCHAR`, nullable), `receipt_image_url` (`VARCHAR`, nullable)
- `recorded_by` (`ENUM`): `MANUAL_UI`, `N8N_OCR_BOT`
- `raw_ocr_metadata` (`JSONB`, nullable): Datos extraídos por el LLM multimodal en n8n.

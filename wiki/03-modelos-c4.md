# 03. Modelos C4 e Infraestructura

Todos los diagramas utilizan **Mermaid** para visualizar la arquitectura en los cuatro niveles del modelo C4 (Contexto, Contenedores, Componentes y Despliegue).

---

## Nivel 1: Diagrama de Contexto del Sistema

Muestra los actores humanos y sistemas externos que interactúan con el ERP de Terapia Ocupacional.

```mermaid
flowchart TB
    Therapist["Terapeuta / Administrador\n(Usuario del Consultorio)"]
    Guardian["Padre / Madre / Acudiente\n(Responsable del Paciente)"]

    ERP["Sistema ERP Terapia Ocupacional\n(Plataforma SaaS Multi-Tenant)"]

    WhatsApp["WhatsApp + n8n + LLM Multimodal\n(Automatización de Cancelaciones y Pagos)"]
    MinSalud["Ministerio de Salud - SISPRO\n(Validación RIPS Res. 2275 -> CUV)"]
    DIAN["Proveedor Tecnológico DIAN\n(MATIAS / Factus / Alegra -> CUFE)"]

    Therapist -->|"Gestiona pacientes, matriz 1-31,\npagos y facturación (HTTPS)"| ERP
    Guardian -->|"Envía cancelaciones y\ncomprobantes de pago"| WhatsApp
    WhatsApp -->|"Webhooks seguros X-API-KEY\n(cancelación / pago OCR)"| ERP
    ERP -->|"Envía JSON RIPS y recibe CUV"| MinSalud
    ERP -->|"Envía FEV + CUV y recibe CUFE, XML, PDF"| DIAN
    DIAN -->|"Envía Factura Electrónica\nal correo del acudiente"| Guardian
```

---

## Nivel 2: Diagrama de Contenedores

Muestra las unidades desplegables del sistema.

```mermaid
flowchart TB
    User["Terapeuta / Admin\n(Navegador Web)"]
    N8N["n8n + LLM Multimodal\n(Orquestador Externo)"]

    subgraph Platform["Plataforma ERP (Docker Compose / Cloud)"]
        FE["Frontend Web\nReact 18 + TypeScript + Vite\nTailwind CSS"]
        BE["Backend API\nJava 21 + Spring Boot 3\nArquitectura Hexagonal"]
        DB[("Base de Datos\nPostgreSQL 16 + Flyway")]
    end

    MinSalud["API MinSalud SISPRO\n(RIPS)"]
    DIAN["API Proveedor DIAN\n(FEV)"]

    User -->|"HTTPS / SPA"| FE
    FE -->|"REST JSON + JWT"| BE
    N8N -->|"REST Webhook + X-API-KEY"| BE
    BE -->|"JDBC / JPA\n(Adaptador Postgres)"| DB
    BE -->|"HTTPS REST\n(RipsValidatorPort)"| MinSalud
    BE -->|"HTTPS REST\n(ElectronicInvoicingPort)"| DIAN
```

---

## Nivel 3: Diagrama de Componentes (Backend Hexagonal)

Detalle interno del contenedor **Backend API**, respetando la dirección de dependencias hacia el núcleo.

```mermaid
flowchart LR
    subgraph Driving["Adaptadores Primarios (infrastructure/adapter/in)"]
        REST["REST Controllers\n(Auth, Patient, Schedule, Billing)"]
        WH["N8nWebhookController\n(Cancelación & Pagos OCR)"]
    end

    subgraph App["Aplicación (application)"]
        PortIn["Puertos de Entrada\n(UseCase Interfaces)"]
        UC["Use Cases\n(Orquestación)"]
        PortOut["Puertos de Salida\n(Repository, Tenant, RIPS, DIAN)"]
    end

    subgraph Domain["Núcleo Puro (domain)"]
        Model["Modelos y VOs\n(Patient, MonthlySchedule,\nInvoice, Payment)"]
        DomSvc["Servicios de Dominio\n(WeeklyIntensityCalculator,\nBillingCalculator)"]
    end

    subgraph Driven["Adaptadores Secundarios (infrastructure/adapter/out)"]
        PG["Postgres JPA Adapter\n(Entities + Mappers)"]
        SEC["Security Adapter\n(JWT + ThreadLocalTenantContext)"]
        RIPS["RIPS Adapter\n(MinSalud HTTP / Sandbox Mock)"]
        DIAN["DIAN Adapter\n(Proveedor API / Mock)"]
    end

    REST --> PortIn
    WH --> PortIn
    PortIn -.-> UC
    UC --> Model
    UC --> DomSvc
    UC --> PortOut

    PG -.->|"implementa"| PortOut
    SEC -.->|"implementa"| PortOut
    RIPS -.->|"implementa"| PortOut
    DIAN -.->|"implementa"| PortOut
```

---

## Nivel 4: Despliegue e Infraestructura

### Etapa 1 — Entorno Local (Docker Compose)

```mermaid
flowchart TB
    subgraph Host["Máquina Local / Docker Engine"]
        subgraph Net["Docker Network: erp-network"]
            FE["erp-frontend\n(Nginx / Vite :5173)"]
            BE["erp-backend\n(Spring Boot :8080)"]
            PG[("erp-postgres\nPostgreSQL 16 :5432")]
            PGA["erp-pgadmin\npgAdmin 4 :5050"]
            VOL[("Docker Volume\npostgres_data")]
        end
    end

    FE --> BE
    BE --> PG
    PGA --> PG
    PG --- VOL
```

### Etapa 2 — Propuesta de Escalamiento Cloud (AWS Referencia)

> **Nota:** Esta arquitectura es una propuesta de referencia para escalamiento futuro en AWS; la decisión final de proveedor cloud se tomará tras el análisis de costos en [07. Análisis de Proveedores y Costos](07-analisis-proveedores-costos.md).

```mermaid
flowchart TB
    Client["Usuarios / n8n"] --> CF["CloudFront + S3\n(Frontend React Estático)"]
    Client --> ALB["Application Load Balancer\n(HTTPS / TLS)"]

    subgraph VPC["AWS VPC"]
        subgraph PrivateApp["Subred Privada - Cómputo"]
            ECS["AWS ECS Fargate\n(Contenedores Spring Boot)"]
        end
        subgraph PrivateDB["Subred Privada - Datos"]
            RDS[("Amazon RDS PostgreSQL 16\n(Multi-AZ opcional)")]
        end
        Secrets["AWS Secrets Manager\n(JWT, DB, API Keys DIAN)"]
    end

    ALB --> ECS
    ECS --> RDS
    ECS --> Secrets
```

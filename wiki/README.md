# Wiki — ERP Terapia Ocupacional (SaaS Multi-Tenant)

Bienvenido a la documentación técnica y funcional del **Sistema Web Multi-Tenant de Gestión Clínica, Asistencia, Automatización y Facturación Electrónica (DIAN + RIPS)**.

Esta Wiki está organizada para que cualquier desarrollador, arquitecto o stakeholder pueda entender el producto, sus reglas de negocio, su arquitectura hexagonal y su modelo de datos de forma rápida y clara.

---

## Índice de Documentación

| Documento | Descripción |
| :--- | :--- |
| [01. Visión General y Reglas de Negocio](01-vision-general.md) | Contexto del problema, objetivos del sistema, roles, aislamiento multi-tenant y fórmulas clave de negocio. |
| [02. SDD — Arquitectura Hexagonal](02-sdd-arquitectura.md) | Software Design Document: estructura de paquetes, regla de dependencia inviolable, puertos, adaptadores y decisiones de diseño (ADRs). |
| [03. Modelos C4 e Infraestructura](03-modelos-c4.md) | Diagramas C4 en Mermaid (Contexto, Contenedores, Componentes y Despliegue Local Docker + Propuesta Cloud AWS). |
| [04. Modelo de Datos y Diccionario](04-modelo-datos.md) | Diagrama Entidad-Relación (Mermaid) y especificación completa de las 8 tablas, enums y campos RIPS/DIAN. |
| [05. Flujos Críticos y Secuencias](05-flujos-secuencia.md) | Diagramas de secuencia para agenda 1-31, cancelaciones por WhatsApp (n8n), conciliación OCR y facturación RIPS + DIAN. |
| [06. Roadmap por Fases](06-roadmap-fases.md) | Plan de construcción incremental en 7 fases y criterios de verificación. |
| [07. Análisis de Proveedores DIAN y Costos Cloud](07-analisis-proveedores-costos.md) | Marco de evaluación para elegir proveedor DIAN (MATIAS / Factus / Alegra) y comparativa de infraestructura antes de decidir nube. |
| [08. Flujo de Ramas y Despliegue (Git Workflow)](08-git-workflow.md) | Estrategia de ramas `develop -> release -> main` para promoción a producción. |

---

## Stack Tecnológico Base

- **Backend:** Java 21 + Spring Boot 3.x + **Maven** (`pom.xml`)
- **Base de Datos:** PostgreSQL 16 + Flyway (aislado tras puertos de repositorio)
- **Seguridad:** Spring Security + JWT (stateless) + `TenantContextPort`
- **Frontend:** React 18+ (TypeScript) + Vite + Tailwind CSS + TanStack Query / Zustand
- **Automatización:** n8n + WhatsApp + LLM Multimodal (webhooks autenticados con `X-API-KEY`)
- **Contenedores:** Docker & Docker Compose (etapa inicial local; escalable a nube en etapa posterior)

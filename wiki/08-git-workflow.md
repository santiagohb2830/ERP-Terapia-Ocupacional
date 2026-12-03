# 08. Flujo de Ramas y Despliegue (Git Workflow)

El repositorio sigue un flujo de promoción lineal en tres ramas principales:

```text
feature/*  --->  develop (Integración)  --->  release (Pre-producción / QA)  --->  main (Producción)
```

---

## 1. Definición de Ramas

| Rama | Propósito | Estado |
| :--- | :--- | :--- |
| `develop` | Integración continua del desarrollo diario y de cada fase incremental. | Trabajo activo |
| `release` | Estabilización, pruebas de integración, validación de RIPS/DIAN en sandbox y preparación de versión antes de salir a producción. | Pre-producción / QA |
| `main` | Código estable en producción. Solo recibe merges validados desde `release` (o hotfixes críticos). | Producción |

---

## 2. Reglas de Promoción

1. **Desarrollo (`develop`):** Todo el trabajo de nuevas funcionalidades y fases del roadmap se integra en `develop`.
2. **Validación (`develop` -> `release`):** Al completar y aprobar una fase o hito, se promueve `develop` hacia `release` para verificación de compilación, pruebas y despliegue en ambiente de pruebas.
3. **Producción (`release` -> `main`):** Una vez validado en `release`, se realiza el merge hacia `main` y se etiqueta la versión (ej. `v0.1.0`).
4. **Historial limpio:** No se agregan firmas de co-autoría automática en los commits.

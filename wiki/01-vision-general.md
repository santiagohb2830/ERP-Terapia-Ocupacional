# 01. Visión General y Reglas de Negocio

## 1. Contexto y Problema

Los consultorios independientes y centros de **Terapia Ocupacional** en Colombia suelen gestionar su operación de forma fragmentada (hojas de cálculo, chats de WhatsApp y portales externos). Esto dificulta:

- Comparar la **agenda proyectada** del mes contra la **asistencia real**.
- Medir la **intensidad terapéutica semanal** real de cada paciente frente a la frecuencia clínica objetivo.
- Calcular el cobro mensual por paciente según su tarifa individual y consolidar el recaudo del consultorio.
- Conciliar comprobantes de transferencia enviados por WhatsApp (ej. Davivienda -> Bancolombia).
- Cumplir con la normativa colombiana vigente: **RIPS JSON (Resolución 2275 de 2023)** ante MinSalud (SISPRO) y **Facturación Electrónica de Venta (FEV)** ante la DIAN.

---

## 2. Objetivos Centrales

1. **Portabilidad Cloud (Arquitectura Hexagonal):** Aislar el núcleo de negocio (`domain` y `application`) de frameworks, motores de base de datos o proveedores externos.
2. **Aislamiento Multi-Tenant:** Cada consultorio o clínica (`tenant`) opera de forma aislada y segura sobre sus propios pacientes, agendas, facturas y pagos.
3. **Planificación vs. Realidad (Matriz 1 a 31) e Intensidad Semanal:**
   - **Agenda Proyectada:** Estimación mensual para cotizaciones y frecuencia semanal esperada.
   - **Asistencia Real:** Registro día a día (1 al 31) soportando sesiones simples (`1` bloque), sesiones dobles (`2` bloques), inasistencias y cancelaciones.
   - **Intensidad Semanal:** Cálculo automático del promedio semanal proyectado y real frente al objetivo clínico (`target_weekly_sessions`).
4. **Motor Financiero y Conciliación:** Liquidación automática mensual por paciente, consolidado global del consultorio y cruce de transferencias bancarias.
5. **Automatización Conversacional (n8n + WhatsApp + LLM Multimodal):** Detección automática de cancelaciones y conciliación de comprobantes bancarios mediante OCR/LLM.
6. **Cumplimiento Normativo Colombia (RIPS + DIAN):** Generación de JSON RIPS, validación en MinSalud para obtener el **CUV**, y emisión de Factura Electrónica DIAN con el CUV vinculado para obtener el **CUFE**.

---

## 3. Reglas de Negocio Clave (Capa `domain`)

### 3.1. Cálculo de Proyección (Cotización)

$$\text{Total Proyectado Paciente} = \left(\sum_{d=1}^{31} \text{projected\_sessions}_d\right) \times \text{applied\_session\_price}$$

### 3.2. Cálculo de Facturación Real

Solo suman para cobro los registros en `attendance_records` con estado `ATTENDED`. Si un día tiene `session_units = 2` (doble franja), cuenta como 2 sesiones:

$$\text{Total Real Paciente} = \left(\sum_{d=1}^{31} \text{session\_units}_d \mid \text{status} = \text{ATTENDED}\right) \times \text{applied\_session\_price}$$

### 3.3. Promedio / Media de Sesiones por Semana (Intensidad Semanal)

Para un mes $M$ con $D_{\text{mes}}$ días (28, 29, 30 o 31):

- **Semanas equivalentes del mes:** $W_{\text{mes}} = \frac{D_{\text{mes}}}{7}$
- **Media Semanal Proyectada:**

$$\text{Media Semanal Proyectada} = \frac{\sum_{d=1}^{D_{\text{mes}}} \text{projected\_sessions}_d}{D_{\text{mes}} / 7}$$

- **Media Semanal Real:**

$$\text{Media Semanal Real} = \frac{\sum_{d=1}^{D_{\text{mes}}} (\text{session\_units}_d \mid \text{status} = \text{ATTENDED})}{D_{\text{mes}} / 7}$$

Estos indicadores se redondean a 1 o 2 decimales (ej. `2.3 ses/sem`) para comparar la frecuencia objetivo (`target_weekly_sessions`), la proyectada y la ejecutada.

### 3.4. Consolidado Global del Consultorio

$$\text{Recaudo Total Mes} = \sum_{p=1}^{N} \text{Total Real Paciente}_p$$

### 3.5. Comportamiento ante Cancelaciones vía WhatsApp (n8n)

- Cuando un acudiente cancela por chat, n8n envía un webhook con el teléfono del acudiente y la fecha.
- El sistema actualiza `attendance_records` a `CANCELLED_BY_PATIENT` con `source = N8N_WHATSAPP`.
- **Inmutabilidad de la proyección:** `schedule_projections` **NO se modifica**, permitiendo auditar sesiones perdidas vs. lo proyectado y su impacto en la media semanal.
- Si existe una factura en estado `DRAFT`, el total facturable se recalcula automáticamente.

### 3.6. Flujo Normativo RIPS + DIAN (Resolución 2275)

1. **Validación previa:** El paciente debe tener completos sus campos obligatorios RIPS (tipo/número de documento, fecha de nacimiento, sexo biológico, código DANE municipio, zona, CUPS, CIE-10) y el acudiente debe tener correo y documento fiscal.
2. **Paso 1 (MinSalud):** Se construye el JSON RIPS con las sesiones `ATTENDED` y se envía al servicio del Ministerio de Salud para obtener el **CUV**.
3. **Paso 2 (DIAN):** Con el **CUV** obtenido, se invoca al proveedor tecnológico de facturación electrónica (nodos XML del sector salud) para emitir la factura y recibir el **CUFE**, XML y PDF.

# 05. Flujos Críticos y Diagramas de Secuencia

## 1. Cancelación de Cita vía WhatsApp (n8n)

Cuando un acudiente cancela por WhatsApp, la proyección original **permanece intacta** para auditar sesiones perdidas y el impacto en la media semanal.

```mermaid
sequenceDiagram
    actor Acudiente
    participant WA as WhatsApp + n8n
    participant WH as N8nWebhookController
    participant UC as CancelAppointmentUseCase
    participant DB as Postgres Adapter

    Acudiente->>WA: "Hola, hoy no podemos asistir a terapia"
    WA->>WH: POST /api/v1/webhooks/n8n/cancellations (X-API-KEY)\n{ guardianPhone, date, reason }
    WH->>UC: execute(command)
    UC->>DB: Buscar paciente por guardianPhone
    UC->>DB: Actualizar attendance_records\nstatus = CANCELLED_BY_PATIENT, source = N8N_WHATSAPP
    Note over UC,DB: schedule_projections NO se modifica
    UC->>DB: Si existe Invoice DRAFT, recalcular total_amount y avg_weekly_sessions
    UC-->>WH: 200 OK (Resumen actualizado)
```

---

## 2. Conciliación de Pagos con Comprobante OCR (n8n + LLM Multimodal)

```mermaid
sequenceDiagram
    actor Acudiente
    participant WA as WhatsApp + n8n (LLM Visión)
    participant WH as N8nWebhookController
    participant UC as ReconcilePaymentUseCase
    participant DB as Postgres Adapter

    Acudiente->>WA: Envía captura de transferencia (Davivienda -> Bancolombia)
    WA->>WA: LLM Multimodal extrae monto, fecha, bancos, referencia
    WA->>WH: POST /api/v1/webhooks/n8n/payments (X-API-KEY)\n{ guardianPhone, amount, paymentDate, sourceBank, destinationBank, referenceCode, receiptImageUrl }
    WH->>UC: execute(command)
    UC->>DB: Localizar paciente y factura pendiente (UNPAID / PARTIAL)
    UC->>DB: Guardar payment_transaction (recorded_by = N8N_OCR_BOT)
    UC->>DB: Actualizar paid_amount y payment_status (PARTIAL o PAID)
    UC-->>WH: 200 OK (Estado de pago actualizado)
```

---

## 3. Flujo Normativo: Validación RIPS (MinSalud) + Factura Electrónica (DIAN)

```mermaid
sequenceDiagram
    actor Admin as Terapeuta / Admin
    participant API as BillingController
    participant UC as IssueElectronicInvoiceUseCase
    participant RIPS as RipsValidatorPort (MinSalud)
    participant DIAN as ElectronicInvoicingPort (Proveedor DIAN)
    participant DB as Postgres Adapter

    Admin->>API: POST /api/v1/invoices/{id}/issue
    API->>UC: execute(invoiceId)
    UC->>DB: Cargar Tenant (REPS, NIT), Paciente (campos RIPS), Acudiente y sesiones ATTENDED
    UC->>UC: Validar completitud obligatoria RIPS y DIAN
    UC->>UC: Construir JSON RIPS (Res. 2275 de 2023)
    UC->>RIPS: validateRips(ripsJson)
    RIPS-->>UC: CUV (Código Único de Validación)
    UC->>DB: Guardar rips_cuv, rips_json_payload, rips_status = VALIDATED
    UC->>DIAN: issueInvoice(invoiceData, cuv)
    DIAN-->>UC: CUFE, invoiceNumber, xmlUrl, pdfUrl
    UC->>DB: Guardar dian_cufe, dian_status = ACCEPTED, URLs XML/PDF
    UC-->>API: 200 OK (Factura emitida con CUV y CUFE)
```

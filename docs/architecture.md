# Arquitectura del Sistema

## Vista General

```
┌──────────────────────────────────────────────────────────────────┐
│                       CAPA DE ENTRADA                            │
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────────┐  │
│  │ IMAP Trigger  │    │ Webhook      │    │ Schedule Trigger  │  │
│  │ (producción)  │    │ (testing)    │    │ (heartbeat 60m)   │  │
│  └──────┬───────┘    └──────┬───────┘    └────────┬──────────┘  │
└─────────┼──────────────────┼───────────────────────┼────────────┘
          │                  │                       │
          ▼                  ▼                       ▼
┌──────────────────────────────────────────────────────────────────┐
│                      CAPA DE PROCESAMIENTO                       │
│                                                                  │
│  Clasificación: nueva reserva / cancelación / reseña / mensaje   │
│  Extracción: huésped, propiedad, fechas, código, precio          │
│  Parser de fechas en español: "mar, 17 mar" → 2026-03-17       │
│                                                                  │
│  ┌──────────────────────┐                                        │
│  │ Verificación         │  ← busca deal existente por código    │
│  │ Idempotencia (Bitrix)│                                        │
│  └──────────┬───────────┘                                        │
│  ┌──────────▼───────────┐                                        │
│  │ Anti-Duplicados DB   │  ← PostgreSQL UNIQUE constraint       │
│  │ (Supabase upsert)    │                                        │
│  └──────────────────────┘                                        │
│  ┌──────────────────────┐                                        │
│  │ Property Matching    │  ← búsqueda en contactos Bitrix       │
│  │ (UF_CRM_LISTING)     │                                        │
│  └──────────┬───────────┘                                        │
│        ┌────┴────┐                                               │
│     ENCONTRADA  NO ENCONTRADA                                    │
└────────┼──────────┼──────────────────────────────────────────────┘
         │          │
         ▼          ▼
┌──────────────────────────────────────────────────────────────────┐
│                       CAPA DE SALIDA                             │
│                                                                  │
│  ┌──────────────────┐   ┌──────────────────────────┐            │
│  │ Deal con CONTACT │   │ Deal SIN contacto         │            │
│  │ (happy path)     │   │ (prefijo WARNING)         │            │
│  └────────┬─────────┘   └──────────┬───────────────┘            │
│           │                        │                             │
│           │               ┌────────▼───────────┐                 │
│           │               │ Tarea Vinculación  │                 │
│           │               │ Manual (asignada,  │                 │
│           │               │ deadline, linkeada │                 │
│           │               │ al deal)           │                 │
│  ┌────────▼─────────────────────────────────────┐               │
│  │ Audit Log: processing_log + audit_log +      │               │
│  │            error_log (ring buffer)            │               │
│  └──────────────────────────────────────────────┘               │
└──────────────────────────────────────────────────────────────────┘
```

---

## Capas del Sistema

### 1. Capa de Entrada

**IMAP (producción)**
- Lee el inbox de reservas a intervalos configurables
- Captura subject, body y metadatos
- Se conecta con credenciales de email reales

**Webhook (testing)**
- Acepta POST con payloads JSON
- Se usó durante desarrollo con ReqBin para simular emails
- Body: `subject` + `textPlain`

**Schedule Trigger (heartbeat)**
- Cada 60 minutos
- Ejecuta health check independiente del flujo de reservas

### 2. Capa de Procesamiento

**Clasificador**
- Hace pattern matching sobre subject y body en español
- Detecta: nueva reserva, cancelación, reseña, mensaje
- Solo continúa si es `NUEVA_RESERVA`

**Extractor de datos**
- Divide el body del email por líneas
- Busca labels conocidos: "Check-in", "Check-out", "Código de confirmación"
- Extrae: nombre del huésped, nombre de propiedad, fechas, código, monto

**Parser de fechas en español**
- Maneja formatos como `mar, 17 mar` (sin año)
- Mapea abreviaciones de meses: mar → 03, abr → 04
- Infiere el año: si el mes ya pasó, asume año siguiente
- También soporta formato con año: `18 de abril de 2026`

**Idempotencia (Bitrix)**
- Consulta `crm.deal.list` por `UF_CRM_CONFIRMATION_CODE`
- Si existe un deal con ese código → UPDATE
- Si no → CREATE

**Anti-duplicados (PostgreSQL)**
- Tabla `reservations_index` con UNIQUE en `confirmation_code`
- UPSERT: `ON CONFLICT DO UPDATE SET duplicate_count++`
- Retorna si es nuevo o duplicado

**Property Matching**
- Busca en `crm.contact.list` por `UF_CRM_LISTING`
- Si encuentra → pasa el `CONTACT_ID`
- Si no → va por rama de fallback

### 3. Capa de Salida

**Deal (happy path)**
- Crea en pipeline Operaciones con todos los campos mapeados
- Vinculado al contacto de la propiedad

**Deal (fallback)**
- Mismo pipeline, sin CONTACT_ID
- Título: `WARNING SIN PROPIEDAD — [nombre huésped] | [propiedad raw]`
- En comentarios queda el nombre exacto del email para búsqueda manual

**Tarea manual (fallback)**
- Creada vía `tasks.task.add`
- Vinculada al deal via `UF_CRM_TASK`
- Asignada al responsable de operaciones
- Deadline = fecha de check-in
- Instrucciones: 3 pasos para vincular la propiedad

### 4. Observabilidad

**Logs de auditoría** (en `$getWorkflowStaticData('global')`):
- `processing_log`: cada ejecución (últimas 200)
- `audit_log`: cada mutación en CRM (últimos 500)
- `error_log`: cada fallo capturado (últimos 100)

**Heartbeat**
- Cada 60 minutos verifica:
  - timestamp de última ejecución exitosa
  - total de reservas procesadas
  - cantidad de errores registrados
- Si >4hs sin actividad en horario laboral (8-22 UTC) → alerta a Bitrix IM

### 5. Manejo de errores

- Nodo `Capturar Error` atrapa cualquier excepción del workflow
- Registra: tipo de error, mensaje, nodo donde falló, código de confirmación
- Notifica vía `im.notify.system.add` a Bitrix
- Crea tarea de investigación con deadline 1 hora

---

## Modelo de Datos (Bitrix24)

### Contacto (Propiedad)
| Campo | Tipo | Uso |
|---|---|---|
| NAME | string | Nombre de la propiedad |
| UF_CRM_LISTING | string | Nombre del listing en Airbnb |
| Ciudad | string | Ubicación |
| Tipo | select | Departamento / Casa / Habitación |
| Capacidad | integer | Máximo de huéspedes |

### Deal (Reserva)
| Campo | Tipo | Uso |
|---|---|---|
| TITLE | string | `Huésped — Propiedad` |
| CATEGORY_ID | integer | Pipeline (1 = Operaciones) |
| CONTACT_ID | integer | Propiedad vinculada |
| OPPORTUNITY | float | Total de la reserva |
| UF_CRM_CHECKIN_DATE | date | Check-in |
| UF_CRM_CHECKOUT_DATE | date | Check-out |
| UF_CRM_CONFIRMATION_CODE | string | Código de confirmación Airbnb |
| UF_CRM_MATCH_RESULT | string | AUTO / NONE / MANUAL |
| UF_CRM_RAW_PROPERTY | string | Nombre de propiedad del email |
| SOURCE_ID | string | `AUTO_n8n` |

---

## Esquema de Base de Datos

```sql
CREATE TABLE reservations_index (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  confirmation_code VARCHAR(20) UNIQUE NOT NULL,
  guest_name VARCHAR(255),
  property_name VARCHAR(255),
  check_in_date DATE,
  check_out_date DATE,
  processed_at TIMESTAMPTZ DEFAULT NOW(),
  last_seen_at TIMESTAMPTZ DEFAULT NOW(),
  duplicate_count INTEGER DEFAULT 0,
  workflow_execution_id VARCHAR(255)
);

CREATE INDEX idx_reservations_confirmation ON reservations_index(confirmation_code);
```

---

## Características de la arquitectura

| Aspecto | Detalle |
|---|---|
| Tiempo de ejecución por reserva | ~2-5 segundos (latencia a Bitrix) |
| Operaciones de DB | 1 upsert por reserva |
| Retención de logs | 200 processing / 500 audit / 100 error |
| Heartbeat | cada 60 minutos |
| Alerta por inactividad | >4 horas sin procesar en horario laboral |
| Detección de duplicados | 2 capas: DB + Bitrix API |

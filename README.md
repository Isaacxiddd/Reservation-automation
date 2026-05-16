# Automatización de Reservas — Bitrix24 + n8n

[![n8n](https://img.shields.io/badge/Automatizaci%C3%B3n-n8n-ea4aaa?style=flat-square)](https://n8n.io)
[![Bitrix24](https://img.shields.io/badge/CRM-Bitrix24-0077ff?style=flat-square)](https://www.bitrix24.com)
[![PostgreSQL](https://img.shields.io/badge/Basededatos-PostgreSQL-336791?style=flat-square)](https://www.postgresql.org)
[![Supabase](https://img.shields.io/badge/Infra-Supabase-3ecf8e?style=flat-square)](https://supabase.com)
[![Licencia](https://img.shields.io/badge/Licencia-MIT-ffd700?style=flat-square)](LICENSE)

<p align="center">
  <img src="images/workflow-general.png" alt="Vista del workflow en n8n" width="800">
</p>

---

## Contexto

Este proyecto lo desarrollé para **Gouppers**, una empresa de administración de propiedades en Argentina que trabajaba con Airbnb y Booking. El problema era simple: las reservas llegaban por email y alguien tenía que cargarlas manualmente en Bitrix24. Eso tomaba tiempo, generaba errores y no escalaba.

Llegué al proyecto por un contacto cercano. Originalmente la idea era solo conectar el correo con el CRM para crear deals automáticamente.

La primera versión fue un workflow lineal de n8n:
- recibir email
- extraer datos básicos
- crear deal en Bitrix

Funcionaba, pero apenas. Empezaron a aparecer problemas reales de operación:

- emails duplicados que creaban reservas repetidas
- propiedades cuyos nombres no coincidían entre Airbnb y Bitrix
- fallos silenciosos: el workflow fallaba y nadie se enteraba
- tareas manuales que quedaban sin asignar
- imposibilidad de saber qué reservas se procesaron y cuáles no

Cada problema agregó una capa al sistema. La arquitectura actual no existía en el diseño inicial. Fue construida incrementalmente como respuesta a issues reales.

---

## Qué hace

- Lee emails de confirmación de reservas (IMAP)
- Clasifica el tipo de email: reserva nueva, cancelación, reseña, mensaje
- Extrae datos: huésped, propiedad, fechas, código de confirmación, monto
- Busca la propiedad en Bitrix24 por el campo personalizado de listing
- Si encuentra match: crea el deal con todos los datos vinculados al contacto
- Si NO encuentra match: crea el deal igual (con un warning) y genera una tarea manual de vinculación
- Evita duplicados: verifica por código de confirmación antes de crear
- Registra auditoría de cada reserva procesada
- Monitorea el estado del sistema cada 60 minutos

---

## Stack

| Tecnología | Para qué |
|---|---|
| **n8n** | Orquestación del workflow y conectores |
| **Bitrix24 REST API** | Operaciones CRM (deals, contactos, tareas) |
| **PostgreSQL (Supabase)** | Índice anti-duplicados persistente |
| **JavaScript (ES6+)** | Parsing, transformación, lógica |
| **IMAP** | Ingesta de emails desde el inbox de reservas |

---

## Decisiones técnicas

### Por qué n8n y no código custom

Podría haberlo hecho con Python + scripts. Pero n8n me daba:
- conectores IMAP, HTTP y PostgreSQL listos
- ejecución visual para debug rápido
- re-ejecución de nodos individuales

El trade-off fue lidiar con el motor de expresiones de n8n, que rompe el JSON cuando concatenás strings largos dentro de un nodo HTTP. La solución fue mover la construcción de payloads a nodos Code (JavaScript).

### Por qué email y no API de Airbnb

Airbnb no da acceso a su API a operadores independientes. Solo channel managers grandes (Hostaway, Guesty) la tienen, a $200–500/mes. El email era el único canal viable y sin costo adicional.

Esto significó depender de parsing de texto, que es frágil. Si Airbnb cambia el formato del email, hay que actualizar las expresiones regulares.

### Duduplicación en 2 capas

**Capa 1 — Base de datos (PostgreSQL):** La tabla `reservations_index` tiene un `UNIQUE CONSTRAINT` sobre `confirmation_code`. Cuando llega un email, se hace un upsert. Si el código ya existe, se incrementa `duplicate_count` y el workflow frena.

**Capa 2 — Bitrix:** Antes de crear un deal, se consulta `crm.deal.list` filtrando por `UF_CRM_CONFIRMATION_CODE`. Si existe, se hace un update en lugar de create.

La razón de tener ambas: la DB me da persistencia y visibilidad sobre la frecuencia de duplicados; Bitrix me cubre si la DB está caída o si el workflow se reinicia desde cero.

### Fallback en lugar de error

Cuando el property matching no encuentra la propiedad en Bitrix, la mayoría de los sistemas tirarían un error. En este caso, el workflow:

1. crea el deal igual, con el título `WARNING SIN PROPIEDAD —`
2. genera una tarea vinculada al deal asignada al operador
3. la tarea tiene deadline = fecha de check-in

La decisión fue: **nunca bloquear una reserva**. Un deal sin propiedad vinculada se arregla en 10 segundos. Una reserva que nunca se creó está perdida.

### Observabilidad

Tres tipos de log en memoria estática de n8n:

| Log | Retención | Contenido |
|---|---|---|
| `processing_log` | últimas 200 | cada reserva procesada |
| `audit_log` | últimas 500 | cada mutación en CRM |
| `error_log` | últimos 100 | cada error capturado |

Además, un heartbeat cada 60 minutos verifica que el sistema esté vivo. Si durante horario laboral (8–22 UTC) pasan más de 4 horas sin procesar reservas, envía una alerta a Bitrix.

---

## Cómo funciona el workflow

```
Email (Airbnb) → IMAP / Webhook de test
    │
    ▼
[Extraer Datos] — clasifica email, parsea fechas en español
    │
    ▼
[Filtrar Solo Reservas] — descarta cancelaciones/reseñas/mensajes
    │
    ▼
[DB Anti-Duplicados] — upsert en PostgreSQL por confirmation_code
    │
    ▼
[Buscar Propiedad] — GET a Bitrix crm.contact.list por UF_CRM_LISTING
    │
    ▼
[Contacto Encontrado?]
    ├── Sí → [Idempotencia] → ¿Deal ya existe? → UPDATE o CREATE
    └── No → [Crear Deal Sin Contacto] → [Tarea Manual Vinculación]
    │
    ▼
[Audit Log] → [Fin]
```

---

## Testing y validación manual

Antes de agregar tests automatizados, la validación del workflow se hacía manualmente simulando requests HTTP hacia los webhooks de prueba de n8n.

Usaba **ReqBin** para enviar payloads JSON directamente desde el navegador y verificar:
- parsing de reservas
- extracción de datos
- deduplicación
- creación de deals y tareas en Bitrix24
- manejo de errores y fallbacks

**Flujo típico de prueba:**

1. Activar el workflow en modo test de n8n
2. Copiar la URL temporal del webhook
3. Enviar requests POST con payloads simulando emails reales

```json
{
  "subject": "Reservación confirmada: Philippine Durand llega el 17 mar.",
  "textPlain": "¡Nueva reservación confirmada! Philippine llega el 17 mar.\nPhilippine Durand\nIdentidad verificada · 13 reseñas\nParís, Francia\nMiami Beach Apartment\nVivienda o apartamento entero\nCheck-in\nmar, 17 mar\n3:00 p.m.\nCheck-out\njue, 19 mar\n11:00 a.m.\nViajeros\n2 adultos\nCódigo de confirmación\nHMKE4WKNS4\nGanas\n$83.06"
}
```

Este enfoque permitía iterar rápido sobre parsing, matching y edge cases antes de formalizar testing automatizado.

---

## Limitaciones

- **El logging no es persistente** — los logs de auditoría viven en `$getWorkflowStaticData` de n8n. Si el workflow se re-importa o el contenedor se reinicia, se pierden.
- **No hay tests automatizados** — toda la validación inicial fue manual. Faltaría un suite de tests sobre los code nodes.
- **Property matching es exact match** — busca por el campo `UF_CRM_LISTING`. Si el nombre en el email de Airbnb no coincide exactamente con el valor en Bitrix, no hace fuzzy matching. La solución actual es el fallback manual.
- **Dependencia de n8n code nodes** — parte de la lógica de parsing y transformación está en nodos Code JavaScript. Si n8n cambia su API interna, esos nodos pueden romperse.
- **Sin soporte para Booking.com** — el parsing está diseñado para el formato de email de Airbnb. Booking requeriría patrones distintos.
- **Sin manejo de cancelaciones** — si llega un email de cancelación, el workflow lo ignora. No actualiza el stage del deal en Bitrix.

---

## Qué aprendí

- **La deduplicación no es opcional.** Desde afuera parece un detalle. En producción es lo que evita que el CRM se llene de basura. Tener dos capas (DB + API) me salvó varias veces.
- **Los fallos silenciosos son peores que los errores.** Prefiero una tarea de error ruidosa a un workflow que falla en silencio. Por eso agregué notificaciones a Bitrix IM ante cualquier error.
- **Un fallback bien diseñado es mejor que un sistema perfecto.** Decidir que el workflow cree el deal aunque no encuentre la propiedad fue la decisión arquitectónica más importante. Porque el deal existe, se puede trackear, se puede arreglar. Si el workflow fallaba, la reserva se perdía.
- **La observabilidad no es lujo.** El heartbeat y los logs de auditoría fueron de las últimas cosas que agregué. Y son de lo que más valor tiene cuando algo sale mal.
- **n8n es una herramienta powerfUl pero tiene límites.** El motor de expresiones tiene bugs con JSON complejo. La solución fue mover la lógica a nodos Code y mantener los nodos HTTP simples.
- **Construir para el caso real, no para el caso ideal.** El sistema actual no es lindo ni perfecto. Pero procesa reservas todos los días sin que nadie tenga que tocarlo. Eso vale más que una arquitectura impecable en teoría.

---

## Estructura del repo

```
automatizacion-reservas/
├── README.md
├── LICENSE
├── .gitignore
├── workflows/
│   └── workflow_v2_sanitized.json    ← sanitizado (sin tokens ni endpoints reales)
├── docs/
│   ├── architecture.md                ← diagramas, capas, esquema DB
│   ├── evolution-timeline.md          ← historia del proyecto por fases
│   └── technical-decisions.md         ← decisiones técnicas detalladas
└── images/
    └── workflow-overview.png          ← screenshot del workflow en n8n
```

Para usar el workflow, reemplazá los placeholders `[COMPANY]`, `[WEBHOOK_TOKEN]`, `[USER_ID]` y `[DB_HOST]` por los valores de tu instancia.

---

## Licencia

MIT

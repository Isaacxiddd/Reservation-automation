# Timeline de Evolución

Este documento registra cómo fue evolucionando el sistema desde el concepto inicial hasta la versión actual. Cada fase fue una respuesta a un problema real que apareció en producción.

---

## Fase 0 — Base del CRM (antes de automatizar)

Gouppers ya operaba como property manager con propiedades en Airbnb y Booking. El equipo coordinaba todo por WhatsApp, email y seguimiento humano.

Se tomó una decisión arquitectónica importante: **las propiedades serían contactos en Bitrix**, no empresas ni leads. Cada contacto representaba una propiedad con campos personalizados: ciudad, dirección, capacidad, precio, listing ID, etc.

Los pipelines se diseñaron para operaciones, no para ventas:
- **Prospectos** → captación de propiedades
- **Operaciones** → cada deal = una reserva
- **Incidencias** → problemas durante estadías
- **Reseñas negativas** → gestión reputacional

---

## Fase 1 — Primer prototipo (MVP)

**Objetivo:** demostrar que un email podía crear un deal en Bitrix.

- n8n webhook → HTTP Request a `crm.deal.add`
- Payload manual con campos hardcodeados
- Una sola ruta, sin errores

**Problemas:**
- 400 Bad Request: el JSON payload estaba mal formado
- Los deals caían en "Prospectos" en lugar de "Operaciones"
  - Fix: consultar `crm.deal.category.list` para obtener `CATEGORY_ID = 1`
- Los `\n` del email llegaban como texto literal
  - Fix: escape explícito antes de parsear

**Resultado:** Funcional pero frágil. Una sola ruta. Sin manejo de errores.

---

## Fase 2 — Clasificación y parsing

**Problema detectado:** No todos los emails que llegaban eran reservas. Llegaban cancelaciones, reseñas y mensajes de huéspedes.

**Solución:**
- Clasificador por keywords en español
  - `NUEVA_RESERVA`, `CANCELACION`, `RESENA`, `MENSAJE`
- Parser línea por línea del body del email
- Extracción de huésped, propiedad, fechas, código, precio
- Parser de fechas en español con inferencia de año

**Detalle técnico:** Las fechas llegan como `mar, 17 mar` — sin año. El parser compara el mes contra el mes actual: si ya pasó, asume año siguiente. Esto cubre reservas que cruzan año (diciembre → enero).

**Resultado:** El sistema solo procesa reservas nuevas. El resto se descarta silenciosamente.

---

## Fase 3 — Property matching y fallback

**Problema detectado:** Los nombres de propiedad en el email de Airbnb no coincidían con los nombres guardados en Bitrix.

Airbnb manda: `Apartment in Palermo Soho for 3 | Palermo Palms`
Bitrix tiene: `Palermo Palms`

**Solución inicial:** Buscar por `UF_CRM_LISTING`. Si el listing está cargado exactamente como Airbnb lo escribe, funciona.

**Problema real:** No todas las propiedades tenían el listing cargado. Algunas tenían nombres parciales. Otras tenían el nombre truncado en el email.

**Solución de fallback:**
1. Crear el deal igual, en el pipeline Operaciones
2. Título: `WARNING SIN PROPIEDAD — [nombre] | [propiedad]`
3. Crear tarea vinculada al deal, asignada a operaciones
4. Deadline = fecha de check-in
5. Instrucciones: 3 pasos para vincular la propiedad correcta

**Decisión:** Nunca bloquear una reserva. Un deal sin propiedad vinculada se arregla en 10 segundos. Una reserva que nunca se creó está perdida.

---

## Fase 4 — Observabilidad y error handling

**Problema detectado:** Fallos silenciosos. Error en el workflow, nadie se enteraba.

**Caso concreto:** El token de Bitrix no tenía scope de tareas. El deal se creaba bien, pero la tarea de vinculación fallaba con `insufficient_scope`. El equipo operativo nunca sabía que había una reserva sin propiedad.

**Soluciones agregadas:**
- Nodo de captura de errores con contexto estructurado
- Notificación vía Bitrix IM (`im.notify.system.add`)
- Tarea de error con deadline 1 hora
- Ring buffer de errores (últimos 100)
- Log de auditoría por cada reserva procesada

---

## Fase 5 — Idempotencia y anti-duplicados

**Problema detectado:** Airbnb a veces manda el mismo email de confirmación dos veces. n8n también podía reprocesar emails si el IMAP poll traía mensajes ya vistos.

**Dos capas de defensa:**

1. **Bitrix idempotency:** Antes de crear, buscar deal por `UF_CRM_CONFIRMATION_CODE`. Si existe → update, si no → create.
2. **PostgreSQL dedup:** `UNIQUE CONSTRAINT` en `confirmation_code`. Upsert con contador de duplicados.

**¿Por qué dos capas?** La de Bitrix cubre reinicios de workflow. La de DB da persistencia y visibilidad sobre la frecuencia de re-delivery de emails.

---

## Fase 6 — Heartbeat monitoring

**Problema detectado:** Periodos sin reservas. ¿El sistema funciona? ¿El inbox está vacío? ¿La conexión IMAP se cayó?

- Schedule trigger cada 60 minutos
- Evalúa: última ejecución exitosa, total procesado, errores
- Solo alerta en horario laboral si pasaron >4 horas sin actividad
- Notifica a Bitrix IM con resumen del sistema

---

## Estado actual

| Capacidad | Estado |
|---|---|
| Clasificación de emails | Producción |
| Extracción de datos | Producción |
| Property matching | Producción |
| Fallback con tarea manual | Producción |
| Idempotencia en Bitrix | Producción |
| Anti-duplicados en DB | Producción |
| Audit logging | Producción |
| Error handling + alertas | Producción |
| Heartbeat monitoring | Producción |
| Fuzzy matching de propiedades | No implementado |
| Cancelaciones → stage update | No implementado |
| Tarea de limpieza automática | Pendiente |

---

## Retrospectiva de decisiones

| Decisión | Por qué | Trade-off |
|---|---|---|
| n8n sobre código custom | Debug visual, iteración rápida, conectores listos | Dependencia del motor de expresiones de n8n |
| Email sobre API Airbnb | Único canal viable para operadores independientes | Parsing frágil |
| Propiedades como contactos | Aprovechar arquitectura CRM existente | Semántica no estándar |
| PostgreSQL + Bitrix | Persistencia + cobertura mutua | Dependencia extra |
| Fallback sobre error | Cero reservas perdidas | Trabajo manual en casos sin match |

# Decisiones Técnicas

## Por qué n8n

**Contexto:** Había que conectar email → transformación → API REST. Las opciones eran Python custom, Zapier/Make, o n8n.

**Decisión:** n8n autogestionado.

**Razonamiento:**
- Conectores IMAP, HTTP, PostgreSQL listos para usar
- Debug visual: podés ejecutar nodos individualmente y ver el output de cada uno
- Código custom via Code Nodes cuando lo visual no alcanza
- Sin costo por ejecución (autogestionado)

**Problema encontrado:** El motor de expresiones de n8n tiene bugs con concatenaciones largas dentro de JSON de nodos HTTP. La sintaxis `={{ { "field": value } }}` rompe con strings complejos. Solución: construir payloads en nodos Code y dejar el HTTP Request con `={{ { "fields": $json.fields } }}`.

---

## Por qué email y no API de Airbnb

**Contexto:** Airbnb tiene API, pero solo la dan a channel managers oficiales (Hostaway, Guesty) que cobran $200–500/mes.

**Decisión:** Email como fuente de datos.

**Razonamiento:**
- Sin partnership ni aprobación
- Costo marginal cero por reserva
- El mismo approach funciona con Booking (distintos patrones de email)

**Trade-off:** Parsing de texto es frágil. Si Airbnb cambia el formato, hay que actualizar las regex. Mitigación: el clasificador separa tipos de email antes de parsear; el fallback captura errores de extracción.

---

## Por qué propiedades como contactos

**Contexto:** Bitrix24 tiene contactos (personas), empresas (compañías) y leads (prospectos). La práctica estándar es usar empresas para B2B.

**Decisión:** Propiedades como contactos con campos personalizados.

**Razonamiento:**
- Ya había 50+ propiedades cargadas como contactos
- Los deals se vinculan naturalmente a contactos
- Evitaba migrar todo el modelo de datos

**Trade-off:** Semántica no estándar. Un contacto puede ser propiedad, huésped, host o staff — diferenciados solo por campos custom. Requiere disciplina en el uso del CRM.

---

## Por qué PostgreSQL (además de Bitrix)

**Contexto:** n8n tiene `$getWorkflowStaticData` para persistencia en memoria.

**Decisión:** PostgreSQL como capa primaria de deduplicación.

**Razonamiento:**
- Static data se borra al re-importar el workflow
- PostgreSQL es consultable independientemente de n8n
- `ON CONFLICT` con `duplicate_count` da visibilidad de re-delivery

**Trade-off:** Dependencia extra de infraestructura. Mitigación: Supabase free tier alcanza para este volumen.

---

## Por qué fallback en lugar de reintentar

**Contexto:** Cuando falla el property matching.

**Decisión:** Crear deal inmediatamente con warning + tarea manual. Sin reintento.

**Razonamiento:**
- Las reservas tienen fecha de check-in — el tiempo importa
- Un reintento retrasa la intervención manual
- Un reintento exitoso parcial puede generar inconsistencia

**Trade-off:** Propiedades sin match requieren atención humana. Aceptable en el volumen actual.

---

## Por qué heartbeat (no métricas en tiempo real)

**Contexto:** ¿Cómo saber si el sistema dejó de funcionar?

**Decisión:** Health check cada 60 minutos con alertas en horario laboral.

**Razonamiento:**
- IMAP es event-driven: no hay actividad = puede ser normal
- Métricas en tiempo real agregan complejidad sin valor proporcional
- Horario laboral evita falsas alertas en la madrugada

**Trade-off:** Latencia de detección máxima de 60 minutos. Aceptable para automatización no crítica.

---

## Por qué dos capas de deduplicación

**Capa 1:** PostgreSQL UNIQUE constraint en `confirmation_code`
**Capa 2:** Bitrix `crm.deal.list` filtrado por `UF_CRM_CONFIRMATION_CODE`

**Razonamiento:**
- DB atrapa duplicados dentro de una misma ejecución de workflow
- Bitrix atrapa duplicados cuando la DB no está disponible
- Cada capa tiene modos de fallo independientes
- La capa Bitrix además permite idempotencia (update vs create)

**Caso borde:** A veces las capas discrepan (DB dice nuevo, Bitrix dice existe). Esto puede pasar si se creó un deal manualmente con el mismo código. La implementación actual usa Bitrix como fuente de verdad para la acción final.

---

## Por qué no usé AI/LLM para parsing

**Contexto:** El parsing con OpenAI/Claude es un patrón común para datos no estructurados.

**Decisión:** Parsing determinista con regex y escaneo de líneas.

**Razonamiento:**
- El formato del email de Airbnb es altamente estructurado
- Parsing determinista es debuggeable, testeable y gratis
- AI introduce latencia, costo y no-determinismo

**Trade-off:** Más código que mantener. Cambios de formato requieren actualizar regex manualmente.

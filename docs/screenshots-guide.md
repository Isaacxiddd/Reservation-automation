# Evolución del Workflow — Screenshots

Las capturas están en `images/evolution/` y siguen el orden en que fue cambiando la integración con Bitrix24.

---

### 01-inicial.png

Primera versión del workflow. Solo trigger de email, sin webhook. El nodo de Bitrix ya existía (Crear Deal de Reservación) pero sin filtro de tipo de email — cualquier correo podría haber creado un deal en Bitrix.

---

### 02-error-email.png

El trigger de email tenía credenciales sin configurar. El panel de n8n AI marcaba dos parámetros pendientes en el nodo de Bitrix: `pipeline_operaciones_id` y `stage_reservacion_entrante_id` — todavía no se sabía el `CATEGORY_ID` correcto del pipeline Operaciones.

---

### 03-error-inicial.png

Continuación del estado anterior. El nodo de email seguía bloqueado y los parámetros de Bitrix sin resolver.

---

### 04-error-webhook.png

El n8n AI generó un workflow paralelo en inglés como ejemplo. Tenía una estructura distinta para llamar a Bitrix — buscaba la propiedad de otra manera. Se descartó y se siguió con la versión en español.

---

### 05-intermedia.png

Los dos workflows visibles al mismo tiempo: el generado por el AI (inglés) y el real (español). El de arriba tenía su propio nodo de Bitrix que no servía. Iteración de confusión hasta decidir cuál seguir.

---

### 06-iteracion-confusa.png

Se ve la misma dualidad. El workflow del AI quedó descartado. A partir de acá se siguió solo con el propio.

---

### 07-reserva-bitrix.png

Primer deal creado en Bitrix. Apareció en el pipeline **Prospectos**, no en Operaciones. El `CATEGORY_ID` no estaba seteado correctamente. Se tuvo que consultar la API de Bitrix para encontrar que el pipeline Operaciones tenía `CATEGORY_ID = 1`.

---

### 08-test.png

Se agregó el nodo Filtrar Solo Reservas Nuevas entre Extraer Datos y Buscar Contacto. Todos los nodos en verde — ejecución exitosa completa. El deal ya se creaba en el pipeline correcto.

---

### 09-test-1.png

Misma ejecución exitosa, vista ampliada del flujo completo con el filtro funcionando.

---

### 10-test-2.png

Workflow completo con todas las ramas operativas. Todos los nodos en verde contra Bitrix.

---

### 11-mensaje-error.png

Estado final de esa sesión: rama false con "Mensaje de Error" funcionando cuando no matcheaba la propiedad. Workflow completo con ambas ramas operativas contra Bitrix.

---

## Resumen de la progresión

```
inicial → error email → error inicial → error webhook → intermedia
→ iteración confusa → primer deal en Bitrix (pipeline incorrecto)
→ filtro agregado → todo verde → mensaje de error (fallback listo)
```

La línea general: cualquier email → Bitrix pipeline equivocado → Bitrix pipeline correcto → con filtro de tipo de email → con manejo de errores.

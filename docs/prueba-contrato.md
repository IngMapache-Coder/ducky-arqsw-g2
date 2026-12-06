# Prueba del contrato (Fase 2)

## Tarea planteada al agente

Un usuario envía una transferencia de dinero a otra persona. A mitad del proceso
pierde la conexión a internet y no recibe respuesta: no sabe si la transferencia
se procesó o no. Cuando recupera conexión, la app reintenta enviar la misma
transferencia.

Se le pidió al agente (en una conversación nueva, sin más contexto que el
`openapi.yaml`): la secuencia exacta de peticiones HTTP para manejar el caso, y
al final una lista explícita de las suposiciones que tuvo que hacer.

## Respuesta del agente (resumen)

El agente propuso: generar y guardar localmente la `Idempotency-Key` antes del
primer `POST /transferencias`; al perderse la respuesta, reintentar el mismo
`POST` con la misma clave y el mismo body (no `GET /transferencias/{id}`,
porque la app nunca llegó a conocer el `transaccionId`); e interpretar la
respuesta del reintento según cada código de estado ya definido en el contrato
(201 con `Idempotent-Replayed: true`, 503 `RESULTADO_INCIERTO`, 422/403/404/400
como rechazo ya conocido, 409 solo si el reintento no fue idéntico).

De esa respuesta, el agente listó 10 suposiciones. Tres de ellas señalan vacíos
reales del contrato (la tabla de abajo); el resto eran decisiones razonables de
implementación del cliente (manejo de token, timeout local, versión de UUID,
etc.) que no requieren cambios en el OpenAPI.

## Suposiciones → cambios aplicados

| # | Suposición del agente | Qué faltaba en el contrato | Cambio aplicado |
|---|---|---|---|
| 1 | Si llega un `201` con `estado: EN_PROCESO`, lo trata como no definitivo, pero no está seguro si ese caso puede ocurrir o es solo un artefacto del ejemplo | El contrato se contradice: dice que una petición en proceso "espera su resultado" antes de responder, pero el ejemplo del 201 muestra `EN_PROCESO` | Se aclaró en la descripción de `POST /transferencias` que el `201` **nunca** devuelve `EN_PROCESO` (ese estado solo aparece en `GET /transferencias/{id}`); se eliminó el ejemplo `enProceso` del 201 |
| 2 | Asumió que el reintento debe reenviar `concepto` idéntico "por prudencia", aunque el contrato no lo exige para ese campo | La regla de `409 CLAVE_REUTILIZADA` no dice qué campos definen "la misma transferencia" | Se especificó explícitamente que la clave de colisión es `(Idempotency-Key, celularDestino, monto)`; `concepto` no participa en la comparación y puede variar entre reintentos sin generar `409` |
| 3 | Asumió "una política de reintento razonable" del lado de la app, sin que el contrato diga cuántas veces ni con qué espera reintentar fuera de `Retry-After` | No hay guía de reintento para el caso de corte total de conexión (sin respuesta, sin `Retry-After`) | Se agregó una nota en la descripción de `POST /transferencias` recomendando backoff exponencial con un máximo razonable (p. ej. hasta 3 reintentos / 30s) antes de que la app escale el error al usuario |

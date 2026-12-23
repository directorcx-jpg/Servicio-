# Ingesta automática de encuestas de satisfacción

> Spec funcional · CRM CETA Armotor · 22/12/2026 · Estado: Aprobada (decisiones de Pablo del 22/12/2026)

## 1. Overview
Las encuestas de satisfacción (posventa y comercial) que hoy se preparan en
una hoja de Google llegan solas al CRM, una vez al día, como casos internos
"Encuesta Armotor". Cada caso queda asignado a un asesor del call center con
el enlace de la encuesta en la nota, listo para llamar al cliente. Se evita
radicarlas a mano y se evita que una misma encuesta entre dos veces.

## 2. Usuarios Objetivo
- **asesor_cc:** recibe los casos en su panel de Casos internos y los tipifica
  como hoy (satisfecho, insatisfecho, no contesta…). Hacen tanto las de
  posventa como las comerciales.
- **coordinador / administrador / analista:** ven los casos como cualquier
  caso interno y pueden reasignarlos.
- **asesor_digital:** no recibe encuestas (no participa en la rotación).
- Volumen: hasta 32 encuestas al día (8 por asesor, 4 asesores), en un solo
  envío diario desde la hoja.

## 3. Contexto del Problema
Hoy alguien radica cada encuesta a mano en el CRM (motivo "Encuesta Armotor"
o "Encuesta marca"). Con 30 encuestas diarias eso es tiempo perdido, se
cometen errores de placa o sede, y si se carga dos veces el mismo listado
quedan casos repetidos. Con la ingesta automática la hoja manda el lote y el
CRM se encarga del resto.

## 4. Alcance
**Incluye:**
- Recibir un lote de hasta 32 encuestas desde un Apps Script de Google Sheets,
  protegido con un token secreto.
- Por cada encuesta nueva: buscar el vehículo por placa, si no, el cliente por
  teléfono; crear solo lo que no exista. Si la placa ya tiene otro dueño, no se
  cambia: la diferencia queda anotada en la nota.
- Crear el caso interno pendiente, motivo "Encuesta Armotor", con nota
  "📋 ENCUESTA ARMOTOR — placa · sede · campaña · Abrir encuesta: enlace".
- Asignar con las mismas reglas de las encuestas de hoy: si la placa tuvo un
  caso en los últimos 10 días, al mismo asesor; si no, rotación de la Cola B.
- No duplicar: cada encuesta se reconoce por su identificador de registro; si
  la placa ya tiene una encuesta pendiente, no se crea otra y se devuelve el
  caso existente marcado como duplicada.
- Responder por cada registro: caso creado, duplicada o error.

**No incluye:**
- Ningún cambio de pantallas del CRM, ni resultados nuevos de tipificación.
- Avisos al chat de la sede (igual que los no-ingresos).
- Cambios a la Cola A, al agendamiento, a la ingesta de no-ingresos o de leads.
- El Apps Script de la hoja (lo construye el equipo de encuestas con el
  formato que se entrega).

## 5. Comportamiento Esperado
**Flujo principal**
1. Una vez al día el Apps Script envía el lote de encuestas del día.
2. Por cada encuesta nueva el CRM crea el caso y responde con su número.
3. La hoja marca cada fila como "cargada" con ese número.
4. El asesor abre Casos internos y ve el caso "Encuesta Armotor" pendiente,
   con "Radicado por: Encuestas (automático)" y el enlace a la encuesta.
5. Llama al cliente, abre el enlace y tipifica con los resultados de encuesta
   de siempre.

**Flujos alternos**
- Reenvío del mismo lote (falló la carga anterior): las encuestas ya cargadas
  responden "duplicada" con su caso, sin crear nada nuevo.
- La placa ya tiene una encuesta pendiente de otro registro: no se crea otra;
  responde duplicada con el caso existente.
- La placa tuvo un caso con un asesor en los últimos 10 días: va a ese asesor.
- Placa y cliente nuevos: se crean con los datos del registro.

**Criterio de éxito:** con 3 registros de prueba se crean 3 casos visibles en
Casos internos, un reenvío no crea ninguno nuevo, la Cola A queda idéntica y
los registros de prueba se borran al terminar.

## 6. Posibles Errores y Mitigación
| Situación | Qué ve el usuario | Mitigación |
|---|---|---|
| Token ausente o incorrecto | La hoja recibe "no autorizado" | No se procesa nada |
| Falla al crear un caso | Esa fila vuelve con error; las demás se cargan | La reserva se libera para que el próximo envío la reintente |
| Registro sin placa, id o sede no reconocible | Esa fila vuelve con error explicado | No se crea nada para esa fila |
| Reenvío o encuesta ya pendiente | Fila marcada como duplicada con su caso | Candado único por identificador + revisión de pendientes por placa |
| Lote de más de 32 | Rechazo del lote completo | La hoja debe partir el envío |
| No hay asesores activos | Fila con error de rotación | Se reintenta en el siguiente envío |

> Nota técnica: función `ingestar-encuestas` (verify_jwt desactivado, token
> Bearer en el código como `ingestar-no-ingresos`), tabla
> `encuestas_ingestadas` (id_registro único), gestiones con origen `interno`,
> cola B, `siguiente_asesor_rotacion('B')` (solo toca la fila B de
> `colas_rotacion`). No se agrega el valor `encuesta` al enum porque las
> encuestas actuales ya usan `interno` y el panel solo lista esos orígenes.

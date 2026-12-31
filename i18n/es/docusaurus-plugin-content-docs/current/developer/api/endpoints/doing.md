---
title: "Endpoints de Doing"
description: "Referencia de endpoints de la API de Doing: planes de servicio, asignaciones de voluntarios, tareas, flujos de trabajo y pantallas de señalización, con rutas, autenticación y permisos."
---

# Endpoints de Doing

<div class="article-intro">

El módulo Doing gestiona la planificación de servicios, la programación de voluntarios, las tareas, los flujos de trabajo y las pantallas de señalización. Ofrece herramientas para crear planes de servicio con horarios y posiciones, asignar voluntarios, administrar fechas de no disponibilidad y preferencias de programación, armar los elementos del orden del servicio y conectarse con proveedores de contenido externos. Los flujos de trabajo mueven tarjetas por pasos ordenados, con disparadores, condiciones y acciones de paso que automatizan el seguimiento. Los endpoints de pantallas programan listas de reproducción, tipos de plan y carpetas de proveedores en grupos de pantallas de señalización.

</div>

**Ruta base:** `/doing`

En la columna Permiso, **Ministry edit** significa que quien llama tiene Plans.Edit o es líder del ministerio (el grupo al que pertenece un plan o un tipo de plan, marcado como `ministry`), y **Plan edit** significa la misma comprobación contra el ministerio que es dueño del plan. Quien no cumple una comprobación indicada recibe un 401.

## Planes

Ruta base: `/doing/plans`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera todos los planes de la iglesia |
| GET | `/:id` | JWT | — | Obtiene un plan por ID |
| GET | `/ids?ids=` | JWT | — | Obtiene varios planes por IDs separados por comas |
| GET | `/types/:planTypeId` | JWT | — | Obtiene los planes de un tipo de plan |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Panorama de servicio de los planes con un `serviceDate` en el rango, limitado opcionalmente a un ministerio o un tipo de plan. Una fila por posición y voluntario asignado: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, ordenadas por categoría, posición y fecha. Solo se incluyen las asignaciones Accepted y Unconfirmed; una posición sin ninguna devuelve igualmente una fila con los campos de asignación vacíos. `startDate` y `endDate` son obligatorios |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Vista previa de los mensajes **Text Volunteers** del panorama de servicio: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` para los voluntarios asignados en el rango (uno por persona; se omiten quienes no quieren recibir mensajes y los números faltantes; los números compartidos se deduplican; máximo 200) |
| GET | `/presenter` | JWT | — | Obtiene los planes de los próximos 7 días (vista del presentador) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Flujos de trabajo activos de confirmación de asignaciones de servicio (`workflowType = "assignmentConfirmation"`) que un plan puede seleccionar: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Obtiene el plan actual de un tipo de plan |
| GET | `/public/signup/:churchId` | Public | — | Planes abiertos para la inscripción propia, los más próximos primero, cada uno con sus posiciones de inscripción propia (ordenadas por `categoryName` y luego por `name`, más `filledCount` de las asignaciones Accepted y Unconfirmed) y sus horarios. No incluye nombres de voluntarios. Cuando la configuración de la iglesia `volunteerSignupNextOnly` es `"true"`, solo se devuelve el primer plan de cada tipo de plan. Cada `plan` incluye un `signupDeadline` calculado (instante ISO, o `null`): `signupDeadlineHours` antes del primer horario de tipo `service` del plan (cualquier horario con hora si no hay horario de servicio; las 9:00 en la zona horaria de la iglesia en `serviceDate` si el plan no tiene horarios) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` para las posiciones de inscripción propia del plan (nombres visibles de las personas con asignaciones Accepted y Unconfirmed). Devuelve `[]` salvo que el `showVolunteerNames` del plan esté activado |
| POST | `/` | JWT | Ministry edit | Crea o actualiza planes (acepta un objeto o un arreglo). Establezca `confirmationWorkflowId` para incluir el plan en un flujo de confirmación de servicio, o `null` para excluirlo en las solicitudes futuras. Envíe `signupDeadlineHours: null` para borrar un plazo; si omite el campo, se conserva el valor guardado |
| POST | `/copy/:id` | JWT | Ministry edit | Copia un plan con sus posiciones, horarios, asignaciones y elementos del orden del servicio. El cuerpo incluye `ministryId`, `serviceDate`, `copyMode` ("none", "positions", "all") y `copyServiceOrder` (booleano). Sin `targetPlanId` se crea un plan nuevo, y `notes`, `signupDeadlineHours`, `showVolunteerNames` y `autoReplaceOnDecline` se heredan del plan de origen salvo que el cuerpo los indique. Con `targetPlanId`, la copia llena ese plan existente (quien llama debe poder editarlo). La opción **Repeat weekly** de B1Admin llama a esto una vez por semana, copiando cada vez desde el plan creado la semana anterior |
| POST | `/notifyRange` | JWT | Ministry edit | Envía a cada voluntario asignado en un rango de fechas una notificación del calendario de servicio, por correo como resumen de sus asignaciones (plan, fecha y posiciones). Cuerpo: `{ startDate, endDate, ministryId, planTypeId? }`; los tres primeros son obligatorios (400). Abarca las asignaciones Accepted y Unconfirmed, un mensaje por persona, con un máximo de 200 personas. Devuelve `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Envía un mensaje de texto a cada voluntario asignado en un rango de fechas a través del proveedor de mensajería de la iglesia. Cuerpo: `{ startDate, endDate, ministryId, planTypeId?, message }` (mensaje de hasta 1600 caracteres; los campos de combinación se resuelven para cada destinatario). Devuelve los recuentos de la vista previa más `recipientCount`, `successCount`, `failCount`, y `error` (`no_provider` o `insufficient_credits`) cuando el envío se detiene antes de tiempo |
| POST | `/:id/issueRequests` | JWT | Plan edit | Emite las nuevas asignaciones Unconfirmed del plan que aún no han sido notificadas, a través de su flujo de confirmación: marca cada una como notificada e inicia una tarjeta de flujo de trabajo por asignación. Cuerpo vacío; devuelve `{ issued }`. Falla salvo que el plan esté publicado (no `prepared`), tenga un `confirmationWorkflowId` activo con al menos un paso, y su plazo de respuesta no haya pasado |
| POST | `/:id/sendRequests` | JWT | Plan edit | Notifica a todas las personas de un plan publicado que aún no han sido invitadas, con una notificación por persona que enumera todas sus posiciones. Se ignora el cuerpo, y se omiten las personas que declinaron. Devuelve `{ sent, failed, unsaved }`. `400` cuando el plan es provisional o usa un flujo de confirmación (usa `/:id/issueRequests`); `404` cuando no existe el plan |
| POST | `/autofill/:id` | JWT | Plan edit | Completa automáticamente las asignaciones de voluntarios de un plan. Cuerpo: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Deshace el autocompletado más reciente del plan: elimina las asignaciones que esa ejecución creó y que siguen Unconfirmed, y borra el `lastAutofillRunId` del plan. Devuelve `{ removed }` (0 cuando no hay ninguna ejecución que deshacer) |
| DELETE | `/:id` | JWT | Plan edit | Elimina un plan y todos sus horarios, asignaciones, posiciones y elementos relacionados |

### Ejemplo: copiar un plan

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Tipos de plan

Ruta base: `/doing/planTypes`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera todos los tipos de plan |
| GET | `/:id` | JWT | — | Obtiene un tipo de plan por ID |
| GET | `/ids?ids=` | JWT | — | Obtiene varios tipos de plan por IDs separados por comas |
| GET | `/ministryId/:ministryId` | JWT | — | Obtiene los tipos de plan de un ministerio |
| POST | `/` | JWT | Ministry edit | Crea o actualiza tipos de plan. Mover un tipo de plan a otro ministerio requiere Ministry edit en ambos |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Guarda el recorte de lección del tipo de plan: las partes de una lección que un plan personalizado conservó en su orden del servicio, aplicadas de nuevo a las lecciones programadas en este tipo de plan. Cuerpo: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` debe ser un plan vinculado a una lección de este tipo de plan cuyo orden del servicio aún tenga elementos de lección (400 en caso contrario). Con `preview: true` no se guarda nada y el resultado es `{ keep, upcoming: [{ planId, name, serviceDate }] }`, las lecciones próximas a las que aplicaría el recorte. De lo contrario devuelve `{ keep, applied }`; `applyUpcoming: true` vuelve a recortar esas lecciones próximas, reemplazando su orden del servicio, y las enumera en `applied` como `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Borra el recorte de lección guardado del tipo de plan |
| DELETE | `/:id` | JWT | Ministry edit | Elimina un tipo de plan |

## Plantillas de plan

Ruta base: `/doing/plantemplates`

Instantáneas reutilizables de un plan, guardadas por ministerio. `data` es una cadena JSON que contiene `{ notes, items, positions }`: las notas del plan, los elementos del orden del servicio y las posiciones.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Enumera las plantillas de plan de un ministerio, ordenadas por nombre |
| GET | `/:id` | JWT | Ministry edit | Obtiene una plantilla de plan por ID (404 si no se encuentra) |
| POST | `/` | JWT | Ministry edit | Crea o actualiza plantillas de plan (por lote). Campos: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Guarda un plan como plantilla: captura las notas, los elementos del orden del servicio y las posiciones del plan en `data`. Cuerpo: `{ name, ministryId }` para crear una plantilla, o `{ id }` para actualizar la instantánea de una plantilla existente (se conservan su nombre y su ministerio salvo que se indiquen; quien llama necesita Edición del ministerio sobre esa plantilla; 404 si no se encuentra) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Aplica una plantilla a planes. Cuerpo: `{ planIds, serviceOrder?, positions? }`. Las notas de la plantilla, si las tiene, reemplazan las notas de cada plan. `serviceOrder` (por defecto true) reemplaza los elementos del orden del servicio del plan; `positions` (por defecto false) reemplaza sus posiciones y elimina sus asignaciones existentes. Devuelve `{ applied }`, el número de planes; 404 si no se encuentra la plantilla |
| DELETE | `/:id` | JWT | Ministry edit | Elimina una plantilla de plan (404 si no se encuentra) |

## Elementos del plan

Ruta base: `/doing/planItems`

Administra los elementos del orden del servicio (encabezados, secciones, canciones, etc.) organizados en una estructura de árbol padre-hijo.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un elemento del plan por ID |
| GET | `/ids?ids=` | JWT | — | Obtiene varios elementos del plan por IDs separados por comas |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Elementos de canción (`itemType` `song` o `arrangementKey`, con un `relatedId`) en planes cuyo `serviceDate` cae en el rango, del más antiguo al más reciente: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Ambas fechas son obligatorias, en formato `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Obtiene todos los elementos del plan (devuelve una estructura de árbol) |
| GET | `/presenter/:churchId/:planId` | Public | — | Obtiene los elementos del plan para la vista del presentador (devuelve una estructura de árbol) |
| POST | `/` | JWT | Plan edit | Crea o actualiza elementos del plan |
| POST | `/sort` | JWT | Plan edit | Actualiza el orden de un elemento del plan (reordena a sus hermanos) |
| DELETE | `/:id` | JWT | Plan edit | Elimina un elemento del plan |

## Horarios de elementos del plan

Ruta base: `/doing/planItemTimes`

Registros por horario de servicio para los elementos del orden del servicio. Cada uno vincula un elemento del plan (`planItemId`) con uno de los horarios del plan (`timeId`), con una marca `excluded` (el elemento se omite en ese horario de servicio) y un `positionId` opcional.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/plan/:planId` | JWT | — | Obtiene los registros de cada elemento de un plan |
| GET | `/planItem/:planItemId` | JWT | — | Obtiene los registros de un elemento del plan |
| POST | `/` | JWT | Plan edit | Crea o actualiza horarios de elementos del plan (por lote). Campos: `planItemId`, `timeId`, `excluded`, `positionId`. Devuelve 401 cuando un `planItemId` no existe |
| DELETE | `/:id` | JWT | Plan edit | Elimina un horario de elemento del plan |

## Feed del plan

Ruta base: `/doing/planFeed`

Proporciona feeds de elementos del plan para el presentador. Si no existen elementos del plan, se llena automáticamente a partir del feed de la sede de Lessons.church usando el `contentId` del plan.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Obtiene el feed del plan para el presentador (se llena automáticamente desde el feed de la sede si está vacío) |
| GET | `/signage/:planTypeId` | Public | — | Feed de señalización del plan actual de un tipo de plan (el primer plan con fecha de ayer o posterior): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. Los mensajes provienen de los elementos del orden del servicio del plan, o del feed de la sede de Lessons.church vinculado cuando el plan no tiene ninguno. Devuelve `{ messages: [] }` cuando el tipo de plan no tiene un plan actual |

## Posiciones

Ruta base: `/doing/positions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una posición por ID |
| GET | `/ids?ids=` | JWT | — | Obtiene varias posiciones por IDs separados por comas |
| GET | `/plan/ids?planIds=` | JWT | — | Obtiene las posiciones de varios planes por IDs de plan separados por comas |
| GET | `/plan/:planId` | JWT | — | Obtiene todas las posiciones de un plan |
| POST | `/` | JWT | Plan edit | Crea o actualiza posiciones |
| DELETE | `/:id` | JWT | Plan edit | Elimina una posición |

## Horarios

Ruta base: `/doing/times`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | Enumera los horarios de la iglesia. Con `startDate` y `endDate` (marcas de tiempo ISO, ambas o ninguna), solo los horarios que se superponen con ese rango; `400` cuando falta alguna o no es una fecha |
| GET | `/:id` | JWT | — | Obtiene un horario por ID |
| GET | `/plans?planIds=` | JWT | — | Obtiene los horarios de varios planes por IDs de plan separados por comas |
| GET | `/plan/:planId` | JWT | — | Obtiene todos los horarios de un plan |
| POST | `/` | JWT | Plan edit | Crea o actualiza horarios |
| DELETE | `/:id` | JWT | Plan edit | Elimina un horario |

## Actuar por un hijo {#acting-for-a-child}

El Head o Spouse de un hogar puede trabajar con los registros de servicio de los hijos del hogar mientras inicia sesión como él mismo. Un hijo es alguien con el rol Child que no se sabe que tiene 18 años o más; un Head o Spouse que se sabe que tiene menos de 18 no califica. La regla es `HouseholdRole` en `Api/src/shared/helpers/`, aplicada mediante `HouseholdAccess`.

- **Listas**: agregue `?personId=` con el id del hijo a `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (solo las tareas asignadas al hijo) o `/doing/tasks/cards/my`. `401` cuando quien llama no puede actuar por esa persona.
- **Cambios**: aceptar o rechazar una asignación, guardar o eliminar fechas no disponibles y preferencias de programación (envíe el `personId` del hijo), y `POST /doing/tasks/:id/complete` sobre una tarjeta asignada al hijo.

Las apps conectadas y las claves de API actúan solo para su dueño, así que se rechazan para un hijo.

## Asignaciones

Ruta base: `/doing/assignments`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/my` | JWT | — | Obtiene las asignaciones del usuario actual |
| GET | `/my/upcoming` | JWT | — | Hasta 20 asignaciones del usuario actual en planes con fecha desde ayer en adelante (se omiten los planes en borrador o `prepared`), las más próximas primero: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Alimenta la vista previa de servicio de la página de inicio del miembro |
| GET | `/my/calendar` | JWT | — | Credenciales del feed del calendario personal de servicio del usuario actual: `{ churchId, personId, token }`. Pase los tres como cadena de consulta de `GET /public/calendar` para construir un enlace de suscripción. 400 cuando el inicio de sesión no tiene una persona vinculada |
| GET | `/monthCounts?date=` | JWT | — | Número de asignaciones no rechazadas que tiene cada persona en planes del mes calendario de `date` (por defecto, el mes actual): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Contexto para elegir un voluntario para una posición, que abarca a los miembros del grupo de la posición: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` indica cuándo sirvió por última vez cada persona antes de la fecha de este plan; `sameDay` indica qué más sirve ese día. Ambos están vacíos cuando la posición no tiene grupo o el plan no tiene fecha |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | Feed de iCalendar (`text/calendar`) de las asignaciones Accepted de una persona en planes publicados con fecha desde hace 60 días en adelante (hasta 500). Un evento por horario de servicio que aplica al equipo de la posición, o bien por horario de tipo `service`; un plan sin horarios utilizables se convierte en un evento de todo el día. El `token` de `GET /my/calendar` es la credencial y debe coincidir con la iglesia y la persona (401 en caso contrario) |
| GET | `/public/respond?token=` | Public | — | Página HTML de confirmación detrás de los enlaces Accept y Decline de los correos de solicitud de servicio. Muestra un botón de confirmación (y, en el caso de rechazar, un campo opcional para el motivo); no cambia nada hasta que se envía el formulario. El `token` firmado y con vencimiento es la credencial: 400 cuando no es válido o ha vencido, o cuando la solicitud ha cambiado desde entonces (otra persona, posición, plan o fecha, o el plan volvió a borrador); 404 cuando la asignación ya no existe |
| GET | `/:id` | JWT | — | Obtiene una asignación por ID |
| GET | `/plan/ids?planIds=` | JWT | — | Obtiene las asignaciones de varios planes por IDs de plan separados por comas |
| GET | `/plan/:planId` | JWT | — | Obtiene todas las asignaciones de un plan |
| POST | `/` | JWT | Plan edit | Crea o actualiza asignaciones (el estado predeterminado es "Unconfirmed") |
| POST | `/accept/:id` | JWT | — | Acepta una asignación (debe ser la persona asignada o [su padre o madre](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Rechaza una asignación (debe ser la persona asignada o [su padre o madre](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Emite un nuevo token de calendario para el usuario actual, lo que deja de funcionar en cada enlace emitido antes. Devuelve `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Aplica la respuesta que lleva el token: establece la asignación como Accepted o Declined, notifica a los líderes del ministerio y, en un rechazo, guarda el campo opcional de formulario `reason` (hasta 255 caracteres) y llena la posición con un reemplazo cuando el plan tiene `autoReplaceOnDecline`. Devuelve una página HTML; las mismas reglas de token y errores que el GET |
| POST | `/signup` | JWT | — | Inscripción propia a una posición. Cuerpo: `{ positionId }`. La posición debe permitir la inscripción propia y tener lugar; crea una asignación Accepted. Se rechaza con "Signup deadline has passed" una vez que pasó el plazo de inscripción del plan (contado hacia atrás desde su primer horario de servicio, como se indicó antes) |
| DELETE | `/signup/:id` | JWT | — | Retire su propia inscripción. Se rechaza con "Removal deadline has passed" después del plazo de inscripción del plan |
| DELETE | `/:id` | JWT | Plan edit | Elimina una asignación |

### Ejemplo: aceptar una asignación

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Fechas de no disponibilidad

Ruta base: `/doing/blockoutDates`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una fecha de no disponibilidad por ID |
| GET | `/ids?ids=` | JWT | — | Obtiene varias fechas de no disponibilidad por IDs separados por comas |
| GET | `/my` | JWT | — | Obtiene las fechas de no disponibilidad del usuario actual |
| GET | `/upcoming` | JWT | — | Obtiene todas las fechas de no disponibilidad próximas de la iglesia |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Crea o actualiza fechas de no disponibilidad (si no se envía, personId toma por defecto el usuario actual) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Elimina una fecha de no disponibilidad |

## Preferencias de programación

Ruta base: `/doing/schedulingPreferences`

Un registro por persona, que lee el autocompletado de planes: `maxPerMonth` (las personas que ya alcanzaron su máximo en el mes calendario del plan se omiten), `preferredTimes` (nombres de horarios de servicio o horas como `9:00` separados por comas; una persona cuyas preferencias no coinciden con ningún horario del plan se elige después de las demás) y `householdScheduling` (`none`, `together` o `apart`: si el autocompletado programa a la persona el mismo día que a otros miembros de su hogar).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/my` | JWT | — | Obtiene la preferencia de programación del usuario actual |
| GET | `/people?ids=` | JWT | — | Obtiene las preferencias de varias personas por IDs de persona separados por comas (`[]` sin `ids`) |
| GET | `/:id` | JWT | — | Obtiene una preferencia de programación por ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Crea o actualiza preferencias de programación (por lote). `personId` toma por defecto el usuario actual. Una persona tiene un solo registro, así que al guardar se actualiza el existente |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Elimina una preferencia de programación |

## Tareas {#tasks}

Ruta base: `/doing/tasks`

Una tarea con `workflowId` es una tarjeta de flujo de trabajo (consulte [Flujos de trabajo](#workflows)). Las tarjetas se agregan a mano con `/addToWorkflow` y se modifican con las acciones `/bulk/...` y `/:id/...` de tarjetas que aparecen más abajo. Las acciones de tarjeta desde `/:id/moveStep` hasta `/:id/snooze` devuelven la tarjeta actualizada, 404 cuando la tarjeta no existe y 401 cuando quien llama no puede editarla.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Obtiene las tareas abiertas del usuario actual |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Obtiene una tarea por ID |
| GET | `/:id/contact` | JWT | Can view the card | Información de contacto de la persona a la que se refiere una tarjeta de flujo de trabajo: `{ personId, displayName, mobilePhone, email }`. Permite que quien llama asignado sin acceso a Personas contacte a la persona |
| GET | `/open` | JWT | Tasks.View | Cada tarea abierta de la iglesia que no es una tarjeta de flujo de trabajo, por `taskNumber` |
| GET | `/closed` | JWT | — | Obtiene las tareas cerradas del usuario actual |
| GET | `/timeline?taskIds=` | JWT | — | Obtiene los datos de línea de tiempo de tareas por IDs de tarea separados por comas |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Obtiene la tarea de actualización del directorio de una persona |
| GET | `/person/:personId` | JWT | Tasks.View | Cada tarea y tarjeta de flujo de trabajo sobre una persona, abiertas y cerradas, de la más reciente a la más antigua |
| GET | `/cards/my` | JWT | — | Tarjetas de flujo de trabajo abiertas asignadas al usuario actual, ordenadas por `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Todo lo que necesita un tablero de flujo de trabajo en una sola llamada: `{ workflow, steps, cards, routes, actions }`. `steps` están en orden de `sort`, `cards` son las tarjetas abiertas del flujo (por `sort` y luego `taskNumber`), y `routes` y `actions` son todas las rutas y acciones de paso del flujo |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Crea o actualiza tareas. Añada `?type=directoryUpdate` para gestionar tareas de actualización del directorio (sube fotos automáticamente). Sin Tasks.Edit, una solicitud `directoryUpdate` solo puede crear una tarea (un `id` devuelve 401), sobre quien llama o sobre un miembro del hogar con el rol Child cuando quien llama es el Head o Spouse de ese hogar (401 en caso contrario; una fecha de nacimiento registrada no debe mostrar que el niño tiene 18 años o más, ni que quien llama es menor de 18). Una solicitud `accountDeletion` siempre se presenta sobre quien llama. Una tarea con `workflowId` o `stepId` se rechaza (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Adjunta la conversación de notas a una tarjeta. Cuerpo: `{ conversationId }`. Gana la primera conversación adjuntada; las llamadas posteriores devuelven la tarjeta sin cambios |
| POST | `/loadForGroups` | JWT | Tasks.View | Carga tareas de grupos específicos. Cuerpo: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Resuelve la solicitud de eliminación de cuenta de un miembro (una tarea con `taskType` `accountDeletion`). Cuerpo: `{ outcome, reason? }`, donde `outcome` es `approved` o `rejected`. Aprobar anonimiza a la persona y elimina su inicio de sesión; rechazar requiere un `reason` de al menos 10 caracteres. En ambos casos la tarea se cierra y se informa a quien la solicitó. 404 cuando la tarea no es una solicitud de eliminación; 400 cuando ya está cerrada o el cuerpo no es válido |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Agrega un sujeto a un flujo de trabajo como tarjeta. Cuerpo: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` por defecto es `person`). La tarjeta empieza en `stepId`, o en el primer paso del flujo, y se ejecutan las acciones de ese paso y sus rutas `onEnter`. Un sujeto que ya tiene una tarjeta abierta en el flujo recibe esa tarjeta en lugar de una segunda. Devuelve la tarjeta (`{}` cuando el flujo no tiene pasos); 400 para un flujo de confirmación de servicio, cuyas tarjetas se emiten desde un plan |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Agrega varias personas a un flujo de trabajo. Cuerpo: `{ workflowId, stepId?, people: [{ id, label }] }`. Las personas que ya tienen una tarjeta abierta en el flujo se omiten. Devuelve las tarjetas creadas; 400 para un flujo de confirmación de servicio |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Mueve varias tarjetas a un paso, como lo hace `/:id/moveStep`. Cuerpo: `{ ids, stepId }`. Devuelve `{ updated, skipped }` (arreglos de ids); una tarjeta se omite cuando no existe, quien llama no puede editarla, o `stepId` no está en su flujo |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Completa varias tarjetas sin una ruta de resultado, como lo hace `/:id/complete`. Cuerpo: `{ ids }`. Devuelve `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Reasigna varias tarjetas. Cuerpo: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Devuelve `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Pospone varias tarjetas. Cuerpo: `{ ids, days }` o `{ ids, until }`, como en `/:id/snooze`. Devuelve `{ updated, skipped }`; con una fecha de posposición no válida, cada id se devuelve en `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Mueve una tarjeta a otro paso de su flujo. Cuerpo: `{ stepId }` (400 cuando el paso no está en el flujo de la tarjeta). Es un movimiento manual: las acciones del paso y sus rutas `onEnter` no se ejecutan, pero sí se aplican su fecha límite y, para una tarjeta sin asignar, su asignado predeterminado |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Mueve manualmente una tarjeta al siguiente paso en orden de `sort`. La tarjeta se devuelve sin cambios cuando no hay un paso siguiente |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Mueve manualmente una tarjeta al paso anterior. La tarjeta se devuelve sin cambios cuando no hay un paso anterior |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Completa el paso actual de una tarjeta. Cuerpo: `{ routeId? }`. Con el id de una ruta del paso actual de la tarjeta, la tarjeta la sigue: al `targetStepId` de la ruta (ejecutando las acciones y las rutas `onEnter` de ese paso), o, para un `targetWorkflowId`, la tarjeta se cierra y se inicia una nueva tarjeta para el mismo sujeto en ese flujo. Sin ruta, o con una ruta sin destino, la tarjeta se cierra. Una tarjeta de confirmación de servicio no se cierra de esta forma: permanece abierta, pospuesta hasta el plazo de respuesta, hasta que el voluntario responde |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Cierra una tarjeta sin ejecutar rutas ni acciones, y registra `Removed` en su historial. Úselo para quitar una tarjeta de un tablero; `DELETE /:id` rechaza las tarjetas de flujo de trabajo |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Reasigna una tarjeta. Cuerpo: `{ assignedToType, assignedToId, assignedToLabel }`. El cambio queda registrado en el historial de la tarjeta, y a una persona recién asignada se le notifica salvo que se haya asignado la tarjeta a sí misma |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Fija o desfija la asignación de una tarjeta. Cuerpo: `{ pinned }` (por defecto true). Mientras está fijada, el asignado predeterminado de un paso no se aplica cuando la tarjeta entra en él |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Pospone una tarjeta. Cuerpo: `{ days }` (un número positivo) o `{ until }` (una fecha y hora futura, que se usa cuando se envían ambos); 400 `Invalid snooze date` en caso contrario. Establece `snoozedUntil`, y a la persona asignada se le notifica cuando termina la posposición |
| DELETE | `/:id` | JWT | Tasks.Edit | Elimina de forma permanente una tarea simple (404 si no se encuentra). Las tarjetas de flujo de trabajo y las solicitudes de eliminación de cuenta se rechazan con 400: cierre una tarjeta con `POST /:id/remove`, y resuelva una solicitud de eliminación con `POST /:id/accountDeletionDecision` |

## Flujos de trabajo {#workflows}

Ruta base: `/doing/workflows`

Los flujos de trabajo reemplazaron a las automatizaciones anteriores: los endpoints `/doing/automations` y `/doing/actions` ya no existen, y una automatización programada ahora es un disparador de flujo de trabajo de tipo `schedule`. Las piezas encajan así:

- Un **flujo de trabajo** es un tablero formado por **pasos** ordenados (sus columnas). Los flujos de trabajo pueden archivarse bajo una **categoría de flujo de trabajo**.
- Una **tarjeta** es una tarea con `workflowId` y `stepId`, sobre un sujeto (normalmente una persona, en `associatedWithType` y `associatedWithId`). Las tarjetas se agregan y se mueven con las acciones de tarjeta de [Tareas](#tasks); `POST /doing/tasks` las rechaza.
- Un paso tiene **acciones de paso**, que se ejecutan en orden de `sort` cuando una tarjeta entra en el paso (enviar un correo o un mensaje de texto, esperar algunos días, agregar a la persona a un grupo, crear una tarea, llamar a un webhook, etc.), y **rutas de paso**, que deciden a dónde va la tarjeta después. Las rutas `onEnter` la mueven automáticamente, siempre o cuando la persona cumpla las condiciones de la ruta. Las rutas `onComplete` son los resultados que elige quien llama al completar la tarjeta; una lleva a otro paso, a otro flujo de trabajo, o cierra la tarjeta.
- Los **disparadores de flujo de trabajo** agregan tarjetas automáticamente. Un disparador `event` se activa con la actividad de otras partes de la API (se crea una persona, una donación, un envío de formulario, la incorporación a un grupo y otros) y lo filtra con un árbol de condiciones guardado en el disparador. Un disparador `schedule` se evalúa poco después de la medianoche en la zona horaria de la iglesia y agrega a cada persona que cumple sus **condiciones**, que se agrupan con AND/OR mediante **conjunciones**. Las rutas de paso `personMatch` usan las mismas condiciones y conjunciones.
- Cada vez que un disparador agrega una tarjeta, registra una **ejecución** (`pending`, `success`, `failed` o `paused`). Un intento fallido se reintenta automáticamente, hasta 6 intentos en total, y las ejecuciones pueden reintentarse, pausarse y reanudarse manualmente.

Un flujo de trabajo cuyo `workflowType` es `assignmentConfirmation` es un flujo de confirmación de servicio. Sus tarjetas se emiten desde un plan, una por asignación (`POST /doing/plans/:id/issueRequests`), y se cierran cuando el voluntario acepta o rechaza, cuando la solicitud se modifica o se retira, o cuando vence su plazo de respuesta.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Tasks.View | Enumera todos los flujos de trabajo de la iglesia, por `sort` y luego por nombre |
| GET | `/:id` | JWT | Tasks.View | Obtiene un flujo de trabajo por ID |
| GET | `/:id/report` | JWT | Tasks.View | Informe del tablero: `{ stepCounts, overdue, throughput }`. `stepCounts` son las tarjetas abiertas por paso (`[{ stepId, count }]`), `overdue` son las tarjetas abiertas vencidas según su `dueDate` y no pospuestas (la más antigua primero), y `throughput` son las tarjetas cerradas por día en los últimos 30 días (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Plantillas iniciales para nuevos flujos de trabajo: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza flujos de trabajo (por lote). Campos: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` debe estar vacío o ser `assignmentConfirmation`, y no puede cambiarse una vez que el flujo existe (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Crea un flujo de trabajo a partir de una plantilla inicial, con los pasos, las acciones de paso y las rutas de la plantilla. Cuerpo: `{ templateKey, name? }`. 404 para una clave desconocida. La plantilla `assignmentConfirmation` envía mensajes de texto, así que también requiere Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Copia un flujo de trabajo, con el nombre del original más `(copy)`, con sus pasos y acciones de paso. Las rutas de paso y sus condiciones solo se copian para un flujo de confirmación de servicio; los disparadores y las tarjetas nunca se copian. Devuelve el nuevo flujo; 404 si no se encuentra el origen, y 401 cuando quien llama no tiene el permiso para una de sus [acciones de paso](#workflow-step-actions) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un flujo de trabajo con sus disparadores, pasos, acciones de paso y rutas de paso. Sus tarjetas abiertas se cierran, no se eliminan |

## Categorías de flujo de trabajo

Ruta base: `/doing/workflowCategories`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Tasks.View | Enumera las categorías de flujo de trabajo, por `sort` y luego por nombre |
| GET | `/:id` | JWT | Tasks.View | Obtiene una categoría de flujo de trabajo por ID |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza categorías de flujo de trabajo (por lote). Campos: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una categoría de flujo de trabajo. Los flujos que la referencian se mantienen como están |

## Pasos de flujo de trabajo

Ruta base: `/doing/workflowSteps`

Un paso pertenece a un flujo de trabajo (`workflowId`) y tiene un `name`, un `sort`, `instructions` opcionales, un asignado predeterminado (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) que se da a una tarjeta sin asignar que entra en el paso, y `expectedResponseDays`, que establece la fecha límite de la tarjeta al entrar.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Enumera los pasos de un flujo de trabajo en orden de `sort` |
| GET | `/:id` | JWT | Tasks.View | Obtiene un paso por ID |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza pasos (por lote) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un paso y sus acciones de paso. Las tarjetas abiertas del paso pasan al primer paso restante del flujo, o se cierran cuando no queda ningún paso; las tarjetas de confirmación de servicio del paso se cierran |

## Rutas de pasos de flujo de trabajo

Ruta base: `/doing/workflowStepRoutes`

Una ruta pertenece a un paso (`stepId`, con su `workflowId`) y tiene un `trigger` (`onEnter` o `onComplete`), un `kind` (`always`, `personMatch` u `outcome`), un `label` y un `sort`. Su destino es `targetStepId` para moverse dentro del flujo, `targetWorkflowId` (solo `onComplete`) para pasar al sujeto a otro flujo, o ninguno para cerrar la tarjeta. Cuando una tarjeta entra en un paso, sus rutas `onEnter` se revisan en orden de `sort` y se sigue la primera que coincida.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Enumera las rutas de un paso en orden de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Enumera todas las rutas de un flujo de trabajo |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza rutas (por lote). Al guardar una ruta `personMatch` también se crea su conjunción raíz (`groupType` `and`) cuando no tiene una, lista para las condiciones |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una ruta con sus condiciones y conjunciones |

## Acciones de pasos de flujo de trabajo {#workflow-step-actions}

Ruta base: `/doing/workflowStepActions`

Una acción pertenece a un paso (`stepId`) y tiene un `sort`, un `actionType` y `config`, una cadena JSON cuyas claves dependen del tipo:

- `delay`: `days`. Aparca la tarjeta; las acciones restantes del paso se ejecutan cuando termina la espera.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Ambas van a la persona de la tarjeta.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Envía `{ cardId, workflowId, stepId, personId, personName }` como JSON.
- `sendAssignmentRequest` (solo flujos de confirmación de servicio): `channel` (`email` o `sms`), `message`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Enumera las acciones de un paso en orden de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Enumera las acciones de cada paso de un flujo de trabajo |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza acciones de paso (por lote). 404 cuando el `stepId` de una acción no se encuentra; 400 cuando `config` no es JSON válido. `sendAssignmentRequest` solo se acepta en un flujo de confirmación de servicio, necesita un `channel` de `email` o `sms` (400), y con `sms` también requiere Texting.Send (401). Esos flujos rechazan `sendEmail`, `sendText` y `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una acción de paso |

## Disparadores de flujo de trabajo

Ruta base: `/doing/workflowTriggers`

Un disparador tiene un `name`, un `triggerKind` (`event`, el valor por defecto, o `schedule`), el `workflowId` al que agrega tarjetas y un `stepId` opcional con el que empezar (de lo contrario, el primer paso del flujo). Un disparador `event` también tiene un `eventType` y `conditions`, una cadena JSON con un árbol de filtros: nodos de grupo, `{ type: "group", conjunction, children }` con una `conjunction` de `AND` u `OR`, y nodos de condición, `{ type: "condition", field, operator, value }`, cuyo `operator` es uno de `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` o `notIn`. `GET /fields` enumera los tipos de evento y los campos que ofrece cada uno. Un disparador `schedule` tiene `recurs` (`daily`, `weekly`, `monthly` o `yearly`), que limita a cada persona a una tarjeta del disparador por periodo, o a una sola tarjeta en total cuando está vacío; sus condiciones son [Condiciones](#conditions) agrupadas por [Conjunciones](#conjunctions). Con `oncePerSubject` (por defecto true), un sujeto que alguna vez tuvo una tarjeta en el flujo no se vuelve a agregar; `allowRepeatAfterClose` (por defecto false) lo restringe a los sujetos con una tarjeta abierta. `active` es true por defecto.

Una ejecución es `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, donde `eventType` es el evento de origen, `schedule` o `runNow`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Tasks.View | Enumera todos los disparadores de la iglesia, por nombre |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Enumera los disparadores que agregan tarjetas a un flujo de trabajo |
| GET | `/fields` | JWT | Tasks.View | Los tipos de evento que puede usar un disparador `event` y los campos que pueden probar sus condiciones: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | Las 100 ejecuciones más recientes de un disparador, de la más reciente a la más antigua |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | Las 200 ejecuciones más recientes de un flujo de trabajo, de la más reciente a la más antigua |
| GET | `/check` | Internal | — | Ejecuta ahora cada disparador `schedule` activo, para todas las iglesias. Es una alternativa servidor a servidor para el temporizador programado, protegida por el encabezado de clave de API interna (401 sin él). Devuelve `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza disparadores (por lote). Agregar un disparador para un evento `donation.` o `subscription.`, o dirigir uno a otro flujo de trabajo, también requiere Donations.View (401 sin él). Al guardar un disparador `schedule` también se crea su conjunción raíz (`groupType` `and`) cuando no tiene una |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Aplica un disparador a todas las personas que lo cumplen en este momento. Un disparador `schedule` ejecuta sus condiciones con sus reglas habituales de una vez por periodo y una vez por persona. Un disparador `event` se admite para `person.created` y `person.updated` (todas las personas que cumplen sus condiciones) y para `group.member.added` y `list.member.added` (los miembros actuales del grupo o la lista nombrados en sus condiciones), omitiendo a quien alguna vez tuvo una tarjeta en el flujo. Devuelve `{ created, skipped }`; 400 con `{ error }` para cualquier otro tipo de evento o si falta una condición de grupo o de lista; 404 si no se encuentra |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Desactiva un disparador y pausa sus ejecuciones pendientes. Devuelve el disparador; 404 si no se encuentra |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Reactiva un disparador y devuelve sus ejecuciones pausadas a pendientes, vencidas de inmediato. Devuelve el disparador; 404 si no se encuentra |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Reintenta una ejecución ahora y la devuelve con su nuevo estado. 404 si no se encuentra; 400 cuando ya tuvo éxito o su disparador fue eliminado |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Pausa una ejecución pendiente para que no se reintente. 404 si no se encuentra; 400 cuando no está pendiente |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Devuelve una ejecución pausada a pendiente, vencida de inmediato. 404 si no se encuentra; 400 cuando no está pausada |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina un disparador con sus condiciones y conjunciones |

## Condiciones {#conditions}

Ruta base: `/doing/conditions`

Una condición es una prueba del árbol de condiciones de un disparador de flujo de trabajo `schedule` o de una ruta de paso `personMatch`. Pertenece a una conjunción (`conjunctionId`) y tiene un `field`, `fieldData`, `operator`, `value` y `label`. `field` es `today` (una prueba sobre la fecha actual de la iglesia; `fieldData`, una cadena JSON, puede establecer `datePart` como `dayOfMonth`, `dayOfWeek` o `month`), `giving` (donantes habituales que dejaron de donar; `fieldData` establece `regularWeeks`, `minWeeks` y `lapsedWeeks`), o un campo de persona que coincide con el módulo de membresía, donde `value` puede ser un token relativo como `{currentMonth}`. Guardar o eliminar una condición cuyo `field` es `giving` requiere Donations.View además de Tasks.Admin.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | Tasks.View | Obtiene una condición por ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtiene todas las condiciones de un disparador de flujo de trabajo |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtiene todas las condiciones de una ruta de paso |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Crea o actualiza condiciones |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Elimina una condición |

## Conjunciones {#conjunctions}

Ruta base: `/doing/conjunctions`

Las conjunciones agrupan las condiciones en un árbol. Cada una pertenece a exactamente un propietario, un disparador de flujo de trabajo (`triggerId`) o una ruta de paso (`stepRouteId`), y puede anidarse bajo otra conjunción (`parentId`; la raíz no tiene ninguno). Un `groupType` de `OR` coincide con las personas que cumplen cualquiera de sus condiciones y grupos hijos; cualquier otro valor exige todas ellas.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | Tasks.View | Obtiene una conjunción por ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtiene todas las conjunciones de un disparador de flujo de trabajo |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtiene todas las conjunciones de una ruta de paso |
| POST | `/` | JWT | Tasks.Admin | Crea o actualiza conjunciones |
| DELETE | `/:id` | JWT | Tasks.Admin | Elimina una conjunción |

## Autenticaciones de proveedores de contenido

Ruta base: `/doing/contentProviderAuths`

Administra los registros de autenticación OAuth de proveedores de contenido externos (por ejemplo, integraciones de software de presentaciones).

`accessToken` y `refreshToken` se cifran en reposo con `EncryptionHelper` y se descifran al leerse. La API devuelve `accessToken` como token en texto plano y omite `refreshToken` en todas las respuestas; los clientes lo renuevan mediante `POST /refresh`. Las filas guardadas antes del cifrado contienen texto plano (que nunca incluye `|`); se leen tal cual y se cifran la próxima vez que se guardan.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Plans.Edit | Enumera todas las autenticaciones de proveedores de contenido |
| GET | `/:id` | JWT | Plans.Edit | Obtiene una autenticación de proveedor de contenido por ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Obtiene varias autenticaciones de proveedores de contenido por IDs separados por comas |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Obtiene todas las autenticaciones de proveedores de contenido de un ministerio |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Obtiene el registro de autenticación de un ministerio y proveedor específicos |
| GET | `/church` | JWT | Plans.Edit | Enumera las conexiones a nivel de iglesia, los registros sin `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Obtiene la conexión a nivel de iglesia de un proveedor |
| POST | `/` | JWT | Plans.Edit | Crea o actualiza autenticaciones de proveedores de contenido |
| POST | `/church/:providerId` | JWT | Plans.Edit | Crea o reemplaza la conexión a nivel de iglesia de un proveedor. Cuerpo: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` es obligatorio (400); un `refreshToken` omitido conserva el guardado, y `tokenType` toma por defecto `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | Completa el inicio de sesión OAuth (PKCE) de un proveedor en el servidor y guarda los tokens. Cuerpo: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Guarda en la conexión de ese ministerio cuando se envía `ministryId`, o de lo contrario en la de nivel de iglesia, reemplazando lo guardado. 400 cuando falta un parámetro, el proveedor no admite el intercambio de código o el intercambio falla |
| POST | `/refresh` | JWT | Plans.Edit | Devuelve una conexión con un token de acceso utilizable, renovándolo primero si ha vencido. Cuerpo: `{ providerId, ministryId? }`. Los clientes renuevan a través de esta ruta porque las respuestas de este controlador omiten `refreshToken`. 404 `Not linked` cuando no hay conexión; 400 cuando no puede renovarse |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina una autenticación de proveedor de contenido |

## Proxy de proveedores

Ruta base: `/doing/providerProxy`

Reenvía solicitudes a proveedores de contenido externos (por ejemplo, ProPresenter, EasyWorship). Gestiona automáticamente la renovación de tokens cuando vencen.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Explora los archivos de un proveedor de contenido. Cuerpo: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Obtiene las presentaciones de un proveedor de contenido. Cuerpo: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Obtiene una lista de reproducción de un proveedor de contenido. Cuerpo: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Obtiene las instrucciones de un elemento de contenido. Cuerpo: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Obtiene las instrucciones ampliadas de un elemento de contenido. Cuerpo: `{ ministryId, providerId, path }` |

## Pantallas

Ruta base: `/doing/screens`

Las pantallas de señalización son los dispositivos de la iglesia registrados con la aplicación FreePlay. Una pantalla reproduce la programación del grupo de pantallas al que está asignada (el `contentType` del dispositivo es `freeplayScreen` y su `contentId` es el ID del grupo de pantallas). Las dos rutas de dispositivo las llama la propia pantalla y se autentican con el secreto del dispositivo en el encabezado `x-device-secret`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Plans.Edit | Enumera los dispositivos FreePlay de la iglesia: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` y `screenGroupName` se establecen para un dispositivo asignado a un grupo de pantallas; `status` es su último informe a `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: la zona en la que se leen las horas de las entradas de programación (la de la iglesia, si no la de su sede, y si no `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | El manifiesto de reproducción que descarga una pantalla: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` es la programación del grupo de pantallas para los próximos 7 días con los solapamientos resueltos (`[{ id, title, start, end, endBehavior, items }]`), `fallback` son los elementos de la lista de reproducción predeterminada del grupo, y `rev` es un hash del contenido para detectar cambios. Cada elemento tiene `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, `headers` opcionales de la solicitud, y `resolve` (`url`, o `lan` para los medios que la pantalla encuentra en su red local). Requiere el encabezado `x-device-secret` (401); 404 cuando el dispositivo no está asignado a un grupo de pantallas o el grupo ya no existe |
| POST | `/status/:deviceId` | Public | — | Informa el estado de una pantalla. El cuerpo JSON se guarda como el `status` del dispositivo y se actualiza su `lastActiveDate`. Requiere el encabezado `x-device-secret` (401) |

## Preparación de pantallas {#screen-readiness}

Ruta base: `/doing/screenReadiness`

Configuración del correo opcional del sábado que enumera las pantallas que no están listas para el domingo.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` enumera quién puede ser elegido, como `[{ id, displayName }]`: todas las personas con Plans.Edit, los administradores de la iglesia y quien llama |
| POST | `/` | JWT | Plans.Edit | Guarda la configuración. Cuerpo: `{ enabled, personIds }`. Los ids que no están en `people` se descartan. Devuelve el `{ enabled, personIds }` guardado; `400` cuando `enabled` es true y no queda nadie |

## Grupos de pantallas

Ruta base: `/doing/screenGroups`

Un grupo de pantallas es un conjunto de pantallas que comparten una misma programación. `defaultPlaylistId` indica la lista de reproducción de respaldo del grupo, que se devuelve como `fallback` en el manifiesto de la pantalla.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Plans.Edit | Enumera los grupos de pantallas, por nombre |
| GET | `/:id` | JWT | Plans.Edit | Obtiene un grupo de pantallas por ID |
| POST | `/` | JWT | Plans.Edit | Crea o actualiza grupos de pantallas (por lote). Campos: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina un grupo de pantallas y sus entradas de programación |

## Listas de reproducción

Ruta base: `/doing/playlists`

Una lista de reproducción es una lista ordenada y con nombre de `items` multimedia, cada uno `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` con un `mediaType` de `video`, `image` o `audio`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Plans.Edit | Enumera las listas de reproducción, por nombre |
| GET | `/:id` | JWT | Plans.Edit | Obtiene una lista de reproducción por ID |
| POST | `/` | JWT | Plans.Edit | Crea o actualiza listas de reproducción (por lote). Campos: `name`, `items`; el servidor establece `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina una lista de reproducción |

## Entradas de programación

Ruta base: `/doing/scheduleEntries`

Una entrada de programación coloca contenido en el calendario de un grupo de pantallas (`screenGroupId`). `targetType` es `playlist` (`targetId` es un ID de lista de reproducción), `planType` (`targetId` es un ID de tipo de plan, y la pantalla reproduce el plan actual de ese tipo) o `providerFolder` (`providerId` y `providerPath`). `start` y `end` son horas de reloj en la zona horaria de la iglesia, escritas como `YYYY-MM-DDTHH:mm:ss` sin desfase. `recurrenceRule` es una cadena RRULE de iCalendar (una regla que se repite con más frecuencia que a diario se reproduce una vez), y `exceptionDates` enumera las fechas que se omiten. `endBehavior` es `loop` (por defecto), `fallback` o `teacherPaced`; el valor retirado `holdLast` se reproduce como `teacherPaced`. `enabled` es true por defecto. Cuando las entradas se solapan, se reproduce la que empezó más tarde.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Plans.Edit | Enumera todas las entradas de programación de la iglesia, por `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Enumera las entradas de programación de un grupo de pantallas, por `start` |
| GET | `/:id` | JWT | Plans.Edit | Obtiene una entrada de programación por ID |
| POST | `/` | JWT | Plans.Edit | Crea o actualiza entradas de programación (por lote) |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina una entrada de programación |

## Páginas relacionadas

- [Endpoints de Membership](./membership.md): personas, grupos, roles y permisos
- [Endpoints de Attendance](./attendance.md): seguimiento de servicios y visitas
- [Estructura de módulos](../module-structure.md): patrones de organización del código

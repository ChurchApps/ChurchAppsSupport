---
title: "Endpoints de Asistencia"
description: "Referencia de la API de asistencia en B1 Admin y B1 Checkin: servicios, horarios de servicio, sesiones, visitas, check-in y check-out, conteos de asistentes y plantillas de etiquetas."
---

# Endpoints de Asistencia

<div class="article-intro">

El módulo de Asistencia gestiona los servicios, los horarios de servicio, las sesiones de asistencia, las visitas y las sesiones de visita, junto con los conteos de asistentes y las plantillas de etiquetas de check-in. Proporciona la infraestructura para registrar quién asistió a qué servicio o reunión de grupo, admite flujos de check-in y check-out (incluido el envío de mensajes de texto a los adultos del hogar de una persona registrada), y ofrece informes de tendencias y resúmenes de asistencia. Los campus ahora se administran en el módulo de Membresía; las rutas de campus aquí son de solo lectura.

</div>

**Ruta base:** `/attendance`

## Campus

Ruta base: `/attendance/campuses`

Obsoleto y de solo lectura. Los campus ahora se administran en el módulo de Membresía: créelos, actualícelos y elimínelos mediante `/membership/campuses` (Settings.Edit), documentado en la página de [Endpoints de Membresía](./membership.md). Las dos rutas siguientes leen la copia congelada de la lista de campus del propio módulo de asistencia, que está previsto eliminar, así que las nuevas integraciones también deberían leer los campus desde `/membership/campuses`. `POST /attendance/campuses` y `DELETE /attendance/campuses/:id` ya no existen.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Listar todos los campus de la iglesia |
| GET | `/:id` | JWT | — | Obtener un campus por ID |

## Servicios

Ruta base: `/attendance/services`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Listar todos los servicios (incluye información del campus) |
| GET | `/:id` | JWT | — | Obtener un servicio por ID |
| GET | `/search?campusId=` | JWT | — | Buscar servicios por ID de campus |
| POST | `/` | JWT | Services.Edit | Crear o actualizar servicios |
| DELETE | `/:id` | JWT | Services.Edit | Eliminar un servicio |

### Ejemplo: Buscar servicios por campus

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Domingo por la mañana"
  }
]
```

## Horarios de servicio {#service-times}

Ruta base: `/attendance/servicetimes`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Listar todos los horarios de servicio. Filtrar con `?serviceId=`. Añadir `?include=groups` para incluir los datos de grupos. Cada fila incluye un booleano calculado `checkinOpen` (es `false` solo cuando el horario de servicio tiene un calendario de check-in cuya ventana está cerrada en este momento). La ventana se mide en la zona horaria del campus del servicio, luego la zona horaria de la iglesia, después el primer campus que tenga una, y por último `America/New_York` |
| GET | `/:id` | JWT | — | Obtener un horario de servicio por ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Buscar horarios de servicio por campus y servicio |
| GET | `/public/:churchId` | Public | — | Obtener el árbol campus → servicio → horario de una iglesia. Alimenta el elemento `serviceTimes` del constructor de sitios web |
| POST | `/` | JWT | Services.Edit | Crear o actualizar horarios de servicio. Campos de programación opcionales: `dayOfWeek` (0 = domingo … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (antes del inicio), `checkinCloseMinutes` (después del final). El check-in solo se limita por tiempo cuando están definidos tanto `dayOfWeek` como `startTime` |
| DELETE | `/:id` | JWT | Services.Edit | Eliminar un horario de servicio |

## Horarios de servicio de grupos

Ruta base: `/attendance/groupservicetimes`

Vincula grupos con horarios de servicio específicos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Listar todas las asociaciones grupo-horario de servicio. Filtrar con `?groupId=` para obtener las asociaciones con los nombres de los servicios |
| GET | `/:id` | JWT | — | Obtener una asociación grupo-horario de servicio por ID |
| POST | `/` | JWT | Services.Edit | Crear o actualizar asociaciones grupo-horario de servicio |
| DELETE | `/:id` | JWT | Services.Edit | Eliminar una asociación grupo-horario de servicio |

## Registros de asistencia

Ruta base: `/attendance/attendancerecords`

Proporciona vistas agregadas de solo lectura de los datos de asistencia para informes y visualización.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View | Cargar los registros de asistencia de una persona. Requiere `?personId=` |
| GET | `/my` | JWT | — | Acceso limitado al propio usuario: los registros de asistencia del miembro que ha iniciado sesión de los últimos 12 meses, del más reciente al más antiguo. Devuelve `401` si el usuario no está vinculado a una persona. Alimenta la sección **Mi asistencia** de la página B1 Me |
| GET | `/tree` | JWT | — | Cargar el árbol completo de asistencia (campus, servicios, horarios de servicio, grupos) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Cargar los datos de tendencia de asistencia con filtros opcionales |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Cargar la asistencia de grupos de un servicio en una semana determinada |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Resumen de asistencia por grupo de las sesiones con fecha en las últimas `weeks` semanas (por defecto 13, mínimo 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` es el número de visitas por sesión, redondeado a un decimal. Los grupos sin sesiones en ese periodo se omiten |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Para cada grupo asignado al horario de servicio, devolver `{ groupId, sessionId, attendanceCount }` en esa fecha (`date` es `YYYY-MM-DD`; `sessionId` es null cuando el grupo no tiene sesión). Alimenta el cuadro de diálogo **Quién aún necesita asistencia** de B1Admin |
| GET | `/engagement?start=&end=` | JWT | Attendance.View y People.View | Resumen de participación para un rango de fechas (`start`/`end` son `YYYY-MM-DD`, ambos incluidos), comparado con el período de igual duración inmediatamente anterior. Devuelve `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`. Los datos de voluntarios (`ministries`, la marca `volunteer` de cada persona) solo se llenan cuando quien llama también tiene Plans.Edit; de lo contrario `hasServing` es `false` y `volunteer` es `null`. Una fecha faltante o no válida, o un rango fuera de 1–366 días, devuelve `400`; los permisos faltantes devuelven `403`. Respalda la pestaña **Participación** de B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Buscar registros de asistencia con filtros (campus, servicio, horario de servicio, grupo, rango de fechas) |

### Ejemplo: Tendencia de asistencia

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sesiones

Ruta base: `/attendance/sessions`

Los líderes de grupo pueden crear y actualizar sesiones de los grupos que dirigen, y los miembros y líderes de un grupo pueden listar las sesiones de ese grupo sin tener ningún permiso de asistencia.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View or group member | Listar todas las sesiones. Filtrar con `?groupId=` (incluye los nombres), o con `?serviceTimeId=&date=` para un horario de servicio en un día (`date` es `YYYY-MM-DD`; de lo contrario, `400`; se ignora cuando se envía `groupId`). Sin Attendance.View, quien llama debe pasar el `groupId` de un grupo al que pertenece o que dirige |
| GET | `/:id` | JWT | Attendance.View | Obtener una sesión por ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Crear o actualizar sesiones. Los líderes de grupo pueden guardar sesiones de sus propios grupos |
| DELETE | `/:id` | JWT | Attendance.Edit | Eliminar una sesión |

## Visitas

Ruta base: `/attendance/visits`

Gestiona los registros de visita individuales (una persona que asiste en una fecha específica) y proporciona el flujo de check-in.

Una tableta de B1Checkin registrada como estación administrada se autentica con una clave de estación `b1s_` en lugar de un JWT de usuario (consulte [Estaciones de registro administradas](../../architecture/check-ins.md#managed-check-in-stations)). Una clave de estación solo se acepta en las rutas del kiosco que permite su modo: `GET /checkin`, `/active`, `/code/:code` y `/availability`, y `POST /checkin` y `/checkout`. `/station`, `/move`, `/correct` y las rutas `/attendance/checkin/page` y `/broadcast` siempre la rechazan.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View | Listar todas las visitas. Filtrar con `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Obtiene una visita por ID. `404` cuando no existe |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Cargar los datos de check-in de personas en un servicio. Devuelve las visitas con sus sesiones de visita de la última fecha registrada |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Visitas actuales (ver [más abajo](#current-visits)) que aún no tienen check-out, para una lista de IDs de personas separados por comas. Cada visita incluye sus `visitSessions`, cada una con su `session`. `400` cuando `peopleIds` está vacío |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Visitas actuales (ver [más abajo](#current-visits)) que aún no tienen check-out y que llevan el código de seguridad `code` (sin distinguir mayúsculas), con `visitSessions` y su `session`. Se usa en el check-out para encontrar a todas las personas registradas con un mismo código |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Los adultos del hogar de la persona de la visita (miembros del hogar cuyo rol no es `Child`): `[{ personId, name, mobilePhone }]`. Devuelve `[]` cuando no se encuentra la visita |
| POST | `/` | JWT | Attendance.Edit | Crear o actualizar visitas |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Enviar los datos de check-in. Actualiza en su sitio las visitas del día del hogar, agregando, cambiando y eliminando sesiones de visita para que coincidan con lo enviado. Las visitas que ya tienen check-out nunca se modifican. `attendance.recorded` se emite solo para asistencia nueva. Devuelve `{ streaks, securityCode }`: `streaks` asigna cada ID de persona de `peopleIds` a su número de semanas consecutivas de asistencia, hasta esta semana inclusive, y `securityCode` es el código de 4 caracteres de este lote (un nuevo check-in conserva el código que esas personas ya tienen hoy cuando la solicitud lo envía de nuevo) |
| GET | `/availability?serviceId=` | JWT o clave de estación | Attendance.Checkin o Attendance.Edit | Estado de los salones para cada grupo programado en los horarios del servicio: `[{ id, closed, full }]`. `full` es verdadero cuando el grupo tiene capacidad y los registros activos de hoy en todos los servicios la alcanzan. El selector de salones del kiosco consulta esto cada 30 segundos. `400` sin `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View o Attendance.Edit | Datos de supervisión en vivo para un servicio en un día (`date` es `YYYY-MM-DD`, predeterminado hoy): `{ rooms, times, visits, date, today }`. Cada salón es `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, donde `total` y `volunteers` cuentan los registros activos de hoy en ese grupo en todos los servicios. `visits` contiene cada visita del servicio ese día, con o sin salida, la más reciente primero, con `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` y sus `visitSessions`; los códigos de seguridad nunca se incluyen. Respalda el **Registro en vivo** de B1Admin. `400` sin `serviceId` o con una fecha mal formada |
| POST | `/correct` | JWT | Attendance.Edit | Cambia el tipo de registro de una visita activa de hoy. Cuerpo: `{ visitId, personId, from, to }`, donde `from` y `to` son valores distintos de `member`, `guest` o `volunteer` (una visita sin tipo cuenta como `member`). Devuelve `{ corrected: true }`. `409` cuando la visita ya no está activa o su tipo no es `from` |
| POST | `/move` | JWT | Attendance.Edit | Mueve la sesión de una visita activa a otro grupo en el mismo horario de servicio. Cuerpo: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` es el id de visitSession). Aplica el control de capacidad y proporción solo para el destino (las advertencias de proporción en modo de aviso no se confirman, así que rechazan el movimiento), luego vuelve a apuntar la visitSession a la sesión del grupo destino para hoy, creándola si hace falta. La visita y su código de seguridad no cambian. Devuelve `{ moved: true }`. `400` cuando el grupo destino no está programado en ese horario de servicio; `409` cuando la visita ya no existe, la persona ya está en ese grupo, o el control rechaza el movimiento |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Registra la salida de visitas. Cuerpo: `{ visitIds, checkedOutBy?, checkedOutById? }`. Establece `checkoutTime` a la hora actual en cada visita y guarda quién las recogió (un `checkedOutBy` que empieza con `OVERRIDE: ` se corta a sus primeros 210 caracteres y se le agrega ` [station <apiKeyId>]` o ` [staff <userId>]`), emite un webhook `attendance.checkout` por visita y devuelve las visitas actualizadas. Un `visitIds` vacío devuelve `[]`. `409` con `{ error, notAuthorized: true }` cuando `checkedOutBy` o `checkedOutById` coincide con alguien que el hogar marcó como no autorizado para recoger y `checkedOutBy` no empieza con `OVERRIDE: `; no se registra la salida de nadie |
| DELETE | `/:id` | JWT | Attendance.Edit | Eliminar una visita |

### Ejemplo: Flujo de check-in

**Paso 1 -- Cargar los datos de check-in existentes:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**Paso 2 -- Enviar el check-in:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

Si un horario de servicio de destino tiene un calendario de check-in y su ventana está cerrada (medida con el mismo orden de zonas horarias, primero el campus, que `checkinOpen`), no se guarda nada y la respuesta es `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Las infracciones de capacidad y de proporción de voluntarios también devuelven 409 (`error: "capacity"` o `"ratio"`). Las sesiones que una persona ya tiene hoy (que se reenvían con cada check-in) omiten la comprobación de la ventana, de modo que un hogar puede añadir un horario de servicio abierto después de que haya cerrado la ventana de uno anterior.

### Qué visitas cuentan como actuales {#current-visits}

"Hoy" en las rutas de check-in es la fecha del calendario en la que se reúne el servicio (primero la zona horaria del campus y, si no la hay, la de la iglesia), no la fecha del servidor. Una visita que sigue abierta también cuenta como actual durante 12 horas después del check-in, para que los niños puedan recogerse de un evento que termina después de medianoche.

## Sesiones de visita

Ruta base: `/attendance/visitsessions`

Gestiona la asociación entre visitas y sesiones (a qué sesión concreta asistió una persona durante una visita). También proporciona un endpoint de registro rápido y un endpoint de descarga/exportación.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | Listar sesiones de visita. Filtrar con `?sessionId=`. Los líderes de grupo pueden ver las sesiones de visita de sus propios grupos |
| GET | `/:id` | JWT | Attendance.View | Obtener una sesión de visita por ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | Descargar la asistencia de una sesión (devuelve los nombres de las personas con su estado de presente/ausente) |
| POST | `/` | JWT | Attendance.Edit | Crear o actualizar sesiones de visita |
| POST | `/log` | JWT | Attendance.Edit o Group Leader | Registra rápidamente la asistencia de una persona en una sesión. No agrega nada cuando la persona ya tiene un registro de esa sesión en cualquiera de sus visitas de ese día; de lo contrario, crea la visita si hace falta. Los líderes de grupo pueden registrar la asistencia de sus propios grupos |
| DELETE | `/:id` | JWT | Attendance.Edit | Eliminar una sesión de visita por ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit o Group Leader | Quita a una persona de una sesión. Elimina cada sesión de visita que la persona tenga para esa sesión (incluidos los duplicados) y cualquiera de sus visitas que se quede sin sesiones. Los líderes de grupo pueden quitar la asistencia de sus propios grupos |

### Ejemplo: Registro rápido de asistencia

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### Ejemplo: Descargar la asistencia de una sesión

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Check-in

Ruta base: `/attendance/checkin`

Rutas de apoyo para el registro: la configuración de la iglesia que necesita un kiosco, y los mensajes de texto a los adultos de las personas registradas. Las rutas de texto son llamadas desde el **Registro en vivo** de B1Admin (llamar a un padre, difusión de emergencia); el kiosco B1Checkin ya no envía mensajes, y las claves de estación solo pueden llamar a `GET /settings`. Los mensajes se envían a través del proveedor de mensajes de texto de la iglesia, al teléfono móvil de cada adulto del hogar de la persona (miembros del hogar cuyo rol no es `Child`). Se omiten los adultos sin teléfono móvil o que han dejado de recibir mensajes de texto, un número compartido por varios adultos recibe un solo mensaje, y una solicitud llega a como máximo 500 números. Cada envío se guarda como un mensaje de texto enviado, con registros de entrega por destinatario. Consulte [Registros](../../architecture/check-ins.md) para ver cómo encaja el registro en conjunto.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | La configuración de la iglesia que necesita un quiosco: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` es `null` y `checkinAnnouncement` es `""` cuando no están definidos |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Enviar un mensaje de texto a los adultos del hogar de una persona registrada. Cuerpo: `{ visitId, message }` (`message` de hasta 480 caracteres). Devuelve `{ sent, failed, skippedOptedOut, skippedNoPhone }`. `400` cuando falta un campo, el mensaje es demasiado largo o la iglesia no tiene proveedor de mensajes de texto; `404` cuando no se encuentra la visita |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Enviar un mensaje de texto a los adultos de todas las personas que siguen registradas en un servicio (visitas de hoy para `serviceId` sin hora de check-out). Cuerpo: `{ serviceId, message }` (`message` de hasta 480 caracteres). Devuelve `{ sent, failed, skippedOptedOut, skippedNoPhone }`, con `sent: 0` cuando nadie está registrado. Limitado a 10 difusiones por iglesia por hora (`429`); `400` por las mismas razones que `/page` |

## Conteos de asistentes

Ruta base: `/attendance/headcounts`

Conteos de personas introducidos manualmente: un número de personas para un servicio, un horario de servicio o un grupo en una fecha.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View | Listar conteos, de la fecha más reciente a la más antigua. Filtrar con `?serviceTimeId=` o `?groupId=`. La lista sin filtrar también incluye `serviceName` y `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Obtener un conteo por ID |
| POST | `/` | JWT | Attendance.Edit | Crear o actualizar conteos (por lotes). Cada elemento necesita `headcountDate`, un `value` entero de cero o más, y al menos uno de `serviceId`, `serviceTimeId` o `groupId` (`campusId` es opcional); de lo contrario, `400`. Las filas nuevas registran a quien llama como `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Eliminar un conteo |

## Plantillas de etiquetas

Ruta base: `/attendance/labeltemplates`

Diseños de etiquetas de check-in configurables. Cada plantilla tiene un `name`, `labelType`, `width`, `height`, `content` y una marca `isDefault`; una iglesia tiene como máximo una plantilla predeterminada por `labelType`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Listar las plantillas de etiquetas de la iglesia, ordenadas por nombre |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Obtener una plantilla de etiqueta por ID |
| POST | `/` | JWT | Attendance.Edit | Crear o actualizar plantillas de etiquetas (por lotes). Guardar una plantilla con `isDefault` activo quita `isDefault` de las demás plantillas de la iglesia con el mismo `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Eliminar una plantilla de etiqueta |

## Páginas relacionadas

- [Check-ins](../../architecture/check-ins.md) — Cómo funciona el check-in en la aplicación de quiosco, la de miembros y la de administración
- [Endpoints de Membresía](./membership.md) — Personas, grupos, roles y gestión de la iglesia
- [Autenticación y permisos](./authentication.md) — Flujo de inicio de sesión, JWT, modelo de permisos
- [Estructura del módulo](../module-structure.md) — Patrones de organización del código

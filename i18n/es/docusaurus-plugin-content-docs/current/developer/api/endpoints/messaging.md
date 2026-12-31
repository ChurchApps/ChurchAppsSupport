---
title: "Endpoints de mensajería"
description: "Referencia de los endpoints de la API de mensajería de ChurchApps: conversaciones, reglas de acceso a notas, notificaciones, recordatorios, web push, mensajes de texto, plantillas de correo y dispositivos."
---

# Endpoints de mensajería

<div class="article-intro">

El módulo de Mensajería administra las conversaciones en tiempo real, los mensajes de chat, las notificaciones push (móviles y web push en el navegador), los recordatorios programados, la entrega de SMS y correo, las conexiones WebSocket, los mensajes privados, el registro de dispositivos y los proveedores de mensajes de texto. Proporciona la capa de comunicación que usan todas las aplicaciones de ChurchApps, tanto para el chat de transmisiones en vivo como para las notificaciones asíncronas.

</div>

**Ruta base:** `/messaging`

## Conversaciones {#conversations}

Ruta base: `/messaging/conversations`

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/timeline/ids?ids=` | JWT | — | Carga conversaciones por IDs separados por comas, con el primer y último mensaje |
| GET | `/messages/:contentType/:contentId` | JWT | — | Carga las conversaciones de un contenido con mensajes paginados (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Obtiene las conversaciones de tipo publicación de los grupos del usuario actual. Los hilos de mensajes privados nunca se incluyen |
| GET | `/posts/group/:groupId` | JWT | — | Obtiene las conversaciones de tipo publicación de un grupo específico |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Notas más recientes de todos los registros para la página de Notas de B1 Admin. `section` es `people`, `groups`, `events` o `workflows` (400 en otro caso); `limit` tiene como valor predeterminado 25 (máximo 100); `before` es el cursor de la página anterior. Cada nota sigue pasando por la regla de su propio tipo (permiso de Personas / Editar o notas confidenciales, líderes del grupo, visores del evento, visores de la tarjeta de flujo de trabajo), así que quien llama solo ve las notas que podría abrir. El texto de la nota se corta a 300 caracteres |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Recuentos de mensajes de los hilos de discusión de solicitudes de eventos: una fila `{ eventId, postCount }` por cada solicitud que tenga un hilo. Hasta 200 IDs de evento separados por comas. El personal de calendarios (Content Edit o Calendars Admin) recibe todos los IDs; cualquier otra persona solo las solicitudes que hizo |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Obtiene o crea la conversación actual del contenido (descifra automáticamente contentId) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Carga conversaciones por tipo de contenido e ID |
| GET | `/:churchId/:id` | Public | — | Carga una sola conversación por ID |
| POST | `/` | JWT | — | Crea o actualiza conversaciones (por lotes). Para iniciar una con un `groupId`, quien llama debe pertenecer a ese grupo o tener `content.edit` |
| POST | `/start` | JWT | — | Inicia una nueva conversación con un mensaje de comentario inicial. Las mismas reglas que `POST /` |
| POST | `/ensure` | JWT | — | Obtiene o crea la sala pública de chat de transmisiones en vivo de la iglesia de quien llama. Cuerpo: `{ contentType, contentId }`, donde `contentType` debe ser `streamingLive`. Devuelve la conversación actual de ese `contentId`, creándola (pública, con publicaciones anónimas permitidas) si no existe. `401` sin usuario con sesión iniciada, para cualquier otro `contentType`, o cuando falta `contentId` |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Elimina una conversación |

### Control de acceso a mensajes privados {#private-message-access-control}

Las conversaciones con `contentType: "privateMessage"` solo pueden ser leídas y tener publicaciones de las dos personas que participan en ellas. Ningún permiso concede acceso, incluido `content.edit`: el personal no puede leer, editar ni eliminar un mensaje privado ni su hilo a través de ninguna ruta de esta página. Estas llamadas reciben `401`, y las rutas que devuelven listas excluyen los hilos privados. `GET /current/:churchId/privateMessage/:contentId` siempre devuelve `401`; abra un hilo por su ID de conversación en su lugar.

### Control de acceso a las notas de personas {#person-notes-access-control}

Las conversaciones con `contentType: "person"` (la pestaña Notas de un registro de persona) o `contentType: "personConfidential"` (la sección de Notas confidenciales) están protegidas en cada ruta de lectura y escritura, incluidas las rutas públicas mencionadas arriba, que devuelven `401` para estos tipos de contenido. `person` requiere el permiso **Personas / Editar** de MembershipApi; `personConfidential` requiere **Personas / Ver notas confidenciales**. Para las claves de API con alcance, `people:write` incluye ambas acciones (el usuario de la clave aún debe tener el permiso de rol subyacente).

### Control de acceso a las notas de grupos y eventos {#group-and-event-notes-access-control}

Otros dos tipos de contenido de notas están protegidos de la misma manera, en cada ruta de lectura y escritura (incluidas las rutas públicas de arriba), y nunca están abiertos a publicaciones anónimas:

- **`groupNote`** (`contentId` = ID del grupo) -- el feed de **Notas del líder** de un grupo. Solo los líderes de ese grupo (`leaderGroupIds` en el JWT) pueden leer o publicar. Ningún permiso del personal otorga acceso, incluidos `content.edit` y los permisos de membresía de grupos.
- **`eventNote`** (`contentId` = ID del evento) -- las notas de un evento del calendario. El personal con `content.edit` o **Calendarios / Admin** siempre puede leer y publicar. En los demás casos, el acceso depende de `notesViewRole` (lectura) y `notesPostRole` (publicación) del evento: `staff` (el valor predeterminado, que se usa cuando el campo es `null`) no permite a nadie más, `leaders` permite a los líderes del grupo del evento, y `members` permite a los miembros y líderes del grupo del evento. Un evento sin `groupId` es solo para el personal.

### Control de acceso a las notas de tarjetas de flujo de trabajo {#workflow-card-notes-access-control}

Las conversaciones con `contentType: "workflowCard"` (las notas de una tarjeta de flujo de trabajo, donde `contentId` es el ID de la tarea de la tarjeta) solo pueden leerlas y escribirlas quienes puedan abrir esa tarjeta: un usuario con el permiso **Tareas / Ver** de DoingApi, o la persona o el grupo al que está asignada, que la creó o a quien se refiere la tarjeta. Los demás reciben `401` en cada ruta de lectura, incluidas las rutas públicas de arriba. La conversación de una tarjeta se adjunta a través de la propia tarjeta con `POST /doing/tasks/:id/conversation` (cuerpo `{ "conversationId": "..." }`; gana la primera conversación adjuntada), que pueden llamar los editores de la tarjeta y su responsable.

### Ejemplo: iniciar una conversación {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Mensajes {#messages}

Ruta base: `/messaging/messages`

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/conversation/:conversationId` | JWT | — | Carga todos los mensajes de una conversación |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Carga todos los mensajes de una conversación (catch-up público para el chat en vivo) |
| GET | `/:churchId/:id` | Public | — | Carga un solo mensaje por ID |
| POST | `/` | JWT | — | Guarda mensajes (por lotes). Envía actualizaciones en tiempo real y dispara notificaciones. Un mensaje nuevo siempre se guarda como la persona con sesión iniciada, sin importar el `personId` que se envíe. Actualizar un mensaje existente requiere ser su autor o tener `content.edit` (solo el autor en un mensaje privado); no se pueden cambiar su autor ni su conversación. `404` cuando no se encuentra el mensaje |
| POST | `/send` | Public | — | Envía mensajes (por lotes, público). Envía actualizaciones en tiempo real por WebSocket y dispara notificaciones |
| POST | `/setCallout` | JWT | — | (heredado) Difunde un mensaje destacado en tiempo real. Sin cliente activo; el chat de transmisiones en vivo ya no muestra destacados |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Inicia un adjunto de chat. Cuerpo: `{ conversationId, fileName, mimeType, size }`. Un PDF, JPG o PNG de hasta 10 MB, solo en conversaciones `group`, `groupAnnouncement` y `privateMessage`, y solo cuando la iglesia ha conectado Google Drive, Dropbox u OneDrive. Devuelve `{ upload, uploadToken, fileName }`; el navegador envía el archivo a `upload`. `400` con `unsupported_file_type`, `file_too_large`, `storage_not_connected` o `storage_provider_error`; `401` cuando quien llama no puede publicar ahí; `429` después de 60 subidas en una hora |
| POST | `/attachments` | JWT | Can post to the conversation | Registra el archivo subido. Cuerpo: `{ conversationId, uploadToken, fileName }`. Se revisan el tamaño y los primeros bytes, y un archivo incorrecto se elimina (`400` `invalid_file`). Devuelve `{ id, fileName, fileType, size }`. Coloque un enlace a `/mobile/attachment/{id}` en el sitio B1 de la iglesia dentro del `content` del mensaje |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Obtiene `{ url, fileName, fileType }` para abrir un adjunto. Los enlaces de Dropbox y OneDrive son de corta duración. `401` cuando quien llama no puede leer la conversación; `404` cuando el archivo ya no existe |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Activa o desactiva una reacción con emoji para el usuario actual. Cuerpo: `{ emoji }`. Agrega la reacción, o la quita si quien llama ya reaccionó con ese emoji, y difunde un evento `reaction` a la conversación. Devuelve `{ messageId, emoji, added }`. Permitido para los miembros de un grupo en los feeds de su grupo (incluidos los que no pueden publicar), las dos personas de un mensaje privado, los anfitriones con `chat.host` en el chat de anfitriones, quien pueda publicar en esa nota o abrir esa tarjeta de flujo de trabajo o tarea, cualquier usuario de la iglesia con sesión iniciada en una sala pública de transmisión en vivo, y el personal con `content.edit` en cualquier parte excepto en mensajes privados; de lo contrario, `401`. `400` sin `emoji`; `404` cuando no se encuentra el mensaje o su conversación |
| DELETE | `/:id` | JWT | Author or moderator | Elimina un mensaje y difunde la eliminación en tiempo real. `404` cuando no se encuentra el mensaje; `401` cuando quien llama no es su autor ni puede moderarlo. Consulta [Moderación de mensajes](#message-moderation) |

### Moderación de mensajes {#message-moderation}

Se puede eliminar un mensaje si quien lo solicita es:

- el autor del mensaje;
- personal con `content.edit` (en cualquier parte de la iglesia excepto en mensajes privados);
- **líderes de grupo**, para conversaciones con `contentType` de `group` o `groupAnnouncement` cuyo `contentId` sea un grupo que dirigen (`leaderGroupIds` en el JWT).

Los hilos de discusión de solicitudes de eventos (`contentType` `eventRequest`, `contentId` el ID del evento) solo los leen y escriben el personal de calendarios (Content Edit o Calendars Admin) y la persona que solicitó el evento. Están separados de las notas del personal `eventNote` del evento. Quien solicitó solo puede eliminar sus propios mensajes; el personal de calendarios puede eliminar cualquiera del hilo.

Las conversaciones de notas de personas (`person` / `personConfidential`) nunca se moderan por líderes; usan en su lugar los permisos de notas (`people.edit`, `people.viewConfidentialNotes`).

Los líderes solo pueden eliminar, no editar: reescribir el mensaje de otro miembro sigue restringido al autor y al personal con `content.edit`.

### Ejemplo: enviar un mensaje {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Mensajes privados {#private-messages}

Ruta base: `/messaging/privatemessages`

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Carga todos los mensajes privados del usuario actual (incluye el último mensaje por conversación y marca todo como leído) |
| GET | `/existing/:personId` | JWT | — | Busca una conversación privada existente con una persona específica |
| GET | `/:id` | JWT | — | Carga un mensaje privado por ID (borra la notificación si está dirigido al usuario actual) |
| POST | `/` | JWT | — | Envía mensajes privados (por lotes). Dispara una notificación push al destinatario |
| DELETE | `/:id` | JWT | Sender or recipient | Elimina un registro de mensaje privado (la fila que vincula a las dos personas con su conversación). Solo sus dos participantes pueden llamarlo. Devuelve `{ success: true }`. `404` cuando no se encuentra; `401` para cualquier otra persona |

## Notificaciones {#notifications}

Ruta base: `/messaging/notifications`

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/unreadCount` | JWT | — | Obtiene el número de notificaciones no leídas del usuario actual |
| GET | `/my` | JWT | — | Carga todas las notificaciones del usuario actual (marca todas como leídas) |
| GET | `/:churchId/person/:personId` | JWT | — | Carga las notificaciones de una persona específica |
| GET | `/:churchId/:id` | JWT | — | Carga una notificación por ID |
| POST | `/` | JWT | — | Crea o actualiza notificaciones (por lotes) |
| POST | `/create` | JWT | `messaging.admin` | Crea notificaciones para varias personas. Cuerpo: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Marca todas las notificaciones de una persona como leídas |
| POST | `/sendTest` | JWT | — | Envía una notificación push de prueba. Cuerpo: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Crea una notificación para una persona de la iglesia de quien llama. Cuerpo: `{ personId, contentType, contentId, message }`. Quien llama se registra como la persona que la activó. Un `churchId` o `triggeredByPersonId` en el cuerpo no se lee |
| DELETE | `/my` | JWT | — | Elimina todas las notificaciones del usuario actual. Las entradas ocultas que llevan la cuenta de los mensajes privados no leídos se conservan |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Elimina una notificación |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Cuenta cuántos miembros de un grupo alcanzaría un push |
| GET | `/churchPreview` | JWT | `content.edit` | Cuenta cuántas personas alcanzaría un push a todos los que tienen la app |
| POST | `/group/send` | JWT | `groupMembers.edit` | Envía un push a los miembros de un grupo ahora mismo |

### Ejemplo: crear notificaciones {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Notificaciones programadas {#scheduled-notifications}

Ruta base: `/messaging/scheduledNotifications`

Pushes programados con anticipación. `audience` es `church` (todos los que tienen la app; requiere `content.edit`) o `group` (requiere `groupMembers.edit` y un `groupId`). El título está limitado a 80 caracteres y el mensaje a 240. Una fila vencida se envía con el temporizador de 1 minuto.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Lista las notificaciones programadas y recientes de la iglesia |
| POST | `/` | JWT | per audience | Crea una notificación programada, o la actualiza cuando se envía `id`. Cuerpo: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Actualizar una que ya no está pendiente devuelve 409 |
| POST | `/:id/sendNow` | JWT | per audience | Envía ahora una notificación pendiente. Devuelve 409 si ya se envió, se canceló o se está enviando |
| DELETE | `/:id` | JWT | per audience | Cancela una notificación pendiente, o quita de la lista una enviada, fallida o cancelada. Devuelve 409 mientras se está enviando |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Elimina todas las notificaciones enviadas, fallidas y canceladas de las audiencias a las que el usuario puede enviar. Devuelve `{ deleted }` |

## Recordatorios {#reminders}

Ruta base: `/messaging/reminders`

Las definiciones de recordatorios indican al motor de recordatorios cuándo notificar a las personas vinculadas a una entidad. `entityType` es `event`, `plan` o `task`; cualquier otro valor devuelve `400`. Una definición pertenece a una sola entidad (`/:entityType/:entityId`) o a un ámbito cuyas entidades heredan todas la definición (`/scope/:entityType/:scopeId`, que se usa para los recordatorios de servicio por tipo de plan). Guardar una definición cancela sus envíos pendientes que aún están en el futuro y programa nuevos envíos de inmediato. Consulte [Arquitectura de notificaciones y recordatorios](../../architecture/notifications.md) para ver el motor, los canales de entrega y las reglas de preferencias.

Cuerpo de la definición: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` son minutos antes (un arreglo o una cadena separada por comas, como `1440,60`; predeterminado `1440`), y la hora de cada envío es la fecha de la ocurrencia a `sendLocalTime` (`HH:MM` o `HH:MM:SS`, predeterminado 9:00) menos el desplazamiento. `timeZone` es una zona IANA y, si falta, se usa la de la iglesia. `channels` es un arreglo o una lista separada por comas de `push`, `email`, `in_app` y `sms`. `enabled` es `true` por defecto.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Lista las definiciones de recordatorio guardadas para una entidad |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Lista las definiciones guardadas para un ámbito |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Vista previa de un recordatorio de evento antes de guardarlo: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` es `registrants` o `group`; `unlinkedAttendeeCount` cuenta a los asistentes inscritos sin registro de persona (solo en el ámbito de inscritos), y `nextFires` enumera hasta cinco horas de envío (ISO) para ocurrencias en los próximos 14 días. Valores predeterminados: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00` y la zona horaria de la iglesia. Un evento desconocido devuelve conteos en cero con `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | Las 50 ocurrencias de recordatorio más recientes de la iglesia (pendientes, enviadas, canceladas o fallidas), con la hora de envío más reciente primero |
| GET | `/mute?entityType=` | JWT | — | Los silenciados por entidad del usuario actual, opcionalmente filtrados por un `entityType` (por ejemplo `group`). `[]` cuando el usuario no está vinculado a una persona |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Crea o actualiza la definición de recordatorio de la entidad (la definición existente de la entidad se sobrescribe). Agregar el canal `sms` a una definición que no enviaba textos también requiere `texting.send`; de lo contrario, `401`. Devuelve la definición guardada |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Crea o actualiza una definición a nivel de ámbito. Un ámbito tiene un recordatorio y, junto a él, como máximo una alerta de brecha de líder (`recipientMode: "leaderGaps"`); el `recipientMode` del cuerpo decide cuál de las dos se guarda. La misma regla de `texting.send` aplica para agregar `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Envía de inmediato a los destinatarios el recordatorio guardado de la entidad, por los canales de la definición. La definición debe estar guardada y habilitada (`400` en otro caso), y cuando sus canales incluyen `sms` quien llama también necesita `texting.send` (`401`). Los envíos programados se conservan y también se envían. Los correos enviados así cuentan para el límite de envío de correo de la iglesia. Devuelve `{ sent, textsSent, textsSkipped }`: `sent` es el número de destinatarios notificados, y `textsSkipped` cuenta a los destinatarios que no recibieron texto, por ejemplo porque no activaron los recordatorios por texto, se dieron de baja, no tienen teléfono móvil o la iglesia no tiene proveedor de mensajes de texto. Las definiciones de ámbito no se pueden enviar así |
| POST | `/mute` | JWT | — | Establece el nivel de notificación del usuario actual para una entidad. Cuerpo: `{ entityType, entityId, level? }`, donde `level` es `all` (predeterminado), `mentions` o `muted`. Guardar de nuevo para la misma entidad actualiza el nivel. `400` cuando falta `entityType` o `entityId` |
| DELETE | `/:defId` | JWT | `content.edit` | Elimina una definición y cancela sus ocurrencias pendientes. `404` cuando no se encuentra |

## Preferencias de notificación {#notification-preferences}

Ruta base: `/messaging/notificationpreferences`

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/categories` | JWT | — | Lista las categorías de notificación con sus canales predeterminados y permitidos |
| GET | `/my` | JWT | — | Carga las preferencias de notificación del usuario actual (crea los valores predeterminados si no existen) |
| POST | `/` | JWT | — | Guarda las preferencias del usuario actual. Cuerpo: cualquiera de `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, más `overrides: [{ categoryKey, channel, optedIn }]` opcional (el canal puede ser `push`, `email`, `in_app` o `sms`; las categorías bloqueadas se ignoran). `allowSms` es la aceptación del miembro para los recordatorios por texto. Todavía se acepta el cuerpo heredado en forma de arreglo de filas |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Lee la aceptación de recordatorios por texto de una persona: `{ allowSms }` (`false` cuando la persona no tiene preferencias guardadas) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Establece en nombre de una persona su aceptación de recordatorios por texto. Cuerpo: `{ allowSms }`. Solo cambia `allowSms`; si la persona no tiene una fila de preferencias, se crea una. Devuelve `{ allowSms }` |

## Conexiones {#connections}

Ruta base: `/messaging/connections`

Administra las conexiones WebSocket/en tiempo real para el chat, las conversaciones de grupo, los mensajes privados y las transmisiones en vivo. Consulta [Arquitectura en tiempo real](../../realtime.md) para ver el protocolo completo de principio a fin.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:conversationId` | Public | — | Carga todas las conexiones de una conversación |
| POST | `/` | Public | — | Registra conexiones (por lotes). Dispara una difusión de asistencia en la conversación. Elementos del cuerpo: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Actualiza el nombre para mostrar de una conexión por ID de socket. Cuerpo: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Quita una conexión de una conversación. Dispara una difusión de asistencia |

## Dispositivos {#devices}

Ruta base: `/messaging/devices`

Administra el registro de dispositivos para notificaciones push y para vincular contenido (por ejemplo, la app de Lessons en pantallas de TV).

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/enroll` | JWT | — | Registra o actualiza un dispositivo (registro push móvil). Coincide por token FCM o ID de dispositivo |
| POST | `/enrollAnon` | Public | — | Registra un dispositivo anónimo y genera un código de emparejamiento de 4 caracteres |
| POST | `/` | Public | — | Guarda dispositivos (por lotes) |
| GET | `/pair/:pairingCode` | JWT | — | Empareja un dispositivo con su código de emparejamiento. `?contentType=&contentId=` opcional para asignar contenido |
| GET | `/status/:deviceId` | Public | — | Consulta el estado de emparejamiento de un dispositivo |
| GET | `/:churchId` | JWT | — | Carga todos los dispositivos de una iglesia |
| GET | `/:churchId/person/:personId` | JWT | — | Carga todos los dispositivos de una persona |
| GET | `/:churchId/:id` | JWT | — | Carga un dispositivo por ID |
| DELETE | `/:churchId/:id` | JWT | — | Elimina un dispositivo |

### Ejemplo: registrar un dispositivo {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Contenido de dispositivos {#device-contents}

Ruta base: `/messaging/devicecontents`

Administra las asignaciones de contenido para los dispositivos emparejados (por ejemplo, qué lección se muestra en una TV).

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/deviceId/:deviceId` | JWT | — | Carga las asignaciones de contenido de un dispositivo |
| POST | `/` | JWT | — | Guarda las asignaciones de contenido de dispositivos (por lotes) |
| DELETE | `/:id` | JWT | — | Elimina una asignación de contenido de dispositivo |

## Web Push {#web-push}

Ruta base: `/messaging/webpush`

Suscripciones push del navegador (W3C Web Push con claves VAPID). Una suscripción se guarda como un registro de dispositivo, junto con los registros push móviles. Consulte [Notificaciones web push](../../web-push.md) para ver las claves, el asistente del cliente y el manejo del service worker.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: la clave pública VAPID del servidor (`""` cuando no hay ninguna) y si web push está configurado, es decir, si ambas claves VAPID están presentes |
| POST | `/subscribe` | JWT | — | Guarda la suscripción del navegador del usuario actual. Cuerpo: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` debe ser una URL `https` en un host público y `appName` toma `B1AppPwa` por defecto. Actualiza el dispositivo de la iglesia que ya contiene esa suscripción o ese endpoint (si no, crea uno), lo vincula a quien llama, y elimina las demás filas de dispositivo de la iglesia para el mismo endpoint. Devuelve `{ success: true, id }`; un cuerpo no válido devuelve `200` con `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Elimina cada fila de dispositivo que contenga un endpoint de suscripción, en cualquier iglesia. Cuerpo: `{ endpoint }`, una URL `https` de al menos 40 caracteres (de lo contrario, `{ success: false }`). No se necesita inicio de sesión; conocer la URL del endpoint es la única comprobación. Devuelve `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Elimina una suscripción por su ID de dispositivo. Devuelve `{ success: true }`. `401` cuando el dispositivo no es de quien llama o no existe |

## Mensajes de texto {#texting}

Ruta base: `/messaging/texting`

Administra los proveedores de mensajes de texto de SMS y WhatsApp, el envío de mensajes de texto a grupos y el seguimiento de entregas.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Carga los proveedores de mensajes de texto de la iglesia (las credenciales están enmascaradas) |
| GET | `/status` | JWT | — | `{ enabled, channel }` — indica si la iglesia tiene un proveedor de texto habilitado y si sus mensajes salen como `sms` o `whatsapp`. Lo puede consultar cualquier usuario de la iglesia con sesión iniciada; se usa para mostrar las opciones **Texto** solo cuando se pueden enviar mensajes |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` — la URL del webhook entrante (STOP) de la iglesia, para pegarla en el proveedor, y el token de verificación que Meta pide con WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Verificación del webhook de Meta para WhatsApp. Devuelve `hub.challenge` como texto plano cuando el token de la ruta y `hub.verify_token` coinciden con la iglesia; de lo contrario, `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook de mensajes entrantes del proveedor. `token` es un HMAC del ID de la iglesia (`401` cuando no coincide). Una respuesta que sea exactamente una palabra de baja (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) marca como `smsOptedOut` a cada persona con ese número de móvil y desactiva su `allowSms`, devolviendo `{ optedOut: <count> }`. Una respuesta `START` o `UNSTOP` borra `smsOptedOut` para esas personas y devuelve `{ optedIn: <count> }`; no vuelve a activar `allowSms`. Cualquier otra respuesta devuelve `{ optedOut: 0 }`. Un webhook de WhatsApp (`object: "whatsapp_business_account"`) puede traer varias respuestas y fallos de entrega a la vez, y devuelve `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | El número de WhatsApp de la iglesia tal como lo reporta Meta: `{ displayNumber, verifiedName, status }`, donde `status` es `CONNECTED` una vez registrado. `{ error: "number_unavailable" }` cuando no se puede contactar a Meta. `400` cuando el proveedor de la iglesia no es WhatsApp |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Registra el número en Meta para que pueda enviar. Cuerpo: `{ pin }` (6 dígitos; no se guarda). Devuelve `{ success: true }`, o `400` con el mensaje de Meta. No reintente automáticamente: Meta permite 10 intentos en 72 horas |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Las plantillas de WhatsApp de la iglesia: `{ templates, starters, languages }`. `starters` son las plantillas generales que B1 puede enviar. Cuando no se puede contactar a Meta, `templates` está vacío y `error` es `templates_unavailable`. `400` cuando el proveedor de la iglesia no es WhatsApp |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Envía una plantilla general a Meta para revisión y suscribe la aplicación a los webhooks de la cuenta. Cuerpo: `{ starter, language }`, donde `starter` es `notice` o `announcement` y `language` es `en`, `fr`, `pt_PT` o `sw`. Devuelve `{ status }`, más `webhookError` cuando la plantilla fue aceptada pero la suscripción falló. `400` con el mensaje de Meta cuando se rechaza la plantilla |
| GET | `/credits` | JWT | — | Estado de los créditos de mensajes de texto de la iglesia. Sin proveedor de texto habilitado: `{ configured: false, supported: false }`. Un proveedor distinto de MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` más los campos de crédito que reporta ese servicio, o `hasCredits: false, error: "unavailable"` cuando no se puede obtener el saldo. Solo lectura; no se usan créditos |
| GET | `/preview/:groupId` | JWT | `texting.send` | Vista previa de los destinatarios de un mensaje de texto a un grupo (conteos de elegibles, dados de baja y sin teléfono) |
| POST | `/preview` | JWT | `texting.send` | Vista previa de los destinatarios de un mensaje de texto a personas concretas. Cuerpo: `{ personIds }`. Devuelve solo conteos: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Las personas que comparten un número móvil cuentan una vez en `eligibleCount`. No se envía nada |
| GET | `/sent` | JWT | `texting.send` | Carga todos los registros de mensajes de texto enviados de la iglesia |
| GET | `/sent/:id/details` | JWT | `texting.send` | Carga un mensaje de texto enviado con los registros de entrega por destinatario |
| POST | `/providers` | JWT | `texting.send` | Guarda los proveedores de mensajes de texto (por lotes). Cifra las credenciales de API |
| POST | `/send` | JWT | `texting.send` | Envía un SMS a los miembros elegibles de un grupo, o a personas concretas. Cuerpo: `{ groupId, message }` o `{ personIds, message }` (se usa `groupId` cuando se envían ambos). Los campos de combinación (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) se resuelven por destinatario. El envío continúa en segundo plano cuando tarda más de unos 10 segundos (ver [Envíos que tardan más](#sends-that-take-longer)). `400` cuando el cuerpo está incompleto, la iglesia no tiene un proveedor de mensajes de texto habilitado, no hay destinatarios elegibles, o todos los envíos fallan por falta de créditos (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Progreso de un mensaje de texto grupal, con la misma forma que la respuesta de `/send`. `404` para un trabajo desconocido |
| POST | `/sendPerson` | JWT | `texting.send` | Envía un SMS a una sola persona. Cuerpo: `{ personId, message, personName? }`. El texto va al teléfono móvil del registro de la persona; un `phoneNumber` en el cuerpo se ignora. Los campos de combinación se resuelven, y el texto resuelto es el que se registra. Devuelve `{ recipientCount, successCount, failCount }`, más `error` (con `200`) cuando el proveedor no logra enviar. `404` cuando no se encuentra la persona; `400` cuando faltan `personId` o `message`, la persona no tiene teléfono móvil o se dio de baja de los mensajes de texto, la iglesia no tiene un proveedor habilitado, o no le quedan créditos (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Elimina un proveedor de mensajes de texto |

### Ejemplo: enviar un mensaje de texto a un grupo {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Envíos que tardan más {#sends-that-take-longer}

Esto aplica a `POST /messaging/texting/send` y `POST /messaging/emailTemplates/send`. La solicitud envía durante unos 10 segundos y luego responde. Si `finished` es `false`, `pendingCount` personas siguen esperando y un temporizador de un minuto envía el resto; consulta `GET /send/:jobId` bajo la misma ruta base para ver el progreso. No vuelvas a llamar a `/send`.

Pasa un `sendKey` (de 16 a 64 letras, dígitos, `-` o `_`), nuevo para cada mensaje, para que los reintentos sean seguros. Una segunda solicitud con la misma clave devuelve el progreso del primer trabajo en lugar de volver a enviar.

## Plantillas de correo {#email-templates}

Ruta base: `/messaging/emailTemplates`

Administra plantillas de correo reutilizables y el envío de correos con plantilla a grupos.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Carga todas las plantillas de correo de la iglesia |
| GET | `/:id` | JWT | — | Carga una sola plantilla de correo por ID |
| GET | `/mergeFields` | JWT | — | Lista los campos de combinación que puede usar una plantilla: `[{ key, label }]`, por ejemplo `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | El estado de correo de grupos de la iglesia: `{ approved, paused, remaining, requested }`. El diálogo Enviar correo de B1Admin y la acción **Enviar correo** del flujo de trabajo lo usan para advertir cuando el correo no se enviará |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Pide a soporte que apruebe a la iglesia para el correo de grupos (como máximo una vez por iglesia por semana) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Vista previa de la entrega de correo para un grupo (conteo de destinatarios elegibles, miembros sin correo y `optedOutCount`, miembros que se dieron de baja del correo del grupo) |
| POST | `/preview` | JWT | `groupMembers.edit` | Vista previa de la entrega de correo a personas concretas. Cuerpo: `{ personIds }`. Devuelve `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. No se envía nada |
| POST | `/` | JWT | `groupMembers.edit` | Crea o actualiza plantillas de correo (por lotes) |
| POST | `/send` | JWT | `groupMembers.edit` | Envía un correo con plantilla a los miembros de un grupo, o a personas concretas. Cuerpo: `{ subject, htmlContent, groupId }` o `{ subject, htmlContent, personIds }` (se usa `groupId` cuando se envían ambos), más `sendCopy` opcional para enviar al remitente una copia por correo; la respuesta incluye entonces `copySent` (true o false) una vez que se envió al menos un correo. `400` cuando falta `subject` o `htmlContent`, no se envía ni `groupId` ni `personIds`, ningún destinatario tiene dirección de correo, o todos los que tienen una se dieron de baja del correo de grupos. El envío continúa en segundo plano cuando tarda más de unos 10 segundos (ver [Envíos que tardan más](#sends-that-take-longer)). `403` con `code: "emailNotApproved"` cuando la iglesia no ha sido aprobada para el correo de grupos. `429` con `code: "emailPaused"` cuando el correo de grupos está en pausa para la iglesia, y `429` cuando el envío superaría el límite de envío actual de la iglesia |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Progreso de un correo de grupo, con la misma forma que la respuesta de `/send`. `404` para un trabajo desconocido |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Elimina una plantilla de correo. El segmento `churchId` es obligatorio en la ruta pero no se usa: la plantilla se elimina de la iglesia de quien llama |

### Ejemplo: enviar un correo a un grupo {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Campos de combinación admitidos:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Darse de baja {#unsubscribe}

Ruta base: `/messaging/unsubscribe`

Las páginas detrás del enlace **Unsubscribe** del correo de grupo. El token firmado en la ruta es la autorización y no caduca. Solo cambia la preferencia **Group Email** del destinatario, junto con la de cualquier persona de la iglesia que comparta su dirección de correo.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Public | — | Una página HTML que pide a la persona que confirme. No cambia nada, porque los escáneres de correo abren todos los enlaces. `400` para un token no válido |
| POST | `/:churchId/:personId/:token` | Public | — | Da de baja, o vuelve a suscribir con `?action=subscribe`. Devuelve una página HTML. Las apps de correo llaman a esto para su propio botón de Unsubscribe de un clic (RFC 8058) |

## IPs bloqueadas {#blocked-ips}

Ruta base: `/messaging/blockedips`

(heredado) Bloqueo de IP para el chat de transmisiones en vivo. El cliente de B1App ya no llama a `POST /`; el bloqueo de IP se eliminó en la migración a la entrega unificada. La ruta `/clear` todavía la invoca de servidor a servidor `StreamingServiceController` cuando se guardan servicios de transmisión.

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | (heredado) Guarda IPs bloqueadas (por lotes). Sin cliente activo |
| POST | `/clear` | JWT | — | Borra todas las IPs bloqueadas de servicios específicos. Cuerpo: `[{ serviceId, churchId }]` |

## Registros de entrega {#delivery-logs}

Ruta base: `/messaging/deliverylogs`

Registra el estado de entrega de los mensajes enviados (SMS, notificaciones push y correo).

| Método | Ruta | Auth | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Carga los registros de entrega por tipo de contenido e ID |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Carga los registros de entrega de una persona. `?startDate=&endDate=` opcionales para filtrar |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Indica si el evento de correo más reciente de la persona fue un rebote: `{ bounced: false }`, o `{ bounced: true, address, date }`. Da la advertencia de rebote en un perfil sin exponer el registro completo de entregas |
| GET | `/person/:personId/failures` | JWT | `people.edit` | Las 25 entregas fallidas más recientes de la persona, de la más nueva a la más antigua: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. El contenido del mensaje nunca se devuelve |
| GET | `/recent` | JWT | `messaging.admin` | Carga los registros de entrega recientes de la iglesia. `?limit=` opcional (predeterminado 100, máximo 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Carga un registro de entrega por ID |

## Páginas relacionadas {#related-pages}

- [Arquitectura en tiempo real](../../realtime.md) -- protocolo WebSocket, suscripciones a salas y el marco de entrega unificada
- [Notificaciones web push](../../web-push.md) -- registro y entrega de push en el navegador
- [Arquitectura de notificaciones y recordatorios](../../architecture/notifications.md) -- el embudo de entrega, el motor de recordatorios y las preferencias de notificación
- [Endpoints de membresía](./membership.md) -- personas, grupos, roles e identidad central
- [Endpoints de asistencia](./attendance.md) -- seguimiento de servicios y visitas
- [Autenticación y permisos](./authentication.md) -- flujo de inicio de sesión, JWT, OAuth, modelo de permisos
- [Estructura de módulos](../module-structure.md) -- patrones de organización del código

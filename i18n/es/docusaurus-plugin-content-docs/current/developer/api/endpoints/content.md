---
title: "Endpoints de Contenido"
description: "Referencia de endpoints de la API de Contenido de ChurchApps: páginas web, entradas de blog, sermones, eventos, registros, reservas de salas y recursos, archivos, almacenamiento, búsquedas bíblicas y canciones."
---

# Endpoints de Contenido

<div class="article-intro">

El módulo de Contenido gestiona las páginas del sitio web, secciones, elementos, bloques, publicaciones del blog, redirecciones, sermones, listas de reproducción, servicios de streaming, eventos, RSVP, registros a eventos y sus pagos, reservas de salas y recursos con su flujo de aprobación, calendarios curados, archivos, proveedores de almacenamiento propio, galerías, traducciones de la Biblia y búsquedas de versículos, canciones, arreglos, estilos globales, fotos de stock y configuraciones. Es el módulo más grande de la API y da soporte al CMS, a los medios y streaming, al calendario y los registros a eventos, a la planificación de la adoración y a las funciones de la Biblia en todas las aplicaciones de ChurchApps.

</div>

**Ruta base:** `/content`

## Páginas

Ruta base: `/content/pages`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:churchId/tree?url=&id=` | Public | — | Carga el árbol completo de la página (secciones, elementos, bloques) por URL o ID. Elimina los IDs internos cuando se obtiene por URL. Las consultas por URL aplican `pages.visibility`: una página restringida devuelve `{ restricted: true, visibility }` a menos que el JWT (opcional) cumpla la condición |
| GET | `/public/:churchId` | Public | — | Enumera las páginas públicas (`url`, `title`, `metaDescription`); solo `visibility = everyone` |
| GET | `/:id` | JWT | — | Obtiene una página por ID |
| GET | `/` | JWT | — | Enumera todas las páginas de la iglesia |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica una página con todas sus secciones y elementos |
| POST | `/temp/ai` | JWT | Content.Edit | Guarda una página generada por IA (página, secciones y elementos en una sola llamada) |
| POST | `/importTree` | JWT | Content.Edit | Crea una página a partir de un árbol anidado (`title`, `url`, `sections[].elements[]…`). Siempre inserta bajo la iglesia de quien llama; los ids del cuerpo se ignoran. Las filas deben incluir sus hijos `column`. Máximo 30 secciones / 500 elementos |
| POST | `/` | JWT | Content.Edit | Crea o actualiza páginas (por lote) |
| POST | `/:id/publish` | JWT | Content.Edit | Publica una página: guarda una instantánea de sus secciones y elementos actuales. Las solicitudes públicas del árbol sirven entonces esa instantánea, mientras que los editores siguen viendo la copia de trabajo. Devuelve `{ publishedAt }`. `404` si la página no existe |
| POST | `/:id/discard` | JWT | Content.Edit | Descarta los cambios no publicados: reemplaza las secciones y elementos de trabajo de la página con la instantánea publicada. Devuelve `{ success: true }`. `400` si la página no tiene una versión publicada |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una página |
| DELETE | `/:id/published` | JWT | Content.Edit | Elimina la instantánea publicada de una página (borra `publishedAt`), de modo que las solicitudes públicas del árbol vuelvan a servir la copia de trabajo |

### Ejemplo: cargar el árbol de una página

```
GET /content/pages/abc-church-id/tree?url=/about
```

```json
{
  "name": "About",
  "url": "/about",
  "sections": [
    {
      "background": "#FFFFFF",
      "textColor": "dark",
      "elements": [
        { "elementType": "textWithPhoto", "answers": { "text": "Welcome" } }
      ]
    }
  ]
}
```

## Secciones

Ruta base: `/content/sections`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una sección por ID |
| POST | `/duplicate/:id?convertToBlock=` | JWT | Content.Edit | Duplica una sección o la convierte en un bloque reutilizable |
| POST | `/` | JWT | Content.Edit | Crea o actualiza secciones (por lote). Actualiza automáticamente el orden |
| POST | `/tree` | JWT | Content.Edit | Crea una sección con todo su árbol anidado de elementos en una sola llamada. Cuerpo: `{ section }`, donde `section` incluye un `pageId` o `blockId` y `elements[]` anidados. Siempre inserta filas nuevas bajo la iglesia de quien llama; los ids del cuerpo se ignoran. Devuelve la sección guardada y actualiza automáticamente el orden. `400` con `errors[]` cuando faltan `pageId` y `blockId`, cuando un valor de `answersJSON`, `stylesJSON` o `animationsJSON` no es JSON válido, o cuando las respuestas de un elemento no pasan la validación |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una sección (actualiza automáticamente el orden) |

## Elementos

Ruta base: `/content/elements`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un elemento por ID |
| POST | `/duplicate/:id` | JWT | Content.Edit | Duplica un elemento con todos sus hijos |
| POST | `/` | JWT | Content.Edit | Crea o actualiza elementos (por lote). Administra automáticamente las columnas de fila y las diapositivas del carrusel |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un elemento |

## Bloques

Ruta base: `/content/blocks`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un bloque por ID |
| GET | `/` | JWT | — | Enumera todos los bloques |
| GET | `/:churchId/tree/:id` | Public | — | Carga el árbol completo del bloque con secciones y elementos |
| GET | `/blockType/:blockType` | JWT | — | Carga bloques por tipo (por ejemplo, footerBlock, elementBlock) |
| GET | `/public/footer/:churchId` | Public | — | Carga el árbol del bloque de pie de página de una iglesia |
| POST | `/` | JWT | Content.Edit | Crea o actualiza bloques |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un bloque |

## Enlaces

Ruta base: `/content/links`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — (People.View for person links) | Obtiene un enlace por ID. Un enlace de la categoría `personLink` (un enlace en el registro de una persona) devuelve `401` sin People.View |
| GET | `/` | JWT | — (People.View for person links) | Enumera todos los enlaces. Filtro opcional `?category=`. Los enlaces de persona se omiten salvo que se solicite `?category=personLink&linkData=` (el id de la persona), lo que requiere People.View |
| GET | `/church/:churchId/filtered?category=` | JWT | — | Carga los enlaces filtrados por visibilidad (everyone, visitors, members, staff, groups) |
| GET | `/church/:churchId?category=` | Public | — | Carga los enlaces de una iglesia por categoría (público) |
| POST | `/` | JWT | Content.Edit (People.Edit for person links) | Crea o actualiza enlaces (por lote). Ordena automáticamente por categoría. Un lote de enlaces `personLink` necesita People.Edit en su lugar, y cada uno debe incluir `linkData` (el id de la persona). Los enlaces de persona no pueden mezclarse con otros enlaces en un mismo lote, y un enlace existente no puede moverse dentro o fuera de la categoría `personLink` (`401`) |
| DELETE | `/:id` | JWT | Content.Edit (People.Edit for person links) | Elimina un enlace |

## Estilos globales

Ruta base: `/content/globalStyles`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/church/:churchId` | Public | — | Carga los estilos globales de una iglesia (devuelve los valores predeterminados si no hay ninguno) |
| GET | `/:id` | JWT | — | Obtiene un registro de estilos globales por ID |
| GET | `/` | JWT | — | Carga los estilos globales de la iglesia autenticada |
| POST | `/` | JWT | Content.Edit | Crea o actualiza estilos globales |
| DELETE | `/:id` | JWT | Content.Edit | Elimina estilos globales |

## Historial de páginas

Ruta base: `/content/pageHistory`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/page/:pageId` | JWT | Content.Edit | Enumera las entradas de historial de una página |
| GET | `/block/:blockId` | JWT | Content.Edit | Enumera las entradas de historial de un bloque |
| GET | `/:id` | JWT | Content.Edit | Obtiene una entrada de historial por ID |
| POST | `/` | JWT | Content.Edit | Guarda una instantánea de página o bloque. Limpia periódicamente las entradas de más de 30 días |
| POST | `/restore/:id` | JWT | Content.Edit | Restaura una página o bloque desde una instantánea del historial (elimina el contenido actual y lo vuelve a crear a partir de la instantánea) |
| POST | `/restoreSnapshot` | JWT | Content.Edit | Restaura desde un objeto de instantánea incluido en la solicitud. Cuerpo: `{ pageId, blockId, snapshot }` |

## Publicaciones (blog)

Ruta base: `/content/posts`

Las publicaciones del blog son filas independientes: `title`, `slug` (único por iglesia), `excerpt`, `content` (cuerpo en markdown), `authorId`, `photoUrl`, `publishDate`, `category` y `tags`. `category` se recorta al guardar una publicación. Una publicación se publica cuando `publishDate` tiene un valor y es una fecha pasada. Los endpoints de lectura añaden a cada publicación un `authorName` obtenido de `authorId`. Consulte [Arquitectura del creador de sitios web](../../architecture/website-builder.md#blog).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/public/:churchId?category=&tag=&page=&pageSize=` | Public | — | Enumera las publicaciones publicadas, paginadas (máximo 50 por página). Repita `category` (`?category=A&category=B`, hasta 50) para devolver publicaciones en cualquiera de las categorías listadas; la comparación ignora los espacios al inicio y al final |
| GET | `/public/:churchId/categories` | Public | — | Categorías distintas de las publicaciones publicadas, recortadas y ordenadas alfabéticamente |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtiene una publicación publicada por slug |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Fuente RSS 2.0 de las publicaciones publicadas (los enlaces se construyen como `{siteUrl}/blog/{slug}`) |
| GET | `/:id` | JWT | — | Obtiene una publicación por ID. Devuelve `null` para una publicación en borrador o programada, a menos que quien llama tenga Content.Edit |
| GET | `/` | JWT | — | Enumera todas las publicaciones de la iglesia. Quienes llaman sin Content.Edit solo reciben las publicaciones publicadas que pueden leer |
| POST | `/` | JWT | Content.Edit | Crea o actualiza publicaciones (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una publicación |

## Redirecciones

Ruta base: `/content/redirects`

Redirecciones de URL por iglesia (`fromPath` → `toPath`), con un límite de 200 por iglesia. Las rutas se normalizan (en minúsculas, con barra inicial y sin barra final), y `fromPath` es único por iglesia. B1App las resuelve cuando se produciría un 404 y emite un HTTP 308.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/public/:churchId?path=` | Public | — | Resuelve una ruta (o enumera todas las redirecciones cuando se omite `path`) |
| GET | `/:id` | JWT | — | Obtiene una redirección por ID |
| GET | `/` | JWT | — | Enumera todas las redirecciones de la iglesia |
| POST | `/` | JWT | Content.Edit | Crea o actualiza redirecciones. Rechaza `fromPath = toPath` y aplica el límite de 200 filas |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una redirección |

## Sermones

Ruta base: `/content/sermons`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/public/freeshowSample` | JWT | — | Obtiene una estructura de ejemplo de lista de reproducción de FreeShow |
| GET | `/public/tvWrapper/:churchId` | JWT | — | Obtiene el contenedor de la aplicación de TV con las fuentes de sermón, lección y FreeShow |
| GET | `/public/tvFeed/:churchId/:sermonId` | Public | — | Obtiene un solo sermón como lista de reproducción de feed de TV |
| GET | `/public/tvFeed/:churchId` | Public | — | Obtiene todas las listas de reproducción o sermones públicos como feed de TV |
| GET | `/public/:churchId` | Public | — | Enumera todos los sermones públicos de una iglesia |
| GET | `/public/download/:churchId/:sermonId` | Public | — | Redirección `302` al archivo multimedia de un sermón publicado: su `audioUrl`, o su `videoUrl` cuando apunta directamente a un archivo `.mp3`, `.m4a` o `.mp4`. Un archivo subido a los archivos de sermones de la iglesia en el almacenamiento S3 de la plataforma recibe un enlace firmado de corta duración que se descarga con el título del sermón. `404` cuando el sermón no existe, aún no está publicado o no tiene una URL multimedia directa |
| GET | `/rss/:churchId?siteUrl=` | Public | — | Feed RSS 2.0 de podcast (`application/rss+xml`, con etiquetas de iTunes) de los sermones publicados de la iglesia que tienen un archivo multimedia directo (la misma regla que la ruta de descarga). Los enlaces de los elementos se construyen como `{siteUrl}/sermons/{id}`. El título viene de la configuración `podcastTitle` (el nombre de la iglesia si no se establece) y la imagen de `podcastImage` (el logotipo de la iglesia si no se establece) |
| GET | `/timeline?sermonIds=` | JWT | — | Carga datos de línea de tiempo para sermones |
| GET | `/lookup?videoType=&videoData=` | Public | — | Busca los metadatos de un sermón en YouTube o Vimeo |
| GET | `/socialSuggestions?youtubeVideoId=` | JWT | StreamingServices.Edit | Genera sugerencias de publicaciones para redes sociales con IA a partir de los subtítulos del sermón |
| GET | `/outline?url=&title=&author=` | JWT | StreamingServices.Edit | Genera un esquema de lección con IA a partir de una URL |
| GET | `/youtubeImport/:channelId` | JWT | StreamingServices.Edit | Importa videos de un canal de YouTube. Las entidades HTML que la API de búsqueda de YouTube incluye en los títulos y las descripciones (como `&amp;` y `&#39;`) se decodifican |
| GET | `/vimeoImport/:channelId` | JWT | StreamingServices.Edit | Importa videos de un canal de Vimeo |
| GET | `/:id` | JWT | — | Obtiene un sermón por ID |
| GET | `/` | JWT | — | Enumera todos los sermones |
| POST | `/` | JWT | StreamingServices.Edit | Crea o actualiza sermones. Acepta un arreglo o un solo objeto de sermón (siempre devuelve un arreglo); un cuerpo vacío devuelve 400. Admite la subida de miniaturas en base64 |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina un sermón |

### Ejemplo: buscar un sermón de YouTube

```
GET /content/sermons/lookup?videoType=youtube&videoData=dQw4w9WgXcQ
```

```json
{
  "title": "Sunday Service - Faith in Action",
  "description": "Pastor John speaks about faith...",
  "thumbnail": "https://img.youtube.com/vi/dQw4w9WgXcQ/default.jpg",
  "duration": 2400,
  "publishDate": "2025-01-15T10:00:00Z"
}
```

## Listas de reproducción

Ruta base: `/content/playlists`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una lista de reproducción por ID |
| GET | `/` | JWT | — | Enumera todas las listas de reproducción |
| GET | `/public/:churchId` | Public | — | Enumera todas las listas de reproducción públicas de una iglesia |
| POST | `/` | JWT | StreamingServices.Edit | Crea o actualiza listas de reproducción (por lote, admite la subida de miniaturas en base64) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina una lista de reproducción |

## Servicios de streaming

Ruta base: `/content/streamingServices`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id/hostChat` | JWT | Chat.Host | Obtiene el ID cifrado de la sala de chat del anfitrión para un servicio |
| GET | `/` | JWT | — | Enumera todos los servicios de streaming. Limpia automáticamente los servicios vencidos no recurrentes y avanza los recurrentes |
| POST | `/` | JWT | StreamingServices.Edit | Crea o actualiza servicios de streaming (por lote) |
| DELETE | `/:id` | JWT | StreamingServices.Edit | Elimina un servicio de streaming (también borra las IP bloqueadas) |

## Feeds de podcast

Ruta base: `/content/podcast`

Lee un feed de podcast de terceros para el elemento de podcast del sitio web. El feed de podcast de sermones propio de la iglesia es `GET /content/sermons/rss/:churchId`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/feed?url=` | Public | — | Obtiene un feed RSS de podcast y lo devuelve como JSON: `{ title, description, image, link, author, episodes }`, con cada episodio como `{ guid, title, pubDate, description, audioUrl, audioType, duration, image, episodeNumber, link }` (`duration` en segundos; primeros 200 episodios). Los resultados se guardan en caché durante 15 minutos. `400` cuando falta `url`, no es `http`/`https`, o apunta a un host bloqueado o privado; `422` cuando la respuesta no es un feed RSS; `502` cuando no se puede cargar el feed |

## Eventos {#events}

Ruta base: `/content/events`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/timeline/group/:groupId?eventIds=` | JWT | — | Carga los eventos de línea de tiempo de un grupo (incluye las fechas de excepción, para poder omitir las ocurrencias eliminadas) |
| GET | `/timeline?eventIds=` | JWT | — | Carga los eventos de línea de tiempo de los grupos del usuario actual (incluye las fechas de excepción) |
| GET | `/registerable` | JWT | — | Enumera los eventos de la iglesia que tienen `registrationEnabled` activado, ordenados por inicio |
| GET | `/requests/mine` | JWT | — | Enumera las solicitudes de evento que envió quien llama (eventos cuyo `requestedBy` es la persona de quien llama), con la fecha de inicio más reciente primero. Cada evento incluye un arreglo `bookings` con sus reservas de sala y de recurso (`roomName` / `resourceName`, `status`) |
| GET | `/requests/person/:personId` | JWT | Content.Edit or Calendars.Admin | Igual que `/requests/mine`, para otra persona |
| GET | `/pending` | JWT | Content.Edit or Calendars.Admin | Enumera las solicitudes de evento pendientes de aprobación (`approvalStatus` = `pending`), ordenadas por inicio |
| GET | `/resolved` | JWT | Content.Edit or Calendars.Admin | Enumera las solicitudes de evento aprobadas y rechazadas, con la fecha de inicio más reciente primero |
| GET | `/subscribe/mine` | JWT | — | Obtiene las credenciales personales del feed de calendario de quien llama: `{ churchId, personId, token }`. Si se pasan los tres a `GET /subscribe` (`?churchId=&personId=&token=`) se devuelve el feed ICS de esa persona; un token incorrecto recibe `401`. El token es una firma ligada a la iglesia y a la persona, y no caduca. `400` cuando el usuario no tiene registro de persona |
| GET | `/subscribe?churchId=&groupId=&roomId=&curatedCalendarId=&personId=&token=` | Public | — | Suscribe a los eventos como feed de calendario ICS (`text/calendar`). `churchId` es obligatorio (`400` sin él), junto con uno de: `groupId` (los eventos públicos del grupo); `roomId` (los eventos con una reserva aprobada de esa sala, donde los eventos que no son públicos aparecen como "Reserved" sin descripción ni ubicación); `curatedCalendarId` (los eventos públicos de ese calendario curado); o `personId` con el `token` de `/subscribe/mine` (los eventos próximos y recurrentes de los grupos de la persona, más los eventos públicos de los calendarios curados de la iglesia; `401` cuando falta el token o es incorrecto). Cuando se envían varios, se usa el primero en ese orden |
| GET | `/group/:groupId` | JWT | — | Obtiene los eventos de un grupo (incluye las fechas de excepción) |
| GET | `/public/tag/:churchId/:tag` | Public | — | Enumera los eventos públicos cuyos `tags` contienen la etiqueta indicada, ordenados por inicio. Se omite `confirmationMessage` |
| GET | `/public/registerable/:churchId` | Public | — | Enumera los eventos de la iglesia que tienen `registrationEnabled` activado, ordenados por inicio. Se omite `confirmationMessage` |
| GET | `/public/group/:churchId/:groupId` | Public | — | Obtiene los eventos públicos de un grupo |
| GET | `/public/:churchId/:id` | Public | — | Obtiene un evento para su página pública, con `roomNames` (salas de las reservas que no están rechazadas). Devuelve `null` para eventos pendientes o rechazados, y para eventos privados que no aceptan registros |
| GET | `/public/:churchId/:id/ical` | Public | — | Descarga ese evento como archivo `.ics` (`text/calendar`, con las fechas de excepción aplicadas). `404` cuando el evento está oculto según las mismas reglas |
| GET | `/holidays?start=&end=` | JWT | — | Enumera los días festivos de un rango de fechas como `[{ date, name }]` (`date` tiene formato `YYYY-MM-DD`), a partir de un conjunto fijo de festivos de EE. UU. `start` toma por defecto la fecha de hoy y `end` un año después de `start` |
| GET | `/:id` | JWT | — | Obtiene un evento por ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o actualiza eventos (por lote). Sin Content.Edit ni Calendars.Admin, cada evento del lote debe incluir el `groupId` de un grupo que quien llama dirige, y un evento que se actualiza debe pertenecer ya a un grupo que quien llama dirige (de lo contrario, `401`) |
| POST | `/conflicts` | JWT | — | Comprueba un evento propuesto y sus reservas de sala o recurso en busca de conflictos antes de guardarlo. Cuerpo: `{ eventId?, start, end, recurrenceRule?, setupMinutes?, teardownMinutes?, startTime?, endTime?, roomIds, resources: [{ resourceId, quantity }], timeZone? }`. Devuelve un arreglo de `{ type, roomId, resourceId, blockoutId, conflictingEventId, conflictingEventTitle, date, message }`, donde `type` es `room` (ya reservada), `resource` (no queda suficiente cantidad) o `blockout`; un arreglo vacío significa que no hay conflictos. Se ignoran las reservas rechazadas y las del propio `eventId`, y los eventos recurrentes se comprueban con un año de antelación |
| POST | `/request` | JWT | — | Envía una solicitud de evento. Cuerpo: `{ title, description?, location?, start, end, allDay?, recurrenceRule?, groupId?, roomIds?, resources?: [{ resourceId, quantity }] }`. Crea un evento privado con `approvalStatus` = `pending` y `requestedBy` asignado a quien llama, más una reserva por cada sala y recurso (hasta 50 de cada uno; los ids desconocidos se omiten). `groupId` solo se conserva cuando quien llama pertenece a ese grupo o tiene Content.Edit. Devuelve `{ event, bookings }`. `401` cuando el usuario no tiene registro de persona |
| POST | `/ical` | JWT | Content.Edit | Crea eventos en bloque a partir de un archivo iCalendar. Cuerpo: `{ ics, groupId, visibility? }`, donde `ics` es el texto del archivo y `visibility` por defecto es `public`. Crea un evento en el grupo por cada `VEVENT` (hasta 500) con su título, descripción, ubicación, inicio, fin, marca de día completo y regla de recurrencia; las horas sin un `TZID` utilizable se leen en la zona horaria de la iglesia. Devuelve los eventos creados. `400` cuando falta `ics` o `groupId` |
| POST | `/:id/approve` | JWT | Content.Edit or Calendars.Admin | Aprueba una solicitud de evento: establece `approvalStatus` en `approved`, registra `resolvedBy` y `resolvedDate`, hace público el evento y notifica a quien lo solicitó. `404` si el evento no existe |
| POST | `/:id/reject` | JWT | Content.Edit or Calendars.Admin | Rechaza una solicitud de evento: establece `approvalStatus` en `rejected`, hace privado el evento y notifica a quien lo solicitó. Cuerpo: `{ reason? }` (opcional; los primeros 500 caracteres se añaden a la notificación). `404` si el evento no existe |
| POST | `/:id/requester` | JWT | Content.Edit or Calendars.Admin | Reasigna una solicitud a otra persona. Cuerpo: `{ personId }`. Establece `requestedBy` en cada reserva del evento y, cuando el evento es en sí una solicitud (tiene `approvalStatus`), también en el evento. Devuelve `{ event, bookings }`. `404` si el evento no existe; `400` cuando falta `personId` o no es una persona de la iglesia |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Elimina un evento y sus reservas. Los líderes del grupo del evento pueden eliminarlo, y quien lo solicitó puede retirar su propia solicitud pendiente |

Los registros de eventos incluyen `photoUrl` (la foto del evento en formato 16:9 que se muestra en la página pública del evento y en las tarjetas de eventos próximos), `tags` (separadas por comas, usadas por el filtro de etiquetas del elemento Calendario del sitio web) y `notesViewRole` / `notesPostRole` (`staff` cuando es `null`, `leaders` o `members`), que controlan la conversación `eventNote` del evento. Consulte [Control de acceso a las notas de grupos y eventos](./messaging.md#group-and-event-notes-access-control). Las respuestas de eventos curados públicos también incluyen el `photoUrl` y los `tags` de cada evento.

Una solicitud de evento (`POST /request`) es un evento con `approvalStatus` = `pending` y una persona como `requestedBy`. Permanece en `GET /pending` hasta que alguien con Content.Edit o Calendars.Admin la aprueba o la rechaza. Aprobar o rechazar el evento no cambia sus reservas de sala y de recurso, que tienen su propio estado; consulte [Reservas de eventos](#event-bookings).

## RSVP de eventos

Ruta base: `/content/events`

Los RSVP pertenecen a los eventos de grupo y se guardan por ocurrencia: una respuesta (`yes`, `no` o `maybe`) por persona para cada `occurrenceStart`. "Miembro del grupo" en lo que sigue se refiere a un miembro del grupo del evento.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/rsvps/group/:groupId?from=&to=` | JWT | Group member | Recuentos de RSVP de los eventos del grupo en un rango de fechas (por defecto: desde ahora hasta 90 días después). Devuelve una entrada por cada ocurrencia que tiene respuestas: `{ eventId, occurrenceStart, yes, no, maybe, mine }`, donde `mine` es la respuesta propia de quien llama o `null` |
| GET | `/:eventId/rsvps?occurrenceStart=` | JWT | Groups.Edit or group leader | Enumera las respuestas de una ocurrencia: `[{ id, personId, response, occurrenceStart }]`. `400` sin `occurrenceStart`; `404` si el evento no existe |
| POST | `/:eventId/rsvp` | JWT | Group member | Establece la respuesta propia de quien llama para una ocurrencia. Cuerpo: `{ occurrenceStart, response }`. Al volver a guardar, reemplaza la respuesta anterior. `400` cuando el evento tiene `rsvpDisabled` activado, falta `occurrenceStart` o `response` no es `yes`, `no` o `maybe`; `404` si el evento no existe |
| DELETE | `/:eventId/rsvp?occurrenceStart=` | JWT | Group member | Elimina la respuesta propia de quien llama para una ocurrencia. `400` sin `occurrenceStart`; `404` si el evento no existe |

## Excepciones de eventos

Ruta base: `/content/eventExceptions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una excepción de evento por ID |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o actualiza excepciones de evento (por lote). Los líderes solo pueden añadir excepciones a eventos de grupos que dirigen |
| DELETE | `/:id` | JWT | Content.Edit, Calendars.Admin, or group leader | Elimina una excepción de evento |

## Reservas de eventos {#event-bookings}

Ruta base: `/content/eventBookings`

Una reserva aparta una sala, o una cantidad de un recurso, para un evento, y tiene un `status` de `pending`, `approved` o `rejected`. Las reservas conectan las rutas de solicitud de eventos de [Eventos](#events) con las secciones [Salas](#rooms), [Recursos](#resources), [Bloqueos de calendario](#calendar-blockouts) y [Plantillas de eventos](#event-templates) de más abajo. Una nueva reserva se aprueba de inmediato cuando su sala o recurso no tiene `approvalGroupId`, o cuando la persona que la hace pertenece a ese grupo; de lo contrario, permanece `pending` hasta que un miembro del grupo de aprobación, o alguien con Content.Edit o Calendars.Admin, la apruebe o la rechace. Una tarea programada envía por correo las nuevas reservas pendientes a los miembros del grupo de aprobación como resumen. Los bloqueos marcan los momentos en que una sala, un recurso o todo el recinto no está disponible, y la comprobación de conflictos (`POST /content/events/conflicts`) los informa junto con las reservas que se solapan. Las plantillas son preajustes guardados para nuevos eventos (título, descripción, duración, visibilidad, salas y recursos); la API solo las almacena.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/event/:eventId` | JWT | — | Enumera las reservas de un evento, cada una con `roomName` o `resourceName` |
| GET | `/calendar?startTime=&endTime=&roomId=&resourceId=` | JWT | — | Enumera las reservas que no están rechazadas, para un calendario de disponibilidad. Cada fila añade `eventTitle`, `eventStart`, `eventEnd`, `eventRecurrenceRule`, `roomName` y `resourceName`. Los eventos únicos se devuelven cuando se solapan con la ventana (por defecto: desde ahora hasta un año después); los eventos recurrentes siempre se devuelven y el cliente los expande. `roomId` y `resourceId` son filtros opcionales |
| GET | `/pending` | JWT | — | Bandeja de aprobaciones: reservas pendientes, la solicitud más antigua primero, con detalles del evento, la sala y el recurso, y un arreglo `conflicts` (con la misma forma que `POST /content/events/conflicts`). Quienes llaman con Content.Edit o Calendars.Admin ven todas las reservas pendientes; los demás solo ven las de salas o recursos cuyo grupo de aprobación pertenecen |
| GET | `/resolved` | JWT | — | Historial de aprobaciones: reservas aprobadas y rechazadas, las resueltas más recientemente primero, limitadas a las mismas reservas que `/pending` |
| POST | `/` | JWT | Content.Edit, Calendars.Admin, or group leader | Crea o actualiza reservas (por lote). Cada elemento tiene un `eventId`, un `roomId` o un `resourceId` (`400` si se envían ambos), una `quantity` (por defecto 1) y, opcionalmente, `setupMinutes` / `teardownMinutes` (margen alrededor de cada ocurrencia) o `startTime` / `endTime` (una ventana absoluta que se usa en lugar de las horas del evento). Los líderes solo pueden reservar para eventos de grupos que dirigen. Una nueva reserva registra a quien llama como `requestedBy` y obtiene su estado según la regla del grupo de aprobación descrita arriba. Una actualización guarda solo `quantity`, `status`, los minutos de preparación y limpieza, y `startTime` / `endTime`: el evento, la sala y el recurso de una reserva quedan fijos una vez creada, y solo quienes tienen Content.Edit o Calendars.Admin pueden establecer `status` (para un líder se conserva, o se vuelve a calcular cuando cambian la cantidad, los minutos de preparación y limpieza o `startTime` / `endTime`, de modo que una reserva aprobada puede volver a `pending`). `404` cuando un `id` no existe |
| POST | `/:id/approve` | JWT | Content.Edit, Calendars.Admin, or approval group member | Aprueba una reserva: establece `status` en `approved`, registra `resolvedBy` y `resolvedDate`, y notifica a quien la solicitó. Cuerpo opcional: `{ publish?, curatedCalendarId? }`. `publish: true` también hace público el evento de la reserva y requiere Content.Edit o Calendars.Admin; con `curatedCalendarId` el evento también se añade a ese calendario curado, lo que requiere Content.Edit (`400` si el calendario no existe). `404` si la reserva no existe |
| POST | `/:id/reject` | JWT | Content.Edit, Calendars.Admin, or approval group member | Rechaza una reserva: establece `status` en `rejected`, registra `resolvedBy` y `resolvedDate`, y notifica a quien la solicitó. Cuerpo: `{ reason? }` (opcional; los primeros 500 caracteres se añaden a la notificación). `404` si la reserva no existe |
| DELETE | `/:id` | JWT | Content.Edit or own request | Elimina una reserva. Quienes llaman sin Content.Edit solo pueden eliminar las reservas que solicitaron. `404` si la reserva no existe |

## Salas {#rooms}

Ruta base: `/content/rooms`

Salas que los eventos pueden reservar. Campos: `name`, `description`, `capacity`, `categoryName`, `active` y `approvalGroupId` (el grupo cuyos miembros aprueban las reservas de la sala; vacío significa que las reservas no necesitan aprobación).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una sala por ID |
| GET | `/` | JWT | — | Enumera todas las salas, ordenadas por nombre |
| POST | `/` | JWT | Content.Edit | Crea o actualiza salas (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una sala. Las reservas y bloqueos que la referencian se mantienen en su lugar |

## Recursos {#resources}

Ruta base: `/content/resources`

Elementos que los eventos pueden reservar por cantidad. Campos: `name`, `description`, `quantity` (cuántos tiene la iglesia; la comprobación de conflictos informa un conflicto cuando las reservas que se solapan necesitarían más), `categoryName`, `active` y `approvalGroupId` (mismo significado que en las salas).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un recurso por ID |
| GET | `/` | JWT | — | Enumera todos los recursos, ordenados por nombre |
| POST | `/` | JWT | Content.Edit | Crea o actualiza recursos (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un recurso. Las reservas y bloqueos que lo referencian se mantienen en su lugar |

## Bloqueos de calendario {#calendar-blockouts}

Ruta base: `/content/calendarBlockouts`

Un bloqueo marca un intervalo de tiempo (`startTime` a `endTime`, con un `reason` opcional) como no disponible para una sala (`roomId`), un recurso (`resourceId`), o para todas las salas y recursos cuando no se establece ninguno. Los bloqueos no impiden que se guarde una reserva; la comprobación de conflictos los informa.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un bloqueo por ID |
| GET | `/` | JWT | — | Enumera todos los bloqueos, ordenados por hora de inicio |
| POST | `/` | JWT | Content.Edit | Crea o actualiza bloqueos (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un bloqueo |

## Plantillas de eventos {#event-templates}

Ruta base: `/content/eventTemplates`

Preajustes guardados para crear eventos. Campos: `name`, `title`, `description`, `durationMinutes`, `visibility`, `roomIds` y `resourcesJson` (ambos se guardan como cadenas exactamente como se enviaron).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene una plantilla de evento por ID |
| GET | `/` | JWT | — | Enumera todas las plantillas de evento, ordenadas por nombre |
| POST | `/` | JWT | Content.Edit | Crea o actualiza plantillas de evento (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una plantilla de evento |

## Calendarios curados

Ruta base: `/content/curatedCalendars`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un calendario curado por ID |
| GET | `/` | JWT | — | Enumera todos los calendarios curados |
| POST | `/` | JWT | Content.Edit | Crea o actualiza calendarios curados (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un calendario curado |

## Eventos curados

Ruta base: `/content/curatedEvents`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/calendar/:curatedCalendarId?withoutEvents` | JWT | — | Obtiene los eventos curados de un calendario (incluye los detalles del evento y las fechas de excepción, salvo que se use `?withoutEvents`) |
| GET | `/public/calendar/:churchId/:curatedCalendarId` | Public | — | Obtiene los eventos curados públicos de un calendario |
| GET | `/:id` | JWT | — | Obtiene un evento curado por ID |
| GET | `/` | JWT | — | Enumera todos los eventos curados |
| POST | `/` | JWT | Content.Edit | Crea o actualiza eventos curados. Admite un arreglo `eventIds` para añadir eventos de grupo específicos |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un evento curado |
| DELETE | `/calendar/:curatedCalendarId/event/:eventId` | JWT | Content.Edit | Quita un evento específico de un calendario curado |
| DELETE | `/calendar/:curatedCalendarId/group/:groupId` | JWT | Content.Edit | Quita de un calendario curado todos los eventos de un grupo |

## Registros {#registrations}

Ruta base: `/content/registrations`

Registro a eventos con tipos de asistente con precio, selecciones adicionales, códigos de descuento, pagos y lista de espera. [Registros de eventos](../../architecture/registrations.md) describe el modelo de datos y los flujos completos. Reglas que se aplican a todas las secciones de registros:

- Un registro tiene un `status` de `pending` (a la espera de pago), `confirmed`, `waitlisted` o `cancelled`. Solo los registros `pending` y `confirmed` cuentan para la `capacity` del evento, la `capacity` de un tipo de asistente o de una selección, y el `maxUses` de un código de descuento.
- Los precios se calculan en el servidor a partir de los ids de tipo, los ids de selección y las cantidades de la solicitud. `totalAmount` es el precio después de cualquier descuento, `amountPaid` son los pagos menos los reembolsos, y el saldo pendiente es la diferencia.
- El formulario de registro se ejecuta sin sesión iniciada, así que las rutas públicas reciben `churchId` en la cadena de consulta o en el cuerpo.
- El titular del registro (la persona a la que pertenece un registro) puede leer, editar, pagar y cancelar su propio registro. Cualquier otra persona necesita Registrations.View para leer y Registrations.Edit para modificar.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.View or group leader | Enumera todos los registros de un evento (de todos los estados), el más antiguo primero, cada uno con sus `members`. Los líderes del grupo del evento también pueden llamarlo |
| GET | `/event/:eventId/count?churchId=` | Public | — | Devuelve `{ count }`: el número de registros `pending` y `confirmed` del evento (registros, no asistentes). `400` sin `churchId` |
| GET | `/event/:eventId/household` | JWT | — | Devuelve `{ personIds }`: quien llama y los miembros de su hogar que ya están en un registro del evento que no está cancelado, como titular o asistente. Vacío cuando el usuario no tiene registro de persona |
| GET | `/person/:personId` | JWT | Registrations.View or own record | Enumera los registros que hizo una persona (como titular), el más reciente primero, cada uno con su `event` y sus `members` |
| GET | `/:id` | JWT | Registrations.View or own registration | Obtiene un registro con sus `members`, `selectionChoices`, `payments` y `event`. Devuelve un objeto vacío cuando no existe |
| POST | `/register` | Public | — | Envía un registro como invitado, como miembro con sesión iniciada, o como personal que agrega a otra persona. Cuerpo: `{ churchId, eventId, guestInfo?: { firstName, lastName, email, phone? }, personId?, members: [{ firstName, lastName, registrationTypeId?, personId? }], selections?: [{ selectionId, quantity? }], couponCode?, formSubmissionId?, payLater?, captchaPass? }`, más los campos de pago cuando hay un cargo pendiente. Devuelve el registro con sus `members` (`personId` y `householdId` se omiten para quien llama sin registro de persona). Las reglas y los códigos de estado están en [Registro](#registering) |
| PUT | `/:id` | JWT | Registrations.Edit or own registration | Edita un registro. Cuerpo: `{ notes?, formSubmissionId?, members?, selections? }`. `members` y `selections`, cuando se envían, reemplazan los guardados con las mismas comprobaciones que `POST /register` (`400` por tipo, selección o cantidad no válidos; `409` `type-full` o `selection-full`, que deja el registro sin cambios; `409` `already-registered`), y un titular solo puede vincular asistentes de su propio hogar. `totalAmount` se vuelve a calcular, conservando el código de descuento del registro mientras se siga cumpliendo su `minMembers`. No se cobra ni se reembolsa nada, así que un total modificado aparece como saldo. `404` si el registro no existe |
| POST | `/:id/promote` | JWT | Registrations.Edit | Saca un registro de la lista de espera si el evento tiene lugar. Pasa a `pending` cuando se debe un saldo y a `confirmed` en caso contrario, y se envía un correo al titular. `409` cuando no hay plaza o el registro no está en lista de espera; `404` si no existe |
| POST | `/:id/cancel` | JWT | Registrations.Edit or own registration | Cancela un registro: establece `status` en `cancelled` y `cancelledDate`, emite el webhook `registration.cancelled`, envía un correo al titular y luego promueve el registro en lista de espera más antiguo si el evento tiene lugar. Los pagos se conservan y no se reembolsa nada. `403` cuando el titular cancela y el evento tiene `allowSelfCancel` desactivado; `400` si ya está cancelado; `404` si no existe |
| POST | `/:id/restore` | JWT | Registrations.Edit | Restaura un registro cancelado a `pending` (se debe un saldo) o a `confirmed`. `400` si no está cancelado. `409` con un `code` cuando ya no cabe: `already-registered` (alguien incluido está en otro registro; `personIds` los enumera), `event-full`, `type-full` (con `registrationTypeId`) o `coupon-max-uses`. `404` si no existe |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina de forma permanente un registro con sus asistentes y las selecciones elegidas, y luego promueve el registro en lista de espera más antiguo si el evento tiene lugar. `409` con `code: "registration-has-payments"` cuando tiene algún pago o reembolso registrado; cancélelo en su lugar |

### Registro {#registering}

`POST /register` aplica estas reglas. Salvo que se indique lo contrario, un fallo no guarda nada.

- **Evento.** `404` si el evento no existe. `400` si el registro no está habilitado, todavía no ha abierto (`registrationOpenDate`) o ya ha cerrado (`registrationCloseDate`).
- **Invitados.** Quien llama que no ha iniciado sesión, o que ha iniciado sesión en otra iglesia, se trata como invitado en las reglas siguientes.
- **Límite de tasa.** Los invitados reciben `429` después de 30 registros por hora desde una misma dirección IP, o 5 por hora para un mismo correo de invitado. Los cargos fallidos también tienen límite: `429` después de 15 por hora, contados por inicio de sesión para un miembro con sesión iniciada y por dirección IP para un invitado.
- **Titular.** Con `guestInfo`, el titular es la persona de la iglesia que tiene ese correo, o una persona nueva creada con el estado de membresía `Guest`. Sin ello, un miembro con sesión iniciada se registra a sí mismo enviando su propio `personId`. Quien llama con Registrations.Edit en esa iglesia y envía el `personId` de otra persona agrega a esa persona como personal (`404` si la persona no existe), y ese registro nunca se cobra. `409` si el titular ya tiene un registro para el evento que no está cancelado.
- **Asistentes y selecciones.** `400` por un tipo de asistente o una selección que no sea uno activo de este evento, por una cantidad que no sea un número entero de 1 o más, y, cuando el evento tiene un tipo de asistente con precio, por una solicitud sin asistentes o con un asistente sin tipo. El `personId` de un asistente solo se conserva para personas del hogar del titular; las adiciones del personal no tienen esa limitación, y un envío de invitado desde quien llama sin registro de persona no puede vincular a nadie. Salvo que se haya enviado `guestInfo`, la llamada devuelve `409` con `status: "already-registered"` y `personIds` cuando el titular o un asistente vinculado ya está en otro registro que no está cancelado.
- **Precio.** El total es el `price` del tipo de cada asistente más el `price` de cada selección multiplicado por su cantidad. Un `couponCode` se vuelve a validar aquí y se aplica su descuento; un código no válido devuelve `400` con un `reason` (enumerado en [Cupones de registro](#registration-coupons)).
- **Capacidad.** Cuando el evento está completo, el registro se guarda como `waitlisted` si el evento tiene `waitlistEnabled` (no se cobra ningún pago y la respuesta tiene `status: "waitlisted"`); de lo contrario, la llamada devuelve `409` con `status: "full"`. Un tipo de asistente completo devuelve `409` con `status: "type-full"` y `registrationTypeId`, y una selección completa devuelve `409` con `status: "selection-full"` y `selectionId`.
- **Pago.** Un total de cero queda `confirmed` de inmediato. Cualquier otro registro empieza como `pending` y se cobra en la misma llamada, salvo que lo haya agregado el personal, que la iglesia no tenga pasarela de pago, o que se haya enviado `payLater: true` y el evento permita `allowPayLater` (`400` cuando el evento no lo permite). El cargo es el importe que se debe ahora: el `depositAmount` de los tipos de asistente que lo tienen, el precio completo de todo lo demás, y nunca más que el total con descuento. Los campos de pago son `provider` o `gatewayId` (se requiere uno), `type` (por defecto `card`), `token` o `id`, `customerId`, `paymentMethodId` y `currency`. Un cargo exitoso se registra como pago y confirma el registro, y el resto queda como saldo. Un cargo fallido devuelve `400`. Cuando la verificación captcha está activa, un invitado también debe enviar un `captchaPass` de `POST /giving/donate/captcha-verify`, o la llamada devuelve `403`.
- **Después.** Un registro guardado emite el webhook `registration.created` y envía una confirmación por correo al titular. Un registro en lista de espera recibe el correo pero no el webhook. Si la pasarela pide autenticación adicional del cliente, la llamada devuelve el registro, que sigue `pending`, con un objeto `payment`; no se registra ningún pago y no se envían webhook ni correo.

## Pagos de registros

Ruta base: `/content/registrations`

Cada movimiento de dinero en un registro es una fila de su libro de pagos con un `kind`: `charge` (un pago en línea a través de la pasarela de pago de la iglesia), `payment` (registrado por el personal) o `refund`. Los cargos y los pagos aumentan `amountPaid`. Los reembolsos lo disminuyen y nunca cambian el `status` del registro.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/payments/:registrationId` | JWT | Registrations.View or own registration | Enumera las filas del libro de pagos de un registro, la más antigua primero: `{ id, registrationId, kind, method, amount, currency, provider, transactionId, status, personId, createdDate }`. `404` si el registro no existe |
| POST | `/:id/pay` | JWT | Registrations.Edit or own registration | Cobra todo el saldo pendiente a través de la pasarela de pago de la iglesia. Cuerpo: los campos de pago de `POST /register` (`provider` o `gatewayId`, `type`, `token` o `id`, `customerId`, `paymentMethodId`, `currency`). Registra una fila `charge` y confirma un registro `pending` una vez pagado por completo; devuelve el registro. `429` después de 15 cargos fallidos por hora (compartido con `POST /register`), salvo para quienes tienen Registrations.Edit. Si la pasarela pide autenticación adicional del cliente, se devuelve el registro con un objeto `payment` y no se registra nada. `409` mientras esté `waitlisted`; `400` cuando no hay saldo o el cobro falla; `404` si el registro no existe |
| POST | `/:id/payments` | JWT | Registrations.Edit | Registra un pago fuera de línea. Cuerpo: `{ amount, method, checkNumber? }`, donde `method` es uno de `cash`, `check` u `other` (`checkNumber` solo se guarda para cheques). `400` a menos que `amount` sea mayor que cero, tenga como máximo dos decimales y no supere el saldo pendiente. Confirma un registro `pending` una vez pagado por completo. `409` para un registro cancelado o en lista de espera, para el mismo pago introducido de nuevo en un plazo de 60 segundos, o cuando el registro cambió mientras se guardaba. Devuelve `{ registration, payments }` |
| POST | `/:id/refunds` | JWT | Registrations.Edit | Registra un reembolso fuera de línea; no se llama a ninguna pasarela. El mismo cuerpo que `/:id/payments`. `400` cuando `amount` no es válido o supera `amountPaid`; `409` para el mismo reembolso introducido de nuevo en un plazo de 60 segundos o cuando el registro cambió mientras se guardaba. Devuelve `{ registration, payments }` |
| POST | `/payments/:paymentId/refund` | JWT | Registrations.Edit | Reembolsa cargo en línea, total o parcialmente, a través de la pasarela de pago. Cuerpo: `{ amount }`. `400` cuando el pago no es un cargo en línea, cuando `amount` supera lo que queda de ese cargo después de reembolsos anteriores o supera el `amountPaid` del registro, cuando la pasarela no admite reembolsos o cuando la pasarela lo rechaza. `409` cuando hay otro reembolso del registro en curso. `404` si el pago no existe. Devuelve `{ registration, payments }` |
| POST | `/event/:eventId/balance-reminders` | JWT | Registrations.Edit | Envía un correo a cada titular `pending` o `confirmed` del evento que aún debe un saldo y tiene una dirección de correo: su total, el importe pagado y el saldo, con un enlace para pagar. Devuelve `{ sent }`. `404` si el evento no existe |

## Tipos de registro

Ruta base: `/content/registrations/types`

Tipos de asistente (por ejemplo, Adulto y Niño) que establecen el precio por asistente. Campos: `eventId`, `name`, `description`, `price`, `depositAmount` (opcional; se cobra por asistente en el registro en lugar del precio completo), `capacity`, `minAgeYears`, `maxAgeYears`, `formId`, `sort` y `active`. Los límites de edad se guardan para que los clientes los apliquen; la API no los exige.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Enumera los tipos de asistente activos de un evento, ordenados por `sort`, cada uno con `used` (asistentes de ese tipo en registros `pending` o `confirmed`) y `remainingCapacity` (`null` cuando el tipo no tiene `capacity`). `400` sin `churchId` |
| POST | `/` | JWT | Registrations.Edit | Crea o actualiza tipos de asistente (por lote). `400` cuando `depositAmount` es cero o menor, o mayor que `price` |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina un tipo de asistente |

## Selecciones de registro

Ruta base: `/content/registrations/selections`

Las selecciones son complementos con precio que se eligen por cantidad. Campos: `eventId`, `name`, `description`, `price`, `capacity` (cantidad total disponible en todos los registros), `maxQuantity`, `sort` y `active`. `maxQuantity` se guarda para que los clientes lo apliquen; la API no lo exige.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/event/:eventId?churchId=` | Public | — | Enumera las selecciones activas de un evento, ordenadas por `sort`, cada una con `used` (cantidad total elegida en registros `pending` o `confirmed`) y `remainingCapacity` (`null` cuando la selección no tiene `capacity`). `400` sin `churchId` |
| POST | `/` | JWT | Registrations.Edit | Crea o actualiza selecciones (por lote) |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina una selección |

## Cupones de registro {#registration-coupons}

Ruta base: `/content/registrations/coupons`

Códigos de descuento para un evento. Campos: `eventId`, `code` (se compara sin distinguir mayúsculas), `discountType` (`percent` o `amount`), `value`, `startDate`, `endDate`, `minMembers` (menor número de asistentes), `maxUses` y `active`. Un descuento porcentual resta `value` por ciento del total, y un descuento por importe resta `value`; el total nunca baja de cero. Un código se rechaza por uno de estos motivos: `not-found`, `inactive`, `not-started`, `expired`, `min-members` o `max-uses`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/event/:eventId` | JWT | Registrations.Edit | Enumera los códigos de descuento de un evento, cada uno con `uses` (los registros `pending` y `confirmed` que lo usaron) |
| POST | `/validate` | Public | — | Comprueba un código de descuento antes del pago. Cuerpo: `{ churchId, eventId, code, memberCount? }` (`memberCount` por defecto es 1). Devuelve `{ valid: true, discountType, value }` o `{ valid: false, reason }`. `400` sin `churchId`; `429` después de 30 comprobaciones por hora desde una misma dirección IP |
| POST | `/` | JWT | Registrations.Edit | Crea o actualiza códigos de descuento (por lote) |
| DELETE | `/:id` | JWT | Registrations.Edit | Elimina un código de descuento |

## Archivos

Ruta base: `/content/files`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:contentType/:contentId` | JWT | — (People.View for person files) | Obtiene los archivos por tipo de contenido e ID de contenido. El tipo de contenido `person` (archivos del registro de una persona, con el id de la persona como `contentId`) necesita People.View (`401`) |
| GET | `/` | JWT | — | Enumera todos los archivos del sitio web de la iglesia |
| GET | `/:id` | JWT | — (People.View for person files) | Obtiene un archivo por ID. Un archivo de persona (tipo de contenido `person`) necesita People.View (`401`) |
| GET | `/download/:id` | Public | — | Descarga un archivo por ID. La respuesta suele ser una redirección `302` al lugar donde están almacenados los bytes; para un archivo de una cuenta conectada de Google Drive, Dropbox u OneDrive, es un enlace de corta duración del proveedor, que se reutiliza durante hasta 30 minutos. Los archivos con tipo de contenido `website` o `arrangement` están abiertos a cualquiera. Los demás archivos necesitan un JWT de la iglesia del archivo (`401`). Los archivos de persona (tipo de contenido `person`) necesitan los valores de consulta firmados `exp` y `sig` emitidos por `/download/:id/link` (`401` si faltan, son incorrectos o han vencido). `404` si el archivo no existe |
| GET | `/download/:id/link` | JWT | — (People.View for person files) | Obtiene una URL para descargar un archivo: `{ url }`. Para la mayoría de archivos es su `contentPath`. Para un archivo de persona es un enlace firmado `/download/:id` válido durante 5 minutos, y quien llama necesita People.View (`401`). `404` si el archivo no existe |
| GET | `/sync/:teamId/:fileName` | JWT | Content.Edit or group member | Localiza dónde está almacenado el archivo de sincronización de FreeShow de un equipo. `teamId` es el id del grupo y `fileName` debe ser `current.zip` o `previous.zip` (`400` en caso contrario). Devuelve `{ external: false }` cuando el archivo está en el servidor de contenido de la plataforma en su ruta habitual, o `{ external: true, url, md5, modified, size }` cuando lo guarda el Google Drive conectado de la iglesia (solo se devuelve `external` hasta la primera subida) |
| POST | `/` | JWT | Content.Edit* (People.Edit for person files) | Sube archivos (en base64). *También permitido si el usuario es miembro del grupo que coincide con `contentId` (solo tipo de contenido `group`). El contenido en base64 no puede decodificarse a más de 25 MB (`400` `file_too_large`). Un lote que contiene un archivo de persona (tipo de contenido `person`) necesita People.Edit en su lugar: cada archivo del lote debe ser un archivo de persona con el id de la persona como `contentId` y un `fileName` (`400` `invalid_file`), cada uno siempre se guarda como un archivo nuevo, y los archivos de una persona pueden sumar 100 MB como máximo (`400` `storage_quota_exceeded`) |
| POST | `/postUrl` | JWT | Content.Edit* (People.Edit for person files) | Obtiene una URL de subida prefirmada de S3. *También permitido para miembros del grupo. Máximo 100 MB por elemento de contenido. Para un archivo de persona (tipo de contenido `person`), quien llama necesita People.Edit en su lugar, `contentId` debe ser el id de la persona y `fileName` es obligatorio (`400` `invalid_file`), y los archivos de una persona pueden sumar 100 MB como máximo (`400` `storage_quota_exceeded`) |
| DELETE | `/:id` | JWT | Content.Edit* (People.Edit for person files) | Elimina un archivo y lo quita del almacenamiento. *También permitido para miembros del grupo. Eliminar un archivo de persona (tipo de contenido `person`) necesita People.Edit en su lugar. `404` si el archivo no existe |

## Proveedores de almacenamiento

Ruta base: `/content/storage`

Una iglesia puede conectar su propio almacenamiento para los archivos subidos a través de `/content/files`: `googledrive`, `dropbox`, `onedrive` o un bucket compatible con S3 (`s3`). Un proveedor está habilitado a la vez, y cuando no hay ninguno habilitado los archivos van al almacenamiento predeterminado de la plataforma. Consulte [Almacenamiento propio (BYOS)](../../architecture/byos-storage.md) para los flujos de subida y descarga.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/providers` | JWT | Content.Edit or Settings.Edit | Enumera los registros de proveedores de almacenamiento de la iglesia como `{ id, churchId, provider, enabled, settings, apiKey, apiSecret, connected }`. Los secretos nunca se devuelven: `apiKey` y `apiSecret` muestran `********` cuando están establecidos, y `connected` indica si hay tokens de OAuth guardados |
| GET | `/status` | JWT | — | Obtiene el almacenamiento que usan actualmente las subidas de la iglesia: `{ provider }` (`churchapps` es el predeterminado de la plataforma), además de `usedBytes` y `quotaBytes` cuando el proveedor informa una cuota, o `error: "unavailable"` cuando falla la consulta de cuota |
| POST | `/providers` | JWT | Content.Edit | Crea o actualiza registros de proveedor (por lote). Campos: `provider`, `enabled`, `apiKey`, `apiSecret` y `settings` (una cadena JSON; para `s3` contiene `endpoint`, `region`, `bucket` y `publicBase`). Un elemento sin `id` actualiza el registro existente de la iglesia para el mismo `provider`. Enviar `********` conserva la clave o el secreto guardados, y los tokens de OAuth no se pueden establecer por esta ruta. Habilitar un registro deshabilita los demás registros de la iglesia. `400` cuando `settings` no es JSON válido, o cuando su `endpoint` no es una URL `https` o apunta a un host bloqueado o privado |
| POST | `/exchange` | JWT | Content.Edit | Completa una conexión OAuth. Cuerpo: `{ provider, code, codeVerifier, redirectUri }`, donde `provider` es uno de `googledrive`, `dropbox` u `onedrive`. Intercambia el código de autorización por tokens, los guarda cifrados en el registro de la iglesia para ese proveedor, lo habilita y deshabilita los demás. Devuelve el registro enmascarado. `400` para un proveedor desconocido o un intercambio fallido |
| DELETE | `/providers/:id` | JWT | Content.Edit | Desconecta un proveedor. Cuando todavía hay archivos almacenados con él, el registro se conserva pero se deshabilita, para que las descargas y los borrados sigan funcionando, y la respuesta es `{ disabled: true, fileCount }`. De lo contrario, el registro se elimina |

## Galería

Ruta base: `/content/gallery`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/stock/:folder` | Public | — | Enumera las fotos de stock de una carpeta |
| GET | `/:folder` | JWT | Content.Edit or group leader | Enumera las imágenes de galería de una carpeta. Los líderes de cualquier grupo pueden llamarlo sin Content.Edit |
| POST | `/requestUpload` | JWT | Content.Edit or group leader | Obtiene una URL de subida prefirmada de S3 para una imagen de galería. Cuerpo: `{ folder, fileName, contentType?, size? }`. Los líderes de cualquier grupo pueden llamarlo sin Content.Edit, pero solo para archivos `.jpg`, `.jpeg`, `.png`, `.webp` o `.gif` cuyo `contentType`, cuando se envía, sea `image/jpeg`, `image/png`, `image/webp` o `image/gif` (`400` en caso contrario); su imagen se guarda con un nombre de archivo aleatorio. Devuelve un objeto vacío cuando la API no almacena archivos en S3 |
| POST | `/upload` | JWT | Content.Edit or group leader | Sube una imagen de galería en el cuerpo de la solicitud, para instalaciones autoalojadas que guardan los archivos en disco; cuando la API almacena archivos en S3 devuelve `400` y hay que usar `/requestUpload`. Cuerpo: `{ folder, fileName, contentType, fileContents }`, con `fileContents` en base64 (25 MB como máximo, de lo contrario `400`). Devuelve `{ key }`. Los líderes de cualquier grupo pueden subir sin Content.Edit, pero solo imágenes `.jpg`, `.jpeg`, `.png`, `.webp` o `.gif` (`400` en caso contrario), que se guardan con un nombre de archivo aleatorio |
| DELETE | `/:folder/:image` | JWT | Content.Edit | Elimina una imagen de galería |

## Biblias

Ruta base: `/content/bibles`

Todos los endpoints de la Biblia son públicos (no requieren autenticación). Los datos se obtienen de fuentes externas y se guardan en caché localmente. Las solicitudes a api.bible caducan a los 15 segundos; un tiempo de espera agotado devuelve **504**.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | Public | — | Enumera todas las traducciones de la Biblia (las obtiene de la fuente si la caché está vacía) |
| GET | `/stats?startDate=&endDate=` | Public | — | Obtiene las estadísticas de búsquedas bíblicas de un rango de fechas |
| GET | `/availableTranslations/:source` | Public | — | Enumera las traducciones disponibles de una fuente (por ejemplo, api.bible) |
| GET | `/updateTranslations` | Public | — | Sincroniza todas las traducciones de todas las fuentes |
| GET | `/updateTranslations/:source` | Public | — | Sincroniza las traducciones de una fuente específica |
| GET | `/updateCopyrights` | Public | — | Actualiza la información de derechos de autor de las traducciones que no la tienen |
| GET | `/:translationKey/updateCopyright` | Public | — | Actualiza los derechos de autor de una traducción específica |
| GET | `/:translationKey/search?query=&limit=` | Public | — | Busca versículos en una traducción |
| GET | `/:translationKey/books` | Public | — | Obtiene los libros de una traducción (los guarda en caché localmente) |
| GET | `/:translationKey/:bookKey/chapters` | Public | — | Obtiene los capítulos de un libro (los guarda en caché localmente) |
| GET | `/:translationKey/chapters/:chapterKey/verses` | Public | — | Obtiene los versículos de un capítulo (los guarda en caché localmente) |
| GET | `/:translationKey/verses/:startVerseKey-:endVerseKey` | Public | — | Obtiene el texto de un rango de versículos. Registra las búsquedas. Algunas traducciones omiten la caché por licencia |

### Ejemplo: obtener el texto de versículos

```
GET /content/bibles/de4e12af7f28f599-02/verses/GEN.1.1-GEN.1.3
```

```json
[
  { "verseKey": "GEN.1.1", "content": "In the beginning God created the heavens and the earth.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 1 },
  { "verseKey": "GEN.1.2", "content": "Now the earth was formless and empty...", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 2 },
  { "verseKey": "GEN.1.3", "content": "And God said, \"Let there be light,\" and there was light.", "bookKey": "GEN", "chapterNumber": 1, "verseNumber": 3 }
]
```

## Canciones

Ruta base: `/content/songs`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/search?q=` | JWT | — | Busca canciones por consulta |
| GET | `/categories` | JWT | — | Los nombres de categorías de canciones de la iglesia, de más a menos usadas |
| GET | `/:id` | JWT | — | Obtiene una canción por ID |
| GET | `/` | JWT | Content.Edit | Enumera todas las canciones |
| POST | `/` | JWT | Content.Edit | Crea o actualiza canciones (por lote). `categoryName` se recorta y se corta a 50 caracteres; un valor vacío la borra |
| POST | `/import` | JWT | — | Importa canciones desde FreeShow (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una canción |

## Detalles de canciones

Ruta base: `/content/songDetails`

Los detalles de canciones son globales (no están limitados a una iglesia). Representan los metadatos canónicos de las canciones que comparten las iglesias.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un detalle de canción por ID (global) |
| GET | `/` | JWT | — | Enumera los detalles de canciones de la iglesia. Con `?limit=&offset=&search=&category=` (cualquiera de ellos) devuelve `{ songDetails, count }`, una página de filas con el `songId` y el `categoryName` de cada canción; `category` deja solo las canciones de esa categoría |
| POST | `/create` | JWT | — | Crea un detalle de canción a partir de un ID de PraiseCharts (devuelve el existente si ya se creó). Obtiene automáticamente los metadatos de PraiseCharts y MusicBrainz |
| POST | `/` | JWT | — | Crea o actualiza detalles de canciones (por lote) |

## Enlaces de detalles de canciones

Ruta base: `/content/songDetailLinks`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un enlace de detalle de canción por ID |
| GET | `/songDetail/:songDetailId` | JWT | — | Obtiene todos los enlaces de un detalle de canción |
| GET | `/church/:service` | JWT | Content.Edit | Enumera los enlaces de un servicio (el valor `service` del enlace, como `CCLI` o `Spotify`) para cada canción de la biblioteca de la iglesia |
| POST | `/` | JWT | Content.Edit | Crea o actualiza enlaces de detalles de canciones (por lote). Obtiene automáticamente los datos de MusicBrainz si hay un enlace. `400` cuando el `serviceKey` de un enlace de `MusicBrainz` no es un id de grabación (un UUID). Como los detalles de canciones se comparten entre iglesias, para quien llama sin Server.Admin: un enlace existente solo puede cambiarse mientras ninguna otra iglesia use las canciones de su detalle (`403` en caso contrario, y también cuando el `id` es desconocido o el `songDetailId` no coincide con el enlace guardado); el `url` lo reconstruye el servidor a partir de `service` y `serviceKey` para los servicios que la API conoce (como `CCLI`, `Spotify` y `YouTube`); y un enlace para cualquier otro servicio, o con un `serviceKey` vacío o que contiene espacios, se acepta solo en un detalle de canción que ninguna otra iglesia usa (`400` en caso contrario) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un enlace de detalle de canción. Sin Server.Admin, `403` cuando el enlace no existe o su detalle de canción lo usan las canciones de otra iglesia |

## Arreglos

Ruta base: `/content/arrangements`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | — | Obtiene un arreglo por ID |
| GET | `/song/:songId` | JWT | Content.Edit | Obtiene los arreglos de una canción |
| GET | `/songDetail/:songDetailId` | JWT | Content.Edit | Obtiene los arreglos de un detalle de canción |
| GET | `/` | JWT | Content.Edit | Enumera todos los arreglos. Agregue `?summary=1` para omitir las letras (lo usan las exportaciones de la página Canciones, ya que la lista completa de una biblioteca grande puede superar el límite de respuesta de 6 MB) |
| POST | `/` | JWT | Content.Edit | Crea o actualiza arreglos (por lote) |
| POST | `/freeShow/missing` | JWT | — | Busca los ID de FreeShow que no existen en la iglesia. Cuerpo: `{ freeShowIds: string[] }` |
| DELETE | `/:id` | JWT | Content.Edit | Elimina un arreglo (también elimina sus tonalidades; elimina la canción si no quedan arreglos) |

## Tonalidades de arreglos

Ruta base: `/content/arrangementKeys`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/presenter/:churchId/:id` | Public | — | Obtiene una tonalidad de arreglo con los datos completos de la canción para la vista del presentador |
| GET | `/:id` | JWT | — | Obtiene una tonalidad de arreglo por ID |
| GET | `/arrangement/:arrangementId` | JWT | Content.Edit | Obtiene las tonalidades de un arreglo |
| GET | `/` | JWT | Content.Edit | Enumera todas las tonalidades de arreglos |
| POST | `/` | JWT | Content.Edit | Crea o actualiza tonalidades de arreglos (por lote) |
| DELETE | `/:id` | JWT | Content.Edit | Elimina una tonalidad de arreglo |

## Configuración

Ruta base: `/content/settings`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/my` | JWT | — | Obtiene la configuración del usuario actual |
| GET | `/` | JWT | Settings.Edit | Obtiene toda la configuración de la iglesia |
| GET | `/public/:churchId` | Public | — | Obtiene la configuración pública de una iglesia (se devuelve como pares clave-valor) |
| GET | `/imports?type=&playlistId=&channelId=` | JWT | Settings.Edit | Enumera la configuración de importación automática de sermones de la iglesia. Cada configuración `autoImportSermons` se devuelve como `{ id, churchId, keyName, playlistId }`, más su canal como `youtubeChannelId` o `vimeoChannelId`. Con `playlistId` y `channelId` juntos, solo se devuelve la importación de esa lista de reproducción y ese canal (un arreglo vacío si no hay ninguna); `type` indica entonces si `channelId` es un canal de `youtube`, y en caso contrario se trata como canal de Vimeo |
| POST | `/my` | JWT | — | Guarda la configuración a nivel de usuario (admite la subida de imágenes en base64) |
| POST | `/` | JWT | Settings.Edit | Guarda la configuración a nivel de iglesia (admite la subida de imágenes en base64). Un lote que incluya la configuración `blogFooterHtml` también necesita Content.Edit (`401`) |
| DELETE | `/my/:id` | JWT | — | Elimina una configuración de usuario |

## Vista previa

Ruta base: `/content/preview`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/data/:key` | Public | — | Carga los datos de vista previa de streaming de una iglesia por su clave de subdominio (pestañas, enlaces, servicios, sermones) |

## Galería (fotos de stock) {#gallery-stock-photos}

Ruta base: `/content/stock`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/search` | Public | — | Busca fotos de stock en Pexels. Cuerpo: `{ term: "church" }` |

## PraiseCharts

Ruta base: `/content/praiseCharts`

Integración con PraiseCharts para descubrir canciones de adoración y descargar partituras.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/raw/:id` | JWT | — | Obtiene los datos sin procesar de PraiseCharts de una canción. Devuelve `{}` cuando PraiseCharts no tiene coincidencia |
| GET | `/hasAccount` | JWT | — | Comprueba si el usuario tiene una cuenta de PraiseCharts vinculada |
| GET | `/search?q=` | JWT | — | Busca en el catálogo de PraiseCharts |
| GET | `/products/:id?keys=` | JWT | — | Obtiene los productos de una canción (de la biblioteca si hay sesión iniciada, de lo contrario del catálogo). Devuelve `[]` cuando no hay coincidencia |
| GET | `/arrangement/raw/:id?keys=` | JWT | — | Obtiene los datos sin procesar de un arreglo desde la biblioteca |
| GET | `/download?skus=&keys=&file_name=` | JWT | — | Descarga un archivo de PraiseCharts (PDF o ZIP). Devuelve `{ redirectUrl }` |
| GET | `/authUrl?returnUrl=` | Public | — | Obtiene la URL de autorización OAuth de PraiseCharts |
| GET | `/access?verifier=&token=&secret=` | JWT | — | Intercambia el verificador OAuth por un token de acceso y lo guarda en la configuración del usuario |
| GET | `/library` | JWT | — | Explora la biblioteca de PraiseCharts del usuario |

## Soporte

Ruta base: `/content/support`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/createAudio` | Public | — | Convierte SSML a audio MP3 con AWS Polly. Cuerpo: `{ ssml: "<speak>...</speak>" }` |

## Páginas relacionadas

- [Arquitectura del creador de sitios web](../../architecture/website-builder.md) -- Cómo se relacionan las páginas, secciones, elementos, publicaciones y redirecciones entre las aplicaciones
- [Registros de eventos](../../architecture/registrations.md) -- Modelo de datos, precios, capacidad, flujos de pago, reembolso y lista de espera detrás de los endpoints de registro
- [Almacenamiento propio (BYOS)](../../architecture/byos-storage.md) -- Los proveedores de almacenamiento detrás de `/content/storage` y los flujos de subida y descarga de archivos
- [Endpoints de Membership](./membership.md) -- Personas, iglesias, grupos, roles, permisos
- [Endpoints de Attendance](./attendance.md) -- Seguimiento de servicios y visitas
- [Autenticación y permisos](./authentication.md) -- Flujo de inicio de sesión, JWT, modelo de permisos
- [Estructura de módulos](../module-structure.md) -- Patrones de organización del código

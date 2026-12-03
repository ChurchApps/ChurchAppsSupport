---
title: "Endpoints de la API de Lessons"
description: "Referencia de endpoints de la API de Lessons detrás de Lessons.church: programas, estudios, lecciones, feeds de sedes, listas de reproducción, archivos, aulas y horarios."
---

# Endpoints de la API de Lessons

<div class="article-intro">

La API de Lessons (LessonsApi) es el backend de [Lessons.church](https://lessons.church). Guarda la biblioteca de currículos (programas, estudios, lecciones y sus sedes), los archivos y videos adjuntos a ellos, y las aulas y horarios de cada iglesia. Es un servicio separado de la API principal de ChurchApps: tiene su propia URL base y su propia base de datos, y sus rutas no llevan prefijo de módulo (`/programs`, no `/lessons/programs`).

</div>

## URL base

| Entorno | URL |
|---------|-----|
| Desarrollo local | `http://localhost:8090` |
| Producción | `https://api.lessons.church` |

Las rutas de esta página se añaden directamente a la URL base, por ejemplo `https://api.lessons.church/programs/public`. No hay una instancia de demostración ni de staging alojada de este servicio.

La API principal no sirve estas rutas. El único puente es su [servidor MCP](../mcp.md): una `api_call` cuya ruta empieza con `/lessons/` se reenvía a este servicio quitando ese prefijo (`/lessons/programs/public` llega a `/programs/public`), usando un JWT de 15 minutos firmado para el usuario que llama.

## Autenticación y permisos

El servicio acepta el mismo JWT que emite la API principal. Verifica el token `Authorization: Bearer` con el secreto JWT compartido y lee el usuario, la iglesia, los IDs de grupo y los permisos directamente del token. No tiene un endpoint de inicio de sesión propio, así que inicie sesión a través de la API principal (consulte [Autenticación y permisos](./authentication.md)) y envíe ese token aquí. Las claves de API (`cak_...`) no se aceptan directamente; para ellas use el puente MCP de arriba.

La columna **Auth** significa:

- **Public**: el controlador se ejecuta de forma anónima. No se necesita token.
- **JWT**: envíe el JWT como token de portador. El controlador toma al usuario del token y limita su trabajo a la iglesia del token.

Se verifican dos permisos. Ambos son comparaciones de cadena exactas contra la lista de permisos del token; no hay atajo de administrador de dominio, así que el token debe llevar el permiso en sí.

| Permiso | Almacenado como (API / tipo de contenido / acción) | Uso |
|---------|------------------------------------------------------|-----|
| `Lessons.Edit` | `LessonsApi` / `Lessons` / `Edit` | Creación de currículos: programas, estudios, lecciones, sedes, secciones, roles, acciones, paquetes, recursos, archivos, videos, complementos, planes anuales, proveedores |
| `Schedules.Edit` | `LessonsApi` / `Schedules` / `Edit` | Las aulas, horarios, personalizaciones y proveedores externos propios de cada iglesia. Aparece en el editor de roles como **Edit Schedules** dentro del grupo **Lessons** |

Un control de permiso fallido devuelve `401` con un objeto vacío. Este servicio no usa `403`.

## Convenciones de solicitud

- **Content-Type:** los cuerpos de solicitud y respuesta son `application/json`
- **Delimitación por iglesia:** las rutas autenticadas toman la iglesia del token. Las rutas `public` que necesitan una iglesia la reciben en la ruta (`/classrooms/public/church/:churchId`)
- **Guardados por lotes:** todo `POST` que guarda un recurso recibe un **arreglo**. Los elementos sin `id` se crean y reciben un ID generado de 11 caracteres; los elementos con `id` se actualizan. Las actualizaciones solo tocan filas que pertenecen a la iglesia de quien llama
- **Imágenes:** el campo `image` de programas, estudios, lecciones y complementos acepta una URL `data:image/...` al guardar. El servidor guarda la imagen (como archivo `.png`) y reemplaza el campo por su URL
- **Errores:** los errores no controlados y las rutas desconocidas devuelven `{ error: { message, status, timestamp, path } }`. Un controlador que lee un parámetro de consulta obligatorio (como `ids`) sin encontrarlo falla de esta forma con un `500`

## Jerarquía del contenido

El currículo está anidado. Un **proveedor** (la organización que publica, propiedad de una iglesia) tiene **programas**; un programa tiene **estudios**; un estudio tiene **lecciones**. Una lección tiene **sedes**, que son variaciones con nombre de la lección y cada una contiene su propio contenido. Una sede se divide en **secciones**, una sección en **roles** con nombre, y un rol en **acciones** ordenadas. Una acción tiene un `actionType` (el código le da un tratamiento especial a `Say`, `Do`, `Play`, `Download` y `Add-on`) y puede apuntar a un recurso, un elemento, un video externo o un complemento. Por esta anidación, la mayoría de las rutas se indexan por el ID del padre: `/studies/program/:programId`, `/lessons/study/:studyId`, `/venues/lesson/:lessonId`, `/sections/venue/:venueId`, `/roles/section/:sectionId`, `/actions/role/:roleId`.

Los medios cuelgan del mismo árbol. Un **paquete** se adjunta a un elemento de contenido como un programa, estudio o lección (`contentType` más `contentId`) y se comprime en una sola descarga. Un paquete contiene **recursos**; un recurso tiene **variantes** (versiones alternativas de todo el recurso, como la copia `WEBM` que se genera para los reproductores) y **elementos** (archivos individuales ordenados dentro de él), cada uno apuntando a un registro de **archivo**. Los **videos externos** son videos alojados por un proveedor de video externo (el código se integra con Vimeo), y los **complementos** son un catálogo compartido de elementos extra a los que puede referirse una acción.

Del lado del consumo, una iglesia tiene **aulas**; cada aula tiene **horarios** con fecha que apuntan a una sede, o a una lección de un **proveedor externo** (un catálogo de terceros cuya URL la iglesia ha registrado). Las **personalizaciones** permiten a una iglesia ocultar o reordenar las secciones, roles y acciones de una sede sin tocar el contenido del editor. Los **planes anuales** son una lista ordenada de semanas que mantiene un editor, y cada semana apunta a una lección.

## Qué significa "public"

Las rutas con `public` en la ruta se ejecutan de forma anónima y omiten el filtro de iglesia. Si además filtran por una marca de publicado depende del nivel:

- **Programas, estudios, lecciones y planes anuales** tienen una marca `live`, y sus rutas `public` devuelven solo las filas donde `live` es verdadero (la única excepción está anotada en `GET /lessons/public/tree`). Las rutas que parten de la lista completa de programas (la lista de programas misma, los árboles de biblioteca y catálogo, y la exportación de búsqueda) también exigen que el proveedor del programa esté `live`.
- **Sedes, secciones, roles, acciones, complementos, videos externos, proveedores, aulas, horarios y personalizaciones** no se filtran por marca de publicado. Sus rutas `public` devuelven filas por ID o por ID de padre tal cual. Las rutas de feed y de lista de reproducción son la excepción: verifican que la lección padre (y, en los feeds, el estudio) esté `live`, como se indica en cada fila.

Las secciones siguientes empiezan con las rutas que las apps leen de forma anónima (desde programas hasta acciones, luego complementos, planes anuales, proveedores y búsqueda), siguen con los recursos de creación (paquetes, recursos, archivos, videos, descargas), y después con los recursos del lado de la iglesia (aulas, horarios, personalizaciones, proveedores externos), y terminan con las rutas internas y de mantenimiento.

## Programas

Ruta base: `/programs`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Enumera los programas en vivo cuyo proveedor también está en vivo, ordenados por `sort` |
| GET | `/public/:id` | Public | — | Obtiene un programa en vivo por ID |
| GET | `/public/slug/:slug` | Public | — | Obtiene un programa en vivo por slug. Devuelve `{}` cuando ningún programa en vivo tiene ese slug |
| GET | `/public/tree` | Public | — | La biblioteca completa en vivo como árbol para los reproductores: `{ treeLabels: ["Program", "Study", "Lesson", "Playlist"], playlists }`. Cada nodo es `{ id, name, description, image, children }`; los nodos de sede del nivel inferior llevan `apiUrl` (`/venues/playlistNew/:venueId`) en lugar de hijos |
| GET | `/` | JWT | Lessons.Edit | Enumera los programas de la iglesia, estén o no en vivo |
| GET | `/:id` | JWT | — | Obtiene uno de los programas de la iglesia por ID |
| GET | `/provider/:providerId` | JWT | Lessons.Edit | Enumera los programas de la iglesia de un proveedor |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza programas (por lote). Cada elemento: `{ id?, name, slug, image, shortDescription, description, videoEmbedUrl, live, aboutSection, age, sort }`. Un programa nuevo se asocia automáticamente al proveedor de la iglesia; un `providerId` en el cuerpo se ignora. 404 si un `id` existente enviado con una imagen nueva no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un programa. 404 si no es de la iglesia; 400 con `{ errors }` mientras todavía tenga estudios o archivos. Devuelve `{ id }` |

### Ejemplo: listar programas públicos

```
GET https://api.lessons.church/programs/public
```

```json
[
  {
    "id": "aBcD3fGh1jK",
    "churchId": "L8fupS4MSOo",
    "providerId": "CMCkovCA00e",
    "name": "Example Program",
    "slug": "example-program",
    "image": "https://content.example.org/programs/aBcD3fGh1jK.png?dt=1700000000000",
    "shortDescription": "A one-line summary",
    "description": "A longer description",
    "videoEmbedUrl": "",
    "live": true,
    "aboutSection": "",
    "age": "Elementary",
    "sort": 1
  }
]
```

## Estudios

Ruta base: `/studies`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Enumera todos los estudios en vivo |
| GET | `/public/:id` | Public | — | Obtiene un estudio en vivo por ID |
| GET | `/public/ids?ids=` | Public | — | Estudios en vivo para IDs separados por comas. `ids` es obligatorio |
| GET | `/public/program/:programId` | Public | — | Estudios en vivo de un programa, ordenados por `sort`. Cada fila tiene un `lessonCount`, que cuenta cada lección del estudio, estén o no en vivo |
| GET | `/public/programs?ids=` | Public | — | Estudios en vivo para IDs de programa separados por comas, ordenados por `sort`. Devuelve `[]` cuando falta `ids` |
| GET | `/public/slug/:programId/:slug` | Public | — | Obtiene un estudio en vivo por ID de programa y slug. Devuelve `{}` cuando no hay coincidencia |
| GET | `/` | JWT | Lessons.Edit | Enumera los estudios de la iglesia, ordenados por `sort` |
| GET | `/:id` | JWT | — | Obtiene uno de los estudios de la iglesia por ID |
| GET | `/program/:programId` | JWT | Lessons.Edit | Los estudios de la iglesia en un programa, estén o no en vivo, ordenados por `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza estudios (por lote). Cada elemento: `{ id?, programId, name, slug, image, shortDescription, description, videoEmbedUrl, sort, live }`. 404 si `programId`, o un `id` existente enviado con una imagen nueva, no es de la iglesia. `programId` se guarda solo al crear; una actualización no mueve un estudio |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un estudio. 404 si no es de la iglesia; 400 con `{ errors }` mientras todavía tenga lecciones o archivos. Devuelve `{ id }` |

## Categorías de estudios

Ruta base: `/studyCategories`

Las filas de categoría agrupan los estudios de un programa bajo encabezados con nombre. Cada fila es `{ id, programId, studyId, categoryName, sort }`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/program/:programId` | Public | — | Todas las filas de categoría de un programa, ordenadas por `sort`. No se aplica ningún filtro `live` |
| GET | `/categoryNames/:programId` | JWT | Lessons.Edit | Los nombres de categoría distintos usados en un programa, como arreglo ordenado de cadenas |
| GET | `/:programId?categoryName=` | JWT | Lessons.Edit | Las filas de una categoría en un programa, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza filas de categoría (por lote). Cada `programId` y `studyId` debe pertenecer a la iglesia, de lo contrario, 404. Después de guardar, la categoría del primer elemento se renumera desde 0 en su orden actual |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una fila de categoría. 404 si no existe o su programa no es de la iglesia |

## Lecciones

Ruta base: `/lessons`

"Datos expandidos de la lección" más abajo significa `{ lesson, study, program, venues, bundles, resources, externalVideos, addOns }`, donde cada sede lleva sus `sections`, cada sección sus `roles`, y cada rol sus `actions`; los paquetes y complementos llevan su `file`, y los recursos llevan sus `variants` y `assets` con archivos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/tree?providerId=` | Public | — | El catálogo como JSON anidado: `{ programs: [{ id, name, description, image, studies: [{ ..., lessons: [{ ..., venues: [{ id, name, apiUrl }] }] }] }] }`. Los nombres de lección son `name: title`; las lecciones también llevan `bottomLine`, `verse`, `parentQuestion` y `parentNote`, y el `apiUrl` de cada sede es la URL absoluta de su `/venues/public/feed/:id`. Solo estudios y lecciones en vivo. Sin `providerId`, los programas son los que están en vivo con un proveedor en vivo; con `providerId`, se devuelve cada programa de ese proveedor y no se verifica la marca `live` del programa |
| GET | `/public/actionTree?providerId=` | Public | — | El mismo árbol, llevado hasta las acciones: programas, estudios, lecciones, sedes, secciones, y luego `actions` como `{ id, name, actionType, roleName }` (`name` son los primeros 50 caracteres del contenido de la acción). Se omiten las ramas sin acciones. `providerId` se comporta como en `/public/tree` |
| GET | `/public/:id` | Public | — | Datos expandidos de una lección en vivo. 404 si la lección o su estudio no están en vivo |
| GET | `/public/ids?ids=` | Public | — | Lecciones en vivo para IDs separados por comas. `ids` es obligatorio |
| GET | `/public/slug/:programSlug/:studySlug/:slug` | Public | — | Datos expandidos de la lección, encontrada por los tres slugs. Devuelve `{}` cuando el programa, el estudio o la lección faltan o no están en vivo |
| GET | `/public/slugAlt/:programSlug/:studySlug/:slug` | Public | — | La misma búsqueda, devuelta como `{ venues }` con cada sede en formato de feed (consulte `/venues/public/feed/:id`). Los enlaces de video vencidos se renuevan primero. Devuelve `{}` cuando nada en vivo coincide |
| GET | `/public/studies?ids=` | Public | — | Lecciones en vivo para IDs de estudio separados por comas, ordenadas por `sort`. Devuelve `[]` cuando falta `ids` |
| GET | `/public/study/:studyId` | Public | — | Lecciones en vivo de un estudio, ordenadas por `sort` |
| GET | `/` | JWT | Lessons.Edit | Enumera las lecciones de la iglesia, ordenadas por `sort` |
| GET | `/:id` | JWT | — | Obtiene una de las lecciones de la iglesia por ID |
| GET | `/study/:studyId` | JWT | Lessons.Edit | Las lecciones de la iglesia en un estudio, estén o no en vivo, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza lecciones (por lote). Cada elemento: `{ id?, studyId, name, slug, title, sort, image, live, description, videoEmbedUrl, bottomLine, verse, parentQuestion, parentNote }`. 404 si `studyId`, o un `id` existente enviado con una imagen nueva, no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una lección. 404 si no es de la iglesia; 400 con `{ errors }` mientras todavía tenga archivos. Devuelve `{ id }` |

### Ejemplo: cargar el catálogo público

```
GET https://api.lessons.church/lessons/public/tree
```

```json
{
  "programs": [
    {
      "id": "aBcD3fGh1jK",
      "name": "Example Program",
      "description": "A one-line summary",
      "image": "https://content.example.org/programs/aBcD3fGh1jK.png",
      "studies": [
        {
          "id": "mNoP4qRs5tU",
          "name": "Example Study",
          "description": "",
          "image": "",
          "lessons": [
            {
              "id": "vWxY6zAb7cD",
              "name": "Week 1: Example Lesson",
              "description": "",
              "image": "",
              "bottomLine": "",
              "verse": "",
              "parentQuestion": "",
              "parentNote": "",
              "venues": [
                {
                  "id": "eFgH8iJk9lM",
                  "name": "Classroom",
                  "apiUrl": "https://api.lessons.church/venues/public/feed/eFgH8iJk9lM"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

## Sedes

Ruta base: `/venues`

Las sedes llevan los dos formatos que usan los reproductores. El **feed** (`/public/feed/:id`) es el guion de enseñanza completo con archivos. Las **listas de reproducción** (`/playlist/:venueId`, `/playlistNew/:venueId`) contienen solo lo que se reproduce en pantalla: las acciones `Play` y `Add-on`, en orden.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Una sede con sus `sections`, cada una con `roles`, cada uno con `actions`. 404 si la sede no existe. No se verifica la marca `live` de la lección |
| GET | `/public/lesson/:lessonId` | Public | — | Todas las sedes de una lección, ordenadas por `sort`, anidadas de la misma forma. No se verifica la marca `live` de la lección |
| GET | `/public/feed/:id` | Public | — | El feed de la sede: `{ id, name, lessonId, lessonName, lessonDescription, lessonImage, bottomLine, verse, parentQuestion, parentNote, studyName, studySlug, programName, programSlug, programAbout, downloads, sections }`. Cada sección es `{ id, name, sort, materials, actions }` y cada acción `{ id, actionType, content, sort, roleId, role, files }`. Los tipos de acción van en minúsculas, las acciones `Download` se omiten de las secciones, y las acciones `Add-on` se informan como `play`. 404 si la sede no existe o su lección o estudio no están en vivo |
| GET | `/public/actions/:id` | Public | — | Un resumen para selectores: `{ venueName, sections: [{ id, name, actions: [{ id, name, actionType, roleName, seconds }] }] }`. `name` son los primeros 50 caracteres del contenido de la acción, `seconds` es una duración estimada, y las secciones sin acciones se omiten. 404 si la sede no existe |
| GET | `/public/planItems/:id` | Public | — | La sede como elementos de un plan de servicio: `{ venueName, items }` con un elemento `header` cuyos `children` son un elemento `lessonSection` por sección, cada uno con `seconds` estimado. 404 si la sede no existe |
| GET | `/public/images?ids=` | Public | — | `[{ venueId, lessonImage }]` para IDs de sede separados por comas. Devuelve `[]` cuando falta `ids` |
| GET | `/playlist/:venueId?resolution=&mode=` | Public | — | Lista de reproducción agrupada por sección: `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, thumbnail }] }], lessonName, lessonTitle, lessonImage, lessonDescription, venueName }`. `resolution=1080` elige enlaces de video en 1080p (720p en otro caso); `mode=web` devuelve los videos como referencias `provider:videoId` en lugar de enlaces de archivo. Los archivos en bucle y los archivos con duración desconocida reciben `seconds: 3600`. 404 si la sede no existe o su lección no está en vivo. Registra una descarga de la lista para la lección, una vez por dirección IP al día |
| GET | `/playlistNew/:venueId?resolution=&mode=` | Public | — | El mismo contenido en el formato de diapositivas: `{ id, name, prefetch, playOrder, messages: [{ name, thumbnail, slides }] }`, un mensaje por acción reproducible. Mismos parámetros, reglas de 404 y registro de descargas que `/playlist/:venueId` |
| GET | `/` | JWT | Lessons.Edit | Enumera las sedes de la iglesia, ordenadas por `sort` |
| GET | `/:id` | JWT | — | Obtiene una de las sedes de la iglesia por ID |
| GET | `/lesson/:lessonId` | JWT | Lessons.Edit | Las sedes de la iglesia para una lección, ordenadas por `sort` |
| GET | `/names/classroom/:classroomId` | JWT | — | Los nombres de sede distintos de las lecciones programadas en una de las aulas de la iglesia, como arreglo ordenado de cadenas |
| GET | `/timeline?venueIds=` | JWT | — | Tarjetas de línea de tiempo para IDs de sede separados por comas: `[{ postType: "venue", postId, studyName, name, description, image, slug }]`, donde `slug` es la ruta `/programa/estudio/lección` de la lección. No se limita a la iglesia de quien llama. Devuelve `[]` cuando falta `venueIds` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza sedes (por lote). Cada elemento: `{ id?, lessonId, name, sort }`. 404 si `lessonId` no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una sede junto con sus secciones, sus roles y sus acciones. Devuelve `{}` |

## Secciones

Ruta base: `/sections`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId` | Public | — | Las secciones de una sede, ordenadas por `sort` |
| GET | `/public/lesson/:lessonId` | Public | — | Las secciones de todas las sedes de una lección, ordenadas por `sort` |
| GET | `/public/feed/:id` | Public | — | Una sección en formato de feed: `{ section, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName }`, donde `section` contiene sus acciones y los archivos de estas. Devuelve un cuerpo vacío cuando la sección no existe. Falla con un `500` si la lección, el estudio o el programa de la sección no están en vivo |
| GET | `/venue/:venueId` | JWT | Lessons.Edit | Las secciones de la iglesia para una sede, ordenadas por `sort` |
| GET | `/copy/:sourceSectionId/:destVenueId` | JWT | Lessons.Edit | Copia una sección, con sus roles y acciones, a otra sede. Es un `GET` que escribe. 401 con `{ errors }` salvo que tanto la sección de origen como la sede de destino pertenezcan a la iglesia. Devuelve `[]` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza secciones (por lote). Cada elemento: `{ id?, lessonId, venueId, name, sort, materials }`. 404 si `venueId` o `lessonId` no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una sección junto con sus roles y sus acciones. Devuelve `{}` |

## Roles

Ruta base: `/roles`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Los roles de todas las secciones de una lección, ordenados por `sort` |
| GET | `/:id` | Public | — | Obtiene un rol por ID. Esta ruta es anónima y no está delimitada por iglesia, aunque su ruta no tenga el segmento `public` |
| GET | `/section/:sectionId` | JWT | Lessons.Edit | Los roles de la iglesia para una sección, ordenados por `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza roles (por lote). Cada elemento: `{ id?, lessonId, sectionId, name, sort }`. 404 si `sectionId` o `lessonId` no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un rol. Sus acciones no se eliminan con él. Devuelve `{}` |

## Acciones

Ruta base: `/actions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/lesson/:lessonId` | Public | — | Todas las acciones de una lección, ordenadas por `sort` |
| GET | `/public/feed/:id` | Public | — | Una acción en formato de feed: `{ action, sectionId, sectionName, lessonId, lessonName, lessonDescription, lessonImage, venueName, studyName, programName, roleName }`, donde `action` lleva sus `files` reproducibles. Devuelve un cuerpo vacío cuando la acción, su rol o su sección no existen. Falla con un `500` si la lección, el estudio o el programa no están en vivo |
| GET | `/:id` | JWT | — | Obtiene una acción por ID. 404 si no existe o pertenece a otra iglesia |
| GET | `/role/:roleId` | JWT | Lessons.Edit | Las acciones de la iglesia para un rol, ordenadas por `sort` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza acciones (por lote). Cada elemento: `{ id?, lessonId, roleId, actionType, content, sort, resourceId, assetId, externalVideoId, addOnId }`. 404 si `roleId`, `lessonId`, `resourceId`, `assetId` o `externalVideoId` no es de la iglesia. `addOnId` no se verifica porque los complementos son un catálogo compartido |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una acción. Devuelve `{}` |

## Complementos

Ruta base: `/addOns`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Cada complemento de cada iglesia, ordenado por `category` y luego por `name`. Los complementos que tienen video también llevan sus `seconds` |
| GET | `/public/:id` | Public | — | Un complemento con su `video` (el registro del video externo), `seconds` y `file` cuando los tiene. Devuelve un cuerpo vacío cuando el complemento no existe |
| GET | `/` | JWT | Lessons.Edit | Enumera los complementos de la iglesia, ordenados por `category` y luego por `name` |
| GET | `/:id` | JWT | — | Obtiene un complemento por ID. No se limita a la iglesia de quien llama |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza complementos (por lote). Cada elemento: `{ id?, providerId, category, name, image, addOnType, fileId }`. 404 si un `id` existente enviado con una imagen nueva no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un complemento. Devuelve `{}` |

## Planes anuales

Ruta base: `/yearPlans`

Un plan anual es `{ id, name, slug, programId, venuePreference, startMonth, sort, live, weeks }`. Cada semana es `{ week, lessonId, externalProviderId, programId, studyId, venueId, studyName, lessonName, venueName, anchor }`. Al leer, los valores vacíos de `programId`, `studyId`, `studyName`, `lessonName`, `venueId` y `venueName` se completan a partir de la lección. Una sede vacía se elige de las sedes de la lección: la primera cuyo nombre coincida con `venuePreference` (una lista de nombres separados por comas, probada primero como coincidencia exacta y luego como coincidencia parcial), o si no, la primera sede de la lección.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Planes anuales en vivo con sus semanas, ordenados por `sort` y luego por `name`. Los nombres se completan solo con lecciones y estudios en vivo |
| GET | `/public/:id` | Public | — | Un plan anual en vivo con sus semanas. 404 si no existe o no está en vivo |
| GET | `/` | JWT | Lessons.Edit | Los planes anuales de la iglesia con sus semanas, estén o no en vivo |
| GET | `/:id` | JWT | Lessons.Edit | Uno de los planes anuales de la iglesia con sus semanas. 404 si no es de la iglesia |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza planes anuales (por lote). Cuando un elemento incluye `weeks`, las semanas existentes del plan se eliminan y se reemplazan por esa lista; omita `weeks` para conservarlas. 404 si un `id` existente no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un plan anual y sus semanas. Devuelve `{}` |

## Proveedores

Ruta base: `/providers`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public` | Public | — | Enumera todos los proveedores. Aquí no se aplica la marca `live` del proveedor |
| GET | `/public/:id` | Public | — | Obtiene un proveedor por ID. Aquí no se aplica la marca `live` del proveedor |
| GET | `/stats` | Public | — | Totales de la biblioteca: `{ providers, studies, lessons }`, que cuentan todos los proveedores, los estudios en vivo y las lecciones en vivo |
| GET | `/` | JWT | — | Enumera los proveedores de la iglesia |
| GET | `/:id` | JWT | — | Obtiene uno de los proveedores de la iglesia por ID |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza proveedores (por lote). Solo se guarda `name`; `live` no se puede definir por esta ruta |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un proveedor. Devuelve `{}` |

## Búsqueda

Ruta base: `/search`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/export` | Public | — | Un arreglo plano con un documento de búsqueda por cada programa en vivo (con proveedor en vivo), estudio en vivo y lección en vivo, para construir un índice de búsqueda en el cliente. Cada documento: `{ id, type, name, description, slug, image, age, programName, programSlug, studyName, studySlug, lessonSlug, categories, lessonCount }`. `type` es `program`, `study` o `lesson`, y el `id` lleva ese prefijo (`lesson-...`). `categories` son los nombres de categoría del estudio unidos por comas |

## Paquetes

Ruta base: `/bundles`

Un paquete se adjunta a un elemento de contenido (`contentType` más `contentId`, como un programa, estudio o lección) y se entrega como un único archivo zip. Al guardar un paquete, o al cambiar algo dentro de él, se marca `pendingUpdate`; un trabajo programado que se ejecuta cada cinco minutos reconstruye el zip de los paquetes marcados. Las rutas de cola de abajo permiten a un autor revisar ese trabajo y empujarlo para su propia iglesia.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtiene uno de los paquetes de la iglesia por ID |
| GET | `/available?programId=&studyId=` | JWT | Lessons.Edit | Los paquetes de la iglesia adjuntos al programa o estudio indicado, para elegir dónde va un recurso. Se leen ambos parámetros; envíe `studyId=` vacío para coincidir solo por el programa |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Los paquetes de la iglesia adjuntos a un elemento de contenido, ordenados por `name` |
| GET | `/zip` | JWT | Lessons.Edit | Reconstruye ahora el zip de hasta cinco de los paquetes marcados de la iglesia, en lugar de esperar al trabajo programado. Devuelve `[]` |
| GET | `/queue/health` | JWT | Lessons.Edit | Estado de la cola de zip de la iglesia: `{ status, queueDepth, totalBundles, stuckBundles, stuckBundleIds, timestamp, metrics: { queueUtilization, recommendedAction } }`. `status` es `WARNING` cuando un paquete marcado cuenta como atascado (su `dateModified` falta o tiene más de una hora), `HIGH_LOAD` cuando hay más de 10 marcados, y en otro caso `HEALTHY`. Revisa hasta 50 paquetes marcados |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza paquetes (por lote). Cada elemento: `{ id?, contentType, contentId, name }`. Cada paquete guardado se marca para comprimirse en zip |
| POST | `/:id/rezip` | JWT | Lessons.Edit | Marca uno de los paquetes de la iglesia para comprimirlo en zip. Devuelve `{ id, pendingUpdate: true }` |
| POST | `/queue/clear-stuck` | JWT | Lessons.Edit | Quita la marca `pendingUpdate` de los paquetes atascados de la iglesia (misma prueba que `/queue/health`, hasta 100 a la vez) sin comprimirlos. Devuelve `{ clearedCount, clearedBundleIds, timestamp }` |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un paquete junto con sus recursos, sus variantes y elementos, y los archivos guardados. Devuelve `{}` |

## Recursos

Ruta base: `/resources`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtiene uno de los recursos de la iglesia por ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Los recursos de los paquetes de la iglesia de un elemento de contenido, ordenados por `name` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza recursos (por lote). Cada elemento: `{ id?, bundleId, name, category, loopVideo }`. 404 si `bundleId` no es de la iglesia. Mover un recurso a un paquete de otro contenido traslada sus archivos guardados, y los paquetes involucrados se marcan para comprimirse en zip |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un recurso junto con sus variantes, elementos y sus archivos guardados, y marca su paquete para comprimirse en zip. Devuelve `{}` |

## Variantes

Ruta base: `/variants`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtiene una de las variantes de la iglesia por ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Las variantes de la iglesia de cada recurso de un elemento de contenido, ordenadas por `name` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Las variantes de la iglesia de un recurso, ordenadas por `name` |
| GET | `/createWebms` | JWT | Lessons.Edit | Mantenimiento. Inicia una transcodificación WEBM para cada recurso, de cualquier iglesia, que tenga una variante MP4 y todavía no tenga una variante `WEBM`. Devuelve `{}` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza variantes (por lote). Cada elemento: `{ id?, resourceId, fileId, name, downloadDefault, playerDefault, hidden }`. 404 si `resourceId` no es de la iglesia. Marca el paquete para comprimirse en zip e inicia una transcodificación WEBM cuando el recurso tiene un MP4 y no tiene variante `WEBM` |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una variante y su archivo guardado, y marca el paquete para comprimirse en zip. Devuelve `{}` |

## Elementos

Ruta base: `/assets`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Lessons.Edit | Obtiene uno de los elementos de la iglesia por ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Los elementos de la iglesia de cada recurso de un elemento de contenido, ordenados por `sort` |
| GET | `/resourceId/:resourceId` | JWT | Lessons.Edit | Los elementos de la iglesia de un recurso, ordenados por `sort` |
| GET | `/resourceIds?resourceIds=` | JWT | Lessons.Edit | Los elementos de la iglesia para IDs de recurso separados por comas, ordenados por `sort`. `resourceIds` es obligatorio |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza elementos (por lote). Cada elemento: `{ id?, resourceId, fileId, name, sort }`. 404 si `resourceId` no es de la iglesia. Marca el paquete para comprimirse en zip |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un elemento y su archivo guardado, y marca el paquete para comprimirse en zip. Devuelve `{}` |

## Archivos

Ruta base: `/files`

Un registro de archivo es `{ id, fileName, contentPath, fileType, size, seconds, dateModified, thumbPath }`. `contentPath` es la URL del archivo y la asigna el servidor. Hay dos formas de agregar un archivo: enviar su contenido en línea a `POST /`, o pedir un destino de subida con una de las rutas `postUrl`, subir directamente al almacenamiento y luego hacer `POST /` del registro sin `fileContents`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Enumera los registros de archivo de la iglesia |
| GET | `/:id` | JWT | — | Obtiene uno de los registros de archivo de la iglesia por ID |
| GET | `/cleanup` | JWT | Lessons.Edit | Mantenimiento. Elimina los registros de archivo de la iglesia a los que no apunta ningún paquete, elemento ni variante, y luego quita los objetos guardados en las carpetas de archivos de la iglesia a los que no apunta ningún registro restante. Devuelve `{ paths }`, las rutas de almacenamiento eliminadas |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza registros de archivo (por lote). Cada elemento: `{ id?, fileName, fileType, size, seconds, thumbPath, resourceId, contentType, contentId, fileContents }`. Con `resourceId`, el archivo se registra bajo ese recurso; si no, bajo `contentType` y `contentId`, que deben nombrar contenido que la iglesia posee (`program`, `study`, `lesson` o `addOn`), o la llamada devuelve 401. `fileContents` es una URL de datos base64 opcional que se escribe en el almacenamiento |
| POST | `/postUrl` | JWT | Lessons.Edit | Obtiene un destino de subida prefirmado para un archivo que pertenece a un recurso. Cuerpo: `{ resourceId, fileName }`. Devuelve `{ url, fields, key }`, válido por una hora, o `{}` cuando el servicio guarda los archivos en disco local |
| POST | `/postUrl/content/:contentType/:contentId` | JWT | Lessons.Edit | Lo mismo para un archivo adjuntado directamente a un elemento de contenido. Cuerpo: `{ fileName }`. 401 si el contenido no es de la iglesia |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un registro de archivo. Esta ruta no quita el objeto guardado. Devuelve `{}` |

## Videos externos

Ruta base: `/externalVideos`

Un video externo es `{ id, contentType, contentId, name, videoProvider, videoId, seconds, loopVideo, play720, play1080, play4k, download720, download1080, download4k, thumbnail, downloadsExpire }`. Los enlaces de reproducción y descarga los entrega el proveedor de video y vencen, así que las rutas públicas los renuevan cuando ya pasó `downloadsExpire`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/:id` | Public | — | Obtiene un video externo por ID, con enlaces renovados. 404 si no existe |
| GET | `/download/:id` | Public | — | Redirige al enlace de descarga 1080p del video, o a su enlace 720p cuando no hay uno de 1080p. 404 si el video no existe o no tiene ninguno de los dos enlaces. Los feeds usan esta URL para las descargas de video |
| GET | `/:id` | JWT | Lessons.Edit | Obtiene uno de los videos externos de la iglesia por ID |
| GET | `/content/:contentType/:contentId` | JWT | Lessons.Edit | Los videos externos de la iglesia de un elemento de contenido, ordenados por `name` |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza videos externos (por lote). `contentType` y `contentId` deben nombrar contenido que la iglesia posee (`program`, `study`, `lesson` o `addOn`), de lo contrario, 404. Cuando se define `videoId`, la duración, los enlaces de reproducción y descarga, y la miniatura se cargan desde el proveedor de video y sobrescriben los valores enviados |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un video externo. Devuelve `{}` |

## Listas de complementos

Ruta base: `/addOnPlaylists`

Una lista con nombre de complementos: `{ id, providerId, name }`. La fuente marca estas rutas, y las rutas de elementos de lista de abajo, como no usadas actualmente.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtiene una lista de complementos por ID. No se limita a la iglesia de quien llama |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza listas de complementos (por lote) |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina una lista de complementos. Devuelve `{}` |

## Elementos de lista de complementos

Ruta base: `/addOnPlaylistItems`

El lugar de un complemento en una lista: `{ id, playlistId, addOnId, sort }`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Obtiene un elemento de lista de complementos por ID. No se limita a la iglesia de quien llama |
| POST | `/` | JWT | Lessons.Edit | Crea o actualiza elementos de listas de complementos (por lote) |
| DELETE | `/:id` | JWT | Lessons.Edit | Elimina un elemento de lista de complementos. Devuelve `{}` |

## Descargas

Ruta base: `/downloads`

El registro de descargas detrás de las estadísticas de los editores. Las rutas de listas de reproducción también escriben en él.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Registra descargas (por lote). Cada elemento: `{ lessonId, fileId, fileName }`. Un token es opcional: si se envía, la iglesia y el usuario se toman de él; si no, la descarga se registra sin iglesia ni usuario. La dirección IP y la fecha las fija el servidor. Cuando hay una iglesia, sus totales de descargas también se envían a los sistemas de marketing configurados en el servicio |
| GET | `/:programId/churches?startDate=&endDate=` | JWT | Own program | Las iglesias distintas que descargaron de un programa en el rango de fechas, como `[{ churchId }]`. 401 con `{ errors }` si el programa no es de la iglesia de quien llama. Ambas fechas son obligatorias y `endDate` es inclusiva |
| GET | `/:programId/geo?startDate=&endDate=` | JWT | Own program | Conteos de descargas por ubicación de un programa: `[{ lat, lon, city, state, country, totalDownloads }]`. Solo se cuentan las descargas cuya dirección IP ha sido geolocalizada. La misma regla de acceso y los mismos parámetros de fecha |
| GET | `/:programId/studies?startDate=&endDate=` | JWT | Own program | Descargas por estudio de un programa: `[{ id, studyName, downloadCount }]`, donde `downloadCount` es el número de direcciones IP distintas. La misma regla de acceso y los mismos parámetros de fecha |

## Aulas

Ruta base: `/classrooms`

Un aula es `{ id, name, recentGroupId, upcomingGroupId }`. Los dos IDs de grupo son IDs de grupo de la API principal; `GET /person` los compara con los grupos de quien llama.

"Horario actual" más abajo significa el horario más temprano del aula con fecha posterior a un día antes de `date`, es decir, la lección de hoy o la siguiente que viene. `date` toma por defecto la hora actual con un desfase fijo de UTC-6.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id` | Public | — | Obtiene un aula por ID. Esta ruta es anónima y no está delimitada por iglesia, aunque su ruta no tenga el segmento `public` |
| GET | `/public/church/:churchId` | Public | — | Las aulas de una iglesia, ordenadas por `name` |
| GET | `/public/tree/:churchId` | Public | — | Las aulas de una iglesia como menú de reproductor: `{ treeLabels: ["Classroom"], playlists: [{ id, name, description, image, apiUrl }] }`. Cada `apiUrl` es la URL de producción del `/playlistNew/:classroomId` de esa aula |
| GET | `/player/:churchId?classrooms=` | Public | — | El mismo menú sin `description`, opcionalmente limitado a los IDs de aula separados por comas en `classrooms` |
| GET | `/playlist/:classroomId?date=&resolution=` | Public | — | La lista de reproducción del horario actual del aula, en el formato de secciones de `/venues/playlist/:venueId` (los archivos no tienen `thumbnail`), con las personalizaciones de la iglesia que programó aplicadas (los elementos eliminados se omiten, se usa el orden personalizado). Un horario que apunta a un proveedor externo se construye a partir del feed de ese proveedor. `resolution=1080` elige enlaces de video en 1080p. 404 con `{ error }` cuando no hay nada programado. Registra una descarga de la lista para la iglesia, una vez por dirección IP al día |
| GET | `/playlistNew/:classroomId?date=&resolution=` | Public | — | Lo mismo en el formato de diapositivas de `/venues/playlistNew/:venueId`. 404 con `{ error }` cuando no hay nada programado. Esta ruta no maneja los horarios que apuntan a un proveedor externo: la búsqueda de la sede falla con un `500` |
| GET | `/` | JWT | — | Enumera las aulas de la iglesia, ordenadas por `name` |
| GET | `/person` | JWT | — | Las aulas de la iglesia cuyo `recentGroupId` o `upcomingGroupId` es uno de los grupos de quien llama (tomados del token). Devuelve `[]` cuando quien llama no está en ningún grupo |
| POST | `/` | JWT | Schedules.Edit | Crea o actualiza aulas (por lote) |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina un aula. Sus horarios no se eliminan con ella. Devuelve `{}` |

## Horarios

Ruta base: `/schedules`

Un horario es `{ id, classroomId, scheduledDate, lessonId, venueId, displayName, externalProviderId, programId, studyId }`. `scheduledDate` se guarda como fecha sin hora. Para una lección de un proveedor externo, `externalProviderId`, `programId`, `studyId`, `lessonId` y `venueId` contienen los IDs de ese proveedor.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/classroom/:classroomId` | Public | — | Todos los horarios de un aula, ordenados por `scheduledDate` |
| GET | `/:id` | JWT | — | Obtiene un horario por ID. 404 si no existe o pertenece a otra iglesia |
| GET | `/classroom/:classroomId` | JWT | — | Los horarios de la iglesia para un aula, ordenados por `scheduledDate` |
| POST | `/` | JWT | Schedules.Edit | Crea o actualiza horarios (por lote). 404 si un `classroomId` no es una de las aulas de la iglesia. `venueId` no se verifica, porque las aulas programan lecciones publicadas por otras iglesias |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina un horario. Devuelve `{}` |

## Personalizaciones

Ruta base: `/customizations`

Una personalización es `{ id, venueId, classroomId, contentType, contentId, action, actionContent }`. `contentId` es el ID de una sección, rol o acción de la sede. Las rutas de lista de reproducción leen dos valores de `action`: `remove` quita ese elemento, y `sort` usa `actionContent` como su número de orden en lugar del del editor.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/public/venue/:venueId/:churchId?classroomId=` | Public | — | Las personalizaciones de una iglesia para una sede. Con `classroomId`, solo las filas sin aula más las filas de esa aula |
| GET | `/:id` | JWT | — | Obtiene una de las personalizaciones de la iglesia por ID |
| GET | `/venue/:venueId?classroomId=` | JWT | — | Las personalizaciones de la iglesia para una sede, con el mismo filtro opcional `classroomId` |
| POST | `/` | JWT | Schedules.Edit | Crea o actualiza personalizaciones (por lote) |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina una personalización. Devuelve `{}` |

## Proveedores externos

Ruta base: `/externalProviders`

Un proveedor externo es `{ id, name, apiUrl }`: un catálogo de lecciones de terceros que una iglesia ha registrado. `apiUrl` debe devolver un catálogo con la forma de `GET /lessons/public/tree` (programas, estudios, lecciones, sedes), y el `apiUrl` de cada sede debe devolver un feed de sede con la forma de `GET /venues/public/feed/:id`. Las rutas públicas de abajo obtienen esas URL en nombre de quien llama. Las URL de proveedor deben ser `https` en un nombre de host público (sin direcciones IP ni hosts privados), un feed de sede debe estar en el propio host del proveedor (o en `lessons.church`), no se siguen redirecciones, y cada obtención expira a los 10 segundos. Un ID de proveedor desconocido, una obtención fallida o una sede que no está en el catálogo producen un `500`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/:id/lessons` | Public | — | El catálogo del proveedor, obtenido de su `apiUrl` y devuelto tal cual |
| GET | `/:id/venue/:venueId` | Public | — | El feed de una sede, encontrada por ID en cualquier parte del catálogo. `bottomLine`, `verse`, `parentQuestion` y `parentNote` se completan a partir de la lección del catálogo cuando el feed los deja en blanco |
| GET | `/:id/venue/:venueId/actions` | Public | — | Esa sede como resumen de acciones, con la forma de `/venues/public/actions/:id` |
| GET | `/:id/venue/:venueId/planItems` | Public | — | Esa sede como elementos de plan de servicio, con la forma de `/venues/public/planItems/:id` |
| GET | `/playlist/:externalProviderId/:programId/:studyId/:lessonId/:venueId` | Public | — | Esa sede como lista de reproducción: `{ lessonName, lessonTitle, lessonImage, lessonDescription, bottomLine, verse, parentQuestion, parentNote, venueName, messages: [{ name, files: [{ name, url, seconds, loopVideo }] }] }`. Solo se incluyen las acciones `play`. La sede se encuentra siguiendo los cuatro IDs a través del catálogo |
| GET | `/` | JWT | — | Enumera los proveedores externos de la iglesia |
| GET | `/:id` | JWT | — | Obtiene uno de los proveedores externos de la iglesia por ID |
| POST | `/` | JWT | Schedules.Edit | Crea o actualiza proveedores externos (por lote). Cada elemento: `{ id?, name, apiUrl }` |
| DELETE | `/:id` | JWT | Schedules.Edit | Elimina un proveedor externo. Devuelve `{}` |

## Internos y mantenimiento

Estas rutas existen para la operación, no para las apps cliente. Ninguna está protegida por un secreto compartido, así que las columnas **Auth** y **Permission** son toda su protección. Las rutas de mantenimiento que pertenecen a un recurso se listan junto a él: `GET /bundles/zip`, `GET /bundles/queue/health`, `POST /bundles/queue/clear-stuck`, `GET /files/cleanup` y `GET /variants/createWebms`.

### Estado

Ruta base: `/`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Banner del servicio: `{ name, version, status, timestamp }`. No toca la base de datos |
| GET | `/favicon.ico` | Public | — | Siempre responde `204` sin cuerpo |
| GET | `/health` | Public | — | Comprobación de estado. Ejecuta una consulta trivial a la base de datos y devuelve `{ status, environment, modules: { loaded }, timestamp }`. El código de estado HTTP siempre es `200`; `status` es `healthy` cuando la consulta funciona y `degraded` cuando no, así que lea el cuerpo en lugar del código de estado |

### Notificación de transcodificación

Ruta base: `/pingback`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | No hace nada. El controlador está vacío: acepta cualquier cuerpo, no realiza ningún trabajo y no devuelve datos. Los resultados de transcodificación de video llegan al servicio como eventos de notificación que maneja una función en segundo plano separada, no por esta ruta |

### Detalles de IP

Ruta base: `/ipDetails`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/lookup` | JWT | Lessons.Edit | Ejecuta bajo demanda el relleno de geolocalización de IP. Consulta hasta 10 direcciones IP de descarga que todavía no tienen ubicación con un servicio externo de geolocalización, y guarda la ciudad, región, país, coordenadas y proveedor de internet que informa `GET /downloads/:programId/geo`. Funciona en todas las iglesias, no lleva cuerpo, y no hace nada cuando no hay una clave de geolocalización configurada. Devuelve `{}` |

### Temporal

Ruta base: `/temp`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/venue/:venueId` | Public | — | Una exportación aplanada de una sede, conservada en un controlador que la fuente llama `TempController`: `{ name, lessonName, lessonDescription, studyName, programName, sections: [{ name, actions: [{ actionType, content, files }] }] }`. Se omiten las acciones `Download` y solo las acciones `Play` llevan `files`. No tiene manejo de no encontrado: una sede desconocida, o una cuya lección, estudio o programa no estén en vivo, falla con un `500`. `/venues/public/feed/:id` cubre el mismo terreno pero responde 404 en su lugar |

## Páginas relacionadas

- [Referencia de endpoints](./index.md): convenciones de solicitud y los módulos de la API principal
- [Autenticación y permisos](./authentication.md): flujo de inicio de sesión y el JWT que acepta este servicio
- [Servidor MCP](../mcp.md): cómo se reenvían las rutas `/lessons/...` a este servicio
- [LessonsApp](../../web-apps/lessons-app.md): la app web de Lessons.church que llama a estas rutas

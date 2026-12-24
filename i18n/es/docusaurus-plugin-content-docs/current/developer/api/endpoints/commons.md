---
title: "Endpoints de Commons"
description: "Consulte cada ruta de la API de Commons que está detrás de WorshipCommons: explore canciones y elementos, envíe trabajos para revisión, presente reportes y modere la cola."
---

# Endpoints de Commons

<div class="article-intro">

El módulo Commons es el backend de [WorshipCommons](https://worshipcommons.org), una biblioteca compartida de canciones y otros elementos de adoración. Sirve el catálogo público, la biblioteca guardada de cada usuario y su página de autor, el flujo de envío y revisión, los reportes sobre contenido publicado y las herramientas de moderación.

</div>

**Ruta base:** `/commons`

## Autenticación y acceso {#authentication-and-access}

Commons funciona de forma distinta a los otros módulos en tres aspectos.

**La biblioteca no está delimitada a una iglesia.** Todos ven el mismo catálogo. Los registros pertenecen al usuario que los publicó o envió (el `id` de usuario en el token), no al `churchId` del token, por lo que cualquier token válido de ChurchApps identifica a quien llama. Los IDs de Commons son cadenas de 11 caracteres, no UUID.

**El acceso anónimo se decide ruta por ruta.** En las tablas de esta página:

- **Public** significa que no se necesita token. Cuando una descripción indica que el token es opcional, enviarlo agrega datos para quien llama.
- **JWT** significa que se requiere un usuario con sesión iniciada. Un token faltante o inválido recibe un `401`.

**La moderación no es un permiso de iglesia.** La columna Permission usa estos valores:

| Permiso | Quién lo cumple |
|------------|-----------------|
| — | Cualquiera en una ruta Public, cualquier usuario con sesión iniciada en una ruta JWT |
| Asset publisher | El publicador principal del elemento o uno de sus co-publicadores. Cualquier otro recibe `404` |
| Submitter or reviewer | El usuario que creó el envío, o un revisor. Cualquier otro recibe `404` |
| Reviewer | Un administrador del servidor o un editor musical. Cualquier otro recibe `401` |
| Server.Admin | Solo un administrador del servidor. Un editor musical recibe `403` con `{ errors: ["Server admin required"] }`, cualquier otro recibe `401` |

- **Administrador del servidor** es el permiso `Server.Admin` (consulte [Autenticación y permisos](./authentication.md#server-admin)), que tienen las personas que operan el servidor: el personal de ChurchApps en la API alojada. No es el rol de administrador de una iglesia, y no existe ningún permiso de Commons que una iglesia pueda otorgar. La verificación lee la lista de permisos dentro del JWT, así que el token debe ser de una iglesia y llevar `Server.Admin`, como el token que usa B1Admin. El sitio de WorshipCommons inicia sesión a los usuarios a nivel de usuario, y ese token no lleva permisos de iglesia. Con él, un administrador del servidor se trata como un usuario común, con dos excepciones que consultan el permiso en membresía: `GET /commons/admin/status` informa `admin: true`, y `POST /commons/songs/:id/abc` y `POST /commons/submissions/:id/submit` aplican la exención de revisor para canciones cerradas a ediciones de la comunidad.
- **Editor musical** es un usuario cuyo id o correo aparece en la configuración `COMMONS_MUSIC_EDITORS` del servidor. Los editores musicales pueden trabajar la cola de revisión y registrar la compuerta de escucha, pero una aprobación que cambie derechos necesita a un administrador del servidor: la primera publicación de un elemento nuevo, un cambio en `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` o `detail.masterLicense`, o un demo, stems, master o grabación de acompañamiento añadido.
- **Revisor** es cualquiera de los dos anteriores.

Los errores de validación llegan como `{ errors: ["message"] }` con cadenas simples. Muchas respuestas de no encontrado y de no permitido son un objeto vacío con el código de estado.

## Canciones

Ruta base: `/commons/songs`

Vistas con forma de canción sobre las tablas de elementos, usadas por el sitio de WorshipCommons y por la búsqueda de canciones en B1Admin. `GET /library`, las dos rutas `/:id/library`, `POST /:id/abc` y `POST /` son adaptadores sobre las rutas más nuevas de [Elementos](#assets) y [Envíos](#submissions), mantenidas para clientes anteriores a ellas.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Enumera las canciones publicadas, de las más populares a las menos populares. `sundayReady=true` deja solo las canciones listas para el domingo y reemplaza `confidence` (un nivel exacto de confianza); `language` es un nombre de idioma exacto, como `English`; `q` coincide sin distinguir mayúsculas en el título, la primera línea o el autor. Las filas son compactas: los campos vacíos se omiten, y los archivos aparecen como indicadores (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) y un `packageDir` en lugar de URL |
| GET | `/lyric-index` | Public | — | La letra de cada canción publicada para la búsqueda del lado del cliente: `[{ id, lyrics }]`, sin acordes, directivas ni etiquetas de sección. En caché durante 5 minutos |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Verificación de duplicados antes de enviar: hasta 5 canciones publicadas cuyo título o primera línea cantada coincide, como `[{ id, title, writer }]`. Un `writer` coincidente solo sube la posición de un resultado. Devuelve `[]` cuando `title` y `firstLine` están ambos en blanco |
| GET | `/mine` | JWT | — | Las canciones que publica quien llama (como publicador principal o co-publicador) en cualquier estado, de las más recientes a las más antiguas, cada una con `status` y `fileUrls` |
| GET | `/library` | JWT | — | Las canciones guardadas por quien llama (solo publicadas), de las guardadas más recientemente a las más antiguas. Vista con forma de canción de `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Una canción publicada: sus campos y su texto ChordPro, `fileUrls` (rol del archivo a URL pública), derechos (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors` y los campos de la compuerta de escucha. 404 cuando la canción no existe o no está publicada |
| GET | `/:id/page` | Public | — | Todo lo que necesita la página de la canción en una sola llamada: `{ song, history, family, similar }`. `song` es la carga de `GET /:id`, `history` la línea de tiempo de envíos aprobados, `family` las canciones padre, hermanas e hijas enlazadas por `parentSongId`, y `similar` hasta 6 canciones del mismo idioma, cada una con un `reason` de una oración. 404 cuando no está publicada |
| GET | `/:id/chordpro` | Public | — | Descarga una canción publicada como archivo de texto ChordPro (un adjunto `.cho` con el nombre del título). Cuenta como una descarga, como máximo una por dirección IP al día. 404 cuando no está publicada |
| GET | `/:id/lyrics` | Public | — | Descarga la letra de una canción publicada, sin acordes, como adjunto `.txt`. Cuenta como descarga de la misma forma. 404 cuando no está publicada |
| POST | `/` | JWT | — | Envío de canción en una sola llamada (adaptador). Cuerpo: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, donde `files` puede contener `demoAudio`, `sheetPdf` y `stemsZip`, cada uno como `{ name, contentType, base64 }`. `language` por defecto es `English` y `license` es `WC`. Crea un envío en borrador, guarda los archivos y lo envía a revisión; si eso falla, el borrador se descarta. Devuelve `{ id, submissionId, title, status: "pending" }`. 400 cuando falta `title`, `chordPro` o `certified`, o la validación falla; 409 y 429 igual que `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Guarda una canción publicada en la biblioteca de quien llama (adaptador de `PUT /commons/assets/:id/saved`). Devuelve `{ inLibrary: true }`. 404 cuando el id no es una canción publicada |
| POST | `/:id/abc` | JWT | — | Propone una transcripción ABC de la melodía de una canción publicada. Cuerpo: `{ abc }` (texto, obligatorio, máximo 100 000 caracteres; 400 en otro caso). Crea un envío `additionalFile` con `tune.abc` y lo envía, devolviendo `{ id, status: "pending" }` con el id del envío. 403 cuando la licencia de la canción reserva todos los cambios para su autor y quien llama no es ni uno de sus publicadores ni un revisor; 404 cuando el id no es una canción publicada; 409 y 429 igual que `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Quita una canción de la biblioteca de quien llama. Devuelve `{ inLibrary: false }`. 404 cuando el id no es una canción publicada |

## Elementos {#assets}

Ruta base: `/commons/assets`

Un elemento es el registro público de un artículo de la biblioteca de cualquier tipo; una canción es un elemento con campos adicionales de canción. El `status` de un elemento es `pending` (nunca publicado), `published`, `unpublished` o `removed`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Busca elementos publicados. `tags` va separado por comas y cada etiqueta debe coincidir; `q` busca en el nombre o la descripción; `featured=true` deja los elementos destacados; `sort` es `downloads`, `saves` o `featured` (por defecto: los publicados más recientes primero); `pageSize` tiene 50 por defecto (máximo 200). Devuelve `{ assets, total, page, pageSize }`. Cada elemento lleva `publisherName`, `files` (cada uno con un `role`) y `fileUrls` (rol del archivo a URL pública) |
| GET | `/saved` | JWT | — | Los elementos guardados por quien llama (solo publicados), de los guardados más recientemente a los más antiguos, con la misma forma que los resultados de búsqueda |
| GET | `/mine` | JWT | — | Los elementos que publica quien llama (como publicador principal o co-publicador) en cualquier estado, de los más recientes a los más antiguos, cada uno con `hasPendingSubmission` |
| GET | `/:id` | Public | — | Obtiene un elemento con `version` (el número de envíos aprobados), `hasPendingSubmission` y, para una canción, los campos de canción en `detail`. Un token es opcional: con uno, la respuesta agrega `mySaved`, y los publicadores del elemento y los Server.Admin también pueden leerlo mientras está `pending` o `unpublished` (los demás reciben 404). Un elemento `removed` devuelve 410 con `{ removedReason }` |
| GET | `/:id/history` | Public | — | La línea de tiempo de envíos aprobados del elemento, de la más antigua a la más reciente: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404 cuando el elemento no existe o sigue `pending` |
| GET | `/:id/editable` | JWT | — | La copia desde la que se inicia una edición, con la forma del `payload` de un envío: `{ name, description, tags, language, license, detail }`. 404 para un elemento `pending` o `removed`; un elemento `unpublished` solo se devuelve a sus publicadores y revisores |
| POST | `/:id/download` | Public | — | Cuenta una descarga (como máximo una por dirección IP al día) y devuelve `{ url, downloadCount }`, donde `url` es la URL pública del archivo `content` del elemento. Un elemento sin archivo `content` devuelve solo `{ downloadCount }`. 404 cuando no está publicado |
| POST | `/:id/files/:name/download` | Public | — | Cuenta una descarga de la misma forma y devuelve `{ url, downloadCount }` para un archivo vigente. `:name` es el nombre almacenado del archivo (codifique en URL las barras) o solo su nombre base. 404 cuando el elemento no está publicado o no tiene ese archivo |
| POST | `/:id/unpublish` | JWT | Asset publisher | Oculta el elemento propio de quien llama: `published` pasa a `unpublished`, conservando archivos e historial. Devuelve `{ status: "unpublished" }`. 404 cuando el elemento no existe o quien llama no es uno de sus publicadores; 400 cuando no está `published` |
| POST | `/:id/republish` | JWT | Asset publisher | Vuelve a publicar el elemento propio de quien llama: `unpublished` pasa a `published`. Devuelve `{ status: "published" }`. 404 y 400 igual que en unpublish |
| PUT | `/:id/saved` | JWT | — | Guarda o quita de guardados un elemento publicado para quien llama. Cuerpo: `{ saved }` (booleano). Devuelve `{ saved }`. 404 cuando no está publicado |

## Autores

Ruta base: `/commons/authors`

Un autor es la página pública de un escritor. Un usuario puede editar la página vinculada a su cuenta.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | La página de autor vinculada a quien llama: `{ id, name, bio, portraitUrl, links, supportLinks }`. Devuelve `{}` cuando quien llama no tiene una |
| GET | `/by-name?name=` | Public | — | La página del autor con ese nombre exacto, con la misma forma que `/mine`. Devuelve `{}` cuando no existe |
| GET | `/:id` | Public | — | Una página de autor más `songs`, las canciones publicadas del autor como `[{ id, title, year, language, license }]`. 404 cuando el autor no existe |
| PUT | `/mine` | JWT | — | Reemplaza la `bio` y los `links` de quien llama. Cuerpo: `{ bio, links, supportLinks }`; `bio` tiene como máximo 2 000 caracteres, y `links` y `supportLinks` son listas de hasta 5 entradas `{ label, url }` con URL `http` o `https`. Omita `supportLinks` para conservar los guardados. Devuelve la página guardada. 400 ante un error de validación; 404 cuando no hay una página de autor vinculada a quien llama |

## Envíos {#submissions}

Ruta base: `/commons/submissions`

Un envío es una propuesta sobre un elemento: un elemento nuevo, o un cambio a uno publicado hecho por su publicador o por cualquier otra persona. Su `type` es `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` o `removal`, tomado de `payload.type` o inferido. El ciclo de vida que implementa el código:

1. **Borrador.** `POST /` crea el envío como `draft`. Para un elemento nuevo también crea el elemento como `pending`, con quien llama como publicador. `PUT /:id` edita el borrador.
2. **Subir archivos.** Cada archivo necesita el nombre convencional de su rol en el tipo de elemento, como `demoAudio.mp3` o `tune.abc`. Llame a `POST /:id/postUrl` con el nombre. Cuando el servidor usa almacenamiento S3, la respuesta es un envío de formulario prefirmado: envíe sus `fields` y el archivo a su `url`, y luego registre el archivo con `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Cuando el servidor guarda los archivos en disco, la respuesta apunta a `POST /:id/upload/:name` con `authRequired: true`: envíe el mismo formulario multiparte allí con el token de portador, y la API guarda y registra el archivo en un solo paso. Un archivo de hasta 1 MB puede omitir ambos pasos y enviarse en línea como `base64` en `POST /:id/files`. Las subidas permanecen privadas hasta la aprobación.
3. **Enviar.** `POST /:id/submit` valida el payload y los archivos según el tipo de elemento y pasa el envío a `pending`. Solo puede haber un envío pendiente por elemento, un usuario puede tener 5 pendientes a la vez, y un usuario puede enviar 20 envíos que crean un elemento nuevo (`new`, `translation`, `arrangement`) en total, salvo que el servidor fije otro límite para ese usuario.
4. **Revisión.** Un revisor aprueba, pide cambios o rechaza (consulte [Administración (moderación)](#admin-moderation)). Aprobar pone `approved`, hace vigentes los campos y archivos propuestos y publica el elemento; un `removal` aprobado lo despublica en cambio, y una edición a un elemento despublicado lo deja despublicado. Pedir cambios devuelve el envío a `draft` con la nota del revisor en `reviewNote`, conservando los archivos, para editarlo y enviarlo de nuevo. Rechazar pone `rejected` y elimina los archivos propuestos, junto con el elemento si nunca fue publicado.
5. **Retirar.** `POST /:id/withdraw` devuelve un envío pendiente a `draft`, y `DELETE /:id` descarta un borrador. El estado `withdrawn` lo fija solo el sistema, en los envíos abiertos de un elemento que se da de baja.

Se envía un correo a quien envió cuando se recibe un envío, cuando se aprueba, cuando se devuelve para cambios o cuando se rechaza. Un trabajo nocturno elimina los borradores creados hace más de 14 días.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | Los envíos de quien llama, de los más recientes a los más antiguos, filtrables opcionalmente por `status`. Cada fila agrega `assetType`, `assetName` y `assetStatus` del elemento, además de `isNewAsset` e `isThirdParty` (quien llama no es uno de los publicadores del elemento) |
| GET | `/licenses` | JWT | — | Los ids de licencia otorgados a quien llama además de la lista estándar del tipo de elemento, como arreglo de cadenas (`[]` cuando quien llama no tiene concesiones) |
| GET | `/:id` | JWT | Submitter or reviewer | Obtiene un envío en cualquier estado, con `submittedByName`, `assetType`, `assetName` y `assetStatus` del elemento, `isNewAsset`, `isThirdParty`, `files` (los archivos propuestos, cada uno con una `url` firmada válida por 2 horas salvo que proponga una eliminación) y `live` (el elemento vigente con sus `files`, `fileUrls` y `payload` editable). 404 cuando no existe o pertenece a otra persona |
| GET | `/:id/preview?token=` | Public | — | El mismo payload que `GET /:id`, para la vista previa del producto incrustada en la pantalla de revisión, que no envía sesión. Requiere el `token` firmado del `previewUrl` que devuelve `GET /commons/admin/submissions/:id` (válido por 2 horas); 404 sin uno válido |
| POST | `/` | JWT | — | Inicia un borrador. Cuerpo: `{ assetType, payload, note }` para un elemento nuevo, o `{ assetId, payload, note }` para proponer un cambio a uno existente. `payload` es `{ name, description, tags, language, license, type, detail }`, donde `detail` contiene los campos propios del tipo de elemento. Devuelve `{ submissionId, assetId, status: "draft" }`. 400 cuando no se envía ni `assetId` ni un `assetType` conocido; 404 cuando el elemento no existe o fue removido |
| PUT | `/:id` | JWT | Submitter or reviewer | Actualiza un borrador. Cuerpo: `{ payload, note }`; un `payload` enviado reemplaza completo el guardado. Devuelve 204. 400 cuando el envío no es un `draft` |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Obtiene las instrucciones de subida para un archivo de un borrador. Cuerpo: `{ name, contentType }`; `name` debe ser un nombre de archivo que acepte el tipo de elemento (400 en otro caso). Devuelve `{ url, fields, method: "POST" }`: con almacenamiento S3, un envío de formulario prefirmado que vence en 1 hora y está limitado al tamaño máximo de ese archivo; con almacenamiento en disco, la URL `upload/:name` y `authRequired: true`. 400 cuando el envío no es un `draft` |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Sube un archivo de un borrador a través de la API: datos de formulario multiparte con un único campo `file`, de hasta 50 MB (413 por encima). Guarda el archivo como pendiente, lo registra y devuelve el registro del archivo. 400 cuando falta `file` o está vacío, `:name` no es aceptado para el tipo de elemento, o el envío no es un `draft` |
| POST | `/:id/files` | JWT | Submitter or reviewer | Registra un archivo propuesto en un borrador. Cuerpo: `{ name, sizeBytes, contentHash }` después de una subida prefirmada, `{ name, action: "remove" }` para proponer quitar un archivo vigente, o `{ name, contentType, base64 }` para subirlo en línea (límite de 1 MB). El `action` guardado es `replace` cuando existe un archivo vigente con ese nombre, y `add` en otro caso. Devuelve el registro del archivo `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }`. 400 por un nombre que el tipo de elemento no acepta, una eliminación de un archivo que no está vigente, o un envío que no es un `draft` |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Envía un borrador a revisión: `draft` pasa a `pending`. Devuelve `{ status: "pending" }`. 400 con cada problema de validación listado en `errors` (campos obligatorios, licencia, declaraciones, reglas de archivos, un archivo registrado que nunca se subió); 409 cuando un archivo idéntico ya está publicado bajo otro elemento, o cuando otro envío del mismo elemento está pendiente; 429 cuando quien envía ya tiene 5 envíos pendientes o alcanzó el límite de elementos nuevos |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Devuelve un envío pendiente a `draft` para que pueda editarse o eliminarse. Devuelve `{ status: "draft" }`. 400 cuando no está `pending` |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Quita un archivo propuesto de un borrador, tanto el registro como la subida pendiente. Devuelve 204. 400 cuando el envío no es un `draft` |
| DELETE | `/:id` | JWT | Submitter or reviewer | Elimina un borrador y sus archivos propuestos. Si el elemento nunca fue publicado y no tiene otro envío abierto, también se elimina el elemento. Devuelve 204. 400 cuando el envío no es un `draft` |

## Reportes

Ruta base: `/commons/reports`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Presenta un reporte sobre contenido de la biblioteca. Un token es opcional. Cuerpo: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (lo que se reporta) y `details` son obligatorios; `reason` es `copyright` (el predeterminado), `ai`, `policy`, `quality` u `other`; un reporte de derechos de autor también necesita `name`, `email`, `signature` y `reporterRole`. Quien llama con sesión iniciada que envíe `reporterRole: "writer"` presenta una solicitud de escritor: solo son obligatorios `assetId` y `details`, y `reason` es `copyright` salvo que se envíe `other`. Devuelve `{ id }` y envía un correo de confirmación a la dirección del reporte. 400 cuando falta un campo obligatorio; 429 después de 3 reportes en una hora desde una misma dirección IP o un mismo correo (no se aplica cuando la API se ejecuta en su entorno `dev`) |

Los administradores del servidor listan, toman y resuelven los reportes con las rutas de administración de abajo.

## Administración (moderación) {#admin-moderation}

Ruta base: `/commons/admin`

La API de moderación detrás de la pestaña Commons de la página Server Admin de B1Admin. Las filas se agrupan como esa pantalla: la cola de revisión, los reportes, los elementos y luego el mantenimiento. Consulte [Autenticación y acceso](#authentication-and-access) para saber qué significan Reviewer y Server.Admin, y por qué algunas rutas de aquí son Public.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | Indica a un cliente qué herramientas de moderación mostrar sin provocar un 401. Devuelve `{ admin: false, musicEditor: false }` a quien llama anónimo y a los usuarios comunes, y `{ admin, musicEditor, pendingCount }` a un administrador del servidor o editor musical |
| GET | `/types` | Public | — | El registro de tipos de elemento: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | La cola de revisión de todos los tipos de elemento: envíos en `status` (por defecto `pending`), con la puntuación de triaje más alta primero y luego los más antiguos, 100 por página. Filtre por `product` o `assetType`. Las filas omiten `payload` y agregan `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate` y, para canciones, un resumen `song` |
| GET | `/submissions/:id` | JWT | Reviewer | Detalle de revisión de un envío: el envío con sus `files` propuestos (URL firmadas), el elemento `live` (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` frente a la versión vigente), `qualityDetail`, `submitterStats`, los `detailFields` y `attestations` del tipo de elemento, y un `previewUrl` cuando el tipo tiene vista previa de producto. 404 cuando falta el envío o su elemento |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Aprueba un envío pendiente y lo publica. Cuerpo opcional: `{ note, declineFiles }`, donde `declineFiles` es `[{ name, reason }]` con los archivos propuestos que se dejan fuera. Devuelve `{ status: "approved", assetId, declined }`. 400 cuando el envío no está `pending`, el elemento fue removido o `declineFiles` no es válido; 403 cuando un editor musical aprueba un cambio de derechos |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Devuelve un envío pendiente a `draft` con una nota para quien envió. Cuerpo: `{ note }` (obligatorio; se conservan los primeros 500 caracteres). No se publica ni se descarta nada. Devuelve `{ status: "draft" }`. 400 sin nota; 404 para un envío desconocido; 409 cuando no está `pending` |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Rechaza un envío pendiente. Cuerpo: `{ reason, note }`, ambos obligatorios; `reason` es `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` u `other`. Elimina los archivos propuestos y, cuando nunca se publicó nada, el elemento. Devuelve `{ status: "rejected" }`. 400 cuando falta un campo o el envío no está `pending` |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Sirve una subida pendiente a los reproductores de revisión y a las etiquetas de imagen, que no envían token. Funciona solo con los valores `exp` y `sig` de una `url` firmada del archivo (emitida cuando el servidor guarda archivos en disco, válida por 2 horas) y mientras el envío esté en `draft` o `pending`; en otro caso, 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Lista los reportes, de los más antiguos a los más recientes, filtrables opcionalmente por `status` (`open`, `reviewing`, `resolved`) y `reason`. Cada fila agrega el `assetName` y `assetStatus` del elemento vinculado |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Toma un reporte abierto: `open` pasa a `reviewing`, con quien llama como `reviewedBy`. Devuelve `{ status: "reviewing" }`. 400 cuando el reporte no está `open` |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Resuelve un reporte. Cuerpo: `{ resolution, action, note }`; `resolution` es `upheld`, `dismissed` o `duplicate`, y `action` es `none` (el predeterminado), `unpublish` o `remove`, aplicado al elemento vinculado. Envía un correo a quien reportó y a los publicadores del elemento cuando este se da de baja. Devuelve `{ status: "resolved" }`. 400 por un valor desconocido, un reporte ya resuelto, o una acción en un reporte sin elemento vinculado |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Explora elementos en cualquier estado, los modificados más recientemente primero, 100 por página. `q` busca parte del nombre o un id de elemento exacto. Cada fila agrega `publishers` (`[{ id, name }]`), `publisherName` y `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Reemplaza los publicadores de un elemento. Cuerpo: `{ userIds }`, una lista de hasta 20 ids de usuario; el primero pasa a ser el publicador principal y el resto co-publicadores. Devuelve `{ publishers: [{ id, name }] }`. 400 por una lista mal formada |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Oculta un elemento publicado: `published` pasa a `unpublished` con el motivo `policy`, conservando archivos e historial. Devuelve `{ status: "unpublished" }`. 400 cuando no está `published` |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Vuelve a publicar un elemento despublicado: `unpublished` pasa a `published`. Devuelve `{ status: "published" }`. 400 cuando no está `unpublished` |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Da de baja un elemento de forma definitiva. Cuerpo: `{ reason }`, `copyright` o `policy`. Elimina sus archivos, marca sus envíos abiertos como `withdrawn` y pone el estado `removed`; el id se conserva para que `GET /commons/assets/:id` responda 410 con el motivo. Devuelve `{ status: "removed" }`. 400 por cualquier otro motivo o un elemento ya removido |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Alterna la marca `featured` del elemento. Devuelve `{ featured }` con el nuevo valor |
| GET | `/authors?q=` | JWT | Server.Admin | Busca escritores por nombre: `[{ id, name, userId, userName }]`, donde `userId` es la cuenta vinculada o null. `q` necesita al menos 2 caracteres; de lo contrario, `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Vincula una cuenta a un escritor para que esa persona pueda editar la página del escritor, o la desvincula. Cuerpo: `{ name, userId }`, con `userId: null` para desvincular. Devuelve `{ id, name, userId, userName }`. `400` para un nombre faltante o un id con formato incorrecto, `404` cuando no se encuentra el escritor o la cuenta, `409` cuando el vínculo entra en conflicto con uno existente |
| POST | `/songs/:id/listen` | JWT | Reviewer | Registra la compuerta de escucha de una canción. Cuerpo: `{ keys }`, una lista de hasta 12 nombres de tonalidad, como `G`, `Bb` o `F#m`. La canción pasa a `sunday-ready` cuando las tonalidades cubren todas las tonalidades publicadas y la canción sirve partitura, acordes y diapositivas; una lista vacía borra el registro y restaura el nivel calculado. Devuelve el detalle de la canción. 400 por una lista no válida; 404 cuando la canción no existe o fue removida |
| POST | `/sync-audio` | JWT | Server.Admin | Mantenimiento, sin cuerpo. Para cada canción publicada que ya tenga una salida de audio registrada, lista la carpeta `output/audio` de la canción en el almacenamiento y registra cualquier archivo `.zip` o `.m4a` que haya allí sin registro de archivo. Devuelve `{ scanned, added }` |
| POST | `/sync-output` | JWT | Server.Admin | Mantenimiento, para el trabajo de publicación del pipeline de contenido después de subir los archivos generados de una canción. Cuerpo: `{ ids }`, de 1 a 20 ids de canción (400 en otro caso). Para cada canción registra los archivos generados que encuentra en la carpeta `output/` del paquete, elimina los registros de archivos generados que ya no existen, y completa `scoreSource`, `confidence`, `singTimeSeconds` y un `bpm` o `songKey` vacío a partir de ellos. Devuelve un mapa de id de canción a `{ added, removed }`, o `null` para una canción sin paquete que leer. La primera vez que se registran los archivos generados de una canción, quien envió recibe el correo de aprobación que aprobar retuvo |
| POST | `/score-missing` | JWT | Server.Admin | Mantenimiento, sin cuerpo. Ejecuta el evaluador de calidad con LLM sobre hasta 8 canciones que no tienen puntuación de calidad, o solo tienen una heurística de completitud, y guarda el resultado como puntuación de triaje solo para revisores. Devuelve `{ scored, remaining }`; `remaining` es 1 mientras queden canciones en espera, así que repita la llamada hasta que sea 0. 503 cuando el servidor no tiene una clave de API de LLM configurada |

Las tres rutas de mantenimiento reparan o completan datos y no forman parte de la moderación normal. Solo un administrador del servidor puede ejecutarlas, y un editor musical recibe `403`. Nada en la API llama a `sync-audio` o `score-missing` de forma programada; ambas son seguras de repetir. `sync-output` también se ejecuta sin llamada: un temporizador aplica la misma sincronización cada 30 minutos a las canciones publicadas aprobadas en los últimos 7 días.

## Páginas relacionadas

- [Contenido de Commons](../../architecture/commons.md): el modelo de datos de elementos, el ciclo de vida de los envíos y dónde vive la moderación
- [Referencia de Puntos de Conexión](./index.md): URL base, convenciones de solicitud e índice de módulos
- [Autenticación y permisos](./authentication.md): flujo de inicio de sesión, JWT y modelo de permisos
- [Resumen de WorshipCommons](../../../worship-commons/index.md): cómo ven la biblioteca las iglesias y los escritores

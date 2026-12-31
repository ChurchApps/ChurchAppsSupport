---
title: "Endpoints de Membership"
description: "Referencia de endpoints de la API de Membership de ChurchApps: personas, hogares, grupos, listas, campos personalizados, roles, formularios, configuración, dominios, webhooks y registros de auditoría, con reglas de autenticación y permisos."
---

# Endpoints de Membership

<div class="article-intro">

El módulo Membership administra personas, iglesias, sedes, grupos, hogares, listas guardadas, campos personalizados de persona, roles, permisos, formularios y configuración. Es el módulo más grande y proporciona la capa central de identidad y autorización para todos los demás módulos. También incluye las herramientas de administración a nivel de iglesia: dominios y sitios, webhooks, el registro de auditoría, lotes que se pueden deshacer, exportación y borrado conforme al RGPD, y las comprobaciones de salud del servidor.

</div>

**Ruta base:** `/membership`

## Personas {#people}

Ruta base: `/membership/people`

Cuando una fila indica **Member**, una persona que llama sin People.View puede entrar según la configuración `directoryVisibility` de la iglesia: `Members` (el valor predeterminado) admite un estado de membresía Member o Staff, `Regular Attendees` añade Regular Attendee, `Everyone` añade Visitor, y `Staff` no admite a nadie.

Quien llama admitido como **Member** que además no tiene People.Edit recibe campos del directorio solo en las rutas que listan o buscan personas: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` y `allowDirectMessages`. `contactInfo` omite lo que la persona oculta, y una búsqueda por correo o teléfono no coincide con un valor que quien llama no puede ver.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | People.View or Member | Enumera todas las personas de la iglesia. Quienes llaman sin People.View o People.Edit reciben solo los campos del directorio. Toda persona que tiene un hogar también incluye `householdOrder`, su lugar en él contando desde 0: jefe de familia, cónyuge, hijos, y luego los demás, cada uno del mayor al menor y luego por nombre. Se calcula a partir de las personas devueltas y nunca se guarda, de modo que los clientes pueden ordenar una familia sin fechas de nacimiento |
| GET | `/list?pageSize=` | JWT | People.View or Member | Personas en orden alfabético (apellido y luego nombre). `pageSize` limita cuántas se devuelven; omítalo o envíe `0` para obtener a todas. Quienes llaman sin People.View necesitan acceso al directorio y reciben la vista de directorio: se omiten las personas que han optado por no aparecer y cualquiera fuera del nivel `directoryVisibility` de la iglesia, y se eliminan los campos de contacto que quien llama no puede ver |
| GET | `/:id` | JWT | People.View or own record | Obtiene una persona por ID (incluye los envíos de formularios) |
| GET | `/:id/household` | JWT | People.View or Member | El hogar de la persona tal como lo muestra el directorio: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` cuando la persona no tiene hogar o no aparece en el directorio |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Obtiene varias personas por IDs separados por comas. Quienes llaman con People.ViewNames sin People.View reciben el modelo básico, y se omiten las personas que se dieron de baja (salvo quien llama) |
| GET | `/basic?ids=` | JWT | — | Obtiene información básica (solo el nombre) de varias personas |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, ordenado por apellido y luego por nombre, para los IDs separados por comas que quien llama ya tiene, de modo que los roles sin People.View (donaciones, asistencia) puedan identificar a las personas. Sin búsqueda ni filtro de directorio |
| POST | `/names` | JWT | Any church permission | Igual que `GET /names`. Cuerpo: `{ peopleIds }` (o `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Personas agregadas recientemente. Quienes llaman con People.ViewNames sin People.View (incluso los miembros con acceso al directorio) reciben el modelo básico (`id`, `name.display`, `photo`, `membershipStatus`), y se omiten las personas que se dieron de baja |
| GET | `/guest-register/options?churchId=` | Public | — | Lista de verificación del registro de invitados por QR: devuelve `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, cada uno con `"off"`, `"optional"` o `"required"` (se interpreta a partir de la configuración pública `guestRegistrationFields`; los valores faltantes o mal formados recurren a correo y teléfono como opcionales, y el resto desactivado). Requiere `enableQRGuestRegistration`, salvo que la solicitud incluya un token de sitio o iglesia coincidente; tiene límite de tasa (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Busca personas por nombre o correo electrónico (hasta 100, ordenadas por apellido y luego por nombre). Quienes llaman con People.ViewNames sin People.View (incluso los miembros con acceso al directorio) obtienen una búsqueda por nombre que devuelve el modelo básico; una búsqueda por `email` devuelve `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Busca por número de teléfono |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Obtiene las personas de un grupo específico. `401` salvo que quien llama tenga GroupMembers.View o pertenezca al grupo |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Obtiene todas las personas de un hogar. Quien llama con Attendance.Checkin pero sin ninguno de los dos permisos de personas recibe el modelo de registro de entrada (nombre, foto, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Cualquier otra persona sin People.View o People.Edit solo puede leer su propio hogar (de lo contrario, 401) |
| GET | `/attendance` | JWT | People.Edit | Carga asistentes con filtros (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Recuentos de las personas de la iglesia: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` tiene una entrada `{ group, female, male, unassigned }` por cada franja de edad (`0-3` a `65+`, contando solo a las personas con fecha de nacimiento). Los demás son listas `{ name, count }` (`campus` incluye además el `id` de la sede), y los valores vacíos se cuentan como `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Búsqueda en toda la iglesia de registros que probablemente estén duplicados. Devuelve hasta 100 pares como `{ person1, person2, matchedOn }`, donde `matchedOn` enumera `email`, `phone` o `nameBirthDate` (mismo nombre, apellido y fecha de nacimiento). Las coincidencias de correo y de teléfono también requieren el mismo nombre, y se omite un valor compartido por más de seis personas |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Carga datos de línea de tiempo para personas y grupos. Sin People.View, las personas se devuelven como el modelo básico, sin quienes optaron por no participar. Sin GroupMembers.View, se omiten los grupos confidenciales a los que quien llama no pertenece |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Obtiene una persona para la vista del directorio (respeta las preferencias de visibilidad). Envíe `all` como id para todo el directorio. Con People.View, quien llama recibe el registro completo con los envíos de formularios, o todas las personas en el caso de `all`. Quien pide su propio registro también recibe el registro completo. Cualquier otra persona que llame necesita acceso al directorio (de lo contrario, 401) y recibe el nombre, la foto, `membershipStatus` y los campos de contacto que le permiten ver las reglas de visibilidad; para `all` recibe el modelo básico de las personas del nivel `directoryVisibility` de la iglesia, sin quienes optaron por no aparecer |
| GET | `/claim/:churchId` | JWT | — | Reclama un registro de persona para el usuario actual en una iglesia |
| POST | `/` | JWT | People.Edit or EditSelf | Crea o actualiza personas (por lote) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Busca personas (variante POST). Cuerpo: `{ term }` o `{ email }`; mismas reglas de solo nombres que `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Búsqueda de múltiples condiciones (edad, birthMonth, membershipStatus, etc.). Una condición `hasLogin` (`"true"` o `"false"`) necesita People.View y devuelve 403 sin él. El cuerpo es un arreglo de condiciones; un cuerpo vacío significa sin condiciones, y cualquier otro cuerpo que no sea un arreglo devuelve 400 |
| POST | `/loadOrCreate` | Public | — | Busca o crea una persona por correo electrónico. Cuerpo: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | Registro de invitados por QR. Cuerpo: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (de 1 a 10 miembros; email, phone y maritalStatus se aplican solo al primer miembro). Los campos que la iglesia desactivó se descartan; los valores obligatorios faltantes o inválidos devuelven 400. Primero reutiliza personas existentes: un miembro coincide cuando exactamente una persona no eliminada tiene el mismo nombre (sin distinguir mayúsculas) y el mismo correo electrónico o los mismos dígitos de teléfono (casa, trabajo o celular); un miembro sin correo ni teléfono coincide por nombre dentro del hogar relacionado. Las personas relacionadas nunca se editan. Los miembros no relacionados se unen al hogar relacionado, o bien a un hogar nuevo (con el apellido del primer miembro), como `membershipStatus: "Visitor"` con la `address` compartida. Guarda `comments` como una nota en el primer miembro, agrega a todos al grupo privado `guestRegistrationGroupId` si está configurado, y, cuando `guestRegistrationRecordAttendance` es `"true"`, registra la asistencia en los horarios de servicio programados de ese grupo cuya ventana de registro esté abierta en este momento. Devuelve `{ householdId, people: [{ id, name }] }`, repitiendo los nombres enviados en lugar de los guardados. Las mismas reglas de consentimiento o token y de límite de tasa que la llamada de opciones |
| POST | `/household/:householdId` | JWT | People.Edit | Actualiza las asignaciones de miembros de un hogar |
| POST | `/public/email` | Public | — | Envía un correo electrónico a una persona. Cuerpo: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Compara un conjunto de datos con las personas existentes, por ejemplo antes de crear un registro. Cuerpo: `{ email, phone, firstName, lastName, birthDate }` (todos opcionales). Devuelve hasta 25 personas cuyo correo coincide, cuyo número de casa, trabajo o celular tiene los mismos dígitos, o que comparten nombre, apellido y fecha de nacimiento. Devuelve `[]` cuando el cuerpo no tiene correo, ni teléfono, ni un nombre y fecha de nacimiento completos. Quienes llaman sin People.View reciben solo las personas que el directorio muestra |
| POST | `/merge` | JWT | People.Edit, más acceso a lo que se traslada | Combina dos registros. Cuerpo: `{ winnerId, loserId, person? }`, donde `person` contiene los valores de los campos que se conservarán. Las membresías de grupos, la asistencia, las donaciones, los formularios, las notas y lo demás pasan a `winnerId`, y `loserId` se elimina, todo o nada. Quien llama también necesita acceso de vista a los miembros de grupos, la asistencia y las donaciones, acceso a los formularios, y acceso de edición donde la persona eliminada tenga registros; de lo contrario, `401` con el motivo en `error`. `400` cuando falta un id, ambos son iguales, o `loserId` es el registro propio de quien llama; `404` cuando no se encuentra alguna persona. Devuelve `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Clave de estación | Attendance.Checkin | Agrega un invitado a un hogar existente desde una estación de check-in. Cuerpo: `{ first, last, email, householdId }`. Devuelve `{ id }`. `403` para cualquier otro tipo de credencial; `400` cuando falta un campo o el hogar no existe |
| POST | `/familyMember` | JWT | People.EditSelf | Agrega una persona al propio hogar de quien llama. Cuerpo: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; solo `first` es obligatorio (400 sin él). `last` toma por defecto el apellido de quien llama, y `householdRole` (`Head`, `Spouse`, `Child` u `Other`) toma por defecto `Other`. Quien llama que no sea Head o Spouse del hogar (o que se sepa que tiene menos de 18 años) no puede agregar un `Head` o `Spouse`; el rol se guarda como `Other`. `photo` es una URL de datos PNG de hasta 5 MB; cualquier otro valor se ignora. Devuelve 403 cuando la iglesia tiene un grupo de aprobación del directorio (la configuración `directoryApprovalGroupId`), y 401 cuando quien llama no tiene registro de persona ni hogar. Envía `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Asigna los mismos valores a varias personas. Cuerpo: `{ personIds, updates }`, donde `updates` puede contener `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` y `school`; las demás claves se ignoran. Devuelve 400 cuando `personIds` está vacío o `updates` no tiene ninguna de esas claves, y 404 (con `missingIds`) cuando algún id no está en la iglesia, caso en el que no se cambia nada. Devuelve `{ success, updatedIds, count, batchId }` y envía `person.updated` por cada persona. El `batchId` puede deshacerse mediante [Lotes](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Elimina varias personas a la vez. Cuerpo: `{ personIds }`. Devuelve 400 cuando la lista está vacía y 404 (con `missingIds`) cuando algún id no está en la iglesia, caso en el que no se elimina nada. Devuelve `{ success, deletedIds, count, batchId }` y envía `person.destroyed` por cada persona. El `batchId` puede deshacerse mediante [Lotes](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Elimina una persona |

### Ejemplo: buscar personas

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Ejemplo: crear una persona

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Usuarios {#users}

Ruta base: `/membership/users`

Consulte [Autenticación y permisos](./authentication.md) para los endpoints de inicio de sesión, registro y administración de contraseñas.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/login` | Public | — | Inicia sesión (correo y contraseña, renovación de JWT o authGuid) |
| POST | `/register` | Public | — | Registra un nuevo usuario |
| POST | `/forgot` | Public | — | Envía un correo de restablecimiento de contraseña |
| POST | `/setPasswordGuid` | Public | — | Establece la contraseña con el GUID de autenticación del enlace del correo |
| POST | `/verifyCredentials` | Public | — | Verifica correo y contraseña y devuelve las iglesias asociadas |
| POST | `/loadOrCreate` | JWT | — | Busca o crea un usuario por correo o userId |
| POST | `/setDisplayName` | JWT | — | Actualiza el nombre y el apellido del usuario |
| POST | `/updateEmail` | JWT | — | Cambia la dirección de correo electrónico de un usuario. Cuerpo: `{ email, userId?, code? }`. Cuando quien llama cambia su propia dirección y el servidor puede enviar correo, una solicitud sin `code` envía un código de 6 dígitos a la nueva dirección y devuelve el usuario sin cambios con `codeSent: true`; repetirla con `code` dentro de 15 minutos hace el cambio. 400 por un código incorrecto o vencido, 429 después de demasiados códigos o intentos |
| POST | `/updatePassword` | JWT | — | Cambia la contraseña del usuario (mínimo 6 caracteres) |
| POST | `/updateOptedOut` | JWT | — | Establece el estado de baja de una persona |
| POST | `/sendInviteEmail` | JWT | People.Edit | Envía por correo una invitación a una persona de esta iglesia (`email`, `personName`, `contextName`). El botón dice **Sign Up** para alguien sin cuenta y **Log In** para un usuario existente. Un usuario que nunca ha iniciado sesión recibe en cambio un enlace **Set Your Password** que caduca en 7 días. Es una plantilla fija, así que no cuenta para el límite diario de correos de la iglesia. Tiene sus propios límites: 5 invitaciones al día a una misma dirección y 300 al día para la iglesia (`429` después de eso) |
| GET | `/search?term=` | JWT | Server.Admin | Busca todos los usuarios por nombre o correo electrónico |
| DELETE | `/` | JWT | — | Elimina la cuenta del usuario actual |

## Iglesias

Ruta base: `/membership/churches`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Carga todas las iglesias del usuario actual |
| GET | `/current` | JWT | — | La propia iglesia de quien llama como `{ id, name, subDomain }`, para los clientes que solo tienen un token. 404 si la iglesia ya no existe |
| GET | `/:id` | JWT | — | Obtiene una iglesia por ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Obtiene el usuario administrador de dominio de una iglesia |
| GET | `/:id/impersonate` | JWT | Server.Admin | Suplanta una iglesia (solo administrador del servidor) |
| GET | `/all?term=` | JWT | Server.Admin | Busca todas las iglesias (administración) |
| GET | `/search/?name=` | Public | — | Busca iglesias por nombre |
| GET | `/lookup/?subDomain=&id=` | Public | — | Busca una iglesia por subdominio o ID |
| POST | `/` | JWT | Settings.Edit | Actualiza los datos de la iglesia |
| POST | `/add` | JWT | — | Registra una nueva iglesia. Campos obligatorios: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Busca iglesias por nombre (variante POST) |
| POST | `/select` | JWT | — | Selecciona o cambia a una iglesia. Cuerpo: `{ churchId }` o `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Archiva o desarchiva una iglesia |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Aprueba que una iglesia envíe su propio correo (plantillas de correo, seguimientos de formularios, correos de flujos de trabajo), o retira esa aprobación. Cuerpo: `{ approved }`. Establece o borra `emailApprovedDate` de la iglesia y devuelve la iglesia. 404 si la iglesia no existe |
| POST | `/byIds` | Public | — | Carga varias iglesias por IDs |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Elimina las iglesias abandonadas durante 7 o más días |

## Sedes

Ruta base: `/membership/campuses`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera las sedes de la iglesia, ordenadas por nombre |
| GET | `/:id` | JWT | — | Obtiene una sede por ID |
| GET | `/public/:churchId` | Public | — | Las sedes de una iglesia, solo como `{ id, name }`, para filtros públicos de sede como el explorador de grupos |
| POST | `/` | JWT | Settings.Edit | Crea o actualiza sedes (por lote). Campos: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina una sede. La fila se marca como eliminada y ya no aparece en ninguna de las consultas anteriores |

## Grupos

Ruta base: `/membership/groups`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera todos los grupos |
| GET | `/:id` | JWT | — | Obtiene un grupo por ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Busca grupos por filtros de servicio |
| GET | `/my` | JWT | — | Obtiene los grupos del usuario actual |
| GET | `/my/:tag` | JWT | — | Obtiene los grupos del usuario actual filtrados por etiqueta |
| GET | `/tag/:tag` | JWT | — | Obtiene todos los grupos con una etiqueta específica |
| GET | `/public/:churchId/:id` | Public | — | Obtiene un grupo público por iglesia e ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Obtiene grupos públicos por etiqueta |
| GET | `/public/:churchId/label?label=` | Public | — | Obtiene grupos públicos por etiqueta de categoría |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtiene un grupo público por slug |
| GET | `/public/:churchId/list` | Public | — | Enumera los grupos de una iglesia etiquetados como `standard`, sin los archivados ni los confidenciales. Ordenados por categoría y luego por nombre, cada uno con su `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | Una fila por grupo `standard`: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` y `leaves90` cuentan los últimos 90 días, y `churnRate90` es el número de bajas como porcentaje del tamaño del grupo al inicio de ese periodo |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Detalle de salud de un grupo: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` contiene `{ month, joins, leaves }` para cada uno de los últimos 12 meses calendario, y `demographics` contiene los desgloses `gender` y `ageGroups` de los miembros |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Planes de servicio vinculados al grupo mediante [Grupos asociados](#associated-groups) de tipo de contenido `planType`, primero la fecha de servicio más reciente. Un vínculo cuyo `settings` es `past` o `future` limita sus planes a ese lado de hoy. Devuelve 403 para quien llama que no es miembro y no tiene ninguno de los dos permisos, y `[]` cuando no hay ningún tipo de plan vinculado |
| POST | `/` | JWT | Groups.Edit | Crea o actualiza grupos (genera el slug automáticamente). El cuerpo es un arreglo; `400` cuando no lo es, o cuando un grupo no tiene ni `name` ni `slug` |
| DELETE | `/:id` | JWT | Groups.Edit | Elimina un grupo (también elimina los equipos hijos de los grupos de ministerio) |

## Miembros de grupo

Ruta base: `/membership/groupmembers`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Obtiene un miembro de grupo por ID |
| GET | `/` | JWT | GroupMembers.View* | Enumera los miembros de grupo. Filtre con `?groupId=`, `?groupIds=` o `?personId=`. *También se permite si el usuario está en el grupo o consulta su propio personId, y para `?groupId=` de cualquier grupo no confidencial cuando el usuario tiene Attendance.View o Attendance.Edit (se incluyen los miembros menores de 13 años para ellos) |
| GET | `/my` | JWT | — | Obtiene las membresías de grupo del usuario actual |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Obtiene la lista básica de miembros de un grupo (`id`, `groupId`, `personId`, `displayName`). Para un grupo confidencial, quien llama debe pertenecer a él o tener GroupMembers.View (de lo contrario, 401). Se omiten los miembros que se sabe que tienen menos de 13 años, salvo que quien llama tenga GroupMembers.View, Attendance.View o Attendance.Edit, o dirija el grupo |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Obtiene los líderes de un grupo (público) |
| GET | `/public/:churchId/:groupId` | Public | — | Obtiene la lista pública de un grupo (campos mínimos: `personId`, `displayName`, `leader`, foto). Solo cuando el grupo participa mediante `publicRoster` y no está archivado ni es confidencial; alimenta el elemento `staffGrid` del creador de sitios web |
| POST | `/` | JWT | GroupMembers.Edit | Agrega o actualiza miembros de grupo |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Agrega varias personas a un grupo. Cuerpo: `{ groupId, personIds }`. Las personas que ya están en el grupo se omiten, y el resto se une como no líderes. Devuelve `{ success, addedIds, count, batchId }` (`addedIds` son ids de persona) y envía `group.member.added` por cada una. 400 cuando falta `groupId` o `personIds`. El `batchId` puede deshacerse mediante [Lotes](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Quita varias personas de un grupo. Cuerpo: `{ groupId, personIds }`. Los ids que no están en el grupo se ignoran. Devuelve `{ success, removedIds, count, batchId }` (`removedIds` son ids de persona) y envía `group.member.removed` por cada una. 400 cuando falta `groupId` o `personIds`. El `batchId` puede deshacerse mediante [Lotes](#batches) |
| POST | `/self` | JWT | — | Únase a un grupo como la persona con sesión iniciada. Cuerpo: `{ groupId }` (400 sin él). Solo funciona cuando el `joinPolicy` del grupo es `open`, que es el valor predeterminado. Devuelve 409 con `{ redirect: "request" }` cuando el grupo acepta solicitudes de incorporación (use [Solicitudes para unirse a un grupo](#group-join-requests)), 403 cuando el grupo está `closed`, es un ministerio (marcado como `ministry`, sin importar su `joinPolicy`) o es un grupo confidencial que no acepta solicitudes, 404 cuando falta o está archivado, y 401 cuando quien llama no tiene registro de persona. Quien ya pertenece recibe la membresía existente. Envía `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Quita a un miembro de grupo |

## Solicitudes para unirse a un grupo {#group-join-requests}

Ruta base: `/membership/groupjoinrequests`

Solicitudes para unirse a un grupo cuya `joinPolicy` es `request`. El `status` de una solicitud es `pending`, `approved`, `declined` o `cancelled`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/my` | JWT | — | Las solicitudes de la persona con sesión iniciada, de la más reciente a la más antigua, cada una con el `id` y el `name` del grupo en `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Solicitudes pendientes de un grupo, de la más antigua a la más reciente, cada una con el nombre, la foto y el correo de quien solicita en `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Cada solicitud pendiente de la iglesia, de la más antigua a la más reciente, con `person` y `group` |
| POST | `/` | JWT | — | Solicita unirse a un grupo como la persona con sesión iniciada. Cuerpo: `{ groupId, message }` (un solo objeto; `message` es opcional y se recorta a 1.000 caracteres). Devuelve 400 sin `groupId` o cuando el grupo no acepta solicitudes, 404 cuando el grupo falta o está archivado, y 409 cuando quien llama ya es miembro. Una segunda solicitud mientras hay una pendiente devuelve la existente. Notifica a los líderes del grupo y envía `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Aprueba una solicitud pendiente: agrega a la persona al grupo como no líder, marca la solicitud como `approved`, notifica a quien la hizo y envía `group.member.added`. 404 si no se encuentra, 400 si ya no está pendiente |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Rechaza una solicitud pendiente y notifica a quien la hizo. Cuerpo: `{ declineReason }` (opcional, se recorta a 500 caracteres, y se incluye en la notificación). 404 si no se encuentra, 400 si ya no está pendiente |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Cancela una solicitud. Una solicitud pendiente se marca como `cancelled` en lugar de eliminarse, y una que ya fue resuelta se deja como está. 404 si no se encuentra |

## Grupos asociados {#associated-groups}

Ruta base: `/membership/associatedGroups`

Vincula un grupo a otro registro mediante `contentType` y `contentId`. Los tipos de plan de servicio lo usan (`contentType` `planType`) para decidir qué grupos ven sus planes; consulte `GET /membership/groups/:id/plans`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | Los grupos vinculados a un registro, como filas `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | Los registros vinculados a un grupo. `contentType` es opcional y limita el resultado a un tipo |
| POST | `/` | JWT | Plans.Edit | Crea o actualiza vínculos (por lote). Cada elemento: `{ contentType, contentId, groupId, settings }`. En un vínculo `planType`, un `settings` de `past` o `future` limita los planes que ve el grupo |
| DELETE | `/:id` | JWT | Plans.Edit | Elimina un vínculo |

## Hogares

Ruta base: `/membership/households`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | People.View or People.Edit | Enumera todos los hogares |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Obtiene un hogar por ID |
| POST | `/` | JWT | People.Edit | Crea o actualiza hogares |
| DELETE | `/:id` | JWT | People.Edit | Elimina un hogar |

## Recogida de menores

Ruta base: `/membership/householdpickup`

Las personas en la lista de recogida de un hogar, cada una con un `status` de `trusted` o `notAuthorized`. El registro de entrada lee la lista para que un quiosco pueda mostrar quién puede recoger al niño en la salida.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Enumera las personas de recogida de un hogar, ordenadas por `status` y luego por `name` |
| POST | `/` | JWT | People.Edit | Crea o actualiza personas de recogida (por lote). Cada elemento: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl` y `notes` son opcionales |
| DELETE | `/:id` | JWT | People.Edit | Elimina una persona de recogida |

## Listas

Ruta base: `/membership/lists`

Listas de personas guardadas. Una lista almacena un árbol de `rules`, `{ match, conditions, groups }`, que el servidor evalúa para encontrar a sus personas: `match` es `all`, `any` o `none`, y cada condición indica un `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` o `list`). Consulte [Campos personalizados de persona](../custom-fields.md#filtering-people-and-saved-lists) para las condiciones de campos personalizados. Una lista cuyo `scope` es `private` pertenece a la persona que la creó; para los demás, responde 404.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | People.View | Enumera las listas guardadas, ordenadas por categoría y luego por nombre, cada una con `createdByPersonName`. Se omiten las listas privadas de otras personas |
| GET | `/:id` | JWT | People.View | Obtiene una lista por ID. 404 si no existe o es una lista privada de otra persona |
| GET | `/:id/people` | JWT | People.View | Evalúa las reglas de la lista y devuelve las personas que coinciden. 400 si la lista no tiene `rules`. Una lista cuyas reglas filtran por donaciones también necesita Donations.View (401 sin él) |
| POST | `/preview` | JWT | People.View | Evalúa reglas sin guardar una lista y devuelve las personas que coinciden. Cuerpo: `{ rules, householdInclusion }`; `rules` es obligatorio (400). Las reglas que filtran por donaciones también necesitan Donations.View (401 sin él) |
| POST | `/` | JWT | People.Edit | Crea o actualiza listas (por lote). Campos: `name`, `category`, `rules`, `conditions`, `scope` (`org` por defecto, o `private`), `householdInclusion` (`none` por defecto, `children` o `household`), `autoRefresh`, `notifyOnChange` y `actions`. El creador se establece al crear la lista y no cambia. Las reglas que filtran por donaciones también necesitan Donations.View (401 sin él), y actualizar una lista que quien llama no puede ver devuelve 404 |
| DELETE | `/:id` | JWT | People.Edit | Elimina una lista y sus miembros almacenados. 404 para una lista privada de otra persona |

## Campos de persona

Ruta base: `/membership/personfields`

Las definiciones de los campos personalizados de persona de una iglesia. Consulte [Campos personalizados de persona](../custom-fields.md) para los tipos de campo, los formatos de valor y cómo filtrar personas por ellos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | People.View | Enumera los campos personalizados de persona de la iglesia, ordenados por `sort` y luego por `name`. Se omiten los campos cuyo propio `permissions.view` quien llama no cumple |
| POST | `/` | JWT | People.Edit | Crea o actualiza campos (por lote). Cada elemento: `{ name, fieldType, choices, sort }`. Una actualización reemplaza todas las propiedades, así que omitir `choices` lo borra. Cambiar un campo que pertenece a un paquete de personalización, o que tiene sus propios permisos, requiere Settings.Edit (de lo contrario, 403) |
| DELETE | `/:id` | JWT | People.Edit | Elimina un campo y todos los valores guardados para él. Un campo que pertenece a un paquete de personalización se archiva en su lugar (se conservan los valores), y requiere Settings.Edit |

Desde noviembre de 2026, estos campos de persona se guardan como [campos personalizados](#custom-fields) con `entityType` `person`, de modo que este recurso y `/personfieldvalues` siguen funcionando junto con los nuevos.

## Valores de campos de persona

Ruta base: `/membership/personfieldvalues`

Lo que cada persona tiene guardado para cada campo personalizado, siempre como cadena. Consulte [Campos personalizados de persona](../custom-fields.md#field-values).

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/person/:personId` | JWT | People.View | Cada valor de campo personalizado guardado para una persona |
| GET | `/field/:fieldId` | JWT | People.View | El valor de un campo para cada persona que tiene uno |
| POST | `/` | JWT | People.Edit | Establece o borra valores (por lote). Cada elemento: `{ personId, fieldId, value }`. Los valores se emparejan por persona y campo, así que un valor que ya existe se reemplaza, y un `value` vacío lo elimina. Devuelve cada valor que ahora está guardado para cada persona indicada en la solicitud |

## Personalizaciones

Ruta base: `/membership/customizations`

Los paquetes de personalización de una iglesia: manifiestos JSON que declaran campos personalizados y los colocan en las pantallas de B1 Admin. Consulte [Personalizaciones](../../../b1-admin/settings/customizations.md) para el formato del manifiesto.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/active` | JWT | — | Los paquetes habilitados de la iglesia en orden, para mostrarlos. Envía un ETag débil, de modo que un conjunto sin cambios vuelve como 304 |
| GET | `/` | JWT | Settings.Edit | Todos los paquetes con su última versión, estado de habilitación y orden |
| GET | `/:packId/history` | JWT | Settings.Edit | Cada versión guardada de un paquete |
| POST | `/validate` | JWT | Settings.Edit | Revisa un manifiesto sin guardarlo. Cuerpo: `{ manifest }` (un objeto) o `{ manifestJson }` (una cadena), más un `packId` opcional. Devuelve `{ valid, errors, warnings, impact }`, donde `impact` resume lo que cambiaría la publicación respecto a la última versión del paquete |
| POST | `/publish` | JWT | Settings.Edit | Valida y guarda una nueva versión. Cuerpo igual que para `/validate`, más `name` y `sort` opcionales. 400 con los errores cuando no es válido. La publicación crea o actualiza los campos del paquete y archiva los campos que ya no declara (se conservan los valores). Devuelve `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Establece el orden de los paquetes. Cuerpo: `{ packIds }`. Los paquetes posteriores ganan cuando dos paquetes definen lo mismo |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Habilita o deshabilita un paquete. Cuerpo: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Guarda una versión anterior como la versión más reciente del paquete |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Dispara la acción de webhook de un paquete para un registro. Cuerpo: `{ webhookKey, entityType, entityId, packId? }`. Envía un evento `customization.action` al [webhook](#webhooks) activo de la iglesia con esa clave. 403 cuando ningún paquete habilitado tiene la acción en las pantallas de ese objeto, 404 cuando no hay un webhook coincidente configurado |
| DELETE | `/:packId` | JWT | Settings.Edit | Elimina un paquete y su historial. Los campos que definió solo ese paquete se archivan; se conservan sus valores |

## Campos personalizados {#custom-fields}

Ruta base: `/membership/customfields`

Definiciones de campos personalizados sobre cualquier tipo de objeto (`person`, `group`, `fund`, `donation`, `campaign` y los demás enumerados en [Personalizaciones](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). El acceso sigue los permisos de vista y de edición del propio objeto, y los `config.permissions` de un campo pueden restringirlo aún más.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Los campos de la iglesia, para un tipo de objeto o para todos los tipos que quien llama puede ver. Los campos archivados se omiten salvo que se use `includeArchived=true`. 400 para un `entityType` desconocido |
| POST | `/` | JWT | Object edit | Crea o actualiza un campo o un arreglo de ellos. Un elemento sin `id` coincide con un campo existente por `entityType` y clave. Los campos que pertenecen a un paquete, y los `config.permissions` o `config.memberApp` de un campo, requieren Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Archiva un campo (se conservan los valores). `purge=true` (Settings.Edit) elimina el campo y todos sus valores |

## Valores de campos personalizados

Ruta base: `/membership/customfieldvalues`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/self` | JWT | — | Los valores propios de la persona que inició sesión para los campos de persona marcados `memberApp`: `{ fields, values }`. Cada campo tiene `key`, `label`, `type`, `mode` (`view` o `edit`) y sus ajustes de entrada; `values` asigna una clave de campo a su texto guardado. 401 cuando el inicio de sesión no tiene una persona vinculada |
| POST | `/self` | JWT | People.EditSelf | Establece los valores propios de la persona que inició sesión. Cuerpo: `[{ fieldKey, value }]`, solo para campos marcados `edit`. Se revisa cada elemento antes de escribir nada (400 en el primer problema). 403 cuando la iglesia tiene un grupo de aprobación del directorio; en su lugar envíe una tarea `directoryUpdate` con filas `custom.<key>`. Devuelve la misma forma que `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Cada valor que quien llama puede ver para un registro |
| POST | `/query` | JWT | Object view | Valores de muchos registros a la vez. Cuerpo: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Establece o borra valores (un elemento o un arreglo). Cada elemento se verifica contra el permiso de edición del objeto y del campo antes de escribir nada |

## Roles

Ruta base: `/membership/roles`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | Roles.View | Obtiene un rol por ID |
| GET | `/church/:churchId` | JWT | Roles.View | Obtiene todos los roles de una iglesia. Cada rol incluye `memberCount`, el número de usuarios distintos que contiene |
| POST | `/` | JWT | Roles.Edit | Crea o actualiza roles |
| DELETE | `/:id` | JWT | Roles.Edit | Elimina un rol (también elimina sus permisos y miembros) |

## Miembros de roles

Ruta base: `/membership/rolemembers`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Obtiene los miembros de un rol. Agregue `?include=users` para incluir los detalles de usuario |
| POST | `/` | JWT | Roles.Edit | Agrega miembros a un rol (crea el usuario si el correo no existe) |
| DELETE | `/:id` | JWT | Roles.View | Quita a un miembro de un rol |
| DELETE | `/self/:churchId/:userId` | JWT | — | Quítese a sí mismo de una iglesia |

## Permisos de roles

Ruta base: `/membership/rolepermissions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Obtiene los permisos de un rol (use `null` como ID para el rol "Everyone") |
| POST | `/` | JWT | Roles.Edit | Crea o actualiza permisos de roles. `400` para un permiso `Lessons` (editar el catálogo de Lessons.church) salvo que quien llama sea administrador del servidor; el permiso `Schedules` de la propia iglesia sí se permite |
| DELETE | `/:id` | JWT | Roles.Edit | Elimina un permiso de rol |

## Permisos

Ruta base: `/membership/permissions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Obtiene la lista completa de permisos disponibles |

Cada entrada tiene `apiName`, `section` (tipo de contenido), `action` y las etiquetas `displaySection` / `displayAction` que muestra el editor de roles de B1Admin. Adiciones recientes: `MembershipApi` / `People` / `View Names` (**View People Names Only**, en Personas y grupos) y `GivingApi` / `Donations` / `Enter` (**Enter Donations**, en Donaciones; consulte [Lotes de donaciones](./giving.md#donation-batches)).

## Formularios

Ruta base: `/membership/forms`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Enumera todos los formularios (el administrador ve todos; los editores ven los asignados y los formularios que no son de personas) |
| GET | `/:id` | JWT | Form access | Obtiene un formulario por ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Enumera los formularios archivados |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Formularios independientes vinculados al grupo (`forms.groupId`), sin los archivados, ordenados por nombre. Devuelve `id`, `name`, `description` y `open` (dentro de la ventana de disponibilidad). Los miembros solo obtienen los formularios abiertos; los líderes y los administradores de formularios también obtienen los cerrados. Alimenta los formularios vinculados de la página del grupo |
| GET | `/standalone/:id?churchId=` | JWT | — | Obtiene un formulario independiente (los formularios restringidos requieren autenticación) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Crea o actualiza formularios. Los formularios independientes aceptan un `photoUrl` opcional (foto de encabezado que se muestra encima del formulario) y un `groupId` (grupo vinculado) |
| POST | `/duplicate/:id` | JWT | Form access | Copia un formulario y sus preguntas, y devuelve el nuevo formulario. La copia toma el nombre del original con ` (Copy)` agregado y no está archivada, y la condición `showIf` de cada pregunta copiada apunta a la pregunta copiada de la que depende |
| DELETE | `/:id` | JWT | Form access | Elimina un formulario |

## Envíos de formularios

Ruta base: `/membership/formsubmissions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Enumera los envíos. Filtre con `?personId=` o `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Limitado al propio usuario: hasta 50 envíos de formularios independientes (no de formularios de personas) que el miembro con sesión iniciada envió o que están vinculados a su persona (`contentType` `person`, `contentId` = su id de persona; por ejemplo, después de un cambio de persona hecho por un administrador), del más reciente al más antiguo, cada uno con `form.name`. `include` adjunta las preguntas de cada formulario y las respuestas del envío. Devuelve `401` si el usuario no está vinculado a una persona. Alimenta la sección **My Forms** de la página Me de B1 |
| GET | `/group/:groupId` | JWT | Leader of the group | Respuestas para los líderes del grupo: una entrada por cada formulario vinculado y por cada evento del grupo con un formulario de inscripción, cada una con `form`, `event` (`id`, `title`, `start`; solo en las entradas de eventos), `questions` y `submissions` (con `answers` y `personName`, `null` si es anónimo) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Obtiene un envío por ID. Agregue `?include=form,questions,answers`. Los líderes del grupo vinculado al formulario, y los líderes del grupo al que pertenece una inscripción a un evento, también pueden leerlo |
| GET | `/formId/:formId` | JWT | Form access (view) | Obtiene todos los envíos de un formulario (incluye form, questions, answers y `personName`: la persona a la que se refiere el envío o de quien proviene, null cuando se desconoce). Los líderes del grupo vinculado al formulario tienen acceso de vista |
| POST | `/` | JWT | — | Envía las respuestas del formulario (maneja formularios restringidos y no restringidos, y envía notificaciones por correo). Cuando el formulario tiene `autoCreatePerson`, busca o crea una persona Invitado por correo electrónico y vincula el envío; cuando el formulario también tiene `groupId`, agrega a esa persona al grupo; cuando `followUpSubject`/`followUpBody` están configurados, envía un correo de seguimiento con plantilla a quien envió. A menos que quien llama pueda administrar el formulario, `submittedBy` siempre se establece como la persona del miembro con sesión iniciada (o se deja vacío en los envíos anónimos) |
| POST | `/:id/person` | JWT | Form access | Vincula un envío a una persona, o lo desvincula. Cuerpo: `{ personId }`. Con un id de persona (400 si esa persona no está en la iglesia), el `contentType` del envío pasa a ser `person` y su `contentId` el id de la persona. Con `null`, el envío vuelve a `contentType` `form` con el id del formulario como `contentId`, y `submittedBy` se borra. En ambos casos, quien llama queda registrado como `revisedBy`. Devuelve el envío actualizado; 404 si no existe |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Elimina un envío y sus respuestas |

## Preguntas

Ruta base: `/membership/questions`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Form access | Enumera las preguntas de un formulario. Requiere `?formId=` |
| GET | `/:id` | JWT | Form access | Obtiene una pregunta por ID |
| GET | `/unrestricted?formId=` | JWT | — | Obtiene las preguntas de un formulario no restringido |
| GET | `/sort/:id/up` | JWT | — | Sube una pregunta en el orden |
| GET | `/sort/:id/down` | JWT | — | Baja una pregunta en el orden |
| POST | `/` | JWT | Form access | Crea o actualiza preguntas (asigna el orden automáticamente) |
| DELETE | `/:id?formId=` | JWT | Form access | Elimina una pregunta |

El campo opcional `showIf` de una pregunta (`{ questionId, value }`, o `null`) la vuelve condicional: el formulario solo la muestra cuando la pregunta `questionId` tiene respuesta o, si se establece `value`, cuando tiene esa respuesta (para un disparador de tipo Casilla de verificación, cuando `value` está entre las opciones marcadas). El renderizador de formularios en `@churchapps/apphelper` (`QuestionVisibility`) oculta las preguntas no cumplidas, las omite en las comprobaciones de respuestas obligatorias y de pago, y descarta sus respuestas del envío. Una condición que apunta a una pregunta eliminada se ignora.

## Respuestas

Ruta base: `/membership/answers`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Enumera las respuestas. Filtre con `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Crea o actualiza respuestas |

## Permisos de miembros

Ruta base: `/membership/memberpermissions`

Controla el acceso de cada miembro a formularios específicos.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id` | JWT | Form access | Obtiene un permiso de miembro por ID |
| GET | `/member/:id` | JWT | Form access | Obtiene todos los permisos de formulario de un miembro |
| GET | `/form/:id` | JWT | Form access | Obtiene todos los permisos de miembros de un formulario |
| GET | `/form/:id/my` | JWT | Form access | Obtiene el permiso del usuario actual para un formulario |
| POST | `/` | JWT | Form access | Crea o actualiza permisos de miembros |
| DELETE | `/:id?formId=` | JWT | Form access | Elimina un permiso de miembro |
| DELETE | `/member/:id?formId=` | JWT | Form access | Elimina todos los permisos de un miembro sobre un formulario |

## Configuración

Ruta base: `/membership/settings`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Settings.Edit | Obtiene toda la configuración de la iglesia |
| GET | `/public/:churchId` | Public | — | Obtiene la configuración pública de una iglesia |
| GET | `/public/:churchId/app-theme` | Public | — | El tema de la aplicación de la iglesia: el valor de su configuración pública `appTheme`, interpretado como JSON. Devuelve `{}` cuando la configuración falta, no es pública o no es JSON válido |
| GET | `/public/:churchId/checkin-theme` | Public | — | El tema de registro de entrada de la iglesia: el valor de su configuración pública `checkinTheme`, interpretado como JSON. Devuelve `{}` cuando la configuración falta, no es pública o no es JSON válido |
| POST | `/` | JWT | Settings.Edit | Guarda la configuración (admite la subida de imágenes en base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina una configuración por ID |

## Dominios

Ruta base: `/membership/domains`

Las rutas `authorize`, `hostmap`, `caddy` y `caddy/init` existen para el proxy de dominios personalizados y para quienes lo operan, no para las aplicaciones cliente. Consulte [Proxy de dominios personalizados con Caddy](../../deployment/caddy-proxy.md) para saber cómo lo usa el proxy.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera todos los dominios |
| GET | `/:id` | JWT | — | Obtiene un dominio por ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Busca un dominio por nombre. Devuelve `{}` cuando el dominio no está registrado, y también cuando pertenece a otra iglesia, salvo que quien llama tenga Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | Búsqueda pública de dominio por nombre |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Comprobación de sí o no de que un dominio pertenece a una iglesia: `{ owned: true }` cuando el dominio está registrado a `churchId`, de lo contrario `{ owned: false }`. Nunca devuelve la iglesia propietaria |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Ejecuta una comprobación de salud de los dominios sin revisar. Necesita un encabezado `x-internal-key` que coincida con la clave de API interna del servidor, o un JWT con Server.Admin (de lo contrario, 401) |
| GET | `/authorize?domain=` | Public | — | Llamado por el proxy Caddy para preguntar si un nombre de host es un dominio personalizado registrado. Devuelve 200 `{ authorized: true }` cuando el host (o, para un host `www.`, su dominio sin prefijo) está en la tabla de dominios, y 404 en caso contrario. Caddy solo lee el código de estado |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Llamado por la tarea de sincronización del proxy, que no tiene JWT. Devuelve `text/plain`: una línea ordenada y sin duplicados por dominio registrado, con el dominio y el host desde el que se sirve. Necesita un encabezado `x-internal-key` que coincida con la clave de API interna del servidor, o un JWT con Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Para operadores. Reconstruye la lista de rutas del proxy a partir de los dominios registrados, la envía a la API de administración de Caddy cuando el servidor tiene una configurada, y devuelve la configuración generada en JSON. Necesita un encabezado `x-internal-key` coincidente o un JWT con Server.Admin (de lo contrario, 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Para operadores. Escribe la configuración base de Caddy (almacenamiento de certificados, política TLS, el servidor proxy HTTPS y el servidor de redirección HTTP) mediante su API de administración y devuelve `{ success, results }`, con `error` y `step` añadidos si falla. No hace nada cuando el servidor no tiene configurada una API de administración de Caddy. Misma protección que `/caddy` |
| POST | `/` | JWT | Settings.Edit | Crea o actualiza dominios (activa la actualización de Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un dominio |

## Sitios

Ruta base: `/membership/sites`

Sitios web adicionales de una iglesia, cada uno con su propio subdominio. Un dominio apunta a un sitio mediante su `siteId`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | Enumera los sitios de la iglesia, ordenados por nombre |
| POST | `/` | JWT | Settings.Edit | Crea o actualiza sitios (por lote). Cada elemento necesita un `name` y un `subDomain` solo con letras minúsculas y números (se pasa a minúsculas y se recorta primero). Los subdominios de iglesias y de sitios comparten un mismo espacio de nombres, así que un subdominio que ya usa cualquier iglesia o cualquier otro sitio se rechaza. Si algún elemento falla, no se guarda nada y la respuesta es 400 con un arreglo `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un sitio junto con el contenido web que le pertenece (páginas, bloques, enlaces y estilos globales), y borra el `siteId` de los dominios que apuntaban a él |

## UserChurch

Ruta base: `/membership/userchurch`

Administra la asociación entre usuarios e iglesias.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/userid/:userId` | JWT | — | Obtiene el registro usuario-iglesia por ID de usuario |
| GET | `/personid/:personId` | JWT | — | Obtiene el correo electrónico del usuario vinculado a una persona |
| GET | `/logins` | JWT | People.View | Cada inicio de sesión vinculado a una persona de la iglesia, la cuenta más antigua primero: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Carga todas las iglesias de un usuario |
| POST | `/` | JWT | — | Crea una asociación usuario-iglesia |
| PATCH | `/:userId` | JWT | — | Actualiza la hora del último acceso y registra el acceso |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Elimina un registro usuario-iglesia |

## Preferencias de visibilidad

Ruta base: `/membership/visibilityPreferences`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/my` | JWT | — | Obtiene las preferencias de visibilidad del usuario actual |
| POST | `/` | JWT | — | Guarda las preferencias de visibilidad (visibilidad de dirección, teléfono y correo) |

## Consulta

Ruta base: `/membership/query`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/members` | JWT | — | Búsqueda de miembros en lenguaje natural con IA. Cuerpo: `{ text, subDomain, siteUrl }` |

## Paleta

Ruta base: `/membership/palette`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | — | El índice de búsqueda de la paleta de comandos de B1Admin: `{ items }`, donde cada elemento es `{ n, a, t, u }` (nombre, alias opcionales, tipo y ruta de destino). `t` es `do` (una acción), `jump` (una página), `person`, `group`, `plan` o `fund`. Solo se incluye lo que quien llama puede abrir: las personas necesitan People.View, los planes necesitan Plans.Edit o pertenecer a un grupo de ministerio, los fondos necesitan Donations.ViewSummary, y las entradas de acción y de página siguen los demás permisos de quien llama. Los grupos siempre se incluyen |

## Errores del cliente

Ruta base: `/membership/clientErrors`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/` | JWT | — | Registra un error del lado del cliente |

## Webhooks {#webhooks}

Ruta base: `/membership/webhooks`

Administra las suscripciones de webhooks salientes de una iglesia e inspecciona sus entregas. Consulte [Webhooks](../webhooks.md) para el catálogo de eventos, el formato de carga, las firmas, los tipos de conector y las reglas de reintento.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Settings.Edit | Enumera los webhooks de la iglesia, del más reciente al más antiguo. Se omite el `secret` de firma |
| GET | `/events` | JWT | Settings.Edit | Los nombres de evento válidos, como `{ groups, all }`: `groups` asigna cada entidad a sus eventos y `all` es la lista plana |
| GET | `/:id` | JWT | Settings.Edit | Obtiene un webhook, sin su `secret`. 404 si no se encuentra |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Las 50 entregas más recientes del webhook, de la más reciente a la más antigua |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Una entrega, con la carga enviada y la respuesta recibida. 404 si no se encuentra |
| POST | `/` | JWT | Settings.Edit | Crea (sin `id`) o actualiza (con `id`) un webhook. El cuerpo es un solo objeto, no un arreglo: `{ name, url, events, active, connectorType, connectorConfig }`. `events` necesita al menos un nombre de evento válido, y `url` debe ser una dirección `https` pública (de lo contrario, 400). `connectorType` es `standard` (el valor predeterminado), `slack`, `discord` o `mailchimp`. El `secret` de firma aparece en la respuesta solo cuando el webhook se crea, y no para un webhook `mailchimp`. 404 al actualizar un webhook que no existe |
| POST | `/:id/test` | JWT | Settings.Edit | Envía ahora un evento de muestra y devuelve la entrega con su `responseStatus` y `responseBody`. Cuerpo: `{ event }` (opcional; si no es uno de los eventos del webhook, se usa el primer evento suscrito). Un webhook `mailchimp` verifica en su lugar las credenciales guardadas. 404 si no se encuentra |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Reemplaza el secreto de firma y devuelve `{ id, secret }`. Es la única vez que se devuelve el nuevo valor. 404 si no se encuentra |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Pone en cola una nueva entrega con el mismo evento y la misma carga que una anterior, y la devuelve. 404 si no se encuentra |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina un webhook |

## Registros de auditoría

Ruta base: `/membership/auditlogs`

El registro de auditoría registra quién cambió qué. Cada entrada tiene `userId`, `category`, `action`, `entityType`, `entityId`, `details` (una cadena JSON), `ipAddress`, `module`, `batchId` y `created`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Busca en el registro de auditoría de la iglesia, del más reciente al más antiguo. Todos los filtros son opcionales. Devuelve `{ logs, count, limit, offset }`, donde `count` es el total de entradas que coinciden. `limit` tiene 100 por defecto y un máximo de 1.000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Entradas de un id, de la más reciente a la más antigua: las cuyo `entityType` es `person` y cuyo `entityId` es ese id, más las cuyo `userId` es ese id. `limit` tiene 100 por defecto y un máximo de 1.000 |

## Lotes {#batches}

Ruta base: `/membership/batches`

Un lote agrupa una serie de cambios para que puedan revisarse y deshacerse juntos. Ábralo con `POST /`, envíe su id en un encabezado `X-Batch-Id` en cada guardado o borrado, y luego ciérrelo. Mientras el encabezado está presente, la API registra una imagen anterior y posterior de cada registro que toca la solicitud. Solo las rutas que pueden deshacerse aceptan el encabezado (las demás responden 400 `Route is not batch-capable`), y un lote que es desconocido, está cerrado o pertenece a otra iglesia devuelve 403. Las rutas masivas de personas y de miembros de grupo abren y cierran su propio lote, y devuelven su `batchId`.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Settings.Edit | Enumera los lotes de la iglesia, del más reciente al más antiguo (hasta 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: el lote y las entradas de auditoría registradas bajo él, de la más antigua a la más reciente. 404 si no se encuentra |
| POST | `/` | JWT | — | Abre un lote propiedad de quien llama. Cuerpo: `{ label, source }` (ambos opcionales). Devuelve el lote con su `id` y un `status` de `open` |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Cierra un lote abierto y guarda cuántas entradas registró. 400 si el lote no está abierto, 404 si no se encuentra |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Revierte un lote completado. Cada registro vuelve a como estaba antes del lote, y un registro que ha sido modificado de nuevo desde entonces se omite. Devuelve `{ restored, skippedConflicts, failed, status }`, donde `status` es `undone` o `partial`. 400 si el lote no está completado o se creó hace más de 30 días, 404 si no se encuentra |

## RGPD

Ruta base: `/membership/gdpr`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Lo que se guarda sobre una persona, en todos los módulos, como un único objeto JSON: la persona y el hogar, grupos y solicitudes de incorporación, preferencias de visibilidad, valores de campos personalizados, permisos y envíos de formularios (con respuestas), donaciones y registros de pago, visitas, dispositivos, notificaciones, notas, asignaciones de servicio, fechas de bloqueo y tareas, registros, confirmaciones y reservas de eventos, y documentos. Los mensajes privados se excluyen. Las notas confidenciales se incluyen solo cuando quien llama también tiene People.ViewConfidentialNotes; `confidentialNotesIncluded` indica si se incluyeron |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Borra los datos personales de una persona. El registro de la persona permanece, pero se renombra (nombre `Anonymized`, apellido `User`), pierde sus campos de contacto y personales, y se marca como eliminada y dada de baja. Se eliminan las membresías de grupo, los métodos y suscripciones de pago, los dispositivos, las notificaciones, los mensajes privados, las asignaciones de servicio, las fechas de bloqueo, los registros, los documentos y la foto. Las donaciones y las visitas se conservan sin la persona, y se borra el texto de los mensajes que la persona publicó. El inicio de sesión de la persona se elimina de esta iglesia, y se borra cuando ninguna otra iglesia lo usa. Devuelve 400 cuando la persona es el único Domain Admin de la iglesia. Envía `person.destroyed`. Esta acción no se puede revertir |

## Salud del servidor {#server-health}

Ruta base: `/membership/serverHealth`

Diagnósticos para quien ejecuta el servidor, usados por la página de administración del servidor. Cada ruta requiere el permiso Server.Admin, que ningún rol de iglesia ni ámbito de clave de API concede.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Server.Admin | Lista de verificación de la configuración: `{ environment, groups }`, donde cada grupo enumera elementos como `{ key, label, configured, detail }`. Indica si cada configuración está presente (secretos, correo, almacenamiento, claves de terceros, URL de módulos, conexiones de base de datos) y nunca devuelve el valor de un secreto. `detail` solo contiene nombres no secretos, como el entorno, el sistema de correo o el almacén de archivos |
| GET | `/jobs` | JWT | Server.Admin | Estado de las tareas programadas: `{ latest, recentFailures }`, la ejecución más reciente de cada tarea y las 25 ejecuciones fallidas más recientes |
| GET | `/today` | JWT | Server.Admin | Problemas que requieren atención de una persona ahora: `{ jobs: { problems, recorded, githubUnknown } }`. `problems` lista los trabajos programados que se detuvieron o siguen fallando como `{ job, runsOn, lastSuccess? }` (`runsOn` es `AWS` o `GitHub`), `recorded` es `false` cuando ningún trabajo se ha ejecutado todavía, y `githubUnknown` es `true` cuando no se pudo consultar a GitHub |
| GET | `/migrations` | JWT | Server.Admin | Se mantiene para los clientes existentes. Devuelve `{ environment, storage: "sqlite", modules: [] }`. La API actualiza sus propios archivos de base de datos, así que no hay nada que listar ni ejecutar |

## Páginas relacionadas

- [Autenticación y permisos](./authentication.md): flujo de inicio de sesión, JWT, OAuth y modelo de permisos
- [Endpoints de Attendance](./attendance.md): seguimiento de servicios y visitas
- [Estructura de módulos](../module-structure.md): patrones de organización del código

---
title: "Autenticación y permisos"
description: "Referencia del inicio de sesión JWT, los códigos de inicio de sesión, SSO, la verificación en dos pasos, los flujos OAuth 2.0, las claves de API y el modelo de permisos de la API de ChurchApps para desarrolladores."
---

# Autenticación y permisos

<div class="article-intro">

La API de ChurchApps usa autenticación basada en JWT. Los usuarios inician sesión para recibir un token que codifica su identidad, su pertenencia a iglesias y sus permisos. Esta página cubre los flujos de inicio de sesión (contraseña, código enviado por correo, inicio de sesión único y verificación en dos pasos), el modelo de permisos, OAuth, el relevo de proveedores que usan las aplicaciones de TV y la administración de claves de API.

</div>

## Flujo de inicio de sesión

### Inicio de sesión estándar

```
POST /membership/users/login
```

**Autenticación:** Pública

Acepta uno de tres tipos de credenciales:

| Campo | Descripción |
|-------|-------------|
| `email` + `password` | Inicio de sesión estándar con correo electrónico y contraseña |
| `jwt` | Volver a autenticarse con un JWT existente |
| `authGuid` | GUID de autenticación de un solo uso, obtenido de `verifyCode`, de un enlace de invitación por correo o de `register` cuando el servidor no tiene correo configurado |

**Respuesta:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

No hay un token en el nivel superior. Cada entrada de `userChurches` incluye un `jwt` limitado a esa iglesia; envíelo como `Authorization: Bearer <jwt>` en las solicitudes siguientes. `user.jwt` identifica solo al usuario (sin iglesia ni permisos), y cada entrada de `apis` tiene su propio `jwt`, con los mismos datos que el token de la iglesia más `apiName`. Todos caducan a los 2 días; `user.jwt` todavía puede enviarse a este endpoint como `jwt` durante 30 días después de eso para obtener una respuesta nueva.

Una entrada también puede incluir `actFor`, los hijos que la persona puede representar como `[{ id, name }]`. Úselo solo para decidir qué mostrar: la API revisa cada solicitud por sí misma (vea [Actuar por un hijo](./doing.md#acting-for-a-child)).

Si los datos de una iglesia no se pueden leer durante el inicio de sesión, esa iglesia se omite de `userChurches` y su ID aparece en `unavailableChurchIds`. Tanto ese campo como `incompleteChurchRoleLookup` (`true` cuando fallaron algunas búsquedas de roles) aparecen solo cuando hay un problema.

El ejemplo está abreviado. Cada `church` también incluye `archivedDate`, sus campos de dirección y un arreglo `settings` con la configuración de su logotipo; cada grupo tiene además `tags`; cada permiso incluye también `contentId`; y `apis` puede incluir una entrada `ReportingApi` con una lista `permissions` vacía. Un inicio de sesión fallido responde `401` con `{ "errors": ["Login failed"] }`, y demasiados intentos fallidos responden `429`.

### Verificación en dos pasos {#two-factor-sign-in}

Los usuarios pueden activar la verificación en dos pasos con una aplicación de autenticación (TOTP). Para esos usuarios, un inicio de sesión con `email` + `password`, `authGuid` o SSO no devuelve un token. En su lugar, responde con un desafío:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

El token de desafío es válido durante 5 minutos. Envíelo de vuelta al mismo endpoint junto con el código:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

`mfaCode` puede ser el código de 6 dígitos vigente de la aplicación de autenticación o uno de los diez códigos de respaldo de un solo uso del usuario. Un código incorrecto devuelve `Invalid code`, y los intentos fallidos repetidos se limitan por cuenta. Un inicio de sesión con `jwt` nunca se desafía, así que las sesiones existentes siguen renovándose. La respuesta de inicio de sesión no indica si la verificación en dos pasos está activa; un usuario con sesión iniciada lo consulta en `GET /status`, más abajo.

Los endpoints siguientes administran la verificación en dos pasos. Los primeros cuatro actúan sobre la cuenta del propio usuario con sesión iniciada; el restablecimiento es para los administradores del servidor.

Ruta base: `/membership/users/mfa`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/status` | JWT | — | El estado propio de quien llama: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Inicia (o reinicia) la configuración; devuelve `{ secret, otpauthUrl }` para el código QR. Nada se aplica hasta que `/enable` tenga éxito. 400 si la verificación en dos pasos ya está activa |
| POST | `/enable` | JWT | — | Cuerpo: `{ code }`, el código vigente de la aplicación de autenticación para el secreto de `/setup`. La activa y devuelve `{ backupCodes }` una sola vez. 400 para un código incorrecto (`Invalid code`) o cuando no hay una configuración pendiente (`Start setup again`); 429 después de 10 códigos incorrectos en 15 minutos |
| POST | `/disable` | JWT | — | Cuerpo: `{ code }` (código de la aplicación o de respaldo). La desactiva y devuelve `{ enabled: false }`. 400 `Invalid code`; 429 después de 10 códigos incorrectos en 15 minutos, un límite compartido con el desafío de inicio de sesión |
| POST | `/reset/:userId` | JWT | Server.Admin | La desactiva para otro usuario eliminando el registro de verificación en dos pasos de ese usuario. No se necesita ningún código de ese usuario. Devuelve `{ enabled: false }` |

Los secretos se guardan cifrados y los códigos de respaldo se guardan como hashes. Activar, desactivar y restablecer se escriben en el registro de auditoría.

### Códigos de inicio de sesión por correo

Un usuario también puede iniciar sesión con un código de 6 dígitos enviado a su correo electrónico, en lugar de usar una contraseña. Un código es válido durante 10 minutos y funciona una sola vez. El servidor debe tener configurado el correo saliente.

Ruta base: `/membership/users`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/requestLoginCode` | Public | — | Envía por correo un código de inicio de sesión. Cuerpo: `{ email }`. Siempre responde `{ emailed: true }`, así que la respuesta no revela si la dirección tiene una cuenta. Un código nuevo reemplaza cualquier código de inicio de sesión o de restablecimiento de contraseña emitido antes. 400 para una dirección no válida o cuando el servidor no tiene correo configurado; 429 después de 10 solicitudes para una misma dirección en 15 minutos (un límite compartido con `/forgot`) |
| POST | `/loginWithCode` | Public | — | Inicia sesión con el código. Cuerpo: `{ email, code, appName? }`. Devuelve la misma respuesta que `POST /login`, o el desafío `{ mfaRequired, mfaToken }` cuando el usuario tiene activada la verificación en dos pasos. Un código incorrecto, vencido o ya usado devuelve 400 `Invalid or expired code`. Cada código permite 5 intentos y luego se descarta; 429 después de 10 intentos fallidos para una misma dirección en 15 minutos (un límite compartido con `/verifyCode`) |

También se aplica un límite por IP de 50 intentos contados en 15 minutos, compartido con los demás endpoints de inicio de sesión.

### Inicio de sesión único

El inicio de sesión con Google y Microsoft funciona como un flujo de redirección del navegador. Un proveedor solo se ofrece cuando el servidor tiene configurados para él un ID de cliente y un secreto.

Ruta base: `/membership/users/sso`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/providers` | Public | — | Enumera los proveedores configurados, por ejemplo `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Inicia el inicio de sesión: establece una cookie `sso_state` de 10 minutos y redirige (302) al selector de cuentas del proveedor. `returnUrl` es el lugar al que llega el navegador después. Debe ser una URL `https` en `b1.church` o en uno de sus subdominios, una URL exactamente en `https://admin.freeplay.church` o `https://lessons.church` (FreePlay Admin y Lessons.church; los subdominios de esos no se aceptan), o un origen o host que el servidor liste en `SSO_ALLOWED_ORIGINS`; `localhost` se acepta solo en servidores de desarrollo. 400 para un proveedor desconocido o no configurado, o para un `returnUrl` no permitido |
| GET | `/callback/:provider?code=&state=` | Public | — | Adonde el proveedor devuelve el navegador; los clientes no lo llaman directamente. Verifica el `state` firmado (válido durante 10 minutos) contra la cookie, comprueba el token de ID del proveedor y exige una dirección de correo que el proveedor haya verificado; después busca al usuario con ese correo o lo crea. Redirige (302) a `returnUrl` con el resultado en el fragmento de la URL: `#jwt=` (un token de usuario válido durante 10 minutos; envíelo a `/membership/users/login` como `jwt`), `#mfaToken=` (el desafío de verificación en dos pasos, cuando el usuario la tiene activada) o `#loginError=` (un mensaje). 400 cuando `state` no es válido o ha vencido |

### Contenido del token

Un `jwt` de iglesia codifica:
- `id`: ID del usuario (con `email`, `firstName` y `lastName`)
- `churchId`: la iglesia a la que está limitado el token
- `personId`: registro de persona de esa iglesia
- `permissions`: los permisos del usuario en esa iglesia, como una sola lista plana
- `groupIds`, `leaderGroupIds` y `membershipStatus`: los grupos de la persona, los grupos que dirige y su estado de membresía

### Selección de iglesia

Los usuarios pueden pertenecer a varias iglesias. La respuesta de inicio de sesión tiene una entrada `userChurches` por iglesia, cada una con sus permisos y su propio `jwt`. Para cambiar de iglesia, el cliente envía el `jwt` de la entrada de esa iglesia; no genera tokens por su cuenta.

Un usuario con muchas iglesias inicia sesión más rápido si el cliente pide una iglesia a la vez. Agregue estos campos opcionales al cuerpo de `POST /membership/users/login` o `POST /membership/users/loginWithCode`:

| Campo | Descripción |
|-------|-------------|
| `churchMode` | `"selected"` carga permisos y tokens solo para `churchId` |
| `churchId` | La iglesia en la que iniciar sesión. Omítalo para obtener solo la lista, por ejemplo para un selector de iglesias |

Las demás iglesias del usuario se devuelven con `deferred: true`, solo con el `id`, `name` y `subDomain` de la iglesia, una lista `apis` vacía y sin `jwt`. Revise siempre `deferred` antes de usar una entrada. Cuando el usuario elige una de esas iglesias, envíe `user.jwt` de vuelta como `jwt` con `churchMode: "selected"` y el `churchId` de esa iglesia. Pedir una iglesia a la que el usuario no pertenece nunca lo agrega a ella.

Sin `churchMode`, todas las iglesias se cargan como antes.

## Registro de usuarios

### Registrar un nuevo usuario

```
POST /membership/users/register
```

**Autenticación:** Pública

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Crea un usuario con una contraseña temporal aleatoria y envía por correo un código de verificación de 6 dígitos válido durante 15 minutos. El cliente pasa ese código a `POST /membership/users/verifyCode` para obtener un `authGuid`, y luego establece una contraseña con `setPasswordGuid` (consulte [Administración de contraseñas](#password-management)). La respuesta es el nuevo usuario más `mailConfigured`. Cuando el servidor no tiene correo configurado, no se envía ningún código: la respuesta incluye `mailConfigured: false` y un `authGuid`, válido durante 15 minutos, para usarlo directamente. Una dirección que ya tiene una cuenta devuelve 400 `user already exists`. El registro nunca concede acceso de administrador del servidor; en un servidor autohospedado, el propietario [lo concede desde el host](../../deployment/docker.md#grant-server-admin-access).

Se acepta un campo opcional contra bots: `fillMs`, cuánto tiempo estuvo abierto el formulario, en milisegundos. Si `fillMs` es un número menor que 2000, no se crea ninguna cuenta, pero el endpoint sigue devolviendo un `200` con apariencia normal para que los bots no puedan saber que fueron rechazados. Los clientes que lo omiten se registran como de costumbre. No hay campo trampa (honeypot); un valor `website` se ignora.

El registro está limitado a 20 solicitudes por dirección IP por hora. Las solicitudes adicionales responden `429`.

### Registrar una nueva iglesia

```
POST /membership/churches/add
```

**Autenticación:** JWT

Después de registrar un usuario, llame a este endpoint para crear una iglesia y asociar al usuario con ella.

### Comprobar si un correo tiene una cuenta

Los formularios de inicio de sesión y de registro pueden preguntar si una dirección ya pertenece a un usuario antes de decidir qué paso mostrar.

Ruta base: `/membership/users`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/checkEmail` | Public | — | Cuerpo: `{ email }`. Devuelve `{ exists, peopleMatches }`: `exists` indica si una cuenta de usuario tiene esa dirección, y `peopleMatches` siempre es un arreglo vacío. 400 para una dirección no válida; 429 después de 60 llamadas desde una misma IP en 10 minutos |

## Administración de contraseñas {#password-management}

| Método | Ruta | Autenticación | Descripción |
|--------|------|---------------|-------------|
| POST | `/membership/users/forgot` | Public | Envía un correo de restablecimiento de contraseña. Cuerpo: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Comprueba el código de 6 dígitos del correo de restablecimiento de contraseña o de registro (válido durante 15 minutos). Cuerpo: `{ "email": "...", "code": "..." }`. Devuelve `{ "authGuid": "..." }`, válido durante 15 minutos, para pasarlo a `setPasswordGuid`. Aquí no se aceptan los códigos de inicio de sesión. 400 `invalid code` o `code expired`; 429 `too many attempts` en el sexto intento con un mismo código, que lo descarta; 429 después de 10 códigos incorrectos para una misma dirección en 15 minutos (un límite compartido con `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Establece una nueva contraseña usando un GUID de autenticación. El GUID proviene de `verifyCode` (tras un código de restablecimiento o de registro), de la respuesta de `register` cuando el servidor no tiene correo configurado, o del enlace de un correo de invitación. Cuerpo: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` debe tener al menos 6 caracteres (de lo contrario, 400). Devuelve `{ "success": true, "email": "..." }` y borra el GUID, o `{ "success": false }` (sigue siendo un 200) cuando el GUID es desconocido o ha vencido |
| POST | `/membership/users/updatePassword` | JWT | Cambia la contraseña del usuario actual. Cuerpo: `{ "currentPassword": "...", "newPassword": "..." }`. Ambos campos son obligatorios, y `newPassword` debe tener al menos 6 caracteres (de lo contrario, 400). Una `currentPassword` incorrecta devuelve 401 `Incorrect password` |

## Modelo de permisos

Los permisos se organizan por módulo y se asignan a los usuarios mediante roles. Cada permiso tiene un **tipo de contenido** y una **acción**.

### Referencia de permisos

| Sección visible | Tipo de contenido | Acción | Descripción |
|----------------|-------------------|--------|-------------|
| **Attendance** | Attendance | Checkin | Registrar la entrada de miembros en los servicios |
| | Attendance | Edit | Editar registros de asistencia |
| | Services | Edit | Administrar servicios y horarios de servicio |
| | Attendance | View | Ver registros de asistencia |
| | Attendance | View Summary | Ver resúmenes e informes de asistencia |
| **Donations** | Donations | Edit | Crear y editar registros de donaciones |
| | Donations | Enter | Agregar o cambiar donaciones en lotes que aún están abiertos; los pagos por pasarela solo requieren Edit |
| | Settings | Edit | Editar la configuración de ofrendas y pagos |
| | Donations | View Summary | Ver informes resumidos de donaciones |
| | Donations | View | Ver registros individuales de donaciones |
| **People and Groups** | Forms | Admin | Administración completa de formularios |
| | Forms | Edit | Editar definiciones de formularios |
| | Plans | Edit | Editar planes de servicio |
| | Group Members | Edit | Agregar o quitar miembros de grupos |
| | Groups | Edit | Crear y editar grupos |
| | Households | Edit | Editar las asignaciones de hogares |
| | People | Edit | Editar cualquier registro de persona |
| | People | Edit Self | Editar solo su propio registro de persona |
| | Roles | Edit | Administrar roles y asignaciones de usuarios |
| | Group Members | View | Ver listas de miembros de grupos |
| | People | View Members | Ver solo miembros (no visitantes) |
| | People | View Names | Ver solo los nombres; las búsquedas de personas devuelven el registro básico |
| | People | View | Ver todas las personas |
| | People | View Confidential Notes | Ver las notas confidenciales de una persona |
| | Roles | View | Ver roles y asignaciones |
| | Settings | Edit | Editar la configuración de la iglesia |
| **Content** | Content | Edit | Editar páginas, secciones y elementos |
| | Settings | Edit | Editar la configuración de contenido |
| | StreamingServices | Edit | Administrar la configuración de los servicios de transmisión |
| | Chat | Host | Organizar y moderar sesiones de chat |
| | Registrations | View | Ver los registros de eventos y sus pagos |
| | Registrations | Edit | Administrar los registros de eventos: tipos, selecciones, cupones, pagos y reembolsos |
| | Calendars | Admin | Resolver conflictos y aprobaciones del calendario; se acepta en lugar de Content Edit en los endpoints de eventos |
| **Messaging** | Texting | Send | Enviar mensajes de texto SMS |
| | Messaging | Admin | Administración de mensajería: registros de entrega y dispositivos y notificaciones de otras personas |
| **Tasks** | Tasks | View | Ver flujos de trabajo y tarjetas |
| | Tasks | Edit | Editar todas las tarjetas y tareas |
| | Tasks | Admin | Administrar flujos de trabajo y automatizaciones |
| **Lessons** | Schedules | Edit | Editar los horarios de lecciones (API de Lessons) |
| | Content | Edit | Editar contenido (API de Lessons) |

### Cómo se verifican los permisos

Cada controlador verifica sus propios permisos. `actionWrapper` pasa al controlador a quien llama como `au`, y el controlador llama a `au.checkAccess()` con el permiso que necesita:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Exigir un permiso específico
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...guardar las sedes, limitadas a au.churchId
  });
}
```

No existe una capa CRUD genérica: cada controlador llama a `checkAccess` para el permiso que necesita, y las tablas de endpoints muestran ese permiso en la columna Permiso (`—` cuando una ruta no necesita un permiso específico). `checkAccess` devuelve `true` solo cuando el token de quien llama incluye ese tipo de contenido y esa acción; una verificación fallida normalmente responde `401` con un cuerpo JSON vacío.

### Administrador del servidor {#server-admin}

El permiso `Server.Admin` concede acceso completo a todas las iglesias. Proviene de la pertenencia al rol de administrador del servidor. En un servidor autohospedado, el propietario [lo concede desde el host](../../deployment/docker.md#grant-server-admin-access).

## Herramientas de administrador del servidor

Endpoints de soporte para revisar una cuenta de usuario e iniciar sesión como ese usuario. Ambos responden 401 si quien llama no tiene `Server.Admin`. La búsqueda de usuarios (`GET /membership/users/search`) aparece en [Membership: Users](./membership.md#users), y el restablecimiento de la verificación en dos pasos en [Verificación en dos pasos](#two-factor-sign-in).

Ruta base: `/membership/users`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Resumen de la cuenta de cualquier usuario: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Cada iglesia es `{ id, name, subDomain, viaMembership, viaRoles }`, donde las dos marcas indican si el usuario está vinculado a ella mediante un registro de usuario-iglesia, mediante un rol, o ambos. 404 si el usuario no existe |
| GET | `/:id/impersonate` | JWT | Server.Admin | Devuelve `{ jwt }`, un token de usuario para el usuario de destino. Es válido durante 2 horas y no puede renovarse una vez vencido. Envíelo a `/login` como `jwt` para obtener la respuesta de inicio de sesión de ese usuario. Cada llamada se escribe en el registro de auditoría con el ID de usuario y la IP del administrador. 404 si el usuario no existe |

## OAuth 2.0

La API admite OAuth 2.0 para integraciones de terceros. Hay dos tipos de concesión disponibles.

### Flujo de código de autorización

1. **Autorizar:** `POST /membership/oauth/authorize` (requiere JWT)
   - Cuerpo: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, solo `S256`) son obligatorios para clientes públicos sin secreto
   - Devuelve: `{ "code": "...", "state": "..." }`

2. **Intercambiar el código por un token:** `POST /membership/oauth/token` (Pública)
   - Cuerpo: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Envíe `code_verifier` cuando el paso de autorización usó un `code_challenge`; los clientes públicos omiten `client_secret`. Se aceptan cuerpos JSON o codificados como formulario
   - Devuelve: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Renovar el token:** `POST /membership/oauth/token` (Pública)
   - Cuerpo: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Los tokens de acceso caducan a los **7 días** por defecto (`expires_in` es `604800` segundos). Una API autoalojada puede cambiar eso con la variable de entorno `OAUTH_ACCESS_TOKEN_SECONDS`. Los tokens de actualización caducan a los **90 días**. Consulte [Aplicaciones conectadas](../connected-apps.md#refresh-token) para saber cómo rotan los tokens de actualización.

### Flujo de código de dispositivo (RFC 8628)

Para dispositivos sin navegador (aplicaciones de televisión, quioscos):

1. **Solicitar un código de dispositivo:** `POST /membership/oauth/device/authorize` (Pública)
   - Cuerpo: `{ "client_id": "...", "scope": "..." }`
   - Devuelve: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` tiene 6 letras y dígitos, sin guion. `verification_uri` es la dirección de B1Admin del servidor seguida de `/device`, y `verification_uri_complete` es la misma dirección con el código ya completado

2. **El usuario ingresa el código** en la URI de verificación y aprueba o niega el acceso

3. **Sondear para obtener el token:** `POST /membership/oauth/token` (Pública)
   - Cuerpo: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Devuelve `authorization_pending` hasta que se apruebe, y luego devuelve el token de acceso

### Endpoints de autorización y de token

Los endpoints que usan los dos flujos anteriores. Los errores se responden con estado 400 y un cuerpo en estilo OAuth, como `{ "error": "invalid_grant" }`.

Ruta base: `/membership/oauth`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/authorize` | JWT | — | Emite un código de autorización para el usuario con sesión iniciada y la iglesia de su JWT. Cuerpo: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` debe coincidir exactamente con una registrada para el cliente, `response_type` debe ser `code`, y un cliente sin secreto debe enviar un `code_challenge` `S256`. Devuelve `{ code, state }`; el código funciona una sola vez y vence a los 10 minutos. 400 con `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` o `access_denied` (quien llama no tiene un registro de usuario-iglesia para esa iglesia) |
| POST | `/token` | Public | — | Intercambia una concesión por tokens. El cuerpo (JSON o codificado como formulario) incluye `client_id` y un `grant_type` de `authorization_code` (con `code`, más `code_verifier` cuando el código se emitió con un desafío), `refresh_token` (con `refresh_token`) o `urn:ietf:params:oauth:grant-type:device_code` (con `device_code`). Un cliente que tiene secreto también debe enviar `client_secret`, salvo en la concesión de dispositivo. Devuelve `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, más `plan_type_id` cuando se eligió uno al aprobar el dispositivo. 400 con `invalid_client`, `invalid_request`, `invalid_grant` o `unsupported_grant_type`; en la concesión de dispositivo, `authorization_pending` significa seguir sondeando, y `expired_token` o `access_denied` terminan el flujo |
| POST | `/device/authorize` | Public | — | Inicia el flujo de dispositivo. Cuerpo: `{ client_id, scope? }`; `scope` por defecto es `content offline_access`. Devuelve `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`: un `user_code` de 6 caracteres, `expires_in` de 900 segundos y un `interval` de sondeo de 5 segundos. 400 `invalid_request` sin `client_id`; 400 `invalid_client` para un cliente desconocido o autorregistrado |

### Administración de clientes OAuth

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Enumera todos los clientes OAuth |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Obtiene un cliente por ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Obtiene un cliente por su client ID (secreto oculto) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Crea o actualiza un cliente |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Elimina un cliente |
| POST | `/membership/oauth/register` | Public | — | Registro dinámico de clientes (RFC 7591) para clientes públicos como los conectores MCP. Consulte [Aplicaciones conectadas](../connected-apps.md#dynamic-client-registration) |

### Endpoints de aprobación de dispositivos

| Método | Ruta | Autenticación | Descripción |
|--------|------|---------------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Obtiene la información del código de dispositivo pendiente para la interfaz de aprobación |
| POST | `/membership/oauth/device/approve` | JWT | Aprueba una autorización de dispositivo. Cuerpo: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Niega una autorización de dispositivo. Cuerpo: `{ "user_code": "..." }` |

### Aplicaciones conectadas

Las aplicaciones que un usuario ha autorizado, tal como aparecen en B1Admin en **Settings → Developer → Connected Apps** (Configuración → Desarrollador → Aplicaciones conectadas). Consulte [Aplicaciones conectadas y OAuth](../connected-apps.md#connected-apps-user-facing) para los conceptos.

Ruta base: `/membership/oauth`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Enumera las conexiones activas propias de quien llama en la iglesia actual: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Se omiten los tokens vencidos, y también los tokens rotados que solo se conservan durante el periodo de gracia de actualización |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Revoca una de las conexiones propias de quien llama por su ID de token. Elimina el token almacenado y los tokens anteriores rotados que aún están en el periodo de gracia de actualización, de modo que su token de actualización ya no puede usarse. 404 si el ID es desconocido; 403 si el token no es propio de quien llama en la iglesia actual |

## Relevo de proveedores

Una aplicación de TV no puede recibir una redirección de OAuth, así que la API retransmite el inicio de sesión a proveedores de contenido externos (unidades en la nube, bibliotecas curriculares) en su nombre. El dispositivo crea una sesión de relevo, envía al usuario a la página de inicio de sesión del proveedor con el `redirectUri` de la sesión como URI de redirección y el código de sesión como `state`, y luego sondea hasta que el proveedor haya llamado de vuelta. Ninguna de estas rutas acepta un inicio de sesión de B1: la credencial es el código de sesión, el verificador PKCE o el token propio del proveedor. Una sesión dura 15 minutos.

Ruta base: `/membership/oauth/relay`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| POST | `/sessions` | Public | — | Crea una sesión de relevo. Cuerpo: `{ provider, codeChallenge? }`: `provider` es el ID del proveedor de contenido, y `codeChallenge` es un desafío PKCE S256, necesario si el dispositivo va a llamar a `/exchange`. Devuelve `{ sessionCode, redirectUri, expiresIn, interval }`: un código de 8 caracteres, la URL de devolución de llamada que se entrega al proveedor, 900 segundos y un intervalo de sondeo de 5 segundos. 400 `invalid_request` si falta `provider` o el desafío está mal formado |
| GET | `/sessions/:sessionCode` | Public | — | Sondea una sesión. Devuelve `{ status, expiresIn }` mientras está pendiente. Después de que el proveedor haya llamado de vuelta, devuelve `{ status: "completed", authCode }` una sola vez y elimina la sesión; luego el dispositivo intercambia el código con el proveedor por su cuenta. 404 si el código es desconocido o ha vencido |
| GET | `/callback?code=&state=` | Public | — | El destino de redirección adonde el proveedor envía el navegador del usuario, con `state` igual al código de sesión. Guarda el código de autorización en la sesión pendiente y muestra una página HTML de confirmación. Un `error` del proveedor, un parámetro faltante o una sesión vencida o ya completada muestran en su lugar una página HTML de error |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Sondea e intercambia en una sola llamada, para los proveedores cuyo secreto de cliente guarda el servidor (`onedrive`, `googledrive`). Cuerpo: `{ codeVerifier }`, que debe coincidir con el `codeChallenge` con el que se creó la sesión. Devuelve `{ status, expiresIn }` mientras está pendiente. Una vez que el proveedor ha llamado de vuelta, elimina la sesión, intercambia el código con el proveedor y devuelve `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 para una sesión desconocida o vencida; 400 `unsupported_provider`, `invalid_request` (verificador mal formado, o sesión creada sin desafío) o `invalid_grant` (el verificador no coincide, o el proveedor rechazó el código); 500 si el secreto del proveedor no está configurado |
| POST | `/refresh` | Public | — | Renueva los tokens del proveedor para `onedrive` o `googledrive`. Cuerpo: `{ provider, refreshToken }`. Devuelve `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`; cuando el proveedor no emite un nuevo token de actualización, se devuelve el que se envió. 400 `unsupported_provider`, `invalid_request` o `invalid_grant`; 500 si el secreto del proveedor no está configurado |
| POST | `/gocurriculum/catalog` | Public | — | Carga el catálogo privado de un grupo de Go Curriculum. Cuerpo: `{ groupId, accessToken }`, donde `accessToken` es el token de Go Curriculum del usuario; se verifica con el proveedor antes de devolver nada. 400 `invalid_request` si falta cualquiera de los dos campos; 404 `not_found` para un inicio de sesión no válido o un grupo desconocido; 429 `too_many_requests` después de 300 llamadas desde una misma IP en una hora |

## Claves de API

Endpoints para administrar las claves de API de una iglesia (tokens de portador `cak_`). Consulte [Claves de API](../api-keys.md) para el formato de las claves, el catálogo de ámbitos y cómo usar una clave.

Ruta base: `/membership/apiKeys`

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|---------------|---------|-------------|
| GET | `/` | JWT | Settings.Edit | Enumera las claves de la iglesia, de la más reciente a la más antigua. Las claves de las estaciones de check-in se omiten. El hash almacenado nunca se devuelve; cada entrada tiene `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` y `createdAt`, además de los `churchId`, `personId` y `userId` a los que está vinculada la clave |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: cada nombre de ámbito que puede asignarse a una clave |
| POST | `/` | JWT | Settings.Edit | Crea una clave vinculada al usuario, la persona y la iglesia de quien llama. Cuerpo: `{ name, scopes, expiresAt? }` (un solo objeto, no un arreglo). `scopes` es un arreglo o una cadena separada por espacios o comas; dejarlo vacío otorga a la clave todos los permisos de quien llama. La respuesta es el registro de la clave más `key`, el valor sin procesar `cak_<prefix>.<secret>`, que se devuelve solo esta vez. 400 para un nombre de ámbito desconocido; 403 cuando la credencial que hace la solicitud está limitada y la nueva clave tendría más acceso que ella |
| GET | `/stations` | JWT | Settings.Edit | Las estaciones de check-in de la iglesia: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Registra una estación de check-in, o renombra o cambia una enviando su `id`. Cuerpo: `{ id?, name, mode }`. La respuesta de una estación nueva incluye `key` (`b1s_<prefix>.<secret>`), que se devuelve solo esta vez. 400 para un nombre faltante o demasiado largo (60 caracteres) o un modo desconocido; 403 cuando la credencial de quien llama está limitada por ámbitos |
| GET | `/station` | Clave de estación | — | La estación a la que pertenece la clave: `{ id, name, mode, churchId }`. 403 para cualquier otra credencial |
| DELETE | `/:id` | JWT | Settings.Edit | Elimina una de las claves de la iglesia. Devuelve `{}`, coincida o no el ID con una clave |

### Rutas que requieren un inicio de sesión real {#session-only-routes}

Algunas rutas de la cuenta aceptan solo un token de un inicio de sesión normal de B1. Una clave de API o un token de acceso de OAuth recibe `403` con `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, sin importar sus ámbitos. Son las siguientes: cambiar el nombre para mostrar, el correo electrónico o la contraseña; eliminar o suplantar una cuenta; configurar, desactivar o restablecer la verificación en dos pasos; elegir o suplantar una iglesia; y aprobar una aplicación o dispositivo de OAuth. Un token de OAuth tampoco puede canjearse por un token de inicio de sesión.

## Endpoints públicos y autenticados

Las funciones envolventes de la API determinan los requisitos de autenticación:

- **`actionWrapper`** (y su variante `actionWrapperAuth`): para rutas que esperan un JWT. El objeto de usuario autenticado (`au`) está disponible con `churchId`, `id` y las verificaciones de permisos.
- **`actionWrapperAnon`**: no exige autenticación. Se usa para inicio de sesión, registro, consultas de contenido público y receptores de webhooks.

En las tablas de endpoints de esta documentación, estas se indican como **JWT** y **Pública**, respectivamente, en la columna Autenticación.

## Páginas relacionadas

- [Claves de API](../api-keys.md): formato de las claves, ámbitos y uso de una clave
- [Aplicaciones conectadas y OAuth](../connected-apps.md): clientes OAuth, flujos de concesión, tokens de actualización y revocación de acceso
- [Servidor MCP](../mcp.md): descubrimiento de OAuth e inicio de sesión para clientes MCP
- [Estructura de módulos](../module-structure.md): cómo se organizan los controladores, repositorios y modelos
- [Configuración local](../local-setup.md): ejecutar la API localmente para desarrollo

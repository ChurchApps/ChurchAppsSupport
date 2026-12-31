---
title: "Referencia de Puntos de Conexión"
description: "Encuentre todos los endpoints de la API de ChurchApps por módulo, vea el método HTTP, la ruta, la autenticación y el permiso de cada ruta, y conozca las convenciones de guardado por lotes y errores antes de llamar a la API."
---

# Referencia de Puntos de Conexión

<div class="article-intro">

Esta sección documenta todos los puntos de conexión REST expuestos por la API de ChurchApps. Cada página de módulo lista cada ruta con su método HTTP, ruta, requisitos de autenticación y permisos requeridos.

</div>

## URL Base

| Entorno | URL |
|---------|-----|
| Desarrollo local | `http://localhost:8084` |
| Producción | `https://api.churchapps.org` |

La [API de Lessons](./lessons.md) es un servicio independiente con su propia URL base (`https://api.lessons.church`); acepta el mismo JWT.

## Convenciones de Solicitud

- **Content-Type:** Todos los cuerpos de solicitud y respuesta utilizan `application/json`
- **Multi-inquilino:** Toda solicitud autenticada está delimitada a un `churchId` extraído del token JWT -- no pasa `churchId` en la URL
- **Guardados por lotes:** La mayoría de los puntos de conexión `POST` aceptan una **matriz de objetos**. La API insertará registros nuevos (sin campo `id`) y actualizará los existentes (con campo `id`) en una única llamada
- **IDs:** Los IDs de entidad son cadenas de 11 caracteres generadas por la API (letras, dígitos, `-` y `_`). Omita `id` para crear un registro; envíelo para actualizar uno

### Ejemplo: guardar por lotes

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

El primer objeto se crea (nuevo); el segundo se actualiza (tiene `id`).

## Formato de Respuesta

Las respuestas exitosas devuelven JSON -- ya sea un objeto único o una matriz. Las respuestas de error utilizan códigos de estado HTTP estándar:

| Código | Significado |
|--------|-------------|
| `200` | Éxito |
| `400` | Solicitud incorrecta (errores de validación) |
| `401` | No autorizado (token faltante/inválido o permisos insuficientes) |
| `404` | No encontrado |
| `500` | Error del servidor |

Los errores de validación devuelven:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Cómo Leer Tablas de Puntos de Conexión

Cada página de módulo organiza los puntos de conexión por controlador. Las tablas utilizan estas columnas:

| Columna | Descripción |
|---------|-------------|
| **Método** | Método HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Ruta** | Ruta relativa a la ruta base del controlador |
| **Autenticación** | **JWT** = requiere un token de portador en el encabezado `Authorization` (un JWT de inicio de sesión, un token de acceso OAuth o una [clave de API](../api-keys.md)), **Public** = no se requiere autenticación, **Internal** = ruta entre servidores protegida por una clave compartida en lugar de un token de usuario |
| **Permiso** | Permiso requerido (p. ej. `People.Edit`). `—` significa cualquier usuario autenticado |
| **Descripción** | Lo que hace el punto de conexión |

La mayoría de los recursos siguen la misma forma de cuatro rutas: `GET /` (listar todos), `GET /:id` (obtener por ID), `POST /` (crear o actualizar, por lotes) y `DELETE /:id` (eliminar). Cada ruta se declara en su propio controlador, por lo que el permiso puede variar de un recurso a otro; las páginas de cada módulo listan todas las rutas con la verificación que aplican.

## Módulo de Reporting

El módulo Reporting funciona diferente de los otros módulos. En lugar de recursos respaldados por base de datos, carga definiciones de informes desde archivos JSON incluidos en la API y ejecuta sus consultas SQL parametrizadas.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | Carga una definición de informe (nombre para mostrar, parámetros, consultas, salidas) por nombre clave. `keyName` puede contener solo letras, dígitos, `_` y `-` (de lo contrario, 400). 404 cuando ningún informe tiene esa clave |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Ejecuta un informe y devuelve `{ displayName, description, outputs, table }`, donde `table` son las filas del resultado. 401 cuando quien llama no tiene el permiso del informe, 404 cuando ningún informe tiene esa clave |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Ejecuta la descarga de asistencia de grupos. Misma forma de respuesta, pero `table` contiene una fila por miembro del grupo o asistente registrado del grupo (`displayName`, `groupName`, `personId`, `groupId`) con una columna `present` / `absent` por cada sesión con fecha (un nombre de sesión repetido recibe el sufijo ` #2`) |

Los parámetros del informe se pasan como valores de cadena de consulta (p. ej. `?startDate=2024-01-01&endDate=2024-12-31`); un parámetro omitido se envía a la consulta como cadena vacía. El parámetro `churchId` se inyecta automáticamente desde el token JWT.

### Informes disponibles

| Clave | Informe | Permiso | Parámetros de consulta |
|----------|--------|------------|------------------|
| `activeChurches` | Iglesias activas | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Aniversarios por mes | People.View | `month`, `groupId` |
| `attendanceTrend` | Tendencia de asistencia | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Cumpleaños por mes | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Asistencia de grupos por día | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Panel de donaciones, semanal | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Panel de donaciones, mensual | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Panel de donaciones, trimestral | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Resumen de donaciones | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Asistencia de grupos | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Descarga de asistencia de grupos | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Tendencia de conteo de asistentes | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Donantes inactivos | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Tablero de resultados | Server.Admin | — |
| `usageTrends` | Tendencias de uso (ya no lo usa B1 Admin) | Server.Admin | — |

## Puntos de conexión de la plataforma

Estas rutas quedan fuera de los prefijos de módulo. Informan sobre el propio servicio y dan soporte al servidor MCP.

| Método | Ruta | Autenticación | Permiso | Descripción |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Descriptor del servicio: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Lista de módulos: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Comprobación de vida: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Indica si la configuración de base de datos de cada módulo está cargada: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` es `healthy` con un 200, o `degraded` con un 503 cuando a algún módulo le falta su configuración |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | Punto de conexión del [servidor MCP](../mcp.md) (respuestas JSON, sin estado de sesión). El token de portador puede ser un JWT o una clave de API `cak_`. Sin un token válido devuelve 401 con un encabezado `WWW-Authenticate` que apunta a los metadatos de recurso protegido de más abajo |
| GET | `/.well-known/oauth-protected-resource` | Public | — | Metadatos de recurso protegido de OAuth para el servidor MCP: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | El mismo documento que el anterior, en la URL con sufijo de ruta que los clientes MCP prueban primero |
| GET | `/.well-known/oauth-authorization-server` | Public | — | Metadatos del servidor de autorización OAuth: emisor, endpoints de autorización, token y registro, ámbitos compatibles, tipos de concesión y método PKCE. Consulte [descubrimiento OAuth](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | El ícono de ChurchApps, en caché durante un día. Las pantallas de conectores MCP muestran el favicon del host junto a sus herramientas |

## Índice de Módulos

| Módulo | Ruta Base | Descripción |
|--------|-----------|-------------|
| [Autenticación](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Inicio de sesión, códigos de acceso, inicio de sesión único, verificación en dos pasos, OAuth, claves de API, permisos |
| [Membresía](./membership.md) | `/membership/*` | Personas, hogares, grupos, listas, campos personalizados, roles, formularios, configuración, dominios, webhooks, registros de auditoría |
| [Asistencia](./attendance.md) | `/attendance/*` | Servicios, horarios de servicio, sesiones, visitas, registro y salida, conteos de asistentes, plantillas de etiquetas |
| [Contenido](./content.md) | `/content/*` | Páginas, sermones, eventos, inscripciones, reserva de salas y recursos, archivos, galerías, almacenamiento, Biblia, transmisión en directo |
| [Giving](./giving.md) | `/giving/*` | Donaciones, fondos, campañas y compromisos, pasarelas de pago, suscripciones |
| [Mensajería](./messaging.md) | `/messaging/*` | Conversaciones, notificaciones, recordatorios, notificaciones web push, mensajes de texto, plantillas de correo, dispositivos |
| [Doing](./doing.md) | `/doing/*` | Planes, asignaciones, tareas, flujos de trabajo, pantallas de señalización |
| [Commons](./commons.md) | `/commons/*` | Canciones y recursos de WorshipCommons, envíos, reportes, moderación |
| [API de Lessons](./lessons.md) | Servicio independiente | Programas, estudios, lecciones, feeds de sedes, listas de reproducción, aulas, horarios |

Las rutas de Reporting y de la plataforma se listan en esta misma página, arriba.

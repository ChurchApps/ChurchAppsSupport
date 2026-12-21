---
title: "Claude"
description: "Conecte B1 Admin con Claude para preguntar sobre asistencia, donaciones y grupos en lenguaje sencillo, con una opción de inicio de sesión y una opción de clave con permisos limitados."
---

# Claude

<div class="article-intro">

Pregunte a Claude sobre su iglesia en lenguaje sencillo y responderá con los datos de su B1, incluidas sus lecciones y aulas de FreePlay. Preguntas como *"¿cuántos visitantes por primera vez llegaron el domingo?"* o *"¿quién se unió a un grupo pequeño este mes?"* -- o pídale que haga cosas, como *"agrega una nueva página a nuestro sitio web llamada Eventos."* La configuración toma menos de 3 minutos y no necesita conocimientos técnicos ni instalar software.

</div>

<div class="prereqs">
<h4>Lo que necesita</h4>

- **Una cuenta de Claude.** El **plan gratuito funciona** -- una buena forma de probarlo. Sin embargo, las cuentas gratuitas tienen un límite diario de mensajes, y buscar información en B1 consume mensajes rápidamente, así que si lo usará con regularidad recomendamos **Claude Pro** (unos $20 al mes).
- **Su inicio de sesión de B1** -- el mismo que usa para B1 Admin.

</div>

:::tip Recomendado -- gratis para probar
Claude es la forma más fácil de conectar B1 con la IA, y funciona con el **plan gratuito** de Claude -- una manera perfecta de que su iglesia lo pruebe antes de pagar por algo.
:::

Hay dos formas de conectarse. **La opción 1 es la más fácil** -- no necesita clave ni instalar nada.

## Opción 1 -- Iniciar sesión con B1 (lo más fácil)

Funciona en el sitio web de Claude, en la aplicación de escritorio de Claude y en la aplicación de teléfono de Claude -- configúrelo una vez y funcionará en todas.

### Paso 1 -- Abrir la configuración de conectores de Claude

1. Vaya a [claude.ai](https://claude.ai) e inicie sesión (o cree una cuenta gratuita).
2. Haga clic en su nombre en la esquina inferior izquierda y luego en **Personalizar** → **Conectores**. Si no lo ve, haga clic en **Plugins** en el menú de la izquierda.

### Paso 2 -- Agregar B1

1. Haga clic en **Agregar** y luego en **Agregar conector personalizado**.
2. **Nombre:** escriba `B1`.
3. **URL:** pegue `https://api.churchapps.org/mcp`
4. Deje las demás opciones como están y haga clic en **Agregar**.

### Paso 3 -- Iniciar sesión en B1

1. Haga clic en **Conectar**. Se abre una página de inicio de sesión de B1.
2. Inicie sesión con su cuenta de B1. Si pertenece a más de una iglesia, verifique que la página indique la iglesia correcta ("¿Le gustaría acceder a los siguientes datos de *su iglesia*…?").
3. B1 muestra lo que Claude solicita (**All your permissions in this church**), indica que la aplicación se registró sola en B1 y confirma que lo devolverá a **claude.ai**. Haga clic en **Permitir**.
   Si es administrador de servidor de ChurchApps, también verá una casilla **Grant full server admin access**. Déjela sin marcar a menos que quiera que Claude realice acciones en todo el servidor, incluidos cambios que afecten a otras iglesias. Cuando está marcada, el acceso de Claude se renueva cada 15 minutos y se detiene en cuanto deja de ser administrador del servidor.

Volverá a Claude y B1 aparecerá como conectado.

### Paso 4 -- Hágale una pregunta

Inicie un **nuevo chat** y pruebe:

- *"¿Cuántas personas hay en nuestra iglesia?"*
- *"Enumere nuestros grupos activos."*
- *"Resuma las donaciones de este mes por fondo."*
- *"¿Quién se unió a la iglesia en los últimos 30 días?"*

La primera vez, Claude le pedirá permiso para usar B1 -- haga clic en **Permitir**.

## Opción 2 -- Extensión de escritorio con una clave de B1

Úsela si prefiere darle a Claude una clave con permisos limitados (por ejemplo, solo de lectura). Funciona en la aplicación de escritorio de Claude para Mac o Windows, y necesita permiso para administrar la configuración de la iglesia en B1 para crear una clave.

### Paso 1 -- Obtener la aplicación de Claude

Descargue la aplicación de Claude desde [claude.com/download](https://claude.com/download), instálela, ábrala e inicie sesión.

### Paso 2 -- Crear su clave de B1

La clave es lo que permite a Claude entrar al B1 *de su iglesia* -- piense en ella como una contraseña solo para Claude.

1. Inicie sesión en [B1 Admin](https://admin.b1.church) y vaya a [Configuración → Desarrollador](https://admin.b1.church/settings/developer).
2. En la pestaña **Claves de API**, haga clic en **Nueva clave de API**.
3. **Nombre:** escriba `Claude`.
4. **Permisos (scopes):** marque lo que Claude puede hacer. La mayoría de las áreas tienen una casilla de **lectura** (solo ver) y una casilla de **escritura** (hacer cambios); los formularios solo tienen **forms:write**. ¿No está seguro? Marque solo las casillas de **lectura** para empezar -- más adelante puede crear una nueva clave con más permisos.
5. Haga clic en **Guardar** y luego en **Copiar** la clave. Solo se muestra una vez, así que vaya directo al Paso 3.

### Paso 3 -- Agregar B1 a Claude

1. [Descargue la extensión de B1](https://github.com/mbyrdLCS/b1-claude-connect/releases/latest/download/b1-churchapps.mcpb).
2. **Haga doble clic** en el archivo descargado (`b1-churchapps.mcpb`). Claude se abre y muestra **B1 (ChurchApps)**.
3. Haga clic en **Instalar**.
4. Cuando le pida su **clave de API de B1**, pegue la clave del Paso 2 y guárdela.
5. **Cierre Claude por completo** (Mac: **Cmd+Q** · Windows: haga clic derecho en el icono de Claude en la barra de tareas → **Salir**) y vuelva a abrirlo.

Si al hacer doble clic no se abre Claude, vaya a **Configuración → Extensiones → Configuración avanzada → Instalar extensión…** en Claude y elija el archivo descargado. Luego inicie un nuevo chat y hágale una pregunta.

:::tip ¿Ya instaló la extensión?
No hay nada que hacer -- FreePlay funciona con la misma conexión. La única excepción es la versión 1.1.0, que pedía un correo y una contraseña de B1: descargue e instale la extensión otra vez para actualizarla. Su clave se conserva.
:::

## ¿Es seguro?

- Claude solo puede ver los datos **de su iglesia**.
- **Con inicio de sesión (Opción 1):** Claude nunca puede hacer más de lo que puede hacer su propio inicio de sesión de B1. La página de inicio de sesión de B1 muestra lo que Claude solicita antes de que haga clic en **Permitir**.
- **Con clave (Opción 2):** Claude solo puede hacer lo que la clave permite en B1 -- una clave con solo las casillas de **lectura** marcadas puede consultar pero nunca cambiar nada. FreePlay funciona igual, con la misma clave.
- **Para desactivarlo:** en B1 Admin vaya a **Configuración → Desarrollador** y revoque la aplicación en **Aplicaciones conectadas** (Opción 1) o elimine la clave en **Claves de API** (Opción 2). El acceso se detiene de inmediato. También puede hacer clic en **Desconectar** en el conector de B1 en Claude.

## ¿Cuánto cuesta?

La conexión con B1 es gratuita -- forma parte de ChurchApps. Claude en sí tiene un plan gratuito; Claude Pro (unos $20 al mes) le da mucho más uso. Vea [claude.com/pricing](https://claude.com/pricing).

## Detalles técnicos

El resto de esta página es para usuarios técnicos y asistentes de IA: permisos, otras formas de conectarse y cómo funciona.

### Permisos (scopes)

Claude se comunica con B1 a través del **servidor del Protocolo de contexto de modelo (MCP)** integrado en la API de B1 (`https://api.churchapps.org/mcp`). Cada llamada pasa por las mismas reglas de autenticación, permisos y alcance por iglesia que una solicitud desde B1 Admin. Claude está limitado a los **permisos y scopes** de la clave de API, y no puede acceder a los webhooks de proveedores de pagos, a los endpoints de administración de clientes OAuth, ni a los endpoints de inicio de sesión o contraseña.

Conjuntos de permisos iniciales comunes:

- **Asistente solo de lectura:** `people:read`, `groups:read`, `attendance:read`, `donations:read`, `content:read`
- **Lectura + agregar notas / tareas:** agregue `people:write`
- **Asistente operativo completo:** agregue los scopes `:write` correspondientes que desee

Una clave con `donations:read` permite a Claude resumir las donaciones, pero no puede registrar un regalo. Una clave con `people:write` puede agregar una persona, pero no puede ver donaciones. Vea [Claves de API](/docs/developer/api/api-keys) para saber qué permite cada scope.

### Otras formas de conectarse

#### Claude Code (CLI)

En una terminal:

```bash
claude mcp add --scope user --transport http b1 https://api.churchapps.org/mcp \
  --header "Authorization: Bearer cak_<prefix>.<secret>"
```

Eso es todo. Dentro de cualquier sesión de Claude Code, escriba `/mcp` para confirmar que el servidor `b1` está conectado, y luego hágale cualquier pregunta sobre su iglesia.

#### Claude Desktop -- configuración manual (avanzado)

Si prefiere no usar la extensión, edite el archivo de configuración de Claude Desktop:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Agregue una entrada de servidor `b1` que se conecte a B1 a través de `mcp-remote` (requiere [Node.js](https://nodejs.org)):

```json
{
  "mcpServers": {
    "b1": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.churchapps.org/mcp",
        "--header", "Authorization:Bearer cak_<prefix>.<secret>"
      ]
    }
  }
}
```

Reinicie Claude Desktop. El menú de conectores en el área de redacción del chat mostrará `b1` con sus herramientas.

#### Claude.ai (web) -- Conector personalizado

Vea la **Opción 1** arriba. El conector usa OAuth 2.1: Claude descubre el servidor de autorización de B1 desde `https://api.churchapps.org/.well-known/oauth-protected-resource`, se registra con Dynamic Client Registration e inicia sesión con PKCE. En los planes Team y Enterprise, es posible que un propietario deba agregar primero el conector para la organización. Claude no solicita scopes específicos, así que la página de consentimiento ofrece todos los permisos del usuario con sesión iniciada en esa iglesia. El acceso de todo el servidor (**Server.Admin**) nunca se incluye a menos que un administrador del servidor marque **Grant full server admin access** en la página de consentimiento: consulte [Delegación de administrador del servidor](/docs/developer/api/connected-apps#server-admin-delegation). Revóquelo en **Configuración → Desarrollador → Aplicaciones conectadas** en B1 Admin.

### Cómo funciona

La API de B1 expone un único endpoint MCP en `/mcp`. Claude se conecta a él, se autentica con su clave `cak_…` y obtiene acceso a cuatro herramientas:

| Herramienta | Qué hace |
|---|---|
| `list_endpoints` | Enumera los endpoints REST que Claude puede llamar, filtrables por ruta. Se usa para descubrimiento. |
| `describe_endpoint` | Devuelve un resumen breve y una solicitud/respuesta de ejemplo para un endpoint específico. |
| `api_call` | Invoca realmente un endpoint REST como el usuario autenticado. |
| `describe_page_builder` | Una guía para crear y editar las páginas del sitio web de su iglesia, que Claude lee antes de trabajar con el contenido del sitio. |

Es la misma superficie `/membership/people`, `/giving/donations`, `/attendance/visits`, etc. que usa B1Admin -- cada regla de autorización se aplica de forma idéntica. Los endpoints de FreePlay (lessons.church) se listan bajo `/lessons/*`; las llamadas de Claude a ellos se reenvían a FreePlay como el mismo usuario, con los mismos permisos.

### Seguridad y límites

- **Aislamiento por iglesia.** La clave de API corresponde a una sola iglesia. Claude no tiene forma de ver los datos de otras iglesias.
- **Limitado por permisos.** Si quita un permiso a la persona que creó la clave en B1Admin, Claude lo pierde en la siguiente llamada -- de inmediato.
- **Revocable.** Elimine la clave en **Configuración → Desarrollador → Claves de API** y el acceso de Claude termina de inmediato.
- **Lista de bloqueo.** Los endpoints de webhooks de proveedores de pagos, los endpoints de administración de clientes OAuth, y los endpoints de inicio de sesión, registro, contraseña y autenticación de dos factores no se pueden llamar mediante MCP.
- **Límite de tamaño de respuesta.** Una sola respuesta de herramienta se limita a 64 KB para que las listas largas no saturen el contexto de Claude -- Claude reducirá la consulta con filtros cuando esto ocurra.
- **Registro de auditoría.** Las modificaciones pasan por el mismo registro de auditoría que las acciones de B1Admin; puede revisarlas en **Configuración → Registro de auditoría**.

### Solución de problemas

**Claude pide un correo y una contraseña de B1 para usar FreePlay:** tiene la versión 1.1.0 de la extensión de escritorio. Descárguela e instálela de nuevo para actualizarla -- las versiones nuevas usan solo su clave.

**Claude informa "Unauthorized" o 401:** falta el token de portador, está mal formado o la clave fue revocada. Si usó la extensión, abra **Configuración → Extensiones → B1 (ChurchApps)** en Claude y pegue la clave otra vez. De lo contrario, revise el encabezado `Authorization: Bearer cak_…` (fíjese en el espacio y en la palabra literal `Bearer`).

**Una llamada a herramienta devuelve 403:** la clave de API no tiene el scope para ese endpoint. Agregue el scope en **Configuración → Desarrollador → Claves de API** (deberá crear una clave nueva -- los scopes no se pueden cambiar en la misma clave) y pegue la nueva clave en la configuración de la extensión o en la configuración de Claude.

**Claude no encuentra un endpoint:** pídale que llame a `list_endpoints` con un filtro, por ejemplo *"usa list_endpoints con el filtro 'donations' para encontrar la ruta correcta"*. El inventario de rutas se genera desde la API en vivo, así que cualquier cosa que pueda consultar con `curl` está ahí.

**Desarrollo local:** cambie `https://api.churchapps.org/mcp` por `http://localhost:8084/mcp` -- la misma autenticación, las mismas herramientas.

## Relacionados

- [Claves de API](/docs/developer/api/api-keys) — referencia completa de scopes
- [Servidor MCP (referencia para desarrolladores)](/docs/developer/api/mcp) — detalles del protocolo y esquemas de herramientas
- [ChatGPT](./chatgpt.md) — la misma idea, para los modelos de OpenAI

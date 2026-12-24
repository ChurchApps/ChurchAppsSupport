---
title: "Claves de API, webhooks y aplicaciones conectadas"
sidebar_label: "Configuración de desarrollador"
description: "Use la sección Desarrollador de la configuración de B1 Admin para crear claves de API con alcances limitados, configurar webhooks con conectores de Slack, Discord, Mailchimp o JSON sin procesar, revisar las entregas y revocar aplicaciones conectadas."
---

# Claves de API, webhooks y aplicaciones conectadas

<div class="article-intro">

Cada integración de esta sección se activa desde un solo lugar en B1 Admin: la sección **Desarrollador** de **Configuración**. Sus tres pestañas le permiten crear **Claves de API** para las herramientas que llaman a B1, crear **Webhooks** que envían eventos de B1 a otras herramientas, y revisar las **Aplicaciones conectadas** que han recibido acceso a su iglesia. Esta página recorre cada pestaña campo por campo; los detalles técnicos del contenido y la firma están en la [referencia para desarrolladores](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar configuración de la iglesia** (el permiso **Configuración** > **Editar** en [Roles y permisos](../settings/roles-permissions.md)). Cada pestaña de la sección Desarrollador, y cada acción en ella, verifica este permiso.
- Sepa qué integración está configurando: las páginas bajo [Integraciones](./index.md) le indican si necesita una clave de API, un webhook o ninguno de los dos.

</div>

## Abrir la sección Desarrollador {#opening-the-developer-section}

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Configuración** y haga clic en **Configuración**.
2. En la lista **Configuración**, haga clic en **Desarrollador**. La sección se abre con tres pestañas tipo píldora: **Claves de API**, **Webhooks** y **Aplicaciones conectadas**.

También puede ir directamente: **/settings/developer** abre la sección en la pestaña **Claves de API**, y **/settings/webhooks** la abre en la pestaña **Webhooks**. Ambas direcciones redirigen a la página de Configuración con la sección Desarrollador seleccionada.

## Claves de API {#api-keys}

Una clave de API permite que otro programa actúe en B1 en su nombre. Use una para [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude con una clave](./claude.md) o sus propios scripts.

La pestaña **Claves de API** enumera cada clave con su **Nombre**, la **Clave** (el prefijo `cak_` seguido de los primeros caracteres y puntos suspensivos; la clave completa nunca se vuelve a mostrar), los **Alcances** (una etiqueta por alcance), **Último uso** y **Vence**. Un guion significa que la clave nunca se ha usado o que no vence. Cuando todavía no tiene claves, la tarjeta dice *Aún no hay claves de API.*

### Crear una clave {#creating-a-key}

1. Haga clic en **Nueva clave de API**.
2. Complete el formulario:
   - **Nombre** -- Una etiqueta que indique para qué es la clave, como *Integración con Zapier*. Obligatorio.
   - **Vence** -- Una fecha opcional después de la cual la clave deja de funcionar. *Déjelo en blanco para una clave que nunca vence.*
   - **Alcances** -- Marque al menos uno. Los alcances se agrupan por recurso (**personas**, **grupos**, **donaciones**, **asistencia**, **formularios**, **contenido**, **mensajería**, **roles**, **configuración**, **flujos de trabajo**). Un alcance `write` incluye el `read` correspondiente. Consulte [Elegir alcances](#choosing-scopes).
3. Haga clic en **Guardar**. Si falta el nombre o no marca ningún alcance, verá *El nombre es obligatorio* o *Seleccione al menos un alcance*.
4. Un cuadro de diálogo **Clave de API** muestra la clave completa con la nota *Copie su clave de API ahora; no se volverá a mostrar.* Haga clic en **Copiar** (cambia a **Copiada**) y pegue la clave en la herramienta que está conectando, luego haga clic en **Cerrar**.

:::warning
B1 guarda solo un hash de la clave, así que no hay forma de volver a verla después de cerrar el cuadro de diálogo. Si la pierde, elimine la clave y cree una nueva.
:::

Una clave está vinculada a la persona que la creó. Nunca puede hacer más de lo que permite el rol de esa persona, y los alcances la limitan todavía más. Si el creador pierde un permiso, todas las claves que creó también lo pierden.

### Elegir alcances {#choosing-scopes}

| Alcance | Permite a la clave... |
|---|---|
| `people:read` / `people:write` | Ver / agregar y editar personas y hogares |
| `groups:read` / `groups:write` | Ver / editar grupos y miembros de grupos |
| `donations:read` / `donations:write` | Ver / registrar donaciones |
| `attendance:read` / `attendance:write` | Ver / registrar asistencia, sesiones y registros de entrada |
| `forms:write` | Administrar formularios y sus envíos (no hay un alcance de lectura separado) |
| `content:read` / `content:write` | Ver / editar contenido del sitio web, inscripciones y configuración de transmisión |
| `messaging:read` / `messaging:write` | Leer mensajes / también enviar mensajes de texto |
| `roles:read` / `roles:write` | Ver / editar roles |
| `settings:read` / `settings:write` | Ver / editar la configuración de la iglesia. **Obligatorio** para Zapier, que registra webhooks por usted |
| `workflows:read` / `workflows:write` | Ver / ejecutar y editar [flujos de trabajo](../serving/workflows.md) |

Dé a cada clave solo los alcances que necesita su integración. Un script que solo lee su directorio necesita `people:read`, no `settings:write`; un Zap que se activa con personas nuevas necesita `settings:write` más `people:read`.

### Eliminar una clave {#deleting-a-key}

Haga clic en el icono de eliminar al final de la fila de la clave y confirme *¿Eliminar la clave de API "nombre"? Cualquier integración que la use dejará de funcionar.* El acceso termina de inmediato; nada más en B1 cambia. No hay formulario de edición para las claves: para cambiar los alcances o el vencimiento de una clave, cree una clave nueva y elimine la anterior.

## Webhooks {#webhooks}

Un webhook envía un mensaje desde B1 cada vez que ocurre algo que usted elija: se agrega una persona, entra una donación, se envía un formulario, etc. B1 lo entrega a una URL que usted indique o, con un conector, directamente a Slack, Discord o Mailchimp.

La pestaña **Webhooks** enumera cada webhook con su **Nombre**, **URL**, número de **Eventos** y **Estado** (**Activo** o **Desactivado**). Haga clic en una fila, o en su icono de editar, para abrirlo; el icono de eliminar lo quita después de confirmar *¿Eliminar webhook "nombre"?*. Sin ninguno configurado, la tarjeta dice *Aún no hay webhooks -- Cree un webhook para notificar a herramientas externas cuando cambien personas, grupos u hogares.*

### Crear un webhook {#creating-a-webhook}

1. Haga clic en **Nuevo webhook**.
2. Introduzca un **Nombre**, por ejemplo *Zapier — miembros nuevos*. Obligatorio.
3. Elija un **Tipo de conector**. Esto decide qué envía B1 y qué campos aparecen a continuación:
   - **Estándar (JSON sin procesar)** -- Un mensaje JSON firmado a cualquier dirección HTTPS. Úselo para su propio servidor, o cualquier herramienta de automatización que acepte webhooks entrantes. Introduzca la **URL de carga**.
   - **Slack** -- Mensajes de chat legibles publicados en un canal de Slack. Pegue la URL de Incoming Webhook del canal en **URL de carga**. Consulte [Slack y Discord](./slack-discord.md).
   - **Discord** -- Lo mismo para la URL de Incoming Webhook de un canal de Discord.
   - **Mailchimp** -- Sin URL. Introduzca su **Clave de API de Mailchimp** (*Se encuentra en Mailchimp en Account > Extras > API keys. Se guarda cifrada.*) y el **ID de audiencia** (*Se encuentra en Mailchimp en Audience > Settings > Audience name and defaults*). Elegir Mailchimp también preselecciona los eventos de persona, de miembro de grupo y de miembro de lista que puede sincronizar, y oculta el resto. Consulte [Mailchimp](./services/mailchimp.md).
4. Deje **Activo** encendido. Apáguelo para conservar la configuración del webhook pero dejar de enviar.
5. En **Eventos**, marque cada evento que el webhook debe recibir (al menos uno). Consulte [Eventos a los que puede suscribirse](#webhook-events).
6. Haga clic en **Guardar**. B1 revisa el formulario (*El nombre es obligatorio*, *La URL es obligatoria*, *La clave de API es obligatoria*, *El ID de audiencia es obligatorio*, *Seleccione al menos un evento*) y, en el caso de una **URL de carga**, rechaza direcciones que no usen `https`, apunten a `localhost` o a una red privada, o que no se resuelvan. En Mailchimp, B1 verifica la clave y la audiencia con Mailchimp antes de guardar.
7. Para un webhook **Estándar**, **Slack** o **Discord**, aparece una vez un cuadro de diálogo **Secreto de firma**: *Copie su secreto de firma ahora; no se volverá a mostrar. Úselo para verificar el encabezado X-B1-Signature en cada entrega.* Haga clic en **Copiar**, guarde el secreto con su integración, y luego **Cerrar**. Slack, Discord y la mayoría de las herramientas de automatización ignoran la firma, así que solo necesita el secreto si su propio código va a verificar las entregas (consulte [Verificar firmas](/docs/developer/api/webhooks#verifying-signatures)). Los webhooks de Mailchimp no tienen secreto.

:::info
Zapier crea sus propios webhooks aquí cuando activa un Zap (con nombres como *Zapier — person.created*) y los elimina cuando lo desactiva. No necesita agregarlos a mano, pero aparecen en esta lista y puede inspeccionar sus entregas como cualquier otro.
:::

### Eventos a los que puede suscribirse {#webhook-events}

Los eventos se agrupan por el registro que describen:

| Grupo | Eventos |
|---|---|
| Personas | `person.created`, `person.updated`, `person.destroyed` |
| Grupos | `group.created`, `group.updated`, `group.destroyed` |
| Miembros de grupos | `group.member.added`, `group.member.removed`, `group.member.requested` (alguien pide unirse a un grupo) |
| Hogares | `household.created`, `household.updated`, `household.destroyed` |
| Donaciones | `donation.created`, `donation.updated`, `donation.completed` (se confirma una ofrenda pendiente), `donation.refunded` |
| Ofrendas recurrentes | `subscription.created`, `subscription.cancelled` |
| Asistencia | `attendance.recorded`, `attendance.checkout` |
| Sesiones | `session.created` |
| Formularios | `form.submission.created` |
| Eventos del calendario | `event.created`, `event.updated`, `event.destroyed` |
| Inscripciones | `registration.created`, `registration.cancelled` |
| Listas guardadas | `list.member.added`, `list.member.removed` |

Un webhook de **Mailchimp** solo puede usar los eventos de persona, de miembro de grupo y de miembro de lista. Para saber qué contiene cada carga, consulte la [referencia para desarrolladores de webhooks](/docs/developer/api/webhooks#event-catalog).

### Pruebas, secretos y entregas {#testing-secrets-and-deliveries}

Abra un webhook existente para ver dos botones adicionales debajo de los eventos y una lista de **Entregas recientes** debajo del formulario:

- **Enviar evento de prueba** (el botón dice **Enviando…** mientras trabaja) -- Envía una carga de muestra del primer evento que marcó, usando la dirección real, el formato y la firma del webhook, y agrega el resultado a **Entregas recientes** para que vea la respuesta. En un webhook de **Mailchimp**, la prueba verifica su clave y su audiencia con Mailchimp (así no se escribe ningún suscriptor falso en su audiencia) y no agrega una fila.
- **Regenerar secreto** (no se muestra en Mailchimp) -- Después de confirmar *¿Regenerar el secreto de firma? El secreto actual deja de funcionar de inmediato.*, un nuevo cuadro de diálogo **Secreto de firma** muestra el reemplazo una vez. Actualice su integración de inmediato.
- **Entregas recientes** -- Las últimas 50 entregas con su **Evento**, **Estado**, **Intentos**, **Respuesta** (el código de estado HTTP que devolvió su endpoint, o un guion) y **Fecha**. Hasta que se envíe algo, dice *Aún no hay entregas.* Haga clic en una fila para abrir **Detalle de la entrega**, que muestra la **Carga** exacta que envió B1 y el **Cuerpo de la respuesta** que recibió. Haga clic en **Reenviar** en una fila para poner en cola la misma carga otra vez, por ejemplo después de corregir su endpoint.

Estados de entrega:

| Estado | Significado |
|---|---|
| **pendiente** | En cola; un proceso en segundo plano la envía en aproximadamente un minuto |
| **exitosa** | Su endpoint respondió con un estado 2xx |
| **fallida** | El último intento no obtuvo un 2xx (o agotó el tiempo de 10 segundos); B1 volverá a intentarlo con intervalos crecientes, de un minuto a unos pocos días |
| **agotada** | Fallaron todos los reintentos, o el webhook se desactivó antes de enviar la entrega; B1 se dio por vencido con esta entrega |

:::warning
Tres entregas agotadas seguidas cambian el webhook a **Desactivado** automáticamente, para que un endpoint roto no siga fallando para siempre. Corrija el endpoint, abra el webhook, vuelva a activar **Activo** y guarde. Cualquier entrega exitosa restablece el contador de fallos.
:::

### Editar o eliminar un webhook {#editing-or-deleting-a-webhook}

Abra el webhook, cambie cualquier campo (incluidos el **Tipo de conector** o los eventos marcados) y haga clic en **Guardar**. Haga clic en **Eliminar** en el formulario, o en el icono de eliminar de la lista, para quitarlo; las entregas se detienen de inmediato. Eliminar un webhook que creó Zapier interrumpirá ese Zap hasta que lo desactive y vuelva a activarlo.

## Aplicaciones conectadas {#connected-apps}

La pestaña **Aplicaciones conectadas** enumera las aplicaciones en las que ha iniciado sesión con su cuenta de B1, como [Claude](./claude.md) conectado a través de su conector de B1. Cada fila muestra el nombre de la **Aplicación**, los **Alcances** que aprobó al iniciar sesión, cuándo fue **Autorizada** y cuándo **Vence** su acceso. Las conexiones vencidas desaparecen de la lista por sí solas; hasta que una aplicación se conecte, la pestaña dice *Aún no se ha autorizado ninguna aplicación.*

Para cortar el acceso a una aplicación, haga clic en **Revocar** y confirme *¿Revocar el acceso de "nombre"?*. La aplicación deja de funcionar en su siguiente solicitud; para volver a usarla, inicie sesión en B1 desde la aplicación una vez más.

:::tip
Aplicaciones conectadas solo enumera las aplicaciones que iniciaron sesión con su cuenta. Una aplicación a la que le dio una **clave de API** no aparece aquí -- elimine su clave en la pestaña **Claves de API** en su lugar.
:::

## Artículos relacionados {#related-articles}

- [Integraciones](./index.md) -- Qué integración necesita una clave, un webhook o ninguno de los dos
- [Slack y Discord](./slack-discord.md) -- Notificaciones de chat a través de un webhook con conector de Slack o Discord
- [Mailchimp](./services/mailchimp.md) -- Sincronización de audiencias a través del conector de Mailchimp
- [Zapier](./zapier.md) -- Una plataforma de automatización que usa una clave de API y registra webhooks por usted
- [Roles y permisos](../settings/roles-permissions.md) -- Cómo otorgar el permiso Editar configuración de la iglesia
- [Claves de API](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks) y [Aplicaciones conectadas y OAuth](/docs/developer/api/connected-apps) -- Referencia para desarrolladores de cargas, encabezados, firmas y los endpoints REST detrás de estas pestañas

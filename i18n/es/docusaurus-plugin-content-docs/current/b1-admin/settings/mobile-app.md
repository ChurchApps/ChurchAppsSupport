---
title: "Configuración de la app móvil"
description: "Configure las pestañas de navegación, los mosaicos de la pantalla de inicio, el aviso para iniciar sesión, las instrucciones para solicitar eventos, los colores de la app, las notificaciones push y la privacidad del directorio de miembros de la app de miembros B1.church en B1 Admin."
---

# Configuración de la app móvil

<div class="article-intro">

La página de configuración de la app móvil le permite configurar las pestañas de navegación que aparecen en la **experiencia móvil de B1.church (PWA)** para sus miembros. Usted controla qué pestañas son visibles, a qué enlazan y cómo se muestran.

</div>

## Video de capacitación

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Las pestañas configuradas aquí aparecen en la app de B1, que los miembros pueden [instalar como aplicación web progresiva (PWA)](../../b1-church/getting-started/installing-pwa.md). Comparta con sus miembros la página de instalación de su iglesia: `https://yourchurchname.b1.church/mobile/install`. Ahí se les explica cómo instalar la app en su dispositivo, sin necesidad de descargarla desde App Store ni Google Play. El cuadro **Enlace de instalación** en la parte superior de la página del portal de miembros le ofrece este enlace y un código QR (vea [Compartir el enlace de instalación](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Antes de comenzar</h4>

- **Navegación** y **Notificaciones push** requieren el permiso **Editar contenido**; **Tema de la app**, **Portal de miembros** y **B1 CheckIn** requieren **Editar configuración de la iglesia**; **Etiquetas** requiere **Editar asistencia**. Consulte [Roles y permisos](./roles-permissions.md) si no tiene acceso.
- Configure primero la [Configuración de la iglesia](./church-settings.md), incluido el nombre de su iglesia y su identidad visual

</div>

## Acceder a la configuración de navegación

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda) y expanda **Mobile**.
2. Haga clic en **Navigation** (`/mobile/navigation`). Necesita el permiso **Editar contenido** para verla. Si abre `/mobile` directamente, llegará aquí cuando tenga ese permiso, y en **App Theme** en caso contrario.
3. La lista **App Tabs** muestra sus pestañas actuales en orden. Cada fila muestra el icono o la foto de la pestaña, su nombre, una insignia con su visibilidad y a qué abre: la dirección en el caso de una pestaña **External URL**, el tipo en el de otras pestañas, o **Folder · 3 tabs** (la cantidad de pestañas que contiene) en el caso de una carpeta. Las pestañas dentro de una carpeta aparecen sangradas debajo de ella. La nota sobre la lista le recuerda que las primeras tres pestañas aparecen en la barra de pestañas del teléfono y el resto bajo **More**.

El menú Mobile también incluye **App Theme**, **Member portal**, **B1 CheckIn**, **Labels** y **Push Notifications**. App Theme y Member portal se explican más abajo; consulte [Notificaciones push](#push-notifications) para programar notificaciones. **B1 CheckIn** contiene la configuración del quiosco: el registro de invitados por código QR, el [anuncio de registro](../attendance/check-in.md#check-in-announcement) que ven las familias antes de elegir a quién registrar, y el tema del quiosco. Consulte [Registro de asistencia](../attendance/check-in.md).

## Agregar una nueva pestaña {#adding-a-new-tab}

1. Haga clic en el botón **Add Tab** en la parte superior de la página.
2. Complete los datos de la pestaña:
   - **Tab Name** -- La etiqueta que aparece en la pestaña (por ejemplo, "Sermons" o "Give").
   - **Icon** -- Haga clic en el botón de icono al final del cuadro **Tab Name** (con la etiqueta **Change**) para abrir el selector de iconos y elegir uno. Una pestaña nueva comienza con un icono de enlace; elija otro si lo desea.
   - **Image** -- Haga clic en **Select Image** (o **Change Image**) para asignarle una foto a la pestaña. La foto se recorta a 16:9 al elegirla y se guarda con hasta 1280 × 720 píxeles, así que empiece con una imagen de al menos ese tamaño y mantenga las palabras y logotipos alejados de los bordes. Las pestañas con foto aparecen como mosaicos de foto en la pantalla de inicio de la app; vea [Mosaicos de la pantalla de inicio](#home-screen-tiles). Para quitar la foto, haga clic en **Remove Image** y guarde; la pestaña pasará a ser una pestaña sencilla, no un mosaico de inicio.
   - **Tab Type** -- **Bible**, **Live Stream**, **Verse of the Day**, **Sermons**, **Check-in**, **Donation**, **Member Directory**, **My Groups**, **Volunteer Opportunities**, **Serving Plans**, **Songs**, **Registrations**, **Requests**, **External URL**, **Internal Page** o **Folder**. **Songs** abre una lista con búsqueda de todas las canciones de su biblioteca (desde **Serving > Songs**); al tocar una clave se muestran la letra y los acordes, los archivos y el audio, la misma vista que se abre desde un plan (vea [Biblioteca de canciones](/docs/b1-church/plans/songs) para lo que ven los miembros). **Registrations** abre las inscripciones a eventos del miembro; **Requests** abre Mis solicitudes, donde un miembro puede pedir un evento y ver el estado de solicitudes anteriores. Configure Visibility como Logged-in Users o Members & Staff para estas pestañas, ya que requieren un miembro con sesión iniciada. En el caso de **Songs**, elija Serving Team Members o Specific Groups (como su equipo de alabanza) para limitar quién ve la biblioteca de canciones.
   - **URL** -- Se muestra en las pestañas **External URL**: la dirección web que abre la pestaña.
   - **Page** -- Se muestra en las pestañas **Internal Page**: elija una de las páginas de su sitio web.
   - **Etiqueta corta de navegación (opcional)** -- Un nombre más corto para la barra de pestañas del teléfono y el encabezado de la computadora, de hasta 24 caracteres, para una **Tab Name** larga que se cortaría (por ejemplo, "Groups" en lugar de "My Small Groups"). El cuadro muestra una vista previa con el ancho de una pestaña de teléfono. La página **More** de la aplicación y los lectores de pantalla siguen usando la **Tab Name** completa. Aparece en tipos de pestaña integrados y en carpetas, pero no en pestañas **External URL**, **Internal Page** ni **Verse of the Day**, ni en pestañas dentro de una carpeta.
   - **Parent tab** -- Coloque la pestaña dentro de una pestaña **Folder**, o déjela en **None (top level)**. Vea [Dónde aparecen estas pestañas](#where-these-tabs-appear).
   - **Visibility** -- Quién puede ver esta pestaña: **Everyone (including anonymous)**, **Logged-in Users**, **Members & Staff**, **Staff Only**, **Serving Team Members** o **Specific Groups...** (luego marque los grupos en **Select Groups:**). En una pestaña **Member Directory**, esto solo controla quién ve la pestaña; quién puede abrir el directorio se configura con **Show in Directory** en la página del Portal de miembros (vea [Configuración del directorio de miembros y de mensajería](#member-directory--messaging-settings)).
3. Haga clic en **Save Tab** para agregarla a su app (el botón dice **Saving...** mientras trabaja), o en **Cancel** para descartarla. Una pestaña que mueva dentro o fuera de una carpeta pasará al final de su nueva lista.

## Editar una pestaña existente

1. Haga clic en el icono de editar (lápiz) de una pestaña en la lista **App Tabs**.
2. Actualice el nombre, el icono, la imagen, el tipo o la configuración de visibilidad de la pestaña.
3. Haga clic en **Save Tab** para aplicar los cambios. Para eliminar la pestaña, haga clic en **Delete Tab** al final del formulario y confirme. Al eliminar una carpeta, o al cambiar el **Tab Type** de una carpeta por otro, sus pestañas vuelven al nivel superior.

## Reordenar las pestañas

Puede cambiar el orden en que aparecen las pestañas en la app móvil. Use las flechas **Move Up** y **Move Down** de cada pestaña para reorganizarlas. Las pestañas dentro de una carpeta se mueven dentro de esa carpeta. El orden que se muestra en esta página coincide con el orden que verán sus miembros en la app.

:::info
Algunas pestañas pueden aparecer automáticamente cuando se cumplen ciertas condiciones; por ejemplo, una pestaña Live Stream puede aparecer cuando hay una transmisión activa. Las pestañas agregadas manualmente le dan control total sobre lo que ven sus miembros en todo momento.
:::

:::tip
Mantenga el número de pestañas en un nivel manejable. Entre tres y cinco pestañas funcionan bien en la mayoría de las iglesias. Demasiadas pestañas pueden confundir a sus miembros al navegar.
:::

## Tema de la app {#app-theme}

**Mobile > App Theme** (`/mobile/theme`) define los colores que usan la app de B1, el portal de miembros y el quiosco de registro. Necesita el permiso **Editar configuración de la iglesia**.

1. Expanda **Light Mode** o **Dark Mode**.
2. Para cada color -- **Background**, **Surface**, **Primary**, **Primary Contrast** (texto sobre botones y encabezados de color primario), **Secondary** y **Text Color** -- haga clic en la muestra de color para elegir un color, o escriba el valor en el cuadro **Hex**. La **Vista previa** debajo muestra un encabezado, una tarjeta con texto secundario, un botón junto a uno **Disabled** y una **Selected tab** tal como se ve en la barra de pestañas de la aplicación. Si un color es difícil de leer sobre su fondo (menos de un contraste de 4.5 a 1), una nota sobre la vista previa lo indica, por ejemplo *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.* La propia aplicación usa un color legible (blanco, negro o un tono más oscuro o más claro) en cualquier lugar donde un color guardado sería difícil de leer sobre su fondo.
3. Haga clic en **Save**.

Haga clic en **Reset to Defaults** para volver a cargar los colores estándar en el formulario, y luego en **Save** para conservarlos. El tema **Custom** propio de B1 Admin también usa el color **Primary** del modo claro; vea [Administrar su perfil](../profile/managing-profile.md). El quiosco de B1 Checkin siempre usa los colores del **Light Mode**; vea [Pantalla del quiosco](../../b1-checkin/getting-started/kiosk-display.md#colors).

Para dar estilo a la aplicación de miembros más allá de estos colores, expanda **App CSS**, escriba su CSS y haga clic en **Save**. Solo se aplica dentro de la aplicación de miembros, no en su sitio web ni en el quiosco de registro. El **Custom CSS** de su sitio web (en **Website > Appearance**) no se aplica en la aplicación, así que los estilos de la aplicación van aquí. Empiece cada regla con `.mobileAppRoot` (por ejemplo, `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Borre el cuadro y haga clic en **Save** para quitarlo. **Reset to Defaults** no lo borra.

Para ejecutar sus propios scripts en la app de miembros, expanda **App JavaScript**. Hasta que cambie este cuadro y lo guarde, muestra el **Custom HTML** de su sitio web (en **Website > Appearance**) y la app sigue ejecutándolo, como siempre. Una vez que cambie el cuadro y haga clic en **Save**, la app ejecuta solo lo que esté en este cuadro y ya no ejecuta el Custom HTML del sitio web, así que ambos pueden ser diferentes. Use el mismo formato que Custom HTML, con el código dentro de etiquetas `<script>`. Se ejecuta solo dentro de la app de miembros, no en su sitio web. Si guarda el cuadro vacío, no se ejecuta ningún script en la app. Los scripts que cambian las pantallas de la app dependen de cómo están construidas esas pantallas, lo cual puede cambiar a medida que la app mejora, así que escríbalos para que no hagan nada cuando falte un elemento.

## Compartir el enlace de instalación {#sharing-the-install-link}

La página del **Portal de miembros** (`/mobile/b1-mobile`) se abre con un cuadro **Enlace de instalación** que contiene el enlace a la página de instalación de la app de su iglesia. Los miembros lo abren en su teléfono para obtener la app.

1. En el menú Jump, expanda **Mobile** y haga clic en **Member portal**.
2. En el cuadro **Install link** de la parte superior, haga clic en el enlace para abrir usted mismo la página de instalación, o haga clic en **Copy** para copiarlo (el botón muestra brevemente **Copied**) y pegarlo en un correo, un mensaje de texto o una publicación en redes sociales.
3. Haga clic en **QR Code** para mostrar un código QR del enlace. Haga clic en **Download PNG** para guardarlo como imagen, o en el icono de copiar debajo del código para copiar el enlace. Haga clic en **Close** cuando termine.

Cualquier persona que escanee el código llegará a la página de instalación de la app de su iglesia.

:::tip
Coloque el código QR en el boletín o en una diapositiva antes o después del servicio para que las personas puedan instalar la app en el momento.
:::

## Configuración del directorio de miembros y de mensajería {#member-directory--messaging-settings}

El elemento **Member portal** de la misma sección Mobile (`/mobile/b1-mobile`, titulado **Portal settings**) contiene la configuración que rige el directorio de miembros y la mensajería privada en la experiencia de B1.church. Necesita el permiso **Editar configuración de la iglesia**. Cuando cambie cualquiera de los ajustes siguientes, haga clic en **Save** al final de la página:

- **Directory Approval Group** -- El grupo que revisa las actualizaciones del directorio de miembros, y las [solicitudes de eliminación de cuenta](../profile/account-deletion.md), antes de que surtan efecto.
- **Show in Directory** -- Quién puede abrir el directorio de miembros y quién aparece en él: **Admins Only**, **Members and Above** (la opción predeterminada), **Regular Attendees and Above** o **Visitors and Above**. Las personas cuyo estado de membresía esté por debajo del nivel que elija no ven el directorio ni aparecen en él. **Admins Only** cierra el directorio a todos excepto al personal con el permiso People &gt; View (el estado de membresía Staff por sí solo no basta), que siempre puede abrir el directorio y ver a todos, sin importar esta configuración. Los invitados nunca se incluyen, ya que quien se registra en línea por su cuenta comienza como invitado.
- **Directory Opens To** -- Si el directorio muestra primero **People** (el valor predeterminado) o **Households**. Los miembros pueden cambiar entre ambas opciones.
- **Visibility Preference** -- Define el valor predeterminado para toda la iglesia, para los miembros que todavía no han elegido su propia configuración. **Address**, **Phone Number** y **Email** tienen cada uno su propio menú desplegable (todos empiezan en **Members**), con los mismos cinco niveles disponibles en cualquier lugar donde se configure la visibilidad:
  - **Everyone** -- visible para cualquiera, incluidos los visitantes anónimos
  - **Members** -- visible solo para personas con un registro de Miembro o de Personal
  - **Groups Only** -- visible solo para personas que comparten un grupo con esta persona, además del personal
  - **My Group Leaders and Staff** -- visible solo para los líderes de un grupo al que pertenece esta persona, además del personal
  - **Staff Only** -- visible solo para el personal (cualquiera cuyo estado de membresía sea Staff, o que tenga el permiso People &gt; View), y para la propia persona

  "Personal" en estos niveles significa cualquiera cuyo estado de membresía sea Staff o que tenga el permiso People &gt; View. Los cambios de grupo surten efecto de inmediato: quien se une a un grupo, o es nombrado líder de grupo, puede ver los datos de los miembros de ese grupo marcados como **Groups Only** o **My Group Leaders and Staff**, sin necesidad de cerrar sesión y volver a entrar.

  Los miembros pueden cambiar estos valores predeterminados para su propio registro desde la pestaña **Privacy** de su perfil en la PWA de B1.church; vea [Editar su perfil](/docs/b1-church/getting-started/me-page).
- **Minimum Age for Private Messages** -- Un control de protección infantil. B1 no abrirá una conversación privada **nueva** cuando cualquiera de las dos personas sea menor de esta edad, según su fecha de nacimiento (si no hay fecha de nacimiento registrada, se usa el rol del hogar como alternativa). Las personas menores de esa edad siguen totalmente visibles en el directorio; solo se bloquea la mensajería directa, en **ambos sentidos**, para todos, incluido el personal. Las conversaciones grupales y los mensajes a los padres de un niño siguen funcionando. Las opciones son Off, 13, 16 o 18; el valor predeterminado es **18**. Las conversaciones existentes no se ven afectadas. Para bloquear los mensajes privados de una persona concreta, sea cual sea su edad, marque **Disable private messages** en el formulario de [Datos personales](../people/adding-people.md#editing-details) de esa persona; esto funciona incluso si esta configuración está en Off.

:::tip
Como la verificación de edad mínima depende de las fechas de nacimiento, asegúrese de que estén completas para los niños de su congregación. Esta configuración pertenece a la misma familia de controles de protección infantil que los [controles de seguridad del registro de asistencia](../attendance/checkin-safety.md).
:::

### Aviso de inicio de sesión en la pantalla de inicio {#home-screen-sign-in-prompt}

Los visitantes que abren la [pantalla de inicio](/docs/b1-church/getting-started/navigating#home) de la app sin iniciar sesión ven un breve aviso -- de forma predeterminada, *"Inicia sesión para ver tus grupos, donaciones y más."* -- junto a un botón **Sign In**. La configuración **Home screen sign-in prompt** de la misma página del Portal de miembros (`/mobile/b1-mobile`) le permite cambiarlo:

- **Show sign-in prompt on the app home screen** -- Desactive esta opción para ocultar tanto el aviso como el botón **Sign In** de la pantalla de inicio. Los visitantes aún pueden iniciar sesión desde el menú de la app.
- **Sign-in prompt text** -- Reemplace el texto predeterminado por su propio mensaje (hasta 150 caracteres). Déjelo en blanco para usar el texto predeterminado. Este cuadro se desactiva mientras el aviso esté apagado.

Haga clic en **Save** para aplicar los cambios. Un mensaje **Saved** confirma el cambio. Al guardar se actualiza la configuración en caché de la app, así que el cambio se verá la próxima vez que se cargue la pantalla de inicio.

### Instrucciones para solicitar eventos {#event-request-instructions}

Los miembros que abren **Request an Event** en la app (vea [Solicitar eventos y salas](../../b1-church/events/requesting-events.md)) ven una breve nota en la parte superior de la página. De forma predeterminada dice *"Staff will approve each room and item."* La configuración **Event request page** de la página del Portal de miembros (`/mobile/b1-mobile`) le permite reemplazarla:

- **Event request instructions** -- Su propio texto, de hasta 1,000 caracteres, que se muestra en lugar del predeterminado. Úselo para pautas de reserva, cuánta anticipación necesita o las condiciones que los miembros aceptan al solicitar. Déjelo en blanco para conservar la frase predeterminada.

Haga clic en **Save** para aplicar los cambios. Las solicitudes en sí se revisan en [Aprobaciones de calendario](../calendars/approvals.md).

### Mosaicos de la pantalla de inicio {#home-screen-tiles}

Las pestañas que tienen foto (vea **Image** en [Agregar una nueva pestaña](#adding-a-new-tab)) aparecen en la [pantalla de inicio](/docs/b1-church/getting-started/navigating#home) de la app como mosaicos de foto, en una sección con el nombre de su iglesia como encabezado. Esto incluye una pestaña Verse of the Day, si le asigna una foto. Las pestañas con foto también siguen apareciendo en la barra de pestañas.

En los teléfonos, los diseños en cuadrícula y las pestañas con foto dentro de una carpeta muestran la foto completa de 16:9, igual que la vista previa en B1 Admin. Los diseños con desplazamiento usan mosaicos un poco más estrechos, así que se recorta un poco por la izquierda y por la derecha. Las pestañas que se muestran en una lista tienen una pequeña miniatura cuadrada tomada del centro de la foto.

La configuración **Home screen tiles** de la misma página del Portal de miembros (`/mobile/b1-mobile`) controla la disposición de esos mosaicos. Elija un **Layout**:

- **Grid** -- Dos mosaicos por fila (la opción predeterminada). Cuando la cantidad de mosaicos es impar, el primero ocupa todo el ancho.
- **Scrolling row** -- Una fila de mosaicos que los miembros deslizan hacia los lados.
- **Scrolling (automatic)** -- La misma fila deslizable, pero que además se mueve sola, avanzando un mosaico cada cuatro segundos y volviendo al primero después del último. Se pausa cuando un miembro la toca, pasa el cursor sobre ella o entra en ella con el tabulador, y se reanuda unos segundos después. En dispositivos con la opción de reducir movimiento activada, la fila permanece quieta y funciona como **Scrolling row**.
- **List** -- Una lista con una pequeña miniatura de foto junto al nombre de cada pestaña.
- **Grid and list** -- Las tres primeras pestañas con foto en forma de cuadrícula, con el primer mosaico ocupando todo el ancho, y las tres siguientes en una lista debajo con una pequeña miniatura junto a cada nombre. Cuando hay más de tres, el encabezado de la sección muestra un enlace **All** que abre la página **More** de la app, que enumera todas las pestañas.
- **Scrolling (automatic) and list** -- Todas las pestañas con foto en la fila que avanza sola descrita arriba, con las primeras tres también listadas debajo, y el mismo enlace **All** cuando hay más de tres.

En ambos diseños deslizables, cuando hay más mosaicos de los que caben en la pantalla, aparece una fila de puntos debajo de los mosaicos, uno por mosaico, con el punto del mosaico actual relleno. Los miembros pueden tocar un punto para ir directamente a ese mosaico.

Haga clic en **Save** para aplicar los cambios.

### Secciones de la pantalla de inicio {#home-screen-sections}

Los miembros con sesión iniciada siempre ven su propio historial de asistencia y los formularios enviados en la [página Me](/docs/b1-church/getting-started/me-page). Los interruptores **Home screen sections** de la misma página del Portal de miembros (`/mobile/b1-mobile`) pueden mostrarlos también en la pantalla de inicio:

- **Show My Attendance on Home** -- Agrega una sección **My Attendance** con la cantidad de veces que el miembro asistió en los últimos 90 días, sus dos visitas más recientes y un enlace **History** a su lista completa de asistencia.
- **Show My Forms on Home** -- Agrega una sección **My Forms** con los dos envíos de formularios más recientes del miembro y un enlace **All forms**.

Ambas están desactivadas de forma predeterminada. Una sección solo aparece para los miembros que han iniciado sesión y tienen al menos un registro que mostrar.

- **Show News on Home** -- Agrega una sección **News** justo debajo del saludo, que muestra sus cinco publicaciones de [blog](../website/blog.md) más recientes como tarjetas con foto, en una fila que se desplaza sola. Al tocar una tarjeta se abre la publicación completa dentro de la app, y un enlace **All news** enumera sus publicaciones recientes (vea [Noticias](/docs/b1-church/content/news) para la vista del miembro). Una vez activada, **Only these categories** le permite marcar una o más categorías de blog (por ejemplo, *Announcements* y *Events*) para que solo aparezcan publicaciones de esas categorías; elija **All posts** para desmarcarlas y mostrar todo. Las noticias se muestran a todos los que abren la app, con sesión iniciada o no, porque las publicaciones del blog son públicas en su sitio web. Está desactivada de forma predeterminada y solo aparece cuando tiene al menos una publicación publicada.

### Verse of the Day {#verse-of-the-day}

Encienda **Show the Verse of the Day over a picture on Home** para colocar una imagen detrás del versículo en la [pantalla de inicio](/docs/b1-church/getting-started/navigating#home) de la app, con el versículo en blanco encima. La imagen cambia cada día para acompañar al versículo. Está desactivada de forma predeterminada, lo que muestra el versículo como texto sin formato, y solo importa si su app tiene una pestaña Verse of the Day. Si la imagen no puede cargarse, los miembros ven el texto sin formato.

Active **Add church name to shared Verse of the Day images** para colocar el nombre de su iglesia en la parte inferior de la imagen de [Verse of the Day](/docs/b1-church/content/verse-of-the-day) cada vez que alguien la comparta o descargue desde la app o su sitio web. Está desactivada de forma predeterminada.

Haga clic en **Save** para aplicar los cambios.

## Notificaciones push {#push-notifications}

**Mobile > Push Notifications** (`/mobile/notifications`) envía o programa una notificación push a las personas que tienen instalada la app de B1 con las notificaciones activadas. Necesita **Editar contenido** para enviar a todos, o **Editar miembros del grupo** para enviar a un grupo.

1. Haga clic en **Send Notification**.
2. Elija la **Audience**: **Everyone with the app**, o uno de sus grupos. B1 muestra cuántas personas recibirá la notificación y cuántas la tienen desactivada; usted queda excluido de sus propias notificaciones push.
3. Escriba un **Title** (hasta 80 caracteres) y un **Message** (hasta 240 caracteres), y opcionalmente una **Open link or flyer URL** (una dirección `https` o una ruta dentro de la app, como `/groups`) y una **Image URL** (una dirección `https`), los mismos campos que en una [notificación de grupo](../groups/group-members.md#sending-push-notifications-to-group-members). Una vista previa debajo de los campos muestra cómo se leerá la notificación.
4. En **When**, deje **Send now**, o elija **Schedule for later** y seleccione una hora futura en **Send at**.
5. Haga clic en **Send Notification** (o **Schedule Notification**).

La página muestra las notificaciones **Scheduled** (con **Edit**, **Send now** y **Cancel** en cada una; al editar una, puede cambiar su texto, enlaces y hora, pero no su **Audience**, y el botón dice **Save Changes**) y las notificaciones **Recent** con su estado, como *Sent: 12 of 15*, *Cancelled* o *Missed (the send time passed)*. Haga clic en **Remove** para quitar de la lista una notificación terminada, o en **Clear all** para quitar todas las enviadas, fallidas y canceladas. Las horas se muestran en la [zona horaria](./church-settings.md#time-zone) de su iglesia, o en la de su computadora si la iglesia no tiene una configurada. Quién recibe una notificación programada se determina de nuevo en el momento del envío.

Si una notificación se intenta enviar con más de 30 minutos de retraso, B1 la marca como *Missed* y no la envía; si falla tres veces, muestra *Failed* con el error. Quitar una notificación de la lista no la retira de las personas que ya la recibieron. Cuando una push no tiene enlace, al tocarla se abre la lista de notificaciones de la app en el caso de una push para toda la iglesia, o la página del grupo en el caso de una push de grupo. Los miembros que desactivaron **Church Announcements** en sus [preferencias de notificación](../../b1-church/getting-started/notification-preferences.md) no reciben estas notificaciones, ya vayan a todos o a un grupo.

## Dónde aparecen estas pestañas {#where-these-tabs-appear}

Las pestañas que configura aquí se muestran en la **PWA de B1.church** que sus miembros instalan desde cualquier página de `https://yourchurchname.b1.church`. Los cambios que haga en esta página se reflejan la próxima vez que un miembro abra la app.

En un teléfono, la barra de pestañas inferior muestra **Home**, hasta tres de sus pestañas y **More**; en una computadora, el encabezado muestra hasta cinco, según quepan en la ventana. Una pestaña con una **Etiqueta corta de navegación** la usa en ambos lugares. Las pantallas integradas (como Sermons, Giving o Groups) reciben primero sus espacios, y las pestañas **Internal Page** ocupan los espacios que queden libres. Las pestañas **External URL** y **Verse of the Day** nunca ocupan un espacio. Todas las pestañas, incluidas las que no caben, aparecen en la página **More** de la app.

Las pestañas colocadas dentro de una pestaña **Folder** son la excepción: solo aparecen en la pantalla de la propia carpeta, que los miembros abren tocándola. Esa pantalla muestra cada pestaña que tiene imagen como un banner de foto a todo el ancho, y las pestañas sin imagen aparecen listadas debajo. Una carpeta que no contiene pestañas visibles para un miembro se oculta para ese miembro. Vea [Pestañas de carpeta](../../b1-church/getting-started/navigating.md#folder-tabs). Vea [Navegar por B1App](../../b1-church/getting-started/navigating.md) para saber qué ven los miembros.

## Próximos pasos

- [Configuración de la iglesia](./church-settings.md) -- Configure la información de su iglesia y su identidad visual
- [Roles y permisos](./roles-permissions.md) -- Administre el acceso de su equipo
- [Registro de asistencia](../attendance/check-in.md) -- La página **B1 CheckIn**: registro de invitados por código QR, anuncio de registro y tema del quiosco
- [Etiquetas de registro](../attendance/labels.md) -- Diseñe las etiquetas de nombre y los comprobantes de recogida que imprime el quiosco
- [Solicitar eventos y salas](../../b1-church/events/requesting-events.md) -- Lo que ven los miembros en la página Solicitar un evento

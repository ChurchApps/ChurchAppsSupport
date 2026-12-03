---
title: "Horarios de transmisión en vivo y configuración en B1 Admin"
sidebar_label: "Transmisión en vivo"
description: "Programe servicios de transmisión en vivo semanales o únicos, configure el momento del chat y del video anticipado, elija qué se reproduce, conecte un canal de YouTube y solucione problemas de incrustación en B1 Admin."
---

# Transmisión en vivo

<div class="article-intro">

La página de Horarios de transmisión en vivo le permite configurar el calendario de transmisiones de su iglesia y la experiencia de los espectadores alrededor de cada servicio. Configure servicios semanales recurrentes o eventos únicos, elija cuándo se abre y se cierra el chat, inicie el video antes para una cuenta regresiva, y elija qué sermón o URL en vivo se reproduce. Las pestañas que se muestran junto a la transmisión se configuran en la página separada [Configuración de transmisión](./stream-settings.md).

</div>

## Video de capacitación {#training-video}

<YouTube id="tpEY-sEYW6A" title="Configurar la transmisión en vivo en B1" next="Personalizar la aplicación para miembros de su iglesia en B1" nextUrl="/docs/b1-admin/settings/mobile-app" />

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Consulte [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Tenga a mano el ID de su canal de YouTube si planea usar la transmisión en vivo automatizada
- Agregue al menos un [sermón](./managing-sermons.md) o una URL de transmisión en vivo permanente para usarla como fuente de su transmisión

</div>

La transmisión en vivo se administra desde dos páginas de la sección **Sermones** del menú Salto: **Horarios de transmisión en vivo** (**/sermons/times**) para su calendario, y **Configuración** (**/sermons/settings**) para las pestañas de su página de transmisión.

## Administrar servicios {#managing-services}

### Ver sus servicios

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Horarios de transmisión en vivo**.
2. Sus servicios aparecen en una tabla con las columnas **Servicio** (el nombre, con una etiqueta **Semanal** para los servicios recurrentes), **Hora**, **Proveedor** y **Duración**. Las columnas de proveedor y duración son informativas: cada servicio muestra **YouTube Live** y **60 min**, y ninguna se puede cambiar en el formulario; lo que realmente se reproduce lo define el menú desplegable **Sermón** que se describe más abajo.
3. Pase el cursor sobre una fila y haga clic en el icono de editar para cambiar un servicio. Si todavía no tiene ninguno, la página dice "No hay servicios todavía. Agregue uno para programar su transmisión en vivo."

### Agregar un servicio

1. Haga clic en el botón **Agregar servicio** en la parte superior de la página. El formulario **Agregar servicio nuevo** reemplaza la tabla.
2. En **Información básica**, escriba un **Nombre del servicio** (por ejemplo, "Domingo por la mañana"). Los nuevos servicios comienzan como "Domingo por la mañana". El nombre es obligatorio.
3. Establezca la **Hora del servicio**: elija la fecha y la hora en que comienza su servicio. Los nuevos servicios comienzan a las 9:00 AM del próximo domingo, en la zona horaria de su computadora. La hora es obligatoria.
4. Establezca **Se repite semanalmente** en **Sí** (**Semanal**) para servicios semanales regulares, o en **No** (**Único**) para un evento único.

### Configurar el chat y el video {#configuring-chat-and-video-settings}

5. En **Configuración del chat**, establezca **Habilitar chat - Minutos antes** y **Habilitar chat - Minutos después**: cuántos minutos antes y después del servicio debe habilitarse el chat (10 cada uno para un servicio nuevo). Así los visitantes pueden empezar a chatear antes de que comience el servicio y seguir después. La hora junto a cada casilla muestra cuándo se abre y se cierra el chat.
6. En **Configuración de video**, establezca **Iniciar video antes** ("Opcional: para videos de cuenta regresiva o contenido previo al servicio") -- cuántos minutos antes iniciar la transmisión de video (10 para un servicio nuevo). La hora junto a ella muestra cuándo comenzará el video. El chat se abre esos minutos *antes* del inicio anticipado del video, por lo que la hora mostrada junto a la configuración de minutos antes del chat suma ambos números. Por ejemplo, un servicio a las 10:00 con 15 minutos de chat antes y un inicio anticipado de 5 minutos abre el chat a las 9:40.
7. Seleccione qué reproducir en el menú desplegable **Sermón**:
   - **Último sermón** (**Automático**) -- Reproduce automáticamente el sermón de su biblioteca con la **Fecha de publicación** más reciente, así que un servicio semanal siempre muestra el mensaje más nuevo sin editar el servicio.
   - Sus [URL de transmisión en vivo permanentes](#setting-up-your-youtube-live-stream), enumeradas a continuación -- cada una reproduce la transmisión en vivo actual de su canal en YouTube usando su ID de canal. Una nueva se llama **Servicio en vivo actual** a menos que la renombre.
   - Debajo de una línea divisoria, cualquier sermón específico que ya haya guardado.
8. Haga clic en **Guardar** para programar su servicio, o en **Cancelar** para cerrar el formulario. Si falta el nombre o la hora, un cuadro "Por favor corrija los siguientes errores:" enumera lo que hay que corregir.

Para eliminar un servicio, edítelo, haga clic en **Eliminar** y confirme "¿Está seguro de que desea eliminar este servicio?".

:::info
Un servicio recurrente avanza una semana a la vez después de que pasa un servicio, y mantiene la misma hora local cuando comienza o termina el horario de verano. Un servicio único se elimina de la lista automáticamente unas seis horas después de su hora de inicio, así que no hay nada que limpiar después de un evento especial. Puede agregar todos los servicios que necesite; los visitantes ven el próximo horario de servicio programado cuando visitan su página de transmisión.
:::

:::tip
Si el sermón específico al que apunta un servicio se elimina después, el servicio pasa a reproducir el último sermón en lugar de no mostrar nada.
:::

## Configuración de la página de transmisión {#streaming-page-settings}

Las pestañas que aparecen junto a su transmisión en vivo -- las pestañas integradas de **Chat** y **Oración**, y sus propios enlaces de **URL externa** -- se administran en la página **Configuración** de **Sermones**. Consulte [Configuración de transmisión](./stream-settings.md) para agregar, reordenar y eliminar pestañas.

### Previsualizar su transmisión {#previewing-your-stream}

En la página **Horarios de transmisión en vivo**, haga clic en **Ver su transmisión** en la parte superior de la página para abrir su página pública de transmisión (`https://yourchurch.b1.church/stream`) en una nueva pestaña del navegador y ver exactamente cómo se ve para los visitantes, incluidos su logotipo, los horarios de servicio y las pestañas configuradas. Consulte [Transmisión en vivo (miembros)](../../b1-church/content/live-streaming.md) para el lado del espectador.

## Configurar su transmisión en vivo de YouTube {#setting-up-your-youtube-live-stream}

Para conectar su canal de YouTube para la transmisión en vivo automática:

1. Vaya a **Sermones** y haga clic en **Agregar sermón**, y luego seleccione **Agregar URL de transmisión en vivo permanente**. Se abre el formulario **Editar URL de transmisión en vivo permanente**.
2. El **Proveedor de video** tiene como predeterminado **Transmisión en vivo actual de YouTube**. Escriba su **ID del canal de YouTube** (no la URL de su canal; haga clic en **Obtener el ID de su canal** para obtener ayuda).
3. El título comienza como **Servicio en vivo actual**. Cámbielo si lo desea, agregue una descripción y luego haga clic en **Guardar**. Las URL de transmisión en vivo permanentes no tienen lista de reproducción ni fecha de publicación, y se excluyen de su feed de podcast porque apuntan a un reproductor en vivo en lugar de a un archivo multimedia.
4. En **Horarios de transmisión en vivo**, cree un servicio y seleccione su URL de transmisión en vivo permanente en el menú desplegable **Sermón**.

:::tip
Para encontrar el ID de su canal de YouTube, vaya a YouTube Studio, abra **Configuración > Canal > Configuración avanzada** y copie el valor del **ID del canal** (comienza con `UC`).
:::

## Personalizar colores y logotipo {#customizing-colors-and-logo}

Su página de transmisión en vivo usa la configuración de [Apariencia](../website/appearance.md) de su sitio web:

- El **color de acento claro** con texto oscuro se usa para el encabezado.
- El **color de acento oscuro** con texto claro se usa para la barra lateral.
- Su **Logotipo para fondo claro** aparece en la página de transmisión. Use una imagen con fondo transparente y una relación de aspecto de 4:1.

Para cambiar estos elementos, vaya a **Sitio web** y luego a **Apariencia**, y actualice su [Paleta de colores](../website/appearance.md#color-palette) y la configuración del [Logotipo](../website/appearance.md#logo-and-branding).

## Agregar anfitriones de transmisión {#adding-streaming-hosts}

Para dar acceso a los miembros del equipo al chat exclusivo para anfitriones junto con el chat público:

1. En el menú Salto, elija **Configuración > Roles**.
2. Haga clic en **Agregar rol** y seleccione **Agregar rol personalizado**.
3. Nombre el rol "Anfitrión de transmisión" y haga clic en **Guardar**.
4. Haga clic en el nuevo rol, luego busque personas en su lista de miembros y agréguelas (consulte [Agregar usuarios a un rol](../settings/roles-permissions.md#adding-users-to-a-role)).
5. Desplácese hasta **Editar permisos**, expanda la sección **Contenido** y marque **Chat de anfitriones**.

Cuando los anfitriones inicien sesión en la página de transmisión en vivo, aparecerá una pestaña privada de **Chat de anfitriones** junto al chat público, para conversaciones solo del personal durante la transmisión. El rol predefinido **Administrador de contenido** ya incluye **Chat de anfitriones** junto con **Editar servicios** y **Editar contenido**.

:::info
Para más detalles sobre la creación de roles y la administración de permisos, consulte [Roles y permisos](../settings/roles-permissions.md).
:::

## Solución de problemas {#troubleshooting}

Si su transmisión automatizada de YouTube no se muestra correctamente al usar la opción "Transmisión en vivo actual de YouTube" con su ID de canal, pruebe lo siguiente:

**Síntomas:**
- La incrustación de la transmisión muestra "Video no disponible"
- La página carga pero no aparece ningún video
- Las incrustaciones directas de YouTube funcionan, pero la transmisión automatizada del canal no

**Solución:**
Revise su canal de YouTube en busca de transmisiones en vivo antiguas o programadas próximas, y elimínelas:

1. Vaya a su YouTube Studio.
2. Navegue a **Contenido** y luego a **En vivo**.
3. Busque transmisiones en vivo programadas antiguas o transmisiones programadas próximas.
4. Elimine estas entradas de transmisiones en vivo antiguas o programadas.
5. Pruebe de nuevo su página de transmisión en vivo.

:::warning
La incrustación automatizada de la transmisión en vivo del canal de YouTube puede bloquearse cuando hay varias entradas de transmisiones en vivo programadas o pasadas en su canal. Eliminarlas permite que YouTube identifique y sirva correctamente su transmisión en vivo actual.
:::

**Requisitos adicionales:**
- Su transmisión en vivo debe estar configurada como **Pública** (no como No listada ni Privada).
- La incrustación debe estar permitida en la configuración de transmisión de YouTube.
- Asegúrese de usar el proveedor **Transmisión en vivo actual de YouTube** (con ID de canal), y no el proveedor **YouTube** (con ID de video).

## Artículos relacionados

- [Configuración de transmisión](./stream-settings.md) -- Elija las pestañas que se muestran junto a su transmisión
- [Administrar sermones](./managing-sermons.md) -- Agregue sermones a su biblioteca
- [Listas de reproducción](./playlists.md) -- Organice los sermones en series
- [Transmisión en vivo (miembros)](../../b1-church/content/live-streaming.md) -- Lo que ven los espectadores

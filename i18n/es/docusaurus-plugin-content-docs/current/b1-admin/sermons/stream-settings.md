---
title: "Configuración de transmisión"
description: "Elija las pestañas de contenido que se muestran junto a su transmisión en vivo en B1 Admin: las pestañas integradas de Chat y Oración, y las pestañas de URL externa, con iconos, orden y eliminación."
---

# Configuración de transmisión

<div class="article-intro">

La página de Configuración de transmisión controla las **Pestañas de contenido** que aparecen junto al video en la página de transmisión en vivo de su iglesia. Úsela para activar las pestañas integradas de **Chat** y **Oración**, y para agregar pestañas de **URL externa** que dirigen a los espectadores a un boletín, notas del sermón, una página de donaciones o cualquier otro enlace. Las pestañas aparecen a los espectadores en el orden que establezca aquí.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Consulte [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Tenga listas las direcciones web de cualquier enlace que quiera mostrar junto a la transmisión.

</div>

## Abrir la configuración de transmisión

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Configuración**. También puede ir directamente a **/sermons/settings**.
2. La página se titula **Configuración de transmisión** ("Elija las pestañas que se muestran junto a su transmisión en vivo") y contiene un cuadro, **Pestañas de contenido**, que enumera sus pestañas en el orden en que las ven los espectadores. Cada fila muestra el icono de la pestaña y su **Texto de la pestaña**; el nombre de una pestaña de URL externa es un enlace que abre su dirección en una nueva pestaña del navegador para que pueda comprobarla.
3. Pase el cursor sobre una fila para mostrar sus botones **Subir**, **Bajar** y **Editar**.

Si todavía no ha agregado pestañas, la lista está vacía y la página de transmisión muestra solo el video y los horarios de servicio.

## Tipos de pestaña

Cada pestaña tiene un **Tipo de enlace**:

- **URL externa** -- Abre una dirección web que usted escribe. El cuadro de diálogo explica "La URL externa se abrirá en una pestaña nueva", para que los espectadores mantengan la transmisión abierta mientras miran el enlace. Es el valor predeterminado de una pestaña nueva.
- **Chat** -- El chat en vivo integrado. El chat se abre y se cierra alrededor de cada servicio según la configuración **Habilitar chat - Minutos antes** y **Habilitar chat - Minutos después** del servicio en [Horarios de transmisión en vivo](./live-streaming.md#configuring-chat-and-video-settings). Los anfitriones con el permiso **Chat de anfitriones** también obtienen una pestaña privada de **Chat de anfitriones**; consulte [Agregar anfitriones de transmisión](./live-streaming.md#adding-streaming-hosts).
- **Oración** -- La función integrada de solicitudes de oración.

Las pestañas de Chat y Oración no necesitan una URL; cualquier dirección escrita para ellas se borra al guardar.

## Agregar una pestaña

1. En el cuadro **Pestañas de contenido**, haga clic en **Agregar**. Se abre el cuadro de diálogo **Crear nueva pestaña** ("Configure los ajustes de la pestaña de la barra lateral de transmisión").
2. En **Visualización de la pestaña**, escriba la etiqueta que verán los espectadores en **Texto de la pestaña** (por ejemplo, "Boletín" o "Chat"). Haga clic en el cuadro **Icono** para abrir el selector de iconos y elija uno; una pestaña nueva empieza con el icono de enlace.
3. En **Configuración del enlace**, elija el **Tipo de enlace**: **URL externa**, **Chat** o **Oración**.
4. Para una pestaña de **URL externa**, escriba la dirección completa (como `https://example.com`) en el cuadro **URL externa** que aparece.
5. Haga clic en **Guardar pestaña**. El botón dice **Guardando...** mientras se almacena la pestaña; luego el cuadro de diálogo se cierra y la nueva pestaña aparece al final de la lista.

Si deja vacío el **Texto de la pestaña**, el cuadro de diálogo muestra "Por favor escriba un texto válido"; una pestaña de URL externa sin dirección muestra "Escriba una URL válida". Haga clic en **Cancelar** (o en el botón de cierre de la esquina) para salir sin guardar.

:::tip
Dé a cada pestaña una etiqueta corta y clara. En pantallas estrechas, la barra lateral de la transmisión tiene poco espacio, así que una o dos palabras ("Notas", "Dar", "Chat") funcionan mejor.
:::

## Editar una pestaña

1. Pase el cursor sobre la pestaña y haga clic en **Editar** (el lápiz). Se abre el cuadro de diálogo **Editar pestaña** con la configuración actual de la pestaña.
2. Cambie el **Texto de la pestaña**, el **Icono**, el **Tipo de enlace** o la **URL externa** según sea necesario.
3. Haga clic en **Guardar pestaña**.

## Reordenar pestañas

Las pestañas se muestran a los espectadores en el orden en que aparecen en la lista. Pase el cursor sobre una pestaña y haga clic en **Subir** o **Bajar** para cambiar su posición. El nuevo orden se guarda de inmediato; no hay un botón Guardar aparte. La primera pestaña no tiene la flecha **Subir** y la última no tiene la flecha **Bajar**.

## Eliminar una pestaña

1. Pase el cursor sobre la pestaña y haga clic en **Editar**.
2. Haga clic en **Eliminar** en la esquina inferior izquierda del cuadro de diálogo. La ventana **Eliminar pestaña** pregunta "¿Está seguro de que desea eliminar esta pestaña? Esta acción no se puede deshacer."
3. Haga clic en **Eliminar** para confirmar (el botón dice **Eliminando...** mientras trabaja), o en **Cancelar** para conservar la pestaña.

:::info
Eliminar una pestaña de Chat u Oración solo la quita de la barra lateral; no borra el historial del chat ni cambia la configuración de chat de ningún servicio. Puede volver a agregar la pestaña en cualquier momento.
:::

## Comprobar el resultado

Abra **Horarios de transmisión en vivo** y haga clic en **Ver su transmisión** para abrir su página pública de transmisión (`https://yourchurch.b1.church/stream`) en una nueva pestaña del navegador. Sus pestañas aparecen junto al reproductor en el orden que estableció. La pantalla **Stream** de la aplicación para miembros enumera las mismas pestañas debajo del reproductor. Consulte [Transmisión en vivo (miembros)](../../b1-church/content/live-streaming.md) para ver lo que ven los espectadores.

## Artículos relacionados

- [Transmisión en vivo](./live-streaming.md): programe servicios y configure los horarios de chat e inicio anticipado
- [Administrar sermones](./managing-sermons.md): agregue los sermones y las URL de transmisión en vivo permanentes que reproducen sus servicios
- [Apariencia](../website/appearance.md): los colores y el logotipo que usa su página de transmisión
- [Roles y permisos](../settings/roles-permissions.md): otorgue **Editar servicios** y **Chat de anfitriones**

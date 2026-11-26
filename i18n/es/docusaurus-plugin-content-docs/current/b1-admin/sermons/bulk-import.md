---
title: "Importación masiva"
description: "Importe videos de sermones en masa desde un canal de YouTube o Vimeo, o episodios de podcast desde un feed RSS, a B1 Admin, y luego organícelos en una lista de reproducción."
---

# Importación masiva

<div class="article-intro">

La página de Importación masiva le permite llenar rápidamente su biblioteca de sermones importando videos de un canal de YouTube o Vimeo, o episodios de un feed RSS de podcast. Es la forma más rápida de incorporar el contenido de sermones que ya tiene, en lugar de agregar cada sermón uno por uno.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Consulte [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Cree al menos una [lista de reproducción](./playlists.md) en la que importar sus sermones; sin ella, la importación no se ejecuta
- Tenga a mano el ID de su canal de YouTube, el nombre de su canal de Vimeo o la dirección de su feed de podcast

</div>

## Elegir su origen {#choosing-your-source}

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Sermones**. Haga clic en **Agregar sermón** y elija **Importación masiva** en el menú. La página se abre en **/sermons/bulk**.
2. En **Elegir origen de importación** verá tres opciones:
   - **YouTube** -- "Importe videos de su canal o listas de reproducción de YouTube"
   - **Vimeo** -- "Importe videos de su cuenta o showcases de Vimeo"
   - **Feed RSS de podcast** -- Importar episodios de un feed de podcast como sermones de audio
3. Haga clic en la opción de la plataforma donde están alojados sus sermones (o haga clic en **Importar desde YouTube**, **Importar desde Vimeo** o **Importar desde feed de podcast** debajo de su descripción). Haga clic en **Atrás** en la parte superior de la página para volver a la elección de origen.

:::tip
Puede volver y cambiar de origen en cualquier momento si tiene videos en más de una plataforma.
:::

## Antes de importar {#before-you-import}

Antes de importar videos, necesita al menos una lista de reproducción en la que organizarlos. Si todavía no ha creado ninguna:

1. Vuelva a la página **Sermones** y busque el panel **Listas de reproducción**.
2. Haga clic en **Crear primera lista de reproducción** y complete el título, la descripción, la fecha de publicación y la miniatura.
3. Haga clic en **Guardar** y luego regrese a la Importación masiva haciendo clic en **Agregar sermón** y eligiendo **Importación masiva**.

Consulte [Listas de reproducción](./playlists.md) para obtener instrucciones detalladas sobre cómo crear y administrar listas de reproducción.

## Importar desde YouTube {#importing-from-youtube}

1. Elija **YouTube** e introduzca su **ID del canal de YouTube**: el ID que empieza con `UC`, como `UCfiDl90gAfZMkgbeCqX1WiA`. No es el nombre, el identificador (handle) ni la URL de su canal. En YouTube Studio, abra **Configuración > Canal > Configuración avanzada** y copie el **ID del canal**.
2. Haga clic en **Obtener** (dirá **Obteniendo...** mientras trabaja). B1 lee los videos del canal, del más reciente al más antiguo, hasta los 250 más recientes. Si los videos no se pueden cargar o el canal no tiene ninguno, aparecerá "No se pudieron cargar los videos. Verifique el ID del canal e inténtelo de nuevo." o "No se encontraron videos para este canal."
3. Una tabla enumera los videos con una casilla **Importar** y el **Título** de cada uno. Marque la casilla junto a cada video que desee importar.
4. Elija una lista de reproducción en el menú desplegable **Importar a la lista de reproducción**.
5. Haga clic en **Importar**. Al terminar, volverá a la elección de origen y los sermones aparecerán en su biblioteca.

Cada video importado se convierte en un sermón con su título, descripción, fecha de publicación y miniatura, enlazado a YouTube por su ID de video. Los caracteres especiales en los títulos y descripciones, como `&`, apóstrofes y comillas, se importan tal como están escritos, y no como códigos como `&amp;`.

:::note
La importación de YouTube no incorpora la duración de cada video, así que estos sermones no tienen **Duración total del sermón** hasta que los abra y la configure. Use **Obtener** en el formulario **Editar sermón** del sermón para completarla, o escríbala.
:::

## Importar desde Vimeo {#importing-from-vimeo}

1. Elija **Vimeo** e introduzca su **ID del canal de Vimeo**. La importación lee un *canal* de Vimeo: introduzca la última parte de la dirección del canal; por ejemplo, para `vimeo.com/channels/staffpicks` escriba `staffpicks`. Los videos que solo están en su cuenta o en un showcase, y no en un canal, no se encuentran; agréguelos primero a un canal en Vimeo.
2. Haga clic en **Obtener**. B1 lee todas las páginas del canal, del más reciente al más antiguo. Si el canal no se puede cargar o no tiene videos, un mensaje lo indicará.
3. Marque los videos que desee bajo **Importar**, elija una lista de reproducción en **Importar a la lista de reproducción** y haga clic en **Importar**.

Cada video importado se convierte en un sermón con su título, descripción, fecha de publicación, miniatura y duración, enlazado a Vimeo por su ID de video.

## Qué esperar después de importar videos {#what-to-expect-after-a-video-import}

Si hace clic en **Importar** sin elegir una lista de reproducción, aparece "Seleccione una lista de reproducción"; sin videos marcados, aparece "Marque al menos un video para importar." Haga clic en **Cancelar** para salir sin importar.

Las importaciones de YouTube y Vimeo no comprueban si un video ya está en su biblioteca. Ejecutar la misma importación dos veces crea una segunda copia de cada video que marque, así que en una repetición marque solo los videos nuevos, o elimine las copias extra después con [Eliminar seleccionados](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
La importación masiva es ideal para empezar cuando está migrando desde otra plataforma. Para agregar sermones individuales en el futuro, use la página [Administrar sermones](./managing-sermons.md).
:::

## Importar episodios de podcast {#importing-podcast-episodes}

Si sus sermones se publican como podcast (Spotify for Podcasters / Anchor, Buzzsprout, Podbean, etc.), puede incorporar los episodios como sermones de audio.

1. Elija **Feed RSS de podcast** y pegue la dirección de su feed en **URL del feed de podcast**. Dónde encontrarla:
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**. La dirección tiene este formato: `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- el enlace **RSS Feed** en el panel de su podcast.
   - La mayoría de los demás proveedores muestran la dirección del feed RSS en la configuración o en la página de distribución del podcast.
2. Haga clic en **Obtener**. El nombre y la imagen del podcast aparecen encima de una tabla de sus episodios (**Importar**, **Título**, **Fecha de publicación**), hasta los 200 más recientes. Si el feed no se puede cargar, no es un feed RSS de podcast o supera los 5 MB, aparece "No se pudo cargar el feed. Verifique la dirección e inténtelo de nuevo."; si los episodios del feed no tienen archivos de medios, aparece "No se encontraron episodios en este feed."
3. Los episodios nuevos se marcan automáticamente. Los episodios cuyo archivo de audio ya está en un sermón de su biblioteca se marcan como **Ya importado** y no se pueden seleccionar, así que nada se agrega dos veces.
4. Desmarque los episodios que no desee, elija una lista de reproducción en **Importar a la lista de reproducción** y haga clic en **Importar**. Sin lista de reproducción verá "Seleccione una lista de reproducción"; sin nada marcado, "Marque al menos un episodio para importar."

Cada episodio se convierte en un sermón de audio: su título, descripción, fecha de publicación, imagen (la imagen propia del episodio, o la del programa) y duración se copian, y el archivo de medios del episodio pasa a ser la **URL del archivo de audio** del sermón. El sermón no tiene proveedor de video. Los miembros ven **Escuchar** y **Descargar audio** en estos sermones en la app de B1, y se incluyen en su propio [feed de podcast](./podcast-feed.md).

Importar es una copia única, no un enlace en vivo al feed. Cuando publique episodios nuevos, regrese y vuelva a ejecutar la importación con la misma dirección del feed; solo se marcarán los episodios nuevos.

:::note
La importación toma el archivo de medios adjunto de cada episodio como audio del sermón y no lo convierte. Si los episodios de su podcast son archivos de video, es mejor agregar esos mensajes a través de YouTube, Vimeo o [Administrar sermones](./managing-sermons.md) para que se reproduzcan en el reproductor de video.
:::

:::tip
¿Quiere una lista en su sitio web o aplicación que siempre refleje su podcast sin volver a importar? Agregue el elemento **Podcast** a una página en el [editor de páginas del sitio web](../website/page-editor.md) y luego agregue esa página como una pestaña **Página** en su [aplicación móvil](../settings/mobile-app.md).
:::

## Artículos relacionados {#related-articles}

- [Administrar sermones](./managing-sermons.md) -- Edite los detalles de los sermones importados
- [Listas de reproducción](./playlists.md) -- Cree y administre series de sermones
- [Feed de podcast](./podcast-feed.md) -- Publique sus sermones como podcast
- [Transmisión en vivo](./live-streaming.md) -- Configure la transmisión en vivo de sus servicios

---
title: "Administrar sermones"
description: "Administre su biblioteca de sermones en B1 Admin: agregue sermones desde YouTube, Vimeo o Facebook, obtenga sus detalles, programe fechas de publicación, adjunte audio para podcast y mueva o elimine sermones en lote."
---

# Administrar sermones

<div class="article-intro">

La página de Sermones muestra toda su biblioteca de sermones. Desde aquí puede agregar sermones nuevos, editar las entradas existentes, organizar su contenido por lista de reproducción y copiar la dirección de su feed de podcast. Cada sermón puede enlazar a video alojado en YouTube, Vimeo, Facebook o una URL de incrustación personalizada, y puede llevar un archivo de audio para su podcast.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Consulte [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Cree al menos una [lista de reproducción](./playlists.md) para organizar sus sermones
- Tenga a mano los IDs o las URL de sus videos de YouTube, Vimeo o Facebook

</div>

## Ver su biblioteca de sermones {#viewing-your-sermon-library}

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Sermones**. La página también está disponible en **/sermons**.
2. La página de Sermones muestra sus entradas en una tabla, con la **Lista de reproducción** (o **Sin lista de reproducción**), el título (**Sermón**) y la **Fecha de publicación** de cada sermón, del más reciente al más antiguo, junto con un recuento como "11 de 11 sermones". Escriba en el cuadro **Buscar sermones por título o lista de reproducción...** para filtrar la lista; el recuento se actualiza para mostrar cuántos coinciden, y aparece "No se encontraron sermones" cuando ninguno coincide. Sus listas de reproducción aparecen en un panel **Listas de reproducción** junto a la tabla (encima de ella en un teléfono), y el panel **Feed de podcast** está debajo. Haga clic en el nombre de una lista de reproducción para mostrar solo sus sermones: la lista queda resaltada, aparece un chip con su nombre junto al recuento, y el cuadro de búsqueda entonces busca dentro de esa lista. Haga clic de nuevo en la lista, o en la **×** del chip, para mostrar todos los sermones. Cambiar el filtro borra los sermones que hubiera marcado.
3. Pase el cursor sobre una fila de sermón y haga clic en **Editar** para ver o editar sus detalles.

Cuando su biblioteca está vacía, la tabla muestra "Todavía no hay sermones" con un botón **Agregar primer sermón** que abre el mismo formulario que **Agregar sermón**.

## Agregar un sermón {#adding-a-sermon}

1. Haga clic en el botón **Agregar sermón** en la esquina superior derecha y seleccione **Agregar sermón** en el menú desplegable. Se abre un formulario **Editar sermón** encima de la lista, con el título **Nuevo sermón**, **YouTube** como proveedor y una duración de 90 minutos ya completada.
2. Seleccione una **Lista de reproducción** para asignarle el sermón (o déjela en **Ninguna**).
3. Elija su **Proveedor de video**: **YouTube**, **Vimeo**, **Facebook** o **URL de incrustación personalizada**. Recomendamos YouTube porque funciona mejor con el sistema B1.
4. Escriba el **ID de YouTube**, el **ID de Vimeo**, el **ID del sermón** (Facebook) o la **URL de incrustación del sermón** del video. En YouTube, Vimeo y Facebook puede pegar el enlace completo del video y B1 guarda solo el ID:
   - YouTube: los enlaces `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...` y los enlaces de YouTube Studio `studio.youtube.com/video/.../edit` funcionan. El ID es la cadena de caracteres que aparece después de `v=`.
   - Vimeo: `vimeo.com/123456789` o `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL de incrustación personalizada** acepta la dirección completa de un reproductor incrustable y la usa tal cual.
5. En YouTube y Vimeo, haga clic en **Obtener** junto al cuadro del ID para importar automáticamente los detalles del sermón: el título, la descripción, la fecha de publicación, la duración y la miniatura. Si no se pueden cargar los detalles, aparece "No se pudieron obtener los detalles de ese video. Revise el ID o complételos usted mismo." Los sermones de Facebook y las URL personalizadas no tienen botón **Obtener**; complete los detalles usted mismo.
6. Haga los cambios que desee (consulte [Detalles del sermón](#sermon-details)) y haga clic en **Guardar**. El formulario se cierra y el sermón aparece en la lista.

:::tip
También puede agregar una URL de transmisión en vivo permanente seleccionando **Agregar URL de transmisión en vivo permanente** en el menú desplegable **Agregar sermón**. Esto crea una conexión persistente con la transmisión en vivo de su canal de YouTube usando su ID de canal. Consulte [Configurar su transmisión en vivo de YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Editar un sermón {#editing-a-sermon}

1. Haga clic en **Editar** en cualquier fila de sermón de su biblioteca para abrir sus detalles encima de la lista. Las URL de transmisión en vivo permanentes abren en cambio un formulario **Editar URL de transmisión en vivo permanente**, que no tiene lista de reproducción ni fecha de publicación.
2. Actualice el título, la fecha, la descripción, la miniatura, la duración, los enlaces multimedia o el archivo de audio según sea necesario.
3. Haga clic en **Guardar** para aplicar los cambios, o en **Cancelar** para cerrar el formulario.

Para eliminar un sermón, ábralo, haga clic en **Eliminar** y confirme "¿Está seguro de que desea eliminar este sermón?".

### Agregar un sermón a otra lista de reproducción {#adding-a-sermon-to-another-playlist}

Para incluir el mismo sermón en una segunda lista de reproducción (por ejemplo, un sermón que pertenece tanto a una serie como a una colección de "Lo mejor"), abra el sermón, haga clic en **Agregar a otra lista de reproducción**, elija la lista en el menú desplegable que aparece (la lista de reproducción actual del sermón no se ofrece) y haga clic en **Agregar**. Esto guarda una copia del sermón en esa lista, de modo que los cambios posteriores en una copia no modifican la otra.

## Eliminar varios sermones a la vez {#deleting-several-sermons-at-once}

Para limpiar su biblioteca de una sola vez, por ejemplo, después de una importación masiva que trajo videos que no desea, seleccione los sermones y elimínelos juntos:

1. Marque la casilla al inicio de cada fila de sermón que quiera quitar. Para seleccionar todos los sermones de la lista, marque la casilla de la fila de encabezado. Si antes escribió en el cuadro de búsqueda, solo se seleccionan los sermones que muestra la búsqueda.
2. Haga clic en **Eliminar seleccionados** encima de la tabla. El botón muestra cuántos sermones están seleccionados, por ejemplo **Eliminar seleccionados (3)**.
3. En la ventana **Eliminar sermones seleccionados**, revise el número y haga clic en **Eliminar** para confirmar, o en **Cancelar** para conservarlos.

Una selección puede combinar sermones de distintas listas de reproducción y sermones **Sin lista de reproducción**. Cambiar el texto de búsqueda borra la selección. Mientras tenga un sermón o una lista de reproducción abiertos para editar, las casillas están desactivadas.

Si algunos sermones no se pueden eliminar, aparece "No se pudieron eliminar algunos sermones. Inténtelo de nuevo." y esos sermones permanecen seleccionados, de modo que puede hacer clic en **Eliminar seleccionados** otra vez para reintentar.

:::warning
Eliminar sermones no se puede deshacer. Las URL de transmisión en vivo permanentes no tienen casilla y no se pueden eliminar en lote; ábralas con **Editar** para quitarlas.
:::

## Mover varios sermones a una lista de reproducción {#moving-several-sermons-to-a-playlist}

Para reorganizar su biblioteca de una sola vez, por ejemplo, después de una importación masiva o cuando divide una serie larga en dos, seleccione los sermones y muévalos juntos:

1. Marque la casilla al inicio de cada fila de sermón que quiera mover, o marque la casilla de la fila de encabezado para seleccionar todos los sermones de la lista. Para trabajar con los sermones de una sola lista de reproducción, escriba primero su nombre en el cuadro de búsqueda; la lista mostrará solo los sermones de esa lista.
2. Haga clic en **Mover a lista de reproducción** encima de la tabla. El botón muestra cuántos sermones están seleccionados, por ejemplo **Mover a lista de reproducción (3)**.
3. Elija una lista de reproducción del menú. Para sacar los sermones de su lista de reproducción, elija **Sin lista de reproducción**.

Un mensaje como "Se movieron 3 sermones a Servicios de Pascua" confirma el traslado, la columna **Lista de reproducción** se actualiza y la selección se borra. Si el traslado falla, aparece "No se pudieron mover algunos sermones. Inténtelo de nuevo." y los sermones permanecen seleccionados para que pueda intentarlo otra vez. Las URL de transmisión en vivo permanentes no tienen casilla y no pueden moverse de esta forma.

## Detalles del sermón {#sermon-details}

Cada entrada de sermón puede incluir:

- **Lista de reproducción** -- La serie a la que pertenece el sermón, o **Ninguna**. Un sermón conserva su lugar en la biblioteca si más adelante elimina su lista de reproducción; entonces muestra **Sin lista de reproducción**.
- **Proveedor de video** y ID del video -- Dónde está alojado el video del sermón: YouTube, Vimeo, Facebook o una URL de incrustación personalizada.
- **Fecha de publicación** -- Controla cuándo es visible el sermón. Un sermón cuya fecha de publicación es hoy o anterior (o que no tiene fecha) aparece de inmediato en su sitio web, en la app de miembros y en el feed de podcast; un sermón con una fecha de publicación futura permanece oculto en todas partes excepto en B1 Admin hasta que llegue esa fecha, que es la forma de programar un sermón con anticipación. Los sermones sin fecha muestran **Sin programar** en la lista y se ordenan al final.
- **Duración total del sermón** -- La duración del sermón, introducida en **Minutos** y **Segundos**. **Obtener** la completa para videos de YouTube y Vimeo; los sermones traídos con una importación masiva de YouTube no tienen duración hasta que usted la establezca. La app de miembros muestra la duración junto al sermón, y las apps de podcast la usan como duración del episodio.
- **Miniatura** -- Una imagen de vista previa que se muestra en su biblioteca de sermones, en su sitio web y en la app. Haga clic en la imagen para recortarla o reemplazarla; el editor mantiene una forma 16:9 y guarda una imagen de 640x360. Un sermón sin miniatura usa la miniatura de su lista de reproducción.
- **Título** -- El nombre del sermón que se muestra a los visitantes.
- **Descripción** -- Un resumen del contenido del sermón.
- **URL del archivo de audio (para podcast)** -- Un enlace directo a **un solo** archivo MP3 o M4A de este sermón. Este no es el lugar para la dirección del feed de un podcast; un feed pegado aquí no se reproducirá. Para incorporar todo un podcast, use [Importación masiva](./bulk-import.md#importing-podcast-episodes). Puede pegar una URL o, una vez guardado el sermón, hacer clic en **Subir audio** para subir un archivo MP3 o M4A (de hasta 25 MB) y completar el cuadro automáticamente, y luego hacer clic en **Guardar**. Los sermones con este campo (o con un enlace directo a un archivo de video) configurado se incluyen en su [feed de podcast](./podcast-feed.md), y los miembros ven **Escuchar** y **Descargar audio** en ellos en la app.

## Enlazar al sermón más reciente {#linking-to-the-latest-sermon}

Su sitio web de la iglesia tiene un enlace que siempre abre su sermón más reciente: `/sermons/latest` (por ejemplo, `https://yourchurch.b1.church/sermons/latest`). Lleva al sermón público con la **Fecha de publicación** más reciente, así que puede colocarlo una vez en un menú de navegación, un boletín o una firma de correo electrónico y nunca actualizarlo. Si no hay sermones, abre la página de Sermones. Consulte [Sermones](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) para ver lo que ven los visitantes.

## Su feed de podcast {#your-podcast-feed}

Una vez que al menos un sermón tenga un archivo de audio o video adjunto, B1 Admin genera automáticamente un feed RSS de podcast para su iglesia; no hay nada que activar. Lo encontrará en el panel **Feed de podcast** junto a la lista de sermones (debajo del panel **Listas de reproducción**): haga clic en el icono de copiar para copiar la URL del feed y luego envíe esa URL a Apple Podcasts, Spotify o cualquier otro directorio de podcasts. Para saber qué contiene el feed, de dónde salen su título y su arte, y cómo enviarlo, consulte [Feed de podcast](./podcast-feed.md).

:::info
Los sermones que solo enlazan a un reproductor incrustado (como un ID de video de YouTube o Vimeo) no aparecerán en el feed de podcast, porque las aplicaciones de podcast necesitan un archivo multimedia directo y descargable. Agregue una **URL del archivo de audio** para incluir un sermón.
:::

## Programar un sermón para la transmisión en vivo {#scheduling-a-sermon-for-live-stream}

Después de agregar un sermón, puede hacer que se reproduzca en su página de transmisión en vivo en una hora de servicio:

1. En el menú Salto, elija **Sermones > Horarios de transmisión en vivo**.
2. Agregue o edite un servicio y, en **Configuración de video**, seleccione su sermón en el menú desplegable **Sermón**. Déjelo en **Último sermón** para reproducir siempre el sermón con la **Fecha de publicación** más reciente.
3. El sermón se reproduce a la hora programada del servicio (o antes, si está configurado **Iniciar video antes**). Consulte [Transmisión en vivo](./live-streaming.md).

:::info
Para importar varios sermones a la vez en lugar de agregarlos uno por uno, use la herramienta [Importación masiva](./bulk-import.md) para extraer videos directamente de su canal de YouTube o Vimeo, o episodios de un feed de podcast.
:::

## Artículos relacionados {#related-articles}

- [Listas de reproducción](./playlists.md) -- Organice los sermones en series
- [Feed de podcast](./podcast-feed.md) -- Publique sus sermones como podcast
- [Transmisión en vivo](./live-streaming.md) -- Configure su calendario de transmisión
- [Importación masiva](./bulk-import.md) -- Importe varios sermones a la vez
- [Sermones (miembros)](../../b1-church/content/sermons.md) -- Cómo los miembros ven y escuchan

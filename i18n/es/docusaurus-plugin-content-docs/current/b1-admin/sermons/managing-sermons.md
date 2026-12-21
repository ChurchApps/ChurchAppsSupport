---
title: "Gestionar sermones"
description: "Gestione su biblioteca de sermones en B1 Admin: agregue sermones desde YouTube, Vimeo o Facebook, obtenga sus detalles, programe fechas de publicación, adjunte audio de podcast, y mueva o elimine sermones en lote."
---

# Gestionar sermones

<div class="article-intro">

La página de Sermones muestra toda su biblioteca de sermones. Desde aquí puede agregar nuevos sermones, editar los existentes, organizar su contenido por lista de reproducción y copiar la dirección de su feed de podcast. Cada sermón puede enlazar a un video alojado en YouTube, Vimeo o Facebook (o a una URL de inserción personalizada) y tener un archivo de audio para su podcast.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Vea [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Cree al menos una [lista de reproducción](./playlists.md) para organizar sus sermones
- Tenga listos los IDs o URLs de sus videos de YouTube, Vimeo o Facebook

</div>

## Ver su biblioteca de sermones

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Sermones**. La página también está disponible en **/sermons**.
2. La página de Sermones muestra sus sermones en una tabla con la **Lista de reproducción** de cada sermón (o **Sin lista de reproducción**), el título (**Sermón**) y la **Fecha de publicación**, del más reciente al más antiguo, con un conteo como "11 de 11 sermones". Escriba en el cuadro **Buscar sermones por título o lista de reproducción...** para filtrar la lista; el conteo se actualiza para mostrar cuántos coinciden, y aparece "No se encontraron sermones" cuando no hay ninguno. Sus listas de reproducción aparecen en un panel **Listas de reproducción** junto a la tabla (encima de ella en un teléfono), con el panel **Feed de podcast** debajo. Haga clic en el nombre de una lista de reproducción para mostrar solo sus sermones: la lista queda resaltada, aparece una etiqueta con su nombre junto al conteo, y el cuadro de búsqueda busca dentro de esa lista. Haga clic de nuevo en la lista de reproducción, o en la **×** de la etiqueta, para mostrar todos los sermones. Cambiar el filtro quita cualquier sermón que hubiera marcado.
3. Pase el cursor sobre una fila de sermón y haga clic en **Editar** para ver o editar sus detalles.

Cuando su biblioteca está vacía, la tabla muestra "Aún no hay sermones" con un botón **Agregar primer sermón** que abre el mismo formulario que **Agregar sermón**.

## Agregar un sermón

1. Haga clic en el botón **Agregar sermón** en la esquina superior derecha y seleccione **Agregar sermón** en el menú desplegable. Se abre un formulario **Editar sermón** encima de la lista, con el título **Nuevo sermón**, **YouTube** como proveedor y una duración de 90 minutos ya completada.
2. Seleccione una **Lista de reproducción** a la que asignar el sermón (o déjela en **Ninguna**).
3. Elija su **Proveedor de video** -- **YouTube**, **Vimeo**, **Facebook** o **URL de inserción personalizada**. Recomendamos YouTube porque funciona mejor con el sistema B1.
4. Ingrese el **ID de YouTube**, el **ID de Vimeo**, el **ID del sermón** (Facebook) o la **URL de inserción del sermón**. Para YouTube, Vimeo y Facebook puede pegar el enlace completo del video y B1 conserva solo el ID:
   - YouTube: los enlaces `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, los enlaces móviles `m.youtube.com` y los enlaces de YouTube Studio `studio.youtube.com/video/.../edit` funcionan todos, incluidos los enlaces para compartir con texto adicional como `?si=...` al final. El ID es la cadena después de `v=` (o después de `/live/` o `/shorts/`).
   - Vimeo: `vimeo.com/123456789` o `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL de inserción personalizada** acepta la dirección completa de un reproductor insertable y la usa tal cual.
5. Para YouTube y Vimeo, haga clic en **Obtener** junto al cuadro del ID para importar los detalles del sermón automáticamente: el título, la descripción, la fecha de publicación, la duración y la miniatura. Si no se pueden cargar los detalles, aparece "No se pudieron obtener los detalles de ese video. Revise el ID o complételos usted mismo." Facebook y las URL personalizadas no tienen botón Obtener; complete los detalles usted mismo.
6. Haga los cambios que desee (vea [Detalles del sermón](#sermon-details)) y haga clic en **Guardar**. El formulario se cierra y el sermón aparece en la lista.

:::tip
También puede agregar una URL permanente de transmisión en vivo seleccionando **Agregar URL permanente de transmisión en vivo** en el menú desplegable **Agregar sermón**. Esto crea una conexión persistente con la transmisión en vivo de su canal de YouTube usando su ID de canal. Vea [Configurar su transmisión en vivo de YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Editar un sermón

1. Haga clic en **Editar** en cualquier fila de sermón de su biblioteca para abrir sus detalles encima de la lista. Las URL permanentes de transmisión en vivo abren un formulario **Editar URL permanente de transmisión en vivo** en su lugar, que no tiene lista de reproducción ni fecha de publicación.
2. Actualice el título, la fecha, la descripción, la miniatura, la duración, los enlaces multimedia o el archivo de audio según sea necesario.
3. Haga clic en **Guardar** para aplicar sus cambios, o en **Cancelar** para cerrar el formulario.

Para quitar un sermón, ábralo, haga clic en **Eliminar** y confirme "¿Está seguro de que desea eliminar este sermón?".

### Agregar un sermón a otra lista de reproducción

Para incluir el mismo sermón en una segunda lista de reproducción (por ejemplo, un sermón que pertenece tanto a una serie como a una colección "Lo mejor"), abra el sermón, haga clic en **Agregar a otra lista de reproducción**, elija la lista en el menú desplegable que aparece (no se ofrece la lista de reproducción actual del sermón) y haga clic en **Agregar**. Esto guarda una copia del sermón en esa lista de reproducción, así que los cambios posteriores en una copia no modifican la otra.

## Eliminar varios sermones a la vez {#deleting-several-sermons-at-once}

Para limpiar su biblioteca en una sola pasada -- por ejemplo, después de una importación masiva que trajo videos que no desea -- seleccione los sermones y elimínelos juntos:

1. Marque la casilla al inicio de cada fila de sermón que desee quitar. Para seleccionar todos los sermones de la lista, marque la casilla en la fila del encabezado. Si escribió primero en el cuadro de búsqueda, solo se seleccionan los sermones que muestra la búsqueda.
2. Haga clic en **Eliminar seleccionados** encima de la tabla. El botón muestra cuántos sermones están seleccionados, por ejemplo **Eliminar seleccionados (3)**.
3. En la ventana **Eliminar sermones seleccionados**, revise el número y haga clic en **Eliminar** para confirmar, o en **Cancelar** para conservarlos.

Una selección puede mezclar sermones de distintas listas de reproducción y sermones **Sin lista de reproducción**. Cambiar el texto de búsqueda borra la selección. Mientras tenga un sermón o una lista de reproducción abierta para editar, las casillas están desactivadas.

Si algunos sermones no se pueden eliminar, aparece "Algunos sermones no se pudieron eliminar. Inténtelo de nuevo." y esos sermones permanecen seleccionados, para que pueda hacer clic en **Eliminar seleccionados** otra vez y reintentar.

:::warning
Eliminar sermones no se puede deshacer. Las URL permanentes de transmisión en vivo no tienen casilla y no se pueden eliminar en lote; ábralas con **Editar** para quitarlas.
:::

## Mover varios sermones a una lista de reproducción {#moving-several-sermons-to-a-playlist}

Para reorganizar su biblioteca en una sola pasada -- por ejemplo, después de una importación masiva o cuando divide una serie larga en dos -- seleccione los sermones y muévalos juntos:

1. Marque la casilla al inicio de cada fila de sermón que desee mover, o marque la casilla en la fila del encabezado para seleccionar todos los sermones de la lista. Para trabajar con los sermones de una lista de reproducción, escriba primero el nombre de la lista en el cuadro de búsqueda; la lista entonces muestra solo los sermones de esa lista de reproducción.
2. Haga clic en **Mover a lista de reproducción** encima de la tabla. El botón muestra cuántos sermones están seleccionados, por ejemplo **Mover a lista de reproducción (3)**.
3. Elija una lista de reproducción del menú. Para sacar los sermones de su lista de reproducción, elija **Sin lista de reproducción**.

Un mensaje como "Se movieron 3 sermones a Servicios de Pascua" confirma el traslado, la columna **Lista de reproducción** se actualiza y la selección se borra. Si el traslado falla, aparece "Algunos sermones no se pudieron mover. Inténtelo de nuevo." y los sermones permanecen seleccionados para que pueda reintentar. Las URL permanentes de transmisión en vivo no tienen casilla y no se pueden mover de esta manera.

## Detalles del sermón {#sermon-details}

Cada entrada de sermón puede incluir:

- **Lista de reproducción** -- La serie a la que pertenece el sermón, o **Ninguna**. Un sermón conserva su lugar en la biblioteca si más adelante elimina su lista de reproducción; en ese caso muestra **Sin lista de reproducción**.
- **Proveedor de video** e ID del video -- Dónde está alojado el video del sermón: YouTube, Vimeo, Facebook o una URL de inserción personalizada.
- **Fecha de publicación** -- Controla cuándo es visible el sermón. Un sermón cuya fecha de publicación es hoy o anterior (o que no tiene fecha) aparece de inmediato en su sitio web, en la aplicación para miembros y en el feed de podcast; un sermón con una fecha de publicación futura permanece oculto en todas partes excepto en B1 Admin hasta que llegue esa fecha, que es como programa un sermón con anticipación. Los sermones sin fecha muestran **Sin programar** en la lista y se ordenan al final.
- **Duración total del sermón** -- La duración del sermón, ingresada en **Minutos** y **Segundos**. **Obtener** la completa para videos de YouTube y Vimeo; los sermones traídos mediante una importación masiva de YouTube no tienen duración hasta que la configure. La aplicación para miembros muestra la duración junto al sermón, y las aplicaciones de podcast la usan como duración del episodio.
- **Miniatura** -- Una imagen de vista previa que se muestra en su biblioteca de sermones, en su sitio web y en la aplicación. Haga clic en la imagen para recortarla o reemplazarla; el editor mantiene una forma de 16:9 y guarda una imagen de 640x360. Un sermón sin miniatura usa la miniatura de su lista de reproducción.
- **Título** -- El nombre del sermón que ven los visitantes.
- **Descripción** -- Un resumen del contenido del sermón.
- **URL del archivo de audio (para podcast)** -- Un enlace directo a **un** archivo MP3 o M4A para este sermón. Este no es el lugar para una dirección de feed de podcast; un feed pegado aquí no se reproducirá. Para incorporar un podcast completo, use [Importación masiva](./bulk-import.md#importing-podcast-episodes). Pegue una URL o suba un archivo MP3 o M4A (de hasta 25 MB). En un sermón nuevo, elija el archivo y haga clic en **Save**: B1 guarda primero el sermón, luego sube el archivo a él y completa el cuadro. En un sermón ya guardado, elija el archivo, haga clic en **Upload Audio** para completar el cuadro y luego haga clic en **Save**. Los sermones con este campo (o un enlace directo a un archivo de video) configurado se incluyen en su [feed de podcast](./podcast-feed.md), y los miembros ven **Escuchar** y **Descargar audio** en ellos en la aplicación.

## Enlazar al sermón más reciente {#linking-to-the-latest-sermon}

Su sitio web de la iglesia tiene un enlace que siempre abre su sermón más nuevo: `/sermons/latest` (por ejemplo, `https://yourchurch.b1.church/sermons/latest`). Lleva al sermón público con la **Fecha de publicación** más reciente, así que puede colocarlo en un menú de navegación, un boletín o una firma de correo electrónico una sola vez y nunca actualizarlo. Si no hay sermones, abre la página de Sermones. Vea [Sermones](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) para ver lo que ven los visitantes.

## Su feed de podcast {#your-podcast-feed}

Una vez que al menos un sermón tenga un archivo de audio o video adjunto, B1 Admin genera automáticamente un feed RSS de podcast para su iglesia -- no hay nada que activar. Encuéntrelo en el panel **Feed de podcast** junto a la lista de sermones (debajo del panel **Listas de reproducción**): haga clic en el icono de copiar para copiar la URL del feed, y luego envíe esa URL a Apple Podcasts, Spotify o cualquier otro directorio de podcasts. Para saber qué contiene el feed, de dónde salen su título y su arte, y cómo enviarlo, vea [Feed de podcast](./podcast-feed.md).

:::info
Los sermones que solo enlazan a un reproductor insertado (como un ID de video de YouTube o Vimeo) no aparecerán en el feed de podcast -- las aplicaciones de podcast necesitan un archivo multimedia directo y descargable. Agregue una **URL del archivo de audio** para incluir un sermón.
:::

## Programar un sermón para la transmisión en vivo

Después de agregar un sermón, puede hacer que se reproduzca en su página de transmisión en vivo a una hora de servicio:

1. En el menú Jump, elija **Sermones > Horarios de transmisión en vivo**.
2. Agregue o edite un servicio y, en **Configuración de video**, seleccione su sermón en el menú desplegable **Sermón**. Déjelo en **Sermón más reciente** para reproducir siempre el sermón con la **Fecha de publicación** más reciente.
3. El sermón se reproduce a la hora programada del servicio (o antes, si está configurado **Iniciar video antes**). Vea [Transmisión en vivo](./live-streaming.md).

:::info
Para importar varios sermones a la vez en lugar de agregarlos uno por uno, use la herramienta [Importación masiva](./bulk-import.md) para traer videos directamente de su canal de YouTube o Vimeo, o episodios de un feed de podcast.
:::

## Artículos relacionados

- [Listas de reproducción](./playlists.md) -- Organice los sermones en series
- [Feed de podcast](./podcast-feed.md) -- Publique sus sermones como podcast
- [Transmisión en vivo](./live-streaming.md) -- Configure su horario de transmisión
- [Importación masiva](./bulk-import.md) -- Importe varios sermones a la vez
- [Sermones (para miembros)](../../b1-church/content/sermons.md) -- Cómo los miembros miran y escuchan

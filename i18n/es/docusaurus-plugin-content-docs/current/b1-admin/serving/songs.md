---
title: "Canciones"
description: "Administre su biblioteca de canciones de adoración en B1 Admin: busque y agregue canciones, adjunte letras en formato ChordPro y arreglos, suba audio de ensayo y PDF de cifrados, y exporte el uso de canciones para CCLI."
---

# Canciones

<div class="article-intro">

La página de Canciones administra su biblioteca de canciones de adoración. Mantenga todos los detalles de sus canciones, letras y arreglos en un solo lugar para que su equipo de adoración pueda prepararse fácilmente para los próximos servicios y mantener un repertorio coherente.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- En el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) de B1 Admin, elija **Servicio > Canciones** para acceder a la página de Canciones
- Opcionalmente, tenga configurados sus [planes de servicio](./plans.md) para poder enlazar canciones directamente en el [orden del servicio](./service-order.md)
- Agregar, editar, exportar y eliminar canciones requiere el permiso **Editar contenido** en la sección **Contenido** de un rol (consulte [Roles y permisos](../settings/roles-permissions.md)); los demás pueden explorar la biblioteca y abrir canciones en modo de solo lectura

</div>

## Explorar su biblioteca de canciones {#browsing-your-song-library}

Cuando abre la página **Canciones**, sus canciones aparecen en una tabla. Cada fila muestra la miniatura de la canción, el título, el artista, la duración y la categoría (si tiene una). Use los controles de la página debajo de la lista para recorrer una biblioteca grande (10, 25 o 50 canciones por página), o busque para encontrar lo que necesita.

## Buscar canciones {#searching-for-songs}

1. Haga clic en el cuadro **Buscar canciones** en la parte superior de la página de Canciones.
2. Escriba el **título** de la canción o el nombre del **artista**.
3. La lista se filtra mientras escribe y muestra las canciones coincidentes de su biblioteca y cuántas coincidieron. Haga clic en **Borrar** para volver a mostrar todas las canciones.

### Filtrar por categoría {#filtering-by-category}

Cuando alguna canción tiene una [categoría](#song-categories), aparece una fila de botones de categoría debajo del cuadro de búsqueda. Haga clic en una categoría para listar solo sus canciones, o en **Todas** para mostrar todas las canciones de nuevo. Las cinco categorías más usadas tienen sus propios botones; las demás están en **Más categorías**. El filtro de categoría funciona junto con el cuadro de búsqueda, y **Borrar** restablece ambos.

## Agregar una canción {#adding-a-song}

1. Haga clic en **Agregar canción** en la parte superior de la página de Canciones.
2. En **Buscar una canción**, escriba un **Título o artista** y presione **Enter** (o haga clic en el icono de búsqueda). Los resultados provienen del catálogo de PraiseCharts (el diálogo indica **Desarrollado por: PraiseCharts**) y pueden ir acompañados de una sección **WorshipCommons — gratis** (véase más abajo).
3. Haga clic en la canción que desea. B1 la agrega a su biblioteca con su título, artista, tonalidad y duración completados, crea un primer arreglo llamado **(Default)** con una tonalidad **Default** en la tonalidad de la canción, y abre la página de la canción.
4. Si la canción no aparece en la lista, haga clic en **Crear manualmente**, introduzca el **Título de la canción** y el **Artista** en el formulario **Crear canción** y haga clic en **Guardar**. Puede completar el resto de los detalles en la página de la canción.

:::info
Agregar una canción que ya está en su biblioteca abre la canción existente en lugar de crear un duplicado.
:::

:::tip
Después de agregar una canción, haga clic en ella para revisar y actualizar sus detalles, agregar arreglos o adjuntar enlaces externos, como videos de YouTube o cifrados de acordes.
:::

### Canciones gratuitas de WorshipCommons {#free-songs-from-worshipcommons}

Sus resultados de búsqueda también pueden incluir una sección **WorshipCommons — gratis** junto a los resultados habituales. Son canciones publicadas de [WorshipCommons](https://worshipcommons.org), con licencia para uso en la adoración. Se muestran hasta 20, con primero las coincidencias en el título. Cada resultado muestra una insignia de revisión, como **Listo para el domingo**, y una insignia de licencia -- **Gratis para adoración** o **Dominio público** -- para que conozca las condiciones antes de agregarla.

- Haga clic en un resultado de WorshipCommons para agregarlo a su biblioteca, igual que cualquier resultado de búsqueda normal. Su letra, acordes y créditos se copian en el arreglo, y la canción recibe un enlace externo **WorshipCommons** que apunta a su ficha. Si no se puede leer la partitura, no se agrega nada y aparece "This song could not be added. Please try again."
- Haga clic en **Ver en WorshipCommons** para abrir la ficha original en una nueva pestaña.
- Si sigue un enlace de WorshipCommons a B1 Admin para agregar una canción, la página **Songs** abre el cuadro de búsqueda con solo esa canción. Cuando el enlace indica una tonalidad, el resultado la muestra para que la revise antes de hacer clic en la canción para agregarla, y el arreglo se agrega en esa tonalidad. No se agrega nada hasta que haga clic en ella.

La insignia indica qué tan completos están los materiales de una canción. No todas las canciones son **Listo para el domingo**, así que revise la letra y los acordes de las demás antes de usarlas.

Para explorar la biblioteca completa de WorshipCommons, imprimir cifrados o exportar diapositivas, consulte la [documentación de WorshipCommons](../../worship-commons/index.md).

## Eliminar canciones {#deleting-songs}

Marque la casilla de una o más canciones (o la casilla del encabezado para seleccionar todas las canciones de la página actual), luego haga clic en **Eliminar seleccionadas** en la barra que aparece y confirme. Haga clic en **Borrar** para deseleccionar. Eliminar una canción quita sus arreglos, tonalidades y archivos subidos; los planes que la usaban conservan el nombre de la canción en su orden del servicio, pero pierden el enlace a su cifrado.

## Exportar sus canciones {#exporting-your-songs}

Dos exportaciones en la parte superior de la página de Canciones descargan hojas de cálculo (archivos CSV). Necesita permiso para editar canciones para verlas.

- **Exportar** descarga toda su biblioteca de canciones, con el **Título**, el **Artista**, el **número CCLI**, el **enlace CCLI** y las **Tonalidades** de cada canción.
- **Exportar uso de canciones** enumera las canciones usadas en sus planes durante un rango de fechas, para su informe de CCLI:
  1. Haga clic en **Exportar uso de canciones**.
  2. Establezca la **Fecha de inicio** y la **Fecha de fin**. El rango empieza con los últimos seis meses.
  3. Haga clic en **Exportar CSV**.

  El archivo enumera el **Título**, el **Artista**, el **número CCLI**, las **Veces usada** y las **Fechas de planes** de cada canción. Si no se usaron canciones en planes de ese rango, el diálogo lo indica en lugar de descargar un archivo vacío.

:::tip
El número CCLI proviene del enlace externo **CCLI** de la canción. Agregue un enlace CCLI a cada canción (consulte [Enlaces externos](#external-links) más abajo) para que su informe de uso esté listo para copiarlo en CCLI. Una canción cuenta una vez por cada plan en el que aparece, aunque se haya cantado en varios horarios de servicio, y las canciones cuya tonalidad se eliminó desde entonces siguen apareciendo con el nombre que tenían en el plan.
:::

## Ver y editar una canción {#viewing-and-editing-a-song}

Haga clic en el título de una canción para abrir su página de detalle. El título, el artista y los datos como álbum, tonalidad, duración, BPM, compás e idioma aparecen a la izquierda, junto con sus arreglos y enlaces externos. El arreglo seleccionado, con sus letras y tonalidades, ocupa el resto de la página. Desde aquí puede:

- **Editar los detalles de la canción** -- Haga clic en **Editar** para cambiar el **Álbum**, el **Idioma**, la **Fecha de lanzamiento**, el **BPM**, la **Tonalidad** y la duración en **Segundos**, y luego haga clic en **Guardar**. El título y el artista provienen de la entrada del catálogo desde la que se agregó la canción y no se pueden cambiar aquí; para corregir un título incorrecto, agregue la canción de nuevo desde la entrada correcta del catálogo (o con **Crear manualmente**) y elimine esta. Haga clic en **Listo** para salir de la vista de edición. Para quitar la canción de su biblioteca, haga clic en **Editar** y luego en **Eliminar canción**.
- **Asignar una categoría** -- Haga clic en **Editar** y, en la tarjeta **Categoría**, escriba o elija una categoría, como "Domingo", "Navidad" o "Jóvenes" (hasta 50 caracteres), y luego haga clic en **Guardar**. La lista sugiere las categorías que su iglesia ya usa. Borre el cuadro y guarde para quitar la categoría. Consulte [Categorías de canciones](#song-categories).
- **Administrar arreglos** -- Cada canción puede tener varios arreglos (por ejemplo, distintas tonalidades o versiones). Haga clic en **Agregar arreglo** para crear uno llamado "New Arrangement" con una tonalidad **Default** en la tonalidad de la canción, y haga clic en el nombre de un arreglo en **Arreglos** para abrirlo. Para iniciar un arreglo nuevo a partir de uno existente, haga clic en **Duplicar** junto al nombre del arreglo (consulte [Duplicar un arreglo](#duplicating-an-arrangement)).
- **Agregar letras** -- Haga clic en **Editar** junto al nombre del arreglo para cambiar su **Nombre del arreglo**, **BPM**, **Compás**, **Duración** (en segundos), **Secuencia** y **Letras**. Escriba las letras con notación ChordPro (por ejemplo, `[G]Amazing grace`, con encabezados de sección como `[Verse 1]`). Una vista previa en vivo junto al editor muestra el cifrado de acordes con formato a medida que escribe, para que vea exactamente lo que verá su equipo. El mismo formulario tiene un botón **Eliminar** que quita el arreglo.
- **Set the key** -- Especifique la tonalidad musical de cada arreglo con el selector **Key** encima de la letra. El selector muestra las tonalidades como suelen escribirlas los músicos (C, Db, D, Eb, E, F, F#, G, Ab, A, Bb, B). Cuando la tonalidad de la canción es menor (por ejemplo, **Am** o **F#m**), el selector muestra tonalidades menores (Cm, C#m, Dm, Ebm, Em, Fm, F#m, Gm, G#m, Am, Bbm, Bm), así una canción menor sigue siendo menor al cambiar su tonalidad. Al cambiar la tonalidad, los acordes mostrados se transportan de inmediato, tanto en la página del arreglo como al abrir la canción desde un plan de servicio, para que su equipo siempre vea los acordes en la tonalidad que realmente toca. Los acordes se escriben según la tonalidad: las tonalidades con bemoles, como Bb o Eb (y las menores como Dm, Gm o Cm), muestran nombres de acordes con bemol (Bb, Eb, Ab) en lugar de sostenidos. Los acordes extendidos, como **C6/9**, se mueven junto con el resto de la partitura. El selector solo aparece cuando la canción tiene una tonalidad guardada en sus detalles.
- **Agregar enlaces externos** -- Consulte [Enlaces externos](#external-links) más abajo. Los enlaces a cifrados de acordes o partituras alojados en otro lugar se colocan en una tonalidad (consulte **Administrar tonalidades**).
- **Administrar tonalidades** -- En **Tonalidades**, haga clic en **Agregar tonalidad** para agregar una tonalidad en la que se interpreta el arreglo: introduzca la **Armadura de clave** y una **Etiqueta (opcional)**, como "Tonalidad de Juan", y haga clic en **Guardar**. Las tonalidades aparecen como pestañas con la etiqueta y la tonalidad (por ejemplo, "Default · G"). Seleccione una tonalidad y haga clic en **Editar** junto al encabezado **Tonalidades** para cambiarla o eliminarla, o haga clic en **Agregar archivos** para **Importar archivos desde PraiseCharts**, **Agregar enlace externo** para esa tonalidad (como un cifrado de acordes en esa tonalidad), o **Subir audio o PDF de cifrado**.

### Categorías de canciones {#song-categories}

Las categorías le permiten organizar su biblioteca en grupos como "Domingo", "Navidad", "Himnos" o "Jóvenes". Cada canción puede tener una categoría. Aparece en los detalles de la canción en su página y junto al artista y la duración en la lista de Canciones, y puede [filtrar la lista por categoría](#filtering-by-category). Las categorías pertenecen a la copia de la canción de su iglesia, así que no cambian los datos del catálogo de la canción. No hay una lista aparte que configurar: una categoría existe mientras al menos una canción la use.

### Enlaces externos {#external-links}

Los enlaces externos llevan a su equipo a la canción en servicios de streaming y de licencias. Pertenecen a la canción (no a un arreglo) y aparecen como mosaicos con logotipo bajo **Enlaces externos** en la página de la canción.

1. Haga clic en **Editar** junto a **Enlaces externos** (o en **Agregar primer enlace** si la canción no tiene ninguno).
2. Haga clic en el icono **+**, elija el **Servicio** -- **Apple**, **CCLI**, **Genius**, **Hymnary**, **MusicBrainz**, **Spotify** o **YouTube** -- y pegue el **Id** de ese servicio para la canción. El marcador de posición muestra cómo es el Id: un número de canción CCLI como `6016351`, un id de video de YouTube como `XtwIT8JjddM`, un id de pista de Spotify, el final de la URL de un álbum de Apple Music, etc. B1 construye el enlace completo a partir del servicio y el Id.
3. Haga clic en **Guardar**. Haga clic en el nombre del servicio de un enlace existente para cambiarlo o en **Eliminar** para quitarlo.
4. Haga clic en la marca de verificación (**Listo**) para volver a la canción.

Una canción agregada desde PraiseCharts también recibe automáticamente un mosaico de **PraiseCharts**. El enlace **CCLI** es especial: su Id es el número CCLI de la canción, que las [exportaciones](#exporting-your-songs) usan para su informe de CCLI.

### Importar desde PraiseCharts {#importing-from-praisecharts}

Las canciones agregadas desde el catálogo de PraiseCharts pueden incorporar los propios cifrados, letras y audio de PraiseCharts:

- **Letras** -- cuando un arreglo todavía no tiene letras y la canción proviene de PraiseCharts, un banner encima de las letras pregunta *"¿Desea importar el texto de las letras desde PraiseCharts?"*. Haga clic en **Importar** para llenar las letras del arreglo con las secciones de la canción (después puede agregar acordes en notación ChordPro).
- **Cifrados y audio** -- seleccione una tonalidad y elija **Agregar archivos > Importar archivos desde PraiseCharts**. El diálogo **Agregar productos desde PraiseCharts** enumera los productos disponibles para esa tonalidad -- cifrados de acordes, hojas guía, hojas vocales, pistas de ensayo, etc. -- con el tipo de archivo y el precio junto a cada uno. Expanda un paquete para ver lo que contiene. Haga clic en **Descargar** en los productos que ya posee, en **Gratis** en los gratuitos, o en el botón de precio para comprar uno; las compras abren PraiseCharts en una ventana emergente y la lista se actualiza cuando regresa. Haga clic en **Cerrar** cuando termine.
- Todo lo que haya descargado para una tonalidad aparece luego bajo **Descargas disponibles** en la pestaña de esa tonalidad, en el diálogo de la canción dentro de los planes, y bajo **Archivos** cuando su equipo abre la canción desde un plan en la app para miembros.

:::info
Los productos de PraiseCharts están vinculados a su propia cuenta de PraiseCharts. Si el diálogo dice *"No tiene una cuenta de PraiseCharts vinculada"*, siga su enlace de **perfil** y conecte primero su inicio de sesión de PraiseCharts en su [perfil](../profile/managing-profile.md).
:::

## Arreglos {#arrangements}

Un arreglo representa una versión distinta de una canción; por ejemplo, una versión moderna más rápida frente a una versión acústica más lenta, o la misma canción en otra tonalidad para otro equipo. Cada arreglo de una misma canción comparte el título y el artista, pero tiene sus propios ajustes independientes:

- **Tonalidad** — la tonalidad musical en la que se interpreta el arreglo
- **BPM** — tempo en pulsos por minuto
- **Duración** — duración en segundos
- **Compás** — indicación de compás (por ejemplo, 4/4, 3/4, 6/8)
- **Secuencia** — la estructura de acordes y secciones (por ejemplo, Intro → Estrofa → Coro → Puente)
- **Letras** — para mostrar o proyectar
- **Enlaces externos** — cifrados de acordes, grabaciones de YouTube, partituras u otros recursos

Cuando agrega una canción a un [orden del servicio](./service-order.md), puede elegir qué arreglo usar para ese servicio concreto, para que su equipo siempre ensaye y toque la versión correcta.

### Duplicar un arreglo {#duplicating-an-arrangement}

Para crear una nueva versión de un arreglo sin volver a escribirlo, abra el arreglo y haga clic en **Duplicar** junto a su nombre. B1 crea un nuevo arreglo de la misma canción con el nombre del original y "(copy)" añadido (o "(copy 2)" y así sucesivamente si ese nombre ya existe), y lo abre. La copia recibe el BPM, el compás, la duración, la secuencia, las letras, las tonalidades y los enlaces externos de cada tonalidad del original. Las pistas de audio y los PDF de cifrados subidos se quedan con el arreglo original. Haga clic en **Editar** en la copia para cambiarle el nombre y hacer sus cambios.

### Audio de ensayo y PDF de cifrados {#rehearsal-audio-and-chart-pdfs}

Los administradores de adoración pueden adjuntar una pista de audio de ensayo o un PDF de cifrado de acordes a un arreglo para que el equipo pueda escucharla y leerlo antes del ensayo:

1. Abra la canción y seleccione el arreglo.
2. En **Tonalidades**, seleccione una tonalidad (haga clic primero en **Agregar tonalidad** si el arreglo no tiene ninguna), haga clic en **Agregar archivos** y elija **Subir audio o PDF de cifrado**.
3. Elija un archivo de audio MP3, M4A o AAC (de hasta 25 MB; no se aceptan archivos WAV, para mantener controlado el uso de almacenamiento), o un cifrado en PDF (de hasta 4 MB).
4. Haga clic en **Guardar**.

Las pistas de audio se reproducen en línea dondequiera que aparezca ese arreglo: en la página del arreglo en B1 Admin y en el plan de servicio cuando un miembro del equipo abre la canción en el portal de miembros de B1.church. Los elementos del plan con audio muestran un icono de nota musical en lugar de una miniatura.

Los PDF de cifrados aparecen bajo **PDF de cifrados** en el panel **Tonalidades**. Haga clic en uno para abrirlo en una nueva pestaña, o haga clic en su icono de papelera para eliminarlo. Los miembros del equipo ven el cifrado bajo **Archivos** cuando abren la canción desde un plan en el portal de miembros (consulte [Ver letras y acordes de la canción](../../b1-church/plans/service-order.md#viewing-song-lyrics-and-chords)).

Los archivos subidos pertenecen al arreglo, no a una tonalidad, así que se muestran en todas las pestañas de tonalidad. Al eliminar el arreglo también se eliminan sus archivos subidos.

:::info
Si la subida se rechaza, el mensaje le indica el motivo: el archivo no es de un tipo compatible, **Este archivo no es un PDF válido.**, o **El PDF es demasiado grande. El tamaño máximo es de 4 MB.**
:::

Para imprimir el cifrado de acordes de cada canción junto con el plan, marque **Incluir cifrados de acordes** al imprimir (consulte [Imprimir planes](./plans.md#printing-plans)).

:::info
Las canciones de su biblioteca pueden agregarse directamente a un [orden del servicio](./service-order.md) dentro de un plan, enlazando los detalles de la canción y el arreglo elegido a ese servicio concreto.
:::

## Próximos pasos {#next-steps}

- Agregue canciones a su [orden del servicio](./service-order.md) al construir un [plan de servicio](./plans.md)
- Imprima los cifrados de todas las canciones de un plan con [Imprimir planes](./plans.md#printing-plans)
- Coordine con su equipo de adoración usando [Tareas](./tasks.md) para la preparación y la práctica de las canciones

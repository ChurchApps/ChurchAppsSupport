---
title: "Orden del servicio en B1 Admin"
sidebar_label: "Orden del servicio"
description: "Configure el orden del servicio de un plan de adoración en B1 Admin: agregue canciones, lecciones y elementos personalizados, organícelos en secciones e imprima la hoja de ejecución."
---

# Orden del servicio

<div class="article-intro">

El orden del servicio define la secuencia de elementos de su servicio de adoración. Úselo para organizar todo, desde la canción de apertura hasta la oración de cierre, para que todo su equipo conozca con anticipación el flujo del servicio.

</div>

## Video de capacitación {#training-video}

<YouTube id="U_SQeSjFvfQ" title="Crear el orden del servicio y la biblioteca de canciones en B1" next="Plantillas de plan, tareas y flujos de trabajo en B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Cree un plan de servicio](./plans.md) para la fecha en la que quiere construir un orden del servicio
- Opcionalmente, agregue [canciones](./songs.md) a su biblioteca para poder enlazarlas directamente en el orden del servicio

</div>

## Acceder al orden del servicio {#accessing-the-service-order}

1. Vaya a **Servicio** y seleccione su ministerio.
2. Haga clic en un **tipo de plan** y luego abra un **plan** específico.
3. La página del plan muestra una vista previa del **Orden del servicio**. Haga clic en **Editar orden del servicio** (o en **Ver orden del servicio** si no puede editar el plan) para abrir el orden completo en su propia página. Haga clic en **Volver al plan** para regresar.

Para trabajar varias semanas seguidas, use las flechas junto a la fecha del servicio en la parte superior de la página. Abren el orden del servicio del plan anterior o siguiente del mismo tipo de plan.

## Construir su orden del servicio {#building-your-service-order}

El orden del servicio es una lista de elementos organizados en la secuencia en que ocurrirán durante el servicio. Los elementos comunes incluyen:

- Canciones de adoración
- Oraciones
- Lecturas de las Escrituras
- Anuncios
- Sermón o mensaje
- Ofrenda
- Cierre

## Agregar elementos al orden del servicio {#adding-items-to-the-service-order}

1. En la página **Orden del servicio**, haga clic en **Agregar** y elija qué agregar: **Agregar sección** (un encabezado que agrupa elementos), **Elemento** (un elemento personalizado), **Canción** (de su biblioteca) o **Agregar desde lección**. También puede hacer clic directamente en **Agregar sección**.
2. Para agregar algo dentro de una sección, use el menú de agregar del encabezado de esa sección y elija **Canción**, **Elemento** o **Elemento externo**.
3. Escriba los detalles del elemento, como el título y las notas.
4. Haga clic en **Guardar**.

:::tip
Puede agregar canciones directamente desde su biblioteca de [Canciones](./songs.md). Esto enlaza los detalles de la canción, incluidas las letras y los arreglos, con su plan de servicio, para que su equipo de adoración tenga todo lo que necesita. Al elegir una canción, cada tono clave muestra el nombre del arreglo junto a la tonalidad, para distinguir fácilmente los arreglos que comparten tonalidad.
:::

### Copiar desde un plan anterior {#copying-from-a-previous-plan}

Para reutilizar un orden de servicio que ya creó, haga clic en **Copiar desde plan anterior** en la página **Orden del servicio**, elija uno de los planes anteriores del mismo ministerio y haga clic en **Copiar**. Antes de copiar, el cuadro enumera las secciones y elementos del plan anterior para que compruebe que eligió el correcto. Las posiciones y los horarios de servicio solo se trasladan cuando su nombre coincide exactamente con una posición o un horario de este plan; los que no coinciden aparecen en naranja bajo **Unmatched**, y deberá configurarlos usted mismo en los elementos copiados. Sus secciones y elementos se agregan después de lo que el plan ya tenga; el plan anterior no se modifica.

### Importar varios elementos de un proveedor externo {#importing-multiple-items-from-an-external-provider}

Elegir **Elemento externo** (o **Agregar desde lección**) abre un explorador de sus proveedores de lecciones vinculados en lugar de un formulario de un solo elemento. Explore (o busque) dentro del contenido de un proveedor y marque la casilla de cada sección o acción que desee. El diálogo muestra cuántos ha seleccionado (por ejemplo, "3 seleccionados"); haga clic en **Importar (3)** para agregarlos todos al orden del servicio a la vez, en lugar de repetir el proceso de agregar elemento por elemento.

Algunos proveedores, como GO! Curriculum, Dropbox, Google Drive y OneDrive, entregan una lección como un conjunto de archivos (videos, diapositivas, imágenes) en lugar de secciones. Cuando explora uno de ellos en **Agregar desde lección**, los archivos aparecen junto a las carpetas: haga clic en un archivo para agregarlo al orden del servicio como su propio elemento.

:::tip
Esta es la forma más rápida de incorporar en una sola pasada todas las secciones e indicaciones de una lección completa al orden del servicio, en lugar de agregar cada elemento por separado.
:::

### Personalizar una lección enlazada {#customizing-a-linked-lesson}

Para enlazar una lección completa al plan, haga clic en **Asociar lección** encima del orden del servicio y elija la lección. El nombre de la lección aparece entonces encima del orden del servicio con un enlace **Desvincular** para quitarla. (Los planes creados con [Programar lección](./scheduling-lessons.md) ya están enlazados).

Cuando un plan tiene una lección enlazada, el orden del servicio muestra primero una **Vista previa de la lección** de esa lección. Haga clic en **Personalizar** (o agregue una sección, un elemento o una canción) para copiar las secciones de la lección al plan y poder editarlas. En el caso de lecciones que son solo una lista de archivos, como las lecciones de GO! Curriculum, los archivos se agrupan bajo una sección con el nombre de la lección, de modo que todavía tiene una barra de sección donde agregar sus propios elementos.

### Editar los detalles de un elemento {#editing-an-items-details}

Haga clic en el icono de lápiz de un elemento para abrir su diálogo de edición (**Editar elemento**, **Editar canción**, **Editar encabezado** para una sección, o **Editar complemento** para un archivo de un proveedor). Según el tipo de elemento, puede configurar:

- **Nombre** y **Descripción**: lo que dice la fila. En una canción, la descripción empieza con el artista y la tonalidad que eligió.
- **Minutos** y **Segundos**: cuánto dura el elemento. Consulte [Tiempos y medios](#timing-and-media).
- **Puesto**: el puesto de servicio responsable de este elemento, para que el voluntario que lo cubre se muestre junto a él (consulte [Vincular un elemento a un puesto](#linking-an-item-to-a-position)). Este menú desplegable solo aparece cuando el plan ya tiene puestos.
- **Incluir en los servicios**: en qué horarios de servicio aparece el elemento, cuando el plan tiene más de uno (consulte [Incluir elementos en horarios de servicio específicos](#including-items-in-specific-service-times)).

Haga clic en **Guardar**. El diálogo también tiene **Eliminar** y, para cualquier cosa que no sea un encabezado de sección, **Duplicar**, que agrega una copia justo después del original.

### Vincular un elemento a un puesto {#linking-an-item-to-a-position}

Establecer un **Puesto** en un elemento o en un encabezado de sección conecta el orden del servicio con el equipo de servicio: el orden del servicio muestra el nombre del voluntario asignado junto a la fila (o el nombre del puesto si todavía nadie está asignado), y el plan impreso hace lo mismo cuando **Mostrar nombres de voluntarios en la página de inscripción** está activado.

1. Agregue primero los puestos en la página de equipo de servicio del plan (consulte [Asignar miembros del equipo](./plans.md#assigning-team-members)).
2. De vuelta en el orden del servicio, haga clic en el icono de lápiz del elemento o del encabezado de sección.
3. Elija el puesto en **Puesto** (listado como categoría y nombre, por ejemplo "Adoración - Líder de adoración"), o **Ninguno** para quitarlo.
4. Haga clic en **Guardar**.

Asígnelo a un encabezado de sección (por ejemplo, "Adoración" dirigida por el líder de adoración, o "Mensaje" por el orador) cuando una persona sea responsable de toda una parte del servicio, y a elementos individuales cuando los manejan personas distintas.

### Ver el acorde de una canción desde el orden del servicio {#viewing-a-songs-chart-from-the-service-order}

Haga clic en el título de una canción en el orden del servicio para abrir su diálogo sin salir del plan. El diálogo muestra los detalles de la canción a la derecha y, a la izquierda:

- **Archivos**: todo lo adjunto a la tonalidad elegida para este plan: descargas de PraiseCharts para esa tonalidad (consulte [Importar desde PraiseCharts](./songs.md#importing-from-praisecharts)), enlaces externos y pistas de audio que puede reproducir ahí mismo.
- **Letras**: la hoja de acordes del arreglo, en la tonalidad elegida para este plan. Use el menú **Tonalidad** encima para transportar sobre la marcha.

Los detalles de la derecha usan el arreglo y la tonalidad del plan: **Armadura de clave** muestra la tonalidad elegida para el plan (o a la que transportó), y **BPM**, **Compás** y **Duración** vienen del arreglo cuando lo tiene, y si no, de los datos de la biblioteca de la canción. Al agregar una canción al plan, la duración del elemento también se toma del arreglo que eligió.

Haga clic en **Cerrar** para volver al orden del servicio. Es la misma vista que tiene su equipo cuando abre la canción desde un plan en la app para miembros.

## Reordenar elementos {#reordering-items}

Arrastre los elementos por el controlador de la izquierda de cada fila para cambiar el orden: suéltelos sobre la línea azul donde quiera que quede el elemento, o sobre el encabezado de una sección para moverlo dentro de ella. La secuencia que se muestra en pantalla es el orden que seguirá su equipo durante el servicio.

Si mueve o cambia algo por error, haga clic en **Undo** junto al encabezado **Orden del servicio** para devolver el orden a como estaba antes de su último cambio. Si otra persona cambió el mismo elemento mientras tenía la página abierta, B1 muestra "This item changed. Review the refreshed order before editing." y recarga el orden en lugar de sobrescribir su cambio.

### Edición rápida {#quick-edit}

Para hacer cambios pequeños sin abrir el cuadro de edición completo, haga clic en la duración de un elemento (se muestra subrayada con puntos a la derecha de la fila). Se abre una barra debajo del elemento con:

- **Minutes** y **Seconds** -- la duración del elemento.
- **Default position** -- la [posición vinculada al elemento](#linking-an-item-to-a-position), o **—** si no tiene ninguna.
- **Key** -- para una canción, cambie a otra tonalidad del mismo arreglo.
- **Insert below**, **Move up** y **Move down** -- agregan un elemento después de este o lo mueven un lugar sin arrastrar (útil en un teléfono).

Haga clic en **Save** para conservar sus cambios, o en **Cancel** (o presione Esc) para cerrar la barra.

## Editar una sección de lección {#editing-a-lesson-section}

Las secciones de lecciones y de currículo (por ejemplo, "Grupo grande" o "Engage 1") contienen sus propias líneas de guion, diapositivas y videos. Para cambiar lo que hay dentro de una, haga clic en la sección en el orden del servicio. La sección se abre mostrando todo su contenido: las líneas habladas y las de instrucciones aparecen como texto completo marcado como **Decir**, **Hacer** o **Nota**, y las diapositivas o videos aparecen con una miniatura.

- Haga clic en la **x** junto a cualquier línea para quitarla de su plan. Permanece en la lista, tachada, con una flecha para devolverla.
- Haga clic en cualquier texto para reformularlo. Una línea reformulada ofrece **restaurar la redacción original**.
- Haga clic en **Guardar**. La sección se mantiene como una sola fila en su orden del servicio, con una etiqueta pequeña como **6 de 8 elementos** que indica que la ha personalizado, y su tiempo de duración se actualiza.

Puede volver a abrir la sección en cualquier momento para ver sus cambios, devolver líneas o elegir **Restaurar sección original** para deshacerlos todos. Sus ediciones solo afectan a su plan; la lección original nunca se modifica, y se reflejan en los planes impresos y en lo que ven sus voluntarios.

Si necesita un elemento de la sección como una fila independiente (por ejemplo, para colocar una canción entre dos líneas), haga clic en la flecha del extremo derecho de la fila de la sección para mostrar su contenido como filas separadas. Haga clic en la flecha de la primera de esas filas para volver a plegarlas en una sola. Esto funciona igual para el contenido de cualquier proveedor conectado.

Los voluntarios asignados a un elemento aparecen junto a él en el orden del servicio, para que cualquiera que revise el plan pueda ver de un vistazo quién cubre cada parte.

## Tiempos y medios {#timing-and-media}

Cada elemento y sección muestra cuánto dura y a qué hora empieza:

- Junto al encabezado **Orden del servicio**, B1 muestra la duración total del orden y, para el horario de servicio seleccionado, la hora en que **Ends at**. Cuando el horario de servicio tiene una hora de fin, también ve cuánto tiempo queda (**remaining**) o, en rojo, cuánto se pasa el orden (**over**).
- Si el plan tiene horarios de servicio, aparece una lista **Ver como** encima del orden del servicio. Con un horario de servicio seleccionado (se selecciona el primero por usted), la columna izquierda muestra la **hora** real en que empieza cada elemento en ese servicio (por ejemplo, 9:14 a. m.). Elija **Tiempos de ejecución** para ver el tiempo transcurrido desde el inicio del servicio, que es también lo que muestra la columna cuando el plan no tiene horarios de servicio.
- Los encabezados de las secciones suman el tiempo de ejecución de todo lo que contienen.
- Las canciones y los elementos personalizados cuentan para este horario una vez que ingresa los **Minutos**/**Segundos** en la pantalla de edición del elemento.
- Los elementos que agrega desde su biblioteca de medios (imágenes o clips de video) muestran una **miniatura** y se cronometran automáticamente: la duración de un video se mide a partir del propio archivo, mientras que una imagen aporta una estimación de planificación de ~5:00 (mostrada en cursiva), ya que permanece en pantalla hasta que un operador avanza. Aun así, puede editar cualquiera de los dos para asignarles una duración específica.

## Editar y quitar elementos {#editing-and-removing-items}

- Haga clic en el icono de lápiz de cualquier elemento (o de un encabezado de sección) para **editar** sus detalles (consulte [Editar los detalles de un elemento](#editing-an-items-details)).
- Haga clic en el icono de papelera de un elemento, o de un encabezado de sección, para **eliminarlo** tras confirmar. Eliminar una sección también elimina los elementos que contiene. También puede eliminar desde el diálogo de edición.
- Haga clic en el icono de copiar de un elemento para **duplicarlo**.

:::info
El orden del servicio es específico de cada plan. Los cambios que haga aquí solo afectan al plan seleccionado y no alterarán otros planes ni su biblioteca de canciones.
:::

### Seleccionar y eliminar elementos en lote {#bulk-selecting-and-deleting-items}

Para borrar varios elementos de una sección a la vez, en lugar de eliminarlos uno por uno:

1. Haga clic en **Seleccionar elementos** en el encabezado de la sección.
2. Marque los elementos que desea quitar, o marque **Seleccionar todo en la sección** para tomar todo lo que está directamente bajo esa sección.
3. Haga clic en **Eliminar seleccionados** y confirme.
4. Haga clic en **Terminar de seleccionar** para salir del modo de selección.

:::info
La selección en lote solo se aplica a los elementos directos de una sección, no a los elementos anidados dentro de una subcarpeta de sección.
:::

## Incluir elementos en horarios de servicio específicos {#including-items-in-specific-service-times}

Si su plan tiene más de un horario de servicio (por ejemplo, un servicio a las 8 a. m. y otro a las 10 a. m.), puede elegir en qué servicios debe aparecer cada elemento. Esto es útil cuando un anuncio solo es relevante para un servicio, o cuando una canción se canta en un servicio pero no en otro.

1. Abra un plan que tenga dos o más horarios de servicio. La página del plan los enumera en **Horarios**, donde también puede agregar más (consulte [Horarios de servicio](./plans.md#service-times)).
2. En la página **Orden del servicio**, haga clic en el icono de lápiz de un elemento para editarlo.
3. En **Incluir en los servicios** verá una casilla para cada horario de servicio, etiquetada con la hora.
4. Desmarque cualquier servicio en el que el elemento deba omitirse.
5. Haga clic en **Guardar**.

De forma predeterminada, cada elemento se incluye en todos los servicios. Un elemento omitido en algunos servicios muestra una etiqueta en su fila, como **9:00 AM only**, o **Excluded from all services** si todas las casillas están desmarcadas, y los tiempos de cada servicio lo saltan. Al imprimir el plan, cada servicio tiene su propia columna de hora, y un elemento omitido en un servicio muestra un guion en esa columna en lugar de una hora de inicio.

:::tip
La sección **Incluir en los servicios** solo aparece cuando el plan tiene más de un horario de servicio. Si solo ve un servicio, haga clic en **Agregar horario** en **Horarios** de la página del plan para agregar primero los servicios adicionales.
:::

### Mostrar un puesto distinto por servicio {#showing-a-different-position-per-service}

Si un elemento tiene un **Puesto** asignado, cada horario de servicio marcado en **Incluir en los servicios** también tiene su propio menú desplegable **Puesto para este servicio**. Úselo cuando la misma sección sea cubierta por un voluntario distinto en cada servicio: déjelo en **Igual que arriba** para mantener el puesto predeterminado del elemento, o elija otro puesto para reemplazarlo solo en ese horario de servicio.

## Compartir el orden del servicio {#sharing-the-service-order}

Cuando su orden del servicio esté completo, puede imprimir el plan completo (incluido el orden del servicio) con el botón **Imprimir** en la parte superior de la página del plan. Esto da a su equipo un resumen completo del servicio, con el nombre de su iglesia y el nombre del plan como encabezado. Cuando la opción **Mostrar nombres de voluntarios en la página de inscripción** del plan está activada (consulte [Configuración del plan](./plans.md#plan-settings)), cada elemento y encabezado de sección con un **Puesto** también se imprime junto con los nombres de los voluntarios asignados a ese puesto (o con el nombre del puesto, si todavía nadie está asignado), para que su equipo pueda ver quién cubre esa sección sin abrir la aplicación. Si el puesto de un encabezado está reemplazado para servicios específicos, la impresión muestra cada resultado distinto entre los servicios de ese plan (por ejemplo, "Equipo de adoración / Equipo juvenil").

## Próximos pasos {#next-steps}

- Administre su repertorio de adoración en la página de [Canciones](./songs.md)
- Asigne voluntarios al servicio en la sección [Asignaciones del equipo de servicio](./plans.md#assigning-team-members) del plan
- Cree [Tareas](./tasks.md) para los elementos de seguimiento relacionados con el servicio

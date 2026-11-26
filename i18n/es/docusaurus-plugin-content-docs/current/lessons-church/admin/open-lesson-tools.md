---
title: "Herramientas del formato de lección abierta"
description: "Use los creadores OLF y OLL de Lessons.church para escribir, subir, previsualizar, imprimir y descargar feeds de lugares del formato de lección abierta y catálogos de listas de lecciones abiertas."
---

# Herramientas del formato de lección abierta

<div class="article-intro">

Lessons.church incluye dos herramientas de navegador para trabajar con el formato de lección abierta sin escribir JSON a mano. El **Creador de Open Lesson Format** edita un único feed de lugar (las secciones y acciones de una lección), y el **Creador de Open Lesson List** edita un catálogo de proveedor de programas, estudios, lecciones y enlaces a lugares. Las iglesias también llegan al creador OLF cuando hacen clic en **Vista previa / Imprimir** en un horario o en **Exportar a OLF** en una lección.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Lea la especificación de [Open Lesson Format](./open-lesson-format.md) para familiarizarse con los nombres de los campos
- Inicie sesión en Lessons.church; las herramientas están en `lessons.church/tools/olf` y `lessons.church/tools/oll`

</div>

## Creador de Open Lesson Format

Abra `https://lessons.church/tools/olf`. La página tiene tres cuadros.

### Detalles del lugar

Introduzca los campos de encabezado del feed: **Program Name**, **Study Name**, **Lesson Name**, **Lesson Image** (una URL), **Lesson Description** (markdown) y **Venue Name**.

### Secciones

1. Haga clic en **+ Section**, introduzca un **Name** y haga clic en **Save**.
2. En la fila de la sección, haga clic en **+ Action**. En el formulario de la acción:
   - Elija el **Action Type**: **Say**, **Do**, **Play** o **Note**.
   - Opcionalmente, introduzca un **Role (Optional)**, como "Leader". El feed registra el rol en la primera acción donde cambia.
   - Para Say, Do y Note, escriba el contenido en el editor de markdown. Para Play, introduzca un **Display Name** y agregue archivos.
   - Para las acciones Play, haga clic en **Add File** y complete **Name**, **URL** (el enlace directo al archivo) y, en **Video Details**, las opciones **Thumbnail**, **Stream URL** (un enlace de Vimeo o YouTube para reproducir en el navegador), **Loop Video** y **Seconds** (la duración, oculta cuando hay bucle). Guarde el archivo y repita para una presentación de diapositivas.
3. Haga clic en **Save** en la acción. Aparece debajo de la sección con su tipo, una vista previa del contenido y el número de archivos.
4. Use las flechas arriba y abajo para reordenar secciones y acciones. Haga clic en el nombre de una sección o acción para editarla o eliminarla.

### Archivo OLF

- **Upload**: cargue en el creador un feed `.json` existente desde su computadora.
- **Download**: guarde el feed actual como `olf.json`.
- **Print Preview**: abra el mismo cuadro de diálogo de impresión que usan las iglesias, con los formatos **Lessons.church**, **Color Coded** y **Script**.
- **Play Media**: ejecute los archivos de cada acción Play en el Modo presentador para comprobar que las URL funcionan.

El JSON del feed actual se muestra debajo de los botones y se actualiza mientras edita.

### Cargar un feed por URL

Agregue `?feedUrl=` seguido de una URL de feed codificada para abrir directamente un feed alojado, por ejemplo `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. Esto es lo que hacen el elemento **Exportar a OLF** del menú **Compartir** de una lección y el botón **Vista previa / Imprimir** de un horario. Editar el feed cargado no cambia el origen; descárguelo para conservar sus cambios.

## Creador de Open Lesson List

Abra `https://lessons.church/tools/oll` para crear el catálogo que un proveedor externo publica en su URL de API.

1. Haga clic en **+ Program** e introduzca el **Id**, el **Name**, la **Image** y la **Description** (markdown). Los ID deben ser únicos dentro de su catálogo y estables con el tiempo, porque los horarios de las iglesias los almacenan.
2. En la fila del programa, haga clic en **+ Study** y complete los mismos cuatro campos.
3. En la fila del estudio, haga clic en **+ Lesson**. Además de **Id**, **Name**, **Image** y **Description**, una lección tiene los campos de **Parent take-home**: **Bottom line**, **Verse**, **Question** y **Optional note** (markdown). Déjelos vacíos si no tiene nada para los padres.
4. En la fila de la lección, haga clic en **+ Venue** e introduzca el **Id**, el **Name** y la **API Url** del lugar, la dirección que devuelve el feed OLF de ese lugar.
5. Reordene cualquier nivel con las flechas; haga clic en un nombre para editarlo o eliminarlo.
6. En **OLL File**, haga clic en **Download** para guardar `lessons.json`, o en **Upload** para seguir editando un catálogo guardado. `?feedUrl=` también funciona aquí.

Aloje el archivo descargado en una URL pública y entregue esa URL a las iglesias como la **API URL** del proveedor (consulte [Proveedores de terceros](./third-party-providers.md)).

:::warning
Ambas herramientas funcionan completamente en su navegador. No se guarda nada en Lessons.church; si recarga la página, se descarta el trabajo no guardado, así que descargue con frecuencia.
:::

## Artículos relacionados

- [Open Lesson Format](./open-lesson-format.md): especificación campo por campo
- [Proveedores de terceros](./third-party-providers.md): cómo una iglesia agrega su catálogo
- [Guías para voluntarios](../presenting/volunteer-guides.md): los formatos de impresión en Vista previa de impresión

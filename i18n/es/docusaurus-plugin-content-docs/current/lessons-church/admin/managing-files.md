---
title: "Administrar archivos y medios"
description: "Suba videos, diapositivas y materiales imprimibles a un programa, estudio o lección de Lessons.church usando paquetes, recursos, variantes, recursos multimedia y videos externos de Vimeo."
---

# Administrar archivos y medios

<div class="article-intro">

Cada video, presentación de diapositivas y material imprimible que usa una lección vive en la pestaña **Archivos** de un programa, estudio o lección. Los archivos se organizan en paquetes (el zip que descarga una iglesia), recursos (un elemento lógico, como "Video de la lección 1") y las variantes y recursos multimedia que contienen los archivos reales. Esta guía explica la estructura y cómo subir archivos en cada nivel.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Tenga permisos de administrador para Lessons.church (consulte la [descripción general de administración](./index.md))
- Tenga los archivos listos: MP4 o WebM para video, JPEG o PNG para diapositivas, PDF para materiales imprimibles

</div>

## Abrir la pestaña Archivos {#opening-the-files-tab}

1. En **Admin**, seleccione un programa en la columna izquierda. Para trabajar a nivel de estudio o de lección, haga clic en la tarjeta del estudio o en la fila de la lección.
2. En el panel derecho, haga clic en la pestaña **Archivos**. El encabezado muestra el nombre del elemento seguido de **Archivos** (por ejemplo, "Archivos de la lección 1").

Los archivos adjuntos a nivel de programa están disponibles para cada lección del programa; los archivos a nivel de estudio, para cada lección del estudio. Adjunte un archivo en el nivel más bajo que tenga sentido.

## Cómo se organizan los archivos {#how-files-are-organized}

- **Paquete** -- Un grupo con nombre de recursos, por ejemplo "Medios de la lección 1" o "Materiales imprimibles". Lessons.church crea un archivo zip por paquete, y ese zip es lo que aparece en la lista **Descargas** del lugar en la página de la lección.
- **Recurso** -- Un elemento dentro de un paquete, como "Video de cuenta regresiva" o "Diapositivas del versículo para memorizar". Las acciones Reproducir y Descargar apuntan a los recursos.
- **Variante** -- Una versión descargable de un recurso, como el MP4 en máxima resolución o el PDF. Las variantes se ofrecen para descargar y el reproductor las usa cuando no hay recursos multimedia.
- **Recurso multimedia** -- Una sola diapositiva o clip que usa solo el reproductor. Un recurso con varios recursos multimedia de imagen se reproduce como una presentación de diapositivas en el [Modo presentador](../presenting/presenter-mode.md); una acción Reproducir puede apuntar a un solo recurso multimedia o a **Todos** ellos.
- **Video externo** -- Un video de Vimeo al que se hace referencia por su ID en lugar de subirlo. Lessons.church lo transmite y mantiene actualizados los enlaces de descarga.

## Añadir un paquete {#adding-a-bundle}

1. Haga clic en el icono **+** del encabezado de Archivos (**Añadir paquete o video externo**) y elija **Añadir paquete**.
2. Introduzca un **Nombre del paquete** y haga clic en **Guardar**.

El paquete aparece bajo **Paquetes** con una línea de estado: **Aún no hay zip** hasta que tenga archivos, **Reconstrucción en cola** mientras se genera el zip, y **Zip listo** con la fecha de creación, su tamaño y un enlace **Descargar** cuando termina.

## Añadir un recurso {#adding-a-resource}

1. Expanda un paquete y haga clic en su icono **Añadir recurso** (+).
2. Elija el **Paquete** (puede mover un recurso a otro paquete en este nivel o en uno superior), introduzca un **Nombre del recurso** y establezca **Video en bucle** en **Sí** solo para los bucles de fondo que deban repetirse hasta que el líder avance.
3. Haga clic en **Guardar**. El recurso aparece dentro del paquete.

## Añadir variantes y recursos multimedia {#adding-variants-and-assets}

Expanda un recurso y haga clic en su icono **Añadir variante o recurso multimedia** (+). El menú ofrece:

- **Añadir variante (para descarga/reproductor)** -- Abre **Editar variante**. Introduzca un **Nombre de la variante** (por ejemplo, "PDF" o "1080p"), establezca **Oculto** en **Sí** si el archivo debe usarlo el reproductor pero no aparecer en la lista de descargas, haga clic en **Elegir archivo**, seleccione el archivo y haga clic en **Guardar**. Se muestra la barra de progreso de la subida y luego se guarda la variante.
- **Añadir recurso multimedia (solo para el reproductor)** -- Abre **Editar recurso multimedia**. Introduzca el **Orden** y el **Nombre del recurso multimedia**, elija el archivo y guarde. El formulario se vuelve a abrir para que añada la siguiente diapositiva; haga clic en **Cancelar** al terminar.
- **Añadir recursos multimedia en lote** -- Abre **Añadir recursos multimedia en lote**. Haga clic en **Elegir archivos**, seleccione muchas imágenes a la vez y haga clic en **Guardar**. Cada archivo se convierte en un recurso multimedia con el nombre de su archivo, numerado después de los recursos existentes.

Haga clic en el nombre de una variante o de un recurso multimedia para cambiarle el nombre, reemplazar su archivo o eliminarlo.

:::tip
Para una presentación de diapositivas, exporte las diapositivas como JPEG numerados y use **Añadir recursos multimedia en lote**. Lessons.church las ordena según el orden que seleccionó, así que nómbrelas 01, 02, 03 antes de subirlas.
:::

## Añadir un video externo {#adding-an-external-video}

1. Haga clic en el icono **+** del encabezado de Archivos y elija **Añadir video externo (Beta)**.
2. Introduzca un **Nombre del video**, deje **Proveedor** en **Vimeo**, pegue el **ID del video** de Vimeo (el número en la URL del video) y establezca **Video en bucle** si debe repetirse.
3. Haga clic en **Guardar**. El video aparece bajo **Videos externos** y se puede elegir como **Recurso** para las acciones Reproducir, donde se transmite desde Vimeo.

## Reconstruir un zip {#rebuilding-a-zip}

El zip de un paquete se reconstruye en segundo plano cuando cambian sus archivos. Si una iglesia informa de una descarga desactualizada, haga clic en el icono **Reconstruir zip** (actualizar) del paquete. Un mensaje confirma que la reconstrucción está en cola; normalmente termina en pocos minutos.

## Eliminar {#deleting}

Abra un paquete, recurso, variante o recurso multimedia y use su botón de eliminar. Eliminar un paquete o un recurso quita todo lo que contiene, así que la confirmación le advierte antes de continuar.

## Artículos relacionados {#related-articles}

- [Construir el contenido del lugar](./sections-roles-actions.md) -- Apunte las acciones Reproducir y Descargar a estos recursos
- [Descargas y materiales](../presenting/downloads.md) -- Cómo ven las iglesias los paquetes que publica
- [Administrar complementos](./managing-add-ons.md) -- Medios compartidos en todos los programas

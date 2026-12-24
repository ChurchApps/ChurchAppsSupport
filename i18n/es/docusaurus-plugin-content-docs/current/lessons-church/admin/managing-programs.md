---
title: "Gestionar programas"
description: "Crea y edita programas de currículo en el administrador de Lessons.church: imagen, estado en vivo, slug, descripciones, sección Acerca de, tráiler, categorías, archivos, estadísticas y caché."
---

# Gestionar programas

<div class="article-intro">

Los programas son los contenedores de nivel superior para el currículo en Lessons.church. Un programa representa una serie completa de currículo, por ejemplo, "Ark Kids" o "Youth Foundations". Esta guía cubre la creación, edición y organización de programas en el área de administración.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Tenga permisos de administrador para Lessons.church (consulte la [descripción general de Administración](./index.md))
- Prepare un nombre de programa, descripciones y una imagen en miniatura de 16:9

</div>

## Crear un programa

1. Abra **Admin**. La página **Administración de programas** se abre en **Programas**.
2. Haga clic en **Agregar programa** en el encabezado de la página (o en el icono **+** en la parte superior de la columna **Programas**).
3. Complete el formulario **Agregar programa** del panel derecho:
   - **Imagen del programa** -- Haga clic en el cuadro de imagen, haga clic en **Subir**, elija una imagen, ajuste el recorte 16:9 y haga clic en **Actualizar**. La imagen recortada se guarda a 1280x720 al guardar el programa.
   - **En vivo** -- **No** mantiene el programa oculto del sitio público mientras lo construye; cambie a **Sí** para publicarlo.
   - **Nombre del programa** -- Obligatorio. El nombre que se muestra (por ejemplo, "Ark Kids").
   - **URL Slug** -- Un identificador compatible con URL (por ejemplo, "ark-kids"). La vista previa **URL del programa** debajo muestra la dirección resultante. Si otro programa ya usa el slug, una advertencia lo nombra; cambie el slug, o presione **Guardar** de nuevo para conservarlo.
   - **Descripción en una línea** -- El resumen breve que se muestra en los listados y en la franja de la página de inicio.
   - **Descripción** -- La descripción completa que se muestra encima de los estudios en la página del programa. Se admite Markdown.
   - **Sección Acerca de** -- Información sobre el proveedor. Aparece bajo **Acerca de** en la barra lateral de cada lección del programa.
   - **URL de incrustación de video** -- Una dirección de incrustación como `https://www.youtube.com/embed/...` o `https://player.vimeo.com/video/...`. Cuando está establecida, la página del programa muestra un botón **Ver tráiler**.
4. Haga clic en **Guardar**.

Su nuevo programa aparece en la columna **Programas** y, una vez que esté en vivo y tenga estudios y lecciones en vivo, en el sitio público.

## Editar un programa

1. Haga clic en el programa en la columna **Programas**. Su formulario **Editar programa** se abre en el panel.
2. Actualice cualquiera de los campos y haga clic en **Guardar**, o en **Cancelar** para descartar los cambios.
3. Para eliminar el programa, haga clic en el botón **Eliminar programa** (icono de papelera) y confirme. Un programa que todavía tiene estudios o archivos no se puede eliminar; elimine esos elementos primero.

## Organizar estudios dentro de un programa

Con un programa seleccionado, la columna central muestra sus estudios como tarjetas con su número de lecciones. Haga clic en **Agregar estudio** para crear uno, o haga clic en una tarjeta para expandir sus lecciones y editarla. Consulte [Gestionar estudios](./managing-studies.md) para más detalles.

## Categorías de estudios

Si su programa tiene muchos estudios, agrúpelos en **categorías** que aparecen como pestañas en la página pública del programa. Haga clic en **Editar categorías** en el encabezado de **Editar programa** para abrir la página de categorías. Consulte [Categorías de estudios](./study-categories.md).

## Archivos a nivel de programa

Haga clic en la pestaña **Archivos** en el panel del programa para adjuntar paquetes, recursos y videos externos que aplican a todo el programa, por ejemplo, un documento de alcance y secuencia, un manual para voluntarios o un video de cuenta regresiva que se reproduce en cada lección. Cualquier sede del programa puede usarlos. Consulte [Gestionar archivos y medios](./managing-files.md).

## Estadísticas

Haga clic en el icono **Ver estadísticas** junto a **Agregar estudio** para abrir las estadísticas de descargas del programa. Consulte [Estadísticas](./statistics.md).

## Limpiar la caché

Las páginas públicas se guardan en caché durante hasta una hora. Guardar un programa limpia la caché automáticamente; si un cambio todavía no aparece, haga clic en **Limpiar caché** en el encabezado de la página. Un mensaje confirma **Caché limpiada**.

:::tip
Elija un nombre de programa descriptivo y escriba una descripción en una línea clara. Esto es lo primero que las iglesias ven al explorar la biblioteca de currículo, así que un buen resumen les ayuda a decidir si el programa es adecuado para sus necesidades.
:::

## Artículos relacionados

- [Categorías de estudios](./study-categories.md) -- Agrupe los estudios en pestañas
- [Gestionar estudios](./managing-studies.md) -- Agregue estudios al programa
- [Gestionar archivos y medios](./managing-files.md) -- Archivos a nivel de programa

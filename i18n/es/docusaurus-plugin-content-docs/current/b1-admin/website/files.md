---
title: "Archivos"
description: "Suba, explore y administre imágenes y documentos para el sitio web de su iglesia en B1 Admin, incluida la vinculación de almacenamiento externo para obtener más espacio."
---

# Archivos

<div class="article-intro">

La página de Archivos es el repositorio central de todos los recursos multimedia y documentos que usa el sitio web de su iglesia. Desde aquí puede subir, explorar y administrar cada imagen, documento y archivo multimedia que necesite su sitio.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Complete la [configuración inicial](./initial-setup.md) de su sitio web
- Optimice las imágenes antes de subirlas para que las páginas carguen más rápido
- Prepare sus archivos en formatos web comunes (PNG, JPG, PDF, etc.)

</div>

## Subir archivos {#uploading-files}

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sitio web** y haga clic en **Archivos**.
2. Haga clic en **Subir archivos** en la parte superior de la página, o en **Elegir archivo** en el panel **Subir archivos** de la derecha, y seleccione uno o más archivos de su computadora.
3. Los archivos se suben en cuanto los selecciona, uno tras otro (una barra de progreso muestra el archivo que se envía), y aparecen en la tabla de archivos. Si uno falla, por ejemplo porque el almacenamiento está lleno, la subida se detiene ahí y muestra el nombre del archivo y el motivo; los archivos ya enviados permanecen en la tabla y los demás siguen en la lista para que pueda intentarlo de nuevo. Un solo archivo puede tener hasta 25 MB; si es más grande, se rechaza con un error de carga.

El panel Subir archivos también muestra cuánto almacenamiento está usando. Se incluyen 100 MB gratis; cuando se llenan, los botones de subida se ocultan hasta que elimine archivos o agregue espacio. Para obtener más, vincule su propio Google Drive, Dropbox o bucket de S3 compatible en **Configuración**, en la sección **Almacenamiento de archivos**. Los archivos se guardan entonces en su cuenta vinculada, y el panel muestra **Almacenado en su cuenta vinculada**.

:::tip
Para mejores resultados, optimice las imágenes antes de subirlas. Los archivos más pequeños ayudan a que su sitio web cargue más rápido para los visitantes. Herramientas como TinyPNG o Squoosh pueden comprimir imágenes sin una pérdida de calidad notable.
:::

## Explorar archivos {#browsing-files}

La tabla de archivos enumera cada archivo subido con su **Nombre** y su **Tamaño**. Haga clic en el nombre de un archivo para abrirlo en una nueva pestaña. Antes de subir, dé a los archivos nombres claros y descriptivos para que su equipo pueda encontrarlos rápidamente.

## Usar archivos en su sitio web {#using-files-on-your-website}

1. Busque el archivo en la tabla de archivos.
2. Haga clic en **Copiar enlace** para copiar la URL del archivo (el botón cambia a **Enlace copiado**). Puede pegar esta URL en elementos de imagen, enlaces de descarga o en cualquier otro lugar que acepte una URL de archivo.
3. Los archivos que sube aquí están disponibles para usarse en todas las páginas y bloques de contenido de su sitio web.

:::info
Al construir páginas en [Gestionar páginas](./managing-pages.md), puede hacer referencia a cualquier archivo subido aquí mediante su URL. Así todo su contenido multimedia queda organizado en una sola ubicación central.
:::

## Eliminar archivos {#deleting-files}

1. Busque el archivo que desea quitar en la tabla de archivos.
2. Haga clic en **Eliminar** junto a él y confirme para quitarlo de forma permanente de su biblioteca.
3. Asegúrese de que el archivo no se esté usando en ninguna página antes de eliminarlo, ya que esto romperá los enlaces o imágenes que lo referencian.

:::warning
Los archivos eliminados no se pueden recuperar. Verifique dos veces que un archivo ya no esté en uso en ninguna página antes de quitarlo.
:::

## Próximos pasos {#next-steps}

- [Gestionar páginas](./managing-pages.md) -- Agregue sus archivos subidos a las páginas del sitio web
- [Apariencia](./appearance.md) -- Personalice el tema visual de su sitio

---
title: "Feed de podcast"
description: "Publique sus sermones como podcast desde B1 Admin: encuentre la URL de su feed, añada archivos de audio a los sermones, conozca lo que incluye el feed y envíelo a Apple Podcasts o Spotify."
---

# Feed de podcast

<div class="article-intro">

B1 Admin genera automáticamente un feed RSS de podcast para su iglesia. Cualquier sermón que tenga adjunto un archivo directo de audio o video se convierte en un episodio, para que los miembros puedan seguir sus sermones en Apple Podcasts, Spotify o cualquier otra aplicación de podcasts. No hay nada que activar; solo necesita adjuntar audio a sus sermones y entregar la dirección del feed a los directorios en los que quiera aparecer.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar servicios** en la sección **Contenido** de su rol. Consulte [Roles y permisos](../settings/roles-permissions.md) si no tiene acceso.
- Al menos un sermón con una **URL del archivo de audio** (o un enlace directo a un archivo `.mp3`, `.m4a` o `.mp4`). La mayoría de los directorios rechazan un feed sin episodios.
- Suba su **Logotipo para fondo claro** en [Apariencia](../website/appearance.md#logo-and-branding); se usa como imagen del podcast.

</div>

## Encontrar la URL de su feed {#finding-your-feed-url}

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Sermones** y haga clic en **Sermones**.
2. En la columna de la derecha, debajo del panel **Listas de reproducción**, busque el panel **Feed de podcast**. Muestra la dirección de su feed, que termina en `/sermons/rss/` seguido del ID de su iglesia, y la indicación "Envíe esta URL a Apple Podcasts / Spotify. Solo se incluyen los sermones con un archivo de audio o video."
3. Haga clic en el icono de copiar junto a la dirección. "URL del feed de podcast copiada" confirma que está en su portapapeles.

El feed es público y no necesita inicio de sesión, así que puede pegarlo en cualquier aplicación de podcasts para previsualizarlo antes de enviarlo a algún lugar.

## Qué sermones se incluyen {#which-sermons-are-included}

El feed se construye a partir de su biblioteca pública de sermones cada vez que una aplicación de podcasts lo solicita, así que siempre está actualizado. Un sermón se convierte en episodio cuando:

- Tiene una **URL del archivo de audio**, o su enlace de video es un archivo multimedia directo que termina en `.mp3`, `.m4a` o `.mp4`. Los sermones que solo incrustan un reproductor de YouTube, Vimeo o Facebook se dejan fuera, porque las aplicaciones de podcasts necesitan un archivo descargable.
- Su **Fecha de publicación** es hoy o anterior, o no tiene fecha de publicación. Un sermón programado para una fecha futura se une al feed en esa fecha.

Cada episodio lleva el **Título**, la **Descripción**, la **Fecha de publicación**, la **Duración total del sermón** (que se muestra como duración del episodio) y la **Miniatura** (como imagen del episodio) del sermón. Los episodios aparecen del más reciente al más antiguo.

:::info
Las URL permanentes de transmisión en vivo apuntan a un reproductor en vivo y no a un archivo, así que se dejan fuera del feed.
:::

## Título del feed e imagen {#feed-title-and-artwork}

El título y el autor del podcast son el nombre de su iglesia, tal como está configurado en [Configuración de la iglesia](../settings/church-settings.md). La imagen del programa es su **Logotipo para fondo claro** de **Sitio web > Apariencia**; los directorios de podcasts esperan una imagen cuadrada de al menos 1400 x 1400 píxeles, así que un logotipo ancho puede ser rechazado o recortado por algunos directorios. El feed se publica en inglés y en la categoría **Religion & Spirituality > Christianity**.

## Añadir audio a un sermón {#adding-audio-to-a-sermon}

Hay tres formas de colocar un archivo reproducible en un sermón:

- **Pegue un enlace.** Abra el sermón con **Editar** y pegue un enlace directo a un archivo MP3 o M4A en **URL del archivo de audio (para podcast)**, luego haga clic en **Guardar**. El enlace debe apuntar al archivo en sí (normalmente termina en `.mp3` o `.m4a`), no a una página de podcast ni a una dirección de feed. Consulte [Detalles del sermón](./managing-sermons.md#sermon-details).
- **Suba un archivo.** Abra un sermón que ya esté guardado, haga clic en **Subir audio** debajo del cuadro **URL del archivo de audio**, elija un archivo MP3 o M4A (de hasta 25 MB), y la URL se completará por usted. Haga clic en **Guardar**.
- **Importe un podcast existente.** Si sus sermones ya se publican como podcast en otro lugar, elija **Agregar sermón > Importación masiva > Feed RSS de podcast** para incorporar los episodios como sermones de audio de una sola vez. Consulte [Importar episodios de podcast](./bulk-import.md#importing-podcast-episodes).

Un sermón puede tener tanto un video (para su sitio web y su aplicación) como un archivo de audio (para el feed); el feed usa el archivo de audio.

## Enviar su feed {#submitting-your-feed}

Cada directorio le pide la dirección del feed una vez y luego revisa por su cuenta si hay episodios nuevos.

1. **Apple Podcasts** -- Inicie sesión en Apple Podcasts Connect, añada un programa nuevo con un feed RSS y pegue la URL de su feed. Apple revisa los programas nuevos antes de publicarlos.
2. **Spotify** -- En Spotify for Podcasters, elija la opción para añadir un podcast que ya aloja y pegue la URL de su feed; confirma la propiedad por correo electrónico.
3. **Otras aplicaciones y directorios** (Amazon Music, Pocket Casts, Overcast, etc.) -- Cada uno tiene una opción de "añadir un podcast por RSS" que acepta la misma URL.

Después de estar publicado, los sermones nuevos aparecen en cada aplicación la próxima vez que lea su feed, normalmente en pocas horas desde la fecha de publicación del sermón.

:::tip
Complete la **Duración total del sermón** y una **Miniatura** de forma casi cuadrada en cada sermón antes de publicar. Las aplicaciones de podcasts muestran la duración en sus listas de episodios y usan la miniatura como imagen del episodio.
:::

## Feed de podcast, importación de podcast y el elemento Podcast {#podcast-feed-podcast-import-and-the-podcast-element}

B1 tiene tres funciones de podcast que son fáciles de confundir:

- **Feed de podcast** (esta página) publica *sus* sermones *hacia afuera*, a las aplicaciones de podcasts.
- **Importación de feed RSS de podcast** en la [Importación masiva](./bulk-import.md#importing-podcast-episodes) copia los episodios de un podcast que ya tiene *hacia adentro* de su biblioteca de sermones como sermones de audio.
- El elemento **Podcast** en el [editor de páginas del sitio web](../website/page-editor.md) muestra los episodios de cualquier feed externo en una página de su sitio web, sin añadirlos a su biblioteca.

## Artículos relacionados {#related-articles}

- [Administrar sermones](./managing-sermons.md) -- Añada sermones y adjunte archivos de audio
- [Importación masiva](./bulk-import.md) -- Importe los episodios de un podcast existente
- [Apariencia](../website/appearance.md) -- Suba el logotipo que se usa como imagen del podcast
- [Sermones (miembros)](../../b1-church/content/sermons.md) -- Cómo escuchan los miembros los sermones de audio en la aplicación

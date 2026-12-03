---
title: "Explorar sermones en tu sitio web de B1.church"
sidebar_label: "Sermones"
description: "Explora y mira los sermones grabados de la biblioteca de tu iglesia en el sitio de B1.church, agrupados en series o listas de reproducción. No se necesita iniciar sesión."
---

# Sermones

<div class="article-intro">

La página de Sermones te permite explorar y ver los sermones grabados de tu iglesia. La biblioteca de sermones de tu iglesia se muestra con el aspecto y el diseño que tu iglesia ha configurado, así que el estilo coincidirá con la identidad de marca de tu iglesia.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- No se requiere inicio de sesión para ver los sermones. La página de Sermones es de acceso público.
- Tu iglesia debe haber agregado contenido de sermones a través de su portal de administración.

</div>

## Explorar sermones en el sitio web {#browsing-sermons-on-the-website}

1. Ve a la página **Sermones** desde la navegación del sitio de tu iglesia.
2. La página se abre en **Listas de reproducción**: una tarjeta para cada serie de sermones de tu iglesia, con su imagen y título.
3. Haz clic en una lista de reproducción para ver los sermones que contiene, cada uno con su imagen y título.
4. Haz clic en un sermón para reproducirlo en la página (un sermón sin enlace de video abre sus detalles sin reproductor).

Los botones sobre la lista (**Listas de reproducción**, luego el nombre de la lista, luego el título del sermón) te permiten volver un paso atrás. Tu iglesia puede elegir otros diseños para su página de sermones -- una cuadrícula o lista de sermones, o el último sermón destacado arriba -- con un botón **Atrás** después de reproducir uno. Los sermones pueden estar alojados como video en plataformas como YouTube, Vimeo o Facebook.

Cada sermón también tiene su propia página en `/sermons/` seguido del ID del sermón, que puedes compartir o guardar como marcador. Muestra el video (o un reproductor de audio si el sermón es solo de audio), el nombre de la serie, el título, la fecha y la descripción. Debajo del reproductor, **Compartir** envía la dirección de la página ("Enlace copiado al portapapeles" si tu dispositivo no puede compartir), y un sermón con una **URL del archivo de audio** también muestra **Descargar audio**, que guarda el archivo de audio con el título del sermón en un solo toque, incluso cuando el audio está alojado en su servicio de podcast y no subido a B1.

Para llegar siempre al sermón más nuevo, usa `/sermons/latest` en el sitio de tu iglesia (por ejemplo, `https://yourchurch.b1.church/sermons/latest`). Abre la página del sermón con la fecha de publicación más reciente, así que el mismo enlace se mantiene actualizado cada semana. Si tu iglesia aún no tiene sermones, abre la página de Sermones.

Un sermón sin imagen propia muestra en su lugar la imagen de su serie (lista de reproducción), en su página, en las vistas previas de enlaces cuando se comparte la página, y en el portal de miembros.

:::info Fuente de podcast
Los sermones de tu iglesia también se publican como una fuente de podcast (RSS). Las aplicaciones de podcast y los lectores de fuentes pueden encontrarla desde la página de cualquier sermón. El personal la configura en [Feed de podcast](../../b1-admin/sermons/podcast-feed.md).
:::

## Sermones en el portal de miembros {#sermons-in-the-member-portal}

La pantalla **Sermones** del portal de miembros (`/mobile/sermons`) se organiza como una sola página con secciones:

- **Ver lo más reciente** en la parte superior abre el sermón más nuevo. Cuando tu iglesia está en vivo, cambia a **Ver en vivo** y abre la [transmisión en vivo](./live-streaming.md).
- **Más reciente** -- el sermón más nuevo con su imagen, serie, fecha y duración.
- **En vivo** -- se muestra cuando una transmisión está en vivo o comienza en las próximas 24 horas, con la hora del próximo servicio. Tócalo para abrir la transmisión.
- Las filas **En vivo** muestran la descripción del sermón del servicio con una insignia roja **En vivo** mientras está en vivo, o "Próximo servicio ·" y la hora en caso contrario.
- **Recientes** -- los próximos tres sermones. Toca **Todos los sermones** para ver cada sermón, filtrar por año con las pastillas de años (se muestran cuando hay más de un año; **Todos** quita el filtro), o buscar en títulos y descripciones de todos los años ("No hay sermones que coincidan con tu búsqueda." cuando no hay ninguno).
- **Series** -- las tres series más nuevas de tu iglesia con la cantidad de sermones de cada una. Toca **Todas las series** para ver la lista completa, o toca una serie para abrirla: la página de la serie muestra cuántos sermones tiene y los enumera del más nuevo al más antiguo, así que el último aparece arriba. **Reproducir desde el inicio** abre el primer sermón (el más antiguo) de la serie, para que puedas seguir una serie de enseñanzas en orden.

Toca un sermón para abrirlo. El nombre de la serie bajo el título es un enlace a la serie. Toca la imagen o **Ver sermón** para reproducirlo, **Compartir** para enviar el enlace del propio video (o la dirección de la página en el caso de un sermón solo de audio: "Enlace copiado al portapapeles" si tu dispositivo no puede compartir), o **Abrir enlace** para abrir el video en su propio sitio (desactivado cuando no hay enlace de video). Un sermón con una **URL del archivo de audio** también muestra **Escuchar**, que reproduce el audio directamente en la aplicación, y **Descargar audio**, que guarda el episodio en su teléfono; los sermones solo de audio se marcan como **Audio** en las listas de sermones. Si su iglesia publica sus sermones como podcast, un administrador puede incorporar los episodios como sermones de audio con [Importación masiva](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), para que el podcast se reproduzca directamente en la pestaña Sermones. Reproducir el video detiene el audio y viceversa. Debajo hay una sección **Acerca de** con la descripción y una lista **En esta serie** con hasta tres otros sermones de la serie, con un enlace **Todos en la serie**.

:::tip
Si buscas una transmisión en vivo en lugar de un sermón grabado, consulta la página de [Transmisión en vivo](./live-streaming.md).
:::

## Disponibilidad {#availability}

La página de Sermones está disponible cuando tu iglesia ha agregado contenido de sermones a través de su portal de administración. Si no ves un enlace **Sermones** en la navegación de tu iglesia, es posible que esta función aún no esté configurada. Comunícate con el administrador de tu iglesia para más información.

---
title: "Apariencia"
description: "Configure colores, fuentes, espaciado, logotipo y navegación de su sitio web de iglesia en B1 Admin, además de widgets, analítica GA4, redirecciones y CSS personalizado."
---

# Apariencia

<div class="article-intro">

La página de Apariencia le permite personalizar el aspecto general de su sitio web de iglesia. Desde los colores y las fuentes hasta el espaciado y el CSS personalizado, puede controlar todos los aspectos visuales de su sitio desde un solo lugar.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Complete la [configuración inicial](./initial-setup.md) de su sitio web
- Tenga listo el logotipo de su iglesia en formato PNG, con fondo transparente y una relación de aspecto de 4:1
- Conozca los colores de marca de su iglesia (valores hexadecimales) si tiene una guía de estilo

</div>

## Acceder a la configuración de apariencia {#accessing-appearance-settings}

1. En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda) y expanda **Sitio web**.
2. Haga clic en **Apariencia**.
3. Se carga la página **Estilos del sitio**. La tarjeta **Tema, fuentes y pie de página** muestra la lista **Configuración de estilos** a la izquierda y una vista previa de un sitio de ejemplo a la derecha. Como indica la página, es un sitio de ejemplo con sus colores, fuentes y logotipos, no su contenido real; también aplica su CSS personalizado para que pueda comprobar su efecto. Debajo están las tarjetas **Anuncio y widgets** y **Redirecciones y analítica**.

Si su iglesia tiene más de un sitio web, use el selector de sitios del encabezado para elegir el sitio cuyos estilos está editando. Consulte [Apariencia y varios sitios web](#appearance-and-multiple-websites).

## Paleta de colores {#color-palette}

1. Haga clic en **Paleta de colores** en el panel Configuración de estilos.
2. En **Color Values** verá los cinco **Colores base** -- **Claro** (el tono más claro, para fondos de sección), **Acento claro** (acento suave para fondos discretos), **Acento** (acento principal para botones y destacados), **Acento oscuro** (acento profundo para encabezados y enlaces) y **Oscuro** (el tono más oscuro, para el texto del cuerpo) -- y los **Colores semánticos**: **Primario** (botones y enlaces principales), **Secundario**, **Éxito**, **Advertencia** y **Error**. Los colores base son las muestras que se ofrecen en todas partes en el editor de páginas; los colores semánticos determinan las opciones de **Color** del elemento **Botón enlace** y los mensajes de estado. **Primario** también colorea los botones integrados de su sitio público y de las páginas incrustadas (por ejemplo, los botones de los formularios de donación, registro e inscripción); si no hay un Primario guardado, usan su color **Acento**.
3. Haga clic en cualquier muestra de color para abrir el selector de color. Arrastre el selector o escriba un valor hexadecimal para elegir su color.
4. La **Vista previa de combinaciones de color** muestra cada par de sus colores base como fondo y texto, para que vea cuáles se leen bien juntos.
5. Use las **Paletas sugeridas** (dieciséis esquemas prediseñados, de **Paleta 1** a **Paleta 16**) para empezar con un esquema de color ya diseñado. Al hacer clic en una paleta, solo se cargan sus cinco colores base en el editor; sus colores semánticos se conservan.
6. Haga clic en **Guardar paleta** para aplicar sus colores al sitio, o en **Cancelar** para descartarlos.

## Tipografía {#typography}

1. Haga clic en **Fuentes** en el panel Configuración de estilos.
2. Haga clic en el botón **Fuente de encabezados** o **Fuente del cuerpo** para abrir el explorador **Seleccionar una fuente**, que enumera las Google Fonts por popularidad, diez por página, cada una con una línea de **Muestra** en esa fuente. Escriba en **Buscar** para encontrar una fuente por nombre, o use el **Filtro por categoría** (**Serif**, **Sans Serif**, **Display**, **Handwriting** o **Monospace**). Haga clic en una fuente para elegirla. También puede hacer clic en una de las **Combinaciones de fuentes populares** -- parejas de Open Sans, Montserrat, Oswald, Roboto, Poppins, Playfair Display, Lato, Raleway e Inter -- para establecer ambas fuentes a la vez. La **Vista previa de tipografía** muestra los encabezados y el texto del cuerpo con sus elecciones actuales.
3. Haga clic en **Guardar fuentes** para aplicar sus elecciones de fuente.
4. Para ajustar la jerarquía de tamaños de Encabezado 1 a Encabezado 4, haga clic en **Escala tipográfica** en el panel Configuración de estilos. Establezca el **Tamaño base (px)** del texto del cuerpo (de 12 a 24, predeterminado 16), el multiplicador de **Escala de tipos** que se aplica a cada nivel de encabezado (de 1.1 a 2, predeterminado 1.25) y la **Altura de línea** del texto del cuerpo (de 1 a 2.5, predeterminado 1.6). La **Vista previa** muestra el tamaño en píxeles resultante de cada encabezado y del texto pequeño. Haga clic en **Guardar tipografía**.

## Espaciado {#spacing}

1. Haga clic en **Escala de espaciado** en el panel Configuración de estilos.
2. Ajuste los seis **Valores de espaciado** en píxeles: **Extra pequeño** (predeterminado 4), **Pequeño** (8), **Mediano** (16), **Grande** (24), **Extra grande** (32) y **2X grande** (48). Los **Ejemplos prácticos** de abajo -- una fila de iconos, una tarjeta, una sección hero y un banner de ancho completo -- se redibujan mientras escribe, para que vea cómo afecta cada valor al diseño.
3. Haga clic en **Guardar espaciado** para aplicar los valores en todo su sitio. Estos son también los pasos a los que se ajustan los controles de espaciado del editor de páginas.

## Logotipo y marca {#logo-and-branding}

1. Haga clic en **Logotipo** en el panel Configuración de estilos.
2. En **Logotipos principales**, haga clic en **Subir logotipo para fondo claro** y **Subir logotipo para fondo oscuro** (o en **Editar ...** para reemplazar uno). Cada uno abre una herramienta de recorte fijada a una forma de 4:1 y guardada a 1280 x 320 píxeles, así que use un logotipo horizontal con fondo transparente.
3. En **Recursos de SEO y del navegador**, suba una **Imagen para redes sociales** para las vistas previas de enlaces (recortada a 1200 x 630) y un **Favicon** para el icono de la pestaña del navegador (cuadrado, guardado a 400 x 400; se crea automáticamente una copia pequeña de 16 x 16). La imagen para redes sociales es la que aparece cuando alguien comparte un enlace a su sitio en Facebook, en un mensaje de texto o en otra aplicación. Se recorta a una forma horizontal de 1200 x 630 píxeles, y se guarda exactamente como se recortó, llenando toda la vista previa sin borde.
4. Opcionalmente, escriba un **Nombre corto de la PWA** (de hasta 12 caracteres): es el nombre que aparece debajo del icono de la aplicación de su iglesia cuando alguien la agrega a la pantalla de inicio de su teléfono.
5. Haga clic en **Guardar cambios**. Las imágenes subidas no se guardan hasta que usted guarda, así que si intenta cerrar o recargar la pestaña del navegador antes, el navegador le advertirá que tiene cambios sin guardar.

Los logotipos los comparten todos los sitios web de su iglesia, así como su aplicación y los materiales impresos, como las hojas de asistencia.

:::tip
Para mejores resultados, use un logotipo en formato PNG con fondo transparente. Así se verá bien tanto en fondos claros como oscuros, en su sitio web y en la [aplicación móvil](../settings/mobile-app.md).
:::

## Estilos de navegación {#navigation-styles}

Personalice los colores de la barra de navegación de su sitio web, tanto para el modo sólido como para el transparente:

1. Haga clic en **Navegación** en el panel Configuración de estilos.
2. Configure los colores de **Encabezado (sólido)** y **Encabezado sobre el hero (transparente)**.
3. Haga clic en **Guardar navegación** para aplicar los colores de navegación.

Para instrucciones detalladas, consulte [Estilos de navegación](./navigation-styles.md).

## Pie de página del sitio {#site-footer}

Haga clic en **Pie de página del sitio** en el panel Configuración de estilos para abrir su pie de página en el editor de bloques (la primera vez, B1 crea para usted un bloque vacío llamado **Site Footer**). Constrúyalo como cualquier sección de página (por ejemplo, su dirección, los horarios de servicio y los enlaces a redes sociales) y haga clic en **Salir** cuando termine. El pie de página aparece en la parte inferior de cada página que use el diseño **Encabezado y pie de página**; hasta que le agregue contenido, los visitantes ven un pie de página predeterminado con su logotipo para fondo oscuro, el nombre de la iglesia y la dirección. Cada uno de sus sitios web tiene su propio pie de página. También puede llegar al pie de página desde cualquier página del editor mediante **Más** (⋮) > **Editar pie de página del sitio**. Consulte [Su pie de página del sitio es un bloque](./blocks.md#your-site-footer-is-a-block).

## Anuncio y widgets {#announcement--widgets}

Los widgets del sitio aparecen en todas las páginas, flotando sobre el contenido de la página:

- **Barra de anuncios** -- Una barra descartable en la parte superior de su sitio para mensajes con fecha límite, como un evento próximo o un cambio de horario de servicio.
- **Lanzador** -- Un botón flotante que abre un menú de acceso rápido, por ejemplo, enlaces para dar una ofrenda, registrarse o ver el boletín.

1. Busque la tarjeta **Anuncio y widgets** debajo de la Configuración de estilos.
2. Para la **Barra de anuncios**, marque **Habilitado** y complete el **Texto**, una **URL del enlace** y el **Texto del enlace** opcionales, y el **Color de fondo** y el **Color del texto**. Establezca una **Fecha de inicio** y una **Fecha de fin** para mostrar la barra solo durante ese período. Marque **Scroll the text across the bar** para mantener la barra en una línea y mover el mensaje (y su enlace) de derecha a izquierda. El desplazamiento se pausa mientras un visitante pasa el cursor sobre la barra, la presiona o navega con el tabulador hasta su enlace, y los visitantes cuyo dispositivo está configurado para reducir el movimiento ven la barra normal con el texto ajustado.
3. Para el **Lanzador**, marque **Habilitado**, luego haga clic en **Agregar acción** por cada enlace (hasta cinco) y asigne una **Etiqueta**, una **URL** y un **Icono**. Elija su **Posición** (abajo a la derecha o abajo a la izquierda) y su **Color**.
4. Haga clic en **Guardar**.

Desmarque **Habilitado** y haga clic en **Guardar** para desactivar un widget. Estos widgets se aplican a todos los sitios web de su iglesia.

## Redirecciones y analítica {#redirects--analytics}

La tarjeta **Redirecciones y analítica** (debajo de la Configuración de estilos) contiene dos opciones no relacionadas, pero que se necesitan con frecuencia:

- **Analítica** -- Agregue su **ID de medición de GA4** (formato `G-XXXXXXXXXX`) y haga clic en **Guardar** para dar seguimiento al tráfico de visitantes de su sitio web. El mismo ID también registra las vistas de página en la aplicación B1 de su iglesia (el portal de miembros en `/mobile`, incluida la aplicación instalada), etiquetadas con un `display_mode` de `installed` o `browser`, para que pueda distinguir en Google Analytics las visitas desde la aplicación instalada de las visitas desde el navegador.
- **Redirecciones** -- Asigne una ruta de URL antigua a una nueva, para que los enlaces a una página que movió o renombró sigan funcionando en lugar de dar error 404. Escriba la **Ruta de origen** antigua y la **Ruta de destino** nueva, y luego haga clic en **Agregar**. La redirección se guarda de inmediato y aparece en la lista encima de los campos; haga clic en su icono de eliminar para quitarla. Las rutas se guardan en minúsculas, con una barra inicial y sin barra final. Ambas rutas son obligatorias, no pueden ser iguales, y una iglesia puede tener hasta 200 redirecciones. Una redirección también tiene prioridad sobre las páginas integradas de B1 (`/sermons`, `/stream`, `/donate`, `/bible` y `/votd`), así que puede enviar esa dirección a otro lugar (por ejemplo, a su propia página de sermones o a un canal de YouTube). No reemplaza una página que usted haya creado en la misma dirección. Elimine primero esa página si quiere que la redirección se aplique.

## CSS y JavaScript personalizados {#custom-css-and-javascript}

1. Haga clic en **CSS y JavaScript** en el panel Configuración de estilos.
2. Agregue **CSS personalizado** para reemplazar los estilos predeterminados en una personalización avanzada. Para elegir una sección o elemento, asígnele una **CSS class** en el [editor de páginas](./page-editor.md#section-styles) y escriba aquí una regla para esa clase.
3. Agregue **Custom HTML** para códigos de seguimiento u otros scripts. Estos scripts también se cargan en la app de miembros de su iglesia, salvo que haya guardado scripts separados para la app en [App JavaScript](../settings/mobile-app.md#app-theme). Por ejemplo, si agrega Logos RefTagger aquí, las referencias bíblicas de las publicaciones de [Noticias](/docs/b1-church/content/news) abiertas en la app también se etiquetan.
4. Use las secciones **Ejemplos comunes de CSS** y **Ejemplos comunes de JavaScript** para fragmentos ya preparados, y luego haga clic en **Guardar cambios**.

:::warning
El CSS personalizado es potente, pero puede romper el diseño de su sitio si se usa incorrectamente. La mayoría de las iglesias pueden lograr el aspecto que desean con los controles integrados de color, fuente y espaciado. Use CSS personalizado solo si se siente cómodo con el desarrollo web.
:::

:::info
Su sitio aplica una Política de seguridad de contenido que bloquea los scripts en línea de cualquier otro origen. El campo **HTML personalizado** de aquí, y el [elemento HTML](./page-editor.md#using-the-html-element) de páginas individuales, son las excepciones de confianza: el código que guarda allí se ejecuta tal cual, así que pegue solo scripts de fuentes en las que confíe (etiquetas de analítica, widgets de chat y similares).
:::

## Temas de estilo {#style-themes}

Si quiere un punto de partida rápido, las **Paletas sugeridas** de la sección Paleta de colores ofrecen temas prediseñados con colores coordinados. Haga clic en uno para cargarlo, ajuste cualquier color que desee y luego haga clic en **Guardar paleta**. Una [plantilla de sitio](./site-templates.md) también establece un par de paleta y fuentes, pero solo en un sitio que nunca haya guardado una paleta.

## Apariencia y varios sitios web {#appearance-and-multiple-websites}

Si su iglesia administra [más de un sitio web](./managing-pages.md#multiple-websites), las configuraciones de **Paleta de colores**, **Fuentes**, **Escala tipográfica**, **Escala de espaciado**, **Navegación**, **CSS y JavaScript** y **Pie de página del sitio** pertenecen al sitio seleccionado en el selector de sitios. Un sitio nuevo empieza mostrando los estilos del sitio web principal; la primera vez que guarde cualquiera de estas configuraciones para él, obtiene su propia copia y, desde entonces, los dos sitios pueden divergir.

Las configuraciones de **Logotipo**, **Anuncio y widgets** y **Redirecciones y analítica** las comparten todos los sitios web de su iglesia.

## Próximos pasos {#next-steps}

- [Gestionar páginas](./managing-pages.md) -- Cree y organice las páginas de su sitio web
- [Archivos](./files.md) -- Suba recursos multimedia para su sitio

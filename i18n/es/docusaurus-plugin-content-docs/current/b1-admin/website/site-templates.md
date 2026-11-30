---
title: "Plantillas de sitio y páginas con IA"
description: "Cree rápidamente un sitio web de iglesia en B1: genere un conjunto de páginas a partir de una plantilla de sitio, o describa una página y deje que la IA redacte sus secciones para que usted las edite."
---

# Plantillas de sitio y páginas con IA

<div class="article-intro">

No tiene que empezar cada página desde una sección en blanco. Una **plantilla de sitio** crea un sitio inicial completo -- varias páginas con secciones ya preparadas y enlaces de navegación correspondientes -- en un solo paso. El tipo de página **IA** redacta una sola página a partir de una breve descripción de lo que desea, usando lo que B1 ya sabe de su iglesia. Ambas opciones le dan páginas normales que luego termina en el [editor de páginas](./page-editor.md).

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar contenido** (content.edit)
- Complete el nombre y la dirección de su iglesia en [Configuración de la iglesia](../settings/church-settings.md); las plantillas y la IA los usan en las páginas que crean
- Si su iglesia tiene más de un sitio web, elija primero el sitio correcto en el selector de sitios; las páginas se crean en el sitio seleccionado

</div>

## Empezar desde una plantilla de sitio {#site-templates}

1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Sitio web** y haga clic en **Páginas**.
2. Haga clic en **Empezar desde una plantilla** (junto a **Añadir página**). El cuadro de diálogo **Empezar desde una plantilla** enumera cada plantilla con una pequeña vista previa de su página de inicio en los colores de la plantilla, una descripción de una línea y cuántas páginas crea.
3. Haga clic en una plantilla para abrir su vista de detalle. Muestra una vista previa de cada página que va a construir. Una página que ya tenga en la misma ruta (por ejemplo, un `/about` existente) aparece marcada como **Ya existe** y aparece la nota *Las páginas que ya tiene no se modifican.* Debajo de las vistas previas, *Estos enlaces se añadirán a su menú de navegación.* enumera los enlaces de navegación nuevos para su sitio.
4. Haga clic en **Crear sitio**. El cuadro de diálogo muestra **Creando Inicio...**, **Creando Nosotros...**, y así sucesivamente mientras trabaja; haga clic en **Atrás** para elegir otra plantilla o en **Cancelar** para salir sin crear nada.
5. Cuando termina, se abre la primera página creada en su pantalla de vista previa. Haga clic en **Editar contenido** para empezar a reemplazar el texto de ejemplo y las imágenes.

### Qué crea cada plantilla {#what-each-template-creates}

Cada plantilla construye sus páginas con la misma biblioteca de [plantillas de sección](./page-editor.md#adding-a-section) (encabezado principal, bienvenida, horarios de servicio, encuéntrenos, conozca al equipo, etcétera), organizadas de forma diferente y con un esquema de colores distinto. Los enlaces de navegación marcados como "solo enlace" apuntan a las páginas integradas de B1 y no crean una página personalizada.

| Plantilla | Descripción | Páginas creadas | Enlaces de navegación |
|---|---|---|---|
| **Clásica** | Tipografía serif tradicional y una paleta azul marino profundo. | Inicio, Nosotros, Planee su visita | Inicio, Nosotros, Visita, Sermones (solo enlace), Donar (solo enlace) |
| **Sencilla** | Páginas limpias y sin recargo que cargan rápido. | Inicio, Nosotros | Inicio, Nosotros, Donar (solo enlace) |
| **Moderna** | Tarjetas redondeadas y una paleta índigo brillante. | Inicio, Nosotros, Conéctese | Inicio, Nosotros, Conéctese, Sermones (solo enlace), Donar (solo enlace) |
| **Enfocada en visitantes** | Construida alrededor de planear una primera visita. | Inicio, Planee su visita, Nosotros | Inicio, Visita, Nosotros, Sermones (solo enlace), Donar (solo enlace) |
| **Comunidad** | Cálida y verde, con los grupos al frente. | Inicio, Conéctese, Nosotros, Planee su visita | Inicio, Conéctese, Nosotros, Visita, Donar (solo enlace) |
| **Medios primero** | Audaz y oscura, construida alrededor de los sermones y la transmisión. | Inicio, Nosotros | Inicio, Nosotros, Sermones, En vivo, Donar (los tres solo enlace) |
| **Herencia** | Neutros cálidos y tipografía clásica para una iglesia establecida. | Inicio, Nosotros | Inicio, Nosotros, Sermones (solo enlace), Donar (solo enlace) |

Las páginas se crean en `/`, `/about`, `/visit` y `/connect`. Las entradas de solo enlace apuntan a `/sermons`, `/donate` y `/stream`, que B1 genera a partir de su [biblioteca de sermones](../sermons/managing-sermons.md), de la [donación en línea](../donations/online-giving-setup.md) y de la [transmisión en vivo](../sermons/live-streaming.md).

:::info
Una plantilla aplica sus colores y fuentes solo a un sitio que nunca haya tenido una paleta de colores guardada. Una vez que guarde su propia paleta en [Apariencia](./appearance.md), aplicar una plantilla no cambia sus colores ni fuentes. Las plantillas nunca sobrescriben páginas que ya tiene, y un enlace de navegación se omite cuando ya existe uno con la misma ruta o el mismo texto.
:::

:::tip
Las plantillas son un punto de partida, no un compromiso. Después de aplicar una, puede añadir, quitar y reordenar secciones, [cambiar una sección a otro diseño](./page-editor.md#switching-a-sections-layout) y cambiar cada color y fuente.
:::

## Generar una página con IA {#ai}

El tipo de página **IA** redacta un primer borrador de una página -- sus secciones, encabezados, texto y fotos -- a partir de una descripción que usted escribe.

1. En la pantalla **Páginas**, haga clic en **Añadir página**.
2. En **Tipo de página**, haga clic en **IA**.
3. Introduzca el **Título de la página**. La ruta de la página se crea a partir del título, igual que con cualquier otra página.
4. En el cuadro de descripción, describa la página que desea. El texto dice: *Describa la página que desea. Los detalles reales (fechas, horarios, nombres, para quién es) la mejoran. Lo que deje fuera se completará con una suposición razonable para que usted la edite.* La descripción debe tener al menos 10 caracteres. El cuadro de diálogo ofrece tres ejemplos:
   - *Cree una página de inicio acogedora con el nombre de nuestra iglesia, la declaración de misión, los horarios de servicio y un botón de donación*
   - *Haga una página de ministerios que muestre nuestro grupo de jóvenes, el equipo de adoración y el alcance comunitario con fotos*
   - *Haga una página de contacto con un mapa de nuestra ubicación, número de teléfono, formulario de correo electrónico y enlaces a redes sociales*
5. Haga clic en **Guardar**. Una barra de progreso recorre **Reuniendo información de la iglesia...**, **Planeando la estructura de su página...**, **Generando 5 secciones...** (con el número de secciones planeadas), **Creando secciones y elementos de la página...** y **Abriendo su nueva página...** mientras se planea y redacta la página.
6. La nueva página se abre en su pantalla de vista previa. Haga clic en **Editar contenido** para revisar cada sección, corregir lo que la IA supuso y reemplazar las fotos de archivo por las suyas.

### Lo que usa la IA {#what-the-ai-uses}

Junto con su descripción, el generador recibe el nombre y la dirección de su iglesia, la paleta de colores de su sitio, sus horarios de servicio y sus grupos cuando los haya configurado, y si deben buscarse fotos. Primero planea el diseño de la página, luego redacta cada sección, y completa los datos que no puede conocer (el nombre de un pastor, una fecha) con un marcador verosímil que usted debe revisar y editar.

Si su sitio no tiene páginas todavía cuando genera una, la IA también elige una paleta inicial y un par de fuentes para el sitio y los guarda en [Apariencia](./appearance.md). Un sitio que ya tiene páginas conserva su aspecto actual.

### Si falla la generación {#if-generation-fails}

El cuadro de diálogo muestra el problema encima del cuadro de descripción; por ejemplo *Por favor, proporcione una descripción detallada (al menos 10 caracteres).*, *Error al generar el esquema de la página* o *Todas las secciones fallaron al generarse. Por favor, inténtelo de nuevo.* Si la generación falla, no se crea nada; ajuste la descripción y haga clic en **Guardar** de nuevo.

:::warning
Lea con atención una página redactada por IA antes de publicarla. Está escrita para sonar terminada, así que un detalle supuesto (una hora, un nombre, un número de teléfono) puede parecer correcto aunque no lo sea. Use **Configuración de página** para añadir una [meta descripción](./managing-pages.md#page-settings) cuando el contenido esté completo.
:::

## Artículos relacionados {#related-articles}

- [Administrar páginas](./managing-pages.md): configuración de página, navegación y los demás tipos de página
- [Usar el editor de páginas](./page-editor.md): termine las páginas que creó una plantilla o la IA
- [Apariencia](./appearance.md): cambie los colores y fuentes que estableció una plantilla
- [Referencia de elementos](./element-reference.md): configuración de cada elemento que contienen las secciones generadas

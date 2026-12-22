---
title: "Referencia de elementos"
description: "Cada elemento del editor de páginas de B1 Admin con cada una de sus configuraciones: diseño, texto, multimedia, datos de la iglesia, donaciones, formularios, calendarios e incrustados avanzados."
---

# Referencia de elementos

<div class="article-intro">

Los elementos son los bloques de construcción que coloca en una sección del [editor de páginas](./page-editor.md). Esta página enumera cada elemento del panel **Agregar elementos** y cada configuración de su grupo **Contenido**, para que sepa qué hace cada campo antes de completarlo. Los grupos **Estilo** y **Animación** son iguales para la mayoría de los elementos y se describen una sola vez al final.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar contenido** (content.edit) para abrir el editor
- Lea primero [Uso del editor de páginas](./page-editor.md) para saber cómo agregar, seleccionar, mover y dar estilo a los elementos
- Suba las fotos y documentos que planea usar en [Archivos](./files.md); los botones **Seleccionar foto** de abajo abren la misma galería. Su pestaña **Stock Photos** también le permite buscar fotos gratuitas de Pexels y, bajo **Website templates · AI-generated images**, las doce imágenes generadas por IA que usan las [plantillas de sitio](./site-templates.md) (escribir un término de búsqueda también las filtra). Al elegir una foto buscada o de plantilla se abre la herramienta de recorte para que la encuadre primero.

</div>

## Cómo funcionan las configuraciones de los elementos

Haga clic en un elemento para seleccionarlo: aparece una barra de herramientas flotante encima de él y su configuración se abre en el panel de la derecha (al hacer doble clic también se abre la configuración). El panel tiene:

- **Visibilidad:** interruptores en la parte superior, **Ocultar en escritorio** y **Ocultar en móvil**, que ocultan el elemento solo en ese tamaño de pantalla.
- **Contenido**: los campos propios del elemento, enumerados abajo para cada elemento.
- **Estilo**: anulaciones por elemento de espaciado, tamaño, borde, color y fuente (consulte [Grupo de estilo](#style-group)).
- **Animación**: un efecto que se reproduce cuando el elemento aparece al desplazarse (consulte [Grupo de animación](#animation-group)).
- **Avanzado**: un cuadro **CSS class** (consulte [Grupo avanzado](#advanced-group)).

Haga clic en **Save** al final del panel para conservar sus cambios, o en **Cancel** para descartarlos. **Delete** elimina el elemento; el enlace **Duplicate** del encabezado del panel crea una copia justo después. Si hace clic en otro elemento mientras el panel tiene cambios sin guardar, el editor pregunta **Discard changes?**; elija **Keep editing** o **Discard**.

Los campos marcados como «rich text» abren una barra de formato para encabezados, texto en negrita y cursiva, listas, enlaces y alineación. Todo lo que escriba allí se guarda como HTML.

:::info
El panel **Agregar elementos** clasifica los elementos en pestañas: **Comunes** (elementos de diseño y de contenido), **Multimedia**, **Iglesia** (elementos que toman datos del resto de B1) y **Avanzados**. **Todos** muestra todo, y una pestaña **Bloques** aparece cuando tiene al menos un [bloque reutilizable](./blocks.md). Los encabezados siguientes siguen esas pestañas.
:::

## Comunes: elementos de diseño

### Fila

Divide una sección en columnas lado a lado. Coloque otros elementos en cada columna.

- **Opciones comunes**: **Mitades** (dos columnas iguales), **Tercios**, **Cuartos**, **Quintos** (cinco columnas iguales) o **Personalizado**.
- **Personalizado**: una tabla con una fila por columna. El **Ancho** de cada columna se expresa en doceavos de la página (de **1 - 1/12th** a **12 - Full**). Haga clic en **Add Column** o en **Remove** para cambiar el número de columnas. Los anchos deben sumar 12; la tabla muestra **Total: 12/12** en verde cuando lo hacen, y la fila no se puede guardar hasta entonces.
- **Make all columns the same width** -- se muestra con **Personalizado**. Márquela para dibujar todas las columnas con el mismo ancho en el escritorio, sin importar los anchos que elija; es útil para cinco o siete columnas, que los doceavos no pueden dividir en partes iguales.
- **Vista previa**: una barra de color que muestra los anchos resultantes de las columnas.
- **Mostrar tamaños móviles**: abre la tabla **Customize Mobile Layout**, con un **Mobile Width** para cada columna (**12 - whole** de forma predeterminada, para que las columnas se apilen en los teléfonos). Los anchos móviles no necesitan sumar 12; por ejemplo, dos columnas configuradas en 6 quedan una al lado de la otra en un teléfono.
- **Mostrar orden móvil**: abre la tabla **Customize Mobile Order**, donde asigna a cada columna su posición **Mobile Order**; así, por ejemplo, una columna de foto se muestra arriba de su texto en los teléfonos aunque en el escritorio esté a la derecha.

Cambiar el número de columnas agrega o quita columnas de la página; el contenido de una columna eliminada se borra.

### Caja

Un contenedor con estilo que agrupa otros elementos. Coloque elementos dentro de la caja.

- **Esquinas redondeadas**: redondea las esquinas de la caja.
- **Translúcida**: hace que el fondo de la caja sea parcialmente transparente para que se vea la sección detrás.
- En el grupo **Estilo**, una caja también tiene el mismo selector **Colores actuales** que una sección: una pestaña **Sugeridos** con combinaciones de la paleta, y una pestaña **Personalizado** con **Tipo de fondo** (**Color**, **Imagen** o **Video de YouTube**), **Color del encabezado**, **Color del texto** y **Color del enlace**. Con un fondo de imagen también puede hacer clic en la imagen para establecer su **Punto focal**, y configurar una **Opacidad del fondo** y un **Color de superposición**. Consulte [Estilos de sección](./page-editor.md#section-styles) para saber qué hace cada uno.

### Carrusel

Rota entre un conjunto de diapositivas a todo el ancho. Cada diapositiva es un contenedor: use los puntos debajo del carrusel en el editor para cambiar a una diapositiva y luego coloque elementos en ella.

- **Altura (px)**: la altura del carrusel (250 de forma predeterminada).
- **Diapositivas**: cuántas diapositivas tener. Al subir el número se agregan diapositivas vacías; al bajarlo se eliminan las últimas diapositivas y su contenido.
- **Animación**: **Desvanecer** o **Deslizar** entre diapositivas.
- **Reproducción automática**: avanza automáticamente. Cuando está activada, configure el **Intervalo entre diapositivas (segundos)** (4 de forma predeterminada).

### Espacio en blanco

Un espaciador vacío.

- **Altura (px)**: qué tan alto es el espacio (25 de forma predeterminada).

## Comunes: elementos de contenido

### Texto

Un bloque de texto con formato.

- **Alineación del texto**: **Izquierda**, **Centro** o **Derecha**.
- El editor de texto enriquecido para el contenido en sí. Use aquí los estilos de encabezado para los encabezados de su página; el [verificador de accesibilidad](./accessibility-checker.md) revisa estos encabezados cuando comprueba el orden de los encabezados.

### Texto con foto

Texto junto a (o encima o debajo de) una imagen.

- **Seleccionar foto**: elija una imagen de su galería o suba una.
- **Etiqueta de la foto**: el texto alternativo de la imagen, que leen los lectores de pantalla y que se muestra si la imagen no puede cargarse. El verificador de accesibilidad lo exige siempre que haya una foto.
- **Posición de la foto**: **Izquierda**, **Derecha**, **Arriba** o **Abajo** del texto.
- **Alineación del texto**: **Izquierda**, **Centro** o **Derecha**.
- El editor de texto enriquecido para el texto.

### Tarjeta

Una tarjeta con título, imagen, texto y un enlace opcional.

- **Seleccionar foto** y **Etiqueta de la foto**: la imagen de la tarjeta y su texto alternativo.
- **URL del enlace (opcional)**: adonde enlazan la foto y el título. El verificador de accesibilidad advierte si una tarjeta tiene un enlace pero no tiene título ni texto.
- **Alineación del título**: alineación del título (centrado de forma predeterminada).
- **Título**: el encabezado de la tarjeta.
- **Alineación del texto** y el editor de texto enriquecido para el cuerpo de la tarjeta.

### Expandible

Una pregunta que se expande para mostrar su respuesta, para contenido de estilo preguntas frecuentes. Agregue un Expandible por cada pregunta.

- **Tipo de encabezado**: **Encabezado** muestra el título como un encabezado pequeño con una flecha; **Enlace** lo muestra como un enlace centrado.
- **Título**: la pregunta o etiqueta en la que hacen clic los visitantes.
- El editor de texto enriquecido para la respuesta.
- **Color del icono**: el color de la flecha de expansión.

### Elemento de característica con icono

Un icono con un titular breve y una descripción, para destacar ministerios o características.

- **Elegir icono**: abre el selector de iconos.
- **Título**: el titular.
- El editor de texto enriquecido para la descripción.
- **Color del icono**.
- **Tamaño del icono**: **Pequeño**, **Mediano** o **Grande**.
- **Alineación del texto**.

### Testimonio

Una o más citas con su atribución.

- **Modo de visualización**: **Mostrar todos** enumera cada cita; **Rotar** muestra una a la vez y se desvanece a la siguiente cada pocos segundos (se queda quieto para los visitantes que hayan pedido a su dispositivo que reduzca el movimiento).
- **Citas**: haga clic en **Add Quote** por cada una y complete **Seleccionar foto** (opcional), **Quote**, **Author** y **Role** (por ejemplo, "Miembro desde 2015"). Use el icono de papelera para quitar una cita.

### Iconos de redes sociales

Iconos con enlace a los perfiles de redes sociales de su iglesia. Solo se muestran las redes que complete.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast**: un enlace para cada una. Para **WhatsApp**, use un enlace `https://wa.me/` con su número o un enlace de invitación a un grupo.
- **Estilo del icono**: **Relleno** (círculo de color con un icono blanco) o **Contorno** (círculo con borde).
- **Tamaño**: **Pequeño**, **Mediano** o **Grande**.
- **Alineación**: **Izquierda**, **Centro** o **Derecha**.
- **Color**: el color del círculo (relleno) o del icono y el borde (contorno).

### Cuenta regresiva

Un temporizador que cuenta hasta una fecha o hasta su próximo servicio semanal.

- **Modo**: **Servicio semanal** cuenta hasta la próxima ocurrencia de un **Día de la semana** y **Hora** (domingo a las 10:00 de forma predeterminada) en la hora local del visitante, y luego vuelve a empezar para la semana siguiente aproximadamente una hora después de que comienza el servicio. **Fecha específica** cuenta hasta una **Fecha objetivo** y hora.
- **Título**: un encabezado opcional encima del temporizador.
- **Texto al completarse**: se muestra cuando llega la hora (por defecto, "¡Comenzando ahora!").
- **Mostrar días** y **Mostrar horas**: desmárquelos para ocultar esos recuadros y contar solo en las unidades más pequeñas.

### Estadísticas

Una fila de números grandes con etiquetas.

- **Columnas**: 2, 3 o 4 por fila.
- **Estadísticas**: haga clic en **Add Stat** por cada número y complete **Prefijo** (por ejemplo `$`), **Valor**, **Sufijo** (por ejemplo `+` o `%`) y **Etiqueta** (por ejemplo "Miembros").

### Tabla

Filas y columnas de datos sencillos.

- **Filas** y **Columnas**: el tamaño de la cuadrícula. Escriba un número y pulse Intro o haga clic fuera para cambiar el tamaño; las celdas nuevas empiezan vacías y las celdas eliminadas se borran.
- **La primera fila es encabezado**: **Sí** da estilo de encabezados de columna a la primera fila.
- **Formato de texto**: **Sí** le permite dar formato a las celdas (negrita, enlaces, listas). Haga clic en una celda para abrir su editor y en **Done** para cerrarlo. **No** muestra cuadros de texto simples.
- **Tamaño**: altura de fila **Mediana** o **Pequeña**.
- La cuadrícula de celdas debajo de la configuración es donde escribe el contenido.

### Botón de enlace

Un botón de llamado a la acción.

- **Texto**: la etiqueta del botón. El verificador de accesibilidad advierte si el botón tiene una URL pero no tiene texto.
- **URL**: adonde lleva (una ruta de página como `/visit` o una dirección completa).
- **Variante**: **Contenido** (sólido), **Contorno** o **Solo texto** (sin fondo ni borde).
- **Color**: **Primario**, **Secundario**, **Error**, **Advertencia**, **Información** o **Éxito**, tomados de los [colores semánticos de su paleta](./appearance.md#color-palette).
- **Forma**: **Predeterminada del tema**, **Cuadrada**, **Redondeada** o **Píldora**.
- **Alineación**: **Predeterminada**, **Izquierda**, **Centro** o **Derecha** dentro de la columna.
- **Elegir icono**: agrega un icono junto a la etiqueta desde el selector de iconos; **No icon** lo quita.
- **Abrir en una pestaña nueva**.
- **Ancho completo**: estira el botón a lo ancho de su columna.
- **Segundo botón (opcional)**: un **Texto** y una **URL** para un segundo botón que se muestra junto al primero, con el mismo color y forma. Una vez que complete cualquiera de los dos, también puede elegir su propia **Variante** (**Contorno** de forma predeterminada), **Elegir icono** y **Abrir en una pestaña nueva**. Deje ambos en blanco para un solo botón.

## Multimedia

### Imagen

Una sola imagen, opcionalmente con enlace.

- **Seleccionar foto**: elija de su galería o suba una.
- **Etiqueta de la foto**: el texto alternativo. Lo exige el verificador de accesibilidad.
- **URL del enlace (opcional)**: convierte la imagen en un enlace.
- **Abrir enlace en una pestaña nueva**.
- **No cambiar el tamaño de la imagen**: muestra la imagen en su tamaño natural en lugar de escalarla para que quepa en la columna.
- **Activar visor de imágenes**: al hacer clic en la imagen se abre a pantalla completa. Se desactiva automáticamente mientras haya una **URL del enlace** configurada.
- **Alineación de la imagen**: **Izquierda**, **Centro** o **Derecha**.

### Video

Un reproductor de video incrustado.

- **Tipo**: **YouTube** o **Vimeo**.
- **ID**: solo el ID del video, no la dirección completa. En YouTube es la parte que sigue a `watch?v=` (por ejemplo `dQw4w9WgXcQ`); en Vimeo es el número que sigue a `vimeo.com/`.

### Galería

Una cuadrícula de fotos.

- **Diseño**: **Cuadrícula** (las fotos conservan su forma), **Mampostería** (un diseño de columnas escalonadas), **Cuadrado** (cada foto recortada en cuadrado) o **Ancho** (cada foto recortada en un rectángulo ancho).
- **Columnas**: 2, 3 o 4.
- **Espaciado**: separaciones **Pequeño**, **Mediano** o **Grande**.
- **Fotos**: haga clic en **Add Photo**, luego en **Select Image** (o pegue una **URL de imagen**), y complete **Texto alternativo** y una **Leyenda** opcional. El verificador de accesibilidad marca las fotos de la galería que no tienen texto alternativo. Use el icono de papelera para quitar una foto.

### Ubicación

Un mapa centrado en una dirección.

- **Dirección**: el lugar que se geocodifica y en el que se centra el mapa (por ejemplo `City Hall, New York, NY`).
- **Etiqueta**: una etiqueta para el marcador, como el nombre de su iglesia; el marcador solo se muestra cuando esto está configurado.
- **Nivel de zoom**: un control deslizante de 8 (ciudad) a 20 (edificio); empieza en 15.

## Iglesia

### Logotipo

El logotipo de su iglesia, tomado de [Apariencia](./appearance.md#logo-and-branding). Aquí no hay nada que subir.

- **URL del enlace (opcional)**: adonde enlaza el logotipo, como `/`.

### Sermones

Su biblioteca de sermones.

- **Diseño**: **Explorar (listas de reproducción)** es el explorador interactivo completo (lista de reproducción, luego sermón, luego video). **Cuadrícula** y **Lista** muestran un conjunto plano de sermones, y **Destacado más reciente** muestra una tarjeta grande con su sermón más nuevo.
- Para **Cuadrícula**, **Lista** y **Destacado más reciente**: **Lista de reproducción** limita los sermones a una [lista de reproducción](../sermons/playlists.md) (**Todas las listas** de forma predeterminada); **Número de sermones** (solo en cuadrícula y lista, 6 de forma predeterminada); **Mostrar títulos** y **Mostrar fechas**.

### Podcast

Episodios de un feed de podcast, cada uno con un reproductor de audio, un enlace **Descargar** y un botón **Compartir** que envía la página del episodio (o su archivo de audio cuando el feed no tiene un enlace a la página).

- **URL del feed RSS del podcast**: la dirección del feed de Apple Podcasts, Spotify for Creators, Buzzsprout o similar. No se muestra nada hasta que esto esté configurado.
- **Episodios a mostrar**: 10 de forma predeterminada.
- **Mostrar fechas** y **Mostrar descripciones**.

Este elemento sirve para destacar cualquier podcast en su sitio. Para publicar sus propios sermones como podcast, consulte [Gestionar sermones](../sermons/managing-sermons.md#your-podcast-feed).

### Transmisión

El reproductor de su [transmisión en vivo](../sermons/live-streaming.md).

- **Modo**: **Solo video**, o **Video e interacción** para incluir el chat junto al video.
- **Contenido fuera de línea**: qué mostrar cuando no está en vivo: **Próximo horario de servicio** (una cuenta regresiva hasta el próximo servicio), **Ocultar** (nada) o **Bloque** (un [bloque reutilizable](./blocks.md) que elige de la lista **Bloque** que aparece).

### Donación

Un formulario de donación completo en la página. Requiere que las [donaciones en línea](../donations/online-giving-setup.md) estén configuradas.

- **Opciones de donación**: **Permitir donativos únicos (una vez)** y **Permitir donativos recurrentes**. Desmarque uno para ofrecer solo el otro.
- **Opciones de fondos**: **Mostrar selector de fondos a los donantes**; **Limitar a fondos específicos** (elija los [fondos](../donations/funds.md) que los donantes pueden elegir; déjelo vacío para permitir todos); **Fondo predeterminado** (preseleccionado al cargar la página). Oculte el selector de fondos y configure un fondo predeterminado para enviar todos los donativos de esta página a un solo fondo.

### Enlace de donación

Botones que abren su página de donaciones con un monto y un fondo ya elegidos.

- **URL**: la página que contiene su elemento **Donación**, normalmente `/donate`.
- **Texto**: el encabezado encima de los botones (por defecto "DONAR AHORA").
- **Fondos**: el fondo al que da cada botón.
- **Montos de donación**: escriba un **Monto** y haga clic en **Add** por cada monto sugerido, hasta cinco. Haga clic en la x de una etiqueta para quitarla.

### Formulario

Incrusta uno de sus [formularios](../forms/creating-forms.md).

- **Seleccionar**: el formulario que se muestra. Solo aparecen los formularios independientes (se omiten los formularios asociados a personas o grupos). Si todavía no tiene ninguno, el panel enlaza a **Create a new form**. Si el formulario tiene una [foto de encabezado](../forms/creating-forms.md#adding-a-header-photo), se muestra encima de las preguntas.

### Calendario

Eventos de un calendario de grupo o de un calendario seleccionado. Consulte [Uso del elemento Calendario](./page-editor.md#using-the-calendar-element) para el recorrido completo.

- **Seleccionar**: **Calendario de grupo** o **Calendario seleccionado**, y luego **Seleccionar calendario**.
- **Mostrar**: **Calendario mensual** o **Próximos eventos**.
- Para **Próximos eventos**: **Diseño** (**Cuadrícula** o **Deslizable (automático)**), **Número de eventos** (12 de forma predeterminada) y, para un calendario seleccionado, **Insignia de grupo** (**Oculta** o **Mostrar el grupo en cada evento**).
- **Solo eventos con la etiqueta**: muestra solo los eventos que llevan esta etiqueta; déjelo vacío para mostrar todos los eventos.

### Lista de grupos

Fichas de sus grupos públicos.

- **Etiqueta**: muestra solo los grupos con esta etiqueta (por ejemplo `Small Groups`); déjelo vacío para todos los grupos públicos.
- **Diseño**: **Cuadrícula** o **Deslizable (automático)** (consulte [Diseños deslizables](./page-editor.md#scrolling-layouts)).

### Explorador de grupos

Un directorio de sus grupos con búsqueda y filtros.

- **Encabezado (opcional)**: se muestra encima de la fila de filtros, por ejemplo "Encuentre un grupo".
- **Categoría predefinida (opcional)**: restringe el directorio a una categoría; esto también oculta el menú desplegable de categorías.
- **Etiqueta predefinida (opcional)**: lo restringe a los grupos con una etiqueta (**Cualquier etiqueta** de forma predeterminada).
- **Mostrar cuadro de búsqueda** y **Mostrar menú de categorías**: **Sí** o **No**.
- **Diseño**: **Cuadrícula** o **Deslizable (automático)**.

### Progreso de campaña

Una barra de progreso en vivo para una meta de donaciones.

- **Fondo**: el fondo cuyos donativos cuentan para la meta.
- **Monto de la meta**: el objetivo. El porcentaje solo se muestra cuando hay una meta configurada.
- **Título**: encabezado opcional.
- **Fecha de inicio** y **Fecha de fin**: solo cuentan los donativos dentro de este periodo; déjelas vacías para contar todo.
- **Mostrar montos**: desmárquelo para mostrar solo el porcentaje, sin los montos recaudados y de la meta.
- **URL de donación**: agrega un botón **Dar** debajo de la barra que abre esta dirección.

### Cuadrícula de personal

Tarjetas con fotos de los miembros de un grupo.

- **Grupo**: el grupo que se muestra. Su configuración **Mostrar lista de miembros en el sitio web** debe estar en **Sí** (consulte [Configurar los ajustes del grupo](../groups/creating-groups.md#configuring-group-settings)); de lo contrario, no se muestra nada.
- **Columnas**: 2, 3 o 4.
- **Mostrar roles**: muestra la etiqueta de rol de cada líder.

### Horarios de servicio

El calendario de servicios de sus campus, tomado de su configuración de asistencia.

- **Título**: el encabezado (por defecto "Horarios de servicio").
- **Mostrar campus**: desmárquelo para ocultar los nombres de los campus, por ejemplo en una iglesia de un solo campus.

## Avanzados

### HTML

Su propio marcado, para widgets y incrustados de terceros.

- **Contenido HTML**: el marcado que se renderiza. Cualquier etiqueta `<script>` que incluya aquí se ejecuta en el sitio en vivo.
- **JavaScript (sin la etiqueta script)**: código de script que se ejecuta cuando carga la página. Consulte [Uso del elemento HTML](./page-editor.md#using-the-html-element) para la advertencia que aparece si pega aquí una dirección web sola.

### Página incrustada

Otra página web que se muestra en un marco.

- **Origen**: la dirección completa de la página.
- **Altura (px)**: la altura del marco (1000 de forma predeterminada).

## Bloques

Un elemento **Bloque** es un [bloque reutilizable](./blocks.md) colocado en una página. Su única configuración es **Bloque**, el bloque que se muestra. Edite el bloque en sí desde **Sitio web > Bloques** para cambiar lo que aparece en todos los lugares donde se usa.

## Grupo de estilo {#style-group}

El grupo **Estilo** le permite anular el aspecto de un solo elemento sin tocar el resto del sitio. Los estilos se enumeran bajo tres plataformas —**Todos**, **Solo escritorio** y **Solo móvil**— y haga clic en **Agregar un estilo** bajo la plataforma que quiera. Cada estilo es una **Propiedad** y un valor; haga clic en un estilo existente para cambiarlo, y use **Eliminar** en el formulario del estilo para quitarlo.

Las propiedades que se ofrecen dependen del elemento. La lista completa es:

| Propiedad | Valor |
|---|---|
| **Color del borde**, **Color de fondo**, **Color** | Un color del selector |
| **Radio del borde**, **Ancho del borde** | Píxeles |
| **Estilo del borde** | ninguno, sólido, punteado, discontinuo, doble, ranurado, en relieve, hundido, saliente |
| **Familia de fuente** | Un nombre de fuente, como `Roboto` |
| **Tamaño de fuente**, **Altura de línea** | Píxeles |
| **Estilo de fuente** | normal o cursiva |
| **Altura**, **Ancho**, **Ancho mínimo**, **Altura mínima**, **Ancho máximo**, **Altura máxima** | Píxeles |
| **Margen**, **Margen superior**, **Margen derecho**, **Margen inferior**, **Margen izquierdo** | Píxeles de espacio fuera del elemento |
| **Relleno**, **Relleno superior**, **Relleno derecho**, **Relleno inferior**, **Relleno izquierdo** | Píxeles de espacio dentro del elemento |
| **Sombra de texto** | **Desplazamiento X - px**, **Desplazamiento Y - px**, **Radio de desenfoque - px** y un color (configure el desenfoque en 0 para quitar la sombra) |

Los elementos de texto (Texto, Elemento de característica con icono, Iconos de redes sociales) ofrecen solo fuente, color, espaciado y sombra de texto; los elementos de diseño y multimedia también ofrecen opciones de tamaño y borde. **Enlace de donación** ofrece solo estilos de borde.

:::tip
También puede arrastrar los márgenes y rellenos de un elemento directamente en la página. Seleccione el elemento y arrastre los controladores azules (margen) o naranjas (relleno) de sus bordes; el valor se ajusta a los pasos de espaciado (xs, sm, md, lg, xl, xxl) y una sugerencia muestra el paso y sus píxeles. Para cambios en todo el sitio, use [Apariencia](./appearance.md) en lugar de dar estilo a los elementos uno por uno.
:::

## Grupo de animación {#animation-group}

- **Animación al mostrar**: **Ninguna**, **Deslizar a la izquierda**, **Deslizar a la derecha**, **Deslizar hacia arriba**, **Deslizar hacia abajo**, **Aparecer gradualmente**, **Crecer**, **Encoger**, **Pulso**, **Colorear** o **Enfocar**. El efecto se reproduce cuando el elemento aparece al desplazarse.
- **Velocidad al mostrar**: **Lenta**, **Normal** o **Rápida**.

Haga clic en **Update** en el formulario de animación para aplicarla y luego en **Save** del elemento.

## Grupo avanzado {#advanced-group}

Cada elemento tiene un grupo **Avanzado** con un solo campo, **CSS class**: nombres de clase separados por espacios que se agregan al elemento en su sitio. Escriba las reglas correspondientes en **Custom CSS** en [Apariencia](./appearance.md#custom-css-and-javascript) para dar estilo al elemento, o a varios elementos que compartan una clase, de maneras que el grupo **Estilo** no ofrece. Las secciones tienen el mismo campo **CSS class** (vea [Estilos de sección](./page-editor.md#section-styles)).

## Artículos relacionados

- [Uso del editor de páginas](./page-editor.md): agregue, mueva y dé estilo a secciones y elementos
- [Bloques reutilizables](./blocks.md): cree el contenido una vez y colóquelo en muchas páginas
- [Verificador de accesibilidad](./accessibility-checker.md): lo que revisa el editor antes de publicar
- [Archivos](./files.md): suba las fotos y documentos que usan sus elementos

---
title: "Verificador de accesibilidad"
description: "Ejecute la verificación de accesibilidad del editor de páginas de B1 Admin para encontrar texto alternativo faltante, bajo contraste de color, problemas de orden de encabezados y enlaces vacíos antes de publicar."
---

# Verificador de accesibilidad

<div class="article-intro">

El editor de páginas incluye una verificación de accesibilidad integrada que revisa su página en busca de los problemas más comunes que impiden que visitantes con lectores de pantalla o baja visión la usen. Se ejecuta sobre el contenido del editor, le señala la sección que necesita atención y le indica qué cambiar.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Abra una página o un bloque en el [editor de páginas](./page-editor.md)
- Necesita el permiso **Editar contenido** (content.edit)

</div>

## Ejecutar la verificación {#running-the-check}

1. En la barra de herramientas del editor, haga clic en el icono **Verificar accesibilidad** (la figura con los brazos extendidos, a la derecha de **Añadir contenido**). Cuando la página tiene problemas, el icono lleva una insignia naranja con el número, y su información emergente dice *N problemas de accesibilidad por revisar*.
2. El panel **Accesibilidad** se abre a la derecha con el subtítulo **Corrija esto antes de publicar su página**. La barra superior muestra los totales como *N errores* y *N advertencias*.
3. Los problemas se agrupan bajo **Página completa** (problemas que pertenecen a la página en su conjunto, como un H1 faltante) y luego **Sección 1**, **Sección 2**, etc., en el orden de la página. Cada problema muestra una etiqueta de regla -- **Falta texto alternativo**, **Contraste bajo**, **Orden de encabezados** o **Texto de enlace vacío** -- y una oración que explica exactamente qué corregir.
4. Haga clic en el icono **Mostrar en la página** (retícula) junto al encabezado de una sección para desplazar el editor a esa sección y resaltarla.
5. Corrija el problema en la configuración de la sección o del elemento y haga clic en **Guardar**. El panel vuelve a revisar la página mientras trabaja; cuando no queda nada muestra **No se encontraron problemas de accesibilidad** con la nota *Las imágenes tienen texto alternativo, los colores cumplen los mínimos de contraste y los encabezados están en orden.*

Haga clic en la **X** del encabezado del panel para cerrarlo. La insignia del icono de la barra de herramientas sigue mostrando el número actual mientras edita.

## Qué se revisa {#what-is-checked}

### Falta texto alternativo (error) {#missing-alt-text-error}

El texto alternativo es lo que un lector de pantalla dice en lugar de una imagen. El verificador marca:

- Un elemento **Imagen**, **Texto con foto** o **Tarjeta** que tiene una foto pero una **Etiqueta de foto** vacía. Mensaje: *A la imagen le falta texto alternativo. Añada una descripción para que los lectores de pantalla puedan transmitirla.*
- Una foto de **Galería** sin **Texto alternativo**. Mensaje: *A la imagen 2 de la galería le falta texto alternativo.* (con la posición de la foto en la galería)

Para corregirlo, abra el elemento y describa la imagen en una frase breve: qué muestra y por qué está ahí. Las fotos de testimonios se tratan como decorativas y no se revisan.

### Contraste bajo (advertencia) {#low-contrast-warning}

El texto necesita suficiente contraste con su fondo para ser legible. Para cada sección cuyo **Fondo** es un color específico (un valor hexadecimal como `#336699`, no una muestra de la paleta), el verificador compara el **Color del texto** y el **Color del encabezado** de la sección contra él. Cualquier valor por debajo de una proporción de 4.5:1 se marca, por ejemplo *El texto #EEEEEE sobre el fondo #FFFFFF tiene una proporción de contraste de 1.17:1, por debajo del mínimo de 4.5:1.*

Para corregirlo, abra los **Colores** de la sección, elija una combinación de la pestaña **Sugeridos** (esas combinaciones se eligen por su contraste), o elija un color personalizado más oscuro o más claro. Las secciones que usan muestras de la paleta o una imagen de fondo no se revisan, así que asegúrese de que se mantengan legibles por su cuenta -- un **Color de superposición** oscuro con una **Opacidad del fondo** más alta ayuda a que el texto se vea sobre fotos.

### Orden de encabezados (advertencia) {#heading-order-warning}

Los encabezados dan a los usuarios de lectores de pantalla un esquema de la página. El verificador lee los encabezados dentro del texto de **Texto**, **Texto con foto** y **Tarjeta**, y las descripciones de **Expandible**, en el orden de la página, e informa:

- *Esta página no tiene un encabezado H1. Añada un encabezado de nivel superior como título de la página.* (listado bajo **Página completa**)
- *Esta página tiene más de un encabezado H1. Use un solo H1 como título de la página.*
- *El nivel del encabezado salta de H2 a H4. Aumente los niveles de encabezado de uno en uno.*

Para corregirlo, abra el elemento de texto y cambie el estilo del encabezado en la barra de herramientas de texto enriquecido: un **Encabezado 1** para el título de la página, **Encabezado 2** para cada parte principal, **Encabezado 3** debajo de esos, y así sucesivamente. Las páginas sin ningún encabezado no se marcan.

### Texto de enlace vacío (advertencia) {#empty-link-text-warning}

Un enlace que no tiene nada que leer solo se anuncia como "enlace". El verificador marca:

- Un enlace en texto enriquecido sin texto, título ni texto alternativo de imagen dentro. Mensaje: *Un enlace no tiene texto legible. Añada texto para que quede claro su propósito.*
- Un **Enlace de botón** que tiene una **URL** pero no **Texto**. Mensaje: *Este botón enlaza a /visit pero no tiene una etiqueta de texto.* (con la URL del botón)
- Una **Tarjeta** que tiene una **URL de enlace** pero ni **Título** ni texto. Mensaje: *Esta tarjeta enlaza a /groups pero no tiene título ni texto.* (con la URL de la tarjeta)

Para corregirlo, dé al botón o a la tarjeta una etiqueta que diga adónde lleva ("Planee su visita" en lugar de "Haga clic aquí"), o quite el enlace suelto del texto.

:::info
La verificación cubre solo el contenido de su página. Su barra de navegación, su pie de página y los elementos que traen datos de la iglesia (sermones, grupos, calendarios) ya están diseñados para ser accesibles. Para los bloques, abra el bloque en el editor y ejecute la verificación allí.
:::

## Artículos relacionados {#related-articles}

- [Usar el editor de páginas](./page-editor.md) -- Dónde está la verificación y cómo editar secciones y elementos
- [Referencia de elementos](./element-reference.md) -- Dónde están los campos de texto alternativo, título y enlace de cada elemento
- [Apariencia](./appearance.md) -- Elija una paleta para todo el sitio con combinaciones legibles

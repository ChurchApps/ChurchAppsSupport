---
title: "Imprimir directorio"
description: "Genere un directorio de miembros imprimible, agrupado por hogar, desde B1 Admin, con fotos, información de contacto y cumpleaños, en tamaño carta."
---

# Imprimir directorio

<div class="article-intro">

La función Print Directory genera un directorio de miembros imprimible y con formato para su iglesia. Organiza a los miembros por hogar, incluye información de contacto y fotos, y está diseñado para verse profesional cuando se imprime en papel tamaño carta estándar.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita una cuenta activa de B1 Admin con permiso para ver personas.
- Las personas de su directorio deben tener fotos e información de contacto completas para obtener mejores resultados.

</div>

## Cómo abrir Print Directory {#opening-the-print-directory}

1. Vaya a **People** en B1 Admin.
2. Haga clic en **Print Directory** en el encabezado de la página People.
3. Print Directory se abre en una nueva pestaña del navegador y carga los datos de su directorio.
4. Elija qué incluir (vea más abajo) y haga clic en **Print** en la barra superior de la página para abrir el cuadro de diálogo de impresión de su navegador. Haga clic en **Close** para volver a la página People sin imprimir.

:::tip
El directorio se abre en una pestaña separada para que pueda imprimirlo sin salir de la página People. Cuando se cierra el cuadro de diálogo de impresión, esa pestaña cambia a la página People, así que puede cerrarla o seguir trabajando allí.
:::

### Elegir qué incluir {#choosing-what-to-include}

La barra superior del directorio tiene una casilla **Include** para cada tipo de información: **Photos**, **Address**, **Phone**, **Email**, **Birthdays** y **Anniversaries**. Todas están marcadas la primera vez. Desmarque las que quiera dejar fuera, y la vista previa de abajo se actualiza de inmediato. La barra en sí no se imprime.

B1 recuerda sus elecciones en este navegador, así que el siguiente directorio que imprima empezará con los mismos campos.

## Qué se incluye {#what-gets-included}

Print Directory incluye a todos los **miembros activos** de su iglesia. En concreto:

- Las personas con estado de membresía **Inactive**, **Visitor** o **Deceased** se excluyen automáticamente.
- Las personas que se han **excluido** del directorio también quedan fuera.
- Todas las demás personas se agrupan por **hogar**.

### Imprimir solo sus resultados de búsqueda {#printing-only-your-search-results}

Después de hacer una búsqueda en la página People (una búsqueda rápida, una [Búsqueda avanzada](./searching-people.md#advanced-search), una [Lista guardada](./lists.md) o una [Búsqueda con IA](./ai-search.md)), el botón **Print Directory** cambia a **Print Results**. Al hacer clic, se imprime un directorio solo con las personas de sus resultados, en lugar de toda la iglesia, usando el mismo diseño.

Al imprimir resultados de búsqueda, el filtro de estado de membresía mencionado arriba no se aplica: se incluye a todas las personas que buscó, incluidos los Visitors o las personas Inactive. Las personas que se han excluido del directorio siguen quedando fuera. Para volver a imprimir el directorio completo, borre primero su búsqueda.

## Diseño del directorio {#directory-layout}

El directorio impreso tiene dos partes:

### Portada {#cover-page}

La primera página incluye:
- El logotipo de su iglesia, si tiene uno configurado
- El nombre de su iglesia
- El título "Member Directory"
- El año en curso
- La ciudad y el estado de su iglesia
- La fecha de impresión y el conteo de hogares incluidos

### Listados de miembros {#member-listings}

Las páginas restantes enumeran los hogares en orden alfabético por apellido. Cada tarjeta de hogar muestra:

- **Nombre para mostrar del hogar**: por ejemplo, "The Smith Family", "John & Jane Doe" o solo el nombre de la persona en el caso de personas individuales. Si el hogar tiene un nombre guardado en B1, ese nombre se usa como apellido de la familia. Un padre o madre con un hijo en el mismo hogar se imprime como familia ("The Smith Family"); "John & Jane Doe" solo se usa para dos adultos.
- **Fotos**: miniaturas circulares de cada miembro del hogar, con su nombre de pila debajo. Un miembro cuyo apellido es distinto al del hogar muestra también su propio apellido (por ejemplo, "Emma Jones" en "The Smith Family").
- **Dirección**: calle, ciudad, estado y código postal
- **Teléfono**: todos los números de casa, móvil y trabajo del hogar. Cuando hay más de una persona en el hogar, cada número lleva la etiqueta con el nombre de pila del miembro al que pertenece (por ejemplo, "Jane: 555-0142"). Un número que varios miembros comparten se imprime una sola vez, sin nombre.
- **Correo electrónico**: el correo de cada miembro, con la misma etiqueta
- **Cumpleaños**: el nombre de pila y el cumpleaños de cada miembro (mes y día)
- **Aniversario**: si está registrado

Los miembros aparecen en orden de hogar: el **Head**, luego el **Spouse**, luego los **Children** (de mayor a menor edad) y después cualquier otra persona del hogar. Si desactiva **Fotos**, los nombres de los miembros aparecen debajo del nombre del hogar, a menos que el nombre del hogar ya los incluya (como en "John & Jane Doe").

Los hogares se organizan en **secciones alfabéticas** (A, B, C, ...) con un encabezado decorativo antes de cada grupo de letras. Dos tarjetas de hogar aparecen una al lado de la otra en cada fila.

## Configuración de impresión {#print-settings}

El directorio tiene el formato de **papel tamaño carta** (8.5" × 11") con márgenes de 0.5 pulgadas. Cuando aparezca el cuadro de diálogo de impresión del navegador:

- Deje el tamaño de papel en **Letter**
- Active **Background graphics** (a veces llamado "Print backgrounds") en la configuración de impresión de su navegador si quiere que los encabezados de sección se impriman con su color
- Se recomienda la orientación vertical (Portrait)

:::info
El directorio respeta los saltos de página. Las tarjetas de hogar se imprimen de dos en dos por fila, y una fila nunca se divide entre páginas, por lo que la tarjeta de una familia siempre queda en una misma página. El encabezado de una letra siempre se imprime en la misma página que los primeros hogares bajo él.
:::

## Artículos relacionados {#related-articles}

- [Búsqueda de personas](./searching-people.md): filtre su directorio antes de imprimir
- [Exportación de datos](./exporting-data.md): exporte los datos del directorio como hoja de cálculo
- [Cómo agregar personas](./adding-people.md): agregue o actualice los registros de miembros

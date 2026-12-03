---
title: "Imprimir directorio"
description: "Imprima un directorio de miembros agrupado por hogar desde B1 Admin, elija qué campos incluir y vea cómo se distribuye cada tarjeta familiar en papel tamaño carta."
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
3. Print Directory se abre en una nueva pestaña del navegador y carga su directorio, con una barra de herramientas en la parte superior.
4. En **Include**, marque los campos que quiere en cada tarjeta de hogar (consulte [Elegir qué incluir](#choosing-what-to-include)).
5. Haga clic en **Print** para abrir el cuadro de diálogo de impresión de su navegador.

La barra de herramientas solo aparece en pantalla; no se imprime. Cuando se cierra el cuadro de diálogo de impresión, la pestaña vuelve a la página People. Haga clic en **Close** para volver a la página People sin imprimir.

:::tip
El directorio se abre en una pestaña separada para que pueda imprimirlo sin salir de la página People.
:::

## Elegir qué incluir {#choosing-what-to-include}

La barra de herramientas tiene una casilla para cada parte de una tarjeta de hogar: **Photos**, **Address**, **Phone**, **Email**, **Birthdays** y **Anniversaries**. Todas están marcadas la primera vez que la abre. Desmarque las que quiera omitir; la vista previa se actualiza de inmediato, y el campo se omite en todas las tarjetas de hogar.

B1 recuerda sus elecciones en ese navegador, así que el siguiente directorio que imprima usará los mismos campos.

## Qué se incluye {#what-gets-included}

Print Directory incluye a todos los **miembros activos** de su iglesia. En concreto:

- Las personas con estado de membresía **Inactive**, **Visitor** o **Deceased** se excluyen automáticamente.
- Las personas que se han **excluido** del directorio (**Hide me from the member directory** en su registro) también quedan fuera. Excluirse de los mensajes de texto respondiendo STOP no quita a nadie del directorio.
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

- **Nombre del hogar**: una sola persona muestra su propio nombre. Dos adultos sin hijos aparecen como pareja, por ejemplo "John & Jane Doe". Los hogares más grandes, y cualquier hogar con un hijo (incluido un padre o madre con un hijo), aparecen como "The Smith Family". Si el hogar tiene un nombre guardado en B1, ese nombre se usa para el apellido.
- **Fotos**: miniaturas circulares de cada miembro del hogar, con su nombre de pila debajo. Un miembro cuyo apellido es distinto al del hogar muestra su nombre completo (por ejemplo, "Emma Jones" en el hogar Smith).
- **Nombres**: cuando **Photos** está desmarcado, una línea debajo del nombre del hogar enumera a los miembros por su nombre de pila (y por su apellido cuando es distinto), a menos que el nombre del hogar ya nombre a todos.
- **Dirección**: calle, ciudad, estado y código postal
- **Teléfono**: el número de casa, móvil y de trabajo de cada miembro, uno por línea, con el nombre de pila del miembro delante (por ejemplo, "Jane: (555) 123-4567"). Un número que comparten varios miembros, como un teléfono de casa, se imprime una sola vez sin nombre. Un hogar de una sola persona imprime los números sin nombres.
- **Correo electrónico**: la dirección de correo de cada miembro, enumerada de la misma forma que los teléfonos
- **Cumpleaños**: el nombre de pila y el cumpleaños de cada miembro (mes y día)
- **Aniversario**: si está registrado

Los miembros aparecen en el mismo orden que en el hogar del registro de la persona: Jefe de familia, Cónyuge, Hijos y luego cualquier otra persona, con los miembros de mayor edad primero.

Los hogares se organizan en **secciones alfabéticas** (A, B, C, ...) con un encabezado decorativo antes de cada grupo de letras. Dos tarjetas de hogar aparecen una al lado de la otra en cada fila.

## Configuración de impresión {#print-settings}

El directorio tiene el formato de **papel tamaño carta** (8.5" × 11") con márgenes de 0.5 pulgadas. Cuando aparezca el cuadro de diálogo de impresión del navegador:

- Deje el tamaño de papel en **Letter**
- Active **Background graphics** (a veces llamado "Print backgrounds") en la configuración de impresión de su navegador si quiere que los encabezados de sección se impriman con su color
- Se recomienda la orientación vertical (Portrait)

:::info
El directorio respeta los saltos de página. Cada fila de dos tarjetas de hogar se mantiene junta en una misma página, y los encabezados de sección no se separan de los hogares que les siguen.
:::

## Artículos relacionados {#related-articles}

- [Búsqueda de personas](./searching-people.md): filtre su directorio antes de imprimir
- [Exportación de datos](./exporting-data.md): exporte los datos del directorio como hoja de cálculo
- [Cómo agregar personas](./adding-people.md): agregue o actualice los registros de miembros

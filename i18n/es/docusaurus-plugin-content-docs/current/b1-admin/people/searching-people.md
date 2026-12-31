---
title: "Buscar personas"
description: "Busque en el directorio de personas de B1 Admin por nombre, ordene y elija columnas en la vista de tabla, cree filtros con Advanced Search y exporte los resultados a CSV."
---

# Buscar personas

<div class="article-intro">

La página **People** muestra el directorio de su iglesia como una lista con búsqueda de hogares, o como una tabla ordenable de personas individuales. Puede encontrar rápidamente a cualquier miembro de la congregación, personalizar la información que se muestra y exportar sus resultados. Una búsqueda eficiente es esencial para las tareas diarias de administración de la iglesia, como dar seguimiento a los visitantes, preparar listas de contacto y gestionar los registros de miembros.

</div>

## Video de capacitación

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita una cuenta activa de B1 Admin con permiso para ver personas. Consulte [Roles y permisos](roles-permissions.md) si no está seguro de su nivel de acceso.
- El directorio de su iglesia debe tener personas. Si todavía no ha agregado a nadie, consulte [Agregar personas](adding-people.md) o [Importar datos](importing-data.md).

</div>

## Vistas de hogares y de tabla

La página People muestra su directorio por **household** (hogar), agrupado alfabéticamente. Cada fila muestra las fotos del hogar, su nombre (por ejemplo, "The Smith Family") y los nombres de todas las personas que lo integran. Haga clic en un hogar para abrir el perfil del jefe de familia, o haga clic en el nombre de cualquier miembro para abrir ese perfil. Un conteo encima de la lista muestra cuántos hogares y personas se están mostrando.

Use el selector **View as** encima de la lista para cambiar entre **Households** y **Table**. La vista **Table** muestra una persona por fila y es donde puede ordenar y elegir columnas (véase más abajo). B1 recuerda su elección en ese dispositivo.

En la vista **Table**, el estado de membresía de cada persona aparece debajo de su nombre, y cada uno de los siete estados tiene su propio color, el mismo que se usa en el perfil de la persona. Quien tenga el rol de hogar **Child** también muestra una etiqueta **Child** junto al estado. Para marcar a alguien como niño, configure su rol en el [panel del hogar](./adding-people.md#managing-households) de su perfil.

Por defecto, la página carga la primera parte de su directorio. Si tiene más personas, haga clic en **Show All Members** debajo de la lista para cargar a todos.

### Personas inactivas y fallecidas

Las personas con el estado de membresía **Inactive** o **Deceased** no aparecen por defecto en la página People, para que la lista muestre a las personas con las que trabaja hoy. Para verlas, active **Include inactive and deceased** junto al selector **View as**. B1 recuerda esta configuración en ese dispositivo.

Cuando una búsqueda deja fuera a personas inactivas o fallecidas que coinciden, una línea encima de los resultados lo indica, por ejemplo **3 inactive or deceased people also match**. Haga clic en **Show** para incluirlas. Una búsqueda o una lista guardada que filtra por el propio estado de membresía, como una lista **Inactive**, siempre muestra los estados que solicita.

## Búsqueda rápida

El cuadro **Find a household or person** en la parte superior de la página People le permite encontrar miembros en tiempo real:

1. Haga clic en el **cuadro de búsqueda** en la parte superior de la página People.
2. Comience a escribir un nombre.
3. Los resultados se filtran automáticamente mientras escribe (hay una breve pausa de medio segundo para que la búsqueda no se ejecute con cada tecla).
4. La lista debajo se actualiza para mostrar solo los resultados coincidentes.

Haga clic en **Clear** (debajo del cuadro de búsqueda) para restablecer la búsqueda y volver a mostrar todo su directorio.

:::tip
No necesita presionar Enter. La búsqueda se ejecuta automáticamente cuando deja de escribir.
:::

## Ordenar resultados

En la vista **Table**, las personas se listan por apellido y luego por nombre. Puede ordenar el directorio de otra forma haciendo clic en cualquier encabezado de columna:

1. Haga clic en un **encabezado de columna** (por ejemplo, **Name** o **Email**) para ordenar por esa columna.
2. Haga clic de nuevo en el mismo encabezado para invertir el orden.

El primer clic ordena la columna de forma ascendente (de la A a la Z, del más joven al mayor, la fecha más antigua primero), y la flecha junto al encabezado indica la dirección. Las personas sin valor en esa columna siempre aparecen al final. Así es fácil encontrar personas alfabéticamente, por edad o por cualquier otra columna visible. B1 recuerda el orden en ese dispositivo, así que la tabla se mantiene ordenada de la misma forma después de actualizar la página o de volver más tarde.

## Personalizar columnas {#customizing-columns}

No toda la información necesita estar visible a la vez. Puede elegir qué columnas aparecen en la tabla:

1. Haga clic en el icono **Select columns** en el encabezado de la página People. (Las columnas se aplican a la vista **Table**, así que marcar una columna también cambia la página a la vista **Table**).
2. Marque o desmarque columnas para mostrarlas u ocultarlas. La pestaña **Standard** ofrece:
   - **Photo** y **Display Name** (se muestran por defecto)
   - **Last Name**, **First Name** y **Middle Name**
   - **Address**, **City**, **State/Province** y **Zip/Postal**
   - **Primary Email** y **Primary Phone** (el número móvil, o el número de casa o del trabajo cuando no hay móvil)
   - **Birth Date**, **Birthday (No Year)** y **Age**
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status** y **Anniversary**
   - **Name Tag Notes**
   - **Date Added**: cuándo se creó el registro de la persona
   - **Has Login**, **Login Email** y **Login Created** -- si la persona tiene una cuenta de B1, el correo con el que inicia sesión y la fecha en que creó la cuenta, que puede ser anterior al día en que se unió a su iglesia (solo se ofrece si puede ver personas)
   - **Delete Option**: agrega un icono de eliminar a cada fila (solo se ofrece si puede editar personas)
   **Donor Number** viene desmarcada por defecto. Actívela si su iglesia numera a sus donantes, y haga clic en su encabezado para ordenar por ella.
3. La tabla se actualiza de inmediato para reflejar sus selecciones. Haga clic en **Done** (o **Close**) para cerrar el cuadro de diálogo **Select Columns**. B1 recuerda sus columnas en ese dispositivo.

### Mostrar campos personalizados como columnas {#showing-custom-fields-as-columns}

El selector de columnas tiene dos pestañas: **Standard** contiene las columnas integradas que se enumeraron arriba, y **Custom** contiene los [campos personalizados](../settings/custom-fields.md) de su iglesia junto con las preguntas de cualquier formulario de personas. Marque un campo personalizado en la pestaña **Custom** para agregarlo como columna, y el valor de cada persona para ese campo aparecerá en la tabla. Los valores se muestran igual que en el perfil de la persona: los campos Sí/No muestran *Yes* o *No*, los campos de opción múltiple muestran la etiqueta de la opción, y las fechas se muestran como fechas cortas. Las personas sin valor para el campo muestran una celda en blanco.


## Exportar resultados de búsqueda

Puede descargar sus resultados de búsqueda actuales como archivo CSV en cualquier momento:

1. Aplique las búsquedas o filtros que desee.
2. Haga clic en el botón **Export** en el encabezado de la página People.
3. Se descargará un archivo CSV en su computadora, listo para abrir en Excel, Google Sheets o cualquier aplicación de hojas de cálculo.

Para más detalles sobre la exportación, consulte [Exportar datos](./exporting-data.md).

:::tip
Para consultas más avanzadas, como encontrar a todos los que no han asistido en los últimos tres meses, pruebe la función [AI Search](./ai-search.md), que le permite buscar con preguntas en lenguaje natural.
:::

## Búsqueda avanzada {#advanced-search}

Advanced Search le permite crear filtros precisos combinando condiciones. Ábrala haciendo clic en **Advanced** debajo del cuadro de búsqueda en la página People, luego expanda una categoría y marque los campos por los que desea filtrar (puede hacer clic en el nombre del campo o en su casilla), eligiendo un operador y un valor para cada uno. Las categorías incluyen **Names**, **Demographics** (incluidos **Grade** y **School**), **Contact Information**, **Membership & Groups** (estado de membresía, campus, fecha de alta, tiene cuenta de inicio de sesión, membresía en grupos y categoría de grupo), **Activity** (donaciones y asistencia) y **Custom Fields**.

No hay botón de búsqueda: los resultados se actualizan automáticamente unos medio segundo después de cambiar un filtro, y las personas deben cumplir todos los filtros marcados. Los filtros activados aparecen como fichas encima de las categorías; haga clic en la **x** de una ficha para quitar ese filtro, o en **Clear All** para quitarlos todos. Haga clic en **Advanced** de nuevo para ocultar el panel.

**Membership Status** le permite elegir varios estados a la vez. Elija **is any of** para encontrar personas con cualquiera de los estados marcados (por ejemplo, Miembros y Asistentes Regulares juntos), o **is none of** para encontrar a todos excepto esos estados (por ejemplo, todos los que no son Visitantes). **Grade** funciona de la misma manera, con **is any of** / **is none of** y una lista de grados; **School** es un filtro de texto.

**Group Category** (en **Membership & Groups**, justo después de **Group Member**) encuentra a todos los que están en cualquier grupo de una categoría. Elija una categoría, como Homegroups, con **is member of**, o use **is not member of** para encontrar personas que no están en ninguno de esos grupos. Solo aparece si puede ver miembros de grupos y si los grupos de su iglesia tienen categorías. Los equipos de ministerio no se listan como categorías.

**Birth Month** y **Anniversary Month** incluyen una opción **This month**. Una [lista guardada](./lists.md) que la usa siempre sigue el calendario, así que una lista de "Cumpleaños de este mes" muestra los cumpleaños de diciembre en diciembre sin necesidad de editarla.

Para encontrar personas nuevas, abra **Membership & Groups** y marque **Date Added**. Comienza en **in the last N days** con 30 ya ingresado, así que puede encontrar a todos los agregados en el último mes con un solo clic; cambie el número de días, o cambie a *equals / after / before* para elegir una fecha. **Birth Date** y **Anniversary** también ofrecen **in the last N days**. Date Added solo se registra para personas creadas desde finales de octubre de 2026; las personas agregadas antes no tienen fecha, así que este filtro no las encuentra.

**Has Login** (en **Membership & Groups**) encuentra a las personas que tienen una cuenta de B1 (**Yes**) o que todavía no tienen una (**No**). Guarde la búsqueda **No** como una [Lista](./lists.md) para llevar el control de quién todavía necesita una invitación. Solo aparece si puede ver personas.

### Encontrar personas que no han donado

En **Activity**, marque **Member Donations** y haga clic en **Configure**. En el cuadro **Type**, elija:

- **has donated (in general)** o **has donated to** (elija un **Fund**) para encontrar donantes, o
- **has not donated (in general)** o **has not donated to** (elija un **Fund**) para encontrar personas sin donaciones en el rango.

Establezca las fechas **From** y **To** y haga clic en **Save**. La ficha del filtro dice *Not donated: ...* para las opciones de "no ha donado". Puede guardarlo como una [Lista](./lists.md) activa, por ejemplo "Asistentes regulares que no han dado este año". **Member Donations** solo aparece para el personal que puede ver donaciones.

La categoría **Custom Fields** enumera los [campos personalizados](../settings/custom-fields.md) de su iglesia: los campos de personas que su iglesia define en un [paquete de personalización](../settings/customizations.md) para llevar su propia información (como una fecha de vencimiento de verificación de antecedentes). Los operadores disponibles coinciden con el tipo de cada campo: los campos de texto admiten *contains / equals / starts with / ends with*, los campos numéricos admiten los operadores de comparación, los campos de fecha admiten *equals / after / before*, y los campos Sí/No y de opción múltiple le permiten elegir un valor. Cualquier campo por el que pueda filtrar aquí se puede guardar como una [Lista](./lists.md) activa.

## Posibles duplicados {#possible-duplicates}

El personal que puede editar personas ve un botón **Possible duplicates** en la fila de listas guardadas, junto a **Everyone**. Haga clic en él para ver pares de registros que podrían ser la misma persona. B1 muestra dos personas como posibles duplicados cuando tienen el mismo nombre y el mismo correo electrónico o teléfono, o el mismo nombre, apellido y fecha de nacimiento. (Un teléfono de casa o un correo compartidos por sí solos no bastan, así que los cónyuges e hijos no aparecen).

Cada par muestra el nombre, correo electrónico, teléfono, fecha de nacimiento y la fecha de **Added** de ambas personas, además de en qué coincidieron (por ejemplo, *Same email, phone*). Haga clic en un nombre para abrir el registro de esa persona.

1. Haga clic en **Merge** junto a un par.
2. Se abre el cuadro de diálogo de combinación con el registro agregado primero como el que se conserva (si uno de los dos es su propio registro, se conserva el suyo).
3. Resuelva los campos en los que los dos registros difieren y luego haga clic en **Confirm**.

Combinar traslada todo del otro registro al que se conserva. La lista se recarga cuando termina la combinación. Si no se encuentran pares, la página dice "No possible duplicates found". Haga clic en **Everyone** para volver a su directorio.

:::tip
Después de una gran [importación](./importing-data.md), revise **Possible duplicates** para detectar a personas que entraron dos veces. Para evitar nuevos duplicados a medida que se agregan, consulte [Advertencias de duplicados](./adding-people.md#duplicate-warnings).
:::

## Guardar búsquedas como listas

Después de realizar una búsqueda que devuelva al menos una persona, aparece un botón **Save as List** en el encabezado de la página People (para el personal que puede editar personas). Haga clic en él para guardar su consulta actual con un nombre y una categoría opcional, de modo que pueda volver a cargarla al instante en futuras sesiones. Consulte [Listas guardadas](./lists.md) para más detalles.

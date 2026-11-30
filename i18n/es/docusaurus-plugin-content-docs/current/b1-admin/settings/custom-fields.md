---
title: "Campos personalizados"
description: "Registre datos adicionales de personas en B1 Admin, como las fechas de vencimiento de la verificación de antecedentes o las tallas de camiseta, con campos personalizados definidos en un paquete de personalización, y luego busque y filtre por ellos."
---

# Campos personalizados

<div class="article-intro">

Los **Campos personalizados** le permiten registrar su propia información en cada registro de persona: datos para los que B1 no tiene un campo integrado, como la fecha de vencimiento de una verificación de antecedentes, la talla de camiseta o el estado de una clase de bautismo. Usted define los campos de persona en un [paquete de personalización](./customizations.md), completa un valor en el perfil de cada persona y busca o crea listas con base en ellos. Esto reemplaza la solución anterior de crear un formulario de Personas solo para guardar un dato personalizado.

</div>

## Video de capacitación

<YouTube id="yUfDEbp2HQ4" title="Campos personalizados, edición masiva y exportación en B1" next="Crear grupos y agregar miembros en B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Los campos personalizados se trasladaron a Personalizaciones
B1 Admin ya no tiene una sección **Campos personalizados** independiente en Configuración, así que el video muestra una pantalla anterior. Los campos de persona ahora se definen en la sección **Personalizaciones**, de la misma forma que los campos de grupos, fondos, donaciones y otros registros. Los campos que su iglesia creó en la pantalla anterior se trasladaron por usted, con sus valores, a un paquete llamado **Custom Person Fields**. Los enlaces antiguos a **/settings/custom-fields** abren la sección Personalizaciones.
:::

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Editar configuración de la iglesia** para abrir la página de Configuración, publicar paquetes de personalización y guardar la lista de Títulos. Para completar valores en una persona se necesita el permiso de edición de **Personas**, y cualquier persona con permiso de vista de Personas puede ver los valores. Consulte [Roles y permisos](./roles-permissions.md).
- Decida qué quiere registrar y qué tipo le conviene más (texto, número, fecha, sí/no o lista de opciones) antes de empezar.

</div>

## Abrir Personalizaciones

En B1 Admin, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), elija **Configuración > Configuración** y haga clic en **Personalizaciones** en la lista de la izquierda para desplazarse a esa sección. Enumera los paquetes de personalización de su iglesia, con la versión de cada uno, un interruptor **Enabled** y botones para editar, ver el historial, descargar o eliminar el paquete. Debajo de la lista están la tarjeta **Títulos** y el interruptor **Modo seguro**.

## Títulos

La tarjeta **Títulos** de la sección Personalizaciones enumera los títulos que aparecen en el cuadro **Título** cuando alguien agrega o edita una persona, en B1 Admin y en la aplicación B1 (el editor de perfil y el formulario de registro de invitados). La lista empieza con Sr., Sra., Srta., Ms., Dr., Prof., Rev. y Pastor.

1. Escriba un título en **Nuevo título** (de hasta 10 caracteres), como *Diácono* o *Anciano*, y haga clic en **Agregar título**.
2. Para quitar un título de la lista, haga clic en la **×** de su chip.
3. Haga clic en **Guardar**. Un mensaje *Títulos guardados.* confirma el cambio. Si agrega un título que ya está en la lista, aparece *Ese título ya está en la lista.*

:::tip
El cuadro Título sigue aceptando texto libre, así que el personal y los miembros pueden escribir un título que no esté en la lista. Quitar un título de la lista no cambia a las personas que ya lo tienen.
:::

## Agregar o cambiar un campo

Los campos de persona viven en el JSON de un paquete, dentro de `objects.person.fields`. Cada campo tiene una `key` permanente, una `label` (el nombre que ve el personal) y un `type`:

| Tipo | Qué guarda | Tipo anterior de Campos personalizados |
|---|---|---|
| `text` | Texto corto de formato libre | Cuadro de texto |
| `number` | Un número entero | Número entero |
| `decimal` | Un número que puede incluir decimales | Decimal |
| `date` | Una fecha del calendario | Fecha |
| `boolean` | Una respuesta de sí o no | Sí/No |
| `select` | Una lista de opciones (indíquelas en `choices`) | Opción múltiple |

Declarar un campo solo lo crea. El paquete también tiene que colocarlo donde se muestra (por ejemplo, en los detalles junto a los datos de contacto de la persona) y donde se edita (el formulario **Editar** de la persona). [Personalizaciones](./customizations.md) explica cómo, con ejemplos completos que puede copiar.

Para agregar un campo a los que se trasladaron desde la pantalla anterior:

1. En la sección Personalizaciones, haga clic en el botón **Editar JSON** (lápiz) del paquete **Custom Person Fields**. Si su iglesia nunca tuvo campos personalizados, haga clic en **Agregar paquete** y comience desde un paquete inicial o uno de los ejemplos.
2. Agregue el campo a `objects.person.fields`, y luego agréguelo al slot `identity.details` de `person.overview` y al slot `custom.sections` de `person.edit`, de la misma forma en que ahí se enumeran los campos existentes.
3. Corrija los errores que muestre el editor (cada uno indica el lugar exacto del JSON) y haga clic en **Publicar**. Un mensaje confirma la nueva versión.

Para cambiar el nombre de un campo, cambie su `label`, no su `key`: los valores se guardan por clave, así que una clave nueva empieza vacía.

:::tip
No tiene que escribir el JSON usted mismo. Haga clic en **Descargar .json** del paquete, entregue el archivo y la página de [Personalizaciones](./customizations.md) a un asistente de IA, y describa el campo que quiere. Pegue su respuesta en el editor, que la revisa antes de que se publique algo.
:::

## Eliminar un campo

Elimine el campo del paquete (junto con los lugares donde se muestra) y publique. El campo se archiva: desaparece de los perfiles, los formularios y la búsqueda, pero sus valores guardados se conservan. Eliminar un paquete completo funciona igual: los campos que solo ese paquete definió se archivan, y sus valores se conservan. Cada paquete conserva su historial de versiones, así que **Historial / Revertir** recupera una versión anterior.

## Completar valores en una persona

Cada campo se muestra donde lo coloca su paquete. Los campos trasladados desde la pantalla anterior de Campos personalizados están junto a los datos integrados en el registro de cada persona.

1. Abra el registro de una persona en **Personas**.
2. Haga clic en el botón **Editar** a la izquierda del perfil, debajo de los datos de contacto de la persona.
3. Desplácese hasta el final del formulario de edición y complete un valor para cada campo. Cada campo muestra el control que corresponde a su tipo: un selector de fecha para los campos de fecha, una opción Sí/No para los campos Sí/No, una lista de opciones para los campos de lista, etc.
4. Haga clic en **Guardar**. Los valores de sus campos personalizados se guardan junto con el resto de los datos de la persona.

De vuelta en el perfil, cualquier campo que tenga un valor aparece debajo de los datos de contacto de la persona. Los campos vacíos se ocultan.

:::tip
El caso de uso clásico es la seguridad de los voluntarios: cree un campo de **Fecha** llamado *Verificación de antecedentes vence*, registre la fecha de cada voluntario y luego cree una [Lista guardada](../people/lists.md) que marque a quienes ya superaron esa fecha.
:::

## Buscar y crear listas con campos personalizados

Los campos personalizados se pueden buscar por completo:

1. En la página **Personas**, abra la [Búsqueda avanzada](../people/searching-people.md).
2. Expanda la categoría **Campos personalizados**.
3. Marque el campo por el que quiere filtrar, elija un operador e ingrese un valor. Los operadores que se ofrecen coinciden con el tipo del campo:
   - **Cuadro de texto**: contiene, es igual a, empieza con, termina con.
   - **Número entero / Decimal**: es igual a, mayor que, mayor o igual que, menor que, menor o igual que.
   - **Fecha**: es igual a, posterior a (mayor que), anterior a (menor que).
   - **Sí/No**: es igual a Sí o No.
   - **Opción múltiple**: es igual a o contiene una de las opciones.

Guarde cualquier búsqueda con campos personalizados como una [Lista](../people/lists.md). Las listas son consultas en vivo, así que una lista creada con *Verificación de antecedentes vence es anterior a hoy* vuelve a revisar a cada persona cada vez que la abre, sin necesidad de mantenimiento manual.

## Mostrar un campo personalizado como columna

Para ver los valores de un campo para todos a la vez, agréguelo como columna en la página **Personas**. Cambie **Ver como** a **Tabla**, haga clic en el icono **Seleccionar columnas** en el encabezado de la página, cambie a la pestaña **Personalizado** y marque el campo. El valor de cada persona aparece en su propia columna junto a las integradas. Consulte [Mostrar campos personalizados como columnas](../people/searching-people.md#showing-custom-fields-as-columns).

## Exportar campos personalizados

El botón **Exportar** de la página **Personas** incluye sus campos personalizados. El archivo `people.csv` tiene una columna para cada campo, colocada después de las columnas estándar y con el nombre del campo como encabezado. Las fechas se escriben en formato corto, las respuestas Sí/No como *Sí* o *No*, y las respuestas de Opción múltiple con la etiqueta de la opción. Consulte [Exportar desde la página de Personas](../people/exporting-data.md#exporting-from-the-people-page).

## Asignar un campo personalizado desde un flujo de trabajo

Un paso de un [flujo de trabajo](../serving/workflows.md) puede completar un campo personalizado por usted. Añada una acción **Asignar campo** al paso, elija el campo en **Campos personalizados** y seleccione el valor. El cuadro de valor coincide con el tipo del campo: un campo Sí/No ofrece **Sí** y **No**, y un campo de Opción múltiple ofrece sus opciones. Consulte [Asignar un campo](../serving/workflows.md#setting-a-field).

Si elimina un campo personalizado que usa una acción **Asignar campo**, esa acción deja de asignar valores. El editor del paso la marca con el aviso *Este campo personalizado ya no existe, así que no se asignará nada. Elija otro campo.*

## Qué pasa al combinar

Cuando [combina dos registros de personas](../people/adding-people.md), los valores de los campos personalizados se trasladan automáticamente. La persona que conserva mantiene sus propios valores; para cualquier campo en el que solo la persona eliminada tenía un valor, ese valor se copia para que no se pierda nada.

## Artículos relacionados

- [Buscar personas](../people/searching-people.md): búsqueda avanzada, incluida la categoría Campos personalizados, y cómo mostrar campos personalizados como columnas
- [Listas guardadas](../people/lists.md): guarde una búsqueda con campos personalizados y vuelva a ejecutarla en vivo
- [Personalizaciones](./customizations.md): escriba el paquete que define y coloca sus campos
- [Roles y permisos](./roles-permissions.md): quién puede definir campos y editar valores
- [Crear formularios](../forms/creating-forms.md): para recopilar datos con varias preguntas, cuando un formulario completo encaja mejor que campos sueltos

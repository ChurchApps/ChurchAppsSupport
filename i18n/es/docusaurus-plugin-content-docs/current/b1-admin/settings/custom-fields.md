---
title: "Campos personalizados"
description: "Registre datos adicionales de cada persona en B1 Admin, como fechas de vencimiento de verificación de antecedentes o tallas de camiseta, con campos personalizados definidos en un paquete de personalización, y luego busque y filtre por ellos."
---

# Campos personalizados

<div class="article-intro">

Los **Campos personalizados** le permiten registrar su propia información en el registro de cada persona, como datos para los que B1 no tiene un campo integrado: una fecha de vencimiento de la verificación de antecedentes, una talla de camiseta o el estado de una clase de bautismo. Usted define los campos de persona en un [paquete de personalización](./customizations.md), completa un valor en el perfil de cada persona, y busca o crea listas con esos datos. Esto reemplaza la solución anterior de crear un formulario de personas solo para guardar un dato personalizado.

</div>

## Video de capacitación

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, and Exporting in B1" next="Creating Groups and Adding Members in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Los campos personalizados se trasladaron a Personalizaciones
B1 Admin ya no tiene una sección **Campos personalizados** separada en Configuración, así que el video muestra una pantalla anterior. Los campos de persona ahora se definen en la sección **Personalizaciones**, igual que los campos de grupos, fondos, donaciones y otros registros. Los campos que su iglesia creó en la pantalla anterior se trasladaron por usted, junto con sus valores, a un paquete llamado **Campos personalizados de persona**. Los enlaces antiguos a **/settings/custom-fields** abren la sección Personalizaciones.
:::

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar configuración de la iglesia** para abrir la página de Configuración, publicar paquetes de personalización y guardar la lista de Títulos. Completar valores en una persona requiere permiso de edición de **Personas**, y quienes tienen permiso para ver Personas pueden ver los valores. Vea [Roles y permisos](./roles-permissions.md).
- Decida qué quiere registrar y qué tipo le conviene más (texto, un número, una fecha, un sí/no o una lista de opciones) antes de empezar.

</div>

## Abrir Personalizaciones

En B1 Admin, abra el [menú de salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), elija **Configuración > Configuración** y haga clic en **Personalizaciones** en la lista de la izquierda para desplazarse a esa sección. Muestra los paquetes de personalización de su iglesia, con la versión de cada paquete, un interruptor **Habilitado** y botones para editar, ver el historial, descargar o eliminar. Debajo de la lista están tarjetas de **Títulos**, **Estados de membresía** y el interruptor de **Modo seguro**.

## Títulos

La tarjeta **Títulos** de la sección Personalizaciones muestra los títulos que aparecen en el cuadro **Título** cuando alguien agrega o edita una persona, tanto en B1 Admin como en la aplicación B1 (el editor de perfil y el formulario de registro de invitados). La lista empieza con Mr, Mrs, Miss, Ms, Dr, Prof, Rev y Pastor.

1. Escriba un título en **Nuevo título** (hasta 10 caracteres), como *Diácono* o *Anciano*, y haga clic en **Agregar título**.
2. Para quitar un título de la lista, haga clic en la **×** de su etiqueta.
3. Haga clic en **Guardar**. Un mensaje *Títulos guardados.* confirma el cambio. Si agrega un título que ya está en la lista, aparece *Ese título ya está en la lista.*

:::tip
El cuadro Título sigue aceptando texto escrito, así que el personal y los miembros pueden ingresar un título que no esté en la lista. Quitar un título de la lista no cambia a las personas que ya lo tienen.
:::

## Estados de membresía

Cada persona tiene un **Estado de membresía**. B1 viene con siete: Visitante, Invitado, Asistente regular, Miembro, Personal, Inactivo y Fallecido. Estos estados integrados determinan quién aparece en el directorio de miembros, quién puede abrir las páginas exclusivas para miembros o para el personal, y cuyos datos de contacto ven otros miembros. La tarjeta **Estados de membresía** de la sección Personalizaciones le permite agregar sus propios estados y ocultar los integrados que su iglesia no usa.

**Agregar su propio estado**

1. Escriba un nombre en **Nuevo estado** (hasta 30 caracteres), como *Voluntario de tienda de segunda mano* o *Diácono*.
2. Elija cómo **Se comporta como**: Invitado, Visitante, Asistente regular, Miembro, Personal o Inactivo. El nuevo estado sigue todas las reglas del estado que elija. Por ejemplo, un estado que se comporta como Miembro aparece en el directorio de miembros y puede abrir páginas exclusivas para miembros; uno que se comporta como Invitado nunca aparece en el directorio.
3. Haga clic en **Agregar estado** y luego en **Guardar**. Un mensaje *Estados de membresía guardados.* confirma el cambio.

Sus estados aparecen luego en el cuadro **Estado de membresía** del formulario de edición de la persona, en la edición masiva, en la Búsqueda avanzada, en las condiciones de listas y automatizaciones, y como la etiqueta de estado en la persona y en la lista de Personas (en el color del estado con el que se comporta).

**Cambiar el nombre o quitar su estado**

- Cambie el nombre en su fila y haga clic en **Guardar**. Todas las personas que tienen ese estado pasan al nuevo nombre.
- Cambie **Se comporta como** y haga clic en **Guardar** para cambiar cómo se trata el estado. Las personas que han iniciado sesión reciben las nuevas reglas la próxima vez que inicien sesión.
- Haga clic en el icono de papelera para quitar un estado. Un estado que las personas todavía tienen muestra *En uso* con un número y no se puede quitar; cambie su nombre, o use la [edición masiva](../people/bulk-editing.md) para darles otro estado primero.

**Ocultar estados integrados**

Desactive el interruptor junto a un estado integrado para ocultarlo. Un estado oculto se omite al elegir el estado de una persona (el formulario de edición y la edición masiva), pero:

- Las personas que ya lo tienen lo conservan, y su formulario de edición lo sigue mostrando, así que guardar a una persona nunca cambia su estado.
- La Búsqueda avanzada y las condiciones de listas y automatizaciones todavía lo ofrecen, para que pueda encontrar a esas personas.
- Sigue funcionando en todo lo demás (directorio, páginas exclusivas para miembros, datos de contacto).

Invitado y Visitante no se pueden ocultar, porque B1 se los asigna automáticamente a las personas nuevas. Los estados integrados no se pueden renombrar ni eliminar.

## Agregar o cambiar un campo

Los campos de persona viven en el JSON de un paquete, bajo `objects.person.fields`. Cada campo tiene una `key` permanente, un `label` (el nombre que ve el personal) y un `type`:

| Tipo | Qué guarda | Tipo anterior de Campos personalizados |
|---|---|---|
| `text` | Texto corto de formato libre | Texto |
| `number` | Un número entero | Número entero |
| `decimal` | Un número que puede incluir decimales | Decimal |
| `date` | Una fecha del calendario | Fecha |
| `boolean` | Una respuesta de sí o no | Sí/No |
| `select` | Una lista de opciones (indique sus opciones en `choices`) | Opción múltiple |

Declarar un campo solo lo crea. El paquete también tiene que ubicar el campo donde se muestra (por ejemplo, los detalles junto a la información de contacto de la persona) y donde se edita (el formulario **Editar** de la persona). [Personalizaciones](./customizations.md) explica cómo, con ejemplos completos que puede copiar.

Para agregar un campo a los que se trasladaron desde la pantalla anterior:

1. En la sección Personalizaciones, haga clic en el botón **Editar JSON** (lápiz) del paquete **Campos personalizados de persona**. Si su iglesia nunca tuvo campos personalizados, haga clic en **Agregar paquete** en su lugar y comience con un paquete de inicio o uno de los ejemplos.
2. Agregue el campo a `objects.person.fields`, y luego agréguelo al slot `identity.details` de `person.overview` y al slot `custom.sections` de `person.edit`, de la misma forma en que están listados los campos existentes.
3. Corrija los errores que muestre el editor (cada uno indica el lugar exacto del JSON) y haga clic en **Publicar**. Un mensaje confirma la nueva versión.

Para cambiar el nombre de un campo, cambie su `label`, no su `key`: los valores se guardan por clave, así que una clave nueva empieza vacía.

:::tip
No tiene que escribir el JSON usted mismo. Use **Descargar .json** en el paquete, entregue el archivo y la página de [Personalizaciones](./customizations.md) a un asistente de IA, y describa el campo que quiere. Pegue su respuesta en el editor, que la verifica antes de publicar cualquier cosa.
:::

## Mostrar un campo a los miembros {#showing-a-field-to-members}

Los campos personalizados son solo para el personal, a menos que los abra a los miembros. Para mostrar un campo de persona en el perfil de cada miembro en la aplicación B1, agregue `memberApp` al campo en el paquete:

- `"memberApp": "view"` -- los miembros pueden ver su propio valor.
- `"memberApp": "edit"` -- los miembros también pueden cambiarlo.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Publique el paquete, y el campo aparece en **Additional info** en el [perfil](../../b1-church/getting-started/editing-your-profile.md#additional-info) del miembro. Si su iglesia tiene un [Grupo de aprobación del directorio](../profile/approving-profile-changes.md), los cambios de los miembros van primero a ese grupo. De lo contrario, se guardan de inmediato.

:::warning
Un miembro siempre ve su propio valor en un campo que marca así, aunque haya limitado qué personal puede verlo. No marque campos que contengan notas privadas del personal.
:::

## Quitar un campo

Elimine el campo del paquete (junto con los lugares donde se muestra) y publique. El campo se archiva: desaparece de los perfiles, formularios y búsquedas, pero sus valores guardados se conservan. Eliminar un paquete completo funciona igual: los campos que solo ese paquete definió se archivan, y sus valores se conservan. Cada paquete conserva su historial de versiones, así que **Historial / Revertir** devuelve una versión anterior.

## Completar valores en una persona

Cada campo se muestra donde lo ubica su paquete. Los campos trasladados desde la antigua pantalla de Campos personalizados se encuentran junto a los datos integrados en el registro de cada persona.

1. Abra el registro de una persona en **Personas**.
2. Haga clic en el botón **Editar** a la izquierda del perfil, debajo de los datos de contacto de la persona.
3. Desplácese hasta el final del formulario de edición y complete un valor para cada campo. Cada campo muestra el control que corresponde a su tipo: un selector de fecha para los campos de fecha, una opción de sí/no para los campos de sí/no, una lista de opciones para los campos de lista, etc.
4. Haga clic en **Guardar**. Los valores de sus campos personalizados se guardan junto con el resto de los datos de la persona.

De vuelta en el perfil, cualquier campo que tenga un valor aparece debajo de los datos de contacto de la persona. Los campos vacíos se ocultan.

:::tip
El caso de uso clásico es la seguridad de los voluntarios: cree un campo de **fecha** llamado *Vencimiento de verificación de antecedentes*, registre la fecha de cada voluntario y luego cree una [Lista guardada](../people/lists.md) que marque a quien ya pasó esa fecha.
:::

## Buscar y crear listas con campos personalizados

Los campos personalizados se pueden buscar por completo:

1. En la página **Personas**, abra la [Búsqueda avanzada](../people/searching-people.md).
2. Expanda la categoría **Campos personalizados**.
3. Marque el campo por el que quiere filtrar, elija un operador e ingrese un valor. Los operadores disponibles coinciden con el tipo del campo:
   - **Texto**: contiene, es igual a, empieza con, termina con.
   - **Número entero / Decimal**: es igual a, mayor que, mayor o igual que, menor que, menor o igual que.
   - **Fecha**: es igual a, después de (mayor que), antes de (menor que).
   - **Sí/No**: es igual a Sí o No.
   - **Opción múltiple**: es igual a o contiene una de las opciones.

Guarde cualquier búsqueda de campos personalizados como una [Lista](../people/lists.md). Las listas son consultas en vivo, así que una lista creada con *Vencimiento de verificación de antecedentes es anterior a hoy* vuelve a revisar a cada persona cada vez que la abre, sin mantenimiento manual.

## Mostrar un campo personalizado como columna

Para ver los valores de un campo de todos a la vez, agréguelo como columna en la página **Personas**. Cambie **Ver como** a **Tabla**, haga clic en el icono **Seleccionar columnas** en el encabezado de la página, cambie a la pestaña **Personalizado** y marque el campo. El valor de cada persona aparece en su propia columna junto a las integradas. Vea [Mostrar campos personalizados como columnas](../people/searching-people.md#showing-custom-fields-as-columns).

## Exportar campos personalizados

El botón **Exportar** de la página **Personas** incluye sus campos personalizados. El archivo `people.csv` tiene una columna por cada campo, ubicada después de las columnas estándar y con el nombre del campo como encabezado. Las fechas se escriben en formato de fecha corta, las respuestas de Sí/No como *Sí* o *No*, y las respuestas de Opción múltiple como la etiqueta de la opción. Vea [Exportar desde la página Personas](../people/exporting-data.md#exporting-from-the-people-page).

## Establecer un campo personalizado desde un flujo de trabajo

Un paso de [flujo de trabajo](../serving/workflows.md) puede completar un campo personalizado por usted. Agregue una acción **Establecer campo** al paso, elija el campo en **Campos personalizados** y seleccione el valor. El cuadro de valor coincide con el tipo del campo, así que un campo de Sí/No ofrece **Sí** y **No**, y un campo de Opción múltiple ofrece sus opciones. Vea [Establecer un campo](../serving/workflows.md#setting-a-field).

Si elimina un campo personalizado que usa una acción **Establecer campo**, esa acción deja de establecer nada. El editor del paso lo marca con *Este campo personalizado ya no existe, así que no se establecerá nada. Elija otro campo.*

## Qué pasa al combinar

Cuando [combina dos registros de personas](../people/adding-people.md), los valores de los campos personalizados se trasladan automáticamente. La persona que conserva mantiene sus propios valores; en cada campo donde solo la persona eliminada tenía un valor, ese valor se copia para que no se pierda nada.

## Artículos relacionados

- [Buscar personas](../people/searching-people.md): búsqueda avanzada, incluida la categoría Campos personalizados, y mostrar campos personalizados como columnas
- [Listas guardadas](../people/lists.md): guarde una búsqueda de campos personalizados y vuelva a ejecutarla en vivo
- [Personalizaciones](./customizations.md): escriba el paquete que define y ubica sus campos
- [Roles y permisos](./roles-permissions.md): quién puede definir campos y editar valores
- [Crear formularios](../forms/creating-forms.md): para recopilar datos de varias preguntas, cuando un formulario completo encaja mejor que campos individuales

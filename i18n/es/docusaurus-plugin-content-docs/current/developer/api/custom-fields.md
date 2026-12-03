---
title: "Campos personalizados de personas"
description: "Referencia de la API para los campos personalizados de personas en B1: define campos, lee y escribe los valores de cada persona, y filtra personas y listas guardadas por ellos."
---

# Campos personalizados de personas

<div class="article-intro">

Las iglesias añaden sus propios campos a los registros de personas en B1 Admin, como la fecha de vencimiento de una verificación de antecedentes, la talla de camiseta o el estado de una clase (consulta [Campos personalizados](../../b1-admin/settings/custom-fields.md)). La API los expone como dos recursos: un **campo** es la definición (un nombre y un tipo), y un **valor de campo** es lo que una persona tiene guardado para un campo. Cada valor se guarda como cadena, sea cual sea el tipo del campo.

</div>

:::info
Desde noviembre de 2026, las iglesias definen campos personalizados en B1 Admin con [paquetes de personalización](../../b1-admin/settings/customizations.md), y los campos pueden pertenecer a grupos, fondos, donaciones y otros registros además de personas. Los recursos de persona de esta página siguen funcionando: leen y escriben los mismos campos de persona. Para otros tipos de objeto, y para los campos propios de un paquete, usa los [endpoints de Campos personalizados y Valores de campos personalizados](./endpoints/membership.md#custom-fields). Un campo que posee un paquete solo puede cambiarse a través del paquete, así que cambiarlo o eliminarlo aquí requiere el permiso **Edit Church Settings**, y eliminarlo lo archiva en lugar de borrarlo.
:::

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Envía un JWT o una [clave de API](./api-keys.md) en el encabezado `Authorization: Bearer` en cada solicitud
- Leer campos y valores requiere el permiso `People.View`
- Crear, cambiar o eliminar campos y escribir valores requiere `People.Edit`

</div>

## Permisos y alcances

Ambos recursos viven en el módulo de Membership y comprueban los mismos permisos de personas que el resto del registro de una persona.

| Acción | Permiso | Alcance en una clave de API o un token de OAuth |
|---|---|---|
| Listar campos, leer valores | `People.View` | `people:read` (también incluido en `people:write`) |
| Crear, actualizar o eliminar un campo; establecer o borrar valores | `People.Edit` | `people:write` |

Un [alcance](./api-keys.md#scopes) solo limita una credencial. La persona detrás de la clave o del token también debe tener el permiso.

Una solicitud sin el permiso recibe **401** y un objeto JSON vacío (`{}`). Todo se limita a la iglesia a la que pertenece la credencial. Un `churchId` enviado en el cuerpo de una solicitud se ignora.

## Campos

| Método y ruta | Propósito |
|---|---|
| `GET /membership/personfields` | Lista los campos de la iglesia, ordenados por `sort` y luego por `name` |
| `POST /membership/personfields` | Crea (sin `id`) o actualiza (con `id`) uno o más campos. El cuerpo es un arreglo |
| `DELETE /membership/personfields/:id` | Elimina un campo y todos los valores guardados para él |

Un campo tiene estas propiedades:

| Propiedad | Tipo | Notas |
|---|---|---|
| `id` | cadena | Asignado por la API al crear el campo. Envíalo para actualizar un campo |
| `churchId` | cadena | Siempre se establece a partir de la credencial |
| `name` | cadena | La etiqueta que ve el personal en B1 Admin. Hasta 100 caracteres |
| `fieldType` | cadena | Uno de los seis [tipos de campo](#field-types) |
| `choices` | cadena | Solo para `Multiple Choice`. Una **cadena** JSON que contiene un arreglo de objetos `{ "value": "...", "text": "..." }`. Se omite en la respuesta cuando el campo no tiene opciones |
| `sort` | número | Número entero opcional que se usa para ordenar la lista |

Crea dos campos:

```http
POST /membership/personfields
Authorization: Bearer <token>
Content-Type: application/json

[
  { "name": "Background check expires", "fieldType": "Date" },
  {
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

La respuesta son los campos guardados, en el orden en que los enviaste, cada uno con su `id`:

```json
[
  { "id": "a1B2c3D4e5F", "churchId": "AbC123XyZ90", "name": "Background check expires", "fieldType": "Date" },
  {
    "id": "g6H7i8J9k0L",
    "churchId": "AbC123XyZ90",
    "name": "Shirt size",
    "fieldType": "Multiple Choice",
    "choices": "[{\"value\":\"S\",\"text\":\"Small\"},{\"value\":\"M\",\"text\":\"Medium\"}]"
  }
]
```

Cosas que debes saber al guardar campos:

- **Nada se valida.** La API guarda `name`, `fieldType` y `choices` tal como los envías. No comprueba que `fieldType` sea uno de los seis tipos ni que `choices` sea JSON válido, así que revisa ambos antes de enviar.
- **Envía el campo completo en una actualización.** En particular, omitir `choices` en una actualización lo borra.
- **Cambiar `fieldType` no convierte los valores guardados.** Los valores ya guardados conservan la cadena que tenían.

`DELETE /membership/personfields/:id` elimina primero los valores del campo y luego el campo, y devuelve `{}`. No hay forma de deshacerlo.

## Tipos de campo {#field-types}

`fieldType` es uno de los nombres que ofrece B1 Admin al crear un campo. La API no comprueba un valor frente al tipo de su campo. Los formatos siguientes son los que escribe B1 Admin y los que esperan sus pantallas de perfil, búsqueda y listas, así que escribe lo mismo.

| `fieldType` | `value` guardado | Ejemplo |
|---|---|---|
| `Textbox` | El texto tal como se introdujo | `"Blue"` |
| `Whole Number` | El número como cadena | `"3"` |
| `Decimal` | El número como cadena | `"12.5"` |
| `Date` | La fecha como `YYYY-MM-DD` | `"2027-03-31"` |
| `Yes/No` | `True` o `False`, con mayúscula inicial | `"True"` |
| `Multiple Choice` | El `value` de la opción elegida, no su `text` | `"M"` |

- B1 Admin muestra un valor `Yes/No` de `True` como Sí y `False` como No, y no muestra nada para cualquier otra cadena.
- B1 Admin muestra un valor de `Multiple Choice` como el `text` de la opción correspondiente, o como el valor original cuando ninguna opción coincide.
- Un valor puede contener hasta 4,000 caracteres.

## Valores de campo {#field-values}

| Método y ruta | Propósito |
|---|---|
| `GET /membership/personfieldvalues/person/:personId` | Cada valor guardado para una persona |
| `GET /membership/personfieldvalues/field/:fieldId` | El valor de un campo para cada persona que tenga uno |
| `POST /membership/personfieldvalues` | Establece o borra valores. El cuerpo es un arreglo de `{ personId, fieldId, value }` |

Un valor tiene `id`, `churchId`, `personId`, `fieldId` y `value`. Hay como máximo un valor por persona y campo, y una persona a la que nunca se le ha completado un campo no tiene fila para él. Trata un valor ausente como vacío.

Establece un valor y borra otro para la misma persona:

```http
POST /membership/personfieldvalues
Authorization: Bearer <token>
Content-Type: application/json

[
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" },
  { "personId": "Pq7Rs2Tu4Vw", "fieldId": "g6H7i8J9k0L", "value": "" }
]
```

```json
[
  { "id": "m1N2o3P4q5R", "churchId": "AbC123XyZ90", "personId": "Pq7Rs2Tu4Vw", "fieldId": "a1B2c3D4e5F", "value": "2027-03-31" }
]
```

- **Los valores se identifican por persona y campo.** Nunca envías el `id` de un valor. Enviar un valor para una persona y un campo que ya tienen uno lo reemplaza.
- **Un valor vacío elimina la fila.** Envía `""` o `null`, u omite `value`, para borrar un campo. No hay ruta `DELETE` para los valores.
- **La respuesta es el conjunto completo de valores de la persona.** Para cada persona nombrada en la solicitud, la API devuelve todos los valores que tiene ahora, incluidos los campos que no enviaste.
- **No se comprueban los IDs.** La API no confirma que `personId` y `fieldId` existan antes de guardar un valor.

## Filtrar personas y listas guardadas {#filtering-people-and-saved-lists}

Los campos personalizados pueden filtrar personas en dos lugares. Ambos comparan contra la cadena guardada, así que usa los formatos de [Tipos de campo](#field-types).

**Búsqueda de personas.** `POST /membership/people/advancedSearch` recibe un arreglo de condiciones (consulta [Endpoints de Membership](./endpoints/membership.md#people)). Una condición cuyo `field` es `personField_` seguido del id de un campo filtra por ese campo:

```json
[
  { "field": "personField_a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
]
```

Las condiciones de campos personalizados se combinan con AND, junto con cualquier condición estándar de la misma solicitud. Una condición que nombra un campo que no existe no devuelve a nadie.

**Listas guardadas.** Una [lista guardada](../../b1-admin/people/lists.md) almacena su filtro como un árbol `rules` en `/membership/lists`. Una condición de campo personalizado en ese árbol usa el proveedor `field` y pone el id del campo en `entityId`:

```json
{
  "match": "all",
  "conditions": [
    { "provider": "field", "entityId": "a1B2c3D4e5F", "operator": "lessThan", "value": "2026-12-01" }
  ]
}
```

Envía `{ "rules": ... }` a `/membership/lists/preview` (requiere `People.View`) para obtener las personas que coinciden sin guardar una lista.

Los operadores dependen del tipo del campo:

| `fieldType` | Operadores |
|---|---|
| `Whole Number`, `Decimal` | `equals`, `greaterThan`, `greaterThanEqual`, `lessThan`, `lessThanEqual`. Ambos lados se leen como números |
| `Date` | `equals` (el mismo día del calendario), `greaterThan` (después), `lessThan` (antes) |
| `Textbox`, `Yes/No`, `Multiple Choice` | `equals`, `contains`, `startsWith`, `endsWith`, sin distinguir mayúsculas. `contains` es el predeterminado |

Solo se comparan los valores guardados, así que una persona sin valor para el campo nunca coincide, sea cual sea el operador. Un número o una fecha que no se pueden leer tampoco coinciden.

## Acciones Set Field

Dos automatizaciones pueden escribir un campo personalizado sin llamar a los endpoints anteriores: la acción **Set Field** de un paso de flujo de trabajo (consulta [Asignar un campo](../../b1-admin/serving/workflows.md#setting-a-field)) y la acción `setField` de una lista guardada, que se ejecuta para cada persona que la actualización nocturna añade a la lista. Ambas nombran su destino en una propiedad `field`. Un campo personalizado se direcciona como `personField_` seguido del id del campo, la misma forma que usa la búsqueda de personas:

```json
{ "field": "personField_a1B2c3D4e5F", "value": "True" }
```

- **El valor se guarda tal como se indica.** Sigue las mismas reglas que `POST /membership/personfieldvalues`: no se comprueba frente al tipo del campo, y un valor vacío borra lo que la persona tenía.
- **Un id de campo desconocido se rechaza.** Si la iglesia no tiene un campo con ese id (por ejemplo, porque el campo se eliminó), no se escribe nada. Un flujo de trabajo registra la acción fallida en el historial de la tarjeta y continúa con las acciones restantes del paso. Una actualización de lista registra el error y continúa con el resto de la actualización.
- **Una acción de flujo de trabajo también puede llevar `fieldLabel`.** B1 Admin guarda allí el nombre del campo, y el historial de la tarjeta lo muestra en lugar de la clave `personField_`.
- Un `field` sin el prefijo nombra en cambio uno de los campos integrados de la persona.

## Páginas relacionadas

- [Campos personalizados](../../b1-admin/settings/custom-fields.md) -- Cómo el personal de la iglesia define los campos y los completa desde B1 Admin
- [Claves de API](./api-keys.md) -- Crear una clave y elegir sus alcances
- [Endpoints de Membership](./endpoints/membership.md) -- Los endpoints de personas a los que se adjuntan estos campos

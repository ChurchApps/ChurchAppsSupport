---
title: "Lotes de cambios"
description: "Revise las importaciones masivas y las acciones masivas sobre personas que se ejecutan en B1 Admin, vea qué registros tocó cada una y deshaga un lote dentro de los 30 días."
---

# Lotes de cambios

<div class="article-intro">

Cada cambio masivo en B1 Admin se registra como un **lote**: una importación de la herramienta B1 Transfer, una actualización o eliminación masiva de personas, o la adición y eliminación de muchos miembros de grupo a la vez. La página de **Lotes** los enumera, muestra exactamente qué registros tocó cada uno y le permite deshacer un lote que salió mal, restaurando los registros afectados a como estaban antes.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar configuración de la iglesia** (en la sección **Contenido** de los permisos de un rol). Abre el menú **Configuración**, que incluye **Lotes**. Consulte [Roles y permisos](./roles-permissions.md).
- Estos no son lotes de donaciones. Los lotes de ofrendas y depósitos están en **Donaciones > Lotes**; consulte [Lotes de donaciones](../donations/batches.md).

</div>

## Abrir la página de Lotes {#opening-the-batches-page}

1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin) y despliegue **Configuración**.
2. Haga clic en **Lotes**. También puede ir directamente a **/settings/batches**, o escribir "trabajos por lotes" o "ediciones masivas" en la búsqueda del menú Jump.

La página se titula **Lotes** con el subtítulo *Revise y deshaga importaciones y acciones masivas*. Enumera los 500 lotes más recientes, del más nuevo al más antiguo. Hasta que se ejecute una acción masiva o una importación, dice **No se encontraron lotes**.

## Qué crea un lote {#what-creates-a-batch}

| Dónde | Qué hizo | Etiqueta del lote | Origen |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Importó personas, grupos, donaciones, asistencia o formularios a su **Base de datos de B1** | *Importación desde `<origen>` `<fecha>`* (por ejemplo, *Importación desde Breeze 24/11/2026*) | `import` |
| [Acciones masivas de personas](../people/bulk-editing.md) | **Establecer estado de membresía**, **Establecer estado civil**, **Establecer género**, **Establecer exclusión del directorio** o **Establecer campus** | *Actualización masiva de N personas* | `bulk-update` |
| [Acciones masivas de personas](../people/bulk-editing.md) | **Eliminar** personas seleccionadas | *Eliminación masiva de N personas* | `bulk-delete` |
| [Acciones masivas de personas](../people/bulk-editing.md) | **Añadir al grupo** | *Añadir N miembros de grupo* | `bulk-add` |
| [Acciones masivas de personas](../people/bulk-editing.md) | **Quitar del grupo** | *Quitar N miembros de grupo* | `bulk-remove` |

**Establecer campo personalizado** y **Añadir al flujo de trabajo** masivos no crean un lote, y tampoco los cambios que hace registro por registro. Esos aparecen en el [Registro de auditoría](../reports/audit-log.md) como entradas normales.

:::info
Una importación solo se registra como lote cuando la herramienta de transferencia puede comunicarse con B1 al inicio de la importación. Si no puede, la importación se ejecuta igualmente, pero no aparecerá aquí y no se puede deshacer desde esta página.
:::

## Leer la lista {#reading-the-list}

Cada fila muestra:

- **Etiqueta**: lo que hizo el lote, como se indica arriba.
- **Origen**: `import`, `bulk-update`, `bulk-delete`, `bulk-add` o `bulk-remove`.
- **Estado**: **abierto** mientras la acción sigue en curso, **completado** cuando terminó, **deshecho** después de un deshacer exitoso, **parcial** cuando un deshacer restauró algunos registros pero omitió o no pudo restaurar otros, o **fallido**.
- **Elementos**: cuántos registros tocó el lote.
- **Creado**: la fecha y hora en que se ejecutó.
- **Creador**: el ID de la cuenta de usuario que lo ejecutó.
- **Acciones**: **Ver resultados**, y **Deshacer** para los lotes cuyo estado es **completado**.

## Ver qué cambió un lote {#viewing-what-a-batch-changed}

Haga clic en **Ver resultados** en una fila. El cuadro de diálogo **Resultados del lote** enumera cada entrada de auditoría que escribió el lote, una línea por registro, con la **Fecha**, la **Acción** (como *Persona guardada* o *Miembro de grupo eliminado*), el **Tipo de entidad** y el **ID de entidad**. Si el lote no escribió nada, el cuadro dice **No hay registros en este lote**. Haga clic en **Cerrar** cuando termine.

Para ver los valores anteriores y nuevos de uno de esos registros, abra el [Registro de auditoría](../reports/audit-log.md) y despliegue la entrada correspondiente.

## Deshacer un lote {#undoing-a-batch}

Deshacer devuelve cada registro que tocó el lote a como estaba justo antes de que se ejecutara: los registros que creó el lote se eliminan, los registros que cambió recuperan sus valores anteriores, y los registros que eliminó se restauran.

1. En la fila del lote, haga clic en **Deshacer**. Solo se ofrece para lotes con el estado **completado**, y únicamente dentro de los **30 días** posteriores a la ejecución del lote.
2. Lea la advertencia: *Los registros modificados desde que se creó este lote se omitirán. Esto no se puede revertir.* Luego el cuadro pregunta: *¿Deshacer el lote "`<etiqueta>`"? Esto restaurará los registros afectados a su estado anterior al lote.*
3. Haga clic en **Deshacer**. El botón dice **Deshaciendo...** mientras trabaja; deje el cuadro abierto hasta que termine.

Cuando termina, el cuadro informa lo que pasó:

- **Se restauraron N registro(s).**: se muestra en verde cuando todo se restauró, o en ámbar cuando algo se omitió o falló.
- **Omitidos (N)**: registros que alguien editó después de que se ejecutó el lote. B1 no los toca para que el deshacer no sobrescriba el cambio más reciente. Cada uno aparece con su tipo de entidad e ID para que pueda revisarlo a mano.
- **Fallidos (N)**: registros que B1 no pudo restaurar, con el motivo. Las causas habituales son una entrada de auditoría cuyos detalles eran demasiado grandes para conservarse (muestra *instantánea truncada*; el Registro de auditoría las marca como *Los detalles se truncaron y esta entrada no se puede deshacer*) o un tipo de registro que no se puede revertir.

Haga clic en **Cerrar**. El estado del lote cambia a **deshecho** cuando todo se restauró, o a **parcial** cuando algo se omitió o falló. Cada registro restaurado también recibe su propia entrada *deshecho* en el Registro de auditoría, así que el deshacer en sí es trazable.

:::warning
Deshacer es permanente: no existe "rehacer". Use **Ver resultados** primero para confirmar que el lote es el que quiere, y recuerde que un registro que alguien haya tocado desde el lote se omite en lugar de restaurarse.
:::

:::tip
Después de una importación grande que salió mal (personas duplicadas, estado de membresía incorrecto, una columna mal asignada), deshaga el lote de importación aquí, corrija el archivo de origen y vuelva a ejecutar la importación, en lugar de eliminar a las personas a mano. Para personas que entraron dos veces en importaciones separadas, use [Posibles duplicados](../people/searching-people.md#possible-duplicates).
:::

## Artículos relacionados {#related-articles}

- [Registro de auditoría](../reports/audit-log.md): el historial completo de cambios del que provienen las entradas de cada lote
- [Edición masiva de personas](../people/bulk-editing.md): las acciones que crean lotes de actualización, eliminación, adición y eliminación de grupo
- [Importar datos](../people/importing-data.md): las importaciones de B1 Transfer que crean lotes de importación
- [Lotes de donaciones](../donations/batches.md): los lotes de ofrendas en Donaciones, que son otra cosa

---
title: "Grupos en B1 Admin"
sidebar_label: "Grupos"
description: "Configure y organice grupos en B1 Admin, incluidas categorías, miembros, calendarios y solicitudes para unirse, con una guía para encontrar la página de Grupos."
---

# Grupos

<div class="article-intro">

La sección de **Grupos** le permite organizar a los miembros de su iglesia en ministerios, grupos pequeños, estudios bíblicos, comités y más. Los grupos son la base de la vida comunitaria de su iglesia, y esta sección le ofrece las herramientas para crear, administrar y comunicarse con cada grupo en un solo lugar. Tenga en cuenta que los **Equipos** son distintos de los Grupos: los Equipos se usan para el servicio y la programación de voluntarios.

</div>

## Descripción general {#overview}

Los grupos se organizan por **categoría**. Una categoría es una etiqueta de nivel superior, como "Grupos pequeños", "Ministerios" o "Comités". Cada categoría puede contener varios grupos, lo que facilita mantener juntos los grupos relacionados.

Cuando abre la página de Grupos, verá un cuadro **Buscar grupos...**, una fila de botones de categoría y una tabla de sus grupos. Cada grupo muestra su categoría y sus etiquetas debajo del nombre, junto con su número de miembros. Escriba en el cuadro de búsqueda para encontrar un grupo por nombre o categoría, haga clic en **Todos** o en el nombre de una categoría para filtrar la lista (las cinco categorías más grandes aparecen como botones; las demás están en **Más categorías**), y haga clic en el encabezado de columna **Nombre** o **Personas** para ordenar. Si su iglesia tiene más de un [campus](../settings/campuses.md), una segunda fila de botones le permite mostrar solo los grupos de un campus: haga clic en el nombre de un campus, o en **Todos los campus** para mostrarlos todos. Una línea encima de la tabla cuenta los resultados (por ejemplo, "8 de 24 grupos"); haga clic en **Borrar filtros** junto a ella para mostrar de nuevo todos los grupos. Haga clic en el nombre de un grupo para abrir su página; consulte [La página del grupo](./group-page.md) para un recorrido.

Las personas con **Editar grupos** también ven un botón **Mostrar archivados** después de las categorías, que cambia la lista por sus grupos archivados con un enlace **Restaurar** en cada uno. Consulte [Archivar un grupo](./creating-groups.md#archiving-a-group).

El encabezado de la página tiene botones para el resto de la sección:

- **Salud de grupos**: compare la membresía y la asistencia de todos los grupos. Consulte [Salud de los grupos](./groups-health.md). Necesita **Ver miembros del grupo**.
- **solicitudes pendientes** (por ejemplo, "2 solicitudes pendientes"): aparece para las personas con **Editar miembros del grupo** cuando hay personas esperando unirse a un grupo. Consulte [Solicitudes para unirse a grupos](./group-join-requests.md#for-administrators).
- **Compartir**: obtenga un enlace y un código QR para la página pública de grupos de su iglesia. Consulte [Compartir un enlace al grupo](./creating-groups.md#sharing-a-group-link).
- **Exportar**: descargue la lista de grupos como archivo CSV (`groups.csv`). Tiene una fila por grupo con columnas como **Nombre**, **Categoría**, **Id. de campus**, **Política de unión**, **Hora de reunión**, **Lugar de reunión**, **Etiquetas**, **Cantidad de etiquetas**, **Cantidad de miembros** y **Tags**, además de los demás ajustes del grupo. Necesita **Editar grupos**.
- **Añadir grupo**: cree un grupo. Consulte [Crear grupos](./creating-groups.md). Necesita **Editar grupos**.

:::info
La lista solo muestra los grupos normales. Los equipos de servicio y los ministerios se administran desde [Servicio](../serving/index.md), y los [grupos confidenciales](./creating-groups.md#configuring-group-settings) se ocultan a quienes no son miembros, a menos que tengan **Ver miembros del grupo**, **Editar grupos** o **Ver personas**.
:::

## Qué puede hacer {#what-you-can-do}

Esto es lo que puede lograr en la sección de Grupos:

1. **Crear y organizar grupos**: añada grupos nuevos dentro de categorías para reflejar la estructura de su iglesia. Consulte [Crear grupos](./creating-groups.md).

2. **Orientarse en un grupo**: la página de cada grupo muestra sus detalles e indicadores de estado, sus acciones y resúmenes de sus miembros, sesiones, calendario, formularios, notas y salud. Consulte [La página del grupo](./group-page.md).

3. **Administrar los miembros del grupo**: añada y quite miembros, designe líderes y comuníquese con sus grupos. Consulte [Miembros del grupo](./group-members.md).

4. **Programar eventos**: cada grupo puede tener su propio calendario para reuniones, eventos y actividades recurrentes. Consulte [Calendario del grupo](./group-calendar.md).

5. **Administrar solicitudes para unirse**: cuando un grupo usa la política de unión **Solicitar**, revise y apruebe o rechace las solicitudes de membresía de las personas que quieren unirse. Consulte [Solicitudes para unirse a grupos](./group-join-requests.md).

6. **Registrar la asistencia**: los grupos que registran asistencia tienen sesiones en las que marca quién asistió, imprime listas de asistencia y exporta los resultados. Consulte [Registrar la asistencia](../attendance/recording-attendance.md).

7. **Exportar datos del grupo**: descargue las listas de miembros de cualquier grupo como archivo CSV para usarlas en hojas de cálculo o envíos. Consulte [Miembros del grupo](./group-members.md#exporting-group-data) para las instrucciones de exportación.

8. **Revisar la salud de los grupos**: vea el crecimiento de la membresía, la rotación y la asistencia de todos los grupos en una sola tabla. Consulte [Salud de los grupos](./groups-health.md).

## Quién puede hacer qué {#who-can-do-what}

B1 Admin muestra cada botón solo a las personas cuyo rol lo permite. En resumen: **Editar grupos** administra los grupos en sí (añadir, editar, duplicar, archivar, eliminar, exportar); **Ver miembros del grupo** y **Editar miembros del grupo** cubren ver y cambiar quién está en un grupo, aprobar solicitudes para unirse y enviar correos o notificaciones a los miembros; **Editar asistencia** y **Ver asistencia** cubren las sesiones; y los líderes de grupo obtienen notas del líder, formularios vinculados e impresión de listas para sus propios grupos. La tabla completa está en [La página del grupo](./group-page.md#who-can-do-what).

## Primeros pasos {#getting-started}

Para acceder a Grupos, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), despliegue **Personas** y haga clic en **Grupos**. Verá todos sus grupos existentes, que puede filtrar por categoría.

:::tip
Si está empezando, comience creando algunas categorías que coincidan con la estructura de su iglesia (por ejemplo, "Ministerios", "Grupos pequeños", "Comités"). Luego añada grupos individuales dentro de cada categoría. Consulte [Crear grupos](./creating-groups.md) para un recorrido paso a paso.
:::

:::info
Las personas que son miembros de grupos primero deben existir en su directorio de [Personas](../people/adding-people.md) antes de poder añadirse a un grupo. Si está configurando B1 por primera vez, [importe los datos de sus miembros](../people/importing-data.md) antes de crear grupos.
:::

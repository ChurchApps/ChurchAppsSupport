---
title: "Salud de los grupos"
description: "Revise la salud de los grupos en B1 Admin con una tabla de 90 días de miembros, altas, bajas, rotación y asistencia promedio, para detectar los grupos que necesitan seguimiento."
---

# Salud de los grupos

<div class="article-intro">

El panel de Salud de los grupos le ofrece una vista panorámica de cómo están todos sus grupos: tendencias de membresía, promedios de asistencia y crecimiento o pérdida durante los últimos 90 días, todo en una sola tabla ordenable.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita al menos unos cuantos grupos con miembros para ver datos significativos. Consulte [Crear grupos](./creating-groups.md).
- Necesita **Ver miembros del grupo** para abrir Salud de los grupos. La columna **Asistencia prom.** y el gráfico de **Tendencia de asistencia** de un grupo también requieren **Ver resumen de asistencia**; sin él, muestran un guion. Consulte [Roles y permisos](../people/roles-permissions.md).
- Los datos de asistencia se obtienen de las sesiones registradas. Consulte la sección de [Asistencia](../attendance/index.md).

</div>

## Abrir Salud de los grupos {#opening-groups-health}

En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Personas**, haga clic en **Grupos** y luego en el botón **Salud de grupos** en el encabezado de la página. El panel carga una tabla con una fila por grupo.

## Columnas {#columns}

| Columna | Qué muestra |
|--------|--------------|
| **Nombre** | El nombre del grupo, enlazado a la página de detalle del grupo |
| **Categoría** | La categoría del grupo |
| **Miembros** | Número actual de miembros activos |
| **Altas (90 d)** | Miembros que se unieron en los últimos 90 días |
| **Bajas (90 d)** | Miembros que se fueron en los últimos 90 días |
| **Rotación (90 d)** | Los miembros que se fueron en los últimos 90 días como porcentaje del tamaño del grupo hace 90 días (los miembros de hoy, menos los que se unieron, más los que se fueron), con un decimal. Un grupo de 20 que perdió 2 muestra 10%. |
| **Asistencia prom.** | El número promedio de personas registradas como presentes por sesión en las últimas 13 semanas, con un decimal, o "-" si el grupo no tuvo sesiones en ese tiempo (o no tiene **Ver resumen de asistencia**) |
| **Edad prom.** | Edad promedio de los miembros con fecha de nacimiento registrada, redondeada al año completo, o "-" si ninguno tiene una |
| **Mujeres** / **Hombres** | Cuántos miembros son mujeres y cuántos son hombres |

Solo se muestran los grupos regulares; los equipos de servicio y los ministerios se omiten. La tabla comienza ordenada por nombre. Haga clic en cualquier encabezado de columna para ordenar la tabla por esa columna. Haga clic de nuevo para invertir la dirección del orden. Haga clic en **Grupos** en la parte superior de la página para volver a la lista de Grupos.

## La salud de un grupo {#one-groups-health}

La página de cada grupo tiene una sección de **Salud** con un resumen de una línea (miembros, altas y bajas en los últimos 90 días). Haga clic en **Ver salud** para abrir la vista de salud del grupo: sus cifras de **Miembros**, **Altas (90 d)**, **Bajas (90 d)** y **Rotación (90 d)**, un gráfico de columnas de **Cambios de membresía (12 meses)** con las personas que **se unieron** y **se fueron** cada mes, un gráfico de líneas de **Tendencia de asistencia** con la asistencia semanal para los grupos que registran asistencia, y gráficos de **Edad** y **Género** de sus miembros. Los gráficos sin datos dicen "Sin datos". La sección y la vista aparecen para las personas con **Ver miembros del grupo**; consulte [La página del grupo](./group-page.md#health).

## Usar los datos de salud {#using-health-data}

- **Rotación alta + pocas altas**: un grupo que se encoge y no reemplaza a los miembros perdidos. Vale la pena conversar con el líder del grupo.
- **Muchas altas + poca asistencia**: las personas se inscriben pero no asisten. Considere un seguimiento de participación.
- **Asistencia promedio alta**: un grupo sano y activo. Puede servir de modelo para otros grupos.

:::tip
Al hacer clic en el nombre de un grupo, se va directamente a la página de detalle del grupo, donde puede revisar a los miembros individuales, los registros de asistencia y los eventos del calendario.
:::

## Artículos relacionados {#related-articles}

- [Crear grupos](./creating-groups.md): configure grupos
- [Miembros del grupo](./group-members.md): administre la membresía de los grupos
- [Seguimiento de asistencia](../attendance/tracking-attendance.md): registre las sesiones de asistencia que alimentan este panel

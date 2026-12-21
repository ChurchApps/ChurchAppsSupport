---
title: "Informe de participación"
description: "Use el informe de Participación de B1 Admin para comparar la asistencia con el período anterior, ver a los visitantes primerizos que regresaron, detectar a las personas que dejaron de asistir y seguir la participación en grupos y voluntariados."
---

# Informe de participación

<div class="article-intro">

El informe de Participación compara un rango de fechas con la misma cantidad de días inmediatamente anterior. Muestra quién asistió, quién visitó por primera vez y regresó, quién asistió en el período anterior pero no en este, cómo cambió la participación en los grupos y (para los editores de planes) cuántas personas sirvieron en cada ministerio. Cada lista puede abrirse para ver las personas detrás del número y exportarse a una hoja de cálculo.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita los [permisos](../settings/roles-permissions.md) **Ver asistencia** y **Ver personas**. Sin cualquiera de los dos, la pestaña **Participación** no aparece.
- El conteo de **Voluntarios** y la tabla **Voluntarios por ministerio** también requieren **Editar planes**.
- El informe se elabora a partir de los registros de entrada y de la asistencia registrada, así que asegúrese de que la asistencia se [registre de forma consistente](../attendance/tracking-attendance.md).

</div>

## Generar el informe {#running-the-report}

1. Abra el [menú de salto](../introduction.md#getting-around-with-the-jump-menu) y elija **Personas > Asistencia**.
2. Haga clic en **Todos los años** y luego elija la pestaña **Participación** (después de **Asistencia de grupos**).
3. El informe se abre con los últimos 28 días, terminando hoy. Para cambiar el período, indique **Desde** y **Hasta** y haga clic en **Generar informe**. El período puede durar de 1 a 366 días; fuera de ese rango, **Generar informe** queda deshabilitado y el informe muestra "Elija un período de 1 a 366 días."

El encabezado muestra el período, seguido de "Comparado con la misma cantidad de días a partir de" la fecha de inicio del período de comparación. Por ejemplo, un período de 28 días se compara con los 28 días inmediatamente anteriores. Cada persona se cuenta una vez por fecha, aunque haya asistido a más de un servicio ese día.

## Tarjetas de resumen {#summary-cards}

En la parte superior, una fila de tarjetas muestra los conteos del período. Haga clic en una tarjeta para ver la lista de personas que cuenta.

| Tarjeta | A quién cuenta |
|---|---|
| **Asistieron** | Todas las personas que asistieron al menos una vez en el período. La tarjeta también muestra cuántas asistieron en el período anterior. |
| **Primera visita registrada** | Personas cuya primera asistencia registrada cae dentro del período ("Sin visita anterior registrada"). |
| **Regresaron** | Visitantes primerizos que asistieron en más de una fecha del período, con el porcentaje de visitantes primerizos que volvieron. |
| **Ausentes en este período** | Personas que asistieron en el período anterior pero no en este. |
| **Voluntarios** | Personas con una asignación de servicio aceptada en un plan con fecha dentro del período, en un ministerio que no es confidencial. Solo se muestra a las personas con **Editar planes**. |

Debajo de las tarjetas, una línea informa sobre los hogares: cuántos tuvieron una primera visita registrada en el período y cuántos de ellos asistieron en otra fecha. Distintos miembros de un mismo hogar pueden haber venido en visitas diferentes.

Las personas que han sido eliminadas de su directorio quedan fuera de todos los conteos.

## Asistencia semanal {#weekly-attendance}

El gráfico **Asistencia semanal** muestra el número de personas únicas en cada tramo de siete días, contado desde la fecha **Desde** (no desde el domingo). El último tramo puede tener menos de siete días. Haga clic en **Exportar semanas** para descargar la fecha de inicio y el conteo de cada semana.

## Lista de personas {#people-list}

Debajo del gráfico, la lista de la tarjeta seleccionada muestra el nombre de cada persona, los **Días de asistencia** en el período, los **Días anteriores** de asistencia en el período de comparación y la **Última visita en el rango o la comparación**. Los nombres se ordenan alfabéticamente y enlazan al registro de la persona.

- Escriba en **Buscar persona** para reducir la lista por nombre.
- La lista muestra 25 personas a la vez; haga clic en **Mostrar más** para ver las siguientes 25.
- Haga clic en **Exportar personas** para descargar como archivo CSV la lista que está viendo, incluido cualquier filtro de nombre.

## Voluntarios por ministerio {#ministry-volunteers}

Las personas con **Editar planes** también ven la tabla **Voluntarios por ministerio**. Para cada ministerio enumera los **Voluntarios** (personas con una asignación aceptada en el período), **Anterior** (el mismo conteo para el período de comparación) y el **Cambio**, con los mayores aumentos primero. Cada persona se cuenta una vez por ministerio. Los ministerios confidenciales quedan fuera. Haga clic en **Exportar ministerios** para descargar la tabla.

## Participación en grupos {#group-participation}

La tabla **Participación en grupos** enumera cada grupo que tuvo sesiones de asistencia en cualquiera de los dos períodos:

- **Personas** -- personas únicas que asistieron a una sesión en el período.
- **Anterior** -- el mismo conteo para el período de comparación.
- **Cambio** -- la diferencia, con los mayores aumentos listados primero.
- **Sesión con más asistencia** -- la mayor cantidad de personas en una sola sesión del período.
- **Capacidad** -- la capacidad del grupo, si se ha definido una. Cuando la sesión con más asistencia alcanzó el 80 % de la capacidad o más, se marca como **Cerca o por encima del límite**.

Los nombres de los grupos enlazan al grupo. Los grupos confidenciales quedan fuera. Haga clic en **Exportar grupos** para descargar la tabla.

:::tip
Use **Ausentes en este período** para crear una lista de seguimiento de las personas que dejaron de asistir, y **Regresaron** para ver si los visitantes primerizos están volviendo.
:::

## Artículos relacionados {#related-articles}

- [Informes de asistencia](./attendance-reports.md) -- Tendencia de asistencia, Asistencia de grupos y Asistencia de grupos por día
- [Registro de asistencia](../attendance/tracking-attendance.md) -- cómo se recopilan los datos de asistencia
- [Roles y permisos](../settings/roles-permissions.md) -- conceda los permisos que necesita el informe

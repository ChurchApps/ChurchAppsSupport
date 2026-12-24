---
title: "Informes"
description: "Encuentre y ejecute los informes integrados de B1 Admin para cumpleaños, tendencias de asistencia, totales de donaciones y el registro de auditoría, según la sección en la que se encuentre."
---

# Informes

<div class="article-intro">

B1 Admin le ofrece varias formas de obtener datos sobre su congregación, asistencia y donaciones. Los informes están integrados en las secciones correspondientes de la aplicación, en lugar de estar en una única página de Informes.

</div>

## Video de capacitación {#training-video}

<YouTube id="WGhXBPTf_Ac" title="Ejecutar informes en B1" next="Conectar integraciones en B1" nextUrl="/docs/b1-admin/integrations" />

## Dónde encontrar los informes {#where-to-find-reports}

### Personas {#people}
- **[Listas de cumpleaños y aniversarios](./birthday-report.md)** -- Filtre por Mes de nacimiento o Mes de aniversario en **Personas → Búsqueda avanzada** para obtener una lista de los próximos cumpleaños o aniversarios, o ejecute los informes **Cumpleaños por mes** y **Aniversarios por mes** por dirección (consulte más abajo).

### Asistencia {#attendance}
- **[Informes de asistencia](./attendance-reports.md)** -- Las tendencias de asistencia y los datos de asistencia por grupo se encuentran en la sección **Asistencia**.
- **[Informe de participación](./engagement-report.md)** -- Compare un periodo con el anterior: visitantes nuevos que regresaron, personas que dejaron de asistir y participación de grupos y voluntarios. Se encuentra en la pestaña **Engagement** bajo **Asistencia > Todos los años**.

### Donaciones {#donations}
- **[Resumen de donaciones](./donation-summary.md)** -- Los totales de donaciones y los desgloses por fondo se encuentran en la sección **Donaciones**.

### Configuración {#settings}
- **[Registro de auditoría](./audit-log.md)** -- Registre todos los cambios y acciones de su sistema de gestión de iglesias (se encuentra en **Configuración → Registro de auditoría**).

## Ejecutar un informe por dirección {#running-a-report-by-address}

Los informes integrados de B1 se abren en **admin.b1.church/reports/`<nombre>`**. No tienen una entrada en los menús, así que guarde en marcadores los que use. Cada página de informe muestra el título y la descripción del informe, un panel **Filtrar informe** a la derecha con los menús desplegables y las fechas del informe, y un botón **Ejecutar informe**; los resultados aparecen a la izquierda como tabla o gráfico, con impresión y **Opciones de descarga** cuando el informe las ofrece. Un informe solo se carga para las personas con el permiso que necesita.

| Dirección | Informe | Filtros | Necesita |
|---|---|---|---|
| `/reports/birthdays` | **Cumpleaños por mes** -- todas las personas con cumpleaños en el mes elegido | **Mes**, **Grupo** | Ver personas |
| `/reports/anniversaries` | **Aniversarios por mes** -- todas las personas con aniversario en el mes elegido | **Mes**, **Grupo** | Ver personas |
| `/reports/attendanceTrend` | [Tendencia de asistencia](./attendance-reports.md#attendance-trend) -- visitas por semana | Campus, Servicio, Horario de servicio, Grupo, fechas | Ver asistencia |
| `/reports/headcountTrend` | **Tendencia de conteo** -- los totales de [conteo](../attendance/headcount-entry.md) ingresados a mano por semana, como gráfico de líneas y tabla | Campus, Servicio, Horario de servicio, Grupo | Ver asistencia |
| `/reports/groupAttendance` | [Asistencia por grupo](./attendance-reports.md#group-attendance) -- quién asistió a cada sesión de grupo | Campus, Servicio, fechas | Ver asistencia |
| `/reports/dailyGroupAttendance` | [Asistencia de grupo por día](./attendance-reports.md#daily-group-attendance) -- el conteo de un grupo por día | Campus, Servicio, Horario de servicio, Grupo | Ver asistencia |
| `/reports/donationSummary` | [Resumen de donaciones](./donation-summary.md) -- totales de donaciones por fondo | Fondo, fechas | Ver resúmenes de donaciones |
| `/reports/lapsedGivers` | [Donantes inactivos](../donations/donation-reports.md#lapsed-givers) -- personas que donaron en un periodo pero no desde entonces | Fechas del periodo | Ver donaciones |

El [Informe de participación](./engagement-report.md) no tiene dirección propia; ábralo desde **Asistencia > Todos los años > Engagement**. Los informes de asistencia y de donaciones también se pueden abrir desde sus propias secciones (**Asistencia > Todos los años** y **Donaciones > Resumen**), que es la forma habitual de ejecutarlos.

:::info
Los informes dependen de una captura de datos constante. Asegúrese de que su equipo [registre la asistencia](../attendance/tracking-attendance.md), [registre las donaciones](../donations/recording-donations.md) y mantenga actualizados los [registros de personas](../people/adding-people.md) para obtener los resultados más precisos.
:::

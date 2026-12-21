---
title: "Asistencia"
description: "Revise la asistencia semanal, las salas y los invitados en B1 Admin, y luego configure campus, horarios de servicio, conteos totales y registro de entrada en quiosco desde la página de Asistencia."
---

# Asistencia

<div class="article-intro">

La sección de Asistencia en B1 Admin le ofrece una vista completa de quién asiste a su iglesia y de cómo crecen sus grupos con el tiempo. Desde la configuración de campus y horarios de servicio hasta la revisión de tendencias y la configuración del autoservicio de registro de entrada, todo lo necesario para registrar y entender la asistencia se gestiona desde esta página.

</div>

## Descripción de la página {#page-overview}

Para abrir la página, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Personas** y haga clic en **Asistencia**. La página se abre con un resumen de **esta semana** (de domingo a sábado).

La columna izquierda muestra las fechas de la semana y el número total de personas **en la sala**: su conteo total si se introdujeron conteos totales esta semana, o de lo contrario el número de personas registradas. Debajo del total verá cuántas se registraron, contaron y cuántos fueron invitados, además de una división por servicio cuando tiene más de uno. Si nadie se ha registrado todavía esta semana, se indica así y se muestra la última fecha en que se registró asistencia (por ejemplo, "Último registro 25 de ene de 2026: 10").

El área principal de la página muestra:

- **Salas**: cada grupo al que las personas se registraron esta semana, con el número de registros (y una barra de capacidad para los grupos que tienen capacidad de registro). Haga clic en un grupo para abrirlo, o haga clic en **Hoy** junto a él para ver quién está en esa sala hoy.
- **Invitados**: personas que se registraron como invitados esta semana. Haga clic en un nombre para abrir su registro.
- **Últimas 13 semanas**: un pequeño gráfico de barras de los registros semanales, con cuántas de esas semanas tuvieron registros. Su enlace **Todos los años** abre los informes.
- **Conteos totales de esta semana**: conteos totales introducidos para los servicios de esta semana.

### Ver quién está en una sala hoy {#seeing-who-is-in-a-room-today}

Haga clic en **Hoy** junto a una sala de la lista **Salas** para abrir una ventana con el nombre de la sala (por ejemplo, "Kids Room 1 hoy"). Muestra a todas las personas registradas en las sesiones de esa sala con fecha de hoy, la primera registrada primero, con un resumen como "12 registradas, 3 aún no recogidas" en la parte superior.

Cada fila muestra el nombre de la persona y los [detalles del registro](recording-attendance.md#check-in-details): **Registrado**, y, cuando alguien los tenga, **Registrado por**, **Salida registrada** y **Recogido por**. Si la sala se reúne en más de un horario de servicio hoy, se agrega una columna **Horario de servicio**. Haga clic en un nombre para abrir el registro de la persona (si puede ver personas). Si nadie se ha registrado hoy en la sala, la ventana dice "Nadie se ha registrado en esta sala hoy."

:::tip
Use esto durante un servicio para responder "¿quién sigue en la guardería?" de un vistazo: cualquiera sin una hora de **Salida registrada** aún no ha sido recogido.
:::

## Acciones {#actions}

La columna izquierda también contiene las acciones de la página. Cada una se abre en el área principal; haga clic en el enlace de regreso **Asistencia** para volver al resumen semanal.

### Live Check-in {#live-check-in}

Haga clic en **Live Check-in** para supervisar el registro de un servicio en curso: conteos por sala, capacidad y personal de voluntarios, actualizados cada 15 segundos; avisar a un padre; mover a un niño a otra sala; las recogidas de hoy; una lista de evacuación que puede congelar e imprimir; y la transmisión de emergencia. Las personas con **Edit Church Settings** también tienen una pestaña **Stations** para administrar las tabletas de registro registradas. Consulte [Live Check-in](live-check-in.md).

### Configuración {#setup}

Haga clic en **Configuración** para configurar los elementos básicos del seguimiento de asistencia (solo aparece para las personas con el permiso de asistencia **Editar servicios**). Aquí define sus campus, añade servicios y horarios de servicio a cada campus (incluido un horario de registro opcional para cada horario de servicio) y ve qué [grupos](../groups/creating-groups.md) están asignados a esos horarios de servicio. En la parte superior aparecen los totales de campus, horarios de servicio, grupos con y sin horario, y grupos en total. Solo necesita hacer esto una vez, aunque puede actualizarlo cada vez que cambie su horario. Consulte [Configuración de asistencia](setup.md) para una guía completa.

### Todos los años (Informes) {#all-years-reports}

Haga clic en **Todos los años** para abrir los informes de asistencia. Las pestañas en la parte superior cambian entre **Tendencia de asistencia** (tendencias de toda la iglesia a lo largo del tiempo), **Tendencia de conteo total** (totales de conteo por semana) y **Asistencia por grupo** (asistencia desglosada por cada grupo). Use los filtros para reducir los resultados por rango de fechas, campus u horario de servicio. Consulte [Seguimiento de asistencia](tracking-attendance.md) para más detalles sobre el uso de informes y filtros.

### Introducir conteo total {#enter-headcount}

Haga clic en **Introducir conteo total** para registrar un conteo total simple de un servicio, horario de servicio o grupo, en lugar de una lista nominal. Consulte [Registro de conteo total y tendencia](headcount-entry.md) para más detalles.

### Quiosco {#kiosk}

Haga clic en **Quiosco** para abrir la configuración del **Tema del quiosco**, donde establece la imagen de fondo del quiosco de registro y la pantalla de inactividad. Un enlace **Registro de entrada en quiosco, QR y etiquetas** lo lleva a la configuración completa de [B1 CheckIn](check-in.md), que también cubre el registro de invitados por QR y el [diseñador de etiquetas](labels.md). Los colores del quiosco provienen de **Móvil > Tema de la app**.

## Quién ve qué {#who-sees-what}

La página de Asistencia muestra cada parte solo a las personas cuyo rol lo permite:

| Parte de la página | Permiso necesario |
|------------------|-------------------|
| El total de esta semana, **Salas**, **Invitados**, **Conteos totales de esta semana** y las listas de salas de **Hoy** | **Ver asistencia** |
| El gráfico de **Últimas 13 semanas** y los informes de **Todos los años** | **Ver resumen de asistencia** para el gráfico; **Ver asistencia** para **Todos los años** |
| **Live Check-in** | **View People** más **View Attendance** o **Edit Attendance**. Avisar, mover salas, corregir tipos y la transmisión de emergencia requieren **Edit Attendance**; la pestaña **Stations** requiere **Edit Church Settings** |
| **Introducir conteo total** | **Editar asistencia** |
| **Configuración** | **Editar servicios** |
| **Quiosco** | **Editar asistencia** o **Editar configuración de la iglesia** |

Sin **Ver asistencia**, la página solo muestra su título y las acciones que puede usar. Registrar quién asistió se hace en la página de cada grupo y requiere **Editar asistencia** -- consulte [Registrar asistencia](recording-attendance.md). Los nombres de los permisos son los que aparecen en el panel **Editar permisos**; consulte [Configurar permisos](../settings/roles-permissions.md#configuring-permissions).

## Próximos pasos {#next-steps}

- [Configuración de asistencia](setup.md): configure campus, horarios de servicio y grupos
- [Registrar asistencia](recording-attendance.md): introduzca manualmente la asistencia de una sesión de grupo e imprima las listas de asistencia de clase
- [Seguimiento de asistencia](tracking-attendance.md): vea tendencias y filtre informes
- [Registro de conteo total y tendencia](headcount-entry.md): registre y grafique totales sin una lista nominal
- [Registro de entrada](check-in.md): configure el autoservicio de registro de entrada para los servicios
- [Live Check-in](live-check-in.md) -- supervisar salas, recogidas y estaciones durante un servicio
- [Seguridad en el registro de entrada](checkin-safety.md): capacidades de salas, proporciones de voluntarios, personas autorizadas para recoger y avisos
- [Diseñador de etiquetas de registro de entrada](labels.md): diseñe las credenciales y los comprobantes de recogida impresos en el registro

:::tip
Si configura la asistencia por primera vez, comience con la guía de [Configuración de asistencia](setup.md) para definir sus campus y horarios de servicio. Una vez hecho esto, puede empezar a [registrar la asistencia](recording-attendance.md) manualmente o configurar el [autoservicio de registro de entrada](check-in.md).
:::

---
title: "La página del grupo"
description: "Oriéntese en la página de un grupo en B1 Admin: sus detalles e indicadores de estado, las acciones Editar, Correo, Texto, Notificar, Compartir y Duplicar, y las secciones Miembros, Sesiones, Calendario, Formularios vinculados, Notas del líder y Salud."
---

# La página del grupo

<div class="article-intro">

Cada grupo en B1 Admin tiene su propia página. El lado izquierdo muestra quién es el grupo y qué tiene activado; el lado derecho resume sus miembros, sus sesiones de asistencia, su calendario, los formularios vinculados, las notas de los líderes y su salud, cada uno con un enlace a la vista completa. Esta página explica qué encontrará en cada lugar, qué botones aparecen según los permisos, y en qué se diferencian los equipos de servicio y los grupos confidenciales.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita al menos un grupo. Consulte [Crear grupos](./creating-groups.md).
- Para abrir la lista completa de Grupos necesita **Editar grupos**, **Ver miembros del grupo** o **Ver personas** (o **Ver solo nombres de personas** junto con **Ver asistencia** o **Editar asistencia**). Los líderes de grupo sin esos permisos abren sus grupos desde **Mis grupos** en el [Panel](../dashboard.md#my-tasks-and-my-groups). Consulte [Roles y permisos](../people/roles-permissions.md).

</div>

## Abrir un grupo {#opening-a-group}

Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), despliegue **Personas**, haga clic en **Grupos** y haga clic en el nombre del grupo. Los grupos también se abren desde **Mis grupos** en el Panel, desde la sección **Grupos** del perfil de una persona, desde la lista de **Salas** en la página de [Asistencia](../attendance/index.md) y desde la tabla de [Salud de grupos](./groups-health.md). Cada grupo tiene una dirección web con la forma **/groups/** seguida de su ID, así que puede guardarla en marcadores.

## Detalles del grupo {#the-groups-details}

La columna izquierda muestra la identidad del grupo:

- La **foto** del grupo (o un icono genérico de grupo si no hay ninguna), el **nombre** del grupo y su **categoría**. Un equipo de servicio muestra aquí **Equipo** en lugar de una categoría.
- La **Hora de reunión** en letra grande y, debajo, el **Lugar de reunión**, cuando están completados.
- La **descripción** del grupo, mostrada como texto sin formato.
- Una fila de indicadores de estado, cada uno con una marca verde cuando la configuración está activada y una cruz gris cuando está desactivada: **Registrar asistencia**, **Imprimir gafete**, **Recogida de padres**, **Discusiones** y **Anuncios**. Los estados desactivados siguen visibles para que pueda ver de un vistazo que un canal de chat o una opción de registro se ha desactivado.
- Las **etiquetas** del grupo, seguidas de los **horarios de servicio** a los que está asignado.

Todo esto proviene de la configuración del grupo. Consulte [Configurar los ajustes del grupo](./creating-groups.md#configuring-group-settings) para saber qué significa cada uno y cómo cambiarlo.

## Acciones {#actions}

Debajo de los detalles están las acciones del grupo. B1 Admin solo muestra las que permiten sus permisos:

| Acción | Qué hace | Quién la ve |
|--------|--------------|-------------|
| **Editar** | Abre el formulario **Detalles del grupo**, donde también puede **Archivar** o **Eliminar** el grupo. Consulte [Configurar los ajustes del grupo](./creating-groups.md#configuring-group-settings). | **Editar grupos** |
| **Correo** | Envía un correo electrónico a cada miembro que tenga una dirección de correo. Consulte [Enviar correo a los miembros del grupo](./group-members.md#emailing-group-members). | **Editar miembros del grupo** |
| **Texto** | Envía un mensaje de texto a cada miembro con número de celular que no se haya dado de baja. Consulte [Enviar mensajes de texto a los miembros del grupo](./group-members.md#texting-group-members). | **Enviar mensajes de texto**, y solo cuando hay un [proveedor de mensajes de texto](../settings/church-settings.md#texting) conectado |
| **Notificar** | Envía una notificación push a los miembros que usan la aplicación B1.church. Consulte [Enviar notificaciones push a los miembros del grupo](./group-members.md#sending-push-notifications-to-group-members). | **Editar miembros del grupo** |
| **Compartir** | Muestra un enlace y un código QR de la página del grupo en su sitio de B1.church. Consulte [Compartir un enlace al grupo](./creating-groups.md#sharing-a-group-link). | Todos, en grupos normales que no sean confidenciales ni archivados |
| **Duplicar** | Copia la configuración del grupo en un grupo nuevo. Consulte [Duplicar un grupo](./creating-groups.md#duplicating-a-group). | **Editar grupos** |

Mientras edita el grupo, los botones de acción se ocultan hasta que guarde o cancele.

## Secciones {#sections}

El lado derecho de la página tiene un resumen breve por cada área. Cada resumen termina con un enlace como **Todos los miembros** que abre la vista completa en el mismo lugar; haga clic en el enlace **Volver a** con el nombre del grupo en la parte superior para regresar a los resúmenes. (La barra de direcciones cambia a medida que se mueve entre vistas, así que puede guardar en marcadores o compartir un enlace directo a la lista de miembros o a las sesiones de un grupo.)

### Miembros {#members}

Muestra hasta seis nombres de miembros como etiquetas, con **Líder** después del nombre de cada líder, luego un recuento de miembros y líderes y, cuando hay personas esperando para unirse, cuántas solicitudes están pendientes (por ejemplo, "2 pendientes"). Los nombres son enlaces a los registros de personas si puede ver personas. Haga clic en **Todos los miembros** para abrir la lista de miembros, donde puede añadir y quitar miembros, designar líderes, aprobar solicitudes para unirse, enviar mensajes a los miembros, imprimir y exportar. Consulte [Miembros del grupo](./group-members.md) y [Solicitudes para unirse a grupos](./group-join-requests.md).

Necesita **Ver miembros del grupo**, **Ver asistencia** o **Editar asistencia** para ver los nombres; de lo contrario, solo aparece el enlace **Todos los miembros**.

### Sesiones {#sessions}

Para los grupos que registran asistencia, muestra la fecha de la última sesión ("Última el 3 mar. 2026") y cuántas sesiones tiene el grupo. Haga clic en **Todas las sesiones** para abrir la lista de sesiones y registrar la asistencia. Consulte [Registrar la asistencia](../attendance/recording-attendance.md).

Si **Registrar asistencia** está desactivado, la sección dice "Active el registro de asistencia para registrar sesiones y registros de entrada de este grupo." Las personas con **Editar grupos** pueden hacer clic en **Activar asistencia** ahí mismo para activarla sin abrir la configuración del grupo. Consulte [Activar el registro de asistencia desde la página del grupo](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Calendario {#calendar}

Muestra el título y la fecha del próximo evento del grupo (con la etiqueta **Próximo**), o el más reciente (**Último**) cuando no hay nada programado. Haga clic en **Todos los eventos** para ver los eventos del grupo y añadir una temporada de reuniones de una sola vez. Consulte [Calendario del grupo](./group-calendar.md).

### Formularios vinculados {#linked-forms}

Aparece solo cuando al menos un formulario independiente está [vinculado al grupo](../forms/creating-forms.md#linking-a-form-to-a-group), y solo para los líderes del grupo y para las personas con **Administrador de formularios**. Cada formulario muestra **Abierto** o **Cerrado**. Los administradores de formularios pueden hacer clic en un formulario para abrirlo, o en **Todos los formularios** para ir a la página de Formularios. Consulte [Formularios vinculados](./group-members.md#linked-forms).

### Notas del líder {#leader-notes}

Aparece solo si usted es líder de este grupo. Muestra la nota más reciente y cuántas hay; haga clic en **Todas las notas** para leer y escribir notas que solo pueden ver los líderes del grupo. Consulte [Notas del líder](./group-members.md#leader-notes).

### Salud {#health}

Muestra "12 miembros · 3 se unieron · 1 se fue en 90 días". Haga clic en **Ver salud** para ver los gráficos de membresía, asistencia, edad y género del grupo. Consulte [La salud de un grupo](./groups-health.md#one-groups-health). Esta sección necesita **Ver miembros del grupo**.

## Equipos de servicio y ministerios {#serving-teams-and-ministries}

Los equipos de servicio y los ministerios del área de [Servicio](../serving/index.md) se guardan como grupos y se abren en la misma página, pero omiten los resúmenes:

- Un **equipo** se abre directamente en su lista de miembros, seguida de una tarjeta de **Fechas de no disponibilidad** donde el personal con **Editar planes** registra las fechas en que los voluntarios no pueden servir. Consulte [Fechas de no disponibilidad](../serving/plans.md#block-out-dates). La columna de identidad muestra **Equipo** en lugar de una categoría, y solo el **Lugar de reunión** (sin hora de reunión, descripción ni indicadores de estado). Al editar un equipo, solo se ofrecen el **Nombre del grupo** y el **Lugar de reunión**.
- Un **ministerio** se abre directamente en su lista de miembros.

Los equipos y los ministerios no tienen secciones de Sesiones, Calendario ni Salud, y no aparecen en la página principal de Grupos; administrelos desde **Servicio**.

## Grupos confidenciales {#confidential-groups}

Un grupo marcado como **Grupo confidencial** no aparece en la lista de Grupos, y su página redirige al Panel para cualquier persona que no sea miembro, a menos que tenga **Ver miembros del grupo**, **Editar grupos** o **Ver personas**. Los miembros del grupo siempre pueden abrirlo. Consulte [Configurar los ajustes del grupo](./creating-groups.md#configuring-group-settings).

## Quién puede hacer qué {#who-can-do-what}

| Para hacer esto | Necesita |
|------------|----------|
| Abrir la lista de Grupos y las páginas de grupos | **Editar grupos**, **Ver miembros del grupo** o **Ver personas**; o **Ver solo nombres de personas** con **Ver asistencia** o **Editar asistencia**; o ser miembro (para sus propios grupos) |
| Añadir un grupo, editar, duplicar, archivar, restaurar o eliminar un grupo, mostrar grupos archivados, exportar la lista de grupos, activar **Activar asistencia** | **Editar grupos** |
| Ver los nombres de los miembros, la salud del grupo, el recuento de solicitudes pendientes de un grupo e imprimir listas | **Ver miembros del grupo** (los nombres de los miembros también se muestran a quienes pueden tomar asistencia; los líderes pueden imprimir la lista de su propio grupo) |
| Añadir y quitar miembros, designar o quitar líderes, aprobar o rechazar solicitudes para unirse, enviar correo o notificar al grupo, enviar un mensaje dentro de la aplicación a los miembros, ver el botón de **solicitudes pendientes** en la página de Grupos | **Editar miembros del grupo** |
| Enviar un mensaje de texto al grupo | **Enviar mensajes de texto** más un proveedor de mensajes de texto conectado |
| Abrir el perfil de un miembro desde el grupo | **Ver personas** |
| Añadir sesiones y guardar la asistencia | **Editar asistencia** |
| Ver quién asistió a cada sesión y los recuentos de asistencia | **Ver asistencia**, o dirigir el grupo |
| Añadir eventos para el grupo en B1 Admin | **Editar contenido**, o dirigir el grupo |
| Eliminar un evento del grupo en B1 Admin | **Editar contenido** |
| Leer y escribir notas del líder, ver formularios vinculados | Dirigir el grupo (los formularios vinculados también se muestran a los **Administradores de formularios**) |

Los nombres de los permisos son los que aparecen en el panel **Editar permisos**. Consulte [Configurar permisos](../settings/roles-permissions.md#configuring-permissions).

## Artículos relacionados {#related-articles}

- [Crear grupos](./creating-groups.md): configure un grupo y sus ajustes
- [Miembros del grupo](./group-members.md): añada miembros y líderes, y comuníquese con el grupo
- [Calendario del grupo](./group-calendar.md): programe las reuniones del grupo
- [Registrar la asistencia](../attendance/recording-attendance.md): sesiones y asistencia desde la página del grupo
- [Salud de los grupos](./groups-health.md): tendencias de membresía y asistencia

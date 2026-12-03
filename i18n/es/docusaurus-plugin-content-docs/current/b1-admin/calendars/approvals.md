---
title: "Aprobaciones del calendario"
description: "Revise las solicitudes pendientes de reserva de salas y recursos en B1 Admin, compruebe los conflictos, apruébelas o recházelas, y consulte las decisiones anteriores en Historial."
---

# Aprobaciones del calendario

<div class="article-intro">

La página de Aprobaciones es donde los administradores revisan y actúan sobre las solicitudes pendientes de reserva de salas y recursos, así como los eventos del calendario que requieren aprobación antes de publicarse.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure las salas o recursos con un **Grupo de aprobación** en [Salas y recursos](./rooms-resources.md)
- Necesita el permiso **Editar contenido**, o **Resolver conflictos de calendario y aprobaciones** (ambos en la sección **Contenido** de [Roles y permisos](../settings/roles-permissions.md)). Sin **Editar contenido**, el menú **Calendarios** no se muestra; en ese caso, abra Aprobaciones desde el enlace de aprobaciones pendientes del **Panel** o desde el correo de aprobación.

</div>

## Abrir Aprobaciones {#opening-approvals}

En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Calendarios** y haga clic en **Aprobaciones**. Aquí aparecen las solicitudes de reserva pendientes y los eventos en espera de revisión. Use los botones **Pendientes** e **Historial** en la parte superior para cambiar entre las solicitudes que aún necesitan una decisión y las que ya fueron resueltas.

## Solicitudes de reserva {#booking-requests}

Cuando alguien reserva una sala o recurso que tiene un **Grupo de aprobación**, y no es miembro de ese grupo, la solicitud aparece en la sección **Solicitudes de salas y recursos**. (Las reservas hechas por miembros del Grupo de aprobación se aprueban automáticamente). Los miembros del Grupo de aprobación también reciben un correo electrónico resumen con las nuevas solicitudes pendientes de su grupo y un enlace a esta página; los resúmenes se envían aproximadamente cada media hora, así que un mismo correo puede incluir varias solicitudes. Cada fila muestra:

- El nombre del evento y la fecha/hora
- La sala o recurso solicitado (con la cantidad para recursos de varias unidades)
- **Solicitado por**, la persona que lo pidió, con enlace a su registro
- Una insignia de estado que indica si la solicitud tiene conflictos

### Indicadores de conflicto {#conflict-indicators}

Si una solicitud se superpone con otra reserva o bloqueo de la misma sala o recurso, su estado muestra una insignia **Conflictos**; pase el cursor sobre ella para ver los detalles. Las solicitudes sin superposiciones muestran **Sin conflictos**. Revise con cuidado las solicitudes en conflicto antes de aprobar cualquiera de ellas.

### Aprobar o rechazar {#approving-or-rejecting}

Pase el cursor sobre una solicitud de reserva y haga clic en **Aprobar** o **Rechazar**. Se notifica a quien hizo la solicitud sobre la decisión (consulte [Rechazar con un motivo](#rejecting-with-a-reason)), y un mensaje "Booking approved." o "Booking rejected." lo confirma. Las reservas aprobadas bloquean esa sala o recurso para el evento; las reservas rechazadas liberan el espacio para otros.

Cada solicitud de reserva también tiene **Editar**, que abre el evento al que pertenece la reserva, y **Eliminar**, que quita solo esa solicitud de sala o recurso tras confirmarlo (el evento en sí se conserva). Eliminar requiere el permiso **Editar contenido**. Ambos también están en **Historial**.

Al hacer clic en **Aprobar**, se abre un cuadro de diálogo **Aprobar reserva** para que también pueda publicar el evento en el mismo paso:

1. Marque **Publicar en el calendario público** para hacer el evento público en el calendario de su grupo. Déjelo sin marcar para aprobar la reserva sin cambiar la visibilidad del evento.
2. Una vez marcado **Publicar en el calendario público**, puede elegir opcionalmente un calendario seleccionado en **Añadir también al calendario** para incluir el evento también en uno de sus [calendarios seleccionados](./curated-calendar.md). Déjelo en **Ninguno** para omitir este paso. (Esta opción solo aparece si tiene el permiso **Editar contenido**; **Resolver conflictos de calendario y aprobaciones** por sí solo puede publicar, pero no añadir a un calendario seleccionado).
3. Haga clic en **Aprobar**.

## Rechazar con un motivo {#rejecting-with-a-reason}

Al hacer clic en **Rechazar** en una solicitud de reserva o de evento, se abre el cuadro de diálogo **Rechazar solicitud**, que pregunta "¿Está seguro de que desea rechazar esta solicitud?" y ofrece un cuadro **Motivo (opcional)** (hasta 500 caracteres).

1. Escriba el motivo si quiere que quien hizo la solicitud sepa por qué, por ejemplo "El salón se está renovando esa semana; pruebe la capilla." Déjelo en blanco para enviar solo la decisión.
2. Haga clic en **Rechazar**.

Quien hizo la solicitud recibe una notificación en la app de B1. Sin motivo, el texto dice, por ejemplo, *Your request for Fellowship Hall for "Youth Lock-In" was rejected.*; con motivo, el texto que escribió aparece después de la decisión, tras dos puntos. Las aprobaciones envían la misma notificación con *approved*. La notificación enlaza a la página **Mis solicitudes** del miembro.

## Eventos pendientes {#pending-events}

Los eventos que los miembros solicitan (por ejemplo, desde **Solicitar un evento** en la app de B1) aparecen en la sección **Solicitudes de eventos** con su fecha, **Descripción** y **Solicitado por**. Haga clic en **Aprobar** para publicar el evento: su **Visibilidad** se establece en **Pública** para que aparezca en el calendario de su grupo. Haga clic en **Rechazar** para denegarlo; el evento se conserva pero se establece como **Privado**, y se informa al miembro, con su motivo si lo indica (consulte [Rechazar con un motivo](#rejecting-with-a-reason)). Haga clic en **Editar** para corregir los detalles de la solicitud antes de decidir, o en **Eliminar** para borrarla por completo (después de confirmar).

Cuando un miembro envía una solicitud, las personas que pueden aprobarla reciben una notificación en B1, por ejemplo *Donald Clark requested an event: "Youth Retreat"*, que abre esta página. Son las personas con el permiso **Editar contenido** o **Resolver conflictos de calendario y aprobaciones** (o los Domain Admins, si nadie más tiene esos permisos), sin contar al miembro que hizo la solicitud.

Las solicitudes de miembros no pertenecen a un grupo, así que el editor muestra **(sin grupo)** en **Grupo**. Puede guardar sus cambios sin elegir un grupo, o elegir uno si el evento pertenece a un ministerio. Los miembros también pueden introducir una **Ubicación** opcional para eventos fuera del edificio de la iglesia, que aparece en el campo **Ubicación** del editor.

:::tip
Configure un Grupo de aprobación en una sala desde [Salas y recursos](./rooms-resources.md) para requerir aprobación para esa sala. Los grupos con acceso podrán entonces solicitar la sala al crear eventos, y esas solicitudes llegarán a esta página.
:::

## Hablar de una solicitud con quien la hizo {#discussing-a-request}

Para hacer una pregunta o revisar detalles antes de decidir, haga clic en **Discutir** en una solicitud de evento (en **Pendientes** o en **Historial**). La ventana **Discutir solicitud** muestra el título del evento y quién lo solicitó, y contiene un hilo de mensajes entre el personal del calendario y ese miembro. Escriba su mensaje y envíelo. El miembro lo ve en el hilo bajo **Mis solicitudes** en la app de B1 y recibe una notificación cuando responde. Cuando una solicitud tiene mensajes, su enlace muestra cuántos hay, por ejemplo **Discutir (3)**.

- Solo quien hizo la solicitud y el personal con el permiso **Editar contenido** o **Resolver conflictos de calendario y aprobaciones** pueden leer o escribir en el hilo. Es independiente de las notas del personal del evento, así que el miembro nunca las ve.
- Cuando el miembro responde, se notifica al personal que ha escrito en el hilo y a quien aprobó o rechazó la solicitud. La notificación abre esta página con el hilo de esa solicitud ya abierto.
- Discutir una solicitud no la aprueba ni la rechaza. Use **Aprobar** y **Rechazar** cuando esté listo.

## Escribir sus propias instrucciones de solicitud {#request-instructions}

La parte superior de la página **Solicitar un evento** en la app de B1 dice de forma predeterminada "Staff will approve each room and item." Puede reemplazar esa línea con sus propias pautas de reserva, plazos de aviso o condiciones.

1. En el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), despliegue **Móvil** y haga clic en **Portal de miembros** (la página **Configuración del portal**). Necesita el permiso **Editar configuración de la iglesia**.
2. En **Página de solicitud de eventos**, escriba su texto en **Instrucciones de solicitud de eventos** (hasta 1,000 caracteres). Los saltos de línea se conservan.
3. Haga clic en **Guardar** al final de la página.

Los miembros ven su texto en la parte superior de la página la próxima vez que la abran. Borre el cuadro y guarde para volver a la línea predeterminada. Consulte [Solicitar eventos y salas](../../b1-church/events/requesting-events.md) para ver lo que ven los miembros.

## Cambiar a quién pertenece una solicitud {#changing-who-a-request-is-for}

Si ingresó una solicitud en nombre de un miembro, por ejemplo cuando llamó a la oficina, aparece con su nombre. Haga clic en el icono de intercambio junto al nombre bajo **Solicitado por** (en cualquiera de las dos secciones, en **Pendientes** o **Historial**), busque al miembro y haga clic en **Mover a esta persona**. La solicitud completa se traslada: la solicitud del evento y cada reserva de sala y recurso incluida en ella. Luego, el miembro recibe la notificación de aprobación o rechazo, ve la solicitud en **Mis solicitudes** en la app de B1, y aparece en la sección de solicitudes de su registro de persona. Trasladar una solicitud no cambia si está aprobada o no.

## Historial {#history}

Las solicitudes aprobadas y rechazadas permanecen en la página. Haga clic en **Historial** en la parte superior de Aprobaciones para verlas; haga clic en **Pendientes** para volver a las solicitudes abiertas.

- **Solicitudes de salas y recursos** enumera cada reserva resuelta con el evento, la sala o recurso, **Solicitado por**, una insignia **Aprobada** o **Rechazada**, y **Decidida**, que muestra quién tomó la decisión y en qué fecha. Las solicitudes resueltas más recientemente aparecen primero.
- **Solicitudes de eventos** enumera cada evento resuelto con su descripción, **Solicitado por**, una insignia **Aprobada** o **Rechazada**, y **Decidida**, que muestra quién tomó la decisión y en qué fecha. Las solicitudes de eventos más antiguas, resueltas antes de que B1 empezara a registrar esto, muestran un guion en su lugar.

Puede cambiar de opinión desde el Historial: una solicitud aprobada tiene una acción **Rechazar**, y una rechazada tiene una acción **Aprobar**. Rechazar una solicitud de evento que había aprobado lo quita del calendario público. Las solicitudes de eventos también pueden editarse o eliminarse aquí.

Haga clic en un nombre bajo **Solicitado por** para abrir el registro de esa persona.

## Artículos relacionados {#related-articles}

- [Salas, recursos y programación](./rooms-resources.md): configure salas y recursos reservables
- [Creación de calendarios](./creating-calendars.md): administre calendarios y eventos
- [Solicitar eventos y salas](../../b1-church/events/requesting-events.md): cómo los miembros envían solicitudes

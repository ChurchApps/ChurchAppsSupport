---
title: "Administrar inscripciones"
description: "Use las páginas de Inscripciones en B1 Admin para encontrar eventos con inscripciones, leer la lista de asistentes, filtrarla, agregar asistentes, ver las respuestas, exportar un CSV, compartir el enlace del evento y cancelar, restaurar, promover o eliminar inscripciones."
---

# Administrar inscripciones

<div class="article-intro">

Una vez activadas las inscripciones para un evento, las páginas de **Inscripciones** de B1 Admin son el lugar donde ve llegar las inscripciones y trabaja la lista de asistentes. La página de lista muestra cada evento que acepta inscripciones con su nivel de ocupación; la página propia de cada evento muestra cada inscripción con sus personas, tipos de asistente, pagos y estado, además de las acciones que necesita el día del evento y en las semanas anteriores.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Active las inscripciones para al menos un evento -- consulte [Activar las inscripciones a eventos](./creating-calendars.md#enabling-event-registration)
- Necesita **Ver inscripciones** para abrir las páginas de Inscripciones y ver la lista de asistentes. Para cambiar algo en ella (agregar asistentes, cancelar, restaurar, promover, eliminar, registrar pagos, enviar recordatorios de saldo o editar tipos de asistente, selecciones y códigos de descuento) también necesita **Editar inscripciones**. **Editar contenido** también abre las páginas, y es lo que permite cambiar la configuración de inscripciones de un evento, pero no muestra la lista de asistentes por sí solo. Los tres están en la sección **Contenido** de [Roles y permisos](../settings/roles-permissions.md). Un líder del grupo del evento puede leer la lista sin **Ver inscripciones**.

</div>

## La lista de inscripciones

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Calendarios** y haga clic en **Inscripciones** (o vaya a **/registrations**).
2. La página **Inscripciones a eventos** enumera cada evento con inscripciones activadas en una tabla con las columnas **Evento**, **Fecha**, **Inscripciones** y **Etiquetas**. La columna **Inscripciones** muestra cuántas personas están inscritas, o una barra `personas / capacidad` cuando el evento tiene una **Capacidad**; la barra se vuelve roja al llegar o superar la capacidad.
3. Haga clic en **Próximos** (el predeterminado, el más cercano primero) o en **Pasados** (el más reciente primero) para cambiar de lista. Un evento pasa a **Pasados** cuando termina; un evento recurrente sigue en próximos mientras tenga otra fecha por venir. La línea sobre la tabla indica cuántos eventos se muestran.
4. Escriba en **Buscar eventos** para filtrar por título o etiqueta, y haga clic en **Borrar** para restablecerlo.
5. Haga clic en el nombre de un evento para abrir su página de inscripciones.

El botón **Activar inscripciones** de la parte superior (y el enlace **Calendarios** junto a él) lo lleva a sus calendarios, porque las inscripciones se activan desde el propio evento: haga clic en el evento en un calendario y elija **Administrar inscripciones**. Si ningún evento tiene inscripciones todavía, la página dice "Todavía no hay eventos con inscripciones activadas." con el mismo atajo.

## La página de inscripciones del evento

La página del evento (**/registrations/** seguido del id del evento) tiene dos áreas.

La **columna izquierda** muestra el título y la fecha del evento y estos controles:

- **Editar configuración** -- Abre la tarjeta **Configuración de inscripciones** en lugar de la lista de asistentes. Aquí activa o desactiva las inscripciones y establece la capacidad, las fechas, las preguntas y los precios; consulte [Activar las inscripciones a eventos](./creating-calendars.md#enabling-event-registration) y [Inscripciones pagadas](./paid-registrations.md). Haga clic en **Inscripciones** (o en el enlace de regreso) para volver a la lista.
- **Inscripciones a eventos** -- Vuelve a la página de lista.
- Un contador de **personas inscritas**: el titular y todas las personas de cada inscripción pendiente o confirmada, de modo que una familia de cuatro cuenta como cuatro. Con una **Capacidad** muestra `personas / capacidad` con una barra de progreso que se vuelve roja al llenarse. Si hay personas en lista de espera, una línea muestra el conteo, por ejemplo *3 en lista de espera*.
- Las **Etiquetas** del evento, cuando tiene.
- La sección **Recordatorios** del evento, donde puede configurar y enviar [recordatorios del evento](./event-reminders.md) sin abrir el editor del evento.

El **área principal** es la tarjeta **Inscripciones**. Su título cuenta las **inscripciones**, por ejemplo *Inscripciones (18)*. Una inscripción puede incluir varias personas, así que compare el contador de **personas inscritas** con la capacidad. Solo cuentan las inscripciones pendientes y confirmadas; cuando hay inscripciones en lista de espera, el título añade *· 3 en lista de espera*.

## Leer la lista de asistentes

Cada fila es una inscripción:

| Columna | Significado |
|--------|---------|
| **Nombre** | Todas las personas de la inscripción, separadas por comas. Una inscripción cuyas personas no se pudieron cargar muestra **Desconocido**. |
| **Miembros** | Cuántas personas están en la inscripción. |
| **Tipo** | Los [tipos de asistente](./paid-registrations.md#attendee-types) de las personas de la inscripción, si el evento los usa. |
| **Pagado / Total** | En eventos pagados, lo pagado frente al total, con el saldo pendiente en una insignia de advertencia cuando todavía se debe dinero. |
| **Estado** | **Confirmada**, **Pendiente** (reserva un lugar pero aún debe dinero), **En lista de espera** o **Cancelada**. Una inscripción en lista de espera también muestra su lugar en la fila, por ejemplo *#2*. |
| **Fecha** | El día en que se hizo la inscripción. |

Si ve "No tiene permiso para ver quién se ha inscrito.", pida a un administrador el permiso para ver las inscripciones; consulte [Roles y permisos](../settings/roles-permissions.md).

Cuando el evento tiene tipos de asistente, unas etiquetas sobre la tabla muestran cuántos asistentes activos tienen cada tipo, por ejemplo *Adulto: 14* y *Niño: 9*.

### Filtrar

Escriba en **Buscar nombres** para encontrar a una persona en la lista de asistentes. Las etiquetas de filtro sobre la tabla reducen la lista. Haga clic en una etiqueta para activarla y vuelva a hacer clic para desactivarla; puede combinarlas.

- **Confirmada**, **Pendiente**, **En lista de espera** y **Cancelada** -- Muestran un estado. Una etiqueta aparece solo cuando al menos una inscripción tiene ese estado.
- Una etiqueta por tipo de asistente -- Se muestra cuando el evento tiene más de un tipo. Muestra las inscripciones con al menos un asistente de ese tipo.
- **Saldo pendiente** -- Muestra las inscripciones que todavía deben dinero. Solo aparece cuando alguien debe.
- **Solo preguntas sin responder** -- Aparece cuando el evento tiene **Preguntas de inscripción**. Muestra las inscripciones que aún no han respondido.

Si nada coincide, la lista dice "Ninguna inscripción coincide con estos filtros."

## Acciones de la lista

Los botones de la parte superior de la tarjeta **Inscripciones**:

- **Enviar recordatorio de saldo** -- Aparece cuando alguien debe dinero. Envía un correo a cada titular pendiente o confirmado con saldo. Consulte [Enviar recordatorios de saldo](./paid-registrations.md#sending-balance-reminders).
- **Agregar asistente** -- Inscribe a alguien que se apuntó sin conexión o por teléfono. En un evento con tipos de asistente, elija primero el **Tipo** (la página dice "Seleccione un tipo de asistente para continuar." hasta que lo haga), luego busque a la persona y haga clic en ella. Su inscripción se guarda de inmediato: en eventos gratuitos como **Confirmada**, en eventos pagados como **Pendiente** con el monto completo como saldo (no se cobra nada). Si el evento está lleno, la persona queda **En lista de espera** cuando el evento tiene lista de espera (y recibe un correo al respecto); si no, verá "Este evento está al límite de su capacidad. No hay lugar para todas las personas de esta inscripción." Una persona que ya tiene otra inscripción activa en el evento no se puede agregar de nuevo.
- **Compartir** -- Abre el enlace público del evento y el código QR para que personas fuera de su base de datos puedan inscribirse. Consulte [Compartir el enlace de un evento](./creating-calendars.md#sharing-an-event-link).
- **Exportar CSV** -- Descarga un archivo llamado `registrations-` seguido del título del evento. Cada fila tiene **Nombre**, **Miembros**, **Tipos de asistente**, **Selecciones** (con cantidades), **Pagado**, **Total**, **Saldo**, **Estado**, **Fecha** y una columna por cada pregunta de inscripción. Solo se exportan las inscripciones que se muestran en ese momento, así que configure primero sus filtros. Los invitados que se inscribieron sin un registro de persona aparecen como **Guest**.

Los iconos al final de cada fila (pase el cursor para ver sus nombres):

- **Detalles de la inscripción** -- Abre un cuadro de diálogo con las personas de la inscripción y sus tipos, las selecciones con cantidades y precios, **Pagado** y **Saldo**, una tabla de **Pagos**, y las respuestas del titular cuando el evento tiene preguntas. Desde aquí puede **Editar** la inscripción, **Registrar pago**, **Registrar reembolso** o **Reembolsar** un pago en línea; consulte [Editar una inscripción](./paid-registrations.md#editing-a-registration) y [Registrar pagos y reembolsos](./paid-registrations.md#recording-payments-and-refunds).
- **Ver respuestas** -- Aparece cuando el evento tiene **Preguntas de inscripción** y esta inscripción las respondió. Abre el formulario enviado.
- **Promover** -- Aparece en las filas en lista de espera. Confirme "¿Promover a confirmada esta inscripción en lista de espera?" para darle un lugar. La persona recibe un correo de que se liberó un lugar; si debe dinero, permanece **Pendiente** hasta que pague. Si no hay lugar para todas las personas de la inscripción, verá "No hay lugar disponible para promover" -- aumente primero la **Capacidad**.
- **Cancelar inscripción** -- Pregunta "¿Cancelar esta inscripción?" y la marca como **Cancelada**. El titular recibe un correo de cancelación, los lugares quedan libres y, si el evento tiene lista de espera, las siguientes inscripciones que quepan se promueven automáticamente. Los pagos quedan registrados.
- **Restaurar** -- Aparece en lugar de Cancelar en una fila cancelada. La inscripción pasa a **Pendiente** si todavía debe dinero o a **Confirmada** si no lo debe. B1 rechaza la acción, con un mensaje, cuando el evento ya no tiene lugar para todas las personas de la inscripción, un tipo de asistente de la inscripción está lleno, su código de descuento no tiene usos disponibles, o la persona se ha inscrito de nuevo en otra inscripción desde entonces.
- **Eliminar** -- Pregunta "¿Eliminar esta inscripción de forma permanente?" y la borra para siempre. Una inscripción con cualquier pago no se puede eliminar: B1 muestra "Esta inscripción tiene pagos, así que no se puede eliminar. Cancélela para conservar los registros de pago." Eliminar también libera un lugar para la lista de espera.

:::tip
El día del evento, filtre por **Confirmada** y **Pendiente** y use **Exportar CSV** para una hoja de registro de entrada, o mantenga esta página abierta y use **Agregar asistente** para quienes llegan sin inscripción.
:::

## Artículos relacionados

- [Activar las inscripciones a eventos](./creating-calendars.md#enabling-event-registration) -- active las inscripciones y establezca capacidad, fechas, preguntas y el mensaje de confirmación
- [Inscripciones pagadas](./paid-registrations.md) -- tipos de asistente, selecciones, códigos de descuento, pagos, reembolsos y recordatorios de saldo
- [Recordatorios del evento](./event-reminders.md) -- recuerde a los inscritos antes del evento
- [Inscribirse a eventos](../../b1-church/events/registering.md) -- lo que ven los miembros al inscribirse
- [Mis inscripciones](../../b1-church/events/my-registrations.md) -- cómo los miembros pagan saldos y cancelan

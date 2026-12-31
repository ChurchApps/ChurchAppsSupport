---
title: "Validación de planes y notificaciones"
description: "Revise los planes de servicio en B1 Admin para detectar puestos sin cubrir, conflictos de programación y voluntarios que bloquearon la fecha, y luego envíe una notificación push a todo su equipo con un solo clic."
---

# Validación de planes y notificaciones a voluntarios

<div class="article-intro">

B1 Admin revisa automáticamente sus planes antes del domingo en busca de problemas: puestos sin cubrir, conflictos de programación y voluntarios que bloquearon la fecha. Cuando todo se ve bien, puede notificar a todo su equipo con un solo clic.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Cree un [plan de servicio](./plans.md) y asigne voluntarios a los puestos
- Agregue [horarios de servicio](./plans.md) al plan para que la detección de conflictos pueda revisar los solapamientos
- Asegúrese de que los voluntarios tengan [instalada la aplicación B1](../../b1-church/getting-started/installing-pwa.md) para recibir notificaciones push
- Para enviar notificaciones, necesita poder editar el plan: que su rol tenga el permiso **Plans** > **Edit** (consulte [Roles & Permissions](../settings/roles-permissions.md)), o que sea líder del ministerio al que pertenece el plan

</div>

## El panel de validación {#the-validation-panel}

Cada plan tiene un panel **Validación** que se ejecuta automáticamente mientras lo construye. Abra el plan y haga clic en **Administrar equipo de servicio** para verlo junto a los puestos. La página del plan muestra un resumen de una línea debajo de **Equipo de servicio** (por ejemplo, "2 conflictos · 3 sin notificar") con un enlace **Revisar** al panel completo. Los puestos que todavía necesitan personas también aparecen en la página del plan, así que la línea de resumen cuenta solo los conflictos y los voluntarios que no han sido notificados.

El panel revisa lo siguiente:

### Puestos sin cubrir {#unfilled-positions}
Si un puesto requiere más personas de las que tiene asignadas, el panel de validación enumera exactamente lo que todavía falta, por ejemplo, *"Técnico de sonido: falta 1 persona."* Así puede ver de un vistazo si su plan está completamente cubierto antes de que llegue la semana.

### Conflictos de programación {#scheduling-conflicts}
Si un voluntario está asignado a dos puestos que se solapan en el tiempo dentro del mismo plan, el panel de validación marca el conflicto, por ejemplo, *"Jane Smith: conflicto de horario entre Líder de adoración y Registro de niños durante el Servicio dominical."* Esto detecta las dobles asignaciones antes de que se conviertan en un problema el domingo por la mañana.

### Fechas bloqueadas {#blockout-dates}
Los voluntarios pueden indicar en la aplicación B1 las fechas en que no están disponibles. Si alguien está asignado a un plan que cae dentro de una de sus fechas bloqueadas, el panel de validación muestra el conflicto automáticamente para que pueda buscar un reemplazo. Los padres pueden fijar estas fechas para un hijo que sirve (vea [Cuando un voluntario es un niño](./plans.md#child-volunteers)).

Los mismos voluntarios también muestran una insignia roja **Unavailable** junto a su nombre en la lista de puestos, en el cuadro de diálogo **Assign Position** y en la cuadrícula de [Resumen de planes](./plans-overview.md). El personal puede añadir fechas de bloqueo para los voluntarios que no usan la app desde la tarjeta **Block-out dates** del equipo (consulte [Fechas de bloqueo](./plans.md#block-out-dates)).

### Conflictos entre planes {#cross-plan-conflicts}
La validación también revisa todos sus planes a la vez. Si el mismo voluntario está asignado a dos planes distintos que se solapan en el tiempo, por ejemplo, un servicio de las 9 a. m. y otro de las 10 a. m. que terminan a las 10:30 a. m., B1 Admin marcará a esa persona como doblemente asignada entre planes.

### Preferencias de programación {#scheduling-preferences}
Si un voluntario tiene [preferencias de programación](./plans.md#scheduling-preferences), el panel le advierte cuando una asignación va en contra de ellas: cuando está programado más veces este mes que su **Máximo de veces al mes**, cuando ninguno de los horarios del plan coincide con sus **Horarios de servicio preferidos**, o cuando pidió no servir el mismo día que su hogar y un miembro del hogar también está programado.

Cuando todo está en orden, el panel dice **El plan es válido.**

Para que B1 advierta a sus líderes de ministerio sobre los puestos sin cubrir y los voluntarios sin confirmar unos días antes de cada servicio, active las [alertas de huecos de liderazgo](./plans.md#leader-gap-alerts) para el tipo de plan.

:::tip
No necesita hacer nada para ejecutar la validación: se actualiza automáticamente cada vez que agrega o cambia una asignación. Solo tenga un ojo puesto en el panel mientras construye el plan.
:::

## Notificar a los voluntarios {#notifying-volunteers}

Cuando su plan esté listo, puede notificar a todos los voluntarios asignados a la vez directamente desde el panel de validación.

1. Abra el plan y haga clic en **Administrar equipo de servicio** (o en **Revisar** en la línea de resumen del plan) para ver el panel **Validación**.
2. Si hay voluntarios sin notificar, verá un enlace que indica cuántos deben recibir la notificación (por ejemplo, *"Notificar a 8 voluntario(s)"*). Cuando todos hayan sido notificados, el panel dice **Todos los voluntarios fueron notificados.**
3. Haga clic en el enlace para enviar notificaciones push a todos los que todavía no han sido notificados.
4. Los voluntarios reciben una notificación en su teléfono que les informa que han sido programados y les pide que confirmen su asignación. Quien sirva en más de una posición recibe una sola notificación que las enumera todas, y quien ya haya rechazado no vuelve a recibir la solicitud

:::info
Solo se incluyen los voluntarios que todavía no han sido notificados. Si agrega a alguien al plan más adelante, el enlace reaparecerá para que pueda notificar a la nueva persona sin volver a notificar al resto del equipo. Si B1 no puede enviar a alguien, el panel lo indica ("Could not notify...") y esa persona permanece en la lista para que pueda intentarlo de nuevo. Si no se pudo enviar nada, aparece *"The requests could not be sent. Please try again."*
:::

### Publicar un plan en lápiz {#publishing-a-penciled-in-plan}

Si el plan está [en lápiz](./plans.md#plan-settings), los voluntarios todavía no pueden ver sus asignaciones y el panel muestra *"En lápiz: los voluntarios todavía no pueden ver estas asignaciones."* con un botón en lugar del enlace de notificación:

- **Publicar plan** hace visibles las asignaciones.
- **Publicar y notificar** (se muestra cuando algunos voluntarios no han sido notificados, por ejemplo, *"Publicar y notificar a 8 voluntario(s)"*) hace visibles las asignaciones y notifica de inmediato a esos voluntarios.

Confirme en el diálogo para publicar.

### Planes con un flujo de confirmación {#plans-with-a-confirmation-workflow}

Si la configuración del plan indica un [flujo de confirmación](./workflows.md#serving-assignment-confirmations), el panel muestra *"Las nuevas solicitudes usan el flujo de confirmación. Las alertas de la aplicación siguen activas. El seguimiento se detiene cuando cada solicitud es aceptada o rechazada."* En ese caso:

- El enlace de notificación cuenta solo los voluntarios que no han sido notificados y que todavía no han respondido.
- Al hacer clic, se envía la alerta habitual dentro de la aplicación y se inicia una tarjeta por solicitud en el tablero del flujo de trabajo. Luego, el flujo de trabajo envía los seguimientos por correo electrónico y mensaje de texto y, si es necesario, asigna la solicitud a alguien para que llame.
- El plan debe estar publicado (no en lápiz) y el flujo de trabajo debe estar activo. De lo contrario, el panel muestra *"No se pudieron emitir las solicitudes. Verifique que el flujo de trabajo seleccionado esté activo y que el plan esté publicado, e inténtelo de nuevo."*

:::warning
Para recibir notificaciones push, los voluntarios deben tener la aplicación B1 instalada en la pantalla de inicio y las notificaciones activadas. Consulte [Instalar como aplicación (PWA)](../../b1-church/getting-started/installing-pwa.md) para las instrucciones de configuración.
:::

## Artículos relacionados {#related-articles}

- [Planes de servicio](./plans.md)
- [Flujos de trabajo](./workflows.md)
- [Instalar la PWA de B1.church](/docs/b1-church/getting-started/installing-pwa)

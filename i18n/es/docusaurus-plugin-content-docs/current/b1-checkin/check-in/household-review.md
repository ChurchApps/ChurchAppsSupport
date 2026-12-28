---
title: "Revisión de su hogar"
description: "Revise su hogar en B1 Checkin después de elegir a una persona, y luego asigne grupos para cada horario de servicio y marque a los invitados o voluntarios antes de registrar la entrada."
---

# Revisión de su hogar

<div class="article-intro">

Después de seleccionar a una persona de los resultados de búsqueda, la aplicación carga todo su hogar y lo muestra en la pantalla de revisión del hogar. Este es el centro del proceso de registro de entrada, donde puede ver a todos los miembros de su familia y administrar sus asignaciones de grupo antes de registrar la entrada.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Seleccione un servicio](./selecting-service.md) desde la pantalla de servicios
- [Busque a un miembro](./looking-up-members.md) y selecciónelo de los resultados de búsqueda

</div>

## Anuncio de registro de entrada {#check-in-announcement}

Si su iglesia configuró un anuncio de registro de entrada, aparece primero una ventana **Anuncio**, antes de la pantalla del hogar. Lea el mensaje y toque **OK** para continuar. Cada familia lo ve una vez; no vuelve a aparecer cuando regresa a esta pantalla después de agregar un invitado o cambiar de sala. Los miembros del personal establecen el mensaje en B1 Admin; consulte [Anuncio de registro de entrada](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Ver los miembros del hogar

La pantalla se titula **¿Quién se registra?** con un indicador de pasos **Buscar / Seleccionar / Listo** encima; usted se encuentra en el paso **Seleccionar**. Cada miembro del hogar aparece como una tarjeta. Los miembros con el estado de membresía **Fallecido** no aparecen en la lista; los miembros inactivos sí aparecen, ya que podrían estar regresando. Cada tarjeta tiene:

- Su **foto** (o un ícono de marcador de posición si no hay foto registrada)
- Su **nombre para mostrar**
- Un **resumen de sus asignaciones de grupo actuales** (se muestra como pequeñas etiquetas debajo del nombre cuando la tarjeta está contraída)
- Una insignia **Ya registrado** si ya ha registrado su entrada para este servicio hoy
- Un **distintivo de advertencia** amarillo con sus **notas de la credencial** (alergias u otras alertas) cuando hay alguna registrada
- Un **icono de lápiz** en las [estaciones de Registro asistido](../getting-started/admin-settings.md#self-service-and-manned-stations) para [editar el perfil de la persona](#editing-a-profile-manned-stations)
- Una flecha de **expandir/contraer** en el lado derecho

Una tarjeta obtiene una barra de color en su borde izquierdo cuando la persona tiene al menos un grupo seleccionado. Si el hogar se carga sin miembros, la pantalla muestra **No se encontraron miembros del hogar**.

## Expandir a un miembro

Toque la tarjeta de un miembro para expandirla. Si la persona tiene notas de la credencial, se repiten en una alerta amarilla en la parte superior de la tarjeta expandida. Debajo verá una fila para cada **horario de servicio** dentro del servicio seleccionado, del más temprano al más tardío. Los horarios de servicio se ordenan por su día y hora de inicio programados cuando hay uno establecido; de lo contrario, se ordenan por la hora que aparece en su nombre (de modo que "9:00 AM" va antes que "10:30 AM"). Los horarios de servicio sin hora en su nombre aparecen al final, en orden alfabético. Cada fila muestra:

- El **nombre del horario de servicio** (por ejemplo, "9:00 AM" o "11:00 AM")
- Los **grupos ofrecidos** en ese horario de servicio, listados debajo del nombre (por ejemplo, "Guardería, Preescolar, Clase Bíblica para Adultos"), para que pueda ver qué clases están disponibles antes de elegir
- Un **botón** que muestra el grupo asignado actualmente, o "Seleccionar grupo" si aún no se ha asignado ningún grupo

Si un horario de servicio tiene un [horario de registro de entrada](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) y su ventana está cerrada en este momento, la fila muestra **Cerrado** en lugar de un botón, junto con la próxima hora de apertura cuando la hay, como **Cerrado · abre dom 9:30 AM**. Si la persona ya está registrada en ese horario de servicio, la fila muestra su grupo con una marca de verificación (por ejemplo, **Sala Infantil 1 · Registrado**), para que pueda ver dónde se encuentra aunque la ventana ya esté cerrada.

Toque el botón del grupo para ir a la [pantalla de selección de grupo](./group-assignment.md), donde puede elegir o cambiar el grupo de esa persona para ese horario de servicio.

La tarjeta expandida también muestra las etiquetas **Miembro**, **Invitado** y **Voluntario**. Toque una para indicar cómo se está registrando esta persona. Miembro es la opción predeterminada, excepto que alguien que se registró como **Voluntario** la vez anterior comienza en **Voluntario**, para que los voluntarios habituales no tengan que cambiarla cada semana. Un invitado que acaba de agregar comienza en **Invitado**. El tipo es importante para las salas infantiles: los voluntarios cuentan para la proporción de voluntarios por niño de la sala, y los invitados cuentan contra cualquier capacidad de invitados que su iglesia haya establecido.

Toque la tarjeta del miembro nuevamente para contraerla.

## Editar un perfil (estaciones de Registro asistido) {#editing-a-profile-manned-stations}

En una estación en [modo Registro asistido](../getting-started/admin-settings.md#self-service-and-manned-stations), cada tarjeta de miembro tiene un **icono de lápiz** (excepto en una [estación registrada](../getting-started/admin-settings.md#registering-a-managed-station), que no puede editar perfiles). Un voluntario puede tocarlo para corregir un registro en el momento, sin abrir B1 Admin:

1. Toque el **lápiz** en la tarjeta del miembro. La ventana **Editar perfil** carga los datos actuales de la persona.
2. Cambie cualquiera de **Nombre**, **Apellido**, **Fecha de nacimiento** (introducida como `YYYY-MM-DD`), **Teléfono móvil**, **Correo electrónico** o **Notas de la credencial**. Una fecha de nacimiento que no es un día real, o que está en el futuro, muestra **Enter a real date as YYYY-MM-DD.** y no se guarda.
3. Toque **Guardar**. **Guardar** permanece desactivado hasta que ambos nombres estén completos. Toque **Cancelar** para cerrar sin guardar.

Solo se cambian esos campos; todo lo demás del registro de la persona se deja igual. Una fecha de nacimiento corregida afecta de inmediato la [orientación por edad](./group-assignment.md#age-and-grade-guidance) y la edad impresa, y las notas de la credencial se imprimen en las etiquetas. Si el registro no se puede cargar o guardar, la ventana muestra **No se pudo cargar a esta persona. Inténtelo de nuevo.** o **No se pudo guardar. Inténtelo de nuevo.**

:::tip
Las notas de la credencial son el lugar para alergias y alertas médicas. Aparecen como un distintivo de advertencia en la pantalla del hogar y se imprimen en la credencial del niño y en el comprobante de recogida.
:::

:::tip
No es necesario asignar a cada miembro de la familia a un grupo. Los adultos que asisten al servicio principal de adoración pueden quedar sin asignación de grupo. Solo asigne grupos a los miembros que necesiten registrarse en una clase o programa específico.
:::

## Navegación desde esta pantalla

Desde la pantalla de revisión del hogar, tiene tres opciones:

- **Expanda a un miembro** y toque el botón de un horario de servicio para [asignar o cambiar un grupo](./group-assignment.md).
- **Toque Agregar invitado** debajo de la lista de miembros para [agregar un invitado](./adding-guests.md) a su hogar.
- **Toque Registrar entrada** en la parte inferior de la pantalla para [completar el registro de entrada](./completing-checkin.md) de todos los miembros del hogar. El botón muestra cuántas personas están seleccionadas, por ejemplo **Registrar entrada -- 3**, y permanece desactivado con la indicación **Elija un grupo para al menos una persona** hasta que alguien tenga un grupo.

Toque la **flecha hacia atrás** junto al título para volver a la pantalla de búsqueda y empezar de nuevo con otra familia.

:::info
Las asignaciones de grupo de un registro de entrada anterior para el mismo servicio se cargan automáticamente. Si sus hijos asisten a los mismos grupos cada semana, es posible que no necesite cambiar nada; solo revise y registre la entrada.
:::

## Próximos pasos

- [Asigne grupos](./group-assignment.md) a los miembros de la familia que necesiten registrarse en una clase o programa específico.
- [Agregue un invitado](./adding-guests.md) si alguien está visitando con su familia.
- [Complete el registro de entrada](./completing-checkin.md) cuando las asignaciones de todos se vean correctas.

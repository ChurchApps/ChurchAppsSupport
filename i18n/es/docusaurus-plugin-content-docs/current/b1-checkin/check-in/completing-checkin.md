---
title: "Completar el registro de entrada"
description: "Finalice el registro de entrada en el kiosco de una familia en B1 Checkin, incluidos los límites de salas, la impresión de etiquetas, los códigos de seguridad para la recogida y lo que la aplicación hace a continuación."
---

# Completar el registro de entrada

<div class="article-intro">

Una vez que haya revisado su hogar y realizado las asignaciones de grupo necesarias, estará listo para finalizar el registro de entrada. Este es el último paso del flujo de trabajo del kiosco: la aplicación envía la asistencia, imprime las etiquetas y se restablece para la siguiente familia.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Revise su hogar](./household-review.md) en la pantalla de revisión del hogar
- [Asigne grupos](./group-assignment.md) a los miembros de la familia que necesiten registrarse en una clase o programa específico
- Opcionalmente, [agregue los invitados](./adding-guests.md) que visiten con su familia

</div>

## Cómo registrar la entrada

1. Desde la **pantalla de revisión del hogar**, toque **Registrar entrada** en la parte inferior de la pantalla. El botón muestra cuántas personas están seleccionadas, por ejemplo **Registrar entrada -- 3**.
2. La aplicación envía los datos de asistencia al servidor y muestra **Confirming check-in…** hasta que el servidor lo confirme. Luego muestra el paso **Listo**: una marca de verificación verde, **¡Todo listo!**, **Que tenga un gran servicio.** y las fotos y los nombres de pila de todas las personas registradas.

Eso es todo. La asistencia de su familia ha quedado registrada.

Si alguna de las personas que seleccionó ya se registró para este servicio hoy, primero aparece una ventana **Ya registrado** que las nombra. Toque **Registrar de nuevo** para guardar sus nuevas opciones de grupo, o **Cancelar** para volver a la pantalla del hogar. Registrar de nuevo actualiza el registro que ya tienen, en lugar de agregar un segundo.

Un niño que ya fue recogido vuelve sin sala seleccionada. Si regresa, elija una sala para registrarlo de nuevo. El registro de entrada y la recogida anteriores siguen registrados.

## Salas llenas y proporciones de voluntarios {#full-rooms-and-volunteer-ratios}

Si su iglesia ha configurado [límites de seguridad](../../b1-admin/attendance/checkin-safety.md) en sus salas, el servidor los verifica antes de guardar:

- Si una sala seleccionada está **llena o cerrada**, el registro no se completa y la aplicación indica el nombre de la sala para que pueda elegir otra.
- Si el horario del servicio tiene un [calendario de registro](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) y su ventana de registro no está abierta en este momento, también se rechaza el registro en las salas de ese horario. La pantalla **No se puede registrar todavía** muestra la sala con el motivo «el registro no está abierto en este momento»; toque **Cambiar salas** para elegir otro horario de servicio o grupo. (Los horarios de servicio que ya están cerrados aparecen como **Cerrado** en la [pantalla del hogar](./household-review.md) y no se pueden seleccionar, así que normalmente solo verá este caso si una ventana se cierra durante el registro).
- Un hogar que se registró para un horario de servicio anterior puede volver más tarde y agregar un horario de servicio abierto, incluso después de que la ventana anterior se haya cerrado. Sus registros existentes se conservan y no hacen que el nuevo registro sea rechazado. Lo mismo ocurre con una sala que el personal cerró después de que el hogar se registró: las personas que ya están en esa sala hoy siguen registradas, y solo se rechazan los nuevos registros en ella.
- Cuando una familia se registra, la aplicación precarga las salas que usó la última vez. Una sala que el personal haya cerrado para el registro desde entonces, o un horario de servicio cuyo registro no esté abierto en este momento, se omite de esas opciones precargadas, así que elija otra sala para esa persona si es necesario.
- Si una sala infantil tiene **falta de voluntarios** para cumplir su [proporción](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block), lo que ocurre depende de cómo su iglesia haya configurado la aplicación de proporciones. Con **Advertir**, una ventana de **Advertencia de proporción de voluntarios** indica qué sala está por debajo de su proporción; toque **Registrar de todos modos** para continuar o **Cambiar salas** para volver. Con **Bloquear**, la sala aparece en la pantalla **No se puede registrar todavía** como "necesita otro voluntario".

Nada se registra mientras un registro es rechazado, así que puede cambiar de sala e intentarlo de nuevo sin crear duplicados.

## Impresión de etiquetas {#label-printing}

Si hay una impresora de red configurada, la aplicación imprime automáticamente las etiquetas una vez que el servidor confirma el registro. La pantalla de éxito muestra **Imprimiendo sus etiquetas con nombre...** mientras trabaja y **Etiquetas con nombre impresas** cuando las etiquetas se han enviado a la impresora:

- Se imprimen **etiquetas con nombre** para cada persona asignada a un grupo que tenga activada la opción **Imprimir etiqueta con nombre**. Las etiquetas incluyen el nombre de la persona, su asignación de grupo y la información de alergias o notas si existe alguna registrada.
- Se imprimen **comprobantes de recogida para padres** cuando alguna persona registrada pertenece a un grupo que tiene activada la opción **Recogida de padres**. Las personas registradas como **Voluntario** se omiten, por lo que un trabajador de guardería que sirve en una sala de recogida de padres no recibe un comprobante. El comprobante enumera a los niños, sus asignaciones de grupo y un **código de seguridad de 4 caracteres** único.

:::info
El mismo código de seguridad aparece tanto en la etiqueta con nombre del niño como en el comprobante de recogida del padre. Al momento de la recogida, los voluntarios comparan los códigos para verificar que el adulto correcto recoja a cada niño.
:::

El código de seguridad se genera nuevo para cada registro y utiliza solo consonantes y dígitos (se excluyen las vocales para evitar que se formen palabras inapropiadas).

Si su iglesia diseña sus propias etiquetas de nombre en el [Diseñador de etiquetas](../../b1-admin/attendance/labels.md), también pueden imprimir la **edad**, el **grado** y la **fecha de nacimiento** del niño, su **tipo de registro** (Miembro, Invitado o Voluntario), y el nombre y número de teléfono del adulto que lo registró.

:::warning
Si las etiquetas no se imprimen, abra la Configuración de administrador tocando el **logotipo de la iglesia** siete veces y, a continuación, toque **Cambiar impresora** para verificar la conexión de la impresora. Consulte [Configuración de la impresora](../getting-started/printer-setup.md) para ver los pasos de solución de problemas.
:::

## Hitos de asistencia

El servidor lleva la cuenta de cuántas semanas seguidas ha asistido cada persona al servicio. Cuando alguien alcanza un múltiplo de cinco -- 5, 10, 15 semanas y así sucesivamente -- la pantalla de éxito celebra con confeti y un cartel de **¡Semanas seguidas!**, y permanece un poco más para que la familia lo vea. No hay que configurar nada; ocurre automáticamente.

## Si algo sale mal {#if-something-goes-wrong}

**No se puede confirmar el registro.** Si el quiosco pierde la conexión o el servidor no responde, muestra **Check-in unconfirmed** -- *Mantenga a los niños con usted. Pida al personal que verifique la asistencia antes de intentarlo de nuevo.* -- y no se imprimen etiquetas. Toque **Back to lookup** (el quiosco también regresa allí por sí solo). Es posible que el registro se haya guardado o no, así que busque a la familia de nuevo: quien se haya guardado muestra **Already checked in** en la pantalla del hogar. Registre solo a las personas que faltan. Consulte [Solución de problemas y funcionamiento sin conexión](../getting-started/troubleshooting.md).

**Las etiquetas no se imprimen.** Si el registro se guardó pero las etiquetas no pueden enviarse a la impresora, aparece una ventana **Labels need attention**: *Revise la impresora antes de volver a intentarlo. Es posible que algunas etiquetas se hayan impreso. Reintentar envía el conjunto completo otra vez.* Toque **Retry printing** después de arreglar la impresora, o **Continue without printing** para terminar sin etiquetas; el registro queda guardado en cualquier caso. Siga el procedimiento de su iglesia para etiquetas faltantes o duplicadas; un voluntario puede [reimprimirlas](./checking-out.md#reprinting-labels) más tarde desde una estación de Registro asistido o de Salida. Cuando el quiosco funciona en un navegador web, que no puede imprimir, la ventana indica que la impresión requiere una estación nativa.

## Qué ocurre después del registro

- Si hay una impresora configurada, la aplicación imprime todas las etiquetas y luego regresa automáticamente a la **pantalla de búsqueda**, lista para la siguiente familia.
- Si no hay una impresora configurada, la aplicación también vuelve automáticamente a la **pantalla de búsqueda**.

En ambos casos, la pantalla de éxito permanece visible durante al menos 6 segundos desde que aparece (8 segundos cuando celebra el hito de asistencia de alguien), para que las familias puedan ver que el registro funcionó. Si la impresión tarda más que eso, la aplicación regresa aproximadamente un segundo y medio después de que termine la impresión.

Una barra de progreso **Volviendo al inicio...** en la parte inferior muestra cuándo se reiniciará el kiosco. No necesita tocar nada para volver a la pantalla de búsqueda; la aplicación gestiona la transición automáticamente. Una vez que la pantalla lleve un momento visible, puede tocarla para volver de inmediato; un toque en el primer segundo y medio se ignora, por lo que un doble toque rápido en **Registrar entrada** no omite la pantalla.

:::tip
La aplicación se restablece por completo después de cada registro, por lo que no existe ningún riesgo de que una familia vea la información de otra.
:::

## Qué se registra

Cuando toca **Registrar entrada**, la aplicación envía lo siguiente al servidor para cada miembro del hogar que tenga una asignación de grupo:

- La **persona** que se registra
- El **servicio** al que asiste
- El **horario de servicio** y el **grupo** al que está asignada
- Su **tipo de registro** (Miembro, Invitado o Voluntario) desde la pantalla del hogar
- **Quién registró a la familia** -- la persona cuyo nombre o número de teléfono se buscó, cuando es claramente un adulto (no marcado como niño en el hogar, y de 18 años o más según su fecha de nacimiento, o el jefe de hogar o cónyuge cuando no hay fecha de nacimiento registrada). Si se buscó el nombre de un niño, no se registra a nadie.

La hora del registro también se guarda. El personal ve estos detalles, junto con la hora de salida y quién recogió al niño, en la lista de asistencia de la sesión en B1 Admin. Consulte [Detalles del registro](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Estos datos aparecen en B1 Admin, en la sección de Asistencia, donde los administradores de su iglesia pueden ver y gestionar los registros de asistencia. Consulte la [guía de administración de registro de entrada](../../b1-admin/attendance/check-in.md) para más detalles.

## Artículos relacionados {#related-articles}

- [Revisar su hogar](./household-review.md)
- [Registrar salida y seguridad infantil](./checking-out.md): uso del código de seguridad en la recogida
- [Escanear un código de registro en el teléfono](./scanning-codes.md): impresión de etiquetas para un registro desde el teléfono
- [Seguridad en el registro](../../b1-admin/attendance/checkin-safety.md): capacidades, proporciones y tipos de registro en B1 Admin
- [Diseñador de etiquetas](../../b1-admin/attendance/labels.md)

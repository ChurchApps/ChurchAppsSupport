---
title: "Registro de salida y seguridad infantil"
description: "Registra la salida de niños en una estación de Registro asistido o de Salida de B1 Checkin, con códigos de seguridad, personas de recogida verificadas, confirmación de recogida y reimpresión de etiquetas."
---

# Registro de salida y seguridad infantil

<div class="article-intro">

El registro de salida cierra el ciclo del registro de entrada de niños: un padre presenta el código de seguridad de su etiqueta de recogida (o el personal busca a la familia por nombre o teléfono), el quiosco verifica quién está recogiendo, y los niños se registran como salidos después de una confirmación final. Las estaciones de salida también verifican a las personas de recogida de confianza y reimprimen etiquetas de seguridad. Avisar a un padre y la transmisión de emergencia se envían desde [Live Check-in](../../b1-admin/attendance/live-check-in.md) en B1 Admin.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- El registro de salida está disponible en estaciones configuradas en modo **Registro asistido** o **Salida** en la [Configuración de administrador](../getting-started/admin-settings.md#self-service-and-manned-stations) del quiosco
- Los niños deben haber sido [registrados](./completing-checkin.md) hoy, o en las últimas 12 horas en el caso de un evento que se extiende después de medianoche. Una etiqueta de recogida impresa con el código de seguridad es la forma habitual de entrar, pero el personal también puede encontrar a la familia por nombre o teléfono

</div>

## Iniciar un registro de salida {#starting-a-check-out}

1. En una estación de Registro asistido, toca **Check Out** en la pantalla de búsqueda. Una estación de Salida ya abre el teclado de **Check Out**.
2. Ingresa el **código de seguridad** de 4 caracteres de la etiqueta de recogida de la familia. Puedes escribirlo, usar el teclado en pantalla o escanear el código de barras de la etiqueta con un escáner USB o Bluetooth; el código se envía automáticamente en cuanto se ingresan los 4 caracteres.
   - ¿Sin escáner? Toca **Scan** debajo del campo del código para usar la cámara de la tableta. Sostén el código QR o el código de barras de la etiqueta de recogida frente a la cámara, en la ventana **Scan pickup code**, y el código se ingresará por ti. Se usa la cámara elegida en **Scanner camera** en la Configuración de administrador (la cámara frontal, salvo que la hayas cambiado); toca el botón de girar para cambiar de cámara, o toca **Cancel** para volver a escribir.
3. El quiosco muestra los niños registrados bajo ese código.

### Encontrar a una familia sin el código {#finding-a-family-without-the-code}

Si el padre perdió la etiqueta de recogida o se registró sin imprimir una, el personal puede buscar a la familia:

1. En la pantalla **Check Out**, toca **Search by name**.
2. Ingresa al menos 2 letras del apellido de la familia y toca **Search**. Para usar un número de teléfono, toca **Use phone number** e ingresa al menos 4 dígitos.
3. Toca a una persona en los resultados. El quiosco encuentra a todas las personas de ese hogar que están registradas y que aún no han salido.

Si nadie del hogar está registrado, el quiosco dice **No one in this household is checked in right now.** Toca **New search** para intentarlo de nuevo, o **Enter code instead** para volver al teclado del código.

Si un código se escribe mal, el quiosco muestra **No active check-ins match that code. Please try again.** y borra el campo; un problema de conexión muestra **Couldn't look up that code. Please try again.** Verá ese mismo mensaje, al buscar por código o por nombre, cuando el quiosco no pueda cargar la lista de recogida del hogar o la de alguno de los niños. Se detiene ahí para que nadie marcado como **No autorizado** pase desapercibido. Inténtelo de nuevo y, si sigue ocurriendo, busque a la familia en B1 Admin y siga el procedimiento de seguridad infantil de su iglesia. El teclado del código solo ofrece los caracteres que puede contener un código (dígitos 2-9 y consonantes), así que un código nunca puede incluir una vocal, un 0 o un 1.

:::warning
Buscar a una familia por nombre omite la comprobación del código de seguridad, así que sigue el procedimiento de seguridad infantil de tu iglesia, como revisar una identificación o confirmar a la persona con la lista de recogida de confianza del hogar, antes de registrar la salida de los niños de esta forma.
:::

## Elegir qué niños registrar como salida {#choosing-which-children-to-check-out}

Debajo de **Checking out**, cada niño aparece con una casilla, y todos empiezan marcados. Desmarca a cualquier niño que se quede, por ejemplo cuando un padre recoge a un bebé mientras un hermano mayor se queda para un servicio posterior. Solo se registran como salidos los niños marcados; los demás siguen registrados y se pueden registrar como salidos más tarde con el mismo código.

Si desmarcas a todos, el quiosco muestra "Selecciona al menos un niño para registrar la salida." y los botones de recogida y **Reprint labels** se deshabilitan hasta que marques al menos un niño.

## Verificar quién está recogiendo {#verifying-who-is-picking-up}

La pantalla de registro de salida pregunta quién está recogiendo a los niños:

- Las **Trusted pickup people** del hogar aparecen como tarjetas tocables con su foto y relación; toca a la persona que está frente a ti.
- Los **Household adults** también aparecen en una cuadrícula de fotos.
- Las personas marcadas como **Not Authorized** nunca aparecen en ninguna de las dos listas.
- **Other** te permite escribir un nombre (al menos 2 caracteres) para alguien que no está en la lista, y luego tocar **Check Out**.

Si un nombre escrito coincide con alguien marcado como **Not Authorized** para ese hogar -- la coincidencia tolera mayúsculas, el orden de las palabras y pequeños errores de escritura, y funciona con cualquier alfabeto siempre que ambos nombres estén escritos en el mismo --, el quiosco bloquea el registro de salida con una advertencia **Not authorized for pickup**: *Rick Sanders está marcado como no autorizado para recoger. Sigue tu procedimiento de seguridad infantil.* Un miembro del personal puede elegir **Override** para continuar de todos modos. La misma advertencia puede aparecer después de tocar **Confirm checkout**, porque B1 vuelve a revisar la lista de recogida actual del hogar en ese momento. Esto detecta a alguien que el personal marcó como **Not Authorized** después de que el quiosco cargó la familia. El registro de asistencia de una anulación muestra a la persona de recogida como "OVERRIDE: " seguido del nombre escrito y del ID de la estación o cuenta del personal que lo registró, para que la excepción sea visible después. Una estación compartida no puede saber qué voluntario la estaba usando, así que sigue el procedimiento de tu iglesia para anotar quién aprobó una anulación.

Tocar a una persona de recogida (o escribir un nombre en **Other** y tocar **Check Out**) abre **Confirm pickup**, que enumera los niños seleccionados y *Recogiendo — Nombre* (*Override • Recogiendo — Nombre* después de una anulación). Compara los nombres con la persona que tienes enfrente y toca **Confirm checkout**, o **Cancel** para volver. El quiosco muestra **Checked out successfully** y regresa a su pantalla inicial: la pantalla de búsqueda en una estación de Registro asistido, o el teclado de códigos en una estación de Salida. La hora de salida y el nombre de la persona de recogida se guardan con el registro de asistencia de cada niño, y el personal puede verlos en B1 Admin como **Checked Out** y **Picked Up By**. Consulta [Detalles del registro](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Las personas de recogida de confianza y las no autorizadas las administra el personal de la iglesia en la página de cada persona en B1 Admin; consulta [Seguridad de registro de entrada](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Avisar a un padre {#paging-a-parent}

¿Necesitas a un padre durante el servicio -- un cambio de pañal, un niño que llora? Avisar ya no está en el quiosco. El personal con **Edit Attendance** envía los avisos desde [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) en B1 Admin: busca al niño en una sala o en **Recent families**, haz clic en **Page parent**, escribe el mensaje y haz clic en **Send page**.

## Reimprimir etiquetas {#reprinting-labels}

Si una etiqueta de nombre o de recogida se pierde o se daña, el personal de una estación de Registro asistido o de Salida puede reimprimir las etiquetas de la familia desde la pantalla de salida: ingresa el código de seguridad (o busca a la familia por nombre), marca a los niños cuyas etiquetas necesitas y luego toca **Reprint labels**. Solo se reimprimen las etiquetas de los niños marcados. La reimpresión usa la misma impresora, las mismas plantillas de etiqueta y el mismo código de seguridad que el registro de entrada original, y el quiosco confirma con **Labels sent to printer**. Reimprimir no registra la salida de nadie.

Después de que el personal [mueva a un niño a otra sala](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) en Live Check-in, reimprime las etiquetas del niño de esta forma para que el gafete muestre la nueva sala. Si los grupos de la familia no imprimen etiquetas, dice **No labels to print.**

Cuando busca una familia por nombre y los niños se registraron en momentos distintos, cada etiqueta conserva el código de su propio registro. **Reprint labels** está desactivado si alguno de los registros seleccionados no tiene un código de seguridad de 4 caracteres.

Si las etiquetas no se pueden enviar, la ventana **Labels need attention** ofrece **Retry printing** o **Continue without printing**.

## Transmisión de emergencia {#emergency-broadcast}

La transmisión de emergencia, que envía mensajes de texto a los adultos de cada hogar registrado en un servicio, se movió de la Configuración de administrador del quiosco a [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) en B1 Admin. Mantén B1 Admin abierto en un teléfono o computadora en la mesa de registro para que el personal pueda acceder rápido. La misma página tiene una [lista de evacuación](../../b1-admin/attendance/live-check-in.md#evacuation-roster) que puedes congelar e imprimir.

## Artículos relacionados {#related-articles}

- [Completar el registro de entrada](./completing-checkin.md): de dónde provienen los códigos de seguridad y las etiquetas de recogida
- [Seguridad de registro de entrada](../../b1-admin/attendance/checkin-safety.md): configuración de capacidades, proporciones, personas de recogida y el requisito del proveedor de mensajes de texto
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — avisar a padres, la transmisión de emergencia y el historial de recogidas en B1 Admin
- [Configuración de la impresora](../getting-started/printer-setup.md): configuración de la impresora de etiquetas
- [Configuración de administrador y PIN del quiosco](../getting-started/admin-settings.md) — elegir el modo de estación de Registro asistido o de Salida

---
title: "Registro de salida y seguridad infantil"
description: "Registra la salida de los niños en una estación atendida de B1 Check-In, con códigos de seguridad, personas de recogida verificadas, avisos a padres, reimpresión de etiquetas y difusiones de emergencia."
---

# Registro de salida y seguridad infantil

<div class="article-intro">

El registro de salida cierra el ciclo del registro de entrada de niños: un padre presenta el código de seguridad de su etiqueta de recogida (o el personal busca a la familia por nombre o teléfono), el quiosco verifica quién está recogiendo, y los niños se registran como salidos. Las estaciones atendidas también tienen herramientas de seguridad: verificación de personas de recogida de confianza, avisos a padres por mensaje de texto, reimpresión de etiquetas de seguridad y una difusión de emergencia.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- El registro de salida está disponible en estaciones configuradas en modo **atendido** (manned) en la configuración de administración del quiosco
- Los niños deben haber sido [registrados](./completing-checkin.md) hoy. Una etiqueta de recogida impresa con el código de seguridad es la forma habitual de entrar, pero el personal también puede encontrar a la familia por nombre o teléfono
- Los avisos y las difusiones de emergencia requieren que su iglesia tenga un proveedor de mensajes de texto conectado en B1 Admin

</div>

## Iniciar un registro de salida {#starting-a-check-out}

1. En una estación atendida, toca **Check Out** en la pantalla de búsqueda.
2. Ingresa el **código de seguridad** de 4 caracteres de la etiqueta de recogida de la familia. Puedes escribirlo, usar el teclado en pantalla o escanear el código de barras de la etiqueta con un escáner USB o Bluetooth; el código se envía automáticamente en cuanto se ingresan los 4 caracteres.
   - ¿Sin escáner? Toca **Scan** debajo del campo del código para usar la cámara de la tableta. Sostén el código QR o el código de barras de la etiqueta de recogida frente a la cámara en la ventana **Scan pickup code** y el código se ingresa por ti. La cámara trasera se usa por defecto; toca el botón de girar para cambiar de cámara, o toca **Cancel** para volver a escribir.
3. El quiosco muestra los niños registrados bajo ese código.

### Encontrar a una familia sin el código {#finding-a-family-without-the-code}

Si el padre perdió la etiqueta de recogida o se registró sin imprimir una, el personal puede buscar a la familia:

1. En la pantalla **Check Out**, toca **Search by name**.
2. Ingresa al menos 2 letras del apellido de la familia y toca **Search**. Para usar un número de teléfono, toca **Use phone number** e ingresa al menos 4 dígitos.
3. Toca a una persona en los resultados. El quiosco encuentra a todas las personas de ese hogar que están registradas hoy y que aún no han salido.

Si nadie del hogar está registrado, el quiosco dice **No one in this household is checked in right now.** Toca **New search** para intentarlo de nuevo, o **Enter code instead** para volver al teclado del código.

Si un código se escribe mal, el quiosco muestra **No active check-ins match that code. Please try again.** y borra el campo; un problema de conexión muestra **Couldn't look up that code. Please try again.** Verá ese mismo mensaje, al buscar por código o por nombre, cuando el quiosco no pueda cargar la lista de recogida del hogar o la de alguno de los niños. Se detiene ahí para que nadie marcado como **No autorizado** pase desapercibido. Inténtelo de nuevo y, si sigue ocurriendo, busque a la familia en B1 Admin y siga el procedimiento de seguridad infantil de su iglesia. El teclado del código solo ofrece los caracteres que puede contener un código (dígitos 2-9 y consonantes), así que un código nunca puede incluir una vocal, un 0 o un 1.

:::warning
Buscar a una familia por nombre omite la comprobación del código de seguridad, así que sigue el procedimiento de seguridad infantil de tu iglesia, como revisar una identificación o confirmar a la persona con la lista de recogida de confianza del hogar, antes de registrar la salida de los niños de esta forma.
:::

## Elegir qué niños registrar como salida {#choosing-which-children-to-check-out}

Debajo de **Checking out**, cada niño aparece con una casilla, y todos empiezan marcados. Desmarca a cualquier niño que se quede, por ejemplo cuando un padre recoge a un bebé mientras un hermano mayor se queda para un servicio posterior. Solo se registran como salidos los niños marcados; los demás siguen registrados y se pueden registrar como salidos más tarde con el mismo código.

Si desmarcas a todos, el quiosco muestra "Selecciona al menos un niño para registrar la salida." y los botones de recogida se deshabilitan hasta que marques al menos un niño.

## Verificar quién está recogiendo {#verifying-who-is-picking-up}

La pantalla de registro de salida pregunta quién está recogiendo a los niños:

- Las **Trusted pickup people** del hogar aparecen como tarjetas tocables con su foto y relación; toca a la persona que está frente a ti.
- Los **Household adults** también aparecen en una cuadrícula de fotos.
- **Other** te permite escribir un nombre (al menos 2 caracteres) para alguien que no está en la lista, y luego tocar **Check Out**.

Si un nombre escrito coincide con alguien marcado como **Not Authorized** para ese hogar -- la coincidencia tolera mayúsculas, el orden de las palabras y pequeños errores de escritura --, el quiosco bloquea el registro de salida con una advertencia **Not authorized for pickup**: *Rick Sanders está marcado como no autorizado para recoger. Sigue tu procedimiento de seguridad infantil.* Un miembro del personal puede elegir **Override** para continuar de todos modos; el registro de asistencia muestra entonces a la persona de recogida como "OVERRIDE: " seguido del nombre escrito, para que la excepción sea visible después.

Al tocar a una persona de recogida (o al escribir un nombre en **Other** y tocar **Check Out**), se registran como salidos los niños seleccionados. La hora de salida y el nombre de la persona de recogida se guardan con el registro de asistencia de cada niño, y el personal puede verlos en B1 Admin como **Checked Out** y **Picked Up By**. Consulta [Detalles del registro](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Las personas de recogida de confianza y las no autorizadas las administra el personal de la iglesia en la página de cada persona en B1 Admin; consulta [Seguridad de registro de entrada](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Avisar a un padre {#paging-a-parent}

¿Necesitas a un padre durante el servicio -- un cambio de pañal, un niño que llora? Desde la pantalla de registro de salida en una estación atendida, el personal puede enviar un **page**: un mensaje de texto a los padres o tutores del niño a través del proveedor de mensajes de texto de la iglesia.

1. Ingresa el código de seguridad del niño (o busca la familia por nombre) para que su registro esté en pantalla.
2. Toca **Page parent**.
3. Toca el mensaje predefinido -- **Please come to Nursery.** (usando la sala de recogida del niño) o **Please come to check-in.** cuando no aplica ninguna sala -- o escribe un **Custom message** y toca **Send custom message**.
4. El quiosco informa **Sent to 2 phone(s). 0 skipped.** Los padres que optaron por no recibir mensajes de texto o no tienen número de teléfono móvil se omiten. Toca **OK** para cerrar.

Si la iglesia no tiene un proveedor de mensajes de texto, el quiosco dice **No SMS provider configured -- set one up in B1Admin Texting settings.**

## Reimprimir etiquetas {#reprinting-labels}

Si una etiqueta de nombre o de recogida se pierde o se daña, el personal de una estación atendida puede reimprimir las etiquetas de la familia desde la pantalla de registro de salida: ingresa el código de seguridad (o busca a la familia por nombre) y luego toca **Reprint labels**. La reimpresión usa la misma impresora, las mismas plantillas de etiqueta y el mismo código de seguridad que el registro de entrada original, y el quiosco confirma con **Labels sent to printer**. Si los grupos de la familia no imprimen etiquetas, dice **No labels to print.**

Cuando busca una familia por nombre y los niños se registraron en momentos diferentes, cada etiqueta conserva el código de su propio registro. **Volver a imprimir etiquetas** está desactivado si alguno de los registros en pantalla no tiene un código de seguridad de 4 caracteres.

## Difusión de emergencia {#emergency-broadcast}

En una emergencia, el personal puede enviar un mensaje de texto a los tutores de **cada niño registrado** para el servicio actual de una sola vez:

1. Abre la [Configuración de administrador](../getting-started/admin-settings.md) del quiosco (7 toques rápidos en el logotipo del encabezado, más el PIN si está configurado).
2. Toca **Emergency broadcast**. Esta opción funciona en cualquier estación, no solo en las atendidas.
3. Toca el **servicio** al que enviar la difusión. El servicio actual del quiosco viene preseleccionado; el mensaje va a los tutores de todos los registrados en ese servicio hoy.
4. Escribe el **Message** (al menos 2 caracteres) y luego escribe **EMERGENCY** en el campo **Type EMERGENCY to confirm** -- el botón **Send broadcast** permanece deshabilitado hasta que lo hagas.
5. El quiosco informa **Sent to 42 phone(s). 3 skipped.** Los omitidos son los que optaron por no recibir mensajes de texto o no tienen número de teléfono móvil registrado. Toca **OK** para cerrar.

:::warning
La difusión va a cada hogar registrado para el servicio seleccionado. Úsala solo para emergencias reales: evacuaciones, cierres de emergencia, clima severo.
:::

## Artículos relacionados {#related-articles}

- [Completar el registro de entrada](./completing-checkin.md): de dónde provienen los códigos de seguridad y las etiquetas de recogida
- [Seguridad de registro de entrada](../../b1-admin/attendance/checkin-safety.md): configuración de capacidades, proporciones, personas de recogida y el requisito del proveedor de mensajes de texto
- [Configuración de la impresora](../getting-started/printer-setup.md): configuración de la impresora de etiquetas
- [Configuración de administrador y PIN del quiosco](../getting-started/admin-settings.md): activar el modo de estación atendida

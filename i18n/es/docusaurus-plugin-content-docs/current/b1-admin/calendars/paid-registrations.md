---
title: "Registros de pago"
description: "Configure registros de pago para eventos en B1 Admin: tipos de asistente con precio, depósitos, complementos, códigos de descuento, pagar después, listas de espera, y registro de pagos y reembolsos."
---

# Registros de pago

<div class="article-intro">

El registro a eventos puede ir más allá de un simple conteo de personas. Puede definir tipos de asistente con precio (como Adulto y Niño), con depósitos y rangos de edad opcionales, ofrecer complementos opcionales con sus propios precios y cantidades, crear códigos de descuento y cobrar el pago en el momento del registro a través del proveedor de donaciones que su iglesia ya utiliza. Los miembros pueden pagar después en efectivo o con cheque cuando usted lo permita, y el personal puede registrar esos pagos y emitir reembolsos desde la lista de inscritos. Cuando un evento se llena, una lista de espera opcional mantiene en fila a los miembros interesados y los promueve automáticamente a medida que se liberan lugares.

</div>

## Video de capacitación {#training-video}

<YouTube id="eGSZv24Dlzk" title="Registro a eventos y eventos de pago en B1" next="Lanzamiento del sitio web de su iglesia en B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Habilite primero el registro en el evento; consulte [Creación de calendarios](./creating-calendars.md#enabling-event-registration)
- Necesita el permiso **Editar contenido** para abrir las páginas de Registros, **Ver registros** para ver la lista de inscritos, y **Editar registros** para guardar tipos de asistente, selecciones y códigos de descuento, añadir asistentes, registrar pagos y reembolsos, enviar recordatorios de saldo, y promover, cancelar, restaurar o eliminar registros. Los tres están en la sección **Contenido** de [Roles y permisos](../settings/roles-permissions.md).
- Para cobrar pagos en línea, su iglesia necesita [tener configurada la donación en línea](../donations/online-giving-setup.md) (Stripe, PayPal o Kingdom Funding). Los eventos gratuitos no necesitan configuración de donaciones. Sin donación en línea, los registros de pago siguen funcionando, pero las personas pagan directamente a la iglesia; consulte [Iglesias sin donación en línea](#churches-without-online-giving).

</div>

## Abrir la configuración de registro {#opening-registration-settings}

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), elija **Calendarios > Registros** y haga clic en su evento (o haga clic en el evento en su calendario y elija **Administrar registros**).
2. Haga clic en **Editar configuración**. La tarjeta **Configuración de registro** muestra lo básico (**Habilitar registro**, **Capacidad**, **Habilitar lista de espera**, **Permitir que los miembros cancelen su propio registro**, **Permitir pagar después (efectivo o cheque)**, **Apertura/Cierre del registro**, **Etiquetas**, **Preguntas de registro** y **Mensaje de confirmación**) con un botón **Guardar configuración**.
3. Debajo de lo básico hay tres secciones desplegables: **Tipos de asistente**, **Selecciones** y **Códigos de descuento**. Cada una tiene su propio botón **Guardar**, independiente de **Guardar configuración**; B1 le advierte si intenta salir con cambios sin guardar en ellas. Haga clic en **Volver a Registros** para regresar a la lista de inscritos.

## Copiar la configuración de otro evento {#copying-setup-from-another-event}

Si repite el mismo tipo de evento (un retiro anual, o VBS cada verano), copie su configuración en lugar de volver a introducir cada precio.

1. Abra la página de registro del nuevo evento y haga clic en **Editar configuración**.
2. Haga clic en **Copiar configuración de otro evento** en la parte superior de la tarjeta **Configuración de registro**. El botón aparece deshabilitado mientras tenga cambios sin guardar; guárdelos o descártelos primero.
3. Elija el evento en **Copiar de**. La lista muestra cada otro evento con el registro activado, del más reciente al más antiguo, cada uno con su fecha. Si no hay ninguno, el cuadro de diálogo dice "No hay otros eventos con el registro activado."
4. Haga clic en **Copiar configuración**. Un mensaje confirma "Configuración copiada de" el evento que eligió, y las tres secciones se recargan con las filas copiadas.

La copia incluye la **Capacidad**, **Habilitar lista de espera**, **Etiquetas** y **Preguntas de registro**, además de cada tipo de asistente (con su precio, depósito, capacidad y rango de edad), selección y código de descuento. Los registros nunca se copian. Si este evento ya tiene un tipo de asistente o una selección con el mismo nombre, o un código de descuento con el mismo código, se conserva el existente tal como está. Las fechas de apertura y cierre del registro, los interruptores de pagar después y de autocancelación, y el mensaje de confirmación no se copian, así que revíselos antes de abrir el registro.

## Opciones de pago y cancelación {#payment-and-cancellation-options}

Estas configuraciones de la tarjeta **Configuración de registro** controlan cómo pagan los miembros, si pueden cancelar en línea y qué dice el correo de confirmación. Haga clic en **Guardar configuración** después de cambiarlas.

- **Permitir que los miembros cancelen su propio registro** -- Activado por defecto. Si lo desactiva, el enlace **Cancelar registro** ya no aparece en la página [Mis registros](../../b1-church/events/my-registrations.md) del miembro, así que tendrá que comunicarse con la iglesia. El personal puede seguir cancelando cualquier registro desde la lista de inscritos.
- **Permitir pagar después (efectivo o cheque)** -- Desactivado por defecto. Cuando está activado, el paso de pago de un evento de pago ofrece un botón **Registrarse y pagar después** debajo del formulario de tarjeta, con la nota "O regístrese ahora y pague en efectivo o con cheque en el evento." El registro se guarda como **pendiente** con el monto completo como saldo adeudado. Las iglesias sin donación en línea siempre permiten pagar después (consulte [Iglesias sin donación en línea](#churches-without-online-giving)).
- **Mensaje de confirmación** -- Texto sin formato opcional (hasta 2,000 caracteres) que se añade al correo de confirmación del registro, como indicaciones, qué traer o un enlace a una reunión. Los saltos de línea se conservan. Las personas que se unen a la lista de espera no reciben el mensaje, porque aún no tienen un lugar. Borre el cuadro para dejar de enviarlo.

## Tipos de asistente {#attendee-types}

Los tipos de asistente le permiten cobrar precios distintos a diferentes tipos de asistentes, y limitar cada uno por separado.

1. Expanda la sección desplegable **Tipos de asistente** y haga clic en **Añadir tipo**.
2. Introduzca un **Nombre** (por ejemplo, "Adulto", "Niño", "Estudiante").
3. Establezca un **Precio**. Use 0 para un tipo gratuito.
4. Opcionalmente, establezca un **Depósito** para cobrar menos que el precio completo al registrarse (consulte [Depósitos](#deposits)).
5. Opcionalmente, establezca una **Capacidad** solo para este tipo (por ejemplo, solo 20 lugares de Niño). Déjelo en blanco si no hay límite por tipo.
6. Opcionalmente, establezca una **Edad mín.** y una **Edad máx.** Las edades son en años e inclusivas, así que un tipo Niño de 0 a 12 incluye a los de 12 años. Cuando un miembro marca a un integrante del hogar cuya fecha de nacimiento encaja en el rango de edad de un tipo, la página de registro elige ese tipo por él. Aun así puede elegir otro tipo.
7. Opcionalmente, establezca **Orden** para controlar el orden en que aparecen los tipos.
8. Haga clic en **Guardar**.

Para eliminar un tipo guardado, haga clic en su icono de eliminar y confirme "¿Quitar este elemento? Esta acción no se puede deshacer."; se quita de inmediato. Las selecciones y los códigos de descuento se eliminan de la misma forma. Guardar tipos de asistente, selecciones y códigos de descuento requiere el permiso **Editar registros**.

Durante el registro, cada asistente elige un tipo; los tipos agotados se muestran como **Agotado** y no se pueden seleccionar. La lista de inscritos muestra el tipo de cada asistente y los recuentos acumulados por tipo.

### Depósitos {#deposits}

Un depósito permite a las personas reservar un lugar pagando una parte del precio y pagar el resto después. Introdúzcalo en el cuadro **Depósito** del tipo. Debe ser mayor que 0 y no más que el precio; B1 muestra "Más de 0, hasta el precio" y no guardará un tipo con un depósito no válido.

Cuando alguien paga en línea al registrarse, cada asistente de ese tipo paga el depósito en lugar del precio completo. Las selecciones se cobran siempre completas, y el monto cobrado nunca es mayor que el total después de cualquier código de descuento. El paso de pago muestra **Pagar hoy** y **Saldo pendiente después** debajo del total del pedido, para que quien se registra sepa lo que debe. El resto permanece en el registro como saldo adeudado, que el miembro puede pagar desde [Mis registros](../../b1-church/events/my-registrations.md) con **Completar pago**, o que usted puede registrar cuando pague en persona (consulte [Registrar pagos y reembolsos](#recording-payments-and-refunds)).

Un depósito igual al precio cobra el precio completo. Si quien se registra elige **Registrarse y pagar después**, no se cobra nada al registrarse y el monto completo queda pendiente.

## Selecciones {#selections}

Las selecciones son complementos opcionales con precio: camisetas, planes de comidas, mejoras de actividades.

1. Expanda la sección desplegable **Selecciones** y haga clic en **Añadir selección**.
2. Introduzca un **Nombre**, una **Descripción** opcional y un **Precio** (0 se muestra como "Gratis").
3. Opcionalmente, establezca una **Capacidad** (total disponible en todos los registros) y una **Cantidad máx.** (la mayor cantidad que puede pedir un mismo registro).
4. Haga clic en **Guardar**.

Quienes se registran eligen las cantidades durante la inscripción, y los totales cuentan contra la capacidad para que nunca venda de más.

## Códigos de descuento {#discount-codes}

1. Expanda la sección desplegable **Códigos de descuento** y haga clic en **Añadir código de descuento**.
2. Introduzca el **Código** que escribirán quienes se registran.
3. Elija el **Tipo**, **Porcentaje** o **Monto**, y su **Valor**.
4. Opcionalmente, limite el código con una **Fecha de inicio** / **Fecha de fin**, un **Mín. de miembros** (número mínimo de asistentes en el registro) y **Usos máximos**.
5. Haga clic en **Guardar**.

Cada código muestra un contador de **Usos** para que vea con qué frecuencia se ha canjeado. Quienes se registran reciben respuesta inmediata al aplicar un código, incluidos mensajes claros cuando un código ha vencido, aún no ha comenzado o requiere más asistentes.

## Lista de espera {#waitlist}

Active **Habilitar lista de espera** en la tarjeta Configuración de registro. Cuando el evento alcanza su capacidad:

- A quienes se registran nuevos se les ofrece un lugar en la lista de espera en lugar de rechazarlos. Completan la misma inscripción (el pago se omite mientras están en lista de espera).
- Cuando alguien cancela, el registro en lista de espera más antiguo se **promueve automáticamente** y recibe un correo electrónico indicando que se liberó un lugar. Si debe un saldo, el correo lo enlaza con [Mis registros](../../b1-church/events/my-registrations.md) en el sitio de B1 de su iglesia, donde puede completar el pago.
- Puede promover a alguien manualmente en cualquier momento con la acción **Promover** en una fila en lista de espera; es útil después de aumentar la capacidad del evento.

:::info
Los registros promovidos permanecen *pendientes* hasta que se pague cualquier saldo; al pagar (o si no hay nada que pagar), se confirman.
:::

## La lista de inscritos {#the-registration-roster}

Esta sección trata el lado monetario de la lista. Para la página de la lista, las columnas, los filtros, **Añadir asistente**, **Exportar CSV**, y las acciones de cancelar, restaurar, promover y eliminar en detalle, consulte [Gestión de registros](./managing-registrations.md).

Abra un evento desde la página de Registros para ver todos los registros. El título de la tarjeta muestra cuántos registros ocupan un lugar frente a la capacidad (por ejemplo, *Registros (18 / 20)*). Solo cuentan los registros pendientes y confirmados; cuando hay personas en lista de espera, el título añade el número (por ejemplo, *· 3 en lista de espera*), y el mismo número aparece debajo de la barra de capacidad. El número más grande encima de la barra de capacidad cuenta **personas** en lugar de registros, es decir, a todos los incluidos en cada registro pendiente o confirmado; así, una familia de cuatro cuenta como cuatro. El límite de capacidad en sí sigue contando registros. La tabla muestra **Nombre**, **Miembros**, **Tipo** (el tipo de cada asistente), **Pagado / Total** (con una advertencia de saldo cuando aún se debe dinero), **Estado** y **Fecha**, además de las etiquetas de recuento por tipo encima de la tabla.

- Haga clic en el icono de detalles de una fila para abrir el cuadro de diálogo **Detalles del registro**: miembros con sus tipos, selecciones con cantidades y precios, pagado/saldo, una tabla de **Pagos** con cada pago y reembolso (**Monto**, **Método**, **Tipo**, **Fecha**), y las respuestas de la persona cuando el evento tiene preguntas. Los reembolsos aparecen como montos negativos, y "No hay pagos registrados." aparece hasta que haya uno.
- **Exportar CSV** descarga la lista con columnas para miembros, tipos de asistente, selecciones, pagado/total/saldo, estado y una columna por cada pregunta de registro. Si tiene filtros activados, solo se exportan los registros que puede ver.
- **Añadir asistente** registra una inscripción hecha fuera de línea o por teléfono para cualquier persona de su iglesia. Elija a la persona y, en un evento de pago, su tipo de asistente. No se le cobra a su tarjeta: un registro de pago se guarda como **pendiente** con el monto completo como saldo adeudado. Si su iglesia tiene donación en línea, la persona puede pagarlo desde [Mis registros](../../b1-church/events/my-registrations.md); si no, cóbrelo en persona y [registre el pago](#recording-payments-and-refunds). Necesita el permiso **Editar registros** para añadir asistentes. Una persona que ya está en otro registro activo del evento no se puede añadir de nuevo.
- **Enviar recordatorio de saldo** aparece cuando alguien debe dinero (consulte [Enviar recordatorios de saldo](#sending-balance-reminders)).

### Filtrar la lista {#filtering-the-roster}

Las etiquetas de filtro encima de la tabla reducen la lista. Haga clic en una etiqueta para activarla y vuelva a hacer clic para desactivarla; puede combinarlas.

- **Confirmado**, **Pendiente**, **En lista de espera** y **Cancelado** -- Muestran un estado. Una etiqueta solo aparece cuando al menos un registro tiene ese estado.
- Una etiqueta por tipo de asistente -- Se muestra cuando el evento tiene más de un tipo. Muestra los registros con al menos un asistente de ese tipo.
- **Saldo pendiente** -- Muestra los registros que todavía deben dinero.
- **Solo preguntas sin responder** -- Se muestra cuando el evento tiene Preguntas de registro. Muestra los registros sin respuestas todavía.

Si nada coincide, la lista dice "No hay registros que coincidan con estos filtros."

### Editar un registro {#editing-a-registration}

1. Haga clic en el icono de detalles de la fila para abrir **Detalles del registro** y, después, haga clic en **Editar**. (Los registros cancelados no se pueden editar.)
2. Cambie el nombre, el apellido o el **Tipo** de cada persona (cada tipo muestra su precio; también se ofrece **Sin tipo**). Haga clic en el icono de quitar para retirar a alguien, o haga clic en **Añadir persona** y busque a alguien de su iglesia para añadirlo; las personas que ya están en el registro no aparecen en la búsqueda. Cada persona necesita nombre y apellido.
3. Si el evento tiene selecciones, cambie la **Cant.** de cada una, hasta la **Cantidad máx.** de la selección.
4. Haga clic en **Guardar**.

El total se recalcula al guardar, pero no se cobra ni reembolsa nada. Si el nuevo total deja un saldo, el miembro puede pagarlo desde Mis registros o usted puede registrar un pago. Si baja de lo que ya pagó, registre un reembolso por la diferencia. La capacidad de tipos y selecciones sigue aplicando, así que B1 le avisa si un tipo o una selección elegidos están llenos.

### Cancelar, restaurar y eliminar {#cancelling-restoring-and-deleting}

Los iconos al final de cada fila (pase el cursor para ver sus nombres) incluyen:

- **Cancelar registro** -- Marca el registro como cancelado después de confirmar. Se envía a la persona un correo indicando que fue cancelado, se libera su lugar y, si el evento tiene lista de espera, se promueve automáticamente a la siguiente persona. Los pagos se mantienen registrados.
- **Restaurar** -- Aparece en lugar de Cancelar en un registro cancelado. Vuelve a ser **Pendiente** si todavía debe dinero, o **Confirmado** si no debe nada. La restauración se rechaza, con un mensaje, si el evento está lleno ahora, si uno de sus tipos de asistente está lleno, si su código de descuento no tiene usos disponibles, o si la persona se ha registrado de nuevo en otro registro.
- **Eliminar** -- Elimina el registro de forma permanente después de confirmar. Un registro con pagos no se puede eliminar: B1 muestra "Este registro tiene pagos, así que no se puede eliminar. Cancélelo para conservar los registros de pago."

## Registrar pagos y reembolsos {#recording-payments-and-refunds}

Cuando alguien paga en efectivo o con cheque, o usted necesita devolver dinero, regístrelo en el cuadro de diálogo **Detalles del registro** para que la lista y el saldo del miembro sigan siendo correctos. Necesita el permiso **Editar registros** para ver estos botones.

### Registrar un pago en efectivo o con cheque {#recording-a-cash-or-check-payment}

1. En la lista, haga clic en el icono de detalles de la fila para abrir **Detalles del registro**.
2. Haga clic en **Registrar pago**. El botón solo aparece cuando el registro tiene un saldo pendiente y no está cancelado ni en lista de espera.
3. Introduzca el **Monto**. Empieza con el saldo completo y no puede ser mayor que el saldo pendiente.
4. Elija el **Método**: **Efectivo**, **Cheque** u **Otro**. Para un cheque, puede introducir el **Número de cheque**.
5. Haga clic en **Registrar pago**.

El pago aparece en la tabla **Pagos** y el saldo disminuye. Un registro **pendiente** pasa a **confirmado** cuando se paga por completo.

### Reembolsar un pago en línea {#refunding-an-online-payment}

Cada pago con tarjeta en línea de la tabla **Pagos** tiene un botón **Reembolsar**.

1. Haga clic en **Reembolsar** en el pago.
2. En el cuadro de diálogo **Reembolsar pago**, introduzca el **Monto**. Puede reembolsar todo el pago o una parte, hasta lo que aún no se haya reembolsado.
3. Haga clic en **Reembolsar**.

El reembolso se devuelve a la tarjeta o cuenta bancaria original a través de su pasarela de pago y no se puede deshacer. Si la pasarela lo rechaza, no se registra nada y B1 muestra el error.

### Registrar un reembolso en efectivo o con cheque {#recording-a-cash-or-check-refund}

Use **Registrar reembolso** cuando devuelva dinero fuera de su pasarela de pago (por ejemplo, efectivo en la puerta o un cheque de la iglesia).

1. En **Detalles del registro**, haga clic en **Registrar reembolso**. Aparece cuando el registro tiene algún monto pagado.
2. Introduzca el **Monto** (empieza en blanco; el cuadro de diálogo muestra **Hasta** el monto pagado), elija el **Método** y añada un **Número de cheque** para un cheque.
3. Haga clic en **Registrar reembolso**.

:::info
Un reembolso reduce el monto pagado, así que, a menos que también reduzca el total del registro, el saldo pendiente sube de nuevo por el monto reembolsado. Los reembolsos nunca cambian el estado de un registro: cancele el registro por separado si la persona no va a asistir.
:::

## Enviar recordatorios de saldo {#sending-balance-reminders}

Cuando los registrados todavía deben dinero, aparece un botón **Enviar recordatorio de saldo** encima de la lista.

1. Haga clic en **Enviar recordatorio de saldo**.
2. Confirme la pregunta, que indica cuántos registrados recibirán un correo.

Cada registrado pendiente o confirmado que debe dinero recibe un correo con el evento, su total, lo que ha pagado y el saldo pendiente, con un enlace para pagar desde [Mis registros](../../b1-church/events/my-registrations.md). Los registros en lista de espera y cancelados se omiten, y las personas sin correo electrónico no se pueden contactar. Un mensaje muestra cuántos recordatorios se enviaron. B1 no lleva registro de los recordatorios anteriores, así que cada clic envía un correo a todos los que todavía deben.

## Cómo funciona el pago {#how-payment-works}

Los pagos se procesan a través de la misma pasarela de donaciones que su iglesia ya usa para las donaciones; los datos de la tarjeta van directamente al proveedor y nunca pasan por los servidores de B1. Los precios siempre se calculan en el servidor a partir de sus tipos, selecciones y códigos de descuento configurados, así que quien se registra no puede alterar el total. Los miembros que han iniciado sesión pueden pagar con una tarjeta guardada. Los invitados introducen una tarjeta al pagar y deben marcar la casilla **No soy un robot** antes de pagar.

### Iglesias sin donación en línea {#churches-without-online-giving}

Si su iglesia no tiene configurado un proveedor de donaciones, los eventos de pago aún pueden recibir registros. El paso de pago informa a quienes se registran que el pago en línea no está disponible y que pueden pagar directamente a la iglesia, y un botón **Registrarse y pagar después** guarda el registro. Se guarda como **pendiente** con el monto completo como saldo adeudado, y aparece en la lista con una advertencia de saldo. Cuando pagan, use **Registrar pago** en el cuadro de diálogo Detalles del registro (consulte [Registrar pagos y reembolsos](#recording-payments-and-refunds)); cuando el saldo se paga por completo, el registro se confirma.

## Artículos relacionados {#related-articles}

- [Creación de calendarios](./creating-calendars.md#enabling-event-registration): habilite el registro y la configuración básica
- [Gestión de registros](./managing-registrations.md): la lista de registros, sus columnas, filtros, exportaciones y acciones por fila
- [Configuración de donación en línea](../donations/online-giving-setup.md): configure la pasarela de pago usada al pagar
- [Registrarse en eventos](../../b1-church/events/registering.md): lo que ven los miembros al inscribirse
- [Mis registros](../../b1-church/events/my-registrations.md): cómo los miembros pagan saldos, responden preguntas y editan o cancelan sus registros

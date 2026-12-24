---
title: "Inscripciones de pago"
description: "Configure inscripciones de pago a eventos en B1 Admin: tipos de asistente con precio, depósitos, complementos, códigos de descuento, pago posterior, listas de espera y registro de pagos y reembolsos."
---

# Inscripciones de pago

<div class="article-intro">

La inscripción a eventos puede ir más allá de un simple conteo de personas. Puede definir tipos de asistente con precio (como Adulto y Niño) con depósitos y rangos de edad opcionales, ofrecer complementos opcionales con sus propios precios y cantidades, crear códigos de descuento y cobrar al momento de la inscripción a través del proveedor de donaciones que su iglesia ya usa. Los miembros pueden pagar después en efectivo o con cheque cuando usted lo permita, y el personal puede registrar esos pagos y emitir reembolsos desde la lista de inscritos. Cuando un evento se llena, una lista de espera opcional mantiene en orden a los miembros interesados y los promueve automáticamente a medida que se liberan lugares.

</div>

## Video de capacitación

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Active primero la inscripción en el evento; consulte [Crear calendarios](./creating-calendars.md#enabling-event-registration)
- Necesita el permiso **Edit Content** para abrir las páginas de Inscripciones, **View Registrations** para ver la lista de inscritos y **Edit Registrations** para guardar tipos de asistente, selecciones y códigos de descuento, agregar asistentes, registrar pagos y reembolsos, enviar recordatorios de saldo, y promover, cancelar, restaurar o eliminar inscripciones. Los tres están en la sección **Content** de [Roles y permisos](../settings/roles-permissions.md).
- Para cobrar pagos en línea, su iglesia necesita [tener configuradas las donaciones en línea](../donations/online-giving-setup.md) (Stripe, PayPal o Kingdom Funding). Los eventos gratuitos no necesitan configuración de donaciones. Sin donaciones en línea, las inscripciones de pago siguen funcionando, pero las personas pagan directamente a la iglesia; consulte [Iglesias sin donaciones en línea](#churches-without-online-giving).

</div>

## Abrir la configuración de inscripciones

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), elija **Calendars > Registrations** y haga clic en su evento (o haga clic en el evento en su calendario y elija **Manage Registrations**).
2. Haga clic en **Edit settings**. La tarjeta **Registration Settings** muestra lo básico (**Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions** y **Confirmation Message**) con un botón **Save Settings**.
3. Debajo de lo básico hay tres acordeones: **Attendee Types**, **Selections** y **Discount Codes**. Cada uno tiene su propio botón **Save**, separado de **Save Settings**; B1 le advierte si intenta salir con cambios sin guardar en ellos. Haga clic en **Back to Registrations** para volver a la lista de inscritos.

## Copiar la configuración de otro evento {#copying-setup-from-another-event}

Si realiza el mismo tipo de evento de nuevo (un retiro anual, o VBS cada verano), copie su configuración en lugar de volver a ingresar cada precio.

1. Abra la página de inscripción del nuevo evento y haga clic en **Edit settings**.
2. Haga clic en **Copy setup from another event** en la parte superior de la tarjeta **Registration Settings**. El botón aparece en gris mientras tiene cambios sin guardar; guárdelos o descártelos primero.
3. Elija el evento en **Copy from**. La lista muestra todos los demás eventos con la inscripción activada, del más reciente al más antiguo, cada uno con su fecha. Si no hay ninguno, el cuadro de diálogo dice "No other events have registration turned on."
4. Haga clic en **Copy Setup**. Un mensaje confirma "Setup copied from" el evento que eligió, y los tres acordeones se recargan con las filas copiadas.

La copia incluye la configuración de **Capacity**, **Enable Waitlist**, **Tags** y **Registration Questions**, además de cada tipo de asistente (con su precio, depósito, capacidad y rango de edad), cada selección y cada código de descuento. Las inscripciones nunca se copian. Si este evento ya tiene un tipo de asistente o una selección con el mismo nombre, o un código de descuento con el mismo código, se conserva el existente tal como está. Las fechas de apertura y cierre de la inscripción, los interruptores de pago posterior y de autocancelación, y el mensaje de confirmación no se copian, así que revíselos antes de abrir la inscripción.

## Opciones de pago y cancelación {#payment-and-cancellation-options}

Estas configuraciones en la tarjeta **Registration Settings** controlan cómo pagan los miembros, si pueden cancelar en línea y qué dice su correo de confirmación. Haga clic en **Save Settings** después de cambiarlas.

- **Members can cancel their own registration** -- Activado de forma predeterminada. Si lo desactiva, el enlace **Cancel Registration** deja de aparecer en la página [My Registrations](../../b1-church/events/my-registrations.md) del miembro, y tendrá que comunicarse con la iglesia. El personal aún puede cancelar cualquier inscripción desde la lista.
- **Allow pay later (cash or check)** -- Desactivado de forma predeterminada. Cuando está activado, el paso de pago de un evento de pago ofrece un botón **Register and Pay Later** debajo del formulario de la tarjeta, con la nota "Or register now and pay by cash or check at the event." La inscripción se guarda como **pending** con el monto total como saldo pendiente. Las iglesias sin donaciones en línea siempre permiten pagar después (consulte [Iglesias sin donaciones en línea](#churches-without-online-giving)).
- **Confirmation Message** -- Texto plano opcional (hasta 2,000 caracteres) que se agrega al correo de confirmación de la inscripción, como indicaciones, qué traer o un enlace a una reunión. Se conservan los saltos de línea. Las personas que se unen a la lista de espera no reciben el mensaje, porque todavía no tienen un lugar. Borre el cuadro para dejar de enviarlo.

## Tipos de asistente {#attendee-types}

Los tipos de asistente le permiten cobrar precios diferentes según el tipo de asistente, y limitar cada uno por separado.

1. Expanda el acordeón **Attendee Types** y haga clic en **Add Type**.
2. Escriba un **Name** (por ejemplo, "Adulto", "Niño", "Estudiante").
3. Establezca un **Price**. Use 0 para un tipo gratuito.
4. Opcionalmente, establezca un **Deposit** para cobrar menos que el precio completo al inscribirse (consulte [Depósitos](#deposits)).
5. Opcionalmente, establezca una **Capacity** solo para este tipo (por ejemplo, solo 20 lugares para Niños). Déjelo en blanco si no hay límite por tipo.
6. Opcionalmente, establezca **Min age** y **Max age**. Las edades se expresan en años y son inclusivas, así que un tipo Niño de 0 a 12 incluye a los de 12 años. Cuando un miembro registra a alguien de su hogar cuya fecha de nacimiento cae dentro del rango de edad de un tipo, la página de inscripción elige ese tipo para esa persona. Aun así, puede elegir otro tipo.
7. Opcionalmente, establezca **Sort** para controlar el orden en que aparecen los tipos.
8. Haga clic en **Save**.

Para quitar un tipo guardado, haga clic en su icono de eliminar y confirme "Remove this item? This cannot be undone."; se quita de inmediato. Las selecciones y los códigos de descuento se eliminan de la misma manera. Guardar tipos de asistente, selecciones y códigos de descuento requiere el permiso **Edit Registrations**.

Durante la inscripción, cada asistente elige un tipo; los tipos agotados se muestran como **Sold out** y no se pueden seleccionar. La lista muestra el tipo de cada asistente y los conteos acumulados por tipo.

### Depósitos {#deposits}

Un depósito permite a las personas reservar un lugar pagando una parte del precio y pagar el resto después. Ingréselo en el cuadro **Deposit** del tipo. Debe ser mayor que 0 y no mayor que el precio; B1 muestra "More than 0, up to the price" y no guarda un tipo con un depósito no válido.

Cuando alguien paga en línea al inscribirse, cada asistente de ese tipo paga el depósito en lugar del precio completo. Las selecciones siguen cobrándose en su totalidad, y el monto cobrado nunca es mayor que el total después de cualquier código de descuento. El paso de pago muestra **Due today** y **Balance due later** debajo del total del pedido para que la persona inscrita sepa lo que debe. El resto queda en la inscripción como saldo pendiente, que el miembro puede pagar desde [My Registrations](../../b1-church/events/my-registrations.md) con **Complete payment**, o que usted puede registrar cuando pague en persona (consulte [Registrar pagos y reembolsos](#recording-payments-and-refunds)).

Un depósito igual al precio cobra el precio completo. Si la persona elige **Register and Pay Later**, no se cobra nada al inscribirse y el monto completo queda pendiente.

## Selecciones

Las selecciones son complementos opcionales con precio: camisetas, planes de comidas, mejoras de actividades.

1. Expanda el acordeón **Selections** y haga clic en **Add Selection**.
2. Escriba un **Name**, una **Description** opcional y un **Price** (0 se muestra como "Free").
3. Opcionalmente, establezca una **Capacity** (total disponible entre todas las inscripciones) y un **Max Qty** (la cantidad máxima que una inscripción puede pedir).
4. Haga clic en **Save**.

Los inscritos eligen cantidades durante la inscripción, y los totales cuentan contra la capacidad para que nunca venda de más.

## Códigos de descuento

1. Expanda el acordeón **Discount Codes** y haga clic en **Add Discount Code**.
2. Escriba el **Code** que escribirán los inscritos.
3. Elija el **Type** (**Percent** o **Amount**) y su **Value**.
4. Opcionalmente, limite el código con una **Start Date** / **End Date**, un **Min Members** (número mínimo de asistentes en la inscripción) y **Max Uses**.
5. Haga clic en **Save**.

Cada código muestra un conteo de **Uses** para que vea cuántas veces se ha canjeado. Los inscritos reciben respuesta inmediata al aplicar un código, incluidos mensajes claros cuando un código ha vencido, aún no ha comenzado o requiere más asistentes.

## Lista de espera {#waitlist}

Active **Enable Waitlist** en la tarjeta Registration Settings. Cuando el evento no tiene lugar para todas las personas de una nueva inscripción:

- A los nuevos inscritos se les ofrece un lugar en la lista de espera en lugar de rechazarlos. Completan la misma inscripción (se omite el pago mientras están en lista de espera).
- Cuando alguien cancela, la inscripción en lista de espera más antigua que quepa en los lugares libres se **promueve automáticamente** y recibe un correo electrónico avisando que se liberó un lugar. Si debe un saldo, el correo le envía al enlace de [My Registrations](../../b1-church/events/my-registrations.md) en el sitio B1 de su iglesia, donde puede completar el pago.
- Puede promover a alguien manualmente en cualquier momento con la acción **Promote** en una fila de lista de espera; es útil después de aumentar la capacidad del evento.

:::info
Las inscripciones promovidas permanecen *pending* hasta que se pague cualquier saldo; al pagar (o si no hay nada que pagar), se confirman.
:::

## La lista de inscritos {#the-registration-roster}

Esta sección cubre el aspecto económico de la lista. Para la página de listado, las columnas, los filtros, **Add Attendee**, **Export CSV** y las acciones de cancelar, restaurar, promover y eliminar en detalle, consulte [Administrar inscripciones](./managing-registrations.md).

Abra un evento desde la página Registrations para ver todas las inscripciones. El título de la tarjeta muestra cuántas inscripciones ocupan un lugar (por ejemplo, *Registrations (18)*). Solo cuentan las inscripciones pendientes y confirmadas; cuando hay personas en lista de espera, el título añade el conteo (por ejemplo, *· 3 waitlisted*), y ese mismo conteo aparece debajo de la barra de capacidad. El número grande encima de la barra de capacidad cuenta **personas** -- todas las personas de cada inscripción pendiente o confirmada -- de modo que una familia de cuatro cuenta como cuatro. La capacidad limita personas, así que este es el número que debe comparar con ella. La tabla muestra **Name**, **Members**, **Type** (el tipo de cada asistente), **Paid / Total** (con una advertencia de saldo cuando aún se debe dinero), **Status** y **Date**, además de fichas de conteo por tipo encima de la tabla.

- Haga clic en el icono de detalles de una fila para abrir el cuadro de diálogo **Registration Details**: miembros con sus tipos, selecciones con cantidades y precios, pagado/saldo, una tabla **Payments** con cada pago y reembolso (**Amount**, **Method**, **Kind**, **Date**), y las respuestas del inscrito cuando el evento tiene preguntas. Los reembolsos aparecen como montos negativos, y "No payments recorded." aparece hasta que haya uno.
- **Export CSV** descarga la lista con columnas para miembros, tipos de asistente, selecciones, pagado/total/saldo, estado y una columna por cada pregunta de la inscripción. Si tiene filtros activados, solo se exportan las inscripciones que puede ver.
- **Add Attendee** registra una inscripción fuera de línea o por teléfono para cualquier persona de su iglesia. Elija a la persona y, en un evento de pago, su tipo de asistente. No se le cobra a su tarjeta: una inscripción de pago se guarda como **pending** con el monto total como saldo pendiente. Si su iglesia tiene donaciones en línea, la persona puede pagarlo desde [My Registrations](../../b1-church/events/my-registrations.md); de lo contrario, cobre en persona y [registre el pago](#recording-payments-and-refunds). Necesita el permiso **Edit Registrations** para agregar asistentes. Una persona que ya está en otra inscripción activa del evento no puede volver a agregarse.
- **Send Balance Reminder** aparece cuando alguien debe dinero (consulte [Enviar recordatorios de saldo](#sending-balance-reminders)).

### Filtrar la lista

Las fichas de filtro encima de la tabla reducen la lista. Haga clic en una ficha para activarla y haga clic de nuevo para desactivarla; puede combinarlas.

- **Confirmed**, **Pending**, **Waitlisted** y **Cancelled** -- Muestran un solo estado. Una ficha solo aparece cuando al menos una inscripción tiene ese estado.
- Una ficha por tipo de asistente -- Se muestra cuando el evento tiene más de un tipo. Muestra inscripciones con al menos un asistente de ese tipo.
- **Balance due** -- Muestra inscripciones que todavía deben dinero.
- **Unanswered questions only** -- Se muestra cuando el evento tiene Registration Questions. Muestra inscripciones sin respuestas todavía.

Si nada coincide, la lista dice "No registrations match these filters."

### Editar una inscripción {#editing-a-registration}

1. Haga clic en el icono de detalles de la fila para abrir **Registration Details** y luego haga clic en **Edit**. (Las inscripciones canceladas no se pueden editar).
2. Cambie el nombre, el apellido o el **Type** de cada persona (cada tipo muestra su precio; también se ofrece **No type**). Haga clic en el icono de quitar para retirar a alguien, o haga clic en **Add Person** y busque a alguien de su iglesia para agregarlo; las personas ya inscritas no aparecen en la búsqueda. Cada persona necesita nombre y apellido.
3. Si el evento tiene selecciones, cambie la **Qty** de cada una, hasta el **Max Qty** de la selección.
4. Haga clic en **Save**.

El total se recalcula al guardar, pero no se cobra ni se reembolsa nada. Si el nuevo total deja un saldo, el miembro puede pagarlo desde My Registrations, o usted puede registrar un pago. Si queda por debajo de lo que ya pagó, registre un reembolso por la diferencia. La capacidad de tipos y selecciones sigue aplicando, así que B1 le avisa si un tipo o una selección que eligió está llena.

### Cancelar, restaurar y eliminar

Los iconos al final de cada fila (pase el cursor para ver sus nombres) incluyen:

- **Cancel Registration** -- Marca la inscripción como cancelada después de confirmar. Se envía un correo electrónico al inscrito avisando de la cancelación, su lugar se libera y, si el evento tiene lista de espera, la siguiente persona se promueve automáticamente. Los pagos se mantienen registrados.
- **Restore** -- Aparece en lugar de Cancel en una inscripción cancelada. Vuelve a quedar **Pending** si todavía debe dinero, o **Confirmed** si no debe nada. La restauración se rechaza, con un mensaje, si el evento ya está lleno, si alguno de sus tipos de asistente está lleno, si su código de descuento ya no tiene usos disponibles o si la persona se ha vuelto a inscribir en otra inscripción.
- **Delete** -- Elimina la inscripción de forma permanente después de confirmar. Una inscripción con pagos no se puede eliminar: B1 muestra "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."

## Registrar pagos y reembolsos {#recording-payments-and-refunds}

Cuando alguien paga en efectivo o con cheque, o cuando necesita devolver dinero, regístrelo en el cuadro de diálogo **Registration Details** para que la lista y el saldo del miembro sigan correctos. Necesita el permiso **Edit Registrations** para ver estos botones.

### Registrar un pago en efectivo o con cheque

1. En la lista, haga clic en el icono de detalles de la fila para abrir **Registration Details**.
2. Haga clic en **Record Payment**. El botón solo aparece cuando la inscripción tiene saldo pendiente y no está cancelada ni en lista de espera.
3. Ingrese el **Amount**. Comienza con el saldo completo y no puede ser mayor que el saldo pendiente.
4. Elija el **Method**: **Cash**, **Check** u **Other**. Para un cheque, puede ingresar el **Check Number**.
5. Haga clic en **Record Payment**.

El pago aparece en la tabla **Payments** y el saldo disminuye. Una inscripción **pending** pasa a **confirmed** cuando se paga en su totalidad.

### Reembolsar un pago en línea

Cada pago con tarjeta en línea de la tabla **Payments** tiene un botón **Refund**.

1. Haga clic en **Refund** en el pago.
2. En el cuadro de diálogo **Refund Payment**, ingrese el **Amount**. Puede reembolsar todo o parte del pago, hasta lo que aún no se haya reembolsado.
3. Haga clic en **Refund**.

El reembolso vuelve a la tarjeta o cuenta bancaria original a través de su pasarela de pago y no se puede deshacer. Si la pasarela lo rechaza, no se registra nada y B1 muestra el error.

### Registrar un reembolso en efectivo o con cheque

Use **Record Refund** cuando devuelva dinero fuera de la pasarela de pago (por ejemplo, efectivo en la puerta o un cheque de la iglesia).

1. En **Registration Details**, haga clic en **Record Refund**. Aparece cuando la inscripción tiene algún monto pagado.
2. Ingrese el **Amount** (comienza en blanco; el cuadro de diálogo muestra **Up to** el monto pagado), elija el **Method** y agregue un **Check Number** si es un cheque.
3. Haga clic en **Record Refund**.

:::info
Un reembolso reduce el monto pagado, así que, a menos que también reduzca el total de la inscripción, el saldo pendiente sube por el monto reembolsado. Los reembolsos nunca cambian el estado de una inscripción: cancele la inscripción por separado si la persona no va a asistir.
:::

## Enviar recordatorios de saldo {#sending-balance-reminders}

Cuando los inscritos todavía deben dinero, aparece un botón **Send Balance Reminder** encima de la lista.

1. Haga clic en **Send Balance Reminder**.
2. Confirme la solicitud, que indica cuántos inscritos recibirán un correo electrónico.

Cada inscrito pendiente o confirmado que debe dinero recibe un correo electrónico con el evento, su total, lo que ha pagado y el saldo pendiente, con un enlace para pagar desde [My Registrations](../../b1-church/events/my-registrations.md). Las inscripciones en lista de espera y canceladas se omiten, y las personas sin correo electrónico no se pueden contactar. Un mensaje muestra cuántos recordatorios se enviaron. B1 no guarda registro de recordatorios anteriores, así que cada clic envía un correo a todos los que todavía deben.

## Cómo funciona el pago

Los pagos pasan por la misma pasarela de donaciones que su iglesia ya usa para las donaciones: los datos de la tarjeta van directamente al proveedor y nunca llegan a los servidores de B1. Los precios siempre se calculan en el servidor a partir de sus tipos, selecciones y códigos de descuento configurados, así que un inscrito no puede manipular el total. Los miembros que han iniciado sesión pueden pagar con una tarjeta guardada. Los invitados ingresan una tarjeta al pagar y deben marcar la casilla **I'm not a robot** antes de pagar.

### Iglesias sin donaciones en línea {#churches-without-online-giving}

Si su iglesia no tiene configurado un proveedor de donaciones, los eventos de pago igualmente pueden recibir inscripciones. El paso de pago informa a los inscritos que el pago en línea no está disponible y que pueden pagar directamente a la iglesia, y un botón **Register and Pay Later** guarda la inscripción. Se guarda como **pending** con el monto total como saldo pendiente, y aparece en la lista con una advertencia de saldo. Cuando paguen, use **Record Payment** en el cuadro de diálogo Registration Details (consulte [Registrar pagos y reembolsos](#recording-payments-and-refunds)); una vez que el saldo esté pagado en su totalidad, la inscripción queda confirmada.

## Artículos relacionados

- [Crear calendarios](./creating-calendars.md#enabling-event-registration): activar la inscripción y la configuración básica
- [Administrar inscripciones](./managing-registrations.md): la lista de inscripciones, las columnas, los filtros, las exportaciones y las acciones por fila
- [Configuración de donaciones en línea](../donations/online-giving-setup.md): configurar la pasarela de pago usada al pagar
- [Inscribirse a eventos](../../b1-church/events/registering.md): lo que ven los miembros al inscribirse
- [My Registrations](../../b1-church/events/my-registrations.md): cómo los miembros pagan saldos, responden preguntas y editan o cancelan inscripciones

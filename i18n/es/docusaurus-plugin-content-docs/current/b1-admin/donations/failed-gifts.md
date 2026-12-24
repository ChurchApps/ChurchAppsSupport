---
title: "Ofrendas fallidas"
description: "Encuentre en B1 Admin las ofrendas recurrentes y las ofrendas únicas desde cuenta bancaria que la pasarela de pago no pudo cobrar, reintente los cobros, dé seguimiento a los correos de recordatorio que reciben los donantes y limpie los eventos fallidos de la pasarela."
---

# Ofrendas fallidas

<div class="article-intro">

Cuando la ofrenda programada de un donante no se puede cobrar, o se devuelve una ofrenda única desde cuenta bancaria -- una tarjeta vencida, un pago rechazado, una cuenta sin fondos -- B1 la registra como una ofrenda fallida en lugar de descartarla silenciosamente. La página **Failed Gifts** reúne estas ofrendas en un solo lugar para que pueda reintentar el cobro o dar seguimiento al donante, y B1 envía correos al donante en su nombre mientras la ofrenda esté sin pagar.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **View Donations** para abrir **Failed Gifts**, y **Edit Donations** para usar **Retry**
- Los cobros fallidos son reportados por el webhook de su pasarela (Stripe o Kingdom Funding). Si su iglesia conectó Stripe antes de que existiera esta función, abra **Settings**, haga clic en editar en **Giving** y haga clic en **Save** una vez para actualizar el webhook. En Kingdom Funding, asegúrese de que el webhook en el panel de control de Kingdom Funding envíe las transacciones fallidas además de las exitosas (vea [Configuración de donaciones en línea](online-giving-setup.md#failed-recurring-gifts))

</div>

## Cómo llega una ofrenda aquí

Cada vez que Stripe o Kingdom Funding intenta cobrar una ofrenda recurrente y el pago falla, se lo informa a B1, y B1 guarda una donación con el estado **Failed** para ese intento. Las ofrendas fallidas se excluyen de los totales de lotes, del panel de resumen, de los totales por fondo, del progreso de campañas y de los estados de cuenta de donaciones, para que sus informes solo cuenten el dinero que llegó. Solo Stripe y Kingdom Funding informan a B1 los cobros recurrentes fallidos. Una ofrenda única desde cuenta bancaria también aparece aquí si el banco la rechaza después del pago; las ofrendas únicas rechazadas al pagar nunca se convierten en un registro. En Kingdom Funding, un cobro fallido se registra solo cuando B1 puede identificar el método de pago guardado de qué donante fue, ya que sin un donante no hay a quién enviar un correo ni nada que reintentar.

## La página Failed Gifts

Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), expanda **Donations** y haga clic en **Failed Gifts** (o vaya a **/donations/failed**). El subtítulo bajo el título de la página resume la lista: "3 failed · $275 at risk". El monto se convierte a la moneda de su iglesia si las ofrendas se hicieron en otra.

Cada fila muestra:

- **Person** -- el donante, enlazado a su registro si puede ver personas, o **Anonymous**
- **Amount** -- en la moneda en que se intentó la ofrenda
- **Date** -- la fecha del intento fallido
- **Gateway Message** -- el motivo que dio la pasarela, como el mensaje de rechazo del emisor de la tarjeta. Los mensajes largos se acortan; pase el cursor para leer el texto completo
- **Retry** -- un botón para las personas con **Edit Donations**, que aparece cuando su pasarela puede reintentar (Stripe o Kingdom Funding)

Cuando no hay nada pendiente, la página dice "No failed gifts."

## Reintentar un cobro

Cuando el donante haya resuelto el problema -- actualizó su tarjeta en B1.church, o usted agregó un nuevo método de pago para él (vea [Administrar los métodos de pago de un donante](person-giving.md#managing-a-donors-payment-methods)) -- haga clic en **Retry** en la fila. En Stripe, B1 pide a Stripe que cobre de nuevo la factura abierta. En Kingdom Funding, B1 cobra una vez la tarjeta o cuenta bancaria guardada del donante por el monto de la ofrenda.

- Si el cobro se completa, el estado de la ofrenda cambia a **Complete**, sale de esta lista y cuenta en los totales y estados de cuenta como cualquier otra ofrenda.
- Si el cobro vuelve a ser rechazado, la fila permanece y aparece un mensaje en la parte superior de la página: "The retry was declined.  Ask the donor to update their payment method." (o el propio error de la pasarela).

Solo las ofrendas cuyo estado sigue siendo **Failed** pueden reintentarse, y solo a través de una pasarela que lo admita. No puede cambiar el monto ni el método de pago desde esta página; la ofrenda recurrente del donante se edita desde su registro de persona, en **Recurring**.

## Lo que recibe el donante {#what-the-donor-receives}

B1 envía automáticamente un correo al donante, usando la dirección de correo de su registro de persona, así que normalmente no necesita dar seguimiento usted mismo al primer fallo:

| Cuándo | Correo |
|------|-------|
| El día en que falla el cobro | "We couldn't process your recurring gift" |
| 3 días después, si sigue sin pagarse | "Your recurring gift still hasn't gone through" |
| 7 días después, si sigue sin pagarse | "Last reminder about your recurring gift" |

Cada correo tiene el asunto "Your Recurring Donation Needs Attention", menciona el monto y la fecha del intento, indica que el banco o el emisor de la tarjeta rechazó el pago, y tiene un enlace **Update your payment method** que abre la página **Giving** del donante en su sitio B1.church. Cada recordatorio se envía solo una vez por ofrenda fallida. Los donantes sin correo electrónico registrado no reciben nada, así que revise el **Gateway Message** y comuníquese con ellos de otra forma.

Si Stripe se rinde después de sus propios reintentos y cancela la ofrenda recurrente, el donante recibe un correo más, "Your Recurring Donation Was Canceled", que explica que no se realizarán más cobros y lo invita a configurar la ofrenda de nuevo. Una ofrenda recurrente que usted o el donante cancelen a propósito no envía ningún correo.

:::tip
El [disparador de flujo de trabajo](../serving/workflows.md#triggers) **Recurring gift · Created** puede agregar a un donante a un tablero de seguimiento cuando configura un nuevo programa, lo cual es un buen lugar para confirmar que una ofrenda cancelada tras fallos repetidos ha sido reemplazada.
:::

## Eventos fallidos de la pasarela en la página de lotes {#failed-gateway-events-on-the-batches-page}

Aparte de las ofrendas fallidas, B1 guarda un registro de eventos problemáticos reportados por su pasarela de pago. Cuando hay alguno, aparece un botón **Failed events (2)** en la parte superior de **Donations > Batches**; el número cuenta los eventos que aún no están marcados como resueltos. Haga clic en él para mostrar u ocultar el panel **Failed Donations** debajo de la lista de lotes.

Cada evento muestra el tipo de evento y la fecha, la **Person** a la que concierne (enlazada si puede ver personas), el nombre del **Event** (enlazado al evento en el panel de su pasarela cuando el proveedor lo admite) y el **Message** de la pasarela. Una vez atendido un evento, haga clic en **Mark as Resolved**; la entrada cambia de rojo a texto normal y sale del conteo. Haga clic en **Mark as Unresolved** para reabrirlo. Guardar este cambio requiere **Edit Donations**.

## Ofrendas pendientes

Las ofrendas por transferencia bancaria (ACH) tardan unos días en liquidarse. Mientras Stripe espera, la ofrenda aparece en su lote con una insignia **Pending** y su monto en naranja; ya está incluida en el total del lote. Cuando el pago se liquida, pasa a **Complete** sin ninguna acción de su parte. Si el banco la rechaza, se convierte en una ofrenda fallida y aparece en esta página.

## Artículos relacionados

- [Configuración de donaciones en línea](online-giving-setup.md) -- conectar Stripe o Kingdom Funding y configurar el webhook
- [Donaciones en el registro de una persona](person-giving.md) -- cambiar la ofrenda recurrente o los métodos de pago de un donante
- [Lotes de donaciones](batches.md) -- donde se encuentra el panel **Failed events**
- [Registrar donaciones](recording-donations.md#gift-statuses) -- qué significan **Pending**, **Refunded** y **Failed** en una ofrenda

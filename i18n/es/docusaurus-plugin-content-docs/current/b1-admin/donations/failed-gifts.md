---
title: "Donaciones recurrentes fallidas"
description: "Encuentre las donaciones recurrentes que la pasarela de pago no pudo cobrar en B1 Admin, vuelva a intentar el cobro, dé seguimiento a los correos de recordatorio que reciben los donantes y limpie los eventos fallidos de la pasarela."
---

# Donaciones recurrentes fallidas

<div class="article-intro">

Cuando no se puede cobrar la donación programada de un donante (una tarjeta vencida, un pago rechazado, una cuenta sin fondos), B1 la registra como donación fallida en lugar de descartarla en silencio. La página **Donaciones fallidas** reúne estas donaciones en un solo lugar para que pueda volver a intentar el cobro o dar seguimiento al donante, y B1 envía un correo al donante en su nombre mientras la donación siga sin pagar.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Ver donaciones** para abrir **Donaciones fallidas**, y **Editar donaciones** para usar **Reintentar**
- Stripe informa los cobros fallidos mediante webhooks. Si su iglesia conectó Stripe antes de que existiera esta función, abra **Configuración**, haga clic en editar en **Donaciones en línea** y haga clic en **Guardar** una vez para actualizar el webhook (consulte [Configuración de donaciones en línea](online-giving-setup.md#failed-recurring-gifts))

</div>

## Cómo llega una donación a esta lista {#how-a-gift-ends-up-here}

Cada vez que Stripe intenta cobrar una donación recurrente y el pago falla, se lo informa a B1, y B1 guarda una donación con el estado **Fallida** para ese intento. Las donaciones fallidas se excluyen de los totales de lotes, del panel de Resumen, de los totales por fondo, del progreso de las campañas y de los estados de donación, de modo que sus informes solo cuentan el dinero que llegó. Solo Stripe informa a B1 de los cobros recurrentes fallidos; las donaciones únicas rechazadas al pagar no generan ningún registro.

## La página de Donaciones fallidas {#the-failed-gifts-page}

Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), despliegue **Donaciones** y haga clic en **Donaciones fallidas** (o vaya a **/donations/failed**). La página se titula **Donaciones recurrentes fallidas** y su subtítulo resume la lista: «3 fallidas · $275 en riesgo». El monto se convierte a la moneda de su iglesia si las donaciones se hicieron en otra moneda.

Cada fila muestra:

- **Persona**: el donante, enlazado a su registro si puede ver personas, o **Anónimo**
- **Monto**: en la moneda en que se intentó la donación
- **Fecha**: la fecha del intento fallido
- **Mensaje de la pasarela**: el motivo que dio la pasarela, como el mensaje de rechazo del emisor de la tarjeta. Los mensajes largos se acortan; pase el cursor para leer el texto completo
- **Reintentar**: un botón para quienes tienen **Editar donaciones**, que aparece cuando su pasarela puede reintentar el cobro (Stripe)

Cuando no hay nada pendiente, la página dice «No hay donaciones recurrentes fallidas.».

## Reintentar un cobro {#retrying-a-charge}

Una vez que el donante haya resuelto el problema (actualizó su tarjeta en B1.church, o usted añadió un nuevo método de pago para él; consulte [Administrar los métodos de pago de un donante](person-giving.md#managing-a-donors-payment-methods)), haga clic en **Reintentar** en la fila. B1 pide a Stripe que cobre de nuevo la factura abierta.

- Si el cobro se aprueba, el estado de la donación cambia a **Completada**, sale de esta lista y se cuenta en los totales y los estados como cualquier otra donación.
- Si el cobro vuelve a ser rechazado, la fila permanece y aparece un mensaje en la parte superior de la página: «El reintento fue rechazado. Pida al donante que actualice su método de pago.» (o el propio error de la pasarela).

Solo se pueden reintentar las donaciones cuyo estado sigue siendo **Fallida**, y solo mediante una pasarela que lo admita. Desde esta página no puede cambiar el monto ni el método de pago; la donación recurrente del donante se edita desde su registro de persona, en **Recurrente**.

## Lo que recibe el donante {#what-the-donor-receives}

B1 envía automáticamente un correo al donante, usando la dirección de correo de su registro de persona, así que normalmente no necesita dar seguimiento usted mismo al primer fallo:

| Cuándo | Correo |
|------|-------|
| El día en que falla el cobro | «No pudimos procesar su donación recurrente» |
| 3 días después, si sigue sin pagarse | «Su donación recurrente todavía no se ha completado» |
| 7 días después, si sigue sin pagarse | «Último recordatorio sobre su donación recurrente» |

Cada correo tiene el asunto «Su donación recurrente necesita atención», indica el monto y la fecha del intento, dice que el banco o el emisor de la tarjeta rechazó el pago y tiene un enlace **Actualizar su método de pago** que abre la página **Donaciones** de su sitio de B1.church. Cada recordatorio se envía solo una vez por donación fallida. Los donantes sin correo electrónico registrado no reciben nada, así que revise el **Mensaje de la pasarela** y comuníquese con ellos de otra forma.

Si Stripe se rinde después de sus propios reintentos y cancela la donación recurrente, el donante recibe un correo más, «Su donación recurrente fue cancelada», que explica que no se harán más cobros e invita a configurarla de nuevo. Una donación recurrente que usted o el donante cancelen a propósito no envía ningún correo.

:::tip
El [disparador de flujo de trabajo](../serving/workflows.md#triggers) **Donación recurrente · Creada** puede añadir a un donante a un tablero de seguimiento cuando configura una nueva programación, lo que es una buena forma de confirmar que una donación cancelada después de repetidos fallos ha sido reemplazada.
:::

## Eventos fallidos de la pasarela en la página de Lotes {#failed-gateway-events-on-the-batches-page}

Aparte de las donaciones fallidas, B1 guarda un registro de eventos con problemas que informa su pasarela de pago. Cuando hay alguno, aparece un botón **Eventos fallidos (2)** en la parte superior de **Donaciones > Lotes**; el número cuenta los eventos que todavía no están marcados como resueltos. Haga clic en él para mostrar u ocultar el panel **Donaciones fallidas** debajo de la lista de lotes.

Cada evento muestra el tipo de evento y la fecha, la **Persona** a la que se refiere (enlazada si puede ver personas), el nombre del **Evento** (enlazado al evento en el panel de su pasarela cuando el proveedor lo admite) y el **Mensaje** de la pasarela. Una vez atendido un evento, haga clic en **Marcar como resuelto**; la entrada pasa de rojo a texto normal y sale del conteo. Haga clic en **Marcar como no resuelto** para reabrirlo. Guardar este cambio requiere **Editar donaciones**.

## Donaciones pendientes {#pending-gifts}

Las donaciones por banco (ACH) tardan unos días en liquidarse. Mientras Stripe espera, la donación aparece en su lote con una insignia **Pendiente** y su monto en naranja; ya se cuenta en el total del lote. Cuando el pago se liquida, pasa a **Completada** sin que usted haga nada. Si el banco la rechaza, se convierte en una donación fallida y aparece en esta página.

## Artículos relacionados {#related-articles}

- [Configuración de donaciones en línea](online-giving-setup.md): conexión de Stripe y actualización de su webhook
- [Donaciones en el registro de una persona](person-giving.md): cambie la donación recurrente o los métodos de pago de un donante
- [Lotes de donaciones](batches.md): donde se encuentra el panel **Eventos fallidos**
- [Registrar donaciones](recording-donations.md#gift-statuses): qué significan **Pendiente**, **Reembolsada** y **Fallida** en una donación

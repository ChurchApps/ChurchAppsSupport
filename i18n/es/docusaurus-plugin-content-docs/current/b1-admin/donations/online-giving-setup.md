---
title: "Configuración de donaciones en línea"
description: "Conecte Stripe, Kingdom Funding, Paystack o PawaPay a B1 Admin para que los miembros puedan dar en línea a través de su sitio B1.church y las ofrendas se sincronicen con sus registros."
---

# Configuración de donaciones en línea

<div class="article-intro">

B1 Admin se integra con **Stripe**, **Kingdom Funding**, **Paystack** (para iglesias en África) y **PawaPay** (dinero móvil en África) para que sus miembros puedan dar en línea a través de su sitio B1.church. Una vez configurado, las donaciones en línea aparecen automáticamente en sus registros de donaciones junto con las ofrendas ingresadas manualmente, manteniendo todo en un mismo sistema.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure sus [fondos de donación](funds.md) para que los donantes puedan designar sus ofrendas
- Cree una cuenta de Stripe en [stripe.com](https://stripe.com) y actívela (sáquela del modo de prueba)
- Tenga a mano sus credenciales de inicio de sesión de B1 Admin

</div>

## Configurar Stripe

1. Cree una cuenta en [stripe.com](https://stripe.com) si todavía no tiene una. Asegúrese de **activar su cuenta** y sacarla del modo de prueba.
2. En Stripe, vaya a **Developers > API Keys**.
3. Copie su **Publishable Key**.
4. Inicie sesión en [B1 Admin](https://admin.b1.church/).
5. Vaya a **Settings** y abra la sección **Giving**.
6. Haga clic en **Edit** en la sección **Giving**.
7. Configure el **Provider** como **Stripe**.
8. Pegue su Publishable Key en el campo **Public Key**.
9. Regrese a Stripe y muestre su **Secret Key** (solo puede verla una vez, así que guarde una copia de respaldo).
10. Pegue la Secret Key en el campo **Secret Key** y haga clic en **Save**.

:::warning
Su Secret Key de Stripe solo se muestra una vez. Cópiela en un lugar seguro antes de salir del panel de Stripe. Si la pierde, tendrá que generar una clave nueva.
:::

:::info
Todas las personas que pueden editar la configuración de su iglesia reciben un correo cuando se configuran los donativos en línea o cambia su cuenta. Vea [Correo cuando cambia la configuración de donaciones](giving-settings.md#change-alerts).
:::

## Elegir su moneda {#choosing-your-currency}

Después de seleccionar Stripe como proveedor, aparece un menú desplegable **Currency** junto a sus claves de API. Elija la moneda que coincida con la moneda de liquidación de su cuenta de Stripe para que las donaciones se cobren correctamente.

Si todavía no ha guardado una moneda, el menú desplegable empieza con la moneda del país de su iglesia indicado al registrarse, en lugar de dólares estadounidenses. Verifique que coincida con su cuenta de Stripe antes de guardar.

Si su iglesia no acepta donaciones en línea, deje **Provider** en **None** y aun así elija una **Currency** -- la lista incluye entonces todas las monedas, con la nota "The currency your church records gifts in." Las ofrendas que ingrese a mano en lotes se registran en esa moneda, y los totales de donaciones se muestran en ella.

Las monedas admitidas incluyen USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL y PHP. Puede confirmar o cambiar la moneda predeterminada de su cuenta en el [Panel de Stripe](https://dashboard.stripe.com/settings/currencies).

:::info
La moneda que seleccione aquí se usa para donaciones únicas, suscripciones recurrentes, cálculos de comisiones e informes de donaciones. Si cambia de moneda más adelante, solo las nuevas donaciones y suscripciones usarán la nueva moneda; las ofrendas recurrentes existentes continúan en la moneda con la que se crearon.
:::

:::warning
Asegúrese de que su cuenta de Stripe esté configurada para aceptar la moneda que elija. Si su cuenta de Stripe no admite la moneda seleccionada, las donaciones fallarán al pagar.
:::

## Apple Pay y Google Pay

Las iglesias que usan Stripe reciben automáticamente los botones de Apple Pay y Google Pay en la página pública de donaciones. Los botones aparecen encima de los campos de tarjeta para las ofrendas únicas, una vez que el donante ha elegido un fondo y un monto, y solo cuando el navegador o el dispositivo del donante tiene configurada una billetera. Las ofrendas recurrentes siguen usando los campos de tarjeta o de cuenta bancaria.

Google Pay no requiere configuración. Apple Pay requiere que el dominio de su página de donaciones esté registrado en Stripe; B1 lo registra la primera vez que se carga la página de donaciones en su dominio. Si el botón de Apple Pay no aparece en un iPhone, revise **Settings > Payment method domains** en su Panel de Stripe y confirme que su dominio `yoursubdomain.b1.church` (o el personalizado) aparece en la lista y está verificado.

## Donaciones anónimas

Los donantes en la página pública de donaciones pueden marcar **Give anonymously**. Una ofrenda anónima se registra sin donante asociado, igualmente va al fondo que eligió el donante y aparece como **Anonymous** en sus lotes e informes. El correo electrónico del donante sigue siendo obligatorio para enviar el recibo, pero no se crea ningún registro de persona. Las ofrendas anónimas son solo únicas y no aparecen en ningún estado de cuenta de donaciones.

## Ofrendas recurrentes fallidas {#failed-recurring-gifts}

Cuando una ofrenda recurrente en Stripe o Kingdom Funding falla (por ejemplo, una tarjeta vencida o rechazada), el cargo fallido aparece en **Donations > Failed Gifts** con el donante, el monto, la fecha y el motivo que dio la pasarela de pago. Haga clic en **Retry** para intentar el cobro de nuevo una vez que el donante haya actualizado su método de pago.

B1 también envía un correo al donante cuando el cobro falla, y de nuevo tres y siete días después si aún no se ha completado, con un enlace para actualizar su método de pago en B1.church. Vea [Ofrendas fallidas](failed-gifts.md) para la página, los correos y el panel **Failed events** de la página de lotes.

:::info
Si su iglesia configuró Stripe antes de que existiera esta función, abra **Settings** > **Giving**, haga clic en editar y haga clic en **Save** una vez. Esto actualiza el webhook de Stripe para que los cobros fallidos se informen a B1. En Kingdom Funding, verifique que el webhook en el panel de control de Kingdom Funding envíe también las transacciones fallidas, no solo las exitosas.
:::

## Disputas de tarjetas perdidas (Stripe)

Si un donante disputa una donación con tarjeta ante su banco y Stripe informa que la iglesia **perdió** la disputa, B1 marca la ofrenda como **Refunded**, igual que un reembolso. Entonces sale de los estados de cuenta de donaciones, los totales y los informes. Las disputas que la iglesia gana, o que se cierran de cualquier otra forma, dejan la ofrenda como estaba.

:::info
Si su iglesia configuró Stripe antes de noviembre de 2026, abra **Settings** > **Giving**, haga clic en editar y haga clic en **Save** una vez. Esto actualiza el webhook de Stripe para que B1 se entere cuando se cierra una disputa.
:::

## Métodos de pago usados por una ofrenda recurrente

No se puede eliminar una tarjeta o cuenta bancaria guardada mientras una de las ofrendas recurrentes activas del donante se cobre con ella. Al intentarlo se muestra: "This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one." Esto se aplica tanto al personal que administra los métodos de pago de un donante como a los miembros. Edite la ofrenda recurrente para usar otro método primero, o cancélela, y luego elimine el método anterior.

Esta verificación funciona para Stripe, Kingdom Funding y Paystack. Para PayPal, B1 no puede saber qué método usa una ofrenda recurrente, así que la eliminación se realiza como antes.

## Agregar una página de donaciones a su sitio B1.church

1. Vaya a [b1.church](https://b1.church/) e inicie sesión.
2. Haga clic en el icono **Settings**.
3. Haga clic en **Add Tab**.
4. Elija **Donation** como tipo.
5. Escriba un nombre para la pestaña (por ejemplo, "Give") y haga clic en **Save**.
6. Opcionalmente, cambie el icono de la pestaña: escriba "Giv" en la búsqueda de iconos para encontrar un icono relacionado con las ofrendas.

Su página de donaciones ya está activa. Los miembros pueden visitarla en `yoursubdomain.b1.church/donate`.

## Compartir su enlace de donaciones {#sharing-your-giving-link}

Para encontrar la URL de donaciones, vaya a **B1 Admin** y haga clic en el icono **Settings** para ver su subdominio. Su enlace de donaciones tiene este formato:

`https://yoursubdomain.b1.church/donate`

Comparta este enlace en su sitio web, en correos electrónicos o en su boletín para que los miembros sepan dónde dar en línea. Para incluir el formulario de donaciones en un sitio web que usted aloja fuera de B1, vea [Incrustar B1 en su propio sitio web](../website/embedding.md).

También puede hacer clic en **Giving Page Link** en la parte superior de **Donations > Funds** para copiar este enlace o descargarlo como código QR (**Download PNG**).

### Enlaces con un fondo y un monto preestablecidos {#links-with-a-preset-fund-and-amount}

Para enviar a los donantes directamente a un fondo específico, vaya a **Donations > Funds** y haga clic en **Giving Link** en el fondo. Opcionalmente, escriba un monto y luego copie el enlace. El cuadro también muestra un código QR para el mismo enlace; haga clic en **Download PNG** para guardarlo para un boletín, una diapositiva o un cartel. Cuando un donante abre el enlace o escanea el código, el fondo y el monto ya están seleccionados en la página de donaciones. El enlace tiene este formato:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

Los mismos parámetros funcionan en el elemento **Donate Link** del creador de sitios web.

### Enlaces que empiezan con una ofrenda recurrente {#links-that-start-on-a-recurring-gift}

Los cuadros **Giving Link** y **Giving Page Link** tienen una casilla **Start as a recurring gift**. Si la marca, el enlace (y su código QR) añade `recurring=1`, por ejemplo:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

El formulario de donación se abre entonces con **Recurring** seleccionado en lugar de una ofrenda única. Los donantes siguen viendo ambas opciones y pueden cambiar a una ofrenda única antes de dar. Use esto para un botón de "Dar mensualmente" o un código QR en una tarjeta de compromiso.

:::info
Los miembros que ya han iniciado sesión son enviados de `/donate` a su propia página de **Giving**. El fondo, el monto y la opción recurrente del enlace se mantienen, y el formulario de donación se abre listo para completarse.
:::

Si un fondo tiene una **Description** (configurada en la página [Funds](funds.md#fund-descriptions-on-the-giving-form)), esta se muestra debajo del fondo cuando un donante abre el enlace de ese fondo.

## Notificaciones de donación

Stripe envía un correo electrónico de notificación cada vez que se recibe una donación. Para cambiar la dirección de correo de las notificaciones, vaya al panel de Stripe, haga clic en su perfil en la esquina superior derecha, elija **Profile** y actualice su correo electrónico.

## Correos a donantes {#donor-emails}

B1 envía sus propios correos al donante, desde el nombre de su iglesia y con su **Light Background Logo** en la parte superior, así que no necesita un proceso aparte de recibos para las ofrendas en línea:

- **Thank You For Donating** -- Se envía a la dirección de correo de la ofrenda en cuanto una ofrenda única se completa o una ofrenda recurrente se configura. Enumera cada **Fund** y **Amount**; cuando el donante cubrió la comisión de procesamiento, agrega una línea **Transaction Fee** y el **Total**. En el caso de una ofrenda recurrente, también muestra el **Interval** y la fecha de inicio, y tiene un enlace "Modify your subscription here!" a la página de **Giving** del donante en B1.church. Los donantes anónimos también lo reciben, ya que igualmente ingresan un correo.
- **Your Recurring Donation Needs Attention** y **Your Recurring Donation Was Canceled** -- Se envían cuando un cobro recurrente falla y si Stripe finalmente cancela el programa. Vea [Ofrendas fallidas](failed-gifts.md#what-the-donor-receives).

Las ofrendas que registre a mano en un lote no envían correo; imprima un [recibo](recording-donations.md#printing-a-receipt-for-one-gift) para esas si el donante lo desea. Para agradecer a los donantes con sus propias palabras, use un [flujo de trabajo](../serving/workflows.md#triggers) de **Donación · Creada** con una plantilla de correo.

## Opciones de comisión de procesamiento

Los donantes siempre ven en el formulario de donación una casilla para cubrir la comisión de procesamiento, para que su iglesia reciba el monto completo: "I'll generously add ... to cover the transaction fees so you can keep 100% of my donation." Para que cubrir la comisión sea *obligatorio* en lugar de opcional, vaya a **Settings > Giving**, haga clic en editar y active el interruptor **Transaction Fee** junto a sus claves (su texto de ayuda dice "Automatically forces users to cover the transaction fees"). El formulario mostrará entonces "Transaction fees of ... are applied." y la comisión siempre se añade al total.

Las tarifas usadas para calcular la comisión están en **Fees & statements**: **Flat Rate [ Credit Card ]** y **Transaction Fee [ Credit Card ]** para tarjetas; para regalos bancarios (ACH) de Stripe en dólares estadounidenses, **Flat Rate [ ACH ]** (un porcentaje) y **Hard limit [ ACH ]**; y para regalos bancarios de Kingdom Funding, **Flat Rate [ Kingdom Funding ACH ]** y **Transaction Fee [ Kingdom Funding ACH ]** (vacíos, los regalos bancarios usan las tarifas de tarjeta). Empiezan con las tarifas estándar de su proveedor; cámbielas si sus tarifas negociadas son diferentes y luego haga clic en **Save**. Cada campo se describe en la [Referencia de configuración de donaciones](giving-settings.md#processing-fee-rates).

:::tip
Después de la configuración, haga una pequeña donación de prueba para confirmar que todo funciona antes de anunciar las donaciones en línea a su congregación.
:::

## Configurar Kingdom Funding

Kingdom Funding es un procesador de pagos cristiano que admite tarjetas de crédito y débito, y transferencias bancarias ACH. Si su iglesia está inscrita en Kingdom Funding, puede conectarlo como su pasarela de donaciones.

:::info
La integración con Kingdom Funding está actualmente en beta. Comuníquese con su representante de cuenta de B1 para habilitarla en su iglesia.
:::

1. Regístrese o inicie sesión en [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Obtenga su **Tokenization Key** y su **Source Key** desde el panel de Kingdom Funding.
3. En B1 Admin, vaya a **Settings**, abra la sección **Giving** y haga clic en editar.
4. Configure el **Provider** como **Kingdom Funding**.
5. Pegue las claves en los campos **Tokenization Key** y **Source Key**.
6. Escriba la **Webhook Key** (el secreto de firma del webhook desde el panel de control de Kingdom Funding), y copie la URL del webhook que se muestra debajo del proveedor en su configuración de Kingdom Funding para que Kingdom Funding pueda notificar a B1 las transacciones completadas. Active los eventos de transacciones exitosas y fallidas, para que las ofrendas recurrentes rechazadas aparezcan en [Failed Gifts](failed-gifts.md).
7. Haga clic en **Save**.

Una vez conectado, los miembros verán un interruptor de tarjeta/cuenta bancaria en la página de donaciones y podrán dar con tarjeta de crédito o por ACH. Los regalos bancarios pueden tener una comisión de procesamiento distinta a la de los regalos con tarjeta; consulte [Tarifas de banco (ACH) de Kingdom Funding](giving-settings.md#kingdom-funding-ach-fees). Si alguna vez una ofrenda aparece en Kingdom Funding pero no en B1, use [Import Missing Gifts](stripe-import.md) para incorporarla.

## Botones de PayPal y Venmo

PayPal ya no se ofrece en la lista **Provider** para nuevas configuraciones. Las iglesias que ya están conectadas a **PayPal** reciben los botones **PayPal** y **Venmo** encima de los campos de tarjeta en la página de donaciones para las ofrendas únicas. Los donantes que hagan clic en uno completan el pago en una ventana de PayPal, y la ofrenda se registra como cualquier otra donación en línea. Venmo aparece solo para donantes en Estados Unidos en dispositivos que PayPal considera elegibles. Las ofrendas recurrentes siguen usando los campos de tarjeta.

## Configurar Paystack (África)

Stripe no abre cuentas para iglesias en Ghana, Nigeria, Kenia, Sudáfrica o Costa de Marfil. [Paystack](https://paystack.com) sí lo hace, y acepta tarjetas locales, **dinero móvil** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), transferencias bancarias y USSD. Los donantes pagan en su moneda local (GHS, NGN, KES, ZAR, XOF).

1. Regístrese en [paystack.com](https://paystack.com) con el certificado de registro comercial de su iglesia y una cuenta bancaria local, y complete la revisión de activación (go-live) de Paystack.
2. En el panel de Paystack, abra **Settings → API Keys & Webhooks** y copie la **Public Key** y la **Secret Key** (use las claves reales, no las de prueba).
3. En B1 Admin, vaya a **Settings**, abra la sección **Giving** y haga clic en editar.
4. Configure el **Provider** como **Paystack**, pegue la Public Key y la Secret Key, y elija su **Currency**.
5. Copie la **webhook URL** que se muestra debajo del proveedor, vuelva al panel de Paystack (**Settings → API Keys & Webhooks**) y péguela en el campo **Webhook URL**. Así es como se registran las ofrendas recurrentes y los pagos con dinero móvil.
6. Guarde.

Los donantes completan su pago en una ventana segura de Paystack y pueden elegir tarjeta, dinero móvil o transferencia bancaria allí. Notas:

- **Las ofrendas recurrentes** requieren tarjeta; el dinero móvil no puede volver a cobrarse automáticamente, así que Paystack solo permite ofrendas únicas con dinero móvil.
- Las ofrendas recurrentes de Paystack pueden cancelarse desde B1, pero no pausarse ni editarse; para cambiar el monto, cancele una y cree otra nueva.
- Las tarifas de **Processing Fee** predeterminadas reflejan las tarifas de Paystack para tarjetas locales en su moneda; edítelas si sus tarifas negociadas son diferentes.

## Configurar PawaPay (dinero móvil) {#pawapay}

[PawaPay](https://pawapay.io) acepta **dinero móvil** en unos 20 países africanos a través de una sola cuenta, incluidos M-Pesa, MTN MoMo, Airtel Money, Orange Money y Wave. Los donantes ingresan su número de teléfono en su página de donaciones y aprueban la ofrenda con el PIN de su dinero móvil. No se necesita tarjeta ni cuenta bancaria. Las redes que puede usar dependen de lo que PawaPay haya activado para su cuenta.

1. Cree una cuenta en [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Comenzará en su panel de pruebas (el sandbox); el panel en vivo se abre cuando PawaPay haya aprobado a su iglesia.
2. En B1 Admin, vaya a **Settings**, abra la sección **Giving** y haga clic en editar. Establezca el **Provider** en **PawaPay** y copie la **webhook URL** que se muestra debajo.
3. En el panel de PawaPay, abra **System Configuration → Callback URLs** y pegue esa dirección en **deposits** y en **refunds**. PawaPay pide esto antes de permitirle crear un token.
4. Todavía en **System Configuration**, abra **API Tokens**, genere un token y cópielo. PawaPay lo muestra solo una vez.
5. De vuelta en B1 Admin, péguelo en **API Token**, establezca **Mode** para que coincida con el panel del que proviene (**Test (sandbox)** o **Live**) y elija su **Currency**.
6. Ingrese sus tarifas de PawaPay en **Fees & Statements** si desea que los donantes puedan cubrir la comisión.
7. Guarde. B1 verifica el token con PawaPay y le indica si no es aceptado, o si su cuenta no puede recibir la moneda que eligió.

Notas:

- **Para pasar a producción** necesita un nuevo token del panel en vivo, con las URL de callback configuradas también allí. Cambie **Mode** a **Live** y pegue el nuevo token.
- **Las ofrendas recurrentes no están disponibles**, porque cada pago con dinero móvil debe aprobarse en el teléfono del donante.
- **Una moneda a la vez.** Los donantes ven las redes que aceptan la moneda que eligió.
- Algunas redes solo aceptan montos enteros, y cada una tiene su pago mínimo y máximo. El formulario de donaciones se lo indica al donante.
- Mantenga desactivada la opción **only accept signed requests** en PawaPay. B1 no firma sus solicitudes y se negará a guardar si está activada.
- Los **reembolsos** iniciados en B1 pueden tardar un poco. Si PawaPay todavía está devolviendo el dinero, la ofrenda cambia a **Refunded** cuando PawaPay lo confirma.

## Próximos pasos

- Consulte cualquier campo de **Settings > Giving** en la [Referencia de configuración de donaciones](giving-settings.md)
- Use [Import Missing Gifts](stripe-import.md) para traer a B1 Admin las transacciones de Stripe o Kingdom Funding si no se sincronizan automáticamente
- Revise sus [Informes de donaciones](donation-reports.md) para verificar que las donaciones en línea aparecen correctamente
- Genere [Estados de cuenta de donaciones](giving-statements.md) que incluyan donaciones en línea y no en línea

---
title: "Hacer donaciones en el portal de miembros de B1.church"
sidebar_label: "Hacer una donación"
description: "Haz una donación única o recurrente a tu iglesia a través de B1.church, con o sin cuenta, y revisa tu historial de donaciones después."
---

# Hacer una donación

<div class="article-intro">

Hay dos formas de hacer una donación a través del sitio de B1.church de tu iglesia: la página pública de donaciones (no requiere inicio de sesión) y la página de donaciones para miembros (requiere inicio de sesión). Ambas usan un formulario de donación seguro del proveedor de pagos de tu iglesia (la mayoría de las iglesias usa Stripe).

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Para donaciones públicas, no necesitas una cuenta; solo visita la página de **Donar** de tu iglesia.
- Para donaciones de miembros con seguimiento del historial y métodos de pago guardados, [inicia sesión](../getting-started/logging-in.md) en tu cuenta primero.

</div>

## Página pública de donaciones (no requiere inicio de sesión) {#public-donation-page-no-login-required}

Cualquier persona puede hacer una donación sin crear una cuenta:

1. Ve a la página de **Donar** de tu iglesia.
2. El formulario de donación se muestra en el lado izquierdo de la página. Si tu iglesia usa Stripe, primero elige cómo pagarás: **Tarjeta de crédito/débito** o **Cuenta bancaria (ACH)** (**Cuenta bancaria (PAD)** para iglesias canadienses). Luego elige **Hacer una donación** para una ofrenda única o **Hacer una donación recurrente** para dar según un calendario, eligiendo la **Frecuencia** (**Semanal**, **Quincenal**, **Mensual**, **Trimestral** o **Anual**) y la **Fecha de inicio**. Las donaciones con cuenta bancaria son solo únicas, así que esos botones desaparecen cuando eliges una cuenta bancaria.
3. Ingresa tu **Nombre**, **Apellido** y **Correo electrónico**, y completa la verificación **No soy un robot**. Para una donación con tarjeta, ingresa los datos de tu tarjeta; para una cuenta bancaria, iniciarás sesión en tu banco a través de Stripe para conectarla ("Iniciará sesión en su banco para autorizar la conexión. Tus credenciales nunca se comparten.").
4. En **Fondos**, ingresa un **Monto** y elige el **Fondo**. Si tu iglesia agregó una descripción para el fondo, aparece debajo. Haz clic en **Agregar más** para dividir tu donación entre varios fondos, y en el icono rojo de quitar para retirar un fondo.
5. Opcionalmente, agrega una **Nota (opcional)**. Si tu iglesia permite que los donantes cubran los costos de procesamiento, marca "Agregaré generosamente" la comisión "para cubrir las comisiones de la transacción y que pueda conservar el 100% de mi donación." El **Monto total de la donación** se actualiza debajo. Algunas iglesias agregan la comisión automáticamente y muestran "Las comisiones de transacción de" el monto "se aplican".
6. Haz clic en **Donar** para completar tu donación. Un mensaje verde de "¡Gracias por tu donación!" reemplaza el formulario.

Para una donación única con tarjeta de al menos $0.50, puede aparecer un botón de **Apple Pay** o **Google Pay** encima de los campos de tarjeta cuando tu dispositivo lo admite, seguido de **O paga con** y los campos habituales.

Para dar sin que tu nombre aparezca en la donación, marca **Dar de forma anónima (solo donaciones únicas)**. Los campos de nombre y la opción recurrente desaparecen.

En el lado derecho de la página, en **Administrar donaciones**, verás un enlace a **Instrucciones para pago por ACH** si prefieres dar por transferencia bancaria. También hay un botón **Iniciar sesión** (y un enlace **Iniciar sesión para administrar donaciones existentes** debajo del formulario) si quieres iniciar sesión para acceder a funciones adicionales, como el historial de donaciones.

La pantalla **Donaciones** del portal de miembros (`/mobile/donate`) muestra el mismo formulario cuando no has iniciado sesión, con el encabezado "Apoya" a tu iglesia y, debajo, "¿Ya tienes una cuenta? **Inicia sesión para administrar donaciones recurrentes y ver el historial.**" Si tu iglesia todavía no ha conectado ningún proveedor de pagos, los visitantes sin sesión ven "Las donaciones aún no están configuradas para esta iglesia" en su lugar.

:::tip
Si ya has iniciado sesión cuando visitas la página pública de donaciones, se te redirigirá automáticamente a la página de donaciones para miembros, donde tienes acceso a tu historial completo de donaciones y a tus métodos de pago guardados. Si seguiste un enlace de donación, el formulario se abre de inmediato, con **Recurrente** preseleccionado cuando el enlace lo pidió.
:::

## Enlaces de donación y códigos QR {#giving-links-and-qr-codes}

Tu iglesia puede compartir un enlace o un código QR que abre la página de donaciones con un fondo y un monto ya elegidos, o con **Recurrente** ya seleccionado para una campaña de "dar mensualmente". Cuando el enlace establece el fondo, los demás fondos quedan bloqueados y **Agregar más** se oculta; cuando establece el monto, el campo **Monto** también queda bloqueado -- así das exactamente lo que pidió la campaña. Aún puedes cambiar entre una donación única y una recurrente. Los miembros con sesión iniciada llegan al formulario de donación con la opción recurrente trasladada; el fondo y el monto del enlace se aplican solo al formulario de invitados.

## Página de donaciones para miembros (con sesión iniciada) {#member-donation-page-logged-in}

Cuando has iniciado sesión, la página **Donaciones** del portal de miembros muestra un botón **Dar** y un botón **Imprimir estado de cuenta** en la parte superior, seguidos de estas secciones:

- **Este año** (con el año actual como título) -- Tu total de donaciones del año hasta la fecha y el número de donaciones, con un enlace **Todo el historial**. Consulta [Historial de donaciones](./donation-history.md) para más detalles.
- **Recurrentes** -- Tus donaciones programadas, con un enlace **Administrar**.
- **Actividad reciente** -- Tus últimas tres donaciones, con un enlace **Repetir la última donación** que abre el formulario de donación.
- **Métodos de pago** -- Tus tarjetas y cuentas bancarias guardadas (cada una con su fecha de vencimiento, o el correo electrónico en el caso de una cuenta de PayPal), con un enlace **Administrar** para agregar una tarjeta o cuenta bancaria y editar o quitar las guardadas. "No hay métodos de pago guardados." hasta que agregues uno.
- Una tarjeta de progreso de campaña, si tu iglesia tiene una campaña activa -- consulta [Compromisos de campaña](#campaign-pledges) más abajo.

**Repetir la última donación** solo aparece cuando has dado al menos una vez, y el botón **Dar** solo cuando tu iglesia acepta donaciones en línea.

Para dar:

1. Abre la página de donaciones desde la pestaña **Donar** de tu iglesia, desde el botón **Dar** en la sección **Donaciones** de tu [panel de Inicio](../getting-started/navigating.md#home), o desde **Historial** en la sección **Donaciones** de tu [página Yo](../getting-started/me-page.md). En la página de Donaciones, toca **Dar** para abrir el formulario de donación.
2. **Hacer una donación** (única) está seleccionada cuando se abre el formulario; toca **Hacer una donación recurrente** para dar según un calendario en su lugar, y luego elige la **Fecha de inicio** y la **Frecuencia**. Tocar de nuevo la opción seleccionada pliega el formulario.
3. Elige tu método de pago. El menú **Método** muestra tus tarjetas y cuentas bancarias guardadas (por ejemplo, "Visa ****4242"). Si todavía no tienes ninguna, aparecen los campos de tarjeta bajo **Ingresar datos de la tarjeta** en su lugar: en Stripe, la tarjeta se guarda automáticamente en tu cuenta, así que aparecerá en el menú la próxima vez; para pagar desde una cuenta bancaria en Stripe, agrégala primero en **Métodos de pago** (consulta [Administrar métodos de pago](./donation-history.md#managing-payment-methods)). Las iglesias con Paystack o Kingdom Funding también ofrecen **Ingresar nueva tarjeta** en el menú, una casilla **Guardar esta tarjeta para futuras donaciones** y un botón **Usar un método de pago guardado en su lugar**.
4. En **Fondo**, elige el fondo al que quieres dar e ingresa el **Monto** (al menos $0.50); haz clic en **Agregar más** para dar a más de un fondo. Debajo aparece una breve descripción del fondo cuando tu iglesia la agregó. La lista muestra solo los fondos que tu iglesia ofrece a los donantes, aunque seas miembro del personal que puede ver otros fondos en B1 Admin. Agrega una **Nota (opcional)** si quieres, y marca la casilla para cubrir la comisión de la transacción cuando tu iglesia la ofrezca.
5. Haz clic en **Vista previa de la donación**. La **Vista previa de la donación** enumera tu nombre, el método de pago, el tipo de donación, la fecha (o la fecha de inicio y la frecuencia para una donación recurrente), tu nota, cada fondo y monto, la comisión de la transacción si la cubres, y el total. Haz clic en **Donar** para completarla, o en **Cancelar** para volver y cambiar algo. Para salir del formulario por completo, toca **Volver a Donaciones**.

Después de procesar tu donación, aparece "Gracias por tu donación." (o "Donación recurrente creada. Gracias por tu donación.") durante unos segundos, y tu donación se muestra en tu [historial de donaciones](./donation-history.md). Las iglesias con PayPal muestran aquí también botones de **PayPal** para donaciones únicas; después de aprobar en PayPal, elige **Donar** para terminar.

Si tu iglesia todavía no ha creado ningún fondo, el formulario dice "No se han configurado fondos de donación para esta iglesia. Por favor, comunícate con tu administrador."

:::info
Si las donaciones que has dado se registraron en más de una moneda, tu total del año hasta la fecha y el total del Historial se convierten a la moneda de tu iglesia, con una nota de **Convertido con los tipos de cambio actuales** debajo. Las donaciones individuales en tu historial siguen mostrando su moneda original.
:::

## Métodos de pago {#payment-methods}

Las donaciones se procesan de forma segura a través del proveedor de pagos que tu iglesia tiene conectado. Lo que puedes pagar depende de ese proveedor:

- **Stripe** -- tarjeta de crédito o débito (incluidos Apple Pay y Google Pay para donaciones únicas), o cuenta bancaria (ACH en EE. UU., débito preautorizado en Canadá).
- **Kingdom Funding** -- tarjeta de crédito o débito, o cuenta bancaria (ACH), que se elige con el selector **Tarjeta** / **Banco (ACH)**. Su iglesia puede establecer una comisión de procesamiento distinta para los pagos bancarios, así que la comisión que se le ofrece para cubrirla se actualiza cuando cambia entre **Tarjeta** y **Banco (ACH)**.
- **Paystack** (iglesias en África) -- tarjetas locales, dinero móvil y transferencia bancaria, en tu moneda local; el pago termina en una ventana segura de Paystack.
- **PawaPay** (dinero móvil en África) -- elija su **Mobile money network**, ingrese su **Mobile money phone number** y apruebe la ofrenda con su PIN en ese teléfono. Consulte [Dar con dinero móvil](#mobile-money).
- **PayPal y Venmo** -- las iglesias que ya tenían PayPal configurado muestran los botones **PayPal** y **Venmo** encima de los campos de tarjeta para donaciones únicas. Las donaciones recurrentes usan los campos de tarjeta.

Cuando has iniciado sesión, tus métodos de pago pueden guardarse para usarlos en el futuro, lo que hace más rápido dar la próxima vez.

### Dar con dinero móvil {#mobile-money}

Cuando su iglesia usa PawaPay, el formulario de donación pide una **Mobile money network** y un **Mobile money phone number** en lugar de una tarjeta:

1. Elija su red e ingrese su número como normalmente lo dice, con o sin el código de país.
2. Algunas redes necesitan primero un código de un solo uso. El formulario le indica qué marcar, y usted ingresa el código en **Code from your network**.
3. Haga clic en **Donate**. Aparece **Approve the payment**, y su teléfono le pide su PIN de dinero móvil. Con Wave, haga clic en **Open Wave** y apruébelo allí.
4. Mantenga la página abierta hasta que aparezca "Thank you for your donation."

Si hace clic en **Stop waiting** y aprueba el pago después, vuelva a presionar el botón de donar con los mismos datos. Se usa el pago que ya hizo, y no se le pide pagar dos veces. Las ofrendas con dinero móvil son solo de una vez.

:::info Dar con cuenta bancaria sin iniciar sesión
Si das como invitado (sin iniciar sesión) con una cuenta bancaria, la cuenta debe verificarse al instante iniciando sesión en tu banco. Si no se puede, verás "No se pudo verificar esta cuenta bancaria al instante. Dona con tarjeta, o inicia sesión y agrega la cuenta bancaria en tu perfil de donaciones." Las cuentas bancarias que necesitan unos días de verificación solo se pueden agregar después de iniciar sesión.
:::

:::warning
Si tu donación no se completa, revisa bien tus datos de pago e inténtalo de nuevo. Si el problema persiste, comunícate con la oficina de tu iglesia para recibir ayuda.
:::

## Compromisos de campaña {#campaign-pledges}

Cuando tu iglesia realiza una campaña de donaciones, aparece una tarjeta de campaña en la página de Donaciones (y en la página pública de donaciones). Muestra el nombre, las fechas y la descripción de la campaña, una barra de progreso con el porcentaje alcanzado, y "*monto* dado de una meta de *meta* • *monto* comprometido".

Si tu iglesia permite comprometerse, los miembros con sesión iniciada también ven un botón **Hacer un compromiso**:

1. Toca **Hacer un compromiso**. El diálogo explica "Compromete un monto que tienes la intención de dar para esta campaña."
2. Ingresa tu **Monto del compromiso** y toca **Guardar** (o **Cancelar**).

La tarjeta muestra entonces "Te comprometiste a" tu monto, cuánto has dado hasta ahora, y un estado -- **No iniciado**, **En progreso**, **Cumplido** o **Más allá del compromiso**. Toca **Actualizar compromiso** para cambiar el monto. Los compromisos son una declaración de intención; las donaciones al fondo de la campaña cuentan para ellos a medida que das.

## Próximos pasos {#next-steps}

- [Historial de donaciones](./donation-history.md) -- Consulta tus donaciones anteriores e imprime estados de cuenta

---
title: "Donaciones en el registro de una persona"
description: "Vea el historial completo de donaciones de un donante en B1 Admin, imprima su estado de cuenta, expórtelo y administre sus donaciones recurrentes y métodos de pago guardados desde su registro de persona."
---

# Donaciones en el registro de una persona

<div class="article-intro">

Cada registro de persona en B1 Admin tiene una sección de donaciones. Muestra lo que la persona (y su hogar) ha dado este año, se abre en un libro completo de cada donación registrada, y permite al personal imprimir un estado de cuenta, exportar el historial, dar en nombre del donante y administrar sus donaciones recurrentes y métodos de pago guardados -- todo sin salir del registro.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesita el permiso **Ver donaciones** para ver las donaciones en un registro de persona. **Registrar una donación** también necesita **Editar donaciones** (consulte [Quién puede ver qué](index.md#who-can-see-what))
- La donación en línea debe estar [configurada](online-giving-setup.md) para que las herramientas **Dar**, **Recurrente** y **Métodos de pago** hagan algo; el historial, el estado de cuenta y el CSV también funcionan para donaciones en efectivo y con cheque

</div>

## La tarjeta de donaciones {#the-donations-card}

Abra una persona en **Personas**. Entre las tarjetas de su registro está **Donaciones**. Muestra:

- El total de este año, seguido de "en 2026 · 12 donaciones". Si la persona vive en un hogar con otras personas, el total cubre a todos los miembros del hogar y la línea agrega "hogar completo".
- Una tabla corta con las donaciones más recientes de este año (hasta cinco) con la **Fecha**, el **Fondo** y el **Monto**. Cuando más de un miembro del hogar dio, una columna **Dado por** indica quién dio. Debajo de la tabla, "mostrando las últimas 5" le indica cuando hay más.
- Enlaces a **Registrar una donación** (si tiene **Editar donaciones**; consulte [Registrar un donativo desde el registro de una persona](recording-donations.md#logging-a-gift-from-a-persons-record)), **Todos los años** y **Estado de cuenta 2026**, que abre el estado de cuenta de este año en la vista de impresión.

Si nadie del hogar ha dado este año, la tarjeta dice "No hay donaciones registradas en 2026." (o "No hay donaciones del hogar registradas en 2026.") y, cuando hay donaciones anteriores, "Última donación 3 mar 2025." para que pueda distinguir a un donante inactivo de alguien que nunca ha dado.

:::info
Si su iglesia activó la [Privacidad de las donaciones](../settings/church-settings.md#giving-privacy), la tarjeta dice "Las donaciones están ocultas en los registros de personas." y muestra un enlace **Mostrar donaciones** en lugar de montos. Haga clic en él para cargar las donaciones de esta persona; vuelve a ocultarse cuando abre otro registro.
:::

## La vista de donaciones {#the-giving-view}

Haga clic en **Todos los años** para abrir la vista completa de donaciones de la persona. Un enlace **Atrás** en la parte superior regresa al registro, y **Registrar una donación** está junto a él para quienes tienen **Editar donaciones**.

El libro de **Donaciones** muestra:

- Un total principal para el año seleccionado y una línea de resumen como "14 donaciones en 2026 · $8,450.00 desde 2019" -- la segunda cifra es todo lo registrado para esta persona.
- Botones de **Año** para cada año en que la persona ha dado, además del año actual y **Todos los años**. La vista se abre en el año actual, o en el año más reciente con donaciones si no hay ninguna este año. Si el año de sus estados de cuenta no empieza en enero, los botones usan años de estado de cuenta como **2025–2026** (consulte [Mes de inicio del año de estados](giving-statements.md#statement-year-start-month)).
- Las donaciones de ese año, una fila por cada fondo al que fue la donación, con **Lote** (un enlace **Ver lote** que abre el lote en el que se registró la donación), **Fecha**, **Método** (con el número de cheque o los últimos dígitos de la tarjeta), **Fondo**, **Notas** y **Monto**. Las donaciones a fondos no deducibles se incluyen aquí, aunque se omiten de los estados de cuenta.

Junto al total principal están las acciones:

- **Estado de cuenta** -- imprime el estado de cuenta de donaciones del año seleccionado (oculto en **Todos los años**). El estado de cuenta se abre en una vista de impresión con los botones **Imprimir** y **Cerrar** y regresa al registro después de imprimir. Tiene el mismo diseño que [Estados de donación](giving-statements.md#whats-on-a-statement).
- **CSV** -- descarga las donaciones mostradas como `2026_donations.csv` (o `all_donations.csv`) con las columnas amount, donationDate, fundName, method, methodDetails y notes.
- **Dar** -- da en nombre del donante (solo se muestra cuando hay un proveedor de donaciones conectado).
- **Recurrente** -- las donaciones programadas del donante.
- **Métodos de pago** -- las tarjetas y cuentas bancarias guardadas del donante.

Cada una de las tres últimas se abre en lugar del libro, con un enlace **Donaciones** para regresar.

## Dar en nombre de un donante {#giving-on-a-donors-behalf}

Use **Dar** cuando un donante llame por teléfono para una donación con tarjeta o le pida que cobre una tarjeta que tiene registrada.

1. Haga clic en **Dar**. Elija **Hacer una donación** para una donación única o **Hacer una donación recurrente** para un calendario.
2. Elija un método de pago guardado, o elija ingresar una tarjeta nueva. Con la casilla **Guardar esta tarjeta para futuras donaciones** marcada, la tarjeta nueva se conserva en el registro del donante para la próxima vez.
3. Para una donación recurrente, establezca la **Fecha de inicio** y la **Frecuencia** (**Semanal**, **Quincenal**, **Mensual**, **Trimestral** o **Anual**).
4. En **Fondo**, ingrese el monto de cada fondo, usando **Agregar más** para dividir la donación. Solo se ofrecen aquí los fondos marcados como **Visible para donantes**, igual que en la página de donaciones.
5. Si el donante quiere cubrir la comisión de procesamiento, marque la casilla que dice "Agregaré generosamente ... para cubrir las comisiones de la transacción y que pueda conservar el 100% de mi donación." (Si su iglesia obliga las comisiones, el formulario muestra en su lugar "Las comisiones de transacción de ... se aplican."; consulte [Configuración de donaciones](giving-settings.md#transaction-fee-switch).) El **Monto total de la donación** se actualiza mientras avanza.
6. Agregue las **Notas** que quiera y haga clic en **Vista previa de la donación**. La vista previa enumera el donante, el **Tipo de donación**, la **Fecha de la donación** o **Comienza el**, los **Fondos**, el **Método de donación**, cualquier **Comisión de transacción** y el **Total**. Haga clic en **Donar** para cobrar la tarjeta.

La donación se cobra a través de su proveedor y se registra en el donante como cualquier otra donación en línea, y la dirección de correo electrónico del donante recibe el correo automático de agradecimiento (consulte [Correos para donantes](online-giving-setup.md#donor-emails)).

:::warning
Dar en nombre de otra persona necesita **Editar donaciones**. Sin él, B1 registra la donación en *su propio* registro de persona, no en el del donante, aunque haya abierto el formulario desde la página de esa persona. El monto debe ser de al menos 0.50 en la moneda de su iglesia.
:::

## Administrar las donaciones recurrentes de un donante {#managing-a-donors-recurring-gifts}

Haga clic en **Recurrente** para abrir **Donaciones recurrentes**. Cada donación programada muestra su **Fecha de inicio**, el **Monto** (cada fondo y el **Total**), el **Intervalo** ("Cada 1 mes", "Cada 2 semanas", etc.) y el **Método de pago** (tarjeta o nombre del banco y los últimos cuatro dígitos; "Método de pago no encontrado." si el método con el que se cobra se ha eliminado).

Los iconos de cada fila dependen de su proveedor:

- **Editar** (lápiz) -- se muestra en Stripe cuando el donante tiene al menos un método de pago guardado. El formulario **Editar donación recurrente** le permite cambiar el **Método** (qué tarjeta o cuenta bancaria guardada se cobra) y la **Frecuencia**. Haga clic en **Guardar**, o en **Eliminar** para cancelar la donación desde aquí. El monto y los fondos no se pueden cambiar; para cambiarlos, cancele la donación y configure una nueva con **Dar**.
- **Pausar** / **Reanudar** -- solo en Stripe. Pausar detiene los cobros hasta que lo reanude; una donación pausada se marca como **Pausada**. Ambos piden confirmación.
- **Cancelar** (icono de papelera) -- disponible para todos los proveedores. Confirme "¿Está seguro de que desea cancelar esta donación recurrente?" y el calendario se cancela en el proveedor y se quita de la lista.

Cambiar, pausar o cancelar la donación recurrente de otra persona necesita **Editar donaciones**. Los calendarios de Kingdom Funding y de Paystack se pueden cancelar pero no editar ni pausar. Un calendario de Stripe que el propio Stripe cancela después de cobros fallidos repetidos también desaparece de esta lista; consulte [Donaciones recurrentes fallidas](failed-gifts.md).

## Administrar los métodos de pago de un donante {#managing-a-donors-payment-methods}

Haga clic en **Métodos de pago** para abrir **Métodos de pago**, una lista de las tarjetas y cuentas bancarias guardadas del donante con sus últimos cuatro dígitos ("No hay métodos de pago guardados." cuando no hay ninguno). La lista solo aparece cuando su proveedor puede guardar métodos de pago (Stripe, Kingdom Funding o Paystack); con PayPal la vista está vacía.

- Haga clic en el botón **+** y elija **Agregar tarjeta** o **Agregar cuenta bancaria** (las cuentas bancarias se ofrecen para Stripe y Kingdom Funding). Ingrese los datos en el formulario que se abre y guarde.
- Una cuenta bancaria agregada sin verificación instantánea muestra un enlace **Verificar cuenta** hasta que se ingresen los montos de micro-depósitos del donante.
- Haga clic en **Editar** (lápiz) en un método para actualizarlo (Stripe) o para **Eliminarlo**. Eliminar pide confirmación.

Los controles de agregar y editar aparecen para las personas con el permiso **Editar configuración** (y para una persona que mira su propio registro); guardar o eliminar un método en nombre de otra persona también necesita **Editar donaciones**.

:::info
No se puede eliminar una tarjeta o cuenta bancaria a la que se cobra una donación recurrente activa del donante. Verá "Este método de pago lo usa una donación recurrente. Cambie la donación a otro método de pago y luego elimine este." Cambie primero el **Método** de la donación recurrente, o cancélela. En el caso de PayPal, B1 no puede consultarlo y la eliminación se realiza.
:::

## Artículos relacionados {#related-articles}

- [Registrar donaciones](recording-donations.md) -- registre donaciones en efectivo, con cheque y en especie, incluido **Registrar una donación** desde el registro de la persona
- [Estados de donación](giving-statements.md) -- estados de fin de año para cada donante, y lo que contiene un estado
- [Donaciones recurrentes fallidas](failed-gifts.md) -- cobros recurrentes que la pasarela no pudo cobrar
- [Configuración de donación en línea](online-giving-setup.md) -- conecte un proveedor para que los miembros puedan dar en línea
- [Historial de donaciones en B1.church](../../b1-church/giving/donation-history.md) -- lo que ve el donante en su propia página de Donaciones

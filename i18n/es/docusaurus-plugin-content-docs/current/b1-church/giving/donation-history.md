---
title: "Historial de donaciones y estados de cuenta en B1.church"
sidebar_label: "Historial de donaciones"
description: "Consulta tus donaciones anteriores, filtra por año e imprime estados de cuenta de donaciones para impuestos desde la página de Donaciones del portal de miembros de B1.church."
---

# Historial de donaciones

<div class="article-intro">

Cuando has iniciado sesión, puedes ver un registro completo de tus donaciones anteriores y generar estados de cuenta de donaciones para fines fiscales. Tu historial de donaciones está disponible en la página **Donaciones** del portal de miembros.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Debes [iniciar sesión](../getting-started/logging-in.md) en tu cuenta de B1.church.
- Necesitas haber hecho al menos una donación. Consulta [Hacer una donación](./making-donations.md) para empezar.

</div>

## Ver tu historial {#viewing-your-history}

1. Inicia sesión en tu cuenta de B1.church.
2. Abre la página **Donaciones** (la pestaña **Donar** de tu iglesia), o toca **Historial** en la sección **Donaciones** de tu [panel de Inicio](../getting-started/navigating.md#home).
3. Toca **Todo el historial** para ver tus donaciones anteriores. (El enlace **Historial** de Inicio abre esta vista directamente.)

En la parte superior, usa las píldoras de **Años** para elegir un año (o **Todos**) y ver tu total de ese período, cuántas donaciones incluye y cuántas siguen pendientes. Si las donaciones de ese período se hicieron en más de una moneda, el total se convierte a la moneda de tu iglesia y aparece debajo una nota de **Convertido con los tipos de cambio actuales**.

Debajo del total, tus donaciones se agrupan por mes (con el año añadido cuando estás viendo **Todos**), y cada una muestra:

- **Fondo** -- A qué fondo se dirigió la donación (por ejemplo, Fondo General, Fondo de Construcción).
- **Fecha** y **Método** -- Cuándo se hizo la donación y cómo pagaste (por ejemplo, "Tarjeta - Visa" o "Banco - ACH").
- **Monto** -- El monto de la donación, en la moneda en que se dio.

:::info
Las donaciones que todavía se están procesando muestran una insignia **Pendiente** debajo del monto.
:::

Si todavía no has donado, la lista dice "No hay transacciones recientes" (y la sección **Actividad reciente** de la página de Donaciones dice "Tus donaciones aparecerán aquí cuando hagas tu primera donación."). Toca **Volver a Donaciones** para regresar a la página de Donaciones.

## Si tu iglesia limita el historial de donaciones {#if-your-church-limits-giving-history}

Tu iglesia decide cuánto historial de donaciones pueden ver los miembros; consulta [Estados de cuenta de donaciones](../../b1-admin/donations/giving-statements.md#what-members-see-in-b1church):

- **Todos los años** (la opción predeterminada) -- Todo lo de esta página está disponible.
- **Hasta un año determinado** -- Las donaciones posteriores a ese año no aparecen en tu historial, totales ni estados de cuenta, y la página de Donaciones muestra el total de ese año en lugar del año actual. Las iglesias suelen hacer esto para retener el año en curso mientras terminan las correcciones.
- **Oculto** -- El total anual, la **Actividad reciente**, **Todo el historial** y **Imprimir estado de cuenta** se quitan de la página de Donaciones. Aún puedes dar y administrar tus donaciones recurrentes y tus métodos de pago.

Si abres un estado de cuenta de un año que tu iglesia no ha publicado, verás "Este estado de cuenta de donaciones no está disponible. Comunícate con tu iglesia para obtener una copia."

Tu iglesia también puede agregar una **nota de donaciones**, un breve mensaje como su política de reembolsos. Aparece en la parte superior de la página de Donaciones, en el formulario de donación y en **Todo el historial**, y se imprime al final de tus estados de cuenta de donaciones.

## Si tu iglesia no ofrece donaciones en línea {#if-your-church-doesnt-offer-online-giving}

Aunque tu iglesia no haya configurado las donaciones en línea, puedes ver las donaciones que la iglesia ha registrado para ti, como efectivo y cheques. Abre la página de **Donaciones** con sesión iniciada y verás la nota "Las donaciones en línea no están configuradas para esta iglesia todavía. Tus donaciones registradas y estados de cuenta están abajo." Tu total anual, la **Actividad reciente**, **Todo el historial** e **Imprimir estado de cuenta** funcionan como de costumbre. Los botones **Dar**, **Repetir la última donación** y las secciones **Recurrentes** y **Métodos de pago** no se muestran. La sección **Donaciones** de tu panel de Inicio también muestra tu total y el enlace **Historial**, sin el botón **Dar**.

## Si el año de estados de cuenta de tu iglesia no es el año calendario

Algunas iglesias manejan su año de donaciones como año fiscal, por ejemplo de julio a junio. Cuando la tuya lo hace, los años de la página de Donaciones, de **Todo el historial** y de tus estados de cuenta son esos años de estado de cuenta. Se muestran con ambos años, por ejemplo "2025–2026", y la línea de período del estado de cuenta indica las fechas exactas, por ejemplo "Período: 1 jul 2025 - 30 jun 2026". Cada donación se cuenta en el año de estado de cuenta en el que cae. Tu iglesia lo establece en B1 Admin (consulta [Mes de inicio del año de estados de cuenta](../../b1-admin/donations/giving-statements.md#statement-year-start-month)).

## Exportar e imprimir estados de cuenta {#exporting-and-printing-statements}

Toca **Imprimir estado de cuenta** en la parte superior de la página de Donaciones para abrir un estado de cuenta imprimible que cubre el año actual (o el último año que tu iglesia haya publicado) en una nueva pestaña. El botón aparece cuando tienes al menos una donación registrada. Para imprimir otro año, abre **Todo el historial**, elige ese año y toca **Imprimir estado de cuenta** junto al total (no se ofrece mientras **Todos** está seleccionado). La página abre el diálogo de impresión de tu navegador por sí sola; al cerrar el diálogo, regresa a la página de Donaciones.

El estado de cuenta está centrado en la página y comienza con el logotipo de tu iglesia (cuando tu iglesia ha subido uno), el título "*año* Estado de cuenta anual de donaciones", el período que cubre ("Período: 1 ene - 31 dic" salvo que tu iglesia use un año de estado de cuenta distinto) y la fecha de emisión. Debajo están tu nombre, dirección, teléfono móvil y correo electrónico (con tu número de donante, si tu iglesia te asignó uno) junto al nombre y la dirección de tu iglesia (y su número de identificación fiscal, si tu iglesia lo ingresó), un resumen con tu total de contribuciones y un total por cada fondo, y una tabla de cada donación con su fecha, método, fondo y monto. Si alguna de tus donaciones de ese año tiene un memo (la nota que escribiste al donar en línea, o una que tu iglesia añadió), una columna **Memo** lo muestra junto al fondo. Al final, una nota confirma que el estado de cuenta cubre todas las contribuciones que tu iglesia recibió de ti ese año, seguida de una breve aclaración de que la iglesia es una organización sin fines de lucro registrada y que no se entregaron bienes ni servicios a cambio de las donaciones, salvo beneficios religiosos intangibles. Tu iglesia puede reemplazar esa aclaración por su propio texto. La nota de donaciones de tu iglesia, si tiene una, se imprime después.

Las iglesias fuera de Estados Unidos pueden elegir en B1 Admin un formato de recibo específico de su país. Un estado de cuenta canadiense se titula **Recibo oficial para fines del impuesto sobre la renta** y añade un número de recibo, el número de registro de beneficencia de la iglesia, la fecha y lugar de emisión, el monto elegible de tus donaciones, cualquier donación no elegible para recibo, y una línea de firma; un estado de cuenta australiano se titula **Recibo de donación** y muestra el ABN de la iglesia y su condición de destinatario de donaciones deducibles.

:::tip
Imprime tu estado de cuenta al inicio del nuevo año, antes de necesitarlo para la declaración de impuestos, mientras las donaciones del año anterior todavía están frescas en tu historial.
:::

## Donaciones recurrentes {#recurring-donations}

Si tienes donaciones programadas, la sección **Recurrentes** de la página de Donaciones enumera cada una con su monto y fondo ("$50.00 · Fondo General") y su intervalo y método de pago ("Cada 1 mes · Visa ****4242"); muestra "No hay donaciones recurrentes." cuando no tienes ninguna. Toca **Administrar** para abrir **Donaciones recurrentes y métodos de pago**.

La tabla **Donaciones recurrentes** de ahí enumera la **Fecha de inicio**, el **Monto** (por fondo, con un total), el **Intervalo** y el **Método de pago** de cada donación, con iconos a la derecha:

- **Lápiz** (solo Stripe) -- abre **Editar donación recurrente**, donde puedes cambiar el **Método** (otra tarjeta o cuenta bancaria guardada) y la **Frecuencia**, y luego **Guardar** ("Donación recurrente actualizada."). El monto, el fondo y la fecha de inicio no se pueden editar; cancela la donación y configura una nueva.
- **Pausa** (solo Stripe) -- pregunta "¿Seguro que quieres pausar esta donación recurrente?" Las donaciones se detienen hasta que hagas clic en el mismo icono para **reanudar**; una donación pausada se marca como **Pausada** en la lista.
- **Papelera** -- pregunta "¿Seguro que quieres cancelar esta donación recurrente?" y la cancela ("Donación recurrente cancelada.").

Las donaciones recurrentes a través de Paystack, Kingdom Funding o PayPal solo se pueden cancelar desde aquí, no editar ni pausar.

:::info
El personal de la iglesia con acceso a donaciones también puede editar, pausar o cancelar tu donación recurrente y actualizar tus métodos de pago desde tu registro en B1 Admin, así que puedes preguntar en la oficina si te atascas. Consulta [Donaciones en el registro de una persona](../../b1-admin/donations/person-giving.md).
:::

## Administrar métodos de pago {#managing-payment-methods}

Toca **Administrar** en la sección **Métodos de pago** para abrir el cuadro **Métodos de pago**. Haz clic en el icono **+** para **Agregar tarjeta** o, en iglesias con Stripe o Kingdom Funding, **Agregar cuenta bancaria**:

- **Agregar tarjeta** -- ingresa la tarjeta en **Agregar nueva tarjeta** y guarda ("Tarjeta agregada correctamente."). Más adelante, haz clic en el lápiz junto a una tarjeta para actualizar su **Mes de vencimiento** y **Año de vencimiento**.
- **Agregar cuenta bancaria** (Stripe) -- **Conectar cuenta bancaria** te lleva a iniciar sesión en tu banco mediante Stripe Financial Connections ("Tus credenciales bancarias nunca se comparten con nosotros."). La mayoría de los bancos verifican al instante; si el tuyo no puede, la cuenta se agrega con una nota para que revises tu estado de cuenta en busca de dos micro-depósitos pequeños. Cuando lleguen, haz clic en **Verificar cuenta** junto a la cuenta bancaria, ingresa los montos del **Primer depósito** y del **Segundo depósito**, y guarda ("Cuenta bancaria verificada."). Hasta entonces la cuenta no se puede usar para una donación. El lápiz de una cuenta bancaria te permite corregir el **Nombre del titular de la cuenta** y si el titular es un **Individuo** o una **Empresa**.
- **Eliminar** -- el icono de papelera pregunta "¿Seguro que deseas eliminar este método de pago?" y lo quita.

Las iglesias con Paystack guardan una tarjeta cuando marca **Guardar esta tarjeta** al donar; las iglesias con PayPal o PawaPay (dinero móvil) no tienen métodos de pago guardados que administrar.

:::info
No puedes eliminar una tarjeta o cuenta bancaria a la que se cobra una de tus donaciones recurrentes. Verás "Este método de pago lo usa una donación recurrente. Cambia la donación a otro método de pago y luego elimina este." Edita la donación recurrente para usar otro método de pago (o cancélala) y después elimina el anterior.
:::

## Próximos pasos {#next-steps}

- [Hacer una donación](./making-donations.md) -- Aprende a hacer una donación única o recurrente

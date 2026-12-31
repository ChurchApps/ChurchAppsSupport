---
title: "Lotes de donaciones"
description: "Agrupe las ofrendas en lotes de donaciones en B1 Admin y luego cierre, imprima o exporte cada uno para que los totales coincidan con sus depósitos bancarios."
---

# Lotes de donaciones

<div class="article-intro">

Los lotes agrupan sus donaciones para facilitar el seguimiento y la conciliación. Un lote típico representa una sola colecta, como la ofrenda de un domingo o de un evento especial. Usar lotes le ayuda a mantenerse organizado y facilita verificar que sus registros coincidan con los depósitos reales.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Asegúrese de haber [configurado sus fondos](funds.md) para que estén disponibles al registrar donaciones
- Necesita el permiso **View Donation Summaries**, **Edit Donations** o **Enter Donations** para ver la página de lotes (vea [Quién puede cambiar un lote](#who-can-change-a-batch))

</div>

## La página de lotes

Cuando vaya a **Donations > Batches**, verá una lista de sus lotes. Cada fila muestra:

- **Name** -- la etiqueta que le puso al lote
- **Date** -- la fecha de la colecta
- **Donations** -- la cantidad de donaciones individuales del lote
- **Total** -- el monto total en dólares
- **Status** -- **Open** o **Closed** (vea [Cerrar y reabrir un lote](#closing-and-reopening-a-batch))

Encima de la lista, los botones de año le permiten mostrar solo los lotes de un año, o **All** los lotes. Junto a ellos, los botones de estado **All**, **Open** y **Closed** filtran la lista por estado. La página se abre en **Open**, para que vea los lotes en los que todavía se trabaja, y los lotes terminados están a un clic bajo **Closed** o **All**. Si todos los lotes están cerrados, la lista lo indica y le sugiere **All**. Un resumen de una línea muestra la cantidad de lotes, la cantidad de ofrendas y el monto total de los lotes mostrados.

En un teléfono, cada lote aparece como una tarjeta apilada con sus campos etiquetados (por ejemplo, **Donations** y **Total**), y los controles de orden de la lista permanecen encima de las tarjetas.

## Crear un lote nuevo

1. Haga clic en **Add Batch** en la parte superior de la página.
2. Escriba un nombre descriptivo (por ejemplo, "Sunday Offering - Feb 9"). El nombre es opcional, pero un nombre claro facilita encontrar el lote después.
3. Seleccione la fecha de la colecta. Empieza con la fecha de hoy.
4. Haga clic en **Save**.

Su nuevo lote aparece en la lista, listo para que agregue donaciones.

Para configurar varios lotes semanales seguidos, haga clic en **Save and add another** en lugar de **Save**. B1 guarda el lote y mantiene el formulario abierto con el siguiente ya completado:

- La fecha se mueve una semana más tarde.
- Un nombre que termina en un número aumenta, así que *Semana 1* se convierte en *Semana 2*.
- Un nombre que termina con la fecha propia del lote se mueve con ella, así que *Ofrenda del domingo - 3 ene* se convierte en *Ofrenda del domingo - 10 ene*. Cualquier otro nombre se mantiene como lo escribió.

Cambie cualquiera de los dos campos si lo necesita, y luego guarde de nuevo. Cuando termine, haga clic en **Save** para el último lote, o en **Cancel** si no quiere el que quedó completado.

## Trabajar con lotes

- **Ver donaciones** -- haga clic en el nombre de un lote para abrirlo y ver todas las donaciones individuales que contiene. Desde ahí puede agregar, editar o quitar donaciones, o hacer clic en **Import CSV** para agregar muchas donaciones a la vez desde una hoja de cálculo (vea [Importar donaciones desde un archivo CSV](recording-donations.md#importing-donations-from-a-csv-file)).
- **Editar los detalles del lote** -- haga clic en el botón **Edit** de una fila de lote (o en **Edit Batch** en la parte superior de un lote abierto) para cambiar su nombre o fecha. Solo las personas con **Edit Donations** ven **Delete** ahí; eliminar un lote borra las donaciones que contiene, y si lo elimina desde la página propia del lote, regresa a la lista de lotes.
- **Ordenar** -- use los encabezados de columna para ordenar los lotes por nombre o fecha.
- **Exportar** -- haga clic en **Export** en la parte superior de la página para descargar los lotes mostrados como hoja de cálculo (CSV).
- **Eventos fallidos** -- si su pasarela de pago ha reportado problemas, aparece un botón **Failed events** (con la cantidad de eventos sin resolver) en la parte superior de la página. Haga clic en él para mostrar u ocultar la lista de eventos debajo de los lotes, donde puede marcar cada uno como resuelto. Vea [Eventos fallidos de la pasarela en la página de lotes](failed-gifts.md#failed-gateway-events-on-the-batches-page).
- **Importar ofrendas faltantes** -- haga clic en **Import missing gifts** en la parte superior de la página para abrir la herramienta [Import Missing Gifts](stripe-import.md). El enlace solo aparece cuando la pasarela de donaciones de su iglesia es Stripe o Kingdom Funding.

## Quién registró cada ofrenda

Cada ofrenda ingresada en un lote muestra **Entered by** y el nombre de la persona debajo del nombre del donante, así que puede saber quién la registró sin una hoja de firmas. B1 registra esto automáticamente según quien tenga la sesión iniciada, y editar la ofrenda después no cambia este dato. Las ofrendas traídas con **Import CSV** muestran a la persona que ejecutó la importación.

Las ofrendas en línea, las ofrendas agregadas con la herramienta [Import Missing Gifts](stripe-import.md) y las ofrendas ingresadas antes de que esto se agregara en noviembre de 2026 no muestran ningún nombre.

Debajo de la fecha de cada ofrenda, **Entered** muestra la fecha y hora en que la ofrenda se guardó en B1, por ejemplo, cuando una ofrenda con fecha de domingo se ingresó el lunes por la mañana. El lote impreso muestra la misma línea.

## Cerrar y reabrir un lote {#closing-and-reopening-a-batch}

Una vez que un lote ha sido contado y depositado, ciérrelo para que sus donaciones permanezcan exactamente como estaban cuando lo cerró.

1. Abra el lote.
2. Haga clic en **Close Batch** en la parte superior de la página.

La etiqueta de estado junto al nombre del lote cambia de **Open** a **Closed**, el lote muestra **Closed** en la columna **Status** de la página de lotes, y un aviso en la parte superior del lote explica que está cerrado. Mientras un lote esté cerrado, las personas que solo tienen **Enter Donations** dejan de verlo: desaparece de su página de lotes, no pueden abrirlo, agregar, editar o eliminar sus donaciones, ni cambiar el nombre o la fecha del lote. Cerrar cada lote contado es la forma de limitar a un equipo de conteo a la ofrenda que tiene delante.

Para volver a hacer cambios, abra el lote y haga clic en **Reopen Batch**. Los lotes nuevos siempre empiezan abiertos.

:::info
Solo las personas con **Edit Donations** ven los botones **Close Batch** y **Reopen Batch**. También pueden seguir cambiando donaciones de un lote cerrado si se necesita una corrección, sin reabrirlo.
:::

## Quién puede cambiar un lote {#who-can-change-a-batch}

Dos [permisos de rol](../settings/roles-permissions.md) permiten a alguien trabajar con lotes:

- **Edit Donations** -- acceso completo: agregar y eliminar lotes, cerrarlos y reabrirlos, y agregar, editar o eliminar cualquier donación, esté el lote abierto o cerrado.
- **Enter Donations** -- para equipos de conteo y voluntarios que ingresan las ofrendas. Pueden agregar lotes y agregar, editar o eliminar donaciones, pero solo mientras el lote esté abierto. No pueden eliminar lotes, cerrarlos ni reabrirlos, ni cambiar ofrendas que llegaron por donación en línea.

**Enter Donations** funciona por sí solo. Alguien que tenga solo ese permiso ve **Donations** en el menú de B1 Admin, que lo lleva directamente a la página de lotes. Ahí ve solo los lotes abiertos -- sin botones de estado **Open** / **Closed**, sin **Print** ni **Export** -- y puede hacer clic en el nombre de un lote para abrirlo, ver las ofrendas que contiene, e ingresar, editar o eliminar. Los lotes cerrados, **Summary**, **Funds**, **Campaigns**, **Giving Statements**, la impresión de todos los lotes y el historial de donaciones de cada donante quedan ocultos para ellos. Agregue **View Donations** solo para el personal que necesite ese historial, los lotes cerrados y los botones **Print** y **Export** de la página de lotes.

:::tip
Una configuración común es un rol "Counting Team" con solo **Enter Donations**, y un tesorero con **Edit Donations** que cierra cada lote una vez conciliado el depósito. Cuando el lote está cerrado, el equipo de conteo ya no lo ve.
:::

## Imprimir un lote

Abra un lote y haga clic en **Print** encima de la lista de donaciones para imprimir una copia en papel para su equipo de conteo o sus registros de depósito. La impresión incluye:

- El membrete de su iglesia -- su logotipo (el **Light Background Logo** de [Website > Appearance](../website/appearance.md), si ha subido uno) con el nombre de su iglesia debajo -- luego el nombre del lote y la fecha del lote
- Cada donación del lote, con el nombre del donante, quién la registró, método, notas, fecha (con cuándo se registró) y monto (las ofrendas reembolsadas aparecen tachadas y marcadas como reembolsadas, y no se incluyen en los subtotales)
- **Fund Subtotals** -- el total dado a cada fondo en el lote
- **Batch Total** -- el monto combinado de todo el lote

El botón **Print** solo aparece cuando el lote tiene al menos una donación.

### Imprimir varios lotes a la vez

Para imprimir todos los lotes de un período de una sola vez -- por ejemplo, todos los depósitos del mes pasado -- haga clic en **Print** en la parte superior de la página **Batches**, junto a **Export**. Se abre la página **Print Batches** con una **Start Date** y una **End Date** que coinciden con los lotes en pantalla: del 1 de enero al 31 de diciembre del año que eligió, o desde la fecha del lote más antiguo hasta la del más reciente cuando se selecciona **All**. Cambie cualquiera de las fechas para elegir un rango diferente.

Cada lote con fecha dentro del rango (incluidas las fechas de inicio y fin) se imprime en orden cronológico, un lote por página, con el mismo diseño que una impresión de un solo lote. Los lotes sin donaciones se omiten, y si ninguno de los lotes del rango tiene donaciones verá "No batches with donations in this date range." Haga clic en **Print** para abrir el cuadro de impresión de su navegador, o en **Close** para volver a la lista de lotes.

## Exportar un lote a QuickBooks Online

Abra un lote y haga clic en **Export for QuickBooks** para descargarlo como un asiento contable que QuickBooks Online puede importar (**Settings > Import Data > Journal Entries**). El archivo contiene un débito a **Undeposited Funds** por el total del lote y un crédito por cada fondo, usando el nombre de cada fondo como nombre de cuenta. QuickBooks le pide que asocie esos nombres con su plan de cuentas durante la importación, así que nombre sus fondos como su contador nombra las cuentas de ingresos, o asígnelos una vez al importar.

:::tip
Nombre sus lotes de forma consistente para que sea fácil encontrarlos después. Incluir la fecha y el tipo de colecta (por ejemplo, "Sunday AM - 2025-02-09") mantiene su lista organizada a medida que crece.
:::

## Próximos pasos

Una vez que tenga un lote, vea [Registrar donaciones](recording-donations.md) para aprender a agregar donaciones individuales. También puede [importar ofrendas faltantes](stripe-import.md) desde Stripe o Kingdom Funding.

¿Busca la página **Batches** en **Settings**? Esa controla los cambios masivos de personas y grupos y las importaciones, que pueden deshacerse; vea [Lotes (Settings)](../settings/batches.md).

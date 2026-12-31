---
title: "Importar donaciones faltantes"
description: "Traiga a sus registros las donaciones de Stripe o Kingdom Funding que nunca llegaron a B1 Admin, con una importación que primero muestra una vista previa y marca cada una como nueva, ya importada u omitida."
---

# Importar donaciones faltantes

<div class="article-intro">

Si acepta donaciones en línea a través de Stripe o Kingdom Funding, la herramienta Importar donaciones faltantes le permite traer las donaciones que su pasarela de pago recibió pero que B1 Admin nunca registró, para que todos sus datos de donaciones estén en un solo lugar. Es especialmente útil para detectar transacciones que no se sincronizaron automáticamente.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Complete la [Configuración de donaciones en línea](online-giving-setup.md) para conectar Stripe o Kingdom Funding a B1 Admin. El elemento de menú **Importar donaciones faltantes** y el enlace de la página de Lotes solo aparecen cuando la pasarela de donaciones de su iglesia es Stripe o Kingdom Funding, y solo para las personas que pueden editar donaciones
- Verifique que tenga donaciones en su panel de Stripe o Kingdom Funding para el rango de fechas que desea importar

</div>

## Cómo funciona

El proceso de importación usa un flujo de dos pasos: primero se muestra una vista previa de lo que se importaría, y luego se confirma la importación. Este enfoque de prueba le permite revisar todo antes de que se cree cualquier dato.

## Importar transacciones

1. En **B1 Admin**, vaya a **Donaciones > Importar donaciones faltantes**. (También puede hacer clic en **Importar donaciones faltantes** en la parte superior de la página **Lotes**.)
2. Se abre la página **Importar donaciones faltantes**.
3. En **Seleccionar rango de fechas**, configure la **Fecha de inicio** y la **Fecha de fin** de las transacciones que desea importar. El rango comienza el 1 de enero de este año y llega hasta hoy.
4. Haga clic en **Vista previa** para ejecutar una verificación de prueba. **Importar faltantes** permanece deshabilitado hasta que una vista previa encuentre transacciones nuevas, y cambiar cualquiera de las dos fechas borra la vista previa para que primero vea el nuevo rango.

:::info Hasta dónde llega Stripe
Para Stripe, la lista llega hasta el 1 de febrero de 2026 para donativos únicos. Los donativos recurrentes solo se pueden importar de aproximadamente los últimos 30 días, porque ese es el tiempo que Stripe conserva los registros que B1 necesita para ellos. Un cargo recurrente más antiguo aparece como **Omitida** aunque B1 nunca lo haya registrado, así que revise el registro de la persona y [añada el donativo a mano](recording-donations.md) si falta.
:::

## Revisar la vista previa

La vista previa muestra cada transacción con su **ID del evento** (el evento de Stripe, o el ID de transacción de Kingdom Funding), **Tipo**, **Monto**, **Fecha** y un **Estado**:

- **Nueva** -- esta transacción aún no se ha importado y se incluirá si continúa.
- **Ya importada** -- esta transacción ya existe en B1 Admin y se omitirá. B1 la identifica de tres maneras: el evento o la transacción ya se procesó, el ID de la transacción está en una donación (así se reconocen las donaciones bancarias que se liquidan días después; la columna **Notas** dice "Coincide con una donación existente por ID de transacción"), o ya existe una donación con el mismo monto, fecha y donante ("Coincide con una donación existente por monto/fecha/persona").
- **Omitida** -- esta transacción no se importará. La columna **Notes** indica el motivo:
  - "Subscription event - handled by invoice.paid" (solo Stripe): el cargo pertenece a una donación recurrente. Stripe informa esos cargos dos veces, una como cargo y otra como factura pagada, y B1 registra la factura.
  - "Refunded in Stripe - not imported" o "Disputed in Stripe - not imported": parte o todo el dinero fue devuelto, o el banco del donante está disputando el cargo. Si parte del donativo debe contar, [añádalo a mano](recording-donations.md).
  - "Event registration payment": el pago fue por un evento, no un donativo.

Los cargos fallidos no aparecen en absoluto.

Un resumen en la parte superior muestra el **Total** de eventos y cuántos son **Nuevos**, **Ya importados** y **Omitidos**. Si no se pudo leer algún evento, aparece un contador de **Errores** y la fila del evento muestra el mensaje en la columna **Notas**.

:::info
El paso de vista previa no crea ningún registro. Es una verificación de solo lectura para que pueda revisar lo que pasará antes de confirmar.
:::

## Completar la importación

1. Revise los resultados de la vista previa y los totales del resumen.
2. Haga clic en **Importar faltantes** para importar todas las transacciones marcadas como **Nuevas**.
3. Cuando termine la importación, la lista se convierte en **Resultados de la importación**: cada transacción agregada muestra **Importada**, y el resumen agrega un conteo de **Importadas**. Una transacción que no se pudo guardar muestra **Error** con el motivo en **Notas**; las demás sí se importan.

Las donaciones importadas se registran a nombre de la persona vinculada al cliente de Stripe o al método de pago guardado de Kingdom Funding (o como anónimas si no hay ninguno, para que pueda asignar el donante después), en el lote actual, y sin un nombre en **Registrado por**. Una donación de Kingdom Funding va a los fondos de la donación recurrente del donante cuando la tiene, y al Fondo General en caso contrario.

## Consejos para usar Importar donaciones faltantes

- Ejecute la importación con regularidad (semanal o mensualmente) para mantener sus registros al día.
- Si una transacción aparece como **Ya importada**, significa que B1 Admin ya tiene un registro coincidente -- no se requiere ninguna acción.
- Use el filtro de rango de fechas para enfocarse en un periodo específico si busca transacciones particulares.

:::tip
Después de importar, visite la página de [Lotes](batches.md) para verificar que las donaciones importadas aparecen correctamente y que los totales coinciden con lo que ve en su panel de Stripe o Kingdom Funding.
:::

## Próximos pasos

- Revise los [Informes de donaciones](donation-reports.md) para ver las transacciones importadas junto con el resto de sus datos de donaciones
- Asegúrese de que las donaciones importadas estén asignadas a los [fondos](funds.md) correctos para que los [estados de donaciones](giving-statements.md) sean precisos

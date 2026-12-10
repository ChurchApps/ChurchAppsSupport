---
title: "Guía: Generar informes de donaciones de fin de año"
description: "En B1 Admin, cierre los registros de donaciones del año, verifique la configuración fiscal de los fondos y genere estados de cuenta de donaciones deducibles de impuestos para cada donante."
---

# Generar informes de donaciones de fin de año

<div class="article-intro">

Siga el proceso de fin de año para cerrar los registros de donaciones, verificar la configuración de los fondos y generar estados de cuenta de donaciones deducibles de impuestos para cada donante. Normalmente se hace a principios de enero para el año calendario anterior. Si el año fiscal de su iglesia empieza en otro mes, configure **Statement Year Starts In** (Paso 4) y ejecute este proceso después de que cierre ese año.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Una cuenta de B1 Admin con acceso financiero
- Donaciones registradas durante todo el año (en línea a través de Stripe y/o ingresadas manualmente)
- Acceso a su cuenta de Stripe si acepta donaciones en línea

</div>

## Paso 1: Importar las transacciones finales en línea

Asegúrese de que todas las donaciones en línea de finales de año estén en su sistema.

Siga la guía [Import Missing Gifts](../donations/stripe-import.md) para:

1. En el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), elija **Donations > Import Missing Gifts** (solo aparece cuando su proveedor de donaciones es Stripe o Kingdom Funding)
2. Configure **Start Date** y **End Date** para cubrir el final del año (por ejemplo, del 1 al 31 de diciembre)
3. Haga clic en **Preview** primero para revisar, y luego en **Import Missing** para finalizar

:::warning
Ejecute esta importación antes de generar los estados de cuenta. Cualquier transacción que no haya importado no aparecerá en los estados de cuenta de los donantes.
:::

## Paso 2: Revisar los informes de donaciones

Verifique que sus registros sean correctos antes de generar los estados de cuenta.

Siga la guía [Donation Reports](../donations/donation-reports.md) para:

1. En el menú Jump, elija **Donations > Summary**, configure **Start Date** y **End Date** en **Filter Report** para todo el año, y haga clic en **Run Report**
2. Revise los totales por fondo y compárelos con sus estados de cuenta bancarios para detectar discrepancias. Haga clic en **Download Options** y elija **Summary** para obtener un CSV
3. Abra los lotes individuales en **Donations > Batches** para verificar los detalles por donante si es necesario

## Paso 3: Verificar el estado fiscal de los fondos

Asegúrese de que la configuración de deducibilidad fiscal de cada fondo sea correcta para que los estados de cuenta sean precisos.

Siga la guía [Funds](../donations/funds.md) para:

1. En el menú Jump, elija **Donations > Funds** y revise el **Tax Status** de cada fondo
2. Haga clic en **Edit** en un fondo para cambiar su configuración **Tax Deductible**

:::info
Solo las donaciones a fondos marcados como deducibles de impuestos aparecerán en los estados de cuenta de donaciones. Si un fondo debería ser deducible de impuestos pero no está marcado así, actualícelo antes de generar los estados de cuenta.
:::

## Paso 4: Generar los estados de cuenta de donaciones

Cree los estados de cuenta oficiales de donaciones para sus donantes.

Siga la guía [Giving Statements](../donations/giving-statements.md) para:

1. En el menú Jump, elija **Donations > Giving Statements**
2. Haga clic en **Statement format** y revise la [configuración de los estados de cuenta](../donations/giving-statements.md#statement-settings) antes de imprimir: **Tax ID** y **Organization Address** (se imprimen en el estado Standard cuando están completos), **Tax Disclaimer** (su propio texto en lugar de la frase estándar "no goods or services") y **Statement Year Starts In** (enero, a menos que el año fiscal de su iglesia empiece en otro mes). Las iglesias de Canadá, Australia o Nueva Zelanda también pueden cambiar **Statement Format** al diseño oficial de recibo de su país
3. De vuelta en la página de Giving Statements, seleccione el **Year** y revise las estadísticas de resumen
4. Elija su método de descarga:
   - **Download ZIP** — archivos CSV individuales, uno por donante
   - **Print All** — vista imprimible con cada estado de cuenta en una página nueva, con el logotipo de su iglesia en la parte superior (si lo ha subido)

:::tip
Genere los estados de cuenta a principios de enero mientras los registros están frescos. Así tendrá tiempo para detectar problemas antes de enviarlos por correo.
:::

## Paso 5: Distribuir a los donantes

Haga llegar los estados de cuenta a sus donantes.

1. Imprima y envíe por correo los estados de cuenta, o envíe por correo electrónico los CSV individuales a los donantes
2. Los miembros también pueden ver su propio historial de donaciones e imprimir estados de cuenta en [B1.church o en la app de B1](../../b1-church/giving/donation-history.md)

## ¡Listo!

Sus informes de donaciones de fin de año están completos. Los donantes tienen sus estados de cuenta deducibles de impuestos, y sus registros financieros quedan cerrados para el año.

## Artículos relacionados

- [Import Missing Gifts](../donations/stripe-import.md) — importar transacciones en línea
- [Donation Reports](../donations/donation-reports.md) — ver tendencias y totales de donaciones
- [Funds](../donations/funds.md) — administrar fondos y la configuración de deducibilidad fiscal
- [Giving Statements](../donations/giving-statements.md) — generar estados de cuenta de fin de año, y ver [qué incluye un estado de cuenta](../donations/giving-statements.md#whats-on-a-statement)
- [Registrar donaciones](../donations/recording-donations.md) — ingresar manualmente donaciones en efectivo o cheque
- [Historial de donaciones (web)](../../b1-church/giving/donation-history.md) — vista de autoservicio para los miembros
- [Guía de configuración de donaciones en línea](./online-giving.md) — configuración inicial de Stripe y de donaciones

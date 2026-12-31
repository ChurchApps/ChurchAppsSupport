---
title: "Referencia de configuración de donaciones"
description: "Cada campo de la sección Configuración > Donaciones de B1 Admin explicado: proveedor de pago y claves, el interruptor de comisión por transacción, la moneda, las tarifas de procesamiento, las opciones de los estados de donación y la privacidad de las donaciones."
---

# Referencia de configuración de donaciones

<div class="article-intro">

Toda la configuración de donaciones de su iglesia está en una sola sección de **Configuración**. Esta página recorre cada campo de **Configuración > Donaciones** y de la sección relacionada **Privacidad de donaciones**, explica qué hace cada uno y le indica el artículo que lo cubre a fondo. Úsela cuando no esté seguro de lo que cambia una configuración antes de tocarla.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita el permiso **Editar configuración** en **Donaciones**. La sección **Donaciones** no aparece en la página de Configuración sin él
- Tenga a mano las claves de API de su proveedor si va a conectar una pasarela (consulte [Configuración de donación en línea](online-giving-setup.md))

</div>

## Abrir la sección {#opening-the-section}

Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), haga clic en **Configuración** y haga clic en **Donaciones** en la lista de la izquierda (el botón **Formato del estado** de la página de Estados de donación también lo lleva aquí). La vista de solo lectura muestra su proveedor y moneda, por ejemplo "Stripe · USD". Haga clic en **Editar** para cambiar cualquier cosa. Cada campo de abajo se guarda junto cuando hace clic en **Guardar**, y **Cancelar** descarta los cambios.

## Correo cuando cambia la configuración de donaciones {#change-alerts}

Cuando un cambio podría afectar a dónde van sus donativos, B1 envía un correo a todas las personas que pueden editar la configuración de su iglesia. El correo, "Your online giving settings changed", indica quién hizo el cambio y qué fue: donativos en línea configurados o eliminados, un nuevo proveedor, nuevas claves de cuenta, un modo distinto u otras configuraciones del proveedor. Nunca incluye las claves. Cambiar solo las comisiones o la moneda, o guardar sin cambios, no envía nada.

Si recibe este correo y no lo esperaba, revise la sección **Giving** y pregunte a la persona que aparece en ella.

## Pasarela de pago {#payment-gateway}

### Proveedor {#provider}

Qué empresa procesa sus donaciones en línea: **Ninguno**, **Stripe**, **Kingdom Funding**, **Paystack** o **PawaPay** (dinero móvil). **PayPal** solo aparece si su iglesia ya estaba conectada a él; no se ofrece para configuraciones nuevas. Al elegir un proveedor se muestra una frase de configuración de ese proveedor con un enlace a su panel y los campos de claves de abajo.

Elija **Ninguno** para desactivar las donaciones en línea. B1 elimina la pasarela guardada (incluidas las claves), y la página pública de donaciones deja de aceptar regalos. Sus donaciones registradas no se ven afectadas, y aún puede elegir una **Moneda** para los regalos que introduzca a mano.

### Campos de claves {#key-fields}

Los campos dependen del proveedor:

| Proveedor | Campos |
|----------|--------|
| Stripe | **Clave pública**, **Clave secreta** |
| Kingdom Funding | **Clave de tokenización**, **Clave de origen**, **Clave de webhook** |
| Paystack | **Clave pública**, **Clave secreta** |
| PawaPay | **Mode** (**Live** o **Test (sandbox)**), **API Token** |
| PayPal (iglesias existentes) | **ID de cliente**, **Secreto de cliente** |

Los campos secretos no se vuelven a mostrar después de guardar; aparecen como `********`. Deje un campo secreto en blanco para conservar el valor guardado, o pegue una clave nueva para reemplazarlo. La primera vez que elija un proveedor, y cada vez que cambie de un proveedor a otro, la clave secreta es obligatoria, y B1 no guarda si falta: "Introduzca la clave secreta/privada de este proveedor antes de guardar."

Para Kingdom Funding, Paystack y PawaPay se muestra una **URL de webhook** debajo de la frase del proveedor, con un botón para copiarla; péguela en el panel de su proveedor para que B1 se entere de los pagos completados y recurrentes. Si falta la **Webhook Key** de Kingdom Funding, una advertencia indica que las actualizaciones de pago se están rechazando: ingrese la clave y guarde, luego use **Import Missing Gifts** para importar cualquier ofrenda de la que B1 no haya sido informada. Stripe no requiere un paso manual de webhook: B1 registra su propio webhook en Stripe al guardar, y por eso volver a guardar actualiza los eventos que Stripe envía (consulte [Ofrendas fallidas](failed-gifts.md)).

### Interruptor de comisión por transacción {#transaction-fee-switch}

El interruptor **Comisión por transacción** (su icono de ayuda dice "Obliga automáticamente a los usuarios a cubrir las comisiones de transacción") controla si cubrir la comisión de procesamiento es una decisión del donante o es obligatoria:

- **Desactivado** (por defecto) -- el formulario de donación muestra una casilla: "Generosamente añadiré ... para cubrir las comisiones de transacción, para que ustedes se queden con el 100% de mi donación." El donante decide.
- **Activado** -- la comisión siempre se añade. El formulario muestra "Se aplican comisiones de transacción de ..." sin casilla, y el **Monto total de la donación** incluye la comisión.

En ambos casos, la comisión se calcula con las tarifas de [Comisiones y estados](#fees-and-statements), el regalo se registra por el monto del fondo que eligió el donante, y el cargo adicional aparece como **Comisión por transacción** en el correo de agradecimiento del donante. B1 no se queda con ninguna parte.

### Moneda {#currency}

La moneda en la que su iglesia recibe y registra las donaciones. Con un proveedor elegido, la lista contiene las monedas que admite ese proveedor, y una nota le recuerda activar la misma moneda en el panel del proveedor. Con **Ninguno**, se listan todas las monedas con la nota "La moneda en la que su iglesia registra las donaciones." Consulte [Elegir su moneda](online-giving-setup.md#choosing-your-currency) y [Compatibilidad con múltiples monedas](multi-currency.md).

## Comisiones y estados {#fees-and-statements}

### Tarifas de procesamiento {#processing-fee-rates}

Estas tarifas se usan para calcular la comisión que se muestra a los donantes (y a los registros de pago de eventos). Los campos que aparecen dependen del proveedor:

| Proveedor | Campos | Valores iniciales |
|----------|--------|-----------------|
| Stripe | **Tarifa fija [ Tarjeta de crédito ]**, **Comisión por transacción [ Tarjeta de crédito ]** (porcentaje) | La tarifa estándar de Stripe para su moneda, por ejemplo 0.30 y 2.9 en USD |
| Stripe, solo USD | **Tarifa fija [ ACH ]** (porcentaje), **Límite máximo [ ACH ]** (monto) | 0.8 y 5 |
| PayPal | **Tarifa fija [ PayPal ]**, **Comisión por transacción [ PayPal ]** | 0.30 y 2.9 |
| Kingdom Funding | **Tarifa fija [ Kingdom Funding ]**, **Comisión por transacción [ Kingdom Funding ]** | 0.30 y 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | Vacío (no se ofrece ninguna comisión hasta que ingrese sus tarifas) |
| Kingdom Funding, ofrendas bancarias | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | Vacío (las ofrendas bancarias usan las tarifas de tarjeta de Kingdom Funding) |

La comisión con tarjeta se calcula de modo que su iglesia reciba el regalo completo después de que el procesador tome su parte: `(gift + flat rate) / (1 − percent) − gift`. Para un regalo con tarjeta de 100.00 con 0.30 y 2.9%, se le pide al donante 3.30. La comisión ACH de Stripe se calcula de la misma forma a partir del porcentaje ACH (sin monto fijo) y luego se limita al **Límite máximo**: un regalo bancario de 100.00 con 0.8% se le pide como 0.81. Si ha negociado tarifas con su proveedor, introdúzcalas aquí para que el monto que pide a los donantes coincida con lo que se le cobra. Al borrar un campo se restaura el valor predeterminado.

### Tarifas de banco (ACH) de Kingdom Funding {#kingdom-funding-ach-fees}

Con Kingdom Funding, los regalos con tarjeta usan **Flat Rate [ Kingdom Funding ]** y **Transaction Fee [ Kingdom Funding ]**, y los regalos con cuenta bancaria (ACH) usan **Flat Rate [ Kingdom Funding ACH ]** y **Transaction Fee [ Kingdom Funding ACH ]**. El texto de ayuda bajo los campos lo resume: "Deje los campos ACH vacíos para cobrar la comisión de tarjeta, o escriba 0 para no cobrar comisión."

- **Vacío** (predeterminado) -- esa parte de la comisión bancaria usa el valor de tarjeta, que aparece en gris dentro del campo vacío. Cada campo ACH se rige por sí mismo, así que puede definir solo el porcentaje y conservar la tarifa fija de tarjeta.
- **0** -- sin comisión para esa parte. Escriba 0 en ambos campos ACH para no cobrar ninguna comisión a los regalos bancarios.
- **Cualquier otro valor** -- se usa para los regalos bancarios en lugar del valor de tarjeta.

La comisión bancaria usa la misma fórmula que la comisión de tarjeta, de modo que la iglesia reciba el regalo completo. Por ejemplo, con **Transaction Fee [ Kingdom Funding ACH ]** en 3 y **Flat Rate [ Kingdom Funding ACH ]** en 0, a un regalo bancario de 100.00 se le pide 3.09. En el formulario de ofrendas, la comisión sigue la elección **Card** / **Bank (ACH)** del donante y se recalcula cuando cambia.

:::info
Cambiar la **Moneda** vuelve a llenar los campos de tarifa con tarjeta con las tarifas estándar del proveedor para esa moneda, pero solo si nunca ha guardado sus propios valores. Las tarifas que ya guardó se conservan.
:::

### Campos de estados {#statement-fields}

El resto de la sección controla los estados de donación impresos y lo que los miembros ven de su propio historial:

- **Formato del estado** -- **Estándar**, **Canadá - recibo oficial de la CRA**, **Australia** o **Nueva Zelanda**. Consulte [Formatos de recibo para Canadá, Australia y Nueva Zelanda](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **ID fiscal** (con la etiqueta **Número de registro de la CRA**, **ABN** o **Número de registro de organización benéfica de NZ** para esos formatos) y **Dirección de la organización** -- consulte [ID fiscal y dirección de la organización](giving-statements.md#tax-id-and-organization-address).
- **Nombre del firmante autorizado** y, para Canadá, **Ciudad de emisión** -- solo se muestran para los formatos de cada país.
- **Historial de donaciones del miembro** -- **Todos los años**, **Hasta 2025** (u otro año), u **Oculto**. Consulte [Lo que los miembros ven en B1.church](giving-statements.md#what-members-see-in-b1church).
- **El año del estado comienza en** -- el primer mes de su año de estados; **Enero** a menos que su año fiscal sea diferente. Consulte [Mes de inicio del año de estados](giving-statements.md#statement-year-start-month).
- **Descargo fiscal** -- su propio texto en lugar de la frase "sin bienes ni servicios". Consulte [Descargo fiscal](giving-statements.md#tax-disclaimer).
- **Nota de donación** -- se imprime al final de los estados y se muestra en las páginas de donaciones de los miembros, por ejemplo su política de reembolsos.

## Privacidad de donaciones {#giving-privacy}

**Privacidad de donaciones** es una sección propia en la lista de Configuración, justo debajo de **Donaciones**. Su único interruptor, **Ocultar donaciones en los registros de personas hasta hacer clic**, mantiene los montos fuera del registro de la persona hasta que alguien con acceso a las donaciones hace clic en **Mostrar donaciones**. La fila de resumen de la sección dice **Mostrado** u **Oculto hasta hacer clic**. Consulte [Privacidad de donaciones](../settings/church-settings.md#giving-privacy) para ver el procedimiento, y [Donaciones en el registro de una persona](person-giving.md) para ver cómo se ve la tarjeta en cualquiera de los dos casos.

## Artículos relacionados {#related-articles}

- [Configuración de donación en línea](online-giving-setup.md): conexión paso a paso con el proveedor
- [Estados de donación](giving-statements.md): las configuraciones de estados en detalle
- [Compatibilidad con múltiples monedas](multi-currency.md): cómo afecta la configuración de moneda a los totales
- [Configuración de la iglesia](../settings/church-settings.md): el resto de la página de Configuración

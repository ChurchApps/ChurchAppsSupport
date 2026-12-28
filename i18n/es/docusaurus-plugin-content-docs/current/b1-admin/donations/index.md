---
title: "Donaciones"
description: "Registre, organice e informe las ofrendas de la iglesia en B1 Admin, desde lotes, fondos y campañas hasta los estados de cuenta anuales y las donaciones en línea."
---

# Donaciones

<div class="article-intro">

La sección Donations de B1 Admin le ofrece todo lo necesario para administrar las ofrendas de su iglesia. Desde el registro de las ofrendas semanales hasta la generación de los estados de cuenta fiscales de fin de año, todas sus herramientas de donaciones están organizadas en un solo lugar para que pueda mantener el control de las finanzas de su iglesia.

</div>

## Subsecciones

Encontrará las siguientes páginas en la sección Donations:

### Summary

La página **Summary** ofrece una vista visual de toda la actividad de ofrendas. Muestra gráficos e informes filtrados para que pueda ver rápidamente las tendencias de donaciones en su iglesia. Consulte [Informes de donaciones](donation-reports.md) para más detalles sobre el uso del resumen y de las herramientas de informes.

### Batches

Los **[Lotes](batches.md)** le permiten agrupar donaciones; por ejemplo, todos los cheques y el efectivo recolectados durante la ofrenda de un domingo. Cada lote registra su cantidad de donaciones y su monto total para facilitar la conciliación. Una vez contado un lote, alguien con el permiso **Edit Donations** puede cerrarlo para que los voluntarios que cuentan ya no puedan modificarlo. Los voluntarios con solo el permiso **Enter Donations** ven los lotes abiertos, los abren e ingresan ofrendas en ellos, sin ver los lotes cerrados ni el resto de la sección de Donations.

### Funds

Los **[Fondos](funds.md)** clasifican sus donaciones según su propósito. Ejemplos comunes son el Fondo General, el Fondo de Construcción y Misiones. Puede marcar cada fondo como deducible de impuestos o no.

### Campaigns

Las **[Campañas](campaigns.md)** dan seguimiento a una campaña de recaudación de fondos hacia una meta, con las promesas de los miembros junto con las ofrendas reales al fondo de la campaña.

### Giving Statements

La página **[Giving Statements](giving-statements.md)** genera los estados de cuenta de donaciones de fin de año para sus donantes. Puede descargar archivos CSV individuales o imprimir todos los estados a la vez.

### Failed Gifts

Las **[Ofrendas fallidas](failed-gifts.md)** enumera las donaciones recurrentes en línea que la pasarela de pago no pudo cobrar, con el donante, el monto, la fecha y el mensaje de la pasarela, y un botón **Retry**. B1 recuerda al donante por correo electrónico mientras la donación siga sin pagar.

### Import Missing Gifts

Si acepta donaciones en línea a través de Stripe o Kingdom Funding, la herramienta **[Importar donaciones faltantes](stripe-import.md)** le permite traer las donaciones que la pasarela recibió pero que B1 Admin nunca registró, para que todo esté en un solo sistema.

## Donaciones en el registro de una persona

Fuera de la sección Donations, cada registro de persona en **People** tiene una tarjeta **Donations** con las ofrendas de este año y una vista completa de donaciones detrás de ella: cada donación registrada, un **Statement** imprimible para cualquier año, una exportación **CSV** y herramientas para dar en nombre del donante y administrar sus donaciones recurrentes y métodos de pago guardados. Consulte [Donaciones en el registro de una persona](person-giving.md).

## Donaciones en línea

B1 Admin se integra con **Stripe**, **Kingdom Funding**, **Paystack** y **PawaPay** (dinero móvil) para aceptar donaciones en línea. Una vez configurado, los miembros pueden dar a través de su sitio B1.church y esas donaciones aparecen automáticamente en sus registros. Consulte [Configuración de donaciones en línea](online-giving-setup.md) para comenzar, y la [Referencia de configuración de donaciones](giving-settings.md) para saber qué hace cada campo en **Settings > Giving**.

## Quién puede ver qué {#who-can-see-what}

El acceso a la sección Donations está controlado por los permisos de **Donations** en [Roles y permisos](../settings/roles-permissions.md):

| Página o acción | Permiso necesario |
|----------------|-------------------|
| Panel **Summary**, lista de **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Vista **Lapsed Givers**, las donaciones en la página Giving Statements | **View Donations** |
| Lista de **Batches** | **View Donation Summaries**; **Enter Donations** por sí solo ve solo los lotes abiertos, sin **Print** ni **Export** |
| Abrir un lote y ver sus donaciones | **View Donations**, o **Enter Donations** mientras el lote esté abierto |
| La página de detalle de un fondo, el **Giving Link** de un fondo, imprimir un recibo, **Print** de todos los lotes | **View Donations** |
| Agregar lotes e ingresar donaciones en lotes abiertos | **Enter Donations** (o **Edit Donations**) |
| Cerrar o reabrir un lote, eliminar un lote, editar fondos y campañas, agregar promesas, reembolsar, **Log a gift**, dar en nombre de un donante | **Edit Donations** |
| Página **Failed Gifts** | **View Donations**; **Retry** necesita **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, y el proveedor de la iglesia debe ser Stripe o Kingdom Funding |
| Donaciones en el registro de una persona | **View Donations**; **Log a gift** necesita **Edit Donations** |
| **Settings > Giving** y **Giving privacy** | **Edit Settings** |

Quien tenga **Enter Donations** pero no **View Donation Summaries** solo ve **Batches** en el menú de Donations, y únicamente los lotes que todavía están abiertos.

:::tip
Si es nuevo en las donaciones de B1 Admin, comience [configurando sus fondos](funds.md), luego [cree su primer lote](batches.md) y [registre las donaciones](recording-donations.md) en él.
:::

## Próximos pasos

- [Registrar donaciones](recording-donations.md): ingrese donaciones en un lote
- [Donaciones en el registro de una persona](person-giving.md): el historial de un donante, su estado de cuenta, donaciones recurrentes y métodos de pago
- [Lotes de donaciones](batches.md): organice las donaciones en grupos
- [Administrar fondos](funds.md): configure y administre las categorías de ofrendas
- [Campañas y promesas](campaigns.md): dé seguimiento a una meta de recaudación y a las promesas de los miembros
- [Estados de cuenta de donaciones](giving-statements.md): genere los estados fiscales para los donantes
- [Online Giving Setup](online-giving-setup.md) -- conecte Stripe, Kingdom Funding, Paystack o PawaPay
- [Referencia de configuración de donaciones](giving-settings.md): cada campo en Settings > Giving
- [Ofrendas fallidas](failed-gifts.md) -- reintente cargos recurrentes rechazados y dé seguimiento a los donantes
- [Soporte multimoneda](multi-currency.md): donaciones y totales en más de una moneda
- [Importar donaciones faltantes](stripe-import.md): importe transacciones en línea
- [Informes de donaciones](donation-reports.md): vea y filtre los resúmenes de donaciones

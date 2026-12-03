---
title: "Donaciones"
description: "Registre, organice e informe sobre las donaciones de la iglesia en B1 Admin, desde lotes, fondos y campañas hasta los estados de fin de año y los donativos en línea."
---

# Donaciones

<div class="article-intro">

La sección de Donaciones en B1 Admin le proporciona todo lo necesario para administrar las donaciones de su iglesia. Desde el registro de las ofrendas semanales hasta la generación de los estados fiscales de fin de año, todas sus herramientas de donación están organizadas en un solo lugar para que pueda mantener el control de las finanzas de su iglesia.

</div>

## Subsecciones {#sub-sections}

En la sección de Donaciones encontrará las siguientes páginas:

### Resumen {#summary}

La página **Resumen** le ofrece una vista visual de toda la actividad de donación. Muestra gráficos e informes filtrados para que pueda ver rápidamente las tendencias de donación en su iglesia. Consulte [Informes de donaciones](donation-reports.md) para más detalles sobre el uso de las herramientas de resumen e informes.

### Lotes {#batches}

Los **[Lotes](batches.md)** le permiten agrupar donaciones; por ejemplo, todos los cheques y el efectivo recolectados durante la ofrenda del domingo. Cada lote registra su número de donaciones y su monto total para facilitar la conciliación. Una vez contado un lote, alguien con **Editar donaciones** puede cerrarlo para que los voluntarios que cuentan ya no puedan modificarlo. Los voluntarios que solo tienen el permiso **Ingresar donaciones** ven los lotes abiertos, pueden abrirlos e ingresar donativos en ellos, sin ver los lotes cerrados ni el resto de la sección de Donaciones.

### Fondos {#funds}

Los **[Fondos](funds.md)** clasifican sus donaciones según su propósito. Ejemplos comunes son el Fondo General, el Fondo para el edificio y Misiones. Puede marcar cada fondo como deducible de impuestos o no.

### Campañas {#campaigns}

Las **[Campañas](campaigns.md)** dan seguimiento a una colecta de fondos hacia una meta, con las promesas de los miembros junto con los donativos reales al fondo de la campaña.

### Estados de donación {#giving-statements}

La página **[Estados de donación](giving-statements.md)** genera los estados de donación de fin de año para sus donantes. Puede descargar archivos CSV individuales o imprimir todos los estados a la vez.

### Donativos fallidos {#failed-gifts}

**[Donativos fallidos](failed-gifts.md)** enumera los donativos en línea recurrentes que la pasarela de pagos no pudo cobrar, con el donante, el monto, la fecha y el mensaje de la pasarela, además de un botón **Reintentar**. B1 recuerda al donante por correo electrónico mientras el donativo siga sin pagarse.

### Importación de Stripe {#stripe-import}

Si acepta donaciones en línea a través de Stripe, la herramienta de **[Importación de Stripe](stripe-import.md)** le permite traer esas transacciones a B1 Admin para que todo esté en un solo sistema.

## Donaciones en el registro de una persona

Fuera de la sección de Donaciones, cada registro de persona en **Personas** tiene una tarjeta **Donaciones** con las donaciones de este año y una vista completa detrás de ella: todos los donativos registrados, un **Estado de donación** imprimible para cualquier año, una exportación **CSV**, y herramientas para dar en nombre del donante y administrar sus donativos recurrentes y métodos de pago guardados. Consulte [Donaciones en el registro de una persona](person-giving.md).

## Donación en línea {#online-giving}

B1 Admin se integra con **Stripe**, **Kingdom Funding** y **Paystack** para aceptar donaciones en línea. Una vez configurado, los miembros pueden donar a través de su sitio de B1.church y esas donaciones aparecen automáticamente en sus registros. Consulte [Configuración de donación en línea](online-giving-setup.md) para comenzar, y la [Referencia de configuración de donaciones](giving-settings.md) para saber qué hace cada campo en **Configuración > Donaciones**.

## Quién puede ver qué {#who-can-see-what}

El acceso a la sección de Donaciones se controla con los permisos de **Donaciones** en [Roles y permisos](../settings/roles-permissions.md):

| Página o acción | Permiso necesario |
|-----------------|-------------------|
| Panel de **Resumen**, lista de **Fondos**, **Campañas**, **Estados de donación** | **Ver resúmenes de donaciones** |
| Vista de **Donantes inactivos**, los donativos de la página de Estados de donación | **Ver donaciones** |
| Lista de **Lotes** | **Ver resúmenes de donaciones**; **Ingresar donaciones** por sí solo ve solo los lotes abiertos, sin **Imprimir** ni **Exportar** |
| Abrir un lote y ver sus donativos | **Ver donaciones**, o **Ingresar donaciones** mientras el lote esté abierto |
| La página de detalle de un fondo, el **Enlace de donación** de un fondo, imprimir un recibo, **Imprimir** todos los lotes | **Ver donaciones** |
| Añadir lotes e ingresar donativos en lotes abiertos | **Ingresar donaciones** (o **Editar donaciones**) |
| Cerrar o reabrir un lote, eliminar un lote, editar fondos y campañas, añadir promesas, reembolsar, **Registrar un donativo**, dar en nombre de un donante | **Editar donaciones** |
| Página de **Donativos fallidos** | **Ver donaciones**; **Reintentar** requiere **Editar donaciones** |
| **Importación de Stripe** | **Editar donaciones**, y el proveedor de la iglesia debe ser Stripe |
| Donativos en el registro de una persona | **Ver donaciones**; **Registrar un donativo** requiere **Editar donaciones** |
| **Configuración > Donaciones** y **Privacidad de donaciones** | **Editar configuración** |

Quien tenga **Ingresar donaciones** pero no **Ver resúmenes de donaciones** solo ve **Lotes** en **Donaciones** en el menú, y solo los lotes que siguen abiertos.

:::tip
Si es nuevo en las donaciones en B1 Admin, comience por [configurar sus fondos](funds.md), luego [cree su primer lote](batches.md) y [registre las donaciones](recording-donations.md) en él.
:::

## Próximos pasos {#next-steps}

- [Registrar donaciones](recording-donations.md): ingrese donaciones en un lote
- [Donaciones en el registro de una persona](person-giving.md): el historial de un donante, sus estados, donativos recurrentes y métodos de pago
- [Lotes de donaciones](batches.md): organice las donaciones en grupos
- [Administrar fondos](funds.md): configure y administre las categorías de donación
- [Campañas y promesas](campaigns.md): dé seguimiento a una meta de recaudación y a las promesas de los miembros
- [Estados de donación](giving-statements.md): genere los estados fiscales para los donantes
- [Configuración de donación en línea](online-giving-setup.md): conecte Stripe, Kingdom Funding o Paystack
- [Referencia de configuración de donaciones](giving-settings.md): cada campo en Configuración > Donaciones
- [Donativos recurrentes fallidos](failed-gifts.md): reintente cargos rechazados y dé seguimiento a los donantes
- [Soporte multimoneda](multi-currency.md): donativos y totales en más de una moneda
- [Importación de Stripe](stripe-import.md): importe las transacciones en línea
- [Informes de donaciones](donation-reports.md): vea y filtre los resúmenes de donaciones

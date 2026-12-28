---
title: "Guía: configurar las donaciones en línea"
description: "Configure las donaciones en línea en B1 Admin creando fondos de donación, conectando Stripe y agregando una página de donaciones a su sitio web de B1.church para los miembros."
---

# Configurar las donaciones en línea

<div class="article-intro">

Siga cada paso necesario para aceptar donaciones en línea en su iglesia -- desde crear fondos de donación, hasta conectar Stripe para el procesamiento de pagos y compartir la página de donaciones con su congregación. Al terminar, los miembros podrán dar en línea a través de su sitio web y de su aplicación móvil.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Cuenta de B1 Admin con acceso de administrador -- vea [Roles y permisos](../people/roles-permissions.md)
- Una cuenta de Stripe (cree una gratis en [stripe.com](https://stripe.com) si la necesita)

</div>

## Paso 1: crear fondos de donación

Los fondos son las categorías a las que pueden donar las personas. Necesita al menos un fondo antes de poder aceptar donaciones.

Siga la guía de [Fondos](../donations/funds.md) para configurar sus categorías de donación:

1. En el [menú Jump](../introduction.md#getting-around-with-the-jump-menu), elija **Donaciones > Fondos** y haga clic en **Agregar fondo**
2. Cree sus fondos más comunes (por ejemplo, "Fondo general", "Fondo para edificios", "Misiones")
3. Marque **Deducible de impuestos** en los fondos cuyas donaciones deben aparecer en los estados de donaciones de fin de año, y deje marcada **Visible para donantes** en los fondos que los donantes deben poder elegir en línea
4. Opcionalmente, agregue una **Descripción** a cada fondo. Los donantes la ven debajo del fondo en el formulario de donación

:::tip
Puede agregar más fondos en cualquier momento. Comience con sus categorías de donación más comunes.
:::

## Paso 2: conectar Stripe

Stripe maneja todo el procesamiento de pagos. Conectará su cuenta de Stripe a B1 Admin para que las donaciones lleguen a su cuenta bancaria.

Siga la guía de [Configuración de donaciones en línea](../donations/online-giving-setup.md) para conectar Stripe:

1. Inicie sesión en su panel de Stripe y vaya a **Desarrolladores > Claves de API** para encontrar su clave publicable y su clave secreta
2. En B1 Admin, vaya a **Configuración**, haga clic en **Editar** en la sección **Donaciones** y configure **Proveedor** como **Stripe**
3. Pegue la clave publicable en **Clave pública** y la clave secreta en **Clave secreta**, marque la **Moneda** y haga clic en **Guardar**

B1 también admite **Kingdom Funding**, **Paystack** (para iglesias en África) y **PawaPay** (dinero móvil en África) como proveedores de donaciones -- vea [Configuración de donaciones en línea](../donations/online-giving-setup.md).

:::warning
Stripe muestra su clave secreta solo una vez. Cópiela y guárdela antes de salir del panel de Stripe. Si la pierde, tendrá que generar una nueva.
:::

## Paso 3: agregar una página de donaciones a su sitio web

Facilite las donaciones agregando una página de donación a su sitio web de B1.

Siga las guías de [Configuración de donaciones en línea](../donations/online-giving-setup.md) y [Gestionar páginas](../website/managing-pages.md) para:

1. Agregar una pestaña **Donación** a su sitio de B1.church (o un elemento **Donación** a una página en el constructor de sitios web)
2. Su URL de donaciones será: `https://yoursubdomain.b1.church/donate`
3. Los miembros pueden dar sin iniciar sesión (página pública) o iniciar sesión para usar métodos de pago guardados e historial de donaciones
4. Para enviar a los donantes directamente a un fondo, haga clic en **Enlace de donación** en ese fondo en **Donaciones > Fondos** para copiar un enlace (o descargar un código QR) con el fondo y el monto preestablecidos. Para un enlace a la página de donaciones en sí, haga clic en **Enlace a la página de donaciones** en la parte superior de la página Fondos
5. Marque **Iniciar como donación recurrente** en cualquiera de los cuadros de diálogo para que el formulario se abra en **Recurrente**, por ejemplo, para una campaña de "dé mensualmente" (vea [Enlaces que inician en una donación recurrente](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Paso 4: hacer una donación de prueba

Antes de anunciarlo a su congregación, verifique que todo funcione.

1. Haga una pequeña donación de prueba para verificar que el flujo funciona de principio a fin
2. Verifique que la donación aparezca en B1 Admin en **Donaciones > Lotes**

:::tip
Para verificar sin cobros reales, puede guardar primero las claves de prueba de Stripe y luego reemplazarlas con sus claves reales en **Configuración > Donaciones** antes de anunciarlo a su congregación.
:::

## Paso 5: anunciarlo a su congregación

Difunda la noticia para que los miembros sepan que pueden dar en línea.

1. Comparta la URL de donaciones a través de su sitio web, boletines por correo electrónico, boletines de la iglesia y redes sociales
2. Los miembros también pueden dar a través de la [aplicación B1](../../b1-church/giving/index.md) -- la función de donaciones está incluida

:::info
Los miembros que inician sesión pueden guardar métodos de pago, configurar donaciones recurrentes y ver su historial de donaciones. Las donaciones anónimas también funcionan -- no se requiere inicio de sesión.
:::

## Paso 6: gestión continua

Mantenga sus registros de donaciones actualizados y genere informes durante todo el año.

1. Las donaciones en línea se registran automáticamente. Use [Importar donaciones faltantes](../donations/stripe-import.md) para capturar cualquier transacción de Stripe o Kingdom Funding que no se haya sincronizado -- haga clic en **Vista previa** para ver qué falta y luego en **Importar faltantes**
2. [Vea los informes de donaciones](../donations/donation-reports.md) en **Donaciones > Resumen** para seguir las tendencias de donación y los totales por fondo
3. Revise **Donaciones > Donaciones fallidas** para ver las donaciones recurrentes cuya tarjeta fue rechazada, y haga clic en **Reintentar** cuando el donante actualice su método de pago
4. [Genere los estados de donaciones de fin de año](../donations/giving-statements.md) para los registros fiscales de sus donantes

:::tip
Ejecute una vista previa de Importar donaciones faltantes antes de cerrar cada mes para que sus registros coincidan con su pasarela de pago. Vea la [Guía de informes de fin de año](./year-end-reports.md) para el proceso completo de fin de año.
:::

## ¡Listo!

Su iglesia ya acepta donaciones en línea. Los miembros pueden dar a través de su sitio web, la aplicación B1 o cualquier dispositivo con navegador web. Todas las donaciones se registran automáticamente en B1 Admin.

## Artículos relacionados

- [Fondos](../donations/funds.md) — crear y gestionar categorías de donación
- [Referencia de configuración de donaciones](../donations/giving-settings.md) — cada proveedor, tarifa y campo de estado, incluido el interruptor **Tarifa de transacción** que exige que los donantes cubran las comisiones
- [Ofrendas fallidas](../donations/failed-gifts.md) — qué sucede cuando se rechaza una tarjeta de donación recurrente
- [Lotes](../donations/batches.md) — organizar las donaciones en grupos
- [Registrar donaciones](../donations/recording-donations.md) — ingresar manualmente donaciones en efectivo y cheque
- [Importar donaciones faltantes](../donations/stripe-import.md) — traer transacciones en línea a B1 Admin
- [Informes de donaciones](../donations/donation-reports.md) — ver tendencias y totales de donaciones
- [Estados de donaciones](../donations/giving-statements.md) — generar estados fiscales de fin de año
- [Hacer donaciones](../../b1-church/giving/making-donations.md) — la experiencia de donación de los miembros en B1.church y en la aplicación B1

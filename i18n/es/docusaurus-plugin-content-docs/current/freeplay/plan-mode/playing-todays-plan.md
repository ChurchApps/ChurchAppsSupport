---
title: "Reproducir el plan de hoy"
description: "Use la pantalla Plan de hoy en un televisor con FreePlay: descargue el plan de servicio actual, presione Iniciar plan, sepa cómo se actualiza y desactive el modo plan cuando termine."
---

# Reproducir el plan de hoy

<div class="article-intro">

Cuando un televisor sigue un tipo de plan de B1 Admin, aparece un elemento **Plan de hoy** en la parte superior de la barra lateral. Abre la pantalla de descarga del plan, donde FreePlay obtiene los medios del plan actual y un voluntario presiona **Iniciar plan** cuando empieza la clase. Esta página cubre esa pantalla, cómo se mantiene actualizado el plan y cómo dejar de seguir un plan.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Vincule el televisor a un tipo de plan en B1 Admin. Consulte [Vincular su dispositivo](./device-pairing.md)
- Asegúrese de que haya un plan programado para ese tipo de plan en B1 Admin

</div>

## La pantalla Plan de hoy {#the-todays-plan-screen}

Seleccione **Plan de hoy** en la parte superior de la barra lateral. FreePlay carga el plan actual del tipo de plan del televisor y muestra:

- La imagen de portada del plan, cuando tiene una
- El **título** del plan (o **Plan de servicio** si no tiene) y su **fecha de servicio**
- **Descargando elemento X de Y** mientras los archivos del plan se guardan en el televisor
- El botón **Iniciar plan** una vez que se han descargado todos los archivos
- El número de versión de FreePlay en letra pequeña debajo

La barra lateral se oculta mientras esta pantalla está abierta para que el plan ocupe todo el televisor. Presione **Atrás** para abrirla.

:::tip
FreePlay también descarga el plan actual en segundo plano cada vez que se inicia la aplicación, así que los archivos normalmente están listos antes de que abra **Plan de hoy**.
:::

## Iniciar la reproducción {#starting-playback}

1. Espere a que aparezca **Iniciar plan**.
2. Presione **Seleccionar** en su control remoto.
3. El reproductor se abre con los elementos del plan en orden. Use el control remoto como se describe en [Reproducir contenido](../content-providers/playing-content.md). Presione **Arriba** para saltar a cualquier elemento, y **Atrás** para volver a la pantalla de descarga del plan.

## Cómo se mantiene actualizado el plan {#how-the-plan-stays-current}

- Mientras la pantalla **Plan de hoy** está abierta, FreePlay vuelve a revisar el plan cada hora y descarga cualquier cambio.
- Cada semana, cuando B1 Admin tiene un nuevo plan actual para el tipo de plan, el televisor lo recibe por sí solo. Nadie necesita volver a vincular el televisor.
- Los planes descargados también aparecen en **Configuración > Descargas**, para que pueda volver a reproducir un plan o eliminarlo. Consulte [Descargas y almacenamiento](../getting-started/downloads-and-storage.md).

## Si el plan no se carga {#if-the-plan-wont-load}

- **No se pudo cargar el plan** con **Asegúrese de que haya un plan programado para este tipo de plan** significa que B1 Admin no tiene un plan actual para ese tipo de plan. Programe uno y luego seleccione **Intentar de nuevo**.
- **Sin conexión: el acceso a Internet no está disponible actualmente** significa que el televisor no puede llegar a Internet. Si el plan se descargó antes, presione **Iniciar** para reproducirlo de todos modos. Consulte [Solución de problemas de FreePlay](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable).

## Conectar B1.Church como proveedor {#connecting-b1church-as-a-provider}

El proveedor de contenido B1.Church ofrece el mismo plan actual sin el flujo de código de vinculación:

1. Abra **Configuración > Proveedores** y seleccione **B1.Church**.
2. Siga los pasos de **Conectar con B1.Church** en pantalla (escanee el código QR o visite la dirección que se muestra, e introduzca el código). Consulte [Conectar con proveedores](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Si la aprobación en B1 Admin también asigna un tipo de plan a este televisor, FreePlay muestra **¡Conectado!** y abre la pantalla de descarga del plan. A partir de ese momento, **Plan de hoy** aparece en la barra lateral.

Una vez conectado B1.Church, su pantalla **Configuración del proveedor** tiene un interruptor **Descargar automáticamente la lección de hoy** (*Usar este proveedor como fuente de la lección de hoy y descargar los archivos por adelantado*). Al activarlo, B1.Church se convierte en la fuente de **Plan de hoy** y descarga el plan actual de inmediato. Este interruptor solo aparece para B1.Church, porque es el único proveedor en el televisor que puede proporcionar un plan.

## Desactivar el modo plan {#turning-plan-mode-off}

El modo plan no tiene un botón para desvincular en el televisor; la fila **Vincular a un calendario** en **Configuración** sigue mostrando **No vinculado** mientras el televisor sigue un plan. Para dejar de seguir un plan:

- **En B1 Admin**, quite la pantalla de **Perfil > Dispositivos**. El televisor deja de recibir planes para ese tipo de plan.
- **En el televisor**, si B1.Church está conectado como proveedor, abra **Configuración > Proveedores > B1.Church** y desactive **Descargar automáticamente la lección de hoy**. FreePlay olvida el plan actual y **Plan de hoy** sale de la barra lateral.
- **Vincule el televisor a un calendario en su lugar.** Un televisor vinculado a un calendario siempre se abre en el reproductor programado. Consulte [Vincular una pantalla](../scheduled-mode/pairing-a-screen.md).

## Artículos relacionados {#related-articles}

- **[Vincular su dispositivo](./device-pairing.md)**: vincule el televisor a un tipo de plan con el código de cuatro letras
- **[Reproducir contenido](../content-providers/playing-content.md)**: controles remotos durante la reproducción
- **[Programar el calendario](../scheduled-mode/scheduling-the-calendar.md)**: reproduzca el plan actual a una hora establecida sin que nadie presione Iniciar

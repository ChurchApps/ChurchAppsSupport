---
title: "Reproducir el plan de hoy"
description: "Use la pantalla Plan de hoy en un TV de FreePlay: descargue el plan de servicio actual, presione Iniciar plan, sepa cómo se actualiza y desactive el Modo Plan cuando termine."
---

# Reproducir el plan de hoy

<div class="article-intro">

Cuando un TV sigue un tipo de plan de B1 Admin, un elemento **Plan de hoy** aparece en la parte superior de la barra lateral. Abre la pantalla de descarga del plan, donde FreePlay obtiene los medios del plan actual y un voluntario presiona **Iniciar plan** cuando empieza la clase. Esta página cubre esa pantalla, cómo se mantiene actualizado el plan y cómo dejar de seguir un plan.

</div>

## Video de capacitación

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Empareje el TV con un tipo de plan en B1 Admin. Vea [Emparejar su dispositivo](./device-pairing.md)
- Asegúrese de que haya un plan programado para ese tipo en B1 Admin

</div>

## La pantalla Plan de hoy

Seleccione **Plan de hoy** en la parte superior de la barra lateral. FreePlay carga el plan actual para el tipo de plan del TV y muestra:

- La imagen de portada del plan, cuando tiene una
- El **título** del plan (o **Plan de servicio** si no tiene uno) y su **fecha de servicio**
- **Descargando elemento X de Y** mientras los archivos del plan se guardan en el TV
- El botón **Iniciar plan** una vez que todos los archivos están descargados
- El número de versión de FreePlay en letra pequeña debajo

La barra lateral se oculta mientras esta pantalla está abierta para que el plan ocupe todo el TV. Presione **Atrás** para abrirla.

:::tip
FreePlay también descarga el plan actual en segundo plano cada vez que se inicia la aplicación, así que los archivos normalmente están listos antes de que abra **Plan de hoy**.
:::

## Iniciar la reproducción

1. Espere a que aparezca **Iniciar plan**.
2. Presione **Seleccionar** en su control remoto.
3. El reproductor se abre con los elementos del plan en orden. Use el control remoto como se describe en [Reproducir contenido](../content-providers/playing-content.md). Presione **Arriba** para saltar a cualquier elemento, y **Atrás** para volver a la pantalla de descarga del plan.

## Cómo se mantiene actualizado el plan

- Mientras la pantalla **Plan de hoy** está abierta, FreePlay vuelve a revisar el plan cada hora y descarga lo que haya cambiado.
- Cada semana, cuando B1 Admin tiene un nuevo plan actual para el tipo de plan, el TV lo toma por sí mismo. No es necesario volver a emparejar el TV.
- Los planes descargados también aparecen en **Configuración > Descargas**, para que pueda volver a reproducir un plan o eliminarlo. Vea [Descargas y almacenamiento](../getting-started/downloads-and-storage.md).

## Si el plan no se carga

- Si el televisor ya tiene un plan guardado, ofrece ese con la nota **No se pudo buscar un plan más reciente. Este es el plan guardado en este televisor.**
- **No se pudo cargar el plan** con **Asegúrese de que haya un plan programado para este tipo de plan** significa que B1 Admin no tiene un plan actual para ese tipo. Programe uno y luego seleccione **Intentar de nuevo**.
- **Sin conexión** (**El acceso a internet no está disponible actualmente**) significa que el TV no puede llegar a internet. Si el plan se descargó antes, presione **Reproducir contenido descargado** para reproducirlo de todas formas. Vea [Solución de problemas de FreePlay](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## Conectar B1.Church como proveedor {#connecting-b1church-as-a-provider}

El proveedor de contenido B1.Church ofrece el mismo plan actual sin el flujo de código de emparejamiento:

1. Abra **Configuración > Proveedores** y seleccione **B1.Church**.
2. Siga los pasos **Conectar a B1.Church** en pantalla (escanee el código QR o visite la dirección que se muestra, e ingrese el código). Vea [Conectarse a los proveedores](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Si la aprobación en B1 Admin también asigna un tipo de plan a este TV, FreePlay muestra **¡Conectado!** y abre la pantalla de descarga del plan. **Plan de hoy** aparece en la barra lateral desde ese momento.

Una vez conectado B1.Church, su pantalla **Configuración del proveedor** tiene un interruptor **Descargar automáticamente la lección de hoy** (*Usar este proveedor como fuente de la lección de hoy y descargar los archivos por adelantado*). Al activarlo, B1.Church se convierte en la fuente de **Plan de hoy** y descarga el plan actual de inmediato. Este interruptor solo se muestra para B1.Church, porque es el único proveedor del TV que puede proporcionar un plan.

## Desactivar el Modo Plan

El Modo Plan del TV no tiene un botón para desvincular; la fila **Emparejar con un calendario** en **Configuración** sigue diciendo **No emparejado** mientras el TV sigue un plan. Para dejar de seguir un plan:

- **En B1 Admin**, quite la pantalla de **Perfil > Dispositivos**. El TV deja de recibir planes para ese tipo de plan.
- **En el TV**, si B1.Church está conectado como proveedor, abra **Configuración > Proveedores > B1.Church** y desactive **Descargar automáticamente la lección de hoy**. FreePlay olvida el plan actual y **Plan de hoy** sale de la barra lateral.
- **Empareje el TV a un calendario en su lugar.** Un TV emparejado a un calendario siempre se abre en el reproductor programado. Vea [Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md).

## Artículos relacionados

- **[Emparejar su dispositivo](./device-pairing.md)**: empareje el TV con un tipo de plan usando el código de cuatro letras
- **[Reproducir contenido](../content-providers/playing-content.md)**: controles remotos durante la reproducción
- **[Programar el calendario](../scheduled-mode/scheduling-the-calendar.md)**: reproduzca el plan actual a una hora establecida sin que nadie presione Iniciar

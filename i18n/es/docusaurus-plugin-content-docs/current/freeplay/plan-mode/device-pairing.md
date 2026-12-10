---
title: "Emparejar su dispositivo"
description: "Empareje un televisor FreePlay con un tipo de plan en B1 Admin usando un código de cuatro letras que se muestra en pantalla, y luego descargue los medios del plan para la reproducción en Modo de plan."
---

# Emparejar su dispositivo

<div class="article-intro">

Para usar el Modo de plan, empareja su televisor con un tipo de plan en B1 Admin. FreePlay muestra un código corto de emparejamiento en el televisor. Usted introduce ese código en B1 Admin y elige el tipo de plan que debe seguir, y el televisor recibe automáticamente el contenido de ese plan cada semana.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale FreePlay y ábralo. Vea [Primeros pasos](../getting-started/index.md)
- Tenga acceso a **B1 Admin** en una computadora o teléfono para completar el emparejamiento

</div>

## Generar el código de emparejamiento

1. En el televisor, abra **Settings** al final de la barra lateral.
2. Seleccione **Pair to a calendar**.
3. FreePlay muestra un código de emparejamiento de cuatro letras en letras grandes, junto a un código QR.
4. Debajo del código, un indicador pulsante **Waiting for confirmation** muestra que FreePlay está esperando que termine el emparejamiento.

El mismo código funciona para el [Modo programado](../scheduled-mode/index.md) en FreePlay Admin y para el Modo de plan en B1 Admin. El código QR y la dirección **freeplay.church/pair** que aparecen en la pantalla abren FreePlay Admin. Para el Modo de plan, ignórelos e introduzca el código en B1 Admin como se describe a continuación.

## Introducir el código en B1 Admin

1. En B1 Admin, vaya a **Profile** > **Devices** y haga clic en **Add Screen**.
2. Escriba las cuatro letras que aparecen en el televisor en **Pairing Code**.
3. En **Show Plans For**, elija el tipo de plan que debe seguir esta pantalla, por ejemplo "Sunday Service".
4. Guarde.

FreePlay revisa cada pocos segundos si el emparejamiento ya se completó. Cuando B1 Admin lo confirma, el televisor muestra **Connected!** y pasa a la pantalla de descarga del plan.

## Descargar el contenido del plan

Después del emparejamiento, FreePlay carga el plan actual de ese tipo de plan. Muestra:

- El nombre del plan y la fecha del servicio
- El nombre de la lección, si el plan incluye contenido de lección
- Un indicador de progreso que muestra **Downloading item X of Y**

Cuando se han descargado todos los archivos de medios, aparece el botón **Start Plan**. Presione **Select** en su control remoto para iniciar la reproducción.

:::tip
El plan se actualiza automáticamente cada hora mientras esta pantalla esté abierta, y otra vez cada vez que FreePlay se inicia. Si alguien actualiza el plan durante el día, FreePlay recoge los cambios por sí solo. Vea [Reproducir el plan de hoy](./playing-todays-plan.md) para el resto de esta pantalla.
:::

Si el televisor no puede conectarse a internet, FreePlay muestra **You're offline** e **Internet access is currently unavailable** en su lugar. Cuando el plan se descargó antes, un botón **Play Downloaded Content** le permite reproducirlo de todos modos.

## Si el emparejamiento falla

Si FreePlay no puede generar un código de emparejamiento (por ejemplo, por un problema de red), verá un mensaje de error con un botón **Try Again**. Asegúrese de que el televisor esté conectado a internet e intente de nuevo.

:::warning
Los códigos de emparejamiento caducan después de 15 minutos. FreePlay muestra un código nuevo por sí solo cuando vence el anterior, y en cualquier momento puede seleccionar **Generate New Code**. Si el código que introdujo no funciona, use el que el televisor muestra ahora.
:::

## Artículos relacionados

- **[Descripción del Modo de plan](./index.md)** - En qué se diferencia el Modo de plan del Modo programado
- **[Reproducir el plan de hoy](./playing-todays-plan.md)** - Iniciar el plan, mantenerlo actualizado y desactivar el Modo de plan
- **[Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md)** - Emparejar el mismo televisor con un calendario en FreePlay Admin
- **[Reproducir contenido](../content-providers/playing-content.md)** - Controles del reproductor para la reproducción del plan

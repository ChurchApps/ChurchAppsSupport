---
title: "Emparejar tu dispositivo"
description: "Vincula un TV FreePlay a un tipo de plan en B1 Admin con el código de cuatro letras de la pantalla y descarga los medios para el Modo Plan."
---

# Emparejar tu dispositivo

<div class="article-intro">

Para usar el modo plan, empareja tu televisor con un tipo de plan en B1 Admin. FreePlay muestra un código de emparejamiento corto en el televisor. Introduces ese código en B1 Admin y eliges el tipo de plan que debe seguir, y el televisor recibe automáticamente el contenido de ese plan cada semana.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instala y abre FreePlay. Consulta [Primeros pasos](../getting-started/index.md)
- Ten acceso a **B1 Admin** desde una computadora o un teléfono para completar el emparejamiento

</div>

## Generar el código de emparejamiento

1. En el televisor, abre **Configuración** en la parte inferior de la barra lateral.
2. Selecciona **Emparejar con un calendario**.
3. FreePlay muestra un código de emparejamiento de cuatro letras en tamaño grande, junto a un código QR.
4. Debajo del código, un indicador pulsante **Esperando confirmación** muestra que FreePlay está esperando a que termines el emparejamiento.

El mismo código funciona para el [Modo programado](../scheduled-mode/index.md) en FreePlay Admin y para el modo plan en B1 Admin. El código QR y la dirección **freeplay.church/pair** que aparecen en la pantalla llevan a FreePlay Admin. Para el modo plan, ignóralos e introduce el código en B1 Admin como se describe más abajo.

## Introducir el código en B1 Admin

1. En B1 Admin, ve a **Perfil** > **Dispositivos** y haz clic en **Agregar pantalla**.
2. Escribe las cuatro letras que aparecen en el televisor en **Código de emparejamiento**.
3. En **Mostrar planes para**, elige el tipo de plan que quieres que siga esta pantalla, por ejemplo "Sunday Service".
4. Guarda.

FreePlay comprueba cada pocos segundos si el emparejamiento ya se completó. Cuando B1 Admin lo confirma, el televisor muestra **¡Conectado!** y pasa a la pantalla de descarga del plan.

## Descargar el contenido del plan

Después de emparejar, FreePlay carga el plan vigente de ese tipo de plan. Muestra:

- El nombre del plan y la fecha del servicio
- El nombre de la lección, si el plan incluye contenido de lección
- Un indicador de progreso que muestra **Descargando el elemento X de Y**

Cuando terminan de descargarse todos los archivos multimedia, aparece el botón **Iniciar plan**. Pulsa **Seleccionar** en tu control remoto para iniciar la reproducción.

:::tip
El plan se actualiza automáticamente cada hora mientras esta pantalla está abierta, y de nuevo cada vez que FreePlay se inicia. Si alguien modifica el plan durante el día, FreePlay recoge los cambios por sí solo. Consulte [Reproducir el plan de hoy](./playing-todays-plan.md) para el resto de esta pantalla.
:::

Si el televisor no puede conectarse a internet, FreePlay muestra **Sin conexión: el acceso a internet no está disponible actualmente** en su lugar. Cuando el plan se descargó antes, un botón **Iniciar** le permite reproducirlo de todos modos.

## Si el emparejamiento falla

Si FreePlay no puede generar un código de emparejamiento (por ejemplo, por un problema de red), verás un mensaje de error con el botón **Intentar de nuevo**. Asegúrate de que el televisor esté conectado a internet y vuelve a intentarlo.

:::warning
Los códigos de emparejamiento caducan a los 15 minutos. FreePlay muestra un código nuevo automáticamente cuando se acaba el anterior, y puedes seleccionar **Generar código nuevo** en cualquier momento. Si el código que introdujiste no funciona, usa el que muestra el televisor en ese momento.
:::

## Artículos relacionados

- **[Visión general del modo plan](./index.md)**: en qué se diferencia el modo plan del modo programado
- **[Reproducir el plan de hoy](./playing-todays-plan.md)**: iniciar el plan, mantenerlo actualizado y desactivar el modo plan
- **[Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md)**: empareja el mismo televisor con un calendario en FreePlay Admin
- **[Reproducir contenido](../content-providers/playing-content.md)**: controles del reproductor para la reproducción de planes

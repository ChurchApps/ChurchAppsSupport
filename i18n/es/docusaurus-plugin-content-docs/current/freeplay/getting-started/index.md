---
title: "Primeros pasos con la app de TV FreePlay"
sidebar_label: "Primeros pasos"
description: "Configure FreePlay en Android TV, Fire TV o Apple TV: instale la app, ábrala por primera vez y conozca los controles del mando a distancia y la barra lateral."
---

# Primeros pasos con FreePlay

<div class="article-intro">

FreePlay está disponible para Android TV, Amazon Fire TV y Apple TV. Esta guía le explica cómo instalar la app, abrirla por primera vez y conocer los controles básicos del mando a distancia del televisor que usará en toda la app.

</div>

## Video de capacitación

<YouTube id="4UYTQFdHOpg" title="Setting Up FreePlay on Your TV" next="Connecting Content Providers on the TV" nextUrl="/docs/freeplay/content-providers/connecting-providers" />

:::tip ¿Nuevo en FreePlay? Empiece aquí
Siga **<a href="https://mautic.churchapps.org/guides/classroom-tv.html" target="_blank">Su televisor de clase, paso a paso</a>**: 8 videos cortos que le llevan de no tener cuenta a un televisor de clase que reproduce la alabanza y la lección de este domingo por sí solo.

Mire nuestro **<a href="/guides/freeplay-quickstart" target="_blank">video de inicio rápido</a>** -- instale FreePlay y empiece a reproducir contenido en apenas unos minutos. No se necesitan conocimientos técnicos.
:::

:::tip ¿Configura con B1 Admin?
Nuestra **<a href="/guides/freeplay-b1admin" target="_blank">guía paso a paso</a>** cubre la configuración completa -- desde conectar proveedores de contenido hasta tener cada semana la lección correcta descargándose automáticamente en su televisor de clase.
:::

## Instalar FreePlay

:::tip ¿Va a comprar un dispositivo?
FreePlay funciona en Fire TV (incluidos los nuevos sticks con Vega OS), en cajas Android TV y Google TV como onn, y en Apple TV. No funciona en Roku. Consulte **[Elegir un dispositivo](./choosing-a-device.md)** para saber exactamente qué comprar.
:::

### Android TV / Amazon Fire TV

1. Abra la tienda de aplicaciones de su televisor (**Google Play Store** o **Amazon Appstore**)
2. Busque **FreePlay**
3. Seleccione la app y elija **Install**

### Apple TV

1. Abra la **App Store** en su Apple TV
2. Busque **FreePlay**
3. Seleccione la app y elija **Get**

## Iniciar la app

Cuando abra FreePlay por primera vez, verá una pantalla de bienvenida animada con el logotipo de FreePlay. La app busca si hay proveedores de contenido conectados previamente. Si ya conectó un proveedor, lo llevará directamente al explorador de contenido de ese proveedor. Si no, abrirá la pantalla **Providers** donde puede conectar su primera fuente de contenido.

Si el televisor está emparejado con un calendario en el [Modo programado](../scheduled-mode/index.md), FreePlay omite todo esto y se abre directamente en el reproductor programado.

### Idioma {#language}

FreePlay sigue la configuración de idioma del televisor. No hay una opción de idioma dentro de la app; cámbiela en la configuración del sistema del televisor y vuelva a abrir FreePlay. Cualquier idioma que no aparezca aquí muestra inglés.

Árabe, chino, checo, danés, neerlandés, inglés, filipino (tagalo), finés, francés, alemán, hindi, húngaro, indonesio, italiano, japonés, coreano, lituano, noruego, polaco, portugués, ruso, serbio, eslovaco, esloveno, español, sueco, turco, ucraniano y vietnamita.

En árabe la pantalla se refleja: la barra lateral está a la derecha, y los botones izquierdo y derecho intercambian sus funciones para coincidir.

Los títulos de lecciones, los nombres de listas de reproducción y otro contenido aparecen en el idioma en que se escribieron.

## Navegar con el control remoto del televisor

FreePlay está diseñado para controles remotos de televisor. Estos son los controles que usará en toda la app:

- **Cruceta (arriba/abajo/izquierda/derecha)** - Moverse entre los elementos de la pantalla
- **Botón Select / OK** - Elegir el elemento resaltado
- **Flecha izquierda** - Moverse a la izquierda en una cuadrícula, o abrir la barra lateral desde el borde izquierdo
- **Flecha derecha** - Cerrar la barra lateral y volver al área de contenido principal
- **Botón Back / Menu** - Volver a la pantalla anterior

:::tip
La barra lateral se contrae a una franja estrecha de iconos cuando explora contenido. Presione la flecha izquierda pasada la primera columna (o presione **Back** desde el nivel superior de un proveedor) para expandirla y ver las etiquetas completas. La primera vez que entre en una sección nueva -- como el reproductor o el explorador de contenido -- FreePlay muestra brevemente una tarjeta con consejos del control remoto en la parte inferior de la pantalla.
:::

## La barra lateral

La barra lateral enumera, de arriba hacia abajo:

- **Now Playing** -- Se muestra cuando el televisor está emparejado con un calendario. Regresa al reproductor programado desde cualquier parte de la app. Vea [Reproducción programada en el televisor](../scheduled-mode/scheduled-playback.md)
- **Today's Plan** -- Se muestra cuando el televisor está emparejado con un plan. Vea [Modo de plan](../plan-mode/index.md)
- **Announcements** -- Se muestra una vez que haya elegido una carpeta de anuncios. Vea [Anuncios](../content-providers/announcements.md)
- **Browse** -- Cada proveedor de contenido conectado que puede explorar. Vea [Explorar y descargar contenido](../content-providers/browsing-content.md)
- **Settings** -- Al final de la barra lateral. Vea [La pantalla de configuración](#the-settings-screen) más abajo

Solo se muestran los elementos que aplican a este televisor. Un televisor sin plan, sin carpeta de anuncios y sin proveedores conectados solo muestra el logotipo y **Settings**. Un proveedor cuyo interruptor **Browse Library** esté desactivado en su [Configuración del proveedor](../content-providers/connecting-providers.md#provider-settings) se omite de la lista **Browse**.

## La pantalla de configuración {#the-settings-screen}

Seleccione **Settings** al final de la barra lateral para abrirla. Tiene cinco filas:

- **Pair to a calendar** -- *Reproduce lo programado para esta pantalla en freeplay.church, sin que nadie presione Start.* El lado derecho de la fila dice **Not paired** hasta que el televisor se empareja con un calendario, y luego muestra el nombre del calendario que sigue. Selecciónela para mostrar un código de emparejamiento o, una vez emparejado, para volver al horario, desvincularse o emparejarse con otro calendario. Vea [Elegir un modo de emparejamiento](./pairing-modes.md)
- **Downloads** -- *Reproduzca o elimine el contenido guardado en este dispositivo.* Vea [Descargas y almacenamiento](./downloads-and-storage.md)
- **Providers** -- *Conecte proveedores y elija la carpeta de anuncios.* Abre la pantalla **Providers**. Vea [Conectar proveedores](../content-providers/connecting-providers.md)
- **Show Slide Titles** -- *Muestra brevemente el título cuando se carga una nueva diapositiva o video.* Active o desactive **On** / **Off** para mostrar un breve banner de título en la esquina superior izquierda cada vez que empieza a reproducirse una nueva diapositiva o video
- **Reset Tutorials** -- *Vuelve a mostrar los consejos del control remoto la primera vez que entra en cada sección.* Selecciónela si quiere volver a ver las indicaciones en pantalla del reproductor, del explorador de contenido, de los proveedores y de las descargas

Presione **Back** en la pantalla de configuración para abrir la barra lateral.

:::info
La pantalla **Providers** muestra la versión de FreePlay en la parte superior derecha, por ejemplo **v1.5.1**. Tenga ese dato a mano cuando se comunique con soporte. Vea [Solución de problemas de FreePlay](./troubleshooting.md#finding-your-freeplay-version).
:::

## Lo que sigue

- **[Elegir un modo de emparejamiento](./pairing-modes.md)** - Conozca las distintas formas de conectar su televisor
- **[Descargas y almacenamiento](./downloads-and-storage.md)** - Administre lo que se guarda en el televisor y cómo FreePlay libera espacio
- **[Solución de problemas de FreePlay](./troubleshooting.md)** - Qué significan los mensajes del televisor y cómo resolverlos
- **[Modo programado](../scheduled-mode/index.md)** - Ponga sus televisores en un calendario con FreePlay Admin
- **[Proveedores de contenido](../content-providers/index.md)** - Conéctese a Lessons.church, Bible Project y más

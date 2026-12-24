---
title: "Administrar pantallas"
description: "Revise qué televisores de FreePlay están en línea y listos para el domingo, luego cambie el nombre de las pantallas, muévalas a otro calendario o sincronícelas en FreePlay Admin."
---

# Administrar pantallas

<div class="article-intro">

La página **Screens** de FreePlay Admin enumera cada televisor vinculado a su iglesia, con lo que está reproduciendo en ese momento y si está listo para el domingo. Cada pantalla programada sigue a un calendario, y varias pantallas pueden compartir un mismo calendario. Agregue y edite calendarios en la [página Calendars](./scheduling-the-calendar.md).

</div>

## Video de capacitación

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Inicie sesión en FreePlay Admin en [admin.freeplay.church](https://admin.freeplay.church)
- [Vincule al menos una pantalla](./pairing-a-screen.md)

</div>

## La página Screens

En la parte superior, tres números le dan un resumen rápido del estado:

- **Online now**: pantallas que se han conectado en los últimos 15 minutos
- **Ready for Sunday**: cuántas pantallas programadas tienen todo descargado hasta este próximo domingo
- **Needs attention** - Pantallas sin conexión, con archivos faltantes o que reproducen contenido anterior porque no se pudo acceder a un proveedor. Estas últimas muestran cuántos eventos **no se pudieron actualizar**

El subtítulo debajo del título de la página lo resume, por ejemplo **4 screens · 2 calendars · First Church**.

Debajo, use **Search screens** para encontrar una pantalla por etiqueta, calendario o lo que esté reproduciendo. Las fichas de filtro reducen la lista a **All**, **Scheduled**, **Manual**, **Needs attention** o un solo calendario. Cambie entre las vistas **Table** y **Grid** con el selector de la derecha; FreePlay Admin recuerda su elección en este navegador.

Cada pantalla muestra su:

- **Label**: el nombre que le dio, con el modelo del dispositivo y la versión de FreePlay debajo. Una pantalla vinculada sin etiqueta aparece como **Unnamed screen**
- **Calendar**: el calendario que sigue una pantalla programada. Las pantallas manuales muestran **—**
- **Mode**: **Scheduled** o **Manual**
- **Now playing**: lo que se ve en pantalla en este momento. Las pantallas manuales muestran **Manual · controlled with TV remote**
- **Ready through**: la fecha hasta la que la pantalla ha descargado contenido. Si los archivos no se descargaron, muestra **N files missing** en su lugar. Una pantalla nueva muestra **Waiting for first sync**, y las pantallas manuales muestran **—**
- **Last seen**: cuándo se conectó la pantalla por última vez, por ejemplo **3 min ago**. Una pantalla que no se ha conectado en 15 minutos muestra **Offline · 3 hr ago**, y una que nunca se conectó muestra **Never seen**

Use **Present** (solo pantallas programadas) para reproducir el calendario de la pantalla en su navegador, o **Edit** para cambiar su configuración. Haga clic en la etiqueta para abrir la página propia de la pantalla.

## El correo del sábado {#the-saturday-email}

FreePlay puede enviarle un correo el sábado cuando una pantalla de un calendario no esté lista para el domingo. Está desactivado hasta que lo active:

1. En la página **Screens**, haga clic en **Saturday email**.
2. Active **Send the email**.
3. En **Who gets it**, elija las personas. Solo aparecen las personas que pueden administrar pantallas.
4. Haga clic en **Save**.

No se envía nada cuando todas las pantallas están listas.

## Ver una pantalla

Haga clic en la etiqueta de una pantalla para abrir su página. A la izquierda:

- La etiqueta de la pantalla, el modelo del dispositivo y la versión de FreePlay, con píldoras para su calendario (por ejemplo **Lobby calendar**, que abre ese calendario) y su modo
- Una línea de estado: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago** o **N files missing · last seen ...**
- **Present in browser** (solo pantallas programadas): reproduce el calendario de esta pantalla a pantalla completa en su navegador, tal como se vería en el televisor. Consulte [Presentar desde un navegador](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (solo pantallas programadas): indica al televisor que descargue contenido nuevo de proveedores de terceros conectados (como archivos recién colocados en Dropbox o Google Drive) en su próxima revisión de 5 minutos
- **Edit**: cambia la etiqueta, el calendario o el modo
- **More** > **Unpair**: desconecta el televisor. Vuelve a mostrar un código de vinculación
- **Paired**: la fecha en que se vinculó el televisor

El resto de la página tiene estas secciones:

- **Now and next** (pantallas programadas): lo que se reproduce ahora y hasta cuándo, seguido de hasta seis elementos próximos de los siguientes 7 días. Si no hay nada programado, muestra el bucle predeterminado y cuándo comienza el siguiente horario, o **Nothing (screen is dark)**. Haga clic en **Open Lobby calendar** (con el nombre del calendario de la pantalla) para ir a él
- **Manual mode** (pantallas manuales): un recordatorio de que alguien elige el contenido con el control remoto, y que **Edit** cambia la pantalla a **Scheduled**
- **Downloads** (pantallas programadas): **Ready through** con una fecha cuando todo está descargado, o una tabla de los archivos que faltan. Una pantalla que todavía no se ha conectado dice **This screen hasn't reported its downloads yet**
- **Device**: **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (con qué frecuencia revisa el televisor y su revisión actual del manifiesto), **Storage** (usado y libre), **Last seen** y **Mode**
- **Recent**: la actividad más reciente que ha reportado la pantalla, hasta diez entradas

:::tip
Si una pantalla muestra archivos faltantes, asegúrese de que esté en línea y tenga espacio de almacenamiento libre. El televisor descarga los archivos faltantes por sí solo la próxima vez que se conecte.
:::

## Editar una pantalla {#editing-a-screen}

1. Haga clic en **Edit** junto a la pantalla, o en su página.
2. Cambie la **Label**, el **Calendar** o el **Mode** (**Scheduled** o **Manual**).
3. Haga clic en **Save**.

Elegir otro calendario mueve la pantalla a él. Elegir **Manual** desactiva el campo **Calendar**, porque una pantalla manual no sigue un calendario. También puede crear un calendario desde aquí con **＋ New calendar…** y un **New calendar name**.

## Artículos relacionados

- **[Vincular una pantalla](./pairing-a-screen.md)**: agregue un nuevo televisor
- **[Programar el calendario](./scheduling-the-calendar.md)**: agregue calendarios, configure lo que reproduce cada uno y su bucle predeterminado
- **[Reproducción programada en el televisor](./scheduled-playback.md)**: qué significa la fecha "Ready through" en el propio televisor

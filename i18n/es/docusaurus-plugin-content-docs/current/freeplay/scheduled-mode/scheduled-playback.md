---
title: "Reproducción programada en el televisor"
description: "Un televisor FreePlay emparejado descarga la semana siguiente y reproduce según el reloj, incluso sin conexión. Explica el panel de información, los botones del control remoto y cómo fijar una lista de reproducción."
---

# Reproducción programada en el televisor

<div class="article-intro">

Una vez que un televisor está emparejado con un calendario, FreePlay lo ejecuta por usted. Descarga la semana siguiente, cambia el contenido a las horas programadas y sigue reproduciendo desde su propio almacenamiento si se cae internet. Un maestro o voluntario aún puede pausar, saltar y moverse con el control remoto del televisor.

</div>

## Video de capacitación

<YouTube id="HZNTH9RD40I" title="Scheduled Playback on the TV" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Empareje el televisor con un calendario](./pairing-a-screen.md)
- [Coloque algo en el calendario](./scheduling-the-calendar.md), o configure un bucle predeterminado para el calendario de la pantalla

</div>

## Lo que hace el televisor por su cuenta

- **Se abre directamente en el horario** - Cuando un televisor emparejado inicia FreePlay, va directamente al reproductor programado
- **Descarga por adelantado** - FreePlay descarga todos los archivos programados para los próximos 7 días, más el bucle predeterminado, y reproduce desde esas descargas. El bucle predeterminado y los tres días siguientes van primero
- **Reproduce según el reloj** - A cada hora de inicio programada, la pantalla cambia a ese contenido. Cuando no hay nada programado, reproduce el bucle predeterminado del calendario
- **Busca cambios** - FreePlay revisa en FreePlay Admin los cambios de calendario, listas de reproducción y planes aproximadamente cada 5 minutos. El contenido dentro de proveedores externos conectados se actualiza al iniciar la app, al despertar, cada 15 minutos mientras reproduce activamente una carpeta de proveedor programada (como una carpeta de señalización de Dropbox), cada 4 horas cuando está inactivo o reproduciendo listas o planes, o bajo demanda con **Sync now** en FreePlay Admin. Descarga lo nuevo y elimina los archivos que ya no están en el calendario
- **Sigue funcionando cuando un proveedor no está disponible** - Si un proveedor de contenido no responde, el televisor sigue reproduciendo los archivos que ya tiene para ese evento. Cuando un archivo se reemplaza en Lessons.church o ChurchApps, la copia anterior se reproduce hasta que se haya descargado la nueva
- **Omite lo que aún no está** - Un elemento cuyo archivo no terminó de descargarse se omite hasta que llegue
- **Corrige archivos dañados** - Si un archivo descargado no se reproduce, FreePlay lo saca de la rotación y lo vuelve a descargar
- **Informa de vuelta** - Después de cada revisión, el televisor le dice a FreePlay Admin qué está reproduciendo, cuánto está descargado y cuánto almacenamiento libre tiene, lo que muestra la página **Screens**

Un televisor deja de descargar cuando queda menos de unos 300 MB de almacenamiento libre. Vea [Descargas y almacenamiento](../getting-started/downloads-and-storage.md).

Antes de que lleguen los primeros archivos, la pantalla muestra **Loading schedule...** o **Downloading X of Y files**. Si no hay nada programado y el calendario no tiene bucle predeterminado, muestra **Nothing is scheduled right now. Add an event or a default loop to this calendar at freeplay.church.**

## El panel de información

Presione **Back** en el control remoto para abrir el panel de información. Se cierra solo después de unos 8 segundos, o presione **Back** de nuevo para cerrarlo antes. El panel muestra:

- **Arriba a la derecha** - **Ready through** seguido de una fecha cuando todo hasta esa fecha está descargado, o **Downloading** mientras siguen llegando archivos. Debajo, **N of M files downloaded** y una barra de progreso
- **Abajo a la izquierda** - El nombre de lo que se reproduce (o **Default loop**), **item X of Y**, y **next:** el título y la hora de lo que viene
- **Last checked** - Una línea como **Schedule checked 3 min ago**, que indica cuándo FreePlay revisó por última vez si había cambios en el horario

El panel también tiene tres botones:

- **Keep Playing This** - Mantiene el contenido actual reproduciéndose en bucle e ignora el calendario. Seleccione **Resume Schedule** para volver al horario. Un televisor fijado en un elemento también deja de revisar el reloj, así que reanude el horario cuando termine
- **Browse Content** - Sale del reproductor programado y abre la biblioteca de su primer proveedor conectado, o la pantalla **Providers** si no hay ninguno conectado
- **Settings** - Abre la configuración de FreePlay, donde puede [desvincular o emparejar con otro calendario](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

La reproducción continúa detrás del panel.

:::tip
Para volver al horario después de explorar, presione **Back** en el control remoto desde la pantalla **Providers**, o abra **Settings**, seleccione **Pair to a calendar** y elija **Back to schedule**. Un televisor emparejado también vuelve al reproductor programado cada vez que FreePlay regresa al primer plano, y siempre se abre en el reproductor programado.
:::

## Control remoto

| Botón del control remoto | Acción |
|---|---|
| **Select** (center/OK) | Pausa o reanuda, igual que **Play/Pause** |
| **Play/Pause** (o **Pause** / **Play**) | Pausa o reanuda (funciona con botones de Play/Pause combinados y separados en Google TV y controles remotos HDMI-CEC). Aparece un icono de reproducción mientras está en pausa |
| **Flecha derecha** | Siguiente diapositiva o video |
| **Flecha izquierda** | Diapositiva o video anterior |
| **Flecha arriba** | Abre la vista general de diapositivas para saltar a cualquiera |
| **Fast Forward** | Avanza 10 segundos en un video |
| **Rewind** | Retrocede 10 segundos en un video |
| **Back** | Cierra la vista general de diapositivas o el panel de información, o abre el panel de información |

Siguiente y anterior se mantienen dentro del contenido que se está reproduciendo. Solo vuelven del último elemento al primero cuando el horario está configurado para repetir. Fast Forward y Rewind solo funcionan durante un video. No hacen nada en una diapositiva.

### Saltar a una diapositiva

Presione **Up** para abrir la vista general de diapositivas. Muestra cada elemento de la lista de reproducción o lección actual, con el que está en pantalla marcado como **NOW PLAYING**. Muévase al que quiera y presione **Select** para saltar directamente a él, o presione **Back** para cerrarla. Los elementos cuyos archivos todavía no se han descargado no se pueden seleccionar. El elemento en pantalla vuelve a empezar desde el principio al cerrar la vista general.

Si **Show Slide Titles** está activado en **Settings**, aparece un breve aviso con el título en la esquina superior izquierda cada vez que se carga una nueva diapositiva o video. La primera vez que abra el reproductor programado, también aparece brevemente una tarjeta de consejo del control remoto **Scheduled Playback** en la parte inferior de la pantalla.

## Lecciones con ritmo del maestro

Cuando un horario está configurado como **Teacher paced**, las diapositivas de imagen no avanzan solas. El maestro avanza con la **flecha derecha**. Un video se reproduce hasta el final y luego pasa al siguiente elemento.

Una lección con ritmo del maestro permanece en pantalla después de su hora de fin programada hasta que termina el último video o, si el último elemento es una diapositiva de imagen, hasta que el maestro presione la **flecha derecha** para terminarla. Entonces la pantalla pasa a lo que siga programado. Así una clase que se alarga no se corta a la mitad de la lección.

## Presentar desde un navegador {#presenting-from-a-browser}

También puede reproducir el calendario de una pantalla en un navegador web. En FreePlay Admin, abra la pantalla desde la página **Screens** y haga clic en **Present in browser**, o haga clic en **Present** en la fila de la pantalla. El navegador sigue el calendario de esa pantalla igual que el televisor: cambia el contenido a las horas programadas, se repite o se reproduce una vez según indique el horario, y recurre al bucle predeterminado del calendario. Las lecciones con ritmo del maestro esperan la tecla **→** (o el botón Siguiente), y la barra muestra **Paused on last slide** cuando se llega a la última.

Mueva el mouse para mostrar la barra de controles. Dice **Following Lobby left's calendar · next:** con el nombre y la hora del siguiente horario, y nombra el elemento en pantalla como **2 of 8 — title**. Incluye botones para Anterior, Reproducir/Pausa, Siguiente, Pantalla completa y Salir, y se oculta de nuevo después de unos segundos. También puede usar **Space** para pausar, **←** / **→** para saltar, **F** para pantalla completa y **Esc** para salir. Al transmitir por internet, el navegador no descarga por adelantado como lo hace el televisor, así que necesita una conexión todo el tiempo. Si no puede cargar un evento, muestra **No se puede conectar para cargar este evento. Volviendo a intentarlo…** y reintenta cada 30 segundos. La computadora se mantiene activa mientras presenta. El contenido de FreeShow solo se reproduce en un televisor.

## Artículos relacionados

- **[Programar el calendario](./scheduling-the-calendar.md)** - Defina qué se reproduce y qué pasa cuando termina antes
- **[Administrar pantallas](./managing-screens.md)** - Revise las descargas de cada pantalla desde FreePlay Admin
- **[Descargas y almacenamiento](../getting-started/downloads-and-storage.md)** - Cómo FreePlay libera espacio cuando un televisor se llena
- **[Reproducir contenido](../content-providers/playing-content.md)** - Controles del reproductor cuando usted reproduce contenido manualmente

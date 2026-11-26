---
title: "Reproducción programada en el televisor"
description: "Un TV FreePlay vinculado descarga la semana siguiente y reproduce según el reloj, aun sin conexión. Cubre el panel de información, el control y fijar listas."
---

# Reproducción programada en el televisor

<div class="article-intro">

Una vez que un televisor está vinculado a un calendario, FreePlay lo ejecuta por usted. Descarga la semana siguiente, cambia el contenido a las horas programadas y sigue reproduciendo desde su propio almacenamiento si se corta internet. Un maestro o voluntario aún puede pausar, saltar y moverse con el control remoto del televisor.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Vincule el televisor a un calendario](./pairing-a-screen.md)
- [Ponga algo en el calendario](./scheduling-the-calendar.md), o configure un bucle predeterminado para el grupo de la pantalla

</div>

## Lo que hace el televisor por sí solo

- **Se abre directamente en la programación**: cuando un televisor vinculado inicia FreePlay, va directamente al reproductor programado
- **Descarga por adelantado**: FreePlay descarga todos los archivos programados para los próximos 7 días, además del bucle predeterminado, y reproduce desde esas descargas. El bucle predeterminado y los próximos tres días van primero
- **Reproduce según el reloj**: a cada hora de inicio programada, la pantalla cambia a ese contenido. Cuando no hay nada programado, reproduce el bucle predeterminado del grupo
- **Busca cambios**: FreePlay consulta FreePlay Admin aproximadamente cada 10 minutos mientras reproduce, y también cada vez que se inicia la aplicación. Descarga lo nuevo y elimina los archivos que ya no están en el calendario
- **Omite lo que todavía no está**: un elemento cuyo archivo no ha terminado de descargarse se omite hasta que llega
- **Corrige archivos dañados**: si un archivo descargado no se reproduce, FreePlay lo saca de la rotación y lo vuelve a descargar
- **Informa**: después de cada revisión, el televisor informa a FreePlay Admin qué está reproduciendo, cuánto está descargado y cuánto almacenamiento queda libre, que es lo que muestra la página **Pantallas**

Un televisor deja de descargar cuando queda menos de unos 300 MB de almacenamiento libre. Consulte [Descargas y almacenamiento](../getting-started/downloads-and-storage.md).

Antes de que lleguen los primeros archivos, la pantalla muestra **Cargando programación...** o **Descargando X de Y archivos**. Si no hay nada programado y el grupo no tiene un bucle predeterminado, muestra **No hay nada programado en este momento**.

## El panel de información

Presione **Seleccionar** en el control remoto para abrir el panel de información. Se cierra solo después de unos 8 segundos, o presione **Atrás** para cerrarlo antes. El panel muestra:

- **Arriba a la derecha**: **Listo hasta** seguido de una fecha cuando todo lo anterior a esa fecha está descargado, o **Descargando** mientras siguen llegando archivos. Debajo, **N de M archivos descargados** y una barra de progreso
- **Abajo a la izquierda**: el nombre de lo que se está reproduciendo (o **Bucle predeterminado**), **elemento X de Y**, y **siguiente:** el título y la hora de lo que viene después
- **Última revisión**: una línea como **Manifiesto n.º 12 · última revisión hace 3 min**, que le indica cuándo FreePlay revisó por última vez si había cambios en la programación

El panel también tiene tres botones:

- **Fijar esta lista de reproducción**: mantiene el contenido actual en bucle e ignora el calendario. Seleccione **Desfijar lista de reproducción** para volver a la programación. Un televisor fijado también deja de revisar el reloj, así que desfíjelo cuando termine
- **Explorar contenido**: sale del reproductor programado y abre la biblioteca de su primer proveedor conectado, o la pantalla **Proveedores de contenido** si no hay ninguno conectado
- **Configuración**: abre la configuración de FreePlay, donde puede [desvincular o vincular a otro calendario](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

La reproducción continúa detrás del panel.

:::tip
Para volver a la programación después de explorar, presione **Atrás** en el control remoto desde la pantalla de **Proveedores de contenido**, o abra **Configuración**, seleccione **Vincular a un calendario** y elija **Volver a la programación**. Un televisor vinculado también vuelve al reproductor programado cada vez que FreePlay regresa al primer plano, y siempre se abre en el reproductor programado.
:::

## Controles del control remoto

| Botón del control remoto | Acción |
|---|---|
| **Seleccionar** | Abre el panel de información |
| **Reproducir/Pausar** | Pausa o reanuda. Se muestra un ícono de reproducción mientras está en pausa |
| **Flecha derecha** | Siguiente diapositiva o video |
| **Flecha izquierda** | Diapositiva o video anterior |
| **Flecha arriba** | Abre la vista general de diapositivas para saltar a cualquiera |
| **Avance rápido** | Avanza 10 segundos en un video |
| **Retroceso** | Retrocede 10 segundos en un video |
| **Atrás** | Cierra la vista general de diapositivas o el panel de información, o abre el panel de información |

Siguiente y anterior se mantienen dentro del contenido que se está reproduciendo ahora. Solo vuelven del último elemento al primero cuando la programación está configurada para repetirse en bucle. Avance rápido y retroceso solo funcionan durante un video; no hacen nada en una diapositiva.

### Saltar a una diapositiva

Presione **Arriba** para abrir la vista general de diapositivas. Muestra cada elemento de la lista de reproducción o lección actual, con el que está en pantalla marcado como **REPRODUCIENDO AHORA**. Muévase hasta el que quiera y presione **Seleccionar** para saltar directamente a él, o presione **Atrás** para cerrarla. Los elementos cuyos archivos todavía no se han descargado no se pueden seleccionar para saltar. El elemento en pantalla vuelve a empezar desde el principio cuando se cierra la vista general.

## Lecciones con ritmo del maestro

Cuando una programación está configurada como **Ritmo del maestro**, las diapositivas de imagen no avanzan por sí solas. El maestro avanza con la **flecha derecha**. Un video se reproduce hasta el final y luego pasa al siguiente elemento.

Una lección con ritmo del maestro permanece en pantalla más allá de su hora de fin programada hasta que el maestro llega a la última diapositiva y termina. Entonces la pantalla pasa a lo que siga en la programación. Así, una clase que se alarga no se corta a mitad de la lección.

## Presentar desde un navegador {#presenting-from-a-browser}

También puede reproducir el calendario de una pantalla en un navegador web. En FreePlay Admin, abra la pantalla desde la página **Pantallas** y haga clic en **Presentar en el navegador**, o haga clic en **Presentar** en la fila de la pantalla. El navegador sigue el calendario de esa pantalla de la misma forma que el televisor: cambia el contenido a las horas programadas, se repite en bucle o reproduce una sola vez según indique la programación, y recurre al bucle predeterminado del grupo. Las lecciones con ritmo del maestro esperan la tecla **→**, y la barra muestra **Manteniendo la última diapositiva** cuando se llega a la última.

Mueva el ratón para mostrar la barra de controles. Dice **Siguiendo el calendario de Lobby left · siguiente:** con el nombre y la hora de la siguiente programación, y nombra el elemento en pantalla como **2 de 8 — título**. Se oculta de nuevo después de unos segundos. Use **Espacio** para pausar, **←** / **→** para saltar, **F** para pantalla completa y **Esc** para salir. Al transmitir por internet, el navegador no descarga por adelantado como lo hace el televisor, así que necesita una conexión todo el tiempo.

## Artículos relacionados

- **[Programar el calendario](./scheduling-the-calendar.md)**: decida qué se reproduce y qué pasa cuando termina antes
- **[Administrar pantallas y grupos](./managing-screens.md)**: revise las descargas de cada pantalla desde FreePlay Admin
- **[Descargas y almacenamiento](../getting-started/downloads-and-storage.md)**: cómo libera espacio FreePlay cuando un televisor se llena
- **[Reproducir contenido](../content-providers/playing-content.md)**: controles del reproductor cuando reproduce contenido usted mismo

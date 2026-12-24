---
title: "Programar el calendario"
description: "Agregue calendarios en FreePlay Admin, vincule pantallas a ellos y programe eventos semanales o únicos que reproducen listas de reproducción, planes de servicio o carpetas de proveedores, con un bucle predeterminado entre eventos."
---

# Programar el calendario

<div class="article-intro">

La página **Calendars** de FreePlay Admin controla qué reproducen sus pantallas y cuándo. Cada calendario es un horario semanal, normalmente para un lugar como el Vestíbulo o el Ala de Niños, y cada pantalla vinculada a él reproduce lo que haya en él. Agregue un evento para una lista de reproducción, un plan de servicio o una carpeta de proveedor, y configúrelo para que se repita cada semana o se reproduzca una sola vez. Entre eventos, se reproduce el bucle predeterminado del calendario.

</div>

## Video de capacitación

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Inicie sesión en FreePlay Admin en [admin.freeplay.church](https://admin.freeplay.church)
- [Cree una lista de reproducción](./building-playlists.md), o tenga un tipo de plan configurado en B1 Admin

</div>

## Agregar un calendario

1. Vaya a **Calendars**.
2. Si todavía no tiene un calendario, haga clic en **Add calendar**. Si no, haga clic en la pestaña **Add calendar** al final de las pestañas de calendario.
3. Escriba un **Name**, normalmente un lugar, como "Vestíbulo" o "Ala de Niños".
4. Elija una lista de reproducción para el **Default loop**, o déjelo en **None — screens go dark**. El bucle predeterminado se reproduce siempre que no haya nada programado.
5. Haga clic en **Add calendar**.

También puede agregar un calendario mientras vincula o edita una pantalla, eligiendo **＋ New calendar…** en el campo **Calendar**, o eligiendo **Add calendar** desde la paleta de comandos (**Ctrl+K** o **⌘K**).

:::info
Antes, los calendarios se llamaban **screen groups** (grupos de pantallas) y se administraban desde una vista **Groups** en la página **Screens**. Cada grupo es ahora un calendario en la página **Calendars**, con las mismas pantallas, programación y bucle predeterminado. Los enlaces antiguos al calendario o a la vista de grupos abren la página **Calendars**.
:::

## Leer un calendario

1. Vaya a **Calendars**.
2. Elija un calendario entre las pestañas de la parte superior.
3. Debajo de las pestañas, un resumen muestra:
   - **Screens on this calendar**: cada pantalla vinculada a él. Haga clic en una para abrirla. Si no hay ninguna, haga clic en **Pair a screen** para abrir el formulario de vinculación con este calendario ya elegido.
   - **Between events**: **Plays** seguido del nombre del bucle predeterminado, o **Screens go dark**. Haga clic en **Change** o **Set a default loop** para elegir uno.
   - **Sync screens**: aparece cuando hay pantallas en el calendario. Consulte [Cómo las pantallas reciben los cambios](#how-screens-pick-up-changes).
   - **Settings**: cambiar el nombre del calendario, cambiar su bucle predeterminado o eliminarlo.
4. La vista semanal va de lunes a domingo en filas de media hora, de 6 AM a 10 PM. Si un evento empieza antes o termina después, la cuadrícula crece para mostrarlo. Una línea roja marca la hora actual, y la columna de hoy aparece resaltada.
5. Use las flechas para ir a la semana anterior o siguiente, o haga clic en **Today** para volver a esta semana.

El subtítulo de la página muestra la zona horaria usada por el calendario. Los eventos siguen la zona horaria de su iglesia, que configura en B1 Admin en [Información de la iglesia](../../b1-admin/settings/church-settings.md#time-zone). Si su iglesia no tiene una zona horaria configurada, FreePlay usa la zona horaria de su campus. El calendario y sus televisores usan la misma zona horaria, así que un bloque programado a las 9:00 AM en el calendario se reproduce a las 9:00 AM en la pantalla, aunque su computadora esté configurada en otra zona horaria.

Los eventos se codifican por color según su tipo. Una leyenda explica los colores:

- **Default loop**: fondo rayado, que se muestra detrás de todo cuando el calendario tiene un bucle predeterminado
- **Playlist** (lista de reproducción)
- **Service plan** (plan de servicio)
- **Provider folder** (carpeta de proveedor)

Cada bloque muestra su nombre, y los bloques más altos también muestran las horas, si se repite (**weekly** o **once**) y qué sucede cuando termina antes de tiempo. Las carpetas de proveedor muestran el nombre de la carpeta.

## Agregar un evento

Hay tres formas de crear un nuevo evento:

- Haga clic en un espacio vacío del calendario. El formulario se abre con ese día y esa media hora como **Start**, y un **End** una hora después.
- Haga clic en **Add event** en el encabezado. El formulario se abre para hoy, de 9:00 AM a 10:00 AM.
- Elija **Add calendar event** desde la paleta de comandos (**Ctrl+K** o **⌘K**).

El título del formulario indica el calendario, por ejemplo **Add event · Lobby**. Comienza con la primera lista de reproducción seleccionada, el día de la semana del día en que hizo clic activado, y **Loop until the end time**.

Luego complete el formulario:

1. **Play**: elija qué se reproduce:
   - **Playlists**: cualquier lista de reproducción que haya creado
   - **Service plans**: un tipo de plan de B1 Admin, marcado como **(current plan)**. La pantalla reproduce el plan de esa semana para el tipo de plan, incluidas las lecciones de GO! Curriculum (también las personalizadas), que usan el inicio de sesión de Go vinculado al ministerio del tipo de plan
   - **Provider folder…**: abre **Choose a provider folder**. Navegue a una carpeta y haga clic en **Use this folder**. Para elegir otra carpeta más tarde, haga clic en **Change**
2. **Repeats every week on**: seleccione los días de la semana en que se reproduce este evento. Para una fecha única, active **One time only** (el encabezado cambia a **Happens once**) y elija la **Date**.
3. **Start** y **End**: las horas en que el evento inicia y termina, en pasos de 5 minutos. Si la hora de fin es anterior a la de inicio, el evento continúa después de medianoche hasta el día siguiente, y el formulario muestra **Runs past midnight into the next day.**
4. **How it plays**: cómo avanzan las diapositivas y qué hacer cuando termina el contenido:
   - **Loop until the end time**: vuelve a empezar desde el principio. Bueno para bucles de señalización, anuncios y cuentas regresivas
   - **Teacher paced**: las diapositivas esperan el control remoto del maestro. La lección permanece en pantalla después de la hora de fin hasta que termina la última diapositiva
   - **Play once, then go back to the default loop**
5. Para los eventos que se repiten, establezca **Starts** como la primera fecha. En **Ends**, elija **Never** o elija **On date** e ingrese una **End date**.
6. Haga clic en **Save**.

:::info
**Teacher paced** reemplazó a la opción anterior "hold the last slide" (mantener la última diapositiva). Los eventos guardados con esa opción ahora se reproducen como teacher paced.
:::

Si falta algo, el formulario le indica qué corregir, por ejemplo **Pick at least one day, or turn on One time only.** o **End time can't be the same as start time.**

## Editar o eliminar un evento

1. Haga clic en el bloque del evento en el calendario. Se abre el formulario **Edit event**.
2. Cambie cualquier campo y haga clic en **Save**, o haga clic en **Delete** para eliminar el evento.
3. Para un evento que se repite, FreePlay Admin le pregunta si quiere eliminarlo, o cambiar qué se reproduce, sus horarios o cómo se reproduce, para **This week only** o **Every week**. Los cambios en sus días o fechas siempre se aplican a todo el evento.

## Eventos superpuestos

Si dos eventos se superponen, el formulario muestra una advertencia: **Overlaps another event. The one that starts later wins.** Mientras el evento posterior está en curso, las pantallas lo reproducen. Cuando termina, vuelven al evento anterior si todavía está en curso.

## Renombrar o eliminar un calendario

1. Elija la pestaña del calendario y haga clic en **Settings**. Se abre el cuadro de diálogo **Calendar settings**.
2. Cambie el **Name** o el **Default loop** y haga clic en **Save**.
3. Para eliminar el calendario, haga clic en **Delete** y confirme.

:::warning
Eliminar un calendario también elimina sus eventos. Las pantallas vinculadas a él se quedan sin imagen hasta que las mueva a otro calendario. La confirmación le indica cuántas pantallas lo siguen.
:::

Para mover una pantalla a otro calendario, edite la pantalla. Consulte [Editar una pantalla](./managing-screens.md#editing-a-screen).

## Cómo las pantallas reciben los cambios {#how-screens-pick-up-changes}

Las pantallas vinculadas descargan todo lo programado para los próximos 7 días. Revisan FreePlay Admin para detectar cambios en el calendario, las listas de reproducción y los planes aproximadamente cada 5 minutos. El contenido de los proveedores de terceros conectados se actualiza cada vez que FreePlay se inicia o despierta, cada 15 minutos mientras reproduce activamente una carpeta de proveedor programada (como una carpeta de señalización de Dropbox o Google Drive), y cada 4 horas cuando está inactiva o reproduciendo listas de reproducción o planes.

Para obtener antes el nuevo contenido del proveedor, haga clic en **Sync screens** en el calendario. Cada pantalla del calendario buscará contenido nuevo en un plazo de 5 minutos. Para sincronizar una sola pantalla, haga clic en **Sync now** en su página. No necesita tocar el televisor después de editar el calendario. Para ver cuándo una pantalla tiene todo lo que necesita, revise **Ready through** en la [página Screens](./managing-screens.md).

## Artículos relacionados

- **[Crear listas de reproducción](./building-playlists.md)**: cree las listas de reproducción que programa
- **[Vincular una pantalla](./pairing-a-screen.md)**: vincule un televisor a un calendario
- **[Reproducción programada en el televisor](./scheduled-playback.md)**: cómo funcionan en el televisor las lecciones teacher paced y el control remoto
- **[Administrar pantallas](./managing-screens.md)**: mueva una pantalla a otro calendario y revise sus descargas
- **[Mantener solo una parte de cada lección](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)**: recorte cada lección programada en un tipo de plan a las partes que reproduce su sala

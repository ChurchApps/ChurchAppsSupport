---
title: "Vincular una pantalla"
description: "Vincule un televisor de FreePlay a un calendario en FreePlay Admin usando el código de cuatro letras que aparece en el televisor, para que reproduzca contenido programado por sí solo."
---

# Vincular una pantalla

<div class="article-intro">

Para poner un televisor en un calendario, vincúlelo con **FreePlay Admin**. El televisor muestra un código de cuatro letras. Usted ingresa ese código en [admin.freeplay.church](https://admin.freeplay.church) y elige el calendario que debe seguir. Solo tiene que hacerlo una vez por televisor.

</div>

## Video de capacitación

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale e inicie FreePlay en el televisor. Vea [Primeros pasos](../getting-started/index.md)
- Tenga una cuenta de ChurchApps para su iglesia para poder iniciar sesión en FreePlay Admin
- Opcionalmente, [cree una lista de reproducción](./building-playlists.md) y [prográmela](./scheduling-the-calendar.md) primero para que el televisor tenga algo que reproducir de inmediato

</div>

## Mostrar el código en el televisor

1. En el televisor, abra **Configuración** en la parte inferior de la barra lateral.
2. Seleccione **Vincular a un calendario**. La fila muestra **No vinculado** cuando el televisor aún no está vinculado.
3. La pantalla **Vincular esta pantalla a un calendario** muestra un código QR y un código de vinculación de cuatro letras, con el mensaje **Escanee con su teléfono, o vaya a freeplay.church/pair e ingrese este código**.
4. Debajo del código, **Esperando confirmación** parpadea mientras FreePlay espera a que usted termine de vincular.

El código dura 15 minutos, y una cuenta regresiva debajo muestra cuánto tiempo queda. Cuando se agota el tiempo, FreePlay muestra un nuevo código automáticamente. También puede seleccionar **Generar nuevo código** para obtener uno nuevo, o **Cancelar** para volver a Configuración.

## Vincular en FreePlay Admin

1. Escanee el código QR con su teléfono, o vaya a **freeplay.church/pair** en cualquier computadora o teléfono. Inicie sesión si se lo piden. FreePlay Admin abre el formulario **Vincular pantalla** con el código ya completado.
   - También puede abrir el formulario usted mismo. Vaya a **Pantallas** en FreePlay Admin y haga clic en **Vincular pantalla**.
2. Verifique el **Código de vinculación**. Son las cuatro letras que aparecen en el televisor.
3. Ingrese una **Etiqueta** para distinguir este televisor de los demás, por ejemplo "Vestíbulo izquierdo". Es opcional.
4. En **Calendario**, elija el calendario que debe seguir este televisor. Varias pantallas pueden compartir un mismo calendario. Para empezar uno nuevo, elija **＋ Nuevo calendario…** e ingrese un **Nombre del nuevo calendario**. Si abrió el formulario desde **Vincular una pantalla** en un calendario, ese calendario ya está elegido.
5. En **Modo**, deje seleccionado **Programado**. El televisor reproducirá su calendario por sí solo.
6. Haga clic en **Vincular**.

El televisor muestra **¡Conectado!** y luego **Cargando su programación...**. Descarga lo que está programado y empieza a reproducirlo. Vea [Reproducción programada en el televisor](./scheduled-playback.md).

:::info
Si FreePlay Admin dice **Ese código no coincide con ningún televisor**, verifique el código en la pantalla. Si ya venció, use el nuevo código que muestra el televisor en este momento.
:::

### Programado vs. manual

La configuración **Modo** tiene dos opciones:

- **Programado** - Reproduce su calendario por sí solo. Nadie tiene que presionar Iniciar.
- **Manual** - Alguien explora y reproduce contenido con el control remoto del televisor en lugar de seguir un calendario. Una pantalla manual sigue apareciendo en su lista de **Pantallas** (con el campo **Calendario** desactivado), y en el televisor abre su biblioteca de proveedores conectada (o la pantalla de **Proveedores**) en lugar del reproductor programado. Cambiar una pantalla programada a **Manual** en **Editar** la saca del calendario sin desvincularla de su iglesia.

Puede cambiar el modo de una pantalla más adelante desde **Editar** en la [página de Pantallas](./managing-screens.md).

## Vincular a un plan de servicio en su lugar

El código de la pantalla **Vincular esta pantalla a un calendario** también funciona en B1 Admin. Si lo ingresa allí y elige un tipo de plan en **Mostrar planes de**, el televisor sigue ese tipo de plan en el [Modo de plan](../plan-mode/index.md) en lugar de un calendario. Vea [Vincular su dispositivo](../plan-mode/device-pairing.md).

## Cambiar o desvincular desde el televisor {#changing-or-unpairing-from-the-tv}

Una vez vinculado el televisor, la fila **Vincular a un calendario** en **Configuración** muestra el nombre del calendario que sigue. Seleccione la fila para abrir el cuadro de diálogo **Esta pantalla sigue** (por ejemplo, **Esta pantalla sigue Vestíbulo**), que tiene tres opciones:

- **Volver a la programación** - Cierra el cuadro de diálogo y regresa al reproductor programado. No cambia nada de la vinculación.
- **Desvincular** - Deja de seguir una programación. FreePlay abre la pantalla de **Proveedores**.
- **Vincular a otro calendario** - Desvincula y luego muestra un nuevo código de vinculación para que pueda volver a vincular el televisor.

:::warning
Desvincular elimina los archivos que FreePlay descargó para ese calendario.
:::

## Desvincular desde FreePlay Admin

1. Vaya a **Pantallas** y haga clic en el nombre de la pantalla.
2. Haga clic en **Más** y luego en **Desvincular**.
3. Haga clic en **Desvincular** de nuevo para confirmar.

El televisor vuelve a mostrar un código de vinculación. Vuelva a vincularlo cuando quiera recuperarlo.

## Artículos relacionados

- **[Gestionar pantallas](./managing-screens.md)** - Cambie el nombre de una pantalla, muévala a otro calendario o revise sus descargas
- **[Programar el calendario](./scheduling-the-calendar.md)** - Decida qué reproducen las pantallas del calendario
- **[Elegir un modo de vinculación](../getting-started/pairing-modes.md)** - Compare el Modo programado con el Modo de plan y la exploración de proveedores por su cuenta

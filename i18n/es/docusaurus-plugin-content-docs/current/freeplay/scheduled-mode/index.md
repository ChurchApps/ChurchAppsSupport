---
title: "Modo programado"
description: "Configure los TV de FreePlay para reproducir listas de reproducción en un calendario en FreePlay Admin, para que las pantallas inicien y se detengan solas y sigan funcionando si el Wi-Fi se cae."
---

# Modo programado

<div class="article-intro">

El Modo programado permite que un TV de FreePlay funcione solo. Usted crea listas de reproducción y las coloca en un calendario en **FreePlay Admin**, en [admin.freeplay.church](https://admin.freeplay.church). Cada TV emparejado a ese calendario descarga la semana siguiente y reproduce lo que esté programado, según el reloj, sin que nadie presione Iniciar. Como los archivos ya están descargados, la reproducción continúa aunque se caiga el Wi-Fi.

</div>

:::tip
FreePlay Admin usa su inicio de sesión de ChurchApps, el mismo que usa para B1 Admin. No hay que crear una cuenta aparte. Vea [Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md) para iniciar sesión y encontrar su camino.
:::

## Cómo encaja todo

FreePlay Admin tiene cuatro páginas principales, enumeradas en la parte superior del sitio:

- **[Pantallas](./managing-screens.md)**: los TV que ha emparejado y su estado
- **[Calendarios](./scheduling-the-calendar.md)**: qué se reproduce y cuándo. Cada calendario es un horario semanal, normalmente para un lugar como el Vestíbulo, y cada pantalla emparejada a él reproduce lo que esté programado
- **[Listas de reproducción](./building-playlists.md)**: bucles de imágenes y videos que elige de sus proveedores de contenido
- **[Proveedores](./building-playlists.md#connecting-providers)**: las fuentes de contenido de las que toman sus listas de reproducción. Conecta cada una una vez para toda la iglesia

Cuando nada está programado, las pantallas de un calendario reproducen su **bucle predeterminado**. Si el calendario no tiene bucle predeterminado, las pantallas se apagan.

## Cómo se diferencia del Modo Plan

- **[Modo Plan](../plan-mode/index.md)** sigue un tipo de plan de servicio de B1 Admin. Alguien presiona **Iniciar plan** en el TV, y la lección se reproduce cuando lo hace
- **El Modo programado** sigue un calendario. El contenido comienza y se detiene a las horas que usted establece, así que funciona bien para la señalización del vestíbulo, bucles de anuncios y salones de clase donde la lección debe estar en pantalla antes de que alguien entre

Una entrada del calendario todavía puede reproducir un plan de servicio. Elija el tipo de plan en **Planes de servicio** al agregar un evento, y la pantalla reproduce el plan de esa semana desde B1 Admin. Esto incluye las lecciones de GO! Curriculum, incluso las que haya personalizado en el plan. La pantalla usa el inicio de sesión de GO! Curriculum vinculado al ministerio del tipo de plan en B1 Admin, o la conexión de GO! Curriculum de la iglesia si el ministerio no tiene una.

## Primeros pasos {#getting-started}

Hasta que complete cada uno de estos pasos, la página **Pantallas** muestra una lista de verificación **Primeros pasos** con un enlace para cada paso:

1. **Conecte un proveedor**: vincule Dropbox, OneDrive, Lessons.church u otra fuente en la página **Proveedores**
2. **Cree una lista de reproducción**: elija imágenes y videos de un proveedor
3. **Colóquela en el calendario**: agregue un calendario y luego elija qué se reproduce cuándo, o configure su bucle predeterminado
4. **Empareje una pantalla**: ingrese el código de cuatro letras que aparece en el TV y elija su calendario

Haga clic en **Ocultar** para descartar la lista de verificación.

:::tip
Presione **Ctrl+K** (**⌘K** en una Mac), presione **/**, o haga clic en el cuadro de búsqueda del encabezado para abrir la paleta de comandos. Desde ahí puede ir a cualquier página o iniciar una acción como **Emparejar pantalla**, **Agregar lista de reproducción**, **Agregar evento del calendario** o **Agregar calendario**. Vea [Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## En esta sección

- **[Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md)**: inicie sesión, encuentre las cuatro páginas y use la paleta de comandos
- **[Emparejar una pantalla](./pairing-a-screen.md)**: muestre el código en el TV y empárejelo en FreePlay Admin
- **[Administrar pantallas](./managing-screens.md)**: revise el estado y las descargas, y mueva pantallas entre calendarios
- **[Conectar proveedores y crear listas de reproducción](./building-playlists.md)**: vincule fuentes de contenido y cree bucles de imágenes y videos
- **[Programar el calendario](./scheduling-the-calendar.md)**: agregue calendarios, decida qué se reproduce cuándo y qué pasa cuando termina antes
- **[Reproducción programada en el TV](./scheduled-playback.md)**: lo que hace el TV por su cuenta y cómo usar el control remoto durante la reproducción

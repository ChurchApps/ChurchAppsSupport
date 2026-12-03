---
title: "Modo programado"
description: "Haz que los TV de FreePlay reproduzcan listas según un calendario en FreePlay Admin: inician y se detienen solos y siguen si se cae el Wi-Fi."
---

# Modo programado

<div class="article-intro">

El Modo programado permite que un televisor FreePlay funcione solo. Usted crea listas de reproducción y las coloca en un calendario en **FreePlay Admin**, en [admin.freeplay.church](https://admin.freeplay.church). Cada TV vinculado a ese calendario descarga la semana siguiente y reproduce lo que esté programado, según el reloj, sin que nadie presione Iniciar. Como los archivos ya están descargados, la reproducción continúa aunque se caiga la conexión Wi-Fi.

</div>

:::tip
FreePlay Admin usa su inicio de sesión de ChurchApps, el mismo que utiliza en B1 Admin. No hay que crear una cuenta aparte. Consulte [Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md) para iniciar sesión y orientarse.
:::

## Cómo encaja todo

FreePlay Admin tiene cuatro páginas principales, enumeradas en la parte superior del sitio:

- **[Pantallas](./managing-screens.md)**: los TV que ha vinculado, su estado y los **grupos de pantallas** a los que pertenecen. Las pantallas de un grupo comparten un calendario y un bucle predeterminado
- **[Listas de reproducción](./building-playlists.md)**: bucles de imágenes y videos que elige de sus proveedores de contenido
- **[Calendario](./scheduling-the-calendar.md)**: lo que reproduce cada grupo de pantallas y cuándo
- **[Proveedores](./building-playlists.md#connecting-providers)**: las fuentes de contenido de donde toman sus listas de reproducción. Conecta cada uno una sola vez para toda la iglesia

Cuando no hay nada programado, las pantallas de un grupo reproducen su **bucle predeterminado**. Si el grupo no tiene un bucle predeterminado, las pantallas se apagan.

## En qué se diferencia del Modo plan

- **[Modo plan](../plan-mode/index.md)** sigue un tipo de plan de servicio de B1 Admin. Alguien presiona **Iniciar plan** en el TV, y la lección se reproduce cuando lo hace
- **El Modo programado** sigue un calendario. El contenido inicia y se detiene en las horas que usted fija, por lo que funciona bien para la señalización del vestíbulo, los bucles de anuncios y las aulas donde la lección debe estar en pantalla antes de que llegue alguien

Una entrada del calendario también puede reproducir un plan de servicio. Elija el tipo de plan en **Planes de servicio** al añadir un horario, y la pantalla reproducirá el plan que esté vigente en B1 Admin esa semana. Esto incluye las lecciones de GO! Curriculum, incluso las que haya personalizado en el plan. La pantalla usa el inicio de sesión de GO! Curriculum vinculado al ministerio del tipo de plan en B1 Admin, o la conexión de GO! Curriculum de la iglesia si el ministerio no tiene una.

## Primeros pasos {#getting-started}

Hasta que complete cada uno de estos pasos, la página **Pantallas** muestra una lista de verificación **Primeros pasos** con un enlace para cada paso:

1. **Conecte un proveedor**: vincule Dropbox, OneDrive, Lessons.church u otra fuente en la página **Proveedores**
2. **Cree una lista de reproducción**: elija imágenes y videos de un proveedor
3. **Colóquela en el calendario**: elija qué se reproduce y cuándo, o establezca un bucle predeterminado para el grupo
4. **Vincule una pantalla**: escriba el código de cuatro letras que aparece en el TV

Haga clic en **Ocultar** para descartar la lista de verificación.

:::tip
Presione **Ctrl+K** (**⌘K** en un Mac), presione **/**, o haga clic en el cuadro de búsqueda del encabezado, para abrir la paleta de comandos. Desde ahí puede ir a cualquier página o iniciar una acción como **Vincular pantalla**, **Añadir lista de reproducción** o **Añadir horario**. Consulte [Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md#the-command-palette).
:::

## En esta sección

- **[Cómo moverse por FreePlay Admin](./getting-around-freeplay-admin.md)**: inicie sesión, encuentre las cuatro páginas y use la paleta de comandos
- **[Vincular una pantalla](./pairing-a-screen.md)**: muestre el código en el TV y vincúlelo en FreePlay Admin
- **[Administrar pantallas y grupos](./managing-screens.md)**: revise el estado y las descargas, y organice las pantallas en grupos
- **[Conectar proveedores y crear listas de reproducción](./building-playlists.md)**: vincule fuentes de contenido y cree bucles de imágenes y videos
- **[Programar el calendario](./scheduling-the-calendar.md)**: decida qué se reproduce y cuándo, y qué pasa cuando termina antes de tiempo
- **[Reproducción programada en el TV](./scheduled-playback.md)**: lo que hace el TV por su cuenta y cómo usar el control remoto durante la reproducción

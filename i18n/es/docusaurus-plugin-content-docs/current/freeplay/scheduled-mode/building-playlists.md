---
title: "Conectar proveedores y crear listas de reproducción"
description: "Configure los proveedores de contenido conectados en FreePlay Admin, y luego cree, organice y previsualice listas de reproducción para las pantallas de TV programadas."
---

# Conectar proveedores y crear listas de reproducción

<div class="article-intro">

Una lista de reproducción es un bucle de imágenes y videos que coloca en el calendario. En FreePlay Admin conecta sus proveedores de contenido una sola vez para toda la iglesia. Luego crea listas de reproducción eligiendo archivos de esos proveedores.

</div>

## Video de capacitación

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Inicie sesión en FreePlay Admin en [admin.freeplay.church](https://admin.freeplay.church)
- Tenga el usuario y la contraseña de cualquier cuenta de proveedor que quiera vincular, como Dropbox u OneDrive

</div>

## Conectar proveedores {#connecting-providers}

La página **Proveedores** muestra sus fuentes de contenido en secciones:

- **Conectados**: proveedores que puede usar en este momento. Los proveedores públicos que no necesitan inicio de sesión, como Lessons.church y Bible Project, siempre aparecen aquí como **Público · no requiere inicio de sesión**. Las cuentas vinculadas muestran **Cuenta vinculada** y cuándo vence el vínculo.
- **Disponibles**: proveedores en la nube que requieren que inicie sesión antes de poder usarlos.
- **Red local**: proveedores solo para la red de la LAN, como **FreeShow** (**En la red de su iglesia · cada TV lo encuentra por sí mismo**), que no requieren iniciar sesión a través de FreePlay Admin.
- **Personalizados**: los archivos `.json` de proveedores personalizados de su iglesia.

Para conectar un proveedor:

1. Vaya a **Proveedores**.
2. Busque el proveedor en **Disponibles** y haga clic en **Conectar**.
3. Inicie sesión en su cuenta con ese proveedor:
   - **Dropbox**, **Google Drive**, **OneDrive** y **GO! Curriculum** abren una ventana emergente de inicio de sesión. La fila lo indica, por ejemplo **Iniciar sesión con Google · abre una ventana emergente**. Si no aparece nada, permita las ventanas emergentes para admin.freeplay.church. Cerrar la ventana cancela el inicio de sesión.
   - **SignPresenter** y **B1.Church** muestran un enlace y un código. Visite el enlace, ingrese el código (hay un botón de copiar junto a él) y apruebe el acceso. El diálogo dice **Esperando que autorice...** y se actualiza solo cuando termina.
4. Cuando vea **¡Cuenta vinculada con éxito!**, el proveedor pasa a **Conectados**.

Los proveedores conectados tienen hasta tres acciones:

- **Explorar**: revise las carpetas del proveedor en un diálogo, la misma vista que obtiene al agregar elementos a una lista de reproducción
- **Actualizar**: renueve el inicio de sesión del proveedor y confirme con un mensaje de estado. Solo aparece en cuentas vinculadas
- **Desvincular**: desconecta la cuenta después de confirmar. Las listas de reproducción que usan sus archivos se mantienen como están, pero las pantallas no pueden obtener esos archivos hasta que vuelva a conectarla

Si un proveedor muestra **El inicio de sesión caducó · vuelva a conectarse para que las pantallas puedan seguir actualizándose**, haga clic en **Reconnect** e inicie sesión de nuevo. Mientras tanto, las pantallas siguen reproduciendo lo que ya descargaron.

Los proveedores públicos solo tienen **Explorar**, ya que no hay nada en qué iniciar sesión.

:::info
Las conexiones de proveedores en FreePlay Admin pertenecen a toda la iglesia, no a una persona ni a un TV. Las pantallas programadas obtienen sus archivos a través de estas conexiones, así que no tiene que iniciar sesión en cada proveedor en cada TV.
:::

### Proveedores personalizados {#custom-providers}

Si su iglesia publica su propia biblioteca de medios como un archivo de proveedor (un archivo `.json` en una dirección `https://`), agréguelo en la sección **Personalizados** al final de la página **Proveedores**. Necesita el permiso **Editar configuración de la iglesia** para agregar, actualizar o quitar uno.

1. Haga clic en **Agregar proveedor personalizado**.
2. Pegue la dirección del archivo en **URL del JSON del proveedor** y haga clic en **Agregar proveedor**. FreePlay Admin carga y verifica el archivo primero, y le avisa si no puede. El enlace **Cómo crear uno** abre la [guía de proveedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. El proveedor aparece en las listas de proveedores con una etiqueta **Personalizado**. Conéctelo como cualquier otro proveedor. Uno que no necesita inicio de sesión está listo para explorar de inmediato.

Cada proveedor personalizado en la sección **Personalizados** muestra su nombre y su dirección. **Actualizar** toma los cambios después de que edite el archivo, y **Quitar** lo elimina después de confirmar. Las pantallas programadas para una de sus carpetas dejan de cargarlas. **No se pudo acceder a esta URL · se usa la última copia guardada** significa que el archivo no se pudo cargar la última vez que FreePlay Admin lo intentó.

La lista se comparte con B1 Admin: un proveedor personalizado agregado aquí también aparece en la configuración de Proveedores de contenido de B1 Admin, y uno agregado allí aparece aquí. Vea [Agregar un proveedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La página Listas de reproducción

La página **Listas de reproducción** muestra cada lista en una tabla con su **Nombre**, la cantidad de **Elementos**, la **Duración** total, **Usada en** (**Bucle predeterminado · Vestíbulo** para un calendario, **2 eventos del calendario** o **No está en un calendario**), y la fecha de la última **Actualización**. Use **Buscar listas de reproducción** para filtrar la lista. Cada fila tiene estas acciones:

- **Presentar**: reproduce la lista de reproducción en pantalla completa en su navegador. Solo aparece cuando la lista tiene elementos
- **Editar**: abre el editor de listas de reproducción. Hacer clic en el nombre hace lo mismo
- **Duplicar**: crea una copia llamada "(copia)" y la abre

## Crear una lista de reproducción

1. Vaya a **Listas de reproducción** y haga clic en **Agregar lista de reproducción**.
2. Ingrese un **Nombre**, por ejemplo "Bucle de bienvenida".
3. Haga clic en **Agregar lista de reproducción**. Se abre el editor de la lista.

## Agregar elementos

El editor de la lista muestra los **Elementos** de su lista a la izquierda y **Agregar desde proveedor** a la derecha.

1. A la derecha, elija una pestaña de proveedor. Solo aparecen los proveedores conectados. Para agregar otra fuente, haga clic en **Conectar otro**, que abre la página **Proveedores**.
2. Haga clic en las carpetas para entrar en ellas. Use la ruta de navegación para subir de nivel. Una carpeta sin contenido dice **No hay nada en esta carpeta.**
3. Haga clic en un archivo para agregarlo al final de la lista. Cada tarjeta de archivo dice **Imagen**, **Video** o **Audio**, con la duración cuando el proveedor la informa. Los archivos que ya están en la lista llevan una marca de verificación.
4. Para agregar todo lo que está en la carpeta actual de una vez, haga clic en **Agregar todo**. El botón muestra cuántos archivos todavía no están en la lista, por ejemplo **Agregar todo (6)**.
5. Haga clic en **Guardar** en la parte superior del editor. El resumen allí dice **Elementos · 8 · 2:30**.

:::warning
Los cambios no se guardan hasta que haga clic en **Guardar**. Mientras tenga cambios sin guardar, el resumen dice **Cambios sin guardar**. Haga clic en **Descartar cambios** para devolver la lista a como estaba en el último guardado.
:::

## Organizar elementos

En la lista de **Elementos** a la izquierda:

- **Reordenar**: arrastre un elemento por su controlador a la izquierda
- **Tiempo de las imágenes**: las imágenes se muestran 10 segundos por defecto. Cambie la cantidad de segundos junto a una imagen (1 segundo es el mínimo)
- **Videos**: los videos muestran **Se reproduce hasta el final** (o **En bucle** para videos de fondo en bucle) con la duración después, cuando el proveedor la informa
- **Quitar**: saca un elemento de la lista de reproducción

Cada elemento muestra su miniatura, título y de dónde viene, por ejemplo **Dropbox · Vestíbulo / bienvenida.jpg**. El resumen en la parte superior muestra la cantidad de elementos y la duración total de la lista, contando la duración informada de cada video cuando la hay.

## Cambiar el nombre, duplicar y eliminar

El panel a la izquierda del editor muestra una pila con las primeras tres miniaturas, la cantidad de elementos y la duración total, y dónde se usa la lista: una etiqueta **Bucle predeterminado · Vestíbulo** para cada calendario que la reproduce en bucle, y **Usada en 2 eventos del calendario** o **Aún no está en un calendario**, además de cuándo se guardó por última vez. También tiene estas acciones:

- **Presentar**: reproduce la lista en su navegador. Se desactiva mientras la lista esté vacía
- **Cambiar nombre**: cambia el nombre de la lista. El nuevo nombre se guarda de inmediato
- **Duplicar**: crea una copia para editarla por separado
- **Eliminar**: quita la lista después de confirmar. Si es el bucle predeterminado de un calendario, el diálogo de confirmación le advierte que esas pantallas quedarán apagadas entre eventos; los eventos del calendario que la reproducen muestran el bucle predeterminado en su lugar

## Presentar una lista de reproducción en su navegador

Haga clic en **Presentar** para reproducir la lista en pantalla completa en su navegador. Es útil para previsualizar una lista de reproducción, o para ejecutarla desde una laptop conectada a un proyector. La lista se reproduce en bucle. Mueva el mouse para mostrar la barra de controles, que dice por ejemplo **Bucle de bienvenida · 2 de 8 — Welcome.jpg** con **Siguiente:**, una barra de progreso y botones en los que se puede hacer clic para Anterior, Reproducir/Pausar, Siguiente, Pantalla completa y Salir. Se oculta de nuevo después de unos segundos. También puede usar estas teclas:

| Tecla | Acción |
|---|---|
| **Espacio** | Pausar o reanudar |
| **←** / **→** | Elemento anterior o siguiente |
| **F** | Activar o desactivar pantalla completa |
| **Esc** | Salir |

## Artículos relacionados

- **[Programar el calendario](./scheduling-the-calendar.md)**: coloque su lista de reproducción en un calendario
- **[Administrar pantallas](./managing-screens.md)**: verifique que sus pantallas hayan descargado sus listas de reproducción
- **[Proveedores de contenido](../content-providers/index.md)**: proveedores que puede conectar en el propio TV

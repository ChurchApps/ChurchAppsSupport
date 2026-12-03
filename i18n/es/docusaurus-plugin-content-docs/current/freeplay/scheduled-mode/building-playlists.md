---
title: "Conectar proveedores y crear listas de reproducción"
description: "Configura proveedores conectados en FreePlay Admin y luego crea, ordena y previsualiza listas para las pantallas programadas."
---

# Conectar proveedores y crear listas de reproducción

<div class="article-intro">

Una lista de reproducción es un bucle de imágenes y videos que colocas en el calendario. En FreePlay Admin conectas tus proveedores de contenido una vez para toda la iglesia. Después, creas listas de reproducción eligiendo archivos de esos proveedores.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Inicia sesión en FreePlay Admin en [admin.freeplay.church](https://admin.freeplay.church)
- Ten a mano el acceso de cualquier cuenta de proveedor que quieras vincular, como Dropbox u OneDrive

</div>

## Conectar proveedores {#connecting-providers}

La página **Proveedores** enumera tus fuentes de contenido en dos secciones:

- **Conectados**: proveedores que puedes usar en este momento. Los proveedores públicos que no requieren inicio de sesión, como Lessons.church y Bible Project, siempre aparecen aquí como **Público · no requiere inicio de sesión**. Las cuentas vinculadas muestran **Cuenta vinculada** y cuándo caduca el vínculo.
- **Disponibles**: proveedores que requieren que inicies sesión antes de poder usarlos.

Para conectar un proveedor:

1. Ve a **Proveedores**.
2. Busca el proveedor en **Disponibles** y haz clic en **Conectar**.
3. Inicia sesión en tu cuenta de ese proveedor:
   - **Dropbox**, **Google Drive**, **OneDrive** y **GO! Curriculum** abren una ventana emergente de inicio de sesión. La fila lo indica, por ejemplo **Inicia sesión con Google · se abre una ventana emergente**. Si no aparece nada, permite las ventanas emergentes para admin.freeplay.church. Cerrar la ventana cancela el inicio de sesión.
   - **SignPresenter** y **B1.Church** muestran un enlace y un código. Visita el enlace, introduce el código (hay un botón de copiar junto a él) y aprueba el acceso. El diálogo dice **Esperando tu autorización...** y se actualiza solo cuando termines.
4. Cuando veas **¡Cuenta vinculada correctamente!**, el proveedor pasará a **Conectados**.

Los proveedores conectados tienen hasta tres acciones:

- **Explorar**: revisa las carpetas del proveedor en un diálogo, la misma vista que aparece al añadir elementos a una lista
- **Actualizar**: renueva el inicio de sesión del proveedor. Solo aparece para cuentas vinculadas
- **Desvincular**: desconecta la cuenta de inmediato, sin confirmación. Las listas que usan sus archivos se mantienen igual, pero las pantallas no pueden obtener esos archivos hasta que vuelvas a conectarla

Los proveedores públicos solo tienen **Explorar**, ya que no hay nada en lo que iniciar sesión.

:::info
Las conexiones de proveedores en FreePlay Admin pertenecen a toda la iglesia, no a una persona ni a una TV en particular. Las pantallas programadas obtienen sus archivos a través de estas conexiones, así que no necesitas iniciar sesión en cada proveedor en cada TV.
:::

**FreeShow** aparece como **En la red de tu iglesia · cada TV la encuentra por sí misma**. No hay nada que conectar para ella en FreePlay Admin.

### Proveedores personalizados {#custom-providers}

Si tu iglesia publica su propia biblioteca de medios como archivo de proveedor (un archivo `.json` en una dirección `https://`), añádelo en la sección **Personalizado**, al final de la página **Proveedores**. Necesitas el permiso **Editar configuración de la iglesia** para añadir, recargar o quitar uno.

1. Haz clic en **Añadir proveedor personalizado**.
2. Pega la dirección del archivo en **URL del JSON del proveedor** y haz clic en **Añadir proveedor**. FreePlay Admin carga y revisa primero el archivo, y te indica si no puede hacerlo. El enlace **Cómo crear uno** abre la [guía de proveedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. El proveedor aparece en las listas de proveedores con una etiqueta **Personalizado**. Conéctalo como cualquier otro proveedor. Uno que no necesita inicio de sesión está listo para explorarse de inmediato.

Cada proveedor personalizado de la sección **Personalizado** muestra su nombre y su dirección. **Recargar** toma los cambios después de editar el archivo, y **Quitar** lo elimina tras confirmarlo. Las pantallas programadas para una de sus carpetas dejan de cargarlas. **No se pudo acceder a esta URL · se usa la última copia guardada** significa que el archivo no pudo cargarse la última vez que FreePlay Admin lo intentó.

La lista se comparte con B1 Admin: un proveedor personalizado añadido aquí también aparece en la configuración de Proveedores de contenido de B1 Admin, y uno añadido allí aparece aquí. Consulte [Agregar un proveedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## La página de listas de reproducción

La página **Listas de reproducción** muestra cada lista en una tabla con su **Nombre**, número de **Elementos**, **Duración** total, **Usada por** (**Bucle predeterminado · Lobby** para un grupo, **2 programaciones** o **Sin programar**) y la fecha de su última **Actualización**. Usa **Buscar listas de reproducción** para filtrar la lista. Cada fila tiene estas acciones:

- **Presentar**: reproduce la lista en pantalla completa en tu navegador. Solo aparece cuando la lista tiene elementos
- **Editar**: abre el editor de listas. Hacer clic en el nombre hace lo mismo
- **Duplicar**: crea una copia llamada "(copia)" y la abre

## Crear una lista de reproducción

1. Ve a **Listas de reproducción** y haz clic en **Añadir lista de reproducción**.
2. Escribe un **Nombre**, por ejemplo "Bucle de bienvenida".
3. Haz clic en **Añadir lista de reproducción**. Se abrirá el editor de listas.

## Añadir elementos

El editor de listas muestra los **Elementos** de tu lista a la izquierda y **Añadir desde proveedor** a la derecha.

1. A la derecha, elige una pestaña de proveedor. Solo aparecen los proveedores conectados. Para añadir otra fuente, haz clic en **Conectar otro**, que abre la página **Proveedores**.
2. Haz clic en las carpetas para entrar en ellas. Usa la ruta de migas de pan para volver atrás. Una carpeta vacía dice **No hay nada en esta carpeta.**
3. Haz clic en un archivo para añadirlo al final de la lista. Cada tarjeta de archivo indica **Imagen**, **Vídeo** o **Audio**, con la duración cuando el proveedor la informa. Los archivos que ya están en la lista se marcan con una marca de verificación.
4. Para añadir de una vez todo lo de la carpeta actual, haz clic en **Añadir todo**. El botón muestra cuántos archivos aún no están en la lista, por ejemplo **Añadir todo (6)**.
5. Haz clic en **Guardar** en la parte superior del editor. El resumen allí dice **Elementos · 8 · 2:30**.

:::warning
Los cambios no se guardan hasta que hagas clic en **Guardar**. Haz clic en **Cancelar** para salir sin guardar.
:::

## Organizar elementos

En la lista de **Elementos** de la izquierda:

- **Reordenar**: arrastra un elemento por su asa de la izquierda
- **Duración de imágenes**: las imágenes se muestran 10 segundos por defecto. Cambia el número de segundos junto a una imagen (1 segundo es el mínimo)
- **Videos**: los videos muestran **Se reproduce hasta el final** y duran toda su longitud, con la duración después cuando el proveedor la informa
- **Quitar**: saca un elemento de la lista

Cada elemento muestra su miniatura, su título y de dónde viene, por ejemplo **Dropbox · Lobby / welcome.jpg**. El resumen de la parte superior muestra el número de elementos y la duración total de la lista, contando la duración informada de cada vídeo cuando la hay.

## Cambiar nombre, duplicar y eliminar

El panel de la izquierda del editor muestra una pila con las tres primeras miniaturas, el número de elementos y la duración total, y dónde se usa la lista: una etiqueta **Bucle predeterminado · Lobby** por cada grupo que la repite, y **Usada por 2 programaciones** o **Aún no está en una programación**, además de cuándo se guardó por última vez. También tiene estas acciones:

- **Presentar**: reproduce la lista en tu navegador. Se desactiva mientras la lista esté vacía
- **Cambiar nombre**: modifica el nombre de la lista. El nuevo nombre se guarda de inmediato
- **Duplicar**: crea una copia para editarla por separado
- **Eliminar**: quita la lista después de confirmar. Las programaciones que la reproducían vuelven al bucle predeterminado del grupo

## Presentar una lista en tu navegador

Haz clic en **Presentar** para reproducir la lista a pantalla completa en tu navegador. La lista se repite en bucle. Es útil para previsualizar una lista o para ejecutarla desde una laptop conectada a un proyector. Mueve el ratón para mostrar la barra de controles, que muestra por ejemplo **Bucle de bienvenida · 2 de 8 — Welcome.jpg** con **Siguiente:** y una barra de progreso, y se oculta de nuevo tras unos segundos. Usa estas teclas:

| Tecla | Acción |
|---|---|
| **Espacio** | Pausar o reanudar |
| **←** / **→** | Elemento anterior o siguiente |
| **F** | Activar o desactivar pantalla completa |
| **Esc** | Salir |

## Artículos relacionados

- **[Programar el calendario](./scheduling-the-calendar.md)**: coloca tu lista en el calendario de un grupo de pantallas
- **[Gestionar pantallas y grupos](./managing-screens.md)**: asigna una lista como bucle predeterminado de un grupo
- **[Proveedores de contenido](../content-providers/index.md)**: proveedores que puedes conectar en la propia TV

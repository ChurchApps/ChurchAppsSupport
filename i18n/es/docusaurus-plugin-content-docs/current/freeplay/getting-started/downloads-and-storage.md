---
title: "Descargas y almacenamiento"
description: "Consulte lo que FreePlay ha guardado en un televisor, reproduzca o elimine descargas desde Configuración, y aprenda cómo FreePlay libera espacio por su cuenta cuando el almacenamiento se llena."
---

# Descargas y almacenamiento

<div class="article-intro">

Todo lo que FreePlay reproduce sin conexión vive en el almacenamiento del televisor. La pantalla **Descargas**, en **Configuración**, enumera las lecciones y carpetas que ha guardado, le permite reproducirlas de nuevo sin conexión y eliminarlas para liberar espacio. FreePlay también limpia por sí solo las descargas antiguas cuando el dispositivo se llena.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale FreePlay e inícielo. Consulte [Primeros pasos](./index.md)
- Descargue algo primero, por ejemplo una lección de un proveedor. Consulte [Explorar y descargar contenido](../content-providers/browsing-content.md)

</div>

## Abrir la pantalla de Descargas

1. Abra **Configuración** en la parte inferior de la barra lateral.
2. Seleccione **Descargas** (la fila dice **Reproducir o eliminar contenido guardado en este dispositivo**).

La pantalla **Descargas** muestra una cuadrícula de tarjetas, de tres por fila. Cada tarjeta tiene una imagen de portada (o un icono de descarga cuando no hay imagen), un título y una descripción cuando la hay. La descarga más reciente aparece primero.

Si no se ha guardado nada en este televisor, la pantalla dice **Todavía no hay descargas**.

## Qué aparece en esta lista

La pantalla de Descargas enumera el contenido que guardó a propósito:

- **Descargas de proveedores** - Una lección o carpeta que descargó con el botón **Descargar** desde un proveedor de contenido
- **Planes** - El plan de servicio actual descargado en el [Modo plan](../plan-mode/index.md)

Dos tipos de archivos guardados se gestionan en otro lugar y no aparecen en esta lista:

- **Contenido programado** - Archivos que un televisor en el [Modo programado](../scheduled-mode/index.md) descarga para su calendario. FreePlay los añade y los quita por sí solo a medida que cambia el calendario
- **Diapositivas de anuncios** - Se gestionan desde la **Configuración del proveedor**. Consulte [Anuncios](../content-providers/announcements.md)

:::info
FreePlay revisa cada descarga cuando se abre la pantalla. Si alguno de los archivos de una descarga falta en el almacenamiento, esa descarga se quita de la lista. Descárguela de nuevo desde el proveedor para recuperarla.
:::

## Reproducir una descarga

1. Resalte una tarjeta con el control remoto y pulse **Seleccionar**.
2. El reproductor se abre y reproduce el contenido desde el almacenamiento, así que funciona sin conexión a internet.
3. Pulse **Atrás** para volver a la pantalla **Descargas**.

Consulte [Reproducir contenido](../content-providers/playing-content.md) para ver los controles del mando durante la reproducción.

## Eliminar una descarga

1. Resalte la tarjeta que desea quitar. Aparece un icono de papelera en su esquina superior derecha.
2. Desplácese hasta el icono de papelera y pulse **Seleccionar**. También puede mantener pulsado **Seleccionar** sobre la tarjeta.
3. Los archivos de la descarga se eliminan de inmediato y la tarjeta desaparece. No hay ningún paso de confirmación.

Una lección eliminada puede volver a descargarse desde su proveedor en cualquier momento.

## Cómo libera espacio FreePlay por su cuenta

Cuando el espacio libre baja de unos 500 MB, FreePlay elimina las descargas que lleva más tiempo sin reproducir, hasta que vuelva a haber unos 1 GB libres. Elimina lecciones completas, nunca la mitad de una, y nunca elimina la lección que está descargando en ese momento.

Esta comprobación se ejecuta cada vez que FreePlay empieza una descarga nueva, incluido cuando un televisor en Modo programado obtiene el contenido de su calendario. Por eso, un televisor vinculado a un calendario puede eliminar descargas antiguas de proveedores para dar espacio a lo programado.

:::warning
Un televisor en Modo programado deja de descargar contenido del calendario cuando quedan menos de unos 300 MB libres y no hay nada más que se pueda eliminar. En FreePlay Admin, una pantalla así muestra **N archivos que faltan**. Elimine las descargas que ya no necesita, o cambie a un dispositivo con más almacenamiento. Consulte [Elegir un dispositivo](./choosing-a-device.md).
:::

## Revisar el espacio libre

FreePlay no muestra cifras de almacenamiento en el televisor. La configuración de su propio dispositivo sí las muestra, por ejemplo en **Configuración > Mi Fire TV > Acerca de** en un Fire TV.

En un televisor vinculado a un calendario, FreePlay Admin también muestra el almacenamiento. Abra la pantalla desde la página **Pantallas** y revise **Almacenamiento** en la sección **Dispositivo**, que dice **N GB libres**. Consulte [Gestionar pantallas y grupos](../scheduled-mode/managing-screens.md).

## Artículos relacionados

- **[Explorar y descargar contenido](../content-providers/browsing-content.md)** - Descargue lecciones antes del domingo
- **[Elegir un dispositivo](./choosing-a-device.md)** - Por qué importa el tamaño del almacenamiento al comprar un dispositivo
- **[Reproducción programada en el televisor](../scheduled-mode/scheduled-playback.md)** - Cómo un televisor vinculado descarga la semana siguiente

---
title: "Descargas y almacenamiento"
description: "Vea lo que FreePlay ha guardado en un televisor, reproduzca o elimine descargas desde Settings y conozca cómo FreePlay libera espacio por sí solo cuando el almacenamiento se queda corto."
---

# Descargas y almacenamiento

<div class="article-intro">

Todo lo que FreePlay reproduce sin conexión está en el almacenamiento del televisor. La pantalla **Downloads** en **Settings** enumera las lecciones y carpetas que ha guardado, le permite reproducirlas de nuevo sin conexión y eliminarlas para liberar espacio. FreePlay también limpia las descargas antiguas por sí solo cuando el dispositivo se llena.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale FreePlay y ábralo. Vea [Primeros pasos](./index.md)
- Descargue algo primero, por ejemplo una lección de un proveedor. Vea [Explorar y descargar contenido](../content-providers/browsing-content.md)

</div>

## Abrir la pantalla de descargas

1. Abra **Settings** al final de la barra lateral.
2. Seleccione **Downloads** (la fila dice **Play or delete content saved on this device**).

La pantalla **Downloads** muestra una cuadrícula de tarjetas, tres por fila. Cada tarjeta tiene una imagen de portada (o un icono de descarga cuando no hay imagen), un título y una descripción cuando la hay. Una lección descargada de Lessons.church muestra la portada y el nombre de la lección, con la clase debajo. La descarga más reciente aparece primero.

Si no se ha guardado nada en este televisor, la pantalla dice **No downloads yet**.

## Qué aparece aquí

La pantalla Downloads enumera el contenido que guardó a propósito:

- **Descargas de proveedores** - Una lección o carpeta que descargó con el botón **Download** desde un proveedor de contenido
- **Planes** - El plan de servicio actual descargado en [Modo de plan](../plan-mode/index.md)

Dos tipos de archivos guardados se gestionan en otro lugar y no aparecen en esta lista:

- **Contenido programado** - Archivos que un televisor en el [Modo programado](../scheduled-mode/index.md) descarga para su calendario. FreePlay los agrega y los elimina por sí solo a medida que cambia el calendario
- **Diapositivas de anuncios** - Se administran desde la **Provider Settings** del proveedor. Vea [Anuncios](../content-providers/announcements.md)

:::info
FreePlay revisa cada descarga cuando se abre la pantalla. Si alguno de los archivos de una descarga falta en el almacenamiento, esa descarga se quita de la lista. Descárguela de nuevo desde el proveedor para recuperarla.
:::

## Reproducir una descarga

1. Resalte una tarjeta con el control remoto y presione **Select**.
2. El reproductor se abre y reproduce el contenido desde el almacenamiento, así que funciona sin conexión a internet.
3. Presione **Back** para volver a la pantalla **Downloads**.

Vea [Reproducir contenido](../content-providers/playing-content.md) para los controles del control remoto durante la reproducción.

## Eliminar una descarga

1. Resalte la tarjeta que quiere quitar. Aparece un icono de papelera con **Hold OK to delete** en su esquina superior derecha.
2. Mantenga presionado **Select** (OK) sobre la tarjeta. En una pantalla táctil, puede tocar la papelera en su lugar.
3. FreePlay le pide confirmación. Elija **Delete** para eliminar los archivos de la descarga, o **Cancel** para conservarla. La tarjeta desaparece una vez eliminada.

Una lección eliminada puede volver a descargarse desde su proveedor en cualquier momento.

## Cómo FreePlay libera espacio por sí solo

Cuando el espacio libre baja de unos 500 MB, FreePlay elimina las descargas que llevan más tiempo sin reproducirse, hasta que haya unos 1 GB libres de nuevo. Quita lecciones completas, nunca la mitad de una, y nunca elimina la lección que está descargando en ese momento.

Esta verificación se ejecuta cada vez que FreePlay empieza una nueva descarga, incluido cuando un televisor en Modo programado obtiene el contenido de su calendario. Un televisor emparejado con un calendario puede, por tanto, borrar descargas antiguas de proveedores para hacer espacio para lo programado.

:::warning
Un televisor en Modo programado deja de descargar contenido del calendario cuando queda menos de unos 300 MB libres y no se puede eliminar nada más. En FreePlay Admin, una pantalla así muestra **N files missing**. Elimine las descargas que ya no necesite, o cambie a un dispositivo con más almacenamiento. Vea [Elegir un dispositivo](./choosing-a-device.md).
:::

## Revisar el espacio libre

FreePlay no muestra cifras de almacenamiento en el televisor. La configuración propia de su dispositivo sí las muestra, por ejemplo en **Settings > My Fire TV > About** en un Fire TV.

Para un televisor emparejado con un calendario, FreePlay Admin también muestra el almacenamiento. Abra la pantalla desde la página **Screens** y mire **Storage** en la sección **Device**, que dice **N GB free**. Vea [Administrar pantallas](../scheduled-mode/managing-screens.md).

## Artículos relacionados

- **[Explorar y descargar contenido](../content-providers/browsing-content.md)** - Descargue lecciones antes del domingo
- **[Elegir un dispositivo](./choosing-a-device.md)** - Por qué importa el tamaño del almacenamiento al comprar un dispositivo
- **[Reproducción programada en el televisor](../scheduled-mode/scheduled-playback.md)** - Cómo un televisor emparejado descarga la semana siguiente

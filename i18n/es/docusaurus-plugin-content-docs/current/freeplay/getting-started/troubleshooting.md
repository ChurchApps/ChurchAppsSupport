---
title: "Solución de problemas de FreePlay"
description: "Solucione los problemas comunes de la aplicación de televisor FreePlay: una pantalla Sin conexión, un video que no se reproduce, un código de emparejamiento o de inicio de sesión caducado, una carpeta vacía o un televisor que perdió su programación."
---

# Solución de problemas de FreePlay

<div class="article-intro">

La mayoría de los problemas de FreePlay se deben a la conexión a internet, a un código caducado o a un archivo que no se descargó. Esta página enumera los mensajes que puede ver en el televisor, lo que significa cada uno y lo que debe hacer al respecto.

</div>

## El televisor dice "Sin conexión: el acceso a internet no está disponible actualmente" {#the-tv-says-offline-internet-access-is-currently-unavailable}

Esta pantalla aparece en el [Modo plan](../plan-mode/index.md) cuando FreePlay no puede conectarse a internet para cargar el plan actual, o cuando la carga tarda más de unos segundos.

- Si el plan se descargó antes, la pantalla dice **Aún puede reproducir lo que se descargó con anticipación.** Presione **Iniciar** para reproducirlo desde el almacenamiento.
- Si no se ha descargado nada, dice **Todavía no se ha descargado nada para reproducir sin conexión. Revise su conexión e intente de nuevo.** Vuelva a conectar el televisor al Wi-Fi, y luego presione **Atrás** para regresar a la pantalla **Content Providers** y abra **Today's Plan** otra vez.

:::tip
Descargue el contenido de la semana mientras el edificio tiene una buena conexión. Todo lo que descargue se reproduce sin internet el domingo. Consulte [Descargas y almacenamiento](./downloads-and-storage.md).
:::

## "Error al cargar el video" o "Error al cargar la imagen" {#video-failed-to-load-or-image-failed-to-load}

Durante la reproducción, un archivo que no se abre muestra este mensaje con **Saltando al siguiente elemento...** durante unos segundos, y luego FreePlay continúa por sí solo. Un video que no ha empezado en 15 segundos se trata de la misma manera.

- **Una imagen descargada que falla** se borra del almacenamiento para que la siguiente descarga obtenga una copia nueva. Descargue otra vez la lección desde su proveedor.
- **Un video en transmisión que falla** normalmente significa una conexión lenta. Descargue el contenido en lugar de transmitirlo.
- **En un televisor emparejado con un calendario**, FreePlay saca el archivo defectuoso de la rotación y lo vuelve a descargar por su cuenta.

## "Error de reproducción: presione atrás para regresar"

El reproductor encontró un error del que no pudo recuperarse. Presione **Atrás** para salir del reproductor y luego vuelva a abrir el contenido. Si el mismo elemento falla siempre, elimine la descarga desde **Settings > Downloads** y descárguela de nuevo.

## "No se pudo cargar el plan"

En el Modo plan, esto significa que el televisor está emparejado pero no hay ningún plan que mostrar. La pantalla añade **Asegúrese de que haya un plan programado para este tipo de plan.** Cree o programe un plan para ese tipo de plan en B1 Admin, y luego presione **Intentar de nuevo**.

## Un código de emparejamiento o de inicio de sesión caducó

- Los códigos de **Emparejar esta pantalla** duran 15 minutos. FreePlay muestra un código nuevo por su cuenta cuando se acaba el anterior, y puede seleccionar **Generar código nuevo** en cualquier momento. Introduzca siempre el código que muestra el televisor en ese momento. Consulte [Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md).
- Los **códigos de inicio de sesión de los proveedores** también caducan. La pantalla **Connect to** muestra **El código caduca en N minutos**. Si se acaba, verá **El código de autenticación caducó. Por favor intente de nuevo.** Seleccione **Generar código nuevo** o **Intentar de nuevo**. Consulte [Conectarse a los proveedores](../content-providers/connecting-providers.md).
- **No se pudo generar el código de emparejamiento** significa que el televisor no pudo conectarse a internet. Revise la conexión y seleccione **Intentar de nuevo**.

## "La conexión de (proveedor) ha caducado" {#connection-expired}

Cuando el televisor abre un proveedor y el proveedor se niega a renovar su inicio de sesión, FreePlay muestra **La conexión de (proveedor) ha caducado** y **Vuelva a emparejar este televisor para seguir mostrando su contenido.** Seleccione **Emparejar de nuevo** para ir directamente a la pantalla de inicio de sesión de ese proveedor y volver a conectarlo. Consulte [Conectarse a los proveedores](../content-providers/connecting-providers.md).

## "Ese código no coincide con ningún televisor" en FreePlay Admin

Las cuatro letras que escribió no coinciden con ningún televisor que esté esperando para emparejarse. Revise el código en la pantalla y asegúrese de que no haya caducado. Si el televisor ya pasó a un código nuevo, use ese.

## "No hay contenido disponible" en una carpeta

La carpeta está vacía, o el proveedor no devolvió nada. La pantalla sugiere **Probar otra carpeta**. Presione **Atrás** para subir un nivel y elija otra carpeta. Si un proveedor que necesita inicio de sesión muestra carpetas vacías en todas partes, desconéctelo y vuelva a iniciar sesión desde **Settings > Providers**.

:::info
**GO! Curriculum** solo enumera los grupos de edad y los videos que incluye su membresía de Go. Un inicio de sesión sin membresía ve una biblioteca vacía. Las guías de Small Group son solo texto y no se incluyen en el televisor.
:::

## Una tarjeta de proveedor dice "Próximamente"

Ese proveedor todavía no está disponible en esta versión de FreePlay. Al seleccionarlo solo aparece un mensaje de **Próximamente**.

## Un televisor emparejado muestra "No hay nada programado en este momento"

El televisor está emparejado con un calendario, pero no hay nada programado para este momento y el grupo de pantallas no tiene un bucle predeterminado. Agregue una programación o establezca un bucle predeterminado en FreePlay Admin. Consulte [Programar el calendario](../scheduled-mode/scheduling-the-calendar.md). El televisor recoge el cambio en unos 10 minutos, o de inmediato si reinicia FreePlay.

## Un televisor emparejado se queda en "Descargando X de Y archivos"

El televisor no ha terminado de descargar el contenido que necesita. Asegúrese de que esté en línea y tenga espacio de almacenamiento libre. Si FreePlay Admin muestra **N archivos faltantes** para la pantalla, consulte [Descargas y almacenamiento](./downloads-and-storage.md) para ver cómo el poco almacenamiento detiene las descargas.

## Un televisor emparejado volvió a mostrar un código de emparejamiento

Alguien desemparejó la pantalla en FreePlay Admin, o se eliminó su emparejamiento. Empárejela de nuevo desde la página **Screens**. Consulte [Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md).

## FreePlay se abrió en la pantalla equivocada

- Un televisor emparejado con un calendario siempre se abre en el reproductor programado, y vuelve a él cada vez que FreePlay regresa al primer plano. Para explorar contenido en su lugar, presione **Seleccionar** en el reproductor y elija **Browse Content**. Consulte [Reproducción programada en el televisor](../scheduled-mode/scheduled-playback.md).
- Un televisor que no está emparejado se abre en la biblioteca del primer proveedor conectado, o en la pantalla **Content Providers** cuando no hay nada conectado.

## Encontrar su versión de FreePlay {#finding-your-freeplay-version}

El soporte puede preguntar qué versión de FreePlay tiene un televisor. Abra **Settings > Providers**. La versión aparece en la esquina superior derecha de la pantalla **Content Providers**, por ejemplo **v1.5.1**. En el Modo plan, la pantalla de descarga del plan también la muestra. Para un televisor emparejado con un calendario, FreePlay Admin enumera **App version** en la sección **Device** de la pantalla.

## Artículos relacionados

- **[Primeros pasos](./index.md)** - Instalación y controles remotos
- **[Descargas y almacenamiento](./downloads-and-storage.md)** - Administre lo que se guarda en el televisor
- **[Conectarse a los proveedores](../content-providers/connecting-providers.md)** - Vuelva a iniciar sesión en un proveedor

---
title: "Solución de problemas de FreePlay"
description: "Resuelva problemas comunes de la aplicación de TV FreePlay: una pantalla Sin conexión, un video que no se reproduce, un código de vinculación o de inicio de sesión vencido, una carpeta vacía o un TV que perdió su programación."
---

# Solución de problemas de FreePlay

<div class="article-intro">

La mayoría de los problemas de FreePlay se deben a la conexión a internet, a un código vencido o a un archivo que no se descargó. Esta página enumera los mensajes que puede ver en el TV, qué significa cada uno y qué hacer al respecto.

</div>

## El TV dice "Sin conexión" {#the-tv-says-youre-offline}

Esta pantalla aparece en el [Modo Plan](../plan-mode/index.md) cuando FreePlay no puede conectarse a internet para cargar el plan actual, o cuando la carga tarda más de unos segundos.

- Si el plan se descargó antes, la pantalla dice **Aún puede reproducir lo que se descargó por adelantado.** Presione **Reproducir contenido descargado** para reproducirlo desde el almacenamiento.
- Si no se ha descargado nada, dice **Todavía no se ha descargado nada para reproducción sin conexión. Revise su conexión e inténtelo de nuevo.** Conecte el TV al Wi-Fi, luego presione **Atrás** para volver a la aplicación y abra **Plan de hoy** desde la barra lateral otra vez.

:::tip
Descargue el contenido de la semana mientras el edificio tiene una buena conexión. Todo lo que descargue se reproduce sin internet el domingo. Vea [Descargas y almacenamiento](./downloads-and-storage.md).
:::

## "No se puede conectar a ..." {#cant-connect}

Cuando abre un proveedor y no responde, el televisor muestra **No se puede conectar a (proveedor)** y **Revise la conexión a internet de este televisor. Si las demás apps funcionan, es posible que (proveedor) esté caído. Intente de nuevo en unos minutos.**

- Seleccione **Try Again** cuando la conexión vuelva.
- Seleccione **Open Downloads** para reproducir algo que ya está guardado en el televisor. Este botón aparece solo cuando el televisor tiene descargas.

Una lección que ya descargó sigue abriéndose desde el almacenamiento del televisor.

En un [televisor emparejado con un calendario](../scheduled-mode/scheduled-playback.md), el mensaje es **No se puede conectar para cargar lo que está programado en este momento. Este televisor seguirá intentándolo.** No necesita pulsar nada; volverá a continuar cuando regrese la conexión.

## "No se pudo buscar un plan más reciente" {#couldnt-check-for-a-newer-plan}

El televisor no pudo acceder al plan, así que ofrece el que ya está guardado en él. Puede reproducir ese plan como de costumbre. Es posible que le falten los cambios hechos desde la última vez que el televisor lo revisó.

## Algunos archivos no se descargaron {#some-files-didnt-download}

Cuando fallan archivos al descargarse, la pantalla del plan o del contenido indica cuántos. Seleccione **Retry Download** para intentarlos de nuevo, o **Play Anyway** para empezar ahora. Los archivos que faltan se transmiten, así que necesitan una conexión.

## "Error al cargar el video" o "Error al cargar la imagen" {#video-failed-to-load-or-image-failed-to-load}

Durante la reproducción, un archivo que no se puede abrir muestra este mensaje con **Saltando al siguiente elemento...** durante unos segundos, y luego FreePlay avanza por sí solo. Un video que no empieza en 15 segundos se trata de la misma manera.

- **Una imagen descargada que falla** se elimina del almacenamiento para que la siguiente descarga obtenga una copia nueva. Descargue la lección de nuevo desde su proveedor.
- **Un video transmitido que pierde la conexión** muestra **Reconnecting...** y continúa donde se quedó. FreePlay sigue intentándolo durante uno o dos minutos antes de pasar al siguiente elemento.
- **Un video transmitido que nunca empieza** normalmente significa una conexión lenta. Descargue el contenido en lugar de transmitirlo.
- **En un TV emparejado a un calendario**, FreePlay saca el archivo defectuoso de la rotación y lo vuelve a descargar por sí solo.

## "Error de reproducción: presione atrás para volver"

El reproductor encontró un error del que no pudo recuperarse. Presione **Atrás** para salir del reproductor y luego abra el contenido de nuevo. Si el mismo elemento falla siempre, elimine la descarga desde **Configuración > Descargas** y descárguela otra vez.

## "No se pudo cargar el plan"

En el Modo Plan, esto significa que el TV está emparejado pero no hay ningún plan que mostrar. La pantalla agrega **Asegúrese de que haya un plan programado para este tipo de plan.** Cree o programe un plan para ese tipo en B1 Admin, luego presione **Intentar de nuevo**.

## Un código de vinculación o de inicio de sesión venció

- **Los códigos para vincular esta pantalla a un calendario** duran 15 minutos. FreePlay muestra un código nuevo por sí solo cuando se acaba el anterior, y puede seleccionar **Generar nuevo código** en cualquier momento. Ingrese siempre el código que el TV muestra en ese momento. Vea [Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md).
- **Los códigos de inicio de sesión de los proveedores** también vencen. La pantalla **Conectar a** muestra **El código vence en N minutos**. Si se acaba, verá **El código de autenticación venció. Inténtelo de nuevo.** Seleccione **Generar nuevo código** o **Intentar de nuevo**. Vea [Conectarse a los proveedores](../content-providers/connecting-providers.md).
- **Error al generar el código de vinculación** significa que el TV no pudo llegar a internet. Revise la conexión y seleccione **Intentar de nuevo**.

## "Su conexión con ... ha vencido" {#connection-expired}

Cuando el TV abre un proveedor y el proveedor se niega a renovar su inicio de sesión, FreePlay muestra **Su conexión con (proveedor) ha vencido** y **Vincule este TV de nuevo para seguir mostrando su contenido.** Seleccione **Volver a vincular** para ir directamente a la pantalla de inicio de sesión de ese proveedor y conectarlo otra vez. Vea [Conectarse a los proveedores](../content-providers/connecting-providers.md).

## "Ese código no coincide con ningún TV" en FreePlay Admin

Las cuatro letras que escribió no coinciden con ningún TV que esté esperando para vincularse. Revise el código en la pantalla y asegúrese de que no haya vencido. Si el TV ya cambió a un código nuevo, use ese.

## "No hay contenido disponible" en una carpeta

La carpeta está vacía, o el proveedor no devolvió nada. La pantalla dice **Esta carpeta está vacía. Presione Atrás para elegir otra.** Presione **Atrás** para subir un nivel y elegir otra carpeta. Si un proveedor que necesita inicio de sesión muestra carpetas vacías en todas partes, desconéctelo y vuelva a iniciar sesión desde **Configuración > Proveedores**.

:::info
**GO! Curriculum** solo muestra los grupos de edad y los videos que incluye su membresía Go. Un inicio de sesión sin membresía ve una biblioteca vacía. Las guías de Grupos Pequeños son solo texto y se omiten en el TV.
:::

## Una tarjeta de proveedor dice "Próximamente"

Ese proveedor todavía no está disponible en esta versión de FreePlay. Seleccionarlo solo muestra un mensaje de **Próximamente**.

## Un TV emparejado muestra "No hay nada programado en este momento"

El TV está emparejado a un calendario, pero no hay nada programado para este momento y el calendario no tiene un bucle predeterminado. Agregue un evento o configure un bucle predeterminado en FreePlay Admin. Vea [Programar el calendario](../scheduled-mode/scheduling-the-calendar.md). El TV toma el cambio en unos 5 minutos, o de inmediato si reinicia FreePlay.

## Un TV emparejado se atasca en "Descargando X de Y archivos"

El TV no ha terminado de descargar el contenido que necesita. Asegúrese de que esté en línea y tenga espacio de almacenamiento libre. Si FreePlay Admin muestra **N archivos faltantes** para la pantalla, vea [Descargas y almacenamiento](./downloads-and-storage.md) para saber cómo el poco espacio detiene las descargas.

## Un TV emparejado volvió a mostrar un código de vinculación

Alguien desvinculó la pantalla en FreePlay Admin, o se eliminó su vinculación. Vuelva a vincularla desde la página **Pantallas**. Vea [Emparejar una pantalla](../scheduled-mode/pairing-a-screen.md).

## FreePlay se abrió en la pantalla equivocada

- Un TV emparejado a un calendario siempre se abre en el reproductor programado, y vuelve a él cada vez que FreePlay regresa al primer plano. Para explorar contenido, presione **Seleccionar** en el reproductor y elija **Explorar contenido**. Vea [Reproducción programada en el TV](../scheduled-mode/scheduled-playback.md)
- Un TV que no está emparejado se abre en la biblioteca del primer proveedor conectado, o en la pantalla **Proveedores** cuando no hay ninguno conectado

## Cómo encontrar su versión de FreePlay {#finding-your-freeplay-version}

El soporte técnico puede preguntar qué versión de FreePlay tiene un TV. Abra **Configuración > Proveedores**. La versión aparece en la esquina superior derecha de la pantalla **Proveedores**, por ejemplo **v1.5.1**. En el Modo Plan, la pantalla de descarga del plan también la muestra. Para un TV emparejado a un calendario, FreePlay Admin muestra **Versión de la aplicación** en la sección **Dispositivo** de la pantalla.

## Cuando FreePlay se actualiza solo {#when-freeplay-updates-itself}

La mayoría de las mejoras de FreePlay llegan por sí solas. El televisor busca una actualización cada día, la descarga en segundo plano y la instala solo cuando el televisor está inactivo: nadie lo ha usado durante unos minutos, no se está reproduciendo ni descargando nada, no hay nada programado en los próximos 30 minutos y no es el día del plan con el que está emparejado. FreePlay se reinicia por un momento y vuelve a su pantalla habitual. Un televisor que nunca está inactivo recibe la actualización la próxima vez que FreePlay se inicie.

Las actualizaciones más grandes llegan por la tienda de aplicaciones de su televisor, así que deje activadas las actualizaciones automáticas de aplicaciones allí.

## Artículos relacionados

- **[Primeros pasos](./index.md)**: instalación y controles remotos
- **[Descargas y almacenamiento](./downloads-and-storage.md)**: administre lo que se guarda en el TV
- **[Conectarse a los proveedores](../content-providers/connecting-providers.md)**: vuelva a iniciar sesión en un proveedor

---
title: "Conectar con proveedores"
description: "Conecta FreePlay a un proveedor en el televisor con un código QR, un código de un solo uso o sin inicio de sesión, y luego ajusta su configuración de proveedor o desconéctalo."
---

# Conectar con proveedores

<div class="article-intro">

Antes de explorar el contenido de un proveedor, necesita conectarse a él en el televisor. Los proveedores públicos se conectan con una sola pulsación. Los proveedores que contienen sus propios archivos o un currículo de pago le piden iniciar sesión desde su teléfono o computadora, así que nunca tiene que escribir una contraseña con el control remoto.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale e inicie FreePlay; consulte [Primeros pasos](../getting-started/index.md)
- Tenga a mano el control remoto del televisor para navegar
- En los proveedores que necesitan inicio de sesión, tenga a mano su teléfono y conozca el inicio de sesión de la cuenta

</div>

:::tip ¿Configura B1 Admin y FreePlay juntos?
Nuestra **<a href="/guides/freeplay-b1admin" target="_blank">guía paso a paso</a>** explica cómo vincular B1 Admin, programar una lección y conectar FreePlay, todo en un solo lugar. Ábrala en una pestaña nueva para seguirla.
:::

## Explorar los proveedores disponibles

1. Abra **Configuración** en la parte inferior de la barra lateral y seleccione **Proveedores** para abrir la pantalla **Proveedores de contenido**
2. Verá una cuadrícula de tarjetas de proveedores, cada una con el logotipo y el nombre del proveedor
3. Los proveedores conectados muestran una insignia verde **Conectado** debajo de su nombre
4. Los proveedores que aún no están disponibles muestran una etiqueta **Próximamente**

Cada proveedor se conecta de una forma distinta:

| Proveedor | Cómo se conecta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Sin inicio de sesión. Se conecta en cuanto selecciona la tarjeta |
| **SignPresenter**, **B1.Church** | Escanee un código QR o visite una dirección web, y luego introduzca un código corto que aparece en el televisor |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | Escanee un código QR e inicie sesión en su cuenta desde el teléfono. No hay ningún código que escribir |

## Conectar sin autenticación

Lessons.church, Bible Project y Jesus Film Project no necesitan inicio de sesión. Seleccione la tarjeta y FreePlay se conecta de inmediato, añade el proveedor a la lista **Explorar** de la barra lateral y abre su explorador de contenido.

## Autenticación por flujo de dispositivo (código QR) {#device-flow-authentication-qr-code}

SignPresenter y B1.Church usan un flujo de dispositivo, similar a la forma en que inicia sesión en las aplicaciones de streaming de un televisor:

1. Seleccione la tarjeta del proveedor en la pantalla **Proveedores de contenido**
2. FreePlay muestra una pantalla **Conectar a** con el nombre del proveedor, un código QR y una dirección web, con la instrucción **Escanee el código QR con su teléfono, o visite** la dirección **e introduzca el código de abajo**
3. Escanee el código QR con su teléfono, o visite la dirección en cualquier dispositivo
4. Introduzca el código que aparece bajo **Introduzca este código:** en el televisor
5. Complete el inicio de sesión en su teléfono o computadora
6. FreePlay detecta la aprobación y muestra **¡Conectado!**, y luego **Cargando su contenido...**
7. El explorador de contenido se abre automáticamente

:::info
Un indicador pulsante **Esperando confirmación** y la línea **Revise su teléfono para confirmar** muestran que FreePlay está comprobando su aprobación. **El código caduca en N minutos** muestra el tiempo que le queda. Si se agota, verá **El código de autenticación caducó. Inténtelo de nuevo.** Seleccione **Generar nuevo código** para obtener uno nuevo, o **Cancelar** para volver.
:::

Al conectar **B1.Church**, la aprobación en B1 Admin también puede asignar un tipo de plan a este televisor. En ese caso, FreePlay abre la pantalla de descarga del plan en lugar del explorador, y **Plan de hoy** aparece en la barra lateral. Consulte [Reproducir el plan de hoy](../plan-mode/playing-todays-plan.md).

## Inicio de sesión con teléfono (solo código QR) {#phone-sign-in-qr-code-only}

**Dropbox**, **OneDrive** y **GO! Curriculum** usan un inicio de sesión con código QR sin código que escribir:

1. Seleccione la tarjeta del proveedor en la pantalla **Proveedores de contenido**
2. FreePlay muestra una pantalla **Conectar a** con el nombre del proveedor y un código QR: **Escanee el código QR con su teléfono para autorizar el acceso. Su televisor se conectará automáticamente cuando apruebe.**
3. Escanee el código QR con su teléfono e inicie sesión en su cuenta de ese proveedor (su cuenta de Dropbox, su cuenta de Microsoft para OneDrive, o su cuenta de gocurriculum.com para GO! Curriculum)
4. Apruebe el acceso. El televisor muestra **Conectando...** y luego **¡Conectado!**, y abre el explorador de contenido

**El código caduca en N minutos** muestra el tiempo que tiene para terminar de iniciar sesión. Si el inicio de sesión se rechaza o se agota el tiempo, la pantalla explica lo que pasó (por ejemplo, **La sesión de autorización caducó. Inténtelo de nuevo.**) y ofrece **Intentar de nuevo**. Seleccione **Cancelar** para volver a la pantalla **Proveedores de contenido**.

:::tip
GO! Curriculum solo muestra los grupos de edad y los videos que incluye su membresía de Go. Inicie sesión con la cuenta que tiene la membresía de su iglesia.
:::

## Configuración del proveedor {#provider-settings}

Al seleccionar una tarjeta de proveedor que muestra la insignia **Conectado**, se abre su pantalla de **Configuración del proveedor**, encabezada con el logotipo y el nombre del proveedor. Cada fila es un interruptor que activa con **Seleccionar**:

- **Explorar biblioteca** -- *Mostrar la biblioteca de contenido de este proveedor en el menú.* Desactívelo para ocultar el proveedor de la lista **Explorar** de la barra lateral sin desconectarlo. Es útil para un proveedor que solo usa para anuncios. Vuelva a activarlo para explorar de nuevo
- **Descargar automáticamente la lección de hoy** -- *Usar este proveedor como fuente de la lección de hoy y descargar previamente los archivos.* Solo aparece para **B1.Church**. Consulte [Reproducir el plan de hoy](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Usar para anuncios** -- *Elija una carpeta de este proveedor para reproducirla en bucle desde el menú de Anuncios.* Una vez elegida una carpeta, la fila dice **Reproduciendo en bucle "nombre de la carpeta" — N diapositivas descargadas**. Consulte [Anuncios](./announcements.md)
- **Buscar actualizaciones de anuncios** -- Aparece una vez elegida una carpeta de anuncios. *Descarga las diapositivas nuevas y elimina las borradas. También se ejecuta cada vez que se inicia la app.* Mientras se ejecuta, la fila dice **Comprobando…**, y luego **Al día — N diapositivas** o **No se pudo actualizar**
- **Actualizar configuración del proveedor** -- Solo para un [proveedor personalizado](#adding-a-custom-provider). Muestra la dirección del archivo; seleccione la fila para descargar la última versión del archivo. La fila dice **Buscando actualizaciones de configuración…**, y luego **Configuración del proveedor actualizada** o **No se pudo actualizar la configuración del proveedor. Revise su conexión y la URL.**
- **Desconectar** -- Elimina la conexión. Consulte más abajo
- **Quitar proveedor personalizado** -- Solo para un proveedor personalizado. Lo quita de este televisor de inmediato y regresa a la pantalla **Proveedores de contenido**

Pulse **Atrás** para volver a la pantalla **Proveedores de contenido**.

## Agregar un proveedor personalizado {#adding-a-custom-provider}

Una iglesia o un ministerio puede publicar su propia biblioteca de medios como un archivo de configuración de proveedor: un archivo `.json` alojado en una dirección `https://`. La [guía de proveedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) describe el formato.

1. En la pantalla **Proveedores de contenido**, seleccione la tarjeta **Agregar proveedor** (*Desde URL .json*) al final de la lista
2. Escriba la dirección del archivo en **URL del JSON de configuración del proveedor** y seleccione **Agregar proveedor**
3. FreePlay carga y revisa el archivo. Si no puede, muestra el motivo (por ejemplo, *No se pudo cargar la configuración del proveedor desde esa URL.*) para que corrija la dirección e intente de nuevo
4. Un proveedor que no necesita inicio de sesión se conecta de inmediato y abre su contenido. De lo contrario, FreePlay lo lleva a la pantalla de inicio de sesión del proveedor, igual que con un proveedor integrado

FreePlay guarda el archivo en el televisor, así que el proveedor sigue funcionando sin conexión. Los proveedores personalizados muestran una etiqueta **Personalizado** en su tarjeta. La pantalla **Agregar proveedor** también los enumera en **Proveedores personalizados agregados**, cada uno con un botón **Quitar** que pide confirmación antes de quitar el proveedor de este televisor.

:::tip
Los proveedores personalizados que agrega en FreePlay son solo para ese televisor. Para que uno esté disponible en los planes de servicio de todos los ministerios en B1 Admin, agregue el mismo archivo en la configuración de B1 Admin. Consulte [Agregar un proveedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Desconectar un proveedor

Para desconectarse de un proveedor al que ya se ha conectado:

1. Vaya a la pantalla **Proveedores de contenido** (**Configuración** > **Proveedores**)
2. Seleccione la tarjeta del proveedor que muestra la insignia **Conectado**
3. En la pantalla **Configuración del proveedor**, seleccione **Desconectar**

FreePlay se desconecta de inmediato, sin paso de confirmación, y vuelve a la pantalla **Proveedores de contenido**. El proveedor sale de la lista **Explorar** de la barra lateral. Si estaba usando una de sus carpetas para anuncios, esas diapositivas también se eliminan, y si B1.Church era la fuente de **Plan de hoy**, eso también se detiene.

:::warning
Al desconectar se elimina el inicio de sesión guardado en su dispositivo. Tendrá que iniciar sesión de nuevo si desea reconectarse más adelante. El contenido que descargó del proveedor permanece en **Configuración > Descargas** hasta que lo elimine.
:::

:::info
Los proveedores que conecta en el televisor son solo para ese televisor. Si sus pantallas siguen un calendario, conecte los proveedores una vez en FreePlay Admin; así, todas las pantallas pueden reproducir desde ellos. Consulte [Conectar proveedores y crear listas de reproducción](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Artículos relacionados

- **[Explorar y descargar contenido](./browsing-content.md)**: navegue por las carpetas y reproduzca contenido después de conectarse
- **[Anuncios](./announcements.md)**: reproduzca en bucle una carpeta de diapositivas de un proveedor conectado
- **[Descripción general de los proveedores de contenido](./index.md)**: consulte todos los proveedores disponibles

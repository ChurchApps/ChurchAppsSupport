---
title: "Conectarse a los proveedores"
description: "Conecte FreePlay a un proveedor de contenido en el TV con un código QR, un código de un solo uso o sin inicio de sesión, y luego ajuste su Configuración del proveedor o desconéctelo."
---

# Conectarse a los proveedores

<div class="article-intro">

Antes de poder explorar contenido de un proveedor, necesita conectarse a él en el TV. Los proveedores públicos se conectan con una sola pulsación. Los proveedores que tienen sus propios archivos o un currículo de pago le piden que inicie sesión desde su teléfono o computadora, así que nunca tiene que escribir una contraseña con el control remoto.

</div>

## Video de capacitación

<YouTube id="tvGF47kPBks" title="Connecting Content Providers on the TV" next="Browsing, Downloading, and Playing Content" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale e inicie FreePlay; vea [Primeros pasos](../getting-started/index.md)
- Tenga a mano el control remoto del TV para navegar
- Para los proveedores que necesitan inicio de sesión, tenga su teléfono a mano y conozca el usuario y la contraseña de la cuenta

</div>

:::tip ¿Configura B1 Admin y FreePlay juntos?
Nuestra **<a href="/guides/freeplay-b1admin" target="_blank">guía paso a paso</a>** explica cómo vincular B1 Admin, programar una lección y conectar FreePlay, todo en un solo lugar. Ábrala en una pestaña nueva para seguirla.
:::

## Explorar los proveedores disponibles

1. Abra **Configuración** en la parte inferior de la barra lateral y seleccione **Proveedores** para abrir la pantalla **Proveedores**
2. Verá una cuadrícula de tarjetas de proveedores, cada una con el logotipo y el nombre del proveedor
3. Los proveedores conectados muestran una insignia verde **Conectado** debajo de su nombre
4. Los proveedores que todavía no están disponibles muestran la etiqueta **Próximamente**

La forma de conectarse depende del proveedor:

| Proveedor | Cómo se conecta |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Sin inicio de sesión. Se conecta en cuanto selecciona la tarjeta |
| **SignPresenter**, **B1.Church** | Escanee un código QR o visite una dirección web, y luego ingrese un código corto que aparece en el TV |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | Escanee un código QR e inicie sesión en su cuenta desde su teléfono. No hay código que escribir |

## Conectarse sin autenticación

Lessons.church, Bible Project y Jesus Film Project no necesitan inicio de sesión. Seleccione la tarjeta y FreePlay se conecta de inmediato, agrega el proveedor a la lista **Explorar** de la barra lateral y abre su explorador de contenido.

## Autenticación por flujo de dispositivo (código QR) {#device-flow-authentication-qr-code}

SignPresenter y B1.Church usan un flujo de dispositivo, similar a cómo inicia sesión en las aplicaciones de streaming de un TV:

1. Seleccione la tarjeta del proveedor en la pantalla **Proveedores**
2. FreePlay muestra una pantalla **Conectar a** con el nombre del proveedor, un código QR y una dirección web, con la instrucción **Escanee el código QR con su teléfono, o visite** la dirección **e ingrese el código de abajo**
3. Escanee el código QR con su teléfono, o visite la dirección en cualquier dispositivo
4. Ingrese el código que aparece bajo **Ingrese este código:** en el TV
5. Complete el inicio de sesión en su teléfono o computadora
6. FreePlay detecta la aprobación y muestra **¡Conectado!**, y luego **Cargando su contenido...**
7. El explorador de contenido se abre automáticamente

:::info
Un indicador pulsante de **Esperando confirmación** y la línea **Revise su teléfono para confirmar** muestran que FreePlay está verificando su aprobación. **El código vence en N minutos** muestra el tiempo que le queda. Si se agota, verá **El código de autenticación venció. Inténtelo de nuevo.** Seleccione **Generar nuevo código** para obtener uno nuevo, o **Cancelar** para volver.
:::

Cuando se conecta **B1.Church**, la aprobación en B1 Admin también puede asignar un tipo de plan a este TV. En ese caso, FreePlay abre la pantalla de descarga del plan en lugar del explorador, y **Plan de hoy** aparece en la barra lateral. Vea [Reproducir el plan de hoy](../plan-mode/playing-todays-plan.md).

## Inicio de sesión con teléfono (solo código QR) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** y **GO! Curriculum** usan un inicio de sesión con código QR, sin código que escribir:

1. Seleccione la tarjeta del proveedor en la pantalla **Proveedores**
2. FreePlay muestra una pantalla **Conectar a** con el nombre del proveedor y un código QR: **Escanee el código QR con su teléfono para autorizar el acceso. Su TV se conectará automáticamente cuando lo apruebe.**
3. Escanee el código QR con su teléfono e inicie sesión en su cuenta de ese proveedor (su cuenta de Dropbox, su cuenta de Google para Google Drive, su cuenta de Microsoft para OneDrive, o su cuenta de gocurriculum.com para GO! Curriculum)
4. Apruebe el acceso. El TV muestra **Conectando...**, luego **¡Conectado!**, y abre el explorador de contenido

**El código vence en N minutos** indica cuánto tiempo tiene para terminar de iniciar sesión. Si el inicio de sesión se rechaza o se agota, la pantalla explica lo que pasó (por ejemplo **La sesión de autorización venció. Inténtelo de nuevo.**) y ofrece **Intentar de nuevo**. Seleccione **Cancelar** para volver a la pantalla **Proveedores**.

:::tip
GO! Curriculum solo muestra los grupos de edad y los videos que incluye su membresía Go. Inicie sesión con la cuenta que tiene la membresía de su iglesia.
:::

## Configuración del proveedor {#provider-settings}

Al seleccionar una tarjeta de proveedor que muestra la insignia **Conectado**, se abre su pantalla **Configuración del proveedor**, encabezada con el logotipo y el nombre del proveedor. Cada fila es un interruptor que se activa con **Seleccionar**:

- **Explorar biblioteca**: *Mostrar la biblioteca de contenido de este proveedor en el menú.* Desactívelo para ocultar el proveedor de la lista **Explorar** de la barra lateral sin desconectarlo. Es útil para un proveedor que solo usa para anuncios. Vuelva a activarlo para explorar de nuevo
- **Descargar automáticamente la lección de hoy**: *Usar este proveedor como fuente de la lección de hoy y descargar los archivos por adelantado.* Solo se muestra para **B1.Church**. Vea [Reproducir el plan de hoy](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Usar para anuncios**: *Elija una carpeta de este proveedor para reproducir en bucle desde el menú de Anuncios.* Una vez elegida una carpeta, la fila dice **Reproduciendo en bucle "nombre de la carpeta" — N diapositivas descargadas**. Vea [Anuncios](./announcements.md)
- **Buscar actualizaciones de anuncios**: se muestra cuando ya se eligió una carpeta de anuncios. *Descarga las diapositivas nuevas y elimina las borradas. También se ejecuta cada vez que se inicia la aplicación.* Mientras se ejecuta, la fila dice **Buscando…**, luego **Al día — N diapositivas** o **No se pudo actualizar**
- **Actualizar configuración del proveedor**: solo para un [proveedor personalizado](#adding-a-custom-provider). Muestra la dirección del archivo; selecciónela para descargar la versión más reciente del archivo. La fila dice **Buscando actualizaciones de configuración…**, luego **Configuración del proveedor actualizada** o **No se pudo actualizar la configuración del proveedor. Revise su conexión y la URL.**
- **Desconectar**: elimina la conexión. Vea más abajo
- **Quitar proveedor personalizado**: solo para un proveedor personalizado. Lo quita de este TV de inmediato y vuelve a la pantalla **Proveedores**

Presione **Atrás** para volver a la pantalla **Proveedores**.

## Agregar un proveedor personalizado {#adding-a-custom-provider}

Una iglesia o ministerio puede publicar su propia biblioteca de medios como un archivo de configuración de proveedor: un archivo `.json` alojado en una dirección `https://`. La [guía de proveedores personalizados](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) describe el formato.

1. En la pantalla **Proveedores**, seleccione la tarjeta **Agregar proveedor** (*Desde URL .json*) al final de la lista
2. Ingrese la dirección del archivo en **URL de configuración del proveedor (JSON)** y seleccione **Agregar proveedor**
3. FreePlay carga y verifica el archivo. Si no puede, muestra el motivo (por ejemplo *No se pudo cargar la configuración del proveedor desde esa URL.*) para que pueda corregir la dirección e intentarlo de nuevo
4. Un proveedor que no necesita inicio de sesión se conecta de inmediato y abre su contenido. De lo contrario, FreePlay lo lleva a la pantalla de inicio de sesión del proveedor, igual que para un proveedor integrado

FreePlay guarda el archivo en el TV, así que el proveedor sigue funcionando sin conexión. Los proveedores personalizados muestran una etiqueta **Personalizado** en su tarjeta. La pantalla **Agregar proveedor** también los lista en **Proveedores personalizados agregados**, cada uno con un botón **Quitar** que pide confirmación antes de quitar el proveedor de este TV.

:::tip
Los proveedores personalizados agregados en FreePlay solo sirven para ese TV. Para que uno esté disponible para los planes de servicio de todos los ministerios en B1 Admin, agregue el mismo archivo en la configuración de B1 Admin. Vea [Agregar un proveedor personalizado](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Desconectar un proveedor

Para desconectarse de un proveedor al que ya se conectó:

1. Vaya a la pantalla **Proveedores** (**Configuración** > **Proveedores**)
2. Seleccione la tarjeta del proveedor que muestra la insignia **Conectado**
3. En la pantalla **Configuración del proveedor**, seleccione **Desconectar**

FreePlay le pide **Desconectar** seguido del nombre del proveedor, y explica que el TV dejará de mostrar su contenido, incluidos los anuncios de ese proveedor, hasta que vuelva a conectarlo. Seleccione **Desconectar** para confirmar, o **Cancelar** para mantenerlo. Luego FreePlay vuelve a la pantalla **Proveedores**. El proveedor sale de la lista **Explorar** de la barra lateral. Si usaba una de sus carpetas para anuncios, esas diapositivas también se eliminan, y si B1.Church era la fuente de **Plan de hoy**, eso también se detiene.

:::warning
Desconectar elimina el inicio de sesión guardado de su dispositivo. Tendrá que volver a iniciar sesión si quiere reconectarse más adelante. El contenido que descargó del proveedor permanece en **Configuración > Descargas** hasta que lo elimine.
:::

:::info
Los proveedores que conecta en el TV solo sirven para ese TV. Si sus pantallas siguen un calendario, conecte los proveedores una vez en FreePlay Admin, y así todas las pantallas podrán reproducir desde ellos. Vea [Conectar proveedores y crear listas de reproducción](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Artículos relacionados

- **[Explorar y descargar contenido](./browsing-content.md)**: navegue por carpetas y reproduzca contenido después de conectarse
- **[Anuncios](./announcements.md)**: reproduzca en bucle una carpeta de diapositivas de un proveedor conectado
- **[Resumen de proveedores de contenido](./index.md)**: vea todos los proveedores disponibles

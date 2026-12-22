---
title: "Escanear un código de registro de entrada del teléfono"
sidebar_label: "Escanear códigos"
description: "Imprima etiquetas de nombre en un kiosco de B1 Checkin para una familia que ya se registró en su teléfono escaneando el código QR de la aplicación B1 Church."
---

# Escanear un código de registro de entrada del teléfono

<div class="article-intro">

Las familias que se registran desde su teléfono mediante el [autorregistro en B1 Church](../../b1-church/checkin/self-checkin.md) todavía necesitan etiquetas de nombre y un comprobante de recogida. En lugar de buscarse de nuevo en el kiosco, sostienen el código QR de su teléfono frente a la cámara de la tableta, y el kiosco imprime las etiquetas de ese registro.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- La familia completó el [autorregistro](../../b1-church/checkin/self-checkin.md) en la aplicación B1 Church para el servicio de hoy y tiene abierta la pantalla **¡Registrado!** con su código QR
- El kiosco tiene una [impresora seleccionada](../getting-started/printer-setup.md); escanear solo imprime etiquetas
- La tableta ha concedido a la aplicación acceso a la cámara (lo pide la primera vez)

</div>

## Lo que escanea el kiosco {#what-the-kiosk-scans}

El código QR de la pantalla de confirmación del teléfono contiene el **código de seguridad de 4 caracteres** de la familia, el mismo que aparece impreso en sus etiquetas de nombre y en el comprobante de recogida. El kiosco busca ese código entre los registros activos de hoy e imprime las etiquetas de todas las personas que cubre, exactamente como lo habría hecho después de un registro en el kiosco: una etiqueta de nombre por cada persona en un grupo con **Imprimir credencial**, y un comprobante de recogida cuando alguien está en un grupo de **Recogida por padres**. El código impreso en las etiquetas coincide con el del teléfono, así que la recogida funciona igual.

En el escáner de búsqueda solo se leen códigos QR. El código de barras de la etiqueta impresa se puede escanear en el [registro de salida](./checking-out.md) en su lugar.

## Escanear un código {#scanning-a-code}

1. En la [pantalla de búsqueda](./looking-up-members.md), toque **Escanear código** (el icono de QR debajo del teclado numérico).
2. Se abre la pantalla **Escanear código** con la vista de la cámara y la indicación **Sostenga el código QR de su teléfono frente a la cámara**. La cámara **frontal** se usa de forma predeterminada para que una tableta montada en la pared mire a la persona (puede cambiar el valor predeterminado en **Cámara del escáner** en la [Configuración de administrador](../getting-started/admin-settings.md#the-admin-settings-options)); toque el botón **voltear cámara** en la esquina de la vista de la cámara para cambiar a la cámara trasera.
3. Sostenga el teléfono firme a unos centímetros de la cámara. La tableta vibra cuando lee el código.
4. El kiosco muestra **Imprimiendo sus etiquetas...** con las fotos y los nombres de pila de las personas que encontró, y luego envía las etiquetas a la impresora.
5. Cuando termina la impresión, aparece el mensaje **Etiquetas enviadas a la impresora** y el kiosco vuelve a la pantalla de búsqueda, lista para la siguiente familia.

Toque la **flecha de regreso** en la parte superior de la pantalla de escaneo en cualquier momento para volver al teclado numérico sin escanear.

:::info
Escanear nunca registra la asistencia; eso ocurrió cuando la familia se registró en su teléfono. Tampoco puede cambiar sus salas. Para cambiar a un niño de grupo, busque a la familia por [teléfono o nombre](./looking-up-members.md) y regístrela de nuevo; el kiosco advierte que ya están **Ya registrados** y le permite **Registrar de nuevo** con los nuevos grupos.
:::

## Mensajes que puede ver {#messages-you-may-see}

| Mensaje | Significado |
|---|---|
| **No hay registros activos que coincidan con ese código. Regístrese primero en su teléfono.** | El código no está entre los registros activos de hoy. Es posible que la familia no haya terminado el autorregistro, que se haya registrado en otra iglesia o que ya se le haya dado salida. Escanee de nuevo, o busque a la familia por teléfono o nombre y regístrela en el kiosco. |
| **No se pudo buscar ese código. Inténtelo de nuevo.** | La solicitud de búsqueda falló, normalmente porque la tableta perdió la conexión. Revise el Wi-Fi y escanee de nuevo. |
| **¡Registrado! No hay una impresora configurada en esta estación.** | Se encontró el código, pero esta tableta tiene seleccionada **Sin impresora**. No se imprime nada. Seleccione una impresora en la [configuración de impresión](../getting-started/printer-setup.md) o envíe a la familia a un kiosco con impresora. |
| **¡Registrado! No se necesitan etiquetas.** | Se encontró el código, pero ninguno de los grupos de la familia tiene activada la opción **Imprimir credencial** o **Recogida por padres**, así que no hay nada que imprimir. |
| **Se necesita acceso a la cámara para escanear los códigos de registro.** | La aplicación no tiene permiso de cámara. Toque **Permitir cámara** o concédalo en la configuración del sistema de la tableta. |

Después de un mensaje de error, la cámara permanece encendida para que la familia pueda intentarlo de nuevo. El mismo código se ignora durante unos segundos después de leerse, de modo que sostener el teléfono frente a la cámara no imprime las etiquetas dos veces.

## Empezar en el escáner {#starting-on-the-scanner}

Si la mayoría de las familias de una estación se registran desde su teléfono, abra la [configuración de administrador](../getting-started/admin-settings.md) y active **Empezar en el escáner**. La pantalla de búsqueda se abrirá directamente en la cámara, y después de imprimir las etiquetas de cada familia, el kiosco se queda en el escáner en lugar de volver al teclado numérico.

Una familia sin registro desde teléfono todavía puede usar el teclado numérico: toque la **flecha de regreso** en la pantalla de escaneo para llegar a la búsqueda por teléfono y nombre. La próxima vez que se cargue la pantalla de búsqueda (después de que termine el registro de esa familia), el escáner se abrirá de nuevo.

La configuración se guarda solo en esa tableta, así que puede tener una estación con el escáner primero junto a un kiosco de autoservicio normal.

## Artículos relacionados {#related-articles}

- [Autorregistro](../../b1-church/checkin/self-checkin.md): cómo se registran las familias desde la aplicación B1 Church
- [Buscar miembros](./looking-up-members.md): el teclado numérico y la búsqueda por nombre
- [Completar el registro de entrada](./completing-checkin.md#label-printing): qué etiquetas se imprimen y por qué
- [Salida y seguridad infantil](./checking-out.md): escanear la etiqueta impresa en la recogida
- [Configuración de impresora](../getting-started/printer-setup.md)

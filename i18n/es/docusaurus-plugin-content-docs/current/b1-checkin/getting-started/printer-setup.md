---
title: "Configuración de Impresora"
description: "Configure una impresora de etiquetas de red Brother QL, Zebra u otra para los quioscos de B1 Checkin: encuéntrela en su Wi-Fi o introduzca su dirección IP, haga una impresión de prueba, lea el registro de diagnóstico y guarde la selección."
---

# Configuración de Impresora

<div class="article-intro">

B1 Church Checkin puede imprimir etiquetas de nombre y comprobantes de recogida de padres en una impresora de etiquetas de red. La configuración de la impresora es opcional: puedes usar la app sin impresora solo para llevar el registro de asistencia.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Inicia sesión](./logging-in.md) en la app B1 Church Checkin y selecciona tu iglesia
- Conecta una impresora de etiquetas de red compatible a la misma red Wi-Fi que la tableta

</div>

## Impresoras y etiquetas compatibles {#supported-printers-and-labels}

El quiosco imprime por la red local (Wi-Fi) en estas impresoras:

- Impresoras de etiquetas **Brother QL** con soporte de red, como la QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W y QL-580N.
- Impresoras de etiquetas **Zebra** con soporte de red.
- **Otras impresoras de etiquetas de red** que entienden el lenguaje ZPL o TSPL, a 203 o 300 dpi. La mayoría de las demás marcas usan uno de los dos.
- **Impresoras de recibos de red** que entienden ESC/POS y usan rollos de 80 mm. Cada etiqueta se imprime como una tira a lo largo del rollo.

El escaneo encuentra impresoras Brother QL y Zebra. Agregue cualquier otra impresora [introduciendo su dirección IP](#entering-a-printer-by-ip-address). El manual de su impresora indica qué lenguaje entiende y su resolución (dpi).

No se admiten impresoras que solo tengan USB o solo Bluetooth; la impresora debe tener una dirección IP en la misma red que la tableta.

La plantilla de etiqueta predeterminada de B1 Checkin está dimensionada para etiquetas de **1.1" x 3.5"**. Si usas una **impresora Brother QL**, debes usar etiquetas **Brother DK-1201** (1.1" x 3.5"). Las impresoras Brother detectan el tamaño de la etiqueta a partir del rollo físico cargado en la impresora; si el rollo no coincide con el tamaño de la plantilla, la impresora no imprimirá. No uses un tamaño distinto.

Para una Zebra u otra impresora de etiquetas, cargue etiquetas de 1.1" x 3.5" y ejecute la calibración de etiquetas de la propia impresora antes de la primera impresión, para que sepa dónde empieza cada etiqueta.

[Etiquetas compatibles Brother DK-1201 -- 12 rollos (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Las recomendaciones de hardware están en [Check-In: hardware recomendado](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Cómo acceder a la configuración de la impresora

Puedes abrir la pantalla **Seleccionar una impresora** en cualquier momento desde el menú **Configuración de administrador**:

1. Toca el **logotipo de la iglesia** en el encabezado **siete veces** seguidas (en menos de dos segundos).
2. Si hay un PIN de quiosco configurado, introdúcelo cuando se te pida.
3. En la pantalla de Configuración de administrador, toca **Cambiar impresora**.

Una vez seleccionado un servicio, también puede tocar el pequeño indicador de **estado de la impresora** en el borde derecho del encabezado (se pide el PIN si está configurado) para ir directamente a esta pantalla.

:::info
En un iPad, el primer escaneo pide permiso para buscar dispositivos en la **red local**. Toca **Permitir**; sin este permiso, el escaneo no puede ver ninguna impresora.
:::

## Buscar impresoras

Cuando se abre la pantalla de configuración de la impresora, la app busca automáticamente en tu red local las impresoras compatibles. Verás un indicador de carga con el mensaje **Buscando impresoras...** mientras el escaneo está en curso.

Cuando el escaneo termina, verás una lista de las impresoras encontradas. Cada fila muestra:

- El nombre del **modelo de la impresora**, por ejemplo *Brother QL-820NWB*
- La **dirección IP** de la impresora en tu red

Siempre aparece una opción **Sin impresora** al final de la lista. Toca **Buscar de nuevo** en la parte superior derecha para volver a buscar, por ejemplo después de encender una impresora.

Si no se encuentra nada, aparece un aviso **No se encontraron impresoras en esta red** encima de la lista, y la fila **Introducir dirección IP** explica que puedes escribir la dirección de la impresora.

:::warning
La tableta y la impresora deben estar conectadas a la misma red local para que el escaneo encuentre la impresora. Si tu impresora no aparece, verifica que ambos dispositivos estén en la misma red Wi-Fi y que la impresora esté encendida, o [introdúcela por su dirección IP](#entering-a-printer-by-ip-address).
:::

## Introducir una impresora por su dirección IP {#entering-a-printer-by-ip-address}

Si el escaneo no encuentra su impresora (algunas redes bloquean la detección de impresoras, y el escaneo solo busca modelos Brother QL y Zebra), puede agregarla por su dirección IP. Puede encontrar la dirección en la impresión de la configuración de red de la impresora o en su pantalla.

1. Debajo de la lista de impresoras, toca **Introducir dirección IP**.
2. Escribe la **dirección IP** de la impresora, por ejemplo `192.168.1.50`.
3. En **Printer model**, toque su modelo:
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W o QL-580N
   - **Zebra Printer**
   - Para otra impresora de etiquetas, su lenguaje y resolución: **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi** o **TSPL 300 dpi**
   - Para una impresora de recibos, **ESC/POS 80 mm**
4. Toca **Usar esta impresora**. El botón permanece desactivado hasta que la dirección sea una dirección IP válida.

La impresora se añade a la lista y queda seleccionada. Haz una [impresión de prueba](#test-printing), y luego toca **Guardar y reiniciar**. Una impresora introducida de esta forma permanece en la lista la próxima vez que abras la configuración de la impresora, aunque el escaneo no la encuentre.

Las impresoras agregadas con una opción ZPL, TSPL o ESC/POS deben aceptar impresión de red sin procesar en el puerto 9100, que es el valor predeterminado habitual. Si la etiqueta de prueba sale con un tamaño incorrecto, pruebe la otra resolución. Si imprime líneas de código o nada, pruebe el otro lenguaje.

:::info
Las opciones ZPL, TSPL y ESC/POS requieren una instalación reciente de B1 Church Checkin. Una instalación anterior puede no mostrarlas, o puede mostrarlas pero no imprimir. En cualquier caso, actualice la aplicación desde la tienda de aplicaciones.
:::

:::tip
Asigna a la impresora una dirección IP reservada (estática) en tu router para que la dirección no cambie y el quiosco siga imprimiendo.
:::

## Seleccionar una impresora

1. Toca la impresora que quieres usar. La fila seleccionada se resalta con una marca de verificación.
2. Para imprimir sin una impresora física (para pruebas o en modo solo asistencia), selecciona **Sin impresora**.

## Impresión de prueba {#test-printing}

Antes de guardar tu selección, verifica que la conexión funcione:

1. Selecciona una impresora de la lista.
2. Toca **Imprimir prueba** en la parte inferior de la pantalla.
3. La aplicación guarda la selección y envía una etiqueta de prueba que dice **B1 Check-in · Etiqueta de prueba**. Si la impresora está bien conectada, imprime en pocos segundos. Compruebe que el texto esté alineado y se lea bien en la etiqueta.

Si no se puede enviar la etiqueta, aparece una ventana **Las etiquetas necesitan atención**. Revise la impresora y toque **Reintentar impresión**, o toque **Continuar sin imprimir** para cerrarla.

**Test Print** no está disponible mientras **No Printer** esté seleccionado.

:::tip
Haz siempre una impresión de prueba después de seleccionar una impresora para confirmar la conexión antes de tu próximo servicio.
:::

## Leer el registro de diagnóstico

Debajo de la lista de impresoras, toca **Diagnóstico** para expandir el registro de la impresora. Muestra, de más reciente a más antiguo, cada trabajo de impresión que esta tableta ha intentado —impresiones de prueba, registros de familias, impresiones por escaneo de código QR y reimpresiones de salida— con cuántas etiquetas se produjeron y cualquier estado o error que haya informado el controlador de la impresora. Toca **Compartir** para enviar el registro por correo o mensaje cuando trabajes con soporte, o **Borrar** para vaciarlo.

## Guardar tu selección

Cuando estés conforme con tu elección de impresora:

1. Toca **Guardar y reiniciar** en la parte inferior de la pantalla.
2. La app guarda tu selección de impresora y se reinicia para aplicar la configuración. Vuelve a iniciar sesión automáticamente y regresa a la pantalla de servicios.

Tu selección de impresora se recuerda entre reinicios de la app y se mantiene aunque cierres sesión. No necesitas configurarla de nuevo a menos que quieras cambiar de impresora.

## Estado de la impresora en el encabezado {#the-printer-status-dot}

Una vez seleccionado un servicio, aparece en el borde derecho del encabezado de las pantallas del kiosco un pequeño punto con un estado breve:

| Estado | Punto | Significado |
|---|---|---|
| **Última impresión correcta** | Verde | La última tarea de etiquetas se imprimió correctamente. |
| **Detected** | Verde | El quiosco encontró la impresora seleccionada en la red. Mientras se muestra la pantalla de búsqueda (o el teclado de salida en una estación de Solo salida), el quiosco busca la impresora aproximadamente una vez por minuto. Las impresoras introducidas por dirección IP no se comprueban de esta forma. |
| **No detectada** | Ámbar | La última comprobación de red no encontró la impresora en su dirección IP. |
| **Error de impresión** / **Falló el escaneo** | Rojo | La impresora informó un error, o la comprobación de red falló. |
| **Configured** | Ámbar | Hay una impresora seleccionada, pero todavía no se ha comprobado ni usado. Una impresora introducida por dirección IP muestra este estado hasta que imprime su primera etiqueta. |
| **Sin impresora** | Ámbar | **Sin impresora** está seleccionada en esta tableta. |
| **Web · sin impresión** | Ámbar | El kiosco se ejecuta en un navegador web, que no puede imprimir etiquetas. |

Toque el indicador para abrir la configuración de la impresora. También puede probar la impresora desde el [Diagnóstico de la estación](./admin-settings.md#station-diagnostics). Si las etiquetas dejan de imprimirse, empiece ahí; consulte [Las etiquetas no se imprimen](./troubleshooting.md#labels-are-not-printing).

:::info
Si cambias el quiosco de ubicación o modificas tu configuración de red, vuelve a la configuración de la impresora para buscar impresoras de nuevo y actualizar tu selección.
:::

## Próximos pasos

Con tu impresora configurada, estás listo para empezar a registrar entradas. Consulta el [flujo de registro](../check-in/index.md) para aprender cómo funciona todo el proceso, empezando por [seleccionar un servicio](../check-in/selecting-service.md). Para diseñar tus propias credenciales y comprobantes de recogida, consulta el [Diseñador de etiquetas](../../b1-admin/attendance/labels.md).

## Artículos relacionados

- [Completar el registro de entrada](../check-in/completing-checkin.md#label-printing): qué etiquetas se imprimen y qué contienen
- [Solución de problemas y funcionamiento sin conexión](./troubleshooting.md)
- [Configuración de administrador y PIN del quiosco](./admin-settings.md)

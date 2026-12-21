---
title: "Buscar miembros"
description: "Encuentre a su familia en el kiosco de B1 Checkin escribiendo los dígitos del teléfono o un apellido, vea los resultados mientras escribe, escanee un código de registro de entrada desde el teléfono y regístrese como invitado si es su primera visita."
---

# Buscar miembros

<div class="article-intro">

Después de seleccionar un servicio, llega a la pantalla de búsqueda de miembros: la pantalla en la que se queda el kiosco entre una familia y otra. Le da la bienvenida con **¡Bienvenido! Registremos su entrada** y un teclado numérico para teléfono. Busque por número de teléfono o por apellido, toque su nombre, y el kiosco cargará su hogar.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Seleccione un servicio](./selecting-service.md) desde la pantalla de servicios
- Asegúrese de que su hogar haya sido [agregado al sistema](../../b1-admin/people/adding-people.md) por un administrador de la iglesia

</div>

## Buscar por número de teléfono {#searching-by-phone-number}

La pantalla de búsqueda se abre en modo teléfono, con un teclado numérico grande en pantalla.

1. Escriba al menos los **últimos 4 dígitos** de un número de teléfono registrado de cualquier persona de su hogar. Los dígitos aparecen encima del teclado, con formato de número telefónico mientras escribe; el kiosco acepta hasta 10 dígitos. La pista **Su número completo también funciona** le recuerda que puede escribir más.
2. Las personas que coinciden empiezan a aparecer encima del teclado un momento después de dejar de escribir (vea [Resultados mientras escribe](#results-as-you-type)). Toque su nombre para continuar, o toque **Buscar** para ver la pantalla completa de resultados.

Si escribe exactamente 4 dígitos, el kiosco los compara con los **últimos 4 dígitos** de los números de teléfono registrados. Si escribe más de 4, compara el número completo que ingresó. Use la tecla de retroceso para corregir un dígito o la tecla de borrar para empezar de nuevo.

## Buscar por nombre {#searching-by-name}

1. Toque **Buscar por nombre** (la tecla del teclado en la esquina inferior izquierda del teclado numérico).
2. En el cuadro **Ingrese el apellido**, escriba al menos **2 letras** del apellido. La pantalla se lo recuerda: **Por favor ingrese al menos dos letras del apellido.**
3. Las personas que coinciden aparecen debajo del cuadro mientras escribe. Toque su nombre, o toque **Buscar** (o la tecla de búsqueda del teclado) para ver la pantalla completa de resultados.

Para volver al teclado numérico, toque **Usar número de teléfono**.

## Resultados mientras escribe {#results-as-you-type}

No tiene que tocar **Buscar**. Una vez que haya ingresado al menos 4 dígitos o 2 letras, las personas que coinciden aparecen debajo del teclado o del cuadro de nombre un momento después de dejar de escribir, y la lista se actualiza mientras sigue escribiendo. Toque una persona de la lista para continuar. Si todavía no hay coincidencias, la lista dice **No se encontraron coincidencias**; siga escribiendo o revise el número.

Al tocar **Buscar** se muestra en cambio la pantalla completa de resultados, con el número de resultados (por ejemplo, **3 resultados**) y un botón **Volver al teclado**. Cada resultado muestra el **nombre** y la **foto** de la persona (si hay una registrada).

## Seleccionar una persona {#selecting-a-person}

Toque la fila de una persona. El kiosco carga a todos los miembros del hogar de esa persona y abre la [pantalla de revisión del hogar](./household-review.md). La fila muestra un indicador de carga mientras se carga.

Si no se encuentran resultados, la pantalla muestra **No se encontraron coincidencias** con una pista para probar con otro número de teléfono o apellido. Toque **Intentar de nuevo** para borrar la búsqueda, o **Buscar por nombre** / **Usar número de teléfono** para cambiar de modo. Si la búsqueda en sí falla -- normalmente porque la tableta perdió la conexión -- el kiosco muestra **No se pudo completar la búsqueda. Por favor intente de nuevo.**

:::tip
Buscar por los últimos 4 dígitos de un número de teléfono es la forma más rápida de encontrar a su familia. Anime a los miembros a usar este método para un registro de entrada más ágil.
:::

:::warning
Cada adulto debe tener su teléfono móvil en su registro de persona para que la búsqueda por teléfono lo encuentre. Si una familia no se encuentra por teléfono, busque por apellido, o pida ayuda a un voluntario para que [se agregue su número de teléfono](../../b1-admin/people/adding-people.md). Los visitantes que llegan por primera vez pueden usar [Registrarse como invitado](#registering-as-a-guest) cuando esté habilitado.
:::

## Otros botones de la pantalla de búsqueda {#other-buttons-on-the-lookup-screen}

Debajo del teclado puede ver hasta tres acciones más, según cómo estén configurados la iglesia y esta tableta:

- **Escanear código** -- para las familias que ya [registraron su entrada en el teléfono](./scanning-codes.md) y necesitan que se impriman las etiquetas.
- **Registrarse como invitado** -- aparece cuando la iglesia activó el registro de invitados por código QR (vea más abajo).
- **Registrar salida** -- aparece solo en las [estaciones de registro asistido](../getting-started/admin-settings.md#self-service-and-manned-stations); abre el [flujo de salida](./checking-out.md). En una estación de solo salida, el kiosco se abre en el teclado de salida en lugar de esta pantalla.
- **Lista de llegadas** -- aparece solo en las estaciones de registro asistido; es una lista de espera con los últimos dígitos del teléfono de las familias que llegan mientras el kiosco no tiene conexión. Consulte [Mantener una lista de espera durante una interrupción](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Si el kiosco se queda sin tocar en esta pantalla durante suficiente tiempo, empieza la presentación de la [pantalla de reposo](../getting-started/kiosk-display.md#idle-screen) de la iglesia (cuando hay una configurada). Toque en cualquier lugar para volver al teclado numérico.

## Registrarse como invitado {#registering-as-a-guest}

Si su iglesia tiene activado el registro de invitados por código QR, aparece un enlace **Registrarse como invitado** debajo del teclado. Las personas que visitan por primera vez pueden usarlo para agregar a su familia al sistema de la iglesia antes de registrar su entrada.

1. Toque **Registrarse como invitado**. Se abre una ventana con un código QR y el mensaje **Escanee para registrarse como invitado**.
2. Elija cómo completar el [formulario de registro de invitados](../../b1-church/checkin/guest-registration.md):
   - **En su teléfono** -- Escanee el código QR, complete el formulario en su teléfono y toque **OK** para cerrar la ventana.
   - **En el kiosco** -- Toque **Registrarse aquí** para abrir el mismo formulario directamente en la tableta. Complételo y toque **Registrarse**, y luego toque **Listo** (o la flecha de regreso) para volver a la pantalla de búsqueda. Cuando el kiosco se ejecuta en un navegador web, este botón dice **Mostrar código QR más grande** y abre un código QR a pantalla completa para escanear en lugar del formulario.
3. Una vez registrado, busque a su familia por nombre o número de teléfono para registrar su entrada.

:::info
El formulario abierto con **Registrarse aquí** permanece en la página de registro de invitados: los visitantes no pueden navegar a otras partes del sitio web de la iglesia desde el kiosco. Si nadie toca ni escribe en el formulario durante 2 minutos, el kiosco lo cierra y regresa a la pantalla de búsqueda. Cada vez que el formulario se cierra, se borra lo que se haya escrito en él, para que la siguiente familia empiece con un formulario en blanco.
:::

Los administradores de la iglesia activan esta función y eligen los campos del formulario en B1 Admin; consulte [Registro de invitados mediante código QR](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code).

## Imprimir etiquetas para un registro de entrada desde el teléfono {#printing-labels-for-a-phone-check-in}

Las familias que ya registraron su entrada en su teléfono mediante el [registro de entrada propio de B1 Church](../../b1-church/checkin/self-checkin.md) pueden imprimir sus gafetes en el kiosco sin buscarse a sí mismas: toque **Escanear código** y acerque a la cámara el código QR del teléfono. Una estación también puede configurarse para abrirse directamente en el escáner. Ambos casos se explican en [Escanear un código de registro de entrada desde el teléfono](./scanning-codes.md).

## Siguiente paso {#next-step}

Después de seleccionar una persona, [revisará su hogar](./household-review.md) y administrará las asignaciones de grupo.

## Artículos relacionados {#related-articles}

- [Escanear un código de registro de entrada desde el teléfono](./scanning-codes.md)
- [Revisar su hogar](./household-review.md)
- [Registrar salida y seguridad infantil](./checking-out.md)
- [Pantalla del kiosco, pantalla de reposo e idioma](../getting-started/kiosk-display.md)

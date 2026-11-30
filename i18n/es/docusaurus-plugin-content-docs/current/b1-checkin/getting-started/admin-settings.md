---
title: "Configuración de administrador y PIN del kiosco"
sidebar_label: "Configuración de administrador"
description: "Abra la Configuración de administrador oculta de un kiosco de B1 Checkin, protéjala con un PIN, cambie entre las estaciones de autoservicio y atendidas, y cierre la sesión de la tableta."
---

# Configuración de administrador y PIN del kiosco

<div class="article-intro">

Cada tableta de B1 Church Checkin tiene una pantalla oculta de **Configuración de administrador** para el voluntario o miembro del personal que la cuida. Desde ahí cambia el servicio o la impresora, protege el kiosco con un PIN, activa las herramientas de estación atendida, hace que la tableta empiece en el escáner de cámara, envía una difusión de emergencia o cierra la sesión. Estos ajustes viven en la propia tableta, así que cada kiosco puede configurarse de forma distinta.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Inicie sesión](./logging-in.md) en el kiosco y seleccione su iglesia
- Si ya se configuró un PIN del kiosco, conózcalo: no hay forma de restablecerlo desde dentro de la aplicación

</div>

## Abrir la configuración de administrador

La configuración de administrador está oculta a propósito para que las familias que usan el kiosco no puedan cambiar su configuración.

1. Toque el **logotipo de la iglesia** en el encabezado **siete veces** seguidas. Si pasa más de dos segundos entre toques, el conteo vuelve a empezar.
2. Si hay un PIN del kiosco configurado, aparece la ventana **Ingrese el PIN de administrador**. Escriba el PIN en el teclado numérico y toque **OK**.
3. Se abre la pantalla de **Configuración de administrador**.

Toque **Volver al kiosco** en la parte inferior para regresar a la pantalla de la que llegó.

:::tip
Cuando hay una impresora seleccionada, aparece un pequeño punto de estado en el borde derecho del encabezado. Al tocarlo se abre directamente la [configuración de la impresora](./printer-setup.md); si hay un PIN configurado, primero aparece la solicitud del PIN.
:::

## Las opciones de la configuración de administrador

| Opción | Qué hace |
|---|---|
| **Cambiar servicio** | Regresa a la [pantalla de servicios](../check-in/selecting-service.md) para elegir otro servicio para este kiosco. |
| **Cambiar impresora** | Abre la [configuración de la impresora](./printer-setup.md) para buscar, seleccionar y probar una impresora de etiquetas. |
| **Establecer PIN de administrador** / **Cambiar PIN de administrador** | Crea o cambia el PIN que protege la Configuración de administrador. La etiqueta dice **Establecer PIN de administrador** hasta que existe un PIN. Consulte [Proteger el kiosco con un PIN](#protecting-the-kiosk-with-a-pin). |
| **Difusión de emergencia** | Envía un mensaje de texto a los tutores de cada hogar registrado en un servicio. Consulte [Difusión de emergencia](../check-in/checking-out.md#emergency-broadcast). |
| **Modo de estación atendida** | Interruptor. Agrega salida, localización de padres, reimpresión y edición de perfiles a esta estación. Consulte [Autoservicio y estaciones atendidas](#self-service-and-manned-stations). |
| **Iniciar en el escáner** | Interruptor. Abre el escáner de cámara en lugar del teclado numérico, y regresa a él después de cada registro. Consulte [Iniciar en el escáner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Cerrar sesión** | Cierra la sesión de la tableta en la cuenta del kiosco. Consulte [Cerrar sesión](#logging-out). |

El número de versión de la aplicación aparece en la parte inferior de la pantalla. Téngalo a mano si contacta a soporte.

## Proteger el kiosco con un PIN {#protecting-the-kiosk-with-a-pin}

Sin un PIN, cualquiera que conozca el gesto de siete toques puede abrir la Configuración de administrador. Se recomienda encarecidamente un PIN en cualquier tableta que se deje en un vestíbulo.

### Establecer un PIN

1. Abra la Configuración de administrador y toque **Establecer PIN de administrador**.
2. Bajo **Ingrese un PIN**, escriba **de 4 a 6 dígitos** en el teclado numérico. Los seis círculos encima del teclado se llenan mientras escribe; los dos últimos son punteados porque son opcionales. Toque **Continuar**. Un PIN de menos de cuatro dígitos muestra **El PIN debe tener al menos 4 dígitos**.
3. Bajo **Confirme su PIN**, escriba de nuevo los mismos dígitos y toque **Confirme su PIN**. Si las dos entradas no coinciden, la aplicación muestra **Los PIN no coinciden. Por favor intente de nuevo.** y borra la segunda entrada.

El PIN entra en vigor de inmediato. A partir de ahora, el gesto de siete toques y el punto de la impresora en el encabezado lo solicitan.

### Cambiar el PIN

1. Abra la Configuración de administrador (ingresando el PIN actual) y toque **Cambiar PIN de administrador**.
2. Ingrese el **PIN actual** y toque **OK**.
3. Ingrese el **nuevo PIN** y toque **Continuar**, y luego confírmelo.

### PIN incorrecto y bloqueo

Cada entrada incorrecta muestra **PIN incorrecto. Por favor intente de nuevo.** con el número de intentos restantes. Después de **tres** intentos incorrectos, el teclado se bloquea durante **30 segundos** con una cuenta regresiva y el mensaje **Demasiados intentos fallidos. Por favor espere.** El conteo se reinicia cuando termina el bloqueo o se ingresa un PIN correcto.

:::warning
No hay opción de "olvidé mi PIN". El PIN se guarda solo en la tableta, así que si nadie lo recuerda, la única forma de volver a la Configuración de administrador es borrar los datos de la aplicación, o desinstalarla y volver a instalarla, luego [iniciar sesión](./logging-in.md) y configurar el kiosco de nuevo. Anote el PIN en un lugar que su equipo de registro pueda encontrar.
:::

### Quitar el PIN

El PIN no se puede quitar por sí solo. [Cerrar sesión](#logging-out) borra el PIN junto con la selección de la iglesia; después de volver a iniciar sesión, el kiosco queda desbloqueado hasta que establezca un PIN nuevo.

## Autoservicio y estaciones atendidas {#self-service-and-manned-stations}

Cada kiosco empieza en modo de **autoservicio**, donde las familias hacen todo el registro por sí mismas. Al activar **Modo de estación atendida** se agregan herramientas pensadas para una estación en la que un voluntario está de pie:

- Un botón **Registrar salida** en la [pantalla de búsqueda](../check-in/looking-up-members.md), que abre el [flujo de salida](../check-in/checking-out.md) con ingreso del código de seguridad, escaneo y búsqueda por nombre o teléfono.
- Un **icono de lápiz** en la tarjeta de cada miembro del hogar para [editar el perfil de la persona](../check-in/household-review.md#editing-a-profile-manned-stations): nombre, fecha de nacimiento, teléfono móvil, correo electrónico y notas de la etiqueta de nombre.
- Los botones **Llamar a un padre** y **Reimprimir etiquetas** en la pantalla de salida.

El interruptor se aplica solo a esta tableta y se recuerda después de reiniciar. Toque la fila o el interruptor para cambiarlo; el cambio entra en vigor la próxima vez que se muestre la pantalla de búsqueda.

:::tip
Una configuración común es uno o dos kioscos de autoservicio en el vestíbulo, más una estación atendida en la mesa de registro infantil para salidas, preguntas y etiquetas perdidas.
:::

## Iniciar en el escáner

Active **Iniciar en el escáner** en una estación donde la mayoría de las familias [registran su entrada desde su teléfono](../../b1-church/checkin/self-checkin.md) primero y solo necesitan que se impriman las etiquetas. La pantalla de búsqueda se abre directamente en el escáner de cámara y se queda ahí después de que se imprimen las etiquetas de cada familia. Los detalles están en [Escanear un código de registro de entrada desde el teléfono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Cerrar sesión {#logging-out}

1. Abra la Configuración de administrador y toque **Cerrar sesión**.
2. Un cuadro de confirmación de **Menú secreto** pregunta **¿Está seguro de que desea cerrar sesión?** Toque **Cerrar sesión** para confirmar o **Cancelar** para seguir con la sesión iniciada.

Cerrar sesión borra el inicio de sesión guardado, la selección de la iglesia y el PIN del kiosco, y regresa a la [pantalla de inicio de sesión](./logging-in.md). La selección de la impresora y los ajustes de **Modo de estación atendida** e **Iniciar en el escáner** permanecen en la tableta, así que después de volver a iniciar sesión no necesita configurar la impresora otra vez.

:::warning
Cierre la sesión solo cuando necesite cambiar de cuenta o de iglesia. Un kiosco con la sesión cerrada necesita el correo de la cuenta, la contraseña y cualquier código de dos factores antes de poder registrar a alguien.
:::

## Qué se guarda en la tableta

| Elemento | Dónde se configura | Lo borra |
|---|---|---|
| Token de inicio de sesión (no su contraseña) | [Inicio de sesión](./logging-in.md) | Cerrar sesión |
| Iglesia seleccionada y su logotipo | Selección de la iglesia | Cerrar sesión |
| PIN del kiosco y bloqueo | Configuración de administrador | Cerrar sesión |
| Impresora seleccionada | [Configuración de la impresora](./printer-setup.md) | Elegir **Sin impresora** |
| Modo de estación atendida, Iniciar en el escáner | Configuración de administrador | Apagar el interruptor |
| Plantillas de etiquetas y tema del kiosco en caché | Se descargan automáticamente | Se actualizan en cada carga |

## Artículos relacionados

- [Inicio de sesión](./logging-in.md): iniciar sesión y seleccionar una iglesia
- [Configuración de la impresora](./printer-setup.md): elegir y probar una impresora de etiquetas
- [Registrar salida y seguridad infantil](../check-in/checking-out.md): las herramientas de la estación atendida
- [Pantalla del kiosco, pantalla de reposo e idioma](./kiosk-display.md): los ajustes de toda la iglesia que respeta este kiosco

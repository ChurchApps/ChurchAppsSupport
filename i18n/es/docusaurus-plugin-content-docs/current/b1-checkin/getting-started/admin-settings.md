---
title: "Configuración de administrador y PIN del kiosco"
sidebar_label: "Configuración de administrador"
description: "Abra la Configuración de administrador oculta de un kiosco de B1 Checkin, protéjala con un PIN, elija el modo Autoregistro, Registro asistido o Solo salida, registre una estación administrada, ejecute diagnósticos de la estación y cierre la sesión de la tableta."
---

# Configuración de administrador y PIN del kiosco

<div class="article-intro">

Cada tableta de B1 Church Checkin tiene una pantalla oculta de **Configuración de administrador** para el voluntario o miembro del personal que la cuida. Desde ahí elige el modo de estación, cambia el servicio o la impresora, prueba la estación, protege el kiosco con un PIN, elige la cámara del escáner, hace que la tableta empiece en el escáner de cámara, la registra como estación administrada o cierra la sesión. Estos ajustes viven en la propia tableta, así que cada kiosco puede configurarse de forma distinta.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Inicie sesión](./logging-in.md) en el kiosco y seleccione su iglesia
- Conozca el PIN del kiosco -- no hay forma de restablecerlo desde dentro de la aplicación

</div>

## Abrir la configuración de administrador

La configuración de administrador está oculta a propósito para que las familias que usan el kiosco no puedan cambiar su configuración.

1. Toque el **logotipo de la iglesia** en el encabezado **siete veces** seguidas. Si pasa más de dos segundos entre toques, el conteo vuelve a empezar. El gesto solo funciona una vez que se ha seleccionado una iglesia.
2. Si hay un PIN del kiosco configurado, aparece la ventana **Ingrese el PIN de administrador**. Escriba el PIN en el teclado numérico y toque **OK**.
3. Se abre la pantalla de **Configuración de administrador**.

Toque **Volver al kiosco** en la parte inferior para salir. El kiosco borra cualquier familia en curso y regresa a la pantalla de inicio de su modo de estación (la pantalla de búsqueda o el teclado de salida en una estación de solo salida), o a la pantalla de servicios si todavía no se ha seleccionado ningún servicio.

:::tip
Una vez seleccionado un servicio, un pequeño indicador de estado de la impresora aparece en el borde derecho del encabezado. Al tocarlo se abre directamente la [configuración de la impresora](./printer-setup.md); si hay un PIN configurado, primero aparece la solicitud del PIN. Consulte [Estado de la impresora en el encabezado](./printer-setup.md#the-printer-status-dot).
:::

## Las opciones de la configuración de administrador {#the-admin-settings-options}

La pantalla tiene dos partes: **Modo de estación** en la parte superior y **Ajustes del dispositivo** debajo.

| Opción | Qué hace |
|---|---|
| **Modo de estación** | Elija **Autoregistro**, **Registro asistido** o **Solo salida**. Consulte [Modos de estación](#self-service-and-manned-stations). |
| **Cambiar servicio** | Regresa a la [pantalla de servicios](../check-in/selecting-service.md) para elegir otro servicio para este kiosco. |
| **Cambiar impresora** | Abre la [configuración de la impresora](./printer-setup.md) para buscar, seleccionar y probar una impresora de etiquetas. |
| **Diagnóstico de la estación** | Comprueba la conexión, el servicio, la cámara y la impresora. Consulte [Diagnóstico de la estación](#station-diagnostics). |
| **Establecer PIN de administrador** / **Cambiar PIN de administrador** | Crea o cambia el PIN que protege la Configuración de administrador. Consulte [Proteger el kiosco con un PIN](#protecting-the-kiosk-with-a-pin). |
| **Cámara del escáner** | Muestra **Frontal** o **Trasera**. Toque para cambiar la cámara con la que se abren los escáneres de códigos. La cámara frontal es la predeterminada, para una tableta que mira a la familia. |
| **Iniciar en el escáner** | Interruptor. Abre el escáner de cámara en lugar del teclado numérico, y regresa a él después de cada registro. No se muestra en el modo Solo salida. Consulte [Iniciar en el escáner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Registrar estación** | Convierte esta tableta en una estación administrada con su propio inicio de sesión de dispositivo. Solo se muestra hasta que la tableta está registrada. Consulte [Registrar una estación administrada](#registering-a-managed-station). |
| **Servidor** | Muestra **Standard server** o la dirección del servidor B1 propio de su iglesia. Cámbielo solo si su iglesia tiene su propio servidor; al cambiarlo, la tableta cierra la sesión. Consulte [Uso de su propio servidor B1](./logging-in.md#using-your-own-b1-server). |
| **Cerrar sesión** | Cierra la sesión de la tableta. Consulte [Cerrar sesión](#logging-out). |

El número de versión de la aplicación aparece en la parte inferior de la pantalla. Téngalo a mano si contacta a soporte.

:::info
La opción **Difusión de emergencia** ya no está en el kiosco. El personal ahora envía difusiones de emergencia y avisos a los padres desde [Registro en vivo](../../b1-admin/attendance/live-check-in.md) en B1 Admin.
:::

## Proteger el kiosco con un PIN {#protecting-the-kiosk-with-a-pin}

El kiosco pide un PIN como parte de la configuración: justo después de [seleccionar su iglesia](./logging-in.md#selecting-your-church), y cada vez que la aplicación se inicia en una tableta que no tiene PIN, la pantalla **Establecer PIN de administrador** le pide *Cree un PIN de 4 a 6 dígitos para proteger la configuración de administrador* antes de que se abra la pantalla de servicios.

### Establecer un PIN

1. En la pantalla **Establecer PIN de administrador** (o en la Configuración de administrador, **Establecer PIN de administrador**), escriba **de 4 a 6 dígitos** en el teclado numérico bajo **Ingrese un PIN**. Los seis círculos encima del teclado se llenan mientras escribe; los dos últimos son punteados porque son opcionales. Toque **Continuar**. Un PIN de menos de cuatro dígitos muestra **El PIN debe tener al menos 4 dígitos**.
2. Bajo **Confirme su PIN**, escriba de nuevo los mismos dígitos y toque **Confirme su PIN**. Si las dos entradas no coinciden, la aplicación muestra **Los PIN no coinciden. Por favor intente de nuevo.** y borra la segunda entrada.

El PIN entra en vigor de inmediato. A partir de ahora, el gesto de siete toques y el indicador de la impresora en el encabezado lo solicitan.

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

El PIN no se puede quitar por sí solo. [Cerrar sesión](#logging-out) borra el PIN junto con la selección de la iglesia; después de volver a iniciar sesión y elegir la iglesia, el kiosco le pide un PIN nuevo.

## Modos de estación {#self-service-and-manned-stations}

En **Modo de estación**, toque uno de los tres modos. La elección se aplica solo a esta tableta y se recuerda después de reiniciar.

| Modo | Así se muestra en la tableta | Qué hace la estación |
|---|---|---|
| **Autoregistro** | *Las familias se registran solas e imprimen sus etiquetas.* | El predeterminado. Las familias buscan o escanean, eligen salones e imprimen sus propias etiquetas. En esta estación no hay salida. |
| **Registro asistido** | *Ayude a las familias, gestione las llegadas en espera y atienda las recogidas.* | Para un mostrador donde un voluntario está de pie. Agrega las herramientas de salida, la edición de perfiles y la lista de espera (véase abajo). |
| **Solo salida** | *Verifique las recogidas y vuelva al teclado de códigos.* | Un mostrador solo para recogidas. La estación se abre en el teclado de [salida](../check-in/checking-out.md) de códigos en lugar de la pantalla de búsqueda y vuelve a él después de cada recogida. No puede registrar a nadie. |

**Registro asistido** agrega estas herramientas:

- Un botón **Registrar salida** en la [pantalla de búsqueda](../check-in/looking-up-members.md), que abre el [flujo de salida](../check-in/checking-out.md) con ingreso del código de seguridad, escaneo y búsqueda por nombre o teléfono.
- Un **icono de lápiz** en la tarjeta de cada miembro del hogar para [editar el perfil de la persona](../check-in/household-review.md#editing-a-profile-manned-stations) -- nombre, fecha de nacimiento, teléfono móvil, correo electrónico y notas de la etiqueta de nombre. Las estaciones registradas no muestran el lápiz.
- **Reimprimir etiquetas** en la pantalla de salida.
- La **Lista de llegadas**, una lista de espera para las familias que llegan mientras el kiosco no puede comunicarse con el servidor. Consulte [Mantener una lista de espera durante una interrupción](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Una estación de **Solo salida** también tiene salida, reimpresión, escaneo y búsqueda por nombre. Como nunca registra a nadie, ignora el horario de registro del servicio y sigue abierta aunque las ventanas de registro de todos los horarios estén cerradas.

:::tip
Una configuración común es uno o dos kioscos de Autoregistro en el vestíbulo, una estación de Registro asistido en la mesa infantil para preguntas y etiquetas perdidas, y una estación de Solo salida junto a las puertas de los salones a la hora de la recogida.
:::

Una vez que la tableta está [registrada](#registering-a-managed-station), su modo se administra desde B1 Admin y las opciones de modo en la tableta aparecen atenuadas. La pantalla muestra **Administrado en B1Admin** y el nombre de la estación.

## Diagnóstico de la estación {#station-diagnostics}

Toque **Diagnóstico de la estación** para probar la estación antes de abrir el registro. La pantalla comprueba:

- **Membership API** y **Attendance API** -- **Conectado**, o **Revise la conexión o los permisos** si la tableta no puede llegar al servidor o la cuenta no tiene acceso. Toque **Ejecutar las comprobaciones de nuevo** para repetir.
- **Servicio** -- los nombres de los horarios del servicio seleccionado, o **Seleccione un servicio**.
- **Cámara** -- toque **Probar cámara** para abrir una vista previa con la cámara del escáner seleccionada. Informa **Vista previa abierta**, **Permiso denegado** o **Cámara no disponible**.
- **Impresora de etiquetas** -- el modelo de impresora seleccionado, o **No hay impresora seleccionada**. Toque **Imprimir etiqueta de prueba** para imprimir una etiqueta de prueba corta, luego revise la etiqueta: **Controlador confirmado · revise la etiqueta** significa que la impresora la aceptó. En un navegador web esta fila dice **Requiere la aplicación nativa**.

## Registrar una estación administrada {#registering-a-managed-station}

De manera predeterminada, un kiosco permanece con sesión iniciada con la cuenta del personal que inició sesión, y puede hacer todo lo que permitan los permisos de esa cuenta. Registrar la tableta reemplaza ese inicio de sesión por uno propio de dispositivo que solo puede realizar las tareas del kiosco que permite su modo de estación. Las estaciones registradas se listan, se renombran, cambian de modo y se revocan desde la pestaña **Estaciones** de [Registro en vivo](../../b1-admin/attendance/live-check-in.md#stations) en B1 Admin.

La cuenta con la que se inició sesión en el kiosco necesita el permiso **Editar configuración de la iglesia** para registrar una estación.

1. Termine los registros en curso y borre la lista de espera.
2. En **Modo de estación**, elija el modo que debe usar esta estación.
3. Toque **Registrar estación**.
4. Escriba un **Nombre de la estación** (hasta 60 caracteres), como "Salida de guardería", y toque **Registrar dispositivo**.

El kiosco reemplaza el inicio de sesión del personal por el de la estación y regresa a su pantalla de inicio. Si el registro falla, muestra **Falló el registro. Revise la conexión y el permiso Editar configuración.**

Después del registro:

- El kiosco conserva el registro de la estación al reiniciar la aplicación nativa y vuelve a iniciar sesión con él automáticamente. En un navegador web, el registro solo dura hasta que se vuelve a cargar la página.
- La estación consulta al servidor cada 15 segundos aproximadamente. Cuando alguien cambia su modo en B1 Admin, la estación borra la familia de la pantalla y pasa a la pantalla de inicio del nuevo modo. Cuando la estación se revoca, cierra la sesión y regresa a la pantalla de inicio de sesión.
- La estación puede seguir buscando familias, registrándolas, agregando invitados y registrando recogidas según lo permita su modo, pero no puede editar perfiles.
- Iniciar sesión en la tableta con una cuenta del personal de nuevo elimina el registro de la estación de la tableta. Revoque el registro anterior en B1 Admin para que no siga apareciendo en la lista.

:::warning
Cerrar sesión en una tableta registrada no revoca su registro en el servidor. Cuando retire o reemplace una tableta, revóquela en la pestaña **Estaciones** de Registro en vivo.
:::

## Iniciar en el escáner

Active **Iniciar en el escáner** en una estación donde la mayoría de las familias [registran su entrada desde su teléfono](../../b1-church/checkin/self-checkin.md) primero y solo necesitan que se impriman las etiquetas. La pantalla de búsqueda se abre directamente en el escáner de cámara y se queda ahí después de que se imprimen las etiquetas de cada familia. Los detalles están en [Escanear un código de registro de entrada desde el teléfono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Cerrar sesión {#logging-out}

1. Abra la Configuración de administrador y toque **Cerrar sesión**.
2. Aparece una ventana que pregunta **¿Está seguro de que desea cerrar sesión?** y advierte: *Cerrar sesión borra sus listas de espera en esta estación para todos los servicios. Complete antes los registros pendientes.* Toque **Cerrar sesión** para confirmar o **Cancelar** para seguir con la sesión iniciada.

Cerrar sesión elimina el inicio de sesión guardado (o el registro de la estación), la selección de la iglesia, el PIN del kiosco y cualquier lista de espera; restablece el modo de estación a **Autoregistro** y regresa a la [pantalla de inicio de sesión](./logging-in.md). La selección de la impresora y los ajustes de **Cámara del escáner**, **Iniciar en el escáner** y **Servidor** permanecen en la tableta, así que después de volver a iniciar sesión no necesita configurar la impresora otra vez.

:::warning
Cierre la sesión solo cuando necesite cambiar de cuenta o de iglesia. Un kiosco con la sesión cerrada necesita el correo de la cuenta, la contraseña y cualquier código de dos factores antes de poder registrar a alguien.
:::

## Qué se guarda en la tableta

| Elemento | Dónde se configura | Lo borra |
|---|---|---|
| Token de inicio de sesión (no su contraseña), o el registro de la estación | [Inicio de sesión](./logging-in.md) o **Registrar estación** | Cerrar sesión |
| Iglesia seleccionada y su logotipo | Selección de la iglesia | Cerrar sesión |
| PIN del kiosco y bloqueo | Configuración de administrador | Cerrar sesión |
| Modo de estación | Configuración de administrador (o B1 Admin para una estación registrada) | Cerrar sesión, que lo restablece a Autoregistro |
| Lista de espera (solo los últimos cuatro dígitos del teléfono, hasta dos horas) | Lista de llegadas en una estación de Registro asistido | Quitar cada entrada, vencimiento o Cerrar sesión |
| Impresora seleccionada | [Configuración de la impresora](./printer-setup.md) | Elegir **Sin impresora** |
| Cámara del escáner, Iniciar en el escáner | Configuración de administrador | Cambiar el ajuste |
| Dirección del servidor, si su iglesia tiene uno propio | Pantalla de inicio de sesión o Configuración de administrador | **Use the standard server** |
| Plantillas de etiquetas y tema del kiosco en caché | Se descargan automáticamente | Se actualizan en cada carga |

## Artículos relacionados

- [Inicio de sesión](./logging-in.md): iniciar sesión y seleccionar una iglesia
- [Configuración de la impresora](./printer-setup.md): elegir y probar una impresora de etiquetas
- [Registrar salida y seguridad infantil](../check-in/checking-out.md) -- las herramientas de las estaciones de Registro asistido y de Solo salida
- [Registro en vivo](../../b1-admin/attendance/live-check-in.md) -- supervisar salones y administrar las estaciones registradas en B1 Admin
- [Pantalla del kiosco, pantalla de reposo e idioma](./kiosk-display.md): los ajustes de toda la iglesia que respeta este kiosco

---
title: "Solución de problemas y comportamiento sin conexión"
sidebar_label: "Solución de problemas"
description: "Solucione los problemas comunes del kiosco de B1 Checkin: sin servicios, búsquedas fallidas, etiquetas que no se imprimen, acceso a la cámara, PIN olvidados, y qué puede y qué no puede hacer el kiosco sin internet."
---

# Solución de problemas y comportamiento sin conexión

<div class="article-intro">

La mayoría de los problemas del kiosco se deben a una de tres cosas: la tableta perdió su conexión a internet, la impresora no es accesible, o algo todavía no está configurado en B1 Admin. Esta página enumera los mensajes que muestra el kiosco, lo que significa cada uno y qué hacer al respecto.

</div>

## El kiosco necesita una conexión a internet

B1 Church Checkin se comunica con los servidores de ChurchApps en cada paso: cargar los servicios, buscar familias, guardar los registros de entrada y enviar mensajes de texto a los padres. **No** pone en cola los registros de entrada cuando no hay conexión. Si el Wi-Fi se cae durante el servicio, las familias no pueden registrarse hasta que vuelva, y nada de lo que tocaron durante la interrupción se registra.

Lo que el kiosco guarda en la tableta para poder recuperarse con elegancia:

- El **token de inicio de sesión**, la iglesia seleccionada, la impresora, el PIN y los ajustes de estación, para que se reinicie sin pedir nada.
- Los ajustes del **logotipo, los colores y la pantalla de reposo** de la iglesia, para que siga luciendo bien mientras se reconecta.
- Las **plantillas de etiquetas** descargadas más recientemente, para que las etiquetas sigan imprimiéndose con su diseño si la descarga de la plantilla falla en una carga determinada.

Si la tableta arranca sin conexión, la pantalla de inicio no puede iniciar sesión y recurre a la pantalla de inicio de sesión. Restaure la conexión y vuelva a abrir la aplicación en lugar de escribir la contraseña otra vez; el inicio de sesión guardado sigue en la tableta.

## Mensajes de arranque

La pantalla de inicio informa lo que está haciendo: **Inicializando...**, **Buscando actualizaciones...**, **Descargando actualización...**, **Iniciando sesión...** y **Cargando datos de la iglesia...**.

- La aplicación busca una actualización por aire cada vez que arranca y la instala antes de continuar. Si la búsqueda falla (por ejemplo, sin conexión), sigue con la versión ya instalada.
- Si el inicio de sesión guardado ya no es válido, el kiosco regresa a la [pantalla de inicio de sesión](./logging-in.md).

## Mensajes en el kiosco y qué hacer

| Mensaje | Dónde | Causa y solución |
|---|---|---|
| **Sin acceso a registro de entrada** | Selección de iglesia | La cuenta no tiene ninguna iglesia donde tenga el permiso **Checkin** o **Editar asistencia**. Pida a un administrador que lo agregue en **Configuración > Roles**; consulte [Cuentas de kiosco de registro de entrada](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Toque **Cerrar sesión** y vuelva a iniciar sesión una vez agregado. |
| **No se pudieron cargar los servicios.** | Pantalla de servicios | La tableta no pudo comunicarse con el servidor. Revise el Wi-Fi y toque **Intentar de nuevo**. |
| **Aún no hay servicios configurados** | Pantalla de servicios | No existen servicios en B1 Admin. Consulte la [guía de configuración de asistencia](../../b1-admin/attendance/setup.md). |
| **El registro para este servicio abre ...** / **El registro no está abierto para este servicio en este momento.** | Pantalla de servicios | Cada horario de servicio tiene un [horario de registro](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) y todas las ventanas están cerradas. Espere, elija otro servicio, o pida a un administrador que amplíe la ventana. Asegúrese de que el reloj y la zona horaria de la tableta sean correctos. |
| **No se pudo completar la búsqueda. Por favor intente de nuevo.** | Búsqueda | La solicitud de búsqueda falló. Revise la conexión y toque **Intentar de nuevo**. |
| **No se encontraron coincidencias** | Búsqueda | Ninguna persona coincide con los dígitos o letras escritos. Pruebe el otro modo de búsqueda, o agregue a la familia en B1 Admin. Los visitantes que llegan por primera vez pueden usar [Registrarse como invitado](../check-in/looking-up-members.md#registering-as-a-guest) si está habilitado. |
| **No se encontraron miembros del hogar** | Hogar | El hogar de la persona se cargó vacío. Revise el hogar de la persona en B1 Admin. |
| **No hay grupos disponibles para este horario** | Seleccionar grupo | No hay grupos vinculados a ese horario de servicio. Consulte [configuración de asistencia](../../b1-admin/attendance/setup.md). |
| **Todavía no se puede registrar la entrada** | Registro completado | Un salón está lleno, cerrado, con pocos voluntarios, o su ventana se cerró. Toque **Cambiar salones** y elija otro. Consulte [Salones llenos y proporciones de voluntarios](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Algo no se completó: por favor consulte a un voluntario.** | Registro completado | El registro de entrada o la impresión de la etiqueta falló, normalmente porque se cayó la conexión. El kiosco regresa a la pantalla de búsqueda; busque a la familia de nuevo y registre su entrada una vez más. Quien sí quedó guardado ve **Ya registrado**. |
| **No se pudo agregar al invitado. Por favor intente de nuevo.** | Agregar invitado | No se pudo guardar el registro de la persona. Revise la conexión y toque **Agregar invitado** de nuevo. |
| **No hay registros de entrada activos que coincidan con ese código.** | Escanear / Registrar salida | El código no se encontró entre los registros de entrada activos de hoy. Consulte [Escanear un código de registro de entrada desde el teléfono](../check-in/scanning-codes.md). |
| **No hay proveedor de SMS configurado** | Llamar a un padre / Difusión de emergencia | La iglesia no tiene conectado ningún proveedor de mensajes de texto. Consulte [Llamar a un padre y difusión de emergencia](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast). |

## Las etiquetas no se imprimen {#labels-are-not-printing}

1. Mire el **punto de estado de la impresora** en el borde derecho del encabezado. Verde significa que la impresora informó que está lista, rojo significa que informó un error, y ámbar significa que todavía no ha respondido. Si no hay ningún punto, significa que en esta tableta está seleccionada **Sin impresora**.
2. Abra la [configuración de la impresora](./printer-setup.md) (toque el punto, o **Cambiar impresora** en la [Configuración de administrador](./admin-settings.md)) y toque **Imprimir prueba**. Una etiqueta de prueba debería imprimirse en unos segundos.
3. Si la prueba falla:
   - Confirme que la impresora esté encendida y en la **misma red Wi-Fi** que la tableta. El kiosco imprime por red, no por USB ni Bluetooth.
   - Toque **Buscar de nuevo**. Si no se encuentra la impresora, [ingrésela por dirección IP](./printer-setup.md#entering-a-printer-by-ip-address). Las impresoras que reciben una dirección nueva del router cada vez que se encienden dejarán de imprimir hasta que se vuelvan a seleccionar, así que asígnele a la impresora una dirección reservada.
   - Las impresoras Brother QL solo imprimen cuando el rollo cargado coincide con el tamaño de la etiqueta, **DK-1201 (1.1" x 3.5")**. Un rollo incorrecto falla sin aviso.
   - Después de cambiar la selección, toque **Guardar y reiniciar**.
4. Expanda **Diagnóstico** en la parte inferior de la configuración de la impresora para ver el registro de la impresora. Registra cada trabajo de impresión, cuántas etiquetas se produjeron y cualquier error que devolvió el controlador de la impresora. Toque **Compartir** para enviar el registro a su contacto de soporte, o **Borrar** para empezar de nuevo.

Si el registro de entrada terminó pero no salió ninguna etiqueta y la familia ya se fue, una [estación atendida](../check-in/checking-out.md#reprinting-labels) puede reimprimir sus etiquetas desde la pantalla de salida usando el código de seguridad.

Si un registro de entrada no produjo **ninguna etiqueta** pero la impresora funciona, probablemente los grupos elegidos no tienen activado **Imprimir gafete** ni **Recogida de padres**. En ese caso, un escaneo de registro desde el teléfono dice **¡Registro completado! No se necesitan etiquetas.** Consulte [Impresión de etiquetas](../check-in/completing-checkin.md#label-printing).

## Problemas con la cámara

El escáner necesita acceso a la cámara. La primera vez que se abre, la tableta pide permiso; toque **Permitir**. Si el kiosco muestra **Se necesita acceso a la cámara para escanear códigos de registro de entrada.**, toque **Permitir cámara**. Si ese botón no aparece, el permiso se denegó de forma permanente: abra la configuración del sistema de la tableta, busque la aplicación B1 Checkin y permita la cámara allí.

Si la cámara apunta en la dirección equivocada, toque el botón de **girar** en la esquina de la vista de la cámara. El escáner de búsqueda empieza con la cámara **frontal** (para una tableta que mira a la familia); el escáner de salida empieza con la cámara **trasera**.

## PIN del kiosco olvidado

No hay forma de restablecer el PIN dentro de la aplicación. Borre los datos de la aplicación o desinstálela y vuelva a instalarla, luego [inicie sesión](./logging-in.md) y configúrela de nuevo. Consulte [Proteger el kiosco con un PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## El kiosco muestra el servicio, la iglesia o la marca equivocados

- **Servicio equivocado**: abra la [Configuración de administrador](./admin-settings.md) y toque **Cambiar servicio**.
- **Iglesia equivocada**: toque **Cerrar sesión** en la Configuración de administrador, inicie sesión y elija la iglesia correcta.
- **Logotipo o colores antiguos**: toque **Cambiar servicio** o reinicie la aplicación para que el kiosco vuelva a cargar el tema. Consulte [Cuándo entran en vigor los cambios de apariencia](./kiosk-display.md#when-appearance-changes-take-effect).

## Obtener ayuda

Escriba a [support@churchapps.org](mailto:support@churchapps.org) con el **número de versión** de la aplicación (se muestra en la parte inferior de la pantalla de inicio de sesión y de la pantalla de Configuración de administrador), el modelo de la tableta, el modelo de la impresora y una copia del registro de **Diagnóstico** si el problema involucra la impresión.

## Artículos relacionados

- [Configuración de la impresora](./printer-setup.md)
- [Configuración de administrador y PIN del kiosco](./admin-settings.md)
- [Completar el registro de entrada](../check-in/completing-checkin.md)
- [Seguridad en el registro de entrada](../../b1-admin/attendance/checkin-safety.md)

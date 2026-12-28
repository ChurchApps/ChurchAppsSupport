---
title: "Descripción general de B1 Church Checkin"
description: "Configura la app del quiosco de B1 Church Checkin en tabletas iPad o Android para que las familias se registren solas, asignen a los niños a grupos e impriman etiquetas y comprobantes de recogida."
---

# Descripción general de B1 Church Checkin

<div class="article-intro">

B1 Church Checkin es una aplicación de quiosco de autoservicio para iPad y tabletas Android. Permite que los miembros busquen a su familia, asignen a los niños a grupos o clases e impriman etiquetas con nombre y comprobantes de recogida para padres, todo sin necesidad de un voluntario en el mostrador. Si pone una tableta en modo **Registro asistido**, también se encarga del registro de salida, la verificación de recogida y la reimpresión de etiquetas, o use el modo **Solo salida** para un mostrador solo de recogidas. El personal supervisa los salones, avisa a los padres y envía difusiones de emergencia desde [Registro en vivo](../b1-admin/attendance/live-check-in.md) en B1 Admin.

</div>

## Video de recorrido

<YouTube id="fNZsJi9F-jc" title="Recorrido por B1 Check-In" next="Configuración de servicios y asistencia en B1" nextUrl="/docs/b1-admin/attendance/setup" />

## Cómo funciona

Coloque un iPad o una tableta Android en el vestíbulo o en el área de bienvenida. Los miembros se acercan, buscan a su hogar por número de teléfono o apellido, revisan a su familia, eligen a qué grupos debe asistir cada persona y tocan **Registrar entrada**. La aplicación imprime automáticamente las etiquetas con nombre y los comprobantes de recogida, y luego se reinicia para la siguiente familia.

## Funciones principales

- **Búsqueda de miembros por autoservicio**: busque por número de teléfono o apellido para encontrar a su hogar rápidamente; los resultados aparecen mientras escribe.
- **Registro de entrada por escaneo del teléfono**: las familias que se registraron en su teléfono muestran su código QR y el quiosco imprime sus etiquetas. Una estación puede configurarse para empezar en el escáner.
- **Anuncio de registro de entrada**: muestre a las familias un mensaje de la iglesia antes de que elijan a quién registrar.
- **Revisión del hogar**: vea de un vistazo a todos los miembros de la familia con sus fotos, notas de alergias y asignaciones de grupo actuales.
- **Asignación de grupos**: asigne a cada miembro de la familia a la clase o grupo correcto para el horario de servicio seleccionado, con orientación de edad y grado y advertencias de salas cerradas.
- **Registro de invitados**: agregue a un invitado a su hogar en el momento, con nombre y apellido y un correo electrónico opcional.
- **Registro de invitados por código QR**: muestre un código QR que los visitantes pueden escanear para [registrarse por sí mismos](../b1-church/checkin/guest-registration.md) en su teléfono antes de registrar su entrada, o permita que toquen **Regístrese aquí** para llenar el mismo formulario en el quiosco.
- **Impresión de etiquetas**: imprima etiquetas con nombre para los niños y comprobantes de recogida para padres con códigos de seguridad únicos, con el diseño predeterminado o con etiquetas diseñadas en B1 Admin.
- **Límites de seguridad de las salas**: la capacidad, las proporciones de voluntarios y las ventanas de registro configuradas en B1 Admin se aplican en el momento del registro.
- **Hitos de asistencia**: el confeti celebra la 5.ª, 10.ª, 15.ª... semana seguida de una persona.
- **Registro de salida y seguridad infantil** -- las estaciones de Registro asistido y Solo salida verifican el código de seguridad o buscan una familia por nombre, muestran a las personas de confianza y a las no autorizadas para recoger, confirman cada recogida y reimprimen etiquetas. Los registros sin terminar se borran solos después de dos minutos sin tocar.
- **Estaciones administradas** -- registre una tableta para que funcione con su propio inicio de sesión de dispositivo limitado en lugar de una cuenta del personal, y administre su modo desde B1 Admin. Consulte [Registrar una estación administrada](./getting-started/admin-settings.md#registering-a-managed-station).
- **Compatibilidad con impresoras de red** -- Detecte impresoras de etiquetas Brother QL y Zebra en su Wi-Fi directamente desde la app, o introduzca una por dirección IP, y luego haga una impresión de prueba. Otras impresoras de etiquetas de red que entienden ZPL o TSPL, y las impresoras de recibos ESC/POS, también funcionan por dirección IP.
- **PIN del quiosco**: proteja la Configuración de administrador oculta con un PIN de 4 a 6 dígitos.
- **Inicio de sesión automático**: después del primer inicio de sesión, la aplicación recuerda su inicio de sesión y va directamente a la pantalla de servicios en los siguientes inicios.
- **Compatibilidad con varias iglesias**: si su cuenta está vinculada a más de una iglesia, puede elegir en cuál registrar entradas.
- **Identidad visual de la iglesia y pantalla de reposo**: la aplicación muestra el logotipo y los colores de su iglesia, una imagen de fondo opcional, y un protector de pantalla con presentación de diapositivas cuando el quiosco está inactivo.
- **Dieciséis idiomas** -- El quiosco sigue la configuración de idioma de la tableta.

## Secciones de la documentación

- **[Primeros pasos](./getting-started/index.md)**: instalar la aplicación, iniciar sesión, configurar su impresora, la configuración de administrador, las opciones de pantalla y la solución de problemas.
  - [Iniciar sesión](./getting-started/logging-in.md)
  - [Configuración de la impresora](./getting-started/printer-setup.md)
  - [Configuración de administrador y PIN del quiosco](./getting-started/admin-settings.md)
  - [Pantalla del quiosco, pantalla de reposo e idioma](./getting-started/kiosk-display.md)
  - [Solución de problemas y funcionamiento sin conexión](./getting-started/troubleshooting.md)
- **[Flujo de registro de entrada](./check-in/index.md)**: el flujo completo de registro de entrada, desde seleccionar un servicio hasta imprimir etiquetas y registrar la salida.
  - [Seleccionar un servicio](./check-in/selecting-service.md)
  - [Buscar miembros](./check-in/looking-up-members.md)
  - [Escanear un código de registro de entrada del teléfono](./check-in/scanning-codes.md)
  - [Revisar su hogar](./check-in/household-review.md)
  - [Asignar grupos](./check-in/group-assignment.md)
  - [Agregar invitados](./check-in/adding-guests.md)
  - [Completar el registro de entrada](./check-in/completing-checkin.md)
  - [Registro de salida y seguridad infantil](./check-in/checking-out.md)

:::tip
B1 Church Checkin funciona mejor en una tableta de 10 pulgadas (iPad o Android) montada en vertical, donde las familias puedan alcanzarla fácilmente; la aplicación funciona en orientación vertical. Descargue la aplicación desde la [Apple App Store](https://apps.apple.com/us/app/b1-church-check-in/id6775081998), [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) o [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/).
:::

:::info
Antes de usar B1 Church Checkin, el administrador de su iglesia debe configurar los servicios, los horarios de servicio y los grupos en B1 Admin. Consulte la [guía de configuración de asistencia](../b1-admin/attendance/setup.md) para más detalles. La cuenta que inicia sesión en el quiosco necesita el permiso de asistencia **Checkin**; consulte [Cuentas de quiosco de registro de entrada](../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts).
:::

Para soporte, escriba a [support@churchapps.org](mailto:support@churchapps.org).

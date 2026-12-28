---
title: "Iniciar sesión en B1 Church Checkin"
sidebar_label: "Iniciar sesión"
description: "Inicie sesión en la aplicación de quiosco B1 Church Checkin con su cuenta de ChurchApps, introduzca un código de dos factores si es necesario, elija su iglesia y conozca el inicio de sesión automático en la tableta de registro."
---

# Iniciar sesión

<div class="article-intro">

Antes de que el quiosco pueda usarse para el registro, debe iniciar sesión con una cuenta de ChurchApps que tenga acceso a su iglesia. Esta página explica el proceso de inicio de sesión por primera vez, los códigos de dos factores, la selección de iglesia, el comportamiento del inicio de sesión automático y el enlace a la política de privacidad.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale B1 Church Checkin en su tableta iPad o Android (consulte [Primeros pasos](./index.md))
- Tenga a mano el correo electrónico y la contraseña de su cuenta de ChurchApps
- La cuenta necesita el permiso **Checkin** (o **Edit Attendance**) en su iglesia. Un administrador lo añade en B1 Admin en **Configuración > Roles**; consulte [Cuentas del quiosco de registro](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Primer inicio de sesión {#first-time-login}

1. Abra la aplicación B1 Church Checkin. Después de la pantalla de presentación, verá la tarjeta **Bienvenido de nuevo** de inicio de sesión con el logotipo de B1 Church Checkin.
2. Introduzca su **correo electrónico** en el campo **Email**.
3. Introduzca su **contraseña** en el campo **Password**. Toque el icono del ojo para mostrar u ocultar lo que escribió.
4. Toque **Login**.

La aplicación valida sus credenciales e inicia su sesión. Si un campo está vacío o el correo electrónico no es válido, el campo muestra un mensaje como **Por favor, introduzca su dirección de correo electrónico**. Si el correo electrónico o la contraseña son incorrectos, aparece un aviso **Error al iniciar sesión.** y la tarjeta se sacude.

### Códigos de dos factores {#two-factor-codes}

Si la cuenta tiene activado el [inicio de sesión en dos pasos](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), la tarjeta cambia a **Introduzca el código de 6 dígitos de su aplicación de autenticación, o uno de sus códigos de respaldo.** Escriba el código en el campo **Código o código de respaldo** y toque **Login** de nuevo. Un código incorrecto muestra **Ese código no funcionó. Por favor, inténtelo de nuevo.**; toque **Back** para volver a los campos de correo electrónico y contraseña.

Solo necesita el código en este primer inicio de sesión; después de eso, el quiosco se mantiene con la sesión iniciada.

:::info
Es el mismo correo electrónico y la misma contraseña que usa para B1 Admin o cualquier otro producto de ChurchApps. No necesita una cuenta aparte para el quiosco de registro, aunque muchas iglesias crean una cuenta de quiosco dedicada con solo el permiso **Checkin**.
:::

### Política de privacidad {#privacy-policy}

Debajo del botón **Login**, la tarjeta dice **Al iniciar sesión, confirmo que he leído la política de privacidad**. Toque **privacy policy** para abrir la política de privacidad de ChurchApps dentro de la aplicación; toque la flecha de regreso para volver a la pantalla de inicio de sesión. El número de versión de la aplicación aparece debajo de la tarjeta.

## Seleccionar su iglesia {#selecting-your-church}

Después de un inicio de sesión correcto, la pantalla **Select a Church** enumera las iglesias donde su cuenta tiene el permiso **Checkin** o **Edit Attendance**. Las iglesias donde solo tiene otros permisos no aparecen. Cada iglesia se muestra con su nombre y su logotipo (si se ha configurado en B1 Admin).

- Si su cuenta está vinculada a **solo una iglesia**, verá igualmente la pantalla de selección. Toque su iglesia para continuar.
- Si su cuenta está vinculada a **varias iglesias**, toque la iglesia que quiere que atienda este quiosco. Con más de ocho iglesias, aparece un cuadro **Search** encima de la lista para filtrar por nombre.
- Si **ninguna iglesia** cumple los requisitos, la pantalla muestra **No check-in access** -- *Su cuenta necesita el permiso Check-in para ejecutar este quiosco. Pida al administrador de su iglesia que lo añada a uno de sus roles.* Toque **Logout**, pida que se añada el permiso e inicie sesión de nuevo.

Una vez que selecciona una iglesia, la aplicación carga el logotipo y la configuración de apariencia de esa iglesia. Si esta tableta todavía no tiene PIN de kiosco, la pantalla **Establecer PIN de administrador** le pide que cree un PIN de 4 a 6 dígitos (consulte [Proteger el kiosco con un PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Después, la aplicación abre la [pantalla de servicios](../check-in/selecting-service.md). El logotipo de su iglesia aparece en el encabezado de todas las pantallas siguientes; consulte [Pantalla, reposo e idioma del kiosco](./kiosk-display.md).

Si la carga de la iglesia falla, aparece el mensaje **No se pudieron cargar los servicios.**; revise la conexión y toque la iglesia de nuevo.

## Inicio de sesión automático en visitas posteriores {#auto-login-on-return-visits}

Después del primer inicio de sesión correcto, la aplicación guarda en la tableta un token de inicio de sesión seguro y la iglesia seleccionada. No almacena su contraseña. En los siguientes inicios, la pantalla de presentación muestra su progreso -- **Buscando actualizaciones...**, **Iniciando sesión...**, **Cargando datos de la iglesia...** -- y luego:

- Le vuelve a iniciar sesión con el token guardado.
- Restaura la iglesia guardada y le lleva directamente a la **pantalla de servicios** (o primero a **Establecer PIN de administrador** si la tableta no tiene PIN).
- Vuelve a la pantalla de **selección de iglesia** si inició sesión antes pero nunca eligió una iglesia.
- Vuelve a la **pantalla de inicio de sesión** si el inicio de sesión guardado ya no es válido o la tableta no tiene conexión. Cuando vuelva la conexión, cerrar y reabrir la aplicación suele volver a iniciar sesión sin que tenga que escribir nada.

Una tableta [registrada como estación administrada](./admin-settings.md#registering-a-managed-station) inicia sesión con su registro de estación en lugar de una cuenta del personal. Si la estación se ha revocado en B1 Admin, la aplicación abre la pantalla de inicio de sesión; inicie sesión con una cuenta del personal y registre la tableta de nuevo si debe seguir funcionando como estación.

:::tip
Como el quiosco inicia sesión automáticamente, solo necesita introducir las credenciales una vez durante la configuración inicial. Después, basta con encender la tableta y estará lista para usarse.
:::

## Uso de su propio servidor B1 {#using-your-own-b1-server}

Omita esta sección a menos que su iglesia [administre su propio servidor B1](../../developer/deployment/docker.md). La app se conecta a los servidores estándar de ChurchApps a menos que lo cambie.

1. En la pantalla de inicio de sesión, toque **Server** debajo de la tarjeta de inicio de sesión. En una tableta que ya tiene sesión iniciada, abra [Admin Settings](./admin-settings.md) y toque **Server**.
2. Escriba su **Server address**, por ejemplo `https://church.example.org/api`. Debe ser una dirección `https://` con un certificado en el que confíe la tableta. Puede omitir `https://`; si escribe solo la dirección de su sitio, la app también la prueba con `/api` al final.
3. Toque **Connect**. La app comprueba que un servidor de B1 responda en esa dirección.
4. Si la tableta tenía sesión iniciada o todavía tiene un PIN, una ventana **Change servers?** advierte *This station will sign out and clear its PIN and waiting lists.* Toque **Change server** para continuar.
5. Inicie sesión con una cuenta de su propio servidor.

La dirección en uso se muestra junto a **Server** en la pantalla de inicio de sesión. Para volver atrás, abra la misma pantalla y toque **Use the standard server**.

| Mensaje | Qué hacer |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | La dirección no es válida o empieza con `http://`. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | Nada respondió. Revise la dirección, el servidor y la conexión Wi-Fi de la tableta. |
| **That address answered, but it isn't a B1 server.** | Respondió un sitio web, pero no la API de B1. Incluya la ruta de la API, normalmente `/api`. |

:::info
- La [sección de registro de invitados con código QR](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) no se muestra en una tableta que usa su propia dirección de servidor, porque la app no conoce la dirección de su sitio de miembros. Los voluntarios aún pueden [agregar invitados](../check-in/adding-guests.md) en el quiosco.
- Si no ve **Server**, actualice B1 Church Checkin desde la tienda de aplicaciones.
:::

## Configuración de administrador {#admin-settings}

La Configuración de administrador está oculta detrás del logotipo del encabezado: toque el **logotipo de la iglesia siete veces** seguidas e introduzca el PIN del kiosco si hay uno configurado. Desde ahí puede elegir el modo de estación (Autoregistro, Registro asistido o Solo salida), cambiar el servicio o la impresora, ejecutar el diagnóstico de la estación, cambiar el PIN, elegir la cámara del escáner, iniciar en el escáner, registrar la tableta como estación administrada, cambiar el servidor o cerrar sesión. Consulte [Configuración de administrador y PIN del kiosco](./admin-settings.md) para ver todas las opciones.

:::warning
Cerrar sesión borra el inicio de sesión guardado, la selección de iglesia y el PIN del quiosco. Tendrá que volver a introducir su correo electrónico y su contraseña para usar el quiosco de nuevo. Cierre sesión solo cuando necesite cambiar de cuenta o reconfigurar el quiosco.
:::

## Próximos pasos {#next-steps}

Una vez iniciada la sesión, [configure una impresora](./printer-setup.md), [establezca un PIN del quiosco](./admin-settings.md#protecting-the-kiosk-with-a-pin) o vaya directamente al [flujo de trabajo de registro](../check-in/index.md).

## Artículos relacionados {#related-articles}

- [Configuración de administrador y PIN del quiosco](./admin-settings.md)
- [Cuentas del quiosco de registro](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Solución de problemas y funcionamiento sin conexión](./troubleshooting.md)

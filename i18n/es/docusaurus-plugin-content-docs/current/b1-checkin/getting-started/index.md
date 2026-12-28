---
title: "Primeros pasos con B1 Checkin"
sidebar_label: "Primeros pasos"
description: "Configura la app del quiosco de B1 Check-In en una tableta iPad o Android: instálala, inicia sesión, elige tu iglesia, conecta una impresora de etiquetas y bloquea la configuración de administrador."
---

# Primeros pasos con B1 Church Checkin

<div class="article-intro">

Configurar B1 Church Checkin solo lleva unos minutos. Esta sección te guía para instalar la aplicación en una tableta iPad o Android, iniciar sesión con tu cuenta de ChurchApps, configurar opcionalmente una impresora de etiquetas de red y proteger la configuración de administrador del quiosco con un PIN.

</div>

## Lo que necesitas {#what-you-need}

- **Una tableta iPad o Android** -- Una tableta de 10 pulgadas funciona mejor para la experiencia de quiosco. La aplicación se ejecuta en orientación vertical.
- **Una cuenta de ChurchApps con acceso al registro** -- El correo electrónico y la contraseña que usas en B1 Admin u otros productos de ChurchApps, con el permiso **Registro** en tu iglesia (consulta [Cuentas de quiosco de registro](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)).
- **Wi-Fi** -- El quiosco necesita conexión a Internet para cada registro; consulta [Solución de problemas y funcionamiento sin conexión](./troubleshooting.md).
- **Una impresora de etiquetas de red** (opcional) -- Una impresora Brother QL, Zebra u otra [impresora de etiquetas compatible](./printer-setup.md#supported-printers-and-labels) en la misma red Wi-Fi, para imprimir etiquetas con nombres y comprobantes de recogida para padres. La aplicación puede buscar en su red local para encontrar los modelos Brother QL y Zebra.

## Instalación {#installation}

1. Abre la tienda de aplicaciones de tu tableta: la [App Store de Apple](https://apps.apple.com/us/app/b1-church-check-in/id6775081998) en iPad, [Google Play Store](https://play.google.com/store/apps/details?id=church.b1.checkin) en Android, o la [Amazon App Store](https://www.amazon.com/Live-Church-Solutions-B1-Check-In/dp/B0FW5HKRB5/) en una tableta Fire.
2. Busca **B1 Church Check-In**.
3. Toca **Instalar** (o **Obtener**) y espera a que termine la descarga.
4. Abre la aplicación. Verás una pantalla de inicio mientras se inicializa y busca actualizaciones.

## Configuración inicial {#first-time-setup}

Cuando abras la aplicación por primera vez, seguirás estos pasos:

1. **[Inicia sesión](./logging-in.md)** -- Introduce tu correo electrónico y contraseña (y un código de dos factores si tu cuenta lo usa).
2. **[Selecciona tu iglesia](./logging-in.md#selecting-your-church)** -- Elige qué iglesia debe atender este quiosco.
3. **[Establece un PIN del kiosco](./admin-settings.md#protecting-the-kiosk-with-a-pin)** -- La aplicación pide un PIN de 4 a 6 dígitos que bloquea la Configuración de administrador para que las familias no puedan cambiar la configuración del kiosco.
4. **[Configura una impresora](./printer-setup.md)** -- Abre la Configuración de administrador oculta, elige una impresora de red y haz una impresión de prueba. Omite este paso si no necesitas etiquetas.
5. **Elige el modo de estación** -- Deja el kiosco en **Autoregistro**, o cámbialo a [Registro asistido o Solo salida](./admin-settings.md#self-service-and-manned-stations) para un mostrador atendido por voluntarios. Opcionalmente, [regístralo como estación administrada](./admin-settings.md#registering-a-managed-station) para que deje de usar una cuenta del personal.
6. **[Ejecuta el diagnóstico de la estación](./admin-settings.md#station-diagnostics)** -- Comprueba la conexión, la cámara y la impresora antes del primer servicio.

Después del primer inicio de sesión, la aplicación guarda tu inicio de sesión y la selección de iglesia. En los siguientes inicios, pasará directamente a la pantalla de servicios automáticamente.

:::info
La aplicación busca actualizaciones por aire (OTA) cada vez que se inicia. Si hay una actualización disponible, se descarga y aplica automáticamente antes de que llegues a la pantalla de inicio de sesión o de servicios.
:::

:::tip
Asegúrate de que el administrador de tu iglesia haya configurado los servicios, los horarios de servicio y los grupos en B1 Admin antes de configurar el quiosco. Consulta la [guía de configuración de asistencia](../../b1-admin/attendance/setup.md) para más detalles.
:::

## En esta sección {#in-this-section}

- [Iniciar sesión](./logging-in.md) -- Inicio de sesión, códigos de dos factores, selección de iglesia, inicio automático y política de privacidad.
- [Configuración de la impresora](./printer-setup.md) -- Cómo encontrar, seleccionar y probar tu impresora de etiquetas, y leer el registro de diagnóstico de la impresora.
- [Configuración de administrador y PIN del kiosco](./admin-settings.md) -- El menú de administración oculto, el PIN del kiosco, los modos de estación, las estaciones administradas, los diagnósticos y cerrar sesión.
- [Pantalla, reposo e idioma del quiosco](./kiosk-display.md) -- La marca, el protector de pantalla y la configuración de idioma que respeta el quiosco.
- [Solución de problemas y funcionamiento sin conexión](./troubleshooting.md) -- Qué significa cada mensaje y qué hace el quiosco sin conexión.

## Próximos pasos {#next-steps}

Una vez configurado el quiosco, aprende el proceso completo en el [Flujo de registro](../check-in/index.md).

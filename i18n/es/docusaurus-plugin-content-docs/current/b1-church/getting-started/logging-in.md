---
title: "Iniciar sesión en B1.church y el portal de miembros"
sidebar_label: "Iniciar sesión"
description: "Inicia sesión en tu portal de miembros de B1.church con contraseña, inicio de sesión único o un código enviado por correo electrónico, usa códigos de dos factores, restablece una contraseña olvidada y cierra sesión."
---

# Iniciar sesión

<div class="article-intro">

Iniciar sesión en B1.church te da acceso al portal de miembros, donde puedes ver lo que tienes próximo, administrar grupos, dar en línea y usar todas las herramientas que tu iglesia ha configurado. Este artículo explica cómo iniciar sesión (con contraseña, inicio de sesión único o un código por correo electrónico), navegar por tu menú de usuario y cerrar sesión.

</div>

## Video de capacitación {#training-video}

<YouTube id="Y5dVC9D6cLs" title="Iniciar sesión e instalar la aplicación de B1.church" next="Actualizar tu perfil y tus notificaciones" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesitas una cuenta de ChurchApps. Consulta [Primeros pasos](./index.md) para crear una.
- Necesitas la dirección de B1.church de tu iglesia (por ejemplo, `https://yourchurchname.b1.church`).

</div>

## Cómo iniciar sesión {#how-to-log-in}

1. Ve a la dirección de B1.church de tu iglesia (por ejemplo, `https://yourchurchname.b1.church`).
2. Haz clic en el botón **Iniciar sesión** en la esquina superior derecha del encabezado. Si tu iglesia no activó el botón **Iniciar sesión** en su sitio web, ve a `https://yourchurchname.b1.church/login` en su lugar.
3. Ingresa tu **correo electrónico** y **contraseña**, o haz clic en **Continuar con Google** o **Continuar con Microsoft** cuando se ofrezca el inicio de sesión único. Si prefieres no usar contraseña, haz clic en **Envíame un código** (consulta [Iniciar sesión con un código por correo electrónico](#signing-in-with-an-emailed-code)).
4. Haz clic en **Iniciar sesión**.

Si activaste la [verificación en dos pasos](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), la siguiente pantalla pedirá un código. Ingresa el código de 6 dígitos de tu aplicación de autenticación, o uno de tus códigos de respaldo, y haz clic en **Verificar código**. El portal de miembros pide el código de la misma manera, en una pantalla **Verificación en dos pasos** con un botón **Verificar código** (y **Volver a iniciar sesión** si necesitas empezar de nuevo).

Después de iniciar sesión, volverás a la página en la que estabas antes de hacer clic en iniciar sesión. Si llegaste directamente a una página del portal de miembros sin haber iniciado sesión, se te devolverá automáticamente a esa página después de iniciar sesión.

## Iniciar sesión desde el portal de miembros {#signing-in-from-the-member-portal}

El portal de miembros (`/mobile`) tiene su propia pantalla de inicio de sesión. Toca **Iniciar sesión** en Inicio, en la página **Más** o en cualquier pantalla que requiera una cuenta, ingresa tu correo electrónico y contraseña (el icono del ojo muestra u oculta lo que escribiste), y toca **Iniciar sesión**. Desde ahí también puedes tocar **Envíame un código** para iniciar sesión sin tu contraseña, **¿Olvidaste tu contraseña?** para restablecerla, o **Crear una cuenta** si todavía no tienes una. El inicio de sesión con Google y Microsoft solo se ofrece en la página de inicio de sesión del sitio web. Cada vez que una pantalla pida un código de 6 dígitos, se envía sola en cuanto escribes o pegas los seis dígitos.

Si intentas una contraseña con un correo que no tiene cuenta, el portal dice "No encontramos una cuenta con ese correo electrónico. ¿Quieres crear una?" con un botón **Registrarse** que abre el registro con tu correo ya escrito. Al registrarte, el portal verifica tu correo en cuanto sales del campo: si tu iglesia ya te tiene registrado, tu nombre se completa y dice "Encontramos tu registro en" tu iglesia -- "Completa el registro para vincular tu cuenta." Si ya existe una cuenta, dice "Ya existe una cuenta con este correo electrónico. Inicia sesión en su lugar."

## Iniciar sesión con un código por correo electrónico {#signing-in-with-an-emailed-code}

Si no recuerdas tu contraseña, o simplemente no quieres escribirla, puedes iniciar sesión con un código de un solo uso enviado a tu correo electrónico. Esto funciona en la página de inicio de sesión del sitio web de tu iglesia, en el portal de miembros y en la página de inicio de sesión de B1 Admin.

1. En la pantalla de inicio de sesión, haz clic en **Envíame un código**.
2. Ingresa el correo electrónico de tu cuenta de ChurchApps y haz clic en **Enviar código** (**Enviar código** en el portal de miembros).
3. Revisa tu correo para encontrar un **código de 6 dígitos** e ingrésalo.
4. Haz clic en **Iniciar sesión** (**Verificar código** en el portal de miembros). Ya habrás iniciado sesión.

Si el código no llega, puedes solicitar otro con **Reenviar código** después de 30 segundos. Para volver a tu contraseña, haz clic en **Iniciar sesión con contraseña** (**Volver a iniciar sesión** en el portal de miembros). Si tienes activada la [verificación en dos pasos](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), después igual debes ingresar el código de tu aplicación de autenticación.

:::info
El código funciona una sola vez y vence a los 10 minutos; después de cinco intentos incorrectos necesitas solicitar uno nuevo. Si el código es incorrecto o venció, verás un mensaje que lo indica. Los códigos enviados por correo solo inician sesión en una cuenta existente; si todavía no tienes una, [crea una cuenta](./index.md) primero. Por tu seguridad, la pantalla nunca indica si un correo electrónico tiene una cuenta, así que si no llega ningún código, revisa tu carpeta de spam y la dirección que escribiste.
:::

## Mantener la sesión iniciada {#staying-signed-in}

Permaneces con la sesión iniciada en el mismo navegador o aplicación instalada hasta que cierres sesión, incluso si no la usas durante un tiempo; tu sesión se mantiene durante unos 30 días de inactividad. Al iniciar sesión una vez, también permaneces conectado cuando pasas del sitio web de tu iglesia al portal de miembros (`/mobile`), así que no tienes que volver a iniciar sesión en cada lugar.

## Acceder al portal de miembros {#accessing-the-member-portal}

Una vez que hayas iniciado sesión, puedes acceder al portal de miembros haciendo clic en tu **nombre** en la esquina superior derecha de la página y seleccionando **Portal de miembros** en el menú. El portal de miembros es donde viven todas tus herramientas personales de la iglesia, incluidos tu [panel de inicio](./navigating.md), tu [página Yo](./me-page.md), los [grupos](../groups/index.md), las [donaciones](../giving/index.md) y más.

## Tu menú de usuario {#your-user-menu}

Después de iniciar sesión, tu nombre aparece como una etiqueta en la esquina superior derecha. Haz clic en ella para abrir un menú con las siguientes opciones:

- **Portal de miembros** -- Ve a tu panel personal del portal de miembros.
- **Editar perfil** -- Abre dos opciones más: **Editar cuenta** (tu correo de inicio de sesión, contraseña y configuración de dos factores, en B1 Admin) y **Editar perfil de iglesia** (tu perfil en el [directorio](../community/member-directory.md) del portal de miembros).
- **Cerrar sesión** -- Cierra tu sesión.

## Acceso de administrador {#admin-access}

Si eres administrador de la iglesia y tienes los permisos adecuados, también verás la opción **Portal de administración** en tu menú de usuario. Al hacer clic, se abre B1 Admin, donde puedes administrar la configuración, las personas, los grupos y el contenido de tu iglesia.

## Olvidé mi contraseña {#forgot-your-password}

Si no recuerdas tu contraseña:

1. Haz clic en **Olvidé mi contraseña** en la página de inicio de sesión (en el portal de miembros, toca **¿Olvidaste tu contraseña?**).
2. Ingresa el correo electrónico asociado a tu cuenta de ChurchApps y haz clic en **Restablecer** (**Enviar código** en el portal de miembros).
3. Revisa tu correo para encontrar un mensaje con un **código de verificación de 6 dígitos**. El código es válido durante 15 minutos.
4. Ingresa el código y haz clic en **Verificar código**. Si no llegó, puedes tocar **Reenviar código** después de 30 segundos.
5. Elige una nueva contraseña (de al menos 8 caracteres), ingrésala una segunda vez para confirmarla y haz clic en **Iniciar sesión** (**Guardar e iniciar sesión** en el portal de miembros). Quedarás con la sesión iniciada con tu nueva contraseña.

:::tip
Si el código no llega en un par de minutos, revisa tu carpeta de spam. Después de cinco intentos incorrectos, el código se bloquea; si eso ocurre, solicita uno nuevo desde la página de Olvidé mi contraseña.
:::

## Cerrar sesión {#logging-out}

Para cerrar sesión, haz clic en tu **nombre** en la esquina superior derecha y selecciona **Cerrar sesión**. Se cerrará tu sesión y volverás al sitio público.

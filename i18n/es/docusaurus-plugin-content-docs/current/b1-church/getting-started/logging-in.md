---
title: "Iniciar sesión en B1.church y en el portal de miembros"
sidebar_label: "Iniciar sesión"
description: "Inicie sesión en su portal de miembros de B1.church con contraseña, inicio de sesión único o un código por correo electrónico, use códigos de dos factores, restablezca una contraseña olvidada y cierre sesión."
---

# Iniciar sesión

<div class="article-intro">

Iniciar sesión en B1.church le da acceso al portal de miembros, donde puede ver lo que se viene para usted, gestionar grupos, dar en línea y usar todas las herramientas que su iglesia ha configurado. Este artículo explica cómo iniciar sesión (con contraseña, inicio de sesión único o un código enviado por correo electrónico), navegar por su menú de usuario y cerrar sesión.

</div>

## Video de capacitación

<YouTube id="Y5dVC9D6cLs" title="Logging In and Installing the B1.church App" next="Updating Your Profile and Notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita una cuenta de ChurchApps. Vea [Primeros pasos](./index.md) para crear una.
- Necesita la URL de B1.church de su iglesia (por ejemplo, `https://yourchurchname.b1.church`).

</div>

## Cómo iniciar sesión

1. Vaya a la URL de B1.church de su iglesia (por ejemplo, `https://yourchurchname.b1.church`).
2. Haga clic en el botón **Iniciar sesión** en la esquina superior derecha del encabezado. Si su iglesia no ha activado el botón **Iniciar sesión** para su sitio web, vaya en su lugar a `https://yourchurchname.b1.church/login`.
3. Ingrese su **correo electrónico** y **contraseña**, o haga clic en **Continuar con Google** o **Continuar con Microsoft** cuando se ofrezca el inicio de sesión único. Si prefiere no usar una contraseña, haga clic en **Enviarme un código por correo** (vea [Iniciar sesión con un código enviado por correo](#signing-in-with-an-emailed-code)).
4. Haga clic en **Iniciar sesión**.

Si ha activado el [inicio de sesión de dos factores](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), la siguiente pantalla pide un código. Ingrese el código de 6 dígitos de su aplicación de autenticación, o uno de sus códigos de respaldo, y haga clic en **Verificar código**. El portal de miembros pide el código de la misma forma, en una pantalla de **Inicio de sesión de dos factores** con un botón **Verificar código** (y **Volver al inicio de sesión** si necesita empezar de nuevo).

Después de iniciar sesión, volverá a la página en la que estaba antes de hacer clic en iniciar sesión. Si fue directamente a una página del portal de miembros sin haber iniciado sesión, regresará automáticamente a esa página después de iniciar sesión.

## Iniciar sesión desde el portal de miembros

El portal de miembros (`/mobile`) tiene su propia pantalla de inicio de sesión. Toque **Iniciar sesión** en Inicio, en la página **Más** o en cualquier pantalla que requiera una cuenta, ingrese su correo electrónico y contraseña (el icono del ojo muestra u oculta lo que escribió) y toque **Iniciar sesión**. Desde ahí también puede tocar **Enviarme un código por correo** para iniciar sesión sin su contraseña, **¿Olvidó la contraseña?** para restablecerla, o **Crear una cuenta** si todavía no tiene una. El inicio de sesión con Google y Microsoft solo se ofrece en la página de inicio de sesión del sitio web. En cualquier pantalla que pida un código de 6 dígitos, se envía automáticamente en cuanto escribe o pega los seis dígitos.

Si intenta con una contraseña, pide un código de inicio de sesión, o pide un código para restablecer la contraseña con un correo que no tiene cuenta, el portal dice "No encontramos una cuenta con ese correo. ¿Quiere crear una?" con un botón **Registrarse** que abre el registro con su correo ya escrito. Al registrarse, el portal verifica su correo en cuanto sale del campo: si su iglesia ya tiene sus datos, su nombre se completa y aparece "Encontramos su registro en" su iglesia -- "Complete el registro para vincular su cuenta." Si ya existe una cuenta, dice "Ya existe una cuenta con este correo. Por favor, inicie sesión."

## Iniciar sesión con un código enviado por correo {#signing-in-with-an-emailed-code}

Si no recuerda su contraseña, o simplemente no quiere escribirla, puede iniciar sesión con un código de un solo uso enviado a su correo electrónico. Esto funciona en la página de inicio de sesión del sitio web de su iglesia, en el portal de miembros y en la página de inicio de sesión de B1 Admin.

1. En la pantalla de inicio de sesión, haga clic en **Enviarme un código por correo**.
2. Ingrese el correo electrónico de su cuenta de ChurchApps y haga clic en **Enviar código** (**Enviar código** en el portal de miembros).
3. Revise su correo para encontrar un **código de 6 dígitos** e ingréselo.
4. Haga clic en **Iniciar sesión** (**Verificar código** en el portal de miembros). Ya ha iniciado sesión.

Si el código no llega, puede pedir otro con **Reenviar código** después de 30 segundos. Para volver a su contraseña, haga clic en **Iniciar sesión con contraseña** (**Volver al inicio de sesión** en el portal de miembros). Si tiene activado el [inicio de sesión de dos factores](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), después debe ingresar el código de su aplicación de autenticación.

:::info
El código funciona una sola vez y caduca después de 10 minutos; después de cinco intentos incorrectos, debe pedir uno nuevo. Los códigos enviados por correo solo inician sesión en una cuenta existente. Si el correo que ingresa no tiene cuenta, no se envía ningún código y la pantalla dice "No se encontró una cuenta con ese correo. Regístrese para continuar." (en el portal de miembros, verá el aviso de **Registrarse** descrito arriba). [Cree una cuenta](./index.md) primero, o revise la dirección que escribió. Si no llega ningún código para una dirección que sí tiene cuenta, revise su carpeta de spam.
:::

## Mantenerse con la sesión iniciada

Permanece con la sesión iniciada en el mismo navegador o aplicación instalada hasta que cierre sesión, incluso si no la visita durante un tiempo -- su sesión se mantiene hasta unos 30 días de inactividad. Iniciar sesión una vez también le mantiene con la sesión iniciada cuando pasa del sitio web de su iglesia al portal de miembros (`/mobile`), así que no tiene que volver a iniciar sesión en cada lugar.

## Acceder al portal de miembros

Una vez que haya iniciado sesión, puede acceder al portal de miembros haciendo clic en su **nombre** en la esquina superior derecha de la página y seleccionando **Portal de miembros** en el menú. El portal de miembros es donde viven todas sus herramientas personales de la iglesia, incluido su [panel de Inicio](./navigating.md), la [página Yo](./me-page.md), los [grupos](../groups/index.md), las [donaciones](../giving/index.md), y más.

## Su menú de usuario

Después de iniciar sesión, su nombre aparece como una etiqueta en la esquina superior derecha. Haga clic en ella para abrir un menú con las siguientes opciones:

- **Portal de miembros** -- Vaya a su panel personal del portal de miembros.
- **Editar perfil** -- Abre dos opciones más: **Editar cuenta** (su correo de inicio de sesión, contraseña y configuración de dos factores, en B1 Admin) y **Editar perfil de iglesia** (su perfil en el [directorio](../community/member-directory.md) del portal de miembros).
- **Cerrar sesión** -- Cierre su sesión.

## Acceso de administrador

Si es administrador de la iglesia con los permisos adecuados, también verá una opción **Portal de administración** en su menú de usuario. Al hacer clic en ella, se abre B1 Admin, donde puede gestionar la configuración, las personas, los grupos y el contenido de su iglesia.

## ¿Olvidó su contraseña?

Si no puede recordar su contraseña:

1. Haga clic en **¿Olvidó la contraseña?** en la página de inicio de sesión (en el portal de miembros, toque **¿Olvidó la contraseña?**).
2. Ingrese el correo electrónico asociado a su cuenta de ChurchApps y haga clic en **Restablecer** (**Enviar código** en el portal de miembros).
3. Revise su correo para encontrar un mensaje con un **código de verificación de 6 dígitos**. El código es válido durante 15 minutos.
4. Ingrese el código y haga clic en **Verificar código**. Si no llega, puede tocar **Reenviar código** después de 30 segundos.
5. Elija una nueva contraseña (de al menos 8 caracteres), ingrésela una segunda vez para confirmar y haga clic en **Iniciar sesión** (**Guardar e iniciar sesión** en el portal de miembros). Habrá iniciado sesión con su nueva contraseña.

:::tip
Si el correo no tiene cuenta, no se envía ningún código y la pantalla lo indica. Si el código no llega en un par de minutos, revise su carpeta de spam. Después de cinco intentos incorrectos, el código queda bloqueado -- solicite uno nuevo desde la página de Olvidé mi contraseña si eso ocurre.
:::

## Cerrar sesión

Para cerrar sesión, haga clic en su **nombre** en la esquina superior derecha y seleccione **Cerrar sesión**. Se cerrará su sesión y volverá al sitio público.

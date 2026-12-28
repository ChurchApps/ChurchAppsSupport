---
title: "Configuración"
description: "Conozca la sección de Configuración de B1 Admin: información de la iglesia, marca, campus, campos personalizados, roles de usuario y la navegación de la aplicación B1.church."
---

# Configuración

<div class="article-intro">

La sección de Configuración es donde configura la cuenta, la marca y las opciones administrativas de su iglesia en B1 Admin. Desde aquí puede administrar todo, desde el nombre y el subdominio de su iglesia hasta los permisos de usuario y la configuración de la aplicación móvil.

</div>

## Qué encontrará aquí {#what-you-will-find-here}

El área de Configuración se organiza en las siguientes subsecciones:

1. **Configuración** -- Configure la información básica de su iglesia, el subdominio, la región (formato de fecha y teléfono), las donaciones, el proveedor de mensajes de texto, el almacenamiento de archivos y más. Consulte [Configuración de la iglesia](./church-settings.md) para más detalles. Para usar su propio nombre de dominio (por ejemplo, yourchurch.org), consulte [Dominio personalizado](./custom-domain.md).
2. **Campus** -- Agregue y administre varias ubicaciones físicas de su iglesia. Una vez creados, los campus aparecen en los perfiles de personas, en la configuración de asistencia y en el panel de Demografía. Se accede como una sección de la página principal de Configuración, no como un elemento de navegación independiente. Consulte [Campus](./campuses.md) para más detalles.
3. **Personalizaciones** -- Agregue campos personalizados a personas, grupos, fondos, donaciones y otros registros con un paquete de personalización en JSON, y elija dónde se muestra cada campo. También incluye la lista de **Títulos** y el **Modo seguro**. Reemplazó a la antigua sección **Campos personalizados**, y sus campos se trasladaron a un paquete por usted. Consulte [Personalizaciones](./customizations.md) y, para los campos de persona, [Campos personalizados](./custom-fields.md).
4. **Roles** -- Controle lo que cada miembro del personal y cada voluntario puede ver y cambiar. Consulte [Roles y permisos](./roles-permissions.md).
5. **Plantillas de correo** -- Guarde contenido de correo reutilizable para enviarlo manualmente o desde un flujo de trabajo. Consulte [Plantillas de correo](./email-templates.md) para más detalles.
6. **Registro de auditoría** y **Lotes** -- Revise los cambios realizados en su cuenta ([Registro de auditoría](../reports/audit-log.md)), y revise o deshaga en un plazo de 30 días las importaciones y las acciones masivas sobre personas ([Lotes](./batches.md)).
7. **Administración del servidor** -- Herramientas avanzadas de administración, visibles solo para los administradores del servidor de ChurchApps.

:::info
La configuración de **Aplicaciones móviles** y los **Formularios** ahora tienen sus propios elementos de navegación de primer nivel -- **Móvil** y **Formularios** (en **Personas**) -- en lugar de estar dentro de Configuración. Consulte [Configuración de la aplicación móvil](./mobile-app.md) y [Crear formularios](/docs/b1-admin/forms/creating-forms) para más detalles.
:::

## La página principal de Configuración {#the-main-settings-page}

Cuando abre por primera vez la página de Configuración, el panel de la izquierda muestra el **nombre de la iglesia**, el **subdominio** y la dirección, junto con un enlace **Importar/Exportar** que abre la herramienta para transferir datos entre sistemas.

Debajo, una lista de **Configuración** enlaza a cada sección: **Información de la iglesia**, **General**, **Región**, **Donaciones**, **Mensajes de texto**, **Almacenamiento de archivos**, **Proveedores de contenido** (sus [proveedores de contenido personalizados](../serving/scheduling-lessons.md#adding-a-custom-provider)), **Dominios**, **Promoción de grado**, **Registro de entrada**, **Inscripción de voluntarios**, **Privacidad de las donaciones**, **Campus**, **Personalizaciones** y **Desarrollador**. Cada elemento muestra un resumen de una línea de su configuración actual, y las secciones que todavía necesitan configurarse (como Donaciones, Mensajes de texto o Dominios) se marcan con un pequeño punto. **Donaciones** solo aparece para las personas que pueden editar la configuración de donaciones. En un teléfono, la lista está oculta; desplácese por la página para llegar a cada sección. Todas las secciones están en una sola página: haga clic en un nombre de la lista para desplazarse hasta él, o simplemente desplácese hacia abajo. Cada sección muestra su configuración actual; haga clic en **Editar** dentro de una sección para cambiarla.

La sección **Desarrollador** tiene tres pestañas: **Claves de API**, **Webhooks** y **Aplicaciones conectadas**. Consulte [Claves de API, webhooks y aplicaciones conectadas](../integrations/developer-settings.md) para el recorrido de administración, y [Claves de API](../../developer/api/api-keys.md), [Webhooks](../../developer/api/webhooks.md) y [Aplicaciones conectadas](../../developer/api/connected-apps.md) en la documentación para desarrolladores.

**Plantillas de correo**, **Registro de auditoría** y **Lotes** son páginas independientes; ábralas desde el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) en **Configuración**. Quien tenga el permiso **Ver roles y usuarios** pero no **Editar configuración de la iglesia** también ve **Configuración** en el menú Salto, pero para esa persona se abre directamente en **Roles**, y no aparecen las demás páginas de Configuración.

Empiece por la sección **Información de la iglesia** para editar el nombre, la dirección y los datos de contacto de su iglesia; consulte [Configuración de la iglesia](./church-settings.md). Para administrar los roles de usuario, abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) y elija **Configuración > Roles**; consulte [Roles y permisos](./roles-permissions.md).

:::tip
Empiece configurando el nombre y la marca de su iglesia en **Información de la iglesia**, y luego configure los [Roles](./roles-permissions.md) para invitar a los miembros de su equipo con el nivel de acceso adecuado.
:::

:::info
Para saber cómo se protegen sus datos, consulte [Seguridad de datos](./data-security.md).
:::

## Próximos pasos {#next-steps}

- [Configuración de la iglesia](./church-settings.md) -- Configure la información y la marca de su iglesia
- [WhatsApp Texting](./whatsapp.md) -- Envíe los mensajes de texto de su iglesia por WhatsApp
- [Campus](./campuses.md) -- Agregue ubicaciones para iglesias con varias sedes
- [Personalizaciones](./customizations.md) -- Agregue campos, tarjetas, botones y columnas a las pantallas de B1 Admin con un paquete en JSON
- [Roles y permisos](./roles-permissions.md) -- Configure los roles de usuario y el control de acceso
- [Plantillas de correo](./email-templates.md) -- Plantillas reutilizables de correo y de mensajes de texto
- [Lotes](./batches.md) -- Revise y deshaga importaciones masivas y acciones masivas sobre personas
- [Registro de auditoría](../reports/audit-log.md) -- Quién cambió qué, y cuándo
- [Configuración de la aplicación móvil](./mobile-app.md) -- Personalice las pestañas de navegación y los colores del tema de la PWA de B1.church
- [Notificaciones push](./mobile-app.md#push-notifications) -- Envíe o programe notificaciones push a los usuarios de su aplicación
- [Seguridad de datos](./data-security.md) -- Conozca cómo se protegen sus datos

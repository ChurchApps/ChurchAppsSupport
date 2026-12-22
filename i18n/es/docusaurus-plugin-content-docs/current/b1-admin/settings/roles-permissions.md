---
title: "Roles y permisos"
description: "Configure roles en B1 Admin para controlar lo que el personal y los voluntarios pueden ver y cambiar, desde donaciones y asistencia hasta personas y grupos."
---

# Roles y permisos

<div class="article-intro">

Los roles le permiten controlar a qué puede acceder cada usuario dentro de su cuenta de ChurchApps. Puede crear roles personalizados para el personal, los voluntarios y otros miembros del equipo, cada uno con su propio nivel de acceso para mantener seguros sus datos.

</div>

## Video de capacitación

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita acceso de Domain Admin o un rol con permiso para administrar roles
- Tenga una lista de los miembros del equipo y de las áreas a las que necesitan acceso
- Revise las categorías de permisos disponibles más abajo para planificar sus roles

</div>

## Acceder a los roles

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda) y expanda **Settings**.
2. Haga clic en **Roles**.
3. La página Roles muestra todos los roles definidos actualmente para su iglesia. La columna **Members** muestra cuántos usuarios hay en cada rol, y la fila **(Everyone)** muestra **All users**.

Las páginas de Roles necesitan el permiso **View Roles and Users**; cambiar cualquier cosa requiere **Edit Roles and Users** (ambos en la sección **People and Groups**). Quien tenga **View Roles and Users** pero no **Edit Church Settings** todavía ve **Settings** en el menú Jump, pero se abre directamente en esta página de Roles. El botón **Add role** y la fila **(Everyone)** aparecen solo para quienes pueden editar roles, y el enlace **Edit** en la fila de un rol también requiere permiso para ver personas.

## Crear un rol

Haga clic en **Add role** en la parte superior de la página Roles. El menú ofrece:

- **Add Custom Role**: abre un formulario **Edit Role** encima de la lista. Escriba un **Role Name** y haga clic en **Save**. El nuevo rol comienza sin permisos.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role** y **Add "Lessons Admin" Role**: roles prediseñados con un conjunto razonable de permisos ya marcados. B1 le pide confirmación y luego crea el rol. Puede cambiar sus permisos después, como con cualquier otro rol.

## Renombrar o eliminar un rol

Coloque el cursor sobre la fila de un rol y haga clic en **Edit**. En el formulario **Edit Role**, cambie el **Role Name** y haga clic en **Save**, o haga clic en **Delete** y confirme para eliminar el rol. El rol **Domain Admins** no se puede eliminar.

## Entender la página de un rol

Haga clic en el nombre de un rol para abrir su página. Tiene dos paneles:

- **Members** (izquierda): las personas en el rol, con su nombre y correo electrónico.
- **Edit Permissions** (derecha): los permisos que puede otorgar al rol.

La fila **(Everyone)** abre una página para los permisos que se aplican a todos los usuarios de su iglesia; no tiene lista de miembros.

## Agregar usuarios a un rol {#adding-users-to-a-role}

1. Abra el rol y haga clic en **Add** en el panel **Members**. Se abre un formulario **Add To** para ese rol.
2. Escriba un nombre o correo electrónico en el cuadro de búsqueda y haga clic en el botón de búsqueda.
3. Haga clic en el botón de agregar junto a la persona. Se agrega al rol de inmediato, y B1 le ofrece enviarle un correo de invitación para que pueda iniciar sesión.
4. Si la persona todavía no está en su iglesia, haga clic en **Create New User** debajo de los resultados de búsqueda, ingrese su **First Name**, **Last Name** y **Email**, y haga clic en **Save**.

Para cambiar el nombre o el correo electrónico de un miembro, haga clic en el icono de editar de su fila.

## Quitar usuarios de un rol

1. Abra el rol que contiene al usuario que desea quitar.
2. Busque a la persona en la lista **Members**.
3. Haga clic en el icono de eliminar de su fila y confirme.

Su iglesia siempre debe tener al menos un Domain Admin, así que el último miembro de **Domain Admins** no puede ser eliminado. B1 muestra "At least one Domain Admin is required. Add another Domain Admin before removing this one." El único Domain Admin tampoco puede salir de la iglesia ni eliminar su propia cuenta hasta que alguien más sea agregado a **Domain Admins**.

## Configurar permisos {#configuring-permissions}

Cada rol puede recibir acceso a áreas específicas de B1 Admin. En el panel **Edit Permissions**, los permisos se agrupan en secciones que puede expandir, como **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups** y **Tasks**. Escriba en el cuadro **Filter permissions** para mostrar solo los permisos que coinciden.

Marque o desmarque un permiso para otorgarlo o quitarlo al rol. Cada cambio se guarda de inmediato; no hay botón Save. Tenga en cuenta que **Edit Church Settings**, que abre la página Settings, está en la sección **Content**. Cada encabezado de sección muestra cuántos de sus permisos tiene el rol, como **2 of 5**, y el conteo se actualiza a medida que marca y desmarca casillas.

### Permisos de donaciones

La sección **Donations** tiene estos permisos:

- **View Donation Summaries**: ver la sección Donations, incluidas las páginas Summary, Batches, Funds, Campaigns y Giving Statements.
- **View Donations**: ver donaciones individuales, como las ofrendas dentro de un lote, y la página de [Failed Gifts](../donations/failed-gifts.md).
- **Edit Donations**: control total: agregar, editar y eliminar donaciones y lotes, [cerrar y reabrir lotes](../donations/batches.md#closing-and-reopening-a-batch), reintentar ofrendas fallidas y ejecutar [Import Missing Gifts](../donations/stripe-import.md).
- **Enter Donations**: agregar lotes, abrirlos, e ingresar, editar o eliminar donaciones, pero solo en lotes que todavía están abiertos. Las personas con solo este permiso no ven lotes cerrados, no pueden eliminar lotes, cerrarlos o reabrirlos, imprimir o exportar la lista de lotes, ni cambiar ofrendas que llegaron por donaciones en línea.
- **Edit Settings**: administrar la configuración de donaciones.

Quien tenga **Enter Donations** pero no **View Donation Summaries** solo ve la página **Batches** dentro de **Donations**, con los lotes abiertos. **Enter Donations** por sí solo basta para que un equipo de conteo abra un lote y vea las ofrendas que ingresó; no active **View Donations** para que no vean lotes cerrados ni el historial de donaciones de nadie. Consulte [Quién puede cambiar un lote](../donations/batches.md#who-can-change-a-batch) para más detalles, y [Quién puede ver qué](../donations/index.md#who-can-see-what) para cada página de Donations.

### Permisos de contenido

La sección **Content** cubre el sitio web, los sermones, los calendarios y las inscripciones:

- **Edit Content**: editar páginas del sitio web, bloques y apariencia, calendarios y eventos, la navegación del portal de miembros, y las notificaciones push. La mayoría de los Calendarios y páginas del sitio web necesitan este permiso.
- **Edit Services**: administrar los horarios de transmisión en vivo y la configuración de transmisión en Sermons. Es un permiso distinto del **Edit Services** de la sección **Attendance**, que controla la configuración de asistencia (campus, servicios y horarios de servicio); revise el encabezado de la sección al otorgarlo.
- **View Registrations** y **Edit Registrations**: leer la lista de inscritos de un evento, o también registrar pagos, reembolsos y cancelaciones. Consulte [Administrar inscripciones](../calendars/managing-registrations.md).
- **Resolve Calendar Conflicts & Approvals**: aprobar o rechazar solicitudes de salas, recursos y eventos en la página [Approvals](../calendars/approvals.md).
- **Edit Church Settings**: abre la página Settings, incluidos los campus, los [paquetes de personalización](./customizations.md) (campos personalizados) y los [Lotes](./batches.md).

### Dónde se explica el permiso de cada área

Varias secciones de este sitio enumeran exactamente qué botones desbloquea cada permiso:

- [La página del grupo: quién puede hacer qué](../groups/group-page.md#who-can-do-what)
- [Acceso y permisos de formularios](../forms/form-access.md)
- [Asistencia: quién ve qué](../attendance/index.md#who-sees-what)
- [Donaciones: quién puede ver qué](../donations/index.md#who-can-see-what)
- [Ministerios, equipos y tipos de planificación](../serving/ministries-and-teams.md) para Serving, y los niveles de ver/editar/administrar en [Workflows](../serving/workflows.md)

### Solo nombres de personas {#people-names-only}

La sección **People and Groups** incluye **View People Names Only**. Úselo para voluntarios que necesitan buscar personas por nombre (por ejemplo, para elegir a alguien en un cuadro de búsqueda) sin acceso al directorio completo. Con este permiso por sí solo, una persona:

- Puede buscar personas por nombre y ver la lista de personas agregadas recientemente, pero solo ve el nombre, la foto y el estado de membresía de cada persona.
- No puede buscar por correo electrónico, ver datos de contacto ni abrir el directorio de **People**.

Combine **View People Names Only** con **View Attendance** o **Edit Attendance** para voluntarios que toman asistencia en clase. **People** en su menú entonces abre **Groups**, donde pueden abrir la lista **All groups** y ver los nombres de los miembros de cada clase y sus sesiones. Con **Edit Attendance** también pueden [registrar asistencia](../attendance/recording-attendance.md) y agregar visitantes buscando sus nombres. Los nombres no son enlaces a registros de personas, y los grupos confidenciales permanecen ocultos a menos que el voluntario sea miembro.

B1 Admin oculta los enlaces y botones que requieren permisos que un rol no tiene. Por ejemplo, la lista **All groups** solo está disponible para quienes pueden editar grupos, ver miembros de grupos o ver personas, o para quienes tienen **View People Names Only** junto con **View Attendance** o **Edit Attendance** (los demás son enviados de vuelta al Dashboard); la configuración de asistencia solo aparece con **Edit Services**; el botón **Email** de un grupo solo aparece para quienes tienen **Edit Group Members** (el permiso necesario para enviar correos de grupo); imprimir la lista de un grupo necesita **View Group Members** o liderar ese grupo; y eliminar un evento del calendario requiere **Edit Content** (o retirar su propia solicitud pendiente).

### Cuentas de kiosco de registro de entrada {#check-in-kiosk-accounts}

La cuenta que inicia sesión en un kiosco de [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) necesita el permiso **Checkin** en la sección **Attendance** (o **Edit Attendance**). Con **Checkin** solamente, el kiosco puede buscar familias por nombre o teléfono, registrar entradas y salidas, y mostrar quién puede recoger a un niño, sin acceso al directorio de People.

Checkin ya no se otorga a través de la fila **(Everyone)**. Estar en un rol con otros permisos no permite a alguien operar el kiosco; agregue **Checkin** a un rol como "Check-In Volunteers" y coloque en él las cuentas de los kioscos.

El personal que supervisa el registro desde [Live Check-in](../attendance/live-check-in.md) necesita **View People** más **View Attendance** o **Edit Attendance**; avisar a los padres, mover salas, corregir tipos de registro y la transmisión de emergencia requieren **Edit Attendance**. Registrar y administrar las estaciones de registro en la pestaña **Stations** requiere **Edit Church Settings**.

:::warning
Los **Domain Admins** tienen acceso completo a todas las áreas de su cuenta de ChurchApps. Sus permisos no se pueden modificar ni restringir. Use este rol solo para sus administradores de mayor confianza.
:::

:::tip
Cree roles específicos como "Tesorero" con acceso solo a **Donations**, "Equipo de conteo" con solo **Enter Donations**, o "Voluntario de registro de entrada" con solo acceso a **Attendance**. Esto sigue el principio de mínimo privilegio y mantiene sus datos seguros. Consulte [Seguridad de datos](./data-security.md) para saber más sobre cómo ChurchApps protege su información.
:::

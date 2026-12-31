---
title: "Administración del servidor"
description: "Solo para usuarios de Server.Admin: restablecer la verificación en dos pasos, suplantar cuentas, moderar Commons y aprobar el correo de iglesias en B1 Admin."
---

# Administración del servidor

<div class="article-intro">

Las funciones de administración del servidor de ChurchApps solo están disponibles para usuarios con el permiso **Server.Admin**. Estas herramientas se usan para las operaciones de la plataforma, el soporte y la solución de problemas en todas las iglesias del sistema.

</div>

:::warning Acceso restringido
Las funciones descritas en esta página requieren el permiso **Server.Admin** y no están disponibles para los administradores de iglesias comunes. Están pensadas solo para los operadores de la plataforma y el personal de soporte.
:::

## Acceder a la administración del servidor

Los usuarios con el permiso Server.Admin pueden acceder al panel de administración del servidor desde B1 Admin:

1. Inicie sesión en [admin.b1.church](https://admin.b1.church)
2. Abra el [menú Jump](../b1-admin/introduction.md#getting-around-with-the-jump-menu), expanda **Settings** y haga clic en **Server Admin**. (También puede ir directamente a `admin.b1.church/admin`).
3. El panel de Server Admin enumera sus secciones a la izquierda, en tres grupos: **Directorio** (Churches, Users, Impersonate User), **Operaciones** (Today, Background Jobs, Commons, Scorecard) y **Sistema** (Translation Lookups, Server Health, Database Migrations)

## Hoy {#today}

La sección **Today** muestra qué necesita atención de una persona ahora. Hasta ahora una de sus seis casillas está en uso: **Scheduled jobs**. Las demás dicen **Not watched yet**.

**Scheduled jobs** muestra **All ran on time**, o cuántos trabajos necesitan atención. Los trabajos que se detuvieron o siguen fallando aparecen debajo de las casillas, cada uno con dónde se ejecuta (**AWS** o **GitHub**) y su último éxito. Si la comprobación en sí falla, la casilla dice **Couldn't check** o **Couldn't check GitHub**, para que una comprobación fallida nunca parezca una buena noticia. La página se actualiza cada 5 minutos.

Los trabajos de GitHub solo se comprueban en el servidor de producción de ChurchApps, que también envía un correo a soporte una vez cuando uno de ellos deja de tener éxito. Los datos vienen de [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Restablecer la verificación en dos pasos

Si un usuario tiene activada la [verificación en dos pasos](../b1-admin/profile/managing-profile.md#two-factor-sign-in) y perdió tanto su teléfono como sus códigos de respaldo, un administrador del servidor puede desactivarla:

1. Abra la sección **Users** del panel de Server Admin y busque al usuario.
2. Los usuarios con verificación en dos pasos muestran una insignia **Two-factor on**. Haga clic en **Reset 2FA** junto a ella.
3. Confirme el aviso. Haga esto solo después de confirmar con quién está hablando.

Después, el usuario puede iniciar sesión solo con su contraseña y volver a configurar la verificación en dos pasos desde su perfil. Los restablecimientos se registran en el registro de auditoría como `mfa_reset`. El endpoint es `POST /membership/users/mfa/reset/:userId` y requiere Server.Admin.

## Suplantación de usuarios

La función de suplantación permite a los administradores del servidor iniciar sesión como otro usuario con fines de soporte y solución de problemas. Es útil para investigar incidencias reportadas por usuarios o para ayudar a las iglesias a configurar sus sistemas.

### Cómo suplantar a un usuario

1. Abra la sección **Impersonate User** del panel de Server Admin
2. Escriba el nombre o la dirección de correo electrónico del usuario en el campo de búsqueda
3. Haga clic en **Search** o presione Enter
4. En los resultados de búsqueda, haga clic en el usuario que quiere suplantar
5. Confirme la suplantación en el cuadro de diálogo que aparece
6. Quedará con la sesión iniciada como ese usuario y se le redirigirá a su cuenta

### Notas importantes

- La suplantación crea una sesión nueva con los permisos y el acceso a iglesias del usuario de destino
- Su sesión de administrador original termina al suplantar a otro usuario
- Todas las acciones realizadas mientras se suplanta quedan registradas en la bitácora de auditoría
- Para volver a su cuenta de administrador, cierre sesión y vuelva a iniciar sesión con sus credenciales
- Use la suplantación solo cuando sea necesario para soporte y avise siempre a los usuarios cuando accedan a sus cuentas por motivos de soporte

### Endpoint de la API

La función de suplantación se sustenta en el endpoint `/users/:userId/impersonate` de la API de Membership. Consulte [Endpoints de Membership](/docs/developer/api/endpoints/membership#users) para los detalles técnicos.

### Consideraciones de seguridad

- La suplantación requiere el permiso Server.Admin; este permiso debe otorgarse con moderación y solo a operadores de plataforma de confianza
- Todos los eventos de suplantación se registran con el ID del administrador y el ID del usuario de destino
- Las iglesias no reciben notificación cuando ocurre una suplantación, así que establezca políticas claras sobre cuándo y cómo usar esta función
- Considere documentar los eventos de suplantación en su sistema de tickets de soporte para tener trazabilidad

## Moderación de Commons

Commons es la cola de moderación compartida para el contenido enviado por usuarios en todos los productos: canciones de WorshipCommons, lecciones de Lessons.church, plantillas de FreeShow y plantillas del creador de sitios web de B1 pasan todas por la misma cola, en lugar de herramientas de revisión separadas por producto.

### Acceder a Commons

1. Elija **Commons** en la lista de la izquierda del panel de Server Admin.
2. Verá tres subpestañas: **Queue**, **Reports** y **Assets**.

Un rol limitado de **editor de música** también puede ver la pestaña Queue, pero no puede aprobar envíos que cambien los derechos o la licencia de una canción.

### Queue

La cola enumera todos los envíos pendientes de todos los productos, con filtros por producto y tipo de recurso. Cada fila muestra si el envío es un recurso nuevo, una edición de su autor original o una edición de un tercero, además del historial de aprobaciones de quien lo envió y el tiempo que lleva esperando (se marca cuando pasa de 72 horas).

Haga clic en **Review** para abrir un panel con las diferencias por campo, las vistas previas de los archivos y una vista previa de solo lectura del elemento. Use los atajos de teclado **a**/**r** para aprobar o rechazar, y **j**/**k** para pasar al envío siguiente o anterior sin salir del panel. Para rechazar, debe seleccionar un motivo (por ejemplo, calidad, duplicado, licencia, ccli, ia o fuera de tema) y escribir una nota.

### Reports

La pestaña Reports gestiona los reportes de derechos de autor y de políticas o calidad presentados contra recursos ya publicados, divididos en colas separadas de Copyright y Policy & Other, además de un historial de Resolved. Reclame un reporte para empezar a trabajarlo y luego resuélvalo con una resolución (confirmado, desestimado o duplicado) y una acción (ninguna, despublicar o eliminar).

### Assets

La pestaña Assets es un explorador con búsqueda del contenido publicado, con acciones para **Feature** un recurso (lo destaca en la página principal del producto), **Unpublish**/**Republish** o **Remove** (con un motivo de derechos de autor o de política).

En el caso de las canciones, aquí también es donde una canción se vuelve **Sunday-ready**, la insignia que las iglesias ven en ella en la búsqueda de canciones de B1 Admin: un revisor abre el recurso y marca cada tonalidad publicada como **Listened** una vez que la escuchó por completo y confirmó que la partitura, los acordes y las diapositivas están presentes. Una canción solo se vuelve Sunday-ready cuando todas sus tonalidades están marcadas.

:::info
La moderación de Commons es solo para el personal: las iglesias individuales nunca ven esta cola. El único lugar donde B1 Admin de una iglesia individual toca los datos de Commons es la sección "WorshipCommons — gratis" de la [búsqueda de canciones](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons), que solo muestra canciones publicadas.
:::

### Autores {#writers}

La pestaña Writers conecta la cuenta de ChurchApps de un compositor con su página de autor en WorshipCommons. Se busca al autor y después se elige **Link account** para seleccionar la cuenta, o **Unlink** para quitar la conexión. La cuenta vinculada puede editar la biografía, los enlaces y los enlaces de apoyo de la página del autor. Sirve para coautores: quien aún no tiene un registro de autor puede vincularse con su nombre completo de crédito.

Consulte la página de [arquitectura de Content Commons](/docs/developer/architecture/commons) para ver el modelo de datos subyacente y el ciclo de vida de los envíos.

## Aprobación del correo de grupo

Las iglesias no pueden enviar correo redactado por la iglesia (correo de grupo, seguimientos de formularios, correos de flujos de trabajo e invitaciones de cuenta) hasta que un administrador del servidor lo apruebe. Así se evita que iglesias registradas por bots usen la dirección de envío compartida de ChurchApps para enviar spam.

1. Elija **Churches** en la lista de la izquierda del panel de Server Admin.
2. Cada iglesia muestra una etiqueta de **Group Email**: **Approved** (verde) o **Not approved** (con borde).
3. Haga clic en la etiqueta y confirme para aprobar la iglesia o para revocar una aprobación.

El personal de la iglesia solicita la aprobación con el botón **Request review** del cuadro de diálogo Send Email de B1 Admin. La solicitud se envía por correo a la dirección de soporte e incluye el nombre de la iglesia, su ID, la fecha de registro, la ubicación y quién la pidió. Una iglesia puede enviar una solicitud por semana. Consulte [Límites de correo redactado por la iglesia](/docs/developer/architecture/notifications#church-authored-email-limits) para ver la cuota diaria y la pausa automática por rebotes y quejas.

## Tablero de resultados {#scorecard}

La sección **Scorecard** reemplazó a Usage Trends. Tiene una fila por cada uno de los últimos 12 meses completos:

- **Signed In** -- iglesias en las que alguien inició sesión en B1 Admin, B1, Lessons.church o FreePlay, con un conteo para cada producto. Las TV de FreePlay también cuentan.
- **FreeShow** -- una estimación, porque FreeShow no tiene inicio de sesión: computadoras que lo abrieron ese mes, según Google Analytics, divididas entre 3.
- **Active Churches** -- iglesias con inicio de sesión más la estimación de FreeShow.
- **Countries** -- dónde están las iglesias con inicio de sesión.
- **New That Stayed** -- de las iglesias que se registraron ese mes, cuántas iniciaron sesión en 5 o más días de sus primeros 90. Está vacía hasta que todas hayan completado sus 90 días.
- **Cost Per Church** y **Equivalent Per Church** -- cuánto cuesta atender a cada iglesia activa, junto a lo que pagaría una iglesia promedio por herramientas similares.

Señale un número subrayado para ver cómo se calculó. **What the numbers mean**, debajo de la tabla, explica cada columna. Las columnas que dependen de FreeShow quedan vacías hasta que Google Analytics esté conectado en el servidor.

## Informe de iglesias nuevas {#new-churches-report}

Para ver cuántas iglesias nuevas siguen usando B1, abrir `/admin/report/newChurches` en B1 Admin. No hay ningún elemento de menú para él. Elegir una **Start Date** y una **Application**, y el informe muestra, para cada mes:

- cuántas iglesias se registraron
- cuántas volvieron otro día
- cuántas iniciaron sesión en 5 o más días
- cuántas iniciaron sesión en un mes posterior

El último mes siempre parece bajo, porque esas iglesias han tenido poco tiempo para volver.

## Migraciones de base de datos {#database-migrations}

La pestaña **Database Migrations** ya no tiene nada que administrar. La API guarda sus datos en archivos SQLite y los actualiza por sí misma (consulte [Cambios de esquema](/docs/developer/api/database#schema-changes)). La pestaña muestra solo la nota "SQLite databases are upgraded automatically when the server opens them. No manual migration is required."

`GET /membership/serverHealth/migrations` sigue respondiendo, con `storage: "sqlite"` y una lista `modules` vacía. Las rutas que ejecutaban, detectaban o registraban migraciones se han eliminado.

## Delegar el acceso de Server Admin a aplicaciones conectadas {#oauth-delegation}

Las aplicaciones conectadas mediante OAuth (como el [conector de Claude](/docs/b1-admin/integrations/claude)) nunca reciben su permiso **Server.Admin** de forma predeterminada. Cuando un administrador del servidor conecta una aplicación registrada por sí misma, la página de consentimiento de B1 Admin agrega una casilla **Grant full server admin access**. Al marcarla, la aplicación recibe todos sus permisos en la iglesia, más derechos de administrador de todo el servidor, incluidos los cambios que afectan a otras iglesias. Sus tokens de acceso duran como máximo 15 minutos, y la renovación falla en cuanto usted pierde **Server.Admin**. Active esta opción solo para una aplicación en la que confíe. Consulte [Delegación de Server Admin](/docs/developer/api/connected-apps#server-admin-delegation) para ver todas las reglas.

## Páginas relacionadas

- [Autenticación y permisos](/docs/developer/api/endpoints/authentication): modelo de permisos y autenticación JWT
- [Endpoints de Membership](/docs/developer/api/endpoints/membership): API de administración de usuarios e iglesias
- [Registro de auditoría](/docs/b1-admin/reports/audit-log): ver los registros de actividad de una iglesia
- [Arquitectura de Content Commons](/docs/developer/architecture/commons): modelo de recursos compartidos y ciclo de vida de la moderación

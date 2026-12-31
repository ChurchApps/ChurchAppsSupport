---
title: "Aprobación de cambios de perfil"
description: "Revise y apruebe las solicitudes de cambio de perfil de los miembros en B1 Admin, y configure el Directory Approval Group que las recibe."
---

# Aprobación de cambios de perfil

<div class="article-intro">

Cuando su iglesia requiere la aprobación de un administrador para las actualizaciones de perfil, los miembros envían sus cambios a través de la aplicación B1 y esas solicitudes aparecen como tareas en B1 Admin. Esta guía explica cómo revisarlas y aprobarlas.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Debe ser miembro del grupo designado como **Directory Approval Group** en **Mobile &rarr; Member portal**
- Si no se ha configurado ningún grupo de aprobación, los cambios de perfil se aplican de inmediato sin revisión, y los padres no pueden enviar cambios para sus hijos desde la aplicación

</div>

## Dónde encontrar las solicitudes pendientes {#where-to-find-pending-requests}

Cuando un miembro envía un cambio de perfil, aparece como una tarea asignada a su grupo de aprobación. Puede encontrarla en dos lugares:

**Desde el Dashboard (su página de inicio):**
1. Inicie sesión en B1 Admin: el Dashboard se carga automáticamente.
2. En la sección **My tasks**, haga clic en **All tasks**. (My tasks solo muestra las tareas abiertas asignadas personalmente a usted).
3. Haga clic en la pestaña **Assigned to My Groups**. Allí aparecerán las solicitudes de cambio de perfil pendientes.

**Desde Serving &rarr; My Work:**
1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin) y expanda **Serving**.
2. Haga clic en **My Work**.
3. Haga clic en la pestaña **Assigned to My Groups** en Tasks.

## Notificación al llegar una solicitud {#request-notification}

Cuando un miembro envía un cambio de perfil, cada miembro del Directory Approval Group (excepto quien lo envió) recibe de inmediato una notificación de B1 y un correo electrónico, a menos que sus [preferencias de notificación](../../b1-church/getting-started/notification-preferences.md) desactiven ese correo. Ambos dicen "A profile change request is waiting for your review." y el enlace **View Details** del correo abre la tarea en B1 Admin.

Los revisores reciben una notificación cada vez que el miembro guarda, aunque el guardado contenga varios cambios. Si el miembro ya tiene una solicitud de cambio de perfil abierta sobre sí mismo esperando revisión, no se envía una nueva notificación; la nueva solicitud sigue apareciendo en la lista de tareas.

## Cómo revisar y aprobar una solicitud {#reviewing-and-approving-a-request}

1. Haga clic en la tarea de cambios de perfil para abrirla. Se titula *Profile changes for* seguido del nombre de la persona.
2. En **Requested Changes**, verá cada campo que el miembro quiere actualizar junto con el nuevo valor que envió. Si la solicitud la envió alguien distinto de la persona cuyo perfil se cambia, una línea sobre la lista dice **Submitted by** *requester* **for** *person* (por ejemplo, "Submitted by Jane Smith for Emma Smith").
3. Revise los cambios.
4. Haga clic en **Apply** para aprobar y guardar los cambios en su perfil.

Una solicitud para agregar a un familiar muestra en una sola línea el título, nombre, rol en el hogar y teléfono móvil de la nueva persona (por ejemplo, *Mr John Smith · Child · 555-0100*), junto con el correo electrónico y la foto que aportó el miembro, si los hay. Al aplicarla, se crea a esa persona en el hogar del miembro con esos datos, incluidos el correo electrónico y la foto.

Una solicitud puede incluir el nombre, la foto, la fecha de nacimiento, la fecha de aniversario, el correo electrónico, la dirección y el teléfono particular, móvil o del trabajo de la persona. Algunos cambios se ven diferentes en la lista:

- **New photo** muestra la imagen subida. Al aplicarla, reemplaza la foto de la persona.
- **Remove photo** aparece cuando el miembro tocó **Remove photo** en la app. Al aplicarla, se quita su foto, así que su registro muestra la imagen predeterminada.
- **Anniversary** muestra la nueva fecha de aniversario. Al aplicarla, se guarda la fecha en el registro de la persona.
- **Los campos personalizados de su iglesia** aparecen con sus propios nombres cuando la iglesia [permite que los miembros los cambien](../settings/custom-fields.md#showing-a-field-to-members). Una lista de opciones se separa con comas, y un campo de sí o no muestra *Yes* o *No*. Para aplicar estos cambios, necesita permiso para editar personas. Si no se puede guardar un campo personalizado, un mensaje indica por qué, no se aplica nada de la solicitud y la tarea queda abierta.

La tarea se cierra automáticamente una vez aplicados los cambios.

## Solicitudes de un padre para un hijo {#requests-for-a-child}

Un padre puede pedir cambios en el perfil de su hijo desde la app de B1 (consulte [Edición del perfil de un hijo](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Estas solicitudes siempre llegan a su grupo de aprobación del directorio para revisión; nunca se guardan directamente. El título de la tarea dice *Profile changes for* seguido del nombre del hijo *(submitted by* el nombre del padre*)*, y el panel **Requested Changes** muestra **Submitted by** *padre* **for** *hijo*. Al aplicar la solicitud, se actualiza el registro del hijo.

B1 solo acepta estas solicitudes cuando:

- quien la envía es el **Jefe de hogar** o **Cónyuge** de su hogar (y no se sabe que sea menor de 18 años),
- la persona cuyo perfil cambia está en el mismo hogar con el rol **Niño** (y no se sabe que tenga 18 años o más), y
- su iglesia tiene configurado un Directory Approval Group.

Los padres pueden cambiar de esta forma la foto, el nombre y los datos de contacto de un hijo, pero no pueden añadir familiares desde el perfil de un hijo. Para que un padre pueda editar el perfil de un hijo, asegúrese de que los roles en el hogar estén bien configurados en el [panel del hogar](../people/adding-people.md#managing-households).

## Configurar el grupo de aprobación {#setting-up-the-approval-group}

Si su iglesia quiere que los cambios de perfil requieran aprobación, primero debe configurar un Directory Approval Group.

1. Abra el menú Jump y expanda **Mobile**.
2. Haga clic en **Member portal** (la página "Portal settings").
3. En **Directory Approval Group**, seleccione el grupo cuyos miembros deben revisar las solicitudes de cambio de perfil.
4. Haga clic en **Save**.

Cualquier miembro de ese grupo verá las solicitudes de cambio de perfil entrantes en **Assigned to My Groups** en su Dashboard, y recibirá una notificación cuando llegue una (consulte [Notificación al llegar una solicitud](#request-notification)).

El mismo Directory Approval Group también revisa las **solicitudes de eliminación de cuenta**: consulte [Revisión de solicitudes de eliminación de cuenta](./account-deletion.md).

:::tip
Asegúrese de que los aprobadores sean realmente miembros del grupo configurado: solo los miembros del grupo verán las solicitudes.
:::

## Artículos relacionados {#related-articles}

- [Administración de su perfil](./managing-profile.md): edite la configuración de su propia cuenta
- [Revisión de solicitudes de eliminación de cuenta](./account-deletion.md): el mismo flujo de revisión por grupo de aprobación para la eliminación de cuentas
- [Edición de su perfil](../../b1-church/getting-started/editing-your-profile.md): lo que ven los miembros cuando envían un cambio de perfil

---
title: "Agregar personas"
description: "Agregue una persona a la base de datos de su iglesia en B1 Admin, complete sus datos y vincule a los miembros de la familia en hogares para el registro de entrada y los informes."
---

# Agregar personas

<div class="article-intro">

La sección Personas es la base de B1 Admin: es la base de datos de miembros de su iglesia. Todas las demás funciones (grupos, asistencia, donaciones, formularios) se vinculan con los registros de personas. Esta guía le explica cómo agregar a alguien a su base de datos, editar sus datos y vincular a los miembros de la familia en hogares.

</div>

## Video de capacitación

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita una cuenta activa de B1 Admin con permiso para administrar personas. Consulte [Roles y permisos](roles-permissions.md) si no está seguro de su nivel de acceso.
- Si va a agregar más de unas pocas personas, considere usar la herramienta de importación [CSV](importing-data.md) en su lugar.

</div>

## Agregar una persona

1. Vaya al panel de administración de B1.church.
2. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **People** y haga clic en **People**.
3. Haga clic en el botón **Add Person** en el encabezado de la página. La página se desplaza hacia abajo hasta el formulario **Add a New Person**, debajo del directorio.
4. Complete el **First Name** y el **Last Name** de la persona (ambos son obligatorios). Opcionalmente, agregue un **Title**, **Email** y **Mobile Phone**, y luego haga clic en **Add** (o presione **Enter**).

B1 crea un nuevo hogar para la persona, con el nombre de su apellido.

Se abrirá la página de perfil de la persona, lista para que agregue más detalles.

:::tip
Si está migrando desde otro sistema de gestión de iglesias, la función [Import Data](importing-data.md) le permite traer todo su directorio desde un archivo CSV, lo cual es mucho más rápido que agregar personas una por una.
:::

### Advertencias de duplicados {#duplicate-warnings}

Cuando ingresa una dirección de correo electrónico en el formulario **Add a New Person**, B1 verifica si hay duplicados antes de guardar. Si la dirección de correo electrónico (o, al crear una persona desde el formulario completo de edición, el número de teléfono o una coincidencia de nombre + apellido + fecha de nacimiento) coincide con alguien que ya está en su base de datos, aparece un cuadro de diálogo **Possible Duplicate** antes de guardar el nuevo registro. Este muestra a cada persona coincidente junto con su correo electrónico, teléfono y fecha de nacimiento para que pueda compararlos.

- Haga clic en **Use Existing** junto a una coincidencia para usar el registro de esa persona en lugar de crear uno nuevo.
- Haga clic en **Create Anyway** para agregar la nueva persona aunque se haya encontrado una posible coincidencia.

Esta verificación solo se realiza al crear una persona completamente nueva; editar un registro existente nunca la activa. Solo evita nuevos duplicados; no combina dos registros que ya existen. Para encontrar y combinar registros que ya están duplicados, use [Possible Duplicates](./searching-people.md#possible-duplicates) en la página People.

## Editar datos {#editing-details}

1. En la página de perfil de la persona, haga clic en el botón **Edit** a la izquierda, debajo de la sección **Household**.
2. En el formulario **Personal Details**, complete información adicional como el **Title** (elija Mr, Mrs, Miss, Ms, Dr, Prof, Rev o Pastor de la lista, o escriba el suyo, de hasta 10 caracteres), el segundo nombre, el apodo, **Name Tag Notes** (que se imprimen en las etiquetas de nombre del registro de entrada y se muestran como una etiqueta de advertencia en el perfil), **Donor Number**, el estado de membresía (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive** o **Deceased**), género, estado civil, fecha de nacimiento y aniversario, campus, dirección, números de teléfono con extensiones y (para niños y estudiantes) grado y escuela. Marque **Hide me from the member directory** para excluir a la persona del [directorio impreso](./print-directory.md) y del directorio de miembros de la aplicación. Marque **Disable private messages** para impedir que la persona inicie o reciba nuevos mensajes privados uno a uno en la aplicación B1; aún puede participar en conversaciones grupales, las conversaciones privadas existentes no se ven afectadas, y solo el personal puede cambiar esta configuración. Funciona junto con la configuración de toda la iglesia [Minimum Age for Private Messages](../settings/mobile-app.md). Los [campos personalizados](../settings/custom-fields.md) aparecen donde el paquete de personalización de su iglesia los coloca (los campos trasladados desde la antigua pantalla Custom Fields se encuentran al final del formulario).
3. Haga clic en **Save** para guardar la información personal, o en **Cancel** para cerrar el formulario sin guardar.

Si cambia la dirección o el teléfono fijo de alguien que comparte hogar con otras personas, B1 le pregunta si desea usar el nuevo valor para todo el hogar. El cuadro de diálogo se titula **Update Address**, **Update Home Phone** o **Update Address and Home Phone**, según lo que haya cambiado; haga clic en **Yes** para copiarlo a todos los miembros del hogar, o en **No** para cambiarlo solo para esta persona. Los números de teléfono que no toque se guardan exactamente como estaban, de modo que editar otro campo nunca cambia su formato. El perfil muestra todos los números con un mismo estilo: los números de EE. UU. como (555) 123-4567, y los demás números con su código de país seguido de un espacio. Si su iglesia usa el formato de teléfono **Local (as typed)** en la [configuración de región](../settings/church-settings.md#region-date-and-phone-format), los números se muestran exactamente como están guardados.

El formulario también tiene un botón **Delete** (para eliminar a la persona) y una sección **Data Management**, que solo ven los **Domain Admins**, para exportar o anonimizar los datos de la persona (consulte [Data Security](../settings/data-security.md#using-the-data-management-tools)).

El lado izquierdo del perfil muestra la foto, el nombre, la edad, el género, el estado civil, el campus, el estado de membresía, los datos de contacto, los valores de cualquier [campo personalizado](../settings/custom-fields.md) y su hogar. Las etiquetas debajo del nombre indican si la persona **Has login** (tiene una cuenta de B1), está **Hidden from directory**, **Opted out of texts** (no recibe mensajes de texto), **Private messages off** (mensajes privados desactivados) o si tiene notas para la etiqueta de nombre. **Opted out of texts** significa que la persona respondió STOP a uno de los mensajes de texto de su iglesia; es independiente de ocultarla del directorio, y solo la persona, al responder START, puede quitarla. Si el último correo enviado a la dirección actual de la persona fue rechazado, aparece un pequeño icono de advertencia junto a su correo electrónico; pase el cursor sobre él para leer "The last email to this address bounced." (Solo el personal que puede ver o editar personas lo ve). En el hogar, los miembros con estado de membresía **Inactive** o **Deceased** muestran ese estado debajo de su foto. Encima del hogar, **Added** muestra la fecha en que se creó el registro (solo para personas agregadas desde finales de octubre de 2026). Haga clic en la foto para cambiarla. Debajo del hogar están los botones **Edit**, **Email** y **Text** (véase más abajo) y algunas acciones adicionales: **Workflow** (agregar a la persona a un [flujo de trabajo](../serving/workflows.md)), **Merge** (consulte [Combinar registros duplicados](#merging-duplicate-records)), **Export** (un CSV con sus datos y respuestas de formularios) y **Export Data** (una copia JSON de todo lo que B1 guarda sobre ella). Consulte [Exportar el registro de una persona](./exporting-data.md#exporting-one-persons-record) para ambas exportaciones. Si la persona pertenece a un hogar, una sección **Pickup** muestra las personas autorizadas a recoger a los niños en el [registro de entrada](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

El resto del perfil muestra un resumen para cada tipo de información relacionada:

- **Attendance**: muestra en cuáles de las últimas semanas asistió la persona y sus visitas más recientes. Haga clic en **All years** para ver su historial completo de visitas, incluidos el campus, el servicio, la hora del servicio, el grupo y una columna **Checked In** con la hora de registro en el kiosco (se muestra como un guion en las visitas sin registro de entrada en kiosco). Las visitas desde un kiosco o un registro de entrada propio también pueden mostrar **Checked In By**, **Checked Out** y **Picked Up By** (consulte [Detalles del registro de entrada](../attendance/recording-attendance.md#check-in-details)). Haga clic en **Print** para imprimirlo (la impresión muestra el logotipo y el nombre de su iglesia centrados en la parte superior, encima del nombre de la persona). Para tendencias de toda la iglesia en lugar del historial de una persona, consulte [Seguimiento de la asistencia](../attendance/tracking-attendance.md).
- **Donations**: muestra las ofrendas de este año, incluidas las ofrendas a fondos no deducibles. Haga clic en **All years** para ver su [historial completo de donaciones](../donations/person-giving.md), o en **Log a gift** para registrar una nueva. El personal también puede dar en nombre de la persona y administrar sus donaciones recurrentes y métodos de pago desde esta vista; consulte [Donaciones en el registro de una persona](../donations/person-giving.md). Si su iglesia activó la [Privacidad de las ofrendas](../settings/church-settings.md#giving-privacy), los montos permanecen ocultos hasta que haga clic en **Show giving**.
- **Groups**: enumera las [membresías en grupos](../groups/group-members.md) de la persona (cada nombre abre [la página del grupo](../groups/group-page.md)), con **Joined** y la fecha en que se unió a cada grupo cuando está registrada.
- **Notes**: muestra las notas recientes sobre la persona (atención pastoral, seguimientos, etc.). Haga clic en **All notes** para leer y agregar notas. Cada nota muestra quién la escribió y la fecha y hora en que se publicó. Para dar formato a una nota, seleccione el texto en el cuadro de notas y elija **Bold**, **Italic**, **Bulleted list** o **Numbered list** del pequeño menú emergente (o presione **Ctrl+B** / **Ctrl+I**, o **Cmd** en una Mac); la nota muestra el formato una vez publicada. Al eliminar una nota se le pide confirmación primero, porque no se puede deshacer. Para ver las notas recientes de todas las personas a la vez, use la página [Notes](./notes.md).
- **Delivery problems**: enumera los correos electrónicos, mensajes de texto y notificaciones de la aplicación fallidos más recientes de la persona, con la **Date**, el **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text** o **App notification**), la **Address** a la que se envió el mensaje y el **Error**. El contenido del mensaje nunca se muestra. La sección aparece solo para el personal que puede editar personas, y únicamente cuando algo falló. Consulte [Problemas de entrega](#delivery-problems) más abajo.
- **Documents**: archivos privados y enlaces guardados en el registro de la persona, como un certificado de bautismo. Consulte [Documentos](#documents) más abajo.
- **Forms**: enumera los formularios de la persona y si cada uno ha sido enviado (consulte [Trabajar con formularios](#working-with-forms) más abajo).
- **Requests & registrations**: enumera las [solicitudes de eventos](../calendars/approvals.md) de salas y recursos de la persona (con las salas o recursos solicitados y **Pending**, **Approved** o **Rejected**; si usted es administrador de Messaging, una solicitud rechazada también muestra el motivo que el personal indicó al rechazarla, por ejemplo *Rejected: Fellowship Hall is being painted*) y sus [inscripciones a eventos](../calendars/paid-registrations.md) (con cuántas personas inscribió y **Registered**, **Pending**, **Waitlisted** o **Cancelled**), de la más reciente a la más antigua. Se muestran las cinco más recientes; haga clic en **All requests** para ver la lista completa. Ve las solicitudes de eventos si puede usar la página [Approvals](../calendars/approvals.md), y las inscripciones si puede ver inscripciones; sin ninguno de los dos, la sección no aparece.
- **Tasks**: las tres [tareas](../serving/tasks.md) más recientes sobre la persona, abiertas y cerradas, incluidas las tarjetas de [flujo de trabajo](../serving/workflows.md). Cada fila muestra la fecha en que se abrió, el título de la tarea (haga clic para abrirla), a quién está asignada, una etiqueta **Workflow** para las tarjetas de flujo de trabajo, y **Open** o **Closed**. Cuando hay más, aparece "showing latest 3"; haga clic en **All tasks** para ver todas las tareas sobre la persona. La sección aparece solo para el personal con el permiso de vista de Tareas.

Cuando abra una de estas vistas completas, haga clic en el enlace **Back to** con el nombre de la persona en la parte superior para volver al perfil.

## Agregar una persona a un flujo de trabajo

El personal que puede editar personas ve un enlace **Workflow** debajo del hogar en el perfil de una persona. Haga clic en él para abrir el cuadro de diálogo **Add to Workflow**, elija un flujo de trabajo de la lista **Workflows** (solo se ofrecen los flujos activos; se omite el flujo integrado de confirmación de asignaciones) y haga clic en **Add**. Se crea una tarjeta para la persona en el tablero de ese flujo de trabajo, y el cuadro de diálogo lo confirma. Para agregar muchas personas a la vez, selecciónelas en la página People y use **Actions > Add to Workflow**; consulte [Edición masiva](./bulk-editing.md#add-to-workflow). Los flujos de trabajo se configuran en **Serving**; consulte [Workflows](../serving/workflows.md).

## Combinar registros duplicados {#merging-duplicate-records}

Si la misma persona tiene dos registros, combínelos desde el registro que desea conservar. (Para encontrar duplicados en todo el directorio, use [Possible Duplicates](./searching-people.md#possible-duplicates) en la página People.)

1. Abra el registro que desea **conservar** y haga clic en **Merge** debajo del hogar (necesita permiso para editar personas). Se abre un panel **Find person to merge** encima del perfil.
2. Escriba el nombre de la otra persona y busque; luego haga clic en **merge** junto al registro que desea eliminar.
3. El cuadro de diálogo de combinación pregunta *Merge `<this person>` with `<other person>`?* Cuando los dos registros no coinciden (un correo electrónico, teléfono, dirección, fecha de nacimiento, foto, hogar, etc. diferentes), el cuadro de diálogo muestra el campo bajo *Please resolve field conflicts:* con ambos valores. Elija el valor que se conservará para cada uno; no podrá continuar hasta que cada conflicto tenga una opción.
4. Haga clic en **Confirm**. El botón dice **Merging...** mientras trabaja, y luego B1 le devuelve a la página People.

Todo lo del registro eliminado pasa al que conserva: los miembros del otro hogar se unen a este hogar, se agregan las membresías de grupo (un grupo al que pertenecían ambos registros se conserva una sola vez), y la asistencia, las donaciones, las respuestas de formularios, las notas, los documentos y los valores de [campos personalizados](../settings/custom-fields.md) se trasladan; el registro eliminado se borra. No puede combinar su propio registro. Haga clic en **Close** en el panel para cancelar sin combinar.

## Enviar un correo electrónico a una persona {#emailing-a-person}

Si la persona tiene una dirección de correo electrónico registrada, aparece un botón **Email** junto a **Edit**, debajo del hogar a la izquierda del perfil.

1. En el perfil de la persona, haga clic en **Email**.
2. Se abre un cuadro de diálogo **Email** con el nombre de la persona, que muestra **Sending to** con su dirección.
3. Opcionalmente, elija una plantilla guardada de **Load Template (optional)**.
4. Escriba un **Subject** y redacte el mensaje.
5. Haga clic en **Send Email**.

Para redactar el mensaje en su propio programa de correo, haga clic en **Open in my email app**.

:::info
Enviar desde B1 usa las mismas aprobaciones y límites diarios que el correo de grupos. Si su iglesia aún no ha sido aprobada, el cuadro de diálogo le pide solicitar una revisión; mientras tanto, aún puede hacer clic en **Open in my email app**. Consulte [Activar el correo de grupos para su iglesia](../groups/group-members.md#turning-on-group-email-for-your-church). Los usuarios sin permiso para editar miembros de grupos pasan directamente a su aplicación de correo al hacer clic en **Email**.
:::

## Enviar un mensaje de texto a una persona

Si su iglesia tiene conectado un [proveedor de mensajes de texto](../settings/church-settings.md#texting), usted tiene permiso para enviar mensajes de texto y la persona tiene un número de teléfono móvil, aparece un botón **Text** junto a **Email**. Haga clic en él, escriba su **Message** y haga clic en **Send**. El cuadro de diálogo muestra el número al que se enviará el mensaje. Consulte [Enviar mensajes de texto a miembros de grupos](../groups/group-members.md#texting-group-members) para saber cómo funcionan los mensajes de texto.

### Recordatorios por mensaje de texto {#text-reminders}

Los recordatorios de tareas, eventos y servicios solo se envían por mensaje de texto a las personas que activaron los mensajes de texto. Con el mismo proveedor de mensajes, permiso y número móvil, el registro de la persona muestra **Text reminders** debajo de su número móvil, con **On** u **Off**. Haga clic en **Turn on** para empezar a enviarle recordatorios por texto, o en **Turn off** para dejar de enviarlos. Es el mismo interruptor que **Text messages** en las [Preferencias de notificación](../../b1-church/getting-started/notification-preferences.md) de la propia persona, así que cualquiera de los dos puede cambiarlo. Quien respondió STOP a los mensajes de texto de su iglesia no recibe recordatorios por texto, aunque **Text reminders** esté activado; su registro muestra **Opted out of texts** hasta que responda START.

## Problemas de entrega {#delivery-problems}

Cuando falla un correo electrónico, un mensaje de texto o una notificación de la aplicación a una persona, B1 lo registra. El personal con permiso para editar personas ve una sección **Delivery problems** en el perfil de la persona, con los 25 fallos más recientes, del más nuevo al más antiguo. Úsela para detectar una dirección de correo mal escrita, un número que no puede recibir mensajes de texto o una dirección que rebotó, y luego corrija los datos de contacto con **Edit**. Las notificaciones de la aplicación no muestran una dirección, porque es solo un código del dispositivo.

La sección está oculta cuando nada ha fallado.

## Documentos {#documents}

La sección **Documents** del perfil de una persona guarda archivos privados y enlaces para esa persona, como un certificado de bautismo, un registro de clase de membresía o un enlace a una verificación de antecedentes. El personal con permiso para ver personas puede ver la lista y descargar archivos. Subir archivos, agregar enlaces y eliminar requiere permiso para editar personas.

**Para subir un archivo:**

1. En el perfil de la persona, busque **Documents** y haga clic en **Upload**.
2. Elija el archivo y haga clic en **Upload**.

**Para agregar un enlace:**

1. Haga clic en **Add link**.
2. Escriba un **Name** y la **Web address** (debe comenzar con `http://` o `https://`).
3. Haga clic en **Add link**.

Cada archivo muestra su **Name**, **Size** y la fecha en que fue **Added**, con una acción **Download**; los enlaces muestran **Open**. Haga clic en **Delete** para eliminar un archivo o enlace (se le pedirá confirmación, y no se puede deshacer). Una línea debajo de la lista muestra cuánto del límite de 100 MB por persona se ha usado.

:::info
Los documentos de una persona son privados. Siempre se guardan en el almacenamiento de ChurchApps, incluso si su iglesia usa su propio proveedor de [almacenamiento de archivos](../settings/church-settings.md), y cada descarga usa un enlace que caduca después de unos minutos. Los documentos y enlaces de una persona se incluyen cuando exporta sus datos desde **Data Management**.
:::

## Trabajar con formularios {#working-with-forms}

Puede completar formularios personalizados directamente desde el perfil de una persona. Son formularios definidos por el usuario que puede crear siguiendo la guía [Creating Forms](../forms/creating-forms.md).

1. En el perfil de la persona, busque la sección **Forms**. Enumera cada formulario junto con si ha sido **Submitted** o **Not submitted**.
2. Haga clic en el nombre de un formulario para abrirlo (o haga clic en **All forms** para ver la lista completa).
3. Haga clic en el **icono de edición** (lápiz) del formulario, complete los datos y haga clic en **Save**.

Una vez enviado un formulario, haga clic en el **icono de impresión** junto a él para imprimir las respuestas completadas de esa persona. Cuando la persona tiene un único envío de un formulario, el formulario muestra **Submitted** con la fecha encima de las respuestas.

Si un envío quedó asociado a la persona equivocada, haga clic en el icono **Change person** (dos flechas) junto a él para moverlo a otra persona o desvincularlo. Consulte [Cambiar la persona de un envío](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Los formularios vinculados al perfil de una persona usan el tipo de formulario **People**. Si necesita un formulario independiente (como una inscripción a un evento), consulte la opción [Stand Alone form](../forms/creating-forms.md) en la guía de formularios.
:::

:::tip
Si solo necesita registrar uno o dos datos adicionales sobre las personas (una fecha, un número o una respuesta de sí/no), use [Custom Fields](../settings/custom-fields.md) en lugar de un formulario. Son más rápidos de completar y se pueden buscar directamente en Advanced Search.
:::

## Administrar hogares {#managing-households}

Los hogares le permiten vincular a los miembros de la familia. Esto es especialmente útil para el [registro de entrada](../attendance/check-in.md), donde un padre puede registrar a todos sus hijos a la vez.

1. En el perfil de una persona, haga clic en **Edit** junto al encabezado **Household** a la izquierda.
2. Se abrirá el editor del hogar. Seleccione el **household role** de la persona actual (por ejemplo, Head, Spouse, Child u Other).
3. Haga clic en el icono **Add** para agregar otro miembro del hogar.
4. Debajo de **Add Household Member**, escriba el nombre de la persona en el cuadro de búsqueda y presione **Enter** o haga clic en el icono de búsqueda. (Antes de escribir, se muestra una breve lista de **Recent people**: las personas que eligió más recientemente en cualquier búsqueda de personas, seguidas de las personas más nuevas en B1.)
5. Cuando la persona aparezca en los resultados, haga clic en su nombre o en el icono de agregar junto a él. La búsqueda permanece abierta con los mismos resultados, para que pueda agregar varios miembros de la familia con una sola búsqueda por apellido. Las personas que ya están en el hogar no aparecen en los resultados.
6. Elija el rol en el hogar de cada nuevo miembro y haga clic en **Save** para completar la configuración del hogar. No se guarda nada hasta que haga clic en **Save**.

Si la persona todavía no está en B1, haga clic en **Add New Person** debajo de la búsqueda. Además del nombre, el título, el correo electrónico y el teléfono móvil, el cuadro de diálogo pide su **Household Role** (Head, Spouse, Child u Other). La nueva persona se crea y se coloca en este hogar con ese rol; haga clic en **Save** para terminar.

:::info Qué controlan los roles del hogar
Una persona con el rol de **Jefe de familia** o **Cónyuge** puede actuar en nombre de los miembros del hogar con el rol de **Hijo** en la aplicación B1: responder sus [solicitudes de servicio](../../b1-church/plans/viewing-plans.md#your-childs-schedule), fijar sus fechas no disponibles y ver sus tareas. También reciben las solicitudes de servicio y los recordatorios del hijo. Esto se detiene cuando la fecha de nacimiento del hijo indica que tiene 18 años, y nunca se aplica a un jefe de familia o cónyuge cuya fecha de nacimiento indique que es menor de 18. Revise los roles si un padre o madre no puede ver a su hijo, o si alguien no debería tener este acceso.
:::

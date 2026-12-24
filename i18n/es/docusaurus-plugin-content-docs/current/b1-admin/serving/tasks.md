---
title: "Tareas"
description: "Cree, asigne y cierre tareas en B1 Admin, encuéntrelas en Servicio > Mi trabajo y configure recordatorios de fecha límite para que los pendientes de seguimiento nunca se pasen por alto."
---

# Tareas

<div class="article-intro">

Las tareas le permiten asignar acciones a personas o grupos de su iglesia. Ya sea un pendiente único o una responsabilidad recurrente, las tareas le ayudan a dar seguimiento a lo que hay que hacer y a quién le corresponde, para que nada quede olvidado.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Asegúrese de que las personas o [grupos](../groups/creating-groups.md) a los que quiere asignar tareas existan en B1 Admin
- En el [menú Salto](../introduction.md#getting-around-with-the-jump-menu), elija **Servicio > Mi trabajo** para ver las tareas

</div>

## Ver tareas {#viewing-tasks}

En el menú Salto, elija **Servicio > Mi trabajo** (o busque "Mi trabajo"). La lista **Tareas** muestra el título y el número de cada tarea (por ejemplo, "#42"), con quién está asociada, a quién está asignada, cuándo se abrió y por quién, cuándo vence y su estado. Una tarea que pasó su fecha límite se marca como **Overdue**. Sus tarjetas de [flujo de trabajo](./workflows.md) aparecen junto a ella, en **Mis tarjetas**. Un enlace **Flujos de trabajo** en la parte superior de la página abre la lista de flujos de trabajo. Los responsables también pueden ver y trabajar sus tarjetas y tareas abiertas desde la pantalla **Yo** en la aplicación B1.

Cualquier miembro del personal que haya iniciado sesión puede abrir **Mi trabajo** y ver las tareas asignadas a él, a sus grupos o las que solicitó. Ver los tableros de flujo de trabajo de otras personas, editar tarjetas que no le están asignadas y administrar flujos de trabajo son permisos independientes de **Tareas** (consulte [Flujos de trabajo](./workflows.md#who-can-do-what)).

Use las pestañas encima de la lista para cambiar entre las tareas **Asignadas a mí**, **Asignadas a mis grupos** y **Solicitadas por mí**. Las personas que pueden ver los flujos de trabajo también tienen una pestaña **All open** con todas las tareas abiertas de la iglesia. Cada pestaña muestra cuántas tareas contiene. Las tareas y **Mis tarjetas** aparecen de la más reciente a la más antigua, así que lo que acaba de llegar está arriba; haga clic en el encabezado **Due** para ordenar las tareas por fecha límite, la más próxima primero. La lista muestra cuándo se abrió cada tarea en formato corto, como "hace 3 d"; pase el cursor sobre ella para ver la fecha y hora exactas.

:::tip
De forma predeterminada, solo se muestran las tareas abiertas. Elija **Cerradas** encima de la lista para ver las tareas completadas.
:::

## Crear una tarea {#creating-a-task}

1. En la página **Mi trabajo**, haga clic en **Agregar tarea**. Se abre un formulario **Nueva tarea**.
2. Opcionalmente, haga clic en el cuadro **Asociar con** y elija la persona o el grupo al que se refiere la tarea. Déjelo en blanco para un pendiente general que no se refiere a nadie, como un recordatorio para usted mismo.
3. Haga clic en el cuadro **Asignar a**. En la ventana **Seleccione personas o un grupo**, escriba un nombre en la pestaña **Persona**, o cambie a la pestaña **Grupo** y escriba el nombre de un grupo, y luego seleccione el resultado. Los resultados aparecen mientras escribe; en la pestaña **Persona** también puede hacer clic en el botón de búsqueda. El cuadro **Asociar con** usa la misma ventana.
4. Escriba un **Título** para la tarea.
5. Opcionalmente, elija una **Fecha límite**.
6. Agregue **Notas** con cualquier detalle o instrucción para la persona asignada.
7. Haga clic en **Guardar**.

La tarea aparecerá ahora en la lista de tareas y será visible para la persona asignada en su panel y en la aplicación móvil.

:::tip
Tanto **Asociar con** como **Asignar a** admiten varias personas. Siga eligiendo personas en la ventana y luego haga clic en **Listo**; aparecen como etiquetas debajo del cuadro. En la pestaña **Grupo**, marque **Crear una tarea separada para cada miembro** para agregar a todos los de un grupo. **Guardar** crea una tarea por cada persona, y cuando ambos cuadros tienen varias personas, cada persona asignada recibe una tarea por cada persona asociada (dos personas asignadas y tres asociadas generan seis tareas). Editar una tarea que ya creó sigue cambiando una persona a la vez.
:::

## Administrar una tarea {#managing-a-task}

Haga clic en cualquier tarea para abrir su página de detalle. En la parte superior de la página se muestran el título de la tarea, cuándo se creó y por quién (por ejemplo, "Created Nov 12, 2026 6:25 PM by Jane Smith") y, en una tarea cerrada, la fecha y hora en que se cerró. Los nombres **Asociada** y **Asignada** son enlaces: un grupo abre [la página del grupo](../groups/group-page.md), y una persona abre su registro si puede ver personas. Los mismos enlaces aparecen en las columnas **Asociada** y **Asignada** de la lista de tareas. Cuando la tarea se refiere a una persona, su teléfono móvil y su correo electrónico aparecen junto a **Asociada** como enlaces en los que puede hacer clic para llamarla o escribirle. Solo las personas que pueden ver la tarea los ven. Si puede editar miembros de grupos, al hacer clic en el correo electrónico se abre la ventana **Correo** para enviar desde B1 (consulte [Enviar correo a una persona](../people/adding-people.md#emailing-a-person)); de lo contrario, se abre su propia app de correo.

Desde aquí puede:

- **Cerrar o reabrir la tarea** -- Haga clic en **Cerrar tarea** cuando el trabajo esté terminado, o en **Reabrir tarea** para volver a abrirla.
- **Reasignar la tarea** -- Haga clic en **Asignar** para elegir otra persona o grupo. La nueva persona asignada recibe la misma notificación "New Assignment" que envía una tarea nueva (en el caso de un grupo, se notifica a cada miembro del grupo). No se envía nada si vuelve a elegir a la persona asignada actual.
- **Cambiar a quién se refiere** -- Haga clic en **Asociar** para elegir otra persona o grupo, o elija **Ninguna persona ni grupo** para quitarla.
- **Cambiar la fecha límite** -- Elija una fecha en el campo **Vence**; se guarda al hacer clic fuera. (Las tareas creadas para una [confirmación de asignación de servicio](./workflows.md#serving-assignment-confirmations) muestran su fecha límite, pero no pueden cambiarse aquí).
- **Agregar notas** -- Publique actualizaciones o detalles para la persona asignada en las notas de la tarea. Cada nota nueva notifica a la persona asignada (o a todos en el grupo asignado) y a quienes ya hayan escrito una nota en la tarea, pero no a quien la escribió.
- **Configurar recordatorios** -- Consulte [Recordatorios de tareas](#task-reminders) más abajo.
- **Cambiar el nombre de la tarea** -- Haga clic en el lápiz (**Editar título**) junto al título, escriba el nuevo título y haga clic en **Guardar** (o presione **Enter**). Haga clic en **Cancelar** (o presione **Esc**) para conservar el título anterior.
- **Eliminar la tarea** -- Haga clic en **Eliminar tarea** y confirme "¿Eliminar esta tarea? Esta acción no se puede deshacer." Volverá a **Mi trabajo**. Para conservar un registro, cierre la tarea en su lugar.

Cambiar el nombre y eliminar están disponibles para las personas con permiso para editar todas las tarjetas y tareas (la sección **Tareas** de los permisos de un rol; consulte [Roles y permisos](../settings/roles-permissions.md)). Las [solicitudes de eliminación de cuenta](../profile/account-deletion.md) no pueden eliminarse de esta forma.

### Historial de la tarea {#task-history}

Cuando una tarea se reasigna, una lista **Historial** debajo de los detalles de la tarea registra cada cambio con su fecha y hora, por ejemplo, "Reassigned from Jane Smith to Youth Leaders." Así puede ver quién tuvo la tarea antes, aunque haya cambiado de manos varias veces.

## Recordatorios de tareas {#task-reminders}

Una tarea con fecha límite puede recordar a su responsable antes de que venza.

1. En la página de la tarea, haga clic en **Editar** junto a **Recordatorios**.
2. Active **Enviar recordatorios para esta tarea**.
3. En **¿Cuándo deben enviarse los recordatorios?**, elija hasta tres momentos: **7 días antes**, **3 días antes**, **1 día antes** o **El mismo día**.
4. Establezca la **Hora del día** y, opcionalmente, un **Mensaje**.
5. En **Enviar por**, elija **Notificación push**, **Correo electrónico** y, si su iglesia tiene un [proveedor de mensajes de texto](../settings/church-settings.md#texting) conectado, **Mensaje de texto**.
6. Haga clic en **Guardar recordatorios**.

Si la tarea no tiene fecha límite, B1 le advierte que no se enviará ningún recordatorio hasta que se establezca una en el campo **Vence**. Los recordatorios por mensaje de texto solo llegan a las personas que activaron **Mensajes de texto** en sus [Preferencias de notificación](../../b1-church/getting-started/notification-preferences.md), y cada mensaje puede tener un costo para la iglesia. El personal con permiso para enviar mensajes de texto puede activar los **Recordatorios de texto** para una persona desde su [registro](../people/adding-people.md#text-reminders), en la línea debajo de su número de teléfono móvil.

Para enviar un recordatorio guardado de inmediato, haga clic en **Enviar ahora**. Cuando el recordatorio incluye **Mensaje de texto**, B1 muestra cuántas personas recibieron el recordatorio, cuántas recibieron un mensaje de texto y cuántas se omitieron, por ejemplo *Enviado a 2 personas · 1 con texto, 1 omitida*. Se omite a las personas que tienen **Mensajes de texto** desactivados, que no tienen número de teléfono móvil o que respondieron STOP.

## Ciclo de vida de una tarea {#task-lifecycle}

1. Una tarea nueva comienza con el estado **Abierta**.
2. La persona asignada recibe una notificación y puede ver la tarea desde su panel, en **Servicio > Mi trabajo** o en la aplicación móvil.
3. Cuando el trabajo está terminado, la persona asignada (o un administrador) hace clic en **Cerrar tarea**.
4. Las tareas cerradas se quitan de la vista predeterminada, pero siguen disponibles al elegir **Cerradas** encima de la lista de tareas.

:::info
B1 Admin ya no crea tareas recurrentes según un calendario. Para el seguimiento repetido de personas, use un [flujo de trabajo](./workflows.md) con un [disparador de horario](./workflows.md#schedule-triggers).
:::

:::tip
Cuando necesite hacer pasar a muchas personas por las mismas etapas, como el seguimiento de nuevos visitantes o un proceso de membresía, use [Flujos de trabajo](./workflows.md). Los flujos de trabajo convierten las tareas en tarjetas de un tablero de arrastrar y soltar, con pasos, fechas límite y enrutamiento.
:::

:::info
Algunas tareas las crean automáticamente otras partes de B1 y se abren con una tarjeta especial de revisión en lugar de la vista estándar de notas y reasignación: [solicitudes de unirse a un grupo](../groups/group-join-requests.md#approving-from-the-tasks-page), [solicitudes de cambio de perfil](../profile/approving-profile-changes.md) y [solicitudes de eliminación de cuenta](../profile/account-deletion.md) funcionan de esta manera.
:::

## Próximos pasos {#next-steps}

- Haga pasar a las personas por un proceso de varios pasos con [Flujos de trabajo](./workflows.md)
- Use [Flujos de trabajo](./workflows.md) para llevar a las personas por procesos repetibles de forma automática
- Use las tareas junto con los [Planes de servicio](./plans.md) para dar seguimiento a los pendientes de preparación del servicio

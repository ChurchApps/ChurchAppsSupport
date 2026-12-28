---
title: "Ministerios, equipos y tipos de plan"
description: "Configure el área de Servicio en B1 Admin: cree ministerios, agregue equipos de servicio y líderes, cree y edite tipos de plan, y vincule proveedores de contenido antes de crear su primer plan."
---

# Ministerios, equipos y tipos de plan

<div class="article-intro">

Todo en Servicio depende de tres elementos básicos. Un **ministerio** es un departamento, como Alabanza o Niños; es dueño de sus tipos de plan, equipos y proveedores de contenido. Un **equipo de servicio** es un grupo de voluntarios dentro de un ministerio del que se pueden cubrir las posiciones. Un **tipo de plan** es un tipo de servicio recurrente dentro de un ministerio, como "Domingo 9 AM" o "Primaria", y contiene los planes en sí. Configure estos elementos una vez y cada plan semanal se construirá sobre ellos.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Agregue a sus voluntarios al [directorio de personas](../people/adding-people.md)
- Para crear ministerios y equipos necesita el permiso **Editar grupos** (consulte [Roles y permisos](../settings/roles-permissions.md)); los ministerios y equipos son grupos detrás de escena
- Para crear tipos de plan necesita el permiso **Editar planes** o ser líder del ministerio

</div>

## La página de Servicio

Abra el [menú Salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), expanda **Servicio** y haga clic en **Planes**. La página se organiza por ministerio:

- Sus ministerios aparecen como pestañas en la parte superior. Haga clic en una pestaña para trabajar en ese ministerio; su nombre se convierte en el título de la página.
- Si es administrador, el interruptor **Míos** / **Todos** decide qué pestañas ve. **Míos** muestra los ministerios a los que pertenece más cualquier ministerio que todavía no tenga miembros; **Todos** muestra todos los ministerios. Si elige un ministerio al que no pertenece y vuelve a **Míos**, la página le indica *"Sus ministerios están ocultos porque no es miembro. Elija "Todos" arriba para verlos."*
- Cuando su iglesia tiene más de seis ministerios, aparece un cuadro **Buscar un ministerio** para filtrar las pestañas por nombre.
- El ministerio seleccionado muestra tres tarjetas: **Tipos de plan** y **Equipos de servicio** una al lado de la otra, y **Proveedores de contenido** debajo. La tarjeta **Proveedores de contenido** solo se muestra a las personas con el permiso **Editar planes**.

El personal que no es administrador solo ve los ministerios a los que pertenece. Los líderes de un ministerio pueden crear tipos de plan y planes, y administrar el equipo de servicio de ese ministerio, sin el permiso Editar planes. Los demás miembros pueden ver los planes pero no cambiarlos.

## Crear un ministerio

1. En la página de Servicio, haga clic en **Agregar ministerio** en la esquina superior derecha. El formulario **Nuevo ministerio** se abre debajo de las pestañas.
2. Escriba un **Nombre** (por ejemplo, "Alabanza" o "Ministerio infantil").
3. Haga clic en **Agregar**.

Usted se agrega automáticamente como miembro del nuevo ministerio, así que aparece de inmediato en **Míos**. El botón **Agregar ministerio** solo se muestra a las personas con el permiso **Editar grupos**.

### Editar un ministerio y sus líderes

Haga clic en **Editar ministerio** en la parte superior de la página de Servicio para abrir la página del grupo del ministerio. Un ministerio es un grupo con la etiqueta *ministry*, así que lo administra como cualquier otro grupo:

- Agregue o quite al personal y a los voluntarios que pertenecen a él en **Miembros** (consulte [Miembros del grupo](../groups/group-members.md)). Los miembros de un ministerio pueden ver sus planes en B1 Admin, y sus líderes pueden editarlos. Las personas no pueden unirse a un ministerio por sí mismas en B1.church, sin importar lo que diga su configuración de **Enrollment**.
- Haga clic en la estrella (**Hacer líder**) junto a un miembro para marcarlo como líder. Los líderes del ministerio son a quienes B1 notifica cuando un voluntario acepta o rechaza una asignación, cuando una lección programada no pudo recortarse como se esperaba, y cuando se envían las [alertas de posiciones sin cubrir para líderes](./plans.md#leader-gap-alerts). Un paso de llamada de [Confirmación de asignación de servicio](./workflows.md#serving-assignment-confirmations) sin responsable predeterminado también recurre al líder del ministerio.
- Use el botón **Editar** del grupo para cambiar el nombre del ministerio o eliminarlo.

## Crear equipos de servicio {#creating-serving-teams}

Los equipos de servicio son los grupos de voluntarios de los que se cubren las posiciones. Un equipo pertenece a un solo ministerio.

1. Seleccione la pestaña del ministerio en la página de Servicio.
2. En la tarjeta **Equipos de servicio**, haga clic en **Crear equipo de servicio** (o en **Nuevo equipo de servicio** cuando el ministerio ya tenga al menos un equipo). Se abre el formulario **Nuevo equipo**.
3. Escriba un **Nombre** (por ejemplo, "Voces", "Sonido y medios" o "Recibidores") y haga clic en **Agregar**.

La tarjeta enumera cada equipo con su número de **Miembros**. Haga clic en el nombre de un equipo para abrirlo. La página de un equipo muestra dos cosas:

- **Miembros**: busque personas y agréguelas, quítelas o márquelas como líderes con la estrella (**Hacer líder**). Consulte [Miembros del grupo](../groups/group-members.md).
- **Fechas de no disponibilidad**: las fechas en que los miembros indicaron que no pueden servir, con **Agregar no disponibilidad** para que el personal registre una fecha en nombre de un voluntario. Consulte [Fechas de no disponibilidad](./plans.md#block-out-dates).

Cuando agrega una posición a un plan, elige uno de estos equipos como su **Grupo de voluntarios**. Solo los miembros de ese equipo se ofrecen en el cuadro de diálogo **Asignar posición** y los usa **Asignación automática**, así que mantenga los equipos pequeños y específicos (uno para cantantes, otro para sonido, etcétera) en lugar de un gran equipo de "Alabanza".

:::tip
Un equipo puede usarlo cualquier posición de cualquier tipo de plan de su ministerio, así que solo necesita un equipo "Sonido y medios" aunque administre un plan de 9 AM y otro de 11 AM.
:::

## Crear un tipo de plan

Un tipo de plan agrupa los planes de un mismo servicio recurrente. Los recordatorios, las alertas para líderes, las plantillas, los grupos asociados, el feed de señalización y el recorte de lecciones se configuran por tipo de plan.

1. Seleccione la pestaña del ministerio en la página de Servicio.
2. En la tarjeta **Tipos de plan**, haga clic en **Crear tipo de plan** (o en **Agregar tipo de plan** cuando ya exista uno). Se abre el cuadro de diálogo **Agregar tipo de plan**.
3. Escriba el **Nombre del tipo de plan**: el nombre del servicio, como "Domingo por la mañana", "Jóvenes del miércoles" o "Primaria".
4. Haga clic en **Guardar**.

El tipo de plan ahora aparece en la tarjeta con dos enlaces: **Resumen** abre la cuadrícula del [Resumen de planes](./plans-overview.md) para él, y **Editar** vuelve a abrir el cuadro de diálogo. Haga clic en el nombre del tipo de plan para abrir su página.

### La página del tipo de plan

La página del tipo de plan enumera sus planes y es donde empieza la mayor parte del trabajo semanal. En la parte superior:

- **Planes** vuelve a la página de Servicio.
- **Resumen** abre el [Resumen de planes](./plans-overview.md) de este tipo de plan.
- **Grupos asociados** lleva a la sección donde elige qué grupos ven estos planes en la aplicación para miembros (consulte [Asociar grupos con un tipo de plan](./plans.md#associating-groups-with-a-plan-type)).
- **Señalización digital** abre el cuadro de diálogo del feed para los televisores del vestíbulo (consulte [Señalización digital](./digital-signage.md)).
- **Nuevo plan** inicia un plan (consulte [Crear un plan](./plans.md#creating-a-plan)).

Encima de la lista de planes, **Programar lección** abre el menú de lecciones (**Programar lección**, **Programación masiva**, **Aplicar plan de año**; consulte [Programar lecciones](./scheduling-lessons.md)), y **Plantillas** abre las [plantillas de plan](./plan-templates.md) del ministerio. Cambie entre los planes **Próximos** y **Pasados** con las píldoras encima de la tabla. Cada fila muestra el **Nombre** del plan, la **Fecha de servicio** y si tiene un **Orden del servicio**, con un enlace **Editar** que abre la configuración del plan.

### Editar o eliminar un tipo de plan

1. En la tarjeta **Tipos de plan**, haga clic en **Editar** junto al tipo de plan. Se abre el cuadro de diálogo **Editar tipo de plan**.
2. Cambie el **Nombre del tipo de plan** si es necesario.
3. Si se guardó un [recorte de lección](./scheduling-lessons.md#keeping-only-part-of-every-lesson) para este tipo de plan, aparece debajo del nombre una línea como *"Recorte de lección: 4 partes conservadas, guardado el 5 oct (1 oct 2026)"*, con un enlace **Borrar** que lo quita.
4. Expanda **Recordatorios** para configurar los [recordatorios para voluntarios](./plans.md#volunteer-reminders) y las [alertas de posiciones sin cubrir para líderes](./plans.md#leader-gap-alerts) de los planes de este tipo, y haga clic en **Guardar recordatorios** dentro de esa sección.
5. Haga clic en **Guardar** para conservar los cambios, o en **Eliminar** para quitar el tipo de plan después de confirmar.

:::warning
Eliminar un tipo de plan no elimina sus planes uno por uno, pero esos planes dejan de aparecer en cualquier parte de Servicio, y cualquier feed de señalización o programación de FreePlay que apunte al tipo de plan deja de encontrar un plan vigente. Mueva o elimine primero los planes que todavía necesite.
:::

## Vincular proveedores de contenido

La tarjeta **Proveedores de contenido** en la parte inferior de la página de Servicio del ministerio conecta fuentes de currículo y de archivos -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive y OneDrive -- para que las lecciones y los archivos puedan programarse en los planes de este ministerio. Haga clic en **Vincular nuevo proveedor** para conectar uno. La vinculación es por ministerio, así que un ministerio de Jóvenes y uno de Niños vinculan cada uno sus propias cuentas. Consulte [Programar lecciones](./scheduling-lessons.md#link-your-lessonschurch-account) para el paso a paso y para saber qué hacen los botones **Actualizar** y **Desvincular**.

## Quién puede hacer qué

| Tarea | Necesita |
|---|---|
| Agregar un ministerio, agregar un equipo, cambiar el nombre o eliminar cualquiera de los dos, cambiar miembros y líderes | Permiso **Editar grupos** |
| Agregar, editar o eliminar un tipo de plan; crear y editar planes, posiciones, asignaciones, horarios y el orden del servicio | Permiso **Editar planes**, o ser líder del ministerio del plan |
| Registrar fechas de no disponibilidad de un voluntario en la página del equipo | Permiso **Editar planes** |
| Usar las herramientas de edición del Resumen de planes (asignar desde la cuadrícula, Auto-schedule, Email or Text Volunteers) | Permiso **Editar planes** (los líderes del ministerio y los miembros sin él ven la cuadrícula en solo lectura) |
| Vincular o desvincular un proveedor de contenido | Permiso **Editar planes** |

## Artículos relacionados

- [Planes de servicio](./plans.md): cree planes y asigne sus equipos a posiciones
- [Resumen de planes](./plans-overview.md): vea la dotación de personal de un tipo de plan a lo largo de muchas semanas
- [Programar lecciones](./scheduling-lessons.md): vincule proveedores y programe currículo en un tipo de plan
- [Miembros del grupo](../groups/group-members.md): agregue personas a ministerios y equipos
- [Roles y permisos](../settings/roles-permissions.md): otorgue Editar grupos y Editar planes

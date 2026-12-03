---
title: "Creación de calendarios"
description: "Cree un calendario en B1 Admin, conecte grupos o importe archivos .ics, y administre sus eventos, registros y notas desde un solo lugar."
---

# Creación de calendarios

<div class="article-intro">

Crear un calendario en B1 Admin le permite construir una vista seleccionada de eventos al conectar uno o más grupos. Los eventos los administran los líderes de cada grupo dentro de sus grupos, y su calendario muestra esos eventos en un solo lugar. Los administradores con acceso de edición pueden añadir o editar eventos de cualquier grupo. Los líderes de grupo que no son administradores solo pueden administrar los eventos de los grupos que lideran.

</div>

## Video de capacitación {#training-video}

<YouTube id="UM-Wpzfrr-A" title="Creación de calendarios, eventos y reservas de salas en B1" next="Registro a eventos y eventos de pago en B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure los [grupos](../groups/creating-groups.md) cuyos eventos desea incluir en su calendario
- Necesita el permiso **Editar contenido**

</div>

## Crear un calendario nuevo {#creating-a-new-calendar}

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Calendarios** y haga clic en **Calendarios**.
2. Haga clic en **Añadir calendario** en la parte superior de la página. El formulario del nuevo calendario se abre debajo de la lista de calendarios.
3. Introduzca un **Nombre del calendario** (por ejemplo, "Eventos del ministerio juvenil" o "Calendario principal de la iglesia").
4. Haga clic en **Crear** para guardar su nuevo calendario.

Para cambiar el nombre o eliminar un calendario más adelante, pase el cursor sobre su fila en la página de Calendarios y haga clic en **Editar** (o haga clic en **Editar** en la página de detalle del calendario).

## La página de detalle del calendario {#the-calendar-detail-page}

Después de crear un calendario, haga clic en su nombre (o pase el cursor sobre su fila y haga clic en **Administrar eventos**) para abrir la página de detalle. Esta página tiene dos áreas principales:

- **Columna izquierda**: el nombre del calendario con sus acciones (**Nuevo evento**, **Editar**, **Importar .ics**, **Imprimir** y **Código de inserción**), un enlace a las aprobaciones pendientes, y la lista de **Grupos en el calendario** que muestra qué grupos están incluidos en este calendario. Haga clic en **Quitar** junto a un grupo para retirarlo del calendario.
- **Área principal**: la vista de **Eventos del calendario** con los eventos traídos de los grupos conectados, con los botones **Suscribirse** y **Añadir grupo** encima. Use **Hoy**, **Atrás**, **Siguiente** y las vistas **Mes**, **Semana**, **Día** y **Agenda** para moverse. Cada evento se dibuja con el color de su grupo. Los colores se asignan automáticamente, y un grupo conserva el mismo color en todos los calendarios.

Haga clic en **Imprimir** para obtener un mes imprimible. La impresión comienza con el logotipo de fondo claro de su iglesia (de [Apariencia](../website/appearance.md), si configuró uno), el nombre de la iglesia y el nombre del calendario. Los nombres de los eventos ocupan más líneas en lugar de cortarse, y se mantienen los colores de los grupos.

## Conectar grupos {#connecting-groups}

Los grupos que tienen eventos en el calendario aparecen automáticamente en la lista **Grupos en el calendario** de la izquierda de la página de detalle.

1. Haga clic en **Añadir grupo** encima del calendario para asociar un grupo a su calendario.
2. Elija el grupo en **Seleccione un grupo**. La lista incluye todos los grupos regulares de su iglesia (los creados en la página de [Grupos](../groups/creating-groups.md)), no solo los grupos a los que usted pertenece. Los equipos de servicio no aparecen en la lista.
3. Elija **Añadir todos los eventos del grupo**, o **Añadir eventos específicos** y haga clic en cada evento que desee en el pequeño calendario que aparece («Haga clic para añadir»; un evento seleccionado se vuelve verde, y al hacer clic de nuevo se deselecciona). Aquí solo se ofrecen los eventos **públicos** del grupo. Si el grupo no tiene eventos públicos, el cuadro de diálogo dice «No se encontraron eventos».
4. Haga clic en **Guardar**.

Cada evento aparece en el calendario solo una vez. Si añade un grupo completo, cualquiera de sus eventos que ya hubiera añadido uno por uno se integra en la entrada del grupo, y elegir eventos específicos de un grupo que ya está en el calendario no añade nada nuevo. Solo los grupos añadidos completos aparecen en **Grupos en el calendario**.

### Importar un archivo .ics {#importing-an-ics-file}

Use **Importar .ics** para traer eventos desde Google Calendar, Outlook, Apple Calendar, Planning Center o cualquier otro programa que pueda exportar un archivo `.ics`.

1. Exporte el calendario desde el otro programa como un archivo `.ics`.
2. En la página de detalle del calendario, haga clic en **Importar .ics**. Se abre el cuadro de diálogo **Importar calendario .ics**.
3. Elija el **Grupo** al que deben pertenecer los eventos importados. Solo se muestran los grupos regulares.
4. Haga clic en **Elegir archivo .ics** y seleccione el archivo, o pegue el texto del archivo en **O pegue aquí el contenido .ics**.
5. Haga clic en **Importar**. Un mensaje como «Se importaron 42 eventos.» confirma el resultado. Después, **Importar** queda deshabilitado para ese archivo para que no lo importe dos veces; elija otro archivo o grupo para volver a importar.
6. Haga clic en **Cerrar**.

Cada evento conserva del archivo su título, descripción, ubicación, inicio y fin, la marca de todo el día y la regla de repetición. Los eventos sin título se llaman «(sin título)», y se pueden importar hasta 500 eventos de un mismo archivo. Los eventos importados se crean como **Públicos** en el grupo elegido, y el grupo se añade a este calendario (como entrada de grupo completo) para que los eventos aparezcan de inmediato. Si el archivo no contiene eventos, verá «No se encontraron eventos en el archivo.»; si no se puede leer, verá «La importación falló. Revise el contenido del archivo.».

:::info
Importar crea eventos reales en el grupo, exactamente como si un líder los hubiera escrito. Para traer un calendario que sigue cambiando, comparta con las personas un [enlace de suscripción](./curated-calendar.md#sharing-your-calendar) y importe solo una vez.
:::

### Quitar un evento del calendario {#removing-an-event-from-the-calendar}

Haga clic en un evento del calendario y luego en **Quitar del calendario**. Esto solo quita el evento de este calendario; el evento en sí permanece en su grupo. Si el evento está en el calendario porque se añadió todo su grupo, quitarlo elimina de este calendario todos los eventos de ese grupo (los eventos siguen en el grupo). Para eliminar un evento de forma definitiva, bórrelo desde el [calendario del grupo](../groups/group-calendar.md).

:::tip
Conectar grupos a su calendario es una forma eficaz de agregar eventos automáticamente. Cuando un líder de grupo añade un evento a su [grupo](../groups/creating-groups.md), puede aparecer en el calendario de toda la iglesia sin trabajo adicional de su parte.
:::

:::info
Si desea crear un solo calendario que tome eventos de muchos grupos de su iglesia, consulte [Calendario seleccionado](./curated-calendar.md) para un enfoque más simplificado.
:::

## Añadir y editar eventos {#adding-and-editing-events}

Haga clic en **Nuevo evento** en la página de detalle del calendario para añadir un evento, o haga clic en un evento del calendario y luego en **Editar** para cambiarlo. El formulario **Nuevo evento** / **Editar evento** tiene estos campos:

- **Grupo**: el grupo al que pertenece el evento. Se muestran los grupos regulares; los equipos de servicio no aparecen. Si su iglesia tiene [plantillas de eventos](./rooms-resources.md#event-templates), también aparece un cuadro **Plantilla**: elija una para completar el **Título**, la **Descripción**, las **Salas** y los **Recursos**, y para definir **Fin** según la duración de la plantilla (primero defina **Inicio**; la duración se ignora en un evento de todo el día). Elija **(sin plantilla)** para dejar el formulario como está.
- **Título**
- **Foto del evento**: haga clic en **Añadir foto** (o en el recuadro vacío de foto) para elegir o subir una imagen, recortada a un formato amplio de 16:9. Haga clic en **Cambiar foto** para reemplazarla, o en **Quitar foto** para eliminarla. La foto se muestra en la parte superior de la página del evento en su sitio web y como su miniatura cuando un elemento de Calendario muestra **Próximos eventos** (consulte [Mostrar eventos en su sitio web](#showing-events-on-your-website)).
- **Descripción**: se muestra en la página del evento en su sitio web. Se admiten texto en negrita, listas y enlaces.
- **Ubicación**: opcional. Dónde se realiza el evento cuando no es en una de las salas reservadas, por ejemplo «Parque de la ciudad, refugio 3». Se muestra en el cuadro de diálogo del evento en el calendario, bajo **Dónde** en la página del evento en su sitio web, y en las fuentes de calendario y el archivo de calendario del evento.
- **Inicio** y **Fin**, **Se repite** y **Visibilidad** (**Pública** o **Privada**).
- **Todo el día**: actívelo para un evento sin hora fija. **Inicio** y **Fin** cambian a selectores de fecha, y el evento va desde el inicio de su primera fecha hasta el final de su última.
- **Etiquetas**: etiquetas separadas por comas, como `youth, students`. Un elemento de Calendario en su sitio web puede configurarse para mostrar solo eventos con una determinada etiqueta. Es el mismo campo **Etiquetas** que aparece en la configuración de registro del evento.
- **Quién puede ver las notas** y **Quién puede publicar notas**: quién puede leer y añadir a las notas del evento (consulte [Notas del evento](#event-notes)). Elija **Solo personal** (la opción predeterminada), **Líderes de grupo** (líderes del grupo del evento) o **Miembros del grupo** (todas las personas del grupo del evento, incluidos sus líderes).
- **Salas** y **Recursos**: reserve espacio y equipos para el evento. Cada lista muestra solo salas o recursos activos, agrupados bajo sus encabezados de categoría; una sala muestra sus asientos y su descripción debajo de su nombre (por ejemplo, *120 asientos · Proyector y piano*). Marque todos los que necesite. Para un recurso del que su iglesia tiene más de una unidad, aparece un cuadro **Cantidad** debajo de la lista con una nota como *3 disponibles*; escriba cuántos necesita el evento (nunca más de los que tiene). Una vez elegida una sala o recurso, también puede añadir **Preparación (min antes)** y **Limpieza (min después)**, o activar **Ventana de reserva personalizada**; consulte [Reservar una sala o recurso](./availability.md#booking-a-room-or-resource). Antes de guardar, una advertencia enumera cualquier conflicto con otras reservas o bloqueos. Consulte [Salas, recursos y programación](./rooms-resources.md) para configurar salas y recursos.
- **Recordatorios**: expanda esta sección para enviar recordatorios antes del evento. Consulte [Recordatorios de eventos](./event-reminders.md).

**Grupo**, **Título**, **Inicio** y **Fin** son obligatorios para un evento nuevo, y el fin debe ser posterior al inicio. Haga clic en **Guardar**. Para eliminar un evento, ábralo en el editor y haga clic en **Eliminar** (al eliminar un evento recurrente se le pedirá que confirme que se elimine toda la serie).

Un evento que un miembro solicitó desde **Solicitar un evento** en la app de B1 no tiene grupo. Al editarlo (por ejemplo, desde [Aprobaciones](./approvals.md)), **Grupo** muestra **(sin grupo)** y puede guardar sin elegir uno, o elegir un grupo si pertenece a uno.

### Eventos recurrentes {#repeating-events}

Marque **Se repite** para que el evento se repita. Defina primero **Inicio**, porque las opciones de repetición se basan en él. Los campos de recurrencia aparecen debajo de **Etiquetas**:

- **Intervalo** y **Frecuencia**: con qué frecuencia se repite, es decir, cada *n* **Días**, **Semanas** o **Meses**. Por ejemplo, 2 y **Semana** significa cada dos semanas.
- Semanal: botones para los días de la semana (**S M T W T F S**). El día de la semana de la fecha de inicio se elige automáticamente; haga clic en otros para añadirlos.
- Mensual: el cuadro **El** ofrece **Mensual el día** *N* (la misma fecha cada mes) o **Mensual el** *segundo martes* (el mismo día de la semana cada mes, calculado a partir de la fecha de inicio).
- **Termina**: **Nunca**, **El** **Fecha de fin**, o **Después de** un número de **Repeticiones**.

El calendario muestra cada fecha de la serie, y las reservas de salas y recursos se revisan por conflictos en cada fecha. Para cambiar o quitar una sola fecha más adelante, consulte [Cambiar una fecha de un evento recurrente](#changing-one-date-of-a-recurring-event).

### Duplicar un evento {#duplicating-an-event}

Para crear un evento parecido sin volver a escribirlo, haga clic en el evento del calendario y luego en **Duplicar**. Se abre un formulario **Nuevo evento** completado con los datos del original:

- Al título se le añade «(Copia)» al final.
- El inicio y el fin se mueven a la fecha en la que hizo clic. En un evento recurrente, esa es la ocurrencia en la que hizo clic, no la primera fecha de la serie.
- Se copian la descripción, la foto, la ubicación, el grupo, **Todo el día**, la visibilidad, las etiquetas y la configuración de notas.
- Se eligen las mismas salas y recursos, con sus cantidades y cualquier minuto de preparación y limpieza o ventana de reserva personalizada.

La copia no se repite y no tiene recordatorios ni configuración de registro. Cambie lo que necesite y haga clic en **Guardar**. Sus reservas de salas y recursos son solicitudes nuevas, así que las que requieran aprobación van a [Aprobaciones](./approvals.md) como cualquier otra reserva. Si cierra el formulario sin guardar, no se guarda nada.



### Cambiar una fecha de un evento recurrente {#changing-one-date-of-a-recurring-event}

Cuando hace clic en una fecha de un evento que se repite en el calendario y luego en **Editar**, al guardar o eliminar se le pregunta qué fechas cambiar:

- **Solo esta fecha** -- Solo la fecha en la que hizo clic. Al guardar, esa fecha se convierte en un evento único con sus cambios, y el resto de la serie se mantiene igual. Al eliminar, solo se quita esa fecha, y las salas y recursos que reserva la serie quedan libres para esa fecha, de modo que otros eventos pueden reservarlos y el calendario de [Disponibilidad](./availability.md) ya no los muestra como ocupados.
- **Esta y todas las fechas siguientes** -- La serie termina el día anterior a la fecha en la que hizo clic. Al guardar, sus cambios inician una nueva serie desde esa fecha; al eliminar, se quitan las fechas restantes.
- **Todas las fechas** -- La serie completa, como antes.

El formulario muestra la primera fecha de la serie, pero **Solo esta fecha** y **Esta y todas las fechas siguientes** trasladan sus cambios de hora a la fecha en la que hizo clic. Una fecha separada conserva las salas y los recursos de la serie, obtiene sus propias reservas y no copia los recordatorios de la serie. Si abre un evento recurrente sin elegir una fecha (por ejemplo, desde **Aprobaciones**), B1 le pedirá que confirme en su lugar, porque guardar actualiza todas las fechas de la serie.

### Notas del evento {#event-notes}

Cada evento tiene su propio hilo de notas para la planificación y el seguimiento. Haga clic en un evento en la página de detalle del calendario; el cuadro de diálogo muestra los detalles del evento (incluida su **Ubicación**, si tiene una), sus recordatorios y sus **Notas** debajo, con los botones **Editar**, **Duplicar**, **Compartir**, **Administrar registros** y **Quitar del calendario**. Escriba una nota y publíquela para añadirla al hilo.

El personal con permiso para editar contenido o administrar calendarios siempre puede leer y publicar notas del evento. Las configuraciones **Quién puede ver las notas** y **Quién puede publicar notas** del evento determinan si los líderes o miembros del grupo del evento también pueden hacerlo.

### Mostrar eventos en su sitio web {#showing-events-on-your-website}

Para colocar un calendario en su sitio web, añada un elemento **Calendario** a una página y elija este calendario. El elemento puede mostrar un calendario mensual o una cuadrícula de miniaturas de próximos eventos, y puede limitarse a eventos con una sola etiqueta. Los visitantes que hacen clic en un evento abren su propia página de evento. Consulte [Uso del elemento Calendario](../website/page-editor.md#using-the-calendar-element).

## Habilitar el registro a eventos {#enabling-event-registration}

Puede habilitar el registro para cualquier evento del calendario para que los miembros se inscriban a través del sitio web de B1 o de la app móvil.

1. Haga clic en un evento existente del calendario (créelo primero si es necesario) y haga clic en **Administrar registros**. Se abre la página de registro del evento. (El botón **Activar registro** en la página de **Registros** lo lleva a sus calendarios para elegir un evento).
2. Haga clic en **Editar configuración** y luego active **Habilitar registro** en la tarjeta **Configuración de registro**.
3. Configure los ajustes de registro:
   - **Capacidad** (opcional): establezca un número máximo de registros. Déjelo en blanco para ilimitado.
   - **Apertura del registro**: la fecha y hora en que el registro queda disponible.
   - **Cierre del registro**: la fecha y hora en que se cierra el registro.
   - **Etiquetas**: etiquetas separadas por comas (por ejemplo, "jóvenes, retiro, VBS") para ayudar a clasificar los eventos con registro.
   - **Preguntas de registro**: opcionalmente, adjunte un [formulario](../forms/creating-forms.md) para que quienes se registran respondan preguntas adicionales (restricciones alimentarias, talla de camiseta, contacto de emergencia, etc.) como parte de la inscripción. Elija **Ninguno** para omitir las preguntas.
   - **Habilitar lista de espera**: cuando el evento se llena, permita que más personas se unan a una lista de espera en lugar de rechazarlas. Consulte [Registros de pago](./paid-registrations.md#waitlist).
   - **Los miembros pueden cancelar su propio registro**: activado de forma predeterminada. Desactívelo si los miembros deben comunicarse con la iglesia para cancelar.
   - **Permitir pagar después (efectivo o cheque)**: permita que los miembros se registren ahora en un evento de pago y paguen en persona. Consulte [Opciones de pago y cancelación](./paid-registrations.md#payment-and-cancellation-options).
   - **Mensaje de confirmación**: texto sin formato opcional que se añade al correo de confirmación del registro, como indicaciones o qué llevar.
4. Haga clic en **Guardar configuración**.

:::tip
¿Va a configurar el mismo evento otra vez? Haga clic en **Copiar configuración de otro evento** en la parte superior de la tarjeta de configuración para copiar la capacidad, la lista de espera, las etiquetas, las preguntas, los tipos de asistente, las selecciones y los códigos de descuento de un evento anterior. Consulte [Copiar la configuración de otro evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Para los eventos de pago, la misma página de configuración le permite definir **Tipos de asistente** con precio, **Selecciones** opcionales (complementos) y **Códigos de descuento**, con el cobro de pagos a través del proveedor de donaciones de su iglesia. Consulte [Registros de pago](./paid-registrations.md) para la guía completa.

Una vez habilitado el registro, los miembros verán un botón **Registrarse para este evento** al ver el evento en [B1.church o en la App de B1](../../b1-church/events/registering.md). Si adjuntó un formulario, quienes se registran verán un paso de **Preguntas** durante el registro, y sus respuestas se guardan junto con su registro.

:::info
Las preguntas de registro solo funcionan con formularios que **no** estén marcados como Restringidos. Un formulario restringido se omite automáticamente durante el registro en lugar de mostrarse, así que use un formulario no restringido al adjuntar preguntas a un evento.
:::

### Compartir el enlace de un evento {#sharing-an-event-link}

Para invitar a personas que no están en la base de datos de su iglesia, comparta la propia página del evento. Haga clic en el evento del calendario y luego en **Compartir**, o haga clic en **Compartir** en la página de registro del evento. Un cuadro de diálogo muestra el enlace del evento y un código QR: haga clic en el icono de copiar para copiar el enlace, o en **Descargar PNG** para guardar el código QR para un volante o una diapositiva. Cualquier persona con el enlace puede ver el evento, añadirlo a su calendario y, cuando el registro está activado, registrarse como invitado solo con un nombre y un correo electrónico.

Un evento **Privado** permanece fuera del calendario de su sitio, pero aún puede compartirse una vez que active el registro. Un evento privado sin registro no tiene página pública, así que no tiene botón **Compartir**.

En la app de B1, los eventos del calendario de un grupo tienen un enlace **Compartir** que abre la hoja de compartir del teléfono con el mismo enlace.

### Administrar registros {#managing-registrations}

En el menú Jump, elija **Calendarios > Registros** para ver todos los eventos con el registro habilitado y qué tan llenos están; luego haga clic en un evento para trabajar su lista: añada asistentes, filtre por estado o tipo, vea las respuestas, exporte un CSV y cancele, restaure, promueva o elimine registros. La lista requiere el permiso **Ver registros**, y cambiarla requiere el permiso **Editar registros**. Consulte [Administrar registros](./managing-registrations.md) para la guía completa y [Registros de pago](./paid-registrations.md) para pagos y reembolsos.

:::tip
Use la barra de progreso de capacidad en la página de Registros para monitorear qué tan rápido se llenan los eventos. La barra se vuelve roja cuando un evento está en su capacidad o por encima de ella.
:::

## Próximos pasos {#next-steps}

- [Calendario seleccionado](./curated-calendar.md): cree un calendario que tome eventos de varios grupos
- [Administrar registros](./managing-registrations.md): trabaje la lista de registros: añada asistentes, filtre, exporte, cancele, restaure y promueva
- [Registros de pago](./paid-registrations.md): tipos de asistente, selecciones complementarias, códigos de descuento, pagos y listas de espera
- [Recordatorios de eventos](./event-reminders.md): recuerde a los miembros del grupo o a los inscritos antes del evento
- [Guía de registro a eventos](../guides/event-registration.md): guía paso a paso para configurar el registro a eventos
- [Resumen de calendarios](./index.md): regrese al resumen de calendarios

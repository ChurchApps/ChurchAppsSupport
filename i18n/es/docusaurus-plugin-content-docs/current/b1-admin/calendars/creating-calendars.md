---
title: "Crear calendarios"
description: "Cree un calendario en B1 Admin, conecte grupos o importe archivos .ics, y gestione sus eventos, inscripciones y notas desde un solo lugar."
---

# Crear calendarios

<div class="article-intro">

Crear un calendario en B1 Admin le permite armar una vista seleccionada de eventos conectando uno o más grupos. Los eventos son gestionados por los líderes de cada grupo, y su calendario muestra esos eventos en un solo lugar. Los administradores con permiso de edición pueden agregar o editar eventos de cualquier grupo. Los líderes de grupo que no son administradores solo pueden gestionar los eventos de los grupos que lideran.

</div>

## Video de capacitación

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure los [grupos](../groups/creating-groups.md) cuyos eventos desea incluir en su calendario
- Necesita el permiso **Editar contenido**

</div>

## Crear un nuevo calendario

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Calendarios** y haga clic en **Calendarios**.
2. Haga clic en **Agregar calendario** en la parte superior de la página. El formulario del nuevo calendario se abre debajo de la lista de calendarios.
3. Escriba un **Nombre del calendario** (por ejemplo, "Eventos de ministerio juvenil" o "Calendario principal de la iglesia").
4. Haga clic en **Crear** para guardar su nuevo calendario.

Para cambiar el nombre o eliminar un calendario más adelante, pase el cursor sobre su fila en la página Calendarios y haga clic en **Editar** (o haga clic en **Editar** en la página de detalles del calendario).

## La página de detalles del calendario {#the-calendar-detail-page}

Después de crear un calendario, haga clic en su nombre (o pase el cursor sobre su fila y haga clic en **Administrar eventos**) para abrir la página de detalles. Esta página tiene dos áreas principales:

- **Columna izquierda** -- El nombre del calendario con sus acciones (**Nuevo evento**, **Editar**, **Importar .ics**, **Imprimir** y **Código para insertar**), un enlace a cualquier aprobación pendiente, y la lista **Grupos en el calendario** que muestra qué grupos están incluidos en este calendario. Haga clic en **Quitar** junto a un grupo para sacarlo del calendario.
- **Área principal** -- La vista **Eventos del calendario** con los eventos traídos de los grupos conectados, con los botones **Suscribirse** y **Agregar grupo** encima. Use **Hoy**, **Atrás**, **Siguiente** y las vistas **Mes**, **Semana**, **Día** y **Agenda** para moverse. Cada evento se dibuja con el color de su grupo. Los colores se asignan automáticamente, y un grupo mantiene el mismo color en todos los calendarios.

Haga clic en **Imprimir** para obtener un mes imprimible. La impresión comienza con el logotipo de fondo claro de su iglesia (de [Apariencia](../website/appearance.md), si configuró uno), el nombre de la iglesia y el nombre del calendario. Los nombres de los eventos se ajustan en más líneas en lugar de cortarse, y se mantienen los colores de los grupos.

## Conectar grupos

Los grupos que tienen eventos en el calendario aparecen automáticamente en la lista **Grupos en el calendario** en el lado izquierdo de la página de detalles.

1. Haga clic en **Agregar grupo** encima del calendario para asociar un grupo con su calendario.
2. Elija el grupo en **Seleccionar un grupo**. La lista incluye todos los grupos regulares de su iglesia (los grupos creados en la página de [Grupos](../groups/creating-groups.md)), no solo los grupos a los que pertenece. Los equipos de servicio no aparecen en la lista.
3. Elija **Agregar todos los eventos del grupo**, o **Agregar eventos específicos** y haga clic en cada evento que desee en el pequeño calendario que aparece ("Haga clic para agregar"; un evento seleccionado se vuelve verde, y al hacer clic de nuevo se deselecciona). Aquí solo se ofrecen los eventos **públicos** del grupo. Si el grupo no tiene eventos públicos, el cuadro de diálogo dice "No se encontraron eventos".
4. Haga clic en **Guardar**.

Cada evento aparece en el calendario solo una vez. Si agrega un grupo completo, cualquiera de sus eventos que ya haya agregado uno por uno se incorpora a la entrada del grupo, y elegir eventos específicos de un grupo que ya está en el calendario no agrega nada nuevo. Solo los grupos agregados completos aparecen en **Grupos en el calendario**.

### Importar un archivo .ics

Use **Importar .ics** para traer eventos desde Google Calendar, Outlook, Apple Calendar, Planning Center o cualquier otro programa que pueda exportar un archivo `.ics`.

1. Exporte el calendario desde el otro programa como un archivo `.ics`.
2. En la página de detalles del calendario, haga clic en **Importar .ics**. Se abre el cuadro de diálogo **Importar calendario .ics**.
3. Elija el **Grupo** al que deben pertenecer los eventos importados. Solo se muestran los grupos regulares.
4. Haga clic en **Elegir archivo .ics** y seleccione el archivo, o pegue el contenido del archivo en **O pegue aquí el contenido .ics**.
5. Haga clic en **Importar**. Un mensaje como "Se importaron 42 eventos." confirma el resultado. El botón **Importar** queda deshabilitado para ese archivo para que no lo importe dos veces; elija otro archivo o grupo para volver a importar.
6. Haga clic en **Cerrar**.

Cada evento conserva su título, descripción, ubicación, inicio y fin, la marca de todo el día y la regla de repetición del archivo. Los eventos sin título se nombran "(sin título)", y se importan hasta 500 eventos de un archivo. Los eventos importados se crean como **Públicos** en el grupo elegido, y el grupo se agrega a este calendario (como entrada de grupo completo) para que los eventos aparezcan de inmediato. Si el archivo no tiene eventos, verá "No se encontraron eventos en el archivo."; si no se puede leer, "La importación falló. Revise el contenido del archivo."

:::info
Importar crea eventos reales en el grupo, exactamente como si un líder los hubiera escrito. Para traer un calendario que sigue cambiando, indique a las personas que usen un [enlace de suscripción](./curated-calendar.md#sharing-your-calendar) en su lugar, e importe solo una vez.
:::

### Quitar un evento del calendario

Haga clic en un evento del calendario y luego en **Quitar del calendario**. Esto solo quita el evento de este calendario -- el evento en sí sigue en su grupo. Si el evento está en el calendario porque se agregó todo su grupo, quitarlo quita todos los eventos de ese grupo de este calendario (los eventos siguen en el grupo). Para eliminar un evento de forma definitiva, elimínelo desde el [calendario del grupo](../groups/group-calendar.md).

:::tip
Conectar grupos a su calendario es una forma eficaz de reunir eventos automáticamente. Cuando un líder de grupo agrega un evento a su [grupo](../groups/creating-groups.md), puede aparecer en el calendario de toda la iglesia sin ningún trabajo adicional de su parte.
:::

:::info
Si desea crear un solo calendario que tome eventos de muchos grupos de su iglesia, vea [Calendario seleccionado](./curated-calendar.md) para un enfoque más sencillo.
:::

## Agregar y editar eventos {#adding-and-editing-events}

Haga clic en **Nuevo evento** en la página de detalles del calendario para agregar un evento, o haga clic en un evento del calendario y luego en **Editar** para cambiarlo. El formulario **Nuevo evento** / **Editar evento** tiene estos campos:

- **Grupo** -- El grupo al que pertenece el evento. Se muestran los grupos regulares; los equipos de servicio no. Si su iglesia tiene [plantillas de eventos](./rooms-resources.md#event-templates), también aparece un cuadro **Plantilla**: elija una para completar el **Título**, la **Descripción**, las **Salas** y los **Recursos**, y para establecer el **Fin** según la duración de la plantilla (establezca primero el **Inicio**; la duración se ignora en un evento de todo el día). Elija **(sin plantilla)** para dejar el formulario como está.
- **Título**
- **Foto del evento** -- Haga clic en **Agregar foto** (o en el recuadro vacío de la foto) para elegir o subir una imagen, recortada a una forma panorámica de 16:9. Haga clic en **Cambiar foto** para reemplazarla, o en **Quitar foto** para eliminarla. La foto se muestra en la parte superior de la página del evento en su sitio web, y como su miniatura cuando un elemento Calendario muestra **Próximos eventos** (vea [Mostrar eventos en su sitio web](#showing-events-on-your-website)).
- **Descripción** -- Se muestra en la página del evento en su sitio web. Se admiten texto en negrita, listas y enlaces.
- **Ubicación** -- Opcional. El lugar donde se realiza el evento cuando no es en una de sus salas reservadas, por ejemplo "Parque de la ciudad, refugio 3." Se muestra en el cuadro de diálogo del evento en el calendario, bajo **Dónde** en la página del evento en su sitio web, y en los feeds de calendario y el archivo de calendario del evento.
- **Inicio** y **Fin**, **Se repite** y **Visibilidad** (**Público** o **Privado**).
- **Todo el día** -- Actívelo para un evento sin hora fija. **Inicio** y **Fin** cambian a selectores de fecha, y el evento va desde el inicio de su primera fecha hasta el final de su última fecha.
- **Etiquetas** -- Etiquetas separadas por comas, como `jóvenes, estudiantes`. Un elemento Calendario en su sitio web puede configurarse para mostrar solo los eventos con una etiqueta determinada. Es el mismo campo **Etiquetas** que aparece en la configuración de inscripción del evento.
- **Quién puede ver las notas** y **Quién puede publicar notas** -- Quién puede leer y agregar notas al evento (vea [Notas del evento](#event-notes)). Elija **Solo personal** (el predeterminado), **Líderes del grupo** (líderes del grupo del evento) o **Miembros del grupo** (todas las personas del grupo del evento, incluidos sus líderes).
- **Salas** y **Recursos** -- Reserve espacio y equipo para el evento. Cada lista muestra solo las salas o recursos activos, agrupados bajo sus encabezados de categoría; una sala muestra sus asientos y descripción debajo de su nombre (por ejemplo *120 asientos · Proyector y piano*). Marque tantos como necesite. Para un recurso del que su iglesia tiene más de una unidad, aparece un cuadro **Cantidad** debajo de la lista con una nota como *3 disponibles*; ingrese cuántos necesita el evento (nunca más de los que tiene). Una vez elegida una sala o recurso, también puede agregar **Preparación (min antes)** y **Limpieza (min después)**, o activar **Ventana de reserva personalizada** -- vea [Reservar una sala o recurso](./availability.md#booking-a-room-or-resource). Un aviso enumera los conflictos con otras reservas o bloqueos antes de guardar. Vea [Salas, recursos y programación](./rooms-resources.md) para configurar salas y recursos.
- **Recordatorios** -- Expanda esta sección para enviar recordatorios antes del evento. Vea [Recordatorios de eventos](./event-reminders.md).

**Grupo**, **Título**, **Inicio** y **Fin** son obligatorios para un nuevo evento, y el fin debe ser posterior al inicio. Haga clic en **Guardar**. Para eliminar un evento, ábralo en el editor y haga clic en **Eliminar** (al eliminar un evento que se repite se le pide que confirme que se eliminará toda la serie).

Un evento que un miembro solicitó desde **Solicitar un evento** en la aplicación B1 no tiene grupo. Al editarlo (por ejemplo, desde [Aprobaciones](./approvals.md)), **Grupo** muestra **(sin grupo)** y puede guardar sin elegir uno, o elegir un grupo si corresponde a uno.

### Eventos que se repiten {#repeating-events}

Marque **Se repite** para que el evento se repita. Configure primero el **Inicio**, porque las opciones de repetición se basan en él. Los campos de repetición aparecen debajo de **Etiquetas**:

- **Intervalo** y **Frecuencia** -- Con qué frecuencia se repite: cada *n* **Días**, **Semanas** o **Meses**. Por ejemplo, 2 y **Semana** es cada dos semanas.
- Semanal -- Botones para los días de la semana (**D L M X J V S**). El día de la semana de la fecha de inicio se elige automáticamente; haga clic en otros para agregarlos.
- Mensual -- El cuadro **El** ofrece **Mensual el día** *N* (la misma fecha cada mes) o **Mensual el** *segundo martes* (el mismo día de la semana cada mes, calculado a partir de la fecha de inicio).
- **Termina** -- **Nunca**, **El** una **Fecha de fin**, o **Después de** un número de **Repeticiones**.

El calendario dibuja cada fecha de la serie, y las reservas de salas y recursos se revisan en busca de conflictos en cada fecha. Para cambiar o quitar una sola fecha más adelante, vea [Cambiar una fecha de un evento recurrente](#changing-one-date-of-a-recurring-event).

### Duplicar un evento {#duplicating-an-event}

Para crear un evento similar sin volver a escribirlo, haga clic en el evento del calendario y haga clic en **Duplicar**. Se abre un formulario **Nuevo evento** completado con los datos del original:

- Al título se le agrega "(Copia)" al final.
- El inicio y el fin se mueven a la fecha en la que hizo clic. En un evento que se repite, esa es la ocurrencia en la que hizo clic, no la primera fecha de la serie.
- Se copian la descripción, la foto, la ubicación, el grupo, **Todo el día**, la visibilidad, las etiquetas y la configuración de notas.
- Se eligen las mismas salas y recursos, con sus cantidades y los minutos de preparación y limpieza o la ventana de reserva personalizada.

La copia no se repite y no tiene recordatorios ni configuración de inscripción. Cambie lo que necesite y haga clic en **Guardar**. Sus reservas de salas y recursos son nuevas solicitudes, así que las que necesitan aprobación van a [Aprobaciones](./approvals.md) como cualquier otra reserva. No se guarda nada si cierra el formulario sin guardar.

### Cambiar una fecha de un evento recurrente {#changing-one-date-of-a-recurring-event}

Cuando hace clic en una fecha de un evento que se repite en el calendario y luego en **Editar**, al guardar o eliminar se pregunta qué fechas cambiar:

- **Solo esta fecha** -- Solo la fecha en la que hizo clic. Al guardar, esa fecha se convierte en un evento único propio con sus cambios, y el resto de la serie se mantiene igual. Al eliminar, solo se quita esa fecha, y las salas y recursos que la serie reserva quedan libres para esa fecha, de modo que otros eventos puedan reservarlos y el calendario de [Disponibilidad](./availability.md) ya no los muestre como ocupados.
- **Esta y todas las fechas siguientes** -- La serie termina el día antes de la fecha en la que hizo clic. Al guardar, sus cambios inician una nueva serie desde esa fecha; al eliminar, se quitan las fechas restantes.
- **Todas las fechas** -- Toda la serie, como antes.

El formulario muestra la primera fecha de la serie, pero **Solo esta fecha** y **Esta y todas las fechas siguientes** trasladan sus cambios de hora a la fecha en la que hizo clic. Una fecha que se separó conserva las salas y recursos de la serie, obtiene sus propias reservas y no copia los recordatorios de la serie. Si abre un evento recurrente sin elegir una fecha (por ejemplo, desde **Aprobaciones**), B1 le pide que confirme, porque guardar actualiza todas las fechas de la serie.

### Notas del evento {#event-notes}

Cada evento tiene su propio hilo de notas para planificación y seguimiento. Haga clic en un evento en la página de detalles del calendario; el cuadro de diálogo muestra los detalles del evento (incluida su **Ubicación**, si tiene una), sus recordatorios y sus **Notas** debajo, con los botones **Editar**, **Duplicar**, **Compartir**, **Gestionar inscripciones** y **Quitar del calendario**. Escriba una nota y publíquela para agregarla al hilo.

El personal con permiso para editar contenido o administrar calendarios siempre puede leer y publicar notas de eventos. La configuración **Quién puede ver las notas** y **Quién puede publicar notas** del evento decide si los líderes o los miembros del grupo del evento también pueden hacerlo.

### Mostrar eventos en su sitio web {#showing-events-on-your-website}

Para colocar un calendario en su sitio web, agregue un elemento **Calendario** a una página y elija este calendario. El elemento puede mostrar un calendario mensual o una cuadrícula de tarjetas de próximos eventos, y puede limitarse a eventos con una sola etiqueta. Los visitantes que hacen clic en un evento abren su propia página de evento. Vea [Usar el elemento Calendario](../website/page-editor.md#using-the-calendar-element).

## Habilitar la inscripción a eventos {#enabling-event-registration}

Puede habilitar la inscripción para cualquier evento del calendario para que los miembros se registren a través del sitio web de B1 o la aplicación móvil.

1. Haga clic en un evento existente del calendario (créelo primero si es necesario) y haga clic en **Gestionar inscripciones**. Se abre la página de inscripción del evento. (El botón **Activar inscripción** en la página **Inscripciones** lo lleva a sus calendarios para elegir un evento.)
2. Haga clic en **Editar configuración** y luego active **Habilitar inscripción** en la tarjeta **Configuración de inscripción**.
3. Configure las opciones de inscripción:
   - **Capacidad** (opcional) -- Establezca el número máximo de personas. Todas las personas de una inscripción cuentan, así que una familia de cuatro ocupa cuatro lugares. Déjelo en blanco para ilimitado.
   - **Se abre la inscripción** -- La fecha y hora en que la inscripción queda disponible.
   - **Se cierra la inscripción** -- La fecha y hora en que la inscripción se cierra.
   - **Etiquetas** -- Etiquetas separadas por comas (por ejemplo, "jóvenes, retiro, VBS") para ayudar a categorizar los eventos con inscripción.
   - **Preguntas de inscripción** -- Opcionalmente, adjunte un [formulario](../forms/creating-forms.md) para que los inscritos respondan preguntas adicionales (restricciones alimentarias, talla de camiseta, contacto de emergencia, etc.) como parte de su registro. Elija **Ninguno** para omitir las preguntas.
   - **Habilitar lista de espera** -- Cuando el evento se llena, permita que los inscritos adicionales se unan a una lista de espera en lugar de ser rechazados. Vea [Inscripciones pagadas](./paid-registrations.md#waitlist).
   - **Los miembros pueden cancelar su propia inscripción** -- Activado por defecto. Desactívelo si los miembros deben comunicarse con la iglesia para cancelar.
   - **Permitir pagar después (efectivo o cheque)** -- Permita que los miembros se inscriban en un evento de pago ahora y paguen en persona. Vea [Opciones de pago y cancelación](./paid-registrations.md#payment-and-cancellation-options).
   - **Mensaje de confirmación** -- Texto simple opcional que se agrega al correo de confirmación de inscripción, como indicaciones o qué llevar.
4. Haga clic en **Guardar configuración**.

:::tip
¿Va a configurar el mismo evento otra vez? Haga clic en **Copiar configuración de otro evento** en la parte superior de la tarjeta de configuración para copiar la capacidad, la lista de espera, las etiquetas, las preguntas, los tipos de asistente, las selecciones y los códigos de descuento de un evento anterior. Vea [Copiar la configuración de otro evento](./paid-registrations.md#copying-setup-from-another-event).
:::

Para los eventos de pago, la misma página de configuración le permite definir **Tipos de asistente** con precio, **Selecciones** opcionales (complementos) y **Códigos de descuento**, con los pagos cobrados a través del proveedor de donaciones de su iglesia. Vea [Inscripciones pagadas](./paid-registrations.md) para la guía completa.

Una vez habilitada la inscripción, los miembros verán un botón **Inscribirse a este evento** cuando vean el evento en [B1.church o en la aplicación B1](../../b1-church/events/registering.md). Si adjuntó un formulario, los inscritos verán un paso de **Preguntas** durante la inscripción, y sus respuestas se guardan con su inscripción.

:::info
Las preguntas de inscripción solo funcionan con formularios que **no** están marcados como Restringidos. Un formulario restringido se omite automáticamente durante la inscripción en lugar de mostrarse, así que use un formulario no restringido al adjuntar preguntas a un evento.
:::

### Compartir el enlace de un evento {#sharing-an-event-link}

Para invitar a personas que no están en la base de datos de su iglesia, comparta la página propia del evento. Haga clic en el evento del calendario y haga clic en **Compartir**, o haga clic en **Compartir** en la página de inscripción del evento. Un cuadro de diálogo muestra el enlace del evento y un código QR: haga clic en el icono de copiar para copiar el enlace, o haga clic en **Descargar PNG** para guardar el código QR para un volante o diapositiva. Cualquier persona con el enlace puede ver el evento, agregarlo a su calendario y, cuando la inscripción está activada, inscribirse como invitado solo con un nombre y un correo electrónico.

Un evento **Privado** no aparece en el calendario de su sitio, pero aún puede compartirse si la inscripción está activada. Un evento privado sin inscripción no tiene página pública, así que no tiene botón **Compartir**.

En la aplicación B1, los eventos del calendario de un grupo tienen un enlace **Compartir** que abre la hoja de compartir del teléfono con el mismo enlace.

### Gestionar inscripciones

En el menú Jump, elija **Calendarios > Inscripciones** para ver todos los eventos con inscripción habilitada y qué tan llenos están, luego haga clic en un evento para trabajar con su lista: agregar asistentes, filtrar por estado o tipo, ver respuestas, exportar un CSV, y cancelar, restaurar, promover o eliminar inscripciones. La lista requiere el permiso **Ver inscripciones**, y cambiarla requiere **Editar inscripciones**. Vea [Gestionar inscripciones](./managing-registrations.md) para la guía completa y [Inscripciones pagadas](./paid-registrations.md) para pagos y reembolsos.

:::tip
Use la barra de progreso de capacidad en la página Inscripciones para ver qué tan rápido se llenan los eventos. La barra se vuelve roja cuando un evento está en o por encima de su capacidad.
:::

## Próximos pasos

- [Calendario seleccionado](./curated-calendar.md) -- Cree un calendario que tome eventos de varios grupos
- [Gestionar inscripciones](./managing-registrations.md) -- Trabaje la lista: agregue asistentes, filtre, exporte, cancele, restaure y promueva
- [Inscripciones pagadas](./paid-registrations.md) -- Tipos de asistente, selecciones complementarias, códigos de descuento, pagos y listas de espera
- [Recordatorios de eventos](./event-reminders.md) -- Recuerde a los miembros del grupo o a los inscritos antes del evento
- [Guía de inscripción a eventos](../guides/event-registration.md) -- Guía paso a paso para configurar la inscripción a eventos
- [Descripción general de calendarios](./index.md) -- Volver a la descripción general de calendarios

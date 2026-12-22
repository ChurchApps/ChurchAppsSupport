---
title: "Registro en vivo"
description: "Supervise el registro durante un servicio en B1 Admin: vea el número de personas por sala y la asignación de voluntarios, avise a los padres, mueva a los niños entre salas, revise las recogidas, imprima una lista de evacuación y administre las estaciones de registro registradas."
---

# Registro en vivo

<div class="article-intro">

**Registro en vivo** es el centro de supervisión de un servicio que se está celebrando. Muestra el número de personas de cada sala, la capacidad y la asignación de voluntarios de un servicio, y se actualiza cada 15 segundos. Permite avisar a un padre, mover a un niño a otra sala, corregir el tipo de registro, enviar una alerta de emergencia, revisar las recogidas de hoy e imprimir una lista de evacuación. La pestaña **Estaciones** administra las tabletas de registro vinculadas a su iglesia.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure sus [servicios, horarios de servicio y salas](setup.md) y sus [quioscos de registro](check-in.md)
- Para abrir el Registro en vivo se necesitan **Ver personas** y **Ver asistencia** o **Editar asistencia**. Avisar a los padres, mover de sala, corregir tipos y enviar la alerta de emergencia requieren **Editar asistencia**. La pestaña **Estaciones** requiere **Editar configuración de la iglesia**. Consulte [Roles y permisos](../settings/roles-permissions.md)
- Avisar a los padres y la alerta de emergencia requieren un proveedor de mensajes de texto conectado -- consulte [Avisar a un padre y alerta de emergencia](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Abrir el Registro en vivo {#opening-live-check-in}

1. Abra el [menú de salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expanda **Personas** y haga clic en **Asistencia**.
2. Haga clic en **Registro en vivo** en la columna izquierda.
3. Elija el servicio en el menú desplegable **Servicio**. Los servicios que tienen campus muestran el campus después del nombre (por ejemplo, "Domingo por la mañana · Campus Norte"). El primer servicio se selecciona al abrir la página.

La línea junto al menú desplegable muestra cuándo se **Actualizaron** los datos por última vez. La página se actualiza sola cada 15 segundos; haga clic en **Actualizar** para refrescarla de inmediato. Haga clic en el enlace de regreso **Asistencia** para volver al resumen semanal.

Las pestañas de la página son **Salas**, **Familias recientes**, **Historial de recogidas**, **Lista de evacuación** y **Estaciones**. Todas las pestañas, excepto **Estaciones**, muestran solo el servicio seleccionado, correspondiente a hoy.

:::warning
Si la página no puede cargar, muestra **Asistencia no disponible. Actualice antes de usar esta lista.** No confíe en una lista antigua durante una emergencia -- haga clic en **Actualizar** o use su copia de respaldo en papel.
:::

## Salas {#rooms}

La pestaña **Salas** se abre con el número de personas **presentes** (todas las personas registradas en el servicio que aún no han sido recogidas, contadas una sola vez) y una etiqueta con el número de **voluntarios**. Debajo hay una tarjeta por cada sala programada para el servicio:

- **N aquí** -- personas en esta sala para el servicio seleccionado que aún no han sido recogidas.
- **Cerrada**, **Llena**, **N lugares libres** o **Sin límite** -- el estado de la sala según su [capacidad](checkin-safety.md#room-capacity-and-closing-a-room). Una barra se llena a medida que la sala se acerca a su capacidad y se vuelve roja cuando está llena.
- Una línea de asignación como "14 en total / 15 · 2 voluntarios · 1:5 · Faltan 1". **Total** cuenta a todas las personas registradas en la sala hoy, en todos los servicios, que es lo que usa el límite de capacidad. **1:5** es la [proporción de voluntarios](checkin-safety.md#volunteer-ratios) de la sala, y **Faltan N** aparece en rojo cuando la sala no alcanza su proporción o el mínimo de voluntarios.

Haga clic en una tarjeta de sala para ver su lista. Escriba en **Buscar persona** para filtrar por nombre, haga clic en **Configuración del grupo** para abrir el grupo de la sala, o haga clic en **Todas las salas** para volver.

Cada fila de persona muestra el nombre, la sala y el horario del servicio, el tipo de registro y la hora del registro. Las personas con **Editar asistencia** también ven tres botones en cada fila: **Avisar a un padre**, **Mover de sala** y **Corregir tipo**.

### Avisar a un padre {#paging-a-parent}

1. Haga clic en **Avisar a un padre** en la fila del niño.
2. Escriba un **Mensaje** (hasta 480 caracteres). El mensaje se envía a los adultos elegibles del hogar del niño.
3. Haga clic en **Enviar aviso**.

Una nota en la parte superior de la página informa del resultado, por ejemplo "Enviado a 2 teléfonos · 0 fallidos · 1 omitido". Se omiten las personas que se dieron de baja de los mensajes de texto o que no tienen número de celular. Si la página muestra **Entrega no confirmada. Revise el estado de los mensajes de texto antes de volver a enviar.**, revise su proveedor de mensajes de texto antes de volver a enviar, para que los padres no reciban mensajes duplicados.

### Mover a un niño a otra sala {#moving-a-child-to-another-room}

1. Haga clic en **Mover de sala** en la fila de la persona.
2. Si la persona está registrada en más de un horario de servicio, elija cuál cambiar en **Sala actual**.
3. Elija el **Destino**. Solo se muestran las salas que se reúnen en el mismo horario de servicio; las salas marcadas como **Cerrada** o **Llena** no se pueden elegir.
4. Compruebe la edad y el grado del niño frente a la sala de destino y haga clic en **Confirmar traslado**.

El traslado conserva el registro original y el código de recogida. La página confirma con **Sala actualizada. Vuelva a imprimir la etiqueta corregida en la estación.** -- vuelva a imprimir las etiquetas del niño desde una estación de Registro asistido o de Salida (consulte [Volver a imprimir etiquetas](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

El servidor vuelve a comprobar la capacidad y la asignación de voluntarios de la sala de destino antes de guardar. Si la sala se llenó o le faltarían voluntarios, el cuadro de diálogo muestra **Cambio no confirmado. Actualice la lista y revise la capacidad y la asignación.** y no se realiza ningún cambio.

### Corregir el tipo de registro {#correcting-a-check-in-type}

Si alguien se registró con un [tipo](checkin-safety.md#check-in-types) incorrecto -- por ejemplo, un voluntario que se registró como miembro -- haga clic en **Corregir tipo**, elija el tipo correcto (**miembro**, **visitante** o **voluntario**) en **Corregir tipo** y haga clic en **Guardar corrección**. El tipo afecta la asignación de voluntarios de la sala y el conteo de visitantes.

Solo puede cambiar a las personas que todavía están registradas. Si la persona fue recogida mientras el cuadro de diálogo estaba abierto, este muestra **Esta visita ya no está activa.**

## Alerta de emergencia {#emergency-broadcast}

El botón **Alerta de emergencia** en la parte superior de la página (en rojo) envía un mensaje de texto a todos los adultos elegibles de cada hogar con registros activos en el servicio seleccionado. Requiere **Editar asistencia** y solo está disponible en las pestañas **Salas**, **Familias recientes** y **Lista de evacuación** mientras haya alguien registrado.

1. Compruebe que el servicio correcto esté seleccionado en el menú desplegable **Servicio**.
2. Haga clic en **Alerta de emergencia**.
3. Escriba el **Mensaje** (hasta 480 caracteres).
4. Escriba **SEND** en el campo **Escriba SEND para confirmar**. El botón **Enviar alerta** permanece deshabilitado hasta que lo haga.
5. Haga clic en **Enviar alerta**. La página informa a cuántos teléfonos se envió, cuántos fallaron y cuántos se omitieron.

:::warning
Use la alerta solo para emergencias reales, como una evacuación, un cierre de emergencia o un clima severo. Se envía a todos los hogares que tengan a alguien todavía registrado en el servicio.
:::

## Familias recientes {#recent-families}

La pestaña **Familias recientes** enumera a todas las personas que siguen registradas en el servicio, agrupadas por hogar, con los registros más recientes primero. Use **Buscar persona** para filtrar por nombre. En cada fila aparecen los mismos botones **Avisar a un padre**, **Mover de sala** y **Corregir tipo**.

## Historial de recogidas {#pickup-history}

La pestaña **Historial de recogidas** enumera a todas las personas recogidas del servicio seleccionado, de la más reciente a la más antigua. Cada fila añade **Recogido por** con el nombre del adulto que la recogió y la hora de salida. Las recogidas registradas con una autorización del personal muestran **AUTORIZADO:** antes del nombre (consulte [Verificar quién recoge](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Escriba en **Buscar niño o adulto que recoge** para buscar por el nombre del niño o del adulto.
- Elija una **Fecha de recogida** para ver un día anterior. La lista deja de actualizarse automáticamente mientras esté viendo una fecha elegida.

## Lista de evacuación {#evacuation-roster}

La pestaña **Lista de evacuación** enumera a todas las personas registradas en el servicio seleccionado que aún no han sido recogidas, ordenadas por sala y luego por nombre, con la sala, el horario del servicio y el tipo de registro de cada persona. El encabezado muestra el conteo, por ejemplo "42 personas · Domingo por la mañana".

- Haga clic en **Congelar lista** para evitar que la lista cambie mientras la revisa. La línea junto al menú desplegable **Servicio** cambia a **Congelada**. Haga clic en **Reanudar en vivo** para volver a la lista en tiempo real.
- Haga clic en **Imprimir lista** para imprimir solo la lista, con una casilla junto a cada nombre y un encabezado que muestra el servicio, la hora y el número de personas.

Compare a cada persona con el conteo físico de personas. La lista abarca solo el servicio seleccionado, así que imprima una para cada servicio que esté en curso.

## Estaciones {#stations}

La pestaña **Estaciones** aparece para las personas con **Editar configuración de la iglesia**. Enumera cada tableta de registro que se haya [registrado como estación administrada](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) en B1 Checkin, con su nombre, su modo (**Registro propio**, **Registro asistido** o **Salida**), su ID y la hora del **Último contacto**. La lista se actualiza cada 30 segundos. Si no hay ninguna tableta registrada, muestra **No hay estaciones registradas.**

- **Configurar** -- abre **Configurar estación**, donde puede cambiar el **Nombre de la estación** (hasta 60 caracteres) y el **Modo de la estación**. Haga clic en **Guardar**. La tableta recibe el cambio la próxima vez que se comunique con el servidor, aproximadamente cada 15 segundos, y vuelve a la pantalla de inicio de su nuevo modo.
- **Revocar** -- pregunta "¿Revocar *nombre de la estación*?" y advierte que **Este dispositivo perderá el acceso y deberá registrarse de nuevo.** Haga clic en **Revocar acceso**. La tableta cierra sesión la próxima vez que se comunique con el servidor.

:::tip
Termine los registros que estén en curso y vacíe la lista de espera de la tableta antes de cambiar el modo de una estación. Revoque una estación cuando retire o reemplace la tableta: cerrar sesión solo en la tableta no elimina su registro.
:::

Si no se puede confirmar un cambio, el cuadro de diálogo muestra **No se pudo verificar el cambio. Actualice la lista.**

## Artículos relacionados {#related-articles}

- [Asistencia](index.md) -- el resumen semanal y las listas de salas de **Hoy**
- [Seguridad en el registro](checkin-safety.md) -- capacidades, proporciones de voluntarios, tipos de registro y personas autorizadas para recoger
- [Configuración de administrador y PIN del quiosco](../../b1-checkin/getting-started/admin-settings.md) -- modos de estación y registro de una estación en la tableta
- [Salida y seguridad infantil](../../b1-checkin/check-in/checking-out.md) -- el lado del quiosco en la recogida
- [Guía de registro infantil](../guides/childrens-checkin.md)

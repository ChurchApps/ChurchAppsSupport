---
title: "Exportación de datos"
description: "Exporte personas a CSV, listas de miembros de grupos o una copia de seguridad completa de la base de datos de B1 desde B1 Admin, y vea lo que contiene el archivo de copia de seguridad de B1."
---

# Exportación de datos

<div class="article-intro">

B1 Admin le permite exportar los datos de su iglesia para usarlos en hojas de cálculo, compartirlos con su equipo o guardar una copia de seguridad. Ya sea que necesite una lista rápida de nombres y correos electrónicos o una exportación completa de la base de datos, hay opciones para cada necesidad.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Necesita una cuenta activa de B1 Admin con permiso para ver los datos que desea exportar. Consulte [Roles y permisos](roles-permissions.md) si no está seguro de su nivel de acceso.
- Para una exportación completa de la base de datos, necesita acceso al área de **Settings**.

</div>

## Exportar desde la página People {#exporting-from-the-people-page}

La forma más rápida de exportar su directorio es directamente desde la página **People**:

1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), expanda **People** y haga clic en **People**.
2. Use la barra de búsqueda o los filtros para reducir los resultados que desea exportar (o déjela sin filtrar para exportar a todas las personas). Consulte [Búsqueda de personas](searching-people.md) para consejos sobre cómo filtrar.
3. Haga clic en el botón **Export** en el encabezado de la página People.
4. Se descargará a su computadora un archivo CSV llamado `people.csv` con las personas que estén en sus resultados actuales, incluidos su nombre, datos de contacto, dirección, grado y escuela, y otros campos estándar. Si no ha hecho ninguna búsqueda, la exportación incluye todo su directorio, aunque la página solo muestre la primera parte.

Si las columnas **Has Login**, **Login Email** o **Login Created** de la página People están marcadas ([columnas](searching-people.md#customizing-columns)), el archivo también las incluye.

El archivo también tiene una columna por cada [campo personalizado](../settings/custom-fields.md) de su iglesia, colocada después de las columnas estándar y con el nombre del campo como encabezado:

- Los textos y números aparecen tal como se introdujeron, las fechas como fecha corta, los campos Sí/No como *Yes* o *No*, y los campos de opción múltiple como la etiqueta de la opción.
- La celda queda en blanco para quien no tenga valor, y un campo que nadie ha llenado también tiene su columna.
- Un campo personalizado con el mismo nombre que una columna estándar recibe " (custom)" al final de su encabezado. Por ejemplo, un campo personalizado llamado *Grade* se exporta como *Grade (custom)*.
- Un valor que empieza con `=` o `@`, o con `+` o `-` cuando no es un número, recibe una comilla simple (`'`) delante, de modo que Excel y Google Sheets lo muestran como texto en lugar de ejecutarlo como fórmula. Los números de teléfono como *+1 555 0100* no se cambian. Los demás botones **Export** de B1 Admin hacen lo mismo.
- Si B1 no puede cargar los valores de un campo, esa columna se omite y verá *Some custom fields could not be loaded and were left out of the export.*

:::tip
La exportación incluye a todas las personas de sus resultados actuales. Haga una búsqueda, cargue una [Lista guardada](./lists.md) o use primero la búsqueda **Advanced** para exportar solo las personas que necesita.
:::

## Exportación completa de datos desde Settings {#full-data-export-from-settings}

Para una exportación completa de todos sus datos de B1 (no solo de personas), use la herramienta de exportación en Settings:

1. En el menú Jump, elija **Settings > Settings**.
2. Haga clic en el enlace **Import/Export** bajo el nombre de su iglesia, en la parte superior del menú de configuración de la izquierda.
3. En **Choose a data source**, haga clic en la tarjeta **B1 Database**. Elija **Hosted B1** o su propio servidor, inicie sesión si se le pide y haga clic en **Load this church's data**.
4. Revise la vista previa de los datos y haga clic en **Continue to Destination**.
5. En **Data to include**, deje todas las casillas marcadas para una copia de seguridad completa.
6. En **Send it to**, haga clic en **B1 Backup** y luego en **Start Export**.
7. Supervise el progreso de la exportación hasta que terminen todos los pasos.
8. La copia de seguridad se descarga automáticamente como un solo archivo con la fecha en el nombre, por ejemplo `B1Backup-2026-12-24.sqlite`. Búsquelo en su carpeta de descargas.

:::warning
El archivo de copia de seguridad no está cifrado. Contiene datos de contacto, registros de ofrendas y las notas confidenciales que usted puede leer. Guárdelo con el mismo cuidado que sus registros de ofrendas.
:::

### Qué contiene la copia de seguridad {#b1-backup-contents}

- personas (con fotos) y hogares, incluidos los contactos de recogida de los hogares
- notas sobre personas
- campus, servicios y horarios de servicio
- grupos y miembros de grupos
- fotos de grupos, contactos de recogida y formularios
- fondos y donaciones, incluidos los donativos divididos entre varios fondos
- campañas y compromisos
- ofrendas recurrentes, solo como registro
- asistencia
- formularios, preguntas, envíos y respuestas
- campos personalizados y sus valores
- listas guardadas de personas

No contiene inicios de sesión, roles, métodos de pago guardados, configuración de la iglesia y de pagos, mensajes, planes y horarios de servicio, tareas, calendarios, páginas del sitio web, archivos subidos, grupos y formularios archivados, ni listas privadas creadas por otras personas.

**La copia de seguridad solo contiene lo que usted tiene permiso para ver.** Si su rol no cubre algo, B1 Transfer lo enumera en **Left out** antes de exportar, y de nuevo cuando se abre el archivo. Para una copia de seguridad completa, pida a alguien con acceso total que la haga. Una foto o imagen que no se puede descargar se omite y se anota en el archivo.

### Restaurar una copia de seguridad {#restoring-a-backup}

Elija **B1 Backup** como origen y **B1 Database** como destino (consulte [Importar datos](./importing-data.md)). Los hogares, los contactos de recogida y las listas guardadas se reconstruyen junto con las personas. Los filtros de las listas guardadas se apuntan a los grupos, fondos, campus y campos personalizados restaurados. Algunas cosas se restauran de forma distinta:

- **Las ofrendas recurrentes** nunca se importan. Los calendarios existentes siguen activos en el proveedor de pagos. Los donantes que cambien de cuenta de iglesia o de proveedor deben volver a configurar su ofrenda.
- **Las notas** se restauran a nombre de la persona que hace la importación, con el autor original y la fecha en la primera línea.

:::info
Las exportaciones hechas antes del 23 de diciembre de 2026 eran archivos zip de CSV. Aún puede restaurarlas eligiendo **B1 Import Zip** como origen.
:::

### Obtener hojas de cálculo en su lugar {#getting-spreadsheets-instead}

La copia de seguridad es un archivo de base de datos, así que Excel y Google Sheets no pueden abrirlo. Para archivos que puede abrir en una hoja de cálculo, elija **Breeze Export Zip** (personas, etiquetas y ofrendas), **Tithe.ly Export** (personas, grupos y ofrendas) o **CCB / Pushpay Export** (personas y ofrendas) en **Send it to**. Si solo necesita personas, [exporte desde la página de Personas](#exporting-from-the-people-page).

## Exportar el registro de una persona {#exporting-one-persons-record}

El perfil de una persona tiene dos acciones de exportación en la fila de enlaces debajo de su hogar, junto a **Workflow** y **Merge**. Cumplen funciones distintas.

### Exportar (detalles y respuestas de formularios en CSV)

**Export** crea una hoja de cálculo con los detalles de una persona y las respuestas que ha dado en sus [formularios de Personas](../forms/creating-forms.md). Aparece para el personal que puede editar o administrar formularios.

1. Abra el registro de la persona y haga clic en **Export** debajo de su hogar.
2. El cuadro de diálogo **Export** enumera cada formulario de Personas que la persona ha enviado. En **Forms**, desmarque los formularios que quiera omitir, o use **All Forms** para alternarlos todos. La tabla de la derecha muestra una vista previa de cada **Form**, **Question** y **Answer** que se incluirá; escriba en **Search** para buscar una pregunta o respuesta, y las etiquetas sobre la tabla cuentan las *respuestas coincidentes* y los *formularios seleccionados*.
3. Haga clic en **Export**. Si desmarcó todos los formularios, el botón dice **Export without forms** y el archivo solo contiene los datos personales.

El archivo se descarga con el nombre de la persona (por ejemplo, `Jane_Smith_details.csv`). Empieza con una sección **Person** (nombre para mostrar, nombre, segundo nombre, apellido y apodo, correo electrónico, notas para la etiqueta de nombre, número de donante, estado de membresía, género, estado civil, fecha de nacimiento, aniversario, dirección, teléfono de casa, del trabajo y móvil (con extensiones), y si la persona está oculta del directorio de miembros), seguida de una sección por cada formulario con una fila por cada pregunta y su respuesta. Las preguntas de encabezado y de pago se omiten. Las respuestas Sí/No aparecen como *Yes* o *No*, y las fechas se escriben como fechas cortas.

### Exportar datos (lo que B1 guarda, en JSON) {#export-data-what-b1-holds-as-json}

**Export Data** descarga un único archivo JSON con los datos guardados sobre la persona en B1: su registro, hogar, membresías de grupos, asistencia, donativos, notas, documentos y envíos de formularios. Está pensado para solicitudes de acceso a datos personales conforme al RGPD y para entregar a un miembro una copia completa de sus datos. Los mensajes privados se excluyen, porque solo las personas de una conversación pueden leerlos. Solo aparece para los **Domain Admins**, y el mismo botón **Export Data** también está en la sección **Data Management** del formulario de edición de la persona. El archivo se llama `person-data-<id>.json`. Consulte [Uso de las herramientas de gestión de datos](../settings/data-security.md#using-the-data-management-tools).

:::tip
Use **Export** cuando un líder de ministerio necesite las respuestas de registro o de admisión de una persona en una hoja de cálculo. Use **Export Data** cuando la propia persona pida sus datos.
:::

## Exportar datos de grupos {#exporting-group-data}

También puede exportar listas de miembros de grupos individuales. Desde la página **Groups**, abra un grupo y haga clic en el **icono de descarga** para exportar la lista de miembros de ese grupo. Consulte [Miembros del grupo](../groups/group-members.md) para más detalles.

:::info
Los archivos CSV exportados funcionan con todas las principales aplicaciones de hojas de cálculo, incluidas Microsoft Excel, Google Sheets y Apple Numbers.
:::

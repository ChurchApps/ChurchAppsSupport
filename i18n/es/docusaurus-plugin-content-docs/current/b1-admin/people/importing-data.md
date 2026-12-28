---
title: "Importar datos"
description: "Trae personas, grupos, asistencia y donaciones existentes a B1 Admin con la herramienta B1 Transfer, o exporta una copia de seguridad en cualquier momento."
---

# Importar datos

<div class="article-intro">

La herramienta B1 Transfer facilita traer tus datos existentes a B1, ya sea que empieces desde cero con una hoja de cálculo, migres desde otra plataforma de administración de iglesias o importes registros de donaciones. También puede usarse para exportar o respaldar tus datos en cualquier momento.

</div>

## Video de capacitación

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Antes de empezar</h4>

- Necesitas una cuenta activa de B1 Admin con acceso a **Configuración**.
- Ten tus datos exportados y listos desde tu sistema anterior antes de empezar.
- Esta herramienta está pensada para la migración inicial de datos. Si ya llevas un tiempo usando B1, volver a importar podría crear registros duplicados.

</div>

## Acceder a la herramienta de transferencia

1. Inicia sesión en **B1 Admin**.
2. Abre el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), expande **Configuración** y haz clic en **Configuración**.
3. Haz clic en el enlace **Importar/Exportar** debajo del nombre de tu iglesia, en la parte superior del menú de configuración de la izquierda.
4. Esto abrirá la herramienta **B1 Transfer** en una nueva pestaña, en [transfer.b1.church](https://transfer.b1.church).

La herramienta de transferencia le guía por cuatro pasos: Origen, Vista previa, Destino y Transferir.

---

## Paso 1: Elige tu origen

Seleccione de dónde provienen sus datos, o haga clic en **Detect format from file** y deje que la herramienta sugiera uno.

- **B1 Database** — Lee directamente de una iglesia de B1. Elija **Hosted B1** o **My own server**, inicie sesión y luego haga clic en **Load this church's data**. Consulte [Cómo pasar de Hosted B1 a su propio servidor](#moving-servers).
- **B1 Backup** — El archivo `.sqlite` de una exportación de copia de seguridad de B1. Al cargarlo en la **B1 Database** se restaura lo que contiene la copia de seguridad, excepto las ofrendas recurrentes (consulte [Qué contiene la copia de seguridad](./exporting-data.md#b1-backup-contents)). Si el archivo está dañado o no es una copia de seguridad de B1, la herramienta lo indica y no se importa nada. Para probar primero la herramienta, use el enlace para descargar una iglesia de ejemplo.
- **Custom CSV / Excel** — Cualquier archivo CSV o Excel que contenga datos de personas. Después de cargarlo, asignará sus columnas a los campos de B1 antes de continuar con la importación.
- **Archivo ZIP de importación de B1** — Un archivo zip de CSV en el formato anterior de B1. Úselo para restaurar una exportación hecha antes de que las copias de seguridad pasaran a ser un solo archivo `.sqlite` el 23 de diciembre de 2026. Estos zip no tienen notas, campañas, compromisos ni ofrendas recurrentes.
- **Breeze** — Personas, etiquetas (como grupos), contribuciones y notas.
- **Planning Center** — Personas, hogares y donaciones.
- **Tithe.ly** — Personas, transacciones y grupos.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** y **TouchPoint** — Personas y ofrendas.

Puede arrastrar y soltar sus archivos en el área de carga, o hacer clic para buscarlos. Para las demás plataformas, elija los archivos de personas y de ofrendas **juntos**; no es necesario comprimirlos antes. Si un archivo no se puede leer, la herramienta muestra el error en lugar de empezar de nuevo.

---

## Paso 1b: Asigna tus campos (solo CSV / Excel personalizado)

Si seleccionaste **CSV / Excel personalizado**, después de cargar tu archivo la herramienta mostrará una pantalla de asignación de campos antes de pasar a la vista previa.

Cada columna de tu archivo aparece junto con un valor de muestra. Para cada columna, usa el menú desplegable para elegir el campo de B1 correspondiente. La herramienta detecta automáticamente nombres de columna comunes como "First Name", "Email" o "Zip Code", pero debes revisar cada fila y corregir lo que no haya identificado.

Los campos disponibles de B1 incluyen:

- Nombre, Apellidos, Segundo nombre, Apodo, Nombre para mostrar, Título/Prefijo, Sufijo
- Correo electrónico, Teléfono de casa, Teléfono móvil, Teléfono del trabajo
- Dirección línea 1, Dirección línea 2, Ciudad, Estado, Código postal
- Fecha de nacimiento, Aniversario, Género, Estado civil, Estado de membresía
- Rol en el hogar (Head, Spouse, Child), Grade
- Notas para etiqueta de nombre: alergias y otras notas breves que se imprimen en las etiquetas de nombre, de hasta 20 caracteres. Las notas más largas se cortan, y la vista previa le avisa y muestra lo que quedará.
- Nombre del hogar o de la familia — las personas con el mismo valor en este campo se agrupan en un mismo hogar. Asigne esta columna si desea mantener juntas a las familias; compartir un apellido no basta, y quien no tenga valor recibe un hogar propio
- Nombre del grupo: asigna a la persona a un grupo por nombre
- **Campo personalizado (coincidir por nombre)**: guarda la columna en uno de tus [campos personalizados de personas](../settings/custom-fields.md) de la iglesia. Aparece un cuadro de **Nombre del campo de B1**, con el encabezado de la columna ya escrito. Cámbialo por el nombre del campo exactamente como aparece en B1 (no importan las mayúsculas).
- **Respuesta de formulario (campo personalizado)**: guarda el valor de esa columna como un campo personalizado asociado al registro de la persona. Si usas esta opción, se te pedirá que le pongas un nombre al formulario.

Las fechas pueden estar en formatos comunes como `9/17/1994` y se convierten automáticamente. Para los campos personalizados, los campos de Sí/No aceptan valores como Yes, No, Y, N, True, False, 1 y 0, y los campos de opción múltiple aceptan el texto de la opción o su valor.

:::info
Crea tus campos personalizados de personas en B1 Admin (en un [paquete de personalización](../settings/customizations.md)) antes de importar. Cuando termine la importación, el paso **Campos personalizados** enumera los nombres de columna que no coinciden con ningún campo de B1 y cuenta los valores que no se ajustan al tipo del campo. Esos valores se omiten, y el resto de la importación se completa normalmente.
:::

Las columnas que no quieras importar pueden configurarse como **(Omitir)**. Al menos un campo de nombre (Nombre o Apellidos) debe estar asignado antes de continuar.

Haz clic en **Confirmar asignación e importar** para pasar a la vista previa.

---

## Paso 2: Vista previa de tus datos

Después de cargar el archivo, la herramienta muestra una vista previa de todo lo que se importará. Usa las pestañas para revisar cada tipo de dato:

- **Personas**: agrupadas por hogar, con fotos si se incluyeron.
- **Grupos**: organizados por campus, servicio, horario y categoría.
- **Asistencia**: fechas de sesión, grupos y número de visitas.
- **Donaciones**: lotes, fondos, donantes y montos.
- **Formularios**: nombres de formularios y tipos de contenido.

Encima de las pestañas, la herramienta cuenta las **People**, **Households**, **Groups**, **Gifts**, **Attendance** y **Forms** que leyó, y ejecuta un conjunto de comprobaciones. Un cuadro verde significa que nada bloquea la transferencia; un cuadro amarillo enumera las comprobaciones que requieren atención (por ejemplo, donativos cuyo donante no está en el archivo) y cuántas personas parecen posibles duplicados entre sí. Un donativo con un problema, como un monto que falta o montos por fondo que no suman el total del donativo, se identifica por su monto, fecha, donante, lote y fondo para que pueda encontrarlo. Si los donativos vienen de la **B1 Database**, corríjalos en B1 Admin y luego empiece de nuevo desde el primer paso. También indica las columnas que contienen datos que B1 no guardará, así que conserve su archivo original. Si el archivo tiene donativos, **Giving summary** muestra los totales por moneda para que pueda compararlos con su sistema anterior.

Abra **Review and repair records** para corregir problemas sin editar su archivo. Los cambios aquí afectan solo a esta transferencia:

- **Find a person** busca por nombre, correo electrónico o ID. Haga clic en **Possible duplicates** para listar solo las personas que parecen alguien más del archivo.
- Edite el **First name**, **Last name**, **Email** o **Household key** de una persona (las personas con la misma clave se agrupan en un mismo hogar), o haga clic en **Exclude** para dejarla fuera. Excluir a una persona también deja fuera sus regalos, asistencia, membresías de grupos y envíos de formularios.
- **Clean email and phone spacing** quita los espacios sobrantes y pasa los correos electrónicos a minúsculas.
- Si el archivo tiene campus, elija un **Campus** y haga clic en **Keep only this campus's people and related records** para transferir solo un campus. Los regalos anónimos se dejan fuera; las configuraciones compartidas, como los fondos, se mantienen.
- Para los regalos cuyo donante no está en el archivo, elija una persona en **Assign all gifts for missing donor** para asignarle esos regalos.
- **Reset review edits** deshace todo lo anterior.

Para una iglesia muy grande, cada pestaña muestra solo el inicio de los registros. Todos ellos siguen incluidos en la transferencia.

Para comprobar que los datos sobrevivirán al traslado, haga clic en **Test B1 backup**. La herramienta escribe un archivo de copia de seguridad de B1 en su navegador, lo vuelve a leer e informa cualquier diferencia en los conteos o en los totales de donaciones. Haga clic en **Download test backup** para conservar ese archivo.

Revisa esto con cuidado antes de continuar. Si algo no se ve bien, haz clic en **Empezar de nuevo** y corrige tu archivo de origen.

---

## Paso 3: Elige tu destino

En **Data to include**, desmarque lo que no quiera transferir: **People & Households**, **Groups & Members**, **Attendance**, **Donations** o **Forms & Submissions**. Luego, en **Send it to**, seleccione a dónde quiere que vayan los datos:

- **B1 Database** — Importa directamente a una iglesia de B1, en Hosted B1 o en su propio servidor. Después de iniciar sesión, la herramienta revisa sus registros actuales de B1 y muestra **Review changes to** el nombre de su iglesia (consulte [Revisar coincidencias con personas existentes](#reviewing-matches)), y luego un conteo final de los registros que se agregarán. Haga clic en **Iniciar transferencia** para confirmar.
- **Copia de seguridad de B1** — Descarga sus datos, incluidas las fotos, como un solo archivo `.sqlite` que puede restaurarse después. El archivo no está cifrado, así que manténgalo privado. Consulte [Exportar datos](./exporting-data.md#full-data-export-from-settings).
- **Exportación ZIP de Breeze**: convierte tus datos al formato de Breeze.
- **Exportación ZIP de Planning Center**: convierte tus datos al formato de Planning Center.
- **Tithe.ly Export** y **CCB / Pushpay Export** — Convierta sus datos al formato que usan esos sistemas.

Una donación dividida entre varios fondos se escribe como una fila por fondo en los archivos de Breeze, Tithe.ly y CCB / Pushpay, cada una con el monto de ese fondo.

### Revisar coincidencias con personas existentes {#reviewing-matches}

Cuando importa a la **B1 Database**, la herramienta compara cada persona entrante con las personas que ya están en B1 y enumera las coincidencias probables en **Review possible duplicates**. Cada una muestra a la persona entrante y a la existente lado a lado (nombre, correo electrónico, teléfonos, dirección, cumpleaños y hogar) y en qué coincidieron. Un cumpleaños que no coincide se marca en naranja. Para cada persona entrante, elija:

- **Keep both** (el predeterminado) — agrega a la persona entrante como alguien nuevo.
- **Link existing** — usa la persona y el hogar existentes en B1 en lugar de crear uno nuevo. Sus regalos, asistencia y demás registros se asocian a esa persona, y cualquier familiar nuevo y contacto de recogida del archivo se une al hogar de esa persona. Si los familiares vinculados están en hogares distintos de B1, elija cuál usar.
- **Merge blank fields** — vincula como **Link existing** y además completa el teléfono, correo electrónico o cumpleaños de la persona existente donde B1 no tenga dato. No se sobrescribe nada que ya esté en B1, y los valores de campos personalizados no cambian.
- **Skip and exclude related records** — deja fuera a la persona, junto con sus regalos y demás registros.

**Link all unique name and contact matches** vincula a cada persona cuyo nombre y datos de contacto coinciden exactamente con una sola persona de B1. **Reset all** vuelve a **Keep both** para todos. Una línea debajo de la lista suma lo que se vinculará, actualizará y omitirá, y cuántos regalos se excluyen. Si alguna persona se fusionará, marque **Apply the reviewed profile updates. Back up B1 first.** antes de que **Iniciar transferencia** esté disponible.

:::warning
Copiar una iglesia sobre sí misma duplicaría todo. Cuando los datos provienen de una iglesia de B1, la herramienta le pide que elija otro servidor o iglesia como destino.
:::

---

## Paso 4 - Transferir {#step-4---run}

La herramienta procesa la transferencia y muestra el progreso de cada paso:

- Campus, servicios y horarios
- Personas
- Fotos, y las imágenes de grupos, recogida y formularios
- Notas
- Grupos y miembros de grupos
- Donaciones, campañas y compromisos
- Asistencia
- Formularios, preguntas, respuestas y envíos de formularios
- Campos personalizados (cuando asignaste columnas de Campo personalizado)
- Finalizar el archivo o Compresión (cuando el destino es un archivo)

Cuando el destino es **Base de datos de B1**, la tarjeta de progreso se titula **Progreso de importación** y termina con **¡Importación completada!** (o **La importación se completó con errores**). Para destinos de archivo, los mismos mensajes dicen **Exportación**.

:::info
Al restaurar una **Copia de seguridad de B1** o un **Archivo ZIP de importación de B1**, los registros que apuntan a algo que ya no está en el archivo se omiten en lugar de detener la importación: membresías de grupo de personas o grupos que no están en el archivo, asistencia de grupos o personas eliminados, y vínculos entre grupos y horarios de servicio eliminados. Las sesiones de asistencia que nunca estuvieron asociadas a un horario de servicio sí se restauran. Del mismo modo, al exportar, una foto que no se puede descargar o leer se omite para que el paso de **Fotos** continúe.
:::

Después de que termine una importación a la **B1 Database**, **Verify the transfer** compara lo que ahora está en B1 con lo que había antes y con lo que seleccionó. Haga clic en **Check database counts** para ver el conteo esperado y el actual de cada tipo de registro, y los totales de donaciones por moneda, año, donante, fondo, lote y estado. Un resultado verde indica que los conteos, las relaciones y los totales de donaciones coinciden; de lo contrario, revise las diferencias antes de cambiar nada más. **Download count report** guarda la comparación como archivo JSON; incluye IDs de registros y totales de donaciones, así que manténgalo en privado.

**Recent activity on this browser** enumera hasta 20 transferencias recientes (formato, hora y resultado). Es solo un registro: no puede reanudar ni deshacer una ejecución.

Si un paso falla, la transferencia se detiene ahí. En una importación, el mensaje le indica que es posible que algunos registros se hayan guardado y qué lote debe revisar. Revise ese lote en **Configuración > Lotes** de B1 Admin, y deshágalo si es necesario, antes de volver a ejecutar la importación. De lo contrario, podría incorporar personas o donaciones dos veces. **Undo Import** también se ofrece en pantalla para los registros que B1 confirmó antes del fallo.

:::warning
No cierres tu navegador mientras la transferencia está en curso. Espera hasta que todos los pasos aparezcan como completados.
:::

---

## Cómo pasar de Hosted B1 a su propio servidor {#moving-servers}

Puede mover una iglesia de Hosted B1 a un servidor que usted administre, o al revés:

1. En **Choose a data source**, haga clic en **B1 Database** y elija dónde está la iglesia ahora: **Hosted B1** o **My own server**.
2. Para su propio servidor, ingrese su **API address**, normalmente la dirección de su sitio de B1 seguida de `/api`, y haga clic en **Connect**. El servidor debe usar HTTPS.
3. Inicie sesión con su cuenta en ese servidor y luego haga clic en **Load this church's data**.
4. Revise la vista previa y haga clic en **Continue to Destination**.
5. Haga clic en **B1 Database** de nuevo, elija el otro servidor e inicie sesión allí. La iglesia ya debe existir en ese servidor.
6. Revise la información y haga clic en **Iniciar transferencia**. Mantenga la pestaña abierta hasta que termine.

Las fotos de personas y las imágenes de grupos, contactos de recogida y formularios se copian al nuevo servidor. Los inicios de sesión, roles, configuración de pagos, tarjetas guardadas, páginas del sitio web, mensajes y planes no se mueven, y los donantes con donaciones recurrentes deben configurarlas de nuevo.

Si abre la herramienta desde su propio servidor, las opciones dicen **This server**, **Hosted B1** y **Another server**.

---

## Preparar archivos de otras plataformas {#preparing-files-from-other-platforms}

Exporte cada tipo de datos a CSV o Excel y luego elija todos los archivos a la vez en el paso 1. Las columnas pueden estar en cualquier orden, pero conserve la fila de encabezado y las columnas de ID. Para importar fotos, agregue un zip de imágenes con el nombre del ID de cada persona.

| Plataforma | Qué exportar |
|---|---|
| Breeze | **People**, **Tags**, **Contributions** y **Notes**, desde la página de exportación en **Settings**. Conserve los nombres de archivo de Breeze, porque las etiquetas se reconocen por ellos. |
| Planning Center | Una lista de personas (o todas) como CSV, con las columnas **Person ID** y **Household**. Donaciones como CSV, con el **Person ID** del donante. |
| Tithe.ly | Personas, y transacciones con las columnas de nombre, correo electrónico, fecha, monto y fondo visibles. |
| CCB / Pushpay | Individuos y el informe **Transaction Detail**, cada uno con los ID de individuo y familia. Desde Pushpay Giving, exporte **Transactions** con los nombres y correos electrónicos de los donantes. |
| Elvanto | Un informe de personas con **Member ID** y las columnas de familia, y el informe **Transactions** en **Reports > Financial**. Sus donantes se asocian por nombre. |
| FellowshipOne | Informe **P9400** para personas y **G1050** para ofrendas. |
| Realm | Una consulta personalizada como **Individual List (.csv)** con **Individual Id** y **Family Id**, y el informe **Detailed Giving**. |
| Servant Keeper | Personas y contribuciones a Excel, con **Individual ID** en cada una y **Family ID** para personas. Conserve **Account Name**, **Pay Type** y **Batch Date** para las contribuciones. |
| ACS | **Advanced Export** para personas, con **Individual ID** y **Family ID**, y el informe **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** con la opción de campos **Full**, y ofrendas con **User Id**. |
| Subsplash | **Transactions** desde **Giving**. Los donantes se agregan desde este archivo. |
| TouchPoint | La exportación estándar de Excel para personas, con **PeopleId** y **FamilyId**, y los datos de donantes o contribuciones. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch y otros | Una hoja de cálculo de personas, usando **Custom CSV / Excel**. ChurchTrac omite los nombres de columna, así que agregue primero una fila de encabezado. |

Las donaciones se asocian a personas por ID, o por nombre y correo electrónico cuando no hay ID. Un donante con nombre que no está en el archivo de personas se agrega. Los pagos fallidos, anulados y reembolsados se omiten. La vista previa enumera todo lo que se dejó fuera.

:::warning
Estas plataformas le permiten elegir qué columnas exportar y pueden cambiarlas en cualquier momento. Compare el conteo de personas y el **Giving summary** de la vista previa con su sistema anterior antes de transferir.
:::

---

## Después de importar

Una vez completada la transferencia, tómate unos minutos para verificar tus datos:

1. Revisa la página de [Personas](../people/adding-people.md) y verifica algunos perfiles al azar.
2. Confirma que los nombres, correos electrónicos, números de teléfono y direcciones se importaron correctamente.
3. Verifica que las conexiones de los hogares sigan intactas. El rol de cada persona en el hogar (Jefe de familia, Cónyuge, Hijo u Otro) se conserva cuando el origen lo tiene: una copia de seguridad de B1, la columna **householdRole** en un Archivo ZIP de importación de B1, **Family Role** en Breeze o Tithe.ly, **Family Position** en CCB / Pushpay, y la columna que asigne a **Household Role** en un archivo CSV / Excel personalizado. Roles como "Head of Household", "Primary", "Wife" o "Son" se convierten al rol de B1 correspondiente. Las personas sin rol en el archivo se asignan a **Otro**, salvo que un niño marcado como tal en la exportación sigue siendo un hijo; puede cambiar el rol desde el hogar de la persona en la página de [Personas](../people/adding-people.md#managing-households).
4. Revisa los grupos y los registros de ofrendas importados.

Si notas problemas, puedes editar perfiles individuales desde la página de Personas. También puedes volver a ejecutar la herramienta de transferencia para [exportar tus datos](exporting-data.md) como respaldo.

Si la importación en sí salió mal (el archivo equivocado, una columna mal asignada, personas que entraron dos veces), puedes deshacer toda la importación dentro de los 30 días. Cada importación a la **Base de datos de B1** queda registrada como un lote llamado *Importación desde `<origen>` `<fecha>`* en **Configuración > Lotes** de B1 Admin; haz clic en **Deshacer** en él para eliminar todo lo que creó la importación, luego corrige tu archivo y vuelve a ejecutar la importación. Los registros que alguien haya editado desde la importación se conservan. Consulta [Lotes](../settings/batches.md).

Mientras los resultados de una importación siguen en pantalla, B1 Transfer también tiene un botón **Deshacer importación** que elimina los registros que creó la importación, incluidos los que haya editado desde entonces. Si la importación fusionó campos en personas existentes, el botón dice **Undo changes**; esos campos vuelven a sus valores anteriores solo si nadie los ha cambiado desde entonces. No deshaga también el mismo lote de la importación en **Settings > Batches**. Si B1 no puede confirmar que algunos se eliminaron, la herramienta indica cuántos son. Haga clic en **Deshacer importación** de nuevo para reintentar solo esos.

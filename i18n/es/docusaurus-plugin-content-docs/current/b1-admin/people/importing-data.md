---
title: "Importar datos"
description: "Trae personas, grupos, asistencia y donaciones existentes a B1 Admin con la herramienta B1 Transfer, o exporta una copia de seguridad en cualquier momento."
---

# Importar datos

<div class="article-intro">

La herramienta B1 Transfer facilita traer tus datos existentes a B1, ya sea que empieces desde cero con una hoja de cálculo, migres desde otra plataforma de administración de iglesias o importes registros de donaciones. También puede usarse para exportar o respaldar tus datos en cualquier momento.

</div>

## Video de capacitación

<YouTube id="SpPE8bkLFM8" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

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

Selecciona de dónde vienen tus datos. Hay siete opciones:

- **Base de datos de B1**: obtiene datos directamente de tu iglesia en B1. Es útil para hacer una copia de seguridad o convertir tus datos a otro formato. Debes haber iniciado sesión para usar esta opción.
- **Archivo ZIP de importación de B1**: un archivo zip en el formato propio de B1. Se usa principalmente para restaurar una exportación anterior de B1. Cargar un archivo ZIP de exportación de B1 en la **Base de datos de B1** restaura todo lo que contiene la exportación (consulta [Exportar datos](./exporting-data.md#full-data-export-from-settings)). Si el archivo no se puede leer, la herramienta muestra el error en lugar de empezar de nuevo.
- **Archivo ZIP de importación de Breeze**: un archivo zip que contiene archivos exportados desde Breeze ChMS.
- **Archivo ZIP de Planning Center**: un archivo zip o CSV exportado desde Planning Center.
- **CSV / Excel personalizado**: cualquier archivo CSV o Excel que contenga datos de personas. Después de cargarlo, asignarás tus columnas a los campos de B1 antes de continuar con la importación.
- **CSV de Tithe.ly**: un archivo de exportación de personas o de ofrendas de Tithe.ly (se aceptan formatos CSV o Excel).
- **CSV de CCB / Pushpay**: una exportación CSV de personas o de ofrendas de Church Community Builder o Pushpay.

Puedes arrastrar y soltar tu archivo en el área de carga, o hacer clic para buscarlo.

---

## Paso 1b: Asigna tus campos (solo CSV / Excel personalizado)

Si seleccionaste **CSV / Excel personalizado**, después de cargar tu archivo la herramienta mostrará una pantalla de asignación de campos antes de pasar a la vista previa.

Cada columna de tu archivo aparece junto con un valor de muestra. Para cada columna, usa el menú desplegable para elegir el campo de B1 correspondiente. La herramienta detecta automáticamente nombres de columna comunes como "First Name", "Email" o "Zip Code", pero debes revisar cada fila y corregir lo que no haya identificado.

Los campos disponibles de B1 incluyen:

- Nombre, Apellidos, Segundo nombre, Apodo, Nombre para mostrar, Título/Prefijo, Sufijo
- Correo electrónico, Teléfono de casa, Teléfono móvil, Teléfono del trabajo
- Dirección línea 1, Dirección línea 2, Ciudad, Estado, Código postal
- Fecha de nacimiento, Aniversario, Género, Estado civil, Estado de membresía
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

Encima de las pestañas, la herramienta cuenta las **People**, **Households**, **Groups**, **Gifts**, **Attendance** y **Forms** que leyó, y ejecuta un conjunto de comprobaciones. Un cuadro verde significa que nada bloquea la transferencia; un cuadro amarillo enumera las comprobaciones que requieren atención (por ejemplo, regalos cuyo donante no está en el archivo) y cuántas personas parecen posibles duplicados entre sí. Si el archivo tiene regalos, **Giving summary** muestra los totales por moneda para que pueda compararlos con su sistema anterior.

Abra **Review and repair records** para corregir problemas sin editar su archivo. Los cambios aquí afectan solo a esta transferencia:

- **Find a person** busca por nombre, correo electrónico o ID. Haga clic en **Possible duplicates** para listar solo las personas que parecen alguien más del archivo.
- Edite el **First name**, **Last name**, **Email** o **Household key** de una persona (las personas con la misma clave se agrupan en un mismo hogar), o haga clic en **Exclude** para dejarla fuera. Excluir a una persona también deja fuera sus regalos, asistencia, membresías de grupos y envíos de formularios.
- **Clean email and phone spacing** quita los espacios sobrantes y pasa los correos electrónicos a minúsculas.
- Si el archivo tiene campus, elija un **Campus** y haga clic en **Keep only this campus's people and related records** para transferir solo un campus. Los regalos anónimos se dejan fuera; las configuraciones compartidas, como los fondos, se mantienen.
- Para los regalos cuyo donante no está en el archivo, elija una persona en **Assign all gifts for missing donor** para asignarle esos regalos.
- **Reset review edits** deshace todo lo anterior.

Para comprobar que los datos sobrevivirán al traslado, haga clic en **Test B1 archive**. La herramienta escribe un zip de B1 en su navegador, lo vuelve a leer e informa cualquier diferencia en los conteos o en los totales de donaciones. Haga clic en **Download test archive** para conservar ese zip.

Revisa esto con cuidado antes de continuar. Si algo no se ve bien, haz clic en **Empezar de nuevo** y corrige tu archivo de origen.

---

## Paso 3: Elige tu destino

Selecciona a dónde quieres que vayan los datos:

- **B1 Database** — Importa directamente a la base de datos B1 de su iglesia. Después de seleccionar esta opción, la herramienta revisa sus registros actuales de B1 y muestra **Review changes to** el nombre de su iglesia (consulte [Revisar coincidencias con personas existentes](#reviewing-matches)), y luego un conteo final de los registros que se agregarán. Haga clic en **Iniciar transferencia** para confirmar.
- **Archivo ZIP de exportación de B1**: descarga tus datos como un archivo zip en formato B1 que más adelante puedes restaurar con **Archivo ZIP de importación de B1**. Es útil para copias de seguridad.
- **Exportación ZIP de Breeze**: convierte tus datos al formato de Breeze.
- **Exportación ZIP de Planning Center**: convierte tus datos al formato de Planning Center.
- **Tithe.ly Export** y **CCB / Pushpay Export** — Convierta sus datos al formato que usan esos sistemas.

Una donación dividida entre varios fondos se escribe como una fila por fondo en los archivos de Breeze, Tithe.ly y CCB / Pushpay, cada una con el monto de ese fondo.

### Revisar coincidencias con personas existentes {#reviewing-matches}

Cuando importa a la **B1 Database**, la herramienta compara cada persona entrante con las personas que ya están en B1 y enumera las coincidencias probables en **Review possible duplicates**. Cada una muestra a la persona entrante y a la existente lado a lado (nombre, correo electrónico, teléfonos, dirección, cumpleaños y hogar) y en qué coincidieron. Un cumpleaños que no coincide se marca en naranja. Para cada persona entrante, elija:

- **Keep both** (el predeterminado) — agrega a la persona entrante como alguien nuevo.
- **Link existing** — usa la persona y el hogar existentes en B1 en lugar de crear uno nuevo. Sus regalos, asistencia y demás registros se asocian a esa persona.
- **Merge blank fields** — vincula como **Link existing** y además completa el teléfono, correo electrónico o cumpleaños de la persona existente donde B1 no tenga dato. No se sobrescribe nada que ya esté en B1, y los valores de campos personalizados no cambian.
- **Skip and exclude related records** — deja fuera a la persona, junto con sus regalos y demás registros.

**Link all unique name and contact matches** vincula a cada persona cuyo nombre y datos de contacto coinciden exactamente con una sola persona de B1. **Reset all** vuelve a **Keep both** para todos. Una línea debajo de la lista suma lo que se vinculará, actualizará y omitirá, y cuántos regalos se excluyen. Si alguna persona se fusionará, marque **Apply the reviewed profile updates. Back up B1 first.** antes de que **Iniciar transferencia** esté disponible.

:::warning
El origen y el destino no pueden ser el mismo formato. Si coinciden, la herramienta te advertirá para evitar duplicar los datos por error.
:::

---

## Paso 4 - Transferir {#step-4---run}

La herramienta procesa la transferencia y muestra el progreso de cada paso:

- Campus, servicios y horarios
- Personas
- Fotos
- Grupos y miembros de grupos
- Donaciones
- Asistencia
- Formularios, preguntas, respuestas y envíos de formularios
- Campos personalizados (cuando asignaste columnas de Campo personalizado)
- Compresión (solo para destinos de archivo zip)

Cuando el destino es **Base de datos de B1**, la tarjeta de progreso se titula **Progreso de importación** y termina con **¡Importación completada!** (o **La importación se completó con errores**). Para destinos de archivo zip, los mismos mensajes dicen **Exportación**.

:::info
Al restaurar un **Archivo ZIP de importación de B1**, los registros que apuntan a algo que ya no está en el archivo se omiten en lugar de detener la importación: membresías de grupo de personas o grupos que no están en el zip, asistencia de grupos o personas eliminados, y vínculos entre grupos y horarios de servicio eliminados. Las sesiones de asistencia que nunca estuvieron asociadas a un horario de servicio sí se restauran. Del mismo modo, al exportar, una foto que no se puede descargar o leer se omite para que el paso de **Fotos** continúe.
:::

Después de que termine una importación a la **B1 Database**, **Verify the transfer** compara lo que ahora está en B1 con lo que había antes y con lo que seleccionó. Haga clic en **Check database counts** para ver el conteo esperado y el actual de cada tipo de registro, y los totales de donaciones por moneda, año, donante, fondo, lote y estado. Un resultado verde indica que los conteos, las relaciones y los totales de donaciones coinciden; de lo contrario, revise las diferencias antes de cambiar nada más. **Download count report** guarda la comparación como archivo JSON; incluye IDs de registros y totales de donaciones, así que manténgalo en privado.

**Recent activity on this browser** enumera hasta 20 transferencias recientes (formato, hora y resultado). Es solo un registro: no puede reanudar ni deshacer una ejecución.

Si un paso falla, la transferencia se detiene ahí. En una importación, el mensaje le indica que es posible que algunos registros se hayan guardado y qué lote debe revisar. Revise ese lote en **Configuración > Lotes** de B1 Admin, y deshágalo si es necesario, antes de volver a ejecutar la importación. De lo contrario, podría incorporar personas o donaciones dos veces.

:::warning
No cierres tu navegador mientras la transferencia está en curso. Espera hasta que todos los pasos aparezcan como completados.
:::

---

## Preparar un archivo ZIP de importación de Breeze

1. En Breeze, ve a **Settings** (Configuración) y haz clic en **Export** (Exportar) en la barra lateral izquierda.
2. Exporta tres archivos separados: **People** (Personas), **Tags** (Etiquetas) y **Contributions** (Contribuciones).
3. Selecciona los tres archivos, haz clic derecho y compímelos en un único archivo zip.
   - En una Mac: selecciona los archivos, haz clic derecho y elige **Comprimir**.
   - En una PC: selecciona los archivos, haz clic derecho, elige **Enviar a** y luego **Carpeta comprimida (en zip)**.
4. Sube el archivo zip usando la opción **Archivo ZIP de importación de Breeze** del Paso 1.

La importación de Breeze transfiere automáticamente a las personas, los grupos (etiquetas) y los registros de donaciones.

---

## Preparar una exportación de Planning Center

1. Inicia sesión en Planning Center y abre el producto **People** (Personas).
2. En la barra lateral izquierda, haz clic en **Lists** (Listas) y crea una lista que incluya a todas las personas que quieras traer. (Si ya tienes una lista de toda tu congregación, usa esa).
3. Abre la lista y usa su opción de **export** (exportar) para descargar tus personas como archivo **CSV**. Incluye los campos que quieras conservar: nombre, correo electrónico, teléfono, dirección, fecha de nacimiento, género y estado de membresía se asignan todos a B1.
4. Si Planning Center te entrega más de un archivo, selecciónalos todos, haz clic derecho y compímelos en un único zip.
   - En una Mac: selecciona los archivos, haz clic derecho y elige **Comprimir**.
   - En una PC: selecciona los archivos, haz clic derecho, elige **Enviar a** y luego **Carpeta comprimida (en zip)**.
5. Sube el CSV o el zip usando la opción **Archivo ZIP de Planning Center** del Paso 1.

Después de cargarlo, continúa a la vista previa y confirma que tus personas y hogares se ven bien antes de ejecutar la importación.

---

## Preparar una exportación de Tithe.ly

1. En Tithe.ly, exporta tus datos de **People** (Personas) como archivo CSV o Excel. También puedes exportar un archivo aparte de **Giving** (Ofrendas) si quieres traer registros de donaciones.
2. La herramienta detectará automáticamente si el archivo contiene datos de personas o de ofrendas según los nombres de las columnas.
3. Sube el archivo usando la opción **CSV de Tithe.ly** del Paso 1.

:::info
Las exportaciones de Tithe.ly se importan de a un archivo a la vez. Ejecuta el proceso dos veces si necesitas importar por separado a las personas y los registros de ofrendas.
:::

---

## Preparar una exportación de CCB o Pushpay

1. En Church Community Builder o Pushpay, exporta tus datos de **People** (Personas) como archivo CSV. También puedes exportar un archivo aparte de ofrendas o contribuciones.
2. La herramienta detectará automáticamente si el archivo contiene datos de personas o de ofrendas según los nombres de las columnas.
3. Sube el archivo usando la opción **CSV de CCB / Pushpay** del Paso 1.

---

## Después de importar

Una vez completada la transferencia, tómate unos minutos para verificar tus datos:

1. Revisa la página de [Personas](../people/adding-people.md) y verifica algunos perfiles al azar.
2. Confirma que los nombres, correos electrónicos, números de teléfono y direcciones se importaron correctamente.
3. Verifica que las conexiones de los hogares sigan intactas. El rol de cada persona en el hogar (Jefe de familia, Cónyuge, Hijo u Otro) se conserva cuando el origen lo tiene: la columna **householdRole** en un Archivo ZIP de importación de B1, **Family Role** en Breeze o Tithe.ly, y **Family Position** en CCB / Pushpay. Roles como "Head of Household", "Primary", "Wife" o "Son" se convierten al rol de B1 correspondiente. Las importaciones de Planning Center y de CSV / Excel personalizado no tienen columna de rol, así que esas personas se asignan a **Otro**; puedes cambiar el rol desde el hogar de la persona en la página de [Personas](../people/adding-people.md#managing-households).
4. Revisa los grupos y los registros de ofrendas importados.

Si notas problemas, puedes editar perfiles individuales desde la página de Personas. También puedes volver a ejecutar la herramienta de transferencia para [exportar tus datos](exporting-data.md) como respaldo.

Si la importación en sí salió mal (el archivo equivocado, una columna mal asignada, personas que entraron dos veces), puedes deshacer toda la importación dentro de los 30 días. Cada importación a la **Base de datos de B1** queda registrada como un lote llamado *Importación desde `<origen>` `<fecha>`* en **Configuración > Lotes** de B1 Admin; haz clic en **Deshacer** en él para eliminar todo lo que creó la importación, luego corrige tu archivo y vuelve a ejecutar la importación. Los registros que alguien haya editado desde la importación se conservan. Consulta [Lotes](../settings/batches.md).

Mientras los resultados de una importación siguen en pantalla, B1 Transfer también tiene un botón **Deshacer importación** que elimina los registros que creó la importación, incluidos los que haya editado desde entonces. Si la importación fusionó campos en personas existentes, el botón dice **Undo changes**; esos campos vuelven a sus valores anteriores solo si nadie los ha cambiado desde entonces. No deshaga también el mismo lote de la importación en **Settings > Batches**. Si B1 no puede confirmar que algunos se eliminaron, la herramienta indica cuántos son. Haga clic en **Deshacer importación** de nuevo para reintentar solo esos.

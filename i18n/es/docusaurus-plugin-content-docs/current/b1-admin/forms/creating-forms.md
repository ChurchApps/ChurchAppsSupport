---
title: "Crear formularios"
description: "Cree formularios personalizados en B1 Admin para inscripciones a eventos, encuestas y tarjetas de visitantes, y luego compártalos por enlace, código QR o impresos."
---

# Crear formularios

<div class="article-intro">

Cree formularios personalizados para recopilar información de su congregación. Puede crear formularios para inscripciones a eventos, encuestas, tarjetas de visitantes, solicitudes de membresía y más. Los formularios pueden vincularse a personas de su base de datos o usarse como páginas independientes con su propia URL pública.

</div>

## Video de capacitación

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Para los formularios de **Personas** (vinculados a registros de personas), primero necesita [personas en su base de datos](../people/adding-people.md).
- Para los formularios que cobran **pagos**, debe tener [Stripe configurado para donaciones en línea](../donations/online-giving-setup.md).

</div>

## Crear un formulario nuevo

1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), expanda **People** y haga clic en **Forms**.
2. Haga clic en **Add Form**.
3. Escriba un **nombre** para su formulario.
4. Elija el tipo de formulario en el menú desplegable **Associate With** (el texto de ayuda dice "People forms are filled in from a person's record. Choose Stand Alone to get a shareable link."):
   - **People** — Asocia las respuestas con [registros de personas](../people/adding-people.md) de su base de datos. Los formularios de People se completan a partir del registro de una persona, por lo que no reciben un enlace para compartir.
   - **Stand Alone** — Crea un formulario independiente con su propia URL pública, ideal para inscripciones externas. Solo los formularios Stand Alone ofrecen una [foto de encabezado](#adding-a-header-photo), un [código QR](#sharing-a-form-with-a-qr-code), un [grupo vinculado](#linking-a-form-to-a-group) y **Create a person record from submissions**.
5. En el caso de un formulario Stand Alone, puede completar ahora o más adelante el resto de sus [propiedades](#configuring-form-properties).
6. Haga clic en **Save** para crear el formulario.

Su nuevo formulario aparecerá en la lista. Haga clic en él para empezar a agregar preguntas.

## Imprimir un formulario en blanco {#printing-a-blank-form}

¿Necesita una copia en papel para entregar -- por ejemplo, una tarjeta de visitante en la mesa de bienvenida, o un formulario que alguien sin acceso a internet pueda llenar a mano? Haga clic en **Print** junto a un formulario en la lista principal de Forms para abrir una vista previa de **Print Form** y luego haga clic en **Print**. Los campos en blanco se imprimen con una línea o una casilla para cada pregunta, para que las personas puedan completarlos a mano: un recuadro para las preguntas **Text Area**, casillas **Yes** y **No** para las preguntas **Yes/No**, un círculo por cada opción en **Multiple Choice** y un cuadrado por cada opción en **Checkbox**. Las preguntas obligatorias se marcan con un asterisco, y las preguntas de **Payment** no aparecen en la copia en papel, ya que solo pueden pagarse en línea. En la parte superior de la página aparece el logotipo de su iglesia (el **Light Background Logo** de [Website > Appearance](../website/appearance.md), si ha subido uno) con el nombre de su iglesia debajo, y luego el nombre del formulario. No hay otras opciones de impresión: se imprime el formulario completo o nada.

## Compartir un formulario con un código QR {#sharing-a-form-with-a-qr-code}

Los formularios Stand Alone tienen un enlace **QR Code** junto a ellos en la lista principal de Forms (los formularios archivados no lo tienen). Haga clic en él para abrir un código QR de la URL pública del formulario, con el enlace mostrado debajo. Haga clic en **Download PNG** para guardar el código como imagen y imprimirlo en boletines o mostrarlo en diapositivas. Quien lo escanee abrirá el formulario en su teléfono.

Para mostrar un formulario Stand Alone dentro de un sitio web que usted aloja fuera de B1, abra el formulario, haga clic en **Embed code** y siga [Incrustar B1 en su propio sitio web](../website/embedding.md).

## Agregar preguntas {#adding-questions}

1. Abra su formulario y vaya a la pestaña **Questions**.
2. Haga clic en **Add Question**.
3. Seleccione un **Field Type**:
   - **Heading** — Un título de sección que divide un formulario largo en partes (vea [Agregar encabezados de sección](#adding-section-headings))
   - **Textbox** — Para respuestas cortas de texto
   - **Whole Number** y **Decimal** — Para números
   - **Date** — Para seleccionar fechas
   - **Yes/No** — Para una respuesta de sí o no
   - **Email** — Para direcciones de correo electrónico
   - **Phone Number** — Para números de teléfono
   - **Text Area** — Para respuestas más largas
   - **Multiple Choice** — Para elegir una de varias opciones
   - **Checkbox** — Para marcar cualquier cantidad de opciones
   - **Payment** — Para cobrar pagos
   - **File Upload** — Para un documento o una foto, como una licencia de conducir (vea [Recopilar archivos](#collecting-files)). Solo aparece cuando su iglesia ha conectado su propio almacenamiento.
4. Escriba un **Title** y una **Description** opcional para la pregunta. La descripción aparece debajo de la pregunta cuando las personas llenan el formulario, así que úsela para dar pistas como "Include any allergies we should know about." Las descripciones pueden tener hasta 255 caracteres y admiten Markdown: `**negrita**`, `*cursiva*`, listas y enlaces como `[nuestra política](https://example.com)`.
5. Complete los campos adicionales del tipo que eligió:
   - Para preguntas de texto, número, fecha, correo electrónico y teléfono, un **Placeholder** opcional muestra un texto de ejemplo dentro del cuadro vacío.
   - Para **Multiple Choice** y **Checkbox**, agregue cada opción en **Choices**: escriba un **Value** (lo que se guarda) y un **Text** (lo que ven las personas), y luego haga clic en el botón de agregar. Haga clic en el icono de eliminar para quitar una opción. Las opciones se muestran en el orden en que aparecen en la lista: use las flechas arriba y abajo de una fila para moverla, o, cuando haya dos o más, haga clic en **Sort A–Z** en la parte superior de la lista para ordenarlas alfabéticamente por su texto (los números se ordenan numéricamente, así que 2 va antes que 10). El nuevo orden se guarda con la pregunta.
   - Para **Payment**, elija el **Fund** al que va el dinero y el **Amount**. Marque **Let the respondent choose the amount** para que ese monto sea una sugerencia que la persona que llena el formulario puede cambiar; si introduce 0, el formulario se envía sin pago.
6. Marque **Require an answer for this question** si el campo es obligatorio. (Las preguntas de pago no tienen esta opción).
7. Haga clic en **Save**.
8. Repita para agregar más preguntas.

La pestaña **Questions** muestra cada pregunta con su tipo y si es obligatoria. Haga clic en el título de una pregunta para editarla, o haga clic en **Delete** dentro del formulario de la pregunta y confirme para eliminarla. Use las flechas **Move up** y **Move down** de una fila para cambiar el orden en que aparecen las preguntas.

Para agregar una pregunta parecida a una que ya tiene, haga clic en el icono de copiar (**Duplicate question**) en su fila. La copia, con el mismo tipo, descripción y opciones, se coloca justo debajo de la original con "(copy)" después de su título, y se abre para editarla para que cambie lo que necesite.

:::warning
El tipo de campo **Payment** requiere que Stripe esté configurado. Si todavía no ha configurado las donaciones en línea, vea [Configuración de donaciones en línea](../donations/online-giving-setup.md) antes de agregar campos de pago. Las personas que paguen en un formulario sin iniciar sesión deben marcar la casilla **I'm not a robot** antes de que se acepte la tarjeta.
:::

### Mostrar una pregunta solo cuando corresponda {#conditional-questions}

Puede mantener un formulario corto mostrando una pregunta solo después de que alguien dé una respuesta determinada; por ejemplo, preguntar "¿Cuáles son las alergias?" solo cuando se responde **Sí** a "¿Su hijo tiene alergias?".

1. Coloque primero la pregunta que decide. Solo se pueden usar como condición las preguntas que estén antes en la lista.
2. Haga clic en el título de la pregunta que quiere ocultar hasta que se necesite (o agregue una nueva).
3. En **Condition**, elija la pregunta anterior. Las preguntas de tipo **Heading**, **Payment** y **File Upload** no se pueden elegir.
4. En **Answer**, elija la respuesta que debe hacer aparecer esta pregunta. Para preguntas de **Yes/No**, **Multiple Choice** y **Checkbox** puede elegir una respuesta específica o dejarla en cualquier respuesta. Para otros tipos, como un cuadro de texto, la pregunta aparece cuando se haya escrito algo.
5. Haga clic en **Save**.

Las condiciones pueden encadenarse: una pregunta que a su vez es condicional puede decidir si aparece una posterior. Si una pregunta está oculta, todas las preguntas que dependen de ella también se ocultan.

### Recopilar archivos {#collecting-files}

Una pregunta **File Upload** permite a la persona que llena el formulario adjuntar un archivo **PDF**, **JPG** o **PNG** de hasta 10 MB, como una copia de su licencia de conducir o una tarjeta de trabajo con niños para una solicitud de voluntario. Solo funciona si su iglesia ha conectado su propio **Google Drive**, **Dropbox** u **OneDrive** en [Settings > File Storage](../settings/church-settings.md#file-storage), así que el tipo **File Upload** aparece en la lista **Field Type** una vez conectado el almacenamiento. Los archivos se guardan de forma privada en ese almacenamiento y nunca se comparten públicamente. Los visitantes que no han iniciado sesión también pueden subir archivos, después de la misma verificación **I'm not a robot** que el formulario ya solicita. Después de **Submit**, el botón muestra un indicador de carga y dice **Submitting…**, y cada pregunta File Upload muestra una barra de progreso con el porcentaje enviado hasta que su archivo se haya subido.

En la tabla de respuestas y en cada respuesta, la respuesta muestra el nombre del archivo como un enlace. El personal que administra el formulario puede hacer clic en él para abrir el archivo: con Dropbox u OneDrive se abre mediante un enlace de corta duración; con Google Drive se abre en Drive, así que inicie sesión con la cuenta de Google que conectó el almacenamiento (o una con la que se haya compartido la carpeta **B1 Files**). La exportación en CSV muestra el nombre del archivo, y las preguntas **File Upload** no aparecen en el [formulario impreso](#printing-a-blank-form). Los archivos permanecen en su almacenamiento hasta que se elimina la respuesta. Si su iglesia desconecta el almacenamiento más adelante, las personas verán "File uploads are not available for this form right now." al enviar un formulario con una pregunta File Upload.

### Agregar encabezados de sección {#adding-section-headings}

Elija el tipo de campo **Heading** para dividir un formulario largo en secciones, como "Contact Information" o "Medical Details." Escriba el **Title** del encabezado y, opcionalmente, una **Description** con instrucciones para esa sección. Los encabezados no tienen marcador de posición y no pueden ser obligatorios.

En el formulario, un encabezado aparece como un título de sección con su descripción debajo, y en el [formulario impreso](#printing-a-blank-form) se imprime como un título con una línea debajo. Los encabezados no recopilan respuestas, así que no aparecen en la tabla de respuestas, el resumen ni la exportación en CSV.

## Administrar los miembros del formulario {#managing-form-members}

Los formularios Stand Alone tienen una pestaña **Form Members** para dar acceso a ese formulario a personas concretas.

1. Abra su formulario y vaya a la pestaña **Form Members**.
2. En **Add Person**, busque a una persona y haga clic en el icono de agregar junto a su nombre. Los nuevos miembros empiezan como **View Only**.
3. En la columna **Permission**, haga clic en el rol que desee:
   - **Admin** — Puede editar el formulario y ver todas las respuestas.
   - **View Only** — Puede ver las respuestas pero no puede editar el formulario.
4. Active **Email Notification** para cualquier persona que deba recibir un correo cada vez que se envíe el formulario.

Para quitar a alguien del formulario, haga clic en **Remove** en su fila y confirme. Para saber cómo se comparan los miembros del formulario con los permisos de toda la iglesia **Form Admin** y **Edit Forms**, y qué puede ver cada uno, lea [Acceso y permisos de formularios](./form-access.md).

## Vincular un formulario a un grupo {#linking-a-form-to-a-group}

Puede vincular cualquier formulario Stand Alone a un grupo -- por ejemplo, un formulario de peticiones de oración para un grupo pequeño, o una autorización médica para un viaje de jóvenes:

1. Abra el formulario y haga clic en **Edit Form** (o haga clic en **Edit** junto al formulario en la lista de Forms).
2. En **Linked group**, seleccione el grupo, o déjelo en **None**.
3. Haga clic en **Save**.

Una vez vinculado el formulario:

- **Los miembros del grupo** ven el formulario en una sección **Forms** de la página del grupo en B1.church mientras el formulario esté abierto, con un botón **Fill out** que lo abre (vea [Detalles del grupo](../../b1-church/groups/group-details.md#linked-forms)).
- **Los líderes del grupo** también ven los formularios cerrados, y pueden leer las respuestas de cada envío e imprimirlas (una respuesta o **Print all**). Los líderes solo pueden ver las respuestas; no pueden editar el formulario a menos que también sean [miembros del formulario](#managing-form-members).
- **En B1 Admin**, la página del grupo muestra una sección **Linked forms** que enumera cada formulario vinculado como **Open** o **Closed**. Aparece para los líderes del grupo y para las personas que pueden administrar formularios. Vea [Miembros del grupo](../groups/group-members.md#linked-forms).

Un formulario está cerrado cuando queda fuera de su período de disponibilidad. Los formularios archivados no se muestran en la página del grupo.

### Agregar automáticamente a quienes envían el formulario a un grupo {#automatically-adding-submitters-to-a-group}

Vincular un formulario a un grupo no agrega a nadie por sí solo. Para agregar a todas las personas que envían el formulario a la lista del grupo vinculado, marque también **Create a person record from submissions** en la configuración del formulario y haga clic en **Save**.

Cada vez que alguien envía el formulario, la persona encontrada o recién creada se agrega al grupo (los miembros que ya están en el grupo se omiten). Esto resulta útil para cosas como un formulario de inscripción a un campamento que debe crear automáticamente la lista del grupo del campamento.

### Enviar un correo de seguimiento {#sending-a-follow-up-email}

Con **Create a person record from submissions** marcado, también puede enviar un correo a cada persona que envíe el formulario. Complete **Follow-up Email Subject** y **Follow-up Email Body** en la configuración del formulario. Puede usar los marcadores `{firstName}` y `{churchName}` en ambos. El correo solo se envía cuando se completan ambos campos.

Agregue el marcador `{answers}` al cuerpo para incluir una copia de lo que envió la persona: una tabla con cada pregunta y su respuesta. Las preguntas Yes/No muestran **Yes** o **No**, las respuestas de opción múltiple y de casillas muestran el texto de la opción que vieron las personas, y los encabezados y las preguntas en blanco se omiten. `{answers}` solo funciona en el cuerpo; en el asunto se omite.

:::info
Los correos de seguimiento solo se envían después de que su iglesia haya sido aprobada para enviar correos de grupo, y cuentan para el límite diario de correos de su iglesia. Vea [Activar el correo de grupo para su iglesia](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplicar un formulario {#duplicating-a-form}

Para reutilizar un formulario como punto de partida de uno nuevo, haga clic en **Duplicate** junto al formulario en la lista de Forms y confirme. Aparece un mensaje **Form duplicated** y B1 crea una copia exacta del formulario -- con todas sus preguntas -- que puede renombrar y editar de forma independiente.

:::tip
Duplicar es útil para eventos recurrentes en los que las preguntas de inscripción se mantienen de un año a otro. Duplique el formulario del año pasado, actualice el nombre y las fechas, y estará listo.
:::

## Configurar las propiedades del formulario {#configuring-form-properties}

Puede actualizar el nombre y la configuración de su formulario en cualquier momento: abra el formulario y haga clic en **Edit Form** en el lado izquierdo de la página, o haga clic en **Edit** junto al formulario en la lista de Forms. El lado izquierdo de la página del formulario muestra su tipo (**People** o **Stand Alone**) y, en el caso de los formularios Stand Alone, si es **Public** o **Restricted** y su **public URL** única, que puede compartir con cualquiera.

La configuración de **Edit Form** incluye:

- **Form Name** -- El nombre que se muestra en B1 Admin y en la parte superior del formulario.
- **Description** *(Stand Alone)* -- Texto que se muestra encima de las preguntas en la página pública del formulario, útil para explicar a las personas para qué es el formulario antes de que empiecen a llenarlo. Admite Markdown, así que puede usar `**negrita**`, `*cursiva*`, listas y enlaces. El formato se muestra en la página pública del formulario, en la página del formulario en B1 Admin y en el formulario impreso. El texto sin formato con saltos de línea se ve igual que antes.
- **Header Photo** *(Stand Alone)* -- Vea [Agregar una foto de encabezado](#adding-a-header-photo).
- **Form Access** *(Stand Alone)* -- **Public** permite que cualquiera con el enlace llene el formulario; **Restricted** exige que las personas inicien sesión en el sitio de su iglesia antes de poder abrirlo. Vea [Quién puede llenar un formulario](./form-access.md#who-can-fill-in-a-form).
- **Set Form Availability Timeframe** *(Stand Alone)* -- Elija **Yes** y configure una **Availability Start Date** y una **Availability End Date** para aceptar envíos solo entre esas fechas (la fecha de fin cuenta completa). Fuera de ellas, el formulario está cerrado, aunque quienes administran el formulario pueden seguir enviándolo.
- **Thank You Message** -- Lo que ven las personas después de enviar el formulario (vea más abajo).
- **Display Mode** -- **Standard** muestra todas las preguntas en una sola página; **Conversational (one question at a time)** las presenta una por una.
- **Create a person record from submissions** *(Stand Alone)*, **Linked group** y los campos del correo de seguimiento -- Vea [Vincular un formulario a un grupo](#linking-a-form-to-a-group) y [Enviar un correo de seguimiento](#sending-a-follow-up-email).

Haga clic en **Save** para conservar los cambios. Para eliminar un formulario de forma permanente, haga clic en **Delete** en la configuración del formulario y confirme; para conservarlo pero ocultarlo de la lista, [archívelo](./index.md#what-you-can-do).

### Agregar una foto de encabezado {#adding-a-header-photo}

Los formularios Stand Alone pueden mostrar una **Header Photo** en la parte superior del formulario. En los detalles del formulario, haga clic en el cuadro de la foto o en **Add Photo**, y luego elija o suba una imagen (se recorta a una proporción de 16:9). Haga clic en **Save**. La foto aparece debajo del nombre del formulario, encima de la descripción, en la página de la URL pública del formulario y en cualquier lugar donde el formulario se incruste con el elemento **Form** del sitio web. Use **Change Photo** para reemplazarla o **Remove** para quitarla.

Use el campo **Thank You Message** para definir lo que ven las personas después de enviar el formulario, incluso en la página de la URL pública del formulario. Si lo deja en blanco, verán "Thank you for submitting the form!" Para saber qué ven los miembros al abrir un formulario Public o Restricted, y dónde aparecen sus envíos anteriores, vea [Llenar formularios](../../b1-church/getting-started/filling-out-forms.md) y [Mis formularios](../../b1-church/getting-started/my-forms.md).

:::tip
Los formularios Stand Alone son ideales para inscripciones a eventos. Comparta la URL pública por correo electrónico o redes sociales, o incruste el formulario directamente en el sitio web de su iglesia.
:::

:::info
Para incrustar un formulario en su sitio web de B1, vaya al editor de su sitio web, agregue una nueva sección y seleccione el elemento **Form**. Luego elija el formulario que desea mostrar. Vea [Administrar páginas](../website/managing-pages.md) para más detalles sobre cómo editar su sitio web.
:::

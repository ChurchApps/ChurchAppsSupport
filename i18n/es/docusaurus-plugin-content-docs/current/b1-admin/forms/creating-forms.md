---
title: "Crear formularios"
description: "Cree formularios personalizados en B1 Admin para inscripciones a eventos, encuestas y tarjetas de visitantes, y compártalos por enlace, código QR o impresión."
---

# Crear formularios

<div class="article-intro">

Cree formularios personalizados para recopilar información de su congregación. Puede crear formularios para inscripciones a eventos, encuestas, tarjetas de visitantes, solicitudes de membresía y más. Los formularios pueden vincularse a personas de su base de datos o usarse como páginas independientes con su propia URL pública.

</div>

## Video de capacitación {#training-video}

<YouTube id="UZ4dGCNIFw4" title="Creación de formularios y administración de envíos en B1" next="Lanzamiento del sitio web de su iglesia en B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Para los formularios de **Personas** (vinculados a registros de personas), primero necesita [personas en su base de datos](../people/adding-people.md).
- Para los formularios que cobran **pagos**, debe tener [Stripe configurado para la donación en línea](../donations/online-giving-setup.md).

</div>

## Crear un formulario nuevo {#creating-a-new-form}

1. Abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), despliegue **Personas** y haga clic en **Formularios**.
2. Haga clic en **Añadir formulario**.
3. Introduzca un **nombre** para su formulario.
4. Elija el tipo de formulario en el menú desplegable **Asociar con** (el texto de ayuda dice: "Los formularios de personas se completan desde el registro de una persona. Elija Independiente para obtener un enlace para compartir."):
   - **Personas**: asocia los envíos con los [registros de personas](../people/adding-people.md) de su base de datos. Los formularios de personas se completan desde el registro de una persona, así que no tienen un enlace para compartir.
   - **Independiente**: crea un formulario independiente con su propia URL pública, ideal para inscripciones externas. Solo los formularios Independientes ofrecen una [foto de encabezado](#adding-a-header-photo), un [código QR](#sharing-a-form-with-a-qr-code), un [grupo vinculado](#linking-a-form-to-a-group) y **Crear un registro de persona a partir de los envíos**.
5. Para un formulario Independiente, puede completar el resto de sus [propiedades](#configuring-form-properties) ahora o más adelante.
6. Haga clic en **Guardar** para crear el formulario.

Su nuevo formulario aparecerá en la lista. Haga clic en él para empezar a añadir preguntas.

## Imprimir un formulario en blanco {#printing-a-blank-form}

¿Necesita una copia en papel para entregar, por ejemplo una tarjeta de visitante en el módulo de bienvenida, o un formulario que alguien sin acceso a internet pueda llenar a mano? Haga clic en **Imprimir** junto a un formulario en la lista principal de Formularios para abrir una vista previa de **Imprimir formulario** y luego haga clic en **Imprimir**. Los campos en blanco se imprimen con una línea o una casilla para cada pregunta, de modo que las personas puedan completarlos a mano: un recuadro para las preguntas de **Área de texto**, casillas **Sí** y **No** para las preguntas **Sí/No**, un círculo por opción para **Opción múltiple** y un cuadrado por opción para **Casilla de verificación**. Las preguntas obligatorias se marcan con un asterisco, y las preguntas de **Pago** no aparecen en la copia impresa, ya que solo pueden pagarse en línea. En la parte superior de la página aparece el logotipo de su iglesia (el **Logotipo para fondo claro** de [Sitio web > Apariencia](../website/appearance.md), si ha subido uno) con el nombre de su iglesia debajo, y luego el nombre del formulario. No hay otras opciones de impresión: se imprime todo el formulario o nada.

## Compartir un formulario con un código QR {#sharing-a-form-with-a-qr-code}

Los formularios Independientes tienen un enlace **Código QR** junto a ellos en la lista principal de Formularios (los formularios archivados no lo tienen). Haga clic en él para abrir un código QR de la URL pública del formulario, con el enlace mostrado debajo. Haga clic en **Descargar PNG** para guardar el código como imagen que puede imprimir en boletines o mostrar en diapositivas. Cualquiera que lo escanee abre el formulario en su teléfono.

Para mostrar un formulario Independiente dentro de un sitio web que aloja fuera de B1, abra el formulario, haga clic en **Código para insertar** y siga [Insertar B1 en su propio sitio web](../website/embedding.md).

## Añadir preguntas {#adding-questions}

1. Abra su formulario y vaya a la pestaña **Preguntas**.
2. Haga clic en **Añadir pregunta**.
3. Seleccione un **Tipo de campo**:
   - **Encabezado**: un título de sección que divide un formulario largo en partes (consulte [Añadir encabezados de sección](#adding-section-headings))
   - **Cuadro de texto**: para respuestas de texto cortas
   - **Número entero** y **Decimal**: para números
   - **Fecha**: para seleccionar fechas
   - **Sí/No**: para una respuesta de sí o no
   - **Correo electrónico**: para direcciones de correo electrónico
   - **Número de teléfono**: para ingresar teléfonos
   - **Área de texto**: para respuestas más largas
   - **Opción múltiple**: para elegir una de varias opciones
   - **Casilla de verificación**: para marcar cualquier número de opciones
   - **Pago**: para cobrar pagos
4. Introduzca un **Título** y una **Descripción** opcional para la pregunta. La descripción aparece debajo de la pregunta cuando las personas llenan el formulario, así que úsela para dar pistas como "Incluya cualquier alergia que debamos conocer". Las descripciones pueden tener hasta 255 caracteres y admiten Markdown: `**negrita**`, `*cursiva*`, listas y enlaces como `[nuestra política](https://example.com)`.
5. Complete los campos adicionales del tipo que eligió:
   - Para las preguntas de texto, número, fecha, correo electrónico y teléfono, un **Texto de ejemplo** opcional muestra un texto de muestra dentro del cuadro vacío.
   - Para **Opción múltiple** y **Casilla de verificación**, añada cada opción en **Opciones**: introduzca un **Valor** (lo que se guarda) y un **Texto** (lo que ven las personas), luego haga clic en el botón de añadir. Haga clic en el icono de eliminar para quitar una opción.
   - Para **Pago**, elija el **Fondo** al que va el dinero y el **Monto**. Marque **Permitir que la persona elija el monto** para que ese monto sea una sugerencia que quien llene el formulario puede cambiar; si introduce 0, el formulario se envía sin un pago.
6. Marque **Requerir respuesta a esta pregunta** si el campo es obligatorio. (Las preguntas de pago no tienen esta opción).
7. Opcionalmente, configure una **Condición** para mostrar la pregunta solo después de una respuesta anterior (consulte [Mostrar una pregunta solo cuando sea necesario](#conditional-questions)).
8. Haga clic en **Guardar**.
9. Repita para añadir más preguntas.

La pestaña **Preguntas** enumera cada pregunta con su tipo y si es obligatoria. Haga clic en el título de una pregunta para editarla, o haga clic en **Eliminar** en el formulario de la pregunta y confirme para quitarla. Use las flechas **Subir** y **Bajar** de una fila para cambiar el orden en que aparecen las preguntas.

Para añadir una pregunta similar a una que ya tiene, haga clic en el icono de copiar (**Duplicar pregunta**) en su fila. La copia, con el mismo tipo, descripción y opciones, se coloca justo debajo de la original con "(copia)" después de su título, y se abre para editarla para que pueda cambiar lo que necesite.

:::warning
El tipo de campo **Pago** requiere que Stripe esté configurado. Si todavía no ha configurado la donación en línea, consulte [Configuración de donación en línea](../donations/online-giving-setup.md) antes de añadir campos de pago. Las personas que paguen en un formulario sin iniciar sesión deben marcar la casilla **No soy un robot** antes de que se acepte la tarjeta.
:::

### Mostrar una pregunta solo cuando sea necesario {#conditional-questions}

Una pregunta puede permanecer oculta hasta que alguien responda una pregunta anterior; por ejemplo, preguntar "¿Cuántos invitados?" solo cuando se responde **Sí** a "¿Vendrá con invitados?".

1. Haga clic en el título de la pregunta para editarla. (El cuadro **Condición** aparece cuando el formulario tiene una pregunta anterior de la que puede depender).
2. En **Condición**, elija la pregunta anterior de la que depende. **Mostrar siempre** elimina la condición.
3. En **Respuesta**, elija qué respuesta la muestra:
   - Para **Sí/No**, elija **Sí** o **No**.
   - Para **Opción múltiple** y **Casilla de verificación**, elija una de las opciones. En una pregunta de casilla de verificación, la pregunta aparece cuando esa casilla está marcada, sin importar lo demás que esté marcado.
   - **Cualquier respuesta** muestra la pregunta en cuanto la pregunta anterior tiene cualquier respuesta. Es la única opción para las preguntas de texto, número, fecha, correo electrónico y teléfono.
4. Haga clic en **Guardar**. En la pestaña **Preguntas**, la pregunta muestra una línea como "Se muestra si ¿Vendrá con invitados? es Sí".

Cuando alguien llena el formulario, una pregunta oculta no aparece, no es obligatoria y no se cobra si es una pregunta de **Pago**. Si la persona cambia la respuesta anterior de modo que una pregunta vuelva a ocultarse, su respuesta se omite del envío.

Las condiciones solo tienen un nivel de profundidad. Las preguntas de **Encabezado** y **Pago**, y las preguntas que ya tienen una condición, no pueden elegirse como la pregunta de la que depende otra. Una pregunta de la que dependen otras no puede tener una condición propia ("Otras preguntas dependen de esta, así que no puede tener su propia condición."). Si elimina una pregunta de la que dependen otras, esas preguntas vuelven a mostrarse siempre.

### Añadir encabezados de sección {#adding-section-headings}

Elija el tipo de campo **Encabezado** para dividir un formulario largo en secciones, como "Información de contacto" o "Detalles médicos". Introduzca el **Título** del encabezado y, opcionalmente, una **Descripción** con instrucciones para esa sección. Los encabezados no tienen marcador de posición y no pueden ser obligatorios.

En el formulario, un encabezado se muestra como un título de sección con su descripción debajo, y en el [formulario impreso](#printing-a-blank-form) se imprime como un título con una línea debajo. Los encabezados no recopilan una respuesta, así que se omiten de la tabla de envíos, del resumen y de la exportación en CSV.

## Administrar miembros del formulario {#managing-form-members}

Los formularios Independientes tienen una pestaña **Miembros del formulario** para dar acceso solo a ese formulario.

1. Abra su formulario y vaya a la pestaña **Miembros del formulario**.
2. En **Añadir persona**, busque a una persona y haga clic en el icono de añadir junto a su nombre. Los nuevos miembros empiezan como **Solo ver**.
3. En la columna **Permiso**, haga clic en el rol que desee:
   - **Administrador**: puede editar el formulario y ver todos los envíos.
   - **Solo ver**: puede ver los envíos, pero no puede editar el formulario.
4. Active **Notificación por correo electrónico** para cualquiera que deba recibir un correo cada vez que se envíe el formulario.

Para quitar a alguien del formulario, haga clic en **Quitar** en su fila y confirme. Para saber cómo se comparan los miembros del formulario con los permisos de toda la iglesia **Administrador de formularios** y **Editar formularios**, y qué puede ver cada uno, lea [Acceso y permisos de formularios](./form-access.md).

## Vincular un formulario a un grupo {#linking-a-form-to-a-group}

Puede vincular cualquier formulario Independiente a un grupo; por ejemplo, un formulario de peticiones de oración para un grupo pequeño, o una autorización médica para un viaje juvenil:

1. Abra el formulario y haga clic en **Editar formulario** (o haga clic en **Editar** junto al formulario en la lista de Formularios).
2. En **Grupo vinculado**, seleccione el grupo, o déjelo en **Ninguno**.
3. Haga clic en **Guardar**.

Una vez vinculado un formulario:

- **Los miembros del grupo** ven el formulario en una sección de **Formularios** en la página del grupo en B1.church mientras el formulario está abierto, con un botón **Completar** que lo abre (consulte [Detalles del grupo](../../b1-church/groups/group-details.md#linked-forms)).
- **Los líderes del grupo** también ven los formularios cerrados, y pueden leer las respuestas de cada envío e imprimirlas (un envío o **Imprimir todos**). Los líderes solo pueden ver las respuestas; no pueden editar el formulario a menos que también sean [miembros del formulario](#managing-form-members).
- **En B1 Admin**, la página del grupo muestra una sección de **Formularios vinculados** que enumera cada formulario vinculado como **Abierto** o **Cerrado**. Aparece para los líderes del grupo y para las personas que pueden administrar formularios. Consulte [Miembros del grupo](../groups/group-members.md#linked-forms).

Un formulario está cerrado cuando queda fuera de su periodo de disponibilidad. Los formularios archivados no se muestran en la página del grupo.

### Añadir automáticamente a quienes envían al grupo {#automatically-adding-submitters-to-a-group}

Vincular un formulario a un grupo no añade a nadie por sí solo. Para añadir a todas las personas que envían el formulario a la lista del grupo vinculado, marque también **Crear un registro de persona a partir de los envíos** en la configuración del formulario y haga clic en **Guardar**.

Cada vez que alguien envía el formulario, la persona relacionada o recién creada se añade al grupo (se omiten los miembros que ya están en el grupo). Esto es útil para cosas como un formulario de inscripción a un campamento que debe crear automáticamente la lista del grupo del campamento.

### Enviar un correo de seguimiento {#sending-a-follow-up-email}

Con **Crear un registro de persona a partir de los envíos** marcado, también puede enviar un correo electrónico a cada persona que envíe el formulario. Complete el **Asunto del correo de seguimiento** y el **Cuerpo del correo de seguimiento** en la configuración del formulario. Puede usar las etiquetas `{firstName}` y `{churchName}` en ambos. El correo solo se envía cuando ambos campos están completos.

Añada la etiqueta `{answers}` en el cuerpo para incluir una copia de lo que envió la persona: una tabla con cada pregunta y su respuesta. Las preguntas Sí/No muestran **Sí** o **No**, las respuestas de opción múltiple y casilla de verificación muestran el texto de la opción que vieron las personas, y los encabezados y las preguntas en blanco se omiten. `{answers}` solo funciona en el cuerpo; en el asunto se omite.

:::info
Los correos de seguimiento solo se envían después de que su iglesia haya sido aprobada para enviar correo de grupo, y cuentan para el límite diario de correos de su iglesia. Consulte [Activar el correo de grupo para su iglesia](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplicar un formulario {#duplicating-a-form}

Para reutilizar un formulario como punto de partida para uno nuevo, haga clic en **Duplicar** junto al formulario en la lista de Formularios y confirme. Aparece un mensaje de **Formulario duplicado**, y B1 crea una copia exacta del formulario, incluidas todas las preguntas, que luego puede renombrar y editar de forma independiente.

:::tip
Duplicar es útil para eventos recurrentes donde las preguntas de inscripción se mantienen de un año a otro. Duplique el formulario del año pasado, actualice el nombre y las fechas, y estará listo.
:::

## Configurar las propiedades del formulario {#configuring-form-properties}

Puede actualizar el nombre y la configuración de su formulario en cualquier momento: abra el formulario y haga clic en **Editar formulario** en el lado izquierdo de la página, o haga clic en **Editar** junto al formulario en la lista de Formularios. En el lado izquierdo de la página del formulario aparecen el tipo de formulario (**Personas** o **Independiente**) y, para los formularios Independientes, si es **Público** o **Restringido**, además de su **URL pública** única, que puede compartir con cualquiera.

Las opciones de **Editar formulario** son:

- **Nombre del formulario**: el nombre que se muestra en B1 Admin y en la parte superior del formulario.
- **Descripción** *(Independiente)*: texto que se muestra encima de las preguntas en la página pública del formulario, útil para explicar a las personas para qué sirve el formulario antes de que empiecen a llenarlo. Admite Markdown, así que puede usar `**negrita**`, `*cursiva*`, listas y enlaces. El formato se muestra en la página pública del formulario, en la página del formulario en B1 Admin y en el formulario impreso. El texto sin formato con saltos de línea se ve igual que antes.
- **Foto de encabezado** *(Independiente)*: consulte [Añadir una foto de encabezado](#adding-a-header-photo).
- **Acceso al formulario** *(Independiente)*: **Público** permite que cualquiera con el enlace llene el formulario; **Restringido** requiere que las personas inicien sesión en el sitio de su iglesia antes de poder abrirlo. Consulte [Quién puede llenar un formulario](./form-access.md#who-can-fill-in-a-form).
- **Configurar periodo de disponibilidad del formulario** *(Independiente)*: elija **Sí** y establezca una **Fecha de inicio de disponibilidad** y una **Fecha de fin de disponibilidad** para aceptar envíos solo entre esas fechas (la fecha de fin cuenta completa). Fuera de ellas, el formulario está cerrado, aunque las personas que administran el formulario todavía pueden enviarlo.
- **Mensaje de agradecimiento**: lo que ven las personas después de enviar el formulario (consulte más abajo).
- **Modo de visualización**: **Estándar** muestra todas las preguntas en una sola página; **Conversacional (una pregunta a la vez)** las muestra una por una.
- **Crear un registro de persona a partir de los envíos** *(Independiente)*, **Grupo vinculado** y los campos del correo de seguimiento: consulte [Vincular un formulario a un grupo](#linking-a-form-to-a-group) y [Enviar un correo de seguimiento](#sending-a-follow-up-email).

Haga clic en **Guardar** para conservar sus cambios. Para eliminar un formulario de forma permanente, haga clic en **Eliminar** en la configuración del formulario y confirme; si quiere conservarlo pero ocultarlo de la lista, [archívelo](./index.md#what-you-can-do).

### Añadir una foto de encabezado {#adding-a-header-photo}

Los formularios Independientes pueden mostrar una **Foto de encabezado** en la parte superior del formulario. En los detalles del formulario, haga clic en el recuadro de la foto o en **Añadir foto**, luego elija o suba una imagen (se recorta a un formato 16:9). Haga clic en **Guardar**. La foto aparece debajo del nombre del formulario, encima de la descripción, en la página de URL pública del formulario y en cualquier lugar donde se inserte el formulario con el elemento **Formulario** del sitio web. Use **Cambiar foto** para reemplazarla o **Quitar** para eliminarla.

Use el campo **Mensaje de agradecimiento** para definir lo que ven las personas después de enviar el formulario, incluso en la página de URL pública del formulario. Si lo deja en blanco, verán "¡Gracias por enviar el formulario!" Para saber qué ven los miembros al abrir un formulario Público o Restringido, y dónde aparecen sus envíos anteriores, consulte [Llenar formularios](../../b1-church/getting-started/filling-out-forms.md) y [Mis formularios](../../b1-church/getting-started/my-forms.md).

:::tip
Los formularios Independientes son ideales para inscripciones a eventos. Comparta la URL pública por correo electrónico o redes sociales, o inserte el formulario directamente en el sitio web de su iglesia.
:::

:::info
Para insertar un formulario en su sitio web de B1, vaya al editor de su sitio web, añada una nueva sección y seleccione el elemento **Formulario**. Luego elija el formulario que desea mostrar. Consulte [Administrar páginas](../website/managing-pages.md) para más detalles sobre cómo editar su sitio web.
:::

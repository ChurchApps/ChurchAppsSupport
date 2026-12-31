---
title: "Flujos de trabajo"
description: "Cree tableros estilo Kanban en B1 Admin para llevar a las personas por pasos de seguimiento con correos electrónicos, mensajes de texto y activadores automáticos que agregan personas de forma automática."
---

# Flujos de trabajo

<div class="article-intro">

Los flujos de trabajo mueven a las personas por una serie de pasos en un tablero visual. Cada persona se convierte en una tarjeta que avanza de un paso al siguiente: desde el seguimiento de un visitante nuevo, pasando por un proceso de membresía, hasta un agradecimiento a una persona que da por primera vez, y cualquier otra situación en la que necesite seguir a muchas personas por las mismas etapas. Un paso puede pedirle a un voluntario que haga algo (llamar por teléfono, tener una conversación) **y** ejecutar acciones automatizadas por su cuenta, como enviar un correo electrónico o un mensaje de texto, esperar unos días o agregar a la persona a un grupo. Así, los flujos de trabajo se encargan tanto del seguimiento humano como de las tareas rutinarias que lo rodean. Los flujos de trabajo amplían las [Tareas](./tasks.md) con un tablero Kanban de arrastrar y soltar para que nadie se quede sin atención.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Asegúrese de que las personas que quiere dar seguimiento existan en B1 Admin
- Familiarícese con el funcionamiento de las [Tareas](./tasks.md), ya que cada tarjeta de un tablero es una tarea
- Para usar la acción **Enviar correo electrónico**, cree primero las plantillas de correo que quiera enviar (se administran en **Configuración → Plantillas de correo electrónico**)
- Para usar la acción **Enviar mensaje de texto**, conecte primero un [proveedor de mensajes de texto](../settings/church-settings.md#texting)
- Necesitará el permiso de Tareas correspondiente. Ver tarjetas, editarlas y administrar los flujos de trabajo son niveles de permiso separados (vea [Roles y permisos](../settings/roles-permissions.md))

</div>

## Ver los flujos de trabajo

Abra el [menú de salto](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda de B1 Admin), expanda **Servicio** y haga clic en **Flujos de trabajo**. Sus flujos de trabajo aparecen en una tabla que muestra la **Categoría** y el **Estado** de cada uno (**Activo** o **Inactivo**). Si usa categorías, las pestañas sobre la lista le permiten filtrarla por categoría. Haga clic en cualquier flujo de trabajo para abrir su tablero.

## Crear un flujo de trabajo

1. En la página Flujos de trabajo, haga clic en **Agregar flujo de trabajo**.
2. Elija cómo comenzar:
   - **Flujo de trabajo en blanco**: comience desde cero y cree sus propios pasos.
   - **Desde una plantilla**: comience con un conjunto de pasos listo para usar que puede editar. Las plantillas integradas incluyen:
     - **Seguimiento de visitante nuevo**: Enviar correo de bienvenida → Llamada telefónica personal → Invitar al siguiente paso → Conectado
     - **Clase de membresía**: Expresar interés → Inscribirse en la clase → Asistir a la clase → Completar la membresía
     - **Agradecimiento a una persona que da por primera vez**: Enviar nota de agradecimiento → Compartir el impacto de la ofrenda → Administrado
     - **Confirmación de asignación de servicio**: Solicitar y esperar respuesta → Llamar al voluntario sobre la solicitud sin respuesta (vea [Confirmaciones de asignación de servicio](#serving-assignment-confirmations))

   Crear los pasos de una plantilla puede tardar un momento. Mientras trabaja, el botón **Agregar flujo de trabajo** dice **Creando...** y no se puede volver a hacer clic, así que no se creará un duplicado. Si algo sale mal, la página muestra el mensaje *"No se pudo crear el flujo de trabajo. Inténtelo de nuevo."*
3. Asigne un **Nombre** al flujo de trabajo.
4. Opcionalmente, asigne una **Categoría** para agrupar flujos de trabajo relacionados. Seleccione **+ Agregar categoría** al final del menú desplegable para crear una en ese momento (escriba el **Nombre de la nueva categoría** y haga clic en la marca de verificación), o haga clic en el lápiz junto a una categoría existente en el menú para cambiarle el nombre. Los flujos de trabajo sin categoría aparecen como **Sin categoría**.
   Para un flujo de trabajo en blanco, también elige su **Propósito del flujo de trabajo**: **Seguimiento de personas** (el más común) o **Confirmación de asignación de servicio**. El propósito no se puede cambiar después de crear el flujo de trabajo.
5. Deje el flujo de trabajo en **Activo** para que se puedan agregar personas, o cámbielo a **Inactivo** para ocultarlo de las listas de agregar a un flujo de trabajo.
6. Haga clic en **Guardar**.

:::tip
Use el botón **Duplicar** en la lista de Flujos de trabajo para copiar un flujo de trabajo existente, incluidos sus pasos, acciones automatizadas y enrutamiento, como punto de partida para uno nuevo.
:::

## Armar el tablero con pasos {#building-the-board-with-steps}

Cada tablero de flujo de trabajo está formado por **pasos**, que se muestran como columnas de izquierda a derecha. Abra un flujo de trabajo y use **Agregar paso** para crear cada etapa de su proceso.

Al agregar o editar un paso, puede configurar:

- **Nombre del paso**: el encabezado de la columna (por ejemplo, "Llamada de bienvenida" o "Esperando inscripción").
- **Instrucciones**: indicaciones opcionales para quien trabaja la tarjeta, como un guion telefónico o una lista de verificación. Aparecen en la parte superior de cada tarjeta de este paso (vea [Trabajar el tablero](#working-the-board)). Déjelo en blanco si no necesita ninguna. Al duplicar un flujo de trabajo, se copian las instrucciones de cada paso.
- **Vence en (días)**: establece automáticamente una fecha de vencimiento cuando una tarjeta entra en este paso. Las tarjetas que superan su fecha de vencimiento se marcan como **Vencida**.
- **Responsable predeterminado** -- la persona o grupo al que se asignan automáticamente las nuevas tarjetas de este paso. Cuando el responsable predeterminado es una persona, recibe una notificación y un [correo electrónico](#assignment-emails) de que se le ha asignado una tarjeta.
- **Acciones automatizadas**: cosas que el sistema hace por su cuenta cuando llega una tarjeta (vea más abajo).
- **Enrutamiento**: adónde va la tarjeta cuando sale del paso (vea [Enrutamiento](#routing-cards-with-outcomes-and-conditions)).

Arrastre las columnas de los pasos para ordenarlas según su proceso. El orden también define la ruta predeterminada que sigue una tarjeta cuando no se aplica otra regla de enrutamiento.

:::info
Guarde primero un paso nuevo. Las acciones automatizadas y el enrutamiento se asocian al paso, así que el editor habilita esas secciones una vez que el paso existe.
:::

## Acciones automatizadas

Cada paso puede tener una lista de **acciones automatizadas** que se ejecutan por sí solas en el momento en que una tarjeta **entra** al paso, antes de que alguien la toque. Así, un paso puede pedirle a un voluntario que haga algo *y* encargarse del trabajo rutinario alrededor del seguimiento.

En el editor del paso, abra **Acciones automatizadas**, haga clic en **Agregar acción**, elija un tipo y complete su configuración. Agregue todas las que necesite; se ejecutan **de arriba hacia abajo, en orden**. Haga clic en **Guardar** en el paso para guardar el paso y todas sus acciones juntos. Al quitar una acción con su icono de papelera, el cambio surte efecto de inmediato.

| Acción | Qué hace |
|---|---|
| **Esperar** | Pausa la tarjeta durante una cantidad de días antes de continuar (vea más abajo). |
| **Enviar correo electrónico** | Envía a la persona una plantilla de correo que usted elija. Puede reemplazar la línea de asunto. |
| **Enviar mensaje de texto** | Envía a la persona un mensaje que usted escribe, a través del [proveedor de mensajes de texto](../settings/church-settings.md#texting) de su iglesia. |
| **Agregar a grupo** | Agrega a la persona a un [grupo](../groups/index.md) que usted seleccione. |
| **Quitar de grupo** | Quita a la persona de un grupo que usted seleccione. |
| **Registrar asistencia** | Marca a la persona como presente en el horario de servicio en curso de un grupo (vea más abajo). |
| **Agregar a flujo de trabajo** | Inicia a la persona en otro flujo de trabajo; es útil para pasar personas entre procesos. |
| **Agregar nota** | Registra una nota en el historial de la tarjeta. |
| **Establecer campo** | Actualiza un campo del registro de la persona: un campo integrado o uno de los [campos personalizados](../settings/custom-fields.md) de su iglesia (vea [Establecer un campo](#setting-a-field)). |
| **Llamar webhook** | Envía los detalles de la tarjeta a una dirección web (URL) que usted proporcione, para conectarse con otros sistemas (vea [Llamar a un webhook](#calling-a-webhook)). |
| **Crear tarea** | Crea una [tarea](./tasks.md) con el **Título de la tarea** y la descripción opcional que ingrese, asignada a quien usted elija. Complete **Tarea vence en días** para darle una fecha de vencimiento. |
| **Notificar a una persona** | Envía a un miembro del personal o voluntario que usted elija un correo electrónico y una notificación de B1 sobre la tarjeta (vea más abajo). |

Algunas acciones también requieren el permiso para hacer lo mismo a mano. La lista de tipos de acción omite las que no puede agregar:

| Acción | También requiere |
|---|---|
| **Enviar correo electrónico**, **Add to Group**, **Remove from Group** | **Edit Group Members** |
| **Enviar mensaje de texto** | **Send Text Messages** |
| **Record Attendance** | **Edit Attendance** o **Checkin** |
| **Call Webhook** | **Edit Church Settings** |
| **Set Field** | El propio permiso de edición del campo, si tiene uno |

Puede seguir guardando un paso que ya tiene una de estas acciones, siempre que no cambie esa acción. Para duplicar un flujo de trabajo, necesita el permiso de cada acción que contiene.

La tabla de acciones sigue el orden de la lista de tipos de acción. Una acción nueva empieza como **Esperar** hasta que elija otro tipo. Los flujos de trabajo de [confirmación de asignación de servicio](#serving-assignment-confirmations) ofrecen una lista ligeramente distinta, con **Enviar solicitud de servicio** en lugar de **Enviar correo electrónico**, **Enviar mensaje de texto** y **Agregar a flujo de trabajo**.

Cuando terminan todas las acciones de un paso, la tarjeta **se queda en ese paso** para que una persona pueda trabajarla, a menos que el paso tenga una ruta automática que la mueva hacia adelante (vea [Pasos completamente automatizados](#fully-automated-steps)).

:::info
Las acciones automatizadas solo se ejecutan cuando una tarjeta llega por el flujo normal: cuando se agrega por primera vez, cuando un resultado o una ruta automática la trae, o después de que termina una Espera. **No** se vuelven a ejecutar cuando un miembro del personal arrastra manualmente una tarjeta al paso o la devuelve, así que una persona no recibirá dos veces el mismo correo electrónico.
:::

### Enviar correo electrónico {#sending-email}

Elija **Enviar correo electrónico**, seleccione una de sus plantillas de correo y, opcionalmente, escriba un asunto personalizado. Cuando una tarjeta entra al paso, la persona recibe ese correo automáticamente. (Si la persona no tiene una dirección de correo registrada, el paso simplemente omite esta acción, a menos que active la [alternativa del jefe de familia](#head-of-household-fallback).) Los [campos de combinación](../settings/email-templates.md#merge-fields) de la plantilla, como `{{firstName}}` o `{{donorNumber}}`, se completan con los datos de la propia persona. Si un activador **Donación · Creada** inició el flujo de trabajo, los campos de la ofrenda `{{amount}}`, `{{giftDate}}`, `{{fund}}` y `{{receipt}}` se completan con los datos de esa ofrenda, incluso en pasos que se ejecutan después de una Espera. Vea [Campos de combinación de ofrendas](../settings/email-templates.md#gift-merge-fields).

Cuando sale el correo, el historial de la tarjeta registra **Correo enviado**. Si no se puede enviar (por ejemplo, porque el correo de su iglesia todavía no está aprobado o se alcanzó el límite diario), no se agrega ninguna entrada de "Correo enviado".

:::info
Los correos de los flujos de trabajo solo se envían después de que su iglesia haya sido aprobada para enviar correo de grupo, y cuentan para el límite diario de correos de su iglesia. Vea [Activar el correo de grupo para su iglesia](../groups/group-members.md#turning-on-group-email-for-your-church). La acción **Enviar correo electrónico** le advierte en el editor del paso cuando estos correos no se enviarán: *"El correo de su iglesia aún no ha sido aprobado..."* si la aprobación está pendiente, o *"El correo de su iglesia está en pausa..."* si mensajes recientes rebotaron o fueron reportados como spam.
:::

### Registrar asistencia

Elija **Registrar asistencia** y haga clic en **Elegir grupo** para seleccionar el grupo cuya asistencia debe registrarse. Cuando se ejecuta la acción, la persona se marca como presente en el horario de servicio en curso de ese grupo, igual que si hubiera hecho el registro de entrada. Esto es útil con un activador que agrega personas al flujo de trabajo cuando llegan, para que se cuenten sin un registro de entrada aparte.

- La asistencia se mide en el momento en que se **creó** la tarjeta, así que una **Espera** anterior en el flujo de trabajo no la empuja después del servicio.
- Solo cuentan los horarios de servicio que tienen día y hora de inicio. Si ninguno de los horarios de servicio del grupo está en curso en ese momento, no se registra nada y el historial de la tarjeta indica **No hay servicio programado en curso: asistencia no registrada**.
- Cuando se registra la asistencia, el historial de la tarjeta muestra **Asistencia registrada** seguido del nombre del grupo. Ejecutar la acción de nuevo para el mismo servicio no cuenta a la persona dos veces.

### Notificar a una persona

Elija **Notificar a una persona**, haga clic en **Elegir persona** y, opcionalmente, escriba un **Mensaje**. Cuando una tarjeta entra al paso, esa persona recibe un correo electrónico y una notificación de B1 con el nombre de la persona en la tarjeta, los nombres del flujo de trabajo y del paso, su mensaje y un enlace para abrir la tarjeta. Úselo para avisar a un miembro del personal o a un líder de ministerio, por ejemplo: *"Notificar al pastor cuando alguien llegue al paso Entrevista de membresía."* El historial de la tarjeta registra **Notificado** seguido del nombre de la persona.

### Enviar un mensaje de texto {#sending-a-text}

Elija **Enviar mensaje de texto** y escriba el **Mensaje de texto** (hasta 1,600 caracteres). Si su iglesia tiene [plantillas de texto](../settings/email-templates.md) guardadas, aparece una lista **Comenzar desde una plantilla** encima del cuadro. Al elegir una, se copia el texto de la plantilla en el mensaje, y aún puede editarlo. El paso conserva su propia copia, así que los cambios posteriores en la plantilla no modifican el paso. Cuando una tarjeta entra al paso, la persona recibe ese texto en su teléfono móvil. Para personalizar el mensaje, haga clic en una etiqueta debajo del cuadro del mensaje (**Nombre**, **Apellido**, **Nombre para mostrar**, **Nombre de la iglesia** o **Número de donante**) para insertar `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` o `{{donorNumber}}` en la posición del cursor. Cada uno se completa con los datos de la persona al enviar el texto. **Número de donante** es el número del registro de la persona y queda en blanco si no tiene uno. Las etiquetas **Monto**, **Fecha de la ofrenda**, **Fondo** y **Recibo** insertan los campos de la ofrenda, que solo se completan cuando un activador **Donación · Creada** inició el flujo de trabajo. Por ejemplo: `¡Gracias {{firstName}} por tu ofrenda de {{amount}} para {{fund}}!`

- Si la persona no tiene un teléfono móvil registrado, no se envía ningún texto y el historial de la tarjeta registra **Texto omitido: sin teléfono móvil**.
- Si la persona se ha dado de baja, no se envía ningún texto y el historial de la tarjeta registra **Texto omitido: dado de baja**.
- Cuando sale el texto, el historial de la tarjeta registra **Texto enviado**. Si el envío falla (por ejemplo, porque no hay ningún proveedor de mensajes conectado o su iglesia se quedó sin créditos de mensajes), el fallo queda registrado en el historial de la tarjeta y las acciones restantes del paso se siguen ejecutando.

:::warning
Los mensajes de texto se envían a través del [proveedor de mensajes de texto](../settings/church-settings.md#texting) propio de su iglesia. Si no hay ningún proveedor conectado, el editor de acciones muestra la advertencia *"No hay un proveedor de mensajes de texto configurado"* y los textos no se enviarán. Con WhatsApp, el texto se limita a unos 900 caracteres y se envía en una plantilla que Meta ha aprobado. Consulte [Mensajes de texto por WhatsApp](../settings/whatsapp.md#sending-messages).
:::

### Enviar al jefe de familia {#head-of-household-fallback}

Los niños y otros miembros de la familia a menudo no tienen una dirección de correo electrónico ni un teléfono móvil propios, así que un saludo de cumpleaños o de aniversario nunca les llegaría. **Enviar correo electrónico** y **Enviar mensaje de texto** tienen cada uno una casilla, **Si la persona no tiene correo electrónico ni teléfono móvil, enviar al jefe de familia**. Viene desactivada por defecto.

Cuando está activada y la persona de la tarjeta **no** tiene dirección de correo electrónico **ni** teléfono móvil, el correo o el texto se envía a la persona marcada como **Jefe** en su hogar. Los campos de combinación como `{{firstName}}` siguen usando el nombre del propio familiar, así que el saludo suena como si fuera para esa persona.

- El historial de la tarjeta registra **Correo enviado al jefe de familia** o **Texto enviado al jefe de familia**, seguido del nombre del jefe.
- Si la persona tiene correo pero no teléfono móvil (o al revés), nada cambia: recibe lo que puede recibir, y la otra acción se omite como de costumbre.
- Si el hogar no tiene jefe, o el jefe no tiene correo (para correo) o no tiene teléfono móvil (para texto), el historial de la tarjeta registra **Correo omitido: sin correo** o **Texto omitido: sin teléfono móvil**. Un jefe que se haya dado de baja de los textos se omite con **Texto omitido: dado de baja**.
- La tarjeta propia del jefe nunca recurre a otra persona.

La configuración es por acción, así que puede activarla para un saludo de cumpleaños y dejarla desactivada para mensajes dirigidos solo a la persona, como un agradecimiento por una ofrenda.

### Establecer un campo {#setting-a-field}

Elija **Establecer campo**, seleccione el **Campo** y escriba el **Valor** que se guardará en la persona de la tarjeta.

- Los **campos integrados** aparecen primero, con sus nombres almacenados: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` y `zip`. Lo que escriba en **Valor** se guarda tal cual, así que use la ortografía que usa B1 (por ejemplo *Member* o *Regular Attendee*).
- Los **campos personalizados** aparecen después de los integrados y se listan por nombre. Cuando su iglesia tiene campos personalizados, la lista se divide bajo los encabezados **Campos de persona** y **Campos personalizados**. El cuadro **Valor** coincide con el tipo del campo: una lista de opciones para Opción múltiple, **Sí** o **No** para Sí/No, un selector de fecha para Fecha, un cuadro numérico para Número entero y Decimal, y un cuadro de texto para Texto.

Cambiar a un campo personalizado o desde uno borra el valor, porque el valor de un campo personalizado solo sirve para su propio tipo. Cuando se ejecuta la acción, el historial de la tarjeta registra **Establecido** seguido del campo: el nombre de un campo personalizado, o el nombre almacenado de un campo integrado.

Si se elimina un campo personalizado mientras una acción todavía lo usa, el editor del paso muestra *Este campo personalizado ya no existe, así que no se establecerá nada. Elija otro campo.* Hasta que elija otro campo, la acción falla cada vez que se ejecuta. El fallo queda registrado en el historial de la tarjeta y las acciones restantes del paso se siguen ejecutando.

### Llamar a un webhook {#calling-a-webhook}

Elija **Llamar webhook** y pegue la dirección del otro sistema en **URL del webhook (https)**. Cuando una tarjeta entra al paso, B1 envía una solicitud HTTP `POST` a esa dirección con un encabezado `Content-Type: application/json` y este cuerpo JSON:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` y `stepId` identifican la tarjeta y el paso en el que está. `personId` y `personName` son el id y el nombre de la persona a la que se refiere la tarjeta. (En la rara tarjeta que trata de otra cosa, como el grupo de un activador **Grupo · Creado**, contienen el id y el nombre de ese registro.) Esos cinco campos son todo lo que envía B1.

:::warning
Esta solicitud **no está firmada**. No lleva encabezado de firma ni secreto compartido, así que el sistema receptor no puede comprobar que la llamada proviene de B1. Si necesita una entrega firmada que se reintente cuando falle, cree un webhook en **Configuración → Desarrollador → Webhooks**. Vea [Configuración de desarrollador](../integrations/developer-settings.md#webhooks). Esos webhooks se activan cuando cambian los registros en B1 (se agrega una persona, se envía un formulario, etc.), no cuando una tarjeta entra a un paso.
:::

- La dirección debe comenzar con `https` y ser accesible desde internet público. B1 no llamará a `localhost`, a nombres de host que terminen en `.local` o `.internal`, ni a ninguna dirección que se resuelva a una IP privada, de bucle local, de enlace local o de metadatos de la nube. Una dirección que no pase esta verificación se omite: no se envía nada y no se agrega nada al historial de la tarjeta.
- B1 envía la solicitud una vez y espera hasta 10 segundos a que se complete. No sigue redirecciones y no reintenta.
- Cuando la solicitud se completa, el historial de la tarjeta registra **Webhook enviado**, sin importar el código de estado que haya respondido el otro sistema. Si la solicitud no se puede completar (por ejemplo, si la conexión falla o se agota el tiempo), el fallo queda registrado en el historial de la tarjeta y las acciones restantes del paso se siguen ejecutando.

### Esperar algunos días (secuencias de goteo)

La acción **Esperar** mantiene una tarjeta durante la cantidad de días que usted configure. Mientras espera, la tarjeta aparece como **Pospuesta**. B1 revisa las esperas terminadas cada 30 minutos, así que una tarjeta retoma su curso dentro de unos 30 minutos después de que termine la espera. Cuando la espera termina:

1. Se ejecutan las **acciones restantes del mismo paso**, así que puede crear un goteo como **Enviar correo → Esperar 3 días → Enviar un correo de recordatorio**.
2. Luego, si el paso tiene una ruta automática, la tarjeta avanza; de lo contrario, se queda en el paso para que una persona la tome.

:::tip
Una **Espera** al inicio de un paso es una forma sencilla de "retener" una tarjeta antes de que llegue a un voluntario, por ejemplo: *Esperar 7 días y luego un coach se comunica*.
:::

## Agregar personas como tarjetas

Hay varias formas de colocar personas en un tablero:

- **Desde el tablero**: haga clic en **Agregar tarjeta** en la parte inferior de una columna de paso y elija una persona. La búsqueda de personas empieza mientras escribe. Si nadie coincide y usted puede editar personas, la búsqueda muestra **No se encontraron registros** con un enlace **Agregar nueva persona**, para que pueda crear la persona y agregar su tarjeta en un solo paso. También puede elegir un grupo, y cada miembro de ese grupo se agrega como tarjeta.
- **Desde el registro de una persona**: use **Agregar a flujo de trabajo** en la página de una persona para colocarla en un flujo de trabajo.
- **Desde la búsqueda de Personas**: seleccione varias personas y use la acción masiva **Agregar a flujo de trabajo** para agregarlas todas a la vez.
- **Automáticamente con un activador**: agregue personas cuando ocurra algo, como el envío de un formulario o una primera ofrenda (vea [Activadores](#triggers) más abajo).

Agregar a alguien a mano, o con una acción de paso **Agregar a flujo de trabajo**, nunca le da una segunda tarjeta abierta en el mismo flujo de trabajo. Si ya tiene una tarjeta abierta, se omite (en un agregado masivo, solo se crean tarjetas nuevas para las personas que no tienen una). Cuando se cierra su tarjeta, puede volver a agregarla. Los activadores siguen su propia configuración **Solo una vez por persona** en su lugar.

## Trabajar el tablero {#working-the-board}

Abra un flujo de trabajo para ver su tablero. Cada tarjeta muestra el nombre de la persona, a quién está asignada y una etiqueta de fecha de vencimiento o estado (**Vencida** o **Pospuesta**). Una columna de paso también muestra pequeñas insignias para las acciones automatizadas que ejecuta y anotaciones para su enrutamiento, lo que le da un mapa rápido de cómo fluyen las tarjetas. Dentro de cada columna, la tarjeta que entró al paso más recientemente aparece arriba.

Cuando el tablero tiene tarjetas, dos menús encima de él cambian lo que ve:

- El menú de orden: **Más recientes primero** (el predeterminado), **Más antiguas primero**, **Nombre** o **Apellido**. El orden se aplica dentro de cada columna.
- El filtro de responsable: **Todas las tarjetas** (el predeterminado), **Mis tarjetas** (tarjetas asignadas a usted), **Sin asignar**, o una persona o grupo que tenga tarjetas en este tablero. Cambiar este filtro borra cualquier tarjeta que tuviera seleccionada.

- **Mover una tarjeta**: arrastre una tarjeta de una columna a la siguiente a medida que la persona avanza.
- **Abrir una tarjeta**: haga doble clic en una tarjeta (o haga clic en ella) para abrir su panel de detalles, donde puede cambiar el paso, reasignarla, agregar notas y revisar lo que ya ocurrió.

Si el paso de la tarjeta tiene [instrucciones](#building-the-board-with-steps), aparecen en un recuadro sombreado en la parte superior del panel, para que quien tenga la tarjeta sepa qué hacer en este paso. Una tarjeta que agregó un [activador](#triggers) también muestra **Agregada por activador:** seguido del nombre del activador.

Desde el panel de la tarjeta puede:

- **Asignar** la tarjeta a otra persona o grupo. Cuando el nuevo responsable es una persona, recibe una notificación y un [correo electrónico](#assignment-emails), a menos que asigne la tarjeta a usted mismo.
- **Posponer** la tarjeta 1 día, 3 días o 1 semana para ocultar temporalmente su fecha de vencimiento, o elija **Elegir una fecha…** y seleccione un día en la ventana **Posponer hasta** (mañana o después), y luego haga clic en **Posponer**. La tarjeta reaparece al inicio de ese día.
- **Devolver** al paso anterior o **Omitir** al siguiente paso.
- **Fijar asignación**: mantiene al mismo responsable en la tarjeta aunque se mueva entre pasos. Por defecto, al mover una tarjeta a un nuevo paso se reasigna al responsable predeterminado de ese paso; fijar la asignación mantiene a la persona actual como responsable en todo momento.
- **Completar** la tarjeta para terminarla, o elija un botón de **Resultado** si el paso tiene resultados configurados (vea [Enrutamiento](#routing-cards-with-outcomes-and-conditions)).
- **Quitar tarjeta**: saca una tarjeta del tablero sin terminarla, por ejemplo cuando alguien se agregó por error. Después de confirmar, la tarjeta se cierra y se quita de la lista de todos. No se ejecuta ningún resultado, ruta ni acción del paso, y su historial se conserva con una entrada de **Quitada**. En una [tarjeta de confirmación de asignación de servicio](#serving-assignment-confirmations), quitarla cierra la solicitud de la misma forma.
- **Agregar notas** y revisar la **Actividad** de la tarjeta: un registro de las acciones automatizadas que se han ejecutado (correos enviados, esperas, etc.), cada una con la fecha y hora en que ocurrió.

Para una tarjeta sobre una persona, el panel también muestra el teléfono móvil y el correo de esa persona como enlaces en los que puede hacer clic para llamarla o escribirle, además de un enlace **Ver perfil** si tiene permiso para ver personas. La persona a la que está asignada la tarjeta ve el teléfono y el correo incluso sin acceso a Personas. Si puede editar miembros de grupos, al hacer clic en la dirección de correo se abre la ventana **Correo electrónico**, donde puede cargar una plantilla guardada y enviar desde B1 (vea [Enviar correo a una persona](../people/adding-people.md#emailing-a-person)); de lo contrario, se abre su propia aplicación de correo.

Las notas se guardan con la tarjeta. Cualquier persona que pueda abrir la tarjeta, incluida la persona o el grupo al que está asignada, puede leer las notas y agregar las suyas. Quienes no pueden abrir la tarjeta no ven sus notas. Cuando alguien agrega una nota, se notifica a la persona a la que está asignada la tarjeta (o a todos los integrantes del grupo asignado), junto con quienes ya hayan escrito una nota en la tarjeta. La persona que escribió la nota no recibe notificación.

### Correos de asignación {#assignment-emails}

Cuando una tarjeta se asigna a una persona, B1 le envía un correo de inmediato. El correo indica de quién es la tarjeta, el flujo de trabajo y el paso, las fechas de creación y vencimiento, y a quién está asignada. Su botón **Abrir tarjeta** abre la tarjeta en la aplicación web móvil de B1. Consulte [Mis tareas](../../b1-church/getting-started/my-tasks.md).

Las personas que desactivaron el correo electrónico de **Tareas y seguimientos** en sus [Preferencias de notificación](../../b1-church/getting-started/notification-preferences.md) no reciben este correo. Las tarjetas asignadas a un grupo no envían ninguno.

### Acciones masivas

Seleccione las casillas de varias tarjetas para actuar sobre ellas en conjunto. Para elegir todas las tarjetas de un paso a la vez, marque la casilla **Seleccionar todo** en el encabezado de la columna de ese paso; márquela de nuevo para quitar la selección. Aparece una barra de herramientas que le permite **Completar**, **Posponer** (incluido **Elegir una fecha…**), **Asignar** (reasignar) o **Mover a…** otro paso para todas las tarjetas seleccionadas a la vez.

## Enrutar tarjetas con resultados y condiciones {#routing-cards-with-outcomes-and-conditions}

El enrutamiento controla adónde va una tarjeta cuando sale de un paso. Abra el editor de un paso para configurar dos tipos de enrutamiento.

### Botones de resultado

Los resultados son botones que aparecen en el panel de la tarjeta cuando está completando una tarjeta de ese paso. En lugar de un único botón **Completar**, puede ofrecer opciones como "Se unió a un grupo" o "No interesado". Cada resultado puede:

- Enviar la tarjeta a **otro paso** de este flujo de trabajo,
- **Transferir la tarjeta** a un flujo de trabajo diferente por completo, o
- **Cerrar** la tarjeta.

Así, una sola decisión puede llevar a la persona por caminos distintos.

### Enrutamiento automático (condicional) {#automatic-routing-conditional}

Las rutas automáticas mueven una tarjeta hacia adelante **en el momento en que entra a un paso** (y después de que terminan sus acciones automatizadas), sin que nadie haga clic, si la persona cumple un conjunto de condiciones. Agregue una ruta, elija el paso de destino y defina una o más **condiciones** (por ejemplo, el campus, la edad o el estado de membresía de la persona). Los campos de texto pueden coincidir exactamente o con **contiene**, **empieza con** o **termina con**. Una ruta sin condiciones coincide con todos.

Las condiciones de fecha (Fecha de hoy, Fecha de nacimiento o Aniversario) pueden comparar la fecha completa o solo una parte: el día de la semana, el **Día del mes**, el **Mes** o los años transcurridos. Para la Fecha de nacimiento o el Aniversario de una persona, **Día del mes** ofrece una opción relativa **Hoy**, así que una condición como *Fecha de nacimiento · Día del mes = Hoy* coincide con las personas cuyo cumpleaños cae en el día del mes de hoy. **Mes** ofrece **Mes anterior**, **Mes actual** y **Mes siguiente**. Los valores relativos como estos se calculan según la zona horaria de su iglesia, para que coincidan con el día del calendario de su iglesia y no con el del servidor.

El grupo de condiciones **Ofrendas** tiene **Donante regular inactivo**, que encuentra a personas que solían dar con regularidad y luego dejaron de hacerlo. Configure tres números: *Dio en al menos* **3** *de las últimas* **12** *semanas, y luego nada en las últimas* **3** *semanas* (esos son los valores predeterminados). Las semanas se cuentan hacia atrás desde hoy, en la zona horaria de su iglesia, y una ofrenda reembolsada no cuenta. Es más útil en un [activador programado](#schedule-triggers), por ejemplo, una regla semanal que agrega a los donantes inactivos a un tablero de seguimiento pastoral. La condición solo mira las fechas de las ofrendas, nunca los montos, y las tarjetas y alertas nunca muestran montos. Como revela quién ha dejado de dar, solo las personas que pueden ver donaciones ven esta opción y pueden agregarla, cambiarla o quitarla.

Si las condiciones de una ruta no se pueden verificar por alguna razón, esa ruta se trata como que no coincide. La tarjeta se queda en el paso (o sigue otra ruta que sí coincida) en lugar de quedar atascada.

:::info
En el tablero, cada columna de paso muestra pequeñas anotaciones que describen su enrutamiento, por ejemplo, la etiqueta de un resultado o "si coincide" seguido de una flecha hacia el paso o flujo de trabajo de destino.
:::

## Pasos completamente automatizados {#fully-automated-steps}

Puede hacer que un paso se ejecute por completo por su cuenta, sin que nadie lo trabaje. Dele sus **acciones automatizadas** y agregue una **ruta automática** (sin condiciones) que apunte al siguiente paso. Cuando una tarjeta entra, se ejecutan las acciones y luego la ruta la avanza de inmediato: la tarjeta pasa directamente.

:::tip
Combínelo con **Esperar**: *Enviar correo de bienvenida → Esperar 3 días → avanzar automáticamente al paso "Llamada personal"*. El correo y el tiempo se manejan por usted, y un voluntario solo ve la tarjeta cuando llega el momento del contacto humano.
:::

## Activadores {#triggers}

Los activadores agregan personas a un flujo de trabajo automáticamente cuando ocurre algo, para que nunca tenga que agregar tarjetas a mano. En el tablero de un flujo de trabajo, haga clic en la pestaña **Activadores** y luego en **Agregar activador**. Asígnele un **Nombre** (aparece en cada tarjeta que crea como **Agregada por activador:**) y elija uno de dos tipos con el interruptor de arriba: **Cuando ocurre algo** o **Según un horario**. El tipo no se puede cambiar una vez guardado el activador. Agregar, editar, pausar y eliminar activadores requiere el permiso de administrar flujos de trabajo (vea [Quién puede hacer qué](#who-can-do-what)).

### Activadores de eventos

Se activan en cuanto cambia un registro en B1. Bajo **Cuando ocurre esto**, elija el evento:

| Evento | La tarjeta se refiere a | Campos por los que puede filtrar |
|---|---|---|
| **Persona · Creada** / **Persona · Actualizada** | la persona | **Estado de membresía**, **Género**, **Estado civil** |
| **Donación · Creada** | el donante | **Monto**, **Método**, **Donante nuevo** (Sí/No), **Estado de membresía del donante**, **Fondo** |
| **Ofrenda recurrente · Creada** | el donante | **Monto**, **Fondo**, **Frecuencia** (**Semanal**, **Cada 2 semanas**, **Mensual**, **Trimestral**, **Anual**) |
| **Grupo · Miembro se unió** / **Grupo · Miembro salió** / **Grupo · Solicitud de ingreso** | el miembro | **Grupo**, **Nombre del grupo** |
| **Grupo · Creado** | el grupo | **Nombre del grupo**, **Categoría** |
| **Formulario · Enviado** | la persona a la que se refiere el formulario, o si no, la persona que inició sesión y lo envió. Un envío que no está ligado a nadie recibe una tarjeta con el nombre de quien lo envió o del formulario | **Formulario**, **Estado de membresía de quien envió** |
| **Registro de entrada · Registrado** | la persona que hizo el registro de entrada | **Grupo**, **Estado de membresía** |
| **Evento · Inscripción creada** / **Evento · Inscripción cancelada** | la persona inscrita | **Evento**, **Estado de membresía de la persona inscrita** |
| **Lista · Miembro agregado** / **Lista · Miembro quitado** | la persona | **Lista**, **Nombre de la lista** |

Algunos ejemplos: agregar a cualquiera cuyo estado cambie a *Visitante* o *Invitado* (el estado que se da a las personas que se registran por sí mismas) con **Persona · Actualizada**; agregar una ofrenda primeriza o grande a un flujo de agradecimiento con **Donación · Creada**; agradecer a un donante que se compromete a dar regularmente con **Ofrenda recurrente · Creada** (se activa una sola vez, cuando se configura la ofrenda recurrente por primera vez, no cuando se modifica después); o convertir un formulario "Soy nuevo" en seguimiento con **Formulario · Enviado**.

Un activador **Donation · Created** se inicia para una ofrenda que tiene un donante y un pago completado:

- Una ofrenda **Anonymous** no inicia nada. Si luego la edita y elige al donante, el activador se inicia entonces.
- Una ofrenda en línea que sigue pendiente (un pago bancario en espera de liquidarse) o que fue rechazada no inicia nada. Inicia el activador cuando el pago se completa, incluida una ofrenda rechazada que se reintenta con éxito.
- Para una ofrenda dividida entre varios fondos, **Fund** *is* (o *is one of*) coincide cuando cualquier fondo de la ofrenda coincide, **Fund** *is not* (o *is not one of*) coincide solo cuando ninguno de sus fondos coincide, y **Amount** compara el total de la ofrenda, no la parte de un solo fondo.

Bajo **Solo si**, agregue condiciones para que solo los registros que coincidan inicien una tarjeta. Cada fila de condición tiene un **Campo**, un **Operador** y un **Valor**: los campos de texto ofrecen *es*, *no es*, *contiene*, *es uno de* y *no es uno de*; los números ofrecen *es*, *no es*, *mayor que*, *menor que*, *al menos* y *como máximo*; y los campos de opción como Fondo, Grupo o Estado de membresía ofrecen *es*, *no es*, *es uno de* y *no es uno de*, con un menú desplegable de los valores de su iglesia. Elija **Cumplir TODAS las condiciones** o **Cumplir ALGUNA condición** para decidir cómo se combinan varias filas. Sin filas, el activador dice *"Se ejecuta para cada evento que coincida."*

Agregar un disparador de **Donation** o **Recurring gift**, o dirigir uno a otro flujo de trabajo, también requiere permiso para ver donaciones, porque cada tarjeta muestra quién dio.

### Activadores programados {#schedule-triggers}

Se ejecutan de forma recurrente: elija **Diario**, **Semanal**, **Mensual** o **Anual** en **Se repite**, según un conjunto de condiciones. Úselos para comunicaciones basadas en el tiempo, como *todas las personas que cumplen años hoy* (Fecha de nacimiento · Día del mes = **Hoy**, con el mes coincidiendo con **Mes actual**) o un seguimiento *mensual*. Incluso sin **Solo una vez por persona**, un activador programado no vuelve a agregar a la misma persona dentro de un mismo período de repetición (un día, semana, mes o año, según la frecuencia con que se ejecute).

Las condiciones programadas usan el mismo editor de condiciones que el [enrutamiento automático](#automatic-routing-conditional), incluidas las condiciones de fecha, de ofrendas y de atributos personales. Guarde primero el activador; el área **Condiciones** ofrece entonces **Agregar condición**, y cada condición guardada aparece como una etiqueta que puede quitar. Un activador programado sin condiciones no coincide con nadie, así que siempre agregue al menos una.

Los activadores programados se ejecutan temprano en cada día, en la [zona horaria](../settings/church-settings.md#time-zone) de su iglesia, dentro de unas dos horas después de medianoche. Por lo tanto, una regla diaria de cumpleaños agrega a las personas en su cumpleaños según el calendario local, no el día anterior.

### Configuración para todos los activadores

- El **Paso inicial** en el que aterriza la nueva tarjeta (por defecto, **Primer paso**).
- **Solo una vez por persona** -- para que la misma persona no sea agregada dos veces al flujo de trabajo por el activador. Con esta opción activada, cualquier persona que ya tenga una tarjeta en este flujo de trabajo se omite. Se activa por defecto en cada activador nuevo, excepto **Donation · Created**, donde empieza desactivada para que se agradezca a la persona donante por cada ofrenda; actívela allí para un flujo de trabajo de una sola vez, como una bienvenida por la primera ofrenda.
  - **Agregar de nuevo después de cerrar su tarjeta**: aparece cuando **Solo una vez por persona** está activada. Márquela para permitir que el activador vuelva a agregar a alguien una vez cerrada su tarjeta anterior en este flujo de trabajo. Una persona nunca tiene dos tarjetas abiertas en el flujo de trabajo al mismo tiempo. Úselo para situaciones que pueden ocurrir más de una vez, como un visitante que regresa o un proceso anual.
- **Activo**: encienda o apague el activador sin eliminarlo.

:::tip
Combine un activador de **Formulario · Enviado** con la plantilla **Seguimiento de visitante nuevo** para convertir su formulario "Tarjeta de conexión" o "Soy nuevo" en un flujo automático de seguimiento.
:::

### Administrar activadores

La pestaña **Activadores** muestra cada activador con su evento (o **Según un horario · Semanal**, etc.) y un resumen de sus condiciones, como *Cumplir TODAS las condiciones (2)*. Haga clic en un activador para editarlo. Los iconos de cada fila le permiten:

- **Ejecutar ahora**: aplica el activador a las personas que ya coinciden, en lugar de esperar al próximo evento. Para un activador programado, esto ejecuta la regla de inmediato. Para **Persona · Creada** o **Persona · Actualizada**, revisa a todos en su directorio según las condiciones. Para **Grupo · Miembro se unió** o **Lista · Miembro agregado**, agrega a los miembros actuales del grupo o la lista indicados en una condición de **Grupo** o **Lista** (el activador debe tener una). Otros tipos de evento no se pueden ejecutar bajo demanda. Al terminar, aparece un mensaje que dice *"Aplicado a 12 personas; 3 omitidas (ya están en el flujo de trabajo)."* **Solo una vez por persona** y la regla del período de repetición siguen aplicando.
- **Pausar automatización**: detiene el activador sin eliminarlo. Pausar también pone en espera las ejecuciones que todavía estén esperando, y la fila muestra una insignia **Pausado**. **Reanudar automatización** lo vuelve a encender y deja que las ejecuciones retenidas continúen.
- El icono de papelera elimina el activador. Las tarjetas que ya creó permanecen en el tablero, con la etiqueta *(activador eliminado)*.

### Historial de ejecuciones

Debajo de la lista de activadores, **Historial de ejecuciones** registra cada vez que se disparó un activador, con **Cuándo**, qué **Activador**, la **Persona** a la que se refería, un **Estado** y cuántos **Intentos** tomó. Haga clic en **Actualizar** para refrescar la lista. Los estados son:

- **Exitoso**: se creó la tarjeta.
- **Pendiente**: el primer intento falló y B1 volverá a intentarlo; los reintentos siguen aproximadamente 5 minutos, 30 minutos, 2 horas, 12 horas y 24 horas después.
- **Fallido**: fallaron seis intentos. Pase el cursor sobre el estado para ver el último error y haga clic en **Reintentar** cuando se haya corregido la causa.
- **Pausado**: la ejecución está en espera porque su activador se pausó (o usted pausó esta ejecución). Use **Reanudar** para que continúe, **Reintentar** para intentarla de inmediato, o **Pausar** en una ejecución pendiente para retenerla.

Una ejecución reintentada nunca crea una segunda tarjeta para la misma persona: si la tarjeta ya existe, la ejecución se marca como exitosa y no se agrega nada.

## Confirmaciones de asignación de servicio {#serving-assignment-confirmations}

Un tipo especial de flujo de trabajo puede dar seguimiento a [solicitudes de servicio](./plans.md#assigning-team-members) hasta que cada voluntario acepte o rechace. En lugar de personas, cada tarjeta de este tablero registra **una asignación**: una persona en un puesto en un plan. Dos roles o dos servicios para la misma persona tienen tarjetas separadas. Esto es opcional: nada cambia para un plan hasta que seleccione un flujo de trabajo de confirmación en su configuración.

### Configurarlo

1. En la página Flujos de trabajo, haga clic en **Agregar flujo de trabajo** y elija la plantilla **Confirmación de asignación de servicio**. (O comience con un **Flujo de trabajo en blanco** y configure su **Propósito del flujo de trabajo** como **Confirmación de asignación de servicio**.) Crear desde la plantilla requiere permiso para enviar mensajes de texto, porque incluye un paso de texto.
2. Revise los pasos. La plantilla comienza con:
   - **Solicitar y esperar respuesta**: envía la solicitud de servicio por correo electrónico y por mensaje de texto, espera 2 días, envía un correo de recordatorio, espera 1 día más y luego avanza la tarjeta automáticamente.
   - **Llamar al voluntario sobre la solicitud sin respuesta**: un paso para que una persona llame al voluntario, que vence en 1 día. Configure un **Responsable predeterminado** en este paso. Si no tiene uno, la tarjeta va al líder del ministerio, o al equipo del ministerio si no hay líder.
3. Edite las esperas, los mensajes y los pasos para ajustarlos a su iglesia.
4. Abra la [configuración de un plan](./plans.md#plan-settings) y elija este flujo de trabajo en **Flujo de trabajo de confirmación**.

Estos flujos de trabajo usan una acción **Enviar solicitud de servicio** en lugar de **Enviar correo electrónico** y **Enviar mensaje de texto**. Elija **Correo electrónico** o **Mensaje de texto** y, opcionalmente, escriba un **Mensaje de solicitud**. La solicitud siempre incluye el rol, el plan, la fecha del servicio y un enlace para responder; puede usar `{{planName}}`, `{{positionName}}` y `{{serviceDate}}` en su mensaje. Deje el mensaje vacío para usar la solicitud predeterminada. Las preferencias de notificación de los voluntarios, su consentimiento para mensajes de texto, su proveedor de mensajes y la aprobación de correo de su iglesia se aplican todas, y cualquier intento omitido o bloqueado se registra en la tarjeta. **Enviar correo electrónico**, **Enviar mensaje de texto** y **Agregar a flujo de trabajo** no están disponibles en estos tableros.

La pestaña **Activadores** de un flujo de trabajo de confirmación explica cómo se inician las tarjetas en lugar de ofrecer activadores, y estos flujos de trabajo no aparecen en las listas de **Agregar a flujo de trabajo** de las personas.

### Cómo se inician y cierran las tarjetas

- Las tarjetas se inician cuando usted **Notifica** a los voluntarios de un plan publicado (vea [Notificar a los voluntarios](./plan-validation.md#notifying-volunteers)). Cada asignación nueva y sin respuesta recibe una tarjeta. Guardar, publicar, copiar o completar automáticamente un plan no contacta a nadie por sí solo, y los planes en lápiz no envían nada.
- Los voluntarios siguen recibiendo la alerta habitual dentro de la aplicación. El seguimiento por correo y mensaje de texto viene del flujo de trabajo.
- Cuando el voluntario es un niño, sus padres también reciben la solicitud, y el historial de la tarjeta muestra cada mensaje enviado a un padre o madre. Vea [Cuando un voluntario es un niño](./plans.md#child-volunteers).
- Cuando el voluntario **acepta o rechaza**, su tarjeta se cierra automáticamente, junto con cualquier tarea de seguimiento vinculada a ella.
- El panel de la tarjeta muestra el puesto, la fecha del servicio y un enlace al plan. En lugar de **Completar**, el botón dice **Registrar seguimiento realizado**. Al hacer clic, se registra que alguien hizo el seguimiento, pero la tarjeta permanece abierta y asignada (se muestra como **Esperando respuesta**) hasta que el voluntario responda o venza el plazo de respuesta.
- El plazo de respuesta es el final del último horario de servicio en el que el equipo del puesto sirve. Si el plan no tiene horarios correspondientes, es el final del día del servicio. Si nadie ha respondido para entonces, la tarjeta se cierra con **Plazo de respuesta vencido** y una tarea **Revisar solicitud de servicio sin respuesta** se envía al responsable actual de la tarjeta o al líder del ministerio para que alguien decida cómo cubrir el puesto. La asignación sigue como **Sin confirmar**.
- Quitar la asignación, cambiar su persona, puesto o fecha del plan, devolver el plan a lápiz, o cambiar el plan a un flujo de trabajo de confirmación diferente cierra la tarjeta. Una tarjeta cerrada nunca se reabre con otra **Notificación**; agregue una nueva asignación para enviar una solicitud nueva.

:::info
Para las solicitudes enviadas a través de un flujo de trabajo de confirmación, los [recordatorios a voluntarios](./plans.md#volunteer-reminders) solo se envían a los voluntarios que hayan **aceptado**, para que las personas que esperan responder no reciban recordatorios además de los seguimientos del flujo de trabajo.
:::

## Mis tarjetas

Los voluntarios y el personal no necesitan revisar cada tablero para encontrar su trabajo. La lista **Mis tarjetas** de la página **Mi trabajo** muestra cada tarjeta asignada al usuario actual en todos los flujos de trabajo. Para llegar ahí, haga clic en **Mis tarjetas** en la parte superior de la página Flujos de trabajo, o abra **Servicio > Mi trabajo** en el menú de salto. Al hacer clic en una tarjeta se abre su panel de detalles directamente en la página Mi trabajo, donde puede trabajarla o quitarla sin salir de la página. Si puede ver flujos de trabajo, el panel también tiene un enlace **Abrir tablero del flujo de trabajo** al tablero al que pertenece la tarjeta.

## Informes

Abra un flujo de trabajo y haga clic en **Informes** para ver las estadísticas de ese flujo de trabajo:

- **Vencidas**: la cantidad de tarjetas que superaron su fecha de vencimiento.
- **Tarjetas por paso**: cuántas tarjetas hay actualmente en cada paso, mostradas como un gráfico de columnas.
- **Completadas (30 días)**: el rendimiento de los últimos 30 días, mostrado como un gráfico de líneas.

Use estos datos para detectar cuellos de botella, por ejemplo, un paso donde se acumulan tarjetas y nunca avanzan.

## Quién puede hacer qué {#who-can-do-what}

El acceso a los flujos de trabajo proviene de la sección **Tareas** de los permisos de un rol (vea [Roles y permisos](../settings/roles-permissions.md)), en tres niveles:

| Usted quiere... | Necesita |
|---|---|
| Trabajar las tarjetas asignadas a usted (o a sus grupos) desde **Mi trabajo**, agregar notas, completarlas | Nada adicional: todo miembro del personal que inicia sesión tiene **Mi trabajo** |
| Abrir la lista de **Flujos de trabajo**, abrir tableros, leer tarjetas, ver activadores e informes | Permisos de **Ver** tareas y flujos de trabajo |
| Arrastrar y editar cualquier tarjeta, agregar tarjetas, usar acciones masivas, cambiar el nombre o eliminar tareas | Permisos de **Editar** tareas y flujos de trabajo (tarjetas y tareas) |
| Agregar, editar, duplicar o eliminar flujos de trabajo y pasos, configurar acciones y enrutamiento, administrar activadores, ejecutar o pausar la automatización | Permisos de **Administrar** tareas y flujos de trabajo |

Sin el nivel de ver, la página Flujos de trabajo muestra *"No tiene acceso a esta sección."*, y una tarjeta abierta desde **Mi trabajo** no tiene enlace **Abrir tablero del flujo de trabajo** ni lista de pasos. Crear un flujo de trabajo de **Confirmación de asignación de servicio** desde su plantilla también requiere permiso para enviar mensajes de texto, porque la plantilla incluye un paso de texto.

## Artículos relacionados

- [Tareas](./tasks.md): las acciones individuales en las que se basan las tarjetas de los flujos de trabajo
- [Formularios](../forms/index.md): cree los formularios que pueden activar flujos de trabajo
- [Grupos](../groups/index.md): los grupos en los que puede colocar a las personas una acción **Agregar a grupo**
- [Planes de servicio](./plans.md): elija un flujo de trabajo de confirmación para las solicitudes de servicio de un plan
- [Roles y permisos](../settings/roles-permissions.md): controle quién puede ver, editar y administrar los flujos de trabajo

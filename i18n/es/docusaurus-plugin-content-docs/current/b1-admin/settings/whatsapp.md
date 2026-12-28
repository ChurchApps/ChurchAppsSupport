---
title: "Mensajes de texto por WhatsApp"
description: "Envíe mensajes de texto de B1 por WhatsApp: conecte el número propio de su iglesia, obtenga plantillas de mensajes aprobadas por Meta y conozca en qué se diferencia el envío respecto a SMS."
---

# Mensajes de texto por WhatsApp

<div class="article-intro">

Si sus miembros usan WhatsApp en lugar de SMS, puede elegir WhatsApp como proveedor de mensajes de texto de su iglesia. Los mensajes de texto a grupos e individuos, los recordatorios, las solicitudes de servicio, los mensajes de flujos de trabajo y los mensajes de registro de entrada se envían entonces desde el número de WhatsApp propio de su iglesia. La configuración se realiza en parte en B1 Admin y en parte en el sitio web de Meta, la empresa que es dueña de WhatsApp.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Un número de teléfono de la iglesia que pueda recibir un SMS o una llamada de voz y que **no esté en uso en WhatsApp**. Un número que ya esté en WhatsApp debe eliminarse allí primero, y no puede usarse en la app de WhatsApp o WhatsApp Business mientras esté conectado a B1.
- Una cuenta de Facebook para la persona que hace la configuración
- Una tarjeta de pago para los cargos de mensajes de Meta
- La dirección web de la política de privacidad de su iglesia, que Meta solicita al publicar su app
- Un usuario de B1 Admin que pueda editar la configuración de la iglesia y enviar mensajes de texto
- Permiso de las personas a las que enviará mensajes (consulte [Obtener permiso](#getting-permission))

</div>

## Cómo se diferencia WhatsApp de SMS {#how-whatsapp-differs-from-sms}

- **Meta aprueba primero la redacción.** B1 envía cada mensaje de WhatsApp con una **plantilla**, que es una redacción que Meta ha revisado. Una plantilla puede tener espacios en blanco que usted completa cada vez. B1 le ofrece dos plantillas generales para enviar, de modo que puede empezar sin escribir las suyas.
- **Meta cobra directamente a su iglesia.** El precio depende del tipo de mensaje y del país del destinatario. Los mensajes de marketing, que incluyen los anuncios generales, suelen costar más que los mensajes de utilidad, como los recordatorios. Consulte [precios de Meta](https://business.whatsapp.com/products/platform-pricing).
- **Las cuentas nuevas tienen un límite diario.** Puede iniciar mensajes con hasta 250 personas distintas en cualquier período de 24 horas. Verificar su organización con Meta es una forma de aumentar el límite a 2.000.
- **La entrega no está garantizada.** Meta puede limitar cuántos mensajes de marketing recibe una persona, y no los entrega a números de Estados Unidos.
- **Los mensajes son más cortos.** Un mensaje que usted escribe puede tener hasta 900 caracteres, y sus saltos de línea se eliminan.

## Configure su cuenta de Meta {#set-up-your-meta-account}

Mantenga abierta una nota privada mientras trabaja. Reunirá tres valores para B1: un **token de acceso**, un **WhatsApp Business Account ID** y un **phone number ID**.

:::info
Meta cambia sus pantallas con frecuencia, así que un botón puede tener un nombre ligeramente distinto al que se muestra aquí. La [guía de inicio](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) de Meta tiene los pasos más recientes.
:::

### 1. Cree una app de Meta {#create-a-meta-app}

1. Vaya al [Meta App Dashboard](https://developers.facebook.com/apps/), inicie sesión y haga clic en **Create App**.
2. Escriba un nombre, como el nombre de su iglesia, y un correo de contacto.
3. Elija **Connect with customers through WhatsApp** y haga clic en **Next**.
4. Elija el portafolio comercial de su iglesia, o cree uno si todavía no tiene.
5. Complete las pantallas restantes y haga clic en **Create app**.
6. Haga clic en **Start using the API**. En **API Setup**, seleccione su cuenta o haga clic en **Create a WhatsApp Business account**.
7. Copie el ID de la cuenta. Este es su **WhatsApp Business Account ID**. Meta lo llama ahora **Messaging account ID** en algunas pantallas.

### 2. Agregue su número de teléfono {#add-your-phone-number}

1. En **API Setup**, agregue el número de teléfono de su iglesia. Meta también le da un número de prueba, pero no lo use en B1.
2. Escriba el nombre de su iglesia como nombre para mostrar. Este es el nombre que ven las personas en WhatsApp.
3. Introduzca el código que Meta envía al número por SMS o llamada de voz.
4. Seleccione su número en la lista **From** y copie su **Phone number ID**. Es un ID largo, no el número de teléfono en sí.
5. En [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), agregue un método de pago a la cuenta.

### 3. Cree un token de acceso permanente {#create-a-permanent-access-token}

El token que ofrece **API Setup** es para pruebas y pronto deja de funcionar. Cree uno permanente en su lugar:

1. Abra [Meta Business Settings](https://business.facebook.com/settings/) y haga clic en **System users**.
2. Haga clic en **Add**, escriba un nombre como *B1* y elija el rol **Admin**.
3. Seleccione el nuevo usuario del sistema y haga clic en **Assign assets**.
4. Seleccione su app y active **Manage app**. Luego seleccione su cuenta de WhatsApp y active el control total. Si Meta muestra una cuenta de WhatsApp y una cuenta de mensajería por separado, haga esto para ambas.
5. Haga clic en **Assign assets**. Puede tardar unos minutos en aparecer el cambio.
6. Haga clic en **Generate token**, seleccione su app y elija la opción para un token que nunca expire.
7. Seleccione los permisos **whatsapp_business_messaging** y **whatsapp_business_management**.
8. Haga clic en **Generate token** y copie el token.

:::warning
Cualquiera que tenga este token puede enviar mensajes que su iglesia paga. No lo envíe por correo ni lo comparta en un chat.
:::

## Conecte WhatsApp en B1 Admin {#connect-whatsapp-in-b1-admin}

1. En la página **Settings**, haga clic en **Texting** en la lista de la izquierda y luego haga clic en **Edit** en la sección **Texting**.
2. Establezca **Provider** en **WhatsApp**.
3. Introduzca su **Access Token**, **WhatsApp Business Account ID** y **Phone Number ID**.
4. Haga clic en **Save**.

Al guardar se reemplaza su proveedor de mensajes de texto anterior. Si más adelante vuelve a ese proveedor, deberá introducir sus claves de nuevo.

### Registre su número {#register-the-number}

Meta no enviará mensajes desde su número hasta que esté registrado. Agregue y verifique el número con Meta primero, como se describe en [Agregue su número de teléfono](#add-your-phone-number).

1. Después de guardar los datos de WhatsApp, abra de nuevo la sección **Texting** con **Edit**. Busque **WhatsApp number**, que muestra su número, su nombre para mostrar y si está **Connected** o **Not connected**.
2. Si está **Not connected**, introduzca un **PIN de 6 dígitos**. Si el número ya tiene un PIN de verificación en dos pasos, introduzca ese. De lo contrario, elija uno nuevo, que pasará a ser el PIN del número.
3. Haga clic en **Register number**. Cuando funcione, verá *The number is registered with Meta.*

B1 no guarda el PIN, así que guárdelo junto con las demás contraseñas de su iglesia.

Si Meta aprueba más adelante un nuevo nombre para mostrar del número, haga clic en **Register again** para que el nuevo nombre tenga efecto. No lo necesita en ningún otro momento.

:::warning
Meta bloquea un número durante 72 horas después de 10 intentos de registro. Si recibe un error, léalo antes de volver a intentarlo.
:::

### Conecte las respuestas y los resultados de entrega {#connect-replies}

Esto permite a B1 registrar las respuestas STOP y marcar los mensajes que no pudieron entregarse. Su iglesia lo necesita antes de enviar mensajes a los miembros.

1. En B1 Admin, vuelva a la sección **Texting**. Si está cerrada, haga clic en **Edit**. Copie los dos campos de solo lectura: **Inbound (STOP) webhook URL** y **Webhook verify token**.
2. En el [Meta App Dashboard](https://developers.facebook.com/apps/), abra su app. Vaya a **Use cases**, haga clic en **Customize** junto al caso de uso de WhatsApp y abra **Configuration**.
3. Pegue la URL de entrada en **Callback URL** y el token de verificación en **Verify token**, y luego haga clic en **Verify and save**.
4. En la lista de campos de webhook, suscríbase a **messages**.
5. Haga clic en **Publish** en el menú de la app y complete lo que pide Meta, como un icono de app y la dirección de su política de privacidad. Hasta que la app esté publicada, Meta puede enviar a B1 solo eventos de prueba, y se perderían las respuestas STOP reales.

También necesita enviar al menos una plantilla general desde B1 Admin, como se describe a continuación. Ese paso le indica a Meta que envíe las respuestas de su cuenta a su app.

## Obtenga la aprobación de sus plantillas {#get-your-templates-approved}

Una vez guardado WhatsApp, aparece un área de **Message templates** en la sección **Texting**. Tiene dos plantillas generales:

| Plantilla | Se usa para | Categoría de Meta |
|---|---|---|
| **Reminder** | Recordatorios de eventos, servicio y tareas, solicitudes de voluntarios y mensajes de registro de entrada | Utility |
| **General announcement** | Cualquier cosa que escriba su personal, incluidos los mensajes a grupos y los mensajes de flujos de trabajo | Marketing |

1. Elija un **Language**: English, Français, Português o Kiswahili.
2. Debajo de cada plantilla, haga clic en **Submit to Meta**. El nombre de su iglesia se agrega a la redacción por usted.
3. Vuelva a abrir la sección más tarde para ver el estado: **In review**, **Approved** o **Rejected**. La revisión puede tardar hasta 24 horas.

Por ejemplo, el recordatorio en inglés dice:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Envíe cada plantilla general en un solo idioma, el que lee la mayoría de sus miembros. B1 no elige un idioma para cada persona. La palabra para responder es STOP en todos los idiomas.

Si solo se aprueba **General announcement**, los recordatorios se envían con ella. Lo contrario no es cierto: hasta que se apruebe **General announcement**, el personal solo puede enviar las plantillas que su iglesia haya escrito.

:::info
Meta decide la categoría final y puede rechazar una plantilla o cambiar su categoría más adelante. Si rechaza una, el motivo aparece debajo de la plantilla.
:::

### Escriba sus propias plantillas {#writing-your-own-templates}

Para los mensajes que envía con frecuencia, como una bienvenida a visitantes, escriba una plantilla en [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Una redacción específica es más clara para Meta que un anuncio general, y conserva sus saltos de línea.

- Marque cada espacio en blanco con llaves dobles, como `{{first_name}}` o `{{1}}`, y use cada espacio en blanco solo una vez.
- Ponga texto antes del primer espacio en blanco y después del último. Meta no acepta una plantilla que empiece o termine con un espacio en blanco.
- Mantenga los espacios en blanco en el cuerpo del mensaje. B1 no puede usar plantillas con una imagen, un video o un documento al principio, ni con espacios en blanco en el encabezado o en los botones.

Las plantillas aprobadas aparecen en **Your own templates** en la sección **Texting** y en la ventana de texto.

## Envíe un mensaje de prueba {#send-a-test-message}

Pruébelo con su propio número antes de enviar mensajes a los miembros:

1. Abra su propio registro en B1 Admin y compruebe que su número de móvil es correcto.
2. Haga clic en **Send text message**, escriba un mensaje corto y haga clic en **Send**.
3. Cuando el mensaje llegue a WhatsApp, responda **STOP**. Después de un momento, B1 debería mostrar que usted se ha dado de baja de los mensajes de texto.
4. Responda **START** para volver a recibir mensajes.

Si el mensaje llega pero STOP no tiene efecto, repase [Conecte las respuestas y los resultados de entrega](#connect-replies).

## Envío de mensajes {#sending-messages}

El botón **Text** funciona en los mismos lugares que con [otros proveedores de mensajes de texto](./church-settings.md#texting). En la ventana de texto:

- **Para usar una de sus propias plantillas**, elíjala en **WhatsApp template** y complete cada **Blank**. El mensaje terminado se muestra debajo de los espacios en blanco. Haga clic en una etiqueta como **First Name** para poner un campo de combinación en un espacio en blanco.
- **Para escribir un mensaje usted mismo**, deje seleccionada la opción **Write your own message**. Se envía dentro de la plantilla **General announcement**, en una línea, con hasta 900 caracteres.

[Los mensajes de flujos de trabajo](../serving/workflows.md#sending-a-text) no tienen lista de plantillas. Si el texto terminado coincide palabra por palabra con una de sus plantillas aprobadas, salvo por los espacios en blanco, B1 usa esa plantilla. De lo contrario, usa **General announcement**. Los recordatorios y los mensajes de registro de entrada funcionan igual, pero usan **Reminder**.

Las respuestas distintas de STOP y START no aparecen en B1.

:::warning
No dependa solo de WhatsApp para llegar a los padres en una emergencia. Un mensaje puede retrasarse o no entregarse en absoluto, así que tenga siempre una segunda forma de contactarlos.
:::

### Números de teléfono {#phone-numbers}

Lo mejor es guardar los números con el código de país, como +234 803 123 4567. Si un número no tiene código de país, B1 usa el país del número de WhatsApp de su iglesia. Para una iglesia con un número nigeriano, 0803 123 4567 pasa a ser +234 803 123 4567.

## Obtener permiso {#getting-permission}

Meta exige que las personas acepten antes de enviarles mensajes. La persona debe darle su número de móvil y confirmar que quiere recibir mensajes de su iglesia, y el nombre de su iglesia debe quedar claro cuando acepta. Un formulario en papel o un formulario en su sitio web es válido. Guarde un registro de quién aceptó y cumpla las leyes de privacidad de su país.

Los miembros activan los recordatorios por sí mismos con **WhatsApp messages** en sus [Preferencias de notificación](../../b1-church/getting-started/notification-preferences.md).

Cualquiera puede responder **STOP** para darse de baja. La excepción es una persona que oculta su número de teléfono detrás de un nombre de usuario de WhatsApp. B1 no puede saber quién envió ese STOP, así que si alguien le dice que sigue recibiendo mensajes, elimine el número de móvil de su registro en B1 Admin.

## Solución de problemas {#troubleshooting}

- **"Your templates could not be loaded"** -- El token de acceso o el WhatsApp Business Account ID son incorrectos, o al token le falta el permiso **whatsapp_business_management**. Compruebe que no introdujo el phone number ID en el campo equivocado.
- **Meta no puede verificar la URL de callback** -- Copie de nuevo la **Inbound (STOP) webhook URL** y el **Webhook verify token** desde B1 Admin. Ambos deben coincidir exactamente.
- **"The template was submitted, but Meta did not connect replies"** -- Su plantilla está bien, pero las respuestas STOP no llegarán a B1. Compruebe que el usuario del sistema tenga control total tanto de la app como de la cuenta de WhatsApp. Después, envíe de nuevo una plantilla general, en otro idioma si es necesario.
- **"Meta has not approved any of your WhatsApp templates yet"** -- Envíe las plantillas generales, o espere a que Meta termine su revisión.
- **"No approved WhatsApp template fits this message"** -- **General announcement** todavía no está aprobada, y el mensaje no coincide con ninguna de sus propias plantillas.
- **"Your number could not be loaded"** -- Revise el token de acceso y el **Phone Number ID**.
- **El registro falla con el error 133005** -- El PIN es incorrecto. Si lo olvidó, abra la configuración del número en WhatsApp Manager y cámbielo en **Two-step verification**.
- **El registro falla con el error 133016** -- Hubo demasiados intentos. Espere 72 horas y vuelva a intentarlo.
- **Todos los mensajes fallan** -- Compruebe que el número aparece como [**Connected**](#register-the-number), que la cuenta tiene un método de pago y que el **Phone Number ID** en B1 es el de su propio número y no el número de prueba de Meta.
- **Algunos mensajes fallan** -- Es posible que la persona no use WhatsApp en ese número, que haya alcanzado su límite diario o que Meta haya retenido un mensaje de marketing.

## Artículos relacionados {#related-articles}

- [Configuración de la iglesia: Mensajes de texto](./church-settings.md#texting) -- Otros proveedores de mensajes de texto
- [Enviar mensajes de texto a los miembros del grupo](../groups/group-members.md#texting-group-members) -- Enviar un mensaje a todo un grupo
- [Recordatorios de eventos](../calendars/event-reminders.md) -- Recordar a las personas los próximos eventos
- [Preferencias de notificación](../../b1-church/getting-started/notification-preferences.md) -- Lo que pueden controlar los miembros

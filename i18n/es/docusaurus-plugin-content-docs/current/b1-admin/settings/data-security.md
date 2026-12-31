---
title: "Seguridad de datos"
description: "Vea cómo ChurchApps protege los datos de su iglesia en B1 Admin, qué se guarda, qué servicios externos lo reciben, cuánto tiempo se conservan las copias y las herramientas de datos del RGPD."
---

# Seguridad de datos

<div class="article-intro">

Aunque no existe un sistema perfectamente seguro, ChurchApps se toma muy en serio la seguridad de los datos. Esta página explica las medidas que se toman para proteger todos los datos ingresados en B1.church Admin y en otros productos de ChurchApps.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Revise esta página para entender cómo se protegen los datos de su iglesia
- Configure [Roles y permisos](./roles-permissions.md) para controlar quién puede acceder a la información sensible
- Familiarícese con la [política de privacidad](https://churchapps.org/privacy)

</div>

## Limitar los datos sensibles almacenados {#limiting-sensitive-data-stored}

Nunca almacenamos los números completos de tarjetas ni de cuentas bancarias usados para donar. Con Stripe, los datos de la tarjeta van directamente del navegador o teléfono de quien dona a Stripe y nunca llegan a nuestros servidores. Para un método de pago guardado podemos conservar una descripción breve, como el tipo de tarjeta y los últimos cuatro dígitos.

Tampoco almacenamos contraseñas. Cada contraseña pasa por un hash unidireccional, así que nadie puede leerla de nuevo desde la base de datos, incluidos nosotros.

## Qué se almacena {#what-is-stored}

Lo que B1 guarda depende de lo que ingrese su iglesia. Gran parte es privada y algunos datos son sensibles:

- **Personas:** nombres, datos de contacto, fechas de nacimiento, género, estado civil, fotos, hogares y cualquier campo personalizado, nota y documento que agregue su iglesia
- **Niños:** los mismos datos que otras personas, además de registros de entrada y salida y de quién puede recogerlos
- **Datos de salud:** notas de las etiquetas de nombre, que a menudo contienen las alergias de un niño, y cualquier dato de salud que su iglesia ponga en un formulario, nota o campo personalizado
- **Donativos:** quién donó, cuándo, cuánto y a qué fondo
- **Asistencia, grupos y servicio**
- **Mensajes:** correos, mensajes de texto, conversaciones de grupo y mensajes privados enviados a través de B1
- **Inicios de sesión:** correos de inicio de sesión, horas de inicio de sesión y direcciones de internet

Estar en los registros de una iglesia también puede revelar la religión de una persona, que la ley del Reino Unido y de la UE considera sensible.

:::warning
Si alguien irrumpiera en los registros de una iglesia, cualquiera de los datos anteriores podría quedar expuesto. Los números completos de tarjetas y cuentas bancarias y las contraseñas legibles no, porque no los almacenamos. Ingrese solo lo que su iglesia necesita, y use [Roles y permisos](./roles-permissions.md) para limitar quién puede verlo.
:::

## Seguir las mejores prácticas estándar {#using-standard-best-practices}

Los datos se cifran en su camino hacia y desde nuestros servidores con HTTPS, y se cifran donde se almacenan en Amazon Web Services (AWS). Las bases de datos no se pueden alcanzar directamente desde internet.

Puede activar la [verificación en dos pasos](../profile/managing-profile.md#two-factor-sign-in) para su propia cuenta, y los Domain Admins pueden revisar los cambios en el [Registro de auditoría](../reports/audit-log.md).

## Copias de seguridad {#backups}

El archivo de cada iglesia se copia en un almacenamiento AWS separado, normalmente dentro de los 15 minutos posteriores a un cambio. También conservamos copias más antiguas, normalmente de hasta dos semanas, por si un problema no se nota de inmediato. Las copias hechas antes del mantenimiento de servidores se conservan hasta 30 días. Las copias de seguridad están cifradas y no son públicas.

Cuando elimina o anonimiza a alguien, el cambio es inmediato en B1, pero las copias más antiguas siguen guardando a esa persona hasta que se reemplacen o eliminen, lo que puede tardar hasta 30 días.

## Separación de datos {#data-segregation}

Los datos de cada iglesia se guardan en su propio archivo de base de datos. Sus personas, grupos, donaciones, asistencia, mensajes, tareas y contenido del sitio web se guardan en un archivo que pertenece solo a su iglesia, y ese archivo no acepta registros de otra iglesia. Dentro del archivo de una iglesia, cada parte de B1 (Membresía, Donaciones, Asistencia, Mensajería, Operaciones y Contenido) mantiene su propio conjunto de tablas.

Una base de datos compartida separada guarda lo necesario antes de elegir una iglesia, como las cuentas de inicio de sesión con contraseñas con hash, la lista de iglesias y a qué iglesias pertenece cada cuenta.

:::info
Como cada iglesia tiene su propio archivo, sus registros se mantienen separados de los de cualquier otra iglesia. Sus roles y permisos controlan quién dentro de su iglesia puede ver cada tipo de dato.
:::

## Acceso limitado {#limited-access}

Solo los administradores de servidores que lo necesitan pueden iniciar sesión en los servidores de producción. Actualmente son dos personas, que también son miembros de la junta directiva. No se da acceso a desarrolladores, voluntarios ni a otros miembros de la junta. Los trabajos automáticos también llegan a los servidores para publicar actualizaciones y mantener las bases de datos.

## Política de privacidad {#privacy-policy}

Sus datos son suyos, y nunca los vendemos. Sí compartimos parte de ellos con los servicios que nos ayudan a operar B1, enumerados en [Subprocesadores](#sub-processors). Puede leer nuestra política de privacidad completa [aquí](https://churchapps.org/privacy).

## Cumplimiento del RGPD {#gdpr-compliance}

ChurchApps respalda el cumplimiento del Reglamento General de Protección de Datos (RGPD) para iglesias con miembros en el Reino Unido o en la Unión Europea. Así abordamos los requisitos clave:

### Derechos de los interesados {#data-subject-rights}

ChurchApps ofrece herramientas para que las iglesias respondan a las solicitudes de los interesados:

- **Derecho de acceso (artículo 15)** — Los miembros pueden solicitar una copia de sus datos personales comunicándose con su iglesia. Los Domain Admins pueden exportar los datos de cualquier persona con **Exportar datos** en el registro de la persona, o desde la sección **Gestión de datos** del formulario de edición de la persona, en B1.church Admin.
- **Derecho de supresión (artículo 17)** — Los miembros pueden solicitar la eliminación de su cuenta directamente desde la página de su Perfil (consulte [Revisar solicitudes de eliminación de cuenta](../profile/account-deletion.md)), o comunicándose directamente con su iglesia. Los Domain Admins también pueden anonimizar los datos de una persona en todos los módulos desde la sección **Gestión de datos** de la página de detalle de la persona. La anonimización reemplaza la información personal por valores genéricos, pero conserva los registros agregados (totales de donaciones, recuentos de asistencia) necesarios para los informes financieros de la iglesia.
- **Derecho a la limitación (artículo 18)** — Los miembros pueden solicitar la limitación del tratamiento comunicándose con su iglesia, incluido el rechazo a las comunicaciones.
- **Derecho a la portabilidad de los datos (artículo 20)** — Los Domain Admins pueden exportar los datos personales en un formato JSON estructurado y legible por máquina, en nombre de los miembros que lo soliciten.

### Uso de las herramientas de gestión de datos {#using-the-data-management-tools}

Solo los **Domain Admins** pueden usar estas herramientas. Para acceder a las herramientas de datos del RGPD de una persona:

1. Vaya a **Personas** en B1 Admin y abra el registro de la persona.
2. Haga clic en **Editar** para entrar en el modo de edición.
3. Desplácese hasta la sección **Gestión de datos** (plegada de forma predeterminada) y haga clic para expandirla.
4. Use **Exportar datos** para descargar un archivo JSON con los datos almacenados de esa persona. No se incluyen los mensajes privados. (El mismo enlace **Exportar datos** también aparece entre las acciones debajo del nombre de la persona, sin necesidad de abrir el formulario de edición).
5. Use **Anonimizar** para reemplazar la información personal por valores genéricos. Se le pedirá que escriba `ANONYMIZE` para confirmar; esta acción no se puede deshacer.

:::warning
La anonimización es permanente. Los totales de donaciones y los recuentos de asistencia se conservan para fines de informes financieros, pero todos los identificadores personales (nombre, correo electrónico, dirección, etc.) se eliminan y no pueden recuperarse.
:::

### Tratamiento de datos {#data-processing}

ChurchApps actúa como **encargado del tratamiento** en nombre de su iglesia (el **responsable del tratamiento**). Para nuestros propios registros de las iglesias y líderes que se registran, ChurchApps es el responsable del tratamiento. Nuestro [Acuerdo de tratamiento de datos](https://churchapps.org/terms) describe las responsabilidades de cada parte, incluido el uso de subencargados, los procedimientos de notificación de brechas y el tratamiento de los datos al finalizar el servicio.

### Transferencias internacionales de datos {#international-data-transfers}

Los datos de ChurchApps están alojados en Amazon Web Services (AWS) en Estados Unidos. Las transferencias a AWS desde el Reino Unido o la UE están cubiertas por sus Cláusulas Contractuales Tipo (SCC) en virtud del [Anexo de tratamiento de datos de AWS](https://aws.amazon.com/compliance/data-processing-addendum/). El anexo de tratamiento de datos de AWS se incorpora automáticamente en las Condiciones de Servicio de AWS para todos los clientes. Los demás servicios enumerados abajo tienen sus propias condiciones.

Para más detalles sobre cómo se han evaluado los riesgos de las transferencias, consulte la [Evaluación de riesgos de transferencia](./transfer-risk-assessment.md).

### Subencargados {#sub-processors}

Estos servicios reciben algunos datos para que B1 funcione en los servidores de churchapps.org:

| Servicio | Para qué es | Qué puede recibir |
|---|---|---|
| **Amazon Web Services (AWS)** | Ejecuta nuestros servidores, almacena datos, envía correos | Todos los datos de B1 |
| **Vercel** | Ejecuta los sitios de b1.church y la aplicación para miembros | Páginas visitadas, dirección de internet y datos del navegador. Cuando alguien inicia sesión, su navegador también envía su nombre, correo y token de inicio de sesión |
| **Sentry** | Nos avisa cuando algo falla | Detalles de errores, que pueden incluir lo que se estaba guardando en ese momento, direcciones de páginas, dirección de internet y dispositivo. También registra los pasos en pantalla de algunas visitas, con el texto oculto y las imágenes bloqueadas |
| **Google Analytics** | Cuenta cómo se usa B1 | Páginas visitadas, dispositivo, ubicación aproximada y a qué sitio de iglesia correspondió |
| **HubSpot** y **Mautic** | Nuestro contacto con las iglesias que se registran | El nombre y la dirección de la iglesia, y el nombre y el correo de la persona que la registró. Mautic también recibe la dirección de correo usada al iniciar sesión, para contar los inicios de sesión de los líderes de cada iglesia |
| **OpenRouter**, **Vercel**, **OpenAI** y las empresas de IA a las que se conectan | Chat de ayuda, búsqueda de personas con IA y herramientas de IA para sitios web y sermones | Lo que escribe en la herramienta, que puede incluir un nombre, texto y fotos de sitios web, y subtítulos de sermones. La búsqueda de personas con IA no envía su lista de miembros |
| **Expo**, **Apple**, **Google** y los fabricantes de navegadores | Entregan notificaciones a teléfonos y navegadores | El texto de la notificación y la dirección del dispositivo para notificaciones |
| **Google** | Comprueba que no se trate de un robot cuando alguien dona, se registra o envía un formulario sin iniciar sesión, y muestra mapas en sitios web de iglesias | Dirección de internet, datos del navegador y la dirección que se muestra |
| **OpenStreetMap** | Ubica una iglesia en el mapa | La dirección de la iglesia |

Estos reciben datos solo si su iglesia o la persona que inicia sesión decide usarlos:

| Servicio | Qué puede recibir |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** o **ePayMints** | El nombre, datos de contacto, donativo y datos de pago de quien dona |
| Inicio de sesión de **Google** o **Microsoft** | Que la persona inicia sesión en B1. Nos envían el nombre, correo y foto de la persona |
| **Proveedores de mensajes de texto y WhatsApp**, como Twilio o Clearstream | Números de teléfono y texto de los mensajes |
| **Google Drive**, **Dropbox**, **OneDrive** y otros proveedores de almacenamiento de archivos y contenido | Los archivos que su iglesia enlaza o guarda allí |
| **Aplicaciones que conecta usted mismo** con una clave de API, un webhook o un asistente de IA | Lo que usted permita que la aplicación lea |

Si usted ejecuta B1 en su propio servidor, los servicios que configure ocupan el lugar de estos.

:::info
Para conocer en detalle cómo tratamos los datos personales, consulte nuestra [Política de privacidad](https://churchapps.org/privacy) y nuestras [Condiciones del servicio](https://churchapps.org/terms). Si tiene preguntas sobre el cumplimiento del RGPD, escríbanos a support@churchapps.org.
:::

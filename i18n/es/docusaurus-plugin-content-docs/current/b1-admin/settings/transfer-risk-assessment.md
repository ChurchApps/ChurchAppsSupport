---
title: "Evaluación de riesgo de transferencia"
description: "Registro de cumplimiento de ChurchApps para las transferencias de datos de iglesias del Reino Unido/EEE a EE. UU. en B1 Admin, que abarca salvaguardas, subprocesadores y controles de acceso."
---

# Evaluación de riesgo de transferencia

<div class="article-intro">

Este documento registra la evaluación de ChurchApps de riesgos asociados con transferencias internacionales de datos personales desde el Reino Unido/EEA a los Estados Unidos, según lo requerido bajo UK GDPR y EU GDPR. Este es un registro de cumplimiento interno mantenido por ChurchApps como procesador de datos.

</div>

**Última revisión:** diciembre de 2026

## 1. Detalles de transferencia

| Elemento | Detalle |
|---|---|
| **Exportador de datos** | Iglesias que usan ChurchApps (Controladores de datos) ubicadas en el Reino Unido/EEA |
| **Importador de datos** | ChurchApps (Procesador de datos), operando desde los Estados Unidos |
| **Categorías de sujetos de datos** | Miembros de iglesia, asistentes, visitantes, donantes, voluntarios, niños (gestionados por padres/administradores) |
| **Categorías de datos personales** | Nombres, direcciones de correo electrónico, números de teléfono, direcciones postales, fechas de nacimiento, género, estado civil, fotos de perfil, registros de donación, registros de asistencia, membresías de grupo, asignaciones de voluntarios, historial de mensajería, registros de inicio de sesión, y cualquier campo personalizado, nota, formulario y documento que agregue una iglesia |
| **Datos sensibles** | La membresía y la asistencia a una iglesia pueden revelar creencias religiosas (artículo 9 del RGPD). Las iglesias también pueden ingresar datos de salud, sobre todo alergias de niños en las notas de las etiquetas de nombre. También se guardan registros de donativos y mensajes privados. Nunca se almacenan los números completos de tarjetas ni de cuentas bancarias. |
| **Propósito de la transferencia** | Proporcionar servicios de software de gestión de iglesia (gestión de miembros, donaciones, seguimiento de asistencia, comunicaciones, programación de voluntarios, registro de eventos) |
| **País de destino** | Estados Unidos |
| **Mecanismo de transferencia** | Cláusulas contractuales estándar de la UE (SCC) y Apéndice de transferencia internacional de datos del Reino Unido (IDTA), incorporadas a través de la Adenda de procesamiento de datos de AWS. Otros subprocesadores se rigen por sus propios acuerdos, enumerados abajo |

## 2. Subprocesadores

| Subprocesador | Rol | Ubicación | Mecanismo de transferencia |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Alojamiento de infraestructura, almacenamiento de datos, entrega de contenido (región us-east-2) | Estados Unidos | AWS DPA con SCCs (incluidas automáticamente en los términos de servicio de AWS) |
| **Vercel** | Alojamiento de los sitios de b1.church y la aplicación para miembros, y herramientas de IA para sitios web | Estados Unidos | Por confirmar |
| **Sentry** | Informes de errores y grabaciones de algunas visitas, con el texto oculto | Estados Unidos | Por confirmar |
| **Google** (Analytics, reCAPTCHA, Maps, notificaciones push) | Conteos de uso, verificaciones de robots, mapas, notificaciones | Estados Unidos | Por confirmar |
| **HubSpot** | Registros de contacto de las iglesias que se registran | Estados Unidos | Por confirmar |
| **Mautic** | Registros de contacto de las iglesias que se registran, y conteos de inicios de sesión de los líderes de iglesia | Por confirmar | Por confirmar |
| **OpenRouter** y **OpenAI**, con las empresas de IA a las que se conecta OpenRouter | Chat de ayuda, búsqueda de personas con IA, herramientas de IA para sitios web y sermones | Estados Unidos | Por confirmar |
| **Expo** y **Apple** | Notificaciones push | Estados Unidos | Por confirmar |
| **OpenStreetMap** | Ubica la dirección de una iglesia en el mapa (sin datos de miembros) | Reino Unido y UE | No necesario para datos de miembros |
| **Stripe**, si la iglesia lo usa | Procesamiento de pagos para donativos | Estados Unidos | DPA de Stripe con SCC |

Las iglesias también pueden conectar otros servicios de pago, mensajes de texto y almacenamiento de archivos bajo su propio acuerdo con ese servicio. Vea [Seguridad de datos](./data-security.md#sub-processors) para la lista y lo que recibe cada uno.

Con Stripe, los datos de la tarjeta se envían directamente desde el navegador o teléfono de quien dona a Stripe. ChurchApps nunca almacena los números completos de tarjetas ni de cuentas bancarias.

## 3. Evaluación de riesgo

### 3.1 Encriptación

- **En tránsito:** Todos los datos están encriptados utilizando TLS/HTTPS para todas las comunicaciones entre usuarios y servidores de ChurchApps.
- **En reposo:** Los datos almacenados en AWS se encriptan en reposo usando encriptación administrada por AWS.

### 3.2 Controles de acceso

- El acceso al servidor de producción se limita a dos individuos que son miembros de la junta directiva de ChurchApps.
- Los desarrolladores, voluntarios y otros miembros de la junta no tienen acceso a servidores de producción ni bases de datos.
- Los servidores de base de datos están detrás de un firewall y no son directamente accesibles desde Internet.
- Los trabajos automáticos también llegan a los servidores para publicar actualizaciones y mantener las bases de datos.
- Cada iglesia solo puede acceder a sus propios datos mediante controles de acceso a nivel de aplicación.

### 3.3 Segregación de datos

Los datos de cada iglesia se guardan en su propio archivo de base de datos, separado del de cualquier otra iglesia. Una base de datos compartida guarda las cuentas de inicio de sesión (con contraseñas con hash), la lista de iglesias y a qué iglesias pertenece cada cuenta. El archivo de una iglesia contiene juntos sus registros de membresía, donaciones, asistencia, mensajería, tareas y contenido.

### 3.4 Minimización de datos

- No se almacenan los números completos de tarjetas ni de cuentas bancarias.
- Las contraseñas se almacenan usando hash unidireccional y no se pueden recuperar.
- Las iglesias controlan qué datos recopilan de sus miembros.

### 3.5 Derechos del sujeto de datos

ChurchApps proporciona herramientas técnicas que permiten a las iglesias cumplir con solicitudes de sujetos de datos:

- **Acceso y portabilidad:** Exportación completa de datos en formato JSON legible por máquina.
- **Eliminación:** Anonimización en todos los módulos, reemplazando datos personales con valores genéricos mientras se conservan registros agregados requeridos para reportes financieros. Las copias de seguridad aún pueden contener a la persona durante hasta 30 días.
- **Restricción:** El estado de membresía inactivo excluye individuos de búsqueda, directorio, reportes y mensajería mientras retiene su registro.
- **Rectificación:** Los miembros y administradores pueden editar información personal a través de la aplicación.

### 3.6 Notificación de incumplimiento

ChurchApps se compromete a notificar a las iglesias afectadas dentro de 72 horas después de enterarse de un incumplimiento de datos personales, como se documenta en los [Términos de servicio](https://churchapps.org/terms) (Sección 11.6).

### 3.7 Riesgo de acceso del gobierno estadounidense

El riesgo principal asociado con datos alojados en EE.UU. es el acceso potencial de autoridades del gobierno estadounidense bajo la sección 702 de FISA u Orden ejecutiva 12333. Este riesgo se evalúa como **bajo** por las siguientes razones:

- ChurchApps procesa registros de iglesias, que tienen poco valor de inteligencia, aunque pueden revelar creencias religiosas.
- Los sujetos de datos son miembros de iglesia y asistentes -- no categorías típicamente dirigidas por programas de vigilancia.
- El DPA de AWS incluye compromisos con respecto a solicitudes de acceso del gobierno e informes de transparencia.
- El Marco de privacidad de datos UE-EE.UU. (establecido en 2023) proporciona protecciones adicionales para transferencias de datos a organizaciones estadounidenses certificadas.

## 4. Conclusión general de riesgo

Los registros son sensibles. Pueden revelar creencias religiosas, e incluyen datos de niños, algunos datos de salud, donativos y mensajes privados. Una filtración podría causar daño real, así que las salvaguardas importan más que el bajo valor de inteligencia de los datos. Son:

- Cláusulas Contractuales Tipo para el almacenamiento de los registros de iglesias en AWS
- Encriptación en tránsito y en reposo
- Inicio de sesión en los servidores de producción limitado a dos personas autorizadas
- Un archivo de base de datos separado para cada iglesia
- Sin almacenamiento de números completos de tarjetas ni de cuentas bancarias, ni de contraseñas legibles
- Herramientas técnicas para ejercer los derechos del interesado

Con estas salvaguardas, el riesgo restante de almacenar registros de iglesias en Estados Unidos se evalúa como **bajo a medio**. Los acuerdos marcados como "Por confirmar" en la sección 2 aún no forman parte de esta conclusión.

## 5. Programa de revisión

Esta evaluación será revisada anualmente o cuando hay un cambio material en el procesamiento de datos, subprocesadores o marco legal que rige transferencias internacionales de datos.

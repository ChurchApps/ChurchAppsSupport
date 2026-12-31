---
title: "Seguridad del Registro de Entrada"
description: "Configura la seguridad infantil en B1 Admin: aforo de salas, ratio de voluntarios, listas de personas autorizadas a recoger, SMS para avisar a los padres y transmisiones de emergencia para el registro."
---

# Seguridad del Registro de Entrada

<div class="article-intro">

B1 incluye un conjunto de controles de seguridad infantil para el registro de entrada: límites de capacidad de sala y ratios voluntario-niño, orientación de edad y grado en el quiosco, tipos de registro que distinguen miembros, huéspedes y voluntarios, y una lista de recogida confiable por hogar que se verifica al salir. Esta página cubre cómo configurar cada función de seguridad en B1 Admin.

</div>

<div class="prereqs">
<h4>Antes de Comenzar</h4>

- Configure su [estructura de asistencia](setup.md) y [quioscos de registro](check-in.md)
- Las salas son [grupos](../groups/creating-groups.md) vinculados a horarios de servicio — la configuración de seguridad a continuación se encuentra en el grupo
- Página a padre y transmisión de emergencia requieren un proveedor de mensajes de texto conectado ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md), o Mutual Ministry)

</div>

## Capacidad de la Sala y Cierre de una Sala {#room-capacity-and-closing-a-room}

Cada sala de registro (grupo) puede aplicar sus propios límites. Abra el grupo, haga clic en **Edit** para editar su configuración, y encuentre la sección **Check-In Capacity**:

- **Capacity** -- El número máximo de personas que pueden registrarse en esta sala a la vez. Cuando la sala está llena, el registro se bloquea y el quiosco nombra la sala llena. El selector de salas del quiosco también marca cada sala como **Open** o **Full**, y se actualiza cada 30 segundos.
- **Guest Capacity** -- Un límite opcional separado sobre cuántos huéspedes puede contener la sala.
- **Closed for Check-In** -- Configure como **Yes** para detener todos los registros en esta sala inmediatamente (por ejemplo, cuando se cancela una clase o una sala no está disponible). Las salidas aún funcionan.

## Ratios de Voluntarios {#volunteer-ratios}

La misma sección **Check-In Capacity** en el grupo incluye reglas de personal:

- **Children per Volunteer** -- El número máximo de niños que cada voluntario registrado puede cubrir (p. ej., 5 significa un voluntario por cada cinco niños).
- **Minimum Volunteers** -- El número más pequeño de voluntarios que deben estar registrados antes de que los niños puedan registrarse en la sala.

Los voluntarios cuentan en estas reglas cuando se registran con el tipo **Volunteer** en el quiosco (ver [Tipos de Registro](#check-in-types) a continuación).

### Elegir Advertencia vs. Bloqueo {#choosing-warn-vs-block}

Qué tan estrictamente se aplican las ratios es una configuración de toda la iglesia:

1. En B1 Admin, vaya a **Settings** y abra la sección **Check-In**.
2. Configure **Volunteer Ratio Enforcement**:
   - **Warn (allow with confirmation)** -- El quiosco muestra una advertencia cuando una sala está fuera de ratio o bajo sus voluntarios mínimos, y un miembro del personal puede confirmar para proceder de todas formas. Este es el valor por defecto.
   - **Block (prevent check-in)** -- El registro en la sala se rechaza hasta que se registren suficientes voluntarios.

:::info
La capacidad y el cierre del registro son límites fijos -- la opción advertencia/bloqueo se aplica solo a los ratios de voluntarios.
:::

## Tipos de Registro {#check-in-types}

Cada registro indica si la persona es **Member**, **Guest** o **Volunteer**. El tipo se elige con fichas en la pantalla del hogar del quiosco (Member es el predeterminado); en una [estación de Registro asistido](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations), el voluntario que maneja el quiosco lo elige. Si se eligió mal un tipo, el personal puede corregirlo durante el servicio desde [Live Check-in](live-check-in.md#correcting-a-check-in-type). Los tipos alimentan las reglas de seguridad: los voluntarios proporcionan cobertura de ratio, y los invitados cuentan contra la capacidad de invitados de la sala.

## Orientación de Sala por Edad y Grado {#age-and-grade-room-guidance}

Puede dar a cada sala límites de edad o grado para que el quiosco guíe a las familias a salas apropiadas:

- En la configuración del grupo, use la sección **Age & Grade** para establecer la edad mínima/máxima (años y meses) y/o el grado de la sala.
- En el quiosco, las salas para las que un niño califica se resaltan y las salas para las que no se atenúan. Una sala atenuada aún puede elegirse con una confirmación del personal — la orientación nunca bloquea completamente. El quiosco marca cada sala como **Elegible**, **Fuera del rango de edad** o **Cerrada**; consulte [Orientación por edad y grado](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

Los grados cambian en la **fecha de promoción de grado** de su iglesia:

1. En B1 Admin, vaya a **Settings** y abra la sección **Grade Promotion**.
2. Establezca el mes y día en que su iglesia promueve estudiantes (por ejemplo, 1 de agosto). Las edades y grados en el quiosco se calculan a partir de la fecha de promoción más reciente.

## Personas de Recogida Confiables y No Autorizadas {#trusted-and-not-authorized-pickup-people}

Cada hogar puede tener una lista de personas que están — o no — autorizadas para recoger a sus hijos.

1. Abra la página de una persona en **People** y encuentre la tarjeta **Pickup**.
2. Haga clic en **Add**. Busque una persona existente, o agregue a alguien no en el sistema ingresando su **Name**, **Relationship** y una foto.
3. Configure el **Status**:
   - **Trusted** -- Al salir, esta persona aparece como una tarjeta de recogida toqueble con su foto, lo que hace que la recogida verificada sea rápida.
   - **Not Authorized** -- Si alguien intenta recoger bajo este nombre, el quiosco bloquea la salida con una advertencia. Un miembro del personal puede anular, y la anulación se registra en el registro de asistencia. La lista se vuelve a revisar cuando se confirma la salida, así que un cambio que hagas aquí surte efecto de inmediato, incluso si el quiosco ya tiene abierta la familia.

Haga clic en el chip de estado de una persona en la tarjeta para alternar entre Trusted y Not Authorized.

Cuando una persona de recogida se agregó desde la búsqueda de personas (por lo que está vinculada a un registro de persona), su número de teléfono aparece debajo de su nombre en la tarjeta **Pickup**: el número móvil, o el número de casa o del trabajo si no tiene móvil. Haga clic en él para llamar. Las personas agregadas solo por nombre no muestran teléfono.

:::tip
Agregue fotos a las personas de recogida confiables siempre que sea posible — la pantalla de salida muestra la foto para que los voluntarios puedan verificar visualmente a la persona frente a ellos.
:::

## Página a Padre y Transmisión de Emergencia {#page-a-parent-and-emergency-broadcast}

Ambas funciones envían mensajes de texto a través del proveedor de mensajes de texto conectado de su iglesia — no hay servicio SMS incorporado, por lo que debe configurarse primero uno de los proveedores compatibles. Si el suyo es [WhatsApp](../settings/whatsapp.md), tenga una segunda forma de contactar a los padres, porque la entrega no está garantizada.

- **Página a padre** -- Desde [Live Check-in](live-check-in.md#paging-a-parent) en B1 Admin, el personal hace clic en **Page parent** en la fila de un niño registrado para enviar un mensaje de texto a los adultos del hogar del niño (por ejemplo, "Por favor, venga a la guardería").
- **Transmisión de emergencia** -- Desde [Live Check-in](live-check-in.md#emergency-broadcast), el personal puede enviar un mensaje de texto a los adultos de cada hogar registrado para el servicio seleccionado a la vez. Para enviarlo hay que escribir **SEND** para confirmar.

Ambas acciones requieren el permiso **Edit Attendance**. Las personas que han optado por no recibir textos, o que no tienen número de móvil registrado, se omiten automáticamente -- B1 Admin informa cuántos mensajes se enviaron, cuántos fallaron y cuántos se omitieron.

:::info
La página y la transmisión de emergencia ya no están en el quiosco de B1 Checkin. El personal las envía desde Live Check-in en un teléfono, tableta o computadora con sesión iniciada en B1 Admin.
:::

## Revisar las salidas

En una estación de Registro asistido o de Salida del quiosco, el personal busca a la familia por código de seguridad, o por apellido o número de teléfono cuando falta la etiqueta de recogida, y puede registrar la salida de algunos de los niños mientras otros se quedan. Cada salida registra la hora y quién recogió al niño. El personal puede revisarlo en B1 Admin:

- **Durante el servicio** -- [Live Check-in](live-check-in.md) muestra la lista de cada sala, y su pestaña **Pickup history** enumera quién fue recogido, por quién y cuándo, para cualquier fecha.
- **Hoy, por sala** -- En la página de Asistencia, haga clic en **Hoy** junto a una sala para ver quién sigue ahí y quién ya fue recogido. Consulte [Ver quién está en una sala hoy](index.md#seeing-who-is-in-a-room-today).
- **Por sesión o persona** -- La lista de asistencia de la sesión y el historial de asistencia de cada persona muestran **Registrado por**, **Salida registrada** y **Recogido por**. Consulte [Detalles del registro](recording-attendance.md#check-in-details).

## Artículos Relacionados

- [Registro de Entrada](check-in.md) — configuración del quiosco y hardware
- [Live Check-in](live-check-in.md) -- supervisar salas, avisar a padres y la transmisión de emergencia durante un servicio
- [Salida y Seguridad Infantil](../../b1-checkin/check-in/checking-out.md) -- el flujo de salida en el quiosco y la verificación de recogida
- [Creación de Grupos](../groups/creating-groups.md) — donde se encuentran los parámetros de la sala
- [Configuración de Asistencia](setup.md) — servicios, horarios de servicios y asignaciones de sala
- [Edad Mínima para Mensajes Privados](../settings/mobile-app.md#member-directory--messaging-settings) — bloquea nuevas conversaciones de mensajes privados con niños mientras los mantiene en el directorio

---
title: "Seleccionar un servicio"
description: "Elige el servicio al que asistes en la pantalla de servicios de B1 Checkin, lo cual define los horarios de servicio y los grupos que se muestran en el resto del proceso de registro."
---

# Seleccionar un servicio

<div class="article-intro">

El primer paso de cada registro de entrada es elegir a qué servicio asiste. La pantalla de servicios aparece justo después de que la aplicación termina de cargarse y determina qué horarios de servicio y grupos están disponibles para el resto del flujo de registro.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Inicie sesión](../getting-started/logging-in.md) en la aplicación B1 Church Checkin y seleccione su iglesia
- Asegúrese de que el administrador de su iglesia haya [configurado los servicios y los horarios de servicio](../../b1-admin/attendance/setup.md) en B1 Admin

</div>

## Cómo funciona

1. Después de iniciar sesión (o después del inicio de sesión automático en visitas posteriores), la aplicación muestra la **pantalla de servicios**.
2. Verá una lista de todos los servicios configurados para su iglesia. Cada servicio aparece como una fila con el nombre del servicio (por ejemplo, "Domingo por la mañana" o "Miércoles por la noche") y, debajo, el **campus** al que pertenece el servicio.
3. Toque el servicio al que asiste. La fila muestra un indicador de carga mientras el servicio se carga.

La aplicación carga los horarios de servicio y los grupos asociados a ese servicio, y luego lo lleva a la [pantalla de búsqueda de miembros](./looking-up-members.md), o al [teclado de salida](./checking-out.md) en una estación de solo salida.

En una estación de registro asistido, un servicio cuya [lista de espera](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage) todavía tiene entradas muestra **Reanudar lista de espera** y el número debajo de su nombre.

## Cuando el registro de entrada no está abierto

Si su administrador asignó a un horario de servicio un [calendario de registro](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule), la aplicación solo permite a las familias elegir ese horario de servicio mientras su ventana de registro esté abierta. Los horarios de servicio cuya ventana está cerrada en este momento siguen apareciendo en la [pantalla del hogar](./household-review.md), pero se marcan como **Cerrado** (por ejemplo, **Cerrado · abre dom 9:30 AM**) en lugar de ofrecer un botón de grupo.

Si todos los horarios del servicio que tocó están cerrados, la aplicación le indica cuándo abre el registro -- por ejemplo, **"El registro para este servicio abre dom 9:30 AM."** (Si no se puede mostrar una hora de apertura, dice **"El registro no está abierto para este servicio en este momento."**) Toque **Atrás** para volver a la lista de servicios y elegir otro servicio, o espere hasta que la ventana se abra e intente de nuevo. Una [estación de solo salida](../getting-started/admin-settings.md#self-service-and-manned-stations) ignora el horario, ya que solo registra salidas.

:::info
Las ventanas de registro siguen la zona horaria de la sede del servicio. Si esa sede no tiene una zona horaria configurada, se usa la zona horaria de su iglesia. Si un horario de servicio parece abrir a una hora incorrecta, pida a su administrador que revise la zona horaria en la configuración de la sede o de la iglesia. En la pantalla del hogar, el quiosco también usa el reloj de la tableta para abrir y cerrar los horarios de servicio, así que asegúrese de que la tableta tenga la hora y la zona horaria correctas.
:::

:::info
Los servicios los configura el administrador de su iglesia en B1 Admin, en la sección de Asistencia. Si no ve el servicio que espera, pida a su administrador que verifique que se haya creado en la [configuración de asistencia](../../b1-admin/attendance/setup.md).
:::

## Si la lista está vacía o no se carga

- **Aún no hay servicios configurados**: no existen servicios en B1 Admin. Créelos siguiendo la [guía de configuración de asistencia](../../b1-admin/attendance/setup.md) y luego toque **Intentar de nuevo**.
- **No se pudieron cargar los servicios.**: la tableta no pudo conectarse con el servidor. Revise la conexión Wi-Fi y toque **Intentar de nuevo**. Consulte [Solución de problemas y funcionamiento sin conexión](../getting-started/troubleshooting.md).

## Cambiar el servicio más adelante

El quiosco permanece en el servicio elegido hasta que alguien lo cambie. Para cambiarlo -- por ejemplo, del servicio de la mañana a un evento de la tarde -- abra la [Configuración de administrador](../getting-started/admin-settings.md) (siete toques en el logotipo del encabezado, más el PIN si hay uno configurado) y toque **Cambiar servicio**.

## Qué sucede detrás de escena

Cuando selecciona un servicio, la aplicación obtiene todo lo que necesita el resto del flujo:

- Los **horarios de servicio** de ese servicio (por ejemplo, un solo servicio puede tener un horario de 9:00 AM y otro de 11:00 AM), incluidas sus ventanas de registro.
- Los **grupos** disponibles en cada horario de servicio (por ejemplo, Guardería, Preescolar, Primaria) con sus rangos de edad y grado, capacidad y estado de cerrado.
- Los **vínculos entre grupos y horarios de servicio**, que determinan qué grupos están disponibles en cada horario.
- El **anuncio de registro de entrada** de la iglesia y la **fecha de promoción de grado**.
- Las **plantillas de etiquetas** de su iglesia desde el [Diseñador de etiquetas](../../b1-admin/attendance/labels.md). La copia más reciente también se guarda en la tableta, para que las etiquetas sigan imprimiéndose con su diseño si esta descarga falla más adelante.

Estos datos se guardan en la memoria de la aplicación para que el resto del proceso de registro sea rápido y responda sin demoras. Se actualizan cada vez que se selecciona un servicio, así que después de cambiar grupos o etiquetas en B1 Admin, use **Cambiar servicio** en el quiosco para recibir los cambios.

:::tip
Si su iglesia tiene configurado un solo servicio, aun así debe tocarlo para continuar. La aplicación no selecciona automáticamente un servicio único.
:::

## Próximo paso

Después de seleccionar un servicio, [buscará a su familia](./looking-up-members.md) por número de teléfono o por nombre.

## Artículos relacionados {#related-articles}

- [Configuración de asistencia](../../b1-admin/attendance/setup.md): crear servicios, horarios de servicio y calendarios de registro
- [Configuración de administrador y PIN del quiosco](../getting-started/admin-settings.md): cambiar el servicio en un quiosco en funcionamiento
- [Buscar miembros](./looking-up-members.md)

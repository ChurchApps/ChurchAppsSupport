---
title: "Asignar Grupos"
description: "Elige a qué grupo o clase asiste cada miembro de la familia en cada horario de servicio en B1 Checkin, usando categorías, orientación por edad y grado, advertencias de salas cerradas y la opción Ningún grupo."
---

# Asignar Grupos

<div class="article-intro">

Cuando tocas un botón de horario de servicio en la pantalla de revisión de hogar, la aplicación abre la pantalla **Seleccionar un grupo**. Aquí eliges qué grupo o clase debe asistir un miembro de la familia para ese horario de servicio específico.

</div>

<div class="prereqs">
<h4>Antes de Comenzar</h4>

- [Revisa tu hogar](./household-review.md) en la pantalla de revisión de hogar
- Expande el miembro que quieres asignar y toca un botón de horario de servicio
- Asegúrate de que el administrador de tu iglesia haya [creado grupos](../../b1-admin/groups/creating-groups.md) y los haya vinculado a horarios de servicio en B1 Admin

</div>

## Cómo se Organizan los Grupos

En la parte superior de la pantalla se muestra para quién estás eligiendo —**Eligiendo para Emma Smith -- 9:00 AM**, con la foto de la persona— para que no confundas a los hermanos.

Los grupos se muestran en **categorías**. Cada categoría aparece como una tarjeta que muestra:

- El **nombre de la categoría** (por ejemplo, "Niños", "Jóvenes", "Adultos")
- El **número de grupos** en esa categoría

Toca una tarjeta de categoría para expandirla y ver los grupos individuales dentro. Tócala de nuevo para contraerla. Si solo hay una categoría, se expande automáticamente; si la persona ya tiene un grupo para este horario de servicio, la categoría de ese grupo se abre sola.

## Seleccionar un Grupo

1. Toca una **categoría** para expandirla.
2. Revisa la lista de grupos dentro de esa categoría. Cada grupo muestra su nombre con un círculo de selección a la derecha; el grupo asignado actualmente aparece marcado con una palomita.
3. Toca el **nombre del grupo** que quieres asignar.

La aplicación guarda tu selección y te regresa a la [pantalla de revisión de hogar](./household-review.md). El botón de horario de servicio para ese miembro ahora muestra el nombre del grupo que seleccionaste.

## Guía de Edad y Grado {#age-and-grade-guidance}

Si tu iglesia ha establecido rangos de edad o grado en sus salas, la lista te guía hacia la correcta:

- Las salas para las que la persona califica llevan una insignia **Elegible**, se tiñen de verde y suben a la parte superior de su categoría.
- Las salas fuera de su edad o grado llevan una insignia **Fuera del rango de edad**, se atenúan y bajan al final.
- Las salas sin rango establecido, o las personas sin fecha de nacimiento o grado registrados, no muestran ninguna insignia.

Una sala atenuada aún se puede elegir: al tocarla, la aplicación pregunta **¿Emma Smith está fuera del rango de edad de Nursery? ¿Registrar de todos modos?** Toca **Registrar de todos modos** para asignarla o **Cancelar** para elegir otra sala. Las edades y grados se calculan a partir de la fecha de promoción de grado de tu iglesia, de modo que las salas se mantengan precisas durante la transición del año escolar. El personal configura los rangos en B1 Admin; consulta [Orientación de salas por edad y grado](../../b1-admin/attendance/checkin-safety.md#age-and-grade-room-guidance).

## Salas Cerradas

Mientras eliges, el quiosco consulta el estado de cada sala con el servidor cada 30 segundos aproximadamente. Una sala abierta muestra una insignia verde **Open**, o una insignia roja **Full** cuando ha alcanzado su [aforo](../../b1-admin/attendance/checkin-safety.md#room-capacity-and-closing-a-room). Puedes tocar una sala llena, pero el servidor rechaza el registro en ella, así que elige otra.

Una sala que el personal ha cerrado en B1 Admin muestra una insignia roja **Closed** y se atenúa. Cerrar una sala en B1 Admin se refleja en el quiosco en unos 30 segundos, sin volver a elegir el servicio. Al tocarla, la aplicación pregunta **Nursery is closed for check-in -- check in anyway?** Toca **Check In Anyway** solo si un miembro del personal te lo indica; si no, toca **Cancel** y elige una sala abierta. Aunque continúes, el servidor puede rechazar el registro si la sala está llena o cerrada; consulta [Salas llenas y proporciones de voluntarios](./completing-checkin.md#full-rooms-and-volunteer-ratios).

## Elegir Ningún Grupo

Si un miembro de la familia no debe asignarse a ningún grupo para este horario de servicio, toca **Ningún grupo en este horario** en la parte inferior de la pantalla. Esto elimina cualquier asignación de grupo existente para ese horario de servicio y te regresa a la pantalla de revisión de hogar.

:::tip
Usa **Ningún grupo en este horario** para adultos que asisten al servicio principal de adoración y no necesitan registrarse en un grupo o clase específica. Una persona sin grupo para ningún horario de servicio no se registra en absoluto.
:::

## Cambiar una Asignación de Grupo

Para cambiar una asignación de grupo que ya se ha realizado:

1. Regresa a la [pantalla de revisión de hogar](./household-review.md).
2. Expande el miembro cuyo grupo quieres cambiar.
3. Toca el botón de horario de servicio (que ahora muestra el nombre del grupo actualmente asignado).
4. Selecciona un grupo diferente o toca **Ningún grupo en este horario**.

Toca la **flecha de regreso** junto al título **Seleccionar un grupo** para volver sin cambiar nada.

:::info
Los grupos y categorías son configurados por el administrador de tu iglesia en B1 Admin. Si falta un grupo o está en la categoría equivocada, pídele a tu administrador que actualice la [configuración de grupos](../../b1-admin/groups/creating-groups.md). Si la pantalla dice **No hay grupos disponibles para este horario**, todavía no se han vinculado grupos a ese horario de servicio.
:::

## Próximos Pasos

Después de asignar grupos, regresa a la [pantalla de revisión de hogar](./household-review.md) para:

- Asignar grupos a miembros adicionales de la familia
- [Agregar un invitado](./adding-guests.md) si alguien está visitando con tu familia
- [Completar el registro](./completing-checkin.md) cuando todas las asignaciones estén listas

## Artículos Relacionados

- [Revisar tu hogar](./household-review.md)
- [Completar el registro de entrada](./completing-checkin.md)
- [Seguridad en el registro de entrada](../../b1-admin/attendance/checkin-safety.md) -- capacidades, salas cerradas y rangos de edad en B1 Admin

---
title: "Manejar Planes de Año"
description: "Crea un plan anual de lecciones semanales en Lessons.church, ancla las semanas a Pascua o Navidad y publícalo para aplicarlo en B1 Admin."
---

# Manejar Planes de Año

<div class="article-intro">

Un plan de año es una lista ordenada de lecciones -- semana 1, semana 2, semana 3 -- que las iglesias aplican en B1 Admin. Puede publicar un plan para cualquier currículo de la biblioteca. Los campos de calendario opcionales indican a B1 Admin a qué mes pertenece la semana 1 y qué semanas deben caer en Pascua o Navidad.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Tener permisos de administrador de Lessons.church
- Tener al menos un [programa](./managing-programs.md) con lecciones publicadas

</div>

## Crear un plan

1. Abra **Admin** y haga clic en **Year Plans** en el menú secundario. La lista **Plans** muestra cada plan como **Published** o **Draft**.
2. Haga clic en **Add**. El formulario **New Plan** se abre junto a la lista.
3. Escriba un **Name** (por ejemplo, "Elementary 2026–27" o "High Voltage Year 1") y, opcionalmente, un **Slug**.
4. Opcionalmente, establezca una **Default venue preference**: nombres de lugares separados por comas; el primero que coincida con los lugares de una lección se preselecciona al agregar semanas.
5. Opcionalmente, establezca **Year starts in** (por ejemplo, enero) para que las iglesias apliquen el plan a un año calendario real. Déjelo en **Not calendar-anchored** para un plan que empieza en cualquier fecha.
6. Marque **Publish (visible to churches in B1 Admin)** cuando las iglesias deban ver el plan. Déjelo desmarcado para un borrador.
7. En **Add a week from any curriculum**, elija un **Source** (Lessons.church o uno de sus proveedores externos), luego el **Program**, el **Study**, la **Lesson** y el **Venue**, y haga clic en **Add**. Un solo plan puede combinar programas y proveedores. Cada semana aparece en la tabla con su número, lección y lugar; use las flechas para reordenar y el icono de papelera para quitar.
8. En estudios de temporada, establezca el **Anchor** de una semana en **Easter** o **Christmas**. Ancle la última semana del estudio para que la serie caiga en los domingos previos a esa festividad.
9. Haga clic en **Save**.

Para editar un plan más tarde, haga clic en su nombre en la lista **Plans**; para quitar uno, haga clic en su icono **Delete** y confirme.

Las iglesias aplican un plan publicado desde **B1 Admin → Serving → Plans → Schedule Lesson → Apply Year Plan**. Los planes anclados al calendario piden un año objetivo y un rango de fechas; los demás planes todavía usan una fecha de primera clase y un número de semanas. Después editan semanas individuales allí; FreePlay reproduce lo que haya en el plan.

## Artículos relacionados

- [Programar lecciones](../../b1-admin/serving/scheduling-lessons.md) -- Cómo las iglesias aplican un plan de año en B1 Admin

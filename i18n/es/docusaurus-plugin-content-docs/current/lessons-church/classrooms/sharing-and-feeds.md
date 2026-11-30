---
title: "Páginas del aula, feeds y grupos de B1"
sidebar_label: "Compartir y feeds"
description: "Comparte las lecciones recientes o próximas de un aula de Lessons.church con padres y maestros, conéctala a grupos de B1 y obtén la URL del feed para señalización digital."
---

# Páginas del aula, feeds y grupos de B1

<div class="article-intro">

Cada aula del portal de Lessons.church tiene una página pública, un feed de lista de reproducción y dos enlaces opcionales a grupos de B1. Juntos permiten que los padres vean lo que estudiaron sus hijos, que los maestros vean lo que viene, y que un TV o un reproductor de señalización muestre la lección programada. Esta guía cubre cada uno y dónde encontrar los enlaces.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Configura al menos un aula](./setting-up-classrooms.md) en el portal
- [Programa una lección](./scheduling-lessons.md) en ella, para que las páginas y los feeds tengan algo que mostrar

</div>

## Abrir el cuadro de suscripción

1. Inicia sesión y ve a **Horarios** (la página **Administración de aulas** del portal).
2. En el cuadro **Aulas**, haz clic en el icono **Suscribirse al feed** (RSS) junto a un aula.
3. El cuadro **Suscribirse** se abre encima del horario con tres secciones: **Mostrar en tu aula**, **Usar con señalización digital** y **Comparte tu lección actual**. Haz clic en **Listo** para cerrarlo.

Cada enlace del cuadro es específico del aula en la que hiciste clic.

## Mostrar en tu aula

La forma más sencilla de reproducir las lecciones programadas en el TV de un aula es la app gratuita [FreePlay](https://freeplay.church). Vincúlala a tu iglesia y reproducirá lo que esté en el horario del aula. Consulta la [documentación de FreePlay](/docs/freeplay/) para la configuración. Los líderes siguen la lección en su teléfono a través de la app B1, descrita en [Enseñar desde la app B1](../presenting/b1-teacher-view.md).

## Usar con señalización digital

Si ya usas software de señalización digital, el aula tiene un feed de lista de reproducción al que puedes apuntarlo:

1. En el cuadro **Suscribirse**, en **Usar con señalización digital**, haz clic derecho en **this url** y copia el enlace. Tiene la forma `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Agrégalo a tu software de señalización. El cuadro enlaza a las instrucciones de SignPresenter para conectar un feed de Lessons.church; otros reproductores que aceptan una URL de lista de reproducción en JSON funcionan igual.

El feed siempre devuelve los medios de la lección programada actualmente para ese aula, así que lo configuras una vez y sigue tu horario.

## Comparte tu lección actual

Cada aula tiene una página pública en `https://lessons.church/classroom/CLASSROOM_ID`. Nadie necesita iniciar sesión para abrirla.

- **Para padres y estudiantes** -- Enlaza a **esta página** (el primer enlace bajo **Comparte tu lección actual**). Su título es el nombre del aula seguido de **Lesson** y enumera las lecciones más recientes, hasta cuatro, de la más nueva a la más antigua. Cada entrada muestra la fecha, la imagen de la lección, el nombre, el título y la descripción, y cuando el currículo incluye contenido para llevar a casa para los padres, también muestra **Bottom line**, **Verse**, **Question** y cualquier nota opcional. Al hacer clic en una entrada se abre la lección completa.
- **Para maestros** -- Comparte el segundo enlace, que añade `?upcoming=1` a la dirección. Esa versión enumera las próximas cuatro lecciones programadas, de la más cercana a la más lejana, para que los maestros puedan prepararse con anticipación.

:::tip
La página muestra el logotipo de tu iglesia en la parte superior cuando se ha subido uno en B1 Admin. Sigue el enlace **here** del cuadro Suscribirse (abre la configuración de B1 Admin) para subir uno.
:::

## Vincular un aula a grupos de B1

El formulario de edición del aula tiene dos campos de grupo opcionales que conectan el aula con la app B1:

1. En el cuadro **Aulas**, haz clic en el icono **Editar aula** (lápiz).
2. Elige un **Equipo de voluntarios (opcional)**. La lista muestra los equipos de tu iglesia en B1. Los miembros de ese equipo obtienen acceso a las próximas lecciones del aula en la app B1.
3. Elige un **Grupo de padres/estudiantes (opcional)**. La lista muestra los grupos estándar de tu iglesia. Los miembros de ese grupo obtienen acceso a las lecciones recientes en la app B1.
4. Haz clic en **Guardar**.

Deja cualquiera de los campos en **Ninguno** si no lo usas. Consulta [Enseñar desde la app B1](../presenting/b1-teacher-view.md) para ver lo que ven los miembros del equipo.

:::info
Las iglesias que programan lecciones a través de los planes de servicio de B1 Admin ven el contenido para llevar a casa para los padres en la página del grupo en B1. La página del aula que se describe aquí es para las iglesias que programan en el portal de Lessons.church.
:::

## Artículos relacionados

- [Configuración de las aulas](./setting-up-classrooms.md) -- Crea y edita aulas
- [Programar lecciones](./scheduling-lessons.md) -- Coloca lecciones en el calendario del aula
- [Enseñar desde la app B1](../presenting/b1-teacher-view.md) -- Cómo los voluntarios abren lecciones en su teléfono
- [Administrar lecciones](../admin/managing-lessons.md) -- Dónde los administradores de contenido ingresan los campos de contenido para llevar a casa

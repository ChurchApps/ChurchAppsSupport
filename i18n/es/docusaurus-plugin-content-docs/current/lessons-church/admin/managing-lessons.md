---
title: "Manejar Lecciones"
description: "Crea una lección en el administrador de Lessons.church con su nombre, título, slug, descripción, copia para llevar a casa y tráiler, y luego añade los lugares que contienen su contenido."
---

# Manejar Lecciones

<div class="article-intro">

Las lecciones son sesiones de enseñanza individuales dentro de un estudio. Cada lección representa lo que sucede durante una sola reunión de clase. Esta guía cubre los detalles y los lugares de la lección; las secciones, los roles y las acciones dentro de un lugar se explican en [Construir el contenido del lugar](./sections-roles-actions.md).

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Cree un programa](./managing-programs.md) y [añada un estudio](./managing-studies.md) a él
- Tenga permisos de administrador para Lessons.church (consulte la [descripción general de administración](./index.md))

</div>

## Crear una lección {#creating-a-lesson}

1. Abra **Admin**, haga clic en el programa y haga clic en la tarjeta del estudio para expandir sus lecciones.
2. Haga clic en **Añadir lección a este estudio**.
3. Complete el formulario **Añadir lección**:
   - **Imagen de la lección** -- Haga clic en el recuadro para subir y recortar una miniatura de 16:9.
   - **En vivo** -- **No** oculta la lección del sitio público; **Sí** la publica.
   - **Orden** -- Posición dentro del estudio.
   - **Nombre de la lección** -- Obligatorio. La etiqueta corta, normalmente "Lección 1", "Lección 2", etc.
   - **Título** -- El título descriptivo, como "Jesús alimenta a 5.000". Las tarjetas de lección muestran ambos.
   - **URL Slug** -- Escriba un slug y haga clic en **Verificar** antes de guardar. La dirección completa de la lección se muestra una vez verificada. Si otra lección ya usa el slug, una advertencia la nombra; cambie el slug, o presione **Guardar** de nuevo para conservarlo.
   - **Descripción** -- Texto de catálogo para los maestros que navegan por lessons.church. Se muestra en la tarjeta de la lección y debajo del título en la página de la lección.
   - **Copia para llevar a casa** -- Vea más abajo.
   - **URL de incrustación de video** -- Dirección de incrustación opcional del tráiler.
4. Haga clic en **Guardar**. La lección aparece en la lista del estudio; haga clic en ella de nuevo para añadir lugares.

## Copia para llevar a casa {#parent-take-home}

Cada lección tiene un grupo opcional de campos **Copia para llevar a casa** bajo Descripción. Esto es lo que los padres ven en su grupo de B1 después de la clase y en la página pública del aula. No es una segunda descripción de la lección.

| Campo | Propósito |
|---|---|
| **Idea principal** | Una frase. "Dios cumple sus promesas." |
| **Versículo** | Referencia del versículo para memorizar y un texto corto. |
| **Pregunta** | Una pregunta para el viaje en auto que los padres pueden hacer sin un PDF. |
| **Nota opcional** | Extra (una indicación de oración, una actividad familiar). Markdown. Se oculta cuando está vacía. |

La idea principal y una pregunta importan más que una descripción general. Deje los cuatro vacíos si no tiene nada para los padres esa semana; no se muestra nada.

No ponga copia para padres en **Descripción**. La descripción es texto de catálogo para los maestros.

## Editar o eliminar una lección {#editing-or-deleting-a-lesson}

Haga clic en la fila de la lección para abrir **Editar lección**, cambie cualquier campo y haga clic en **Guardar**. Para quitar una lección, haga clic en el botón **Eliminar lección** (icono de papelera) y confirme.

## Entender la estructura de la lección {#understanding-the-lesson-structure}

Cada lección se organiza en varias capas:

- **Lugares** -- Distintas versiones de la lección para distintos grupos de edad o contextos. Por ejemplo, puede tener un lugar "Preescolar" y un lugar "Primaria" para la misma lección. Las iglesias eligen un lugar al programar.
- **Secciones** -- Los segmentos dentro de un lugar, como "Bienvenida", "Video", "Historia bíblica" y "Actividad". Las secciones controlan el flujo del tiempo de clase.
- **Roles y acciones** -- Dentro de cada sección, asigna roles (por ejemplo, "Líder" o "Líder de grupo pequeño") y da a cada rol acciones específicas.

## Añadir un lugar {#adding-a-venue}

1. Abra la lección y haga clic en la pestaña **Lugares** de su panel. (La pestaña está disponible una vez guardada la lección).
2. Haga clic en **Añadir lugar**.
3. Introduzca el **Orden** y un **Nombre del lugar** (por ejemplo, "Preescolar" o "Primaria"), y luego haga clic en **Guardar**.
4. El lugar aparece en la lista **Lugares**. Haga clic en el icono **Editar lugar** (lápiz) para cambiarle el nombre, reordenarlo o eliminarlo, o haga clic en el nombre del lugar para abrir su página de estructura y empezar a añadir secciones. Consulte [Construir el contenido del lugar](./sections-roles-actions.md).

## Archivos a nivel de lección {#lesson-level-files}

Haga clic en la pestaña **Archivos** para adjuntar los medios y materiales imprimibles de la semana: el video de enseñanza, las diapositivas, una hoja de actividades o una página para colorear. Los archivos adjuntos aquí se ofrecen a las acciones Reproducir y Descargar de esta lección, bajo el grupo **Lección**. Consulte [Administrar archivos y medios](./managing-files.md).

:::tip
Construya su lección desde la perspectiva del voluntario. Recorra las secciones y acciones en orden y pregúntese si un voluntario que va por primera vez podría seguirla sin ninguna otra preparación.
:::

## Artículos relacionados {#related-articles}

- [Construir el contenido del lugar](./sections-roles-actions.md) -- Llene un lugar con secciones, roles y acciones
- [Administrar archivos y medios](./managing-files.md) -- Suba los videos y materiales imprimibles de la lección
- [Administrar estudios](./managing-studies.md) -- Organice las lecciones en grupos de estudio
- [Estadísticas](./statistics.md) -- Consulte cómo se usan sus lecciones

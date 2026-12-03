---
title: "Crear el contenido del venue"
description: "Agregue secciones, roles y acciones Say, Do, Play, Download, Note o Add-on a un venue de Lessons.church, copie secciones entre venues y adjunte medios a las acciones Play."
---

# Crear el contenido del venue

<div class="article-intro">

Un venue es una versión de una lección para un grupo de edad, y su contenido es un árbol de secciones, roles y acciones. Esta página es donde escribe la lección en sí: lo que dice el líder, lo que hacen los niños, qué video se reproduce. Se abre desde la pestaña **Venues** de una lección en **Program Management**.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- [Cree la lección](./managing-lessons.md) y agregue al menos un venue
- Suba primero, en la pestaña **Files**, los videos, diapositivas o materiales imprimibles que usará la lección, para que estén disponibles al elegir acciones Play (consulte [Gestionar archivos y medios](./managing-files.md))

</div>

## Abrir la página del venue

1. En **Admin**, seleccione el programa, haga clic en el estudio y haga clic en la lección para abrir su panel.
2. Haga clic en la pestaña **Venues** y haga clic en el nombre del venue.
3. El título de la página muestra la lección y el venue (por ejemplo, "Lección 1: Primaria"). El cuadro **Lesson Structure** enumera las secciones, con sus roles sangrados debajo y las acciones de cada rol debajo de ellos.

Haga clic en cualquier sección, rol o acción para abrir su formulario de edición encima del árbol.

## Cómo encajan las piezas

- **Sección**: un bloque de tiempo de clase, como "Bienvenida", "Alabanza", "Historia bíblica" o "Grupo pequeño". Las secciones aparecen como tarjetas en la página de la lección y como pestañas en la aplicación B1.
- **Rol**: quién actúa dentro de una sección, como "Líder", "Anfitrión" o "Líder de grupo pequeño". Los roles agrupan las acciones debajo de ellos y establecen su orden. Los nombres de los roles no se imprimen en la página pública de la lección ni en la aplicación B1; las iglesias los ven en la página **Customize Lesson**, donde pueden quitar de una vez todas las acciones de un rol. Haga que las primeras palabras de una acción Say o Do dejen claro quién actúa cuando eso importe.
- **Acción**: una instrucción. Su **Action Type** controla cómo se muestra y si lleva medios.

Cada nivel tiene un número de **Order**. Los números menores van primero. Los elementos nuevos reciben automáticamente el siguiente número.

## Agregar una sección

1. Haga clic en el botón **+** en el encabezado de la página y elija **Create New Section**.
2. Complete el formulario **Create Section**:
   - **Order**: posición entre las secciones del venue.
   - **Section Name**: obligatorio. Manténgalo corto; se convierte en la etiqueta de una pestaña en los teléfonos.
   - **Materials Needed**: opcional. Se muestra como **Materials:** debajo del nombre de la sección para que los voluntarios reúnan los suministros.
3. Haga clic en **Save**. Se abre de inmediato un formulario **Create Role** para la nueva sección.

Para editar una sección más tarde, haga clic en su nombre en el árbol. El formulario de edición tiene los mismos campos más un botón de eliminar (papelera).

## Copiar una sección de otro venue

Si el venue de preescolar necesita el mismo bloque de "Alabanza" que el venue de primaria, cópielo en lugar de volver a escribirlo.

1. Haga clic en el botón **+** del encabezado y elija **Copy Existing Section**.
2. En **Copy Section From**, elija el **Venue** de origen (otro venue de esta lección) y la **Section** que quiere copiar.
3. Haga clic en **Copy Section**. La sección, sus roles y sus acciones se duplican en este venue.

## Agregar un rol

1. Haga clic en el icono **Add Role** (+) de una fila de sección, o guarde una sección nueva.
2. Escriba el **Order** y el **Role Name** (por ejemplo, "Líder").
3. Haga clic en **Save**. Se abre un formulario **Create Action** para el nuevo rol.

Los roles son por sección. Una lección que tiene un "Líder" en cada sección tiene un rol Líder en cada una.

## Agregar acciones

1. Haga clic en el icono **Add Action** (+) de una fila de rol.
2. Elija el **Action Type**:

   | Tipo | Lo que ven los voluntarios | Contenido |
   |---|---|---|
   | **Say** | Un guion en estilo de globo de diálogo para leer o parafrasear | Texto en Markdown |
   | **Do** | Una instrucción o actividad | Texto en Markdown |
   | **Note** | Contexto o un recordatorio, que no se lee en voz alta | Texto en Markdown |
   | **Play** | Un elemento de medios en el que se puede hacer clic, que abre un video o una diapositiva, y una diapositiva en el Modo presentador | Un archivo elegido de **Resource** |
   | **Download** | Nada dentro de la sección; el paquete que contiene el archivo se ofrece en la lista de **Downloads** del venue | Un archivo elegido de **Resource** |
   | **Add-on** | Se reproduce como una acción Play | Un elemento de la biblioteca compartida de [Complementos](./managing-add-ons.md) |

3. Para **Say**, **Do** y **Note**, escriba el contenido en el editor de Markdown. El contenido es obligatorio.
4. Para **Play** y **Download**, elija un **Resource**. La lista se agrupa en **Lesson**, **Study** y **Program**, e incluye tanto los recursos subidos como los videos externos (de Vimeo). Si el recurso tiene activos (diapositivas individuales), aparece un menú desplegable **Asset**; elija una diapositiva o déjelo en **All** para reproducir todos los activos en orden. El texto visible de la acción se completa con el nombre del recurso; puede cambiarlo.
5. Para **Add-on**, elija el **Add-on**. Su nombre se convierte en el texto visible.
6. Haga clic en **Save**. Se abre otro formulario **Create Action** para que pueda seguir agregando al mismo rol; haga clic en **Cancel** cuando termine.

:::tip
Lessons.church convierte las acciones a tipos en minúscula (`say`, `do`, `note`, `play`) en el feed público, y las acciones Add-on se convierten en `play`. Las acciones Download no aparecen en la sección; solo alimentan la lista de Downloads.
:::

## Reordenar y eliminar

- Cambie el campo **Order** de cualquier elemento y guarde para moverlo. Los números no tienen que ser consecutivos.
- Abra un elemento y haga clic en el botón de eliminar (papelera) para quitarlo. Eliminar una sección quita también sus roles y acciones.

## Publicar los cambios

Las páginas públicas de las lecciones se guardan en caché. Después de editar, haga clic en **Clear Cache** en el encabezado de la página para que el cambio aparezca de inmediato en lessons.church. Guardar un elemento también limpia la caché por usted.

## Artículos relacionados

- [Gestionar lecciones](./managing-lessons.md): detalles de la lección y venues
- [Gestionar archivos y medios](./managing-files.md): suba los archivos que usan las acciones Play y Download
- [Gestionar complementos](./managing-add-ons.md): canciones de alabanza y juegos compartidos para las acciones Add-on
- [Ver lecciones](../browsing/viewing-lessons.md): cómo se ve el venue terminado para una iglesia

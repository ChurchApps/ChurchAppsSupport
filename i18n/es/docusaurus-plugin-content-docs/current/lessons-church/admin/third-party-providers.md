---
title: "Proveedores externos"
description: "Añade un feed de currículo en el formato abierto de lecciones desde la página de Proveedores externos de Lessons.church, y luego edítalo o elimínalo para que tu iglesia pueda programar sus lecciones."
---

# Proveedores externos

<div class="article-intro">

Lessons.church admite proveedores externos de currículo mediante el Formato Abierto de Lecciones. Esto significa que tu iglesia puede conectar currículo de otras organizaciones y programarlo para sus aulas junto a la biblioteca integrada, de modo que tu equipo tenga currículo de varias fuentes en un solo lugar.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Inicia sesión en Lessons.church con una cuenta que pueda administrar los horarios de las aulas de tu iglesia
- Obtén la URL del feed del proveedor externo que quieres conectar. Debe devolver lecciones en el [Formato Abierto de Lecciones](./open-lesson-format.md)

</div>

## Añadir un proveedor

1. Inicia sesión y abre **Horarios** desde tu menú de nombre, luego haz clic en **Proveedores externos** en el menú secundario. Se abre la página **Proveedores externos de lecciones**.
2. Haz clic en **Añadir proveedor**. Si todavía no has añadido ninguno, haz clic en **Añadir primer proveedor**.
3. Escribe un **Nombre del proveedor**. Es el nombre que verá tu equipo al elegir el proveedor.
4. Escribe la **URL de la API**. Es la dirección donde el proveedor publica su currículo en el Formato Abierto de Lecciones.
5. Haz clic en **Guardar**.

El proveedor se añade solo para tu iglesia. Después aparece como opción en **Proveedor** cuando [programas una lección](../classrooms/scheduling-lessons.md) para un aula, y en **Fuente** cuando creas un [plan anual](./managing-year-plans.md). Lessons.church lee el catálogo del proveedor cada vez que abres esos formularios, así que el contenido nuevo del proveedor aparece sin configuración adicional.

## Administrar proveedores

La página **Proveedores externos de lecciones** muestra todos los proveedores que tu iglesia ha añadido. Para modificar uno:

- **Editar** -- Haz clic en el icono **Editar proveedor** (lápiz). Se abre el formulario **Editar proveedor**; cambia el **Nombre del proveedor** o la **URL de la API** y haz clic en **Guardar**.
- **Eliminar** -- Haz clic en el icono **Editar proveedor**, luego en el icono de eliminar (papelera) y confirma.

## ¿Qué es el Formato Abierto de Lecciones?

El Formato Abierto de Lecciones es un esquema estandarizado que describe el contenido del currículo -- programas, estudios, lecciones, lugares, secciones y acciones -- de forma estructurada. Cualquier organización que publique su contenido con este formato puede añadirse como proveedor en Lessons.church.

Si eres un proveedor de contenido interesado en poner tu currículo a disposición a través de Lessons.church, puedes consultar la documentación completa del esquema en la guía [Formato Abierto de Lecciones](./open-lesson-format.md), y crear los archivos con las [Herramientas del Formato Abierto de Lecciones](./open-lesson-tools.md).

## ¿Por qué usar proveedores externos?

- **Más opciones para las iglesias** -- Las iglesias pueden explorar una variedad más amplia de currículo sin salir de la plataforma.
- **Todo en un solo lugar** -- Los voluntarios y coordinadores no necesitan visitar varios sitios web para encontrar y programar lecciones.
- **Configuración sencilla** -- Añadir un proveedor solo requiere un nombre y la URL de un feed. No hay que introducir datos manualmente ni subir archivos.

:::info
El contenido de terceros lo gestiona el proveedor externo. Si notas contenido faltante o desactualizado de un proveedor, es posible que el problema deba resolverse en su extremo.
:::

:::tip
Para saber cómo se ven las lecciones de un proveedor externo una vez programadas, consulta [Proveedores externos](../browsing/external-providers.md) en la sección de Exploración.
:::

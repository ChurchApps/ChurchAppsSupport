---
title: "Acceso y permisos de formularios"
description: "Conozca quién puede crear, administrar, completar y leer cada formulario en B1 Admin: permisos de formularios para toda la iglesia, miembros por formulario, acceso Público y Restringido, fechas de disponibilidad y líderes de grupos vinculados."
---

# Acceso y permisos de formularios

<div class="article-intro">

El acceso a los formularios funciona en dos niveles. Los permisos para toda la iglesia de un rol determinan quién puede abrir la página de Formularios y administrar los formularios en general, mientras que cada formulario Independiente también puede tener sus propios **Miembros del formulario** con acceso **Administrador** o **Solo ver** solo a ese formulario. Además, el **Acceso al formulario** y las fechas de disponibilidad de un formulario controlan quién puede completarlo. Esta página reúne esas reglas para que pueda dar a cada persona exactamente el acceso que necesita.

</div>

<div class="prereqs">
<h4>Antes de empezar</h4>

- Los permisos se otorgan a los roles en **Configuración > Roles**. Consulte [Configurar permisos](../settings/roles-permissions.md#configuring-permissions).
- El acceso por formulario se establece en la pestaña **Miembros del formulario** de un formulario Independiente. Consulte [Administrar miembros del formulario](./creating-forms.md#managing-form-members).

</div>

## Permisos para toda la iglesia {#church-wide-permissions}

Dos permisos de la sección **Formularios y planes** de un rol controlan los formularios de toda la iglesia:

- **Administrador de formularios** -- Control total de cada formulario, tanto de Personas como Independientes: crear, editar la configuración, crear preguntas, administrar los miembros del formulario, leer y exportar envíos, duplicar, archivar, restaurar y eliminar. Los administradores de formularios también ven todos los formularios archivados y la sección **Formularios vinculados** de la [página de un grupo](../groups/group-page.md#linked-forms).
- **Editar formularios** -- Control total de los formularios de **Personas** (los que se completan desde el registro de una persona) y la capacidad de añadir formularios nuevos. En los formularios Independientes, las personas con **Editar formularios** solo ven y administran los formularios a los que se les añadió como [miembro del formulario](#per-form-members); los demás formularios Independientes no aparecen en su lista.

Para abrir la página de Formularios, una persona necesita al menos uno de estos dos permisos. Quien no tenga ninguno ve un mensaje de permisos en lugar de la lista, aunque sea miembro de un formulario.

:::tip
Cuando añada a un miembro del personal o a un voluntario como miembro de un formulario, asigne también a su rol **Editar formularios** para que pueda llegar a la página de Formularios y encontrar el formulario. Sin este permiso, solo podrá abrir el formulario mediante su enlace directo.
:::

## Miembros por formulario {#per-form-members}

Los formularios Independientes tienen una pestaña **Miembros del formulario** donde puede dar a personas concretas acceso a ese único formulario. Cada miembro tiene uno de dos roles:

- **Administrador** -- Puede hacer todo lo que puede hacer un Administrador de formularios en este formulario: editar su configuración (**Editar formulario**), añadir y reordenar preguntas, administrar sus miembros, leer, exportar e imprimir envíos, y duplicarlo o archivarlo.
- **Solo ver** -- Puede leer, exportar e imprimir los envíos del formulario en la pestaña **Envíos del formulario**, y nada más. Los miembros nuevos empiezan como **Solo ver**.

Cada miembro también tiene un interruptor de **Notificación por correo electrónico**. Cuando está activado, esa persona recibe un correo cada vez que se envía el formulario, lo cual resulta útil para una tarjeta de visitante o un formulario de peticiones de oración.

Los formularios de personas no tienen una pestaña **Miembros del formulario**; el acceso a ellos depende solo de los permisos para toda la iglesia que se describen arriba.

## Lo que ve cada persona {#what-each-person-sees}

La página de un formulario muestra hasta tres pestañas, según cómo obtuvo su acceso:

| Pestaña o acción | Administrador de formularios | Editar formularios (formularios de personas) | Miembro del formulario: Administrador | Miembro del formulario: Solo ver |
|------------------|------------------------------|-----------------------------------------------|----------------------------------------|----------------------------------|
| Pestaña **Preguntas** | Sí | Sí | Sí | No |
| Pestaña **Miembros del formulario** (solo Independientes) | Sí | -- | Sí | No |
| Pestaña **Envíos del formulario** | Sí | No (lea las respuestas de una persona desde su registro) | Sí | Sí |
| Configuración de **Editar formulario**, **Editar**, **Duplicar**, **Archivar**, **Restaurar** | Sí | Sí | Sí | No |
| **Imprimir** un formulario en blanco y mostrar el **Código QR** | Sí | Sí | Sí | Sí |

Cuando solo hay una pestaña disponible, la barra de pestañas se oculta y esa pestaña se muestra por sí sola. Consulte [La página de Formularios](./index.md#the-forms-page) para las acciones de la lista y [Administrar envíos](./managing-submissions.md) para la pestaña de envíos.

:::info
Quien tenga **Editar formularios** pero no **Administrador de formularios** no obtiene una pestaña **Envíos del formulario** en los formularios de personas. Lee las respuestas de cada persona en la sección **Formularios** del registro de esa persona. Consulte [Trabajar con formularios](../people/adding-people.md#working-with-forms).
:::

## Líderes de un grupo vinculado {#leaders-of-a-linked-group}

Cuando un formulario Independiente está [vinculado a un grupo](./creating-forms.md#linking-a-form-to-a-group), los líderes del grupo pueden leer e imprimir sus envíos en la página del grupo en B1.church, sin ser miembros del formulario ni tener ningún permiso de formularios. En B1 Admin ven el formulario en la sección **Formularios vinculados** del grupo, pero no pueden abrirlo ni cambiarlo a menos que también tengan alguno de los permisos anteriores. Los líderes nunca pueden editar un formulario vinculado; para que un líder administre el formulario en sí, añádalo como miembro **Administrador** del formulario.

## Quién puede completar un formulario {#who-can-fill-in-a-form}

Qué personas pueden enviar un formulario es una cuestión distinta de quién lo administra:

- Los **formularios de personas** los completa el personal en B1 Admin desde el registro de una persona. No tienen enlace público.
- Los **formularios Independientes** tienen una URL pública. Su configuración **Acceso al formulario** decide quién puede abrirlo:
  - **Público** -- Cualquiera con el enlace, con sesión iniciada o no. Las personas que paguen en un formulario público sin iniciar sesión deben superar la verificación **No soy un robot**.
  - **Restringido** -- La persona debe iniciar sesión primero en el sitio de B1.church de su iglesia. Los miembros de su iglesia que hayan iniciado sesión pueden enviar el formulario; también quienes tengan acceso para administrarlo.
- **Establecer período de disponibilidad del formulario** -- Con **Sí** y una **Fecha de inicio de disponibilidad** y una **Fecha de fin de disponibilidad**, el formulario solo acepta envíos entre esas fechas (la fecha de fin cuenta completa). Fuera de ellas está cerrado: la página pública no acepta envíos y la página del grupo muestra el formulario como **Cerrado**. Quienes pueden administrar el formulario aún pueden enviarlo mientras está cerrado, por ejemplo para registrar una inscripción en papel fuera de plazo. Los formularios archivados desaparecen de las páginas de los grupos.
- Los formularios insertados en su sitio web con el elemento **Formulario** siguen las mismas reglas de acceso y disponibilidad que la URL pública.

Consulte [Configurar las propiedades del formulario](./creating-forms.md#configuring-form-properties) para saber dónde se encuentran estas configuraciones.

## Artículos relacionados

- [Crear formularios](./creating-forms.md) -- cree formularios, vincúlelos a grupos y administre los miembros del formulario
- [Administrar envíos](./managing-submissions.md) -- lea, exporte y reasigne las respuestas
- [Roles y permisos](../settings/roles-permissions.md) -- otorgue **Administrador de formularios** y **Editar formularios** a los roles

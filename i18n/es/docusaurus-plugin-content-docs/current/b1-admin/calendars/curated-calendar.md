---
title: "Calendario seleccionado"
description: "Configure en B1 Admin un calendario seleccionado para toda la iglesia que tome eventos de varios grupos, luego compártalo en su sitio web, mediante suscripción ICS o como descarga."
---

# Calendario seleccionado

<div class="article-intro">

Un calendario seleccionado reúne los eventos de varios grupos en una sola vista de calendario unificada. Es ideal para crear un calendario de toda la iglesia que muestre todo lo que sucede en todos sus ministerios y grupos en un solo lugar.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure los [grupos](../groups/creating-groups.md) cuyos eventos desea incluir
- Asegúrese de que los líderes de grupo hayan añadido eventos a sus respectivos grupos
- Familiarícese con lo básico de [Creación de calendarios](./creating-calendars.md)

</div>

## Crear un calendario seleccionado {#creating-a-curated-calendar}

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Calendarios** y haga clic en **Calendarios**.
2. Haga clic en **Añadir calendario** para crear un nuevo calendario seleccionado.
3. Asigne a su calendario un **Nombre del calendario** (por ejemplo, "Eventos de la iglesia" o "Esta semana en nuestra iglesia").
4. Haga clic en **Crear** para guardarlo.

## Añadir grupos a su calendario {#adding-groups-to-your-calendar}

1. Haga clic en el nombre de su nuevo calendario (o en **Administrar eventos** en su fila) para abrirlo.
2. Haga clic en **Añadir grupo** encima del calendario. Los grupos que añada aparecerán en la lista **Grupos en el calendario** en el lado izquierdo de la página.
3. Elija un grupo en **Seleccione un grupo**. Se muestran todos los grupos regulares de su iglesia, incluidos aquellos de los que no es miembro (los equipos de servicio no aparecen).
4. Elija **Añadir todos los eventos del grupo**, o **Añadir eventos específicos** y haga clic en los eventos que desee. Solo los eventos públicos del grupo pueden elegirse uno por uno.
5. Haga clic en **Guardar**.
6. Repita este proceso para añadir tantos grupos como desee incluir.

Cada evento aparece en la lista una sola vez, aunque lo haya añadido por separado y también haya añadido todo su grupo. La lista **Grupos en el calendario** muestra solo los grupos añadidos con todos sus eventos.

Para quitar algo del calendario, haga clic en el evento y elija **Quitar del calendario**. El evento permanece en su grupo. Si el evento provino de un grupo completo, quitarlo elimina de este calendario todos los eventos de ese grupo.

:::tip
Añada todos sus grupos ministeriales activos para crear un calendario completo que dé a su congregación una imagen completa de lo que sucede en su iglesia cada semana.
:::

## Compartir su calendario {#sharing-your-calendar}

Una vez configurado su calendario seleccionado, puede compartirlo de varias maneras:

- **Insertar en su sitio web**: añada un elemento **Calendario** a una página para mostrar el calendario como una cuadrícula mensual o como miniaturas de próximos eventos, opcionalmente limitado a eventos con una etiqueta. Cada evento enlaza a su propia página en su sitio. Consulte [Uso del elemento Calendario](../website/page-editor.md#using-the-calendar-element).
- **Insertar en un sitio web externo a B1**: haga clic en **Código para insertar** en la página del calendario para obtener un código que puede pegar en un sitio web que aloje en otro lugar (consulte [Insertar B1 en su propio sitio web](../website/embedding.md)).
- **Suscribirse mediante ICS**: haga clic en **Suscribirse** encima del calendario y elija **Copiar enlace ICS** (un mensaje "Copiado al portapapeles" lo confirma). Su congregación puede pegar este enlace en Google Calendar, Apple Calendar, Outlook o cualquier otra app de calendario para mantenerse sincronizada. El enlace no requiere inicio de sesión, así que puede publicarlo en su sitio web o en un boletín; la app de calendario lo actualiza por su cuenta, normalmente cada pocas horas. La fuente incluye todos los eventos públicos del calendario, tanto los grupos añadidos completos como los eventos que eligió individualmente, y los eventos que se repiten conservan sus reglas y fechas omitidas.
- **Descargar el archivo ICS**: haga clic en **Suscribirse** y elija **Descargar archivo ICS** para guardar una copia `calendar.ics` de una sola vez que puede importar en una aplicación de calendario. A diferencia del enlace, un archivo descargado no se actualiza.
- **Imprimir**: haga clic en **Imprimir** en la página del calendario para obtener un mes imprimible con el logotipo y el nombre de su iglesia en la parte superior. Consulte [La página de detalle del calendario](./creating-calendars.md#the-calendar-detail-page).
- **Compartir un evento**: haga clic en un evento y elija **Compartir** para obtener su propio enlace y código QR. Consulte [Compartir el enlace de un evento](./creating-calendars.md#sharing-an-event-link). Cada página de evento público también ofrece una descarga *Añadir a mi calendario* solo de ese evento.

Un [calendario propio del grupo](../groups/group-calendar.md#subscribing-to-the-calendar) tiene su propio enlace de suscripción, así que un grupo pequeño puede suscribirse solo a sus eventos.

:::info
Cuando los líderes de grupo añaden nuevos eventos a sus [grupos](../groups/creating-groups.md), esos eventos aparecen automáticamente en su calendario seleccionado. No necesita actualizar manualmente el calendario seleccionado cada vez que se añade un evento nuevo.
:::

:::note Eventos privados
En el calendario seleccionado de su sitio web y en su suscripción ICS solo aparecen eventos **públicos**. En B1 Admin, el personal que puede editar contenido también ve los eventos **privados** del grupo en el calendario seleccionado, para que pueda revisar el programa completo mientras prepara el calendario.
:::

## Próximos pasos {#next-steps}

- [Creación de calendarios](./creating-calendars.md): aprenda lo básico sobre la creación de calendarios
- [Resumen de calendarios](./index.md): regrese al resumen de calendarios

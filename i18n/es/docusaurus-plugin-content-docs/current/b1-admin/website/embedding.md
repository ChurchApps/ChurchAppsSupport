---
title: "Incrustar B1 en su propio sitio web"
description: "Muestre su formulario de donaciones, un formulario independiente o un calendario dentro de un sitio web alojado en otro lugar, enumerando ese sitio web y pegando un código de incrustación."
---

# Incrustar B1 en su propio sitio web

<div class="article-intro">

Si su iglesia mantiene su sitio web principal en un lugar distinto de B1, aun así puede colocar tres páginas de B1 dentro de él: su formulario de donaciones, cualquier formulario independiente y cualquier calendario. Los visitantes dan, completan el formulario o consultan sus eventos sin salir de su sitio web. Usted le indica a B1 cuál es su sitio web, copia un fragmento breve de código y lo pega en una página.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Su sitio web debe cargarse por `https`, y necesita una forma de pegar HTML en él. La mayoría de los creadores de sitios tienen un bloque de HTML, código o incrustación para esto.
- Necesita el permiso **Editar contenido** para abrir la pantalla de Páginas del sitio web y las páginas de calendarios, y el permiso **Editar configuración de la iglesia** para guardar la lista de sitios web. Consulte [Roles y permisos](../settings/roles-permissions.md).
- Configure las [donaciones en línea](../donations/online-giving-setup.md) antes de incrustar el formulario de donaciones.

</div>

## Cuándo usarlo

Use una incrustación cuando el sitio web de su iglesia está hecho con otra herramienta y quiere que las donaciones, un formulario de inscripción o su calendario de eventos aparezcan en él como parte de la página.

- Si su sitio web es un sitio web de B1, no necesita esta página. Agregue el elemento **Donación**, **Formulario** o **Calendario** en el [editor de páginas](./page-editor.md).
- Un enlace simple o un código QR siguen funcionando en cualquier sitio web. Consulte [Compartir su enlace de donaciones](../donations/online-giving-setup.md#sharing-your-giving-link) y [Compartir un formulario con un código QR](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Paso 1: enumerar su sitio web

B1 solo permite que los sitios web que usted enumera muestren sus páginas en un marco. Hasta que su sitio web esté en la lista, una incrustación queda en blanco allí. Así se evita que otros sitios web pongan su formulario de donaciones dentro de sus propias páginas.

1. En B1 Admin, abra el [menú Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra de búsqueda en la parte superior izquierda), despliegue **Website** y haga clic en **Pages**.
2. En el panel de la derecha, debajo de los interruptores **Show Login** y **Disable Public Website**, busque **Embed on your website**.
3. En **Websites allowed to embed your pages**, escriba la dirección de su sitio web, por ejemplo `yourchurch.org`. Escriba cada sitio web en su propia línea.
4. Haga clic en **Save**. La nota *Saved. Embeds can take a minute to pick up the change.* lo confirma.

Lo que puede escribir:

- **Solo el dominio.** Si pega una dirección completa como `https://www.yourchurch.org/give`, B1 conserva solo `yourchurch.org`.
- **Los subdominios están incluidos.** Enumerar `yourchurch.org` también cubre `www.yourchurch.org` y cualquier otra dirección que termine en `.yourchurch.org`.
- **Hasta 10 sitios web.** Las entradas adicionales aparecen bajo *Only 10 websites can be listed. Not saved:*.
- **Solo direcciones de sitios web.** Cualquier otra cosa, como una dirección IP o un nombre sin punto, aparece bajo *Not a website address, so not saved:*.

Para desactivar las incrustaciones, vacíe el cuadro y haga clic en **Save**.

:::info
La lista pertenece a toda su iglesia, no a un solo sitio. Si tiene [más de un sitio web de B1](./managing-pages.md#multiple-websites), sigue teniendo una sola lista, y el código de incrustación siempre apunta a la dirección principal de B1 de su iglesia.
:::

## Paso 2: copiar el código de incrustación

Cada incrustación tiene su propio código. Ábralo desde el lugar que corresponda a lo que quiere mostrar:

| Para incrustar | Dónde encontrar el código |
|---|---|
| Su formulario de donaciones | En la pantalla **Website > Pages**, haga clic en **Giving form embed code** junto al encabezado **Embed on your website** |
| Un formulario | Abra el formulario desde **Forms** y haga clic en **Embed code** en el lado izquierdo de su página. Solo los formularios independientes que no están archivados lo tienen |
| Un calendario | Abra el calendario desde **Calendars** y haga clic en **Embed code**, junto a **Import .ics** y **Print** |

El cuadro de diálogo **Embed code** muestra el código de ese único elemento. Haga clic en **Copy** (el botón cambia a **Copied**) y luego en **Close**.

Si todavía no ha enumerado un sitio web, el cuadro de diálogo le advierte *Your website is not on the allowed list yet, so this embed will stay blank there.* Haga clic en **Add your website** para ir al cuadro del paso 1.

## Paso 3: pegarlo en su sitio web

En el editor de su sitio web, agregue un bloque de HTML o de incrustación donde deba aparecer el formulario de donaciones, el formulario o el calendario, pegue el código y publique la página.

El código tiene dos partes: un `<iframe>` que muestra la página de B1, y un breve `<script>` que ajusta el tamaño del marco para que quepa su contenido. Pegue ambas sin modificarlas.

- Si su creador de sitios elimina los scripts, la incrustación sigue funcionando. El marco conserva su altura inicial (900 píxeles para donaciones, 800 para un formulario y 720 para un calendario) y se desplaza cuando el contenido es más alto.
- Puede poner más de una incrustación en la misma página.

### Preconfigurar el formulario de donaciones

El formulario de donaciones acepta las mismas opciones que un [enlace de donación](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Agréguelas al final de la dirección en el `src` del código:

`https://yoursubdomain.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` elige el fondo, `amount` completa el monto y `recurring=1` abre el formulario con una donación recurrente. Use cualquiera de ellas o las tres.

## Qué muestra cada incrustación

Cada incrustación usa los colores y las fuentes de su iglesia sobre un fondo blanco, sin el resto de su sitio de B1 alrededor: sin encabezado, pie de página, banner ni analíticas. Las páginas incrustadas no son indexadas por los buscadores.

Los visitantes siempre se tratan como invitados. Una incrustación nunca inicia sesión a nadie ni muestra la información propia de un miembro, incluso si esa persona ha iniciado sesión en su sitio de B1 en el mismo navegador. Un enlace que lleva fuera de la incrustación se abre en una pestaña nueva, así que su sitio web permanece en pantalla.

- **Formulario de donaciones** -- El formulario de donaciones de invitados, el mismo que ve un visitante que no ha iniciado sesión en `/donate`. Los métodos de pago guardados y el historial de donaciones permanecen en su sitio de B1.
- **Formulario** -- El nombre del formulario, su foto de encabezado, su descripción y sus preguntas, seguidos de su mensaje de agradecimiento una vez enviado. Las [fechas de disponibilidad](../forms/form-access.md) siguen aplicando. Incruste formularios **Públicos**: un formulario **Restringido** muestra un enlace de inicio de sesión en lugar de sus preguntas, y ese enlace abre su sitio de B1 en una pestaña nueva.
- **Calendario** -- El calendario y sus eventos. Al hacer clic en un evento se abren sus detalles en un cuadro de diálogo dentro del marco.

## Si su sitio web público está desactivado {#if-your-public-website-is-disabled}

Las iglesias que activan [Disable Public Website](./managing-pages.md#what-disabling-the-public-website-does) también pueden incrustar. Cuando al menos un sitio web está en su lista, las incrustaciones de donaciones, formularios y calendario se sirven a los visitantes que no han iniciado sesión. Hasta entonces, se envían a la pantalla de inicio de sesión como cualquier otra página oculta, y la incrustación queda en blanco.

## Solución de problemas

- **El marco está en blanco.** Su sitio web no está en la lista, o lo agregó hace menos de un minuto. Compare la escritura en **Websites allowed to embed your pages** con la dirección de la barra de direcciones de su navegador, espere un minuto y recargue. Revise también que su página cargue por `https`.
- **El marco está en blanco solo en su creador de sitios.** Algunos creadores muestran el HTML pegado dentro de un marco propio, servido desde un dominio distinto al de su sitio web. Si la incrustación funciona en su página publicada pero no en el creador, o no funciona en absoluto, pruebe a agregar también a su lista el dominio desde el que el creador sirve ese marco.
- **El marco no se ajusta de tamaño, o tiene su propia barra de desplazamiento.** Su creador de sitios eliminó el script, así que el marco se queda en su altura inicial. Use un bloque que permita scripts, o cambie el número de `height` en el código para ajustarlo a su página.
- **El marco está en blanco y su sitio web público está desactivado.** Enumere al menos un sitio web. Consulte [Si su sitio web público está desactivado](#if-your-public-website-is-disabled).
- **Un formulario muestra un enlace de inicio de sesión.** El formulario es **Restringido**. Cambie **Form Access** a **Public** en la configuración del formulario para que los visitantes puedan completarlo desde la incrustación.
- **Un formulario no tiene un enlace Embed code.** Solo los formularios independientes lo tienen, y los formularios archivados no.

## Artículos relacionados

- [Administrar páginas](./managing-pages.md) -- La pantalla de Páginas del sitio web, incluido el interruptor **Disable Public Website**
- [Configuración de donaciones en línea](../donations/online-giving-setup.md) -- Enlaces de donación, fondos preconfigurados y donaciones recurrentes
- [Crear formularios](../forms/creating-forms.md) -- Crear formularios independientes y compartirlos
- [Calendario curado](../calendars/curated-calendar.md) -- Otras formas de compartir un calendario

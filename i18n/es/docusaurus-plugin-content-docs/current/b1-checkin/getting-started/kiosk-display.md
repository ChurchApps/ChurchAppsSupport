---
title: "Pantalla del quiosco, pantalla de reposo e idioma"
sidebar_label: "Pantalla e idioma"
description: "Cómo B1 Checkin muestra el logotipo, los colores, la imagen de fondo y el protector de pantalla de su iglesia, y en qué idiomas se muestra el quiosco."
---

# Pantalla del quiosco, pantalla de reposo e idioma

<div class="article-intro">

B1 Church Checkin toma automáticamente la identidad visual de su iglesia: el logotipo en el encabezado, los colores de la app, una imagen de fondo opcional y una pantalla de reposo que se reproduce mientras nadie usa la tableta. Estos ajustes se configuran una vez en B1 Admin y se aplican a todos los quioscos. El idioma del quiosco sigue la configuración de idioma de la tableta.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- [Inicie sesión](./logging-in.md) en el quiosco y seleccione su iglesia
- La identidad visual la establece un administrador de la iglesia en B1 Admin; consulte [Personalizar la apariencia del quiosco](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logotipo de la iglesia

Una vez seleccionada la iglesia, el encabezado de cada pantalla muestra el **logotipo claro** de la iglesia, tomado de su configuración en B1 Admin. Si no se ha subido ningún logotipo, se muestra en su lugar el logotipo de B1 Church Checkin. El mismo logotipo aparece en la [pantalla de reposo](#idle-screen) y en la lista de iglesias cuando [selecciona una iglesia](./logging-in.md#selecting-your-church).

El logotipo también es la puerta oculta a la [Configuración de administrador](./admin-settings.md): tóquelo siete veces seguidas.

## Colores {#colors}

El quiosco usa los colores del **modo claro** del tema de su app, configurado en B1 Admin en **Móvil > Tema de la app** (consulte [Tema de la app](../../b1-admin/settings/mobile-app.md#app-theme)):

- El color **principal** llena el encabezado y los botones principales, como **Registrar entrada** y **Buscar**.
- El color **secundario** se usa para los acentos.
- El color de **contraste** principal se usa para el texto de esos botones.

Si la iglesia no ha configurado un tema de la app, el quiosco usa su azul predeterminado.

## Imagen de fondo

Si un administrador subió una **Imagen de fondo** para el quiosco, aparece detrás de cada pantalla del quiosco, suavizada con una capa ligera para que el texto y los botones sigan siendo legibles. Elimine la imagen en B1 Admin para volver al fondo liso.

## Pantalla de reposo {#idle-screen}

La pantalla de reposo es un protector de pantalla que se reproduce en la [pantalla de búsqueda](../check-in/looking-up-members.md) cuando el quiosco permanece sin tocar.

- Solo se activa cuando un administrador ha activado **Habilitar pantalla de reposo** y ha agregado al menos una diapositiva con imagen. Sin diapositivas, no pasa nada, sin importar cuánto tiempo esté inactivo el quiosco.
- Después del **Tiempo de espera (segundos)** configurado sin tocar la pantalla de búsqueda (120 segundos si no hay ninguno configurado), las diapositivas aparecen a pantalla completa con un desvanecimiento y un zoom lento. Cada diapositiva se muestra durante su propia **Duración (s)** (10 segundos si no hay ninguna configurada), en el orden establecido en B1 Admin, y la presentación se repite.
- El logotipo de la iglesia y una indicación pulsante **Toque para registrar entrada** aparecen en la parte inferior.
- Toque en cualquier lugar para cerrar las diapositivas y volver a la pantalla de búsqueda.

La pantalla de reposo no aparece en otras pantallas. En su lugar, el kiosco protege a una familia que se aleja a mitad de un registro con un tiempo de espera de privacidad. Consulte [Limpiar un registro sin terminar](#clearing-an-unfinished-check-in) más abajo. El [formulario de registro de invitados](../check-in/looking-up-members.md#registering-as-a-guest) es la excepción: se cierra solo después de 2 minutos sin escribir ni tocar.

:::tip
Use la pantalla de reposo para el arte de una serie de sermones, los próximos eventos o una diapositiva de "Bienvenido -- toque para registrar entrada". Las imágenes se muestran a pantalla completa, así que las imágenes horizontales con la proporción de la tableta se ven mejor.
:::

## Limpiar un registro sin terminar {#clearing-an-unfinished-check-in}

En las pantallas de búsqueda, hogar, selección de salón, agregar invitado, escáner, registro completado y salida, el kiosco vigila dos minutos sin toques. Durante los últimos 15 segundos muestra **¿Sigue ahí?** -- *Borrando los datos de la familia en 15 segundos.* -- y tocar en cualquier lugar (**Toque para continuar**) mantiene la pantalla como está. Si nadie toca, el kiosco borra los datos de la familia y regresa a la pantalla de inicio de su [modo de estación](./admin-settings.md#self-service-and-manned-stations): la pantalla de búsqueda, o el teclado de salida en una estación de Solo salida. No se registra ni se registra la salida de nadie cuando el temporizador se agota.

Este tiempo de espera viene integrado y funciona esté o no activada la pantalla de reposo.

## Cuándo se aplican los cambios de apariencia {#when-appearance-changes-take-effect}

El quiosco descarga la configuración del logotipo, los colores, el fondo y la pantalla de reposo al iniciarse y de nuevo cada vez que se abre la [pantalla de servicios](../check-in/selecting-service.md). Después de cambiar la configuración en B1 Admin, abra la [Configuración de administrador](./admin-settings.md) en el quiosco y toque **Cambiar servicio** (o reinicie la app) para aplicar el cambio. El último tema descargado queda guardado en caché en la tableta, así que el quiosco sigue viéndose bien si se inicia sin conexión.

## Idioma

El quiosco muestra sus pantallas en el **idioma de la tableta**. No hay una configuración de idioma dentro de la app; cámbielo en los ajustes del sistema de la tableta y vuelva a abrir la app.

Los idiomas admitidos son chino, checo, neerlandés, inglés, filipino (tagalo), francés, alemán, hindi, italiano, coreano, noruego, portugués, ruso, español, suazi y sueco. Una tableta configurada en cualquier otro idioma muestra inglés.

Algunas cosas que debe saber:

- Los nombres, los nombres de grupos, los nombres de servicios y el texto de los anuncios provienen de los datos de B1 Admin y se muestran tal como se ingresaron, sin importar el idioma del quiosco.
- Las horas, como **Cerrado · abre dom 9:30 AM**, se dan formato según el idioma del quiosco.
- En las etiquetas impresas, el texto del **Tipo de registro** (Member, Guest, Volunteer) y las edades menores de dos años (por ejemplo "18 mo") se imprimen en el idioma del quiosco. Las condiciones del [Diseñador de etiquetas](../../b1-admin/attendance/labels.md), como "Tipo de registro es Guest", siguen coincidiendo en cualquier idioma del quiosco.

## Orientación

La app se ejecuta en orientación **vertical** tanto en iPad como en tabletas Android. Monte o coloque la tableta en posición vertical.

## Artículos relacionados

- [Personalizar la apariencia del quiosco](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- el lado de B1 Admin de estos ajustes
- [Configuración de administrador y PIN del quiosco](./admin-settings.md) -- ajustes por tableta
- [Buscar miembros](../check-in/looking-up-members.md) -- la pantalla en la que se reproduce la pantalla de reposo

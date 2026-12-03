---
title: "Formato Abierto de Lección"
description: "Especificación de formato para proveedores externos de currículo en Lessons.church: el árbol de proveedores y los campos JSON del feed de lugares, las acciones y los archivos multimedia."
---

# Formato Abierto de Lección

<div class="article-intro">

El Formato Abierto de Lección es un esquema JSON estandarizado que permite a los proveedores de contenido externos publicar currículo para Lessons.church. Cualquier organización que publique un feed en este formato puede ser añadida por una iglesia como proveedor externo, de modo que sus lecciones se puedan programar y reproducir junto con la biblioteca integrada.

</div>

## Cómo funciona {#how-it-works}

Un proveedor publica dos tipos de endpoints:

1. **Árbol del proveedor**: una sola URL que devuelve el catálogo completo de programas, estudios, lecciones y lugares. Cada lugar incluye una URL de feed que apunta al contenido detallado de la lección.
2. **Feed de lugar**: una URL por cada lugar, que devuelve el contenido completo de la lección (secciones, acciones y archivos multimedia).

Cuando una iglesia añade la URL de su proveedor en Lessons.church, la plataforma obtiene su árbol para descubrir el contenido disponible y luego obtiene los feeds de cada lugar según se necesiten.

## Árbol del proveedor {#provider-tree}

La URL de su proveedor debe devolver un objeto JSON con esta estructura:

```json
{
  "programs": [
    {
      "id": "program-1",
      "name": "Gospel of Mark",
      "slug": "gospel-of-mark",
      "image": "https://example.com/images/mark.jpg",
      "about": "A 12-week study through the Gospel of Mark.",
      "studies": [
        {
          "id": "study-1",
          "name": "The Beginning",
          "slug": "the-beginning",
          "image": "https://example.com/images/study1.jpg",
          "lessons": [
            {
              "id": "lesson-1",
              "name": "The Baptism of Jesus",
              "slug": "baptism-of-jesus",
              "title": "The Baptism of Jesus",
              "image": "https://example.com/images/lesson1.jpg",
              "description": "An introduction to Jesus' ministry.",
              "bottomLine": "God keeps His promises.",
              "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
              "parentQuestion": "What is one promise God has kept in our family?",
              "parentNote": "Pray together thanking God for keeping His promises.",
              "venues": [
                {
                  "id": "venue-1",
                  "name": "Kids",
                  "apiUrl": "https://example.com/feed/venues/venue-1"
                },
                {
                  "id": "venue-2",
                  "name": "Adults",
                  "apiUrl": "https://example.com/feed/venues/venue-2"
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

### Campos del árbol {#tree-fields}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `programs[].id` | string | Identificador único del programa |
| `programs[].name` | string | Nombre para mostrar |
| `programs[].slug` | string | Nombre amigable para URL |
| `programs[].image` | string | URL de la imagen del programa (opcional) |
| `programs[].about` | string | Descripción (opcional) |
| `studies[].id` | string | Identificador único del estudio |
| `studies[].name` | string | Nombre para mostrar |
| `studies[].slug` | string | Nombre amigable para URL |
| `studies[].image` | string | URL de la imagen del estudio (opcional) |
| `lessons[].id` | string | Identificador único de la lección |
| `lessons[].name` | string | Nombre para mostrar |
| `lessons[].slug` | string | Nombre amigable para URL |
| `lessons[].title` | string | Título completo |
| `lessons[].image` | string | URL de la imagen de la lección (opcional) |
| `lessons[].description` | string | Resumen de la lección (opcional). Texto de catálogo para los maestros que exploran la biblioteca, no para que los padres lleven a casa. |
| `lessons[].bottomLine` | string | Una frase para que los padres lleven a casa (opcional) |
| `lessons[].verse` | string | Referencia del versículo para memorizar y un breve texto (opcional) |
| `lessons[].parentQuestion` | string | Una pregunta para que los padres hagan en casa (opcional) |
| `lessons[].parentNote` | string | Nota adicional opcional para los padres (markdown) |
| `venues[].id` | string | Identificador único del lugar |
| `venues[].name` | string | Nombre del lugar (por ejemplo, "Kids", "Adults", "Youth") |
| `venues[].apiUrl` | string | URL que devuelve el feed del lugar (vea más abajo) |

Los cuatro campos para llevar a casa a los padres (`bottomLine`, `verse`, `parentQuestion`, `parentNote`) son opcionales tanto en el árbol como en el feed del lugar. Si se omiten, se tratan como vacíos. No copie `description` en ellos.

**Los lugares** representan versiones diferentes de la misma lección adaptadas a distintos públicos (grupos de edad, entornos, etc.).

## Feed del lugar {#venue-feed}

El `apiUrl` de cada lugar debe devolver un objeto JSON que cumpla con este esquema:

```json
{
  "id": "venue-1",
  "name": "Kids",
  "lessonId": "lesson-1",
  "lessonName": "The Baptism of Jesus",
  "lessonImage": "https://example.com/images/lesson1.jpg",
  "lessonDescription": "An introduction to Jesus' ministry.",
  "bottomLine": "God keeps His promises.",
  "verse": "Genesis 9:13 — I have set my rainbow in the clouds…",
  "parentQuestion": "What is one promise God has kept in our family?",
  "parentNote": "Pray together thanking God for keeping His promises.",
  "studyName": "The Beginning",
  "studySlug": "the-beginning",
  "programName": "Gospel of Mark",
  "programSlug": "gospel-of-mark",
  "programAbout": "A 12-week study through the Gospel of Mark.",
  "downloads": [],
  "sections": [
    {
      "id": "section-1",
      "name": "Opening Discussion",
      "sort": 1,
      "materials": "Whiteboard and markers",
      "actions": [
        {
          "id": "action-1",
          "actionType": "note",
          "content": "**Key Verse:** Mark 1:9-11",
          "sort": 1,
          "role": "Leader"
        },
        {
          "id": "action-2",
          "actionType": "say",
          "content": "What do you know about baptism?",
          "sort": 2
        },
        {
          "id": "action-3",
          "actionType": "play",
          "content": "Intro Video",
          "sort": 3,
          "files": [
            {
              "id": "file-1",
              "name": "intro-video.mp4",
              "url": "https://example.com/media/intro.mp4",
              "streamUrl": "https://vimeo.com/123456789",
              "fileType": "video/mp4",
              "seconds": 180,
              "bytes": 52428800,
              "thumbnail": "https://example.com/media/intro-thumb.jpg",
              "loop": false
            }
          ]
        }
      ]
    }
  ]
}
```

### Campos del feed del lugar {#venue-feed-fields}

#### Objeto raíz {#root-object}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | string | Identificador del lugar |
| `name` | string | Nombre del lugar |
| `lessonId` | string | Identificador de la lección |
| `lessonName` | string | Nombre para mostrar de la lección (Lessons.church envía aquí el título de la lección) |
| `lessonImage` | string | URL de la imagen de la lección |
| `lessonDescription` | string | Resumen de la lección (texto de catálogo) |
| `bottomLine` | string | Una frase para que los padres lleven a casa (opcional) |
| `verse` | string | Referencia del versículo para memorizar y un breve texto (opcional) |
| `parentQuestion` | string | Una pregunta para que los padres hagan en casa (opcional) |
| `parentNote` | string | Nota adicional opcional para los padres, en markdown (opcional) |
| `studyName` | string | Nombre del estudio padre |
| `studySlug` | string | Slug del estudio padre |
| `programName` | string | Nombre del programa padre |
| `programSlug` | string | Slug del programa padre |
| `programAbout` | string | Descripción del programa |
| `downloads` | array | Paquetes de archivos descargables, que se muestran bajo **Descargas** en la barra lateral de la lección |
| `sections` | array | Secciones ordenadas de la lección |

#### Sección {#section}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | string | Identificador de la sección |
| `name` | string | Título de la sección |
| `sort` | number | Orden de visualización |
| `materials` | string | Materiales o notas de preparación (opcional) |
| `actions` | array | Acciones ordenadas dentro de esta sección |

#### Acción {#action}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | string | Identificador de la acción |
| `actionType` | string | Uno de: `say`, `do`, `note`, `play` (vea Tipos de acción más abajo) |
| `content` | string | Contenido de texto o etiqueta del medio |
| `sort` | number | Orden de visualización |
| `role` | string | Nombre del rol, por ejemplo "Leader" o "Host" (opcional); configúrelo donde cambie el rol |
| `roleId` | string | Identificador del rol (opcional) |
| `files` | array | Archivos multimedia para las acciones `play` (opcional) |

#### Archivo {#file}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `id` | string | Identificador del archivo |
| `name` | string | Nombre del archivo |
| `url` | string | URL de descarga directa |
| `streamUrl` | string | URL de transmisión, por ejemplo un enlace de Vimeo (opcional) |
| `fileType` | string | Tipo MIME (por ejemplo, `video/mp4`, `image/jpeg`) |
| `seconds` | number | Duración en segundos para audio o video (opcional) |
| `bytes` | number | Tamaño del archivo en bytes (opcional) |
| `thumbnail` | string | URL de la imagen en miniatura (opcional) |
| `loop` | boolean | Si el medio debe repetirse (opcional, por defecto false) |

#### Descarga {#download}

| Campo | Tipo | Descripción |
|-------|------|-------------|
| `name` | string | Nombre del paquete de descarga (por ejemplo, "Printable Materials") |
| `files` | array | Archivos de este paquete de descarga (los mismos campos que File arriba) |

## Tipos de acción {#action-types}

| Tipo | Propósito |
|------|---------|
| `say` | Guion para que el líder lo lea o parafrasee. Se muestra como burbujas de diálogo. Markdown. |
| `do` | Una instrucción o actividad por realizar. Se muestra como una lista de verificación. Markdown. |
| `note` | Contexto o un recordatorio para el voluntario, que no se lee en voz alta. Markdown. |
| `play` | Reproducción de medios: un video, una imagen o una presentación de diapositivas. Debe incluir `files`. `content` es el nombre para mostrar. |

Estos son los cuatro tipos que renderizan la página de lección de Lessons.church, la aplicación B1 y FreePlay. Cualquier otro valor es ignorado por el visor, así que use solo estos. Configure `role` en la primera acción de cada nuevo grupo de rol dentro de una sección. La página de la lección no imprime los nombres de los roles, así que el contenido en sí debe dejar claro quién actúa.

Cuando Lessons.church publica su propio contenido como feed, las acciones `Say`, `Do`, `Note` y `Play` se convierten en estos tipos en minúsculas, las acciones `Add-on` se convierten en `play`, y las acciones `Download` se omiten de `sections` (sus paquetes aparecen en `downloads` en su lugar).

## Crear un feed sin escribir JSON {#building-a-feed-without-writing-json}

El [Constructor de herramientas del Formato Abierto de Lección](./open-lesson-tools.md) en `lessons.church/tools/olf` genera un feed de lugar a partir de un formulario, y el Constructor de listas del Formato Abierto de Lección en `lessons.church/tools/oll` genera el árbol del proveedor. Ambos descargan el JSON para que usted lo publique.

:::tip
Para ver un ejemplo funcional del feed en acción, puede consultar el árbol de contenido integrado de Lessons.church en `https://api.lessons.church/lessons/public/tree` y obtener cualquier URL de feed de lugar de ahí.
:::

## Artículos relacionados {#related-articles}

- [Herramientas del Formato Abierto de Lección](./open-lesson-tools.md): cree y previsualice feeds en el navegador
- [Proveedores externos de terceros](./third-party-providers.md): cómo una iglesia conecta su feed
- [Proveedores externos](../browsing/external-providers.md): lo que ven las iglesias una vez conectadas

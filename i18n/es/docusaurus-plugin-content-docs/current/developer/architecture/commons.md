---
title: "Contenido Commons"
description: "Cómo las canciones, lecciones y plantillas enviadas por usuarios pasan por la cola de moderación compartida en el Server Admin de B1 Admin, desde el envío hasta la publicación."
---

# Contenido Commons — Biblioteca de Activos Compartidos y Moderación

El contenido enviado por usuarios y compartido entre productos (canciones de WorshipCommons, lecciones de Lessons.church, plantillas de FreeShow y plantillas de sitios web de B1) pasa por una sola cola de moderación, en lugar de un flujo de revisión propio de cada producto. Esta página explica el ciclo de vida de envío y aprobación, el modelo de datos de activos compartidos y dónde vive la moderación.

## La columna vertebral de activos

Dos tablas contienen cada elemento de Commons, sin importar el producto:

- **`assets`**: la fila de identidad pública. `status`: `pending` | `published` | `unpublished` | `removed`. Los datos específicos de cada tipo (detalles de canciones, autores) viven en tablas satélite unidas por `assetId`.
- **`assetFiles`**: cada archivo adjunto a un activo (audio, imágenes, documentos), que reemplaza las columnas anteriores `path` + `files` separadas por comas de las tablas de contenido individuales.
- **`submissions`**: la unidad de moderación. Ciclo de vida: `draft → pending → approved | rejected | withdrawn`. Un envío puede ser un activo completamente nuevo o una edición de uno ya publicado, hecha por su autor original o por un tercero.

Al aprobar un envío se ejecuta un **gancho de publicación** específico del producto (`Api/src/modules/commons/helpers/publishHooks/`, por ejemplo `song.ts`) que expande el envío en los registros propios del producto.

## Flujo de envío

`CommonsSubmissionController` (`Api/src/modules/commons/`) es la API orientada al usuario final: crea un borrador, prefirma y adjunta archivos, envía para revisión o retira un envío. Sus clientes reales son los sitios productores externos (el sitio de WorshipCommons, Lessons.church, FreeShow y la galería de plantillas de sitios web de B1), no B1Admin.

## Consumo desde la iglesia

Más allá de la moderación, B1Admin también lee directamente la columna vertebral de Commons: la búsqueda "Add Song" de Serving → Songs abarca cada canción publicada de WorshipCommons junto con la base de datos externa de canciones existente, mostrando cada una con una insignia de confianza (las canciones Sunday-ready han superado la puerta de escucha que se describe más abajo) y una insignia de licencia. Al seleccionar una, la partitura se copia al nuevo arreglo y el nuevo `SongDetail` se vincula con su origen mediante `songDetailLinks`. Esta es la única vía por la que B1Admin de una iglesia individual toca datos de Commons directamente, en lugar de hacerlo a través de las herramientas de Server Admin de uso exclusivo del personal. Consulte la sección [Canciones gratuitas de WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) de la documentación de soporte para la descripción orientada a la iglesia.

## Cola de moderación

La cola vive en **B1Admin → Server Admin → Commons** (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`), protegida por el permiso `Permissions.server.admin`, el mismo que protege Churches, Impersonate y Jobs en esa página. Es una herramienta interna solo para el personal de ChurchApps, que las iglesias individuales no ven.

Tiene tres subpestañas:

- **Queue**: cada envío pendiente de todos los productos, filtrable por producto o tipo de activo. Cada fila muestra una insignia de activo nuevo, edición por autor o edición por tercero, el historial de aprobaciones del remitente, un resumen de diferencias de campos y archivos, y la antigüedad (marcada después de 72 h). **Review** abre un cajón con diferencias a nivel de campo, vistas previas de archivos y una vista previa de solo lectura del producto incrustada; Approve/Reject admiten atajos de teclado (j/k para navegar, a/r para actuar).
- **Reports**: reportes de derechos de autor y de política o calidad sobre activos publicados, divididos en dos colas más el historial de resueltos. Un miembro del personal reclama un reporte y luego lo resuelve con una resolución (mantenido, desestimado o duplicado) y una acción (ninguna, despublicar o eliminar).
- **Assets**: un navegador con búsqueda de contenido publicado, con acciones por activo: destacar, despublicar o republicar, o eliminar (motivo: derechos de autor o política). En el caso de las canciones, una **puerta de escucha** (listen gate) es la forma en que una canción se vuelve "Sunday-ready": el personal la marca una vez que la ha escuchado completa en todas las tonalidades publicadas y ha confirmado que la partitura, los acordes y las diapositivas están todos presentes.

Cada endpoint bajo `/commons/admin/*` (`CommonsAdminController.ts`) vuelve a verificar de forma independiente el permiso de Server Admin.

:::info
Este diseño tiene intencionalmente una sola cola: la interfaz de moderación propia de WorshipCommons en `/admin` se retiró, para enrutar los envíos de todos los productos a través de las herramientas de Server Admin de B1Admin.
:::

## Alcance

Api (módulo commons), B1Admin (Server Admin) y los sitios productores externos: WorshipCommons, Lessons.church, FreeShow y las plantillas del constructor de sitios web de B1.

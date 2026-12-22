---
title: "Base de Datos"
description: "Aprenda cómo la API de ChurchApps guarda los datos en SQLite: una base de datos de directorio compartida más un archivo por iglesia, cómo se actualizan los archivos y cómo los repositorios consultan los datos."
---

# Base de Datos

<div class="article-intro">

La API de ChurchApps guarda todo en **SQLite**. Una base de datos de directorio compartida guarda las cuentas y la lista de iglesias, y cada iglesia tiene su propio archivo de base de datos. El desarrollo local, las instalaciones autohospedadas, el sitio de demostración y producción funcionan de esta manera. No es necesario instalar ningún servidor de base de datos.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale **Node.js 24** -- consulte [Requisitos previos](../setup/prerequisites.md). SQLite viene integrado en Node, así que no se necesita nada más
- Configure la API -- consulte [Configuración local de la API](./local-setup.md)

</div>

:::info
Antes de diciembre de 2026, la API usaba una base de datos MySQL por módulo. MySQL ya no es compatible, y los ajustes `*_CONNECTION_STRING`, `tools/migrations/` y los comandos `yarn migrate` ya no existen.
:::

## Descripción General de la Arquitectura

```
.storage/development/          (local development; /data in the Docker image)
├── shared.sqlite              ← accounts, church list, public routes, shared catalogs
├── churches/
│   ├── <churchId>.sqlite      ← all of one church's data
│   └── <churchId>.sqlite
└── keys/                      ← generated JWT and encryption keys
```

Dentro del archivo de una iglesia, el nombre de cada tabla comienza con su módulo:

```
<churchId>.sqlite
├── membership_people, membership_groups, …
├── attendance_visits, attendance_sessions, …
├── content_pages, content_events, …
├── giving_donations, giving_funds, …
├── messaging_messages, messaging_notifications, …
└── doing_tasks, doing_plans, …
```

### Decisiones Clave de Diseño

- **Un archivo por iglesia** -- Los datos de una iglesia están en un archivo con el nombre de su ID de iglesia. Cada tabla también tiene una columna `churchId`, y el archivo rechaza las filas que pertenecen a otra iglesia.
- **Un directorio compartido** -- `shared.sqlite` contiene lo que debe encontrarse antes de elegir una iglesia, o lo que no pertenece a una sola iglesia: usuarios y sus vínculos con iglesias, iglesias, registros de inicio de sesión y OAuth, rutas de dominio público y subdominio, catálogos de Biblia y canciones, y los [Commons de contenido](../architecture/commons.md).
- **Propiedad exclusiva por módulo** -- Las tablas de un módulo son leídas y escritas solo por el código de ese módulo. Cuando otro módulo necesita los datos, llama a la puerta de enlace del módulo propietario en lugar de consultar las tablas directamente -- consulte [Comunicación entre módulos](./module-structure.md#cross-module-communication).
- **Patrón de repositorio sin ORM** -- Todo el acceso a datos pasa por clases de repositorio que construyen SQL tipado con el generador de consultas Kysely.

### Cómo llega una consulta a su archivo {#how-a-query-reaches-its-file}

Los repositorios usan el nombre de tabla simple (`people`, no `membership_people`). El `getDb()` del módulo devuelve una instancia de Kysely desde `KyselyPool`, que envía la consulta al directorio compartido o al archivo de la iglesia actual, y agrega el prefijo del módulo durante el proceso.

Los repositorios siguen escribiendo SQL con sabor a MySQL, que la API traduce a SQLite antes de ejecutarlo. Ejecute `yarn test:sqlite` y `yarn test` después de cambiar una consulta, especialmente una con SQL sin procesar.

En producción y demostración, la API se ejecuta en AWS Lambda y un servidor de trabajo privado administra los archivos. En local y en un servidor autohospedado, un solo proceso de Node hace todo.

## Configurar los datos locales {#set-up-local-data}

`yarn dev` crea una base de datos vacía en `.storage/development` la primera vez que se ejecuta. Estos comandos la administran. Detenga primero el servidor de desarrollo:

| Comando | Qué hace |
|---------|--------------|
| `yarn initdb` | Crea los archivos locales, o actualiza los existentes, sin iniciar el servidor |
| `yarn populateDemo` | Agrega datos de ejemplo a un directorio de desarrollo vacío |
| `yarn reset-demo` | Guarda los datos actuales a un lado y empieza de nuevo con datos de ejemplo nuevos |

`yarn reset-demo` no borra nada. Renombra la carpeta anterior a `.storage/development.previous-<timestamp>`.

:::warning
Mantenga la carpeta completa junta, incluidas sus claves. Solo un proceso de la API puede abrirla a la vez.
:::

## Cambios de esquema {#schema-changes}

No hay ningún comando de migración que ejecutar. La API actualiza los archivos por sí misma:

- El directorio compartido se actualiza cuando se inicia la API.
- El archivo de una iglesia se actualiza antes de que la API atienda a esa iglesia.

Cada actualización se ejecuta en una transacción y se registra en el archivo, y la API guarda antes una copia del archivo de la iglesia. Si una actualización falla, los datos originales se mantienen en su lugar.

Dónde va un cambio depende de la tabla:

| Cambio | Archivo en el repositorio de la API |
|--------|------|
| Tablas en el archivo de una iglesia | Agregue una entrada a `schemaMigrations` en `deploy/church-store/lifecycle.cjs` |
| Tablas en el directorio compartido | Agregue un paso en `tools/shared-trial/schema.mjs` |
| Tipos de TypeScript | El `src/modules/<module>/db/DatabaseTypes.ts` del módulo |

Nunca edite un paso, ni un diseño base, que ya se haya publicado. Lea [Publicar un cambio de esquema de iglesia](https://github.com/ChurchApps/Api/blob/main/deploy/church-store/MIGRATIONS.md) antes de escribir uno. Cubre el formato de las entradas, las pruebas y cómo renombrar o convertir una columna de forma segura.

## Patrón de Acceso a Datos

Los repositorios construyen consultas con el generador de consultas Kysely contra el esquema de base de datos tipado del módulo, obtenido a través de la función `getDb()` del módulo. Un método típico de repositorio se ve así:

```typescript
public async loadAll(churchId: string) {
  return getDb().selectFrom("people").selectAll()
    .where("churchId", "=", churchId)
    .execute();
}
```

Los repositorios se obtienen a través de `RepoManager`:

```typescript
const repos = await RepoManager.getRepos<Repos>("membership");
const people = await repos.person.loadAll(churchId);
```

:::warning
Siempre incluye `churchId` en tus consultas para mantener el aislamiento multi-inquilino. Nunca consultes entre inquilinos a menos que tengas una razón específica y autorizada para hacerlo.
:::

## Referencias entre Módulos

No hay claves foráneas ni uniones SQL a través de los límites de los módulos, aunque los módulos de una iglesia compartan un archivo. Un registro que se relaciona con datos de otro módulo almacena el id de ese registro -- por ejemplo, una donación en el módulo de donaciones lleva el `personId` de una persona en el módulo de membresía -- y cualquier composición entre módulos ocurre en el código de aplicación.

Esta restricción es lo que hace reales los límites del módulo: el esquema de cada módulo puede cambiar sin desenredar tablas compartidas ni consultas entre módulos.

## Artículos Relacionados

- **[Estructura del Módulo](./module-structure.md)** -- Cómo se organizan los controladores y repositorios dentro de cada módulo
- **[Configuración Local de API](./local-setup.md)** -- Guía completa paso a paso para la instalación
- **[Autohospedaje con Docker](../deployment/docker.md#data-backups-and-file-storage)** -- Cómo hacer copias de seguridad y restaurar los archivos en su propio servidor

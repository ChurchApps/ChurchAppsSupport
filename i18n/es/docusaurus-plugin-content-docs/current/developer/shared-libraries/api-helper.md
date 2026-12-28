---
title: "ApiHelper"
description: "Referencia de @churchapps/apihelper para las APIs Express de ChurchApps en el espacio de trabajo Packages: compilación local, pruebas con portal Yarn y publicación con changesets."
---

# ApiHelper

<div class="article-intro">

El paquete `@churchapps/apihelper` proporciona utilidades del lado del servidor para las APIs de Express.js de ChurchApps. Incluye la clase controladora base, autenticación JWT, utilidades de base de datos e integraciones de AWS.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instala **Node.js** y **Git** -- consulta [Requisitos Previos](../setup/prerequisites.md)
- Familiarízate con la configuración del [espacio de trabajo Packages](./index.md) y el flujo de lanzamiento
- Este paquete depende de [`@churchapps/helpers`](./helpers.md) (como una dependencia par) y lo re-exporta

</div>

## Qué se Incluye

- **CustomBaseController** -- clase base para controladores de API, construida sobre `inversify-express-utils`
- **Auth** -- autenticación JWT vía `CustomAuthProvider`, `AuthenticatedUser`, y `Principal`
- **Utilidades de base de datos** -- `DB.query` / `DB.queryOne` y la clase `Pool` para la gestión de conexiones MySQL, además de `MySqlHelper` y `DBCreator` para la configuración del esquema. Api almacena sus datos en SQLite y no usa estas utilidades. Desde la 2.0.0, `mysql2` es una dependencia par opcional: una aplicación que use `Pool`, `DB` o `DBCreator` debe agregar `mysql2` a sus propias dependencias, o `Pool.initPool()` lanza un error que lo indica
- **Integraciones de AWS** -- `AwsHelper` para almacenamiento de archivos S3 y lecturas de SSM Parameter Store
- **Correo** -- `EmailHelper` con soporte para transportes SES y SMTP
- **Carga de configuración** -- `EnvironmentBase` lee cadenas de conexión y secretos de variables de entorno o Parameter Store
- **Logging** -- `LoggingHelper` escribe una línea JSON por mensaje en stdout. En Lambda, las líneas van al grupo de registros de CloudWatch de la propia función; antes de la 2.0.0 iban a un grupo aparte `<appName>_<appEnv>`
- **Varios** -- `EncryptionHelper`, `FileStorageHelper`, `BasePermissions`, `SlugHelper`

## Configuración para Desarrollo Local

Este paquete vive en el espacio de trabajo [Packages](https://github.com/ChurchApps/Packages) junto con las otras bibliotecas compartidas:

1. Clona el espacio de trabajo:

   ```bash
   git clone https://github.com/ChurchApps/Packages.git
   ```

2. Instala dependencias en la raíz del espacio de trabajo:

   ```bash
   cd Packages && yarn install
   ```

3. Compila (compila TypeScript a `dist/`):

   ```bash
   yarn workspace @churchapps/apihelper build
   ```

   O ejecuta `yarn build` en la raíz para compilar cada paquete en orden de dependencia.

Para probar cambios dentro de una API consumidora, usa un portal Yarn temporal -- consulta [Desarrollo Local Contra una Aplicación Consumidora](./index.md#local-development-against-a-consuming-app).

## Publicación

Los lanzamientos pasan por changesets: ejecuta `yarn changeset` en la raíz del espacio de trabajo con cada cambio, luego `yarn publish-all` cuando estés listo para lanzar. Consulta la [Descripción General de Bibliotecas Compartidas](./index.md#releasing-with-changesets) para el flujo completo.

:::info
El núcleo de Api y AskApi dependen de este paquete (AskApi todavía usa una versión 0.x anterior). LessonsApi ya no lo usa y mantiene sus propios auxiliares pequeños en `src/shared/` y `src/http/`. Al hacer cambios, pruebe contra la Api principal localmente antes de publicar.
:::

## Artículos Relacionados

- **[Helpers](./helpers.md)** -- El paquete de utilidades base del cual depende este paquete
- **[Estructura del Módulo](../api/module-structure.md)** -- Cómo se usan los controladores y el middleware de auth en los módulos de API
- **[Configuración Local de API](../api/local-setup.md)** -- Configurar la API para desarrollo local

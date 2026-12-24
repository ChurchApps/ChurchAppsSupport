---
title: "Configuración local de la API"
description: "Configure la API de ChurchApps localmente: clone el repositorio, instale las dependencias, inicie el servidor de desarrollo con recarga en caliente y almacenamiento SQLite integrado, y cargue datos de ejemplo."
---

# Configuración local de la API

<div class="article-intro">

Esta guía le explica cómo configurar la API de ChurchApps para desarrollo local. Clonará el repositorio, instalará sus dependencias e iniciará el servidor de desarrollo con recarga en caliente. La API crea su propia base de datos SQLite, así que no hay que instalar ningún servidor de base de datos.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Instale **Node.js 24+** y **Git** -- consulte [Requisitos previos](../setup/prerequisites.md)
- Revise la referencia de [Variables de entorno](../setup/environment-variables.md) para la configuración de la API

</div>

## Configuración paso a paso

### 1. Clonar el repositorio

```bash
git clone https://github.com/ChurchApps/Api.git
```

### 2. Instalar las dependencias

El proyecto usa Yarn (una protección bloquea `npm install`):

```bash
cd Api
corepack enable
yarn install
```

### 3. Iniciar el servidor de desarrollo {#3-start-the-dev-server}

```bash
yarn dev
```

La API se inicia con recarga en caliente en [http://localhost:8084](http://localhost:8084). En la primera ejecución crea archivos SQLite vacíos y sus propias claves en `.storage/development`. No se necesitan archivo `.env` ni credenciales de AWS.

### 4. Cargar datos de ejemplo (opcional) {#4-load-sample-data-optional}

Detenga el servidor de desarrollo y, luego, ejecute:

```bash
yarn reset-demo
yarn dev
```

Esto crea tres iglesias de ejemplo. Inicie sesión como `demo@b1.church` con la contraseña `password`. Sus datos locales anteriores se conservan en una carpeta con marca de tiempo junto a la nueva.

:::warning
Estas cuentas son solo para uso local. Nunca exponga el servidor de desarrollo a internet.
:::

### 5. Agregar ajustes opcionales {#5-add-optional-settings}

`yarn dev` no lee un archivo `.env`. Para probar una función que necesita una clave (por ejemplo `YOUTUBE_API_KEY`), exporte la variable en su shell antes de iniciar el servidor. `.env.sample` enumera los ajustes disponibles. Los ajustes de base de datos heredados de una configuración anterior, como `MEMBERSHIP_CONNECTION_STRING`, `DATABASE_URL` o cualquiera que empiece con `MYSQL_`, impiden que la API se inicie, así que elimínelos de su shell.

## Comandos principales

| Comando | Descripción |
|---------|-------------|
| `yarn dev` | Inicia el servidor de desarrollo con recarga en caliente (tsx watch) |
| `yarn initdb` | Crea o actualiza los archivos de base de datos locales sin iniciar el servidor |
| `yarn populateDemo` | Agrega datos de ejemplo a un directorio de desarrollo vacío |
| `yarn reset-demo` | Guarda los datos actuales a un lado y empieza de nuevo con datos de ejemplo |
| `yarn build` | Limpia, compila TypeScript y copia los recursos |
| `yarn test` | Ejecuta las pruebas con el ejecutor de pruebas integrado de Node (`node:test`) |
| `yarn test:sqlite` | Comprueba las rutas de la API contra un servidor temporal y datos de ejemplo |
| `yarn test:watch` | Ejecuta las pruebas en modo de vigilancia |
| `yarn test:coverage` | Ejecuta las pruebas con cobertura |
| `yarn lint` | Ejecuta ESLint con corrección automática (ESLint es el único formateador) |

Detenga el servidor de desarrollo antes de ejecutar un comando que abra los mismos datos. Solo un proceso puede usarlos a la vez.

## Obtener un token para herramientas de línea de comandos {#cli-token}

Para llamar a la API alojada desde un script o una terminal, el repositorio Api tiene un ayudante independiente que inicia sesión a través del navegador e imprime un token de acceso. Necesita Node 20 o posterior y ningún paquete.

```bash
JWT="$(node tools/churchapps-jwt.mjs groups:read)" || exit 1
printf 'Authorization: Bearer %s\n' "$JWT" | curl -fsS -H @- https://api.churchapps.org/membership/groups/my
unset JWT
```

Indica los [ámbitos](./api-keys.md#scopes) que necesita tu herramienta, o usa `--full-access` para todo lo que puedes hacer en esa iglesia. Agrega `--no-browser` para imprimir el enlace de inicio de sesión en lugar de abrirlo. El token es un secreto, así que no lo escribas en un registro ni en un archivo. Para algo que se ejecuta sin supervisión, usa una [clave de API](./api-keys.md) en su lugar.

## Despliegue

El entorno de staging se ha retirado. La API se despliega al entorno de demostración en cada push a `main` y a producción mediante el flujo de trabajo manual **Deploy Prod**. Ambos actualizan primero los workers de base de datos cuando una versión cambia el esquema. Consulte [Despliegue de APIs](../deployment/apis.md) para más detalles.

## Desarrollo de librerías locales

Si necesita desarrollar una librería compartida (`@churchapps/helpers` o `@churchapps/apihelper`) junto con la API, compílela en el espacio de trabajo [Packages](https://github.com/ChurchApps/Packages) y agregue un portal temporal de Yarn en la API:

```bash
# En el espacio de trabajo Packages
yarn build

# En el directorio de la API
yarn link ../Packages/helpers
# ... pruebe ...
yarn unlink ../Packages/helpers && yarn install
```

Esto le permite probar los cambios de la librería con la API sin publicarlos en npm. Consulte [Librerías compartidas](../shared-libraries/index.md#local-development-against-a-consuming-app) para más detalles, y nunca confirme en el repositorio la resolución del portal que el enlace escribe en `package.json`.

## Artículos relacionados

- **[Database](./database.md)** -- El directorio compartido, los archivos de cada iglesia y los cambios de esquema
- **[Estructura de módulos](./module-structure.md)**: cómo se organizan los controladores, repositorios y modelos
- **[Librerías compartidas](../shared-libraries/index.md)**: cómo trabajar con `@churchapps/helpers` y `@churchapps/apihelper`

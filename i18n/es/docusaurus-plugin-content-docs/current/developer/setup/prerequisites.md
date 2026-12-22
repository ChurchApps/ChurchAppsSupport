---
title: "Requisitos previos"
description: "Configure Node.js, npm, Git y las herramientas de cada plataforma antes de trabajar localmente en proyectos de ChurchApps como B1 Admin, Lessons.church, FreePlay o la API."
---

# Requisitos previos

<div class="article-intro">

Las herramientas que necesita dependen de los proyectos en los que planee trabajar. Esta página enumera todo el software requerido, organizado por área de desarrollo, desde los requisitos universales hasta las herramientas específicas de cada plataforma.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Revise la [Descripción general del proyecto](./project-overview.md) para determinar en qué proyectos desea trabajar
- Tenga acceso de administrador en su equipo de desarrollo para instalar software

</div>

## Todos los proyectos

Estos son necesarios sin importar en qué proyecto trabaje:

| Herramienta | Versión | Notas |
|------|---------|-------|
| **Node.js** | 24+ | Cada `package.json` de proyecto requiere Node.js 24 o posterior (`engines`), y el CI compila con Node 24. B1App y LessonsApp incluyen un `.nvmrc` |
| **npm** | Incluido con Node.js | Lo usan los proyectos que no fijan una versión de Yarn |
| **Yarn** | Fijado por cada proyecto | Las APIs, las aplicaciones web, las aplicaciones móviles y Packages usan Yarn. Ejecute `corepack enable` una vez, y cada proyecto tomará la versión indicada en su `package.json` |
| **Git** | Última versión | Cada proyecto es un repositorio separado |

:::tip
Use un gestor de versiones de Node como [nvm](https://github.com/nvm-sh/nvm) (macOS/Linux) o [nvm-windows](https://github.com/coreybutler/nvm-windows) (Windows) para cambiar fácilmente entre versiones de Node.
:::

## Desarrollo de la API (backend)

Las herramientas anteriores son todo lo que necesita para ejecutar la API localmente (en lugar de conectarse a las API de demostración). La API guarda sus datos en SQLite, que viene integrado en Node.js 24, y crea los archivos de base de datos la primera vez que se inicia. Consulte la guía [Configuración local de la API](../api/local-setup.md).

## Desarrollo de aplicaciones móviles

Para B1Checkin, LessonsScreen u otras aplicaciones de React Native / Expo:

| Herramienta | Versión | Notas |
|------|---------|-------|
| **Expo CLI** | Última versión | Instalación global: `npm install -g expo-cli` |
| **Android Studio** | Última versión | Necesario para el desarrollo en Android (incluye el SDK de Android) |
| **Xcode** | Última versión | Necesario para el desarrollo en iOS (solo macOS) |

:::info
Puede usar la aplicación Expo Go en un dispositivo físico para pruebas rápidas sin Android Studio ni Xcode. Sin embargo, para compilar binarios de producción se requieren las herramientas nativas.
:::

## Desarrollo de FreeShow (aplicación de escritorio)

FreeShow tiene dependencias de compilación nativas adicionales, porque compila módulos nativos de Node (como `canvas`):

### Todas las plataformas

| Herramienta | Versión | Notas |
|------|---------|-------|
| **Python** | 3.12 | Requerido por `node-gyp` para compilar módulos nativos |
| **setuptools** | Última versión | Instalación mediante `pip install setuptools` |

### Windows

| Herramienta | Notas |
|------|-------|
| **Visual Studio** | La edición Community es suficiente |
| **Carga de trabajo "Desarrollo de escritorio con C++"** | Selecciónela durante la instalación de Visual Studio |
| **Windows 10 SDK** | Incluido en la carga de trabajo de C++; asegúrese de que esté marcado |

Puede instalar las herramientas de compilación de Visual Studio desde la línea de comandos:

```bash
npm install --global windows-build-tools
```

O bien, instale Visual Studio Community y seleccione la carga de trabajo "Desarrollo de escritorio con C++" durante la instalación.

### Linux

```bash
sudo apt-get install libfontconfig1-dev
```

### macOS

Normalmente, las herramientas de línea de comandos de Xcode son suficientes:

```bash
xcode-select --install
```

## Verifique su instalación

Ejecute estos comandos para confirmar que todo está instalado:

```bash
node --version    # Should print v24.x.x or higher
npm --version     # Debería mostrar 10.x.x o superior
git --version     # Debería mostrar git version 2.x.x
```

## Próximos pasos

- **[Descripción general del proyecto](./project-overview.md)** -- Conozca todos los proyectos y lo que hace cada uno
- **[Variables de entorno](./environment-variables.md)** -- Configure sus archivos `.env`

---
title: "Documentación para desarrolladores"
description: "Encuentre su camino en la documentación para desarrolladores de ChurchApps: configuración local, guías de API y aplicaciones web, librerías compartidas, compilaciones móviles y despliegue de los proyectos de código abierto."
---

# Documentación para desarrolladores

<div class="article-intro">

ChurchApps es una colección de aproximadamente 20 proyectos de código abierto que juntos ofrecen una plataforma completa de gestión de iglesias. Los proyectos abarcan APIs de backend, aplicaciones web, aplicaciones móviles, una aplicación de escritorio y librerías compartidas, todos escritos en TypeScript. Esta sección le ofrece todo lo necesario para configurar un entorno de desarrollo local y empezar a contribuir.

</div>

## Arquitectura general

Los proyectos son **repositorios independientes** (no un monorepo). El código compartido se publica en npm bajo el ámbito `@churchapps/*` y se consume como una dependencia normal. Esto significa que puede trabajar en un solo proyecto sin clonar todo el ecosistema.

Características clave:

- **Lenguaje:** TypeScript en todo el proyecto
- **Backend:** APIs de Node.js / Express desplegadas en AWS Lambda mediante CloudFormation
- **Web:** React 19 (Vite y Next.js), Material-UI 7
- **Móvil:** React Native con Expo
- **Base de datos:** SQLite, un archivo por iglesia más un directorio compartido

## Qué cubre esta sección

- **[Configuración](./setup/index.md)** -- Entorno de desarrollo local, requisitos previos y configuración
  - [Requisitos previos](./setup/prerequisites.md) -- Herramientas y software necesarios
  - [Descripción general del proyecto](./setup/project-overview.md) -- Todos los proyectos de un vistazo
  - [Variables de entorno](./setup/environment-variables.md) -- Cómo configurar los archivos `.env`
- **[API](./api/index.md)** -- Configuración local de la API principal, almacenamiento de la base de datos y estructura de módulos
- **[Aplicaciones web](./web-apps/index.md)** -- Cómo ejecutar B1Admin, B1App y LessonsApp localmente
- **[Aplicaciones móviles](./mobile/index.md)** -- Cómo compilar B1Checkin y otras aplicaciones de Expo
- **[Librerías compartidas](./shared-libraries/index.md)** -- Cómo trabajar con Helpers, ApiHelper y AppHelper
- **[Despliegue](./deployment/index.md)** -- Despliegue de APIs, aplicaciones web y aplicaciones móviles
- **[Proveedor de contenido de FreePlay](./freeplay-content-provider.md)** -- Cómo integrar su biblioteca de lecciones con FreePlay

## Comunidad y recursos

| Recurso | Enlace |
|----------|------|
| Organización en GitHub | [github.com/ChurchApps](https://github.com/ChurchApps) |
| Rastreador de incidencias | [ChurchAppsSupport Issues](https://github.com/ChurchApps/ChurchAppsSupport/issues) |
| Comunidad en Slack | [Join Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) |

:::tip
La forma más rápida de empezar a contribuir es elegir una aplicación web (como B1Admin), conectarla a las **APIs de demostración** compartidas y comenzar a hacer cambios en el frontend. No se requiere configuración de base de datos ni de API.
:::

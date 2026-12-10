---
title: "Despliegue"
description: "Encuentre dónde se despliega cada proyecto de ChurchApps, desde las APIs en AWS Lambda y las aplicaciones web en S3 hasta las compilaciones móviles de Expo y B1 Admin autohospedado en Railway o Docker."
---

# Despliegue

<div class="article-intro">

ChurchApps usa distintas estrategias de despliegue según el tipo de proyecto. Las APIs se despliegan en AWS Lambda, las aplicaciones web se despliegan como sitios estáticos en S3 con CloudFront, y las aplicaciones móviles se compilan y distribuyen mediante Expo EAS y las tiendas de aplicaciones.

</div>

## Despliegue por tipo de proyecto

| Tipo de proyecto | Destino de despliegue | Herramientas |
|-------------|-------------------|---------|
| [APIs](./apis.md) | AWS Lambda | Plantilla de CloudFormation + `deploy/deploy.mjs` (runtime Node.js 24.x) |
| [Aplicaciones web](./web-apps.md) | S3 + CloudFront | Compilación estática, sincronización con S3, invalidación de CloudFront |
| [Aplicaciones móviles](./mobile.md) | Tiendas de aplicaciones | Expo EAS Build + actualizaciones OTA |
| [Autohospedaje (Railway)](./railway-template.md) | Railway | Plantilla de un clic: MySQL + Api + B1Admin + B1App |
| [Autohospedaje (Docker)](./docker.md) | Cualquier host de Docker | Instalador de una línea; imágenes GHCR precompiladas + Caddy, actualización/respaldo/reversión con `./deploy/b1` |
| [Proxy Caddy con dominio personalizado](./caddy-proxy.md) | EC2 de Windows (IP elástica `3.23.251.61`) | Caddyfile estático + servicio WinSW + sincronización programada de mapas |
| FreeShow | Descarga directa | Electron Builder (binarios multiplataforma) |

## Entornos

| Entorno | Propósito |
|-------------|-------------------|
| `dev` | Desarrollo local |
| `demo` | Instancia pública de demostración; se despliega en cada push a `main`, así que sirve también como pruebas previas a producción |
| `prod` | Producción |

:::info
Cada entorno tiene su propio conjunto de endpoints de API, bases de datos y configuración. La configuración específica de cada entorno se administra mediante archivos `.env` localmente y AWS SSM Parameter Store en los entornos desplegados.
:::

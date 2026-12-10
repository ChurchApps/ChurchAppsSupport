---
title: "Despliegue de la API"
description: "Despliegue la API de ChurchApps en AWS Lambda con CloudFormation, incluidos los flujos de trabajo de demo y producción, las vistas previas de change set, las reversiones, las migraciones de base de datos y la configuración de SSM."
---

# Despliegue de la API

<div class="article-intro">

Las APIs de ChurchApps se despliegan como funciones de AWS Lambda mediante una plantilla de CloudFormation y un script de despliegue en el repositorio Api (`deploy/template.json` y `deploy/deploy.mjs`). Esta página cubre los flujos de trabajo de despliegue, las vistas previas y reversiones, los cambios de infraestructura y la configuración de los entornos de demo y producción.

</div>

<div class="prereqs">
<h4>Antes de comenzar</h4>

- Configure la API localmente; vea [Configuración local de la API](../api/local-setup.md)
- Tenga permiso para ejecutar los flujos de trabajo **Deploy Demo**, **Deploy Prod** y **Rollback Prod** en el repositorio Api. Las credenciales de despliegue están en los secretos de GitHub Actions del repositorio

</div>

## Cómo se ejecuta un despliegue

La API se despliega solo mediante GitHub Actions: **Deploy Demo** se ejecuta en cada push a `main`, y **Deploy Prod** se inicia manualmente (workflow dispatch). No hay entorno de staging, y ya no existe un script `deploy-demo` ni `deploy-prod` para ejecutar desde su máquina.

Cada flujo de trabajo:

1. Compila el código (`yarn build`) y la capa Lambda de dependencias de ejecución (`yarn build-layer`).
2. Ejecuta `node deploy/deploy.mjs deploy --stage <demo|Prod>`. Esto actualiza el stack de CloudFormation `api-<Stage>` a partir de `deploy/template.json` mediante un change set. Serverless Framework y `serverless.yml` ya no se usan.
3. Invoca la función `migrate` (vea más abajo) y luego verifica que cada función esté ejecutando la nueva compilación.

El change set se imprime y se revisa antes de ejecutarse. Cualquier cambio que no sea una actualización de código o configuración de Lambda (y la rotación habitual de la versión de Lambda, de la versión de la capa y del despliegue de API Gateway) detiene el trabajo antes de que cambie algo. Después de la actualización, el script compara la configuración en vivo de cada función con la plantilla.

- **Vista previa**: ejecute el flujo de trabajo manualmente con `plan` marcado, desde cualquier rama. Crea, imprime y elimina el change set, y muestra en qué difieren las funciones en vivo respecto de la compilación. No cambia nada.
- **Revertir**: cada despliegue registra `recorded release <id>`, y se conservan las últimas 10 versiones por entorno. Para producción, ejecute **Rollback Prod** (`releases_back`, por defecto 1, o un `release_id` exacto; marque `plan` para previsualizar). Para demo, ejecute **Deploy Demo** con `rollback_release` configurado. Una reversión vuelve a desplegar la plantilla, el código y la capa de esa versión.
- **Empaquetar sin AWS**: `yarn deploy-package` compila y escribe los zips, la plantilla y `.deploy/resolved-template.json` (con todos los valores de cada entorno completados y los valores de SSM mostrados como `<ssm:/path>`) sin tocar AWS.

## Cambiar la infraestructura

Para agregar una función, un temporizador, una ruta REST o un ajuste de SSM, edite `deploy/template.json` directamente, copiando un bloque existente. El `README.md` de la Api enumera los recursos que necesita cada tipo de cambio.

Como la compuerta del change set detiene cualquier elemento nuevo, pruebe el cambio ejecutando el flujo de trabajo del entorno con `plan` marcado desde su rama. El plan lista los recursos nuevos. Después de fusionar, despliegue con `allow_changes` configurado exactamente con esas entradas, separadas por comas, con el formato `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (por ejemplo `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Solo pasan los cambios enumerados, y una entrada que no coincide con nada hace fallar la ejecución. Demo se despliega al fusionar, así que el primer despliegue en demo de un cambio así se detiene en la compuerta sin cambiar nada: vuelva a ejecutar **Deploy Demo** manualmente desde `main` con `allow_changes`, y luego **Deploy Prod** de la misma forma.

## Migraciones de base de datos

**Deploy Prod** aplica las migraciones de base de datos pendientes como parte del despliegue. Las bases de datos de producción solo aceptan conexiones desde dentro de la VPC, así que justo después de la actualización del stack el flujo de trabajo invoca la Lambda `migrate` (`api-Prod-migrate`), que ejecuta las migraciones pendientes de cada módulo y devuelve `{ ok, environment, modules }`. Si algún módulo falla o es rechazado (por ejemplo, una base de datos sin historial de migraciones), el trabajo falla para que el esquema nunca quede detrás del código. **Rollback Prod** revierte solo el código de la Lambda; las migraciones quedan aplicadas, así que manténgalas aditivas. Vea [Administración del servidor — Migraciones de base de datos](../server-admin.md#database-migrations) para revisar el estado o ejecutar migraciones manualmente.

## Qué se crea

Cada despliegue de la API crea o actualiza las siguientes funciones de AWS Lambda:

| Función | Propósito |
|----------|---------|
| `web` | Manejador de solicitudes HTTP mediante API Gateway |
| `mcpAuthorizer` | Verificación previa de token para solicitudes a `/mcp` |
| `socket` | Manejador de conexiones WebSocket |
| `timer15Min` | Notificaciones individuales por correo, cada 30 minutos (el nombre es histórico) |
| `timerMidnight` | Resúmenes diarios por correo |
| `timerScheduledTasks` | Tareas programadas diarias |
| `timerWebhooks` | Entregas de webhooks y envíos programados, cada minuto |
| `migrate` | Aplica las migraciones de base de datos pendientes; invocada por los flujos de trabajo de despliegue |
| `sesFeedback` | Notificaciones de rebotes y quejas de SES desde SNS |

## Configuración del entorno

En los entornos desplegados, la configuración proviene de **AWS SSM Parameter Store** en lugar de archivos `.env`. El script de despliegue lee los valores de SSM enumerados bajo `Metadata.SsmParameters` en `deploy/template.json` (rutas como `/demo/...` y `/prod/...`) y los pasa a las funciones como variables de entorno mediante parámetros NoEcho del stack, así que nunca se imprimen. Como los valores se leen en el momento del despliegue, vuelva a desplegar (o revertir, lo que vuelve a leerlos) después de cambiar uno.

:::warning
Nunca confirme credenciales de producción en el repositorio. Toda la configuración sensible debe guardarse en AWS SSM Parameter Store y accederse en tiempo de ejecución.
:::

:::tip
Cada fusión a `main` se despliega primero en el entorno de demo. Verifique su cambio allí (por ejemplo en [demo.b1.church](https://demo.b1.church)) antes de ejecutar Deploy Prod.
:::

## Artículos relacionados

- **[Configuración local de la API](../api/local-setup.md)**: configurar la API para desarrollo
- **[Estructura de módulos](../api/module-structure.md)**: entender la arquitectura de funciones Lambda
- **[Despliegue de aplicaciones web](./web-apps.md)**: desplegar las aplicaciones de frontend

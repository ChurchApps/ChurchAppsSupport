---
title: "API"
description: "Explica el diseño de monolito modular de la API de ChurchApps, sus seis módulos de datos, la pila tecnológica, los puertos y las funciones Lambda, con enlaces a la configuración, la base de datos, la autenticación y la documentación de endpoints para desarrolladores."
---

# API

<div class="article-intro">

La API de ChurchApps es un **monolito modular** -- una sola base de código que sirve a seis módulos de datos, cada uno con sus propias tablas. Esta arquitectura le da los beneficios organizativos de los microservicios (límites claros, propiedad separada de los datos) con la simplicidad operativa de un solo despliegue.

</div>

## Módulos

| Módulo | Propósito |
|--------|-----------|
| **Membresía** | Personas, grupos, hogares, permisos |
| **Asistencia** | Servicios, sesiones, registros de check-in |
| **Contenido** | Páginas, secciones, elementos, transmisión |
| **Donaciones** | Donaciones, fondos, procesamiento de pagos |
| **Mensajería** | Conversaciones, notificaciones, correo electrónico |
| **Tareas** | Tareas, planes, asignaciones |

## Pila tecnológica

- **Entorno de ejecución:** Node.js 24.x con TypeScript (módulos ES)
- **Framework:** Express
- **Inyección de dependencias:** Inversify (enrutamiento basado en decoradores)
- **Base de datos:** SQLite -- un archivo por iglesia, más una base de datos de directorio compartida (consulte [Base de datos](./database.md))
- **Autenticación:** autenticación basada en JWT mediante `CustomAuthProvider`
- **Despliegue:** AWS Lambda mediante una plantilla de CloudFormation (`deploy/template.json`)

## Puertos

| Protocolo | Puerto | Descripción |
|-----------|--------|-------------|
| HTTP | `8084` | API REST principal |
| WebSocket | `8084` | Conexiones de socket en tiempo real, en el mismo puerto que HTTP |

## Funciones Lambda

Cuando se despliega en AWS, la API se ejecuta como nueve funciones Lambda:

- **`web`** -- Maneja todas las solicitudes HTTP
- **`mcpAuthorizer`** -- Verifica el token en las solicitudes a `/mcp`
- **`socket`** -- Gestiona las conexiones WebSocket
- **`timer15Min`** -- Se ejecuta cada 30 minutos para los correos de notificación (el nombre es histórico)
- **`timerMidnight`** -- Se ejecuta diariamente para los correos de resumen y las tareas de mantenimiento
- **`timerScheduledTasks`** -- Se ejecuta diariamente para las automatizaciones pendientes y el procesamiento de flujos de trabajo vencidos
- **`timerWebhooks`** -- Se ejecuta cada minuto para entregar los webhooks salientes en cola
- **`migrate`** -- Confirma que el directorio de SQLite está configurado
- **`sesFeedback`** -- Gestiona los avisos de rebote y de queja del correo electrónico

## Bibliotecas compartidas

La API depende de dos paquetes compartidos de ChurchApps:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Utilidades base (DateHelper, ApiHelper, etc.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Utilidades del servidor Express, incluida la autenticación, los auxiliares de base de datos y las integraciones con AWS

:::info
La API usa módulos ES (`"type": "module"` en `package.json`). Asegúrese de que sus importaciones usen la sintaxis de módulos ES.
:::

## En esta sección

- **[Configuración local](./local-setup.md)** -- Clonar, configurar y ejecutar la API localmente
- **[Base de datos](./database.md)** -- El directorio compartido, un archivo por iglesia, cambios de esquema y patrones de acceso a datos
- **[Estructura de módulos](./module-structure.md)** -- Controladores, repositorios, modelos y autenticación
- **[Claves de API](./api-keys.md)** -- Tokens de acceso personal para scripts y conectores
- **[Aplicaciones conectadas (OAuth)](./connected-apps.md)** -- Flujo OAuth multiinquilino para aplicaciones de terceros
- **[Webhooks](./webhooks.md)** -- Envíe notificaciones de eventos a sistemas externos
- **[Servidor MCP](./mcp.md)** -- Endpoint del Protocolo de contexto de modelo que expone la API a asistentes de IA
- **[Campos personalizados de personas](./custom-fields.md)** -- Definiciones de campos, los valores de cada persona, y el filtrado de personas y listas por ellos
- **[Referencia de endpoints](./endpoints/index.md)** -- Documentación completa de la API REST para todos los módulos

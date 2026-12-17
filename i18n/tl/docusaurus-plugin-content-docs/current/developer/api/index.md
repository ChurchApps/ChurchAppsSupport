---
title: "API"
description: "Ipinapaliwanag ang disenyo ng ChurchApps API bilang modular monolith, ang anim nitong data module, tech stack, port, at Lambda function, kasama ang mga link sa setup, database, auth, at endpoint docs para sa mga developer."
---

# API

<div class="article-intro">

Ang ChurchApps API ay isang **modular monolith** -- iisang codebase na nagsisilbi sa anim na data module, bawat isa ay may sariling table. Binibigyan ng arkitekturang ito ang mga benepisyo ng organisasyon ng microservices (malinaw na hangganan, hiwalay na pagmamay-ari ng datos) kasama ang pagiging simple sa operasyon ng iisang deployment.

</div>

## Mga Module

| Module | Layunin |
|--------|---------|
| **Membership** | Mga tao, grupo, sambahayan, permiso |
| **Attendance** | Mga serbisyo, session, talaan ng check-in |
| **Content** | Mga page, seksyon, elemento, streaming |
| **Giving** | Mga donasyon, fund, pagproseso ng bayad |
| **Messaging** | Mga usapan, notification, email |
| **Doing** | Mga task, plano, assignment |

## Tech Stack

- **Runtime:** Node.js 24.x na may TypeScript (ES modules)
- **Framework:** Express
- **Dependency Injection:** Inversify (routing na batay sa decorator)
- **Database:** SQLite -- isang file bawat simbahan, kasama ang isang shared directory database (tingnan ang [Database](./database.md))
- **Auth:** JWT-based na authentication sa pamamagitan ng `CustomAuthProvider`
- **Deployment:** AWS Lambda sa pamamagitan ng CloudFormation template (`deploy/template.json`)

## Mga Port

| Protocol | Port | Paglalarawan |
|----------|------|--------------|
| HTTP | `8084` | Pangunahing REST API |
| WebSocket | `8084` | Mga real-time na socket connection, sa parehong port ng HTTP |

## Mga Lambda Function

Kapag na-deploy sa AWS, tumatakbo ang API bilang siyam na Lambda function:

- **`web`** -- Humahawak ng lahat ng HTTP request
- **`mcpAuthorizer`** -- Sinusuri ang token sa mga request sa `/mcp`
- **`socket`** -- Namamahala ng mga WebSocket connection
- **`timer15Min`** -- Tumatakbo tuwing 30 minuto para sa mga email notification (historikal ang pangalan)
- **`timerMidnight`** -- Tumatakbo araw-araw para sa mga digest email at maintenance task
- **`timerScheduledTasks`** -- Tumatakbo araw-araw para sa mga nakatakdang automation at overdue na workflow
- **`timerWebhooks`** -- Tumatakbo tuwing minuto para ihatid ang mga naka-queue na outbound webhook
- **`migrate`** -- Kinukumpirma na naka-configure ang SQLite directory
- **`sesFeedback`** -- Humahawak sa mga abiso ng bounce at reklamo sa email

## Mga Shared Library

Umaasa ang API sa dalawang shared package ng ChurchApps:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Mga pangunahing utility (DateHelper, ApiHelper, atbp.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Mga utility ng Express server kabilang ang auth, database helper, at AWS integration

:::info
Gumagamit ang API ng ES modules (`"type": "module"` sa `package.json`). Siguraduhing ang iyong mga import ay gumagamit ng ES module syntax.
:::

## Sa Seksyong Ito

- **[Local Setup](./local-setup.md)** -- I-clone, i-configure, at patakbuhin ang API nang lokal
- **[Database](./database.md)** -- Ang shared directory, isang file bawat simbahan, mga pagbabago sa schema, at mga pattern ng pag-access ng datos
- **[Module Structure](./module-structure.md)** -- Mga controller, repository, model, at authentication
- **[API Keys](./api-keys.md)** -- Mga personal access token para sa script at connector
- **[Connected Apps (OAuth)](./connected-apps.md)** -- Multi-tenant na OAuth flow para sa mga third-party na app
- **[Webhooks](./webhooks.md)** -- Itulak ang mga notification ng event sa mga external na sistema
- **[MCP Server](./mcp.md)** -- Model Context Protocol endpoint na naglalantad ng API sa mga AI assistant
- **[Custom Person Fields](./custom-fields.md)** -- Mga kahulugan ng field, ang mga halaga ng bawat tao, at pag-filter ng mga tao at listahan ayon sa mga ito
- **[Endpoint Reference](./endpoints/index.md)** -- Kumpletong dokumentasyon ng REST API para sa lahat ng module

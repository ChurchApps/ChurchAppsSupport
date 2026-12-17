---
title: "API"
description: "Explica o design de monólito modular da API do ChurchApps, seus seis módulos de dados, a stack tecnológica, as portas e as funções Lambda, com links para as documentações de configuração, banco de dados, autenticação e endpoints para desenvolvedores."
---

# API

<div class="article-intro">

A API da ChurchApps é um **monólito modular** -- uma única base de código que atende seis módulos de dados, cada um com suas próprias tabelas. Essa arquitetura oferece os benefícios organizacionais de microsserviços (limites claros, propriedade separada dos dados) com a simplicidade operacional de uma única implantação.

</div>

## Módulos

| Módulo | Finalidade |
|--------|---------|
| **Membership** | Pessoas, grupos, famílias, permissões |
| **Attendance** | Cultos, sessões, registros de check-in |
| **Content** | Páginas, seções, elementos, transmissões |
| **Giving** | Doações, fundos, processamento de pagamentos |
| **Messaging** | Conversas, notificações, e-mail |
| **Doing** | Tarefas, planos, atribuições |

## Stack tecnológica

- **Runtime:** Node.js 24.x com TypeScript (módulos ES)
- **Framework:** Express
- **Injeção de dependências:** Inversify (roteamento baseado em decoradores)
- **Banco de dados:** SQLite -- um arquivo por igreja, mais um banco de dados de diretório compartilhado (veja [Banco de dados](./database.md))
- **Autenticação:** autenticação baseada em JWT via `CustomAuthProvider`
- **Implantação:** AWS Lambda por meio de um template CloudFormation (`deploy/template.json`)

## Portas

| Protocolo | Porta | Descrição |
|----------|------|-------------|
| HTTP | `8084` | API REST principal |
| WebSocket | `8084` | Conexões de socket em tempo real, na mesma porta do HTTP |

## Funções Lambda

Quando implantada na AWS, a API roda como nove funções Lambda:

- **`web`** -- Trata todas as requisições HTTP
- **`mcpAuthorizer`** -- Verifica o token nas requisições para `/mcp`
- **`socket`** -- Gerencia as conexões WebSocket
- **`timer15Min`** -- Executa a cada 30 minutos para e-mails de notificação (o nome é histórico)
- **`timerMidnight`** -- Executa diariamente para e-mails de resumo e tarefas de manutenção
- **`timerScheduledTasks`** -- Executa diariamente para automações vencidas e processamento de fluxos de trabalho em atraso
- **`timerWebhooks`** -- Executa a cada minuto para entregar webhooks de saída enfileirados
- **`migrate`** -- Confirma que o diretório SQLite está configurado
- **`sesFeedback`** -- Trata os avisos de devolução e de reclamação de e-mails

## Bibliotecas compartilhadas

A API depende de dois pacotes compartilhados do ChurchApps:

- **[`@churchapps/helpers`](../shared-libraries/helpers.md)** -- Utilitários base (DateHelper, ApiHelper etc.)
- **[`@churchapps/apihelper`](../shared-libraries/api-helper.md)** -- Utilitários de servidor Express, incluindo autenticação, auxiliares de banco de dados e integrações com a AWS

:::info
A API usa módulos ES (`"type": "module"` no `package.json`). Certifique-se de que suas importações usem a sintaxe de módulos ES.
:::

## Nesta seção

- **[Configuração local](./local-setup.md)** -- Clone, configure e execute a API localmente
- **[Banco de dados](./database.md)** -- O diretório compartilhado, um arquivo por igreja, alterações de esquema e padrões de acesso a dados
- **[Estrutura dos módulos](./module-structure.md)** -- Controladores, repositórios, modelos e autenticação
- **[Chaves de API](./api-keys.md)** -- Tokens de acesso pessoais para scripts e conectores
- **[Aplicativos conectados (OAuth)](./connected-apps.md)** -- Fluxo OAuth multilocatário para aplicativos de terceiros
- **[Webhooks](./webhooks.md)** -- Envie notificações de eventos para sistemas externos
- **[Servidor MCP](./mcp.md)** -- Endpoint do Model Context Protocol que expõe a API para assistentes de IA
- **[Campos personalizados de pessoas](./custom-fields.md)** -- Definições de campos, os valores de cada pessoa e a filtragem de pessoas e listas por eles
- **[Referência de endpoints](./endpoints/index.md)** -- Documentação completa da API REST de todos os módulos

---
title: "Referência de Endpoints"
description: "Encontre cada endpoint da API ChurchApps por módulo, com método HTTP, caminho, autenticação e permissão, e as convenções de lote e erros."
---

# Referência de Endpoints

<div class="article-intro">

Esta seção documenta todos os endpoints REST expostos pela API do ChurchApps. Cada página de módulo lista todas as rotas com seu método HTTP, caminho, requisitos de autenticação e permissões necessárias.

</div>

## URL Base

| Ambiente | URL |
|----------|-----|
| Desenvolvimento local | `http://localhost:8084` |
| Produção | `https://api.churchapps.org` |

A [API do Lessons](./lessons.md) é um serviço separado, com URL base própria (`https://api.lessons.church`); ela aceita o mesmo JWT.

## Convenções de Requisição

- **Content-Type:** Todos os corpos de requisição e resposta usam `application/json`
- **Multi-tenant:** Toda requisição autenticada é limitada a um `churchId` extraído do token JWT — você não passa `churchId` na URL
- **Salvamento em lote:** A maioria dos endpoints `POST` aceita um **array de objetos**. A API irá inserir novos registros (sem campo `id`) e atualizar existentes (com campo `id`) em uma única chamada
- **IDs:** Os IDs de entidade são strings de 11 caracteres geradas pela API (letras, dígitos, `-` e `_`). Omita `id` para criar um registro; envie-o para atualizar um existente

### Exemplo: Salvamento em Lote

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

O primeiro objeto é criado (novo); o segundo é atualizado (tem `id`).

## Formato de Resposta

Respostas bem-sucedidas retornam JSON — seja um objeto único ou um array. Respostas de erro usam códigos de status HTTP padrão:

| Código | Significado |
|--------|------------|
| `200` | Sucesso |
| `400` | Requisição inválida (erros de validação) |
| `401` | Não autorizado (token ausente/inválido ou permissões insuficientes) |
| `404` | Não encontrado |
| `500` | Erro do servidor |

Erros de validação retornam:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Como Ler as Tabelas de Endpoints

Cada página de módulo organiza os endpoints por controller. As tabelas usam estas colunas:

| Coluna | Descrição |
|--------|-----------|
| **Método** | Método HTTP (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Caminho** | Caminho da rota relativo ao caminho base do controller |
| **Auth** | **JWT** = requer um token Bearer no cabeçalho `Authorization` (um JWT de login, um token de acesso OAuth ou uma [chave de API](../api-keys.md)), **Público** = sem autenticação necessária, **Interno** = rota entre servidores protegida por uma chave compartilhada, em vez de um token de usuário |
| **Permissão** | Permissão necessária (ex: `People.Edit`). `—` significa qualquer usuário autenticado |
| **Descrição** | O que o endpoint faz |

A maioria dos recursos segue o mesmo formato de quatro rotas: `GET /` (listar todos), `GET /:id` (obter por ID), `POST /` (criar/atualizar, em lote) e `DELETE /:id` (excluir). Cada rota é declarada no próprio controller, então a permissão pode variar de um recurso para outro; as páginas de cada módulo listam todas as rotas com a verificação que elas aplicam.

## Módulo de Relatórios

O módulo de Relatórios funciona de forma diferente dos outros módulos. Em vez de recursos baseados em banco de dados, ele carrega definições de relatórios de arquivos JSON distribuídos com a API e executa as consultas SQL parametrizadas delas.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/reporting/reports/:keyName` | JWT | — | Carregar uma definição de relatório (nome de exibição, parâmetros, consultas, saídas) pelo nome de chave. `keyName` pode conter apenas letras, dígitos, `_` e `-` (caso contrário, `400`). `404` quando nenhum relatório tem essa chave |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Executar um relatório e retornar `{ displayName, description, outputs, table }`, em que `table` são as linhas do resultado. `401` quando quem chama não tem a permissão do relatório; `404` quando nenhum relatório tem essa chave |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Executar o download de frequência dos grupos. Mesmo formato de resposta, mas `table` tem uma linha por membro do grupo ou por pessoa com check-in no grupo (`displayName`, `groupName`, `personId`, `groupId`), com uma coluna `present` / `absent` por sessão com data (um nome de sessão repetido recebe o sufixo ` #2`) |

Os parâmetros do relatório são passados como valores de query string (ex: `?startDate=2024-01-01&endDate=2024-12-31`); um parâmetro omitido é enviado à consulta como string vazia. O parâmetro `churchId` é injetado automaticamente a partir do token JWT.

### Relatórios Disponíveis

| Nome da chave | Relatório | Permissão | Parâmetros de consulta |
|----------|--------|------------|------------------|
| `activeChurches` | Igrejas Ativas | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Aniversários de Casamento por Mês | People.View | `month`, `groupId` |
| `attendanceTrend` | Tendência de Frequência | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Aniversários por Mês | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Frequência dos Grupos por Dia | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Painel de Doações, Semanal | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Painel de Doações, Mensal | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Painel de Doações, Trimestral | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Resumo de Doações | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Frequência dos Grupos | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Download de Frequência dos Grupos | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Tendência de Contagem de Pessoas | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Doadores Inativos | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Painel de indicadores | Server.Admin | — |
| `usageTrends` | Tendências de Uso (não mais usado pelo B1 Admin) | Server.Admin | — |

## Endpoints da Plataforma

Estas rotas ficam fora dos prefixos dos módulos. Elas informam sobre o próprio serviço e dão suporte ao servidor MCP.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | Public | — | Descritor do serviço: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Lista de módulos: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Verificação de disponibilidade: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Informa se a configuração de banco de dados de cada módulo está carregada: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. `status` é `healthy` com 200, ou `degraded` com 503 quando algum módulo está sem a sua configuração |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | Endpoint do [servidor MCP](../mcp.md) (respostas em JSON, sem estado de sessão). O token Bearer pode ser um JWT ou uma chave de API `cak_`. Sem um token válido, retorna 401 com um cabeçalho `WWW-Authenticate` apontando para os metadados do recurso protegido abaixo |
| GET | `/.well-known/oauth-protected-resource` | Public | — | Metadados de recurso protegido OAuth do servidor MCP: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | O mesmo documento acima, no endereço com o sufixo do caminho que os clientes MCP tentam primeiro |
| GET | `/.well-known/oauth-authorization-server` | Public | — | Metadados do servidor de autorização OAuth: emissor, endpoints de autorização, token e registro, escopos suportados, tipos de concessão e método PKCE. Veja [Descoberta OAuth](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | O ícone da ChurchApps, em cache por um dia. As telas de conectores do MCP mostram o favicon do host ao lado de suas ferramentas |

## Índice de Módulos

| Módulo | Caminho Base | Descrição |
|--------|-------------|-----------|
| [Autenticação](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Login, códigos de acesso, login único, verificação em duas etapas, OAuth, chaves de API, permissões |
| [Membros](./membership.md) | `/membership/*` | Pessoas, domicílios, grupos, listas, campos personalizados, papéis, formulários, configurações, domínios, webhooks, logs de auditoria |
| [Presença](./attendance.md) | `/attendance/*` | Serviços, horários de serviço, sessões, visitas, check-in e checkout, contagens de pessoas, modelos de etiquetas |
| [Conteúdo](./content.md) | `/content/*` | Páginas, sermões, eventos, inscrições, reserva de salas e recursos, arquivos, galerias, armazenamento, Bíblia, streaming |
| [Doações](./giving.md) | `/giving/*` | Doações, fundos, campanhas e promessas, gateways de pagamento, assinaturas |
| [Mensagens](./messaging.md) | `/messaging/*` | Conversas, notificações, lembretes, push na web, SMS, modelos de e-mail, dispositivos |
| [Tarefas](./doing.md) | `/doing/*` | Planos, atribuições, tarefas, fluxos de trabalho, telas de sinalização |
| [Commons](./commons.md) | `/commons/*` | Músicas e recursos do WorshipCommons, envios, relatórios, moderação |
| [API do Lessons](./lessons.md) | Serviço separado | Programas, estudos, lições, feeds de locais, playlists, salas de aula, cronogramas |

As rotas de relatórios e da plataforma estão listadas nesta página, acima.

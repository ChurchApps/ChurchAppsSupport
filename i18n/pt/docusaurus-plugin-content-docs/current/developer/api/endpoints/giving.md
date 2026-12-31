---
title: "Endpoints de Giving"
description: "Referência da API de Doações da ChurchApps (doações, lotes, fundos, campanhas e promessas, gateways, assinaturas e formas de pagamento), com regras de autenticação e permissão."
---

# Endpoints de Giving

<div class="article-intro">

O módulo Giving gerencia doações, fundos, campanhas de promessas, processamento de pagamentos, assinaturas e operações financeiras relacionadas. Oferece suporte a vários gateways de pagamento (Stripe, PayPal), trata doações avulsas e recorrentes, acompanha os lotes de doações, registra promessas vinculadas a campanhas e processa webhooks para eventos assíncronos de pagamento.

</div>

**Caminho base:** `/giving`

## Doações

Caminho base: `/giving/donations`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.View or own personId | Lista todas as doações. Filtre por `?batchId=` ou `?personId=`. Donations.Enter sem Donations.View pode usar `?batchId=` somente para um lote aberto (`401` para um lote fechado ou para qualquer outro filtro). Com `?personId=`, as ofertas para fundos não dedutíveis ficam de fora (como nos extratos de doações), a menos que quem chama com Donations.View adicione `&includeNonDeductible=1`, o que o registro de pessoa do B1Admin faz. Com `?startDate=&endDate=` (somente Donations.View), retorna as doações com data dentro do intervalo (inclusive); as duas datas são obrigatórias no formato `YYYY-MM-DD`, caso contrário `400`. As páginas de extratos de doações do B1Admin pedem um ano-calendário dessa forma, em vez de todo o histórico da igreja |
| GET | `/:id` | JWT | Donations.View or Donations.Enter | Obtém uma doação pelo ID. Donations.Enter sem Donations.View recebe `401`, a menos que o lote da doação esteja aberto |
| GET | `/my` | JWT | — | Obtém as doações do usuário atual |
| GET | `/my/summary?year=` | JWT | — | Total de ofertas do usuário atual em um ano (padrão: este ano): `{ year, total, count, currency, isConverted }`, com os totais convertidos para a moeda da igreja. Alimenta a prévia de ofertas na página inicial do membro |
| GET | `/summary` | JWT | Donations.ViewSummary | Obtém o resumo de doações. Filtre por `?startDate=&endDate=&type=`. Use `type=person` para o detalhamento por pessoa |
| GET | `/kpis?startDate=&endDate=&fundId=` | JWT | Donations.ViewSummary | Totais do painel para o intervalo de datas (desde 2000 até agora, quando omitido), opcionalmente para um único fundo: `{ totalGiving, avgGift, donorCount, donationCount, currency, isConverted, amountsByCurrency }`. Conta somente doações com status `complete` ou sem status. Os valores são convertidos para a moeda da igreja com as taxas de câmbio do servidor |
| GET | `/exchange-rates` | JWT | — | A moeda da igreja e a tabela de taxas de câmbio do servidor para ela: `{ base, rates, asOf }`. `base` é a moeda do primeiro gateway, senão a configuração `currency` da igreja, senão `usd`; `rates` fica vazio quando não há taxas disponíveis. As taxas nunca são aceitas de um cliente |
| GET | `/failed` | JWT | Donations.View | Lista as doações com status `failed`, da mais recente para a mais antiga. Cada linha acrescenta `gatewayMessage` (a última mensagem de falha registrada para o cliente da pessoa no gateway) e `canRetry` (verdadeiro quando um dos gateways da igreja permite nova tentativa). Tente uma delas novamente com `POST /giving/donate/retry/:donationId` |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Cria ou atualiza doações (lote). Somente com Donations.Enter, tanto o lote de destino quanto (em uma atualização) o lote atual da doação precisam estar abertos, e ofertas do gateway (as que têm um `transactionId`) não podem ser alteradas; caso contrário, `403 { "error": "This batch is closed." }` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Exclui uma doação. Somente Donations.Enter: a doação precisa estar em um lote aberto e não ser uma oferta do gateway, caso contrário `403` |

### Exemplo: listar doações por lote

```
GET /giving/donations?batchId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "don-456",
    "batchId": "abc-123",
    "personId": "per-789",
    "donationDate": "2025-03-15T00:00:00.000Z",
    "amount": 100.00,
    "method": "card"
  }
]
```

### Exemplo: obter o resumo de doações

```
GET /giving/donations/summary?startDate=2025-01-01&endDate=2025-12-31
Authorization: Bearer <token>
```

```json
[
  {
    "week": "2025-01-06",
    "fund": "General Fund",
    "totalAmount": 2500.00,
    "count": 15
  }
]
```

## Lotes de doações {#donation-batches}

Caminho base: `/giving/donationbatches`

Excluir um lote também exclui todas as doações dentro dele.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/?startDate=` | JWT | Donations.ViewSummary or Donations.Enter | Lista todos os lotes de doações ou, com `startDate` (`YYYY-MM-DD`, caso contrário `400`), apenas os datados a partir dessa data, inclusive. Donations.Enter sem Donations.ViewSummary, Donations.View ou Donations.Edit vê somente lotes abertos |
| GET | `/:id` | JWT | Donations.ViewSummary or Donations.Enter | Obtém um lote de doações pelo ID. Mesma regra: um lote fechado retorna `404` para Donations.Enter sozinho |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Cria ou atualiza lotes de doações. Somente Donations.Enter: atualizar um lote existente exige que ele esteja aberto, caso contrário `403 { "error": "This batch is closed." }`. `status` é ignorado aqui, então salvar um lote não pode reabri-lo |
| POST | `/:id/close` | JWT | Donations.Edit | Fecha um lote: define `status` como `closed`, `closedDate` como agora e `closedBy` como o ID do usuário que chamou. Retorna o lote |
| POST | `/:id/reopen` | JWT | Donations.Edit | Reabre um lote: define `status` como `open` e limpa `closedDate` e `closedBy`. Retorna o lote |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui um lote e todas as suas doações |

Cada lote inclui `status` (`open` ou `closed`; lotes novos e preexistentes são `open`), `closedDate` e `closedBy`. Donations.Edit pode alterar doações em qualquer lote; Donations.Enter (exibido como **Lançar doações** no editor de funções) só pode ler, adicionar, alterar ou excluir doações e divisões por fundo enquanto o lote estiver aberto, e sozinho não vê lotes fechados.

## Doar

Caminho base: `/giving/donate`

Trata o fluxo público de doação, incluindo cobranças, assinaturas, webhooks e cálculos de taxas, além das ações da equipe sobre uma oferta já feita: tentar novamente um pagamento que falhou e estornar um pagamento concluído. [Arquitetura de Giving](../../architecture/giving.md) descreve o fluxo de ponta a ponta.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/gateways/:churchId` | Public | — | Obtém os gateways de pagamento disponíveis para uma igreja (somente chaves públicas) |
| POST | `/client-token` | JWT | — | Gera um token de cliente para a inicialização do gateway |
| POST | `/create-order` | JWT | — | Cria um pedido de pagamento (checkout no estilo PayPal) |
| POST | `/charge` | JWT | — | Processa uma cobrança de doação avulsa |
| POST | `/subscribe` | JWT | — | Cria uma assinatura de doação recorrente |
| POST | `/log` | Public | — | Registra uma doação. Corpo: `{ donation, fundData }` |
| POST | `/webhook/:provider` | Public | — | Recebe eventos de webhook de pagamento (Stripe, PayPal). Exige `?churchId=` |
| POST | `/retry/:donationId` | JWT | Donations.Edit | Tenta novamente um pagamento de gateway que falhou. A doação precisa ter status `failed` e um `transactionId`, e a igreja precisa de um gateway que permita novas tentativas (Stripe, e somente para faturas de assinatura que falharam, cujos IDs de transação começam com `in_`). Pede ao gateway que cobre a fatura novamente, o que cobra o doador; quando ela é paga, o status da doação passa a `complete` e a resposta é `{ success: true }`. `404` quando a doação não é encontrada; `400` com `{ error }` para qualquer outra recusa ou para uma nova tentativa que não tenha sucesso |
| POST | `/refund/:donationId` | JWT | Donations.Edit | Estorna o que restar de uma doação feita pelo gateway. Um estorno parcial é feito no próprio gateway e chega à oferta pelo webhook (veja [Estornos](../../architecture/giving.md#refunds)). A doação precisa ter status `complete` (ou nenhum) e um `transactionId`, e a igreja precisa de um gateway que permita estornos (Stripe, para IDs de transação que começam com `ch_` ou `pi_`). Cria o estorno no gateway, que devolve o dinheiro ao doador, depois define o status da doação como `refunded` e retorna `{ success: true, refundId }`. `404` quando a doação não é encontrada; `400` com `{ error }` para qualquer outra recusa ou para um estorno que falhe |
| POST | `/replay-stripe-events` | JWT | Donations.Edit | Reenvia eventos do Stripe para um intervalo de datas. Corpo: `{ startDate, endDate, dryRun }`. Datas além do histórico de eventos de 30 dias do Stripe são preenchidas a partir das cobranças dele, até 1º de fevereiro de 2026; pagamentos estornados e contestados voltam como `skipped` |
| POST | `/fee` | Public | — | Calcula as taxas de transação. Corpo: `{ type, provider, gatewayId, amount, currency }`. Exige `?churchId=`. Com `provider` ou `gatewayId`, `type: "ach"` retorna a taxa de conta bancária (ACH), e qualquer outro `type` ou um `type` ausente retorna a taxa de cartão; sem nenhum dos dois, `type` deve ser `creditCard` ou `ach` |
| POST | `/captcha-verify` | Public | — | Verifica o token do reCAPTCHA. Corpo: `{ token, churchId? }`. Uma resposta humana retorna `{ response: "human", pass }`, em que `pass` é um passe assinado de doação de convidado válido por 10 minutos (e somente para o `churchId` quando um é enviado) |
| POST | `/register-domain` | Public | — | Registra um domínio de site no gateway Stripe da igreja como um domínio de forma de pagamento, exigido por pagamentos por carteira, como o Apple Pay, nesse host. Corpo: `{ churchId, domain }`. O domínio precisa ser o subdomínio `b1.church` da própria igreja ou um domínio personalizado que pertença a ela; caso contrário, `400`. Retorna `{ registered: true, created }`, ou `{ registered: false, reason }`, com `reason` `local` (localhost) ou `unsupported`. Uma nova chamada para a mesma igreja e o mesmo domínio em até uma hora retorna `{ registered: true, created: false }` sem contatar o gateway. `404` quando a igreja não tem gateway Stripe; `502` quando a chamada ao gateway falha |

Quem chama que não está conectado, ou cujo login ainda não pertence a uma igreja, é um **convidado** nas rotas de dinheiro.

Quando a API roda com `CAPTCHA_ENFORCE=true`, as chamadas de convidados para `/giving/donate/create-order`, `/charge`, `/subscribe`, `/giving/paymentmethods/addcard` e `/giving/paymentmethods/ach-setup-intent-anon` (e as chamadas `POST /content/registrations/register` de convidados com preço) precisam incluir esse `captchaPass` no corpo; caso contrário, retornam 403 `Captcha verification required`. O passe pode ser reutilizado até expirar, porque o fluxo de convidado do Stripe faz duas chamadas (adicionar o cartão e depois cobrar). Chamadas de membros de igreja conectados não são afetadas. `CAPTCHA_ENFORCE` vem como `false` por padrão; os formulários de doação de convidados do `@churchapps/apphelper` enviam o passe automaticamente.

Essas rotas de `/giving` também retornam `429` após muitas tentativas em uma hora. Quem tem Donations.Edit está isento, exceto em `create-order`. `ach-setup-intent-anon` sempre conta como tentativa de convidado.

| Quem chama | Tentativas por hora | Pagamentos recusados por hora |
|---|---|---|
| Convidado | 60 por endereço IP, e 600 tentativas de convidados para a igreja inteira | 15 por endereço IP |
| Membro conectado | 200 por login | 15 por login |

### Exemplo: processar uma cobrança de doação

```
POST /giving/donate/charge
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 50.00,
  "currency": "usd",
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 50.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "ch_abc123",
  "status": "succeeded",
  "provider": "stripe"
}
```

### Exemplo: criar uma assinatura recorrente

```
POST /giving/donate/subscribe
Authorization: Bearer <token>

{
  "provider": "stripe",
  "amount": 100.00,
  "customerId": "cus_abc123",
  "interval": { "interval_count": 1, "interval": "month" },
  "billing_cycle_anchor": 1710460800,
  "person": { "id": "per-123", "email": "donor@example.com" },
  "funds": [{ "id": "fund-001", "name": "General Fund", "amount": 100.00 }],
  "church": { "name": "First Church", "subDomain": "firstchurch" }
}
```

```json
{
  "id": "sub_xyz789",
  "status": "active",
  "provider": "stripe"
}
```

## Fundos

Caminho base: `/giving/funds`

Ver fundos não exige permissão, mas `GET /` inclui os fundos ocultos (com `visible` definido como `false`) somente para quem tem Donations.View ou Donations.Edit.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os fundos |
| GET | `/:id` | JWT | — | Obtém um fundo pelo ID |
| GET | `/churchId/:churchId` | Public | — | Obtém todos os fundos de uma igreja específica (público) |
| GET | `/public/:churchId/:fundId/total?startDate=&endDate=` | Public | — | Obtém o total de doações de um fundo: `{ fundId, totalAmount, donationCount }`. Alimenta o elemento `campaignProgress` do criador de sites |
| POST | `/` | JWT | Donations.Edit | Cria ou atualiza fundos |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui um fundo |

## Doações por fundo

Caminho base: `/giving/funddonations`

Acompanha como as doações individuais são alocadas nos fundos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.View | Lista as doações por fundo. Filtre por `?batchId=`, `?donationId=`, `?personId=`, `?fundId=` ou `?fundName=`. Opcionalmente, adicione `?startDate=&endDate=` para filtrar por data. Donations.Enter sem Donations.View pode usar `?batchId=` ou `?donationId=` somente para uma oferta em um lote aberto |
| GET | `/:id` | JWT | Donations.View | Obtém uma doação por fundo pelo ID |
| GET | `/my` | JWT | — | Obtém as doações por fundo do usuário atual |
| GET | `/totals?fundId=&startDate=&endDate=` | JWT | Donations.View | Total dado a um fundo, na moeda da igreja: `{ totalAmount, currency, isConverted, amountsByCurrency }`. `fundId` é obrigatório (caso contrário, `400`); o intervalo de datas se aplica somente quando as duas datas são enviadas. Conta somente doações com status `complete` ou sem status |
| POST | `/` | JWT | Donations.Edit or Donations.Enter | Cria ou atualiza doações por fundo (lote). Somente Donations.Enter: a doação-mãe precisa estar em um lote aberto e não ser uma oferta do gateway, caso contrário `403` |
| DELETE | `/:id` | JWT | Donations.Edit or Donations.Enter | Exclui uma doação por fundo. Mesma regra de lote aberto para Donations.Enter |

## Campanhas

Caminho base: `/giving/campaigns`

Uma campanha é uma ação de promessas vinculada a um único fundo. Campos: `fundId`, `name`, `description`, `goalAmount`, `startDate`, `endDate` (opcional), `showPublic` e `allowSelfPledge`. O progresso compara as promessas com as doações: o valor dado é a soma das doações por fundo para o fundo da campanha, em doações com data de `startDate` até `endDate` (sem fim quando não há `endDate`) cujo status seja `complete` ou não definido, agrupadas por pessoa.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista as campanhas da igreja, ordenadas pela data de início e depois pelo nome |
| GET | `/:id` | JWT | — | Obtém uma campanha pelo ID |
| GET | `/churchId/:churchId` | Public | — | Progresso das campanhas públicas de uma igreja: as que têm `showPublic` marcado e cuja `endDate` ainda não passou. Retorna `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]`, sem dados por pessoa |
| GET | `/progress` | JWT | Donations.ViewSummary | Totais de progresso de todas as campanhas: `[{ campaign, totalPledged, totalGiven, pledgeCount, donorCount }]` |
| GET | `/progress/people` | JWT | Donations.ViewSummary | Uma linha por pessoa por campanha, em todas as campanhas: `[{ campaignId, campaignName, personId, pledgeId, pledgedAmount, givenAmount, status }]`. `status` é `notStarted`, `inProgress`, `fulfilled`, `beyondPledged` ou `nonPledged` (deu sem ter prometido). As ofertas sem pessoa são agrupadas em `personId: null` |
| GET | `/:id/progress` | JWT | Donations.ViewSummary | Totais de progresso de uma campanha, mais `rows` com o mesmo detalhamento por pessoa (sem `campaignName`). `404` quando a campanha não é encontrada |
| POST | `/` | JWT | Donations.Edit | Cria ou atualiza campanhas (em lote) |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui uma campanha (exclusão lógica) e exclui permanentemente as suas promessas |

## Promessas

Caminho base: `/giving/pledges`

Uma promessa é o valor que uma pessoa se compromete a dar a uma campanha: `{ campaignId, personId, amount }`. Cada pessoa tem uma promessa por campanha. As rotas `/my` permitem que um membro conectado gerencie as próprias promessas.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.View or own personId | Lista as promessas. Filtre por `?campaignId=` (somente Donations.View) ou `?personId=`. Sem Donations.View, quem chama precisa informar o próprio `personId` |
| GET | `/:id` | JWT | Donations.View | Obtém uma promessa pelo ID |
| GET | `/my` | JWT | — | As promessas do usuário atual com o progresso: `[{ pledge, campaign, givenAmount, status }]`. `givenAmount` é o que a pessoa já deu para essa campanha, e `status` usa os mesmos valores do progresso da campanha |
| POST | `/` | JWT | Donations.Edit | Cria ou atualiza promessas (em lote). Uma nova promessa para uma pessoa que já tem uma nessa campanha atualiza a promessa existente, em vez de adicionar uma segunda |
| POST | `/my` | JWT | — | Cria ou altera a promessa do usuário atual para uma campanha. Corpo: `{ campaignId, amount }`. `amount` precisa ser maior que zero e a campanha precisa ter `allowSelfPledge` marcado; caso contrário, `400`. Uma promessa existente para essa campanha é atualizada |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui uma promessa |
| DELETE | `/my/:id` | JWT | — | Exclui uma das próprias promessas do usuário atual. `401` quando a promessa não é dele ou não existe |

## Gateways

Caminho base: `/giving/gateways`

Gerencia as configurações de gateways de pagamento (Stripe, PayPal etc.). Os segredos dos gateways são criptografados em repouso.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os gateways da igreja |
| GET | `/:id` | JWT | Settings.Edit | Obtém um gateway pelo ID |
| GET | `/churchId/:churchId` | Public | — | Obtém os gateways de uma igreja (somente chaves públicas) |
| GET | `/configured/:churchId` | Public | — | Verifica se uma igreja tem um gateway de pagamento configurado |
| POST | `/` | JWT | Settings.Edit | Cria ou atualiza gateways (criptografa as chaves, provisiona webhooks e produtos) |
| PATCH | `/:id` | JWT | Settings.Edit | Atualiza parcialmente um gateway |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui um gateway (também remove seus webhooks) |

### Exemplo: verificar a configuração do gateway

```
GET /giving/gateways/configured/church-123
```

```json
{
  "configured": true
}
```

## Clientes

Caminho base: `/giving/customers`

Vincula pessoas aos seus registros de cliente no gateway de pagamento.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.ViewSummary | Lista todos os clientes |
| GET | `/:id` | JWT | Donations.ViewSummary or own record | Obtém um cliente pelo ID |
| GET | `/:id/subscriptions` | JWT | Donations.ViewSummary or own record | Obtém as assinaturas do gateway de um cliente |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui um cliente |

## Assinaturas

Caminho base: `/giving/subscriptions`

Gerencia as assinaturas de doação recorrente.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.ViewSummary | Lista todas as assinaturas |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtém uma assinatura pelo ID |
| POST | `/` | JWT | Donations.Edit or own subscription | Atualiza assinaturas no gateway de pagamento |
| POST | `/:id/pause` | JWT | Donations.Edit or own subscription | Pausa uma doação recorrente no gateway de pagamento. Um `provider` opcional (na query ou no corpo) escolhe o gateway; caso contrário, usa-se o provedor do cliente da assinatura e, depois, qualquer gateway que permita assinaturas. No Stripe, isso define `pause_collection` com comportamento `void`, de modo que as faturas geradas durante a pausa são anuladas e o doador não é cobrado. O registro da assinatura armazenado não é alterado. Retorna `{ success: true }`. `400` quando nenhum gateway está configurado; `500` `{ error: "Subscription pause failed" }` quando o gateway recusa a chamada, o que acontece com todos os gateways que não são o Stripe |
| POST | `/:id/resume` | JWT | Donations.Edit or own subscription | Retoma uma doação recorrente pausada (no Stripe, remove `pause_collection` para que as cobranças continuem). A mesma seleção de gateway, permissão e respostas de `/pause`, com `500` `{ error: "Subscription resume failed" }` em caso de falha |
| DELETE | `/:id` | JWT | Donations.Edit or own subscription | Cancela uma assinatura e a remove do banco de dados. Corpo: `{ provider, reason }` |

## Fundos da assinatura

Caminho base: `/giving/subscriptionfunds`

Acompanha as alocações de fundos das assinaturas recorrentes.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.View or own subscription | Lista os fundos das assinaturas. Filtre por `?subscriptionId=` |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtém um fundo de assinatura pelo ID |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui um fundo de assinatura |
| DELETE | `/subscription/:id` | JWT | Donations.Edit or own subscription | Exclui todos os fundos de uma assinatura |

## Formas de pagamento

Caminho base: `/giving/paymentmethods`

Gerencia as formas de pagamento armazenadas (cartões, contas bancárias) por meio das APIs do gateway de pagamento.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/personid/:id` | JWT | Donations.View or own personId | Obtém todas as formas de pagamento armazenadas de uma pessoa (cartões, contas bancárias) |
| POST | `/addcard` | JWT | — | Vincula uma forma de pagamento por cartão. Corpo: `{ id, personId, customerId, email, name, churchId, provider }` |
| POST | `/updatecard` | JWT | Donations.Edit or own personId | Atualiza os dados do cartão. Corpo: `{ personId, paymentMethodId, cardData, provider }` |
| POST | `/ach-setup-intent` | JWT | Donations.Edit or own personId | Cria um SetupIntent ACH do Stripe para vincular conta bancária. Corpo: `{ personId, customerId, email, name, churchId }` |
| POST | `/ach-setup-intent-anon` | Public | — | Cria um SetupIntent ACH anônimo para doações de convidados. Corpo: `{ email, name, churchId, gatewayId }` |
| POST | `/addbankaccount` | JWT | Donations.Edit or own personId | Adiciona uma conta bancária por token (obsoleto; use `ach-setup-intent`). Corpo: `{ id, personId, customerId, email, name }` |
| POST | `/updatebank` | JWT | Donations.Edit or own personId | Atualiza os dados da conta bancária. Corpo: `{ paymentMethodId, personId, bankData, customerId }` |
| POST | `/verifybank` | JWT | Donations.Edit or own customer | Verifica uma conta bancária com micro-depósitos. Corpo: `{ paymentMethodId, customerId, amountData }` |
| DELETE | `/:id/:customerid` | JWT | Donations.Edit or own customer | Exclui uma forma de pagamento (cartão ou conta bancária). Retorna `409` com `code: "payment_method_in_use"` quando uma doação recorrente ativa ainda a utiliza; cancele ou redirecione a assinatura antes |

## Registro de eventos

Caminho base: `/giving/eventLog`

Registra os eventos de webhook do gateway de pagamento para auditoria e deduplicação.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Donations.ViewSummary | Lista todos os registros de eventos |
| GET | `/:id` | JWT | Donations.ViewSummary | Obtém um registro de evento pelo ID |
| GET | `/type/:type` | JWT | Donations.ViewSummary | Obtém os registros de eventos filtrados por tipo de evento |
| POST | `/` | JWT | Donations.Edit | Cria ou atualiza registros de eventos |
| DELETE | `/:id` | JWT | Donations.Edit | Exclui um registro de evento |

## Páginas relacionadas

- [Arquitetura de Giving](../../architecture/giving.md) — Mapa do sistema com os gateways, o fluxo de doação, os webhooks e a recuperação de pagamentos que falharam
- [Endpoints de Membership](./membership.md) — Pessoas, igrejas, grupos, funções e permissões
- [Autenticação e permissões](./authentication.md) — Fluxo de login, JWT, OAuth, modelo de permissões
- [Estrutura do módulo](../module-structure.md) — Padrões de organização do código

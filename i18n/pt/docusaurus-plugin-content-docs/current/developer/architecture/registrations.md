---
title: "Inscrições em eventos"
description: "Como funcionam as inscrições em eventos no B1 Admin e B1App: tipos de participante, sinais, complementos pagos, cupons, pagamentos via gateway ou offline, reembolsos, lista de espera e cancelamento."
---

# Inscrições em eventos

<div class="article-intro">

A inscrição nativa em eventos vive no módulo de conteúdo e, desde a onda de inscrições pagas, traz um modelo comercial completo: tipos de participante com preço, opções complementares com preço, códigos de desconto, pagamentos pelo gateway de doações existente da igreja e uma lista de espera controlada por status. O caminho do dinheiro reutiliza deliberadamente a pilha de doações — o controller de inscrições cobra pela mesma abstração `GatewayService` / `IGatewayProvider` documentada em [Doações](./giving.md), de modo que nenhum dado de cartão ou conhecimento de SDK de gateway vive no módulo de conteúdo. Esta página mapeia o modelo de dados, as regras de preço e capacidade e os fluxos de inscrição, pagamento, reembolso, lista de espera e cancelamento.

</div>

## Visão geral

```
┌──────────────────────────────┐            ┌─────────────────────────────────────────────┐
│ B1App (member portal)        │            │ Api — content module                        │
│  registration wizard ·       │   HTTPS    │  RegistrationController                     │
│  My Registrations            │ ─────────▶ │   /content/registrations                    │
├──────────────────────────────┤            │  RegistrationPricingHelper (server pricing) │
│ B1Admin (staff)              │            │  RegistrationHelper (emails)                │
│  event registration settings │            └───────────────┬─────────────────────────────┘
│  · roster · CSV export       │                            │ processCharge
└──────────────────────────────┘                            ▼
                                            ┌─────────────────────────────────────────────┐
                                            │ shared gateway abstraction (giving)         │
                                            │  GatewayService → IGatewayProvider          │
                                            │  Stripe · PayPal · Kingdom Funding          │
                                            └─────────────────────────────────────────────┘
```

Três regras valem para toda a pilha:

1. **O servidor define o preço.** Os clientes enviam ids de tipos, ids de opções e quantidades; `RegistrationPricingHelper.computeTotal()` calcula o total no servidor, e os cupons são revalidados no momento da cobrança. Um valor enviado pelo cliente nunca é confiável.
2. **A capacidade é aplicada de forma atômica no momento da inserção.** Toda inserção limitada por capacidade coloca a contagem na própria instrução `INSERT … SELECT … FROM dual WHERE …`, de modo que duas inscrições simultâneas não conseguem pegar a última vaga. A capacidade de um evento conta **pessoas**, não inscrições. As contagens são derivadas do status (`pending`/`confirmed`), nunca armazenadas.
3. **Os pagamentos usam os trilhos de doação.** `RegistrationController` chama o `GatewayService.processCharge` compartilhado com o gateway configurado da igreja — o mesmo provedor abstrato, modelo de tokenização e tratamento de SCA das doações.

## Modelo de dados (`Api/src/modules/content`)

Os modelos ficam em `models/Registration.ts`; os mapeamentos de tabelas em `db/DatabaseTypes.ts`; um repositório por tabela em `repositories/`.

| Tabela | Significado | Campos principais |
|--------|-------------|-------------------|
| `registrations` | Uma inscrição (uma família/grupo para um evento) | eventId, personId, householdId, **status** (`pending` / `confirmed` / `waitlisted` / `cancelled`), totalAmount, amountPaid, couponId, waitlistNotifiedDate, registeredDate, cancelledDate |
| `registrationMembers` | Um participante em uma inscrição | registrationId, personId, firstName, lastName, **registrationTypeId** |
| `registrationTypes` | Tipos de participante por evento (por exemplo, Adulto / Criança) | eventId, name, description, **price**, **depositAmount** (anulável; cobrado por participante no checkout em vez do preço), **capacity**, minAgeYears, maxAgeYears, formId, sort, active |
| `registrationSelections` | Opções complementares nomeadas com preço (por exemplo, camiseta) | eventId, name, description, **price**, **capacity**, **maxQuantity** (limite por inscrição), sort, active |
| `registrationSelectionChoices` | Quantidade de uma opção escolhida por uma inscrição/membro | registrationId, registrationMemberId, selectionId, **quantity** |
| `registrationPayments` | O livro-razão de pagamentos: uma linha por movimentação de dinheiro em uma inscrição | registrationId, gatewayId, provider, transactionId, method, amount, currency, **kind** (`charge` online / `payment` registrado pela equipe offline / `refund`), **status** (`succeeded`, ou `pending` enquanto um reembolso pelo gateway está em andamento), personId |
| `registrationCoupons` | Códigos de desconto por evento | eventId, code, **discountType** (`percent` / `amount`), **value**, startDate, endDate, **minMembers**, **maxUses**, active |

As configurações de inscrição ficam na linha de `events`: `registrationEnabled`, `capacity`, `registrationOpenDate` / `registrationCloseDate`, `formId`, `waitlistEnabled`, **`allowSelfCancel`** (bit, padrão 1), **`allowPayLater`** (bit, padrão 0) e **`confirmationMessage`** (VARCHAR(2000) anulável, texto simples). As três últimas chegaram em novembro de 2026, junto com `registrationTypes.depositAmount` (decimal anulável) e um campo de texto livre `location` em eventos, sem relação com o restante.

Observações:

- **Não existe tabela de lista de espera.** As inscrições em lista de espera são linhas de `registrations` com `status = 'waitlisted'`; todo o ciclo de vida da lista de espera são transições de status nessa única tabela.
- **Sem contadores armazenados.** Os totais "vendidos" / "usados" (capacidade do evento, capacidade por tipo, capacidade por opção, usos de cupons) são calculados com subconsultas correlacionadas sobre linhas cujo status está em `('pending','confirmed')` (`RegistrationTypeRepo.loadActiveWithUsage`, `RegistrationRepo.countActiveForEvent` / `countActiveForCoupon`). Cancelar uma inscrição, portanto, libera a capacidade sem nenhuma contabilidade.
- Os preços são colunas decimais convertidas com `Number()` dentro do auxiliar de preços.
- **`amountPaid` é o líquido do livro-razão.** Cobranças e pagamentos offline somam a ele, reembolsos subtraem, e o saldo devido é sempre `totalAmount − amountPaid` (`RegistrationPaymentHelper.balanceDue`). Reembolsos nunca alteram o `status`.

## Superfície REST

Tudo fica em `/content/registrations` (`controllers/RegistrationController.ts`), protegido por `Permissions.registrations` (`view` / `edit`):

| Rota | Acesso | Finalidade |
|------|--------|------------|
| `POST /register` | anônimo | Envio completo: convidado, membro ou Adicionar participante pela equipe; preço no servidor, verificações de capacidade, cobrança opcional |
| `GET /types/event/:eventId`, `GET /selections/event/:eventId` | público | Tipos/opções com `used` / `remainingCapacity` derivados para o assistente |
| `POST /types`, `DELETE /types/:id` (o mesmo para `/selections`, `/coupons`) | `registrations.edit` | CRUD de configurações da equipe |
| `POST /coupons/validate` | público | Validação inline do código de desconto durante o assistente |
| `GET /coupons/event/:eventId` | equipe | Cupons com contagens de usos |
| `GET /event/:eventId` · `GET /event/:eventId/count` | equipe · público | Lista de inscritos; `{ count }`, o número de pessoas em inscrições ativas, para exibir a capacidade |
| `GET /event/:eventId/household` | autenticado | `{ personIds }`: quais membros do próprio domicílio do chamador já estão em uma inscrição ativa do evento (alimenta as marcas **Já inscrito** do assistente) |
| `POST /event/:eventId/balance-reminders` | `registrations.edit` | Envia e-mail a todo inscrito ativo que deve dinheiro; retorna `{ sent }` |
| `GET /person/:personId` · `GET /:id` · `GET /payments/:registrationId` | autenticado | Minhas inscrições, detalhe, histórico de pagamentos |
| `PUT /:id` | dono/equipe | Edição pós-envio — substitui os membros e as escolhas de opções com novas verificações atômicas de capacidade (409 `status: "full"` quando a edição acrescenta pessoas além da capacidade do evento), recalcula `totalAmount`; nunca cobra nem reembolsa automaticamente. Um corpo somente com `formSubmissionId` ou `notes` não recalcula o preço (usado por **Responder perguntas**) |
| `POST /:id/pay` | dono/equipe | "Concluir pagamento": cobra `totalAmount − amountPaid` (409 enquanto `waitlisted`), confirma uma inscrição `pending` assim que paga integralmente |
| `POST /:id/payments` | `registrations.edit` | Registra um pagamento offline (`cash` / `check` / `other`) |
| `POST /:id/refunds` | `registrations.edit` | Registra um reembolso offline (sem chamada ao gateway) |
| `POST /payments/:paymentId/refund` | `registrations.edit` | Reembolso total ou parcial de uma cobrança online pelo gateway |
| `POST /:id/promote` | equipe | Promoção manual da lista de espera |
| `POST /:id/cancel` | dono/equipe | Cancelar; o dono recebe 403 quando `allowSelfCancel` do evento está desativada; dispara a promoção automática da lista de espera |
| `POST /:id/restore` | `registrations.edit` | Restaura uma inscrição cancelada, com novas verificações de capacidade, tipo, cupom e duplicidade |
| `DELETE /:id` | `registrations.edit` | Exclusão definitiva; 409 `registration-has-payments` quando existe qualquer linha no livro-razão; dispara a promoção automática da lista de espera |

**Participantes duplicados são bloqueados no servidor.** `register` (para envios que não são de convidados), `PUT /:id` e `restore` chamam `RegistrationRepo.loadRegisteredPersonIds` para o inscrito e para cada `personId` de membro vinculado, e recusam com 409 `already-registered` (e os `personIds` envolvidos) se algum deles já estiver em outra inscrição ativa do evento. Isso também vale para Adicionar participante pela equipe. Cada inscrição criada emite um webhook `registration.created` pelo `WebhookDispatcher`, e cada cancelamento real emite `registration.cancelled` (veja [Cancelamento, restauração e exclusão](#cancellation-restore-and-delete)).

## Preço e cupons de desconto

`helpers/RegistrationPricingHelper.ts` é a única autoridade de cálculo monetário:

- `computeTotal()` soma o preço do tipo de cada membro mais o `preço × quantidade` de cada escolha de opção.
- `validateCoupon()` aplica a flag de ativo, a janela de datas (`startDate`/`endDate`), `minMembers` em relação ao tamanho do grupo enviado e `maxUses` em relação ao número de resgates derivado do status.
- `applyDiscount()` — `percent` subtrai `total × value/100`; `amount` subtrai `value`; ambos param em zero.
- `computeDueNow()` — o que o checkout cobra hoje: a mesma soma de `computeTotal()`, mas com o preço de cada tipo substituído pelo seu sinal (`depositFor()` devolve o sinal somente quando ele é maior que zero e menor que o preço), opções a preço cheio, limitado ao total com desconto. `isValidDeposit()` sustenta `POST /types`, que recusa com 400 um sinal igual ou menor que zero, ou maior que o preço.

O assistente chama `POST /coupons/validate` para o retorno inline, mas `register` revalida e reaplica o cupom no servidor — o total exibido ao cliente é apenas indicativo.

## O idioma atômico de capacidade

Toda inserção limitada por capacidade torna a verificação de capacidade parte do próprio `INSERT`. A capacidade do evento conta pessoas: cada linha de participante, mais o inscrito quando nenhuma linha pode ser ele (`helpers/registrationPeople.ts`, com a mesma regra em SQL em `RegistrationRepo`). As linhas de participantes são salvas na mesma `withChurchTransaction` da inscrição, porque elas formam a contagem contra a qual a próxima inscrição será verificada. No nível do evento (`RegistrationRepo.atomicInsertWithCapacityCheck`):

```sql
INSERT INTO registrations (id, churchId, eventId, ...)
  SELECT ?, ?, ?, ...
  FROM dual
  WHERE (…people on the event's pending and confirmed registrations…) + ? <= ?  -- party size, capacity
```

Zero linhas afetadas significa que o grupo inteiro não cabe. Um evento que já está acima da capacidade mantém todos que estão nele e não admite ninguém novo até a contagem cair. O mesmo idioma protege as inserções por tipo (`RegistrationMemberRepo.atomicInsertWithTypeCapacity`, contando membros unidos a inscrições ativas) e as quantidades por opção (`RegistrationSelectionChoiceRepo.atomicInsertWithCapacityCheck`, usando `COALESCE(SUM(quantity),0) + ? <= capacity`). Quando alguma inserção de membro ou de opção falha no meio da inscrição, o controller desfaz a inscrição parcial com `deleteCascade()` e informa qual tipo ou opção esgotou.

## Fluxo de pagamento {#payment-flow}

`processRegistrationCharge` no controller é o único lugar em que as inscrições tocam no dinheiro, e ele é um cliente enxuto da pilha de doações:

```
RegistrationController ─▶ RepoManager.getRepos("giving").gateway
                       ─▶ GatewayService.getGatewayForChurch(churchId, …)
                       ─▶ GatewayService.processCharge(gateway, chargeData)
                             └▶ IGatewayProvider.processCharge  (Stripe / PayPal / Kingdom Funding)
```

A tokenização acontece no navegador exatamente como nas doações (veja [Doações](./giving.md)) — o assistente reutiliza o registro de provedores de pagamento do apphelper, de modo que membros conectados podem pagar com cartões salvos e convidados tokenizam um novo cartão. O controller espelha as particularidades dos provedores do `DonateController` (ids de método de pagamento `pm-{id}` do Kingdom Funding, respostas SCA `requires_action` do Stripe devolvidas ao cliente sem registrar um pagamento). Uma cobrança bem-sucedida grava uma linha em `registrationPayments` (tipo `charge`), incrementa `amountPaid` e confirma a inscrição. Reembolsos são tratados na seção Pagamentos offline e reembolsos, abaixo; uma inscrição paga cancelada mantém suas linhas de pagamento.

**Cada pagamento é creditado uma vez.** A cobrança é marcada com o id da inscrição e seu tipo (`signup` ou `balance`) e enviada com uma chave de idempotência. `RegistrationCreditHelper.credit` então reivindica uma linha do livro-razão por `transactionId`, de modo que o primeiro a chegar, a resposta do checkout ou o webhook do gateway, credita a inscrição e o outro não faz nada. É assim também que um pagamento que precisou de 3-D Secure, ou cujo navegador foi fechado cedo demais, ainda conclui a inscrição. Uma reivindicação inacabada por 2 minutos pode ser assumida por outro processo.

`pay` mantém uma reserva enquanto cobra: uma segunda tentativa recebe um 409 ("Outro pagamento desta inscrição está em andamento"), e um pagamento já usado em outro lugar também é recusado com 409. A moeda sempre vem do gateway da igreja, nunca da requisição.

Os dois pontos de entrada passam pelo mesmo caminho de código: `register` (pagamento na inscrição) e `pay` (pagamento do saldo / conclusão da lista de espera). No cadastro, `register` cobra `computeDueNow()`, e não o total; assim, uma inscrição com tipos de sinal é confirmada com saldo ainda devido, e `pay` cobra depois o que restar.

`register` pula a cobrança em três casos e salva a inscrição como `pending` com `amountPaid = 0`, deixando o total inteiro como saldo devedor:

- **Adicionar participante pela equipe.** O corpo traz um `personId` que não é o do chamador, sem `guestInfo`, e o chamador tem `registrations.edit` naquela igreja. A pessoa precisa existir (404 caso contrário), o filtro de membros do domicílio é ignorado e nenhum cartão é cobrado.
- **Sem gateway.** A igreja não tem gateway de doações (`hasGateway` verifica `gateway.loadAll`). A etapa de pagamento do B1App mostra **Inscrever e pagar depois** no lugar do formulário de cartão.
- **Pagar depois.** O corpo envia `payLater: true` e a opção `allowPayLater` do evento está ativa. Com gateway e `allowPayLater` desativada, `payLater` é recusado com 400. O B1App mostra o botão **Inscrever e pagar depois** ao lado do formulário de cartão somente quando `allowPayLater` está ativa.

As cobranças com falha são contadas em `AnonymousRateLimiter` (15 por hora, por login para membros da igreja e por endereço IP para convidados). Passado o limite, `register` desfaz a nova inscrição e retorna 429, e `/:id/pay` retorna 429 para qualquer pessoa sem `registrations.edit`. Quem chama conectado a outra igreja conta como convidado, e somente um método de pagamento que quem chama possui ou acabou de informar pode ser cobrado.

Inscrições de convidados (sem `au.id`, ou conectados a outra igreja) com preço precisam trazer um `captchaPass` de `POST /giving/donate/captcha-verify`. O `CaptchaPass.verify` (agora em `shared/helpers`) roda logo antes da cobrança, de modo que inscrições na lista de espera e gratuitas não são afetadas. Quando `CAPTCHA_ENFORCE=true` e o passe está ausente ou é inválido, a nova inscrição é desfeita com `deleteCascade()` e a chamada retorna 403. O `RegistrationPaymentForm` do B1App mostra a caixa do reCAPTCHA para convidados e envia o passe junto com o salvamento do cartão e com a inscrição.

## Pagamentos offline e reembolsos {#offline-payments-and-refunds}

A movimentação de dinheiro da equipe fora do checkout passa por três rotas `registrations.edit`. `RegistrationPaymentHelper` concentra a matemática, para que o controller e o `registrationCommerce.ts` do B1Admin concordem sobre o que é permitido.

- **Pagamento offline** (`POST /:id/payments`, corpo `{ amount, method, checkNumber? }`). `method` é `cash`, `check` ou `other`; o número do cheque é guardado em `transactionId`. O valor precisa ser positivo, ter no máximo duas casas decimais e não exceder o saldo devido (o excedente nunca é registrado). Recusado para inscrições `cancelled` e `waitlisted`. Grava uma linha `kind: "payment"` e aplica `statusAfterPayment()`, de modo que `pending` passa a `confirmed` quando paga integralmente.
- **Reembolso offline** (`POST /:id/refunds`). Mesmo corpo; limitado a `amountPaid`; grava uma linha `kind: "refund"` sem chamada ao gateway.
- **Reembolso pelo gateway** (`POST /payments/:paymentId/refund`, corpo `{ amount }`). Somente para uma cobrança online (`isGatewayPayment`: não é reembolso, tem `provider` e `transactionId`, e foi bem-sucedida). O valor é limitado por `refundableForPayment()`: a cobrança menos os reembolsos anteriores com o mesmo `transactionId`, e nunca mais que o `amountPaid` líquido. O controller encontra o gateway da igreja para aquele provedor que `GatewayService.supportsRefund()`, reserva uma linha de reembolso `pending` de forma atômica (`reservePendingRefund`, que também bloqueia um segundo reembolso em andamento por 15 minutos) e então chama o mesmo caminho `GatewayService.refundDonation` que as doações usam, com o valor e uma chave de idempotência `registration-refund-{rowId}`. Em caso de falha, a linha reservada é excluída e nada é registrado; em caso de sucesso, a linha é marcada como `succeeded` e o `amountPaid` é reduzido com uma tentativa de comparação e troca (`updatePaidIfUnchanged`).

Todas as três rejeitam uma linha idêntica reenviada em até 60 segundos como envio duplicado (409), atualizam `amountPaid` com comparação e troca, e devolvem a inscrição com os pagamentos atualizados. Reembolsos nunca alteram o `status`. O handler `charge.refunded` do webhook de doações nunca grava em `registrationPayments`, então um reembolso de inscrição não pode ser registrado duas vezes.

## E-mails e lembretes de saldo {#emails-and-balance-reminders}

`RegistrationHelper` envia todos os e-mails de inscrição por meio do `TransactionalEmailHelper`:

- **Confirmação** (`sendConfirmationEmail`) ao se inscrever, inclusive inscrições na lista de espera. Quando o evento tem uma `confirmationMessage`, `confirmationMessageHtml()` acrescenta essa mensagem com escape de HTML e quebras de linha convertidas em `<br>`, exceto para inscrições `waitlisted`. A mensagem fica de fora das respostas públicas anônimas do evento.
- **Lembrete de saldo** (`sendBalanceReminderEmail`) enviado por `POST /event/:eventId/balance-reminders`. Os destinatários são inscrições `pending` ou `confirmed` com `personId` e saldo positivo; o e-mail da pessoa é carregado pelo gateway de membership, e as pessoas sem e-mail são ignoradas. O e-mail lista total, pago e saldo na moeda da igreja e leva a Minhas inscrições (`/mobile/registrations` no site B1 da igreja). Nada registra que um lembrete foi enviado; a resposta é `{ sent }`.
- **Cancelamento** (`sendCancellationEmail`) ao cancelar, e **disponibilidade na lista de espera** na promoção (abaixo).

## Cancelamento, restauração e exclusão {#cancellation-restore-and-delete}

- **Cancelar** (`POST /:id/cancel`). O inscrito ou a equipe com `registrations.edit`; um inscrito é recusado com 403 quando `allowSelfCancel` do evento é `false`. Linhas já canceladas retornam 400, então a transição acontece uma única vez: o status vira `cancelled`, `cancelledDate` é definido, `registration.cancelled` é emitido por `WebhookDispatcher` com a mesma forma de `registration.created` (também exposto como o gatilho de fluxo de trabalho "Event · Registration Cancelled" em `EventTriggerHelper`), o e-mail de cancelamento é enviado e as inscrições em lista de espera são promovidas para as vagas liberadas. As linhas de pagamento são mantidas.
- **Restaurar** (`POST /:id/restore`, `registrations.edit`). Somente a partir de `cancelled`. Verifica, nesta ordem: ninguém na inscrição está em outra inscrição ativa (409 `already-registered`); capacidade do evento via `RegistrationRepo.restoreWithCapacityCheck`, uma atualização atômica no mesmo estilo do idioma de inserção (409 `event-full`); depois a capacidade por tipo e o `maxUses` do cupom, desfazendo a restauração com 409 `type-full` ou `coupon-max-uses` se algum estiver excedido. O status restaurado é `pending` quando há saldo devido e `confirmed` caso contrário, e `cancelledDate` é limpo. A restauração não promove nem envia e-mail.
- **Excluir** (`DELETE /:id`, `registrations.edit`). Recusado com 409 `registration-has-payments` quando a inscrição tem qualquer linha em `registrationPayments`, para que o livro-razão nunca seja apagado; a equipe cancela em vez disso. Caso contrário, `deleteCascade()` e promoção da lista de espera.

## Ciclo de vida da lista de espera

Quando o evento não tem espaço para o grupo inteiro e a flag `waitlistEnabled` do evento está ativa, `register` salva o grupo como `waitlisted` (pulando as verificações de capacidade) e envia o e-mail de confirmação normal, marcado como vaga na lista de espera. A promoção acontece em `cancel`, `delete`, em uma edição que remove pessoas e no endpoint de equipe `promote`, todos convergindo para `RegistrationRepo.promoteFromWaitlist`, que escolhe a inscrição que está esperando há mais tempo e que cabe, e a muda de forma atômica. Cancelamentos, exclusões e edições que removem pessoas continuam promovendo até que tantas pessoas tenham entrado quanto saíram:

```sql
UPDATE registrations SET status='pending', waitlistNotifiedDate=NOW()
  WHERE id=? AND status='waitlisted'
    AND (…people on active registrations, plus this one…) <= ?
```

A proteção `status='waitlisted'` impede que promoções concorrentes promovam a mesma linha duas vezes, e a subconsulta de capacidade impede que uma promoção venda mais do que a capacidade. As linhas promovidas ficam em `pending` — não em `confirmed` — porque um saldo ainda pode ser devido; `RegistrationHelper.sendWaitlistAvailabilityEmail` avisa o inscrito de que a vaga abriu e, quando `totalAmount − amountPaid > 0`, leva à página `/mobile/registrations` do B1 da igreja (Minhas inscrições), montada a partir do `B1AppRoot` e do subdomínio da igreja. Pagar (ou não ter saldo) confirma a inscrição.

:::info
Um aumento de capacidade não promove ninguém automaticamente — a equipe usa a ação Promover da lista de inscritos depois de aumentar a capacidade. Cancelamentos e exclusões promovem automaticamente.
:::

## Superfícies do cliente

- **Assistente do B1App** — um único hook compartilhado, `B1App/src/components/registration/useEventRegistration.ts`, comanda tanto o componente do site (`components/registration/EventRegister.tsx`) quanto a tela do portal móvel (`app/[sdSlug]/mobile/components/screens/EventRegisterPage.tsx`) pelas etapas `info → members → selections → questions → payment → confirm` (as etapas do meio aparecem somente quando o evento tem opções, um formulário anexado ou um total maior que zero). Para um usuário conectado, o hook chama `GET /event/:eventId/household` e marca os membros do domicílio já inscritos (eles não podem ser marcados, e a etapa de informações não avança se o próprio usuário já estiver inscrito). Marcar um membro do domicílio pré-seleciona o primeiro tipo cuja faixa `minAgeYears`/`maxAgeYears` combina com a data de nascimento; tipos sem faixa nunca são selecionados automaticamente. As etapas de informações/membros mostram seletores por tipo de participante com estados de capacidade restante e esgotado ao vivo. O hook também calcula `dueNow` com a mesma regra de sinal do servidor. O pagamento (`RegistrationPaymentForm.tsx`) mostra o resumo do pedido, **Devido hoje** / **Saldo a pagar depois** quando `dueNow` é menor que o total, a entrada de código de desconto e, para membros conectados, os métodos de pagamento salvos pelo registro de provedores do apphelper, com convidados tokenizando um novo cartão; o cartão é cobrado em `dueNow`. Quando a opção `allowPayLater` do evento está ativa, um botão **Inscrever e pagar depois** envia com `payLater: true`. A tela **Inscrições** do mobile (`screens/RegistrationsPage.tsx`) é Minhas inscrições: situação, saldo devido, Concluir pagamento (`POST /:id/pay`), Editar (`PUT /:id` — contato, tipos de membro, quantidades de opções), **Responder perguntas** (exibida quando o evento tem um `formId` e a inscrição não tem `formSubmissionId`; salva o envio e depois o vincula com um `PUT` que carrega somente `formSubmissionId`) e Cancelar (oculto quando `allowSelfCancel` do evento é `false`).
- **Configurações no B1Admin** — `B1Admin/src/registrations/components/RegistrationSettingsEdit.tsx` concentra as chaves do evento (Ativar lista de espera, `allowSelfCancel`, `allowPayLater`) e a Mensagem de confirmação, além de acordeões para Tipos de participante (com Sinal e Idade mín./máx.), Opções e Códigos de desconto (`RegistrationTypesEdit.tsx` / `RegistrationSelectionsEdit.tsx` / `RegistrationCouponsEdit.tsx`), todos com CRUD nas rotas `/types`, `/selections`, `/coupons`. `CopyRegistrationSetupDialog.tsx` copia a capacidade, a flag de lista de espera, as tags e o formulário de outro evento com inscrições para este, e também cria como novas linhas os tipos, as opções e os cupons dele, pulando qualquer um cujo nome (ou código) já exista aqui; ele roda inteiramente no cliente, sobre as rotas existentes.
- **Lista de inscritos no B1Admin** — `B1Admin/src/registrations/RegistrationDetailsPage.tsx`: coluna de Tipo por participante, coluna Pago/Total com selo de saldo, contadores por tipo, filtros por status, tipo, saldo devido e sem resposta feitos no cliente, ações de linha Cancelar / Restaurar / Excluir / Promover, **Enviar lembrete de saldo** e exportação em CSV das linhas filtradas, incluindo tipos de participante, opções, pago/total/saldo e respostas às perguntas. `RegistrationDetailDialog.tsx` mostra o livro-razão de `GET /:id`, edita membros e quantidades de opções por `PUT /:id`, e abre `RegistrationPaymentDialog.tsx` para **Registrar pagamento**, **Registrar reembolso** e **Reembolsar** por cobrança (gateway), controlados no cliente por `Registrations Edit` para corresponder ao servidor. `RegistrationsPage.tsx` divide a lista de eventos em Próximos e Anteriores no cliente (um evento recorrente continua como próximo enquanto sua RRULE tiver uma data futura).

Consultas entre módulos (localizar ou criar a pessoa convidada, carregar a igreja para os e-mails) passam por `getMembershipModuleGateway()` — o módulo de conteúdo nunca lê as tabelas de membership diretamente.

## Páginas relacionadas

- [Doações](./giving.md) — a abstração de gateway, o registro de provedores e o modelo de tokenização que esta funcionalidade reutiliza
- [Endpoints de Content](../api/endpoints/content.md) — a superfície REST do módulo de conteúdo
- [Webhooks](../api/webhooks.md) — os eventos `registration.created` e `registration.cancelled`
- [Estrutura do módulo](../api/module-structure.md) — como o módulo de conteúdo é organizado no servidor

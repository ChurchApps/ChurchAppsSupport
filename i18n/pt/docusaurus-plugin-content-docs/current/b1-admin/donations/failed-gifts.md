---
title: "Doações recorrentes que falharam"
description: "Encontre as doações recorrentes que o gateway de pagamento não conseguiu cobrar no B1 Admin, tente novamente, acompanhe os e-mails de lembrete que os doadores recebem e limpe os eventos de falha do gateway."
---

# Doações recorrentes que falharam

<div class="article-intro">

Quando a doação programada de um doador não pode ser cobrada -- um cartão vencido, um pagamento recusado, uma conta sem saldo --, o B1 registra a doação como uma doação que falhou, em vez de descartá-la silenciosamente. A página **Doações que falharam** reúne essas doações em um só lugar, para que você possa tentar a cobrança novamente ou acompanhar o doador, e o B1 envia e-mails ao doador em seu nome enquanto a doação não for paga.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Ver Doações** para abrir **Doações que falharam**, e **Editar Doações** para usar **Tentar novamente**
- As cobranças com falha são informadas pelos webhooks do Stripe. Se a sua igreja conectou o Stripe antes deste recurso existir, abra **Configurações**, clique em editar em **Doações** e clique em **Salvar** uma vez para atualizar o webhook (veja [Configuração de doações online](online-giving-setup.md#failed-recurring-gifts))

</div>

## Como uma doação chega aqui

Cada vez que o Stripe tenta cobrar uma doação recorrente e o pagamento falha, ele informa o B1, e o B1 salva uma doação com a situação **Falhou** para essa tentativa. As doações que falharam ficam fora dos totais de lotes, do painel de Resumo, dos totais de fundos, do progresso de campanhas e dos recibos de doação, para que os seus relatórios contem apenas o dinheiro que chegou. Somente o Stripe informa ao B1 as cobranças recorrentes com falha; doações avulsas recusadas no checkout nunca se tornam um registro.

## A página Doações que falharam

Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu), expanda **Doações** e clique em **Doações que falharam** (ou acesse **/donations/failed**). A página se chama **Doações recorrentes que falharam**, e o subtítulo resume a lista: "3 falharam · US$ 275 em risco". O valor é convertido para a moeda da sua igreja se as doações tiverem sido feitas em outra moeda.

Cada linha mostra:

- **Pessoa** -- o doador, vinculado ao registro dele se você puder ver pessoas, ou **Anônimo**
- **Valor** -- na moeda em que a doação foi tentada
- **Data** -- a data da tentativa que falhou
- **Mensagem do gateway** -- o motivo informado pelo gateway, como a mensagem de recusa do emissor do cartão. Mensagens longas são encurtadas; passe o cursor para ler o texto completo
- **Tentar novamente** -- um botão para pessoas com **Editar Doações**, exibido quando o seu gateway consegue tentar de novo (Stripe)

Quando não há nada pendente, a página diz "Nenhuma doação recorrente falhou."

## Tentando a cobrança novamente

Quando o doador tiver resolvido o problema -- atualizou o cartão no B1.church, ou você adicionou um novo método de pagamento para ele (veja [Gerenciando os métodos de pagamento de um doador](person-giving.md#managing-a-donors-payment-methods)) --, clique em **Tentar novamente** na linha. O B1 pede ao Stripe que cobre novamente a fatura em aberto.

- Se a cobrança for aprovada, a situação da doação muda para **Concluída**, ela sai desta lista e passa a contar nos totais e recibos como qualquer outra doação.
- Se a cobrança for recusada novamente, a linha permanece e uma mensagem aparece no topo da página: "A nova tentativa foi recusada. Peça ao doador para atualizar o método de pagamento." (ou o próprio erro do gateway).

Somente doações cuja situação ainda seja **Falhou** podem ser tentadas novamente, e somente por meio de um gateway que suporte isso. Você não pode alterar o valor ou o método de pagamento nesta página; a própria doação recorrente do doador é editada no registro dele, em **Recorrente**.

## O que o doador recebe {#what-the-donor-receives}

O B1 envia automaticamente um e-mail ao doador, usando o endereço de e-mail do registro dele, então normalmente você não precisa cobrar a primeira falha:

| Quando | E-mail |
|------|-------|
| No dia em que a cobrança falha | "Não conseguimos processar a sua doação recorrente" |
| 3 dias depois, se ainda não for paga | "Sua doação recorrente ainda não foi concluída" |
| 7 dias depois, se ainda não for paga | "Último lembrete sobre a sua doação recorrente" |

Cada e-mail tem o assunto "Sua doação recorrente precisa de atenção", informa o valor e a data da tentativa, diz que o banco ou o emissor do cartão recusou o pagamento e tem um link **Atualizar seu método de pagamento** que abre a página **Doações** do doador no seu site B1.church. Cada lembrete é enviado apenas uma vez por doação que falhou. Doadores sem endereço de e-mail cadastrado não recebem nada, então verifique a **Mensagem do gateway** e entre em contato de outra forma.

Se o Stripe desistir após as próprias novas tentativas e cancelar a doação recorrente, o doador recebe mais um e-mail, "Sua doação recorrente foi cancelada", explicando que não haverá novas cobranças e convidando-o a configurar a doação novamente. Uma doação recorrente que você ou o doador cancelarem de propósito não envia e-mail.

:::tip
O [gatilho de fluxo de trabalho](../serving/workflows.md#triggers) **Doação recorrente · Criada** pode incluir um doador em um quadro de acompanhamento quando ele configura uma nova programação, o que é um bom lugar para confirmar que uma doação cancelada após falhas repetidas foi substituída.
:::

## Eventos de falha do gateway na página de Lotes {#failed-gateway-events-on-the-batches-page}

Separadamente das doações que falharam, o B1 mantém um registro dos eventos de problema informados pelo seu gateway de pagamento. Quando há algum, um botão **Eventos com falha (2)** aparece no topo de **Doações > Lotes**; o número conta os eventos ainda não marcados como resolvidos. Clique nele para mostrar ou ocultar o painel **Doações com falha** abaixo da lista de lotes.

Cada evento mostra o tipo e a data do evento, a **Pessoa** a que ele se refere (vinculada se você puder ver pessoas), o nome do **Evento** (vinculado ao evento no painel do seu gateway, quando o provedor oferece suporte) e a **Mensagem** do gateway. Depois de tratar um evento, clique em **Marcar como resolvido**; a entrada passa de vermelho para texto normal e sai da contagem. Clique em **Marcar como não resolvido** para reabri-lo. Salvar essa alteração exige **Editar Doações**.

## Doações pendentes

As doações por débito bancário (ACH) levam alguns dias para ser compensadas. Enquanto o Stripe aguarda, a doação aparece no lote com um selo **Pendente** e o valor em laranja; ela já é contada no total do lote. Quando o pagamento é compensado, ela se torna **Concluída** sem nenhuma ação sua. Se o banco rejeitá-la, ela se torna uma doação que falhou e aparece nesta página.

## Artigos Relacionados

- [Configuração de doações online](online-giving-setup.md) -- conectando o Stripe e atualizando o webhook
- [Doações no registro de uma pessoa](person-giving.md) -- altere a doação recorrente ou os métodos de pagamento de um doador
- [Lotes de doações](batches.md) -- onde fica o painel **Eventos com falha**
- [Registrando doações](recording-donations.md#gift-statuses) -- o que **Pendente**, **Reembolsada** e **Falhou** significam em uma doação

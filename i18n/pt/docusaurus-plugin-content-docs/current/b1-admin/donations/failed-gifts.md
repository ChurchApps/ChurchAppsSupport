---
title: "Ofertas Não Pagas"
description: "Encontre no B1 Admin as ofertas recorrentes e as ofertas únicas feitas por conta bancária que o gateway de pagamento não conseguiu cobrar, tente novamente, acompanhe os e-mails de lembrete que os doadores recebem e limpe os eventos de gateway com falha."
---

# Ofertas Não Pagas

<div class="article-intro">

Quando a oferta programada de um doador não pode ser cobrada, ou uma oferta única feita por conta bancária é devolvida -- um cartão vencido, um pagamento recusado, uma conta sem saldo -- o B1 registra a oferta como não paga, em vez de simplesmente descartá-la. A página **Ofertas Não Pagas** reúne essas ofertas em um só lugar para que você possa tentar a cobrança novamente ou acompanhar o doador, e o B1 envia e-mails ao doador em seu nome enquanto a oferta estiver em aberto.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Ver Doações** para abrir **Ofertas Não Pagas**, e de **Editar Doações** para usar **Tentar novamente**
- As cobranças com falha são informadas pelo webhook do seu gateway (Stripe ou Kingdom Funding). Se a sua igreja conectou o Stripe antes deste recurso existir, acesse **Configurações**, clique em editar em **Ofertas** e clique em **Salvar** uma vez para atualizar o webhook. No Kingdom Funding, verifique se o webhook no painel de controle do Kingdom Funding envia transações com falha, além das bem-sucedidas (veja [Configuração de Ofertas Online](online-giving-setup.md#failed-recurring-gifts))

</div>

## Como uma Oferta Chega Aqui

Sempre que o Stripe ou o Kingdom Funding tenta cobrar uma oferta recorrente e o pagamento falha, ele informa o B1, e o B1 salva uma doação com o status **Falhou** para essa tentativa. As ofertas não pagas ficam fora dos totais de lotes, do painel de Resumo, dos totais de fundos, do progresso de campanhas e dos extratos de ofertas, de modo que seus relatórios contam apenas o dinheiro que efetivamente chegou. Somente o Stripe e o Kingdom Funding informam ao B1 as cobranças recorrentes com falha. Uma oferta única feita por conta bancária também aparece aqui se o banco a rejeitar após o checkout; ofertas únicas recusadas no checkout nunca viram registro. No Kingdom Funding, uma cobrança com falha só é registrada quando o B1 consegue identificar qual forma de pagamento salva do doador foi usada, pois sem um doador não há ninguém para receber o e-mail nem nada para tentar novamente.

## A Página de Ofertas Não Pagas

Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu), expanda **Doações** e clique em **Ofertas Não Pagas** (ou acesse **/donations/failed**). O subtítulo abaixo do título da página resume a lista: "3 não pagas · $275 em risco". O valor é convertido para a moeda da sua igreja caso as ofertas tenham sido feitas em outra moeda.

Cada linha mostra:

- **Pessoa** -- o doador, vinculado ao registro dele caso você possa ver pessoas, ou **Anônimo**
- **Valor** -- na moeda em que a oferta foi tentada
- **Data** -- a data da tentativa não paga
- **Mensagem do Gateway** -- o motivo informado pelo gateway, como a mensagem de recusa da operadora do cartão. Mensagens longas são encurtadas; passe o cursor para ler o texto completo
- **Tentar novamente** -- um botão para quem tem **Editar Doações**, exibido quando o gateway pode repetir a cobrança (Stripe ou Kingdom Funding)

Quando não há nada pendente, a página mostra "Nenhuma oferta não paga."

## Tentando Novamente uma Cobrança

Depois que o doador resolver o problema -- atualizou o cartão no B1.church, ou você adicionou uma nova forma de pagamento para ele (veja [Gerenciando as Formas de Pagamento de um Doador](person-giving.md#managing-a-donors-payment-methods)) -- clique em **Tentar novamente** na linha. No Stripe, o B1 pede ao Stripe que cobre novamente a fatura em aberto. No Kingdom Funding, o B1 cobra uma vez o cartão ou a conta bancária salvos do doador pelo valor da oferta.

- Se a cobrança for bem-sucedida, o status da oferta muda para **Concluída**, ela sai desta lista e passa a contar nos totais e extratos como qualquer outra oferta.
- Se a cobrança for recusada novamente, a linha permanece e uma mensagem aparece no topo da página: "A nova tentativa foi recusada. Peça ao doador para atualizar a forma de pagamento." (ou o próprio erro do gateway).

Somente ofertas cujo status ainda seja **Falhou** podem ser tentadas novamente, e somente por um gateway que suporte isso. Você não pode alterar o valor nem a forma de pagamento nesta página; a oferta recorrente do doador é editada no registro dele, em **Recorrente**.

## O Que o Doador Recebe {#what-the-donor-receives}

O B1 envia automaticamente um e-mail ao doador, usando o endereço de e-mail do registro dele, por isso normalmente você não precisa cobrar a primeira falha por conta própria:

| Quando | E-mail |
|------|-------|
| No dia em que a cobrança falha | "Não conseguimos processar sua oferta recorrente" |
| 3 dias depois, se ainda não paga | "Sua oferta recorrente ainda não foi concluída" |
| 7 dias depois, se ainda não paga | "Último lembrete sobre sua oferta recorrente" |

Cada e-mail tem o assunto "Sua Oferta Recorrente Precisa de Atenção", informa o valor e a data da tentativa, diz que o banco ou a operadora do cartão recusou o pagamento, e tem um link **Atualizar sua forma de pagamento** que abre a página de **Ofertas** do doador no seu site B1.church. Cada lembrete é enviado apenas uma vez por oferta não paga. Doadores sem endereço de e-mail cadastrado não recebem nada, por isso confira a **Mensagem do Gateway** e entre em contato de outra forma.

Se o Stripe desistir após as próprias tentativas e cancelar a oferta recorrente, o doador recebe mais um e-mail, "Sua Oferta Recorrente Foi Cancelada", explicando que nenhuma nova cobrança será feita e convidando-o a configurar a oferta novamente. Uma oferta recorrente que você ou o doador cancelarem de propósito não envia nenhum e-mail.

:::tip
Um [gatilho de fluxo de trabalho](../serving/workflows.md#triggers) de **Oferta recorrente · Criada** pode adicionar um doador a um quadro de acompanhamento quando ele configura uma nova programação, o que é um bom lugar para confirmar que uma oferta cancelada após repetidas falhas foi substituída.
:::

## Eventos de Gateway com Falha na Página de Lotes {#failed-gateway-events-on-the-batches-page}

Separadamente das ofertas não pagas, o B1 mantém um registro de eventos com problemas informados pelo seu gateway de pagamento. Quando existem, um botão **Eventos com falha (2)** aparece no topo de **Doações > Lotes**; o número conta os eventos ainda não marcados como resolvidos. Clique nele para mostrar ou ocultar o painel **Doações com falha** abaixo da lista de lotes.

Cada evento mostra o tipo e a data do evento, a **Pessoa** a que ele se refere (com link, quando você pode ver pessoas), o nome do **Evento** (com link para o evento no painel do gateway, quando o provedor oferece suporte) e a **Mensagem** do gateway. Depois de tratar um evento, clique em **Marcar como resolvido**; a entrada muda de vermelho para texto normal e sai da contagem. Clique em **Marcar como não resolvido** para reabri-lo. Salvar essa alteração exige **Editar Doações**.

## Ofertas Pendentes

Ofertas por transferência bancária (ACH) levam alguns dias para serem compensadas. Enquanto o Stripe aguarda, a oferta aparece no seu lote com um selo **Pendente** e o valor em laranja; ela já é contada no total do lote. Quando o pagamento é compensado, ela passa a **Concluída** sem nenhuma ação sua. Se o banco rejeitar a oferta, ela se torna uma oferta não paga e aparece nesta página.

## Artigos Relacionados

- [Configuração de Ofertas Online](online-giving-setup.md) -- conectar o Stripe ou o Kingdom Funding e configurar o webhook
- [Ofertas no Registro de uma Pessoa](person-giving.md) -- alterar a oferta recorrente ou as formas de pagamento de um doador
- [Lotes de Doações](batches.md) -- onde fica o painel **Eventos com falha**
- [Registrando Doações](recording-donations.md#gift-statuses) -- o que significam **Pendente**, **Estornada** e **Falhou** em uma oferta

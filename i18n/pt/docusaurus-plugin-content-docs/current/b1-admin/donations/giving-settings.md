---
title: "Referência das configurações de doações"
description: "Cada campo da seção Configurações > Doações do B1 Admin explicado: provedor de pagamento e chaves, a chave de taxa de transação, moeda, taxas de processamento, opções de recibo e privacidade das doações."
---

# Referência das configurações de doações

<div class="article-intro">

Toda a configuração de doações da sua igreja fica em uma seção de **Configurações**. Esta página percorre cada campo em **Configurações > Doações** e na seção relacionada **Privacidade das doações**, explica o que cada um faz e aponta para o artigo que o trata em detalhes. Use-a quando não tiver certeza do que uma configuração altera antes de mexer nela.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Editar configurações** em **Doações**. A seção **Doações** não aparece na página de Configurações sem ela
- Tenha as chaves de API do seu provedor em mãos se for conectar um gateway (veja [Configuração de doações online](online-giving-setup.md))

</div>

## Abrindo a seção

Abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu), clique em **Configurações** e clique em **Doações** na lista à esquerda (o botão **Formato do extrato** na página Extratos de doações também leva até aqui). A visão somente leitura mostra o seu provedor e a moeda, por exemplo "Stripe · USD". Clique em **Editar** para alterar qualquer coisa. Todos os campos abaixo são salvos juntos quando você clica em **Salvar**, e **Cancelar** descarta as alterações.

## E-mail quando as configurações de doação forem alteradas {#change-alerts}

Quando uma alteração pode afetar para onde suas doações vão, o B1 envia um e-mail para todas as pessoas que podem editar as configurações da sua igreja. O e-mail, "As configurações de doação online foram alteradas", informa quem fez a alteração e o que foi alterado: doação configurada ou removida, um novo provedor, novas chaves de conta, um modo diferente ou outras configurações do provedor. Ele nunca inclui as chaves. Alterar apenas taxas ou a moeda, ou salvar sem alterações, não envia nada.

Se você receber este e-mail e não esperava por ele, verifique a seção **Doações** e pergunte à pessoa citada nela.

## Gateway de pagamento

### Provedor

Qual empresa processa as suas doações online: **Nenhum**, **Stripe**, **Kingdom Funding**, **Paystack** ou **PawaPay** (dinheiro móvel). **PayPal** só aparece se a sua igreja já estava conectada a ele; não é oferecido para novas configurações. Ao escolher um provedor, aparece a frase de configuração desse provedor, com um link para o painel dele e os campos de chave abaixo.

Escolha **Nenhum** para desativar as doações online. O B1 remove o gateway armazenado (inclusive as chaves), e a página pública de doações deixa de aceitar contribuições. As doações já registradas não são afetadas, e você ainda pode escolher uma **Moeda** para as doações que digitar manualmente.

### Campos de chave

Os campos dependem do provedor:

| Provedor | Campos |
|----------|--------|
| Stripe | **Chave pública**, **Chave secreta** |
| Kingdom Funding | **Chave de tokenização**, **Chave de origem**, **Chave de webhook** |
| Paystack | **Chave pública**, **Chave secreta** |
| PawaPay | **Modo** (**Ao vivo** ou **Teste (sandbox)**), **API Token** |
| PayPal (igrejas existentes) | **Client ID**, **Client Secret** |

Os campos secretos nunca são mostrados novamente depois de salvos; aparecem como `********`. Deixe um campo secreto em branco para manter o valor salvo, ou cole uma nova chave para substituí-lo. Na primeira vez que você escolhe um provedor, e sempre que troca de um provedor para outro, a chave secreta é obrigatória, e o B1 não salva com a mensagem "Informe a chave secreta/privada deste provedor antes de salvar."

Para Kingdom Funding, Paystack e PawaPay, uma **URL de webhook** aparece abaixo da frase do provedor, com um botão de copiar; cole-a no painel do seu provedor para que o B1 seja informado sobre doações concluídas e recorrentes. Se a **Chave de Webhook** do Kingdom Funding estiver faltando, um aviso informa que as atualizações de pagamento estão sendo rejeitadas: informe a chave e salve, depois use **Importar ofertas faltantes** para trazer tudo o que o B1 não foi informado. O Stripe não exige etapa manual de webhook: o B1 registra o próprio webhook no Stripe quando você salva, e é por isso que salvar de novo atualiza os eventos que o Stripe envia (veja [Ofertas Não Pagas](failed-gifts.md)).

### Chave de taxa de transação {#transaction-fee-switch}

A chave **Taxa de transação** (o ícone de ajuda diz "Força automaticamente os usuários a cobrir as taxas de transação") controla se cobrir a taxa de processamento é escolha do doador ou obrigatório:

- **Desativada** (o padrão) -- o formulário de doação mostra uma caixa de seleção: "Quero generosamente acrescentar ... para cobrir as taxas de transação, para que vocês fiquem com 100% da minha doação." O doador decide.
- **Ativada** -- a taxa é sempre acrescentada. O formulário mostra "Taxas de transação de ... são aplicadas.", sem caixa de seleção, e o **Valor total da doação** inclui a taxa.

Em ambos os casos, a taxa é calculada a partir das alíquotas em [Taxas e extratos](#fees-and-statements), a doação é registrada pelo valor do fundo que o doador escolheu, e o valor extra aparece como **Taxa de transação** no e-mail de agradecimento do doador. O próprio B1 não cobra nenhuma parte.

### Moeda

A moeda em que a sua igreja recebe e registra as doações. Com um provedor escolhido, a lista traz as moedas que esse provedor suporta, e uma nota lembra você de ativar a mesma moeda no painel do provedor. Com **Nenhum**, todas as moedas aparecem com a nota "A moeda em que a sua igreja registra as doações." Veja [Escolhendo a sua moeda](online-giving-setup.md#choosing-your-currency) e [Suporte a várias moedas](multi-currency.md).

## Taxas e extratos {#fees-and-statements}

### Alíquotas de taxa de processamento {#processing-fee-rates}

Essas alíquotas são usadas para calcular a taxa mostrada aos doadores (e às inscrições pagas em eventos). Os campos mostrados dependem do provedor:

| Provedor | Campos | Valores iniciais |
|----------|--------|------------------|
| Stripe | **Taxa fixa [ Cartão de crédito ]**, **Taxa de transação [ Cartão de crédito ]** (percentual) | A alíquota padrão do Stripe para a sua moeda, por exemplo 0,30 e 2,9 em USD |
| Stripe, somente USD | **Taxa fixa [ ACH ]** (percentual), **Limite máximo [ ACH ]** (valor) | 0,8 e 5 |
| PayPal | **Taxa fixa [ PayPal ]**, **Taxa de transação [ PayPal ]** | 0,30 e 2,9 |
| Kingdom Funding | **Taxa fixa [ Kingdom Funding ]**, **Taxa de transação [ Kingdom Funding ]** | 0,30 e 2,9 |
| PawaPay | **Taxa fixa [ Mobile Money ]**, **Taxa de transação [ Mobile Money ]** | Vazio (nenhuma taxa é oferecida até você informar as suas tarifas) |
| Kingdom Funding, ofertas bancárias | **Taxa Fixa [ Kingdom Funding ACH ]**, **Taxa de Transação [ Kingdom Funding ACH ]** | Vazio (ofertas bancárias usam as taxas de cartão do Kingdom Funding) |

O cálculo da taxa do cartão é feito para que a sua igreja receba a oferta inteira depois que o processador retira a parte dele: `(gift + flat rate) / (1 − percent) − gift`. Para uma oferta de cartão de 100,00 com 0,30 e 2,9%, o doador é cobrado 3,30. A taxa de ACH do Stripe é calculada da mesma forma a partir do percentual de ACH (sem valor fixo) e depois limitada ao **Limite máximo**: uma oferta bancária de 100,00 com 0,8% é cobrada 0,81. Se você negociou alíquotas com o seu provedor, informe-as aqui para que o valor pedido aos doadores corresponda ao que você paga. Deixar um campo em branco restaura o padrão.

### Taxas de ACH (conta bancária) do Kingdom Funding {#kingdom-funding-ach-fees}

Com o Kingdom Funding, ofertas de cartão usam **Taxa Fixa [ Kingdom Funding ]** e **Taxa de Transação [ Kingdom Funding ]**, e ofertas de conta bancária (ACH) usam **Taxa Fixa [ Kingdom Funding ACH ]** e **Taxa de Transação [ Kingdom Funding ACH ]**. O texto de ajuda sob os campos resume: "Deixe os campos de ACH vazios para cobrar a taxa do cartão, ou informe 0 para não cobrar taxa."

- **Vazio** (o padrão) -- aquela parte da taxa bancária usa o valor do cartão, exibido em cinza no campo vazio. Cada campo de ACH usa o seu próprio valor de reserva, então você pode definir apenas o percentual e manter a taxa fixa do cartão.
- **0** -- nenhuma taxa para aquela parte. Informe 0 nos dois campos de ACH para não cobrar taxa nenhuma das ofertas bancárias.
- **Qualquer outro valor** -- usado nas ofertas bancárias no lugar do valor do cartão.

A taxa bancária usa a mesma fórmula da taxa do cartão, para que a igreja receba a oferta inteira. Por exemplo, com **Taxa de Transação [ Kingdom Funding ACH ]** em 3 e **Taxa Fixa [ Kingdom Funding ACH ]** em 0, uma oferta bancária de 100,00 é cobrada em 3,09. No formulário de ofertas, a taxa acompanha a escolha **Cartão** / **Conta bancária (ACH)** do doador e é recalculada quando ele troca a opção.

:::info
Alterar a **Moeda** preenche de novo os campos de taxa de cartão com as alíquotas padrão do provedor para essa moeda, mas somente se você nunca salvou valores próprios. As alíquotas que você salvou são mantidas.
:::

### Campos de extrato {#statement-fields}

O restante da seção controla os extratos de doações impressos e o que os membros veem do próprio histórico:

- **Formato do extrato** -- **Padrão**, **Canadá - recibo oficial da CRA**, **Austrália** ou **Nova Zelândia**. Veja [Formatos de recibo para Canadá, Austrália e Nova Zelândia](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Identificação fiscal** (com o rótulo **Número de registro da CRA**, **ABN** ou **Número de registro de instituição de caridade da NZ** nesses formatos) e **Endereço da organização** -- veja [Identificação fiscal e endereço da organização](giving-statements.md#tax-id-and-organization-address).
- **Nome do signatário autorizado** e, para o Canadá, **Cidade de emissão** -- mostrados apenas nos formatos de cada país.
- **Histórico de doações para membros** -- **Todos os anos**, **Até 2025** (ou outro ano), ou **Oculto**. Veja [O que os membros veem no B1.church](giving-statements.md#what-members-see-in-b1church).
- **O ano do extrato começa em** -- o primeiro mês do ano do extrato; **janeiro**, a menos que o seu ano fiscal seja diferente. Veja [Mês de início do ano do extrato](giving-statements.md#statement-year-start-month).
- **Aviso fiscal** -- o seu próprio texto no lugar da frase sobre "nenhum bem ou serviço". Veja [Aviso fiscal](giving-statements.md#tax-disclaimer).
- **Nota de doações** -- impressa no fim dos extratos e mostrada nas páginas de doações dos membros, por exemplo a sua política de reembolso.

## Privacidade das doações

**Privacidade das doações** é uma seção própria na lista de Configurações, logo abaixo de **Doações**. A sua única chave, **Ocultar doações no registro da pessoa até clicar**, mantém os valores fora do registro da pessoa até que alguém com acesso às doações clique em **Mostrar doações**. A linha de resumo da seção mostra **Exibidas** ou **Ocultas até clicar**. Veja [Privacidade das doações](../settings/church-settings.md#giving-privacy) para o passo a passo e [Doações no registro de uma pessoa](person-giving.md) para ver como o cartão aparece em cada caso.

## Artigos relacionados

- [Configuração de doações online](online-giving-setup.md) -- conexão passo a passo com o provedor
- [Extratos de doações](giving-statements.md) -- as configurações de extrato em detalhes
- [Suporte a várias moedas](multi-currency.md) -- como a configuração de moeda afeta os totais
- [Configurações da igreja](../settings/church-settings.md) -- o restante da página de Configurações

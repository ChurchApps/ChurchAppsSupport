---
title: "Guia: configurando doações online"
description: "Configure as doações online no B1 Admin criando fundos de doação, conectando o Stripe e adicionando uma página de doações ao seu site do B1.church para os membros."
---

# Configurando doações online

<div class="article-intro">

Passe por tudo o que é necessário para aceitar doações online na sua igreja -- desde criar fundos de doação, passando por conectar o Stripe para o processamento de pagamentos, até compartilhar a página de ofertas com a sua congregação. Ao final, os membros poderão contribuir online pelo seu site e pelo aplicativo móvel.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Conta no B1 Admin com acesso de administrador -- veja [Funções e permissões](../people/roles-permissions.md)
- Uma conta no Stripe (crie uma gratuitamente em [stripe.com](https://stripe.com), se necessário)

</div>

## Passo 1: Criar fundos de doação

Os fundos são as categorias para as quais os doadores podem contribuir. Você precisa de pelo menos um fundo antes de aceitar doações.

Siga o guia de [Fundos](../donations/funds.md) para configurar suas categorias de ofertas:

1. No [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu), escolha **Doações > Fundos** e clique em **Adicionar fundo**
2. Crie seus fundos mais comuns (por exemplo, "Fundo Geral", "Fundo de Construção", "Missões")
3. Marque **Dedutível de impostos** nos fundos cujas contribuições devem constar nos extratos anuais de doações, e deixe **Visível para doadores** marcado nos fundos que os doadores devem poder escolher online
4. Opcionalmente, adicione uma **Descrição** a cada fundo. Os doadores a veem abaixo do fundo no formulário de doação

:::tip
Você pode adicionar mais fundos a qualquer momento. Comece com as suas categorias de ofertas mais comuns.
:::

## Passo 2: Conectar o Stripe

O Stripe cuida de todo o processamento de pagamentos. Você conectará sua conta do Stripe ao B1 Admin para que as doações cheguem à sua conta bancária.

Siga o guia [Configuração de doações online](../donations/online-giving-setup.md) para conectar o Stripe:

1. Entre no seu painel do Stripe e vá em **Desenvolvedores > Chaves de API** para encontrar sua Chave Publicável e sua Chave Secreta
2. No B1 Admin, vá em **Configurações**, clique em **Editar** na seção **Doações** e defina **Provedor** como **Stripe**
3. Cole a Chave Publicável em **Chave pública** e a Chave Secreta em **Chave secreta**, confira a **Moeda** e clique em **Salvar**

O B1 também oferece suporte ao **Kingdom Funding**, ao **Paystack** (para igrejas na África) e ao **PawaPay** (dinheiro móvel na África) como provedores de doações — veja [Configuração de doações online](../donations/online-giving-setup.md).

:::warning
O Stripe mostra a sua Chave Secreta apenas uma vez. Copie e guarde-a antes de sair do painel do Stripe. Se você a perder, precisará gerar uma nova.
:::

## Passo 3: Adicionar uma página de doações ao seu site

Facilite a contribuição adicionando uma página de doações ao seu site do B1.

Siga os guias [Configuração de doações online](../donations/online-giving-setup.md) e [Gerenciando páginas](../website/managing-pages.md) para:

1. Adicionar uma aba **Doação** ao seu site do B1.church (ou um elemento **Doação** a uma página no criador de sites)
2. Sua URL de doações será: `https://seusubdominio.b1.church/donate`
3. Os membros podem contribuir sem entrar na conta (página pública) ou entrar para usar métodos de pagamento salvos e ver o histórico de doações
4. Para enviar os doadores diretamente a um fundo, clique em **Link de doação** nesse fundo em **Doações > Fundos** para copiar um link (ou baixar um código QR) com o fundo e o valor já predefinidos. Para um link para a própria página de doações, clique em **Link da página de doações** no topo da página Fundos
5. Marque **Iniciar como doação recorrente** em qualquer uma das janelas para que o formulário abra em **Recorrente**, por exemplo para uma campanha de "contribua mensalmente" (veja [Links que iniciam em uma doação recorrente](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Passo 4: Faça uma doação de teste

Antes de anunciar para a sua congregação, verifique se tudo funciona.

1. Faça uma pequena doação de teste para verificar se o fluxo funciona de ponta a ponta
2. Confira se a doação aparece no B1 Admin em **Doações > Lotes**

:::tip
Para verificar sem cobranças reais, você pode salvar primeiro as chaves de teste do Stripe e depois substituí-las pelas suas chaves reais em **Configurações > Doações** antes de anunciar para a sua congregação.
:::

## Passo 5: Anuncie para a sua congregação

Divulgue para que os membros saibam que podem contribuir online.

1. Compartilhe a URL de doações pelo seu site, boletins informativos por e-mail, boletins de culto e redes sociais
2. Os membros também podem contribuir pelo [aplicativo B1](../../b1-church/giving/index.md) -- o recurso de doações já está integrado

:::info
Os membros que entram na conta podem salvar métodos de pagamento, configurar doações recorrentes e ver o histórico de doações. Doações anônimas também funcionam -- sem necessidade de login.
:::

## Passo 6: Gestão contínua

Mantenha seus registros de doações atualizados e gere relatórios ao longo do ano.

1. As contribuições online são registradas automaticamente. Use [Importar doações ausentes](../donations/stripe-import.md) para capturar transações do Stripe ou do Kingdom Funding que não foram sincronizadas -- clique em **Pré-visualizar** para ver o que está faltando e depois em **Importar ausentes**
2. [Veja os relatórios de doações](../donations/donation-reports.md) em **Doações > Resumo** para acompanhar tendências de ofertas e totais por fundo
3. Verifique **Doações > Doações com falha** para contribuições recorrentes cujo cartão foi recusado, e clique em **Tentar novamente** quando o doador atualizar a forma de pagamento
4. [Gere os extratos anuais de doações](../donations/giving-statements.md) para os registros fiscais dos seus doadores

:::tip
Faça uma pré-visualização de Importar doações ausentes antes de fechar cada mês, para que seus registros coincidam com o seu gateway de pagamento. Veja o [Guia de relatórios do ano fiscal](./year-end-reports.md) para o processo completo de fechamento anual.
:::

## Pronto!

Sua igreja agora está aceitando doações online. Os membros podem contribuir pelo seu site, pelo aplicativo B1 ou por qualquer dispositivo com navegador web. Todas as doações são registradas automaticamente no B1 Admin.

## Artigos relacionados

- [Fundos](../donations/funds.md) — criar e gerenciar categorias de doação
- [Referência de configurações de doações](../donations/giving-settings.md) — todos os provedores, taxas e campos de extrato, incluindo a chave **Taxa de transação** que exige que o doador cubra as taxas
- [Ofertas Não Pagas](../donations/failed-gifts.md) — o que acontece quando o cartão de uma doação recorrente é recusado
- [Lotes](../donations/batches.md) — organize as doações em grupos
- [Registrando doações](../donations/recording-donations.md) — insira manualmente doações em dinheiro e cheques
- [Importar doações ausentes](../donations/stripe-import.md) — traga transações online para o B1 Admin
- [Relatórios de doações](../donations/donation-reports.md) — veja tendências e totais de ofertas
- [Extratos de doações](../donations/giving-statements.md) — gere extratos fiscais anuais
- [Fazendo doações](../../b1-church/giving/making-donations.md) — a experiência de doação dos membros no B1.church e no aplicativo B1

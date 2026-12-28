---
title: "Fazendo doações no portal de membros do B1.church"
sidebar_label: "Fazendo uma doação"
description: "Faça uma contribuição única ou recorrente para a sua igreja pelo B1.church, com ou sem conta, e revise seu histórico de ofertas depois."
---

# Fazendo uma doação

<div class="article-intro">

Há duas formas de fazer uma doação pelo site do B1.church da sua igreja: a página pública de doação (sem necessidade de login) e a página de doação para membros (com login). Ambas usam um formulário seguro do provedor de pagamentos da sua igreja (a maioria das igrejas usa o Stripe).

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Para doações públicas, não é necessária conta -- basta acessar a página **Doar** da sua igreja.
- Para doações de membros com histórico e formas de pagamento salvas, [entre](../getting-started/logging-in.md) na sua conta primeiro.

</div>

## Página pública de doação (sem login) {#public-donation-page-no-login-required}

Qualquer pessoa pode fazer uma doação sem criar uma conta:

1. Acesse a página **Doar** da sua igreja.
2. O formulário de doação aparece do lado esquerdo da página. Se sua igreja usa o Stripe, primeiro escolha como vai pagar: **Cartão de crédito/débito** ou **Conta bancária (ACH)** (**Conta bancária (PAD)** para igrejas canadenses). Depois escolha **Fazer uma doação** para uma contribuição única ou **Fazer uma doação recorrente** para contribuir em um cronograma, escolhendo a **Frequência** (**Semanal**, **Quinzenal**, **Mensal**, **Trimestral** ou **Anual**) e a **Data de início**. Contribuições por conta bancária são somente únicas, então esses botões desaparecem quando você escolhe uma conta bancária.
3. Informe seu **Nome**, **Sobrenome** e **E-mail**, e conclua a verificação **Não sou um robô**. Para uma contribuição com cartão, informe os dados do cartão; para uma conta bancária, você entrará no seu banco pelo Stripe para conectá-la ("Você fará login no seu banco para autorizar a conexão. Suas credenciais nunca são compartilhadas.").
4. Em **Fundos**, informe um **Valor** e escolha o **Fundo**. Se sua igreja tiver adicionado uma descrição para o fundo, ela aparece abaixo dele. Clique em **Adicionar mais** para dividir sua contribuição entre vários fundos, e no ícone vermelho de remover para retirar um fundo.
5. Opcionalmente, adicione um **Memorando (opcional)**. Se sua igreja permitir que o doador cubra os custos de processamento, marque a caixa "Eu generosamente acrescento" a taxa "para cobrir as taxas da transação para que você possa ficar com 100% da minha doação." O **Valor total da doação** é atualizado logo abaixo. Algumas igrejas acrescentam a taxa automaticamente e mostram "Taxas de transação de" o valor "são aplicadas."
6. Clique em **Doar** para concluir sua doação. Uma mensagem verde "Obrigado pela sua doação!" substitui o formulário.

Para uma contribuição única com cartão de pelo menos US$ 0,50, um botão **Apple Pay** ou **Google Pay** pode aparecer acima dos campos do cartão, quando o seu dispositivo for compatível, seguido de **Ou pague com** e dos campos habituais.

Para contribuir sem que seu nome apareça na doação, marque **Doar anonimamente (somente contribuições únicas)**. Os campos de nome e a opção recorrente desaparecem.

No lado direito da página, em **Gerenciar doações**, você verá um link para **Instruções para pagamento por ACH** se preferir contribuir por transferência bancária. Também há um botão **Login** (e um link **Entre para gerenciar doações existentes** abaixo do formulário) caso queira entrar para acessar recursos adicionais, como o histórico de doações.

A página **Ofertas** no portal de membros (`/mobile/donate`) mostra o mesmo formulário quando você não está conectado, sob o título "Apoie" a sua igreja, com "Já tem uma conta? **Entre para gerenciar contribuições recorrentes e ver o histórico.**" logo abaixo. Se sua igreja ainda não tiver conectado nenhum provedor de pagamento, visitantes não conectados veem "As ofertas ainda não estão configuradas para esta igreja" no lugar.

:::tip
Se você já estiver conectado ao visitar a página pública de doação, será redirecionado automaticamente para a página de doação para membros, onde tem acesso ao seu histórico completo de ofertas e às formas de pagamento salvas. Se você seguiu um link de doação, o formulário abre imediatamente, com **Recorrente** pré-selecionado quando o link pedir isso.
:::

## Links de doação e QR codes {#giving-links-and-qr-codes}

Sua igreja pode compartilhar um link ou QR code que abre a página de ofertas com um fundo e um valor já escolhidos, ou com **Recorrente** já selecionado para um apelo de "contribua mensalmente". Quando o link define o fundo, os demais fundos ficam bloqueados e **Adicionar mais** fica oculto; quando define o valor, o campo **Valor** também fica bloqueado -- assim você contribui exatamente o que o apelo pediu. Você ainda pode alternar entre uma contribuição única e uma recorrente. Membros conectados chegam ao formulário de Doar com a escolha recorrente mantida; o fundo e o valor do link valem apenas para o formulário de visitantes.

## Página de doação para membros (conectado) {#member-donation-page-logged-in}

Quando você está conectado, a página **Ofertas** no portal de membros mostra um botão **Doar** e um botão **Imprimir extrato** no topo, seguidos destas seções:

- **Este ano** (com o ano atual no título) -- Seu total de ofertas do ano até o momento e o número de contribuições, com um link **Todo o histórico**. Veja [Histórico de doações](./donation-history.md) para detalhes.
- **Recorrentes** -- Suas contribuições agendadas, com um link **Gerenciar**.
- **Atividade recente** -- Suas três últimas contribuições, com um link **Repetir última doação** que abre o formulário de doação.
- **Formas de pagamento** -- Seus cartões e contas bancárias salvos, com um link **Gerenciar** para adicionar um cartão ou conta bancária e editar ou remover os salvos. Cada um mostra a validade (ou o e-mail, no caso de uma conta PayPal). "Nenhuma forma de pagamento salva." aparece até você adicionar uma.
- Um cartão de progresso de campanha, se sua igreja tiver uma campanha ativa -- veja [Promessas de campanha](#campaign-pledges) abaixo.

**Repetir última doação** só aparece depois que você contribuiu pelo menos uma vez, e o botão **Doar** só aparece quando sua igreja aceita contribuições online.

Para doar:

1. Abra a página Ofertas pela aba **Doar** da sua igreja, pelo botão **Doar** na seção **Ofertas** do seu [painel Início](../getting-started/navigating.md#home), ou pelo **Histórico** na seção **Ofertas** da sua [página Eu](../getting-started/me-page.md). Na página Ofertas, toque em **Doar** para abrir o formulário de doação.
2. **Fazer uma doação** (única) já vem selecionado quando o formulário abre; toque em **Fazer uma doação recorrente** para contribuir em um cronograma, e depois escolha a **Data de início** e a **Frequência**. Tocar de novo na opção selecionada recolhe o formulário.
3. Escolha sua forma de pagamento. A lista suspensa **Método** mostra seus cartões e contas bancárias salvos (por exemplo "Visa ****4242"). Se ainda não tiver nenhum, os campos do cartão aparecem em **Informar dados do cartão** -- no Stripe, o cartão é salvo na sua conta automaticamente, então ele aparece na lista na próxima vez; para pagar com uma conta bancária no Stripe, adicione-a antes em **Formas de pagamento** (veja [Gerenciando formas de pagamento](./donation-history.md#managing-payment-methods)). Igrejas que usam Paystack ou Kingdom Funding também oferecem **Informar um novo cartão** na lista suspensa, uma caixa **Salvar este cartão para doações futuras** e um botão **Usar uma forma de pagamento salva**.
4. Em **Fundo**, escolha o fundo para o qual quer contribuir e informe o **Valor** (no mínimo US$ 0,50); clique em **Adicionar mais** para contribuir com mais de um fundo. Uma breve descrição do fundo aparece abaixo dele quando sua igreja tiver adicionado uma. A lista mostra apenas os fundos que sua igreja oferece aos doadores, mesmo que você seja um membro da equipe que pode ver outros fundos no B1 Admin. Adicione um **Memorando (opcional)**, se quiser, e marque a caixa para cobrir a taxa da transação quando sua igreja oferecer essa opção.
5. Clique em **Visualizar doação**. A **Visualização da doação** lista seu nome, a forma de pagamento, o tipo de doação, a data (ou a data de início e a frequência, no caso de uma doação recorrente), seu memorando, cada fundo e valor, a taxa da transação se você estiver cobrindo-a, e o total. Clique em **Doar** para concluir, ou em **Cancelar** para voltar e alterar algo. Para sair do formulário por completo, toque em **Voltar para Ofertas**.

Depois que sua doação for processada, "Obrigado pela sua doação." (ou "Doação recorrente criada. Obrigado pela sua doação.") aparece por alguns segundos, e sua doação passa a aparecer no seu [histórico de doações](./donation-history.md). Igrejas que usam PayPal mostram botões **PayPal** também aqui para contribuições únicas; depois de aprovar no PayPal, escolha **Doar** para concluir.

Se sua igreja ainda não tiver criado nenhum fundo, o formulário diz "Nenhum fundo de doação foi configurado para esta igreja. Entre em contato com o administrador."

:::info
Se as doações que você fez foram registradas em mais de uma moeda, seu total do ano até o momento e o total do Histórico são convertidos para a moeda da sua igreja, com a nota **Convertido às taxas de câmbio atuais** abaixo. As doações individuais no seu histórico continuam mostrando a moeda original.
:::

## Formas de pagamento {#payment-methods}

As doações são processadas com segurança pelo provedor de pagamentos conectado pela sua igreja. Com o que você pode pagar depende desse provedor:

- **Stripe** -- cartão de crédito ou débito (incluindo Apple Pay e Google Pay para contribuições únicas), ou conta bancária (ACH nos EUA, débito pré-autorizado no Canadá).
- **Kingdom Funding** -- cartão de crédito ou débito, ou conta bancária (ACH), escolhido com o botão **Cartão** / **Banco (ACH)**. Sua igreja pode definir uma taxa de processamento diferente para doações bancárias, então a taxa oferecida para cobrir os custos é atualizada quando você alterna entre **Cartão** e **Banco (ACH)**.
- **Paystack** (igrejas na África) -- cartões locais, dinheiro móvel e transferência bancária, na sua moeda local; o pagamento é concluído em uma janela segura do Paystack.
- **PawaPay** (dinheiro móvel na África) -- escolha a sua **Rede de dinheiro móvel**, informe o seu **Número de telefone para dinheiro móvel** e aprove a oferta com o seu PIN nesse telefone. Veja [Doando com dinheiro móvel](#mobile-money).
- **PayPal e Venmo** -- igrejas que já tinham o PayPal configurado exibem os botões **PayPal** e **Venmo** acima dos campos de cartão para contribuições únicas. As contribuições recorrentes usam os campos de cartão.

Quando você está conectado, suas formas de pagamento podem ser salvas para uso futuro, o que torna a contribuição mais rápida na próxima vez.

### Doando com dinheiro móvel {#mobile-money}

Quando a sua igreja usa o PawaPay, o formulário de contribuição pede uma **Rede de dinheiro móvel** e um **Número de telefone para dinheiro móvel** em vez de um cartão:

1. Escolha a sua rede e informe o seu número da forma como você normalmente o diz, com ou sem o código do país.
2. Algumas redes precisam primeiro de um código único. O formulário informa o que discar, e você informa o código em **Código da sua rede**.
3. Clique em **Doar**. **Aprove o pagamento** aparece, e o seu telefone pede o seu PIN de dinheiro móvel. Com o Wave, clique em **Abrir Wave** e aprove o pagamento por lá.
4. Mantenha a página aberta até que apareça "Obrigado pela sua doação."

Se você clicar em **Parar de esperar** e aprovar o pagamento depois, pressione o botão de doar novamente com os mesmos dados. O pagamento que você já fez será usado, e você não será cobrado duas vezes. Ofertas por dinheiro móvel são sempre pontuais.

:::info Doação por conta bancária sem entrar
Se você contribuir como convidado (sem entrar) por conta bancária, a conta precisa ser verificada instantaneamente entrando no seu banco. Se isso não for possível, você verá: "Não foi possível verificar esta conta bancária instantaneamente. Doe com cartão ou entre e adicione a conta bancária no seu perfil de ofertas." Contas bancárias que precisam de alguns dias de verificação só podem ser adicionadas depois que você entrar.
:::

:::warning
Se a sua doação não for concluída, confira os seus dados de pagamento e tente novamente. Se o problema persistir, entre em contato com a secretaria da sua igreja para obter ajuda.
:::

## Promessas de campanha {#campaign-pledges}

Quando sua igreja está realizando uma campanha de ofertas, um cartão de campanha aparece na página Ofertas (e na página pública de doação). Ele mostra o nome, as datas e a descrição da campanha, uma barra de progresso com o percentual atingido e "*valor* doado de *meta* de meta • *valor* prometido".

Se sua igreja permitir promessas, membros conectados também veem um botão **Fazer uma promessa**:

1. Toque em **Fazer uma promessa**. A caixa explica "Prometa um valor que você pretende doar para esta campanha."
2. Informe o seu **Valor da promessa** e toque em **Salvar** (ou em **Cancelar**).

O cartão então mostra "Você prometeu" o seu valor, quanto dele você já doou e uma situação -- **Não iniciada**, **Em andamento**, **Cumprida** ou **Acima do prometido**. Toque em **Atualizar promessa** para alterar o valor. As promessas são uma declaração de intenção; as contribuições para o fundo da campanha contam para elas à medida que você doa.

## Próximos passos {#next-steps}

- [Histórico de doações](./donation-history.md) -- Veja suas doações anteriores e imprima extratos de ofertas

---
title: "Campanhas e Promessas"
description: "Crie campanhas de arrecadação no B1 Admin, registre as promessas de contribuição dos membros e acompanhe o progresso em direção a uma meta com as doações efetivamente recebidas para cada fundo."
---

# Campanhas e Promessas

<div class="article-intro">

As campanhas permitem realizar uma arrecadação em direção a um objetivo específico -- um fundo para construção, uma viagem missionária, um projeto especial -- e acompanhar as promessas dos membros junto com as doações efetivamente recebidas, para que você veja o seu progresso em tempo real.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure os seus [fundos de doação](./funds.md) -- cada campanha está vinculada a um fundo
- Você precisa da permissão **Visualizar Resumos de Doações** para ver as campanhas, e **Editar Doações** para adicionar ou alterar campanhas e promessas

</div>

## Abrindo as Campanhas {#opening-campaigns}

No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Doações** e clique em **Campanhas**. Você verá uma tabela com todas as campanhas, com o fundo, as datas, o valor da meta, o total prometido e o total doado até o momento. Uma linha de resumo acima da tabela mostra a quantidade de campanhas e os valores somados das promessas e das doações.

## Criando uma Campanha {#creating-a-campaign}

1. Clique em **Adicionar Campanha** no topo da página.
2. Preencha os detalhes da campanha:
   - **Nome** *(obrigatório)* — o nome de exibição desta campanha (por exemplo, "Fundo de Construção 2026").
   - **Fundo** *(obrigatório)* — o fundo de doação ao qual esta campanha está associada.
   - **Valor da meta** *(opcional)* — o valor-alvo da campanha. Sem uma meta, a campanha não mostra barra de progresso.
   - **Data de início** *(obrigatória, começa hoje)* e **Data de término** *(opcional)* — o período da arrecadação. Sem data de término, a campanha aparece como **Em andamento**.
   - **Descrição** — uma breve descrição da campanha.
   - **Mostrar progresso na página de doações** — mostra a campanha na sua página de doações do B1.church, com o valor já doado (e a meta, se houver) e o valor já prometido.
   - **Permitir que doadores façam promessas** — adiciona um botão **Fazer uma Promessa** a essa campanha na página de doações, para membros conectados. Um membro informa um **Valor da promessa** e pode voltar depois para **Atualizar Promessa**; a promessa dele então aparece aqui, como as que você lançou, e a página de doações mostra a ele "Você prometeu ... · ... doados" com a situação dela.
3. Clique em **Salvar**. Se o nome, o fundo ou a data de início estiver faltando, o formulário informa qual campo preencher.

## Acompanhando o Progresso {#tracking-progress}

Cada linha de campanha mostra:

- **Meta** — o valor-alvo
- **Prometido** — o total que os membros prometeram doar
- **Doado** — o total efetivamente doado ao fundo desta campanha durante o período da campanha: doações concluídas (não reembolsadas, com falha ou pendentes) com data a partir da **Data de início** até a **Data de término**, inclusive, ou a partir da data de início, no caso de uma campanha em andamento. Doações ao fundo feitas antes do início da campanha não são contadas, por isso você pode realizar uma nova campanha em um fundo que já existe
- **Progresso** — uma barra e um percentual (limitado a 100%) mostrando quanto você avançou em direção à meta

Clique no nome de uma campanha para abrir a visão de detalhes. Ela mostra o percentual da meta alcançado e lista as promessas individuais, com os valores prometidos e doados de cada doador e uma situação:

- **Não iniciada** — prometida, nada doado ainda
- **Em andamento** — algo doado, menos do que a promessa
- **Cumprida** — doado exatamente o valor prometido
- **Acima do prometido** — doado mais do que a promessa
- **Sem promessa** — doou ao fundo durante a campanha sem ter feito promessa (uma doação anônima aparece como **Anônimo**)

Se alguém tiver mais de uma promessa para a mesma campanha, essa pessoa aparece uma única vez, com as promessas somadas. Os doadores são listados pelo sobrenome e depois pelo nome; clique em um cabeçalho de coluna para ordenar por essa coluna. Clique em **Exportar** no topo da visão de detalhes para baixar a lista de promessas em CSV, com as colunas doador, prometido, doado e situação.

## Adicionando Promessas {#adding-pledges}

As promessas são compromissos assumidos pelos membros de doar para uma campanha. Para registrar uma promessa:

1. Abra uma campanha.
2. Clique em **Adicionar Promessa** no topo da página.
3. Pesquise a **pessoa** que está fazendo a promessa e adicione-a.
4. Informe o **Valor da promessa**. Ele precisa ser maior que zero.
5. Clique em **Salvar**.

As promessas aparecem nos detalhes da campanha e contribuem para o total **Prometido** na lista de campanhas. Para alterar o valor de uma promessa, clique em **Editar** na linha dela; para remover a promessa, clique em **Editar** e depois em **Excluir**.

:::tip
As promessas são separadas das doações efetivamente recebidas. Uma promessa acompanha um compromisso; uma doação registra a contribuição real. Ambas aparecem na campanha, para que você veja o quanto as promessas estão sendo cumpridas.
:::

## Promessas nos Recibos de Doação {#pledges-on-giving-statements}

A atividade de campanha de um doador é impressa no [recibo de doação](giving-statements.md#whats-on-a-statement) dele. Quando um doador tem uma promessa, ou doou ao fundo de uma campanha durante a campanha, o recibo ganha uma tabela **Progresso das Promessas**, listando cada **Campanha** com o valor **Prometido**, o valor **Doado** e a **Situação** da lista acima. Isso aparece em **Imprimir Todos**, no recibo individual a partir do registro de uma pessoa e nos recibos que os próprios membros imprimem. Doadores sem atividade em campanhas não veem essa tabela.

## Editando ou Excluindo uma Campanha {#editing-or-deleting-a-campaign}

Clique em **Editar** em qualquer linha de campanha (ou em **Editar Campanha** no topo da visão de detalhes da campanha) para atualizar qualquer um dos seus dados. No formulário de edição, clique em **Excluir** para remover a campanha e as suas promessas permanentemente; você volta à lista de campanhas. Excluir uma campanha não exclui as doações que foram registradas no fundo dela.

## Artigos Relacionados {#related-articles}

- [Registrando Doações](./recording-donations.md) — registre as contribuições efetivas que cumprem as promessas
- [Fundos](./funds.md) — configure o fundo a ser associado a uma campanha
- [Relatórios de Doações](./donation-reports.md) — relatórios de doações por fundo
- [Recibos de Doação](./giving-statements.md) — onde o progresso das promessas é impresso para cada doador

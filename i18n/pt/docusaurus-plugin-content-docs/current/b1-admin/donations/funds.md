---
title: "Gerenciando Fundos"
description: "Crie e organize fundos de doação no B1 Admin, defina a dedutibilidade fiscal e a visibilidade para os doadores e acompanhe os totais e o histórico de doações de cada fundo para os relatórios."
---

# Gerenciando Fundos

<div class="article-intro">

Os fundos permitem categorizar as doações por finalidade, para que você acompanhe quanto a sua igreja recebe para cada área do ministério. Fundos comuns incluem Fundo Geral, Fundo de Construção, Missões e Ministério de Jovens, mas você pode criar quantos precisar.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa da permissão **Ver Resumos de Doações** para abrir a página Fundos, **Ver Doações** para abrir a página de detalhes de um fundo ou o seu **Link de doação**, e **Editar Doações** para adicionar, editar ou excluir fundos (veja [Quem Pode Ver o Quê](index.md#who-can-see-what))
- Defina quais categorias de doação a sua igreja precisa e se cada uma deve ser dedutível de impostos

</div>

## A Página de Fundos {#the-funds-page}

Acesse **Doações > Fundos** para ver a lista de todos os seus fundos. Cada linha mostra o nome do fundo e a sua **Situação fiscal** (dedutível ou não dedutível de impostos), que determina se as doações desse fundo aparecem nos [recibos de doação](giving-statements.md) de fim de ano.

## Criando um Novo Fundo {#creating-a-new-fund}

1. Clique em **Adicionar Fundo** no topo da página.
2. Informe um nome para o fundo (por exemplo, "Fundo de Construção").
3. Opcionalmente, informe uma **Descrição** (até 500 caracteres; um contador sob a caixa mostra quantos você já usou), por exemplo, para que o fundo serve. Os doadores a veem abaixo do fundo no formulário de doação.
4. Marque a caixa **Dedutível de impostos** se as doações para este fundo devem constar nos recibos de doação. O texto sob a caixa muda para acompanhar: "Registra doações." quando marcada, ou "Registra transações que não são doações, como inscrições em acampamentos, camisetas, ingressos de eventos etc." quando não marcada. As contribuições para fundos não dedutíveis continuam listadas nas doações do doador no registro da pessoa, e o recibo de uma única doação para eles não inclui o texto sobre "nenhum bem ou serviço".
5. Mantenha **Visível para doadores** marcada para exibir o fundo nos formulários de doação públicos e para membros, ou desmarque-a para ocultar o fundo dos doadores, mantendo-o disponível para doações lançadas manualmente.
6. Clique em **Salvar**.

O novo fundo aparece imediatamente na sua lista e fica disponível ao lançar doações.

## Editando e Excluindo Fundos {#editing-and-deleting-funds}

- Para editar um fundo, clique em **Editar** na linha dele. Você pode alterar o nome ou a **Descrição**, ativar ou desativar a opção de dedutibilidade fiscal ou ativar ou desativar **Visível para doadores** para exibi-lo ou ocultá-lo dos formulários de doação.
- Para excluir um fundo, abra o formulário de edição, clique em **Excluir** e confirme.
- Para compartilhar um link que abre a sua página de doações já com este fundo selecionado, clique em **Link de doação** na linha dele (veja [Links com Fundo e Valor Pré-definidos](online-giving-setup.md#links-with-a-preset-fund-and-amount)).
- Para compartilhar um link para a própria página de doações, sem nenhum fundo escolhido, clique em **Link da página de doações** no topo da página. As duas caixas mostram um QR code e a opção **Iniciar como doação recorrente**.

## Descrições dos Fundos no Formulário de Doação {#fund-descriptions-on-the-giving-form}

Quando um doador escolhe um fundo no formulário de doação público ou para membros, a **Descrição** do fundo aparece em texto menor abaixo dele. Ela também aparece quando um doador abre o link de doação de um fundo. Use-a para explicar a finalidade do fundo, por exemplo "Cobre as bolsas do acampamento de verão da juventude." A descrição é texto simples, então links e formatação são exibidos como foram digitados. Se deixar em branco, nada extra aparece.

:::warning
Excluir um fundo não remove as doações que já estavam atribuídas a ele. Esses registros de doação permanecem no sistema, mas o fundo deixa de estar disponível para novas doações.
:::

:::info
Os fundos ocultos dos doadores exibem um selo **Oculto** ao lado do nome, nesta lista. Os fundos ocultos continuam funcionando para doações lançadas manualmente no B1 Admin -- apenas não aparecem como opção nos formulários de doação públicos ou para membros. Um fundo oculto continua aceitando doações online pelo seu próprio **Link de doação**, então você pode conduzir uma campanha discreta compartilhando o link ou o QR code com um grupo menor, sem listar o fundo para todos.
:::

## Visualizando os Detalhes de um Fundo {#viewing-fund-details}

Clique em um **nome de fundo** para abrir a página de detalhes (o nome só é um link para quem tem a permissão **Ver Doações**). Essa página mostra:

- **Resumo** -- uma linha abaixo do título da página com a quantidade de doações, o número de doadores e o valor total do período exibido. Se houve doações em mais de uma moeda, o total é convertido para a moeda da sua igreja e marcado como "Convertido pelas taxas de câmbio atuais"
- **Botões de ano** -- os últimos dez anos; a página abre no ano atual, e clicar em um ano mostra de 1º de janeiro a 31 de dezembro desse ano civil
- **Filtro de período** -- defina a **Data inicial** e a **Data final** e clique em **Filtrar** para restringir os resultados a um período específico
- **Histórico de doações** -- uma lista das doações a este fundo, com a **Data**, um link **Ver lote**, o **Doador** (vinculado ao registro da pessoa quando você pode ver pessoas, ou **Anônimo**) e o **Valor** na moeda em que foi dado. Clique em **Exportar** acima da lista para baixá-la em CSV.

Esta visão é útil quando você precisa elaborar um relatório sobre uma iniciativa específica de arrecadação ou verificar o progresso em direção a uma meta.

## Ordenando e Exportando {#sorting-and-exporting}

- Use os cabeçalhos das colunas para ordenar os fundos por nome.
- Clique em **Exportar** no topo da página para baixar a sua lista de fundos como planilha (CSV).

:::tip
Configure os seus fundos antes de começar a [registrar doações](recording-donations.md). Ter todos os fundos prontos desde o início garante que as doações sejam categorizadas corretamente.
:::

## Próximos Passos {#next-steps}

Depois que os seus fundos estiverem configurados, você poderá atribuí-los às doações ao [registrar doações](recording-donations.md) em um lote. Certifique-se de marcar os fundos apropriados como dedutíveis de impostos antes de gerar os [recibos de doação](giving-statements.md).

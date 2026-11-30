---
title: "Grupos no B1 Admin"
sidebar_label: "Grupos"
description: "Configure e organize grupos no B1 Admin, incluindo categorias, membros, calendários e solicitações de entrada, com um guia para encontrar a página de Grupos."
---

# Grupos

<div class="article-intro">

A seção **Grupos** permite organizar os membros da sua igreja em ministérios, pequenos grupos, estudos bíblicos, comitês e muito mais. Os grupos são a base da vida em comunidade na sua igreja, e esta seção oferece as ferramentas para criar, gerenciar e se comunicar com cada grupo em um só lugar. Observe que as **Equipes** são separadas dos Grupos -- as Equipes são usadas para o serviço e a escala de voluntários.

</div>

## Visão Geral {#overview}

Os grupos são organizados por **categoria**. Uma categoria é um rótulo de nível superior, como "Pequenos Grupos", "Ministérios" ou "Comitês". Cada categoria pode conter vários grupos, o que facilita manter os grupos relacionados juntos.

Ao abrir a página de Grupos, você verá uma caixa **Pesquisar grupos...**, uma linha de botões de categoria e uma tabela com os seus grupos. Cada grupo mostra a sua categoria e os rótulos abaixo do nome, junto com a quantidade de membros. Digite na caixa de pesquisa para encontrar um grupo pelo nome ou pela categoria, clique em **Todos** ou no nome de uma categoria para filtrar a lista (as cinco maiores categorias aparecem como botões; as demais ficam em **Mais categorias**) e clique no cabeçalho da coluna **Nome** ou **Pessoas** para ordenar. Se a sua igreja tiver mais de um [campus](../settings/campuses.md), uma segunda linha de botões permite mostrar somente os grupos de um campus: clique no nome de um campus, ou em **Todos os campus** para mostrar todos. Uma linha acima da tabela conta os resultados (por exemplo, "8 de 24 grupos"); clique em **Limpar filtros** ao lado dela para mostrar todos os grupos novamente. Clique no nome de um grupo para abrir a sua página -- veja [A Página do Grupo](./group-page.md) para um tour.

Quem tem a permissão **Editar Grupos** também vê um botão **Mostrar arquivados** depois das categorias, que troca a lista pelos seus grupos arquivados, com um link **Restaurar** em cada um. Veja [Arquivando um Grupo](./creating-groups.md#archiving-a-group).

O cabeçalho da página tem botões para o restante da seção:

- **Saúde dos grupos** -- Compare a participação e a presença de todos os grupos. Veja [Saúde dos Grupos](./groups-health.md). Requer **Ver Membros do Grupo**.
- **solicitações pendentes** (por exemplo, "2 solicitações pendentes") -- Aparece para quem tem **Editar Membros do Grupo** quando há pessoas aguardando para entrar em um grupo. Veja [Solicitações de Entrada em Grupos](./group-join-requests.md#for-administrators).
- **Compartilhar** -- Obtenha um link e um código QR para a página pública de grupos da sua igreja. Veja [Compartilhando um Link de Grupo](./creating-groups.md#sharing-a-group-link).
- **Exportar** -- Baixa a lista de grupos como um arquivo CSV (`groups.csv`). Ela tem uma linha por grupo, com colunas como **Name**, **Category**, **Campus Id**, **Join Policy**, **Meeting Time**, **Meeting Location**, **Labels**, **Label Count**, **Member Count** e **Tags**, além das demais configurações do grupo. Requer **Editar Grupos**.
- **Adicionar Grupo** -- Cria um grupo. Veja [Criando Grupos](./creating-groups.md). Requer **Editar Grupos**.

:::info
A lista mostra apenas grupos comuns. As equipes de serviço e os ministérios são gerenciados em [Servindo](../serving/index.md), e os [grupos confidenciais](./creating-groups.md#configuring-group-settings) ficam ocultos para quem não é membro, a menos que tenha **Ver Membros do Grupo**, **Editar Grupos** ou **Ver Pessoas**.
:::

## O Que Você Pode Fazer {#what-you-can-do}

Veja o que você pode realizar na seção de Grupos:

1. **Criar e organizar grupos** -- Adicione novos grupos dentro das categorias para refletir a estrutura da sua igreja. Veja [Criando Grupos](./creating-groups.md).

2. **Conheça a página de um grupo** -- Cada página de grupo mostra os seus detalhes e sinalizadores de situação, as suas ações e resumos dos seus membros, sessões, calendário, formulários, anotações e saúde. Veja [A Página do Grupo](./group-page.md).

3. **Gerenciar os membros dos grupos** -- Adicione e remova membros, designe líderes e comunique-se com os seus grupos. Veja [Membros do Grupo](./group-members.md).

4. **Agendar eventos** -- Cada grupo pode ter o seu próprio calendário para reuniões, eventos e atividades recorrentes. Veja [Calendário do Grupo](./group-calendar.md).

5. **Gerenciar solicitações de entrada** -- Quando um grupo usa a política de entrada **Solicitar**, analise e aprove ou recuse as solicitações de quem quer participar. Veja [Solicitações de Entrada em Grupos](./group-join-requests.md).

6. **Registrar a presença** -- Os grupos que acompanham a presença têm sessões em que você marca quem compareceu, imprime as listas de chamada e exporta os resultados. Veja [Registrando a Presença](../attendance/recording-attendance.md).

7. **Exportar os dados dos grupos** -- Baixe as listas de membros de qualquer grupo em CSV para usar em planilhas ou malas diretas. Veja [Membros do Grupo](./group-members.md#exporting-group-data) para as instruções de exportação.

8. **Verificar a saúde dos grupos** -- Veja o crescimento, o desligamento e a presença de todos os grupos em uma única tabela. Veja [Saúde dos Grupos](./groups-health.md).

## Quem Pode Fazer o Quê {#who-can-do-what}

B1 Admin mostra cada botão somente para as pessoas cuja função permite. Resumindo: **Editar Grupos** gerencia os próprios grupos (adicionar, editar, duplicar, arquivar, excluir, exportar); **Ver Membros do Grupo** e **Editar Membros do Grupo** cobrem ver e alterar quem está em um grupo, aprovar solicitações de entrada e enviar e-mails ou notificações aos membros; **Editar Presença** e **Ver Presença** cobrem as sessões; e os líderes de grupo recebem anotações de líder, formulários vinculados e impressão de listas para os seus próprios grupos. A tabela completa está em [A Página do Grupo](./group-page.md#who-can-do-what).

## Primeiros Passos {#getting-started}

Para acessar os Grupos, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin), expanda **Pessoas** e clique em **Grupos**. Você verá todos os seus grupos existentes, que podem ser filtrados por categoria.

:::tip
Se você está começando agora, comece criando algumas categorias que correspondam à estrutura da sua igreja (por exemplo, "Ministérios", "Pequenos Grupos", "Comitês"). Depois, adicione os grupos individuais dentro de cada categoria. Veja [Criando Grupos](./creating-groups.md) para um passo a passo detalhado.
:::

:::info
Os membros do grupo precisam estar primeiro no seu cadastro de [Pessoas](../people/adding-people.md) antes de poderem ser adicionados a um grupo. Se você está configurando o B1 pela primeira vez, [importe os dados dos seus membros](../people/importing-data.md) antes de criar os grupos.
:::

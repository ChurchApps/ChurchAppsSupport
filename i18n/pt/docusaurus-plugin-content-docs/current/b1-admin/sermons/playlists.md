---
title: "Playlists"
description: "Agrupe seus sermões em séries no B1 Admin para que os visitantes do seu site no B1.church e do aplicativo de membros possam navegar e acompanhar cada série de sermões em ordem."
---

# Playlists

<div class="article-intro">

As playlists permitem organizar seus sermões em séries ou coleções. Quando os visitantes navegam pela sua biblioteca de sermões no seu site B1.church ou no aplicativo de membros, as playlists os ajudam a encontrar e acompanhar uma série de sermões completa, na ordem certa. A miniatura de uma playlist também substitui a imagem de qualquer sermão nela que não tenha imagem própria.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Tenha em mãos um título, uma descrição e uma imagem de miniatura 16:9 (recomenda-se 1280x720 pixels) para a sua playlist

</div>

## Visualizando playlists {#viewing-playlists}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Sermões**.
2. Encontre o painel **Playlists** na coluna da direita da página Sermões (acima do painel **Feed de podcast**).
3. O painel lista as suas playlists pelo título, com a **Data de publicação** mais recente primeiro, e uma contagem ao lado do título **Playlists**. Quando houver mais de cinco, uma caixa **Pesquisar playlists...** aparece acima da lista; ela pesquisa tanto no título quanto na descrição. Se nada corresponder, você verá "Nenhuma playlist corresponde à sua pesquisa".

Passe o mouse sobre uma playlist para mostrar o botão **Editar**.

## Criando uma playlist {#creating-a-playlist}

1. Clique em **Adicionar playlist** no topo do painel **Playlists** ou, se você ainda não tiver nenhuma, em **Criar primeira playlist** no painel vazio. Um formulário **Criar nova playlist** abre acima do painel. (Se um formulário de sermão estiver aberto, ele é fechado.)
2. Em **Informações básicas**, informe um **Título da playlist** -- por exemplo, o título de uma série de sermões, como "Alicerces da fé" ou "Verão nos Salmos" -- e uma **Descrição** para oferecer aos visitantes uma breve visão geral da série.
3. Em **Publicação e agenda**, defina a **Data de publicação**. Novas playlists começam com a data de hoje. Veja [O que a data de publicação faz](#what-the-publish-date-does) abaixo.
4. Em **Imagem de miniatura**, clique em **Adicionar miniatura**. Um editor de imagem abre acima do formulário: escolha uma imagem, recorte-a em 16:9 e clique no botão de salvar. O formulário mostra a nova imagem e o botão muda para **Trocar miniatura**. "Tamanho recomendado: 1280x720 pixels (proporção 16:9)".
5. Clique em **Salvar** para criar a sua playlist, ou em **Cancelar** para descartá-la.

:::tip
Crie as suas playlists antes de adicionar os sermões. Assim, você pode atribuir cada sermão à playlist correta conforme avança, em vez de reorganizar tudo depois.
:::

## Editando uma playlist {#editing-a-playlist}

1. Passe o mouse sobre uma playlist no painel **Playlists** e clique em **Editar**. O formulário **Editar playlist** abre acima do painel.
2. Altere qualquer um dos campos. Use **Trocar miniatura** para recortar uma nova imagem.
3. Clique em **Salvar**, ou em **Cancelar** para deixar a playlist como estava.

## Excluindo uma playlist {#deleting-a-playlist}

1. Abra a playlist com **Editar** e clique em **Excluir**.
2. Confirme "Tem certeza de que deseja excluir esta playlist?".

Excluir uma playlist não exclui os sermões nela. Eles continuam na sua biblioteca e mostram **Sem playlist** na lista de sermões, para que você possa abrir cada um e atribuí-lo a outra playlist. Exclua os próprios sermões com [Excluir selecionados](./managing-sermons.md#deleting-several-sermons-at-once) se não quiser mantê-los.

## O que a data de publicação faz {#what-the-publish-date-does}

A **Data de publicação** da playlist ordena as suas playlists (das mais recentes para as mais antigas, no B1 Admin e no aplicativo de membros) e aparece ao lado da série no aplicativo. Ela não oculta a playlist: uma playlist é listada assim que você a salva. Para segurar uma série até o dia do lançamento, dê aos *sermões* dela uma **Data de publicação** futura -- um sermão continua fora do seu site, do aplicativo e do feed de podcast até que a própria data de publicação chegue. Veja [Detalhes do sermão](./managing-sermons.md#sermon-details).

## Adicionando sermões a uma playlist {#adding-sermons-to-a-playlist}

Ao [adicionar ou editar um sermão](./managing-sermons.md), você o atribui a uma playlist usando a lista suspensa **Playlist** (ou o deixa em **Nenhuma**). Todos os sermões atribuídos à mesma playlist são agrupados e exibidos do mais recente para o mais antigo no seu site e no aplicativo. Para listar um sermão em uma segunda série também, abra-o e use **Adicionar a outra playlist**, que salva uma cópia do sermão nessa playlist.

:::info
Você também pode atribuir sermões a playlists durante a [Importação em massa](./bulk-import.md). Escolha uma playlist na lista suspensa **Importar para a playlist** antes de clicar em **Importar**; a playlist é obrigatória ali.
:::

## Como as playlists aparecem para os membros {#how-playlists-appear-to-members}

As playlists são exibidas no seu site B1.church e no aplicativo de membros como coleções navegáveis. Os visitantes podem:

- Ver todas as séries de sermões disponíveis de relance, cada uma com a sua miniatura
- Clicar em uma playlist para ver todos os sermões dessa série, do mais recente para o mais antigo
- Assistir ou ouvir os sermões em ordem

Veja [Sermões (membros)](../../b1-church/content/sermons.md) para a visão dos membros.

## Artigos relacionados {#related-articles}

- [Gerenciando sermões](./managing-sermons.md) -- Adicione sermões individuais às suas playlists
- [Importação em massa](./bulk-import.md) -- Importe vários sermões e atribua-os a playlists
- [Feed de podcast](./podcast-feed.md) -- Publique seus sermões como podcast

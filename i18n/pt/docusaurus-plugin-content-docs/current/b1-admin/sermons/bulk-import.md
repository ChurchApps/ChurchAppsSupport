---
title: "Importação em massa"
description: "Importe vídeos de sermões em massa de um canal do YouTube ou de um canal do Vimeo, ou episódios de podcast de um feed RSS, para o B1 Admin e depois organize-os em uma playlist."
---

# Importação em massa

<div class="article-intro">

A página de Importação em massa permite preencher rapidamente sua biblioteca de sermões importando vídeos de um canal do YouTube ou do Vimeo, ou episódios de um feed RSS de podcast. É a forma mais rápida de trazer o conteúdo de sermões que você já tem, em vez de adicionar cada sermão um por um.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Crie pelo menos uma [playlist](./playlists.md) para importar seus sermões; a importação não será executada sem uma
- Tenha em mãos o ID do seu canal do YouTube, o nome do seu canal do Vimeo ou o endereço do feed do seu podcast

</div>

## Escolhendo a origem {#choosing-your-source}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Sermões**. Clique em **Adicionar sermão** e escolha **Importação em massa** no menu. A página abre em **/sermons/bulk**.
2. Em **Escolha a origem da importação**, você verá três opções:
   - **YouTube** -- "Importe vídeos dos seus canais ou playlists do YouTube"
   - **Vimeo** -- "Importe vídeos da sua conta ou vitrines do Vimeo"
   - **Feed RSS de podcast** -- Importe episódios de um feed de podcast como sermões em áudio
3. Clique na opção da plataforma onde seus sermões estão hospedados (ou clique em **Importar do YouTube**, **Importar do Vimeo** ou **Importar do feed de podcast** abaixo da descrição). Clique em **Voltar** no topo da página para retornar à escolha da origem.

:::tip
Você pode voltar e trocar de origem a qualquer momento, caso tenha vídeos em mais de uma plataforma.
:::

## Antes de importar {#before-you-import}

Antes de importar os vídeos, você precisa de pelo menos uma playlist para organizá-los. Se ainda não criou nenhuma playlist:

1. Volte para a página **Sermões** e encontre o painel **Playlists**.
2. Clique em **Criar primeira playlist** e preencha o título, a descrição, a data de publicação e a miniatura.
3. Clique em **Salvar** e depois volte à Importação em massa clicando em **Adicionar sermão** e escolhendo **Importação em massa**.

Veja [Playlists](./playlists.md) para instruções detalhadas sobre como criar e gerenciar playlists.

## Importando do YouTube {#importing-from-youtube}

1. Escolha **YouTube** e digite o seu **ID do canal do YouTube** -- o ID que começa com `UC`, como `UCfiDl90gAfZMkgbeCqX1WiA`. Não é o nome, o identificador (handle) ou a URL do seu canal. No YouTube Studio, abra **Configurações > Canal > Configurações avançadas** e copie o **ID do canal**.
2. Clique em **Buscar** (o botão lê **Buscando...** enquanto trabalha). O B1 lê os vídeos do canal, do mais novo para o mais antigo, até os 250 mais recentes. Se os vídeos não puderem ser carregados ou se o canal não tiver nenhum, aparece "Não foi possível carregar os vídeos. Verifique o ID do canal e tente novamente." ou "Nenhum vídeo foi encontrado para este canal."
3. Uma tabela lista os vídeos, com uma caixa de seleção **Importar** e o **Título** de cada um. Marque a caixa ao lado de cada vídeo que você quer importar.
4. Escolha uma playlist na lista suspensa **Importar para a playlist**.
5. Clique em **Importar**. Você volta à escolha da origem quando ela terminar, e os sermões aparecem na sua biblioteca.

Cada vídeo importado se torna um sermão com seu título, descrição, data de publicação e miniatura, vinculado ao YouTube pelo ID do vídeo. Caracteres especiais nos títulos e descrições, como `&`, apóstrofos e aspas, são importados como foram escritos, e não como códigos como `&amp;`.

:::note
A importação do YouTube não traz a duração de cada vídeo, então esses sermões não têm **Duração total do sermão** até que você os abra e defina uma. Use **Buscar** no formulário **Editar sermão** do sermão para preenchê-la, ou digite-a.
:::

## Importando do Vimeo {#importing-from-vimeo}

1. Escolha **Vimeo** e digite o seu **ID do canal do Vimeo**. A importação lê um *canal* do Vimeo: digite a última parte do endereço do canal; assim, para `vimeo.com/channels/staffpicks`, digite `staffpicks`. Vídeos que estão apenas na sua conta ou em uma vitrine, e não em um canal, não são encontrados; adicione-os primeiro a um canal no Vimeo.
2. Clique em **Buscar**. O B1 lê todas as páginas do canal, do mais novo para o mais antigo. Se o canal não puder ser carregado ou não tiver vídeos, uma mensagem informa isso.
3. Marque os vídeos que você quer em **Importar**, escolha uma playlist em **Importar para a playlist** e clique em **Importar**.

Cada vídeo importado se torna um sermão com seu título, descrição, data de publicação, miniatura e duração, vinculado ao Vimeo pelo ID do vídeo.

## O que esperar depois de importar um vídeo {#what-to-expect-after-a-video-import}

Se você clicar em **Importar** sem escolher uma playlist, aparece "Selecione uma playlist"; sem nenhum vídeo marcado, aparece "Marque pelo menos um vídeo para importar." Clique em **Cancelar** para sair sem importar.

As importações do YouTube e do Vimeo não verificam se um vídeo já está na sua biblioteca. Executar a mesma importação duas vezes cria uma segunda cópia de cada vídeo marcado; por isso, em uma nova execução, marque apenas os vídeos novos, ou remova as cópias extras depois com [Excluir selecionados](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
A importação em massa é ideal para começar quando você está migrando de outra plataforma. Para adicionar sermões individuais daqui em diante, use a página [Gerenciando sermões](./managing-sermons.md).
:::

## Importando episódios de podcast {#importing-podcast-episodes}

Se os seus sermões são publicados como podcast (Spotify for Podcasters / Anchor, Buzzsprout, Podbean e outros), você pode trazer os episódios como sermões em áudio.

1. Escolha **Feed RSS de podcast** e cole o endereço do seu feed no campo **URL do feed do podcast**. Onde encontrá-lo:
   - **Spotify for Podcasters (Anchor)** -- **Configurações** > **Disponibilidade** > **Distribuição RSS**. O endereço tem a forma `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- o link **Feed RSS** no painel do seu podcast.
   - A maioria das outras hospedagens mostra o endereço do feed RSS nas configurações do podcast ou na página de distribuição.
2. Clique em **Buscar**. O nome e a arte do podcast aparecem acima de uma tabela dos seus episódios (**Importar**, **Título**, **Data de publicação**), até os 200 mais recentes. Se o feed não puder ser carregado, não for um feed RSS de podcast ou tiver mais de 5 MB, aparece "Não foi possível carregar o feed. Verifique o endereço e tente novamente."; um feed cujos episódios não têm arquivos de mídia mostra "Nenhum episódio foi encontrado neste feed."
3. Os episódios novos já vêm marcados para você. Os episódios cujo arquivo de áudio já está em um sermão da sua biblioteca são marcados como **Já importado** e não podem ser marcados, para que nada seja adicionado duas vezes.
4. Desmarque os episódios que não quer, escolha uma playlist em **Importar para a playlist** e clique em **Importar**. Sem uma playlist, você verá "Selecione uma playlist"; sem nada marcado, "Marque pelo menos um episódio para importar."

Cada episódio se torna um sermão em áudio: seu título, descrição, data de publicação, arte (a imagem do próprio episódio, ou a do programa) e duração são copiados, e o arquivo de mídia do episódio se torna o **URL do arquivo de áudio** do sermão. O sermão não tem provedor de vídeo. Os membros veem **Ouvir** e **Baixar áudio** nesses sermões no aplicativo B1, e eles são incluídos no seu próprio [feed de podcast](./podcast-feed.md).

A importação é uma cópia única, e não um link ativo para o feed. Quando você publicar novos episódios, volte e execute a importação de novo com o mesmo endereço de feed; apenas os episódios novos são marcados.

:::note
A importação usa o arquivo de mídia anexado a cada episódio como áudio do sermão e não o converte. Se os episódios do seu podcast forem arquivos de vídeo, é melhor adicioná-los pelo YouTube, pelo Vimeo ou pela página [Gerenciando sermões](./managing-sermons.md), para que toquem no player de vídeo.
:::

:::tip
Quer uma lista no seu site ou aplicativo que sempre espelhe o seu podcast, sem importar de novo? Adicione o elemento **Podcast** a uma página no [editor de páginas do site](../website/page-editor.md) e, depois, adicione essa página como uma aba **Página** no seu [aplicativo móvel](../settings/mobile-app.md).
:::

## Artigos relacionados {#related-articles}

- [Gerenciando sermões](./managing-sermons.md) -- Edite os detalhes dos sermões importados
- [Playlists](./playlists.md) -- Crie e gerencie séries de sermões
- [Feed de podcast](./podcast-feed.md) -- Publique seus sermões como um podcast
- [Transmissão ao vivo](./live-streaming.md) -- Configure a transmissão ao vivo dos seus cultos

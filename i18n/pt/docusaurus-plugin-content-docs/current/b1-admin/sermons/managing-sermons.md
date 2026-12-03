---
title: "Gerenciando sermões"
description: "Gerencie sua biblioteca de sermões no B1 Admin: adicione sermões do YouTube, do Vimeo ou do Facebook, busque os detalhes, agende as datas de publicação, anexe áudio de podcast e mova ou exclua sermões em massa."
---

# Gerenciando sermões

<div class="article-intro">

A página Sermões exibe toda a sua biblioteca de sermões. A partir dela, você pode adicionar novos sermões, editar os registros existentes, organizar seu conteúdo por playlist e copiar o endereço do seu feed de podcast. Cada sermão pode apontar para um vídeo hospedado no YouTube, no Vimeo, no Facebook ou em uma URL de incorporação personalizada, e pode ter um arquivo de áudio para o seu podcast.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Crie pelo menos uma [playlist](./playlists.md) para organizar seus sermões
- Tenha em mãos os IDs ou URLs dos seus vídeos no YouTube, no Vimeo ou no Facebook

</div>

## Visualizando sua biblioteca de sermões {#viewing-your-sermon-library}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Sermões**. A página também está disponível em **/sermons**.
2. A página Sermões mostra seus sermões em uma tabela, com a **Playlist** (ou **Nenhuma playlist**), o título (**Sermão**) e a **Data de publicação** de cada um, do mais recente para o mais antigo, com uma contagem como "11 de 11 sermões". Digite na caixa **Pesquisar sermões por título ou playlist...** para filtrar a lista; a contagem é atualizada para mostrar quantos correspondem, e "Nenhum sermão encontrado" aparece quando nenhum corresponde. Suas playlists aparecem em um painel **Playlists** ao lado da tabela (acima dela, no celular), com o painel **Feed de podcast** abaixo dele. Clique no nome de uma playlist para mostrar apenas os sermões dela: a playlist fica destacada, aparece uma etiqueta com o nome dela ao lado da contagem, e a caixa de pesquisa passa a pesquisar somente dentro dessa playlist. Clique na playlist novamente, ou no **×** da etiqueta, para mostrar todos os sermões. Alterar o filtro desmarca os sermões que você tiver selecionado.
3. Passe o mouse sobre a linha de um sermão e clique em **Editar** para visualizar ou editar os detalhes.

Quando a sua biblioteca está vazia, a tabela mostra "Nenhum sermão ainda" com um botão **Adicionar primeiro sermão**, que abre o mesmo formulário de **Adicionar sermão**.

## Adicionando um sermão {#adding-a-sermon}

1. Clique no botão **Adicionar sermão** no canto superior direito e selecione **Adicionar sermão** na lista suspensa. Um formulário **Editar sermão** é aberto acima da lista, com o título **Novo sermão**, o **YouTube** como provedor e uma duração de 90 minutos já preenchida para você.
2. Selecione uma **Playlist** para atribuir o sermão (ou deixe em **Nenhuma**).
3. Escolha o seu **Provedor de vídeo** -- **YouTube**, **Vimeo**, **Facebook** ou **URL de incorporação personalizada**. Recomendamos o YouTube, pois funciona melhor com o sistema B1.
4. Digite o **ID do YouTube**, o **ID do Vimeo**, o **ID do sermão** (Facebook) ou a **URL de incorporação do sermão**. Para YouTube, Vimeo e Facebook você pode colar o link completo do vídeo, e o B1 mantém apenas o ID:
   - YouTube: links como `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...` e links do YouTube Studio `studio.youtube.com/video/.../edit` funcionam. O ID é a sequência de caracteres após `v=`.
   - Vimeo: `vimeo.com/123456789` ou `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL de incorporação personalizada** aceita o endereço completo de um player incorporável e o usa como está.
5. Para YouTube e Vimeo, clique em **Buscar**, ao lado da caixa do ID, para importar automaticamente os detalhes do sermão: o título, a descrição, a data de publicação, a duração e a miniatura. Se os detalhes não puderem ser carregados, aparece "Não foi possível buscar os detalhes deste vídeo. Confira o ID ou preencha os detalhes manualmente." Sermões do Facebook e URLs personalizadas não têm botão **Buscar**; preencha os detalhes manualmente.
6. Faça as alterações que quiser (veja [Detalhes do sermão](#sermon-details)) e clique em **Salvar**. O formulário é fechado e o sermão aparece na lista.

:::tip
Você também pode adicionar uma URL de transmissão ao vivo permanente selecionando **Adicionar URL de transmissão permanente** na lista suspensa **Adicionar sermão**. Isso cria uma conexão permanente com a transmissão ao vivo do seu canal do YouTube, usando o ID do seu canal. Veja [Configurando sua transmissão ao vivo no YouTube](./live-streaming.md#setting-up-your-youtube-live-stream) para mais detalhes.
:::

## Editando um sermão {#editing-a-sermon}

1. Clique em **Editar** em qualquer linha de sermão da sua biblioteca para abrir os detalhes acima da lista. URLs de transmissão ao vivo permanente abrem um formulário **Editar URL de transmissão permanente**, que não tem playlist nem data de publicação.
2. Atualize o título, a data, a descrição, a miniatura, a duração, os links de mídia ou o arquivo de áudio conforme necessário.
3. Clique em **Salvar** para aplicar as alterações, ou em **Cancelar** para fechar o formulário.

Para remover um sermão, abra-o, clique em **Excluir** e confirme "Tem certeza de que deseja excluir este sermão?".

### Adicionando um sermão a outra playlist {#adding-a-sermon-to-another-playlist}

Para listar o mesmo sermão em uma segunda playlist (por exemplo, um sermão que pertence a uma série e também a uma coleção "Melhores momentos"), abra o sermão, clique em **Adicionar a outra playlist**, escolha a playlist na lista suspensa que aparece (a playlist atual do sermão não é oferecida) e clique em **Adicionar**. Isso salva uma cópia do sermão naquela playlist, de modo que alterações posteriores em uma cópia não mudam a outra.

## Excluindo vários sermões de uma vez {#deleting-several-sermons-at-once}

Para limpar sua biblioteca de uma só vez -- por exemplo, depois de uma importação em massa que trouxe vídeos que você não quer --, selecione os sermões e exclua-os juntos:

1. Marque a caixa no início de cada linha de sermão que você quer remover. Para selecionar todos os sermões da lista, marque a caixa na linha de cabeçalho. Se você digitou algo na caixa de pesquisa antes, a seleção inclui apenas os sermões exibidos pela pesquisa.
2. Clique em **Excluir selecionados** acima da tabela. O botão mostra quantos sermões estão selecionados, por exemplo **Excluir selecionados (3)**.
3. Na janela **Excluir sermões selecionados**, confira a quantidade e clique em **Excluir** para confirmar, ou em **Cancelar** para mantê-los.

Uma seleção pode misturar sermões de playlists diferentes e sermões **sem playlist**. Alterar o texto da pesquisa limpa a seleção. Enquanto você tiver um sermão ou uma playlist aberta para edição, as caixas ficam desativadas.

Se alguns sermões não puderem ser excluídos, aparece "Alguns sermões não puderam ser excluídos. Tente novamente." e esses sermões continuam selecionados, para que você possa clicar em **Excluir selecionados** de novo.

:::warning
Excluir sermões não pode ser desfeito. URLs de transmissão ao vivo permanente não têm caixa de seleção e não podem ser excluídas em massa; abra uma delas com **Editar** para removê-la.
:::

## Movendo vários sermões para uma playlist {#moving-several-sermons-to-a-playlist}

Para reorganizar sua biblioteca de uma só vez -- por exemplo, depois de uma importação em massa ou quando você divide uma série longa em duas --, selecione os sermões e mova-os juntos:

1. Marque a caixa no início de cada linha de sermão que você quer mover, ou marque a caixa na linha de cabeçalho para selecionar todos os sermões da lista. Para trabalhar com os sermões de uma playlist, digite o nome dela na caixa de pesquisa antes; a lista passa a mostrar somente os sermões dessa playlist.
2. Clique em **Mover para playlist** acima da tabela. O botão mostra quantos sermões estão selecionados, por exemplo **Mover para playlist (3)**.
3. Escolha uma playlist no menu. Para tirar os sermões da playlist atual, escolha **Nenhuma playlist**.

Uma mensagem como "3 sermões movidos para Serviços de Páscoa" confirma a mudança, a coluna **Playlist** é atualizada e a seleção é limpa. Se a mudança falhar, aparece "Alguns sermões não puderam ser movidos. Tente novamente." e os sermões continuam selecionados para que você possa tentar de novo. URLs de transmissão ao vivo permanente não têm caixa de seleção e não podem ser movidas dessa forma.

## Detalhes do sermão {#sermon-details}

Cada registro de sermão pode incluir:

- **Playlist** -- A série à qual o sermão pertence, ou **Nenhuma**. Um sermão mantém o seu lugar na biblioteca se você excluir depois a playlist dele; nesse caso, ele passa a mostrar **Nenhuma playlist**.
- **Provedor de vídeo** e ID do vídeo -- Onde o vídeo do sermão está hospedado: YouTube, Vimeo, Facebook ou uma URL de incorporação personalizada.
- **Data de publicação** -- Controla quando o sermão fica visível. Um sermão cuja data de publicação é hoje ou anterior (ou que não tem data) aparece imediatamente no seu site, no aplicativo para membros e no feed de podcast; um sermão com data de publicação futura fica oculto em todos os lugares, exceto no B1 Admin, até que essa data chegue -- é assim que você agenda um sermão com antecedência. Sermões sem data mostram **Não agendado** na lista e são ordenados no fim.
- **Duração total do sermão** -- A duração do sermão, informada em **Minutos** e **Segundos**. **Buscar** a preenche para vídeos do YouTube e do Vimeo; sermões trazidos por uma importação em massa do YouTube não têm duração até que você a defina. O aplicativo para membros mostra a duração ao lado do sermão, e os aplicativos de podcast a usam como duração do episódio.
- **Miniatura** -- Uma imagem de visualização exibida na sua biblioteca de sermões, no seu site e no aplicativo. Clique na imagem para recortá-la ou substituí-la; o editor mantém a proporção 16:9 e salva uma imagem de 640x360. Um sermão sem miniatura usa a miniatura da sua playlist.
- **Título** -- O nome do sermão exibido aos visitantes.
- **Descrição** -- Um resumo do conteúdo do sermão.
- **URL do arquivo de áudio (para podcast)** -- Um link direto para **um** arquivo MP3 ou M4A deste sermão. Este não é o lugar para o endereço de um feed de podcast; um feed colado aqui não será reproduzido. Para trazer um podcast inteiro, use a [Importação em massa](./bulk-import.md#importing-podcast-episodes). Cole uma URL ou, depois que o sermão for salvo, clique em **Enviar áudio** para enviar um arquivo MP3 ou M4A (até 25 MB), que preencherá a caixa automaticamente; depois clique em **Salvar**. Sermões com este campo (ou com um link direto para um arquivo de vídeo) preenchido são incluídos no seu [feed de podcast](./podcast-feed.md), e os membros veem **Ouvir** e **Baixar áudio** neles no aplicativo.

## Vinculando ao sermão mais recente {#linking-to-the-latest-sermon}

O seu site da igreja tem um link que sempre abre o sermão mais recente: `/sermons/latest` (por exemplo, `https://suaigreja.b1.church/sermons/latest`). Ele leva ao sermão público com a **Data de publicação** mais recente, então você pode colocá-lo em um menu de navegação, em um boletim ou na assinatura de e-mail uma única vez e nunca precisar atualizá-lo. Se não houver sermões, ele abre a página Sermões. Veja [Sermões](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) para o que os visitantes veem.

## Seu feed de podcast {#your-podcast-feed}

Assim que pelo menos um sermão tiver um arquivo de áudio ou vídeo anexado, o B1 Admin gera automaticamente um feed RSS de podcast para a sua igreja -- não há nada para ativar. Encontre-o no painel **Feed de podcast** ao lado da lista de sermões (abaixo do painel **Playlists**): clique no ícone de cópia para copiar a URL do feed e depois envie essa URL ao Apple Podcasts, ao Spotify ou a qualquer outro diretório de podcasts. Para saber o que o feed contém, de onde vêm o título e a arte da capa e como enviá-lo, veja [Feed de podcast](./podcast-feed.md).

:::info
Sermões que apenas apontam para um player incorporado (como um ID de vídeo do YouTube ou do Vimeo) não aparecem no feed de podcast -- os aplicativos de podcast precisam de um arquivo de mídia direto e baixável. Adicione uma **URL do arquivo de áudio** para incluir um sermão.
:::

## Agendando um sermão para a transmissão ao vivo {#scheduling-a-sermon-for-live-stream}

Depois de adicionar um sermão, você pode fazer com que ele seja exibido na sua página de transmissão ao vivo em um horário de culto:

1. No Menu de atalhos, escolha **Sermões > Horários de transmissão ao vivo**.
2. Adicione ou edite um culto e, em **Configurações de vídeo**, selecione seu sermão na lista suspensa **Sermão**. Deixe em **Sermão mais recente** para sempre exibir o sermão com a **Data de publicação** mais recente.
3. O sermão é exibido no horário agendado do culto (ou antes, se **Iniciar vídeo antecipadamente** estiver definido). Veja [Transmissão ao vivo](./live-streaming.md).

:::info
Para importar vários sermões de uma vez, em vez de adicioná-los um por um, use a ferramenta [Importação em massa](./bulk-import.md) para trazer vídeos diretamente do seu canal do YouTube ou do Vimeo, ou episódios de um feed de podcast.
:::

## Artigos relacionados {#related-articles}

- [Playlists](./playlists.md) -- Organize os sermões em séries
- [Feed de podcast](./podcast-feed.md) -- Publique seus sermões como podcast
- [Transmissão ao vivo](./live-streaming.md) -- Configure sua agenda de transmissão
- [Importação em massa](./bulk-import.md) -- Importe vários sermões de uma vez
- [Sermões (membros)](../../b1-church/content/sermons.md) -- Como os membros assistem e ouvem

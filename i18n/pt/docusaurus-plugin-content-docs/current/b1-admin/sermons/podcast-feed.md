---
title: "Feed de podcast"
description: "Publique seus sermões como podcast pelo B1 Admin: encontre o endereço do seu feed, adicione arquivos de áudio aos sermões, saiba o que o feed inclui e envie-o para o Apple Podcasts ou o Spotify."
---

# Feed de podcast

<div class="article-intro">

O B1 Admin gera automaticamente um feed RSS de podcast para a sua igreja. Qualquer sermão que tenha um arquivo de áudio ou vídeo direto anexado se torna um episódio, para que os membros possam acompanhar os seus sermões no Apple Podcasts, no Spotify ou em qualquer outro aplicativo de podcast. Não há nada para ativar; você só precisa anexar áudio aos seus sermões e entregar o endereço do feed aos diretórios onde deseja aparecer.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Pelo menos um sermão com um **URL do arquivo de áudio** (ou um link direto para um arquivo `.mp3`, `.m4a` ou `.mp4`). Um feed sem episódios é recusado pela maioria dos diretórios.
- Envie o seu **Logotipo para Fundo Claro** em [Aparência](../website/appearance.md#logo-and-branding); ele é usado como a arte do podcast.

</div>

## Encontrando o endereço do seu feed

1. No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Sermões** e clique em **Sermões**.
2. Na coluna da direita, abaixo do painel **Playlists**, encontre o painel **Feed de podcast**. Ele mostra o endereço do seu feed, que termina em `/sermons/rss/` seguido do ID da sua igreja, e a dica "Envie este URL para o Apple Podcasts / Spotify. Somente sermões com um arquivo de áudio ou vídeo são incluídos."
3. Clique no ícone de cópia ao lado do endereço. A mensagem "URL do feed de podcast copiado" confirma que ele está na sua área de transferência.

O feed é público e não exige login, então você pode colá-lo em qualquer aplicativo de podcast para visualizá-lo antes de enviá-lo a algum lugar.

## Quais sermões são incluídos

O feed é montado a partir da sua biblioteca pública de sermões toda vez que um aplicativo de podcast o solicita, por isso está sempre atualizado. Um sermão se torna um episódio quando:

- Tem um **URL do arquivo de áudio**, ou o seu link de vídeo é um arquivo de mídia direto que termina em `.mp3`, `.m4a` ou `.mp4`. Sermões que apenas incorporam um player do YouTube, do Vimeo ou do Facebook ficam de fora, porque os aplicativos de podcast precisam de um arquivo para download.
- Sua **Data de publicação** é hoje ou anterior, ou não tem data de publicação. Um sermão agendado para uma data futura entra no feed nessa data.

Cada episódio traz o **Título**, a **Descrição**, a **Data de publicação**, a **Duração total do sermão** (exibida como duração do episódio) e a **Miniatura** do sermão (usada como arte do episódio). Os episódios são listados do mais novo para o mais antigo.

:::info
URLs de transmissão ao vivo permanentes apontam para um player, e não para um arquivo; por isso ficam de fora do feed.
:::

## Título e arte do feed

O título e o autor do podcast são o nome da sua igreja, conforme definido em [Configurações da igreja](../settings/church-settings.md). A arte do programa é o seu **Logotipo para Fundo Claro**, em **Site > Aparência**; os diretórios de podcast esperam uma arte quadrada de pelo menos 1400x1400 pixels, então um logotipo largo pode ser recusado ou cortado por alguns diretórios. O feed é publicado em inglês, na categoria **Religião e espiritualidade > Cristianismo**.

## Adicionando áudio a um sermão

Há três formas de colocar um arquivo reproduzível em um sermão:

- **Cole um link.** Abra o sermão com **Editar** e cole um link direto para um único arquivo MP3 ou M4A em **URL do arquivo de áudio (para podcast)**, depois clique em **Salvar**. O link deve apontar para o próprio arquivo (normalmente termina em `.mp3` ou `.m4a`), e não para uma página de podcast ou um endereço de feed. Veja [Detalhes do sermão](./managing-sermons.md#sermon-details).
- **Envie um arquivo.** Abra um sermão que já foi salvo, clique em **Enviar áudio** abaixo da caixa **URL do arquivo de áudio**, escolha um arquivo MP3 ou M4A (até 25 MB), e o URL é preenchido para você. Clique em **Salvar**.
- **Importe um podcast existente.** Se os seus sermões já são publicados como podcast em outro lugar, escolha **Adicionar sermão > Importação em massa > Feed RSS de podcast** para trazer os episódios como sermões em áudio de uma só vez. Veja [Importando episódios de podcast](./bulk-import.md#importing-podcast-episodes).

Um sermão pode ter um vídeo (para o seu site e aplicativo) e um arquivo de áudio (para o feed); o feed usa o arquivo de áudio.

## Enviando o seu feed

Cada diretório pede o endereço do feed uma vez e depois o verifica por conta própria, em sua programação, para encontrar novos episódios.

1. **Apple Podcasts** -- Entre no Apple Podcasts Connect, adicione um novo programa com um feed RSS e cole o seu URL do feed. A Apple analisa novos programas antes de listá-los.
2. **Spotify** -- No Spotify for Podcasters, escolha adicionar um podcast que você já hospeda e cole o seu URL do feed; você confirma a propriedade por e-mail.
3. **Outros aplicativos e diretórios** (Amazon Music, Pocket Casts, Overcast e assim por diante) -- Cada um tem uma opção de "adicionar um podcast por RSS" que aceita o mesmo URL.

Depois que você estiver listado, os novos sermões aparecem em cada aplicativo na próxima vez que ele ler o seu feed, normalmente poucas horas depois da data de publicação do sermão.

:::tip
Preencha a **Duração total do sermão** e uma **Miniatura** de formato quase quadrado em cada sermão antes de publicar. Os aplicativos de podcast mostram a duração nas listas de episódios e usam a miniatura como arte do episódio.
:::

## Feed de podcast, importação de podcast e o elemento Podcast

O B1 tem três recursos de podcast que são fáceis de confundir:

- **Feed de podcast** (esta página) publica *os seus* sermões *para fora*, para os aplicativos de podcast.
- **Importação de feed RSS de podcast** em [Importação em massa](./bulk-import.md#importing-podcast-episodes) copia episódios de um podcast que você já publica *para dentro* da sua biblioteca de sermões, como sermões em áudio.
- O elemento **Podcast** no [editor de páginas do site](../website/page-editor.md) exibe episódios de qualquer feed externo em uma página do seu site, sem adicioná-los à sua biblioteca.

## Artigos relacionados

- [Gerenciando sermões](./managing-sermons.md) -- Adicione sermões e anexe arquivos de áudio
- [Importação em massa](./bulk-import.md) -- Importe os episódios de um podcast existente
- [Aparência](../website/appearance.md) -- Envie o logotipo usado como arte do podcast
- [Sermões (membros)](../../b1-church/content/sermons.md) -- Como os membros ouvem os sermões em áudio no aplicativo

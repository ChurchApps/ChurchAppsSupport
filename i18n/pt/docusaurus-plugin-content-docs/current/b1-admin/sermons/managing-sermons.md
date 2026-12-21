---
title: "Gerenciando sermões"
description: "Gerencie sua biblioteca de sermões no B1 Admin: adicione sermões do YouTube, Vimeo ou Facebook, busque seus detalhes, agende datas de publicação, anexe áudio de podcast e mova ou exclua sermões em massa."
---

# Gerenciando sermões

<div class="article-intro">

A página de Sermões exibe toda a sua biblioteca de sermões. A partir dela, você pode adicionar novos sermões, editar entradas existentes, organizar seu conteúdo por série e copiar o endereço do seu feed de podcast. Cada sermão pode ter um link para um vídeo hospedado no YouTube, Vimeo ou Facebook (ou uma URL de incorporação personalizada) e ter um arquivo de áudio para o seu podcast.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa da permissão **Editar cultos** na seção **Conteúdo** da sua função. Veja [Funções e permissões](../settings/roles-permissions.md) se você não tiver acesso.
- Crie pelo menos uma [série](./playlists.md) para organizar seus sermões
- Tenha em mãos os IDs ou URLs dos seus vídeos do YouTube, Vimeo ou Facebook

</div>

## Visualizando sua biblioteca de sermões

1. No B1 Admin, abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de pesquisa no canto superior esquerdo), expanda **Sermões** e clique em **Sermões**. A página também está disponível em **/sermons**.
2. A página de Sermões mostra suas entradas de sermões em uma tabela, com a **Série** de cada sermão (ou **Nenhuma série**), o título (**Sermão**) e a **Data de publicação**, da mais recente para a mais antiga, com uma contagem como "11 de 11 sermões". Digite na caixa **Pesquisar sermões por título ou série...** para filtrar a lista; a contagem é atualizada para mostrar quantos correspondem, e "Nenhum sermão encontrado" aparece quando nenhum corresponde. Suas séries são listadas em um painel **Séries** ao lado da tabela (acima dela, em um celular), com o painel **Feed de podcast** abaixo dele. Clique no nome de uma série para mostrar apenas os sermões dela: a série fica destacada, um marcador com o nome aparece ao lado da contagem, e a caixa de pesquisa então pesquisa dentro dessa série. Clique na série novamente, ou no **×** do marcador, para mostrar todos os sermões. Alterar o filtro limpa os sermões que você tiver marcado.
3. Passe o mouse sobre a linha de um sermão e clique em **Editar** para ver ou editar seus detalhes.

Quando sua biblioteca está vazia, a tabela mostra "Nenhum sermão ainda" com um botão **Adicionar primeiro sermão**, que abre o mesmo formulário de **Adicionar sermão**.

## Adicionando um sermão

1. Clique no botão **Adicionar sermão** no canto superior direito e selecione **Adicionar sermão** no menu suspenso. Um formulário **Editar sermão** abre acima da lista, com o título **Novo sermão**, **YouTube** como provedor e uma duração de 90 minutos já preenchida para você.
2. Selecione uma **Série** para atribuir o sermão (ou deixe em **Nenhuma**).
3. Escolha seu **Provedor de vídeo** -- **YouTube**, **Vimeo**, **Facebook** ou **URL de incorporação personalizada**. Recomendamos o YouTube, pois ele funciona melhor com o sistema B1.
4. Informe o **ID do vídeo no YouTube**, o **ID do Vimeo**, o **ID do sermão** (Facebook) ou a **URL de incorporação do sermão**. Para YouTube, Vimeo e Facebook, você pode colar o link completo do vídeo e o B1 mantém apenas o ID:
   - YouTube: links `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, links móveis `m.youtube.com` e links do YouTube Studio `studio.youtube.com/video/.../edit` funcionam, inclusive links de compartilhamento com texto extra, como `?si=...` no final. O ID é a sequência após `v=` (ou após `/live/` ou `/shorts/`).
   - Vimeo: `vimeo.com/123456789` ou `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **URL de incorporação personalizada** aceita o endereço completo de um player incorporável e o usa como está.
5. Para YouTube e Vimeo, clique em **Buscar** ao lado da caixa de ID para importar automaticamente os detalhes do sermão: o título, a descrição, a data de publicação, a duração e a miniatura. Se os detalhes não puderem ser carregados, aparece "Não foi possível buscar os detalhes desse vídeo. Verifique o ID ou preencha você mesmo." Sermões do Facebook e URLs personalizadas não têm botão Buscar; preencha os detalhes manualmente.
6. Faça as alterações desejadas (veja [Detalhes do sermão](#sermon-details)) e clique em **Salvar**. O formulário fecha e o sermão aparece na lista.

:::tip
Você também pode adicionar uma URL permanente de transmissão ao vivo selecionando **Adicionar URL permanente ao vivo** no menu suspenso **Adicionar sermão**. Isso cria uma conexão persistente com a transmissão ao vivo do seu canal do YouTube usando o ID do seu canal. Veja [Configurando sua transmissão ao vivo no YouTube](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Editando um sermão

1. Clique em **Editar** em qualquer linha de sermão da sua biblioteca para abrir os detalhes acima da lista. URLs permanentes de transmissão ao vivo abrem um formulário **Editar URL permanente ao vivo**, que não tem série nem data de publicação.
2. Atualize o título, a data, a descrição, a miniatura, a duração, os links de mídia ou o arquivo de áudio conforme necessário.
3. Clique em **Salvar** para aplicar suas alterações, ou em **Cancelar** para fechar o formulário.

Para remover um sermão, abra-o, clique em **Excluir** e confirme "Tem certeza de que deseja excluir este sermão?".

### Adicionando um sermão a outra série

Para listar o mesmo sermão em uma segunda série (por exemplo, um sermão que pertence tanto a uma série quanto a uma coleção "Melhores momentos"), abra o sermão, clique em **Adicionar a outra série**, escolha a série no menu suspenso que aparece (a série atual do sermão não é oferecida) e clique em **Adicionar**. Isso salva uma cópia do sermão nessa série, então edições posteriores em uma cópia não alteram a outra.

## Excluindo vários sermões de uma vez {#deleting-several-sermons-at-once}

Para limpar sua biblioteca de uma só vez -- por exemplo, depois de uma importação em massa que trouxe vídeos que você não quer --, selecione os sermões e exclua-os juntos:

1. Marque a caixinha no início de cada linha de sermão que quer remover. Para selecionar todos os sermões da lista, marque a caixinha na linha de cabeçalho. Se você digitou na caixa de pesquisa antes, ela seleciona somente os sermões que a pesquisa está mostrando.
2. Clique em **Excluir selecionados** acima da tabela. O botão mostra quantos sermões estão selecionados, por exemplo **Excluir selecionados (3)**.
3. Na janela **Excluir sermões selecionados**, confira a quantidade e clique em **Excluir** para confirmar, ou em **Cancelar** para mantê-los.

Uma seleção pode misturar sermões de séries diferentes e sermões sem série. Alterar o texto da pesquisa limpa a seleção. Enquanto você tiver um sermão ou uma série aberta para edição, as caixinhas ficam desativadas.

Se alguns sermões não puderem ser excluídos, aparece "Alguns sermões não puderam ser excluídos. Tente novamente." e esses sermões permanecem selecionados, para que você possa clicar em **Excluir selecionados** de novo para tentar outra vez.

:::warning
A exclusão de sermões não pode ser desfeita. URLs permanentes de transmissão ao vivo não têm caixinha e não podem ser excluídas em massa; abra uma delas com **Editar** para removê-la.
:::

## Movendo vários sermões para uma série {#moving-several-sermons-to-a-playlist}

Para reorganizar sua biblioteca de uma só vez -- por exemplo, depois de uma importação em massa ou quando você divide uma série longa em duas -- selecione os sermões e mova-os juntos:

1. Marque a caixinha no início de cada linha de sermão que quer mover, ou marque a caixinha na linha de cabeçalho para selecionar todos os sermões da lista. Para trabalhar com os sermões de uma série, digite o nome dela na caixa de pesquisa primeiro; a lista então mostra apenas os sermões dessa série.
2. Clique em **Mover para série** acima da tabela. O botão mostra quantos sermões estão selecionados, por exemplo **Mover para série (3)**.
3. Escolha uma série no menu. Para tirar os sermões da série atual, escolha **Nenhuma série**.

Uma mensagem como "3 sermões movidos para Cultos da Páscoa" confirma a movimentação, a coluna **Série** é atualizada e a seleção é limpa. Se a movimentação falhar, aparece "Alguns sermões não puderam ser movidos. Tente novamente." e os sermões permanecem selecionados para que você possa tentar de novo. URLs permanentes de transmissão ao vivo não têm caixinha e não podem ser movidas dessa forma.

## Detalhes do sermão {#sermon-details}

Cada entrada de sermão pode incluir:

- **Série** -- A série a que o sermão pertence, ou **Nenhuma**. Um sermão mantém seu lugar na biblioteca se você excluir a série depois; nesse caso, ele mostra **Nenhuma série**.
- **Provedor de vídeo** e ID do vídeo -- Onde o vídeo do sermão está hospedado: YouTube, Vimeo, Facebook ou uma URL de incorporação personalizada.
- **Data de publicação** -- Controla quando o sermão fica visível. Um sermão cuja data de publicação é hoje ou anterior (ou que não tem data) aparece no seu site, no aplicativo de membros e no feed de podcast imediatamente; um sermão com data de publicação futura fica oculto em todos os lugares, exceto no B1 Admin, até que essa data chegue -- é assim que você agenda um sermão com antecedência. Sermões sem data mostram **Não agendado** na lista e são ordenados no final.
- **Duração total do sermão** -- A duração do sermão, informada em **Minutos** e **Segundos**. **Buscar** preenche isso para vídeos do YouTube e Vimeo; sermões trazidos por uma importação em massa do YouTube não têm duração até que você a defina. O aplicativo de membros mostra a duração ao lado do sermão, e os aplicativos de podcast a usam como duração do episódio.
- **Miniatura** -- Uma imagem de prévia exibida na sua biblioteca de sermões, no seu site e no aplicativo. Clique na imagem para recortá-la ou substituí-la; o editor mantém o formato 16:9 e salva uma imagem de 640x360. Um sermão sem miniatura usa a miniatura da sua série.
- **Título** -- O nome do sermão exibido aos visitantes.
- **Descrição** -- Um resumo do conteúdo do sermão.
- **URL do arquivo de áudio (para podcast)** -- Um link direto para **um** arquivo MP3 ou M4A deste sermão. Este não é o lugar para o endereço de um feed de podcast; um feed colado aqui não será reproduzido. Para trazer um podcast inteiro, use a [Importação em massa](./bulk-import.md#importing-podcast-episodes). Você pode colar uma URL ou enviar um arquivo MP3 ou M4A (até 25 MB). Em um sermão novo, escolha o arquivo e clique em **Salvar**: o B1 salva o sermão primeiro, depois envia o arquivo para ele e preenche a caixa. Em um sermão já salvo, escolha o arquivo, clique em **Enviar áudio** para preencher a caixa e depois clique em **Salvar**. Sermões com este campo (ou um link direto para um arquivo de vídeo) preenchido são incluídos no seu [feed de podcast](./podcast-feed.md), e os membros veem **Ouvir** e **Baixar áudio** neles no aplicativo.

## Linkando para o sermão mais recente {#linking-to-the-latest-sermon}

O site da sua igreja tem um link que sempre abre o seu sermão mais recente: `/sermons/latest` (por exemplo, `https://suaigreja.b1.church/sermons/latest`). Ele leva ao sermão público com a **Data de publicação** mais recente, então você pode colocá-lo em um menu de navegação, em um boletim informativo ou em uma assinatura de e-mail uma vez e nunca mais atualizá-lo. Se não houver sermões, ele abre a página de Sermões. Veja [Sermões](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) para o que os visitantes veem.

## Seu feed de podcast {#your-podcast-feed}

Assim que pelo menos um sermão tiver um arquivo de áudio ou vídeo anexado, o B1 Admin gera automaticamente um feed RSS de podcast para a sua igreja -- não há nada para ativar. Encontre-o no painel **Feed de podcast** ao lado da lista de sermões (abaixo do painel **Séries**): clique no ícone de cópia para copiar a URL do feed e envie essa URL para o Apple Podcasts, Spotify ou qualquer outro diretório de podcast. Para saber o que o feed contém, de onde vêm o título e a arte, e como enviá-lo, veja [Feed de podcast](./podcast-feed.md).

:::info
Sermões que apenas apontam para um player incorporado (como um ID de vídeo do YouTube ou Vimeo) não aparecem no feed de podcast -- os aplicativos de podcast precisam de um arquivo de mídia direto e baixável. Adicione uma **URL do arquivo de áudio** para incluir um sermão.
:::

## Agendando um sermão para transmissão ao vivo

Depois de adicionar um sermão, você pode fazê-lo tocar na sua página de transmissão ao vivo em um horário de culto:

1. No menu de atalhos, escolha **Sermões > Horários de transmissão ao vivo**.
2. Adicione ou edite um culto e, em **Configurações de vídeo**, selecione seu sermão no menu suspenso **Sermão**. Deixe em **Sermão mais recente** para sempre tocar o sermão com a **Data de publicação** mais recente.
3. O sermão toca no horário agendado do culto (ou antes, se **Iniciar vídeo antecipadamente** estiver definido). Veja [Transmissão ao vivo](./live-streaming.md).

:::info
Para importar vários sermões de uma vez, em vez de adicioná-los um por um, use a ferramenta [Importação em massa](./bulk-import.md) para trazer vídeos diretamente do seu canal do YouTube ou Vimeo, ou episódios de um feed de podcast.
:::

## Artigos relacionados

- [Séries](./playlists.md) -- Organize sermões em séries
- [Feed de podcast](./podcast-feed.md) -- Publique seus sermões como podcast
- [Transmissão ao vivo](./live-streaming.md) -- Configure sua programação de transmissão
- [Importação em massa](./bulk-import.md) -- Importe vários sermões de uma vez
- [Sermões (para membros)](../../b1-church/content/sermons.md) -- Como os membros assistem e ouvem

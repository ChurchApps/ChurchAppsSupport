---
title: "Navegando pelos sermões no seu site do B1.church"
sidebar_label: "Sermões"
description: "Navegue e assista a sermões gravados da biblioteca da sua igreja no site do B1.church, organizados em séries ou listas de reprodução. Não é necessário login."
---

# Sermões

<div class="article-intro">

A página Sermões permite navegar e assistir a sermões gravados da sua igreja. A biblioteca de sermões da sua igreja é exibida usando a aparência e o layout que ela configurou, então o visual combinará com a identidade da igreja.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Não é necessário login para ver os sermões. A página de Sermões é de acesso público.
- Sua igreja precisa ter adicionado conteúdo de sermões pelo portal administrativo.

</div>

## Navegando pelos sermões no site {#browsing-sermons-on-the-website}

1. Acesse a página **Sermões** pela navegação do site da sua igreja.
2. A página abre em **Listas de reprodução**: um cartão para cada série de sermões da sua igreja, com a imagem e o título.
3. Clique em uma lista de reprodução para ver os sermões dela, cada um com sua imagem e título.
4. Clique em um sermão para reproduzi-lo na página (um sermão sem link de vídeo abre seus detalhes, sem player).

Os botões acima da lista (**Listas de reprodução**, depois o nome da lista, depois o título do sermão) levam você de volta um passo. Sua igreja pode escolher outros layouts para a página de sermões -- uma grade ou lista de sermões, ou o sermão mais recente em destaque no topo -- com um botão **Voltar** depois que você reproduz um. Os sermões podem estar hospedados em vídeo em plataformas como YouTube, Vimeo ou Facebook.

Cada sermão também tem sua própria página em `/sermons/` seguido do ID do sermão, que você pode compartilhar ou salvar nos favoritos. Ela mostra o vídeo (ou um player de áudio, no caso de um sermão somente em áudio), o nome da série, o título, a data e a descrição. Abaixo do player, **Compartilhar** envia o endereço da página ("Link copiado para a área de transferência" se o seu dispositivo não conseguir compartilhar), e um sermão com um **URL do arquivo de áudio** também mostra **Baixar áudio**, que salva o arquivo de áudio com o título do sermão em um toque, mesmo quando o áudio é hospedado pelo seu serviço de podcast em vez de enviado ao B1.

Para sempre chegar ao sermão mais novo, use `/sermons/latest` no site da sua igreja (por exemplo, `https://yourchurch.b1.church/sermons/latest`). Ele abre a página do sermão com a data de publicação mais recente, então o mesmo link continua atualizado toda semana. Se sua igreja ainda não tiver sermões, ele abre a página de Sermões.

Um sermão sem imagem própria mostra a imagem da sua série (lista de reprodução) no lugar, na sua página, nas prévias de link quando a página é compartilhada e no portal de membros.

:::info Feed de podcast
Os sermões da sua igreja também são publicados como um feed de podcast (RSS). Aplicativos de podcast e leitores de feed podem encontrá-lo a partir da página de qualquer sermão. A equipe o configura em [Feed de podcast](../../b1-admin/sermons/podcast-feed.md).
:::

## Sermões no portal de membros {#sermons-in-the-member-portal}

A tela **Sermões** no portal de membros (`/mobile/sermons`) é organizada como uma página com seções:

- **Assistir o mais recente** no topo abre o sermão mais novo. Enquanto sua igreja estiver ao vivo, ele se torna **Assistir ao Vivo** e abre a [transmissão ao vivo](./live-streaming.md).
- **Mais recente** -- o sermão mais novo, com sua imagem, série, data e duração.
- **Ao vivo** -- exibido quando uma transmissão está ao vivo ou começa nas próximas 24 horas, com o horário do próximo culto. Toque nele para abrir a transmissão.
- **Linhas ao vivo** mostram a descrição do sermão do culto com um selo vermelho **Ao vivo** enquanto ele está ao vivo, ou "Próximo culto ·" e o horário caso contrário.
- **Recentes** -- os três próximos sermões. Toque em **Todos os sermões** para ver todos, filtrar por ano com as pílulas de ano (exibidas quando há mais de um ano; **Todos** limpa o filtro) ou pesquisar títulos e descrições de todos os anos ("Nenhum sermão corresponde à sua busca." quando nenhum corresponde).
- **Séries** -- as três séries mais recentes da sua igreja, com a quantidade de sermões de cada uma. Toque em **Todas as séries** para a lista completa, ou toque em uma série para abri-la: a página da série mostra quantos sermões ela tem e lista os sermões do mais novo para o mais antigo, para que o mais recente fique no topo. **Reproduzir desde o início** abre o primeiro sermão (o mais antigo) da série, para que você ainda possa acompanhar uma série de ensinos em ordem.

Toque em um sermão para abri-lo. O nome da série abaixo do título é um link para a série. Toque na imagem ou em **Assistir Sermão** para reproduzi-lo, em **Compartilhar** para enviar o link do próprio vídeo (ou o endereço da página, no caso de um sermão somente em áudio -- "Link copiado para a área de transferência" se o seu dispositivo não conseguir compartilhar), ou em **Abrir Link** para abrir o vídeo no site de origem (desativado quando não há link de vídeo). Um sermão com um **URL do arquivo de áudio** também mostra **Ouvir**, que reproduz o áudio dentro do aplicativo, e **Baixar áudio**, que salva o episódio no seu celular; sermões somente em áudio são marcados como **Áudio** nas listas de sermões. Se a sua igreja publica os sermões como podcast, um administrador pode importar os episódios como sermões em áudio com a [Importação em massa](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), para que o podcast seja reproduzido diretamente na aba Sermões. Reproduzir o vídeo interrompe o áudio, e vice-versa. Abaixo, há uma seção **Sobre** com a descrição e uma lista **Nesta série** com até três outros sermões da série, com um link **Todos da série**.

:::tip
Se você procura uma transmissão ao vivo e não um sermão gravado, consulte a página [Transmissão ao vivo](./live-streaming.md).
:::

## Disponibilidade {#availability}

A página de Sermões está disponível quando sua igreja adicionou conteúdo de sermões pelo portal administrativo. Se você não vir um link **Sermões** na navegação da sua igreja, ela pode ainda não ter esse recurso configurado. Entre em contato com o administrador da sua igreja para mais informações.

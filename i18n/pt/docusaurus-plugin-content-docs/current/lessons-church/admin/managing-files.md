---
title: "Gerenciando arquivos e mídia"
description: "Envie vídeos, slides e materiais imprimíveis para um programa, estudo ou lição do Lessons.church usando pacotes, recursos, variantes, ativos e vídeos externos do Vimeo."
---

# Gerenciando arquivos e mídia

<div class="article-intro">

Todo vídeo, apresentação de slides e material imprimível que uma lição usa fica na aba **Arquivos** de um programa, estudo ou lição. Os arquivos são organizados em pacotes (o ZIP que uma igreja baixa), recursos (um item lógico, como "Vídeo da Lição 1") e nas variantes e ativos que guardam os arquivos em si. Este guia explica a estrutura e como enviar arquivos em cada nível.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Tenha permissões de administrador no Lessons.church (veja a [visão geral da Administração](./index.md))
- Tenha os arquivos prontos: MP4 ou WebM para vídeo, JPEG ou PNG para slides, PDF para materiais imprimíveis

</div>

## Abrindo a aba Arquivos

1. Em **Admin**, selecione um programa na coluna da esquerda. Para trabalhar no nível do estudo ou da lição, clique no cartão do estudo ou na linha da lição.
2. No painel da direita, clique na aba **Arquivos**. O título lê o nome do item seguido de **Arquivos** (por exemplo, "Arquivos da Lição 1").

Os arquivos anexados no nível do programa ficam disponíveis para todas as lições do programa; os arquivos no nível do estudo, para todas as lições do estudo. Anexe um arquivo no nível mais baixo que faça sentido.

## Como os arquivos são organizados

- **Pacote** -- Um grupo nomeado de recursos, por exemplo "Mídia da Lição 1" ou "Materiais imprimíveis". O Lessons.church monta um arquivo ZIP por pacote, e esse ZIP é o que aparece na lista **Downloads** do local, na página da lição.
- **Recurso** -- Um item dentro de um pacote, como "Vídeo de contagem regressiva" ou "Slides do versículo para memorizar". As ações Tocar e Baixar apontam para recursos.
- **Variante** -- Uma versão baixável de um recurso, como o MP4 em resolução máxima ou o PDF. As variantes são oferecidas para download e usadas pelo player quando não há ativos.
- **Ativo** -- Um único slide ou clipe usado somente pelo player. Um recurso com vários ativos de imagem toca como uma apresentação de slides no [Modo apresentador](../presenting/presenter-mode.md); uma ação Tocar pode apontar para um ativo ou para **Todos** eles.
- **Vídeo externo** -- Um vídeo do Vimeo referenciado pelo ID, em vez de enviado. O Lessons.church o transmite e mantém os links de download atualizados.

## Adicionando um pacote

1. Clique no ícone **+** no cabeçalho de Arquivos (**Adicionar pacote ou vídeo externo**) e escolha **Adicionar pacote**.
2. Informe um **Nome do pacote** e clique em **Salvar**.

O pacote aparece em **Pacotes** com uma linha de situação: **Sem ZIP ainda** até que tenha arquivos, **Reconstrução na fila** enquanto o ZIP é gerado, e **ZIP pronto** com a data em que foi montado, o tamanho e um link **Baixar** quando estiver concluído.

## Adicionando um recurso

1. Expanda um pacote e clique no ícone **Adicionar recurso** (+) dele.
2. Escolha o **Pacote** (você pode mover um recurso para outro pacote neste nível ou acima), informe um **Nome do recurso** e defina **Vídeo em loop** como **Sim** somente para loops de fundo que devem se repetir até que o líder avance.
3. Clique em **Salvar**. O recurso aparece dentro do pacote.

## Adicionando variantes e ativos

Expanda um recurso e clique no ícone **Adicionar variante ou ativo** (+). O menu oferece:

- **Adicionar variante (para download/player)** -- Abre **Editar variante**. Informe um **Nome da variante** (por exemplo, "PDF" ou "1080p"), defina **Oculta** como **Sim** se o arquivo deve ser usado pelo player, mas não listado para download, clique em **Escolher arquivo**, selecione o arquivo e clique em **Salvar**. A barra de progresso do envio é executada e depois a variante é salva.
- **Adicionar ativo (somente para o player)** -- Abre **Editar ativo**. Informe a **Ordem** e o **Nome do ativo**, escolha o arquivo e salve. O formulário reabre para que você adicione o próximo slide; clique em **Cancelar** quando terminar.
- **Adicionar ativos em massa** -- Abre **Adicionar ativos em massa**. Clique em **Escolher arquivos**, selecione várias imagens de uma vez e clique em **Salvar**. Cada arquivo vira um ativo com o nome do próprio arquivo, numerado depois dos ativos já existentes.

Clique no nome de uma variante ou de um ativo para renomeá-lo, substituir o arquivo ou excluí-lo.

:::tip
Para uma apresentação de slides, exporte os slides como JPEGs numerados e use **Adicionar ativos em massa**. O Lessons.church os ordena pela ordem que você selecionou; por isso, nomeie-os 01, 02, 03 antes de enviar.
:::

## Adicionando um vídeo externo

1. Clique no ícone **+** no cabeçalho de Arquivos e escolha **Adicionar vídeo externo (Beta)**.
2. Informe um **Nome do vídeo**, deixe o **Provedor** em **Vimeo**, cole o **ID do vídeo** do Vimeo (o número na URL do vídeo) e defina **Vídeo em loop** se ele deve se repetir.
3. Clique em **Salvar**. O vídeo aparece em **Vídeos externos** e pode ser escolhido como um **Recurso** para ações Tocar, quando é transmitido a partir do Vimeo.

## Reconstruindo um ZIP

O ZIP de um pacote é reconstruído em segundo plano quando os seus arquivos mudam. Se uma igreja relatar um download desatualizado, clique no ícone **Reconstruir ZIP** (atualizar) do pacote. Uma mensagem confirma que a reconstrução foi colocada na fila; ela normalmente termina em alguns minutos.

## Excluindo

Abra um pacote, recurso, variante ou ativo e use o botão de excluir dele. Excluir um pacote ou recurso remove tudo o que há dentro dele, então a confirmação avisa antes de prosseguir.

## Artigos relacionados

- [Montando o conteúdo do local](./sections-roles-actions.md) -- Aponte as ações Tocar e Baixar para estes recursos
- [Downloads e materiais](../presenting/downloads.md) -- Como as igrejas veem os pacotes que você publica
- [Gerenciando complementos](./managing-add-ons.md) -- Mídia compartilhada entre todos os programas

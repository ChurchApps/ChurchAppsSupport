---
title: "Gerenciando Programas"
description: "Crie e edite programas do Lessons.church na administração: imagem, situação ao vivo, slug, descrições, seção Sobre, trailer, categorias, arquivos, estatísticas e cache."
---

# Gerenciando Programas

<div class="article-intro">

Programas são os contêineres de nível superior para currículo no Lessons.church. Um programa representa uma série completa de currículo -- por exemplo, "Ark Kids" ou "Youth Foundations". Este guia abrange a criação, edição e organização de programas na área de administração.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Tenha permissões de administrador no Lessons.church (veja a [Visão geral da Administração](./index.md))
- Prepare o nome do programa, as descrições e uma imagem em miniatura 16:9

</div>

## Criando um Programa

1. Abra **Administração**. A página **Gerenciamento de Programas** abre em **Programas**.
2. Clique em **Adicionar Programa** no cabeçalho da página (ou no ícone **+** no topo da coluna **Programas**).
3. Preencha o formulário **Adicionar Programa** no painel à direita:
   - **Imagem do Programa** -- Clique na caixa da imagem, clique em **Enviar**, escolha uma foto, ajuste o recorte 16:9 e clique em **Atualizar**. A imagem recortada é salva em 1280x720 quando você salva o programa.
   - **Ao vivo** -- **Não** mantém o programa oculto do site público enquanto você o monta; mude para **Sim** para publicá-lo.
   - **Nome do Programa** -- Obrigatório. O nome de exibição (por exemplo, "Ark Kids").
   - **Slug da URL** -- Um identificador amigável para URL (por exemplo, "ark-kids"). A prévia **URL do Programa** abaixo mostra o endereço resultante. Se outro programa já usar o slug, um aviso o identifica; altere o slug ou pressione **Salvar** novamente para mantê-lo.
   - **Descrição em uma linha** -- O resumo curto exibido nas listagens e na faixa da página inicial.
   - **Descrição** -- A descrição completa exibida acima dos estudos na página do programa. Aceita Markdown.
   - **Seção Sobre** -- Informações sobre o provedor. Aparece em **Sobre** na barra lateral de cada lição do programa.
   - **URL de incorporação do vídeo** -- Um endereço de incorporação, como `https://www.youtube.com/embed/...` ou `https://player.vimeo.com/video/...`. Quando informado, a página do programa mostra um botão **Assistir ao trailer**.
4. Clique em **Salvar**.

Seu novo programa aparece na coluna **Programas** e, quando estiver ao vivo e tiver estudos e lições ao vivo, no site público.

## Editando um Programa

1. Clique no programa na coluna **Programas**. O formulário **Editar Programa** dele abre no painel.
2. Atualize qualquer um dos campos e clique em **Salvar**, ou em **Cancelar** para descartar as alterações.
3. Para remover o programa, clique no botão **Excluir programa** (lixeira) e confirme. Um programa que ainda tenha estudos ou arquivos não pode ser removido; exclua-os primeiro.

## Organizando Estudos Dentro de um Programa

Com um programa selecionado, a coluna do meio lista os estudos dele como cartões com a quantidade de lições. Clique em **Adicionar Estudo** para criar um, ou clique em um cartão para expandir as lições dele e editá-lo. Veja [Gerenciando Estudos](./managing-studies.md) para detalhes.

## Categorias de Estudo

Se seu programa tem muitos estudos, agrupe-os em **categorias** que aparecem como abas na página pública do programa. Clique em **Editar Categorias** no cabeçalho de **Editar Programa** para abrir a página de categorias. Veja [Categorias de Estudo](./study-categories.md).

## Arquivos no Nível do Programa

Clique na aba **Arquivos** no painel do programa para anexar pacotes, recursos e vídeos externos que se aplicam ao programa inteiro -- um documento de escopo e sequência, um manual do voluntário ou um vídeo de contagem regressiva que toda lição exibe. Qualquer local do programa pode usá-los. Veja [Gerenciando Arquivos e Mídia](./managing-files.md).

## Estatísticas

Clique no ícone **Ver estatísticas** ao lado de **Adicionar Estudo** para abrir as estatísticas de download do programa. Veja [Estatísticas](./statistics.md).

## Limpando o Cache

As páginas públicas ficam em cache por até uma hora. Salvar um programa limpa o cache automaticamente; se uma alteração ainda não aparecer, clique em **Limpar Cache** no cabeçalho da página. Uma mensagem confirma **Cache limpo**.

:::tip
Escolha um nome descritivo para o programa e escreva uma descrição em uma linha clara. Esta é a primeira coisa que as igrejas veem ao navegar pela biblioteca de currículo, então um bom resumo ajuda a decidir se o programa é adequado para suas necessidades.
:::

## Artigos Relacionados

- [Categorias de Estudo](./study-categories.md) -- Agrupe os estudos em abas
- [Gerenciando Estudos](./managing-studies.md) -- Adicione estudos ao programa
- [Gerenciando Arquivos e Mídia](./managing-files.md) -- Arquivos no nível do programa

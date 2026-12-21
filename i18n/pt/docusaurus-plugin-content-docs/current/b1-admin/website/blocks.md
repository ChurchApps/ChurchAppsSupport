---
title: "Blocos reutilizáveis"
description: "Crie blocos reutilizáveis para o site no B1 Admin, como um chamado para ação ou uma faixa de contato, depois coloque-os em várias páginas e atualize todas as cópias em uma única edição."
---

# Blocos reutilizáveis

<div class="article-intro">

Blocos são trechos de conteúdo do site que você cria uma vez e reutiliza em quantas páginas quiser -- um banner de chamada para ação, uma faixa de contato ou um painel com os horários dos cultos. Quando você edita um bloco, todas as páginas que o utilizam exibem a alteração.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de permissão para editar o conteúdo do site
- O editor de blocos é o mesmo editor em tela cheia usado para as páginas, então um computador ou tablet é mais fácil, embora ele também funcione em celular

</div>

## Abrindo os blocos {#opening-blocks}

1. No B1 Admin, abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo) e expanda **Site**.
2. Clique em **Blocos**. A página **Blocos reutilizáveis** lista cada bloco com o seu **Nome** e o seu **Tipo**.

Se a sua igreja tiver mais de um site, use o seletor de sites no topo da página para ver os blocos de cada site. O rodapé do seu site também é um bloco, mas ele é editado em **Rodapé do site**, na página [Aparência](./appearance.md), e não aparece listado aqui.

## Adicionando um bloco {#adding-a-block}

1. Clique em **Adicionar bloco**.
2. Digite um **Nome** que a sua equipe reconheça.
3. Escolha o **Tipo de bloco**:
   - **Elemento(s)** -- um ou mais elementos (texto, imagens, botões etc.) que você solta dentro de uma seção de uma página.
   - **Seção(ões)** -- uma ou mais seções inteiras que você solta em uma página, entre as outras seções dela.
4. Clique em **Salvar**. O bloco aparece na lista.

## Montando o conteúdo do bloco {#building-a-blocks-content}

1. Clique no nome do bloco, ou em **Editar** na linha dele. O bloco abre no [editor de páginas](./page-editor.md) com um rótulo **Bloco** e o nome do bloco na barra de ferramentas, e a área de conteúdo é identificada como **Prévia do bloco**.
2. Adicione e estilize o conteúdo da mesma forma que faria em uma página:
   - Para um bloco de **Seção(ões)**, adicione uma ou mais seções (a partir de um modelo ou em branco) e preencha-as.
   - Para um bloco de **Elemento(s)**, não há seções para adicionar. Clique em **Adicionar conteúdo** e arraste os elementos diretamente para a área **Prévia do bloco**; o layout do próprio bloco vem da seção em que ele é colocado em cada página.
3. Clique em **Sair** na barra de ferramentas para voltar à lista de Blocos. As alterações no bloco passam a valer em todas as páginas que o utilizam assim que forem salvas; os blocos não têm um fluxo próprio de rascunho e publicação.

## Usando um bloco em uma página {#using-a-block-on-a-page}

1. Abra uma página no [editor de páginas](./page-editor.md) e clique em **Adicionar conteúdo**.
2. Selecione a aba **Blocos** no painel **Adicionar elementos**. (A aba só aparece quando você tem pelo menos um bloco.)
3. Arraste o bloco para a página: um bloco de elementos (o ícone de widgets, descrito como **Bloco de elemento reutilizável**) para dentro de uma seção, ou um bloco de seção (o ícone de linhas empilhadas, **Seção reutilizável**) entre seções.

A página exibe o conteúdo atual do bloco. Para alterá-lo, edite o próprio bloco na página **Blocos**; todas as páginas que o utilizam serão atualizadas. Ao selecionar um bloco colocado em uma página, as suas configurações mostram apenas um menu suspenso **Bloco**, para trocar por outro bloco.

Você também pode transformar uma seção existente em um bloco: abra as configurações da seção e clique em **Converter para** (veja [Estilos de seção](./page-editor.md#section-styles)). Isso copia a seção para um novo bloco de seção e deixa a original na página. Blocos de elementos também podem ser exibidos pelo elemento **Transmissão** quando você não está ao vivo -- defina o seu **Conteúdo offline** como **Bloco**.

## Seu rodapé do site é um bloco {#your-site-footer-is-a-block}

O rodapé na parte inferior de cada página **Cabeçalho e rodapé** é um bloco especial que não aparece na lista de Blocos. Abra-o em **Rodapé do site**, em [Aparência](./appearance.md#site-footer), ou pelo menu **Mais** (⋮) do editor, com **Editar rodapé do site** enquanto edita qualquer página. Na primeira vez que você o abrir, o B1 cria para você um bloco vazio chamado **Rodapé do site**; até que você adicione seções a ele, o seu site mostra um rodapé padrão com o logotipo para fundo escuro, o nome da igreja e o endereço.

## Renomeando ou excluindo um bloco {#renaming-or-deleting-a-block}

1. Clique em **Renomear** na linha do bloco.
2. Altere o **Nome** ou o **Tipo de bloco** e clique em **Salvar**, ou clique em **Excluir** e confirme para remover o bloco permanentemente.

:::warning
As páginas que usam um bloco excluído deixam de exibir o conteúdo dele. Verifique as suas páginas antes de excluir um bloco que esteja em uso.
:::

## Artigos relacionados {#related-articles}

- [Usando o editor de páginas](./page-editor.md) -- Adicione seções e elementos a páginas e blocos
- [Gerenciando páginas](./managing-pages.md) -- Crie e organize as páginas do seu site
- [Aparência](./appearance.md) -- Edite o rodapé do seu site e os estilos gerais do site

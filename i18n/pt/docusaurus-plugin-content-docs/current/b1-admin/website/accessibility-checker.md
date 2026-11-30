---
title: "Verificador de acessibilidade"
description: "Execute a verificação de acessibilidade do editor de páginas do B1 Admin para encontrar textos alternativos ausentes, contraste de cores baixo, problemas de ordem de títulos e links vazios antes de publicar."
---

# Verificador de acessibilidade

<div class="article-intro">

O editor de páginas inclui uma verificação de acessibilidade integrada, que analisa a sua página em busca dos problemas mais comuns que impedem visitantes com leitores de tela ou baixa visão de usá-la. Ela é executada sobre o conteúdo do editor, aponta a seção que precisa de atenção e informa o que alterar.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Abra uma página ou um bloco no [editor de páginas](./page-editor.md)
- Você precisa da permissão **Editar conteúdo** (content.edit)

</div>

## Executando a verificação

1. Na barra de ferramentas do editor, clique no ícone **Verificar acessibilidade** (a figura com os braços estendidos, à direita de **Adicionar conteúdo**). Quando a página tiver problemas, o ícone exibe um selo laranja com a contagem, e a sua dica diz *N problemas de acessibilidade para revisar*.
2. O painel **Acessibilidade** abre à direita com o subtítulo **Corrija estes itens antes de publicar sua página**. A barra superior mostra os totais como *N erros* e *N avisos*.
3. Os problemas são agrupados em **Página inteira** (problemas que pertencem à página como um todo, como um H1 ausente) e depois em **Seção 1**, **Seção 2** e assim por diante, na ordem da página. Cada problema mostra uma etiqueta de regra -- **Texto alternativo ausente**, **Contraste baixo**, **Ordem dos títulos** ou **Texto de link vazio** -- e uma frase explicando exatamente o que corrigir.
4. Clique no ícone **Mostrar na página** (mira) ao lado do título de uma seção para rolar o editor até essa seção e destacá-la.
5. Corrija o problema nas configurações da seção ou do elemento e clique em **Salvar**. O painel verifica a página novamente enquanto você trabalha; quando não resta nada, mostra **Nenhum problema de acessibilidade encontrado** com a nota *As imagens têm texto alternativo, as cores atendem aos mínimos de contraste e os títulos estão em ordem.*

Clique no **X** no cabeçalho do painel para fechá-lo. O selo no ícone da barra de ferramentas continua mostrando a contagem atual enquanto você edita.

## O que é verificado

### Texto alternativo ausente (erro)

O texto alternativo é o que um leitor de tela fala no lugar de uma imagem. O verificador sinaliza:

- Um elemento **Imagem**, **Texto com foto** ou **Card** que tem uma foto, mas um **Rótulo da foto** vazio. Mensagem: *A imagem não tem texto alternativo. Adicione uma descrição para que os leitores de tela possam transmiti-la.*
- Uma foto de **Galeria** sem **Texto alternativo**. Mensagem: *A imagem 2 da galeria não tem texto alternativo.* (com a posição da foto na galeria)

Para corrigir, abra o elemento e descreva a imagem em uma frase curta -- o que ela mostra e por que está ali. Fotos de depoimentos são tratadas como decorativas e não são verificadas.

### Contraste baixo (aviso)

O texto precisa de contraste suficiente em relação ao seu fundo para ser legível. Para cada seção cujo **Fundo** é uma cor específica (um valor hexadecimal, como `#336699`, e não uma amostra da paleta), o verificador compara a **Cor do texto** e a **Cor do título** da seção com ele. Qualquer combinação abaixo da proporção de 4,5:1 é sinalizada, por exemplo: *O texto #EEEEEE sobre o fundo #FFFFFF tem uma proporção de contraste de 1,17:1, abaixo do mínimo de 4,5:1.*

Para corrigir, abra as **Cores** da seção, escolha uma combinação da aba **Sugeridas** (essas combinações são escolhidas por contraste) ou escolha uma cor personalizada mais escura ou mais clara. Seções que usam amostras da paleta ou um fundo de imagem não são verificadas, então garanta você mesmo que elas continuem legíveis -- uma **Cor de sobreposição** escura com uma **Opacidade do fundo** mais alta ajuda o texto a ficar sobre fotos.

### Ordem dos títulos (aviso)

Os títulos oferecem aos usuários de leitores de tela um esquema da página. O verificador lê os títulos dentro de textos, **Texto com foto** e textos de **Card**, e descrições de **Expansível**, na ordem da página, e informa:

- *Esta página não tem um título H1. Adicione um título de nível superior como título da página.* (listado em **Página inteira**)
- *Esta página tem mais de um título H1. Use um único H1 como título da página.*
- *O nível do título pula de H2 para H4. Aumente os níveis de título um de cada vez.*

Para corrigir, abra o elemento de texto e altere o estilo do título na barra de ferramentas de texto enriquecido: um **Título 1** para o título da página, **Título 2** para cada parte principal, **Título 3** abaixo dessas, e assim por diante. Páginas sem título algum não são sinalizadas.

### Texto de link vazio (aviso)

Um link que não tem nada para ler é anunciado apenas como "link". O verificador sinaliza:

- Um link em texto enriquecido sem texto, título ou texto alternativo de imagem dentro dele. Mensagem: *Um link não tem texto legível. Adicione texto para que a finalidade fique clara.*
- Um **Link de botão** que tem uma **URL**, mas nenhum **Texto**. Mensagem: *Este botão leva a /visit, mas não tem um rótulo de texto.* (com a URL do botão)
- Um **Card** que tem um **URL do link**, mas nenhum **Título** e nenhum texto. Mensagem: *Este card leva a /groups, mas não tem título nem texto.* (com a URL do card)

Para corrigir, dê ao botão ou card um rótulo que diga para onde ele leva ("Planeje sua visita" em vez de "Clique aqui"), ou remova o link solto do texto.

:::info
A verificação cobre somente o conteúdo da sua página. A barra de navegação, o rodapé e os elementos que trazem dados da igreja (sermões, grupos, calendários) já são construídos para serem acessíveis. Para blocos, abra o bloco no editor e execute a verificação ali.
:::

## Artigos relacionados

- [Usando o editor de páginas](./page-editor.md) -- Onde a verificação fica e como editar seções e elementos
- [Referência de elementos](./element-reference.md) -- Onde ficam os campos de texto alternativo, título e link de cada elemento
- [Aparência](./appearance.md) -- Escolha uma paleta para todo o site com combinações legíveis

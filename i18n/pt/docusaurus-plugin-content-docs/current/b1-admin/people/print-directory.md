---
title: "Diretório impresso"
description: "Gere um diretório de membros imprimível, agrupado por domicílio, com fotos, dados de contato e aniversários, no formato carta, pelo B1 Admin."
---

# Diretório impresso

<div class="article-intro">

O recurso Diretório impresso gera um diretório de membros formatado e imprimível para a sua igreja. Ele organiza os membros por domicílio, inclui dados de contato e fotos e foi desenhado para ter boa aparência quando impresso em papel carta padrão.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa de uma conta ativa no B1 Admin com permissão para visualizar pessoas.
- As pessoas do seu diretório devem ter fotos e dados de contato preenchidos para obter os melhores resultados.

</div>

## Abrindo o diretório impresso {#opening-the-print-directory}

1. Acesse **Pessoas** no B1 Admin.
2. Clique em **Diretório impresso** no cabeçalho da página Pessoas.
3. O diretório impresso abre em uma nova aba do navegador e carrega os dados do diretório.
4. Escolha o que incluir (veja abaixo) e clique em **Imprimir** na barra no topo da página para abrir a caixa de diálogo de impressão do navegador. Clique em **Fechar** para voltar à página Pessoas sem imprimir.

:::tip
O diretório abre em uma aba separada, para que você possa imprimi-lo sem sair da página Pessoas. Depois que a caixa de diálogo de impressão for fechada, essa aba volta para a página Pessoas, e você pode fechá-la ou continuar trabalhando ali.
:::

### Escolhendo o que incluir {#choosing-what-to-include}

A barra no topo do diretório tem uma caixa **Incluir** para cada tipo de informação: **Fotos**, **Endereço**, **Telefone**, **E-mail**, **Aniversários** e **Aniversário de casamento**. Todas vêm marcadas na primeira vez. Desmarque as que quiser deixar de fora, e a prévia abaixo é atualizada imediatamente. A própria barra não é impressa.

O B1 lembra as suas escolhas neste navegador, então o próximo diretório que você imprimir começa com os mesmos campos.

## O que é incluído {#what-gets-included}

O diretório impresso inclui todos os **membros ativos** da sua igreja. Especificamente:

- Pessoas com situação de membro **Inativo**, **Visitante** ou **Falecido** são excluídas automaticamente.
- Pessoas que **optaram por sair** do diretório são excluídas.
- Todas as demais são agrupadas por **domicílio**.

### Imprimindo apenas os resultados da sua pesquisa {#printing-only-your-search-results}

Depois de fazer uma pesquisa na página Pessoas -- uma pesquisa rápida, uma [Pesquisa avançada](./searching-people.md#advanced-search), uma [Lista salva](./lists.md) ou uma [Pesquisa com IA](./ai-search.md) --, o botão **Diretório impresso** muda para **Imprimir resultados**. Clicando nele, você imprime um diretório apenas com as pessoas dos seus resultados, em vez da igreja inteira, usando o mesmo layout.

Ao imprimir resultados de pesquisa, o filtro de situação de membro acima não se aplica: todas as pessoas pesquisadas são incluídas, mesmo Visitantes ou pessoas Inativas. Pessoas que optaram por sair do diretório continuam de fora. Para voltar a imprimir o diretório completo, limpe a pesquisa primeiro.

## Layout do diretório {#directory-layout}

O diretório impresso tem duas partes:

### Página de capa {#cover-page}

A primeira página inclui:
- O logotipo da sua igreja, se houver um cadastrado
- O nome da sua igreja
- O título "Diretório de membros"
- O ano atual
- A cidade e o estado da sua igreja
- A data de impressão e a contagem de domicílios incluídos

### Listagem de membros {#member-listings}

As páginas seguintes listam os domicílios em ordem alfabética pelo sobrenome. Cada cartão de domicílio mostra:

- **Nome de exibição do domicílio** -- Por exemplo, "Família Silva", "João & Maria Souza", ou apenas o nome da pessoa, no caso de indivíduos. Se o domicílio tiver um nome salvo no B1, esse nome é usado como sobrenome da família. Pai e filho no mesmo domicílio são impressos como uma família ("Família Silva"); "João & Maria Souza" só é usado para dois adultos.
- **Fotos** -- Miniaturas circulares de cada membro do domicílio, com o primeiro nome abaixo. Um membro cujo sobrenome é diferente do sobrenome do domicílio mostra também o próprio sobrenome (por exemplo, "Emma Jones" em "Família Silva").
- **Endereço** -- Logradouro, cidade, estado e CEP
- **Telefone** -- Todos os telefones residenciais, celulares e comerciais do domicílio. Quando há mais de uma pessoa no domicílio, cada número é identificado com o primeiro nome do membro a quem pertence (por exemplo, "Jane: 555-0142"). Um número compartilhado por vários membros é impresso uma única vez, sem nome.
- **E-mail** -- O e-mail de cada membro, identificado da mesma forma
- **Aniversários** -- O primeiro nome e o aniversário (dia e mês) de cada membro
- **Aniversário de casamento** -- Se estiver registrado

Os membros são listados na ordem do domicílio: o **Responsável**, depois o **Cônjuge**, depois os **Filhos** (do mais velho para o mais novo) e, por fim, as demais pessoas do domicílio. Se você desmarcar **Fotos**, os nomes dos membros são listados abaixo do nome do domicílio, a menos que o nome do domicílio já os inclua (como em "João & Maria Souza").

Os domicílios são organizados em **seções alfabéticas** (A, B, C, ...), com um cabeçalho decorativo antes de cada grupo de letra. Dois cartões de domicílio aparecem lado a lado em cada linha.

## Configurações de impressão {#print-settings}

O diretório é formatado para papel **carta** (8,5" × 11") com margens de 0,5 polegada. Quando a caixa de diálogo de impressão do navegador aparecer:

- Mantenha o tamanho do papel em **Carta**
- Ative **Gráficos de fundo** (às vezes chamado de "Imprimir plano de fundo") nas configurações de impressão do navegador, se quiser que os cabeçalhos de seção sejam impressos com a cor deles
- Recomenda-se a orientação retrato

:::info
O diretório respeita as quebras de página. Os cartões de domicílio são impressos dois por linha, e uma linha nunca é dividida entre páginas, então o cartão de uma família sempre fica em uma só página. O cabeçalho de uma letra sempre é impresso na mesma página que os primeiros domicílios abaixo dele.
:::

## Artigos relacionados {#related-articles}

- [Pesquisando pessoas](./searching-people.md) -- filtre o seu diretório antes de imprimir
- [Exportando dados](./exporting-data.md) -- exporte os dados do diretório como planilha
- [Como adicionar pessoas](./adding-people.md) -- adicione ou atualize registros de membros

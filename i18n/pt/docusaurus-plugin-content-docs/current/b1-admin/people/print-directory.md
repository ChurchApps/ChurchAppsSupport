---
title: "Diretório impresso"
description: "Imprima um diretório de membros agrupado por domicílio, escolha quais campos incluir e veja como cada cartão de família é organizado no papel carta."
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
3. O diretório impresso abre em uma nova aba do navegador e carrega o seu diretório, com uma barra de ferramentas no topo.
4. Em **Incluir**, marque os campos que quer em cada cartão de domicílio (veja [Escolhendo o que incluir](#choosing-what-to-include)).
5. Clique em **Imprimir** para abrir a caixa de diálogo de impressão do navegador.

A barra de ferramentas aparece apenas na tela; ela não é impressa. Depois que a caixa de diálogo de impressão for fechada, a aba volta para a página Pessoas. Clique em **Fechar** para voltar à página Pessoas sem imprimir.

:::tip
O diretório abre em uma aba separada, para que você possa imprimi-lo sem sair da página Pessoas.
:::

## Escolhendo o que incluir {#choosing-what-to-include}

A barra de ferramentas tem uma caixa de seleção para cada parte de um cartão de domicílio: **Fotos**, **Endereço**, **Telefone**, **E-mail**, **Aniversários** e **Aniversários de casamento**. Todas estão marcadas na primeira vez que você abre. Desmarque as que quiser deixar de fora; a prévia é atualizada na hora, e o campo é omitido de todos os cartões de domicílio.

O B1 lembra das suas escolhas naquele navegador, então o próximo diretório que você imprimir usa os mesmos campos.

## O que é incluído {#what-gets-included}

O diretório impresso inclui todos os **membros ativos** da sua igreja. Especificamente:

- Pessoas com situação de membro **Inativo**, **Visitante** ou **Falecido** são excluídas automaticamente.
- Pessoas que **optaram por sair** do diretório (**Ocultar-me do diretório de membros** no registro delas) são excluídas. Optar por não receber mensagens respondendo STOP não remove ninguém do diretório.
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

- **Nome do domicílio** -- Uma pessoa sozinha aparece com o próprio nome. Dois adultos sem filhos aparecem como casal, por exemplo "João & Maria Souza". Famílias maiores, e qualquer domicílio com uma criança (inclusive um dos pais com um filho), aparecem como "A Família Silva". Se o domicílio tiver um nome salvo no B1, esse nome é usado para o sobrenome.
- **Fotos** -- Miniaturas circulares de cada membro do domicílio, com o primeiro nome abaixo. Um membro cujo sobrenome é diferente do domicílio mostra o nome completo (por exemplo, "Emma Jones" no domicílio Silva).
- **Nomes** -- Quando **Fotos** está desmarcado, uma linha abaixo do nome do domicílio lista os membros pelo primeiro nome (e pelo sobrenome, quando for diferente), a menos que o nome do domicílio já cite todos.
- **Endereço** -- Logradouro, cidade, estado e CEP
- **Telefone** -- Os telefones residenciais, celulares e comerciais de cada membro, um por linha, com o primeiro nome do membro na frente (por exemplo, "Jane: (555) 123-4567"). Um número que mais de um membro compartilha, como um telefone residencial, é impresso uma vez, sem nome. Um domicílio de uma pessoa imprime os números sem nomes.
- **E-mail** -- O e-mail de cada membro, listado do mesmo jeito que os telefones
- **Aniversários** -- O primeiro nome e o aniversário (dia e mês) de cada membro
- **Aniversário de casamento** -- Se estiver registrado

Os domicílios são organizados em **seções alfabéticas** (A, B, C, ...), com um cabeçalho decorativo antes de cada grupo de letra. Dois cartões de domicílio aparecem lado a lado em cada linha.

Os membros aparecem na mesma ordem do domicílio no registro da pessoa: Responsável, Cônjuge, Filhos e depois os demais, com os mais velhos primeiro.

## Configurações de impressão {#print-settings}

O diretório é formatado para papel **carta** (8,5" × 11") com margens de 0,5 polegada. Quando a caixa de diálogo de impressão do navegador aparecer:

- Mantenha o tamanho do papel em **Carta**
- Ative **Gráficos de fundo** (às vezes chamado de "Imprimir plano de fundo") nas configurações de impressão do navegador, se quiser que os cabeçalhos de seção sejam impressos com a cor deles
- Recomenda-se a orientação retrato

:::info
O diretório respeita as quebras de página. Cada linha de dois cartões de domicílio fica junta em uma mesma página, e os cabeçalhos de seção não são separados dos domicílios que vêm depois deles.
:::

## Artigos relacionados {#related-articles}

- [Pesquisando pessoas](./searching-people.md) -- filtre o seu diretório antes de imprimir
- [Exportando dados](./exporting-data.md) -- exporte os dados do diretório como planilha
- [Como adicionar pessoas](./adding-people.md) -- adicione ou atualize registros de membros

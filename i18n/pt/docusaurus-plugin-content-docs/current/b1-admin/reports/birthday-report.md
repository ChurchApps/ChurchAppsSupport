---
title: "Listas de aniversários e de casamentos"
description: "Monte uma lista de todas as pessoas com aniversário ou data de casamento em determinado mês usando os filtros de busca de Pessoas no B1 Admin, e depois visualize ou exporte as datas."
---

# Listas de aniversários e de casamentos

<div class="article-intro">

Precisa de uma lista de todas as pessoas com aniversário ou data de casamento em determinado mês — para o boletim, os anúncios ou os cartões? A busca de Pessoas pode filtrar sua congregação por **Mês de nascimento** e **Mês de casamento** e mostrar as datas diretamente nos resultados.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Certifique-se de que as datas de nascimento (e de casamento) estão cadastradas no perfil de cada pessoa. Veja [Adicionando pessoas](../people/adding-people.md).
- Você precisa de permissão para visualizar Pessoas. Veja [Funções e permissões](../settings/roles-permissions.md).

</div>

## Obtendo a lista de aniversários de um mês {#getting-a-birthday-list-for-a-month}

1. Abra o [Menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo do B1 Admin), expanda **Pessoas** e clique em **Pessoas**.
2. Abaixo da caixa de busca, clique em **Avançada**.
3. Expanda a seção **Demografia** e marque **Mês de nascimento**, depois escolha o mês.
4. Os resultados são atualizados assim que o filtro é marcado — todas as pessoas que fazem aniversário naquele mês aparecem.
5. Para ver as datas, mude **Visualizar como** para **Tabela**, depois clique no ícone **Selecionar colunas** no cabeçalho da página e ative a coluna **Data de nascimento** (ou **Aniversário (sem ano)** para omitir o ano). Use **Exportar** para baixar a lista como planilha, caso prefira ordená-la ou imprimi-la por lá.

## Obtendo uma lista de casamentos {#getting-an-anniversary-list}

Os mesmos passos — na seção **Demografia**, marque **Mês de casamento** no lugar (ou além) dessa opção, escolha o mês e ative a coluna **Casamento** nos resultados.

## Usos práticos {#practical-uses}

- **Boletins semanais** -- Execute a lista do mês atual e leia os nomes diretamente no boletim.
- **Cartões de aniversário e de casamento** -- Exporte a lista do mês e entregue-a à equipe que escreve os cartões.
- **Marcos** -- Combine com o filtro **Idade** para encontrar aniversários de marcos importantes.

:::tip
As duas listas vêm dos campos de data de nascimento e de casamento do perfil de cada pessoa — se alguém não aparece, basta adicionar a data ao perfil dela.
:::

## O relatório de aniversários por mês {#the-birthdays-by-month-report}

O B1 também tem um relatório pronto, **Aniversários por mês**. Ele não está nos menus, então acesse diretamente **admin.b1.church/reports/birthdays** (salve nos favoritos) -- você precisa de permissão para visualizar Pessoas.

1. No painel **Filtrar relatório**, escolha o **Mês**. Opcionalmente, escolha um **Grupo** para listar apenas os membros de uma turma ou grupo, como uma turma infantil.
2. Clique em **Executar relatório**.
3. A tabela de resultados lista o **Aniversário** e o **Nome** de cada pessoa. Use o ícone de impressão para imprimi-la.

O relatório mostra as mesmas pessoas do filtro **Mês de nascimento** acima, mas como uma tabela simples e imprimível, sem colunas para configurar, o que o torna a escolha mais rápida para uma lista de boletim. A busca de Pessoas é a melhor escolha quando você também quer ver idades, enviar e-mails às pessoas ou salvar a pesquisa como uma [lista](../people/lists.md). O relatório correspondente de casamentos, **Casamentos por mês**, fica em **/reports/anniversaries**; veja [Lista de casamentos](./anniversary-report.md#the-anniversaries-by-month-report).

:::info
Versões anteriores do B1 Admin tinham um link para o relatório de Aniversários no menu. Esse link foi removido, então acesse o relatório pelo endereço dele ou use os filtros de busca de Pessoas descritos acima, que também cobrem casamentos.
:::

---
title: "Saúde dos Grupos"
description: "Verifique a saúde dos grupos no B1 Admin com uma tabela de 90 dias de membros, entradas, saídas, desligamento e presença média, para identificar os grupos que precisam de acompanhamento."
---

# Saúde dos Grupos

<div class="article-intro">

O painel Saúde dos Grupos oferece uma visão geral de como todos os seus grupos estão -- tendências de participação, médias de presença e crescimento ou perda nos últimos 90 dias -- tudo em uma única tabela ordenável.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Você precisa de pelo menos alguns grupos com membros para ver dados relevantes. Veja [Criando Grupos](./creating-groups.md).
- Você precisa da permissão **Ver Membros do Grupo** para abrir a Saúde dos Grupos. A coluna **Presença média** e o gráfico **Tendência de presença** de um grupo também exigem **Ver Resumo de Presença**; sem ela, eles mostram um traço. Veja [Funções e Permissões](../people/roles-permissions.md).
- Os dados de presença vêm das sessões registradas. Veja a seção [Presença](../attendance/index.md).

</div>

## Abrindo a Saúde dos Grupos {#opening-groups-health}

No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Pessoas**, clique em **Grupos** e, em seguida, clique no botão **Saúde dos grupos** no cabeçalho da página. O painel carrega uma tabela com uma linha por grupo.

## Colunas {#columns}

| Coluna | O que mostra |
|--------|--------------|
| **Nome** | O nome do grupo, com link para a página de detalhes do grupo |
| **Categoria** | A categoria do grupo |
| **Membros** | Quantidade atual de membros ativos |
| **Entradas (90d)** | Membros que entraram nos últimos 90 dias |
| **Saídas (90d)** | Membros que saíram nos últimos 90 dias |
| **Desligamento (90d)** | Os membros que saíram nos últimos 90 dias, como percentual do tamanho do grupo 90 dias atrás (membros de hoje, menos os que entraram, mais os que saíram), com uma casa decimal. Um grupo de 20 que perdeu 2 mostra 10%. |
| **Presença média** | A média de pessoas registradas como presentes por sessão nas últimas 13 semanas, com uma casa decimal, ou "-" se o grupo não teve sessões nesse período (ou se você não tem **Ver Resumo de Presença**) |
| **Idade média** | Idade média dos membros com data de nascimento cadastrada, arredondada para o ano inteiro, ou "-" se nenhum tiver data |
| **Mulheres** / **Homens** | Quantos membros são mulheres e quantos são homens |

Só são listados grupos regulares; equipes de culto e ministérios ficam de fora. A tabela começa ordenada pelo nome. Clique em qualquer cabeçalho de coluna para ordenar a tabela por essa coluna. Clique novamente para inverter a ordem. Clique em **Grupos** no topo da página para voltar à lista de Grupos.

## Saúde de Um Grupo {#one-groups-health}

A página de cada grupo tem uma seção **Saúde** com um resumo de uma linha (membros, entradas e saídas nos últimos 90 dias). Clique em **Ver saúde** para abrir a visão de saúde do grupo: os números de **Membros**, **Entradas (90d)**, **Saídas (90d)** e **Desligamento (90d)**, um gráfico de colunas de **Mudanças na composição (12 meses)** com as pessoas que **Entraram** e **Saíram** a cada mês, um gráfico de linhas de **Tendência de presença** com a presença semanal para os grupos que controlam a presença, e gráficos de **Idade** e **Gênero** dos membros. Gráficos sem nada a mostrar exibem "Sem dados". A seção e a visão aparecem para pessoas com **Ver Membros do Grupo**; veja [A Página do Grupo](./group-page.md#health).

## Usando os Dados de Saúde {#using-health-data}

- **Desligamento alto + poucas entradas** — um grupo que está encolhendo e não está repondo os membros perdidos. Vale uma conversa com o líder do grupo.
- **Muitas entradas + presença baixa** — as pessoas estão se inscrevendo, mas não comparecem. Considere um acompanhamento para aumentar o engajamento.
- **Presença média alta** — um grupo saudável e ativo. Pode servir de modelo para outros grupos.

:::tip
Clicar no nome de um grupo leva você diretamente à página de detalhes do grupo, onde pode analisar os membros individuais, os registros de presença e os eventos do calendário.
:::

## Artigos Relacionados {#related-articles}

- [Criando Grupos](./creating-groups.md) — configure os grupos
- [Membros do Grupo](./group-members.md) — gerencie a participação nos grupos
- [Acompanhamento de Presença](../attendance/tracking-attendance.md) — registre as sessões de presença que alimentam este painel

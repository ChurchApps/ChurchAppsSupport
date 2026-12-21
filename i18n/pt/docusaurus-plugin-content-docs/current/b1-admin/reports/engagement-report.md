---
title: "Relatório de engajamento"
description: "Use o relatório de Engajamento do B1 Admin para comparar a presença com o período anterior, ver visitantes de primeira vez que voltaram, identificar pessoas que deixaram de frequentar e acompanhar a participação em grupos e voluntários."
---

# Relatório de engajamento

<div class="article-intro">

O relatório de Engajamento compara um intervalo de datas com o mesmo número de dias imediatamente anterior. Ele mostra quem esteve presente, quem visitou pela primeira vez e voltou, quem esteve presente no período anterior mas não neste, como mudou a participação nos grupos e (para editores de planos) quantas pessoas serviram em cada ministério. Cada lista pode ser aberta para ver as pessoas por trás do número e exportada para uma planilha.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Você precisa das permissões **Ver presença** e **Ver pessoas** ([permissões](../settings/roles-permissions.md)). Sem qualquer uma delas, a aba **Engajamento** não aparece.
- A contagem de **Voluntários** e a tabela **Voluntários por ministério** também exigem **Editar planos**.
- O relatório é gerado a partir de check-ins e presenças registradas, então certifique-se de que a presença esteja sendo [registrada de forma consistente](../attendance/tracking-attendance.md).

</div>

## Gerando o relatório {#running-the-report}

1. Abra o [menu de atalhos](../introduction.md#getting-around-with-the-jump-menu) e escolha **Pessoas > Presença**.
2. Clique em **Todos os anos**, depois escolha a aba **Engajamento** (após **Presença por grupo**).
3. O relatório abre nos últimos 28 dias, terminando hoje. Para mudar o período, defina **De** e **Até** e clique em **Gerar relatório**. O período pode ter de 1 a 366 dias; fora disso, **Gerar relatório** fica desabilitado e o relatório mostra "Escolha um período de 1 a 366 dias."

O cabeçalho mostra o período, seguido de "Comparado com o mesmo número de dias a partir de" e a data de início do período de comparação. Por exemplo, um período de 28 dias é comparado com os 28 dias imediatamente anteriores. Cada pessoa é contada uma vez por data, mesmo que tenha participado de mais de um culto naquele dia.

## Cartões de resumo {#summary-cards}

No topo, uma linha de cartões mostra as contagens do período. Clique em um cartão para listar as pessoas que ele contabiliza.

| Cartão | O que conta |
|---|---|
| **Presentes** | Todos que estiveram presentes pelo menos uma vez no período. O cartão também mostra quantos estiveram presentes no período anterior. |
| **Primeira visita registrada** | Pessoas cuja primeira presença registrada cai no período ("Nenhuma visita anterior registrada"). |
| **Voltaram** | Visitantes de primeira vez que estiveram presentes em mais de uma data no período, com a porcentagem de visitantes de primeira vez que voltaram. |
| **Ausentes neste período** | Pessoas que estiveram presentes no período anterior, mas não neste. |
| **Voluntários** | Pessoas com uma atribuição de serviço aceita em um plano datado do período, em um ministério que não é confidencial. Exibido apenas para pessoas com **Editar planos**. |

Abaixo dos cartões, uma linha informa as famílias: quantas tiveram uma primeira visita registrada no período e quantas delas estiveram presentes em outra data. Membros diferentes de uma mesma família podem ter vindo em visitas diferentes.

Pessoas que foram removidas do seu cadastro ficam de fora de todas as contagens.

## Presença semanal {#weekly-attendance}

O gráfico **Presença semanal** mostra o número de pessoas únicas em cada período de sete dias, contado a partir da data **De** (e não do domingo). O último período pode ter menos de sete dias. Clique em **Exportar semanas** para baixar a data de início e a contagem de cada semana.

## Lista de pessoas {#people-list}

Abaixo do gráfico, a lista do cartão selecionado mostra o nome de cada pessoa, **Dias presentes** no período, **Dias anteriores** no período de comparação e **Última visita no intervalo ou na comparação**. Os nomes são ordenados alfabeticamente e levam ao registro da pessoa.

- Digite em **Buscar pessoa** para filtrar a lista por nome.
- A lista mostra 25 pessoas por vez; clique em **Mostrar mais** para ver as próximas 25.
- Clique em **Exportar pessoas** para baixar a lista que você está vendo, incluindo qualquer filtro de nome, como um arquivo CSV.

## Voluntários por ministério {#ministry-volunteers}

Pessoas com **Editar planos** também veem a tabela **Voluntários por ministério**. Para cada ministério, ela lista **Voluntários** (pessoas com uma atribuição aceita no período), **Anterior** (a mesma contagem para o período de comparação) e a **Variação**, com os maiores ganhos primeiro. Cada pessoa é contada uma vez por ministério. Ministérios confidenciais ficam de fora. Clique em **Exportar ministérios** para baixar a tabela.

## Participação em grupos {#group-participation}

A tabela **Participação em grupos** lista cada grupo que teve sessões de presença em qualquer um dos dois períodos:

- **Pessoas** -- pessoas únicas que estiveram presentes em uma sessão no período.
- **Anterior** -- a mesma contagem para o período de comparação.
- **Variação** -- a diferença, com os maiores ganhos listados primeiro.
- **Sessão de pico** -- o maior número de pessoas em uma única sessão no período.
- **Capacidade** -- a capacidade do grupo, se houver. Quando a sessão de pico atingiu 80% da capacidade ou mais, ela é marcada como **Perto ou acima do limite**.

Os nomes dos grupos levam ao grupo. Grupos confidenciais ficam de fora. Clique em **Exportar grupos** para baixar a tabela.

:::tip
Use **Ausentes neste período** para montar uma lista de acompanhamento com pessoas que deixaram de frequentar, e **Voltaram** para ver se os visitantes de primeira vez estão retornando.
:::

## Artigos relacionados {#related-articles}

- [Relatórios de presença](./attendance-reports.md) -- Tendência de presença, Presença por grupo e Presença por grupo por dia
- [Registro de presença](../attendance/tracking-attendance.md) -- como os dados de presença são coletados
- [Funções e permissões](../settings/roles-permissions.md) -- conceda as permissões de que o relatório precisa

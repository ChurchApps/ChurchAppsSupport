---
title: "Relatórios de presença"
description: "Veja os três relatórios de presença do B1 Admin (Tendência de presença, Presença por grupo e Presença diária por grupo), o que cada um mostra e como executá-los e exportá-los."
---

# Relatórios de presença

<div class="article-intro">

O B1 Admin oferece três relatórios de presença para ajudar você a entender como as pessoas estão se engajando com seus cultos e grupos. Cada relatório oferece uma perspectiva diferente dos seus dados de presença, desde tendências gerais até detalhamentos diários.

</div>

<div class="prereqs">
<h4>Antes de começar</h4>

- Certifique-se de que a presença está sendo [registrada de forma consistente](../attendance/tracking-attendance.md) para os seus cultos e grupos
- Verifique se os seus [grupos](../groups/creating-groups.md) e cultos estão configurados no B1 Admin
- Você precisa das [permissões](../settings/roles-permissions.md) adequadas para acessar os relatórios

</div>

## Tendência de presença {#attendance-trend}

O relatório de Tendência de presença mostra como a presença muda ao longo do tempo nos seus cultos.

1. Acesse diretamente **admin.b1.church/reports/attendanceTrend** no seu navegador (os relatórios não têm entrada no menu de navegação — salvar o endereço nos favoritos é a forma mais fácil de voltar a ele). O mesmo relatório também está na página Presença: clique em **Todos os anos** e depois escolha a aba **Tendência de presença**.
2. Opcionalmente, selecione um **Campus**, **Culto**, **Horário do culto** ou **Grupo** para filtrar os resultados.
3. Defina a **Data inicial** e a **Data final**. Por padrão, o relatório abrange o último ano, de um ano atrás até hoje, e a data final é incluída por completo. Clique em **Executar relatório**.
4. O relatório exibe um gráfico de barras e uma tabela com o total de visitas por semana. Cada semana é identificada pela data do domingo daquela semana, e a coluna **Datas das sessões** da tabela lista as datas reais daquela semana que tiveram presença (por exemplo, "9/27, 9/30").

Este relatório é útil para identificar padrões como quedas sazonais, tendências de crescimento ou o impacto de eventos especiais.

:::tip
A visualização **Todos os anos** da página Presença também tem uma aba **Tendência de contagem**, entre as outras duas, que mostra em gráfico os totais de contagem que você insere manualmente (em vez de check-ins individuais) para cada semana. Ela tem os mesmos filtros de **Campus**, **Culto**, **Horário do culto** e **Grupo**.
:::

## Presença por grupo {#group-attendance}

O relatório de Presença por grupo mostra quem compareceu a cada sessão de grupo em um intervalo de datas.

1. Acesse diretamente **admin.b1.church/reports/groupAttendance** no seu navegador, ou, na página Presença, clique em **Todos os anos** e escolha a aba **Presença por grupo**.
2. Opcionalmente, selecione um **Campus** e um **Culto**.
3. Defina a **Data inicial** e a **Data final**. Por padrão, o relatório abrange do último domingo até hoje, e a data final é incluída por completo.
4. Clique em **Executar relatório**.

Os resultados são agrupados por data da sessão, depois por horário do culto e depois por grupo, com as pessoas que compareceram listadas em cada grupo. Horários de culto, grupos e nomes são ordenados em ordem alfabética. Ao lado do nome de cada pessoa, a coluna **Check-in feito** mostra o horário em que a presença foi registrada (em branco quando não há horário registrado), e a coluna **Situação de membro** mostra a situação dela, como Membro ou Visitante. Sessões de grupos que não se reúnem em um horário de culto também são incluídas; elas aparecem sem horário de culto.

Para baixar uma planilha, clique em **Opções de download** e escolha **Resumo**. O CSV contém:

- Uma linha por membro de cada grupo que se reuniu no intervalo de datas, além de uma linha para cada pessoa que fez check-in no grupo mas não é membro (como um visitante), ordenadas por grupo e depois por nome. Cada pessoa aparece uma única vez por grupo.
- O nome da pessoa e o nome do grupo nas primeiras colunas.
- Uma coluna por sessão datada, nomeada com o culto, o horário do culto e a data (por exemplo, "Domingo - 9:00 AM (2026-09-27)"), com cada pessoa marcada como **presente** ou **ausente**. Uma sessão sem horário de culto é identificada somente pela data. Se dois horários de culto tiverem o mesmo nome na mesma data, a segunda coluna recebe " #2" no nome para que nenhuma seja perdida.

Use este relatório para comparar a presença entre grupos e identificar quais grupos estão crescendo ou precisam de atenção.

## Presença diária por grupo {#daily-group-attendance}

O relatório de Presença diária por grupo (intitulado **Presença do grupo por dia**) mostra, dia a dia, quantas pessoas compareceram a um grupo.

1. Acesse diretamente **admin.b1.church/reports/dailyGroupAttendance** no seu navegador.
2. Use as listas **Campus**, **Culto** e **Horário do culto** para reduzir a lista e depois escolha o **Grupo** que deseja revisar.
3. Execute o relatório. Ele lista todos os dias em que o grupo se reuniu, do mais antigo para o mais recente, com a **Data** e a quantidade de **Participantes** registrada naquele dia.

Este relatório oferece um detalhamento fino, útil para entender variações de uma semana para outra ou para identificar dias específicos com presença incomumente alta ou baixa.

:::tip
Use o relatório de Tendência de presença para uma visão geral e o relatório de Presença diária por grupo quando precisar detalhar datas específicas.
:::

:::info
A visão **Todos os anos** também tem uma aba **Engajamento** que compara um período com o anterior, incluindo visitantes de primeira vez que voltaram e pessoas que deixaram de frequentar. Veja o [Relatório de engajamento](./engagement-report.md).
:::

## Usos práticos {#practical-uses}

- **Planejamento** -- Use as tendências de presença para planejar a disposição dos assentos, a escala de equipe e os recursos dos próximos cultos.
- **Alcance** -- Identifique cedo os padrões de queda na presença para que você possa fazer um acompanhamento com os membros.
- **Relatórios para a diretoria** -- Inclua os dados de presença nos seus relatórios regulares de liderança para mostrar a saúde dos ministérios.
- **Avaliação de eventos** -- Compare a presença antes e depois de eventos especiais para medir o impacto deles.

:::warning
Os dados de presença são registrados pelos processos de grupos e de check-in dos cultos. Se a presença não estiver sendo acompanhada de forma consistente, seus relatórios não refletirão com precisão a participação real. Veja [Acompanhando a presença](../attendance/tracking-attendance.md) para as instruções de configuração.
:::

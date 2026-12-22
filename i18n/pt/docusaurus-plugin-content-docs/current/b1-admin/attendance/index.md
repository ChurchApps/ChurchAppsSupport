---
title: "Presença"
description: "Acompanhe a presença semanal, as salas e os visitantes no B1 Admin e, na página de Presença, configure unidades, horários de culto, contagens totais e o check-in por quiosque."
---

# Presença

<div class="article-intro">

A seção de Presença no B1 Admin oferece uma visão completa de quem está frequentando a sua igreja e de como os seus grupos estão crescendo ao longo do tempo. Desde a configuração de unidades e horários de culto até a análise de tendências e a configuração do autoatendimento, tudo o que você precisa para acompanhar e entender a presença é gerenciado a partir desta página.

</div>

## Visão Geral da Página {#page-overview}

Para abrir a página, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Pessoas** e clique em **Presença**. A página abre com um resumo de **esta semana** (de domingo a sábado).

A coluna da esquerda mostra as datas da semana e o total de pessoas **na sala** -- o total de contagens, se houver contagens lançadas nesta semana, ou, caso contrário, o número de pessoas que fizeram check-in. Abaixo do total, você verá quantas pessoas fizeram check-in, foram contadas e são visitantes, além de uma divisão por culto quando houver mais de um. Se ninguém tiver feito check-in ainda nesta semana, a página informa isso e mostra a última data em que a presença foi registrada (por exemplo, "Último registro em 25 jan 2026: 10").

A área principal da página mostra:

- **Salas** -- cada grupo em que as pessoas fizeram check-in nesta semana, com o número de check-ins (e uma barra de capacidade para os grupos que têm capacidade de check-in). Clique em um grupo para abri-lo, ou clique em **Hoje** ao lado dele para ver quem está nessa sala hoje.
- **Visitantes** -- pessoas que fizeram check-in como visitantes nesta semana. Clique em um nome para abrir o registro dela.
- **Últimas 13 semanas** -- um pequeno gráfico de barras com os check-ins semanais e quantas dessas semanas tiveram check-ins. O link **Todos os anos** abre os relatórios.
- **Contagens totais desta semana** -- contagens lançadas para os cultos desta semana.

### Vendo quem está em uma sala hoje {#seeing-who-is-in-a-room-today}

Clique em **Hoje** ao lado de uma sala na lista **Salas** para abrir uma janela com o nome da sala (por exemplo, "Kids Room 1 hoje"). Ela lista todas as pessoas que fizeram check-in nas sessões dessa sala com data de hoje, da primeira entrada para a última, com um resumo como "12 com check-in, 3 ainda não retiradas" no topo.

Cada linha mostra o nome da pessoa e os [detalhes do check-in](recording-attendance.md#check-in-details): **Check-in às** e, quando houver, **Check-in feito por**, **Check-out às** e **Retirado por**. Se a sala se reunir em mais de um horário de culto hoje, é acrescentada uma coluna **Horário do culto**. Clique em um nome para abrir o registro da pessoa (se você puder ver pessoas). Se ninguém tiver feito check-in na sala hoje, a janela informa: "Ninguém fez check-in nesta sala hoje."

:::tip
Use isto durante um culto para responder "quem ainda está na creche?" de relance: quem não tiver um horário de **Check-out às** ainda não foi retirado.
:::

## Ações {#actions}

A coluna da esquerda também concentra as ações da página. Cada uma delas abre na área principal; clique no link de retorno **Presença** para voltar ao resumo semanal.

### Live Check-in {#live-check-in}

Clique em **Live Check-in** para supervisionar o check-in de um culto em andamento: contagens das salas, capacidade e equipe de voluntários atualizadas a cada 15 segundos, chamadas a um responsável, transferência de uma criança para outra sala, retiradas de hoje, uma lista de evacuação que você pode congelar e imprimir, e a transmissão de emergência. Quem tem **Editar configurações da igreja** também tem a aba **Estações** para gerenciar os tablets de check-in registrados. Veja [Live Check-in](live-check-in.md).

### Configuração {#setup}

Clique em **Configuração** para configurar os elementos básicos do acompanhamento de presença (ela aparece somente para pessoas com a permissão de presença **Editar Cultos**). Aqui você define suas unidades, adiciona cultos e horários de culto a cada unidade (incluindo um horário de check-in opcional para cada horário de culto) e vê quais [grupos](../groups/creating-groups.md) estão atribuídos a esses horários de culto. Os totais de unidades, horários de culto, grupos com e sem agenda e total de grupos aparecem no topo. Você só precisa fazer isso uma vez, mas pode atualizar sempre que sua agenda mudar. Veja [Configuração de Presença](setup.md) para um passo a passo completo.

### Todos os anos (Relatórios) {#all-years-reports}

Clique em **Todos os anos** para abrir os relatórios de presença. As abas no topo alternam entre **Tendência de Presença** (tendências de toda a igreja ao longo do tempo), **Tendência de Contagem Total** (totais de contagem por semana) e **Presença por Grupo** (presença detalhada por grupo). Use os filtros para restringir os resultados por período, unidade ou horário de culto. Veja [Acompanhamento de Presença](tracking-attendance.md) para detalhes sobre o uso de relatórios e filtros.

### Lançar contagem total {#enter-headcount}

Clique em **Lançar contagem total** para registrar um total simples de pessoas para um culto, horário de culto ou grupo, em vez de uma lista nominal. Veja [Lançamento de Contagem Total e Tendência](headcount-entry.md) para detalhes.

### Quiosque {#kiosk}

Clique em **Quiosque** para abrir as configurações do **Tema do Quiosque**, onde você define a imagem de fundo e a tela ociosa do quiosque de check-in. Um link **Check-in por quiosque, QR e etiquetas** leva às [configurações completas do B1 CheckIn](check-in.md), que também abrangem o cadastro de visitantes por QR code e o [editor de etiquetas](labels.md). As cores do quiosque vêm de **Mobile > Tema do Aplicativo**.

## Quem pode ver o quê {#who-sees-what}

A página de Presença mostra cada parte apenas para as pessoas cuja função permite:

| Parte da página | Permissão necessária |
|-----------------|----------------------|
| Total desta semana, **Salas**, **Visitantes**, **Contagens totais desta semana** e as listas de salas de **Hoje** | **Ver Presença** |
| Gráfico **Últimas 13 semanas** | **Ver Resumo de Presença**; **Todos os anos** exige **Ver Presença** |
| **Live Check-in** | **Ver pessoas** mais **Ver presença** ou **Editar presença**. Chamadas, mudanças de sala, correção de tipos e a transmissão de emergência exigem **Editar presença**; a aba **Estações** exige **Editar configurações da igreja** |
| **Lançar contagem total** | **Editar Presença** |
| **Configuração** | **Editar Cultos** |
| **Quiosque** | **Editar Presença** ou **Editar Configurações da Igreja** |

Sem **Ver Presença**, a página mostra apenas o seu título e as ações que você pode usar. O registro de quem compareceu é feito na página de cada grupo e exige **Editar Presença** -- veja [Registro de Presença](recording-attendance.md). Os nomes das permissões são os que aparecem no painel **Editar Permissões**; veja [Configurando permissões](../settings/roles-permissions.md#configuring-permissions).

## Próximos Passos {#next-steps}

- [Configuração de Presença](setup.md) -- configurar unidades, horários de culto e grupos
- [Registro de Presença](recording-attendance.md) -- lançar manualmente a presença de uma sessão de grupo e imprimir as listas de chamada das aulas
- [Acompanhamento de Presença](tracking-attendance.md) -- visualizar tendências e filtrar relatórios
- [Lançamento de Contagem Total e Tendência](headcount-entry.md) -- registrar e exibir em gráfico totais de pessoas sem lista nominal
- [Check-In](check-in.md) -- configurar o autoatendimento nos cultos
- [Live Check-in](live-check-in.md) -- supervisione salas, retiradas e estações durante o culto
- [Segurança no Check-In](checkin-safety.md) -- capacidade das salas, proporção de voluntários, pessoas autorizadas a buscar crianças e chamadas
- [Editor de Etiquetas do Check-In](labels.md) -- criar os crachás e os comprovantes de retirada impressos no check-in

:::tip
Se você estiver configurando a presença pela primeira vez, comece pelo guia de [Configuração de Presença](setup.md) para definir suas unidades e horários de culto. Depois disso, você pode começar a [registrar a presença](recording-attendance.md) manualmente ou configurar o [autoatendimento](check-in.md).
:::

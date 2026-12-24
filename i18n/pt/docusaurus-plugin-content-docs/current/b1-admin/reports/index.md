---
title: "Relatórios"
description: "Encontre e execute os relatórios integrados do B1 Admin de aniversários, tendências de presença, totais de doações e o log de auditoria, de acordo com a seção em que você está."
---

# Relatórios

<div class="article-intro">

O B1 Admin oferece várias formas de extrair dados sobre sua congregação, presença e contribuições. Os relatórios estão integrados às seções relevantes do aplicativo, em vez de existirem em uma única página de Relatórios.

</div>

## Vídeo de treinamento {#training-video}

<YouTube id="WGhXBPTf_Ac" title="Executando relatórios no B1" next="Conectando integrações no B1" nextUrl="/docs/b1-admin/integrations" />

## Onde encontrar os relatórios {#where-to-find-reports}

### Pessoas {#people}
- **[Listas de aniversários e de casamentos](./birthday-report.md)** -- Filtre por Mês de nascimento ou Mês de casamento em **Pessoas → Busca avançada** para obter uma lista de aniversários ou casamentos próximos, ou execute os relatórios **Aniversários por mês** e **Casamentos por mês** por endereço (veja abaixo).

### Presença {#attendance}
- **[Relatórios de presença](./attendance-reports.md)** -- As tendências de presença e os dados de presença por grupo ficam na seção **Presença**.
- **[Relatório de engajamento](./engagement-report.md)** -- Compare um período com o anterior: visitantes de primeira vez que voltaram, pessoas que deixaram de frequentar e participação de grupos e voluntários. Encontrado na aba **Engajamento** em **Presença > Todos os anos**.

### Doações {#donations}
- **[Resumo de doações](./donation-summary.md)** -- Os totais de contribuições e a divisão por fundo ficam na seção **Doações**.

### Configurações {#settings}
- **[Log de auditoria](./audit-log.md)** -- Acompanhe todas as alterações e ações no seu sistema de gestão da igreja (encontrado em **Configurações → Log de auditoria**).

## Executando um Relatório por Endereço {#running-a-report-by-address}

Os relatórios integrados do B1 abrem em **admin.b1.church/reports/`<nome>`**. Eles não têm entrada nos menus, então adicione aos favoritos os que você usa. Cada página de relatório mostra o título e a descrição do relatório, um painel **Filtrar relatório** à direita, com os menus suspensos e as datas do relatório, e um botão **Executar relatório**; os resultados aparecem à esquerda, como tabela ou gráfico, com impressão e **Opções de download** quando o relatório oferece essas opções. Um relatório só carrega para as pessoas com a permissão de que ele precisa.

| Endereço | Relatório | Filtros | Requer |
|---|---|---|---|
| `/reports/birthdays` | **Aniversários por mês** -- todas as pessoas com aniversário no mês escolhido | **Mês**, **Grupo** | Ver Pessoas |
| `/reports/anniversaries` | **Casamentos por mês** -- todas as pessoas com aniversário de casamento no mês escolhido | **Mês**, **Grupo** | Ver Pessoas |
| `/reports/attendanceTrend` | [Tendência de presença](./attendance-reports.md#attendance-trend) -- visitas por semana | Campus, Culto, Horário do culto, Grupo, datas | Ver Presença |
| `/reports/headcountTrend` | **Tendência de contagem** -- os totais de [contagem](../attendance/headcount-entry.md) inseridos manualmente por semana, em gráfico de linhas e tabela | Campus, Culto, Horário do culto, Grupo | Ver Presença |
| `/reports/groupAttendance` | [Presença por grupo](./attendance-reports.md#group-attendance) -- quem compareceu a cada sessão de grupo | Campus, Culto, datas | Ver Presença |
| `/reports/dailyGroupAttendance` | [Presença por grupo por dia](./attendance-reports.md#daily-group-attendance) -- a contagem de um grupo por dia | Campus, Culto, Horário do culto, Grupo | Ver Presença |
| `/reports/donationSummary` | [Resumo de doações](./donation-summary.md) -- totais de doações por fundo | Fundo, datas | Ver Resumos de Doações |
| `/reports/lapsedGivers` | [Doadores Inativos](../donations/donation-reports.md#lapsed-givers) -- pessoas que doaram em um período, mas não desde então | Datas do período | Ver Doações |

O [Relatório de engajamento](./engagement-report.md) não tem endereço próprio; abra-o em **Presença > Todos os anos > Engajamento**. Os relatórios de presença e de doações também podem ser acessados pelas suas próprias seções (**Presença > Todos os anos** e **Doações > Resumo**), que é a forma usual de executá-los.

:::info
Os dados dos relatórios dependem de lançamentos consistentes. Certifique-se de que sua equipe está [registrando a presença](../attendance/tracking-attendance.md), [registrando as doações](../donations/recording-donations.md) e mantendo os [registros de pessoas](../people/adding-people.md) atualizados para obter os resultados mais precisos.
:::

---
title: "Aprovações de Calendário"
description: "Analise solicitações pendentes de reserva de salas e recursos no B1 Admin, verifique conflitos, aprove ou recuse e consulte decisões anteriores em Histórico."
---

# Aprovações de Calendário

<div class="article-intro">

A página de Aprovações é onde os administradores analisam e tomam providências sobre as solicitações pendentes de reserva de salas e recursos, bem como sobre os eventos do calendário que precisam de aprovação antes de serem publicados.

</div>

<div class="prereqs">
<h4>Antes de Começar</h4>

- Configure salas ou recursos com um **Grupo de Aprovação** em [Salas, Recursos e Agendamento](./rooms-resources.md)
- Você precisa da permissão **Editar Conteúdo**, ou de **Resolver Conflitos e Aprovações de Calendário** (ambas na seção **Conteúdo** de [Funções e Permissões](../settings/roles-permissions.md)). Sem **Editar Conteúdo**, o menu **Calendários** não é exibido -- nesse caso, abra as Aprovações pelo link de aprovações pendentes no **Painel** ou pelo e-mail de aprovação.

</div>

## Abrindo as Aprovações {#opening-approvals}

No B1 Admin, abra o [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (a barra de busca no canto superior esquerdo), expanda **Calendários** e clique em **Aprovações**. As solicitações de reserva pendentes e os eventos que aguardam análise são listados aqui. Use os botões **Pendentes** e **Histórico** no topo para alternar entre as solicitações que ainda precisam de uma decisão e as que já foram decididas.

## Solicitações de Reserva {#booking-requests}

Quando alguém reserva uma sala ou recurso que tem um **Grupo de Aprovação**, e essa pessoa não é membro desse grupo, a solicitação aparece na seção **Solicitações de Salas e Recursos**. (Reservas feitas por membros do Grupo de Aprovação são aprovadas automaticamente.) Os membros do Grupo de Aprovação também recebem um e-mail de resumo com as novas solicitações pendentes do grupo deles e um link para esta página; os resumos são enviados a cada meia hora aproximadamente, então um único e-mail pode cobrir várias solicitações. Cada linha mostra:

- O nome e a data/hora do evento
- A sala ou recurso solicitado (com a quantidade, no caso de recursos com várias unidades)
- **Solicitado por**, a pessoa que pediu a reserva, com link para o registro dela
- Um selo de situação indicando se a solicitação tem conflitos

### Indicadores de Conflito {#conflict-indicators}

Se uma solicitação se sobrepõe a outra reserva ou bloqueio da mesma sala ou recurso, a situação exibe um selo **Conflitos**; passe o cursor sobre ele para ver os detalhes. Solicitações sem sobreposição mostram **Sem conflitos**. Analise com atenção as solicitações conflitantes antes de aprovar qualquer uma delas.

### Aprovando ou Recusando {#approving-or-rejecting}

Passe o cursor sobre uma solicitação de reserva e clique em **Aprovar** ou **Recusar**. O solicitante é notificado da decisão (veja [Recusando com um Motivo](#rejecting-with-a-reason)), e uma mensagem "Reserva aprovada." ou "Reserva recusada." confirma a ação. As reservas aprovadas ficam bloqueadas para aquela sala ou recurso durante o evento; as reservas recusadas liberam o horário para outras pessoas.

Cada solicitação de reserva também tem **Editar**, que abre o evento ao qual a reserva pertence, e **Excluir**, que remove apenas aquela solicitação de sala ou recurso depois de você confirmar (o evento em si permanece). Excluir exige a permissão **Editar Conteúdo**. Ambos também aparecem no **Histórico**.

Ao clicar em **Aprovar**, abre-se a caixa **Aprovar reserva**, na qual você também pode publicar o evento na mesma etapa:

1. Marque **Publicar no calendário público** para tornar o evento público no calendário do grupo. Deixe desmarcado para aprovar a reserva sem alterar a visibilidade do evento.
2. Quando **Publicar no calendário público** estiver marcado, você pode, opcionalmente, escolher um calendário curado em **Também adicionar ao calendário** para incluir o evento em um dos seus [calendários curados](./curated-calendar.md). Deixe em **Nenhum** para pular essa etapa. (Esta caixa só aparece se você tiver a permissão **Editar Conteúdo**; **Resolver Conflitos e Aprovações de Calendário** sozinha pode publicar, mas não adicionar a um calendário curado.)
3. Clique em **Aprovar**.

## Recusando com um Motivo {#rejecting-with-a-reason}

Clicar em **Recusar** em uma reserva ou em uma solicitação de evento abre a caixa **Recusar solicitação**, que pergunta "Tem certeza de que deseja recusar esta solicitação?" e oferece a caixa **Motivo (opcional)** (até 500 caracteres).

1. Digite o motivo se quiser que o solicitante saiba por que, por exemplo "O salão está sendo reformado nessa semana; tente a capela." Deixe em branco para enviar somente a decisão.
2. Clique em **Recusar**.

O solicitante recebe uma notificação no aplicativo B1. Sem motivo, ela diz, por exemplo, *Sua solicitação para o Salão de Convivência para "Youth Lock-In" foi recusada.*; com motivo, o texto que você digitou aparece depois da decisão, após dois-pontos. Aprovações enviam a mesma notificação com *aprovada*. A notificação leva à página **Minhas Solicitações** do membro.

## Eventos Pendentes {#pending-events}

Os eventos que os membros solicitam (por exemplo, em **Solicitar um evento** no aplicativo B1) aparecem na seção **Solicitações de Eventos**, com a data, a **Descrição** e **Solicitado por**. Clique em **Aprovar** para publicar o evento: a **Visibilidade** dele é definida como **Pública**, para que apareça no calendário do grupo. Clique em **Recusar** para não aprová-lo; o evento é mantido, mas definido como **Privado**, e o membro é avisado, com o seu motivo se você informar um (veja [Recusando com um Motivo](#rejecting-with-a-reason)). Clique em **Editar** para corrigir os detalhes da solicitação antes de decidir, ou em **Excluir** para removê-la por completo (depois de confirmar).

Quando um membro envia uma solicitação, as pessoas que podem aprová-la recebem uma notificação no B1, por exemplo *Donald Clark solicitou um evento: "Youth Retreat"*, que abre esta página. São as pessoas com a permissão **Editar Conteúdo** ou **Resolver Conflitos e Aprovações de Calendário** (ou os Domain Admins, se ninguém mais tiver essas permissões), sem contar o membro que fez a solicitação.

Solicitações de membros não pertencem a um grupo, então o editor mostra **(sem grupo)** em **Grupo**. Você pode salvar suas alterações sem escolher um grupo ou escolher um se o evento pertencer a um ministério. Os membros também podem informar um **Local** opcional para eventos fora do prédio da igreja, que aparece no campo **Local** do editor.

:::tip
Configure um Grupo de Aprovação em uma sala em [Salas, Recursos e Agendamento](./rooms-resources.md) para exigir aprovação para essa sala. Os grupos com acesso podem então solicitar a sala ao criar eventos, e essas solicitações chegam a esta página.
:::

## Discutindo uma Solicitação com o Solicitante {#discussing-a-request}

Para fazer uma pergunta ou conversar sobre os detalhes antes de decidir, clique em **Discutir** em uma solicitação de evento (em **Pendentes** ou **Histórico**). A janela **Discutir solicitação** mostra o título do evento e quem o solicitou, e contém uma conversa de mensagens entre a equipe do calendário e o membro. Digite sua mensagem e envie. O membro vê a conversa em **Minhas Solicitações** no aplicativo B1 e é notificado quando você responde. Quando uma solicitação tem mensagens, o link mostra quantas são, por exemplo **Discutir (3)**.

- Somente o solicitante e a equipe com a permissão **Editar Conteúdo** ou **Resolver Conflitos e Aprovações de Calendário** podem ler ou publicar na conversa. Ela é separada das notas da equipe sobre o evento, por isso essas notas nunca são mostradas ao membro.
- Quando o membro responde, a equipe que publicou na conversa e quem aprovou ou recusou a solicitação são notificados. A notificação abre esta página com a conversa daquela solicitação já aberta.
- Discutir uma solicitação não a aprova nem a recusa. Use **Aprovar** e **Recusar** quando estiver pronto.

## Escrevendo Suas Próprias Instruções para Solicitações {#request-instructions}

O topo da página **Solicitar um evento** no aplicativo B1 diz "A equipe aprovará cada sala e item." por padrão. Você pode substituir essa linha pelas suas próprias diretrizes de reserva, prazos de aviso ou condições.

1. No [menu Jump](../introduction.md#getting-around-with-the-jump-menu), expanda **Mobile** e clique em **Portal do membro** (a página **Configurações do portal**). Você precisa da permissão **Editar Configurações da Igreja**.
2. Em **Página de solicitação de eventos**, digite seu texto na caixa **Instruções para solicitação de eventos** (até 1.000 caracteres). As quebras de linha são mantidas.
3. Clique em **Salvar** na parte inferior da página.

Os membros veem o seu texto no topo da página na próxima vez que a abrirem. Apague a caixa e salve para voltar à linha padrão. Veja [Solicitando Eventos e Salas](../../b1-church/events/requesting-events.md) para o que os membros veem.

## Alterando Para Quem é uma Solicitação {#changing-who-a-request-is-for}

Se você registrou uma solicitação em nome de um membro, por exemplo quando ele ligou para o escritório, ela aparece com o seu nome. Clique no ícone de troca ao lado do nome em **Solicitado por** (em qualquer seção, em **Pendentes** ou **Histórico**), busque o membro e clique em **Mover para esta pessoa**. A solicitação inteira é movida: a solicitação do evento e todas as reservas de salas e recursos nela. O membro então recebe a notificação de aprovação ou recusa, vê a solicitação em **Minhas Solicitações** no aplicativo B1, e ela aparece na seção de solicitações do registro dele. Mover uma solicitação não altera se ela foi aprovada.

## Histórico {#history}

As solicitações aprovadas e recusadas permanecem na página. Clique em **Histórico** no topo de Aprovações para vê-las; clique em **Pendentes** para voltar às solicitações abertas.

- **Solicitações de Salas e Recursos** lista cada reserva decidida, com o evento, a sala ou recurso, **Solicitado por**, um selo **Aprovada** ou **Recusada** e **Decidido**, que mostra quem tomou a decisão e em que data. As solicitações decididas mais recentemente aparecem primeiro.
- **Solicitações de Eventos** lista cada evento decidido, com a descrição, **Solicitado por**, um selo **Aprovada** ou **Recusada** e **Decidido**, que mostra quem tomou a decisão e em que data. Solicitações de eventos mais antigas, decididas antes de o B1 começar a registrar essa informação, exibem um traço no lugar.

Você pode mudar de ideia pelo Histórico: uma solicitação aprovada tem a ação **Recusar** e uma solicitação recusada tem a ação **Aprovar**. Recusar uma solicitação de evento que você havia aprovado a remove do calendário público. As solicitações de eventos também podem ser editadas ou excluídas aqui.

Clique em um nome em **Solicitado por** para abrir o registro dessa pessoa.

## Artigos Relacionados {#related-articles}

- [Salas, Recursos e Agendamento](./rooms-resources.md) — configure salas e recursos reserváveis
- [Criando Calendários](./creating-calendars.md) — gerencie calendários e eventos
- [Solicitando Eventos e Salas](../../b1-church/events/requesting-events.md) — como os membros enviam solicitações

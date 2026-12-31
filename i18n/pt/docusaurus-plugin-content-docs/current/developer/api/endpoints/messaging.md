---
title: "Endpoints de mensagens"
description: "Referência dos endpoints da API de mensagens do ChurchApps: conversas, regras de acesso a anotações, notificações, lembretes, push na web, envio de SMS, modelos de e-mail e dispositivos."
---

# Endpoints de mensagens

<div class="article-intro">

O módulo de Mensagens gerencia conversas em tempo real, mensagens de chat, notificações push (para aplicativos móveis e push na web do navegador), lembretes agendados, entrega de SMS/e-mail, conexões WebSocket, mensagens privadas, registro de dispositivos e provedores de envio de texto. Ele oferece a camada de comunicação usada por todos os aplicativos do ChurchApps, tanto para o chat de transmissões ao vivo quanto para notificações assíncronas.

</div>

**Caminho base:** `/messaging`

## Conversas {#conversations}

Caminho base: `/messaging/conversations`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/timeline/ids?ids=` | JWT | — | Carrega conversas por IDs separados por vírgula, com a primeira e a última mensagem |
| GET | `/messages/:contentType/:contentId` | JWT | — | Carrega conversas de um conteúdo com mensagens paginadas (`?page=&limit=`) |
| GET | `/posts` | JWT | — | Obtém conversas do tipo post dos grupos do usuário atual. Conversas de mensagens privadas nunca são incluídas |
| GET | `/posts/group/:groupId` | JWT | — | Obtém conversas do tipo post de um grupo específico |
| GET | `/notes/feed?section=&limit=&before=` | JWT | — | Anotações mais recentes de todos os registros, para a página de Anotações do B1 Admin. `section` é `people`, `groups`, `events` ou `workflows` (400 caso contrário); `limit` tem padrão 25 (máximo 100); `before` é o cursor da página anterior. Cada anotação ainda passa pela regra do próprio tipo (permissão de Editar Pessoas / anotações confidenciais, líderes do grupo, visualizadores do evento, visualizadores do cartão de fluxo de trabalho), então quem chama só vê anotações que poderia abrir. O texto da anotação é cortado em 300 caracteres |
| GET | `/eventRequests/counts?eventIds=` | JWT | — | Contagens de mensagens das discussões de solicitações de eventos: uma linha `{ eventId, postCount }` por solicitação que tem uma conversa. Até 200 IDs de eventos separados por vírgula. A equipe do calendário (Content Edit ou Calendários / Administrador) recebe todos os IDs; qualquer outra pessoa recebe somente as solicitações que fez |
| GET | `/current/:churchId/:contentType/:contentId` | Public | — | Obtém ou cria a conversa atual de um conteúdo (descriptografa o contentId automaticamente) |
| GET | `/:churchId/:contentType/:contentId` | Public | — | Carrega conversas por tipo de conteúdo e ID |
| GET | `/:churchId/:id` | Public | — | Carrega uma única conversa pelo ID |
| POST | `/` | JWT | — | Cria ou atualiza conversas (em lote). Para iniciar uma com um `groupId`, quem chama precisa pertencer a esse grupo ou ter `content.edit` |
| POST | `/start` | JWT | — | Inicia uma nova conversa com uma mensagem de comentário inicial. Mesmas regras de `POST /` |
| POST | `/ensure` | JWT | — | Obtém ou cria a sala pública de chat de transmissão ao vivo da igreja de quem chama. Corpo: `{ contentType, contentId }`, em que `contentType` precisa ser `streamingLive`. Retorna a conversa atual desse `contentId`, criando-a (pública, com publicações anônimas permitidas) se não existir. `401` sem um usuário conectado, para qualquer outro `contentType` ou quando `contentId` está ausente |
| DELETE | `/:churchId/:id` | JWT | `content.edit` | Exclui uma conversa |

### Controle de acesso a mensagens privadas {#private-message-access-control}

Conversas com `contentType: "privateMessage"` só podem ser lidas e receber publicações das duas pessoas que estão nelas. Nenhuma permissão concede acesso, inclusive `content.edit`: a equipe não pode ler, editar ou excluir uma mensagem privada ou a sua conversa por nenhuma rota desta página. Essas chamadas recebem `401`, e as rotas que retornam listas deixam de fora as conversas privadas. `GET /current/:churchId/privateMessage/:contentId` sempre retorna `401`; abra uma conversa pelo ID dela em vez disso.

### Controle de acesso às anotações de pessoas {#person-notes-access-control}

Conversas com `contentType: "person"` (a aba Anotações de um registro de pessoa) ou `contentType: "personConfidential"` (a seção de Anotações confidenciais) são controladas em todos os caminhos de leitura e escrita, inclusive nas rotas públicas acima, que retornam `401` para esses tipos de conteúdo. `person` exige a permissão **Pessoas / Editar** da MembershipApi; `personConfidential` exige **Pessoas / Ver anotações confidenciais**. Para chaves de API com escopo, `people:write` cobre ambas as ações (o usuário da chave ainda precisa ter a permissão subjacente da função).

### Controle de acesso às anotações de grupo e evento {#group-and-event-notes-access-control}

Dois outros tipos de conteúdo de anotação são controlados da mesma forma, em todos os caminhos de leitura e escrita (inclusive nas rotas públicas acima), e nunca ficam abertos a publicação anônima:

- **`groupNote`** (`contentId` = ID do grupo) -- o feed de **Anotações do líder** de um grupo. Somente os líderes desse grupo (`leaderGroupIds` no JWT) podem ler ou publicar. Nenhuma permissão de equipe concede acesso, incluindo `content.edit` e as permissões de participação em grupos.
- **`eventNote`** (`contentId` = ID do evento) -- as anotações de um evento do calendário. Equipe com `content.edit` ou **Calendários / Administrador** sempre pode ler e publicar. Caso contrário, o acesso segue o `notesViewRole` (leitura) e o `notesPostRole` (publicação) do evento: `staff` (o padrão, usado quando o campo é `null`) não permite ninguém além da equipe, `leaders` permite os líderes do grupo do evento, e `members` permite os membros e líderes do grupo do evento. Um evento sem `groupId` é restrito à equipe.

### Controle de acesso às anotações de cartões de fluxo de trabalho {#workflow-card-notes-access-control}

Conversas com `contentType: "workflowCard"` (as anotações de um cartão de fluxo de trabalho, em que `contentId` é o ID da tarefa do cartão) só podem ser lidas e escritas por quem pode abrir esse cartão: um usuário com a permissão **Tarefas / Ver** da DoingApi, ou a pessoa ou grupo a quem o cartão está atribuído, criado para ou sobre. Todos os outros recebem `401` em todos os caminhos de leitura, inclusive nas rotas públicas acima. A conversa de um cartão é vinculada por meio do próprio cartão com `POST /doing/tasks/:id/conversation` (corpo `{ "conversationId": "..." }`; a primeira conversa vinculada prevalece), que podem ser chamados pelos editores do cartão e pelo responsável por ele.

### Exemplo: iniciar uma conversa {#example-start-a-conversation}

```
POST /messaging/conversations/start
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "comment": "Welcome to this week's discussion thread!"
}
```

```json
{
  "id": "conv-456",
  "churchId": "church-789",
  "contentType": "group",
  "contentId": "group-123",
  "title": "Weekly Discussion",
  "dateCreated": "2026-02-17T10:00:00.000Z",
  "visibility": "public",
  "allowAnonymousPosts": false,
  "groupId": "group-123"
}
```

## Mensagens {#messages}

Caminho base: `/messaging/messages`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/conversation/:conversationId` | JWT | — | Carrega todas as mensagens de uma conversa |
| GET | `/catchup/:churchId/:conversationId` | Public | — | Carrega todas as mensagens de uma conversa (recuperação pública para o chat ao vivo) |
| GET | `/:churchId/:id` | Public | — | Carrega uma única mensagem pelo ID |
| POST | `/` | JWT | — | Salva mensagens (em lote). Envia atualizações em tempo real e dispara notificações. Uma nova mensagem é sempre salva como a pessoa autenticada, independentemente do `personId` enviado. Atualizar uma mensagem existente exige ser o autor ou ter `content.edit` (somente o autor, em uma mensagem privada); o autor e a conversa não podem ser alterados. `404` quando a mensagem não é encontrada |
| POST | `/send` | Public | — | Envia mensagens (em lote, público). Envia atualizações em tempo real via WebSocket e dispara notificações |
| POST | `/setCallout` | JWT | — | (legado) Transmite em tempo real uma mensagem de destaque. Sem cliente ativo; o chat de transmissões ao vivo não exibe mais destaques |
| POST | `/attachments/uploadUrl` | JWT | Can post to the conversation | Inicia um anexo de chat. Corpo: `{ conversationId, fileName, mimeType, size }`. Um PDF, JPG ou PNG de até 10 MB, somente em conversas `group`, `groupAnnouncement` e `privateMessage`, e somente quando a igreja tiver conectado o Google Drive, o Dropbox ou o OneDrive. Retorna `{ upload, uploadToken, fileName }`; o navegador envia o arquivo para `upload`. `400` com `unsupported_file_type`, `file_too_large`, `storage_not_connected` ou `storage_provider_error`; `401` quando quem chama não pode postar ali; `429` após 60 uploads em uma hora |
| POST | `/attachments` | JWT | Can post to the conversation | Registra o arquivo enviado. Corpo: `{ conversationId, uploadToken, fileName }`. O tamanho e os primeiros bytes são verificados, e um arquivo inválido é removido (`400` `invalid_file`). Retorna `{ id, fileName, fileType, size }`. Coloque um link para `/mobile/attachment/{id}` no site B1 da igreja, no `content` da mensagem |
| GET | `/attachments/:fileId/link` | JWT | Can read the conversation | Obtém `{ url, fileName, fileType }` para abrir um anexo. Os links do Dropbox e do OneDrive têm validade curta. `401` quando quem chama não pode ler a conversa; `404` quando o arquivo não existe mais |
| POST | `/:messageId/reactions` | JWT | Conversation participant | Alterna uma reação com emoji para o usuário atual. Corpo: `{ emoji }`. Adiciona a reação ou a remove quando quem chama já reagiu com esse emoji, e transmite um evento `reaction` para a conversa. Retorna `{ messageId, emoji, added }`. Permitido para os membros de um grupo nos feeds do grupo (inclusive feeds em que não podem publicar), as duas pessoas de uma mensagem privada, anfitriões com `chat.host` no chat de anfitriões, quem pode publicar naquela anotação ou abrir aquele cartão de fluxo de trabalho ou tarefa, qualquer usuário conectado da igreja em uma sala pública de transmissão ao vivo, e a equipe com `content.edit` em qualquer lugar, exceto em mensagens privadas; caso contrário, `401`. `400` sem `emoji`; `404` quando a mensagem ou a sua conversa não é encontrada |
| DELETE | `/:id` | JWT | Author or moderator | Exclui uma mensagem e transmite a exclusão em tempo real. `404` quando a mensagem não é encontrada; `401` quando quem chama não é o autor nem pode moderá-la. Veja [Moderação de mensagens](#message-moderation) |

### Moderação de mensagens {#message-moderation}

Excluir uma mensagem é permitido para:

- o autor da mensagem;
- a equipe com `content.edit` (em qualquer lugar da igreja, exceto em mensagens privadas);
- **líderes de grupo**, para conversas com `contentType` `group` ou `groupAnnouncement` cujo `contentId` seja um grupo que eles lideram (`leaderGroupIds` no JWT).

As discussões de solicitações de eventos (`contentType` `eventRequest`, `contentId` o ID do evento) são lidas e escritas somente pela equipe do calendário (Content Edit ou Calendários / Administrador) e pela pessoa que solicitou o evento. Elas ficam separadas das anotações internas `eventNote` do evento. O solicitante só pode excluir as próprias mensagens; a equipe do calendário pode excluir qualquer mensagem da conversa.

Conversas de anotações de pessoas (`person` / `personConfidential`) nunca são moderadas por líderes — usam as permissões de anotações (`people.edit`, `people.viewConfidentialNotes`).

Líderes podem apenas excluir, não editar: reescrever a mensagem de outro membro continua restrito ao autor e à equipe com `content.edit`.

### Exemplo: enviar uma mensagem {#example-send-a-message}

```
POST /messaging/messages/send

[
  {
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

```json
[
  {
    "id": "msg-001",
    "churchId": "church-789",
    "conversationId": "conv-456",
    "personId": "person-123",
    "displayName": "John Smith",
    "timeSent": "2026-02-17T10:05:00.000Z",
    "content": "Hello everyone!",
    "messageType": "comment"
  }
]
```

## Mensagens privadas {#private-messages}

Caminho base: `/messaging/privatemessages`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | JWT | — | Carrega todas as mensagens privadas do usuário atual (inclui a última mensagem de cada conversa e marca tudo como lido) |
| GET | `/existing/:personId` | JWT | — | Encontra uma conversa privada existente com uma pessoa específica |
| GET | `/:id` | JWT | — | Carrega uma mensagem privada pelo ID (limpa a notificação se for endereçada ao usuário atual) |
| POST | `/` | JWT | — | Envia mensagens privadas (em lote). Dispara notificação push para o destinatário |
| DELETE | `/:id` | JWT | Sender or recipient | Exclui o registro de uma mensagem privada (a linha que liga as duas pessoas à sua conversa). Somente os dois participantes podem chamar isso. Retorna `{ success: true }`. `404` quando não é encontrada; `401` para qualquer outra pessoa |

## Notificações {#notifications}

Caminho base: `/messaging/notifications`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/unreadCount` | JWT | — | Obtém a contagem de notificações não lidas do usuário atual |
| GET | `/my` | JWT | — | Carrega todas as notificações do usuário atual (marca todas como lidas) |
| GET | `/:churchId/person/:personId` | JWT | — | Carrega as notificações de uma pessoa específica |
| GET | `/:churchId/:id` | JWT | — | Carrega uma notificação pelo ID |
| POST | `/` | JWT | — | Cria ou atualiza notificações (em lote) |
| POST | `/create` | JWT | `messaging.admin` | Cria notificações para várias pessoas. Corpo: `{ peopleIds, contentType, contentId, message, link }` |
| POST | `/markRead/:churchId/:personId` | JWT | — | Marca todas as notificações de uma pessoa como lidas |
| POST | `/sendTest` | JWT | — | Envia uma notificação push de teste. Corpo: `{ personId, title }` |
| POST | `/ping` | JWT | `messaging.admin` | Cria uma notificação para uma pessoa na igreja de quem chama. Corpo: `{ personId, contentType, contentId, message }`. Quem chama é registrado como a pessoa que a disparou. Um `churchId` ou `triggeredByPersonId` no corpo não é lido |
| DELETE | `/my` | JWT | — | Exclui todas as notificações do usuário atual. As entradas ocultas que acompanham mensagens privadas não lidas são mantidas |
| DELETE | `/:churchId/:id` | JWT | Own notification or `messaging.admin` | Exclui uma notificação |
| GET | `/groupPreview/:groupId` | JWT | `groupMembers.edit` | Conta quantos membros de um grupo um push alcançaria |
| GET | `/churchPreview` | JWT | `content.edit` | Conta quantas pessoas um push para todos com o aplicativo alcançaria |
| POST | `/group/send` | JWT | `groupMembers.edit` | Envia um push para os membros de um grupo agora |

### Exemplo: criar notificações {#example-create-notifications}

```
POST /messaging/notifications/create
Authorization: Bearer <token>

{
  "peopleIds": ["person-123", "person-456"],
  "contentType": "group",
  "contentId": "group-789",
  "message": "New event posted in your group",
  "link": "/groups/group-789"
}
```

## Notificações agendadas {#scheduled-notifications}

Caminho base: `/messaging/scheduledNotifications`

Pushes agendados com antecedência. `audience` é `church` (todos com o aplicativo; exige `content.edit`) ou `group` (exige `groupMembers.edit` e um `groupId`). O título é limitado a 80 caracteres e a mensagem a 240. Uma linha vencida é enviada pelo temporizador de 1 minuto.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | JWT | `groupMembers.edit` or `content.edit` | Lista as notificações agendadas e as recentes da igreja |
| POST | `/` | JWT | per audience | Cria uma notificação agendada, ou atualiza uma quando `id` é informado. Corpo: `{ id?, audience, groupId?, title, message, link?, imageUrl?, sendAt }`. Atualizar uma que não esteja mais pendente retorna 409 |
| POST | `/:id/sendNow` | JWT | per audience | Envia agora uma notificação pendente. Retorna 409 se já foi enviada, cancelada ou está sendo enviada |
| DELETE | `/:id` | JWT | per audience | Cancela uma notificação pendente, ou remove da lista uma já enviada, com falha ou cancelada. Retorna 409 enquanto estiver sendo enviada |
| DELETE | `/` | JWT | `groupMembers.edit` or `content.edit` | Remove todas as notificações enviadas, com falha e canceladas dos públicos para os quais o usuário pode enviar. Retorna `{ deleted }` |

## Lembretes {#reminders}

Caminho base: `/messaging/reminders`

As definições de lembrete informam ao motor de lembretes quando notificar as pessoas ligadas a uma entidade. `entityType` é `event`, `plan` ou `task`; qualquer outro valor retorna `400`. Uma definição pertence a uma única entidade (`/:entityType/:entityId`) ou a um escopo cujas entidades herdam todas a mesma definição (`/scope/:entityType/:scopeId`, usado para lembretes de escalas por tipo de plano). Salvar uma definição cancela os envios pendentes que ainda estão no futuro e agenda novos imediatamente. Veja [Arquitetura de notificações e lembretes](../../architecture/notifications.md) para o motor, os canais de entrega e as regras de preferência.

Corpo da definição: `{ offsets, sendLocalTime, timeZone, message, channels, recipientMode, enabled }`. `offsets` são minutos de antecedência (um array ou uma string separada por vírgulas, como `1440,60`; padrão `1440`), e cada horário de envio é a data da ocorrência em `sendLocalTime` (`HH:MM` ou `HH:MM:SS`, padrão 9:00) menos o deslocamento. `timeZone` é um fuso IANA e usa o da igreja quando omitido. `channels` é um array ou uma lista separada por vírgulas de `push`, `email`, `in_app` e `sms`. `enabled` tem padrão `true`.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:entityType/:entityId` | JWT | `content.edit` | Lista as definições de lembrete salvas para uma entidade |
| GET | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Lista as definições salvas para um escopo |
| GET | `/event/:eventId/preview?recipientMode=&offsets=&sendLocalTime=&timeZone=` | JWT | `content.edit` | Visualiza um lembrete de evento antes de salvá-lo: `{ recipientMode, recipientCount, scope, unlinkedAttendeeCount, nextFires }`. `scope` é `registrants` ou `group`; `unlinkedAttendeeCount` conta os participantes inscritos sem registro de pessoa (somente no escopo de inscritos), e `nextFires` lista até cinco horários de envio (ISO) de ocorrências nos próximos 14 dias. Padrões: `recipientMode=auto`, `offsets=1440`, `sendLocalTime=09:00:00`, o fuso horário da igreja. Um evento desconhecido retorna contagens zeradas com `scope: "none"` |
| GET | `/log` | JWT | `messaging.admin` or `content.edit` | As 50 ocorrências de lembrete mais recentes da igreja (pendentes, enviadas, canceladas ou com falha), com o horário de envio mais recente primeiro |
| GET | `/mute?entityType=` | JWT | — | Os silenciamentos por entidade do próprio usuário atual, opcionalmente filtrados por um `entityType` (por exemplo, `group`). `[]` quando o usuário não está vinculado a uma pessoa |
| POST | `/:entityType/:entityId` | JWT | `content.edit` | Cria ou atualiza a definição de lembrete da entidade (a definição existente da entidade é sobrescrita). Adicionar o canal `sms` a uma definição que ainda não envia textos também exige `texting.send`; caso contrário, `401`. Retorna a definição salva |
| POST | `/scope/:entityType/:scopeId` | JWT | `content.edit` | Cria ou atualiza uma definição no nível do escopo. Um escopo tem um lembrete e, ao lado dele, no máximo um alerta de lacuna de líderes (`recipientMode: "leaderGaps"`); o `recipientMode` do corpo decide qual dos dois é salvo. A mesma regra de `texting.send` para adicionar `sms` |
| POST | `/:entityType/:entityId/sendNow` | JWT | `content.edit` | Envia agora o lembrete salvo da entidade para os destinatários, pelos canais da definição. A definição precisa estar salva e habilitada (caso contrário, `400`), e, quando os canais incluem `sms`, quem chama também precisa de `texting.send` (`401`). Os envios agendados continuam no lugar e ainda serão enviados. Os e-mails enviados dessa forma contam no limite de envio de e-mails da igreja. Retorna `{ sent, textsSent, textsSkipped }`: `sent` é o número de destinatários notificados, e `textsSkipped` conta os destinatários que não receberam texto, por exemplo porque não ativaram lembretes por texto, cancelaram a inscrição, não têm celular cadastrado ou a igreja não tem provedor de texto. Definições no nível do escopo não podem ser enviadas dessa forma |
| POST | `/mute` | JWT | — | Define o nível de notificação do usuário atual para uma entidade. Corpo: `{ entityType, entityId, level? }`, em que `level` é `all` (padrão), `mentions` ou `muted`. Salvar de novo para a mesma entidade atualiza o nível. `400` quando `entityType` ou `entityId` está ausente |
| DELETE | `/:defId` | JWT | `content.edit` | Exclui uma definição e cancela as suas ocorrências pendentes. `404` quando não é encontrada |

## Preferências de notificação {#notification-preferences}

Caminho base: `/messaging/notificationpreferences`

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/categories` | JWT | — | Lista as categorias de notificação com seus canais padrão e permitidos |
| GET | `/my` | JWT | — | Carrega as preferências de notificação do usuário atual (cria os padrões automaticamente se não existirem) |
| POST | `/` | JWT | — | Salva as preferências do usuário atual. Corpo: qualquer um de `allowPush`, `allowSms`, `emailFrequency`, `masterMute`, `quietHoursStart`, `quietHoursEnd`, `timeZone`, `maxPushPerDay`, mais `overrides: [{ categoryKey, channel, optedIn }]` opcional (o canal pode ser `push`, `email`, `in_app` ou `sms`; categorias bloqueadas são ignoradas). `allowSms` é a adesão do membro aos lembretes por texto. Um corpo legado no formato de array de linhas ainda é aceito |
| GET | `/person/:personId/sms` | JWT | `texting.send` | Lê a adesão de uma pessoa aos lembretes por texto: `{ allowSms }` (`false` quando a pessoa não tem preferências salvas) |
| POST | `/person/:personId/sms` | JWT | `texting.send` | Define a adesão de uma pessoa aos lembretes por texto em nome dela. Corpo: `{ allowSms }`. Somente `allowSms` muda; uma linha de preferências é criada se a pessoa não tiver nenhuma. Retorna `{ allowSms }` |

## Conexões {#connections}

Caminho base: `/messaging/connections`

Gerencia as conexões WebSocket/em tempo real do chat, das conversas de grupo, das mensagens privadas e das transmissões ao vivo. Veja [Arquitetura em tempo real](../../realtime.md) para o protocolo completo.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/:churchId/:conversationId` | Public | — | Carrega todas as conexões de uma conversa |
| POST | `/` | Public | — | Registra conexões (em lote). Dispara uma transmissão de presença na conversa. Itens do corpo: `{ churchId, conversationId, socketId, displayName?, personId? }` |
| POST | `/setName` | Public | — | Atualiza o nome de exibição de uma conexão pelo ID do socket. Corpo: `{ socketId, name }` |
| DELETE | `/:churchId/:conversationId/:socketId` | Public | — | Remove uma conexão de uma conversa. Dispara uma transmissão de presença |

## Dispositivos {#devices}

Caminho base: `/messaging/devices`

Gerencia o registro de dispositivos para notificações push e para o pareamento de conteúdo (por exemplo, o aplicativo Lessons em telas de TV).

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/enroll` | JWT | — | Registra ou atualiza um dispositivo (registro de push do celular). Faz a correspondência pelo token FCM ou pelo ID do dispositivo |
| POST | `/enrollAnon` | Public | — | Registra um dispositivo anônimo e gera um código de pareamento de 4 caracteres |
| POST | `/` | Public | — | Salva dispositivos (em lote) |
| GET | `/pair/:pairingCode` | JWT | — | Pareia um dispositivo usando seu código de pareamento. `?contentType=&contentId=` opcionais para atribuir conteúdo |
| GET | `/status/:deviceId` | Public | — | Verifica o status de pareamento de um dispositivo |
| GET | `/:churchId` | JWT | — | Carrega todos os dispositivos de uma igreja |
| GET | `/:churchId/person/:personId` | JWT | — | Carrega todos os dispositivos de uma pessoa |
| GET | `/:churchId/:id` | JWT | — | Carrega um dispositivo pelo ID |
| DELETE | `/:churchId/:id` | JWT | — | Exclui um dispositivo |

### Exemplo: registrar um dispositivo {#example-enroll-a-device}

```
POST /messaging/devices/enroll
Authorization: Bearer <token>

{
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "deviceInfo": "iOS 17, iPhone 15"
}
```

```json
{
  "id": "device-001",
  "churchId": "church-789",
  "fcmToken": "firebase-token-abc123",
  "appName": "B1App",
  "label": "John's iPhone",
  "registrationDate": "2026-02-17T10:00:00.000Z",
  "lastActiveDate": "2026-02-17T10:00:00.000Z"
}
```

## Conteúdo de dispositivos {#device-contents}

Caminho base: `/messaging/devicecontents`

Gerencia as atribuições de conteúdo de dispositivos pareados (por exemplo, qual lição é exibida em uma TV).

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/deviceId/:deviceId` | JWT | — | Carrega as atribuições de conteúdo de um dispositivo |
| POST | `/` | JWT | — | Salva as atribuições de conteúdo de dispositivos (em lote) |
| DELETE | `/:id` | JWT | — | Exclui uma atribuição de conteúdo de dispositivo |

## Push na web

Caminho base: `/messaging/webpush`

Assinaturas de push do navegador (W3C Web Push com chaves VAPID). Uma assinatura é guardada como um registro de dispositivo, junto com os registros de push dos aplicativos móveis. Veja [Notificações push na web](../../web-push.md) para as chaves, o auxiliar do cliente e o tratamento do service worker.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/publicKey` | Public | — | `{ publicKey, enabled }`: a chave pública VAPID do servidor (`""` quando nenhuma está definida) e se o push na web está configurado, ou seja, se as duas chaves VAPID estão presentes |
| POST | `/subscribe` | JWT | — | Salva a assinatura do navegador do usuário atual. Corpo: `{ subscription: { endpoint, keys: { p256dh, auth } }, appName?, deviceInfo?, label? }`; `endpoint` precisa ser uma URL `https` em um host público e `appName` tem padrão `B1AppPwa`. Atualiza o dispositivo da igreja que já guarda essa assinatura ou esse endpoint (ou cria um), vincula-o a quem chama e remove as outras linhas de dispositivo da igreja para o mesmo endpoint. Retorna `{ success: true, id }`; um corpo inválido retorna `200` com `{ success: false, error: "invalid subscription" }` |
| POST | `/unsubscribe` | Public | — | Exclui todas as linhas de dispositivo que guardam um endpoint de assinatura, em qualquer igreja. Corpo: `{ endpoint }`, uma URL `https` com pelo menos 40 caracteres (caso contrário, `{ success: false }`). Não é preciso login; conhecer a URL do endpoint é a única verificação. Retorna `{ success: true }` |
| DELETE | `/subscription/:id` | JWT | Own device or `content.edit` | Exclui uma assinatura pelo ID do dispositivo. Retorna `{ success: true }`. `401` quando o dispositivo não é de quem chama ou não existe |

## Envio de texto (SMS) {#texting}

Caminho base: `/messaging/texting`

Gerencia os provedores de SMS e WhatsApp, o envio de mensagens de texto para grupos e o acompanhamento de entregas.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/providers` | JWT | `texting.send` or `settings.edit` | Carrega os provedores de texto da igreja (as credenciais são mascaradas) |
| GET | `/status` | JWT | — | `{ enabled, channel }` — indica se a igreja tem um provedor de texto habilitado e se os textos são enviados como `sms` ou `whatsapp`. Qualquer usuário conectado da igreja; usado para mostrar as opções **Texto** somente quando textos podem ser enviados |
| GET | `/inboundUrl` | JWT | `texting.send` or `settings.edit` | `{ url, verifyToken }` — a URL de webhook de entrada (STOP) da igreja, para colar no provedor, e o token de verificação que a Meta pede para o WhatsApp |
| GET | `/inbound/:churchId/:token` | Public | — | Verificação de webhook da Meta para o WhatsApp. Retorna `hub.challenge` como texto simples quando o token do caminho e o `hub.verify_token` correspondem à igreja; caso contrário, `403` |
| POST | `/inbound/:churchId/:token` | Public | — | Webhook de mensagens de entrada do provedor. `token` é um HMAC do ID da igreja (`401` quando não corresponde). Uma resposta que seja exatamente uma palavra de parada (`STOP`, `STOPALL`, `UNSUBSCRIBE`, `CANCEL`, `END`, `QUIT`, `OPTOUT`, `REVOKE`) marca todas as pessoas com esse número de celular como `smsOptedOut` e desliga o `allowSms` delas, retornando `{ optedOut: <count> }`. Uma resposta `START` ou `UNSTOP` limpa `smsOptedOut` dessas pessoas e retorna `{ optedIn: <count> }`; não reativa o `allowSms`. Qualquer outra resposta retorna `{ optedOut: 0 }`. Um webhook do WhatsApp (`object: "whatsapp_business_account"`) pode trazer várias respostas e falhas de entrega de uma vez e retorna `{ optedOut, optedIn, failed }` |
| GET | `/whatsapp/number` | JWT | `texting.send` | O número de WhatsApp da igreja como a Meta o informa: `{ displayNumber, verifiedName, status }`, em que `status` é `CONNECTED` depois que ele está registrado. `{ error: "number_unavailable" }` quando não é possível acessar a Meta. `400` quando o provedor da igreja não é o WhatsApp |
| POST | `/whatsapp/number/register` | JWT | `texting.send` | Registra o número na Meta para que ele possa enviar. Corpo: `{ pin }` (6 dígitos; não é armazenado). Retorna `{ success: true }`, ou `400` com a mensagem da Meta. Não tente novamente automaticamente: a Meta permite 10 tentativas em 72 horas |
| GET | `/whatsapp/templates` | JWT | `texting.send` | Os modelos de WhatsApp da igreja: `{ templates, starters, languages }`. `starters` são os modelos gerais que o B1 pode enviar. Quando não é possível acessar a Meta, `templates` fica vazio e `error` é `templates_unavailable`. `400` quando o provedor da igreja não é o WhatsApp |
| POST | `/whatsapp/templates` | JWT | `texting.send` | Envia um modelo geral à Meta para análise e inscreve o app nos webhooks da conta. Corpo: `{ starter, language }`, em que `starter` é `notice` ou `announcement` e `language` é `en`, `fr`, `pt_PT` ou `sw`. Retorna `{ status }`, além de `webhookError` quando o modelo foi aceito mas a inscrição falhou. `400` com a mensagem da Meta quando o modelo é recusado |
| GET | `/credits` | JWT | — | Situação dos créditos de texto da igreja. Sem provedor de texto habilitado: `{ configured: false, supported: false }`. Um provedor diferente do MinistryStuff: `{ configured: true, supported: false }`. MinistryStuff: `{ configured: true, supported: true }` mais os campos de crédito que esse serviço informa, ou `hasCredits: false, error: "unavailable"` quando o saldo não pode ser obtido. Somente leitura; nenhum crédito é usado |
| GET | `/preview/:groupId` | JWT | `texting.send` | Prévia dos destinatários de um texto para um grupo (contagens de elegíveis, descadastrados e sem telefone) |
| POST | `/preview` | JWT | `texting.send` | Prévia dos destinatários de um texto para pessoas específicas. Corpo: `{ personIds }`. Retorna somente contagens: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount }`. Pessoas que compartilham um número de celular contam uma vez em `eligibleCount`. Nada é enviado |
| GET | `/sent` | JWT | `texting.send` | Carrega todos os registros de mensagens de texto enviadas pela igreja |
| GET | `/sent/:id/details` | JWT | `texting.send` | Carrega um texto enviado com os registros de entrega por destinatário |
| POST | `/providers` | JWT | `texting.send` | Salva os provedores de texto (em lote). Criptografa as credenciais de API |
| POST | `/send` | JWT | `texting.send` | Envia um SMS para os membros elegíveis de um grupo, ou para pessoas específicas. Corpo: `{ groupId, message }` ou `{ personIds, message }` (`groupId` é usado quando as duas são enviadas). Os campos de mesclagem (`{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}`) são resolvidos para cada destinatário. O envio continua em segundo plano quando leva mais de cerca de 10 segundos (veja [Envios que levam mais tempo](#sends-that-take-longer)). `400` quando o corpo está incompleto, a igreja não tem provedor de texto habilitado, não há destinatários elegíveis ou todos os envios falham por falta de créditos (`{ error: "insufficient_credits" }`) |
| GET | `/send/:jobId` | JWT | `texting.send` | Progresso de um envio de texto em grupo, no mesmo formato da resposta de `/send`. `404` para um job desconhecido |
| POST | `/sendPerson` | JWT | `texting.send` | Envia um SMS para uma única pessoa. Corpo: `{ personId, message, personName? }`. O texto vai para o celular do registro da pessoa; um `phoneNumber` no corpo é ignorado. Os campos de mesclagem são resolvidos, e o texto resolvido é o que fica registrado. Retorna `{ recipientCount, successCount, failCount }`, além de `error` (ainda com `200`) quando o provedor não consegue enviar. `404` quando a pessoa não é encontrada; `400` quando `personId` ou `message` está ausente, a pessoa não tem celular cadastrado ou cancelou a inscrição em textos, a igreja não tem provedor de texto habilitado, ou não há créditos (`{ error: "insufficient_credits" }`) |
| DELETE | `/providers/:id` | JWT | `texting.send` | Exclui um provedor de texto |

### Exemplo: enviar texto para um grupo {#example-send-group-text}

```
POST /messaging/texting/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "message": "Reminder: Service starts at 10 AM this Sunday!",
  "sendKey": "9b2f6c1e-4d0a-4a57-8f3e-1c7d5b2a6e90"
}
```

```json
{
  "jobId": "aB3dE5fG7hJ",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 42,
  "successCount": 40,
  "failCount": 2,
  "pendingCount": 0,
  "optedOutCount": 5,
  "noPhoneCount": 3
}
```

### Envios que levam mais tempo {#sends-that-take-longer}

Isto se aplica a `POST /messaging/texting/send` e `POST /messaging/emailTemplates/send`. A requisição envia por cerca de 10 segundos e então responde. Se `finished` for `false`, `pendingCount` pessoas ainda estão aguardando e um temporizador de um minuto envia o restante; consulte `GET /send/:jobId` no mesmo caminho base para ver o progresso. Não chame `/send` novamente.

Passe um `sendKey` (de 16 a 64 letras, dígitos, `-` ou `_`), novo para cada mensagem, para tornar as novas tentativas seguras. Uma segunda requisição com a mesma chave retorna o progresso do primeiro job, em vez de enviar novamente.

## Modelos de e-mail {#email-templates}

Caminho base: `/messaging/emailTemplates`

Gerencia modelos de e-mail reutilizáveis e o envio de e-mails com modelo para grupos.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/` | JWT | — | Carrega todos os modelos de e-mail da igreja |
| GET | `/:id` | JWT | — | Carrega um único modelo de e-mail pelo ID |
| GET | `/mergeFields` | JWT | — | Lista os campos de mesclagem que um modelo pode usar: `[{ key, label }]`, por exemplo `{ key: "{{firstName}}", label: "First Name" }` |
| GET | `/sendStatus` | JWT | `groupMembers.edit` or `tasks.admin` | Status de e-mail de grupo da igreja: `{ approved, paused, remaining, requested }`. O diálogo Enviar e-mail do B1Admin e a ação **Enviar e-mail** do fluxo de trabalho usam-no para avisar quando o e-mail não será enviado |
| POST | `/requestApproval` | JWT | `groupMembers.edit` | Pede ao suporte a aprovação da igreja para e-mails de grupo (no máximo uma vez por igreja por semana) |
| GET | `/preview/:groupId` | JWT | `groupMembers.edit` | Prévia da entrega de e-mail para um grupo (contagem de destinatários elegíveis, membros sem e-mail e `optedOutCount`, membros que cancelaram a inscrição nos e-mails do grupo) |
| POST | `/preview` | JWT | `groupMembers.edit` | Visualiza a entrega de e-mails para pessoas específicas. Corpo: `{ personIds }`. Retorna `{ totalMembers, eligibleCount, optedOutCount, noEmailCount }`. Nada é enviado |
| POST | `/` | JWT | `groupMembers.edit` | Cria ou atualiza modelos de e-mail (em lote) |
| POST | `/send` | JWT | `groupMembers.edit` | Envia um e-mail com modelo para os membros de um grupo, ou para pessoas específicas. Corpo: `{ subject, htmlContent, groupId }` ou `{ subject, htmlContent, personIds }` (`groupId` é usado quando as duas são enviadas), mais `sendCopy` opcional para enviar uma cópia ao remetente; a resposta então inclui `copySent` (true ou false) assim que ao menos um e-mail é enviado. `400` quando `subject` ou `htmlContent` está ausente, não se envia nem `groupId` nem `personIds`, nenhum destinatário tem endereço de e-mail, ou todos que têm cancelaram a inscrição nos e-mails do grupo. O envio continua em segundo plano quando leva mais de cerca de 10 segundos (veja [Envios que levam mais tempo](#sends-that-take-longer)). `403` com `code: "emailNotApproved"` quando a igreja não foi aprovada para e-mails de grupo. `429` com `code: "emailPaused"` quando o e-mail de grupo está pausado para a igreja, e `429` quando o envio excederia o limite de envio atual da igreja |
| GET | `/send/:jobId` | JWT | `groupMembers.edit` | Progresso de um e-mail de grupo, no mesmo formato da resposta de `/send`. `404` para um job desconhecido |
| DELETE | `/:churchId/:id` | JWT | `groupMembers.edit` | Exclui um modelo de e-mail. O segmento `churchId` é obrigatório no caminho, mas não é usado: o modelo é excluído da igreja de quem chama |

### Exemplo: enviar e-mail para um grupo {#example-send-email-to-group}

```
POST /messaging/emailTemplates/send
Authorization: Bearer <token>

{
  "groupId": "group-123",
  "subject": "This Week's Update - {{churchName}}",
  "htmlContent": "<p>Hello {{firstName}},</p><p>Here's what's happening this week...</p>"
}
```

```json
{
  "jobId": "kL9mN2pQ4rS",
  "finished": true,
  "totalMembers": 50,
  "recipientCount": 43,
  "successCount": 42,
  "failCount": 1,
  "pendingCount": 0,
  "optedOutCount": 2,
  "noEmailCount": 5
}
```

**Campos de mesclagem suportados:** `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{email}}`, `{{churchName}}`

## Cancelar inscrição {#unsubscribe}

Caminho base: `/messaging/unsubscribe`

As páginas por trás do link **Cancelar inscrição** nos e-mails de grupo. O token assinado no caminho é a autorização e não expira. Somente a preferência **E-mail de grupo** do destinatário muda, junto com a de qualquer pessoa da igreja que compartilhe o mesmo endereço de e-mail.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/:churchId/:personId/:token` | Público | — | Uma página HTML que pede à pessoa que confirme. Não altera nada, porque leitores de e-mail abrem todos os links. `400` para um token inválido |
| POST | `/:churchId/:personId/:token` | Público | — | Cancela a inscrição, ou inscreve novamente com `?action=subscribe`. Retorna uma página HTML. Aplicativos de e-mail chamam isto para o próprio botão de cancelamento com um clique (RFC 8058) |

## IPs bloqueados {#blocked-ips}

Caminho base: `/messaging/blockedips`

(legado) Bloqueio de IPs para o chat de transmissões ao vivo. O cliente do B1App não chama mais `POST /` — o bloqueio de IPs foi removido na migração para a entrega unificada. A rota `/clear` ainda é chamada de servidor para servidor pelo `StreamingServiceController` quando os cultos de transmissão são salvos.

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| POST | `/` | JWT | — | (legado) Salva IPs bloqueados (em lote). Sem cliente ativo |
| POST | `/clear` | JWT | — | Limpa todos os IPs bloqueados de cultos específicos. Corpo: `[{ serviceId, churchId }]` |

## Registros de entrega {#delivery-logs}

Caminho base: `/messaging/deliverylogs`

Acompanha o status de entrega das mensagens enviadas (SMS, notificações push, e-mail).

| Método | Caminho | Auth | Permissão | Descrição |
|--------|---------|------|-----------|-----------|
| GET | `/content/:contentType/:contentId` | JWT | `messaging.admin` | Carrega os registros de entrega por tipo e ID de conteúdo |
| GET | `/person/:personId` | JWT | Own record or `messaging.admin` | Carrega os registros de entrega de uma pessoa. `?startDate=&endDate=` opcionais para filtrar |
| GET | `/person/:personId/emailStatus` | JWT | Own record, `people.view`, `people.edit`, or `messaging.admin` | Indica se o evento de e-mail mais recente da pessoa foi uma devolução: `{ bounced: false }`, ou `{ bounced: true, address, date }`. Dá o aviso de devolução em um perfil sem expor o registro completo de entregas |
| GET | `/person/:personId/failures` | JWT | `people.edit` | As 25 entregas com falha mais recentes da pessoa, da mais nova para a mais antiga: `[{ attemptTime, deliveryMethod, deliveryAddress, errorMessage }]`. O conteúdo das mensagens nunca é retornado |
| GET | `/recent` | JWT | `messaging.admin` | Carrega os registros de entrega recentes da igreja. `?limit=` opcional (padrão 100, máximo 500) |
| GET | `/:id` | JWT | Own record or `messaging.admin` | Carrega um registro de entrega pelo ID |

## Páginas relacionadas {#related-pages}

- [Arquitetura em tempo real](../../realtime.md) -- Protocolo WebSocket, assinaturas de salas e a estrutura de entrega unificada
- [Notificações push na web](../../web-push.md) -- Registro e entrega de push no navegador
- [Arquitetura de notificações e lembretes](../../architecture/notifications.md) -- O funil de entrega, o motor de lembretes e as preferências de notificação
- [Endpoints de membros](./membership.md) -- Pessoas, grupos, funções e identidade principal
- [Endpoints de presença](./attendance.md) -- Rastreamento de cultos e visitas
- [Autenticação e permissões](./authentication.md) -- Fluxo de login, JWT, OAuth, modelo de permissões
- [Estrutura de módulos](../module-structure.md) -- Padrões de organização do código

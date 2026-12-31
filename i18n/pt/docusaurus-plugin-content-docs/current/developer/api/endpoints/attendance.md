---
title: "Endpoints de Frequência"
description: "Referência da API de frequência no B1 Admin e no B1 Checkin: serviços, horários de serviço, sessões, visitas, check-in e checkout, contagens de pessoas e modelos de etiquetas."
---

# Endpoints de Frequência

<div class="article-intro">

O módulo de Frequência gerencia serviços, horários de serviço, sessões de frequência, visitas e sessões de visita, além de contagens de pessoas e modelos de etiquetas de check-in. Ele fornece a infraestrutura para registrar quem compareceu a qual culto ou reunião de grupo, oferece suporte aos fluxos de check-in e checkout (incluindo o envio de mensagens de texto aos adultos da família de uma pessoa com check-in) e disponibiliza relatórios de tendências e resumos de frequência. Os campi agora são gerenciados no módulo de Membresia; as rotas de campus aqui são somente leitura.

</div>

**Caminho base:** `/attendance`

## Campus

Caminho base: `/attendance/campuses`

Obsoleto e somente leitura. Os campi agora são gerenciados no módulo de Membresia: crie, altere e exclua-os por `/membership/campuses` (Settings.Edit), documentado na página [Endpoints de Membresia](./membership.md). As duas rotas abaixo leem a cópia congelada da lista de campi do próprio módulo de frequência, que está prevista para ser removida; por isso, novas integrações devem ler os campi também de `/membership/campuses`. `POST /attendance/campuses` e `DELETE /attendance/campuses/:id` não existem mais.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Listar todos os campi da igreja |
| GET | `/:id` | JWT | — | Obter um campus pelo ID |

## Serviços

Caminho base: `/attendance/services`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Listar todos os serviços (inclui informações do campus) |
| GET | `/:id` | JWT | — | Obter um serviço pelo ID |
| GET | `/search?campusId=` | JWT | — | Pesquisar serviços pelo ID do campus |
| POST | `/` | JWT | Services.Edit | Criar ou atualizar serviços |
| DELETE | `/:id` | JWT | Services.Edit | Excluir um serviço |

### Exemplo: Pesquisar Serviços por Campus

```
GET /attendance/services/search?campusId=abc-123
Authorization: Bearer <token>
```

```json
[
  {
    "id": "svc-001",
    "churchId": "church-123",
    "campusId": "abc-123",
    "name": "Sunday Morning"
  }
]
```

## Horários de Serviço {#service-times}

Caminho base: `/attendance/servicetimes`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Listar todos os horários de serviço. Filtrar por `?serviceId=`. Adicione `?include=groups` para incluir os dados dos grupos. Cada linha inclui um booleano calculado `checkinOpen` (falso somente quando o horário de serviço tem uma programação de check-in cuja janela está fechada neste momento). A janela é medida no fuso horário do campus do serviço, depois no fuso horário da igreja, depois no primeiro campus que tiver um, e por fim em `America/New_York` |
| GET | `/:id` | JWT | — | Obter um horário de serviço pelo ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Pesquisar horários de serviço por campus e serviço |
| GET | `/public/:churchId` | Public | — | Obter a árvore campus → serviço → horário de uma igreja. Alimenta o elemento `serviceTimes` do construtor de sites |
| POST | `/` | JWT | Services.Edit | Criar ou atualizar horários de serviço. Campos opcionais de programação: `dayOfWeek` (0 = domingo … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (antes do início), `checkinCloseMinutes` (após o término). O check-in só é limitado por horário quando `dayOfWeek` e `startTime` estão definidos |
| DELETE | `/:id` | JWT | Services.Edit | Excluir um horário de serviço |

## Horários de Serviço dos Grupos

Caminho base: `/attendance/groupservicetimes`

Vincula grupos a horários de serviço específicos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Listar todas as associações grupo-horário de serviço. Filtre por `?groupId=` para obter as associações com os nomes dos serviços |
| GET | `/:id` | JWT | — | Obter uma associação grupo-horário de serviço pelo ID |
| POST | `/` | JWT | Services.Edit | Criar ou atualizar associações grupo-horário de serviço |
| DELETE | `/:id` | JWT | Services.Edit | Excluir uma associação grupo-horário de serviço |

## Registros de Frequência

Caminho base: `/attendance/attendancerecords`

Fornece visões agregadas somente leitura dos dados de frequência para relatórios e exibição.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View | Carregar os registros de frequência de uma pessoa. Requer `?personId=` |
| GET | `/my` | JWT | — | Com escopo do próprio usuário: os registros de frequência do próprio membro autenticado dos últimos 12 meses, do mais recente para o mais antigo. Retorna `401` se o usuário não estiver vinculado a uma pessoa. Alimenta a seção **My Attendance** da página B1 Me |
| GET | `/tree` | JWT | — | Carregar a árvore completa de frequência (campus, serviços, horários de serviço, grupos) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Carregar os dados de tendência de frequência com filtros opcionais |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Carregar a frequência dos grupos de um serviço em uma determinada semana |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Resumo de frequência por grupo, considerando as sessões com data nas últimas `weeks` semanas (padrão 13, mínimo 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` é o número de visitas por sessão, arredondado para uma casa decimal. Grupos sem sessão no período ficam de fora |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Para cada grupo atribuído ao horário de serviço, retorna `{ groupId, sessionId, attendanceCount }` para aquela data (`date` no formato `YYYY-MM-DD`; `sessionId` é null quando o grupo não tem sessão). Alimenta o diálogo **Who Still Needs Attendance** do B1Admin |
| GET | `/engagement?start=&end=` | JWT | Attendance.View and People.View | Resumo de engajamento para um intervalo de datas (`start`/`end` são `YYYY-MM-DD`, ambos inclusive), comparado com o período de mesmo tamanho imediatamente anterior. Retorna `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`. Os dados de voluntários (`ministries`, a flag `volunteer` de cada pessoa) só são preenchidos quando quem chama também tem Plans.Edit; caso contrário `hasServing` é `false` e `volunteer` é `null`. Uma data ausente ou inválida, ou um intervalo fora de 1–366 dias, retorna `400`; permissões ausentes retornam `403`. Alimenta a aba **Engajamento** do B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Pesquisar registros de frequência com filtros (campus, serviço, horário de serviço, grupo, intervalo de datas) |

### Exemplo: Tendência de Frequência

```
GET /attendance/attendancerecords/trend?serviceId=svc-001
Authorization: Bearer <token>
```

```json
[
  { "week": "2025-01-05", "count": 142 },
  { "week": "2025-01-12", "count": 156 },
  { "week": "2025-01-19", "count": 138 }
]
```

## Sessões

Caminho base: `/attendance/sessions`

Os líderes de grupo podem criar e alterar sessões dos grupos que lideram, e os membros e líderes de um grupo podem listar as sessões desse grupo, sem precisar de uma permissão de frequência.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View or group member | Listar todas as sessões. Filtre por `?groupId=` (inclui os nomes), ou por `?serviceTimeId=&date=` para um horário de culto em um dia (`date` é `YYYY-MM-DD`, caso contrário `400`; ignorado quando `groupId` é enviado). Sem Attendance.View, quem chama deve informar o `groupId` de um grupo do qual participa ou que lidera |
| GET | `/:id` | JWT | Attendance.View | Obter uma sessão pelo ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Criar ou atualizar sessões. Líderes de grupo podem salvar sessões dos seus próprios grupos |
| DELETE | `/:id` | JWT | Attendance.Edit | Excluir uma sessão |

## Visitas

Caminho base: `/attendance/visits`

Gerencia os registros individuais de visita (uma pessoa comparecendo em uma data específica) e fornece o fluxo de check-in.

Um tablet B1Checkin registrado como estação gerenciada se autentica com uma chave de estação `b1s_` em vez de um JWT de usuário (veja [Estações de check-in gerenciadas](../../architecture/check-ins.md#managed-check-in-stations)). Uma chave de estação só é aceita nas rotas do quiosque que o modo dela permite: `GET /checkin`, `/active`, `/code/:code` e `/availability`, e `POST /checkin` e `/checkout`. `/station`, `/move`, `/correct` e as rotas `/attendance/checkin/page` e `/broadcast` sempre a rejeitam.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View | Listar todas as visitas. Filtre por `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Obter uma visita pelo ID. `404` quando ela não existe |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Carregar os dados de check-in de pessoas em um serviço. Retorna as visitas com as sessões de visita da última data registrada |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Visitas atuais (veja [abaixo](#current-visits)) que ainda não foram feitas checkout, para uma lista de IDs de pessoas separados por vírgula. Cada visita inclui suas `visitSessions`, cada uma com a sua `session`. Retorna `400` quando `peopleIds` está vazio |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Visitas atuais (veja [abaixo](#current-visits)) que ainda não foram feitas checkout e que têm o código de segurança `code` (sem diferenciar maiúsculas de minúsculas), com `visitSessions` e a respectiva `session`. Usado no checkout para encontrar todas as pessoas com check-in feito sob um mesmo código |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Os adultos da família da pessoa da visita (membros da família cuja função não é `Child`): `[{ personId, name, mobilePhone }]`. Retorna `[]` quando a visita não é encontrada |
| POST | `/` | JWT | Attendance.Edit | Criar ou atualizar visitas |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Enviar os dados de check-in. Atualiza no lugar as visitas do dia da família, adicionando, alterando e removendo sessões de visita para corresponder ao que foi enviado. Visitas já com checkout nunca são alteradas. `attendance.recorded` é emitido apenas para presenças novas. Retorna `{ streaks, securityCode }`: `streaks` associa cada ID de pessoa em `peopleIds` ao seu número de semanas consecutivas de presença, até esta semana inclusive, e `securityCode` é o código de 4 caracteres deste lote (um novo check-in mantém o código que essas pessoas já têm hoje, quando a requisição o envia de volta) |
| GET | `/availability?serviceId=` | JWT ou chave de estação | Attendance.Checkin or Attendance.Edit | Status das salas de todos os grupos agendados nos horários do culto: `[{ id, closed, full }]`. `full` é verdadeiro quando o grupo tem capacidade e os check-ins ativos de hoje em todos os cultos a alcançam. O seletor de salas do quiosque consulta essa rota a cada 30 segundos. `400` sem `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View or Attendance.Edit | Dados de supervisão ao vivo de um culto em um dia (`date` é `YYYY-MM-DD`, padrão hoje): `{ rooms, times, visits, date, today }`. Cada sala é `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, onde `total` e `volunteers` contam os check-ins ativos de hoje naquele grupo em todos os cultos. `visits` traz todas as visitas do culto naquele dia, com ou sem check-out, da mais recente para a mais antiga, com `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` e seus `visitSessions`; os códigos de segurança nunca são incluídos. Alimenta o **Check-in ao vivo** do B1Admin. `400` sem `serviceId` ou com data malformada |
| POST | `/correct` | JWT | Attendance.Edit | Altera o tipo de check-in de uma visita ativa de hoje. Corpo: `{ visitId, personId, from, to }`, onde `from` e `to` são valores diferentes de `member`, `guest` ou `volunteer` (uma visita sem tipo conta como `member`). Retorna `{ corrected: true }`. `409` quando a visita não está mais ativa ou seu tipo não é `from` |
| POST | `/move` | JWT | Attendance.Edit | Move a sessão de uma visita ativa para outro grupo no mesmo horário de culto. Corpo: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` é o id do visitSession). Aplica o controle de capacidade e de proporção somente ao destino (avisos de proporção no modo de alerta não são reconhecidos, então recusam a movimentação), depois reaponta o visitSession para a sessão de hoje do grupo de destino, criando-a se necessário. A visita e seu código de segurança não mudam. Retorna `{ moved: true }`. `400` quando o grupo de destino não está agendado nesse horário de culto; `409` quando a visita não existe mais, a pessoa já está nesse grupo ou o controle recusa a movimentação |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Faz check-out de visitas. Corpo: `{ visitIds, checkedOutBy?, checkedOutById? }`. Define `checkoutTime` como agora em cada visita e registra quem as retirou (um `checkedOutBy` que começa com `OVERRIDE: ` é cortado nos primeiros 210 caracteres e recebe o sufixo ` [station <apiKeyId>]` ou ` [staff <userId>]`), emite um webhook `attendance.checkout` por visita e retorna as visitas atualizadas. Um `visitIds` vazio retorna `[]`. `409` com `{ error, notAuthorized: true }` quando `checkedOutBy` ou `checkedOutById` corresponde a alguém que o núcleo familiar marcou como não autorizado para retirada e `checkedOutBy` não começa com `OVERRIDE: `; nada é retirado |
| DELETE | `/:id` | JWT | Attendance.Edit | Excluir uma visita |

### Exemplo: Fluxo de Check-in

**Passo 1 -- Carregar os dados de check-in existentes:**

```
GET /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>
```

```json
[
  {
    "id": "visit-001",
    "personId": "person-1",
    "visitDate": "2025-01-19T00:00:00.000Z",
    "visitSessions": [
      {
        "id": "vs-001",
        "sessionId": "sess-001",
        "visitId": "visit-001",
        "session": {
          "id": "sess-001",
          "groupId": "group-001",
          "serviceTimeId": "st-001",
          "sessionDate": "2025-01-19T00:00:00.000Z"
        }
      }
    ]
  }
]
```

**Passo 2 -- Enviar o check-in:**

```
POST /attendance/visits/checkin?serviceId=svc-001&peopleIds=person-1,person-2
Authorization: Bearer <token>

[
  {
    "personId": "person-1",
    "visitSessions": [
      {
        "session": { "serviceTimeId": "st-001", "groupId": "group-001" }
      }
    ]
  }
]
```

Se um horário de serviço escolhido tiver uma programação de check-in e a janela estiver fechada (medida na mesma ordem de fuso horário, priorizando o campus, usada por `checkinOpen`), nada é salvo e a resposta é `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Violações de capacidade e de proporção de voluntários também retornam 409 (`error: "capacity"` ou `"ratio"`). As sessões que uma pessoa já possui hoje (reenviadas a cada check-in) ignoram a verificação da janela, de modo que uma família pode adicionar um horário de serviço aberto depois que a janela de um horário anterior já tiver fechado.

### Quais visitas contam como atuais {#current-visits}

"Hoje" nas rotas de check-in é a data do calendário em que o culto acontece (o fuso horário do campus, depois o da igreja), não a data do servidor. Uma visita que ainda está aberta também conta como atual por 12 horas após o check-in, para que as crianças possam ser buscadas em um evento que termina depois da meia-noite.

## Sessões de Visita

Caminho base: `/attendance/visitsessions`

Gerencia a associação entre visitas e sessões (em qual sessão específica uma pessoa compareceu durante uma visita). Também fornece um endpoint de registro rápido e um endpoint de download/exportação.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View or Group Leader | Listar sessões de visita. Filtre por `?sessionId=`. Líderes de grupo podem visualizar as sessões de visita dos seus próprios grupos |
| GET | `/:id` | JWT | Attendance.View | Obter uma sessão de visita pelo ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | Baixar a frequência de uma sessão (retorna os nomes das pessoas com o status de presente/ausente) |
| POST | `/` | JWT | Attendance.Edit | Criar ou atualizar sessões de visita |
| POST | `/log` | JWT | Attendance.Edit or Group Leader | Registra rapidamente a presença de uma pessoa em uma sessão. Não adiciona nada quando a pessoa já tem registro dessa sessão em qualquer uma das suas visitas do dia; caso contrário, cria a visita, se necessário. Líderes de grupo podem registrar a presença dos seus próprios grupos |
| DELETE | `/:id` | JWT | Attendance.Edit | Excluir uma sessão de visita pelo ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit or Group Leader | Remove uma pessoa de uma sessão. Exclui todas as sessões de visita que a pessoa tem naquela sessão (incluindo duplicatas) e quaisquer visitas dela que fiquem sem sessões. Líderes de grupo podem remover a presença dos seus próprios grupos |

### Exemplo: Registro Rápido de Frequência

```
POST /attendance/visitsessions/log
Authorization: Bearer <token>

{
  "personId": "person-001",
  "visitSessions": [
    { "sessionId": "sess-001" }
  ]
}
```

```json
{}
```

### Exemplo: Baixar a Frequência de uma Sessão

```
GET /attendance/visitsessions/download/sess-001
Authorization: Bearer <token>
```

```json
[
  {
    "id": "vs-001",
    "personId": "person-001",
    "visitId": "visit-001",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "John Smith",
    "status": "present"
  },
  {
    "id": "",
    "personId": "person-002",
    "visitId": "",
    "sessionDate": "2025-01-19T00:00:00.000Z",
    "personName": "Jane Doe",
    "status": "absent"
  }
]
```

## Check-in

Caminho base: `/attendance/checkin`

Rotas de apoio para o check-in: as configurações da igreja de que um quiosque precisa e o envio de mensagens de texto aos adultos de pessoas com check-in. As rotas de mensagens são chamadas pelo **Check-in ao vivo** do B1Admin (chamar um dos pais, transmissão de emergência); o quiosque B1Checkin não envia mais mensagens, e as chaves de estação só podem chamar `GET /settings`. As mensagens são enviadas pelo provedor de mensagens de texto da igreja para o celular de cada adulto da família da pessoa (membros da família cuja função não é `Child`). Adultos sem celular cadastrado ou que optaram por não receber mensagens são ignorados, um número compartilhado por vários adultos recebe a mensagem uma única vez, e uma requisição alcança no máximo 500 números. Cada envio é salvo como uma mensagem de texto enviada, com registros de entrega por destinatário. Veja [Check-ins](../../architecture/check-ins.md) para entender como o check-in se encaixa no conjunto.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | As configurações da igreja de que um quiosque precisa: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` é `null` e `checkinAnnouncement` é `""` quando não definidos |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Enviar mensagem de texto aos adultos da família de uma pessoa com check-in. Corpo: `{ visitId, message }` (`message` com até 480 caracteres). Retorna `{ sent, failed, skippedOptedOut, skippedNoPhone }`. Retorna `400` quando um campo está ausente, a mensagem é longa demais ou a igreja não tem provedor de mensagens de texto; `404` quando a visita não é encontrada |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Enviar mensagem de texto aos adultos da família de todas as pessoas ainda com check-in em um serviço (visitas de hoje para `serviceId` sem horário de checkout). Corpo: `{ serviceId, message }` (`message` com até 480 caracteres). Retorna `{ sent, failed, skippedOptedOut, skippedNoPhone }`, com `sent: 0` quando ninguém está com check-in. Limitado a 10 envios em massa por igreja por hora (`429`); `400` pelos mesmos motivos de `/page` |

## Contagens de Pessoas

Caminho base: `/attendance/headcounts`

Contagens de pessoas informadas manualmente: um número de pessoas para um serviço, horário de serviço ou grupo em uma data.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View | Listar as contagens, da data mais recente para a mais antiga. Filtre por `?serviceTimeId=` ou `?groupId=`. A lista sem filtro também inclui `serviceName` e `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Obter uma contagem pelo ID |
| POST | `/` | JWT | Attendance.Edit | Criar ou atualizar contagens (em lote). Cada item precisa de `headcountDate`, de um `value` inteiro igual ou maior que zero e de pelo menos um entre `serviceId`, `serviceTimeId` ou `groupId` (`campusId` é opcional); caso contrário, `400`. Novas linhas registram quem fez a chamada como `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Excluir uma contagem |

## Modelos de Etiquetas

Caminho base: `/attendance/labeltemplates`

Layouts de etiquetas de check-in que podem ser desenhados. Cada modelo tem um `name`, `labelType`, `width`, `height`, `content` e uma flag `isDefault`; uma igreja tem no máximo um padrão por `labelType`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Listar os modelos de etiquetas da igreja, em ordem alfabética pelo nome |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Obter um modelo de etiqueta pelo ID |
| POST | `/` | JWT | Attendance.Edit | Criar ou atualizar modelos de etiquetas (em lote). Salvar um modelo com `isDefault` definido remove `isDefault` dos outros modelos da igreja com o mesmo `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Excluir um modelo de etiqueta |

## Páginas Relacionadas

- [Check-ins](../../architecture/check-ins.md) — Como o check-in funciona entre os aplicativos de quiosque, membro e administração
- [Endpoints de Membresia](./membership.md) — Pessoas, grupos, funções e gestão da igreja
- [Autenticação e Permissões](./authentication.md) — Fluxo de login, JWT, modelo de permissões
- [Estrutura de Módulos](../module-structure.md) — Padrões de organização do código

---
title: "Endpoints de Doing"
description: "Referência de endpoints da API Doing: planos de culto, atribuições de voluntários, tarefas, fluxos de trabalho e telas de sinalização, com caminhos, autenticação e permissões."
---

# Endpoints de Doing

<div class="article-intro">

O módulo Doing gerencia o planejamento de cultos, a escala de voluntários, as tarefas, os fluxos de trabalho e as telas de sinalização. Ele oferece ferramentas para criar planos de culto com horários e posições, designar voluntários, gerenciar datas de indisponibilidade e preferências de escala, montar itens da ordem do culto e conectar-se a provedores externos de conteúdo. Os fluxos de trabalho movem cards por etapas ordenadas, com gatilhos, condições e ações de etapa que automatizam o acompanhamento. Os endpoints de telas agendam playlists, tipos de plano e pastas de provedores em grupos de telas de sinalização.

</div>

**Caminho base:** `/doing`

Na coluna Permission, **Edição do ministério** significa que quem chama tem Plans.Edit ou é líder do ministério (o grupo ao qual um plano ou tipo de plano pertence, marcado como `ministry`), e **Edição do plano** significa a mesma verificação contra o ministério que possui o plano. Quem não atende a uma verificação listada recebe um 401.

## Planos

Caminho base: `/doing/plans`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os planos da igreja |
| GET | `/:id` | JWT | — | Obtém um plano pelo ID |
| GET | `/ids?ids=` | JWT | — | Obtém vários planos por IDs separados por vírgula |
| GET | `/types/:planTypeId` | JWT | — | Obtém os planos de um tipo de plano |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Visão geral de atendimento dos planos com um `serviceDate` no intervalo, opcionalmente limitada a um ministério ou tipo de plano. Uma linha por posição e voluntário designado: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, ordenada por categoria, posição e depois data. Somente atribuições Aceitas e Não confirmadas são incluídas; uma posição sem nenhuma ainda retorna uma linha com os campos de atribuição vazios. `startDate` e `endDate` são obrigatórios |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | Prévia da mensagem **Enviar texto aos voluntários** da visão geral de atendimento: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` para os voluntários designados no intervalo (um por pessoa, pulando os que cancelaram a inscrição e os sem número, números compartilhados deduplicados, limitado a 200) |
| GET | `/presenter` | JWT | — | Obtém os planos dos próximos 7 dias (visão de apresentador) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Fluxos de trabalho ativos de confirmação de atribuição de atendimento (`workflowType = "assignmentConfirmation"`) que um plano pode selecionar: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Obtém o plano atual de um tipo de plano |
| GET | `/public/signup/:churchId` | Public | — | Planos abertos para inscrição própria, do mais próximo para o mais distante, cada um com suas posições de inscrição própria (ordenadas por `categoryName` e depois por `name`, mais `filledCount` das atribuições Aceitas ou Não confirmadas) e horários. Sem nomes de voluntários. Quando a configuração da igreja `volunteerSignupNextOnly` é `"true"`, só o primeiro plano de cada tipo é retornado. Cada `plan` inclui um `signupDeadline` calculado (instante ISO, ou `null`): `signupDeadlineHours` antes do horário `service` mais cedo do plano (qualquer horário com hora, se não houver horário de culto; 9:00 no fuso horário da igreja em `serviceDate`, se o plano não tiver horários) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` para as posições de inscrição própria do plano (nomes de exibição dos designados Aceitos ou Não confirmados). Retorna `[]`, a menos que `showVolunteerNames` do plano esteja ativado |
| POST | `/` | JWT | Ministry edit | Cria ou atualiza planos (aceita um objeto único ou um array). Defina `confirmationWorkflowId` para aderir a um fluxo de confirmação de atendimento, ou `null` para sair nas próximas solicitações. Envie `signupDeadlineHours: null` para limpar um prazo; omitir o campo mantém o valor salvo |
| POST | `/copy/:id` | JWT | Ministry edit | Copia um plano, incluindo posições, horários, atribuições e itens da ordem do culto. O corpo inclui `ministryId`, `serviceDate`, `copyMode` ("none", "positions", "all") e `copyServiceOrder` (booleano). Sem `targetPlanId`, um novo plano é criado, e `notes`, `signupDeadlineHours`, `showVolunteerNames` e `autoReplaceOnDecline` são herdados do plano de origem, a menos que o corpo os informe. Com `targetPlanId`, a cópia preenche esse plano existente (quem chama precisa poder editá-lo). A opção **Repetir semanalmente** do B1Admin chama isso uma vez por semana, copiando sempre do plano criado na semana anterior |
| POST | `/notifyRange` | JWT | Ministry edit | Envia a cada voluntário designado em um intervalo de datas uma notificação da escala de atendimento, por e-mail, como resumo das atribuições (plano, data e posições). Corpo: `{ startDate, endDate, ministryId, planTypeId? }`; os três primeiros são obrigatórios (400). Abrange atribuições Aceitas e Não confirmadas, uma mensagem por pessoa, limitado a 200 pessoas. Retorna `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | Envia mensagem de texto a todos os voluntários designados em um intervalo de datas pelo provedor de SMS da igreja. Corpo: `{ startDate, endDate, ministryId, planTypeId?, message }` (mensagem de até 1600 caracteres; campos de mesclagem resolvidos por destinatário). Retorna as contagens da prévia, além de `recipientCount`, `successCount`, `failCount` e `error` (`no_provider` ou `insufficient_credits`) quando o envio é interrompido antes do fim |
| POST | `/:id/issueRequests` | JWT | Plan edit | Emite as novas atribuições Não confirmadas e ainda não notificadas do plano pelo seu fluxo de confirmação: marca cada uma como notificada e inicia um card de fluxo de trabalho por atribuição. Corpo vazio; retorna `{ issued }`. Falha, a menos que o plano esteja publicado (não `prepared`), tenha um `confirmationWorkflowId` ativo com pelo menos uma etapa, e o prazo de resposta não tenha passado |
| POST | `/:id/sendRequests` | JWT | Plan edit | Notifica todas as pessoas de uma escala publicada que ainda não foram convidadas, com uma notificação por pessoa listando todas as suas posições. O corpo é ignorado, e as pessoas que recusaram são puladas. Retorna `{ sent, failed, unsaved }`. `400` quando a escala está como provisória ou usa um fluxo de confirmação (use `/:id/issueRequests`); `404` quando não existe tal escala |
| POST | `/autofill/:id` | JWT | Plan edit | Preenche automaticamente as atribuições de voluntários de um plano. Corpo: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | Desfaz o preenchimento automático mais recente do plano: exclui as atribuições criadas por essa execução que ainda estão Não confirmadas e limpa o `lastAutofillRunId` do plano. Retorna `{ removed }` (0 quando não há execução para desfazer) |
| DELETE | `/:id` | JWT | Plan edit | Exclui um plano e todos os horários, atribuições, posições e itens relacionados |

### Exemplo: copiar um plano

```
POST /doing/plans/copy/abc-123
Authorization: Bearer <token>

{
  "serviceDate": "2026-03-01T10:00:00.000Z",
  "copyMode": "all",
  "copyServiceOrder": true
}
```

```json
{
  "id": "def-456",
  "churchId": "church-1",
  "serviceDate": "2026-03-01T10:00:00.000Z"
}
```

## Tipos de plano

Caminho base: `/doing/planTypes`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os tipos de plano |
| GET | `/:id` | JWT | — | Obtém um tipo de plano pelo ID |
| GET | `/ids?ids=` | JWT | — | Obtém vários tipos de plano por IDs separados por vírgula |
| GET | `/ministryId/:ministryId` | JWT | — | Obtém os tipos de plano de um ministério |
| POST | `/` | JWT | Ministry edit | Cria ou atualiza tipos de plano. Mover um tipo de plano para outro ministério exige Ministry edit em ambos |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | Salva o recorte de lição do tipo de plano: as partes de uma lição que um plano personalizado manteve na sua ordem do culto, reaplicadas às lições agendadas neste tipo de plano. Corpo: `{ fromPlanId, applyUpcoming?, preview? }`. `fromPlanId` precisa ser um plano vinculado a uma lição deste tipo de plano cuja ordem do culto ainda tenha itens de lição (400 caso contrário). Com `preview: true`, nada é salvo e o resultado é `{ keep, upcoming: [{ planId, name, serviceDate }] }`, as lições futuras às quais o recorte seria aplicado. Caso contrário, retorna `{ keep, applied }`; `applyUpcoming: true` recorta de novo essas lições futuras, substituindo a ordem do culto delas, e as lista em `applied` como `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Limpa o recorte de lição salvo do tipo de plano |
| DELETE | `/:id` | JWT | Ministry edit | Exclui um tipo de plano |

## Modelos de plano

Caminho base: `/doing/plantemplates`

Snapshots reutilizáveis de um plano, armazenados por ministério. `data` é uma string JSON que contém `{ notes, items, positions }`: as observações do plano, os itens da ordem do culto e as posições.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Lista os modelos de plano de um ministério, ordenados por nome |
| GET | `/:id` | JWT | Ministry edit | Obtém um modelo de plano pelo ID (404 se não for encontrado) |
| POST | `/` | JWT | Ministry edit | Cria ou atualiza modelos de plano (em lote). Campos: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | Salva um plano como modelo: captura as observações, os itens da ordem do culto e as posições do plano em `data`. Corpo: `{ name, ministryId }` para criar um modelo, ou `{ id }` para atualizar o snapshot de um modelo existente (nome e ministério são mantidos, a menos que sejam informados; quem chama precisa de Edição do ministério nesse modelo; 404 se não for encontrado) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Aplica um modelo a planos. Corpo: `{ planIds, serviceOrder?, positions? }`. As observações do modelo, se houver, substituem as de cada plano. `serviceOrder` (padrão true) substitui os itens da ordem do culto do plano; `positions` (padrão false) substitui as posições dele e exclui suas atribuições existentes. Retorna `{ applied }`, o número de planos; 404 se o modelo não for encontrado |
| DELETE | `/:id` | JWT | Ministry edit | Exclui um modelo de plano (404 se não for encontrado) |

## Itens do plano

Caminho base: `/doing/planItems`

Gerencia os itens da ordem do culto (cabeçalhos, seções, músicas etc.) organizados em uma estrutura de árvore pai-filho.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém um item do plano pelo ID |
| GET | `/ids?ids=` | JWT | — | Obtém vários itens do plano por IDs separados por vírgula |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Itens de música (`itemType` `song` ou `arrangementKey`, com um `relatedId`) em planos cujo `serviceDate` cai no intervalo, do mais antigo para o mais recente: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. As duas datas são obrigatórias, no formato `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Obtém todos os itens do plano (retorna estrutura de árvore) |
| GET | `/presenter/:churchId/:planId` | Public | — | Obtém os itens do plano para a visão de apresentador (retorna estrutura de árvore) |
| POST | `/` | JWT | Plan edit | Cria ou atualiza itens do plano |
| POST | `/sort` | JWT | Plan edit | Atualiza a ordem de um item do plano (reordena os irmãos) |
| DELETE | `/:id` | JWT | Plan edit | Exclui um item do plano |

## Horários dos itens do plano

Caminho base: `/doing/planItemTimes`

Registros por horário de culto para os itens da ordem do culto. Cada um vincula um item do plano (`planItemId`) a um dos horários do plano (`timeId`), com um flag `excluded` (o item fica de fora desse horário de culto) e um `positionId` opcional.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/plan/:planId` | JWT | — | Obtém os registros de cada item de um plano |
| GET | `/planItem/:planItemId` | JWT | — | Obtém os registros de um item do plano |
| POST | `/` | JWT | Plan edit | Cria ou atualiza horários de itens do plano (em lote). Campos: `planItemId`, `timeId`, `excluded`, `positionId`. Retorna 401 quando um `planItemId` não existe |
| DELETE | `/:id` | JWT | Plan edit | Exclui um horário de item do plano |

## Feed do plano

Caminho base: `/doing/planFeed`

Fornece feeds de itens do plano para o apresentador. Se não houver itens do plano, preenche automaticamente a partir do feed de venue do Lessons.church usando o `contentId` do plano.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/presenter/:churchId/:planId` | Public | — | Obtém o feed do plano para o apresentador (preenche automaticamente a partir do feed de venue se estiver vazio) |
| GET | `/signage/:planTypeId` | Public | — | Feed de sinalização do plano atual de um tipo de plano (o plano mais antigo com data de ontem em diante): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. As mensagens vêm dos itens da ordem do culto do plano, ou do feed de venue do Lessons.church vinculado quando o plano não tem itens. Retorna `{ messages: [] }` quando o tipo de plano não tem plano atual |

## Posições

Caminho base: `/doing/positions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma posição pelo ID |
| GET | `/ids?ids=` | JWT | — | Obtém várias posições por IDs separados por vírgula |
| GET | `/plan/ids?planIds=` | JWT | — | Obtém as posições de vários planos por IDs de planos separados por vírgula |
| GET | `/plan/:planId` | JWT | — | Obtém todas as posições de um plano |
| POST | `/` | JWT | Plan edit | Cria ou atualiza posições |
| DELETE | `/:id` | JWT | Plan edit | Exclui uma posição |

## Horários

Caminho base: `/doing/times`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/all?startDate=&endDate=` | JWT | — | Lista os horários da igreja. Com `startDate` e `endDate` (timestamps ISO, ambos ou nenhum), apenas os horários que se sobrepõem a esse intervalo; `400` quando algum está ausente ou não é uma data |
| GET | `/:id` | JWT | — | Obtém um horário pelo ID |
| GET | `/plans?planIds=` | JWT | — | Obtém os horários de vários planos por IDs de planos separados por vírgula |
| GET | `/plan/:planId` | JWT | — | Obtém todos os horários de um plano |
| POST | `/` | JWT | Plan edit | Cria ou atualiza horários |
| DELETE | `/:id` | JWT | Plan edit | Exclui um horário |

## Agindo em nome de uma criança {#acting-for-a-child}

O Responsável ou o Cônjuge de um domicílio pode trabalhar com os registros de serviço dos filhos do domicílio enquanto está conectado como ele mesmo. Uma criança é alguém com o papel Filho(a) que não se sabe ter 18 anos ou mais; um Responsável ou Cônjuge que se sabe ter menos de 18 anos não se qualifica. A regra é `HouseholdRole` em `Api/src/shared/helpers/`, aplicada por meio de `HouseholdAccess`.

- **Listas**: adicione `?personId=` com o id da criança a `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (somente tarefas atribuídas à criança) ou `/doing/tasks/cards/my`. `401` quando o chamador não pode agir em nome dessa pessoa.
- **Alterações**: aceitar ou recusar uma atribuição, salvar ou excluir datas de indisponibilidade e preferências de escala (envie o `personId` da criança) e `POST /doing/tasks/:id/complete` em um card atribuído à criança.

Aplicativos conectados e chaves de API agem somente para o seu proprietário, então são recusados para uma criança.

## Atribuições

Caminho base: `/doing/assignments`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/my` | JWT | — | Obtém as atribuições do usuário atual |
| GET | `/my/upcoming` | JWT | — | Até 20 atribuições do usuário atual em planos com data a partir de ontem (planos reservados, ou `prepared`, são ignorados), das mais próximas para as mais distantes: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Alimenta a prévia de atendimento na página inicial do membro |
| GET | `/my/calendar` | JWT | — | Credenciais do feed de calendário pessoal de atendimento do usuário atual: `{ churchId, personId, token }`. Passe os três como query string de `GET /public/calendar` para montar um link de assinatura. 400 quando o login não tem uma pessoa vinculada |
| GET | `/monthCounts?date=` | JWT | — | Número de atribuições não recusadas de cada pessoa em planos do mês civil de `date` (padrão: mês atual): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Contexto para escolher um voluntário para uma posição, abrangendo os membros do grupo da posição: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. `lastServed` indica quando cada pessoa atuou pela última vez antes da data deste plano; `sameDay` é o que mais ela atende nesse dia. Ambos ficam vazios quando a posição não tem grupo ou o plano não tem data |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | Feed iCalendar (`text/calendar`) das atribuições Aceitas de uma pessoa em planos publicados com data a partir de 60 dias atrás (até 500). Um evento por horário de culto que se aplica à equipe da posição, ou, na falta deles, por horário do tipo `service`; um plano sem horários utilizáveis vira um evento de dia inteiro. O `token` de `GET /my/calendar` é a credencial e precisa corresponder à igreja e à pessoa (401 caso contrário) |
| GET | `/public/respond?token=` | Public | — | Página HTML de confirmação por trás dos links Aceitar e Recusar dos e-mails de solicitação de atendimento. Mostra um botão de confirmação (e, para uma recusa, um campo de motivo opcional); nada muda até que o formulário seja enviado. O `token` assinado e com validade é a credencial: 400 quando ele é inválido ou expirado, ou quando a solicitação mudou desde então (pessoa, posição, plano ou data diferentes, ou o plano voltou para rascunho); 404 quando a atribuição não existe mais |
| GET | `/:id` | JWT | — | Obtém uma atribuição pelo ID |
| GET | `/plan/ids?planIds=` | JWT | — | Obtém as atribuições de vários planos por IDs de planos separados por vírgula |
| GET | `/plan/:planId` | JWT | — | Obtém todas as atribuições de um plano |
| POST | `/` | JWT | Plan edit | Cria ou atualiza atribuições (define o status como "Unconfirmed" por padrão) |
| POST | `/accept/:id` | JWT | — | Aceita uma atribuição (precisa ser a pessoa designada ou [o responsável dela](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Recusa uma atribuição (precisa ser a pessoa designada ou [o responsável dela](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Emite um novo token de calendário para o usuário atual, o que faz deixar de funcionar todo link emitido antes. Retorna `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Aplica a resposta contida no token: define a atribuição como Aceita ou Recusada, notifica os líderes do ministério e, em caso de recusa, armazena o campo opcional de formulário `reason` (até 255 caracteres) e preenche a posição com um substituto quando o plano tem `autoReplaceOnDecline`. Retorna uma página HTML; mesmas regras de token e erros do GET |
| POST | `/signup` | JWT | — | Inscrição própria em uma posição. Corpo: `{ positionId }`. A posição precisa permitir inscrição própria e ter vaga; cria uma atribuição Aceita. Rejeitada com "Signup deadline has passed" depois que o prazo de inscrição do plano (contado a partir do primeiro horário de culto, como acima) passa |
| DELETE | `/signup/:id` | JWT | — | Remove a própria inscrição. Rejeitada com "Removal deadline has passed" depois do prazo de inscrição do plano |
| DELETE | `/:id` | JWT | Plan edit | Exclui uma atribuição |

### Exemplo: aceitar uma atribuição

```
POST /doing/assignments/accept/assign-123
Authorization: Bearer <token>
```

```json
{
  "id": "assign-123",
  "personId": "person-456",
  "positionId": "pos-789",
  "planId": "plan-abc",
  "status": "Accepted"
}
```

## Datas de indisponibilidade

Caminho base: `/doing/blockoutDates`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | — | Obtém uma data de indisponibilidade pelo ID |
| GET | `/ids?ids=` | JWT | — | Obtém várias datas de indisponibilidade por IDs separados por vírgula |
| GET | `/my` | JWT | — | Obtém as datas de indisponibilidade do usuário atual |
| GET | `/upcoming` | JWT | — | Obtém todas as datas de indisponibilidade futuras da igreja |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Cria ou atualiza datas de indisponibilidade (define o personId como o usuário atual, se não informado) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Exclui uma data de indisponibilidade |

## Preferências de escala

Caminho base: `/doing/schedulingPreferences`

Um registro por pessoa, lido pelo preenchimento automático dos planos: `maxPerMonth` (pessoas no limite do mês civil do plano são ignoradas), `preferredTimes` (nomes de horários de culto ou horas, separados por vírgula, como `9:00`; uma pessoa cujas preferências não correspondem a nenhum horário do plano é escolhida depois das demais) e `householdScheduling` (`none`, `together` ou `apart`: se o preenchimento automático agenda a pessoa no mesmo dia que outros membros do seu domicílio).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/my` | JWT | — | Obtém a preferência de escala do usuário atual |
| GET | `/people?ids=` | JWT | — | Obtém as preferências de várias pessoas por IDs de pessoas separados por vírgula (`[]` sem `ids`) |
| GET | `/:id` | JWT | — | Obtém uma preferência de escala pelo ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Cria ou atualiza preferências de escala (em lote). `personId` assume o usuário atual por padrão. Cada pessoa tem um único registro, então salvar atualiza o existente |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Exclui uma preferência de escala |

## Tarefas {#tasks}

Caminho base: `/doing/tasks`

Uma tarefa com `workflowId` é um card de fluxo de trabalho (veja [Fluxos de trabalho](#workflows)). Os cards são adicionados manualmente com `/addToWorkflow` e alterados com as ações de card `/bulk/...` e `/:id/...` abaixo. As ações de card de `/:id/moveStep` a `/:id/snooze` retornam o card atualizado, 404 quando o card não existe e 401 quando quem chama não pode editá-lo.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Obtém as tarefas abertas do usuário atual |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Obtém uma tarefa pelo ID |
| GET | `/:id/contact` | JWT | Can view the card | Informações de contato da pessoa a que um card de fluxo de trabalho se refere: `{ personId, displayName, mobilePhone, email }`. Permite que quem chama designado, sem acesso a Pessoas, alcance a pessoa |
| GET | `/open` | JWT | Tasks.View | Todas as tarefas abertas da igreja que não são cartões de fluxo de trabalho, por `taskNumber` |
| GET | `/closed` | JWT | — | Obtém as tarefas fechadas do usuário atual |
| GET | `/timeline?taskIds=` | JWT | — | Obtém os dados de linha do tempo das tarefas por IDs separados por vírgula |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Obtém a tarefa de atualização de diretório de uma pessoa |
| GET | `/person/:personId` | JWT | Tasks.View | Todas as tarefas e cards de fluxo de trabalho sobre uma pessoa, abertos e fechados, do mais recente para o mais antigo |
| GET | `/cards/my` | JWT | — | Cards de fluxo de trabalho abertos atribuídos ao usuário atual, ordenados por `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Tudo o que um quadro de fluxo de trabalho precisa em uma única chamada: `{ workflow, steps, cards, routes, actions }`. `steps` estão na ordem de `sort`, `cards` são os cards abertos do fluxo (por `sort`, depois `taskNumber`), e `routes` e `actions` são todas as rotas de etapa e todas as ações de etapa do fluxo |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Cria ou atualiza tarefas. Adicione `?type=directoryUpdate` para tratar tarefas de atualização de diretório (envia as fotos automaticamente). Sem Tasks.Edit, uma solicitação `directoryUpdate` só pode criar uma tarefa (um `id` retorna 401), sobre quem chama ou sobre um membro do domicílio com a função Child quando quem chama é o Head ou o Spouse desse domicílio (caso contrário, 401; uma data de nascimento registrada não pode indicar que a criança tem 18 anos ou mais, nem que quem chama tem menos de 18 anos). Uma solicitação `accountDeletion` é sempre registrada sobre quem chama. Uma tarefa com `workflowId` ou `stepId` é recusada (400) |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Anexa a conversa de notas ao card. Corpo: `{ conversationId }`. A primeira conversa anexada prevalece; chamadas posteriores retornam o card sem alteração |
| POST | `/loadForGroups` | JWT | Tasks.View | Carrega tarefas de grupos específicos. Corpo: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Decide uma solicitação de exclusão de conta de um membro (uma tarefa com `taskType` `accountDeletion`). Corpo: `{ outcome, reason? }`, em que `outcome` é `approved` ou `rejected`. Aprovar anonimiza a pessoa e remove o login dela; rejeitar exige um `reason` com pelo menos 10 caracteres. Em ambos os casos a tarefa é fechada e quem fez a solicitação é avisado. 404 quando a tarefa não é uma solicitação de exclusão; 400 quando ela já está fechada ou o corpo é inválido |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Adiciona um assunto a um fluxo de trabalho como card. Corpo: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (`type` assume `person` por padrão). O card começa em `stepId`, ou na primeira etapa do fluxo, e as ações e as rotas `onEnter` dessa etapa são executadas. Um assunto que já tenha um card aberto no fluxo recebe esse card de volta, em vez de um segundo. Retorna o card (`{}` quando o fluxo não tem etapas); 400 para um fluxo de confirmação de atendimento, cujos cards são emitidos a partir de um plano |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Adiciona várias pessoas a um fluxo de trabalho. Corpo: `{ workflowId, stepId?, people: [{ id, label }] }`. Pessoas que já têm um card aberto no fluxo são ignoradas. Retorna os cards criados; 400 para um fluxo de confirmação de atendimento |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Move vários cards para uma etapa, como faz `/:id/moveStep`. Corpo: `{ ids, stepId }`. Retorna `{ updated, skipped }` (arrays de IDs); um card é ignorado quando não existe, quando quem chama não pode editá-lo, ou quando `stepId` não está no fluxo dele |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Conclui vários cards sem uma rota de resultado, como faz `/:id/complete`. Corpo: `{ ids }`. Retorna `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Reatribui vários cards. Corpo: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Retorna `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | Adia vários cards. Corpo: `{ ids, days }` ou `{ ids, until }`, como em `/:id/snooze`. Retorna `{ updated, skipped }`; com um adiamento inválido, todos os IDs voltam em `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Move um card para outra etapa do seu fluxo. Corpo: `{ stepId }` (400 quando a etapa não está no fluxo do card). É uma movimentação manual: as ações e as rotas `onEnter` da etapa não são executadas, mas o prazo dela e, para um card sem responsável, o responsável padrão ainda se aplicam |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Move manualmente um card para a próxima etapa na ordem de `sort`. O card é retornado sem alteração quando não há próxima etapa |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Move manualmente um card para a etapa anterior. O card é retornado sem alteração quando não há etapa anterior |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | Conclui a etapa atual de um card. Corpo: `{ routeId? }`. Com o ID de uma rota da etapa atual do card, o card segue por ela: para o `targetStepId` da rota (executando as ações e as rotas `onEnter` dessa etapa), ou, para um `targetWorkflowId`, o card é fechado e um novo card para o mesmo assunto começa nesse fluxo. Sem rota, ou com uma rota sem destino, o card é fechado. Um card de confirmação de atendimento não é fechado dessa forma: ele permanece aberto, adiado até o prazo de resposta, até que o voluntário responda |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Fecha um card sem executar rotas ou ações, e registra `Removed` no histórico dele. Use isso para tirar um card de um quadro; `DELETE /:id` recusa cards de fluxo de trabalho |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Reatribui um card. Corpo: `{ assignedToType, assignedToId, assignedToLabel }`. A mudança é registrada no histórico do card, e uma pessoa recém-atribuída é notificada, a menos que tenha atribuído o card a si mesma |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | Fixa ou desfixa a atribuição de um card. Corpo: `{ pinned }` (padrão true). Enquanto fixado, o responsável padrão de uma etapa não é aplicado quando o card entra nela |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | Adia um card. Corpo: `{ days }` (um número positivo) ou `{ until }` (uma data e hora futura, usada quando os dois são enviados); 400 `Invalid snooze date` caso contrário. Define `snoozedUntil`, e a pessoa atribuída é notificada quando o adiamento termina |
| DELETE | `/:id` | JWT | Tasks.Edit | Exclui permanentemente uma tarefa comum (404 se não for encontrada). Cards de fluxo de trabalho e solicitações de exclusão de conta são recusados com 400: feche um card com `POST /:id/remove` e resolva uma solicitação de exclusão com `POST /:id/accountDeletionDecision` |

## Fluxos de trabalho {#workflows}

Caminho base: `/doing/workflows`

Os fluxos de trabalho substituíram as automações anteriores: os endpoints `/doing/automations` e `/doing/actions` não existem mais, e uma automação agendada agora é um gatilho de fluxo do tipo `schedule`. As peças se encaixam assim:

- Um **fluxo de trabalho** é um quadro formado por **etapas** ordenadas (as colunas dele). Fluxos podem ser organizados sob uma **categoria de fluxo de trabalho**.
- Um **card** é uma tarefa com um `workflowId` e um `stepId`, sobre um assunto (geralmente uma pessoa, em `associatedWithType` e `associatedWithId`). Cards são adicionados e movidos pelas ações de card em [Tarefas](#tasks); `POST /doing/tasks` os recusa.
- Uma etapa tem **ações de etapa**, executadas na ordem de `sort` quando um card entra na etapa (enviar um e-mail ou texto, aguardar alguns dias, adicionar a pessoa a um grupo, criar uma tarefa, chamar um webhook etc.), e **rotas de etapa**, que decidem para onde o card vai em seguida. As rotas `onEnter` o movem automaticamente, sempre ou quando a pessoa atende às condições da rota. As rotas `onComplete` são os resultados que quem chama escolhe ao concluir o card; uma leva a outra etapa, a outro fluxo, ou fecha o card.
- **Gatilhos de fluxo** adicionam cards automaticamente. Um gatilho `event` dispara com a atividade em outras partes da API (uma pessoa criada, uma doação, um envio de formulário, a entrada em um grupo e outros) e a filtra com uma árvore de condições armazenada no gatilho. Um gatilho `schedule` é avaliado pouco depois da meia-noite no fuso horário da igreja e adiciona cada pessoa que atende às suas **condições**, que são agrupadas com AND/OR por **conjunções**. As rotas de etapa `personMatch` usam as mesmas condições e conjunções.
- Cada vez que um gatilho adiciona um card, ele registra uma **execução** (`pending`, `success`, `failed` ou `paused`). Uma tentativa com falha é repetida automaticamente, até 6 tentativas no total, e as execuções podem ser repetidas, pausadas e retomadas manualmente.

Um fluxo cujo `workflowType` é `assignmentConfirmation` é um fluxo de confirmação de atendimento. Seus cards são emitidos a partir de um plano, um por atribuição (`POST /doing/plans/:id/issueRequests`), e se fecham quando o voluntário aceita ou recusa, quando a solicitação é alterada ou retirada, ou quando o prazo de resposta passa.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Tasks.View | Lista todos os fluxos de trabalho da igreja, por `sort` e depois por nome |
| GET | `/:id` | JWT | Tasks.View | Obtém um fluxo de trabalho pelo ID |
| GET | `/:id/report` | JWT | Tasks.View | Relatório do quadro: `{ stepCounts, overdue, throughput }`. `stepCounts` são os cards abertos por etapa (`[{ stepId, count }]`), `overdue` são os cards abertos além do `dueDate` e não adiados (o prazo mais antigo primeiro), e `throughput` são os cards fechados por dia nos últimos 30 dias (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Modelos iniciais para novos fluxos de trabalho: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza fluxos de trabalho (em lote). Campos: `name`, `categoryId`, `active`, `sort`, `workflowType`. `workflowType` precisa estar vazio ou ser `assignmentConfirmation`, e não pode ser alterado depois que o fluxo existe (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Cria um fluxo de trabalho a partir de um modelo inicial, com as etapas, as ações de etapa e as rotas do modelo. Corpo: `{ templateKey, name? }`. 404 para uma chave desconhecida. O modelo `assignmentConfirmation` envia textos, então também exige Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Copia um fluxo de trabalho, com o nome do original mais `(copy)`, junto com as etapas e as ações de etapa. As rotas de etapa e as condições delas são copiadas somente para um fluxo de confirmação de atendimento; gatilhos e cards nunca são copiados. Retorna o novo fluxo; 404 se o original não for encontrado, e 401 quando quem chama não tem a permissão para uma de suas [ações de etapa](#workflow-step-actions) |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui um fluxo de trabalho com seus gatilhos, etapas, ações de etapa e rotas de etapa. Os cards abertos dele são fechados, não excluídos |

## Categorias de fluxo de trabalho

Caminho base: `/doing/workflowCategories`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Tasks.View | Lista as categorias de fluxo de trabalho, por `sort` e depois por nome |
| GET | `/:id` | JWT | Tasks.View | Obtém uma categoria de fluxo de trabalho pelo ID |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza categorias de fluxo de trabalho (em lote). Campos: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui uma categoria de fluxo de trabalho. Os fluxos que a referenciam são mantidos como estão |

## Etapas do fluxo de trabalho

Caminho base: `/doing/workflowSteps`

Uma etapa pertence a um fluxo (`workflowId`) e tem um `name`, um `sort`, `instructions` opcionais, um responsável padrão (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) atribuído a um card sem responsável que entra na etapa, e `expectedResponseDays`, que define o prazo do card ao entrar.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lista as etapas de um fluxo na ordem de `sort` |
| GET | `/:id` | JWT | Tasks.View | Obtém uma etapa pelo ID |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza etapas (em lote) |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui uma etapa e suas ações de etapa. Os cards abertos na etapa passam para a primeira etapa restante do fluxo, ou são fechados quando não resta nenhuma etapa; cards de confirmação de atendimento na etapa são fechados |

## Rotas das etapas do fluxo de trabalho

Caminho base: `/doing/workflowStepRoutes`

Uma rota pertence a uma etapa (`stepId`, com seu `workflowId`) e tem um `trigger` (`onEnter` ou `onComplete`), um `kind` (`always`, `personMatch` ou `outcome`), um `label` e um `sort`. Seu destino é `targetStepId` para avançar dentro do fluxo, `targetWorkflowId` (somente `onComplete`) para passar o assunto a outro fluxo, ou nenhum dos dois para fechar o card. Quando um card entra em uma etapa, suas rotas `onEnter` são verificadas na ordem de `sort`, e a primeira que corresponder é seguida.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/step/:stepId` | JWT | Tasks.View | Lista as rotas de uma etapa na ordem de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lista todas as rotas de um fluxo |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza rotas (em lote). Salvar uma rota `personMatch` também cria sua conjunção raiz (`groupType` `and`), quando ela não existe, pronta para as condições |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui uma rota com suas condições e conjunções |

## Ações das etapas do fluxo de trabalho {#workflow-step-actions}

Caminho base: `/doing/workflowStepActions`

Uma ação pertence a uma etapa (`stepId`) e tem um `sort`, um `actionType` e um `config`, uma string JSON cujas chaves dependem do tipo:

- `delay`: `days`. Estaciona o card; as ações restantes da etapa são executadas quando a espera termina.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Ambos vão para a pessoa do card.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Envia `{ cardId, workflowId, stepId, personId, personName }` como JSON.
- `sendAssignmentRequest` (somente fluxos de confirmação de atendimento): `channel` (`email` ou `sms`), `message`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/step/:stepId` | JWT | Tasks.View | Lista as ações de uma etapa na ordem de `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lista as ações de todas as etapas de um fluxo |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza ações de etapa (em lote). 404 quando o `stepId` de uma ação não é encontrado; 400 quando `config` não é JSON válido. `sendAssignmentRequest` só é aceita em um fluxo de confirmação de atendimento, precisa de um `channel` de `email` ou `sms` (400), e com `sms` também exige Texting.Send (401). Esses fluxos recusam `sendEmail`, `sendText` e `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui uma ação de etapa |

## Gatilhos de fluxo de trabalho

Caminho base: `/doing/workflowTriggers`

Um gatilho tem um `name`, um `triggerKind` (`event`, o padrão, ou `schedule`), o `workflowId` ao qual adiciona cards e um `stepId` opcional para começar (caso contrário, a primeira etapa do fluxo). Um gatilho `event` também tem um `eventType` e `conditions`, uma string JSON que contém uma árvore de filtro: nós de grupo, `{ type: "group", conjunction, children }` com uma `conjunction` de `AND` ou `OR`, e nós de condição, `{ type: "condition", field, operator, value }`, cujo `operator` é um de `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in` ou `notIn`. `GET /fields` lista os tipos de evento e os campos que cada um oferece. Um gatilho `schedule` tem `recurs` (`daily`, `weekly`, `monthly` ou `yearly`), que limita cada pessoa a um card do gatilho por período, ou a um único card para sempre quando vazio; suas condições são [Condições](#conditions) agrupadas por [Conjunções](#conjunctions). Com `oncePerSubject` (padrão true), um assunto que já teve um card no fluxo não é adicionado de novo; `allowRepeatAfterClose` (padrão false) restringe isso a assuntos com um card aberto. `active` assume true por padrão.

Uma execução é `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, em que `eventType` é o evento de origem, `schedule` ou `runNow`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Tasks.View | Lista todos os gatilhos da igreja, por nome |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Lista os gatilhos que adicionam cards a um fluxo |
| GET | `/fields` | JWT | Tasks.View | Os tipos de evento que um gatilho `event` pode usar e os campos que suas condições podem testar: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | As 100 execuções mais recentes de um gatilho, da mais recente para a mais antiga |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | As 200 execuções mais recentes de um fluxo, da mais recente para a mais antiga |
| GET | `/check` | Internal | — | Executa agora todo gatilho `schedule` ativo, para todas as igrejas. É um recurso de reserva servidor a servidor para o temporizador agendado, protegido pelo header da chave de API interna (401 sem ele). Retorna `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza gatilhos (em lote). Adicionar um gatilho para um evento `donation.` ou `subscription.`, ou apontar um deles para outro fluxo de trabalho, também exige Donations.View (401 sem ela). Salvar um gatilho `schedule` também cria sua conjunção raiz (`groupType` `and`), quando ela não existe |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Aplica um gatilho a todos que se enquadram nele agora. Um gatilho `schedule` executa suas condições com as regras habituais de uma vez por período e uma vez por pessoa. Um gatilho `event` é suportado para `person.created` e `person.updated` (todos que atendem às suas condições) e para `group.member.added` e `list.member.added` (os membros atuais do grupo ou da lista nomeados nas condições), pulando quem já teve um card no fluxo. Retorna `{ created, skipped }`; 400 com `{ error }` para qualquer outro tipo de evento ou quando falta a condição de grupo ou de lista; 404 se não for encontrado |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | Desativa um gatilho e pausa as execuções pendentes dele. Retorna o gatilho; 404 se não for encontrado |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | Reativa um gatilho e devolve as execuções pausadas dele para pendentes, com vencimento imediato. Retorna o gatilho; 404 se não for encontrado |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Repete uma execução agora e a retorna com o novo status. 404 se não for encontrada; 400 quando ela já foi concluída com sucesso ou quando o gatilho foi excluído |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | Pausa uma execução pendente para que não seja repetida. 404 se não for encontrada; 400 quando ela não está pendente |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Devolve uma execução pausada para pendente, com vencimento imediato. 404 se não for encontrada; 400 quando ela não está pausada |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui um gatilho com suas condições e conjunções |

## Condições {#conditions}

Caminho base: `/doing/conditions`

Uma condição é um teste na árvore de condições de um gatilho `schedule` de fluxo ou de uma rota de etapa `personMatch`. Ela pertence a uma conjunção (`conjunctionId`) e tem `field`, `fieldData`, `operator`, `value` e `label`. `field` pode ser `today` (um teste sobre a data atual da igreja; `fieldData`, uma string JSON, pode definir `datePart` como `dayOfMonth`, `dayOfWeek` ou `month`), `giving` (doadores regulares que pararam de doar; `fieldData` define `regularWeeks`, `minWeeks` e `lapsedWeeks`), ou um campo de pessoa que o módulo de membership compara, em que `value` pode ser um token relativo, como `{currentMonth}`. Salvar ou excluir uma condição cujo `field` é `giving` exige Donations.View além de Tasks.Admin.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | Tasks.View | Obtém uma condição pelo ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtém todas as condições de um gatilho de fluxo |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtém todas as condições de uma rota de etapa |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Cria ou atualiza condições |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Exclui uma condição |

## Conjunções {#conjunctions}

Caminho base: `/doing/conjunctions`

Conjunções agrupam condições em uma árvore. Cada uma pertence a exatamente um dono, um gatilho de fluxo (`triggerId`) ou uma rota de etapa (`stepRouteId`), e pode ficar aninhada sob outra conjunção (`parentId`; a raiz não tem nenhuma). Um `groupType` de `OR` corresponde a pessoas que atendem a qualquer uma de suas condições ou grupos filhos; qualquer outro valor exige que todos sejam atendidos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | Tasks.View | Obtém uma conjunção pelo ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Obtém todas as conjunções de um gatilho de fluxo |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Obtém todas as conjunções de uma rota de etapa |
| POST | `/` | JWT | Tasks.Admin | Cria ou atualiza conjunções |
| DELETE | `/:id` | JWT | Tasks.Admin | Exclui uma conjunção |

## Autenticações de provedores de conteúdo

Caminho base: `/doing/contentProviderAuths`

Gerencia os registros de autenticação OAuth de provedores externos de conteúdo (por exemplo, integrações com softwares de apresentação).

`accessToken` e `refreshToken` são criptografados em repouso com `EncryptionHelper` e descriptografados na leitura. A API retorna `accessToken` como um token em texto simples e omite `refreshToken` de todas as respostas; os clientes renovam por meio de `POST /refresh`. Registros salvos antes da criptografia contêm texto simples (que nunca contém `|`); eles são lidos como estão e criptografados na próxima vez que forem salvos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Plans.Edit | Lista todas as autenticações de provedores de conteúdo |
| GET | `/:id` | JWT | Plans.Edit | Obtém uma autenticação de provedor de conteúdo pelo ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Obtém várias autenticações de provedores de conteúdo por IDs separados por vírgula |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Obtém todas as autenticações de provedores de conteúdo de um ministério |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Obtém o registro de autenticação de um ministério e provedor específicos |
| GET | `/church` | JWT | Plans.Edit | Lista as conexões no nível da igreja, os registros sem `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Obtém a conexão no nível da igreja de um provedor |
| POST | `/` | JWT | Plans.Edit | Cria ou atualiza autenticações de provedores de conteúdo |
| POST | `/church/:providerId` | JWT | Plans.Edit | Cria ou substitui a conexão no nível da igreja de um provedor. Corpo: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. `accessToken` é obrigatório (400); um `refreshToken` omitido mantém o armazenado, e `tokenType` assume `Bearer` por padrão |
| POST | `/exchange` | JWT | Plans.Edit | Conclui o login OAuth (PKCE) de um provedor no servidor e armazena os tokens. Corpo: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Salva na conexão desse ministério quando `ministryId` é enviado, caso contrário na conexão no nível da igreja, substituindo o que estava armazenado. 400 quando um parâmetro está ausente, o provedor não oferece suporte à troca de código ou a troca falha |
| POST | `/refresh` | JWT | Plans.Edit | Retorna uma conexão com um token de acesso utilizável, renovando-o antes quando ele expirou. Corpo: `{ providerId, ministryId? }`. Os clientes renovam por esta rota porque as respostas deste controller omitem `refreshToken`. 404 `Not linked` quando não há conexão; 400 quando não pode ser renovado |
| DELETE | `/:id` | JWT | Plans.Edit | Exclui uma autenticação de provedor de conteúdo |

## Proxy de provedor

Caminho base: `/doing/providerProxy`

Encaminha requisições para provedores externos de conteúdo (por exemplo, ProPresenter, EasyWorship). Renova os tokens automaticamente quando expiram.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/browse` | JWT | Plans.Edit | Navega pelos arquivos do provedor de conteúdo. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Obtém as apresentações de um provedor de conteúdo. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Obtém uma playlist de um provedor de conteúdo. Corpo: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Obtém as instruções de um item de conteúdo. Corpo: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Obtém as instruções expandidas de um item de conteúdo. Corpo: `{ ministryId, providerId, path }` |

## Telas

Caminho base: `/doing/screens`

Telas de sinalização são os dispositivos da igreja registrados no app FreePlay. Uma tela reproduz a agenda do grupo de telas ao qual está atribuída (o `contentType` do dispositivo é `freeplayScreen` e o `contentId` é o ID do grupo de telas). As duas rotas de dispositivo são chamadas pela própria tela e se autenticam com o segredo do dispositivo no header `x-device-secret`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Plans.Edit | Lista os dispositivos FreePlay da igreja: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. `screenGroupId` e `screenGroupName` são definidos para um dispositivo atribuído a um grupo de telas; `status` é o último relatório enviado a `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: o fuso horário em que os horários das entradas de agenda são lidos (o da igreja, senão o do campus dela, senão `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | O manifesto de reprodução que uma tela baixa: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. `occurrences` é a agenda do grupo de telas para os próximos 7 dias, com sobreposições resolvidas (`[{ id, title, start, end, endBehavior, items }]`), `fallback` são os itens da playlist padrão do grupo, e `rev` é um hash do conteúdo para detectar alterações. Cada item tem `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, `headers` opcionais de requisição e `resolve` (`url`, ou `lan` para mídia que a tela encontra na rede local). Exige o header `x-device-secret` (401); 404 quando o dispositivo não está atribuído a um grupo de telas ou o grupo não existe mais |
| POST | `/status/:deviceId` | Public | — | Relata o status de uma tela. O corpo JSON é armazenado como o `status` do dispositivo e o `lastActiveDate` é atualizado. Exige o header `x-device-secret` (401) |

## Prontidão das telas {#screen-readiness}

Caminho base: `/doing/screenReadiness`

Configurações do e-mail opcional de sábado que lista as telas não prontas para o domingo.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. `people` lista quem pode ser escolhido, como `[{ id, displayName }]`: todos com Plans.Edit, administradores da igreja e quem faz a chamada |
| POST | `/` | JWT | Plans.Edit | Salva as configurações. Corpo: `{ enabled, personIds }`. IDs que não estão em `people` são descartados. Retorna `{ enabled, personIds }` salvos; `400` quando `enabled` é true e não sobra ninguém |

## Grupos de telas

Caminho base: `/doing/screenGroups`

Um grupo de telas é um conjunto de telas que compartilham uma mesma agenda. `defaultPlaylistId` indica a playlist de reserva do grupo, retornada como `fallback` no manifesto da tela.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Plans.Edit | Lista os grupos de telas, por nome |
| GET | `/:id` | JWT | Plans.Edit | Obtém um grupo de telas pelo ID |
| POST | `/` | JWT | Plans.Edit | Cria ou atualiza grupos de telas (em lote). Campos: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Exclui um grupo de telas e suas entradas de agenda |

## Playlists

Caminho base: `/doing/playlists`

Uma playlist é uma lista nomeada e ordenada de `items` de mídia, cada um `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }`, com um `mediaType` de `video`, `image` ou `audio`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Plans.Edit | Lista as playlists, por nome |
| GET | `/:id` | JWT | Plans.Edit | Obtém uma playlist pelo ID |
| POST | `/` | JWT | Plans.Edit | Cria ou atualiza playlists (em lote). Campos: `name`, `items`; o servidor define `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Exclui uma playlist |

## Entradas de agenda

Caminho base: `/doing/scheduleEntries`

Uma entrada de agenda coloca conteúdo na agenda de um grupo de telas (`screenGroupId`). `targetType` é `playlist` (`targetId` é um ID de playlist), `planType` (`targetId` é um ID de tipo de plano, e a tela reproduz o plano atual desse tipo), ou `providerFolder` (`providerId` e `providerPath`). `start` e `end` são horários de relógio no fuso horário da igreja, escritos como `YYYY-MM-DDTHH:mm:ss` sem deslocamento. `recurrenceRule` é uma string RRULE do iCalendar (uma regra que se repete com mais frequência que diária reproduz uma vez), e `exceptionDates` lista as datas a pular. `endBehavior` é `loop` (padrão), `fallback` ou `teacherPaced`; o antigo `holdLast` é reproduzido como `teacherPaced`. `enabled` assume true por padrão. Quando entradas se sobrepõem, a que começou por último é reproduzida.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Plans.Edit | Lista todas as entradas de agenda da igreja, por `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Lista as entradas de agenda de um grupo de telas, por `start` |
| GET | `/:id` | JWT | Plans.Edit | Obtém uma entrada de agenda pelo ID |
| POST | `/` | JWT | Plans.Edit | Cria ou atualiza entradas de agenda (em lote) |
| DELETE | `/:id` | JWT | Plans.Edit | Exclui uma entrada de agenda |

## Páginas relacionadas

- [Endpoints de Membership](./membership.md) — Pessoas, grupos, funções e permissões
- [Endpoints de Attendance](./attendance.md) — Rastreamento de cultos e visitas
- [Estrutura do módulo](../module-structure.md) — Padrões de organização do código

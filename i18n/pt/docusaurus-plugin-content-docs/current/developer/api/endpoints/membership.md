---
title: "Endpoints de Membership"
description: "Referência de endpoints da API de Membership da ChurchApps: pessoas, domicílios, grupos, listas, campos personalizados, funções, formulários, configurações, domínios, webhooks e logs de auditoria, com regras de autenticação e permissão."
---

# Endpoints de Membership

<div class="article-intro">

O módulo Membership gerencia pessoas, igrejas, campi, grupos, domicílios, listas salvas, campos personalizados de pessoas, funções, permissões, formulários e configurações. É o maior módulo e fornece a camada central de identidade e autorização para todos os outros módulos. Ele também abriga as ferramentas administrativas no nível da igreja: domínios e sites, webhooks, o log de auditoria, lotes que podem ser desfeitos, exportação e exclusão de dados conforme a GDPR e as verificações de integridade do servidor.

</div>

**Caminho base:** `/membership`

## Pessoas {#people}

Caminho base: `/membership/people`

Quando uma linha lista **Member**, quem chama sem People.View é admitido de acordo com a configuração `directoryVisibility` da igreja: `Members` (o padrão) admite o status de membro Member ou Staff, `Regular Attendees` acrescenta Regular Attendee, `Everyone` acrescenta Visitor, e `Staff` não admite ninguém.

Quem chama admitido como **Member** que também não tem People.Edit recebe campos de diretório somente nas rotas que listam ou pesquisam pessoas: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole` e `allowDirectMessages`. `contactInfo` deixa de fora tudo o que a pessoa oculta, e uma busca por e-mail ou telefone não corresponde a um valor que quem chama não pode ver.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | Lista todas as pessoas da igreja. Quem chama sem People.View ou People.Edit recebe apenas campos do diretório. Toda pessoa que tem um núcleo familiar também traz `householdOrder`, a posição dela nele contando a partir de 0: chefe, cônjuge, filhos e, depois, os demais, cada grupo do mais velho para o mais novo e depois por nome. É calculado a partir das pessoas retornadas e nunca é salvo, para que os clientes possam ordenar uma família sem datas de nascimento |
| GET | `/list?pageSize=` | JWT | People.View or Member | Pessoas em ordem alfabética (sobrenome, depois nome). `pageSize` limita quantas são retornadas; omita-o ou envie `0` para todas. Quem chama sem People.View precisa de acesso ao diretório e recebe a visão de diretório: pessoas que cancelaram a exibição e quem estiver fora do nível `directoryVisibility` da igreja ficam de fora, e os campos de contato que quem chama não pode ver são removidos |
| GET | `/:id` | JWT | People.View or own record | Obtém uma pessoa pelo ID (inclui envios de formulários) |
| GET | `/:id/household` | JWT | People.View or Member | O domicílio da pessoa, como o diretório o lista: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` quando a pessoa não tem domicílio ou não está listada no diretório |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Obtém várias pessoas por IDs separados por vírgula. Quem chama com People.ViewNames sem People.View recebe o modelo básico, deixando de fora as pessoas que cancelaram a exibição (exceto quem chama) |
| GET | `/basic?ids=` | JWT | — | Obtém informações básicas (somente o nome) de várias pessoas |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, ordenado por sobrenome e depois por nome, para IDs separados por vírgula que quem chama já possui, para que funções sem People.View (doações, presença) possam identificar pessoas. Sem busca e sem filtro de diretório |
| POST | `/names` | JWT | Any church permission | Igual a `GET /names`. Corpo: `{ peopleIds }` (ou `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Pessoas adicionadas recentemente. Quem chama com People.ViewNames sem People.View (mesmo membros com acesso ao diretório) recebe o modelo básico (`id`, `name.display`, `photo`, `membershipStatus`), deixando de fora as pessoas que cancelaram a exibição |
| GET | `/guest-register/options?churchId=` | Public | — | Lista de verificação do cadastro de visitantes por QR: retorna `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, cada um com `"off"`, `"optional"` ou `"required"` (lido da configuração pública `guestRegistrationFields`; valores ausentes ou malformados caem para e-mail e telefone opcionais, e o restante desativado). Exige `enableQRGuestRegistration`, a menos que a requisição traga um token de site ou igreja correspondente; tem limite de taxa (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Busca pessoas por nome ou e-mail (até 100, ordenadas por sobrenome e depois por nome). Quem chama com People.ViewNames sem People.View (mesmo membros com acesso ao diretório) recebe uma busca por nome que retorna o modelo básico; uma busca por `email` retorna `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Busca por número de telefone |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Obtém as pessoas de um grupo específico. `401` a menos que quem chama tenha GroupMembers.View ou pertença ao grupo |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Obtém todas as pessoas de um domicílio. Quem tem Attendance.Checkin, mas nenhuma das permissões de pessoas, recebe o modelo de check-in (nome, foto, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Qualquer outra pessoa sem People.View ou People.Edit só pode ler o próprio domicílio (caso contrário, 401) |
| GET | `/attendance` | JWT | People.Edit | Carrega os participantes com filtros (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Contagens das pessoas da igreja: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. `ageGroups` tem uma entrada `{ group, female, male, unassigned }` por faixa etária (`0-3` a `65+`, contando somente pessoas com data de nascimento). As demais são listas `{ name, count }` (`campus` também traz o `id` do campus), e valores em branco são contados como `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Varredura, em toda a igreja, de prováveis registros duplicados. Retorna até 100 pares como `{ person1, person2, matchedOn }`, em que `matchedOn` lista `email`, `phone` e/ou `nameBirthDate` (mesmo primeiro nome, sobrenome e data de nascimento). Correspondências de e-mail e telefone também exigem o mesmo primeiro nome, e um valor compartilhado por mais de seis pessoas é ignorado |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | Carrega os dados de linha do tempo de pessoas e grupos. Sem People.View, as pessoas voltam como o modelo básico, sem aquelas que optaram por sair. Sem GroupMembers.View, grupos confidenciais dos quais quem chama não faz parte são deixados de fora |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Obtém a pessoa para a visão de diretório (respeita as preferências de visibilidade). Envie `all` como ID para o diretório inteiro. Com People.View, quem chama recebe o registro completo com os envios de formulários, ou todas as pessoas no caso de `all`. Quem pede o próprio registro também recebe o registro completo. Qualquer outra pessoa precisa de acesso ao diretório (caso contrário, 401) e recebe o nome, a foto, `membershipStatus` e os campos de contato que as regras de visibilidade permitem ver; para `all`, recebe o modelo básico das pessoas do nível `directoryVisibility` da igreja, sem as que cancelaram a exibição |
| GET | `/claim/:churchId` | JWT | — | Reivindica um registro de pessoa para o usuário atual em uma igreja |
| POST | `/` | JWT | People.Edit or EditSelf | Cria ou atualiza pessoas (em lote) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Busca pessoas (variante POST). Corpo: `{ term }` ou `{ email }`; mesmas regras de somente nomes de `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Busca com múltiplas condições (idade, birthMonth, membershipStatus etc.). Uma condição `hasLogin` (`"true"` ou `"false"`) exige People.View e retorna 403 sem ela. O corpo é uma lista de condições; um corpo vazio significa nenhuma condição, e qualquer outro corpo que não seja uma lista retorna 400 |
| POST | `/loadOrCreate` | Public | — | Encontra ou cria uma pessoa pelo e-mail. Corpo: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | Cadastro de visitantes por QR. Corpo: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (de 1 a 10 membros; email, phone e maritalStatus se aplicam somente ao primeiro membro). Campos que a igreja desativou são descartados; campos obrigatórios ausentes ou valores inválidos retornam 400. Primeiro reutiliza pessoas existentes: um membro corresponde quando exatamente uma pessoa não removida tem o mesmo primeiro nome (sem diferenciar maiúsculas e minúsculas) e o mesmo e-mail ou os mesmos dígitos de telefone (residencial, comercial ou celular); um membro sem e-mail nem telefone corresponde pelo primeiro nome dentro do domicílio correspondido. Pessoas correspondidas nunca são editadas. Membros não correspondidos entram no domicílio correspondido ou, caso contrário, em um novo domicílio (com o sobrenome do primeiro membro), como `membershipStatus: "Visitor"` com o `address` compartilhado. Salva `comments` como uma nota no primeiro membro, adiciona todos ao grupo privado `guestRegistrationGroupId`, se definido, e — quando `guestRegistrationRecordAttendance` é `"true"` — registra a presença nos horários de culto agendados desse grupo cuja janela de check-in esteja aberta agora. Retorna `{ householdId, people: [{ id, name }] }`, repetindo os nomes enviados em vez dos armazenados. As mesmas regras de opt-in, de token e de limite de taxa se aplicam à chamada de opções |
| POST | `/household/:householdId` | JWT | People.Edit | Atualiza as atribuições de membros do domicílio |
| POST | `/public/email` | Public | — | Envia um e-mail a uma pessoa. Corpo: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Compara um conjunto de dados com as pessoas existentes, por exemplo antes de criar um registro. Corpo: `{ email, phone, firstName, lastName, birthDate }` (todos opcionais). Retorna até 25 pessoas cujo e-mail corresponde, cujo número residencial, comercial ou celular tem os mesmos dígitos, ou que compartilham primeiro nome, sobrenome e data de nascimento. Retorna `[]` quando o corpo não tem e-mail, nem telefone, nem nome completo com data de nascimento. Quem chama sem People.View recebe apenas as pessoas que o diretório lista |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | Mescla dois registros. Corpo: `{ winnerId, loserId, person? }`, em que `person` contém os valores de campos a manter. Participações em grupos, presenças, doações, formulários, anotações e o restante são transferidos para `winnerId`, e `loserId` é removido, tudo ou nada. Quem chama também precisa de acesso de visualização aos membros de grupos, presenças e doações, acesso aos formulários e acesso de edição a tudo em que a pessoa removida tenha registros; caso contrário, `401` com o motivo em `error`. `400` quando um id está ausente, os dois são iguais ou `loserId` é o próprio registro de quem chama; `404` quando alguma das pessoas não é encontrada. Retorna `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Chave da estação | Attendance.Checkin | Adiciona um visitante a um domicílio existente a partir de uma estação de check-in. Corpo: `{ first, last, email, householdId }`. Retorna `{ id }`. `403` para qualquer outro tipo de credencial; `400` quando um campo está ausente ou o domicílio não existe |
| POST | `/familyMember` | JWT | People.EditSelf | Adiciona uma pessoa ao domicílio do próprio chamador. Corpo: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; somente `first` é obrigatório (400 sem ele). `last` assume o sobrenome do chamador, e `householdRole` (`Head`, `Spouse`, `Child` ou `Other`) assume `Other`. Quem chama e não é o Responsável ou o Cônjuge do domicílio (ou que se sabe ter menos de 18 anos) não pode adicionar um `Head` ou `Spouse`; o papel é salvo como `Other`. `photo` é uma data URL PNG de até 5 MB; qualquer outra coisa é ignorada. Retorna 403 quando a igreja tem um grupo de aprovação do diretório (a configuração `directoryApprovalGroupId`), e 401 quando quem chama não tem registro de pessoa ou domicílio. Envia `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Define os mesmos valores em várias pessoas. Corpo: `{ personIds, updates }`, em que `updates` pode conter `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade` e `school`; outras chaves são ignoradas. Retorna 400 quando `personIds` está vazio ou `updates` não tem nenhuma dessas chaves, e 404 (com `missingIds`) quando algum ID não está na igreja, caso em que nada é alterado. Retorna `{ success, updatedIds, count, batchId }` e envia `person.updated` para cada pessoa. O `batchId` pode ser desfeito por meio de [Lotes](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Exclui várias pessoas de uma vez. Corpo: `{ personIds }`. Retorna 400 quando a lista está vazia e 404 (com `missingIds`) quando algum ID não está na igreja, caso em que nada é excluído. Retorna `{ success, deletedIds, count, batchId }` e envia `person.destroyed` para cada pessoa. O `batchId` pode ser desfeito por meio de [Lotes](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Exclui uma pessoa |

### Exemplo: buscar pessoas

```
GET /membership/people/search?term=John
Authorization: Bearer <token>
```

```json
[
  {
    "id": "abc-123",
    "name": { "first": "John", "last": "Smith" },
    "contactInfo": { "email": "john@example.com" },
    "membershipStatus": "Member"
  }
]
```

### Exemplo: criar uma pessoa

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Usuários {#users}

Caminho base: `/membership/users`

Consulte [Autenticação e permissões](./authentication.md) para os endpoints de login, registro e gerenciamento de senhas.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/login` | Public | — | Faz login (e-mail/senha, renovação de JWT ou authGuid) |
| POST | `/register` | Public | — | Registra um novo usuário |
| POST | `/forgot` | Public | — | Envia e-mail de redefinição de senha |
| POST | `/setPasswordGuid` | Public | — | Define a senha usando o GUID de autenticação do link do e-mail |
| POST | `/verifyCredentials` | Public | — | Verifica e-mail/senha e retorna as igrejas associadas |
| POST | `/loadOrCreate` | JWT | — | Encontra ou cria um usuário pelo e-mail ou userId |
| POST | `/setDisplayName` | JWT | — | Atualiza o nome e o sobrenome do usuário |
| POST | `/updateEmail` | JWT | — | Altera o endereço de e-mail de um usuário. Corpo: `{ email, userId?, code? }`. Quando quem chama altera o próprio endereço e o servidor pode enviar e-mails, uma solicitação sem `code` envia um código de 6 dígitos para o novo endereço e retorna o usuário sem alterações com `codeSent: true`; repetir com `code` em até 15 minutos efetiva a alteração. 400 para código errado ou expirado, 429 após códigos ou tentativas demais |
| POST | `/updatePassword` | JWT | — | Altera a senha do usuário (mínimo de 6 caracteres) |
| POST | `/updateOptedOut` | JWT | — | Define a situação de cancelamento de exibição de uma pessoa |
| POST | `/sendInviteEmail` | JWT | People.Edit | Envia por e-mail um convite a uma pessoa desta igreja (`email`, `personName`, `contextName`). O botão mostra **Cadastrar-se** para quem não tem conta e **Entrar** para um usuário existente. Quem nunca entrou recebe, em vez disso, um link **Definir sua senha** que expira em 7 dias. É um modelo fixo, então não conta no limite diário de e-mails da igreja. Ele tem limites próprios: 5 convites por dia para um mesmo endereço e 300 por dia para a igreja (`429` depois disso) |
| GET | `/search?term=` | JWT | Server.Admin | Busca todos os usuários por nome ou e-mail |
| DELETE | `/` | JWT | — | Exclui a conta do usuário atual |

## Igrejas

Caminho base: `/membership/churches`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Carrega todas as igrejas do usuário atual |
| GET | `/current` | JWT | — | A própria igreja de quem chama, como `{ id, name, subDomain }`, para clientes que têm somente um token. 404 se a igreja não existir mais |
| GET | `/:id` | JWT | — | Obtém uma igreja pelo ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Obtém o usuário administrador de domínio de uma igreja |
| GET | `/:id/impersonate` | JWT | Server.Admin | Assume a identidade de uma igreja (somente administrador do servidor) |
| GET | `/all?term=` | JWT | Server.Admin | Busca todas as igrejas (administrador) |
| GET | `/search/?name=` | Public | — | Busca igrejas pelo nome |
| GET | `/lookup/?subDomain=&id=` | Public | — | Localiza uma igreja pelo subdomínio ou pelo ID |
| POST | `/` | JWT | Settings.Edit | Atualiza os dados da igreja |
| POST | `/add` | JWT | — | Registra uma nova igreja. Campos obrigatórios: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Busca igrejas pelo nome (variante POST) |
| POST | `/select` | JWT | — | Seleciona ou troca para uma igreja. Corpo: `{ churchId }` ou `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | Arquiva ou desarquiva uma igreja |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Aprova uma igreja para enviar os próprios e-mails (modelos de e-mail, acompanhamentos de formulários, e-mails de fluxos de trabalho), ou retira a aprovação. Corpo: `{ approved }`. Define ou limpa o `emailApprovedDate` da igreja e retorna a igreja. 404 se a igreja não existir |
| POST | `/byIds` | Public | — | Carrega várias igrejas pelos IDs |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Exclui igrejas abandonadas há 7 dias ou mais |

## Campi

Caminho base: `/membership/campuses`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista os campi da igreja, ordenados por nome |
| GET | `/:id` | JWT | — | Obtém um campus pelo ID |
| GET | `/public/:churchId` | Public | — | Os campi de uma igreja, somente como `{ id, name }`, para filtros públicos de campus, como o navegador de grupos |
| POST | `/` | JWT | Settings.Edit | Cria ou atualiza campi (em lote). Campos: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui um campus. A linha é marcada como removida e deixa de aparecer em todas as leituras acima |

## Grupos

Caminho base: `/membership/groups`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os grupos |
| GET | `/:id` | JWT | — | Obtém um grupo pelo ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Busca grupos por filtros de culto |
| GET | `/my` | JWT | — | Obtém os grupos do usuário atual |
| GET | `/my/:tag` | JWT | — | Obtém os grupos do usuário atual filtrados por tag |
| GET | `/tag/:tag` | JWT | — | Obtém todos os grupos com uma tag específica |
| GET | `/public/:churchId/:id` | Public | — | Obtém um grupo público pela igreja e pelo ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Obtém grupos públicos por tag |
| GET | `/public/:churchId/label?label=` | Public | — | Obtém grupos públicos por rótulo |
| GET | `/public/:churchId/slug/:slug` | Public | — | Obtém um grupo público pelo slug |
| GET | `/public/:churchId/list` | Public | — | Lista os grupos de uma igreja marcados como `standard`, deixando de fora os arquivados e os confidenciais. Ordenados por categoria e depois por nome, cada um com seu `memberCount` |
| GET | `/health/summary` | JWT | GroupMembers.View | Uma linha por grupo `standard`: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. `joins90` e `leaves90` contam os últimos 90 dias, e `churnRate90` é a quantidade de saídas como percentual do tamanho do grupo no início desse período |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Detalhe de saúde de um grupo: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. `monthly` tem `{ month, joins, leaves }` para cada um dos últimos 12 meses civis, e `demographics` tem os detalhamentos de `gender` e `ageGroups` dos membros |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Planos de culto aos quais o grupo está vinculado por meio de [Grupos associados](#associated-groups) do tipo de conteúdo `planType`, do mais recente para o mais antigo. Um vínculo cujo `settings` é `past` ou `future` limita seus planos a esse lado de hoje. Retorna 403 para quem não é membro e não tem nenhuma das duas permissões, e `[]` quando nenhum tipo de plano está vinculado |
| POST | `/` | JWT | Groups.Edit | Cria ou atualiza grupos (gera o slug automaticamente). O corpo é uma lista; `400` quando não é, ou quando um grupo não tem nem `name` nem `slug` |
| DELETE | `/:id` | JWT | Groups.Edit | Exclui um grupo (também exclui as equipes filhas de grupos de ministério) |

## Membros de grupos

Caminho base: `/membership/groupmembers`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | GroupMembers.View | Obtém um membro de grupo pelo ID |
| GET | `/` | JWT | GroupMembers.View* | Lista os membros de grupos. Filtre por `?groupId=`, `?groupIds=` ou `?personId=`. *Também permitido se o usuário estiver no grupo ou consultar o próprio personId, e para `?groupId=` de qualquer grupo não confidencial quando o usuário tem Attendance.View ou Attendance.Edit (membros com menos de 13 anos são incluídos para eles) |
| GET | `/my` | JWT | — | Obtém as participações em grupos do usuário atual |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Obtém a lista básica de membros de um grupo (`id`, `groupId`, `personId`, `displayName`). Em um grupo confidencial, quem chama precisa pertencer a ele ou ter GroupMembers.View (caso contrário, 401). Membros conhecidos como menores de 13 anos ficam de fora, a menos que quem chama tenha GroupMembers.View, Attendance.View ou Attendance.Edit, ou lidere o grupo |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Obtém os líderes de um grupo (público) |
| GET | `/public/:churchId/:groupId` | Public | — | Obtém a lista pública de um grupo (campos mínimos: `personId`, `displayName`, `leader`, foto). Somente quando o grupo aceita isso por meio de `publicRoster` e não está arquivado nem é confidencial; alimenta o elemento `staffGrid` do criador de sites |
| POST | `/` | JWT | GroupMembers.Edit | Adiciona ou atualiza membros de grupos |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Adiciona várias pessoas a um grupo. Corpo: `{ groupId, personIds }`. Pessoas que já estão no grupo são ignoradas, e as demais entram como não líderes. Retorna `{ success, addedIds, count, batchId }` (`addedIds` são IDs de pessoas) e envia `group.member.added` para cada uma. 400 quando `groupId` ou `personIds` está ausente. O `batchId` pode ser desfeito por meio de [Lotes](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Remove várias pessoas de um grupo. Corpo: `{ groupId, personIds }`. IDs que não estão no grupo são ignorados. Retorna `{ success, removedIds, count, batchId }` (`removedIds` são IDs de pessoas) e envia `group.member.removed` para cada uma. 400 quando `groupId` ou `personIds` está ausente. O `batchId` pode ser desfeito por meio de [Lotes](#batches) |
| POST | `/self` | JWT | — | Entra em um grupo como a pessoa autenticada. Corpo: `{ groupId }` (400 sem ele). Só funciona quando o `joinPolicy` do grupo é `open`, que é o padrão. Retorna 409 com `{ redirect: "request" }` quando o grupo aceita solicitações de entrada (use [Solicitações de entrada em grupos](#group-join-requests)), 403 quando o grupo é `closed`, é um ministério (marcado como `ministry`, qualquer que seja o seu `joinPolicy`) ou é um grupo confidencial que não aceita solicitações, 404 quando ele não existe ou está arquivado, e 401 quando quem chama não tem registro de pessoa. Quem já faz parte recebe a participação existente de volta. Envia `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Remove um membro de grupo |

## Solicitações de entrada em grupos {#group-join-requests}

Caminho base: `/membership/groupjoinrequests`

Solicitações para entrar em um grupo cujo `joinPolicy` é `request`. O `status` de uma solicitação é `pending`, `approved`, `declined` ou `cancelled`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/my` | JWT | — | As solicitações da pessoa autenticada, da mais recente para a mais antiga, cada uma com o `id` e o `name` do grupo em `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Solicitações pendentes de um grupo, da mais antiga para a mais recente, cada uma com o nome, a foto e o e-mail de quem pediu em `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Todas as solicitações pendentes da igreja, da mais antiga para a mais recente, com `person` e `group` |
| POST | `/` | JWT | — | Pede para entrar em um grupo como a pessoa autenticada. Corpo: `{ groupId, message }` (um único objeto; `message` é opcional e é cortado em 1.000 caracteres). Retorna 400 sem `groupId` ou quando o grupo não aceita solicitações, 404 quando o grupo não existe ou está arquivado, e 409 quando quem chama já é membro. Uma segunda solicitação enquanto uma está pendente retorna a existente. Notifica os líderes do grupo e envia `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Aprova uma solicitação pendente: adiciona a pessoa ao grupo como não líder, marca a solicitação como `approved`, notifica quem pediu e envia `group.member.added`. 404 se não for encontrada, 400 se já não estiver pendente |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Recusa uma solicitação pendente e notifica quem pediu. Corpo: `{ declineReason }` (opcional, cortado em 500 caracteres e incluído na notificação). 404 se não for encontrada, 400 se já não estiver pendente |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Cancela uma solicitação. Uma solicitação pendente é marcada como `cancelled` em vez de excluída, e uma já decidida permanece como está. 404 se não for encontrada |

## Grupos associados {#associated-groups}

Caminho base: `/membership/associatedGroups`

Vincula um grupo a outro registro por `contentType` e `contentId`. Os tipos de plano de culto o usam (`contentType` `planType`) para decidir quais grupos veem os planos deles; veja `GET /membership/groups/:id/plans`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/content/:contentType/:contentId` | JWT | — | Os grupos vinculados a um registro, como linhas `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | Os registros vinculados a um grupo. `contentType` é opcional e restringe o resultado a um tipo |
| POST | `/` | JWT | Plans.Edit | Cria ou atualiza vínculos (em lote). Cada item: `{ contentType, contentId, groupId, settings }`. Em um vínculo `planType`, um `settings` de `past` ou `future` limita quais planos o grupo vê |
| DELETE | `/:id` | JWT | Plans.Edit | Exclui um vínculo |

## Domicílios

Caminho base: `/membership/households`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | People.View or People.Edit | Lista todos os domicílios |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Obtém um domicílio pelo ID |
| POST | `/` | JWT | People.Edit | Cria ou atualiza domicílios |
| DELETE | `/:id` | JWT | People.Edit | Exclui um domicílio |

## Retirada do domicílio

Caminho base: `/membership/householdpickup`

As pessoas na lista de retirada de um domicílio, cada uma com um `status` de `trusted` ou `notAuthorized`. O check-in lê a lista para que um quiosque mostre quem pode retirar uma criança no check-out.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Lista as pessoas de retirada de um domicílio, ordenadas por `status` e depois por `name` |
| POST | `/` | JWT | People.Edit | Cria ou atualiza pessoas de retirada (em lote). Cada item: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; `personId`, `relationship`, `photoUrl` e `notes` são opcionais |
| DELETE | `/:id` | JWT | People.Edit | Exclui uma pessoa de retirada |

## Listas

Caminho base: `/membership/lists`

Listas de pessoas salvas. Uma lista armazena uma árvore `rules`, `{ match, conditions, groups }`, que o servidor avalia para encontrar as pessoas dela: `match` é `all`, `any` ou `none`, e cada condição indica um `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance` ou `list`). Veja [Campos personalizados de pessoas](../custom-fields.md#filtering-people-and-saved-lists) para as condições de campos personalizados. Uma lista cujo `scope` é `private` pertence à pessoa que a criou; todos os demais recebem 404 para ela.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | People.View | Lista as listas salvas, ordenadas por categoria e depois por nome, cada uma com `createdByPersonName`. Listas privadas de outras pessoas ficam de fora |
| GET | `/:id` | JWT | People.View | Obtém uma lista pelo ID. 404 se ela não existir ou for a lista privada de outra pessoa |
| GET | `/:id/people` | JWT | People.View | Avalia as regras da lista e retorna as pessoas correspondentes. 400 se a lista não tiver `rules`. Uma lista cujas regras filtram por doações também exige Donations.View (401 sem ela) |
| POST | `/preview` | JWT | People.View | Avalia regras sem salvar uma lista e retorna as pessoas correspondentes. Corpo: `{ rules, householdInclusion }`; `rules` é obrigatório (400). Regras que filtram por doações também exigem Donations.View (401 sem ela) |
| POST | `/` | JWT | People.Edit | Cria ou atualiza listas (em lote). Campos: `name`, `category`, `rules`, `conditions`, `scope` (`org` por padrão, ou `private`), `householdInclusion` (`none` por padrão, `children` ou `household`), `autoRefresh`, `notifyOnChange` e `actions`. O criador é definido quando a lista é criada e não muda. Regras que filtram por doações também exigem Donations.View (401 sem ela), e atualizar uma lista que quem chama não pode ver retorna 404 |
| DELETE | `/:id` | JWT | People.Edit | Exclui uma lista e os membros armazenados dela. 404 para a lista privada de outra pessoa |

## Campos de pessoa

Caminho base: `/membership/personfields`

As definições dos campos personalizados de pessoas de uma igreja. Veja [Campos personalizados de pessoas](../custom-fields.md) para os tipos de campo, os formatos de valor e como filtrar pessoas por eles.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | People.View | Lista os campos personalizados de pessoas da igreja, ordenados por `sort` e depois por `name`. Campos cujo próprio `permissions.view` quem chama não atende ficam de fora |
| POST | `/` | JWT | People.Edit | Cria ou atualiza campos (em lote). Cada item: `{ name, fieldType, choices, sort }`. Uma atualização substitui todas as propriedades, então omitir `choices` o limpa. Alterar um campo que um pacote de personalização possui, ou um campo com permissões próprias, exige Settings.Edit (403 caso contrário) |
| DELETE | `/:id` | JWT | People.Edit | Exclui um campo e todos os valores armazenados para ele. Um campo que um pacote de personalização possui é arquivado no lugar, com os valores mantidos, e exige Settings.Edit |

Desde novembro de 2026, esses campos de pessoa são armazenados como [campos personalizados](#custom-fields) com `entityType` `person`, então este recurso e `/personfieldvalues` continuam funcionando junto com os novos.

## Valores de campos de pessoa

Caminho base: `/membership/personfieldvalues`

O que cada pessoa tem armazenado para cada campo personalizado, sempre como string. Veja [Campos personalizados de pessoas](../custom-fields.md#field-values).

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/person/:personId` | JWT | People.View | Todo valor de campo personalizado armazenado para uma pessoa |
| GET | `/field/:fieldId` | JWT | People.View | O valor de um campo para cada pessoa que tem um |
| POST | `/` | JWT | People.Edit | Define ou limpa valores (em lote). Cada item: `{ personId, fieldId, value }`. Os valores são identificados pela pessoa e pelo campo, então um valor que já existe é substituído, e um `value` vazio o exclui. Retorna todos os valores agora armazenados para cada pessoa citada na requisição |

## Personalizações

Caminho base: `/membership/customizations`

Os pacotes de personalização de uma igreja: manifestos JSON que declaram campos personalizados e os colocam nas telas do B1 Admin. Veja [Personalizações](../../../b1-admin/settings/customizations.md) para o formato do manifesto.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/active` | JWT | — | Os pacotes habilitados da igreja, na ordem, para renderização. Envia um ETag fraco, então um conjunto sem alterações volta como 304 |
| GET | `/` | JWT | Settings.Edit | Cada pacote com sua versão mais recente, estado habilitado e ordem |
| GET | `/:packId/history` | JWT | Settings.Edit | Cada versão salva de um pacote |
| POST | `/validate` | JWT | Settings.Edit | Verifica um manifesto sem salvá-lo. Corpo: `{ manifest }` (um objeto) ou `{ manifestJson }` (uma string), mais um `packId` opcional. Retorna `{ valid, errors, warnings, impact }`, em que `impact` resume o que a publicação mudaria em relação à versão mais recente do pacote |
| POST | `/publish` | JWT | Settings.Edit | Valida e salva uma nova versão. Corpo igual ao de `/validate`, mais `name` e `sort` opcionais. 400 com os erros quando inválido. A publicação cria ou atualiza os campos do pacote e arquiva os campos que ele não declara mais (os valores são mantidos). Retorna `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Define a ordem dos pacotes. Corpo: `{ packIds }`. Pacotes posteriores prevalecem quando dois pacotes definem a mesma coisa |
| POST | `/:packId/toggle` | JWT | Settings.Edit | Habilita ou desabilita um pacote. Corpo: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | Salva uma versão anterior como a versão mais recente do pacote |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Dispara a ação de webhook de um pacote para um registro. Corpo: `{ webhookKey, entityType, entityId, packId? }`. Entrega um evento `customization.action` ao [webhook](#webhooks) ativo da igreja com essa chave. 403 quando nenhum pacote habilitado tem a ação nas telas desse objeto, 404 quando não há um webhook correspondente configurado |
| DELETE | `/:packId` | JWT | Settings.Edit | Exclui um pacote e o histórico dele. Os campos que somente esse pacote definia são arquivados; os valores são mantidos |

## Campos personalizados {#custom-fields}

Caminho base: `/membership/customfields`

Definições de campos personalizados em qualquer tipo de objeto (`person`, `group`, `fund`, `donation`, `campaign` e os outros listados em [Personalizações](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). O acesso segue as permissões de visualização e de edição do próprio objeto, e o `config.permissions` de um campo pode restringi-lo ainda mais.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Os campos da igreja, para um tipo de objeto ou para todos os tipos que quem chama pode ver. Campos arquivados ficam de fora, a menos que `includeArchived=true`. 400 para um `entityType` desconhecido |
| POST | `/` | JWT | Object edit | Cria ou atualiza um campo ou um array deles. Um item sem `id` corresponde a um campo existente pelo `entityType` e pela chave. Campos que um pacote possui, e o `config.permissions` ou o `config.memberApp` de um campo, exigem Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | Arquiva um campo (valores mantidos). `purge=true` (Settings.Edit) exclui o campo e todos os valores |

## Valores de campos personalizados

Caminho base: `/membership/customfieldvalues`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/self` | JWT | — | Os valores da própria pessoa logada para os campos de pessoa marcados com `memberApp`: `{ fields, values }`. Cada campo tem `key`, `label`, `type`, `mode` (`view` ou `edit`) e suas configurações de entrada; `values` associa uma chave de campo ao texto armazenado. 401 quando o login não tem uma pessoa vinculada |
| POST | `/self` | JWT | People.EditSelf | Define os próprios valores da pessoa logada. Corpo: `[{ fieldKey, value }]`, somente para campos marcados como `edit`. Cada item é verificado antes que qualquer coisa seja gravada (400 no primeiro problema). 403 quando a igreja tem um grupo de aprovação do diretório; envie uma tarefa `directoryUpdate` com linhas `custom.<key>` em vez disso. Retorna o mesmo formato de `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Todo valor que quem chama pode ver para um registro |
| POST | `/query` | JWT | Object view | Valores de muitos registros de uma vez. Corpo: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Define ou limpa valores (um item ou um array). Cada item é verificado contra a permissão de edição do objeto e do campo antes de qualquer gravação |

## Funções

Caminho base: `/membership/roles`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | Roles.View | Obtém uma função pelo ID |
| GET | `/church/:churchId` | JWT | Roles.View | Obtém todas as funções de uma igreja. Cada função inclui `memberCount`, o número de usuários distintos nela |
| POST | `/` | JWT | Roles.Edit | Cria ou atualiza funções |
| DELETE | `/:id` | JWT | Roles.Edit | Exclui uma função (também remove suas permissões e membros) |

## Membros de funções

Caminho base: `/membership/rolemembers`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/roles/:id` | JWT | Roles.View | Obtém os membros de uma função. Adicione `?include=users` para incluir os dados dos usuários |
| POST | `/` | JWT | Roles.Edit | Adiciona membros a uma função (cria o usuário se o e-mail não existir) |
| DELETE | `/:id` | JWT | Roles.View | Remove um membro de função |
| DELETE | `/self/:churchId/:userId` | JWT | — | Remove a si mesmo de uma igreja |

## Permissões de funções

Caminho base: `/membership/rolepermissions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/roles/:id` | JWT | Roles.View | Obtém as permissões de uma função (use `null` como ID para a função "Everyone") |
| POST | `/` | JWT | Roles.Edit | Cria ou atualiza permissões de funções. `400` para uma permissão `Lessons` (edição do catálogo do Lessons.church), a menos que quem chama seja administrador do servidor; a permissão própria de uma igreja `Schedules` é permitida |
| DELETE | `/:id` | JWT | Roles.Edit | Exclui uma permissão de função |

## Permissões

Caminho base: `/membership/permissions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Obtém a lista completa de permissões disponíveis |

Cada entrada tem `apiName`, `section` (tipo de conteúdo), `action` e os rótulos `displaySection` / `displayAction` que o editor de funções do B1Admin exibe. Adições recentes: `MembershipApi` / `People` / `View Names` (**View People Names Only**, em People and Groups) e `GivingApi` / `Donations` / `Enter` (**Enter Donations**, em Donations; veja [Lotes de doações](./giving.md#donation-batches)).

## Formulários

Caminho base: `/membership/forms`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lista todos os formulários (o administrador vê todos; editores veem os atribuídos e os formulários que não são de membros) |
| GET | `/:id` | JWT | Form access | Obtém um formulário pelo ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Lista os formulários arquivados |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Formulários independentes vinculados ao grupo (`forms.groupId`), excluindo os arquivados, ordenados por nome. Retorna `id`, `name`, `description` e `open` (dentro da janela de disponibilidade). Membros recebem somente formulários abertos; líderes e administradores de formulários também recebem os encerrados. Alimenta os formulários vinculados da página do grupo |
| GET | `/standalone/:id?churchId=` | JWT | — | Obtém um formulário independente (formulários restritos exigem autenticação) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Cria ou atualiza formulários. Formulários independentes aceitam um `photoUrl` opcional (foto de cabeçalho exibida acima do formulário) e um `groupId` (grupo vinculado) |
| POST | `/duplicate/:id` | JWT | Form access | Copia um formulário e suas perguntas, e retorna o novo formulário. A cópia recebe o nome do original com ` (Copy)` acrescentado e não é arquivada, e a condição `showIf` de cada pergunta copiada aponta para a pergunta copiada da qual ela depende |
| DELETE | `/:id` | JWT | Form access | Exclui um formulário |

## Envios de formulários

Caminho base: `/membership/formsubmissions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lista os envios. Filtre por `?personId=` ou `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Restrito ao próprio usuário: até 50 envios de formulários independentes (não de formulários de pessoas) enviados pelo membro conectado ou vinculados à sua pessoa (`contentType` `person`, `contentId` = o ID da pessoa, por exemplo depois que um administrador troca a pessoa), do mais recente para o mais antigo, cada um com `form.name`. `include` anexa as perguntas de cada formulário e as respostas do envio. Retorna `401` se o usuário não estiver vinculado a uma pessoa. Alimenta a seção **Meus formulários** da página Eu do B1 |
| GET | `/group/:groupId` | JWT | Leader of the group | Respostas para os líderes do grupo: uma entrada por formulário vinculado e por evento do grupo com formulário de inscrição, cada uma com `form`, `event` (`id`, `title`, `start`; somente nas entradas de evento), `questions` e `submissions` (com `answers` e `personName`, `null` quando anônimo) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Obtém um envio pelo ID. Adicione `?include=form,questions,answers`. Líderes do grupo vinculado ao formulário, e líderes do grupo ao qual uma inscrição de evento pertence, também podem lê-lo |
| GET | `/formId/:formId` | JWT | Form access (view) | Obtém todos os envios de um formulário (inclui form, questions, answers e `personName`: a pessoa a quem o envio se refere ou de quem ele veio, null quando desconhecida). Líderes do grupo vinculado ao formulário têm acesso de visualização |
| POST | `/` | JWT | — | Envia as respostas do formulário (trata formulários restritos e não restritos, envia notificações por e-mail). Quando o formulário tem `autoCreatePerson`, encontra ou cria uma pessoa Guest pelo e-mail e vincula o envio; quando o formulário também tem `groupId`, adiciona essa pessoa ao grupo; quando `followUpSubject`/`followUpBody` estão definidos, envia um e-mail de acompanhamento com modelo para quem enviou. A menos que quem chama possa administrar o formulário, `submittedBy` é sempre definido como a pessoa do membro conectado (ou fica vazio para envios anônimos) |
| POST | `/:id/person` | JWT | Form access | Vincula um envio a uma pessoa, ou desvincula. Corpo: `{ personId }`. Com um ID de pessoa (400 se ela não estiver na igreja), o `contentType` do envio passa a ser `person` e o `contentId`, o ID da pessoa. Com `null`, o envio volta para `contentType` `form` com o ID do formulário como `contentId`, e `submittedBy` é limpo. Em qualquer dos casos, quem chama é registrado como `revisedBy`. Retorna o envio atualizado; 404 se ele não existir |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Exclui um envio e suas respostas |

## Perguntas

Caminho base: `/membership/questions`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Form access | Lista as perguntas de um formulário. Exige `?formId=` |
| GET | `/:id` | JWT | Form access | Obtém uma pergunta pelo ID |
| GET | `/unrestricted?formId=` | JWT | — | Obtém as perguntas de um formulário não restrito |
| GET | `/sort/:id/up` | JWT | — | Move uma pergunta para cima na ordem |
| GET | `/sort/:id/down` | JWT | — | Move uma pergunta para baixo na ordem |
| POST | `/` | JWT | Form access | Cria ou atualiza perguntas (atribui a ordem automaticamente) |
| DELETE | `/:id?formId=` | JWT | Form access | Exclui uma pergunta |

## Respostas

Caminho base: `/membership/answers`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Lista as respostas. Filtre por `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Cria ou atualiza respostas |

## Permissões de membros

Caminho base: `/membership/memberpermissions`

Controla o acesso por membro a formulários específicos.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/:id` | JWT | Form access | Obtém uma permissão de membro pelo ID |
| GET | `/member/:id` | JWT | Form access | Obtém todas as permissões de formulário de um membro |
| GET | `/form/:id` | JWT | Form access | Obtém todas as permissões de membros de um formulário |
| GET | `/form/:id/my` | JWT | Form access | Obtém a permissão do usuário atual para um formulário |
| POST | `/` | JWT | Form access | Cria ou atualiza permissões de membros |
| DELETE | `/:id?formId=` | JWT | Form access | Exclui uma permissão de membro |
| DELETE | `/member/:id?formId=` | JWT | Form access | Exclui todas as permissões de um membro em um formulário |

## Configurações

Caminho base: `/membership/settings`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Settings.Edit | Obtém todas as configurações da igreja |
| GET | `/public/:churchId` | Public | — | Obtém as configurações públicas de uma igreja |
| GET | `/public/:churchId/app-theme` | Public | — | O tema do app da igreja: o valor de sua configuração pública `appTheme`, lido como JSON. Retorna `{}` quando a configuração está ausente, não é pública ou não é JSON válido |
| GET | `/public/:churchId/checkin-theme` | Public | — | O tema de check-in da igreja: o valor de sua configuração pública `checkinTheme`, lido como JSON. Retorna `{}` quando a configuração está ausente, não é pública ou não é JSON válido |
| POST | `/` | JWT | Settings.Edit | Salva configurações (aceita upload de imagem em base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui uma configuração pelo ID |

## Domínios

Caminho base: `/membership/domains`

As rotas `authorize`, `hostmap`, `caddy` e `caddy/init` existem para o proxy de domínios personalizados e para quem o opera, não para apps clientes. Veja [Proxy de domínio personalizado com Caddy](../../deployment/caddy-proxy.md) para saber como o proxy as usa.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista todos os domínios |
| GET | `/:id` | JWT | — | Obtém um domínio pelo ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Localiza um domínio pelo nome. Retorna `{}` quando o domínio não está registrado, e também quando ele pertence a outra igreja, a menos que quem chama tenha Server.Admin |
| GET | `/public/lookup/:domainName` | Public | — | Localização pública de domínio pelo nome |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Verificação sim/não de que um domínio pertence a uma igreja: `{ owned: true }` quando o domínio está registrado para `churchId`, caso contrário `{ owned: false }`. Nunca retorna a igreja proprietária |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Executa a verificação de integridade dos domínios não verificados. Precisa de um header `x-internal-key` que corresponda à chave de API interna do servidor, ou de um JWT com Server.Admin (caso contrário, 401) |
| GET | `/authorize?domain=` | Public | — | Chamado pelo proxy Caddy para perguntar se um hostname é um domínio personalizado registrado. Retorna 200 `{ authorized: true }` quando o host (ou, para um host `www.`, o domínio puro) está na tabela de domínios, e 404 caso contrário. O Caddy lê somente o código de status |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Chamado pela tarefa de sincronização do proxy, que não tem JWT. Retorna `text/plain`: uma linha ordenada e sem duplicatas por domínio registrado, com o domínio e o host em que ele é servido. Precisa de um header `x-internal-key` que corresponda à chave de API interna do servidor, ou de um JWT com Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Para operadores. Reconstrói a lista de rotas do proxy a partir dos domínios registrados, envia-a à API de administração do Caddy quando o servidor tem uma configurada, e retorna a configuração gerada em JSON. Precisa de um header `x-internal-key` correspondente ou de um JWT com Server.Admin (caso contrário, 401) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Para operadores. Grava a configuração base do Caddy (armazenamento de certificados, política de TLS, o servidor proxy HTTPS e o servidor de redirecionamento HTTP) pela API de administração e retorna `{ success, results }`, com `error` e `step` acrescentados em caso de falha. Não faz nada quando o servidor não tem uma API de administração do Caddy configurada. Mesma proteção de `/caddy` |
| POST | `/` | JWT | Settings.Edit | Cria ou atualiza domínios (aciona a atualização do Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui um domínio |

## Sites

Caminho base: `/membership/sites`

Sites adicionais de uma igreja, cada um com seu próprio subdomínio. Um domínio aponta para um site por meio do `siteId` dele.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | Lista os sites da igreja, ordenados por nome |
| POST | `/` | JWT | Settings.Edit | Cria ou atualiza sites (em lote). Cada item precisa de um `name` e de um `subDomain` com somente letras minúsculas e números (ele é convertido para minúsculas e aparado antes). Subdomínios de igrejas e de sites compartilham um único espaço de nomes, então um subdomínio já usado por qualquer igreja ou por outro site é rejeitado. Se algum item falhar, nada é salvo e a resposta é 400 com um array `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui um site junto com o conteúdo do site que lhe pertence (páginas, blocos, links e estilos globais) e limpa o `siteId` dos domínios que apontavam para ele |

## Userchurch

Caminho base: `/membership/userchurch`

Gerencia a associação entre usuários e igrejas.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/userid/:userId` | JWT | — | Obtém o registro usuário-igreja pelo ID do usuário |
| GET | `/personid/:personId` | JWT | — | Obtém o e-mail do usuário vinculado a uma pessoa |
| GET | `/logins` | JWT | People.View | Cada login vinculado a uma pessoa da igreja, da conta mais antiga para a mais recente: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | Carrega todas as igrejas de um usuário |
| POST | `/` | JWT | — | Cria uma associação usuário-igreja |
| PATCH | `/:userId` | JWT | — | Atualiza a data do último acesso e registra o acesso |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Exclui um registro usuário-igreja |

## Preferências de visibilidade

Caminho base: `/membership/visibilityPreferences`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/my` | JWT | — | Obtém as preferências de visibilidade do usuário atual |
| POST | `/` | JWT | — | Salva as preferências de visibilidade (visibilidade de endereço, telefone e e-mail) |

## Consulta

Caminho base: `/membership/query`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/members` | JWT | — | Busca de membros em linguagem natural com IA. Corpo: `{ text, subDomain, siteUrl }` |

## Paleta de comandos

Caminho base: `/membership/palette`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | — | O índice de busca por trás da paleta de comandos do B1Admin: `{ items }`, em que cada item é `{ n, a, t, u }` (nome, aliases opcionais, tipo e caminho de destino). `t` é `do` (uma ação), `jump` (uma página), `person`, `group`, `plan` ou `fund`. Somente o que quem chama pode abrir é incluído: pessoas precisam de People.View, planos precisam de Plans.Edit ou de participação em um grupo de ministério, fundos precisam de Donations.ViewSummary, e as entradas de ação e de página seguem as demais permissões de quem chama. Grupos são sempre incluídos |

## Erros do cliente

Caminho base: `/membership/clientErrors`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| POST | `/` | JWT | — | Registra um erro do lado do cliente |

## Webhooks {#webhooks}

Caminho base: `/membership/webhooks`

Gerencia as assinaturas de webhooks de saída de uma igreja e inspeciona as entregas delas. Veja [Webhooks](../webhooks.md) para o catálogo de eventos, o formato do payload, as assinaturas, os tipos de conector e as regras de nova tentativa.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Settings.Edit | Lista os webhooks da igreja, do mais recente para o mais antigo. O `secret` de assinatura fica de fora |
| GET | `/events` | JWT | Settings.Edit | Os nomes de eventos válidos, como `{ groups, all }`: `groups` associa cada entidade aos seus eventos e `all` é a lista simples |
| GET | `/:id` | JWT | Settings.Edit | Obtém um webhook, sem o `secret`. 404 se não for encontrado |
| GET | `/:id/deliveries` | JWT | Settings.Edit | As 50 entregas mais recentes do webhook, da mais recente para a mais antiga |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Uma entrega, com o payload enviado e a resposta recebida. 404 se não for encontrada |
| POST | `/` | JWT | Settings.Edit | Cria (sem `id`) ou atualiza (com `id`) um webhook. O corpo é um único objeto, não um array: `{ name, url, events, active, connectorType, connectorConfig }`. `events` precisa de pelo menos um nome de evento válido, e `url` precisa ser um endereço `https` público (400 caso contrário). `connectorType` é `standard` (o padrão), `slack`, `discord` ou `mailchimp`. O `secret` de assinatura aparece na resposta somente quando o webhook é criado, e não para um webhook `mailchimp`. 404 ao atualizar um webhook que não existe |
| POST | `/:id/test` | JWT | Settings.Edit | Envia agora um evento de exemplo e retorna a entrega com seu `responseStatus` e `responseBody`. Corpo: `{ event }` (opcional; quando não é um dos eventos do webhook, o primeiro evento assinado é usado). Um webhook `mailchimp` tem as credenciais armazenadas verificadas. 404 se não for encontrado |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Substitui o secret de assinatura e retorna `{ id, secret }`. Esta é a única vez em que o novo valor é retornado. 404 se não for encontrado |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Enfileira uma nova entrega com o mesmo evento e payload de uma entrega anterior, e a retorna. 404 se não for encontrada |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui um webhook |

## Logs de auditoria

Caminho base: `/membership/auditlogs`

O log de auditoria registra quem alterou o quê. Cada entrada tem `userId`, `category`, `action`, `entityType`, `entityId`, `details` (uma string JSON), `ipAddress`, `module`, `batchId` e `created`.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Pesquisa o log de auditoria da igreja, do mais recente para o mais antigo. Todos os filtros são opcionais. Retorna `{ logs, count, limit, offset }`, em que `count` é o total de entradas correspondentes. `limit` assume 100 por padrão e é limitado a 1.000 |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Entradas de um ID, da mais recente para a mais antiga: as cujo `entityType` é `person` e cujo `entityId` é o ID, além das cujo `userId` é o ID. `limit` assume 100 por padrão e é limitado a 1.000 |

## Lotes {#batches}

Caminho base: `/membership/batches`

Um lote agrupa uma sequência de alterações para que possam ser revisadas e desfeitas juntas. Abra um com `POST /`, envie o ID dele em um header `X-Batch-Id` em cada salvamento ou exclusão e, então, conclua-o. Enquanto o header estiver presente, a API registra uma imagem anterior e outra posterior de cada registro que a requisição toca. Somente as rotas que podem ser desfeitas aceitam o header (as demais retornam 400 `Route is not batch-capable`), e um lote desconhecido, fechado ou de outra igreja retorna 403. As rotas de operações em massa para pessoas e membros de grupos abrem e concluem o próprio lote e retornam o `batchId` dele.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Settings.Edit | Lista os lotes da igreja, do mais recente para o mais antigo (até 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: o lote e as entradas do log de auditoria registradas nele, da mais antiga para a mais recente. 404 se não for encontrado |
| POST | `/` | JWT | — | Abre um lote pertencente a quem chama. Corpo: `{ label, source }` (ambos opcionais). Retorna o lote com seu `id` e um `status` de `open` |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Fecha um lote aberto e armazena quantas entradas ele registrou. 400 se o lote não estiver aberto, 404 se não for encontrado |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Reverte um lote concluído. Cada registro volta ao estado anterior ao lote, e um registro que foi alterado novamente desde então é ignorado. Retorna `{ restored, skippedConflicts, failed, status }`, em que `status` é `undone` ou `partial`. 400 se o lote não estiver concluído ou tiver sido criado há mais de 30 dias, 404 se não for encontrado |

## GDPR

Caminho base: `/membership/gdpr`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | O que está armazenado sobre uma pessoa, em todos os módulos, como um único objeto JSON: a pessoa e o núcleo familiar, grupos e solicitações de entrada, preferências de visibilidade, valores de campos personalizados, permissões e envios de formulários (com respostas), doações e registros de pagamento, visitas, dispositivos, notificações, anotações, atribuições de serviço, datas de bloqueio e tarefas, inscrições, RSVPs e reservas de eventos, e documentos. As mensagens privadas ficam de fora. As anotações confidenciais só são incluídas quando quem chama também tem People.ViewConfidentialNotes; `confidentialNotesIncluded` indica se foram incluídas |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Apaga os dados pessoais de uma pessoa. O registro da pessoa permanece, mas é renomeado (primeiro nome `Anonymized`, sobrenome `User`), perde os campos de contato e pessoais, e é marcado como removido e com cancelamento de exibição. As participações em grupos, os métodos e assinaturas de pagamento, os dispositivos, as notificações, as mensagens privadas, as atribuições de serviço, as datas de bloqueio, as inscrições, os documentos e a foto são excluídos. Doações e visitas são mantidas sem a pessoa, e o texto das mensagens publicadas por ela é limpo. O login da pessoa é removido desta igreja e excluído quando nenhuma outra igreja o usa. Retorna 400 quando a pessoa é o único Domain Admin da igreja. Envia `person.destroyed`. Isso não pode ser revertido |

## Saúde do servidor {#server-health}

Caminho base: `/membership/serverHealth`

Diagnósticos para quem administra o servidor, usados pela página de administração do servidor. Todas as rotas exigem a permissão Server.Admin, que nenhuma função de igreja nem escopo de chave de API concede.

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|---------|--------------|-----------|-----------|
| GET | `/` | JWT | Server.Admin | Lista de verificação da configuração: `{ environment, groups }`, em que cada grupo lista itens como `{ key, label, configured, detail }`. Informa se cada configuração está presente (segredos, e-mail, armazenamento, chaves de terceiros, URLs de módulos, conexões com o banco de dados) e nunca retorna o valor de um segredo. `detail` traz somente nomes não secretos, como o ambiente, o sistema de e-mail e o armazenamento de arquivos |
| GET | `/jobs` | JWT | Server.Admin | Status das tarefas agendadas: `{ latest, recentFailures }`, a execução mais recente de cada tarefa e as 25 execuções com falha mais recentes |
| GET | `/today` | JWT | Server.Admin | Problemas que precisam de uma pessoa agora: `{ jobs: { problems, recorded, githubUnknown } }`. `problems` lista as tarefas agendadas que pararam ou continuam falhando como `{ job, runsOn, lastSuccess? }` (`runsOn` é `AWS` ou `GitHub`), `recorded` é `false` quando nenhuma tarefa rodou ainda, e `githubUnknown` é `true` quando não foi possível consultar o GitHub |
| GET | `/migrations` | JWT | Server.Admin | Mantido para clientes existentes. Retorna `{ environment, storage: "sqlite", modules: [] }`. A Api atualiza os próprios arquivos de banco de dados, então não há nada para listar ou executar |

## Páginas relacionadas

- [Autenticação e permissões](./authentication.md) — Fluxo de login, JWT, OAuth, modelo de permissões
- [Endpoints de Attendance](./attendance.md) — Rastreamento de cultos e visitas
- [Estrutura do módulo](../module-structure.md) — Padrões de organização do código

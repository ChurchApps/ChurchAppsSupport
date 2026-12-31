---
title: "Autenticação e permissões"
description: "Referência do login JWT, dos códigos de acesso, do SSO, da verificação em duas etapas, dos fluxos OAuth 2.0, das chaves de API e do modelo de permissões da API ChurchApps para desenvolvedores."
---

# Autenticação e permissões

<div class="article-intro">

A API do ChurchApps usa autenticação baseada em JWT. Os usuários entram para receber um token que codifica sua identidade, sua participação na igreja e suas permissões. Esta página cobre os fluxos de login (senha, código enviado por e-mail, login único e verificação em duas etapas), o modelo de permissões, o OAuth, o relay de provedores usado por apps de TV e o gerenciamento de chaves de API.

</div>

## Fluxo de login

### Login padrão

```
POST /membership/users/login
```

**Autenticação:** Pública

Aceita um de três tipos de credenciais:

| Campo | Descrição |
|-------|-----------|
| `email` + `password` | Login padrão com e-mail e senha |
| `jwt` | Reautenticação com um JWT existente |
| `authGuid` | GUID de autenticação de uso único, obtido em `verifyCode`, em um link de convite por e-mail ou em `register` quando o servidor não tem e-mail configurado |

**Resposta:**

```json
{
  "user": {
    "id": "abc-123",
    "email": "jane@example.com",
    "firstName": "Jane",
    "lastName": "Doe",
    "jwt": "<user-jwt>"
  },
  "userChurches": [
    {
      "church": { "id": "church-1", "name": "First Church", "subDomain": "firstchurch" },
      "person": { "id": "person-1", "membershipStatus": "Member" },
      "groups": [{ "id": "group-1", "name": "Choir", "leader": false }],
      "apis": [
        {
          "keyName": "MembershipApi",
          "permissions": [
            { "contentType": "People", "action": "View" },
            { "contentType": "People", "action": "Edit" }
          ],
          "jwt": "<api-jwt>"
        }
      ],
      "jwt": "<church-jwt>"
    }
  ]
}
```

Não há um token no nível superior. Cada entrada de `userChurches` traz um `jwt` com escopo para aquela igreja; envie-o como `Authorization: Bearer <jwt>` nas requisições seguintes. O `user.jwt` identifica somente o usuário (sem igreja e sem permissões), e cada entrada de `apis` tem um `jwt` próprio, com as mesmas declarações do token da igreja mais o `apiName`. Todos expiram após 2 dias; o `user.jwt` ainda pode ser enviado de volta a este endpoint como `jwt` por 30 dias depois disso, para obter uma resposta nova.

Uma entrada também pode trazer `actFor`, as crianças em nome de quem a pessoa pode agir, como `[{ id, name }]`. Use-o apenas para decidir o que mostrar: a API verifica cada solicitação por conta própria (veja [Agindo em nome de uma criança](./doing.md#acting-for-a-child)).

Se os dados de uma igreja não puderem ser lidos durante o login, essa igreja fica de fora de `userChurches` e o seu ID aparece em `unavailableChurchIds`. Esse campo e `incompleteChurchRoleLookup` (`true` quando algumas consultas de função falharam) aparecem somente quando há algum problema.

O exemplo é resumido. Cada `church` também traz `archivedDate`, os campos de endereço e um array `settings` com as configurações do logo; cada grupo também tem `tags`; cada permissão também tem `contentId`; e `apis` pode incluir uma entrada `ReportingApi` com uma lista `permissions` vazia. Um login com falha responde `401` com `{ "errors": ["Login failed"] }`, e tentativas com falha em excesso respondem `429`.

### Verificação em duas etapas {#two-factor-sign-in}

Os usuários podem ativar a verificação em duas etapas com aplicativo autenticador (TOTP). Para esses usuários, um login com `email` + `password`, `authGuid` ou SSO não retorna um token. Em vez disso, responde com um desafio:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

O token de desafio é válido por 5 minutos. Envie-o de volta para o mesmo endpoint com o código:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

O `mfaCode` pode ser o código atual de 6 dígitos do aplicativo autenticador ou um dos dez códigos de backup de uso único do usuário. Um código incorreto retorna `Invalid code`, e falhas repetidas são limitadas por taxa, por conta. Um novo login com `jwt` nunca é desafiado, então as sessões existentes continuam sendo renovadas. A resposta de login não informa se a verificação em duas etapas está ativa; um usuário já autenticado descobre isso em `GET /status`, abaixo.

Os endpoints abaixo gerenciam a verificação em duas etapas. Os quatro primeiros agem sobre a conta do próprio usuário autenticado; o reset é para administradores do servidor.

Caminho base: `/membership/users/mfa`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | O status do próprio usuário: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Inicia (ou reinicia) a configuração; retorna `{ secret, otpauthUrl }` para o QR code. Nada é exigido até que `/enable` seja bem-sucedido. 400 se a verificação em duas etapas já estiver ativa |
| POST | `/enable` | JWT | — | Corpo: `{ code }`, o código atual do autenticador para o segredo obtido em `/setup`. Ativa a verificação e retorna `{ backupCodes }` uma única vez. 400 para um código incorreto (`Invalid code`) ou quando não há configuração pendente (`Start setup again`); 429 após 10 códigos incorretos em 15 minutos |
| POST | `/disable` | JWT | — | Corpo: `{ code }` (código do autenticador ou de backup). Desativa a verificação e retorna `{ enabled: false }`. 400 `Invalid code`; 429 após 10 códigos incorretos em 15 minutos, um limite compartilhado com o desafio de login |
| POST | `/reset/:userId` | JWT | Server.Admin | Desativa a verificação para outro usuário, excluindo o registro de verificação em duas etapas desse usuário. Não é preciso nenhum código do usuário. Retorna `{ enabled: false }` |

Os segredos são armazenados criptografados e os códigos de backup são armazenados como hashes. Ativar, desativar e redefinir são registrados no log de auditoria.

### Códigos de login por e-mail

Um usuário também pode entrar com um código de 6 dígitos enviado ao seu e-mail, em vez de usar a senha. Um código vale por 10 minutos e funciona uma única vez. O servidor precisa ter o envio de e-mails configurado.

Caminho base: `/membership/users`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | Envia por e-mail um código de login. Corpo: `{ email }`. Sempre responde `{ emailed: true }`, assim a resposta não revela se o endereço tem uma conta. Um novo código substitui qualquer código de login ou de redefinição de senha emitido antes. 400 para um endereço inválido ou quando o servidor não tem e-mail configurado; 429 após 10 solicitações para um mesmo endereço em 15 minutos (um limite compartilhado com `/forgot`) |
| POST | `/loginWithCode` | Public | — | Faz login com o código. Corpo: `{ email, code, appName? }`. Retorna a mesma resposta de `POST /login`, ou o desafio `{ mfaRequired, mfaToken }` quando o usuário tem a verificação em duas etapas ativa. Um código incorreto, expirado ou já usado retorna 400 `Invalid or expired code`. Cada código permite 5 tentativas e depois é descartado; 429 após 10 tentativas com falha para um mesmo endereço em 15 minutos (um limite compartilhado com `/verifyCode`) |

Também se aplica um teto por IP de 50 tentativas contadas em 15 minutos, compartilhado com os demais endpoints de login.

### Login único (SSO)

O login com Google e Microsoft funciona como um fluxo de redirecionamento pelo navegador. Um provedor só é oferecido quando o servidor tem um client ID e um segredo configurados para ele.

Caminho base: `/membership/users/sso`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | Lista os provedores configurados, por exemplo `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Inicia o login: define um cookie `sso_state` válido por 10 minutos e redireciona (302) para o seletor de contas do provedor. `returnUrl` é para onde o navegador vai depois. Precisa ser uma URL `https` em `b1.church` ou em um de seus subdomínios, uma URL exatamente em `https://admin.freeplay.church` ou `https://lessons.church` (FreePlay Admin e Lessons.church; subdomínios desses não são aceitos), ou uma origem ou host listado pelo servidor em `SSO_ALLOWED_ORIGINS`; `localhost` é aceito somente em servidores de desenvolvimento. 400 para um provedor desconhecido ou não configurado, ou para um `returnUrl` não permitido |
| GET | `/callback/:provider?code=&state=` | Public | — | Para onde o provedor envia o navegador de volta; os clientes não chamam este endpoint diretamente. Verifica o `state` assinado (válido por 10 minutos) contra o cookie, verifica o ID token do provedor e exige um e-mail que o provedor tenha verificado; então encontra o usuário com esse e-mail ou cria um. Redireciona (302) para `returnUrl` com o resultado no fragmento da URL: `#jwt=` (um token de usuário válido por 10 minutos; envie-o a `/membership/users/login` como `jwt`), `#mfaToken=` (o desafio de verificação em duas etapas, quando o usuário a tem ativa) ou `#loginError=` (uma mensagem). 400 quando o `state` é inválido ou expirado |

### Conteúdo do token

Um `jwt` de igreja codifica:
- `id` — ID do usuário (com `email`, `firstName` e `lastName`)
- `churchId` — A igreja à qual o token está vinculado
- `personId` — Registro de pessoa para essa igreja
- `permissions` — As permissões do usuário nessa igreja, em uma única lista
- `groupIds`, `leaderGroupIds` e `membershipStatus` — Os grupos da pessoa, os grupos que ela lidera e seu status de membro

### Seleção de igreja

Os usuários podem pertencer a várias igrejas. A resposta de login tem uma entrada de `userChurches` por igreja, cada uma com suas permissões e seu próprio `jwt`. Para trocar de igreja, o cliente envia o `jwt` da entrada dessa igreja; ele não gera tokens por conta própria.

Um usuário com muitas igrejas tem um login mais rápido se o cliente pedir uma igreja por vez. Adicione estes campos opcionais ao corpo de `POST /membership/users/login` ou `POST /membership/users/loginWithCode`:

| Campo | Descrição |
|-------|-------------|
| `churchMode` | `"selected"` carrega permissões e tokens somente para `churchId` |
| `churchId` | A igreja para a qual entrar. Deixe de fora para obter apenas a lista, para um seletor de igrejas |

As outras igrejas do usuário voltam com `deferred: true`, apenas o `id`, o `name` e o `subDomain` da igreja, uma lista `apis` vazia e nenhum `jwt`. Sempre verifique `deferred` antes de usar uma entrada. Quando o usuário escolher uma dessas igrejas, envie `user.jwt` de volta como `jwt` com `churchMode: "selected"` e o `churchId` dessa igreja. Pedir uma igreja da qual o usuário não faz parte nunca o adiciona a ela.

Sem `churchMode`, todas as igrejas são carregadas como antes.

## Registro de usuários

### Registrar um novo usuário

```
POST /membership/users/register
```

**Autenticação:** Pública

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Cria um usuário com uma senha temporária aleatória e envia por e-mail um código de verificação de 6 dígitos válido por 15 minutos. O cliente envia esse código para `POST /membership/users/verifyCode` a fim de obter um `authGuid` e, em seguida, define uma senha com `setPasswordGuid` (veja [Gerenciamento de senhas](#password-management)). A resposta é o novo usuário mais `mailConfigured`. Quando o servidor não tem e-mail configurado, nenhum código é enviado: a resposta traz `mailConfigured: false` e um `authGuid`, válido por 15 minutos, para ser usado diretamente. Um endereço que já tem conta retorna 400 `user already exists`. O cadastro nunca concede acesso de administrador do servidor; em um servidor auto-hospedado, o proprietário [concede esse acesso a partir do host](../../deployment/docker.md#grant-server-admin-access).

É aceito um campo opcional de armadilha para bots: `fillMs`, quanto tempo o formulário ficou aberto, em milissegundos. Se `fillMs` for um número menor que 2000, nenhuma conta é criada, mas o endpoint ainda retorna um `200` com aparência normal, para que bots não consigam perceber que foram rejeitados. Clientes que omitem o campo se registram normalmente. Não há campo honeypot; um valor em `website` é ignorado.

O registro é limitado a 20 solicitações por endereço IP por hora. Solicitações além disso respondem `429`.

### Registrar uma nova igreja

```
POST /membership/churches/add
```

**Autenticação:** JWT

Depois de registrar um usuário, chame este endpoint para criar uma igreja e associar o usuário a ela.

### Verificar se um e-mail tem conta

Formulários de login e de registro podem perguntar se um endereço já pertence a um usuário antes de escolher qual etapa mostrar.

Caminho base: `/membership/users`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | Corpo: `{ email }`. Retorna `{ exists, peopleMatches }`: `exists` indica se uma conta de usuário tem esse endereço, e `peopleMatches` é sempre um array vazio. 400 para um endereço inválido; 429 após 60 chamadas de um mesmo IP em 10 minutos |

## Gerenciamento de senhas {#password-management}

| Método | Caminho | Autenticação | Descrição |
|--------|---------|--------------|-----------|
| POST | `/membership/users/forgot` | Public | Envia um e-mail de redefinição de senha. Corpo: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Verifica o código de 6 dígitos de um e-mail de redefinição de senha ou de registro (válido por 15 minutos). Corpo: `{ "email": "...", "code": "..." }`. Retorna `{ "authGuid": "..." }`, válido por 15 minutos, para ser enviado a `setPasswordGuid`. Códigos de login por e-mail não são aceitos aqui. 400 `invalid code` ou `code expired`; 429 `too many attempts` na sexta tentativa com um mesmo código, o que o descarta; 429 após 10 códigos incorretos para um mesmo endereço em 15 minutos (um limite compartilhado com `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Define uma nova senha usando um GUID de autenticação. O GUID vem de `verifyCode` (após um código de redefinição ou de registro), da resposta de `register` quando o servidor não tem e-mail configurado, ou do link de um e-mail de convite. Corpo: `{ "authGuid": "...", "newPassword": "..." }`; `newPassword` precisa ter pelo menos 6 caracteres (400 caso contrário). Retorna `{ "success": true, "email": "..." }` e limpa o GUID, ou `{ "success": false }` (ainda com 200) quando o GUID é desconhecido ou expirado |
| POST | `/membership/users/updatePassword` | JWT | Altera a senha do usuário atual. Corpo: `{ "currentPassword": "...", "newPassword": "..." }`. Ambos são obrigatórios, e `newPassword` precisa ter pelo menos 6 caracteres (400 caso contrário). Uma `currentPassword` incorreta retorna 401 `Incorrect password` |

## Modelo de permissões

As permissões são organizadas por módulo e atribuídas aos usuários por meio de funções. Cada permissão tem um **tipo de conteúdo** e uma **ação**.

### Referência de permissões

| Seção de exibição | Tipo de conteúdo | Ação | Descrição |
|-------------------|------------------|------|-----------|
| **Presença** | Attendance | Checkin | Fazer check-in de membros nos cultos |
| | Attendance | Edit | Editar registros de presença |
| | Services | Edit | Gerenciar cultos e horários de culto |
| | Attendance | View | Ver registros de presença |
| | Attendance | View Summary | Ver resumos e relatórios de presença |
| **Doações** | Donations | Edit | Criar e editar registros de doações |
| | Donations | Enter | Adicionar ou alterar doações em lotes que ainda estão abertos; pagamentos pelo gateway continuam exigindo somente Edit |
| | Settings | Edit | Editar configurações de doações/pagamentos |
| | Donations | View Summary | Ver relatórios de resumo de doações |
| | Donations | View | Ver registros individuais de doações |
| **Pessoas e grupos** | Forms | Admin | Administração completa de formulários |
| | Forms | Edit | Editar definições de formulários |
| | Plans | Edit | Editar planos de culto |
| | Group Members | Edit | Adicionar/remover membros de grupos |
| | Groups | Edit | Criar e editar grupos |
| | Households | Edit | Editar vínculos de domicílio |
| | People | Edit | Editar qualquer registro de pessoa |
| | People | Edit Self | Editar somente o próprio registro de pessoa |
| | Roles | Edit | Gerenciar funções e atribuições de usuários |
| | Group Members | View | Ver listas de membros de grupos |
| | People | View Members | Ver somente membros (não visitantes) |
| | People | View Names | Ver somente nomes; as buscas de pessoas retornam o registro básico |
| | People | View | Ver todas as pessoas |
| | People | View Confidential Notes | Ver anotações confidenciais de uma pessoa |
| | Roles | View | Ver funções e atribuições |
| | Settings | Edit | Editar configurações da igreja |
| **Conteúdo** | Content | Edit | Editar páginas, seções, elementos |
| | Settings | Edit | Editar configurações de conteúdo |
| | StreamingServices | Edit | Gerenciar a configuração de serviços de transmissão |
| | Chat | Host | Hospedar/moderar sessões de chat |
| | Registrations | View | Ver inscrições em eventos e os respectivos pagamentos |
| | Registrations | Edit | Gerenciar inscrições em eventos: tipos, seleções, cupons, pagamentos e reembolsos |
| | Calendars | Admin | Resolver conflitos e aprovações de calendário; aceito no lugar de Content Edit nos endpoints de eventos |
| **Mensagens** | Texting | Send | Enviar mensagens de texto SMS |
| | Messaging | Admin | Administração de mensagens: logs de entrega e dispositivos e notificações de outras pessoas |
| **Tarefas** | Tasks | View | Ver fluxos de trabalho e cards |
| | Tasks | Edit | Editar todos os cards e tarefas |
| | Tasks | Admin | Gerenciar fluxos de trabalho e automações |
| **Lessons** | Schedules | Edit | Editar cronogramas de lições (API do Lessons) |
| | Content | Edit | Editar conteúdo (API do Lessons) |

### Como as permissões são verificadas

Cada handler verifica as próprias permissões. `actionWrapper` passa ao handler o usuário autenticado como `au`, e o handler chama `au.checkAccess()` com a permissão de que precisa:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Exigir uma permissão específica
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...salvar os campi, com escopo em au.churchId
  });
}
```

Não há uma camada CRUD genérica: cada handler chama `checkAccess` para a permissão de que precisa, e as tabelas de endpoints mostram essa permissão na coluna Permission (`—` quando a rota não exige permissão específica). `checkAccess` retorna `true` somente quando o token do usuário traz aquele tipo de conteúdo e aquela ação; uma verificação com falha normalmente responde `401` com um corpo JSON vazio.

### Administrador do servidor {#server-admin}

A permissão `Server.Admin` concede acesso total a todas as igrejas. Ela vem da associação à função de administrador do servidor. Em um servidor auto-hospedado, o proprietário [a concede a partir do host](../../deployment/docker.md#grant-server-admin-access).

## Ferramentas de usuário para administradores do servidor

Endpoints de suporte para inspecionar a conta de um usuário e entrar como esse usuário. Ambos respondem 401, a menos que o chamador tenha `Server.Admin`. A busca de usuários (`GET /membership/users/search`) está listada em [Membership: Users](./membership.md#users), e o reset da verificação em duas etapas está em [Verificação em duas etapas](#two-factor-sign-in).

Caminho base: `/membership/users`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Resumo da conta de qualquer usuário: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Cada igreja é `{ id, name, subDomain, viaMembership, viaRoles }`, em que as duas flags indicam se o usuário está vinculado a ela por um registro de user-church, por uma função, ou por ambos. 404 se o usuário não existir |
| GET | `/:id/impersonate` | JWT | Server.Admin | Retorna `{ jwt }`, um token de usuário para o usuário de destino. Vale por 2 horas e não pode ser renovado depois de expirar. Envie-o a `/login` como `jwt` para obter a resposta de login desse usuário. Cada chamada é registrada no log de auditoria com o ID de usuário e o IP do administrador. 404 se o usuário não existir |

## OAuth 2.0

A API oferece suporte a OAuth 2.0 para integrações de terceiros. Há dois tipos de concessão disponíveis.

### Fluxo de código de autorização

1. **Autorizar:** `POST /membership/oauth/authorize` (requer JWT)
   - Corpo: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - `code_challenge` / `code_challenge_method` (PKCE, somente `S256`) são obrigatórios para clientes públicos sem segredo
   - Retorna: `{ "code": "...", "state": "..." }`

2. **Trocar o código por um token:** `POST /membership/oauth/token` (Pública)
   - Corpo: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Envie `code_verifier` quando a etapa de autorização usou um `code_challenge`; clientes públicos omitem `client_secret`. Corpos em JSON ou codificados em formulário são aceitos
   - Retorna: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Renovar o token:** `POST /membership/oauth/token` (Pública)
   - Corpo: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Os tokens de acesso expiram após **7 dias** por padrão (`expires_in` é `604800` segundos). Uma API self-hosted pode alterar isso pela variável de ambiente `OAUTH_ACCESS_TOKEN_SECONDS`. Os tokens de atualização expiram após **90 dias**. Veja [Aplicativos conectados](../connected-apps.md#refresh-token) para saber como os tokens de atualização são rotacionados.

### Fluxo de código de dispositivo (RFC 8628)

Para dispositivos sem navegador (apps de TV, quiosques):

1. **Solicitar código do dispositivo:** `POST /membership/oauth/device/authorize` (Pública)
   - Corpo: `{ "client_id": "...", "scope": "..." }`
   - Retorna: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - `user_code` tem 6 letras e dígitos, sem hífen. `verification_uri` é o endereço do B1Admin do servidor seguido de `/device`, e `verification_uri_complete` é o mesmo endereço com o código já preenchido

2. **O usuário informa o código** no URI de verificação e aprova ou nega

3. **Consultar o token:** `POST /membership/oauth/token` (Pública)
   - Corpo: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Retorna `authorization_pending` até a aprovação, e depois retorna o token de acesso

### Endpoints de autorização e de token

Os endpoints usados pelos dois fluxos acima. Os erros são respondidos com status 400 e um corpo no estilo OAuth, como `{ "error": "invalid_grant" }`.

Caminho base: `/membership/oauth`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | Emite um código de autorização para o usuário autenticado e a igreja do seu JWT. Corpo: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. `redirect_uri` precisa corresponder exatamente a um valor registrado para o cliente, `response_type` precisa ser `code`, e um cliente sem segredo precisa enviar um `code_challenge` `S256`. Retorna `{ code, state }`; o código funciona uma única vez e expira após 10 minutos. 400 com `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request` ou `access_denied` (o chamador não tem um registro de user-church para essa igreja) |
| POST | `/token` | Public | — | Troca uma concessão por tokens. O corpo (JSON ou codificado em formulário) traz `client_id` e um `grant_type` de `authorization_code` (com `code`, mais `code_verifier` quando o código foi emitido com um challenge), `refresh_token` (com `refresh_token`) ou `urn:ietf:params:oauth:grant-type:device_code` (com `device_code`). Um cliente que tem segredo também precisa enviar `client_secret`, exceto na concessão de dispositivo. Retorna `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, além de `plan_type_id` quando um foi escolhido na aprovação do dispositivo. 400 com `invalid_client`, `invalid_request`, `invalid_grant` ou `unsupported_grant_type`; na concessão de dispositivo, `authorization_pending` significa continuar consultando, e `expired_token` ou `access_denied` encerram o fluxo |
| POST | `/device/authorize` | Public | — | Inicia o fluxo de dispositivo. Corpo: `{ client_id, scope? }`; `scope` assume `content offline_access` por padrão. Retorna `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`: um `user_code` de 6 caracteres, `expires_in` de 900 segundos e um `interval` de consulta de 5 segundos. 400 `invalid_request` sem `client_id`; 400 `invalid_client` para um cliente desconhecido ou que se registrou sozinho |

### Gerenciamento de clientes OAuth

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Lista todos os clientes OAuth |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Obtém um cliente pelo ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Obtém um cliente pelo client ID (segredo ocultado) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Cria ou atualiza um cliente |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Exclui um cliente |
| POST | `/membership/oauth/register` | Public | — | Registro dinâmico de cliente (RFC 7591) para clientes públicos, como conectores MCP. Veja [Aplicativos conectados](../connected-apps.md#dynamic-client-registration) |

### Endpoints de aprovação de dispositivos

| Método | Caminho | Autenticação | Descrição |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Obtém as informações do código de dispositivo pendente para a interface de aprovação |
| POST | `/membership/oauth/device/approve` | JWT | Aprova uma autorização de dispositivo. Corpo: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Nega uma autorização de dispositivo. Corpo: `{ "user_code": "..." }` |

### Aplicativos conectados

Os aplicativos que um usuário autorizou, conforme listados no B1Admin em **Configurações → Desenvolvedor → Aplicativos conectados**. Veja [Aplicativos conectados e OAuth](../connected-apps.md#connected-apps-user-facing) para os conceitos.

Caminho base: `/membership/oauth`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Lista as conexões ativas do próprio chamador na igreja atual: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Tokens expirados ficam de fora, assim como os tokens rotacionados mantidos apenas na janela de tolerância de renovação |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Revoga uma das próprias conexões do chamador pelo ID do token. Exclui o token armazenado e quaisquer predecessores rotacionados ainda na janela de tolerância de renovação, de modo que seu refresh token não possa mais ser usado. 404 se o ID não for conhecido; 403 se o token não for do próprio chamador na igreja atual |

## Relay de provedores

Um app de TV não consegue receber um redirecionamento de OAuth, então a API faz o relay do login para provedores de conteúdo externos (drives na nuvem, bibliotecas de currículos) em nome do dispositivo. O dispositivo cria uma sessão de relay, envia o usuário para a página de login do provedor com o `redirectUri` da sessão como URI de redirecionamento e o código da sessão como `state`, e então consulta até que o provedor tenha feito o callback. Nenhuma dessas rotas usa um login da B1: a credencial é o código da sessão, o verificador PKCE ou o token do próprio provedor. Uma sessão dura 15 minutos.

Caminho base: `/membership/oauth/relay`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | Cria uma sessão de relay. Corpo: `{ provider, codeChallenge? }`: `provider` é o ID do provedor de conteúdo, e `codeChallenge` é um challenge PKCE S256, necessário se o dispositivo for chamar `/exchange`. Retorna `{ sessionCode, redirectUri, expiresIn, interval }`: um código de 8 caracteres, a URL de callback a ser informada ao provedor, 900 segundos e um intervalo de consulta de 5 segundos. 400 `invalid_request` se `provider` estiver ausente ou se o challenge estiver malformado |
| GET | `/sessions/:sessionCode` | Public | — | Consulta uma sessão. Retorna `{ status, expiresIn }` enquanto estiver pendente. Depois que o provedor fez o callback, retorna `{ status: "completed", authCode }` uma única vez e exclui a sessão; em seguida, o dispositivo troca o código com o próprio provedor. 404 se o código for desconhecido ou expirado |
| GET | `/callback?code=&state=` | Public | — | O destino de redirecionamento para o qual o provedor envia o navegador do usuário, com `state` definido como o código da sessão. Armazena o código de autorização na sessão pendente e mostra uma página HTML de confirmação. Um `error` do provedor, um parâmetro ausente ou uma sessão expirada ou já concluída mostram uma página HTML de erro |
| POST | `/sessions/:sessionCode/exchange` | Public | — | Consulta e troca em uma única chamada, para os provedores cujo segredo de cliente o servidor guarda (`onedrive`, `googledrive`). Corpo: `{ codeVerifier }`, que precisa corresponder ao `codeChallenge` com o qual a sessão foi criada. Retorna `{ status, expiresIn }` enquanto estiver pendente. Depois que o provedor fez o callback, exclui a sessão, troca o código com o provedor e retorna `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 para uma sessão desconhecida ou expirada; 400 `unsupported_provider`, `invalid_request` (verificador malformado, ou sessão criada sem challenge) ou `invalid_grant` (o verificador não confere, ou o provedor recusou o código); 500 se o segredo do provedor não estiver configurado |
| POST | `/refresh` | Public | — | Renova os tokens do provedor para `onedrive` ou `googledrive`. Corpo: `{ provider, refreshToken }`. Retorna `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`; quando o provedor não emite um novo refresh token, o enviado é devolvido. 400 `unsupported_provider`, `invalid_request` ou `invalid_grant`; 500 se o segredo do provedor não estiver configurado |
| POST | `/gocurriculum/catalog` | Public | — | Carrega o catálogo privado de um grupo do Go Curriculum. Corpo: `{ groupId, accessToken }`, em que `accessToken` é o token do Go Curriculum do usuário; ele é verificado com o provedor antes de qualquer coisa ser retornada. 400 `invalid_request` se algum dos campos estiver ausente; 404 `not_found` para um login inválido ou um grupo desconhecido; 429 `too_many_requests` após 300 chamadas de um mesmo IP em uma hora |

## Chaves de API

Endpoints para gerenciar as chaves de API de uma igreja (tokens bearer `cak_`). Veja [Chaves de API](../api-keys.md) para o formato da chave, o catálogo de escopos e como usar uma chave.

Caminho base: `/membership/apiKeys`

| Método | Caminho | Autenticação | Permissão | Descrição |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Lista as chaves da igreja, da mais recente para a mais antiga. As chaves de estações de check-in ficam de fora. O hash armazenado nunca é retornado; cada entrada tem `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt` e `createdAt`, além de `churchId`, `personId` e `userId` aos quais a chave está vinculada |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: todos os nomes de escopo que podem ser atribuídos a uma chave |
| POST | `/` | JWT | Settings.Edit | Cria uma chave vinculada ao usuário, à pessoa e à igreja do chamador. Corpo: `{ name, scopes, expiresAt? }` (um objeto, não um array). `scopes` é um array ou uma string com valores separados por espaço ou vírgula; deixá-lo vazio dá à chave todas as permissões do chamador. A resposta é o registro da chave mais `key`, o valor bruto `cak_<prefix>.<secret>`, que é retornado somente desta vez. 400 para um nome de escopo desconhecido; 403 quando a credencial que faz a requisição é ela mesma limitada e a nova chave teria mais acesso do que ela |
| GET | `/stations` | JWT | Settings.Edit | As estações de check-in da igreja: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | Registra uma estação de check-in, ou renomeia ou altera uma enviando seu `id`. Corpo: `{ id?, name, mode }`. A resposta de uma nova estação inclui `key` (`b1s_<prefix>.<secret>`), retornado somente desta vez. 400 para um nome ausente ou longo demais (60 caracteres) ou para um modo desconhecido; 403 quando a credencial de quem chama está limitada por escopos |
| GET | `/station` | Chave da estação | — | A estação à qual a chave pertence: `{ id, name, mode, churchId }`. 403 para qualquer outra credencial |
| DELETE | `/:id` | JWT | Settings.Edit | Exclui uma das chaves da igreja. Retorna `{}` esteja ou não o ID correspondendo a uma chave |

### Rotas que exigem um login real {#session-only-routes}

Algumas rotas de conta aceitam apenas um token de um login comum no B1. Uma chave de API ou um token de acesso OAuth recebe `403` com `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, quaisquer que sejam os seus escopos. São elas: alterar seu nome de exibição, e-mail ou senha; excluir ou personificar uma conta; configurar, desativar ou redefinir a verificação em duas etapas; escolher ou personificar uma igreja; e aprovar um aplicativo OAuth ou dispositivo. Um token OAuth também não pode ser trocado por um token de login.

## Endpoints públicos e autenticados

A API usa funções wrapper que determinam os requisitos de autenticação:

- **`actionWrapper`** (e sua variante `actionWrapperAuth`) — Para rotas que esperam um JWT. O objeto do usuário autenticado (`au`) fica disponível com `churchId`, `id` e verificações de permissão.
- **`actionWrapperAnon`** — Não exige autenticação. Usado para login, registro, consultas públicas de conteúdo e receptores de webhook.

Nas tabelas de endpoints ao longo desta documentação, eles são indicados como **JWT** e **Public**, respectivamente, na coluna Auth.

## Páginas relacionadas

- [Chaves de API](../api-keys.md) — Formato da chave, escopos e uso de uma chave
- [Aplicativos conectados e OAuth](../connected-apps.md) — Clientes OAuth, fluxos de concessão, tokens de atualização e revogação de acesso
- [Servidor MCP](../mcp.md) — Descoberta OAuth e login para clientes MCP
- [Estrutura do módulo](../module-structure.md) — Como controllers, repositórios e modelos são organizados
- [Configuração local](../local-setup.md) — Como executar a API localmente para desenvolvimento

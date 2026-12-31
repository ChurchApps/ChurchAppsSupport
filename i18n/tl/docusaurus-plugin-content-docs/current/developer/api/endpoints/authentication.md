---
title: "Authentication at Permissions"
description: "Sanggunian para sa JWT login, mga code sa pag-sign in, SSO, two-factor sign-in, OAuth 2.0 flow, API key, at permission model ng ChurchApps API para sa mga developer na gumagawa ng integrasyon."
---

# Authentication & Permissions

<div class="article-intro">

Gumagamit ang ChurchApps API ng JWT-based na authentication. Nagla-log in ang mga user para makatanggap ng token na naglalaman ng kanilang pagkakakilanlan, membership sa simbahan, at mga permiso. Sakop ng pahinang ito ang mga daloy ng pag-sign in (password, code na ipinadala sa email, single sign-on, two-factor), ang modelo ng permiso, OAuth, ang provider relay na ginagamit ng mga TV app, at ang pamamahala ng API key.

</div>

## Login Flow

### Standard Login

```
POST /membership/users/login
```

**Auth:** Public

Tumatanggap ng isa sa tatlong uri ng kredensyal:

| Field | Paglalarawan |
|-------|-------------|
| `email` + `password` | Karaniwang login gamit ang email/password |
| `jwt` | Muling mag-authenticate gamit ang umiiral na JWT |
| `authGuid` | Isang beses na auth GUID, mula sa `verifyCode`, sa invite email link, o sa `register` kapag walang naka-configure na email ang server |

**Response:**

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

Walang top-level na token. Ang bawat entry ng `userChurches` ay may dalang `jwt` na nakasakop sa simbahang iyon; ipadala ito bilang `Authorization: Bearer <jwt>` sa mga susunod na request. Tinutukoy ng `user.jwt` ang user lamang (walang simbahan, walang permiso), at ang bawat entry ng `apis` ay may sariling `jwt` na may parehong claim ng church token kasama ang `apiName`. Lahat ng ito ay nag-e-expire pagkalipas ng 2 araw; maaari pa ring ibalik ang `user.jwt` sa endpoint na ito bilang `jwt` sa loob ng 30 araw pagkatapos noon para makakuha ng bagong response.

Maaari ring magdala ang isang entry ng `actFor`, ang mga batang maaaring kumilos para sa tao bilang `[{ id, name }]`. Gamitin lamang ito para magpasya kung ano ang ipapakita: sinusuri ng API ang bawat request mismo (tingnan ang [Pagkilos para sa isang bata](./doing.md#acting-for-a-child)).

Kung hindi mabasa ang datos ng isang simbahan habang nag-l-login, iiwanan ang simbahang iyon sa `userChurches` at ililista ang ID nito sa `unavailableChurchIds`. Lalabas lamang ang field na iyon at ang `incompleteChurchRoleLookup` (`true` kapag may ilang role lookup na pumalya) kapag may problema.

Pinaikli ang halimbawa. Kasama rin sa bawat `church` ang `archivedDate`, mga field ng address, at isang `settings` array na naglalaman ng logo settings nito; may `tags` din ang bawat grupo; may `contentId` din ang bawat permiso; at maaaring magsama ang `apis` ng `ReportingApi` entry na may walang lamang listahan ng `permissions`. Ang sablay na login ay sumasagot ng `401` na may `{ "errors": ["Login failed"] }`, at ang sobrang dami ng sablay na pagsubok ay sumasagot ng `429`.

### Two-Factor Sign-In {#two-factor-sign-in}

Maaaring i-on ng mga user ang authenticator-app (TOTP) na two-factor sign-in. Para sa mga user na ito, ang `email` + `password`, `authGuid`, o SSO login ay hindi nagbabalik ng token. Sa halip, nagbabalik ito ng challenge:

```json
{ "mfaRequired": true, "mfaToken": "<challenge-token>" }
```

Valid ang challenge token nang 5 minuto. Ibalik ito sa parehong endpoint kasama ang code:

```json
{ "mfaToken": "<challenge-token>", "mfaCode": "123456" }
```

Maaaring ang `mfaCode` ay ang kasalukuyang 6-digit na authenticator code o isa sa sampung single-use na backup code ng user. Ang maling code ay nagbabalik ng `Invalid code`, at ang paulit-ulit na pagkabigo ay nililimitahan ang rate bawat account. Hindi kailanman hinahamon ang `jwt` re-login, kaya patuloy na nare-refresh ang mga umiiral na session. Hindi sinasabi ng login response kung naka-on ang two-factor sign-in; binabasa ito ng naka-sign in na user mula sa `GET /status` sa ibaba.

Pinamamahalaan ng mga endpoint sa ibaba ang two-factor sign-in. Ang unang apat ay gumagana sa sariling account ng naka-sign in na user; ang reset ay para sa mga server admin.

Batayang path: `/membership/users/mfa`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/status` | JWT | — | Sariling estado ng tumatawag: `{ enabled, backupCodesLeft }` |
| POST | `/setup` | JWT | — | Sinisimulan (o muling sinisimulan) ang setup; nagbabalik ng `{ secret, otpauthUrl }` para sa QR code. Walang ipinapatupad hanggang magtagumpay ang `/enable`. 400 kung naka-on na ang two-factor sign-in |
| POST | `/enable` | JWT | — | Body: `{ code }`, ang kasalukuyang authenticator code para sa secret mula sa `/setup`. Ino-on ito at ibinabalik ang `{ backupCodes }` nang isang beses lamang. 400 para sa maling code (`Invalid code`) o kapag walang nakabinbing setup (`Start setup again`); 429 pagkatapos ng 10 maling code sa loob ng 15 minuto |
| POST | `/disable` | JWT | — | Body: `{ code }` (authenticator o backup code). Ino-off ito at nagbabalik ng `{ enabled: false }`. 400 `Invalid code`; 429 pagkatapos ng 10 maling code sa loob ng 15 minuto, isang budget na pinagsasaluhan ng sign-in challenge |
| POST | `/reset/:userId` | JWT | Server.Admin | Ino-off ito para sa ibang user sa pamamagitan ng pagbura sa two-factor record ng user na iyon. Walang code mula sa user na iyon ang kailangan. Nagbabalik ng `{ enabled: false }` |

Naka-encrypt ang pagkakaimbak ng mga secret at naka-store bilang hash ang mga backup code. Naitatala sa audit log ang pag-enable, pag-disable, at pag-reset.

### Email Sign-In Codes

Maaari ring mag-sign in ang user gamit ang 6-digit na code na ipinadala sa kanilang email address, sa halip na password. Valid ang code nang 10 minuto at isang beses lang gumagana. Dapat may naka-configure na outgoing email ang server.

Batayang path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/requestLoginCode` | Public | — | Magpadala ng sign-in code sa email. Body: `{ email }`. Laging sumasagot ng `{ emailed: true }`, kaya hindi nito ibinubunyag kung may account ang address. Ang bagong code ay pumapalit sa anumang sign-in o password reset code na naibigay dati. 400 para sa hindi wastong address o kapag walang naka-configure na email ang server; 429 pagkatapos ng 10 request para sa isang address sa loob ng 15 minuto (budget na pinagsasaluhan ng `/forgot`) |
| POST | `/loginWithCode` | Public | — | Mag-sign in gamit ang code. Body: `{ email, code, appName? }`. Nagbabalik ng kaparehong response ng `POST /login`, o ng challenge na `{ mfaRequired, mfaToken }` kapag naka-on ang two-factor sign-in ng user. Ang mali, expired, o nagamit nang code ay nagbabalik ng 400 `Invalid or expired code`. Limang pagsubok ang pinapayagan sa bawat code at pagkatapos ay itinatapon ito; 429 pagkatapos ng 10 nabigong pagsubok para sa isang address sa loob ng 15 minuto (budget na pinagsasaluhan ng `/verifyCode`) |

Naaangkop din ang per-IP na limitasyon na 50 binilang na pagsubok sa loob ng 15 minuto, na pinagsasaluhan ng iba pang sign-in endpoint.

### Single Sign-On

Tumatakbo ang Google at Microsoft sign-in bilang browser redirect flow. Inaalok lamang ang provider kapag may naka-configure na client ID at secret ang server para dito.

Batayang path: `/membership/users/sso`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/providers` | Public | — | Ilista ang mga naka-configure na provider, halimbawa `["google", "microsoft"]` |
| GET | `/authorize/:provider?returnUrl=` | Public | — | Simulan ang sign-in: nagtatakda ng 10 minutong `sso_state` cookie at nagre-redirect (302) sa account chooser ng provider. Ang `returnUrl` ay kung saan mapupunta ang browser pagkatapos. Dapat itong `https` URL sa `b1.church` o isa sa mga subdomain nito, isang URL na eksaktong nasa `https://admin.freeplay.church` o `https://lessons.church` (FreePlay Admin at Lessons.church; hindi tinatanggap ang mga subdomain ng mga ito), o isang origin o host na nakalista ng server sa `SSO_ALLOWED_ORIGINS`; tinatanggap ang `localhost` sa mga development server lamang. 400 para sa hindi kilala o hindi naka-configure na provider, o para sa `returnUrl` na hindi pinapayagan |
| GET | `/callback/:provider?code=&state=` | Public | — | Kung saan ibinabalik ng provider ang browser; hindi ito direktang tinatawag ng mga client. Sinusuri ang naka-sign na `state` (valid nang 10 minuto) laban sa cookie, bine-verify ang ID token ng provider, at humihingi ng email address na na-verify ng provider, pagkatapos ay hinahanap ang user gamit ang email na iyon o gumagawa ng bago. Nagre-redirect (302) sa `returnUrl` na may resulta sa URL fragment: `#jwt=` (user token na valid nang 10 minuto; ipadala ito sa `/membership/users/login` bilang `jwt`), `#mfaToken=` (ang two-factor challenge, kapag naka-on ito sa user), o `#loginError=` (isang mensahe). 400 kapag hindi wasto o expired ang `state` |

### Token Contents

Ang `jwt` ng simbahan ay naglalaman ng:
- `id` — User ID (kasama ang `email`, `firstName`, at `lastName`)
- `churchId` — Ang simbahang sakop ng token
- `personId` — Person record para sa simbahang iyon
- `permissions` — Ang mga permiso ng user sa simbahang iyon, bilang iisang flat na listahan
- `groupIds`, `leaderGroupIds`, at `membershipStatus` — Ang mga grupo ng tao, ang mga grupong pinamumunuan niya, at ang kanyang membership status

### Church Selection

Maaaring kabilang ang mga user sa maraming simbahan. May isang entry ng `userChurches` ang login response para sa bawat simbahan, bawat isa ay may sariling permiso at `jwt`. Para lumipat ng simbahan, ipinapadala ng client ang `jwt` mula sa entry ng simbahang iyon; hindi ito gumagawa ng sariling token.

Mas mabilis mag-login ang user na maraming simbahan kung isa-isang hihingin ng client ang simbahan. Idagdag ang mga opsyonal na field na ito sa body ng `POST /membership/users/login` o `POST /membership/users/loginWithCode`:

| Field | Paglalarawan |
|-------|-------------|
| `churchMode` | Ang `"selected"` ay naglo-load ng permiso at token para lamang sa `churchId` |
| `churchId` | Ang simbahang papasukan. Iwanan itong wala para makuha lamang ang listahan, para sa pagpili ng simbahan |

Ibinabalik ang iba pang simbahan ng user na may `deferred: true`, kasama ang `id`, `name`, at `subDomain` lamang ng simbahan, walang laman na listahan ng `apis`, at walang `jwt`. Palaging tingnan ang `deferred` bago gamitin ang isang entry. Kapag pumili ang user ng isa sa mga simbahang iyon, ipadala pabalik ang `user.jwt` bilang `jwt` na may `churchMode: "selected"` at ang `churchId` ng simbahang iyon. Ang paghiling ng simbahang hindi kabilang ang user ay hindi siya dinadagdag doon kailanman.

Kapag walang `churchMode`, lahat ng simbahan ay naglo-load gaya ng dati.

## User Registration

### Register a New User

```
POST /membership/users/register
```

**Auth:** Public

```json
{
  "email": "jane@example.com",
  "firstName": "Jane",
  "lastName": "Doe",
  "appName": "B1 Admin",
  "appUrl": "https://app.b1.church"
}
```

Gumagawa ng user na may random na pansamantalang password at nagpapadala ng 6-digit na verification code na valid nang 15 minuto. Ipinapasa ng client ang code na iyon sa `POST /membership/users/verifyCode` para makakuha ng `authGuid`, pagkatapos ay nagtatakda ng password gamit ang `setPasswordGuid` (tingnan ang [Password Management](#password-management)). Ang response ay ang bagong user kasama ang `mailConfigured`. Kapag walang naka-configure na email ang server, walang code na ipinapadala: ang response ay may `mailConfigured: false` at may dalang `authGuid`, valid nang 15 minuto, na magagamit kaagad. Ang address na may account na ay nagbabalik ng 400 `user already exists`. Hindi kailanman nagbibigay ng server admin access ang pagpaparehistro; sa self-hosted na server, [ibinibigay ito ng may-ari mula sa host](../../deployment/docker.md#grant-server-admin-access).

Isang opsyonal na bot-trap field ang tinatanggap: `fillMs`, kung gaano katagal bukas ang form, sa millisecond. Kapag ang `fillMs` ay numerong mas mababa sa 2000, walang gagawing account, pero nagbabalik pa rin ang endpoint ng normal na mukhang `200` para hindi malaman ng mga bot na tinanggihan sila. Ang mga client na hindi ito isinasama ay nagre-register nang karaniwan. Walang honeypot field; hindi pinapansin ang value ng `website`.

Limitado sa 20 request bawat IP address kada oras ang registration. Ang mga susunod na request ay sumasagot ng `429`.

### Register a New Church

```
POST /membership/churches/add
```

**Auth:** JWT

Pagkatapos magparehistro ng user, tawagan ang endpoint na ito para gumawa ng simbahan at iugnay ang user dito.

### Suriin Kung May Account na ang Email

Maaaring magtanong ang mga sign-in at registration form kung may user na ang address bago piliin kung aling hakbang ang ipapakita.

Batayang path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/checkEmail` | Public | — | Body: `{ email }`. Nagbabalik ng `{ exists, peopleMatches }`: sinasabi ng `exists` kung may user account ang address, at laging walang laman na array ang `peopleMatches`. 400 para sa hindi wastong address; 429 pagkatapos ng 60 tawag mula sa isang IP sa loob ng 10 minuto |

## Password Management {#password-management}

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/membership/users/forgot` | Public | Magpadala ng password reset email. Body: `{ "userEmail": "...", "appName": "...", "appUrl": "..." }` |
| POST | `/membership/users/verifyCode` | Public | Suriin ang 6-digit na code mula sa password reset o registration email (valid nang 15 minuto). Body: `{ "email": "...", "code": "..." }`. Nagbabalik ng `{ "authGuid": "..." }`, valid nang 15 minuto, na ipinapasa sa `setPasswordGuid`. Hindi tinatanggap dito ang sign-in code. 400 `invalid code` o `code expired`; 429 `too many attempts` sa ikaanim na pagsubok sa iisang code, na nagbubura nito; 429 pagkatapos ng 10 maling code para sa isang address sa loob ng 15 minuto (budget na pinagsasaluhan ng `loginWithCode`) |
| POST | `/membership/users/setPasswordGuid` | Public | Magtakda ng bagong password gamit ang auth GUID. Nagmumula ang GUID sa `verifyCode` (pagkatapos ng reset o registration code), sa `register` response kapag walang naka-configure na email ang server, o sa link sa invite email. Body: `{ "authGuid": "...", "newPassword": "..." }`; ang `newPassword` ay dapat hindi bababa sa 6 na character (400 kung hindi). Nagbabalik ng `{ "success": true, "email": "..." }` at binubura ang GUID, o `{ "success": false }` (200 pa rin) kapag hindi kilala o expired ang GUID |
| POST | `/membership/users/updatePassword` | JWT | Palitan ang password ng kasalukuyang user. Body: `{ "currentPassword": "...", "newPassword": "..." }`. Kailangan pareho, at ang `newPassword` ay dapat hindi bababa sa 6 na character (400 kung hindi). Ang maling `currentPassword` ay nagbabalik ng 401 `Incorrect password` |

## Permission Model

Inaayos ang mga permiso ayon sa module at itinatalaga sa mga user sa pamamagitan ng mga role. May **content type** at **action** ang bawat permiso.

### Permission Reference

| Display Section | Content Type | Action | Paglalarawan |
|----------------|--------------|--------|-------------|
| **Attendance** | Attendance | Checkin | I-check in ang mga miyembro sa mga serbisyo |
| | Attendance | Edit | I-edit ang mga record ng attendance |
| | Services | Edit | Pamahalaan ang mga serbisyo at oras ng serbisyo |
| | Attendance | View | Tingnan ang mga record ng attendance |
| | Attendance | View Summary | Tingnan ang mga buod at ulat ng attendance |
| **Donations** | Donations | Edit | Gumawa at mag-edit ng mga record ng donasyon |
| | Donations | Enter | Magdagdag o magbago ng mga donasyon sa mga batch na bukas pa; ang mga bayad sa gateway ay Edit lamang |
| | Settings | Edit | I-edit ang mga setting ng giving/bayad |
| | Donations | View Summary | Tingnan ang mga ulat ng buod ng donasyon |
| | Donations | View | Tingnan ang mga indibidwal na record ng donasyon |
| **People and Groups** | Forms | Admin | Buong administrasyon ng form |
| | Forms | Edit | I-edit ang mga kahulugan ng form |
| | Plans | Edit | I-edit ang mga service plan |
| | Group Members | Edit | Magdagdag/mag-alis ng mga miyembro ng grupo |
| | Groups | Edit | Gumawa at mag-edit ng mga grupo |
| | Households | Edit | I-edit ang mga takda ng sambahayan |
| | People | Edit | I-edit ang anumang person record |
| | People | Edit Self | I-edit lang ang sarili mong person record |
| | Roles | Edit | Pamahalaan ang mga tungkulin at takda ng user |
| | Group Members | View | Tingnan ang mga listahan ng miyembro ng grupo |
| | People | View Members | Tingnan lang ang mga miyembro (hindi ang mga bisita) |
| | People | View Names | Pangalan lamang ang makikita; ang mga paghahanap ng tao ay nagbabalik ng basic record |
| | People | View | Tingnan ang lahat ng tao |
| | People | View Confidential Notes | Tingnan ang mga confidential na tala tungkol sa isang tao |
| | Roles | View | Tingnan ang mga tungkulin at takda |
| | Settings | Edit | I-edit ang mga setting ng simbahan |
| **Content** | Content | Edit | I-edit ang mga pahina, seksyon, elemento |
| | Settings | Edit | I-edit ang mga setting ng nilalaman |
| | StreamingServices | Edit | Pamahalaan ang configuration ng streaming service |
| | Chat | Host | I-host/i-moderate ang mga chat session |
| | Registrations | View | Tingnan ang mga registration sa event at ang mga bayad ng mga ito |
| | Registrations | Edit | Pamahalaan ang mga registration sa event: mga uri, pagpili, coupon, bayad, at refund |
| | Calendars | Admin | Lutasin ang mga salungatan at pag-apruba sa kalendaryo; tinatanggap sa halip na Content Edit sa mga event endpoint |
| **Messaging** | Texting | Send | Magpadala ng SMS text message |
| | Messaging | Admin | Administrasyon ng messaging: mga delivery log, at mga device at notification ng ibang tao |
| **Tasks** | Tasks | View | Tingnan ang mga workflow at card |
| | Tasks | Edit | I-edit ang lahat ng card at task |
| | Tasks | Admin | Pamahalaan ang mga workflow at automation |
| **Lessons** | Schedules | Edit | I-edit ang mga iskedyul ng lesson (Lessons API) |
| | Content | Edit | I-edit ang nilalaman (Lessons API) |

### How Permissions Are Checked

Sinusuri ng bawat handler ang sarili nitong mga permiso. Ipinapasa ng `actionWrapper` sa handler ang tumatawag bilang `au`, at tinatawag ng handler ang `au.checkAccess()` gamit ang permisong kailangan nito:

```typescript
@httpPost("/")
public async save(req: express.Request<{}, {}, Campus[]>, res: express.Response): Promise<unknown> {
  return this.actionWrapper(req, res, async (au) => {
    // Require a specific permission
    if (!au.checkAccess(Permissions.settings.edit)) return this.json({}, 401);

    // ...save the campuses, scoped to au.churchId
  });
}
```

Walang generic na CRUD layer: tinatawag ng bawat handler ang `checkAccess` para sa permisong kailangan nito, at ipinapakita ng mga endpoint table ang permisong iyon sa column na Permission (`—` kapag walang partikular na permisong kailangan ang route). Nagbabalik ang `checkAccess` ng `true` lamang kapag dala ng token ng tumatawag ang content type at action na iyon; karaniwang sumasagot ng `401` na may walang laman na JSON body ang nabigong pagsusuri.

### Server Admin

Ang permiso na `Server.Admin` ay nagbibigay ng buong access sa lahat ng simbahan. Nagmumula ito sa pagiging miyembro sa server admin role. Sa self-hosted na server, [ibinibigay ito ng may-ari mula sa host](../../deployment/docker.md#grant-server-admin-access).

## Server Admin User Tools

Mga support endpoint para suriin ang isang user account at mag-sign in bilang user na iyon. Parehong sumasagot ng 401 maliban kung may `Server.Admin` ang tumatawag. Nakalista ang user search (`GET /membership/users/search`) sa ilalim ng [Membership: Users](./membership.md#users), at ang two-factor reset sa ilalim ng [Two-Factor Sign-In](#two-factor-sign-in).

Batayang path: `/membership/users`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id/details` | JWT | Server.Admin | Buod ng account para sa anumang user: `{ id, email, firstName, lastName, registrationDate, lastLogin, mfaEnabled, churches }`. Bawat simbahan ay `{ id, name, subDomain, viaMembership, viaRoles }`, kung saan sinasabi ng dalawang flag kung naka-link ang user dito sa pamamagitan ng user-church record, ng role, o pareho. 404 kung wala ang user |
| GET | `/:id/impersonate` | JWT | Server.Admin | Nagbabalik ng `{ jwt }`, isang user token para sa target na user. Valid ito nang 2 oras at hindi na mare-refresh kapag nag-expire na. Ipadala ito sa `/login` bilang `jwt` para makuha ang login response ng user na iyon. Bawat tawag ay naitatala sa audit log kasama ang user ID at IP address ng admin. 404 kung wala ang user |

## OAuth 2.0

Sinusuportahan ng API ang OAuth 2.0 para sa mga third-party integration. Dalawang grant type ang available.

### Authorization Code Flow

1. **Authorize:** `POST /membership/oauth/authorize` (kailangan ng JWT)
   - Body: `{ "client_id": "...", "redirect_uri": "...", "response_type": "code", "scope": "...", "state": "...", "code_challenge": "...", "code_challenge_method": "S256" }`
   - Kailangan ang `code_challenge` / `code_challenge_method` (PKCE, `S256` lamang) para sa mga public client na walang secret
   - Nagbabalik: `{ "code": "...", "state": "..." }`

2. **Palitan ang code para sa token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "authorization_code", "code": "...", "client_id": "...", "client_secret": "...", "redirect_uri": "...", "code_verifier": "..." }`
   - Ipadala ang `code_verifier` kapag gumamit ng `code_challenge` ang authorize step; hindi isinasama ng public client ang `client_secret`. Tinatanggap ang JSON o form-encoded na body
   - Nagbabalik: `{ "access_token": "...", "token_type": "Bearer", "expires_in": 604800, "refresh_token": "...", "scope": "..." }`

3. **Refresh token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "refresh_token", "refresh_token": "...", "client_id": "...", "client_secret": "..." }`

Nag-e-expire ang access token pagkalipas ng **7 araw** bilang default (`expires_in` ay `604800` segundo). Maaaring baguhin ito ng self-hosted na API gamit ang environment variable na `OAUTH_ACCESS_TOKEN_SECONDS`. Nag-e-expire ang refresh token pagkalipas ng **90 araw**. Tingnan ang [Connected Apps](../connected-apps.md#refresh-token) para malaman kung paano nagro-rotate ang mga refresh token.

### Device Code Flow (RFC 8628)

Para sa mga device na walang browser (TV app, kiosk):

1. **Humiling ng device code:** `POST /membership/oauth/device/authorize` (Public)
   - Body: `{ "client_id": "...", "scope": "..." }`
   - Nagbabalik: `{ "device_code": "...", "user_code": "ABCD23", "verification_uri": "https://admin.b1.church/device", "verification_uri_complete": "https://admin.b1.church/device?code=ABCD23", "expires_in": 900, "interval": 5 }`
   - Ang `user_code` ay 6 na letra at numero na walang gitling. Ang `verification_uri` ay ang address ng B1Admin ng server kasunod ang `/device`, at ang `verification_uri_complete` ay kaparehong address na may code na nakapuno na

2. **Ilalagay ng user ang code** sa verification URI at aaprubahan o tatanggihan ito

3. **I-poll ang token:** `POST /membership/oauth/token` (Public)
   - Body: `{ "grant_type": "urn:ietf:params:oauth:grant-type:device_code", "device_code": "...", "client_id": "..." }`
   - Nagbabalik ng `authorization_pending` hanggang maaprubahan, pagkatapos ay ibinabalik ang access token

### Authorization and Token Endpoints

Ang mga endpoint na ginagamit ng dalawang daloy sa itaas. Ang mga error ay sinasagot ng status 400 at OAuth-style na body gaya ng `{ "error": "invalid_grant" }`.

Batayang path: `/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/authorize` | JWT | — | Mag-isyu ng authorization code para sa naka-sign in na user at sa simbahan sa kanyang JWT. Body: `{ client_id, redirect_uri, response_type, scope, state?, code_challenge?, code_challenge_method? }`. Dapat eksaktong tumugma ang `redirect_uri` sa isa na nakarehistro para sa client, dapat na `code` ang `response_type`, at dapat magpadala ng `S256` na `code_challenge` ang client na walang secret. Nagbabalik ng `{ code, state }`; isang beses lang gumagana ang code at nag-e-expire pagkalipas ng 10 minuto. 400 na may `invalid_client`, `invalid_redirect_uri`, `unsupported_response_type`, `invalid_request`, o `access_denied` (walang user-church record ang tumatawag para sa simbahang iyon) |
| POST | `/token` | Public | — | Palitan ang isang grant para sa mga token. Ang body (JSON o form-encoded) ay may `client_id` at `grant_type` na `authorization_code` (kasama ang `code`, at `code_verifier` kapag may challenge ang code), `refresh_token` (kasama ang `refresh_token`), o `urn:ietf:params:oauth:grant-type:device_code` (kasama ang `device_code`). Dapat ding magpadala ng `client_secret` ang client na may secret, maliban sa device grant. Nagbabalik ng `{ access_token, token_type, expires_in, created_at, refresh_token, scope }`, kasama ang `plan_type_id` kapag may napili sa pag-apruba ng device. 400 na may `invalid_client`, `invalid_request`, `invalid_grant`, o `unsupported_grant_type`; sa device grant, ang `authorization_pending` ay nangangahulugang ituloy ang pag-poll, at ang `expired_token` o `access_denied` ay nagtatapos sa daloy |
| POST | `/device/authorize` | Public | — | Simulan ang device flow. Body: `{ client_id, scope? }`; ang `scope` ay default sa `content offline_access`. Nagbabalik ng `{ device_code, user_code, verification_uri, verification_uri_complete, expires_in, interval }`: isang 6-character na `user_code`, `expires_in` na 900 segundo, at `interval` na 5 segundo sa pag-poll. 400 `invalid_request` kung walang `client_id`; 400 `invalid_client` para sa hindi kilala o self-registered na client |

### OAuth Client Management

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/membership/oauth/clients` | JWT | Server.Admin | Ilista ang lahat ng OAuth client |
| GET | `/membership/oauth/clients/:id` | JWT | Server.Admin | Kunin ang client ayon sa ID |
| GET | `/membership/oauth/clients/clientId/:clientId` | JWT | — | Kunin ang client ayon sa client ID (natatakpan ang secret) |
| POST | `/membership/oauth/clients` | JWT | Server.Admin | Gumawa o mag-update ng client |
| DELETE | `/membership/oauth/clients/:id` | JWT | Server.Admin | Burahin ang client |
| POST | `/membership/oauth/register` | Public | — | Dynamic client registration (RFC 7591) para sa mga public client gaya ng MCP connector. Tingnan ang [Connected Apps](../connected-apps.md#dynamic-client-registration) |

### Device Approval Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/membership/oauth/device/pending/:userCode` | JWT | Kunin ang impormasyon ng nakabinbing device code para sa approval UI |
| POST | `/membership/oauth/device/approve` | JWT | Aprubahan ang device authorization. Body: `{ "user_code": "...", "church_id": "..." }` |
| POST | `/membership/oauth/device/deny` | JWT | Tanggihan ang device authorization. Body: `{ "user_code": "..." }` |

### Connected Apps

Ang mga app na inawtorisa ng user, gaya ng nakalista sa B1Admin sa ilalim ng **Settings → Developer → Connected Apps**. Tingnan ang [Connected Apps & OAuth](../connected-apps.md#connected-apps-user-facing) para sa mga konsepto.

Batayang path: `/membership/oauth`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/connections` | JWT | Settings.Edit | Ilista ang sariling aktibong koneksyon ng tumatawag sa kasalukuyang simbahan: `[{ id, clientId, clientName, scopes, createdAt, expiresAt }]`. Hindi kasama ang mga expired na token, at gayundin ang mga na-rotate na token na tanging ang refresh grace window ang nagpapanatili |
| DELETE | `/connections/:id` | JWT | Settings.Edit | Bawiin ang isa sa sariling koneksyon ng tumatawag sa pamamagitan ng id ng token nito. Binubura ang naka-store na token at anumang na-rotate na naunang token na nasa refresh grace window pa, kaya hindi na magagamit ang refresh token nito. 404 kung hindi kilala ang id; 403 kung hindi sariling token ng tumatawag ang token sa kasalukuyang simbahan |

## Provider Relay

Hindi makatanggap ng OAuth redirect ang TV app, kaya ipinapasa ng API ang sign-in sa mga panlabas na content provider (cloud drive, curriculum library) sa ngalan nito. Gumagawa ang device ng relay session, ipinapadala ang user sa sign-in page ng provider na may `redirectUri` ng session bilang redirect URI at ang session code bilang `state`, at saka nagpo-poll hanggang tumawag pabalik ang provider. Walang isa sa mga route na ito ang tumatanggap ng B1 login: ang session code, ang PKCE verifier, o ang sariling token ng provider ang credential. Tumatagal ng 15 minuto ang session.

Batayang path: `/membership/oauth/relay`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/sessions` | Public | — | Gumawa ng relay session. Body: `{ provider, codeChallenge? }`: ang `provider` ay ang id ng content provider, at ang `codeChallenge` ay isang PKCE S256 challenge, na kailangan kung tatawag ang device sa `/exchange`. Nagbabalik ng `{ sessionCode, redirectUri, expiresIn, interval }`: isang 8-character na code, ang callback URL na ibibigay sa provider, 900 segundo, at 5 segundong polling interval. 400 `invalid_request` kung kulang ang `provider` o sira ang challenge |
| GET | `/sessions/:sessionCode` | Public | — | I-poll ang session. Nagbabalik ng `{ status, expiresIn }` habang nakabinbin. Pagkatapos tumawag pabalik ang provider, nagbabalik ito ng `{ status: "completed", authCode }` nang isang beses at binubura ang session; pagkatapos ay ipinapalit ng device ang code sa provider mismo. 404 kung hindi kilala o expired ang code |
| GET | `/callback?code=&state=` | Public | — | Ang redirect target na ipinapadala ng provider sa browser ng user, na may `state` na naka-set sa session code. Iniimbak ang authorization code sa nakabinbing session at nagpapakita ng HTML confirmation page. Ang `error` mula sa provider, nawawalang parameter, o session na expired o tapos na na ay nagpapakita ng HTML error page sa halip |
| POST | `/sessions/:sessionCode/exchange` | Public | — | I-poll at ipalit sa iisang tawag, para sa mga provider na hawak ng server ang client secret (`onedrive`, `googledrive`). Body: `{ codeVerifier }`, na dapat tumugma sa `codeChallenge` na ginamit sa paggawa ng session. Nagbabalik ng `{ status, expiresIn }` habang nakabinbin. Kapag tumawag pabalik na ang provider, binubura nito ang session, ipinapalit ang code sa provider, at nagbabalik ng `{ status: "completed", access_token, refresh_token, token_type, expires_in, scope, created_at }`. 404 para sa hindi kilala o expired na session; 400 `unsupported_provider`, `invalid_request` (sira ang verifier, o session na ginawa nang walang challenge), o `invalid_grant` (hindi tumutugma ang verifier, o tinanggihan ng provider ang code); 500 kung hindi naka-configure ang secret ng provider |
| POST | `/refresh` | Public | — | I-refresh ang mga token ng provider para sa `onedrive` o `googledrive`. Body: `{ provider, refreshToken }`. Nagbabalik ng `{ access_token, refresh_token, token_type, expires_in, scope, created_at }`; kapag walang bagong refresh token na ibinigay ang provider, ibinabalik ang ipinadalang refresh token. 400 `unsupported_provider`, `invalid_request`, o `invalid_grant`; 500 kung hindi naka-configure ang secret ng provider |
| POST | `/gocurriculum/catalog` | Public | — | I-load ang pribadong catalog ng isang Go Curriculum group. Body: `{ groupId, accessToken }`, kung saan ang `accessToken` ay ang Go Curriculum token ng user; bine-verify ito sa provider bago magbalik ng anuman. 400 `invalid_request` kung kulang ang alinman sa mga field; 404 `not_found` para sa di-wastong login o hindi kilalang group; 429 `too_many_requests` pagkatapos ng 300 tawag mula sa isang IP sa loob ng isang oras |

## API Keys

Mga endpoint para pamahalaan ang mga API key ng simbahan (`cak_` bearer token). Tingnan ang [API Keys](../api-keys.md) para sa format ng key, katalogo ng scope, at kung paano gamitin ang key.

Batayang path: `/membership/apiKeys`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Ilista ang mga key ng simbahan, pinakabago muna. Hindi kasama ang mga check-in station key. Hindi kailanman ibinabalik ang naka-store na hash; bawat entry ay may `id`, `name`, `prefix`, `scopes`, `lastUsedAt`, `expiresAt`, at `createdAt`, kasama ang `churchId`, `personId`, at `userId` na nakatali sa key |
| GET | `/scopes` | JWT | Settings.Edit | `{ scopes }`: bawat pangalan ng scope na maaaring ibigay sa isang key |
| POST | `/` | JWT | Settings.Edit | Gumawa ng key na nakatali sa user, tao, at simbahan ng tumatawag. Body: `{ name, scopes, expiresAt? }` (isang object, hindi array). Ang `scopes` ay isang array o string na pinaghihiwalay ng espasyo o kuwit; ang walang laman nito ay nagbibigay sa key ng buong permiso ng tumatawag. Ang response ay ang key record kasama ang `key`, ang hilaw na `cak_<prefix>.<secret>` na value, na ibinabalik minsan lang. 400 para sa hindi kilalang pangalan ng scope; 403 kapag limitado ang credential na gumagawa ng request at lalampas ang bagong key sa access na mayroon ito |
| GET | `/stations` | JWT | Settings.Edit | Ang mga check-in station ng simbahan: `[{ id, name, mode, lastUsedAt }]` |
| POST | `/stations` | JWT | Settings.Edit | I-enroll ang isang check-in station, o palitan ang pangalan o baguhin ang isa sa pamamagitan ng pagpapadala ng `id` nito. Body: `{ id?, name, mode }`. Kasama sa response ng bagong station ang `key` (`b1s_<prefix>.<secret>`), na ibinabalik minsan lang. 400 para sa nawawala o sobrang haba na pangalan (60 character) o hindi kilalang mode; 403 kapag limitado ng scope ang credential ng tumatawag |
| GET | `/station` | Station key | — | Ang station na pagmamay-ari ng key: `{ id, name, mode, churchId }`. 403 para sa anumang ibang credential |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang isa sa mga key ng simbahan. Nagbabalik ng `{}` anuman kung tumugma ang id sa isang key |

### Mga route na nangangailangan ng totoong sign-in {#session-only-routes}

May ilang account route na tumatanggap lamang ng token mula sa normal na B1 sign-in. Ang API key o OAuth access token ay nakakakuha ng `403` na may `{ "errors": ["Sign in to your account to do this. Connected apps and API keys are not allowed."] }`, anuman ang scope nito. Ang mga ito ay: pagpapalit ng display name, email, o password; pagbura o pag-impersonate ng account; pag-set up, pag-off, o pag-reset ng two-step verification; pagpili o pag-impersonate ng simbahan; at pag-apruba ng OAuth app o device. Hindi rin maaaring palitan ang OAuth token ng sign-in token.

## Public vs Authenticated Endpoints

Tinutukoy ng mga wrapper function ng API ang mga kinakailangan sa authentication:

- **`actionWrapper`** (at ang variant nitong `actionWrapperAuth`) — Para sa mga route na umaasa sa JWT. Available ang naka-authenticate na user object (`au`) na may `churchId`, `id`, at mga pagsusuri ng permiso.
- **`actionWrapperAnon`** — Walang kailangang authentication. Ginagamit para sa login, registration, pampublikong content lookup, at webhook receiver.

Sa mga endpoint table sa buong dokumentasyong ito, ipinapahiwatig ang mga ito bilang **JWT** at **Public** ayon sa pagkakasunod sa column na Auth.

## Related Pages

- [API Keys](../api-keys.md) — Format ng key, scope, at paggamit ng key
- [Connected Apps & OAuth](../connected-apps.md) — OAuth client, grant flow, refresh token, at pagbawi ng access
- [MCP Server](../mcp.md) — OAuth discovery at sign-in para sa mga MCP client
- [Module Structure](../module-structure.md) — Paano inaayos ang mga controller, repository, at model
- [Local Setup](../local-setup.md) — Pagpapatakbo ng API nang lokal para sa development

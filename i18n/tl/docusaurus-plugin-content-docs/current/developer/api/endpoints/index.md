---
title: "Sanggunian ng Endpoint"
description: "Hanapin ang bawat ChurchApps API endpoint ayon sa module, tingnan ang HTTP method, path, auth, at permission ng bawat ruta, at alamin ang batch-save at error convention bago tumawag sa API."
---

# Sanggunian ng Endpoint

<div class="article-intro">

Dokumentado sa seksyong ito ang lahat ng REST endpoint na nilalantad ng ChurchApps API. Inilalista ng bawat pahina ng module ang bawat ruta kasama ang HTTP method, path, mga kinakailangan sa authentication, at mga kinakailangang pahintulot.

</div>

## Base URL

| Kapaligiran | URL |
|-------------|-----|
| Lokal na development | `http://localhost:8084` |
| Production | `https://api.churchapps.org` |

Ang [Lessons API](./lessons.md) ay hiwalay na serbisyo na may sarili nitong base URL (`https://api.lessons.church`); tinatanggap nito ang parehong JWT.

## Mga Kumbensyon sa Kahilingan

- **Content-Type:** Lahat ng request at response body ay gumagamit ng `application/json`
- **Multi-tenant:** Bawat naka-authenticate na kahilingan ay naka-scope sa isang `churchId` na kinuha mula sa JWT token. Hindi mo ipinapasa ang `churchId` sa URL
- **Batch na pag-save:** Karamihan sa mga `POST` endpoint ay tumatanggap ng **array ng mga object**. Maglalagay ang API ng mga bagong talaan (walang `id` field) at mag-a-update ng mga umiiral na (may `id` field) sa iisang tawag
- **Mga ID:** Ang mga entity ID ay 11-character na string na ginawa ng API (mga letra, digit, `-` at `_`). Huwag isama ang `id` para gumawa ng talaan; isama ito para mag-update ng isa

### Halimbawa: Batch na Pag-save

```json
POST /membership/people
Authorization: Bearer <token>

[
  { "firstName": "Jane", "lastName": "Doe" },
  { "id": "abc-123", "firstName": "John", "lastName": "Smith" }
]
```

Ang unang object ay nililikha (bago); ang pangalawa ay ina-update (may `id`).

## Format ng Tugon

Ang mga matagumpay na tugon ay nagbabalik ng JSON, isang object o isang array. Ang mga tugon ng error ay gumagamit ng karaniwang mga HTTP status code:

| Code | Kahulugan |
|------|---------|
| `200` | Matagumpay |
| `400` | Masamang kahilingan (mga error sa validation) |
| `401` | Hindi awtorisado (nawawala/hindi wastong token o hindi sapat na mga pahintulot) |
| `404` | Hindi natagpuan |
| `500` | Error ng server |

Ang mga error sa validation ay nagbabalik ng:

```json
{
  "errors": [
    { "msg": "enter a valid email address", "param": "email", "location": "body" }
  ]
}
```

## Paano Basahin ang mga Talahanayan ng Endpoint

Inaayos ng bawat pahina ng module ang mga endpoint ayon sa controller. Gumagamit ang mga talahanayan ng mga kolum na ito:

| Kolum | Paglalarawan |
|--------|-------------|
| **Method** | HTTP method (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`) |
| **Path** | Path ng ruta na kaugnay sa base path ng controller |
| **Auth** | **JWT** = nangangailangan ng bearer token sa `Authorization` header (login JWT, OAuth access token, o [API key](../api-keys.md)), **Public** = walang kinakailangang auth, **Internal** = server-to-server na ruta na binabantayan ng shared key sa halip na user token |
| **Permission** | Kinakailangang pahintulot (hal. `People.Edit`). Ang `—` ay nangangahulugang sinumang naka-authenticate na user |
| **Paglalarawan** | Ano ang ginagawa ng endpoint |

Karamihan sa mga resource ay sumusunod sa parehong apat na ruta: `GET /` (ilista lahat), `GET /:id` (kunin ayon sa ID), `POST /` (lumikha o mag-update, bilang batch), at `DELETE /:id` (burahin). Ang bawat ruta ay idineklara sa sarili nitong controller, kaya maaaring magkaiba ang pahintulot sa bawat resource; inilalista ng mga pahina ng module ang bawat ruta kasama ang pagsusuring ipinapatupad nito.

## Module ng Pag-uulat

Iba ang gumagana ng Reporting module kumpara sa ibang mga module. Sa halip na mga resource na nakabatay sa database, naglo-load ito ng mga kahulugan ng ulat mula sa mga JSON file na kasama ng API at pinapatakbo ang mga parameterized na SQL query ng mga ito.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/reporting/reports/:keyName` | JWT | — | I-load ang kahulugan ng ulat (display name, parameter, query, output) ayon sa key name. Mga letra, digit, `_` at `-` lang ang maaaring nasa `keyName` (kung hindi, `400`). `404` kapag walang ulat na may ganoong key |
| GET | `/reporting/reports/:keyName/run` | JWT | Set by the report | Patakbuhin ang ulat at ibalik ang `{ displayName, description, outputs, table }`, kung saan ang `table` ay ang mga hilera ng resulta. `401` kapag kulang ang pahintulot ng caller sa ulat, `404` kapag walang ulat na may ganoong key |
| GET | `/reporting/reports/groupAttendanceDownload/run` | JWT | Attendance.View | Patakbuhin ang group attendance download. Pareho ang hugis ng tugon, pero ang `table` ay may isang hilera bawat miyembro ng grupo o dumalong nag-check in sa grupo (`displayName`, `groupName`, `personId`, `groupId`) na may isang kolum na `present` / `absent` bawat sesyong may petsa (ang paulit-ulit na pangalan ng session ay may suffix na ` #2`) |

Ipinapasa ang mga parameter ng ulat bilang mga halaga ng query string (hal. `?startDate=2024-01-01&endDate=2024-12-31`); ang parameter na hindi isinama ay ipinapadala sa query bilang walang lamang string. Awtomatikong itinatakda ang parameter na `churchId` mula sa JWT token.

### Available na Mga Ulat

| Key name | Ulat | Permission | Mga query parameter |
|----------|--------|------------|------------------|
| `activeChurches` | Active Churches | Server.Admin | `startDate`, `appName` |
| `anniversaries` | Anniversaries by Month | People.View | `month`, `groupId` |
| `attendanceTrend` | Attendance Trend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId`, `groupIds`, `startDate`, `endDate` |
| `birthdays` | Birthdays by Month | People.View | `month`, `groupId` |
| `dailyGroupAttendance` | Group Attendance by Day | Attendance.View | `campusId`, `serviceId`, `serviceTime`, `groupId` |
| `donationDashboardWeekly` | Giving Dashboard, Weekly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardMonthly` | Giving Dashboard, Monthly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationDashboardQuarterly` | Giving Dashboard, Quarterly | Donations.ViewSummary | `startDate`, `endDate`, `fundId` |
| `donationSummary` | Donation Summary | Donations.ViewSummary | `startDate`, `endDate` |
| `groupAttendance` | Group Attendance | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `peopleIds` |
| `groupAttendanceDownload` | Group Attendance Download | Attendance.View | `campusId`, `serviceId`, `startDate`, `endDate`, `groupIds`, `peopleIds` |
| `headcountTrend` | Headcount Trend | Attendance.View | `campusId`, `serviceId`, `serviceTimeId`, `groupId` |
| `lapsedGivers` | Lapsed Givers | Donations.View | `prevStart`, `prevEnd`, `currStart`, `currEnd` |
| `scorecard` | Scorecard | Server.Admin | — |
| `usageTrends` | Usage Trends (hindi na ginagamit ng B1 Admin) | Server.Admin | — |

## Mga Platform Endpoint

Nasa labas ng mga prefix ng module ang mga ruta na ito. Nag-uulat ang mga ito tungkol sa mismong serbisyo at sumusuporta sa MCP server.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | Public | — | Descriptor ng serbisyo: `{ name, version, description, modules }` |
| GET | `/modules` | Public | — | Listahan ng module: `{ modules: [{ name, prefix, status }], total, timestamp }` |
| GET | `/health` | Public | — | Liveness check: `{ status, timestamp, environment, node, modules }` |
| GET | `/health/environment` | Public | — | `{ environment, stage, timestamp }` |
| GET | `/health/database-connections` | Public | — | Nag-uulat kung naka-load ang database configuration ng bawat module: `{ status, timestamp, environment, summary: { total, loaded, missing }, modules: { loaded, missing }, connections }`. Ang `status` ay `healthy` na may 200, o `degraded` na may 503 kapag may module na kulang sa configuration |
| POST | `/mcp` | JWT | Caller's own permissions and scopes | [MCP server](../mcp.md) endpoint (JSON na tugon, walang session state). Maaaring JWT o `cak_` API key ang bearer token. Kapag walang wastong token, nagbabalik ito ng 401 na may `WWW-Authenticate` header na tumuturo sa protected-resource metadata sa ibaba |
| GET | `/.well-known/oauth-protected-resource` | Public | — | OAuth protected-resource metadata para sa MCP server: `{ resource, authorization_servers, scopes_supported, bearer_methods_supported, resource_name }` |
| GET | `/.well-known/oauth-protected-resource/mcp` | Public | — | Kaparehong dokumento sa itaas, sa URL na may suffix ng path na unang sinusubukan ng mga MCP client |
| GET | `/.well-known/oauth-authorization-server` | Public | — | OAuth authorization-server metadata: issuer, mga endpoint ng authorization, token at registration, mga sinusuportahang scope, grant type, at PKCE method. Tingnan ang [OAuth discovery](../mcp.md#oauth-discovery) |
| GET | `/favicon.ico` | Public | — | Ang icon ng ChurchApps, naka-cache nang isang araw. Ipinapakita ng mga screen ng MCP connector ang favicon ng host sa tabi ng mga tool nito |

## Index ng Module

| Module | Base Path | Paglalarawan |
|--------|-----------|-------------|
| [Authentication](./authentication.md) | `/membership/users`, `/membership/oauth`, `/membership/apiKeys` | Login, sign-in code, single sign-on, two-factor sign-in, OAuth, API key, permissions |
| [Membership](./membership.md) | `/membership/*` | Mga tao, sambahayan, grupo, listahan, custom field, tungkulin, form, setting, domain, webhook, audit log |
| [Attendance](./attendance.md) | `/attendance/*` | Mga serbisyo, service time, sesyon, pagbisita, check-in at checkout, headcount, label template |
| [Content](./content.md) | `/content/*` | Mga pahina, sermon, event, registration, room at resource booking, file, gallery, storage, Bibliya, streaming |
| [Giving](./giving.md) | `/giving/*` | Mga donasyon, fund, campaign at pledge, payment gateway, subscription |
| [Messaging](./messaging.md) | `/messaging/*` | Mga pag-uusap, abiso, paalala, web push, texting, email template, device |
| [Doing](./doing.md) | `/doing/*` | Mga plano, takdang-aralin, gawain, workflow, signage screen |
| [Commons](./commons.md) | `/commons/*` | WorshipCommons na mga kanta at asset, mga submission, ulat, moderasyon |
| [Lessons API](./lessons.md) | Hiwalay na serbisyo | Mga program, pag-aaral, aralin, venue feed, playlist, classroom, iskedyul |

Nakalista sa pahinang ito, sa itaas, ang mga ruta ng Reporting at platform.

---
title: "Mga Endpoint ng Attendance"
description: "Sanggunian para sa attendance API sa B1 Admin at B1 Checkin: mga serbisyo, oras ng serbisyo, session, visit, check-in at checkout, headcount, at label template."
---

# Mga Endpoint ng Attendance

<div class="article-intro">

Pinamamahalaan ng Attendance module ang mga serbisyo, oras ng serbisyo, mga sesyon ng attendance, mga visit, at mga visit session, kasama ang mga headcount at mga label template ng check-in. Nagbibigay ito ng imprastraktura para subaybayan kung sino ang dumalo sa aling serbisyo o pulong ng grupo, sumusuporta sa mga daloy ng check-in at checkout (kasama ang pagte-text sa mga nasa hustong gulang sa sambahayan ng taong na-check in), at nag-aalok ng pag-uulat ng trend at buod ng attendance. Nasa Membership module na ngayon ang pamamahala ng mga campus; read-only ang mga campus route dito.

</div>

**Base path:** `/attendance`

## Mga Campus

Base path: `/attendance/campuses`

Deprecated at read-only. Ang mga campus ay pinamamahalaan na ngayon sa Membership module: gumawa, mag-update, at magburá sa pamamagitan ng `/membership/campuses` (Settings.Edit), na nakadokumento sa pahina ng [Membership Endpoints](./membership.md). Ang dalawang route sa ibaba ay bumabasa sa sarili nang frozen na kopya ng listahan ng campus ng attendance module, na nakatakdang alisin, kaya dapat ding basahin ng mga bagong integration ang mga campus mula sa `/membership/campuses`. Wala na ang `POST /attendance/campuses` at `DELETE /attendance/campuses/:id`.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng campus ng simbahan |
| GET | `/:id` | JWT | — | Kunin ang isang campus ayon sa ID |

## Mga Serbisyo

Base path: `/attendance/services`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng serbisyo (kasama ang impormasyon ng campus) |
| GET | `/:id` | JWT | — | Kunin ang isang serbisyo ayon sa ID |
| GET | `/search?campusId=` | JWT | — | Hanapin ang mga serbisyo ayon sa campus ID |
| POST | `/` | JWT | Services.Edit | Gumawa o mag-update ng mga serbisyo |
| DELETE | `/:id` | JWT | Services.Edit | Burahin ang isang serbisyo |

### Halimbawa: Maghanap ng Serbisyo Ayon sa Campus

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

## Mga Oras ng Serbisyo {#service-times}

Base path: `/attendance/servicetimes`

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng oras ng serbisyo. I-filter gamit ang `?serviceId=`. Idagdag ang `?include=groups` para isama ang datos ng grupo. Ang bawat row ay may computed na `checkinOpen` na boolean (false lamang kapag ang oras ng serbisyo ay may check-in schedule at sarado ang window nito sa mismong oras na ito). Sinusukat ang window sa time zone ng campus ng serbisyo, pagkatapos ang time zone ng simbahan, pagkatapos ang unang campus na may time zone, at panghuli ang `America/New_York` |
| GET | `/:id` | JWT | — | Kunin ang isang oras ng serbisyo ayon sa ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Hanapin ang mga oras ng serbisyo ayon sa campus at serbisyo |
| GET | `/public/:churchId` | Public | — | Kunin ang puno ng campus → serbisyo → oras para sa isang simbahan. Ito ang nagpapagana sa `serviceTimes` element ng website builder |
| POST | `/` | JWT | Services.Edit | Gumawa o mag-update ng mga oras ng serbisyo. Opsyonal na mga field ng iskedyul: `dayOfWeek` (0 = Linggo … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (bago magsimula), `checkinCloseMinutes` (pagkatapos magtapos). Limitado lamang sa oras ang check-in kapag parehong nakatakda ang `dayOfWeek` at `startTime` |
| DELETE | `/:id` | JWT | Services.Edit | Burahin ang isang oras ng serbisyo |

## Mga Group Service Time

Base path: `/attendance/groupservicetimes`

Nag-uugnay ng mga grupo sa mga partikular na oras ng serbisyo.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng ugnayan ng grupo at oras ng serbisyo. I-filter gamit ang `?groupId=` para makuha ang mga ugnayan kasama ang mga pangalan ng serbisyo |
| GET | `/:id` | JWT | — | Kunin ang isang ugnayan ng grupo at oras ng serbisyo ayon sa ID |
| POST | `/` | JWT | Services.Edit | Gumawa o mag-update ng mga ugnayan ng grupo at oras ng serbisyo |
| DELETE | `/:id` | JWT | Services.Edit | Burahin ang isang ugnayan ng grupo at oras ng serbisyo |

## Mga Attendance Record

Base path: `/attendance/attendancerecords`

Nagbibigay ng read-only na pinagsamang tanaw ng datos ng attendance para sa pag-uulat at pagpapakita.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Iload ang mga attendance record ng isang tao. Kinakailangan ang `?personId=` |
| GET | `/my` | JWT | — | Self-scoped: ang sariling attendance record ng naka-sign in na miyembro sa nakalipas na 12 buwan, pinakabago muna. Nagbabalik ng `401` kung hindi naka-link ang user sa isang tao. Sinusuportahan ang seksyong **My Attendance** ng B1 Me page |
| GET | `/tree` | JWT | — | Iload ang buong attendance tree (mga campus, serbisyo, oras ng serbisyo, grupo) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Iload ang datos ng trend ng attendance na may opsyonal na mga filter |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Iload ang attendance ng grupo para sa isang serbisyo sa isang partikular na linggo |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Buod ng attendance bawat grupo sa mga session na petsa sa huling `weeks` linggo (default 13, minimum 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. Ang `averageAttendance` ay visit bawat session, bilugan sa isang decimal. Hindi kasama ang mga grupong walang session sa saklaw |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | Para sa bawat grupong nakatalaga sa oras ng serbisyo, ibalik ang `{ groupId, sessionId, attendanceCount }` para sa petsang iyon (ang `date` ay `YYYY-MM-DD`; null ang `sessionId` kapag walang sesyon ang grupo). Sinusuportahan ang dialog na **Who Still Needs Attendance** ng B1Admin |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Hanapin ang mga attendance record gamit ang mga filter (campus, serbisyo, oras ng serbisyo, grupo, saklaw ng petsa) |

### Halimbawa: Trend ng Attendance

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

## Mga Sesyon

Base path: `/attendance/sessions`

Maaaring gumawa at mag-update ng mga sesyon ang mga group leader para sa mga grupong pinamumunuan nila, at maaaring ilista ng mga miyembro at lider ng grupo ang mga sesyon ng grupong iyon, nang hindi kailangan ng attendance permission.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or group member | Ilista ang lahat ng sesyon. I-filter gamit ang `?groupId=` (kasama ang mga pangalan). Kapag walang Attendance.View, kailangang ipasa ng tumatawag ang `groupId` ng grupong kinabibilangan o pinamumunuan niya |
| GET | `/:id` | JWT | Attendance.View | Kunin ang isang sesyon ayon sa ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Gumawa o mag-update ng mga sesyon. Maaaring mag-save ng mga sesyon ang mga group leader para sa sarili nilang mga grupo |
| DELETE | `/:id` | JWT | Attendance.Edit | Burahin ang isang sesyon |

## Mga Visit

Base path: `/attendance/visits`

Pinamamahalaan ang mga indibidwal na visit record (isang taong dumalo sa partikular na petsa) at nagbibigay ng daloy ng check-in.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Ilista ang lahat ng visit. I-filter gamit ang `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Kunin ang isang visit ayon sa ID |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Iload ang datos ng check-in para sa mga tao sa isang serbisyo. Nagbabalik ng mga visit kasama ang mga visit session mula sa huling naitalang petsa |
| GET | `/active?peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Mga visit ngayong araw na hindi pa na-checkout, para sa comma-separated na listahan ng person ID. Bawat visit ay may kasamang `visitSessions`, bawat isa ay may `session` nito. `400` kapag walang laman ang `peopleIds` |
| GET | `/code/:code` | JWT | Attendance.View or Attendance.Checkin | Mga visit ngayong araw na hindi pa na-checkout at may security code na `code` (hindi sensitibo sa case), kasama ang `visitSessions` at ang kanilang `session`. Ginagamit sa checkout para mahanap ang lahat ng na-check in sa ilalim ng iisang code |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | Ang mga nasa hustong gulang sa sambahayan ng person ng visit (mga miyembro ng household na ang role ay hindi `Child`): `[{ personId, name, mobilePhone }]`. Nagbabalik ng `[]` kapag hindi nahanap ang visit |
| POST | `/` | JWT | Attendance.Edit | Gumawa o mag-update ng mga visit |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit or Attendance.Checkin | Isumite ang datos ng check-in. Gumagawa/nag-a-update ng mga visit at visit session, at nag-aalis ng mga lumang record. Nagbabalik ng `{ streaks, securityCode }`: minamapa ng `streaks` ang bawat person ID sa `peopleIds` sa bilang ng sunod-sunod na linggong dumalo, hanggang at kasama ang linggong ito, at ang `securityCode` ay ang 4-character na code para sa batch na ito (pinananatili ng muling check-in ang code na hawak na ng mga taong iyon ngayong araw kapag ipinadala ito ng request) |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | I-checkout ang mga visit. Body: `{ visitIds, checkedOutBy?, checkedOutById? }`. Itinatakda ang `checkoutTime` sa kasalukuyang oras sa bawat visit at itinatala kung sino ang kumuha sa kanila, naglalabas ng webhook na `attendance.checkout` para sa bawat visit, at ibinabalik ang mga na-update na visit. Ang walang lamang `visitIds` ay nagbabalik ng `[]` |
| DELETE | `/:id` | JWT | Attendance.Edit | Burahin ang isang visit |

### Halimbawa: Daloy ng Check-in

**Hakbang 1 -- Iload ang kasalukuyang datos ng check-in:**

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

**Hakbang 2 -- Isumite ang check-in:**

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

Kung ang tinutukoy na oras ng serbisyo ay may check-in schedule at sarado ang window nito (sinusukat gamit ang parehong pagkakasunod-sunod ng time zone na campus-muna gaya ng `checkinOpen`), walang nise-save at ang tugon ay `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Nagbabalik din ng 409 ang mga paglabag sa kapasidad at sa ratio ng boluntaryo (`error: "capacity"` o `"ratio"`). Ang mga sesyon na hawak na ng isang tao ngayong araw (muling ipinapadala sa bawat check-in) ay nilalaktawan ang pagsusuri ng window, kaya maaaring magdagdag ang isang sambahayan ng bukas na oras ng serbisyo kahit sarado na ang window ng naunang oras.

## Mga Visit Session

Base path: `/attendance/visitsessions`

Pinamamahalaan ang ugnayan ng mga visit at sesyon (aling partikular na sesyon ang dinaluhan ng isang tao sa isang visit). Nagbibigay din ng mabilisang endpoint sa pag-log at endpoint sa pag-download/pag-export.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | Ilista ang mga visit session. I-filter gamit ang `?sessionId=`. Maaaring tingnan ng mga group leader ang mga visit session ng sarili nilang mga grupo |
| GET | `/:id` | JWT | Attendance.View | Kunin ang isang visit session ayon sa ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | I-download ang attendance para sa isang sesyon (nagbabalik ng mga pangalan ng tao kasama ang status na present/absent) |
| POST | `/` | JWT | Attendance.Edit | Gumawa o mag-update ng mga visit session |
| POST | `/log` | JWT | Attendance.Edit or Group Leader | Mabilisang i-log ang attendance ng isang tao sa isang sesyon. Awtomatikong gumagawa ng visit kung kinakailangan. Maaaring mag-log ng attendance ang mga group leader para sa sarili nilang mga grupo |
| DELETE | `/:id` | JWT | Attendance.Edit | Burahin ang isang visit session ayon sa ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit or Group Leader | Alisin ang isang tao sa isang sesyon. Binubura ang visit session at ang magulang na visit kung wala nang natitirang sesyon. Maaaring mag-alis ng attendance ang mga group leader para sa sarili nilang mga grupo |

### Halimbawa: Mabilisang Pag-log ng Attendance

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

### Halimbawa: Mag-download ng Attendance ng Sesyon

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

Base path: `/attendance/checkin`

Mga support route para sa mga check-in station: ang mga setting ng simbahan na kailangan ng kiosk, at mga text message sa mga nasa hustong gulang ng mga taong na-check in. Ipinapadala ang mga text sa pamamagitan ng texting provider ng simbahan sa mobile phone ng bawat nasa hustong gulang sa sambahayan ng tao (mga miyembro ng household na ang role ay hindi `Child`). Nilalaktawan ang mga nasa hustong gulang na walang mobile phone o nag-opt out sa mga text, tina-text nang isang beses ang numerong ibinahagi ng ilang nasa hustong gulang, at hanggang 500 numero lamang ang maaabot ng isang request. Ang bawat pagpapadala ay sine-save bilang sent text na may delivery log bawat tatanggap. Tingnan ang [Check-Ins](../../architecture/check-ins.md) para sa kung paano nagkakasama ang check-in.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | Ang mga setting ng simbahan na kailangan ng kiosk: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` ay `null` at `checkinAnnouncement` ay `""` kapag walang nakatakda |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | I-text ang mga nasa hustong gulang sa sambahayan ng isang taong na-check in. Body: `{ visitId, message }` (`message` hanggang 480 karakter). Nagbabalik ng `{ sent, failed, skippedOptedOut, skippedNoPhone }`. `400` kapag kulang ang field, masyadong mahaba ang mensahe, o walang texting provider ang simbahan; `404` kapag hindi nahanap ang visit |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | I-text ang mga nasa hustong gulang sa sambahayan ng lahat ng nakacheck-in pa rin sa isang serbisyo (mga visit ngayong araw para sa `serviceId` na walang checkout time). Body: `{ serviceId, message }` (`message` hanggang 480 karakter). Nagbabalik ng `{ sent, failed, skippedOptedOut, skippedNoPhone }`, na may `sent: 0` kapag walang nakacheck-in. Limitado sa 10 broadcast bawat simbahan kada oras (`429`); `400` para sa parehong dahilan ng `/page` |

## Mga Headcount

Base path: `/attendance/headcounts`

Manu-manong inilagay na headcount: bilang ng tao para sa serbisyo, oras ng serbisyo, o grupo sa isang petsa.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Ilista ang mga headcount, pinakabagong petsa muna. I-filter gamit ang `?serviceTimeId=` o `?groupId=`. Ang hindi naka-filter na listahan ay may kasama ring `serviceName` at `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Kunin ang isang headcount ayon sa ID |
| POST | `/` | JWT | Attendance.Edit | Gumawa o mag-update ng mga headcount (batch). Kailangan ng bawat item ang `headcountDate`, isang buong numerong `value` na zero o higit pa, at kahit isa sa `serviceId`, `serviceTimeId`, o `groupId` (opsyonal ang `campusId`); kung wala, `400`. Ang mga bagong row ay nagtatala ng tumatawag bilang `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Burahin ang isang headcount |

## Mga Label Template

Base path: `/attendance/labeltemplates`

Mga nadidisenyong layout ng label ng check-in. Bawat template ay may `name`, `labelType`, `width`, `height`, `content`, at flag na `isDefault`; may hanggang isang default bawat `labelType` ang simbahan.

| Method | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Ilista ang mga label template ng simbahan, ayos ayon sa pangalan |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Kunin ang isang label template ayon sa ID |
| POST | `/` | JWT | Attendance.Edit | Gumawa o mag-update ng mga label template (batch). Kapag nagse-save ng template na may `isDefault`, inaalis ang `isDefault` sa iba pang template ng simbahan na may parehong `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Burahin ang isang label template |

## Mga Kaugnay na Pahina

- [Check-Ins](../../architecture/check-ins.md) — Paano gumagana ang check-in sa kiosk, member, at admin app
- [Membership Endpoints](./membership.md) — Mga tao, grupo, tungkulin, at pamamahala ng simbahan
- [Authentication & Permissions](./authentication.md) — Daloy ng pag-login, JWT, modelo ng pahintulot
- [Module Structure](../module-structure.md) — Mga pattern ng organisasyon ng code

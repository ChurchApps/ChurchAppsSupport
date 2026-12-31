---
title: "Oppmøte-endepunkter"
description: "Referanse for oppmøte-API-et i B1 Admin og B1 Checkin: tjenester, tjenestetider, økter, besøk, innsjekking og utsjekking, oppmøtetall og etikettmaler."
---

# Oppmøte-endepunkter

<div class="article-intro">

Oppmøte-modulen administrerer tjenester, tjenestetider, oppmøteøkter, besøk og besøksøkter, sammen med oppmøtetall og etikettmaler for innsjekking. Den gir infrastrukturen for å spore hvem som deltok på hvilken tjeneste eller gruppemøte, støtter innsjekkings- og utsjekkingsarbeidsflyter (inkludert å sende tekstmelding til de voksne i husstanden til en innsjekket person), og tilbyr rapportering av oppmøtetrender og oppsummeringer. Campuser administreres nå i Medlemskap-modulen; campusrutene her er skrivebeskyttet.

</div>

**Basissti:** `/attendance`

## Campuser

Basissti: `/attendance/campuses`

Utgått og skrivebeskyttet. Campuser administreres nå i Medlemskap-modulen: opprett, oppdater og slett dem via `/membership/campuses` (Settings.Edit), dokumentert på [Medlemskap-endepunkter](./membership.md)-siden. De to rutene nedenfor leser oppmøtemodulens egen frosne kopi av campuslisten, som skal fjernes, så nye integrasjoner bør lese campuser fra `/membership/campuses` også. `POST /attendance/campuses` og `DELETE /attendance/campuses/:id` finnes ikke lenger.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle campuser for kirken |
| GET | `/:id` | JWT | — | Hent en campus etter ID |

## Tjenester

Basissti: `/attendance/services`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle tjenester (inkluderer campusinformasjon) |
| GET | `/:id` | JWT | — | Hent en tjeneste etter ID |
| GET | `/search?campusId=` | JWT | — | Søk etter tjenester etter campus-ID |
| POST | `/` | JWT | Services.Edit | Opprett eller oppdater tjenester |
| DELETE | `/:id` | JWT | Services.Edit | Slett en tjeneste |

### Eksempel: Søk etter tjenester etter campus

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

## Tjenestetider {#service-times}

Basissti: `/attendance/servicetimes`

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle tjenestetider. Filtrer med `?serviceId=`. Legg til `?include=groups` for å legge til gruppedata. Hver rad inkluderer en beregnet `checkinOpen`-boolsk verdi (false bare når tjenestetiden har en innsjekkingsplan der tidsvinduet er stengt akkurat nå). Vinduet måles i tidssonen til tjenestens campus, deretter kirkens tidssone, deretter første campus som har en, deretter `America/New_York` |
| GET | `/:id` | JWT | — | Hent en tjenestetid etter ID |
| GET | `/search?campusId=&serviceId=` | JWT | — | Søk etter tjenestetider etter campus og tjeneste |
| GET | `/public/:churchId` | Public | — | Hent campus → tjeneste → tid-treet for en kirke. Driver `serviceTimes`-elementet i nettsidebyggeren |
| POST | `/` | JWT | Services.Edit | Opprett eller oppdater tjenestetider. Valgfrie planleggingsfelt: `dayOfWeek` (0 = søndag … 6), `startTime` / `endTime` (`HH:mm`), `checkinOpenMinutes` (før start), `checkinCloseMinutes` (etter slutt). Innsjekking er bare tidsstyrt når både `dayOfWeek` og `startTime` er satt |
| DELETE | `/:id` | JWT | Services.Edit | Slett en tjenestetid |

## Gruppetjenestetider

Basissti: `/attendance/groupservicetimes`

Kobler grupper til spesifikke tjenestetider.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | List alle gruppe-tjenestetid-koblinger. Filtrer med `?groupId=` for å hente koblinger med tjenestenavn |
| GET | `/:id` | JWT | — | Hent en gruppe-tjenestetid-kobling etter ID |
| POST | `/` | JWT | Services.Edit | Opprett eller oppdater gruppe-tjenestetid-koblinger |
| DELETE | `/:id` | JWT | Services.Edit | Slett en gruppe-tjenestetid-kobling |

## Oppmøteposter

Basissti: `/attendance/attendancerecords`

Tilbyr skrivebeskyttede aggregerte visninger av oppmøtedata for rapportering og visning.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Last inn oppmøteposter for en person. Krever `?personId=` |
| GET | `/my` | JWT | — | Selvbetjent: den innloggede medlemmens egne oppmøteposter fra de siste 12 månedene, nyeste først. Returnerer `401` hvis brukeren ikke er koblet til en person. Driver **Mitt oppmøte**-seksjonen på B1 Me-siden |
| GET | `/tree` | JWT | — | Last inn hele oppmøtetreet (campuser, tjenester, tjenestetider, grupper) |
| GET | `/trend?campusId=&serviceId=&serviceTimeId=&groupId=` | JWT | Attendance.View Summary | Last inn oppmøtetrenddata med valgfrie filtre |
| GET | `/groups?serviceId=&week=` | JWT | Attendance.View | Last inn gruppeoppmøte for en tjeneste i en gitt uke |
| GET | `/groupsummary?weeks=` | JWT | Attendance.View Summary | Oppsummering av oppmøte per gruppe for økter datert i de siste `weeks` ukene (standard 13, minimum 1): `[{ groupId, sessionCount, totalVisits, averageAttendance, lastSessionDate }]`. `averageAttendance` er besøk per økt, avrundet til én desimal. Grupper uten økt i perioden utelates |
| GET | `/sessionStatus?serviceTimeId=&date=` | JWT | Attendance.View | For hver gruppe tildelt tjenestetiden, returner `{ groupId, sessionId, attendanceCount }` for den datoen (`date` er `YYYY-MM-DD`; `sessionId` er null når gruppen ikke har en økt). Driver B1Admin sin **Hvem mangler fortsatt oppmøte**-dialog |
| GET | `/engagement?start=&end=` | JWT | Attendance.View og People.View | Engasjementsoppsummering for et datointervall (`start`/`end` er `YYYY-MM-DD`, begge inkludert), sammenlignet med en like lang periode rett før. Returnerer `{ dates, people, groups, ministries, hasServing, households: { first, returned }, weeks }`. Frivilligdata (`ministries`, og hver persons `volunteer`-flagg) fylles bare ut når den som kaller også har Plans.Edit; ellers er `hasServing` `false` og `volunteer` `null`. En manglende eller ugyldig dato, eller et intervall utenfor 1–366 dager, gir `400`; manglende tillatelser gir `403`. Støtter B1Admins fane **Engagement** |
| GET | `/search?campusId=&serviceId=&serviceTimeId=&groupId=&startDate=&endDate=` | JWT | Attendance.View | Søk i oppmøteposter med filtre (campus, tjeneste, tjenestetid, gruppe, datoområde) |

### Eksempel: Oppmøtetrend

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

## Økter

Basissti: `/attendance/sessions`

Gruppeledere kan opprette og oppdatere økter for gruppene de leder, og en gruppes medlemmer og ledere kan liste opp gruppens økter, uten å ha en oppmøtetillatelse.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View eller gruppemedlem | List alle økter. Filtrer med `?groupId=` (inkluderer navn), eller med `?serviceTimeId=&date=` for ett gudstjenestetidspunkt én dag (`date` er `YYYY-MM-DD`, ellers `400`; ignoreres når `groupId` sendes). Uten Attendance.View må den som kaller oppgi `groupId` for en gruppe de er medlem av eller leder |
| GET | `/:id` | JWT | Attendance.View | Hent en økt etter ID |
| POST | `/` | JWT | Attendance.Edit or Group Leader | Opprett eller oppdater økter. Gruppeledere kan lagre økter for sine egne grupper |
| DELETE | `/:id` | JWT | Attendance.Edit | Slett en økt |

## Besøk

Basissti: `/attendance/visits`

Administrerer individuelle besøksposter (en person som deltar på en bestemt dato) og tilbyr innsjekkingsarbeidsflyten.

En B1Checkin-nettbrett registrert som administrert stasjon autentiserer med en `b1s_`-stasjonsnøkkel i stedet for en bruker-JWT (se [Administrerte innsjekkingsstasjoner](../../architecture/check-ins.md#managed-check-in-stations)). En stasjonsnøkkel godtas bare på kioskrutene som modusen tillater: `GET /checkin`, `/active`, `/code/:code` og `/availability`, og `POST /checkin` og `/checkout`. `/station`, `/move`, `/correct`, og rutene `/attendance/checkin/page` og `/broadcast` avviser den alltid.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | List alle besøk. Filtrer med `?personId=` |
| GET | `/:id` | JWT | Attendance.View | Hent et besøk etter ID. `404` når det ikke finnes |
| GET | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.View or Attendance.Checkin | Last inn innsjekkingsdata for personer på en tjeneste. Returnerer besøk med besøksøkter fra siste loggførte dato |
| GET | `/active?peopleIds=` | JWT | Attendance.View eller Attendance.Checkin | Gjeldende besøk (se [nedenfor](#current-visits)) som ikke er sjekket ut, for en kommaseparert liste med person-ID-er. Hvert besøk inkluderer `visitSessions`, hver med sin `session`. `400` når `peopleIds` er tom |
| GET | `/code/:code` | JWT | Attendance.View eller Attendance.Checkin | Gjeldende besøk (se [nedenfor](#current-visits)) som ikke er sjekket ut og har sikkerhetskoden `code` (uavhengig av store og små bokstaver), med `visitSessions` og deres `session`. Brukes ved utsjekking for å finne alle som er sjekket inn under én kode |
| GET | `/:id/guardians` | JWT | Attendance.Checkin or Attendance.Edit | De voksne i husstanden til besøkets person (husstandsmedlemmer hvis rolle ikke er `Child`): `[{ personId, name, mobilePhone }]`. Returnerer `[]` når besøket ikke finnes |
| POST | `/` | JWT | Attendance.Edit | Opprett eller oppdater besøk |
| POST | `/checkin?serviceId=&peopleIds=` | JWT | Attendance.Edit eller Attendance.Checkin | Send inn innsjekkingsdata. Oppdaterer husstandens besøk for dagen på stedet, legger til, endrer og fjerner besøksøkter slik at de samsvarer med det som ble sendt. Besøk som allerede er sjekket ut, berøres aldri. `attendance.recorded` sendes bare for ny deltakelse. Returnerer `{ streaks, securityCode }`: `streaks` kobler hver person-ID i `peopleIds` til antall sammenhengende uker vedkommende har deltatt, t.o.m. denne uken, og `securityCode` er den 4-tegns koden for denne batchen (en ny innsjekking beholder koden disse personene allerede har i dag, når forespørselen sender den tilbake) |
| GET | `/availability?serviceId=` | JWT eller stasjonsnøkkel | Attendance.Checkin eller Attendance.Edit | Rommenes status for hver gruppe planlagt til gudstjenestens tider: `[{ id, closed, full }]`. `full` er sann når gruppen har en kapasitet og dagens aktive innsjekkinger på tvers av alle gudstjenester når den. Romvelgeren på kiosken henter den hvert 30. sekund. `400` uten `serviceId` |
| GET | `/station?serviceId=&date=` | JWT | Attendance.View eller Attendance.Edit | Live-tilsynsdata for én gudstjeneste på én dag (`date` er `YYYY-MM-DD`, standard i dag): `{ rooms, times, visits, date, today }`. Hvert rom er `{ id, name, times, closed, capacity, total, volunteers, minVolunteers, volunteerRatio }`, der `total` og `volunteers` teller dagens aktive innsjekkinger i gruppen på tvers av alle gudstjenester. `visits` inneholder hvert besøk for gudstjenesten den dagen, utsjekket eller ikke, nyeste først, med `id, personId, checkinTime, checkoutTime, checkedOutBy, checkinType` og deres `visitSessions`; sikkerhetskoder tas aldri med. Støtter B1Admins **Live Check-in**. `400` uten `serviceId` eller med en feilformet dato |
| POST | `/correct` | JWT | Attendance.Edit | Endre innsjekkingstypen for et aktivt besøk fra i dag. Body: `{ visitId, personId, from, to }`, der `from` og `to` er ulike verdier av `member`, `guest` eller `volunteer` (et besøk uten type regnes som `member`). Returnerer `{ corrected: true }`. `409` når besøket ikke lenger er aktivt, eller typen ikke er `from` |
| POST | `/move` | JWT | Attendance.Edit | Flytt et aktivt besøks økt til en annen gruppe på samme gudstjenestetid. Body: `{ personId, visitId, linkId, sessionId, groupId }` (`linkId` er visitSession-id-en). Kjører kapasitets- og forholdstallskontrollen bare for målet (advarsler om forholdstall i varselmodus blir ikke bekreftet, så de avviser flyttingen), og peker deretter visitSession-en om til målgruppens økt for i dag, og oppretter den om nødvendig. Besøket og dets sikkerhetskode endres ikke. Returnerer `{ moved: true }`. `400` når målgruppen ikke er planlagt til gudstjenestetiden; `409` når besøket er borte, personen allerede er i gruppen, eller kontrollen avviser |
| POST | `/checkout` | JWT | Attendance.Edit or Attendance.Checkin | Sjekk ut besøk. Body: `{ visitIds, checkedOutBy?, checkedOutById? }`. Setter `checkoutTime` til nå på hvert besøk og lagrer hvem som hentet dem (en `checkedOutBy` som starter med `OVERRIDE: ` kuttes til de første 210 tegnene og får tillegget ` [station <apiKeyId>]` eller ` [staff <userId>]`), sender et `attendance.checkout`-webhook per besøk, og returnerer de oppdaterte besøkene. En tom `visitIds` returnerer `[]`. `409` med `{ error, notAuthorized: true }` når `checkedOutBy` eller `checkedOutById` samsvarer med noen husstanden har merket som ikke autorisert for henting, og `checkedOutBy` ikke starter med `OVERRIDE: `; ingen blir sjekket ut |
| DELETE | `/:id` | JWT | Attendance.Edit | Slett et besøk |

### Eksempel: Innsjekkingsflyt

**Steg 1 -- Last inn eksisterende innsjekkingsdata:**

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

**Steg 2 -- Send inn innsjekking:**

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

Hvis en målrettet tjenestetid har en innsjekkingsplan og tidsvinduet er stengt (målt i samme campus-først tidssonerekkefølge som `checkinOpen`), lagres ingenting og svaret er `409 { "error": "notOpen", "groups": [{ "groupId", "groupName", "reason": "notOpen" }] }`. Kapasitets- og frivillig-forholdsbrudd returnerer også 409 (`error: "capacity"` eller `"ratio"`). Økter en person allerede har i dag (sendt på nytt med hver innsjekking) hopper over vindussjekken, slik at en husstand kan legge til en åpen tjenestetid etter at vinduet til en tidligere har lukket seg.

### Hvilke besøk som regnes som gjeldende {#current-visits}

«I dag» i innsjekkingsrutene er kalenderdatoen der gudstjenesten holdes (campusets tidssone, deretter kirkens), ikke serverens dato. Et besøk som fortsatt er åpent, regnes også som gjeldende i 12 timer etter innsjekking, slik at barn kan hentes fra et arrangement som går over midnatt.

## Besøksøkter

Basissti: `/attendance/visitsessions`

Administrerer forbindelsen mellom besøk og økter (hvilken spesifikk økt en person deltok på under et besøk). Tilbyr også et hurtiglogg-endepunkt og et nedlastings-/eksportendepunkt.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Group Leader | List besøksøkter. Filtrer med `?sessionId=`. Gruppeledere kan se besøksøkter for sine egne grupper |
| GET | `/:id` | JWT | Attendance.View | Hent en besøksøkt etter ID |
| GET | `/download/:sessionId` | JWT | Attendance.View | Last ned oppmøte for en økt (returnerer personnavn med status tilstede/fraværende) |
| POST | `/` | JWT | Attendance.Edit | Opprett eller oppdater besøksøkter |
| POST | `/log` | JWT | Attendance.Edit eller Group Leader | Hurtiglogg en persons oppmøte til en økt. Legger ikke til noe når personen allerede har en post for økten på noen av besøkene den dagen; ellers oppretter den besøk ved behov. Gruppeledere kan logge oppmøte for sine egne grupper |
| DELETE | `/:id` | JWT | Attendance.Edit | Slett en besøksøkt etter ID |
| DELETE | `/?personId=&sessionId=` | JWT | Attendance.Edit eller Group Leader | Fjern en person fra en økt. Sletter alle besøksøkter personen har for den økten (duplikater inkludert) og alle besøk som står igjen uten økter. Gruppeledere kan fjerne oppmøte for sine egne grupper |

### Eksempel: Hurtiglogg oppmøte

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

### Eksempel: Last ned oppmøte for økt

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

## Innsjekking

Basissti: `/attendance/checkin`

Støtteruter for innsjekking: kirkeinnstillingene en kiosk trenger, og tekstmeldinger til de voksne i innsjekkede personers husstander. Tekstmeldinger kalles fra B1Admins **Live Check-in** (personsøk til forelder, nødkunngjøring); B1Checkin-kiosken sender ikke lenger tekstmeldinger, og stasjonsnøkler kan bare kalle `GET /settings`. Tekstmeldinger sendes via menighetens leverandør for tekstmeldinger til mobilnummeret til hver voksen i personens husstand (husstandsmedlemmer hvis rolle ikke er `Child`). Voksne uten mobilnummer, eller som har meldt seg av tekstmeldinger, hoppes over; et nummer som deles av flere voksne, får én melding, og én forespørsel når høyst 500 numre. Hver utsending lagres som en sendt tekstmelding med leveringslogg per mottaker. Se [Innsjekkinger](../../architecture/check-ins.md) for hvordan innsjekking henger sammen.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/settings` | JWT | Attendance.Checkin or Attendance.View | Kirkeinnstillingene en kiosk trenger: `{ gradePromotionDate, checkinAnnouncement }`. `gradePromotionDate` er `null` og `checkinAnnouncement` er `""` når de ikke er satt |
| POST | `/page` | JWT | Attendance.Checkin or Attendance.Edit | Send tekstmelding til husstandens voksne for én innsjekket person. Body: `{ visitId, message }` (`message` opptil 480 tegn). Returnerer `{ sent, failed, skippedOptedOut, skippedNoPhone }`. `400` når et felt mangler, meldingen er for lang, eller menigheten ikke har en leverandør for tekstmeldinger; `404` når besøket ikke finnes |
| POST | `/broadcast` | JWT | Attendance.Checkin or Attendance.Edit | Send tekstmelding til husstandens voksne for alle som fortsatt er innsjekket til en tjeneste (dagens besøk for `serviceId` uten utsjekkingstidspunkt). Body: `{ serviceId, message }` (`message` opptil 480 tegn). Returnerer `{ sent, failed, skippedOptedOut, skippedNoPhone }`, med `sent: 0` når ingen er innsjekket. Begrenset til 10 kringkastinger per menighet per time (`429`); `400` av samme grunner som `/page` |

## Oppmøtetall

Basissti: `/attendance/headcounts`

Manuelt registrerte oppmøtetall: et antall personer for en tjeneste, tjenestetid eller gruppe på en dato.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View | Liste oppmøtetall, nyeste dato først. Filtrer med `?serviceTimeId=` eller `?groupId=`. Den ufiltrerte listen inkluderer også `serviceName` og `serviceTimeName` |
| GET | `/:id` | JWT | Attendance.View | Hent et oppmøtetall etter ID |
| POST | `/` | JWT | Attendance.Edit | Opprett eller oppdater oppmøtetall (batch). Hvert element trenger `headcountDate`, en `value` som er et heltall på null eller mer, og minst én av `serviceId`, `serviceTimeId` eller `groupId` (`campusId` er valgfri); ellers `400`. Nye rader registrerer den som kaller som `enteredBy` |
| DELETE | `/:id` | JWT | Attendance.Edit | Slett et oppmøtetall |

## Etikettmaler

Basissti: `/attendance/labeltemplates`

Designbare etikettoppsett for innsjekking. Hver mal har et `name`, `labelType`, `width`, `height`, `content` og et flagg `isDefault`; en menighet har høyst én standard per `labelType`.

| Metode | Sti | Autentisering | Tillatelse | Beskrivelse |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Attendance.View or Attendance.Checkin | Liste menighetens etikettmaler, sortert etter navn |
| GET | `/:id` | JWT | Attendance.View or Attendance.Checkin | Hent en etikettmal etter ID |
| POST | `/` | JWT | Attendance.Edit | Opprett eller oppdater etikettmaler (batch). Når en mal lagres med `isDefault` satt, fjernes `isDefault` fra menighetens andre maler med samme `labelType` |
| DELETE | `/:id` | JWT | Attendance.Edit | Slett en etikettmal |

## Relaterte sider

- [Innsjekkinger](../../architecture/check-ins.md) — Hvordan innsjekking fungerer på tvers av kiosk-, medlems- og admin-appene
- [Medlemskap-endepunkter](./membership.md) — Personer, grupper, roller og kirkeadministrasjon
- [Autentisering og tillatelser](./authentication.md) — Innloggingsflyt, JWT, tillatelsesmodell
- [Modulstruktur](../module-structure.md) — Kodeorganiseringsmønstre

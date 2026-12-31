---
title: "Mga Doing Endpoint"
description: "Sanggunian ng endpoint ng Doing API para sa service plan, takda ng boluntaryo, task, workflow, at signage screen, kasama ang path, auth, at permission."
---

# Doing Endpoints

<div class="article-intro">

Pinamamahalaan ng Doing module ang pagpaplano ng serbisyo, pag-iskedyul ng boluntaryo, mga task, workflow, at mga signage screen. Nagbibigay ito ng mga kasangkapan para gumawa ng service plan na may oras at posisyon, magtakda ng mga boluntaryo, mamahala ng blockout date at mga kagustuhan sa pag-iskedyul, bumuo ng mga item ng service order, at kumonekta sa mga panlabas na content provider. Gumagalaw ang mga card sa mga workflow sa pamamagitan ng mga nakaayos na hakbang, na may mga trigger, kondisyon, at aksyon ng hakbang na awtomatikong nagpapatuloy ng follow-up. Ang mga screen endpoint ay nag-iiskedyul ng mga playlist, plan type, at provider folder sa mga grupo ng signage screen.

</div>

**Batayang path:** `/doing`

Sa column na Permission, nangangahulugan ang **Ministry edit** na may Plans.Edit ang tumatawag o siya ay leader ng ministry (ang grupong kinabibilangan ng plan o plan type, may tag na `ministry`), at nangangahulugan ang **Plan edit** na ganoon ding pagsusuri laban sa ministry na nagmamay-ari ng plan. Ang tumatawag na hindi pumasa sa nakalistang pagsusuri ay makakakuha ng 401.

## Plans

Batayang path: `/doing/plans`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng plan ng simbahan |
| GET | `/:id` | JWT | — | Kunin ang plan ayon sa ID |
| GET | `/ids?ids=` | JWT | — | Kunin ang maraming plan ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/types/:planTypeId` | JWT | — | Kunin ang mga plan ayon sa plan type |
| GET | `/overview?startDate=&endDate=&ministryId=&planTypeId=` | JWT | — | Serving overview para sa mga plan na may `serviceDate` sa saklaw, opsyonal na nililimitahan sa isang ministry o plan type. Isang row bawat posisyon at bawat boluntaryong nakatakda: `{ serviceDate, ministryId, planId, planName, positionId, categoryName, positionName, groupId, needed, assignmentId, personId, status }`, nakaayos ayon sa category, posisyon, at pagkatapos ang petsa. Kasama lamang ang Accepted at Unconfirmed na takda; ang posisyong walang takda ay nagbabalik pa rin ng isang row na walang laman ang mga field ng takda. Kailangan ang `startDate` at `endDate` |
| GET | `/textRange?startDate=&endDate=&ministryId=&planTypeId=` | JWT | Texting.Send + Ministry edit | I-preview ang serving overview na ipapadala ng **Text Volunteers**: `{ totalMembers, eligibleCount, optedOutCount, noPhoneCount, capped }` para sa mga boluntaryong nakatakda sa saklaw (isa bawat tao; nilalaktawan ang mga nag-opt out at walang numero; dinededuplicate ang mga shared na numero; nililimitahan sa 200) |
| GET | `/presenter` | JWT | — | Kunin ang mga plan para sa susunod na 7 araw (presenter view) |
| GET | `/confirmationWorkflows?ministryId=` | JWT | Ministry edit | Mga aktibong serving assignment confirmation workflow (`workflowType = "assignmentConfirmation"`) na maaaring piliin ng isang plan: `[{ id, name }]` |
| GET | `/public/current/:planTypeId` | Public | — | Kunin ang kasalukuyang plan para sa isang plan type |
| GET | `/public/signup/:churchId` | Public | — | Mga plan na bukas para sa self-signup, pinakamalapit muna, bawat isa ay may sariling self-signup position (nakaayos ayon sa `categoryName`, pagkatapos `name`, kasama ang `filledCount` ng mga Accepted/Unconfirmed na takda) at mga oras. Walang pangalan ng boluntaryo. Kapag ang setting ng simbahang `volunteerSignupNextOnly` ay `"true"`, ang unang plan lamang ng bawat plan type ang ibinabalik. Kasama sa bawat `plan` ang kinalkulang `signupDeadline` (ISO instant, o `null`): `signupDeadlineHours` bago ang pinakamaagang `service`-type na oras ng plan (anumang may-oras na entry kung walang service time; 9:00 sa time zone ng simbahan sa `serviceDate` kung walang oras ang plan) |
| GET | `/signup/:planId/volunteers` | JWT | — | `[{ positionId, names }]` para sa mga self-signup position ng plan (mga display name ng mga Accepted/Unconfirmed na itinakda). Nagbabalik ng `[]` maliban kung naka-on ang `showVolunteerNames` ng plan |
| POST | `/` | JWT | Ministry edit | Gumawa o mag-update ng mga plan (tumatanggap ng iisang object o array). Itakda ang `confirmationWorkflowId` para piliin ang plan sa isang serving confirmation workflow, o `null` para mag-opt out para sa mga susunod na request. Ipadala ang `signupDeadlineHours: null` para burahin ang deadline; ang hindi pagsama ng field ay nagpapanatili sa naka-save na value |
| POST | `/copy/:id` | JWT | Ministry edit | Kopyahin ang plan kasama ang mga posisyon, oras, takda, at service order item. Kasama sa body ang `ministryId`, `serviceDate`, `copyMode` ("none", "positions", "all") at `copyServiceOrder` (boolean). Kung walang `targetPlanId`, gagawa ng bagong plan, at ang `notes`, `signupDeadlineHours`, `showVolunteerNames`, at `autoReplaceOnDecline` ay dadalhin mula sa source plan maliban kung ibinigay ang mga ito sa body. Kapag may `targetPlanId`, pupunuan ng kopya ang umiiral na planong iyon sa halip (dapat kayang i-edit ng tumatawag ito). Tinatawag ng opsyong **Repeat weekly** ng B1Admin ito minsan bawat linggo, bawat beses na kumokopya mula sa planong ginawa noong nakaraang linggo |
| POST | `/notifyRange` | JWT | Ministry edit | Magpadala sa bawat boluntaryong nakatakda sa saklaw ng petsa ng isang serving-schedule notification, na ipinadala sa email bilang buod ng kanilang mga takda (plan, petsa, at mga posisyon). Body: `{ startDate, endDate, ministryId, planTypeId? }`; kailangan ang unang tatlo (400). Sakop ang Accepted at Unconfirmed na takda, isang mensahe bawat tao, hanggang 200 tao lamang. Nagbabalik ng `{ sent, failed, capped }` |
| POST | `/textRange` | JWT | Texting.Send + Ministry edit | I-text ang bawat boluntaryong nakatakda sa saklaw ng petsa sa pamamagitan ng texting provider ng simbahan. Body: `{ startDate, endDate, ministryId, planTypeId?, message }` (hanggang 1600 character ang message; nireresolba ang mga merge field para sa bawat tatanggap). Nagbabalik ng mga bilang ng preview kasama ang `recipientCount`, `successCount`, `failCount`, at `error` (`no_provider` o `insufficient_credits`) kapag huminto nang maaga ang pagpapadala |
| POST | `/:id/issueRequests` | JWT | Plan edit | Ilabas ang mga bagong Unconfirmed at hindi pa na-notify na takda ng plan sa pamamagitan ng confirmation workflow nito: minamarkahan ang bawat isa bilang na-notify at nagsisimula ng isang workflow card bawat takda. Walang laman na body; nagbabalik ng `{ issued }`. Nabibigo maliban kung na-publish na ang plan (hindi `prepared`), may aktibong `confirmationWorkflowId` na may kahit isang hakbang, at hindi pa lumilipas ang response deadline nito |
| POST | `/:id/sendRequests` | JWT | Plan edit | Abisuhan ang lahat sa nai-publish na plano na hindi pa natatanong, isang notification bawat tao na naglilista ng lahat ng posisyon nila. Hindi pinapansin ang body, at nilalaktawan ang mga taong tumanggi. Nagbabalik ng `{ sent, failed, unsaved }`. `400` kapag ang plano ay naka-penciled in o gumagamit ng confirmation workflow (gamitin ang `/:id/issueRequests`); `404` kapag walang ganoong plano |
| POST | `/autofill/:id` | JWT | Plan edit | Awtomatikong punan ang mga takda ng boluntaryo para sa isang plan. Body: `{ teams: [{ positionId, personIds }] }` |
| POST | `/autofill/:id/undo` | JWT | Plan edit | I-undo ang pinakahuling auto-fill ng plan: binubura ang mga takdang nilikha ng run na iyon na Unconfirmed pa rin at binubura ang `lastAutofillRunId` ng plan. Nagbabalik ng `{ removed }` (0 kapag walang run na ia-undo) |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang plan at lahat ng kaugnay na oras, takda, posisyon, at plan item |

### Halimbawa: Kopyahin ang Isang Plan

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

## Plan Types

Batayang path: `/doing/planTypes`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng plan type |
| GET | `/:id` | JWT | — | Kunin ang plan type ayon sa ID |
| GET | `/ids?ids=` | JWT | — | Kunin ang maraming plan type ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/ministryId/:ministryId` | JWT | — | Kunin ang mga plan type para sa isang ministry |
| POST | `/` | JWT | Ministry edit | Gumawa o mag-update ng mga plan type. Ang paglipat ng plan type sa ibang ministry ay nangangailangan ng Ministry edit sa pareho |
| POST | `/:id/lessonTrim` | JWT | Ministry edit | I-save ang lesson trim ng plan type: ang mga bahagi ng isang lesson na pinanatili ng isang na-customize na plan sa order of service nito, muling ina-apply sa mga lesson na naka-iskedyul sa plan type na ito. Body: `{ fromPlanId, applyUpcoming?, preview? }`. Dapat na lesson-linked na plan ng plan type na ito ang `fromPlanId` na may pa ring lesson item sa order of service (400 kung hindi). Kapag `preview: true`, walang sine-save at ang resulta ay `{ keep, upcoming: [{ planId, name, serviceDate }] }`, ang mga paparating na lesson na aaplayan ng trim. Kung hindi, nagbabalik ng `{ keep, applied }`; ang `applyUpcoming: true` ay muling nagta-trim sa mga paparating na lesson na iyon, pinapalitan ang kanilang order of service, at inililista ang mga ito sa `applied` bilang `{ planId, name, serviceDate, warning }` |
| DELETE | `/:id/lessonTrim` | JWT | Ministry edit | Burahin ang naka-save na lesson trim ng plan type |
| DELETE | `/:id` | JWT | Ministry edit | Burahin ang plan type |

## Plan Templates

Batayang path: `/doing/plantemplates`

Mga muling magagamit na snapshot ng isang plan, naka-store bawat ministry. Ang `data` ay JSON string na naglalaman ng `{ notes, items, positions }`: ang mga note ng plan, mga item ng service order, at mga posisyon.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/ministry/:ministryId` | JWT | Ministry edit | Ilista ang mga plan template ng isang ministry, nakaayos ayon sa pangalan |
| GET | `/:id` | JWT | Ministry edit | Kunin ang plan template ayon sa ID (404 kung hindi nahanap) |
| POST | `/` | JWT | Ministry edit | Gumawa o mag-update ng mga plan template (batch). Mga field: `ministryId`, `name`, `data` |
| POST | `/fromPlan/:planId` | JWT | Plan edit | I-save ang plan bilang template: kinukuha ang mga note, service order item, at posisyon ng plan papunta sa `data`. Body: `{ name, ministryId }` para gumawa ng template, o `{ id }` para i-refresh ang snapshot ng umiiral na template (nananatili ang pangalan at ministry nito maliban kung ibinigay; kailangan ng tumatawag ang Ministry edit sa template na iyon; 404 kung hindi nahanap) |
| POST | `/apply/:id` | JWT | Plan edit on each target plan | Ilapat ang template sa mga plan. Body: `{ planIds, serviceOrder?, positions? }`. Ang mga note ng template, kung mayroon, ay pumapalit sa mga note ng bawat plan. Ang `serviceOrder` (default true) ay pumapalit sa mga service order item ng plan; ang `positions` (default false) ay pumapalit sa mga posisyon nito at binubura ang umiiral nitong takda. Nagbabalik ng `{ applied }`, ang bilang ng mga plan; 404 kung hindi nahanap ang template |
| DELETE | `/:id` | JWT | Ministry edit | Burahin ang plan template (404 kung hindi nahanap) |

## Plan Items

Batayang path: `/doing/planItems`

Nagmamaneho ng mga service order item (header, seksyon, kanta, atbp.) na nakaayos sa isang parent-child na tree structure.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang plan item ayon sa ID |
| GET | `/ids?ids=` | JWT | — | Kunin ang maraming plan item ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/songs?startDate=&endDate=` | JWT | Plans.Edit or Content.Edit | Mga song item (`itemType` na `song` o `arrangementKey`, na may `relatedId`) sa mga plan na ang `serviceDate` ay nasa saklaw, pinakamatanda muna: `{ id, planId, itemType, relatedId, label, serviceDate, planName }`. Kailangan ang parehong petsa, bilang `YYYY-MM-DD` (400) |
| GET | `/plan/:planId` | JWT | — | Kunin ang lahat ng plan item ng isang plan (nagbabalik ng tree structure) |
| GET | `/presenter/:churchId/:planId` | Public | — | Kunin ang mga plan item para sa presenter view (nagbabalik ng tree structure) |
| POST | `/` | JWT | Plan edit | Gumawa o mag-update ng mga plan item |
| POST | `/sort` | JWT | Plan edit | I-update ang sort order ng isang plan item (muling inaayos ang mga kapatid) |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang plan item |

## Plan Item Times

Batayang path: `/doing/planItemTimes`

Mga record bawat service time para sa mga service order item. Bawat isa ay nag-uugnay ng plan item (`planItemId`) sa isa sa mga oras ng plan (`timeId`), na may `excluded` na flag (inaalis ang item sa service time na iyon) at opsyonal na `positionId`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/plan/:planId` | JWT | — | Kunin ang mga record para sa bawat item sa isang plan |
| GET | `/planItem/:planItemId` | JWT | — | Kunin ang mga record para sa isang plan item |
| POST | `/` | JWT | Plan edit | Gumawa o mag-update ng mga oras ng plan item (batch). Mga field: `planItemId`, `timeId`, `excluded`, `positionId`. Nagbabalik ng 401 kapag walang umiiral na `planItemId` |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang oras ng plan item |

## Plan Feed

Batayang path: `/doing/planFeed`

Nagbibigay ng mga feed ng plan item para sa presenter. Kung walang umiiral na plan item, awtomatikong pinupunan mula sa venue feed ng Lessons.church gamit ang `contentId` ng plan.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/presenter/:churchId/:planId` | Public | — | Kunin ang plan feed para sa presenter (awtomatikong pinupunan mula sa venue feed kung walang laman) |
| GET | `/signage/:planTypeId` | Public | — | Signage feed para sa kasalukuyang plan ng isang plan type (ang pinakamaagang plan na may petsang kahapon o mas bago): `{ messages: [{ name, files: [{ name, url, seconds, loopVideo, mediaType }] }], planName, lessonName, venueName }`. Galing sa mga service order item ng plan ang mga mensahe, o sa naka-link na Lessons.church venue feed kapag wala ang plan nito. Nagbabalik ng `{ messages: [] }` kapag walang kasalukuyang plan ang plan type |

## Positions

Batayang path: `/doing/positions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang posisyon ayon sa ID |
| GET | `/ids?ids=` | JWT | — | Kunin ang maraming posisyon ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/plan/ids?planIds=` | JWT | — | Kunin ang mga posisyon para sa maraming plan ayon sa mga plan ID na pinaghihiwalay ng kuwit |
| GET | `/plan/:planId` | JWT | — | Kunin ang lahat ng posisyon ng isang plan |
| POST | `/` | JWT | Plan edit | Gumawa o mag-update ng mga posisyon |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang posisyon |

## Times

Batayang path: `/doing/times`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/all?startDate=&endDate=` | JWT | — | Ilista ang mga oras ng simbahan. Kapag may `startDate` at `endDate` (ISO timestamp, pareho o wala sa dalawa), ang mga oras lamang na nagsasapawan sa saklaw na iyon; `400` kapag alinman ang nawawala o hindi petsa |
| GET | `/:id` | JWT | — | Kunin ang oras ayon sa ID |
| GET | `/plans?planIds=` | JWT | — | Kunin ang mga oras para sa maraming plan ayon sa mga plan ID na pinaghihiwalay ng kuwit |
| GET | `/plan/:planId` | JWT | — | Kunin ang lahat ng oras ng isang plan |
| POST | `/` | JWT | Plan edit | Gumawa o mag-update ng mga oras |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang oras |

## Pagkilos para sa Isang Bata {#acting-for-a-child}

Maaaring makipagtrabaho ang Head o Spouse ng isang household sa mga talaan ng paglilingkod ng mga bata sa household habang naka-sign in bilang sarili nila. Ang bata ay taong may role na Child na hindi kilalang 18 o mas matanda; hindi kwalipikado ang Head o Spouse na kilalang wala pa sa 18. Ang panuntunan ay ang `HouseholdRole` sa `Api/src/shared/helpers/`, na ipinapatupad sa pamamagitan ng `HouseholdAccess`.

- **Mga listahan**: idagdag ang `?personId=` na may id ng bata sa `GET /doing/assignments/my`, `/doing/blockoutDates/my`, `/doing/schedulingPreferences/my`, `/doing/tasks` (mga task na itinalaga sa bata lamang), o `/doing/tasks/cards/my`. `401` kapag hindi maaaring kumilos ang tumatawag para sa taong iyon.
- **Mga pagbabago**: pagtanggap o pagtanggi sa isang assignment, pag-save o pagbura ng mga blockout date at scheduling preference (ipadala ang `personId` ng bata), at `POST /doing/tasks/:id/complete` sa isang card na itinalaga sa bata.

Ang mga konektadong app at API key ay kumikilos lamang para sa kanilang may-ari, kaya tinatanggihan ang mga ito para sa isang bata.

## Assignments

Batayang path: `/doing/assignments`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Kunin ang mga takda ng kasalukuyang user |
| GET | `/my/upcoming` | JWT | — | Hanggang 20 sa mga takda ng kasalukuyang user sa mga plan na may petsang mula kahapon pataas (nilalaktawan ang penciled-in, o `prepared`, na plan), pinakamalapit muna: `{ assignmentId, status, positionName, planId, planName, serviceDate }`. Sumusuporta sa serving preview sa home page ng miyembro |
| GET | `/my/calendar` | JWT | — | Mga credential para sa personal na serving calendar feed ng kasalukuyang user: `{ churchId, personId, token }`. Ipasa ang tatlo bilang query string ng `GET /public/calendar` para makabuo ng subscription link. 400 kapag walang naka-link na tao ang login |
| GET | `/monthCounts?date=` | JWT | — | Bilang ng mga takdang hindi tinanggihan ng bawat tao sa mga plan sa calendar month ng `date` (default sa kasalukuyang buwan): `[{ personId, count }]` |
| GET | `/picker/:positionId` | JWT | Plan edit | Konteksto para sa pagpili ng boluntaryo para sa isang posisyon, na sumasaklaw sa mga miyembro ng grupo ng posisyon: `{ lastServed: [{ personId, serviceDate }], sameDay: [{ personId, planId, planName, positionName }] }`. Ang `lastServed` ay kung kailan huling nagserbisyo ang bawat isa bago ang petsa ng planong ito; ang `sameDay` ay kung ano pa ang inaasikaso nila sa araw na iyon. Parehong walang laman kapag walang grupo ang posisyon o walang petsa ang plan |
| GET | `/public/calendar?churchId=&personId=&token=` | Public | — | iCalendar feed (`text/calendar`) ng mga Accepted na takda ng isang tao sa mga nai-publish na plan na may petsang mula 60 araw na nakaraan pataas (hanggang 500). Isang event bawat service time na naaangkop sa team ng posisyon, o kung wala, bawat `service`-type na oras; ang plan na walang magagamit na oras ay nagiging all-day na event. Ang `token` mula sa `GET /my/calendar` ang credential at dapat tumugma sa simbahan at tao (401 kung hindi) |
| GET | `/public/respond?token=` | Public | — | HTML confirmation page sa likod ng mga link na Accept at Decline sa mga serving request email. Nagpapakita ng confirm button (at, para sa decline, opsyonal na field ng dahilan); walang nagbabago hanggang ma-post ang form. Ang nilagdaan at may-expiry na `token` ang credential: 400 kapag hindi wasto o expired, o kapag nagbago na ang request (ibang tao, posisyon, plan, o petsa, o bumalik na sa draft ang plan); 404 kapag wala na ang takda |
| GET | `/:id` | JWT | — | Kunin ang takda ayon sa ID |
| GET | `/plan/ids?planIds=` | JWT | — | Kunin ang mga takda para sa maraming plan ayon sa mga plan ID na pinaghihiwalay ng kuwit |
| GET | `/plan/:planId` | JWT | — | Kunin ang lahat ng takda ng isang plan |
| POST | `/` | JWT | Plan edit | Gumawa o mag-update ng mga takda (ang default na status ay "Unconfirmed") |
| POST | `/accept/:id` | JWT | — | Tanggapin ang takda (dapat ang itinakdang tao o [ang magulang niya](#acting-for-a-child)) |
| POST | `/decline/:id` | JWT | — | Tanggihan ang takda (dapat ang itinakdang tao o [ang magulang niya](#acting-for-a-child)) |
| POST | `/my/calendar/reset` | JWT | — | Mag-isyu ng bagong calendar token para sa kasalukuyang user, na nagpapatigil sa bawat link na naunang inisyu sa paggana. Nagbabalik ng `{ churchId, personId, token }` |
| POST | `/public/respond?token=` | Public | — | Ilapat ang tugong dala ng token: itinatakda ang takda bilang Accepted o Declined, inaabisuhan ang mga lider ng ministry, at sa decline, iniimbak ang opsyonal na form field na `reason` (hanggang 255 character) at pinupunan ang posisyon ng kapalit kapag may `autoReplaceOnDecline` ang plan. Nagbabalik ng HTML page; kaparehong token rule at error gaya ng GET |
| POST | `/signup` | JWT | — | Self-signup para sa isang posisyon. Body: `{ positionId }`. Dapat pinapayagan ng posisyon ang self-signup at may puwesto pa; gumagawa ng Accepted na takda. Tinatanggihan ng "Signup deadline has passed" kapag lumipas na ang signup deadline ng plan (binibilang pabalik mula sa unang service time nito, gaya ng nasa itaas) |
| DELETE | `/signup/:id` | JWT | — | Alisin ang sarili mong self-signup. Tinatanggihan ng "Removal deadline has passed" pagkatapos ng signup deadline ng plan |
| DELETE | `/:id` | JWT | Plan edit | Burahin ang takda |

### Halimbawa: Tanggapin ang Isang Takda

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

## Blockout Dates

Batayang path: `/doing/blockoutDates`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | — | Kunin ang blockout date ayon sa ID |
| GET | `/ids?ids=` | JWT | — | Kunin ang maraming blockout date ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/my` | JWT | — | Kunin ang mga blockout date ng kasalukuyang user |
| GET | `/upcoming` | JWT | — | Kunin ang lahat ng paparating na blockout date ng simbahan |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Gumawa o mag-update ng mga blockout date (ang personId ay default sa kasalukuyang user kapag hindi ibinigay) |
| DELETE | `/:id` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Burahin ang blockout date |

## Scheduling Preferences

Batayang path: `/doing/schedulingPreferences`

Isang record bawat tao, binabasa ng auto-fill ng plan: `maxPerMonth` (ang mga taong umabot na sa kanilang limitasyon para sa calendar month ng plan ay nilalaktawan), `preferredTimes` (pinaghihiwalay ng kuwit na pangalan ng service time o oras tulad ng `9:00`; ang taong walang tumutugmang kagustuhan sa alinman sa mga oras ng plan ay pinipili pagkatapos ng iba), at `householdScheduling` (`none`, `together`, o `apart`: kung ilalagay ng auto-fill ang tao sa parehong araw ng iba sa kanyang sambahayan).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Kunin ang scheduling preference ng kasalukuyang user |
| GET | `/people?ids=` | JWT | — | Kunin ang mga kagustuhan ng ilang tao ayon sa mga person ID na pinaghihiwalay ng kuwit (`[]` kapag walang `ids`) |
| GET | `/:id` | JWT | — | Kunin ang scheduling preference ayon sa ID |
| POST | `/` | JWT | Plans.Edit, own record, or [own child's](#acting-for-a-child) | Gumawa o mag-update ng mga scheduling preference (batch). Ang `personId` ay default sa kasalukuyang user. Isa ang record ng bawat tao, kaya ina-update ng pag-save ang umiiral niyang record |
| DELETE | `/:id` | JWT | Plans.Edit or own record | Burahin ang scheduling preference |

## Tasks {#tasks}

Batayang path: `/doing/tasks`

Ang task na may `workflowId` ay isang workflow card (tingnan ang [Workflows](#workflows)). Idinadagdag ang mga card nang manu-mano gamit ang `/addToWorkflow` at binabago gamit ang `/bulk/...` at `/:id/...` na card action sa ibaba. Ang mga card action mula `/:id/moveStep` hanggang `/:id/snooze` ay nagbabalik ng na-update na card, 404 kapag wala ang card, at 401 kapag hindi ito maaaring i-edit ng tumatawag.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Kunin ang mga bukas na task ng kasalukuyang user |
| GET | `/:id` | JWT | Can view the task: Tasks.View, or its subject, creator, or assignee (creator and assignee can be one of the caller's groups) | Kunin ang task ayon sa ID |
| GET | `/:id/contact` | JWT | Can view the card | Impormasyon ng contact para sa taong tinutukoy ng workflow card: `{ personId, displayName, mobilePhone, email }`. Nagpapahintulot sa nakatalagang tumatawag na walang People access na maabot ang tao |
| GET | `/open` | JWT | Tasks.View | Bawat bukas na task sa simbahan na hindi workflow card, ayon sa `taskNumber` |
| GET | `/closed` | JWT | — | Kunin ang mga sarado nang task ng kasalukuyang user |
| GET | `/timeline?taskIds=` | JWT | — | Kunin ang timeline data para sa mga task ayon sa mga task ID na pinaghihiwalay ng kuwit |
| GET | `/directoryUpdate/:personId` | JWT | Tasks.View or own record | Kunin ang directory update task para sa isang tao |
| GET | `/person/:personId` | JWT | Tasks.View | Bawat task at workflow card tungkol sa isang tao, bukas at sarado, pinakabago muna |
| GET | `/cards/my` | JWT | — | Mga bukas na workflow card na itinalaga sa kasalukuyang user, nakaayos ayon sa `dueDate` |
| GET | `/board/:workflowId` | JWT | Tasks.View | Lahat ng kailangan ng workflow board sa iisang tawag: `{ workflow, steps, cards, routes, actions }`. Nakaayos ayon sa `sort` ang `steps`, ang `cards` ay ang mga bukas na card ng workflow (ayon sa `sort`, pagkatapos `taskNumber`), at ang `routes` at `actions` ay bawat step route at step action sa workflow |
| POST | `/` | JWT | Tasks.Edit, or any caller linked to a person for `?type=directoryUpdate` and `?type=accountDeletion` | Gumawa o mag-update ng mga task. Idagdag ang `?type=directoryUpdate` para hawakan ang mga directory update task (awtomatikong ina-upload ang mga larawan). Kapag walang Tasks.Edit, ang `directoryUpdate` request ay maaari lamang gumawa ng task (ang may `id` ay nagbabalik ng 401), tungkol sa tumatawag mismo o sa miyembro ng sambahayan na may Child role kapag ang tumatawag ay Head o Spouse ng sambahayang iyon (401 kung hindi; ang nakatalang birth date ay hindi dapat magpakitang 18 pataas ang bata o wala pang 18 ang tumatawag). Palaging inihahain tungkol sa tumatawag ang request na `accountDeletion`. Tinatanggihan (400) ang task na may `workflowId` o `stepId` |
| POST | `/:id/conversation` | JWT | Tasks.Edit or card assignee | Ikabit ang notes conversation sa card. Body: `{ conversationId }`. Ang unang conversation na naikabit ang nananaig; ang mga susunod na tawag ay nagbabalik ng card nang hindi binabago |
| POST | `/loadForGroups` | JWT | Tasks.View | Mag-load ng mga task para sa mga partikular na grupo. Body: `{ groupIds: [], status: "Open" }` |
| POST | `/:id/accountDeletionDecision` | JWT | People.Edit | Magpasya sa account deletion request ng miyembro (task na may `taskType` na `accountDeletion`). Body: `{ outcome, reason? }`, kung saan ang `outcome` ay `approved` o `rejected`. Ang pag-apruba ay nag-a-anonymize ng tao at nag-aalis ng login niya; ang pagtanggi ay nangangailangan ng `reason` na hindi bababa sa 10 character. Sa alinmang kaso, sarado na ang task at inaabisuhan ang humiling. 404 kapag hindi deletion request ang task; 400 kapag sarado na ito o hindi wasto ang body |
| POST | `/addToWorkflow` | JWT | Tasks.Edit | Idagdag ang isang subject sa workflow bilang card. Body: `{ workflowId, stepId?, associatedWith: { type, id, label } }` (ang `type` ay default sa `person`). Nagsisimula ang card sa `stepId`, o sa unang hakbang ng workflow, at tumatakbo ang mga aksyon ng hakbang na iyon at ang `onEnter` route nito. Ang subject na mayroon nang bukas na card sa workflow ay nakakakuha ng card na iyon sa halip na pangalawang card. Nagbabalik ng card (`{}` kapag walang hakbang ang workflow); 400 para sa serving confirmation workflow, na ang mga card ay inilalabas mula sa plan |
| POST | `/bulkAddToWorkflow` | JWT | Tasks.Edit | Magdagdag ng ilang tao sa isang workflow. Body: `{ workflowId, stepId?, people: [{ id, label }] }`. Nilalaktawan ang mga taong may bukas na card na sa workflow. Nagbabalik ng mga card na nagawa; 400 para sa serving confirmation workflow |
| POST | `/bulk/moveStep` | JWT | Tasks.Edit or card assignee | Ilipat ang ilang card sa isang hakbang, gaya ng ginagawa ng `/:id/moveStep`. Body: `{ ids, stepId }`. Nagbabalik ng `{ updated, skipped }` (mga array ng id); nilalaktawan ang card kapag nawawala ito, hindi ito maaaring i-edit ng tumatawag, o wala sa workflow ng card ang `stepId` |
| POST | `/bulk/complete` | JWT | Tasks.Edit or card assignee | Kumpletuhin ang ilang card nang walang outcome route, gaya ng ginagawa ng `/:id/complete`. Body: `{ ids }`. Nagbabalik ng `{ updated, skipped }` |
| POST | `/bulk/reassign` | JWT | Tasks.Edit or card assignee | Muling italaga ang ilang card. Body: `{ ids, assignedToType, assignedToId, assignedToLabel }`. Nagbabalik ng `{ updated, skipped }` |
| POST | `/bulk/snooze` | JWT | Tasks.Edit or card assignee | I-snooze ang ilang card. Body: `{ ids, days }` o `{ ids, until }`, gaya ng sa `/:id/snooze`. Nagbabalik ng `{ updated, skipped }`; kapag hindi wasto ang snooze, lahat ng id ay nasa `skipped` |
| POST | `/:id/moveStep` | JWT | Tasks.Edit or card assignee | Ilipat ang card sa ibang hakbang ng workflow nito. Body: `{ stepId }` (400 kapag wala sa workflow ng card ang hakbang). Ito ay manu-manong paglipat: hindi tumatakbo ang mga aksyon ng hakbang at ang `onEnter` route nito, pero nalalapat pa rin ang due date nito at, para sa card na walang nakatalaga, ang default na assignee nito |
| POST | `/:id/skip` | JWT | Tasks.Edit or card assignee | Manu-manong ilipat ang card sa susunod na hakbang ayon sa `sort`. Ibinabalik ang card nang hindi binabago kapag walang susunod na hakbang |
| POST | `/:id/sendBack` | JWT | Tasks.Edit or card assignee | Manu-manong ilipat ang card sa nakaraang hakbang. Ibinabalik ang card nang hindi binabago kapag walang nakaraang hakbang |
| POST | `/:id/complete` | JWT | Tasks.Edit, card assignee, or [their parent](#acting-for-a-child) | I-complete ang kasalukuyang hakbang ng card. Body: `{ routeId? }`. Sa id ng route sa kasalukuyang hakbang ng card, susundan ito ng card: papunta sa `targetStepId` ng route (tumatakbo ang mga aksyon at `onEnter` route ng hakbang na iyon), o, para sa `targetWorkflowId`, isinasara ang card at magsisimula ang bagong card para sa parehong subject sa workflow na iyon. Kapag walang route, o route na walang target, isinasara ang card. Hindi isinasara sa ganitong paraan ang confirmation card ng paglilingkod: nananatili itong bukas, naka-snooze hanggang sa response deadline, hanggang sumagot ang boluntaryo |
| POST | `/:id/remove` | JWT | Tasks.Edit or card assignee | Isara ang card nang hindi pinapatakbo ang mga route o aksyon, at itala ang `Removed` sa kasaysayan nito. Gamitin ito para alisin ang card sa board; tinatanggihan ng `DELETE /:id` ang mga workflow card |
| POST | `/:id/reassign` | JWT | Tasks.Edit or card assignee | Muling italaga ang card. Body: `{ assignedToType, assignedToId, assignedToLabel }`. Itinatala ang pagbabago sa kasaysayan ng card, at inaabisuhan ang bagong nakatalagang tao maliban kung siya mismo ang nagtalaga ng card sa sarili niya |
| POST | `/:id/pin` | JWT | Tasks.Edit or card assignee | I-pin o alisin ang pagkaka-pin ng takda ng card. Body: `{ pinned }` (default sa true). Habang naka-pin, hindi inilalapat ang default na assignee ng hakbang kapag pumasok dito ang card |
| POST | `/:id/snooze` | JWT | Tasks.Edit or card assignee | I-snooze ang card. Body: `{ days }` (positibong numero) o `{ until }` (isang hinaharap na date-time, ginagamit kapag parehong ipinadala); 400 `Invalid snooze date` kung hindi. Itinatakda ang `snoozedUntil`, at inaabisuhan ang nakatalagang tao kapag natapos ang snooze |
| DELETE | `/:id` | JWT | Tasks.Edit | Permanenteng burahin ang simpleng task (404 kung hindi nahanap). Tinatanggihan ng 400 ang mga workflow card at ang account deletion request: isara ang card gamit ang `POST /:id/remove`, at ayusin ang deletion request gamit ang `POST /:id/accountDeletionDecision` |

## Workflows {#workflows}

Batayang path: `/doing/workflows`

Pumalit ang mga workflow sa mas naunang automation: wala na ang mga endpoint na `/doing/automations` at `/doing/actions`, at ang naka-iskedyul na automation ay isa nang `schedule` workflow trigger. Ganito nagkakasama ang mga bahagi:

- Ang **workflow** ay isang board na binubuo ng mga nakaayos na **hakbang** (ang mga column nito). Maaaring ilagay ang mga workflow sa ilalim ng isang **workflow category**.
- Ang **card** ay isang task na may `workflowId` at `stepId`, tungkol sa isang subject (kadalasan isang tao, sa `associatedWithType` at `associatedWithId`). Idinadagdag at inililipat ang mga card gamit ang mga card action sa ilalim ng [Tasks](#tasks); tinatanggihan sila ng `POST /doing/tasks`.
- May **step action** ang isang hakbang, na tumatakbo ayon sa `sort` kapag pumasok dito ang isang card (magpadala ng email o text, maghintay ng ilang araw, idagdag ang tao sa grupo, gumawa ng task, tumawag ng webhook, at iba pa), at **step route**, na nagpapasya kung saan susunod pupunta ang card. Awtomatikong inililipat ng mga `onEnter` route ito, palagi o kapag tumutugma ang tao sa mga kondisyon ng route. Ang mga `onComplete` route ay ang mga kinalabasang pinipili ng tumatawag kapag kinukumpleto ang card; ang isa ay papunta sa ibang hakbang, sa ibang workflow, o nagsasara ng card.
- **Awtomatikong nagdadagdag ng card ang mga workflow trigger.** Tumatakbo ang `event` trigger kapag may aktibidad sa ibang bahagi ng API (nalikhang tao, donasyon, pagsusumite ng form, pagsali sa grupo, at iba pa) at sinasala ito gamit ang puno ng kondisyon na nakaimbak sa trigger. Tumatakbo ang `schedule` trigger ilang sandali pagkatapos ng hatinggabi sa time zone ng simbahan at idinadagdag ang bawat taong tumutugma sa mga **kondisyon** nito, na pinagsasama gamit ang AND/OR ayon sa mga **conjunction**. Ginagamit ng mga `personMatch` step route ang parehong kondisyon at conjunction.
- Sa bawat pagdagdag ng card ng trigger, nagtatala ito ng **execution** (`pending`, `success`, `failed`, o `paused`). Awtomatikong inuulit ang nabigong pagsubok, hanggang 6 na pagsubok sa kabuuan, at maaaring ulitin, i-pause, at ipagpatuloy nang manu-mano ang mga execution.

Ang workflow na may `workflowType` na `assignmentConfirmation` ay isang serving confirmation workflow. Ang mga card nito ay inilalabas mula sa isang plan, isa bawat takda (`POST /doing/plans/:id/issueRequests`), at nagsasara ang mga ito kapag tinanggap o tinanggihan ng boluntaryo ang takda, nabago o nabawi ang request, o lumipas na ang response deadline nito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Ilista ang lahat ng workflow ng simbahan, ayon sa `sort` pagkatapos pangalan |
| GET | `/:id` | JWT | Tasks.View | Kunin ang workflow ayon sa ID |
| GET | `/:id/report` | JWT | Tasks.View | Ulat ng board: `{ stepCounts, overdue, throughput }`. Ang `stepCounts` ay mga bukas na card bawat hakbang (`[{ stepId, count }]`), ang `overdue` ay ang mga bukas na card na lampas na sa kanilang `dueDate` at hindi naka-snooze (pinakamaagang due muna), at ang `throughput` ay ang mga card na isinara bawat araw sa huling 30 araw (`[{ day, count }]`) |
| GET | `/templates` | JWT | Tasks.Admin | Mga starter template para sa mga bagong workflow: `[{ key, name, description, workflowType?, steps }]` |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga workflow (batch). Mga field: `name`, `categoryId`, `active`, `sort`, `workflowType`. Dapat walang laman o `assignmentConfirmation` ang `workflowType`, at hindi ito mababago kapag umiiral na ang workflow (400) |
| POST | `/fromTemplate` | JWT | Tasks.Admin | Gumawa ng workflow mula sa starter template, kasama ang mga hakbang, step action, at route ng template. Body: `{ templateKey, name? }`. 404 para sa hindi kilalang key. Nagpapadala ng text ang template na `assignmentConfirmation`, kaya kailangan din nito ang Texting.Send (401) |
| POST | `/:id/duplicate` | JWT | Tasks.Admin | Kopyahin ang workflow, na pinangalanan batay sa orihinal na may dagdag na `(copy)`, kasama ang mga hakbang at step action nito. Ang step route at ang mga kondisyon nito ay kinokopya lamang para sa serving confirmation workflow; hindi kailanman kinokopya ang mga trigger at card. Nagbabalik ng bagong workflow; 404 kung hindi nahanap ang pinagmulan, at 401 kapag kulang sa permiso ang tumatawag para sa isa sa mga [step action](#workflow-step-actions) nito |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang workflow kasama ang mga trigger, hakbang, step action, at step route nito. Ang mga bukas nitong card ay isinasara, hindi binubura |

## Workflow Categories

Batayang path: `/doing/workflowCategories`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Ilista ang mga workflow category, ayon sa `sort` pagkatapos pangalan |
| GET | `/:id` | JWT | Tasks.View | Kunin ang workflow category ayon sa ID |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga workflow category (batch). Mga field: `name`, `sort` |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang workflow category. Nananatili sa dati ang mga workflow na tumutukoy dito |

## Workflow Steps

Batayang path: `/doing/workflowSteps`

Ang hakbang ay kabilang sa isang workflow (`workflowId`) at may `name`, `sort`, opsyonal na `instructions`, default na assignee (`defaultAssignToType`, `defaultAssignToId`, `defaultAssignToLabel`) na ibinibigay sa card na walang nakatalaga na pumapasok sa hakbang, at `expectedResponseDays`, na nagtatakda ng due date ng card sa pagpasok.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Ilista ang mga hakbang ng workflow ayon sa `sort` |
| GET | `/:id` | JWT | Tasks.View | Kunin ang hakbang ayon sa ID |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga hakbang (batch) |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang hakbang at ang mga step action nito. Ang mga bukas na card sa hakbang ay lilipat sa unang natitirang hakbang ng workflow, o isasara kapag wala nang natitirang hakbang; isinasara ang serving confirmation card sa hakbang |

## Workflow Step Routes

Batayang path: `/doing/workflowStepRoutes`

Kabilang ang route sa isang hakbang (`stepId`, kasama ang `workflowId` nito) at may `trigger` (`onEnter` o `onComplete`), `kind` (`always`, `personMatch`, o `outcome`), `label`, at `sort`. Ang target nito ay `targetStepId` para lumipat sa loob ng workflow, `targetWorkflowId` (`onComplete` lamang) para ipasa ang subject sa ibang workflow, o wala para isara ang card. Kapag pumasok ang card sa isang hakbang, sinusuri ang `onEnter` route nito ayon sa `sort`, at sinusundan ang unang tumutugma.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Ilista ang mga route ng hakbang ayon sa `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Ilista ang bawat route sa isang workflow |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga route (batch). Kapag nag-save ng `personMatch` route, gumagawa rin ito ng root conjunction nito (`groupType` na `and`) kung wala pa, handa para sa mga kondisyon |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang route kasama ang mga kondisyon at conjunction nito |

## Workflow Step Actions

Batayang path: `/doing/workflowStepActions`

Kabilang ang aksyon sa isang hakbang (`stepId`) at may `sort`, `actionType`, at `config`, isang JSON string na ang mga key ay nakadepende sa uri:

- `delay`: `days`. Pansamantalang inihihinto ang card; tumatakbo ang natitirang aksyon ng hakbang kapag natapos ang paghihintay.
- `addNote`: `note`.
- `sendEmail`: `templateId`, `subject`. `sendText`: `message`. Parehong napupunta sa tao ng card.
- `addToGroup`, `removeFromGroup`, `recordAttendance`: `groupId`, `groupLabel`.
- `addToWorkflow`: `workflowId`, `stepId`, `workflowLabel`.
- `setField`: `field`, `value`, `fieldLabel`.
- `createTask`: `title`, `description`, `dueDays`, `assignedToType`, `assignedToId`, `assignedToLabel`.
- `notifyPerson`: `personId`, `personLabel`, `message`.
- `webhook`: `url`. Nagpo-post ng `{ cardId, workflowId, stepId, personId, personName }` bilang JSON.
- `sendAssignmentRequest` (serving confirmation workflow lamang): `channel` (`email` o `sms`), `message`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/step/:stepId` | JWT | Tasks.View | Ilista ang mga aksyon ng hakbang ayon sa `sort` |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Ilista ang mga aksyon ng bawat hakbang sa isang workflow |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga step action (batch). 404 kapag hindi nahanap ang `stepId` ng isang aksyon; 400 kapag hindi wasto ang JSON ng `config`. Tinatanggap lamang ang `sendAssignmentRequest` sa serving confirmation workflow, kailangan ng `channel` na `email` o `sms` (400), at kapag `sms` ay kailangan din nito ang Texting.Send (401). Tinatanggihan ng mga workflow na iyon ang `sendEmail`, `sendText`, at `addToWorkflow` (400) |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang step action |

## Workflow Triggers

Batayang path: `/doing/workflowTriggers`

May `name`, `triggerKind` (`event`, ang default, o `schedule`), ang `workflowId` na pinagdadagdagan nito ng card, at opsyonal na `stepId` para simulan (kung wala, ang unang hakbang ng workflow). May `eventType` at `conditions` din ang `event` trigger, isang JSON string na naglalaman ng puno ng filter: mga group node, `{ type: "group", conjunction, children }` na may `conjunction` na `AND` o `OR`, at mga condition node, `{ type: "condition", field, operator, value }`, kung saan ang `operator` ay isa sa `=`, `!=`, `contains`, `>`, `<`, `>=`, `<=`, `in`, o `notIn`. Inililista ng `GET /fields` ang mga uri ng event at ang mga field na inaalok ng bawat isa. May `recurs` (`daily`, `weekly`, `monthly`, o `yearly`) ang `schedule` trigger, na naglilimita sa bawat tao sa isang card mula sa trigger bawat panahon, o isang card lamang kailanman kapag walang laman; ang mga kondisyon nito ay [Conditions](#conditions) na pinagsasama ng [Conjunctions](#conjunctions). Sa `oncePerSubject` (default true), ang subject na nagkaroon na ng card sa workflow ay hindi na idaragdag muli; pinapaliit ito ng `allowRepeatAfterClose` (default false) sa mga subject na may bukas na card lamang. Ang `active` ay default sa true.

Ang execution ay `{ id, triggerId, workflowId, subjectType, subjectId, subjectLabel, eventType, status, attemptCount, nextAttemptAt, lastError, dateCreated, dateCompleted }`, kung saan ang `eventType` ay ang pinagmulang event, `schedule`, o `runNow`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Tasks.View | Ilista ang lahat ng trigger ng simbahan, ayon sa pangalan |
| GET | `/workflow/:workflowId` | JWT | Tasks.View | Ilista ang mga trigger na nagdaragdag ng card sa isang workflow |
| GET | `/fields` | JWT | Tasks.View | Ang mga uri ng event na magagamit ng `event` trigger at ang mga field na masusubok ng mga kondisyon nito: `[{ eventType, label, recordType, fields: [{ key, label, type, options?, optionsSource? }] }]` |
| GET | `/:id/executions` | JWT | Tasks.View | Ang 100 pinakabagong execution ng isang trigger, pinakabago muna |
| GET | `/executions/workflow/:workflowId` | JWT | Tasks.View | Ang 200 pinakabagong execution ng isang workflow, pinakabago muna |
| GET | `/check` | Internal | — | Patakbuhin ngayon ang bawat aktibong `schedule` trigger, para sa lahat ng simbahan. Isang server-to-server na fallback para sa scheduled timer, binabantayan ng internal API key header (401 kung wala ito). Nagbabalik ng `{ success: true }` |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga trigger (batch). Kapag nagdagdag ng trigger para sa `donation.` o `subscription.` na event, o itinuro ang isa sa ibang workflow, kailangan din ng Donations.View (401 kung wala nito). Kapag nag-save ng `schedule` trigger, gumagawa rin ito ng root conjunction nito (`groupType` na `and`) kung wala pa |
| POST | `/:id/runNow` | JWT | Tasks.Admin | Ilapat ang trigger sa lahat ng tumutugma rito ngayon. Pinapatakbo ng `schedule` trigger ang mga kondisyon nito gamit ang karaniwang once-per-period at once-per-person na patakaran. Sinusuportahan ang `event` trigger para sa `person.created` at `person.updated` (lahat ng tumutugma sa mga kondisyon nito) at para sa `group.member.added` at `list.member.added` (kasalukuyang miyembro ng grupo o listahang pinangalanan sa mga kondisyon nito), nilalaktawan ang sinumang nagkaroon na ng card sa workflow kailanman. Nagbabalik ng `{ created, skipped }`; 400 na may `{ error }` para sa anumang iba pang uri ng event o kulang na kondisyon ng grupo o listahan; 404 kung hindi nahanap |
| POST | `/:id/pauseAll` | JWT | Tasks.Admin | I-deactivate ang trigger at i-pause ang mga pending nitong execution. Nagbabalik ng trigger; 404 kung hindi nahanap |
| POST | `/:id/resumeAll` | JWT | Tasks.Admin | I-reactivate ang trigger at ibalik sa pending ang mga naka-pause nitong execution, agad na dapat tumakbo. Nagbabalik ng trigger; 404 kung hindi nahanap |
| POST | `/executions/:id/retry` | JWT | Tasks.Admin | Ulitin ang execution ngayon at ibalik ito na may bagong status. 404 kung hindi nahanap; 400 kapag matagumpay na ito o binura na ang trigger nito |
| POST | `/executions/:id/pause` | JWT | Tasks.Admin | I-pause ang pending na execution para hindi na ito maulit. 404 kung hindi nahanap; 400 kapag hindi ito pending |
| POST | `/executions/:id/resume` | JWT | Tasks.Admin | Ibalik sa pending ang naka-pause na execution, agad na dapat tumakbo. 404 kung hindi nahanap; 400 kapag hindi ito naka-pause |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang trigger kasama ang mga kondisyon at conjunction nito |

## Conditions {#conditions}

Batayang path: `/doing/conditions`

Ang kondisyon ay isang pagsubok sa puno ng kondisyon ng isang `schedule` workflow trigger o `personMatch` step route. Kabilang ito sa isang conjunction (`conjunctionId`) at may `field`, `fieldData`, `operator`, `value`, at `label`. Ang `field` ay `today` (pagsubok sa kasalukuyang petsa ng simbahan; maaaring magtakda ang `fieldData`, isang JSON string, ng `datePart` na `dayOfMonth`, `dayOfWeek`, o `month`), `giving` (mga regular na nagbibigay na huminto na; nagtatakda ang `fieldData` ng `regularWeeks`, `minWeeks`, at `lapsedWeeks`), o isang person field na itinutugma ng membership module, kung saan ang `value` ay maaaring relative token gaya ng `{currentMonth}`. Ang pag-save o pagbura ng kondisyon na ang `field` ay `giving` ay nangangailangan ng Donations.View bukod sa Tasks.Admin.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Kunin ang kondisyon ayon sa ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Kunin ang lahat ng kondisyon para sa isang workflow trigger |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Kunin ang lahat ng kondisyon para sa isang step route |
| POST | `/` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Gumawa o mag-update ng mga kondisyon |
| DELETE | `/:id` | JWT | Tasks.Admin, plus Donations.View for a `giving` condition | Burahin ang kondisyon |

## Conjunctions {#conjunctions}

Batayang path: `/doing/conjunctions`

Pinagsasama-sama ng mga conjunction ang mga kondisyon sa isang puno. Bawat isa ay kabilang sa iisang may-ari, isang workflow trigger (`triggerId`) o step route (`stepRouteId`), at maaaring nasa ilalim ng ibang conjunction (`parentId`; walang parent ang root). Ang `groupType` na `OR` ay tumutugma sa mga taong nakakatugon sa alinman sa mga kondisyon at child group nito; ang anumang ibang halaga ay nangangailangan ng lahat ng ito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Tasks.View | Kunin ang conjunction ayon sa ID |
| GET | `/trigger/:id` | JWT | Tasks.View | Kunin ang lahat ng conjunction para sa isang workflow trigger |
| GET | `/stepRoute/:id` | JWT | Tasks.View | Kunin ang lahat ng conjunction para sa isang step route |
| POST | `/` | JWT | Tasks.Admin | Gumawa o mag-update ng mga conjunction |
| DELETE | `/:id` | JWT | Tasks.Admin | Burahin ang conjunction |

## Content Provider Auths

Batayang path: `/doing/contentProviderAuths`

Namamahala ng mga OAuth authentication record para sa mga panlabas na content provider (hal. mga integrasyon ng presentation software).

Naka-encrypt gamit ang `EncryptionHelper` ang `accessToken` at `refreshToken` habang naka-store, at dine-decrypt kapag binabasa. Ibinabalik ng API ang `accessToken` bilang plain na token at hindi isinasama ang `refreshToken` sa anumang response; nagre-refresh ang mga client sa pamamagitan ng `POST /refresh`. Ang mga row na na-save bago ang encryption ay naglalaman ng plain text (na hindi kailanman naglalaman ng `|`); binabasa ang mga ito gaya ng dati at ine-encrypt sa susunod na pag-save.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Ilista ang lahat ng content provider auth |
| GET | `/:id` | JWT | Plans.Edit | Kunin ang content provider auth ayon sa ID |
| GET | `/ids?ids=` | JWT | Plans.Edit | Kunin ang maraming content provider auth ayon sa mga ID na pinaghihiwalay ng kuwit |
| GET | `/ministry/:ministryId` | JWT | Plans.Edit | Kunin ang lahat ng content provider auth ng isang ministry |
| GET | `/ministry/:ministryId/:providerId` | JWT | Plans.Edit | Kunin ang auth record para sa partikular na ministry at provider |
| GET | `/church` | JWT | Plans.Edit | Ilista ang mga koneksyon sa antas ng simbahan, ang mga record na walang `ministryId` |
| GET | `/church/:providerId` | JWT | Plans.Edit | Kunin ang koneksyon sa antas ng simbahan para sa isang provider |
| POST | `/` | JWT | Plans.Edit | Gumawa o mag-update ng mga content provider auth |
| POST | `/church/:providerId` | JWT | Plans.Edit | Gumawa o palitan ang koneksyon sa antas ng simbahan para sa isang provider. Body: `{ accessToken, refreshToken?, tokenType?, expiresAt?, scope? }`. Kailangan ang `accessToken` (400); ang hindi isinamang `refreshToken` ay nagpapanatili ng naka-store na isa, at ang `tokenType` ay default sa `Bearer` |
| POST | `/exchange` | JWT | Plans.Edit | Tapusin ang OAuth (PKCE) sign-in ng isang provider sa server at i-store ang mga token. Body: `{ providerId, code, codeVerifier, redirectUri, ministryId? }`. Sine-save sa koneksyon ng ministry na iyon kapag ipinadala ang `ministryId`, kung hindi ay sa koneksyon sa antas ng simbahan, at pinapalitan ang naka-store na. 400 kapag kulang ang isang parameter, hindi sinusuportahan ng provider ang code exchange, o nabigo ang exchange |
| POST | `/refresh` | JWT | Plans.Edit | Ibalik ang koneksyon na may magagamit na access token, na nire-refresh muna kapag nag-expire na ito. Body: `{ providerId, ministryId? }`. Nagre-refresh ang mga client sa pamamagitan ng route na ito dahil hindi isinasama ng mga response ng controller na ito ang `refreshToken`. 404 `Not linked` kapag walang koneksyon; 400 kapag hindi ito ma-refresh |
| DELETE | `/:id` | JWT | Plans.Edit | Burahin ang content provider auth |

## Provider Proxy

Batayang path: `/doing/providerProxy`

Nagpa-proxy ng mga request sa mga panlabas na content provider (hal. ProPresenter, EasyWorship). Awtomatikong humahawak ng token refresh kapag nag-expire ang mga token.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/browse` | JWT | Plans.Edit | Mag-browse ng mga file ng content provider. Body: `{ ministryId, providerId, path }` |
| POST | `/getPresentations` | JWT | Plans.Edit | Kunin ang mga presentasyon mula sa content provider. Body: `{ ministryId, providerId, path }` |
| POST | `/getPlaylist` | JWT | Plans.Edit | Kunin ang playlist mula sa content provider. Body: `{ ministryId, providerId, path, resolution }` |
| POST | `/getInstructions` | JWT | Plans.Edit | Kunin ang mga tagubilin para sa isang content item. Body: `{ ministryId, providerId, path }` |
| POST | `/getExpandedInstructions` | JWT | Plans.Edit | Kunin ang pinalawak na mga tagubilin para sa isang content item. Body: `{ ministryId, providerId, path }` |

## Screens

Batayang path: `/doing/screens`

Ang mga signage screen ay mga device ng simbahan na nakarehistro sa FreePlay app. Tumatakbo ang isang screen ayon sa iskedyul ng screen group na nakatalaga rito (ang `contentType` ng device ay `freeplayScreen` at ang `contentId` nito ay ang ID ng screen group). Tinatawag ng screen mismo ang dalawang device route at nagpapatotoo gamit ang secret ng device sa header na `x-device-secret`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Ilista ang mga FreePlay device ng simbahan: `{ id, deviceId, label, deviceInfo, registrationDate, lastActiveDate, contentType, contentId, screenGroupId, screenGroupName, status }`. Nakatakda ang `screenGroupId` at `screenGroupName` para sa device na nakatalaga sa screen group; ang `status` ay ang huling ulat nito sa `POST /status/:deviceId` |
| GET | `/timeZone` | JWT | Plans.Edit | `{ timeZone }`: ang zone kung saan binabasa ang mga oras ng entry ng iskedyul (ng simbahan, kung wala ay ng campus nito, kung wala ay `America/New_York`) |
| GET | `/manifest/:deviceId` | Public | — | Ang playback manifest na dina-download ng screen: `{ timeZone, screenGroupName, generatedAt, rev, validUntil, fallbackTitle, fallback, occurrences }`. Ang `occurrences` ay ang iskedyul ng screen group para sa susunod na 7 araw na may naresolbang overlap (`[{ id, title, start, end, endBehavior, items }]`), ang `fallback` ay ang mga item ng default playlist ng grupo, at ang `rev` ay hash ng content para sa pagtukoy ng pagbabago. Bawat item ay may `cacheKey`, `title`, `mediaType`, `seconds`, `loopVideo`, `url`, opsyonal na request `headers`, at `resolve` (`url`, o `lan` para sa media na hinahanap ng screen sa lokal nitong network). Kailangan ang header na `x-device-secret` (401); 404 kapag hindi nakatalaga ang device sa screen group o wala na ang grupo |
| POST | `/status/:deviceId` | Public | — | Mag-ulat ng status ng screen. Ang JSON body ay iniimbak bilang `status` ng device at ina-update ang `lastActiveDate` nito. Kailangan ang header na `x-device-secret` (401) |

## Screen Readiness {#screen-readiness}

Base path: `/doing/screenReadiness`

Mga setting para sa opt-in na Saturday email na naglilista ng mga screen na hindi handa para sa Linggo.

| Paraan | Path | Auth | Permission | Paglalarawan |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | `{ enabled, personIds, people }`. Ang `people` ay naglilista ng mga maaaring piliin, bilang `[{ id, displayName }]`: lahat ng may Plans.Edit, mga church admin, at ang tumatawag |
| POST | `/` | JWT | Plans.Edit | I-save ang mga setting. Body: `{ enabled, personIds }`. Ang mga id na wala sa `people` ay inaalis. Nagbabalik ng na-save na `{ enabled, personIds }`; `400` kapag `enabled` ay true at wala nang natitirang tao |

## Screen Groups

Batayang path: `/doing/screenGroups`

Ang screen group ay set ng mga screen na nagbabahagi ng iisang iskedyul. Tinutukoy ng `defaultPlaylistId` ang fallback playlist ng grupo, na ibinabalik bilang `fallback` sa screen manifest.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Ilista ang mga screen group, ayon sa pangalan |
| GET | `/:id` | JWT | Plans.Edit | Kunin ang screen group ayon sa ID |
| POST | `/` | JWT | Plans.Edit | Gumawa o mag-update ng mga screen group (batch). Mga field: `name`, `defaultPlaylistId` |
| DELETE | `/:id` | JWT | Plans.Edit | Burahin ang screen group at ang mga entry ng iskedyul nito |

## Playlists

Batayang path: `/doing/playlists`

Ang playlist ay pinangalanang nakaayos na listahan ng media `items`, bawat isa ay `{ id, title, mediaType, thumbnail, url, seconds, loopVideo, providerId, providerPath, fileId }` na may `mediaType` na `video`, `image`, o `audio`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Ilista ang mga playlist, ayon sa pangalan |
| GET | `/:id` | JWT | Plans.Edit | Kunin ang playlist ayon sa ID |
| POST | `/` | JWT | Plans.Edit | Gumawa o mag-update ng mga playlist (batch). Mga field: `name`, `items`; itinatakda ng server ang `updatedAt` |
| DELETE | `/:id` | JWT | Plans.Edit | Burahin ang playlist |

## Schedule Entries

Batayang path: `/doing/scheduleEntries`

Naglalagay ang schedule entry ng content sa kalendaryo ng isang screen group (`screenGroupId`). Ang `targetType` ay `playlist` (ang `targetId` ay playlist ID), `planType` (ang `targetId` ay plan type ID, at ipinapakita ng screen ang kasalukuyang plan ng plan type na iyon), o `providerFolder` (`providerId` at `providerPath`). Ang `start` at `end` ay mga wall-clock na oras sa time zone ng simbahan, nakasulat bilang `YYYY-MM-DDTHH:mm:ss` na walang offset. Ang `recurrenceRule` ay iCalendar RRULE string (ang rule na mas madalas na umuulit kaysa araw-araw ay naglalaro nang isang beses), at inililista ng `exceptionDates` ang mga petsang lalaktawan. Ang `endBehavior` ay `loop` (default), `fallback`, o `teacherPaced`; ang retiradong `holdLast` ay tumatakbo bilang `teacherPaced`. Ang `enabled` ay default sa true. Kapag nagkakapatong ang mga entry, ang nagsimula nang pinakahuli ang naglalaro.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Plans.Edit | Ilista ang lahat ng schedule entry ng simbahan, ayon sa `start` |
| GET | `/group/:screenGroupId` | JWT | Plans.Edit | Ilista ang mga schedule entry ng isang screen group, ayon sa `start` |
| GET | `/:id` | JWT | Plans.Edit | Kunin ang schedule entry ayon sa ID |
| POST | `/` | JWT | Plans.Edit | Gumawa o mag-update ng mga schedule entry (batch) |
| DELETE | `/:id` | JWT | Plans.Edit | Burahin ang schedule entry |

## Related Pages

- [Membership Endpoints](./membership.md) — Mga tao, grupo, tungkulin, at pahintulot
- [Attendance Endpoints](./attendance.md) — Pagsubaybay sa serbisyo at pagbisita
- [Module Structure](../module-structure.md) — Mga pattern ng organisasyon ng code

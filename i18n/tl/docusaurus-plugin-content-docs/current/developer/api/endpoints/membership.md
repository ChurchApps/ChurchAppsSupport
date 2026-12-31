---
title: "Mga Endpoint ng Membership"
description: "Sanggunian ng endpoint para sa ChurchApps Membership API: mga tao, sambahayan, grupo, listahan, custom field, tungkulin, form, settings, domain, webhook, at audit log, kasama ang auth at permission rules."
---

# Membership Endpoints

<div class="article-intro">

Pinamamahalaan ng Membership module ang mga tao, simbahan, campus, grupo, sambahayan, naka-save na listahan, custom person field, tungkulin, pahintulot, form, at settings. Ito ang pinakamalaking module at nagbibigay ng pangunahing layer ng pagkakakilanlan at awtorisasyon para sa lahat ng iba pang module. Hawak din nito ang mga kasangkapang pang-admin ng simbahan: mga domain at site, webhook, audit log, mga batch na maaaring i-undo, GDPR export at pagbura, at mga server health check.

</div>

**Batayang path:** `/membership`

## People

Batayang path: `/membership/people`

Sa mga row na may **Member**, ang tumatawag na walang People.View ay papapasukin ayon sa setting na `directoryVisibility` ng simbahan: ang `Members` (default) ay tumatanggap ng membership status na Member o Staff, idinaragdag ng `Regular Attendees` ang Regular Attendee, idinaragdag ng `Everyone` ang Visitor, at walang tinatanggap ang `Staff`.

Ang tumatawag na pinapasok bilang **Member** na wala ring People.Edit ay makakakuha lamang ng mga directory field mula sa mga route na naglilista o naghahanap ng tao: `id`, `name`, `contactInfo`, `photo`, `photoUpdated`, `membershipStatus`, `householdId`, `householdRole`, at `allowDirectMessages`. Inaalis sa `contactInfo` ang anumang itinatago ng tao, at hindi tumutugma ang paghahanap ayon sa email o telepono sa value na hindi nakikita ng tumatawag.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or Member | Ilista ang lahat ng tao para sa simbahan. Ang mga tumatawag na walang People.View o People.Edit ay makakakuha lamang ng mga directory field. Bawat taong may household ay may dala ring `householdOrder`, ang kanyang puwesto roon na nagbibilang mula 0: pinuno, asawa, mga anak, saka ang iba, bawat isa ayon sa pinakamatanda at pagkatapos ayon sa pangalan. Kinukuwenta ito mula sa mga taong ibinalik at hindi kailanman sine-save, para makapag-ayos ng pamilya ang mga client nang walang birth date |
| GET | `/list?pageSize=` | JWT | People.View or Member | Mga tao ayon sa alpabeto (apelyido, pagkatapos unang pangalan). Nililimitahan ng `pageSize` kung ilan ang ibinabalik; iwanan ito o ipadala ang `0` para sa lahat. Ang mga tumatawag na walang People.View ay kailangan ng access sa directory at nakakakuha ng directory view: hindi kasama ang mga nag-opt out at ang sinumang nasa labas ng tier ng `directoryVisibility` ng simbahan, at tinatanggal ang mga contact field na hindi nila makikita |
| GET | `/:id` | JWT | People.View or own record | Kunin ang tao ayon sa ID (kasama ang mga form submission) |
| GET | `/:id/household` | JWT | People.View or Member | Ang sambahayan ng tao gaya ng pagkakalista nito sa directory: `[{ id, name: { display }, photo, photoUpdated, membershipStatus, householdRole }]`. `[]` kapag walang sambahayan ang tao o wala siya sa directory |
| GET | `/ids?ids=` | JWT | People.View, Member, or People.ViewNames | Kunin ang maraming tao ayon sa mga ID na pinaghihiwalay ng kuwit. Ang mga tumatawag na may People.ViewNames pero walang People.View ay nakakakuha ng basic model, at hindi kasama ang mga nag-opt out (maliban sa tumatawag) |
| GET | `/basic?ids=` | JWT | — | Kunin ang basic na impormasyon (pangalan lamang) ng maraming tao |
| GET | `/names?ids=` | JWT | Any church permission | `[{ id, name: { display, first, last }, photo }]`, nakaayos ayon sa apelyido at pagkatapos ayon sa unang pangalan, para sa mga comma-separated na id na mayroon na ang tumatawag, para makapaglagay ng pangalan ng tao ang mga tungkulin na walang People.View (donations, attendance). Walang search at walang directory filter |
| POST | `/names` | JWT | Any church permission | Kapareho ng `GET /names`. Body: `{ peopleIds }` (o `{ ids }`) |
| GET | `/recent` | JWT | People.View, Member, or People.ViewNames | Mga kamakailang idinagdag na tao. Ang mga tumatawag na may People.ViewNames pero walang People.View (kahit mga miyembrong may access sa directory) ay nakakakuha ng basic model (`id`, `name.display`, `photo`, `membershipStatus`) at hindi kasama ang mga nag-opt out |
| GET | `/guest-register/options?churchId=` | Public | — | Checklist ng QR guest sign-up: nagbabalik ng `{ email, phone, address, birthDate, gender, maritalStatus, grade, comments }`, na ang bawat isa ay `"off"`, `"optional"`, o `"required"` (kinukuha mula sa pampublikong setting na `guestRegistrationFields`; ang nawawala o maling value ay babalik sa email/phone bilang optional, at naka-off ang iba). Kailangan ang `enableQRGuestRegistration` maliban kung may kasamang tumutugmang site/church token ang request; may rate limit (429) |
| GET | `/search?term=&email=` | JWT | People.View, Member, or People.ViewNames | Maghanap ng tao ayon sa pangalan o email (hanggang 100, nakaayos ayon sa apelyido at pagkatapos ayon sa unang pangalan). Ang mga tumatawag na may People.ViewNames pero walang People.View (kahit mga miyembrong may access sa directory) ay nakakakuha ng paghahanap ayon sa pangalan na nagbabalik ng basic model; ang paghahanap ayon sa `email` ay nagbabalik ng `[]` |
| GET | `/search/phone?number=` | JWT | People.View or Member | Maghanap ayon sa numero ng telepono |
| GET | `/search/group?groupId=` | JWT | People.View or Member | Kunin ang mga tao sa isang partikular na grupo. `401` maliban kung may GroupMembers.View ang tumatawag o kabilang siya sa grupo |
| GET | `/household/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Kunin ang lahat ng tao sa isang sambahayan. Ang tumatawag na may Attendance.Checkin pero walang alinmang people permission ay nakakakuha ng check-in model (pangalan, larawan, `membershipStatus`, `householdId`, `householdRole`, `birthDate`, `grade`, `nametagNotes`). Ang sinumang iba na walang People.View o People.Edit ay makakabasa lamang ng sarili nilang sambahayan (401 kung hindi) |
| GET | `/attendance` | JWT | People.Edit | I-load ang mga dumalo gamit ang mga filter (campusId, serviceId, serviceTimeId, groupId, categoryName, startDate, endDate) |
| GET | `/demographics` | JWT | People.View | Mga bilang para sa mga tao ng simbahan: `{ total, ageGroups, membershipStatus, gender, maritalStatus, campus }`. May isang `{ group, female, male, unassigned }` na entry ang `ageGroups` bawat age band (`0-3` hanggang `65+`, binibilang lamang ang mga taong may birth date). Ang iba ay mga listahang `{ name, count }` (may kasama ring campus `id` ang `campus`), at ang mga blangkong value ay binibilang bilang `Unassigned` |
| GET | `/possibleDuplicates` | JWT | People.Edit | Scan sa buong simbahan para sa malamang na duplicate na record. Nagbabalik ng hanggang 100 pares bilang `{ person1, person2, matchedOn }`, kung saan ang `matchedOn` ay naglilista ng `email`, `phone`, at/o `nameBirthDate` (parehong unang pangalan, apelyido, at birth date). Kailangan din ng mga tugma sa email at telepono ang parehong unang pangalan, at nilalaktawan ang value na ibinabahagi ng mahigit anim na tao |
| GET | `/timeline?personIds=&groupIds=` | JWT | — | I-load ang timeline data para sa mga tao at grupo. Kung walang People.View, ibinabalik ang mga tao bilang pangunahing model, nang wala ang mga nag-opt out. Kung walang GroupMembers.View, hindi kasama ang mga confidential na grupong hindi kabilang ang tumatawag |
| GET | `/directory/:id` | JWT | People.View, Member, or own record | Kunin ang tao para sa directory view (sinusunod ang mga kagustuhan sa visibility). Ipadala ang `all` bilang id para sa buong directory. Kapag may People.View ang tumatawag, nakukuha niya ang buong record kasama ang mga form submission, o ang bawat tao para sa `all`. Nakakakuha rin ng buong record ang tumatawag na humihiling ng sarili niyang record. Ang sinumang iba pang tumatawag ay kailangan ng directory access (401 kung hindi) at nakakakuha ng pangalan, larawan, `membershipStatus`, at ang mga contact field na pinapayagan ng visibility rules; para sa `all`, nakukuha nila ang basic model ng mga tao sa tier ng `directoryVisibility` ng simbahan, hindi kasama ang mga nag-opt out |
| GET | `/claim/:churchId` | JWT | — | I-claim ang record ng tao para sa kasalukuyang user sa isang simbahan |
| POST | `/` | JWT | People.Edit or EditSelf | Gumawa o mag-update ng mga tao (batch) |
| POST | `/search` | JWT | People.View, Member, or People.ViewNames | Maghanap ng tao (POST variant). Body: `{ term }` o `{ email }`; kapareho ng mga patakaran sa pangalan lamang ng `GET /search` |
| POST | `/advancedSearch` | JWT | People.View or People.Edit | Paghahanap na may maraming kondisyon (edad, birthMonth, membershipStatus, atbp.). Ang `hasLogin` na kondisyon (`"true"` o `"false"`) ay nangangailangan ng People.View at nagbabalik ng 403 kung wala ito. Ang body ay isang array ng mga kondisyon; ang walang lamang body ay nangangahulugang walang kondisyon, at anumang ibang body na hindi array ay nagbabalik ng 400 |
| POST | `/loadOrCreate` | Public | — | Hanapin o gumawa ng tao ayon sa email. Body: `{ churchId, email, firstName, lastName }` |
| POST | `/guest-register` | Public | — | QR guest sign-up. Body: `{ churchId, members: [{ firstName, lastName, email?, phone?, birthDate?, gender?, grade? }], address?, maritalStatus?, comments? }` (1–10 miyembro; ang email/phone/maritalStatus ay para lamang sa unang miyembro). Tinatanggal ang mga field na pinatay ng simbahan; ang nawawala o hindi wastong kinakailangang value ay nagbabalik ng 400. Una, ginagamit muli ang mga umiiral na tao: tumutugma ang isang miyembro kapag eksaktong isang hindi tinanggal na tao ang may parehong unang pangalan (hindi sensitibo sa case) at parehong email o mga digit ng telepono (home, work, o mobile); ang miyembrong walang email o telepono ay tumutugma ayon sa unang pangalan sa loob ng tumugmang sambahayan. Hindi kailanman ine-edit ang mga tumugmang tao. Ang mga hindi tumugmang miyembro ay sumasali sa tumugmang sambahayan, o kung wala, sa bagong sambahayan (pinangalanan ayon sa apelyido ng unang miyembro), bilang `membershipStatus: "Visitor"` na may kaparehong `address`. Sine-save ang `comments` bilang tala sa unang miyembro, idinaragdag ang lahat sa pribadong grupong `guestRegistrationGroupId` kung may nakatakda, at — kapag ang `guestRegistrationRecordAttendance` ay `"true"` — nire-record ang attendance para sa mga naka-iskedyul na service time ng grupong iyon na bukas pa ang check-in window ngayon. Nagbabalik ng `{ householdId, people: [{ id, name }] }`, inuulit ang mga isinumiteng pangalan sa halip na ang mga naka-imbak. Pareho ang opt-in/token at mga patakaran sa rate limit ng options call |
| POST | `/household/:householdId` | JWT | People.Edit | I-update ang mga assignment ng miyembro ng sambahayan |
| POST | `/public/email` | Public | — | Magpadala ng email sa isang tao. Body: `{ churchId, personId, subject, body, appName }` |
| POST | `/duplicates` | JWT | People.View or People.Edit | Ihambing ang isang set ng detalye sa mga umiiral na tao, halimbawa bago gumawa ng record. Body: `{ email, phone, firstName, lastName, birthDate }` (lahat ay opsyonal). Nagbabalik ng hanggang 25 tao na ang email ay tumutugma, ang home, work, o mobile number ay may parehong digit, o nagbabahagi ng unang pangalan, apelyido, at birth date. Nagbabalik ng `[]` kapag walang email, walang telepono, at walang buo at kumpletong pangalan at birth date sa body. Ang mga tumatawag na walang People.View ay mga taong nakalista lamang sa directory ang makikita |
| POST | `/merge` | JWT | People.Edit, plus access to what moves | Pagsamahin ang dalawang record. Body: `{ winnerId, loserId, person? }`, kung saan ang `person` ay naglalaman ng mga halaga ng field na itatago. Ang group membership, attendance, donation, form, note, at iba pa ay ililipat sa `winnerId`, at ang `loserId` ay aalisin, lahat o wala. Kailangan din ng tumatawag ang view access sa group member, attendance, at donation, access sa mga form, at edit access saanman may record ang tinanggal na tao; kung hindi, `401` na may dahilan sa `error`. `400` kapag may nawawalang id, pareho ang dalawa, o ang `loserId` ay sariling record ng tumatawag; `404` kapag hindi nahanap ang alinman sa dalawang tao. Nagbabalik ng `{ id, removedId, sharedLogin }` |
| POST | `/stationGuest` | Station key | Attendance.Checkin | Magdagdag ng bisita sa umiiral na sambahayan mula sa check-in station. Body: `{ first, last, email, householdId }`. Nagbabalik ng `{ id }`. `403` para sa anumang ibang uri ng credential; `400` kapag may nawawalang field o wala ang sambahayan |
| POST | `/familyMember` | JWT | People.EditSelf | Magdagdag ng tao sa sariling sambahayan ng tumatawag. Body: `{ first, last, prefix, mobilePhone, email, photo, householdRole }`; `first` lamang ang kinakailangan (400 kung wala). Ang `last` ay default sa apelyido ng tumatawag at ang `householdRole` (`Head`, `Spouse`, `Child`, o `Other`) ay default sa `Other`. Hindi makakapagdagdag ng `Head` o `Spouse` ang tumatawag na hindi Head o Spouse ng household (o kilalang wala pa sa 18); ise-save ang role bilang `Other`. Ang `photo` ay PNG data URL na hanggang 5 MB; hindi pinapansin ang iba. Nagbabalik ng 403 kapag may directory approval group ang simbahan (ang setting na `directoryApprovalGroupId`), at 401 kapag walang person record o sambahayan ang tumatawag. Nagpapadala ng `person.created` |
| POST | `/bulk-update` | JWT | People.Edit | Itakda ang parehong value sa ilang tao. Body: `{ personIds, updates }`, kung saan ang `updates` ay maaaring maglaman ng `membershipStatus`, `maritalStatus`, `gender`, `optedOut`, `campusId`, `grade`, at `school`; hindi pinapansin ang ibang key. Nagbabalik ng 400 kapag walang laman ang `personIds` o walang alinman sa mga key na iyon ang `updates`, at 404 (kasama ang `missingIds`) kapag may id na wala sa simbahan, kung saan walang babaguhin. Nagbabalik ng `{ success, updatedIds, count, batchId }` at nagpapadala ng `person.updated` para sa bawat tao. Maaaring i-undo ang `batchId` sa pamamagitan ng [Batches](#batches) |
| POST | `/bulk-delete` | JWT | People.Edit | Burahin ang ilang tao nang sabay-sabay. Body: `{ personIds }`. Nagbabalik ng 400 kapag walang laman ang listahan at 404 (kasama ang `missingIds`) kapag may id na wala sa simbahan, kung saan walang nabubura. Nagbabalik ng `{ success, deletedIds, count, batchId }` at nagpapadala ng `person.destroyed` para sa bawat tao. Maaaring i-undo ang `batchId` sa pamamagitan ng [Batches](#batches) |
| DELETE | `/:id` | JWT | People.Edit | Burahin ang isang tao |

### Halimbawa: Maghanap ng Tao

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

### Halimbawa: Gumawa ng Tao

```
POST /membership/people
Authorization: Bearer <token>

[{ "firstName": "Jane", "lastName": "Doe", "contactInfo": { "email": "jane@example.com" } }]
```

## Users {#users}

Batayang path: `/membership/users`

Tingnan ang [Authentication & Permissions](./authentication.md) para sa mga endpoint ng login, registration, at pamamahala ng password.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/login` | Public | — | Mag-log in (email/password, JWT refresh, o authGuid) |
| POST | `/register` | Public | — | Magparehistro ng bagong user |
| POST | `/forgot` | Public | — | Magpadala ng email para sa pag-reset ng password |
| POST | `/setPasswordGuid` | Public | — | Magtakda ng password gamit ang auth GUID mula sa link sa email |
| POST | `/verifyCredentials` | Public | — | I-verify ang email/password at ibalik ang mga kaugnay na simbahan |
| POST | `/loadOrCreate` | JWT | — | Hanapin o gumawa ng user ayon sa email/userId |
| POST | `/setDisplayName` | JWT | — | I-update ang unang pangalan at apelyido ng user |
| POST | `/updateEmail` | JWT | — | Palitan ang email address ng user. Body: `{ email, userId?, code? }`. Kapag binago ng tumatawag ang sarili niyang address at kayang magpadala ng mail ang server, ang request na walang `code` ay nagpapadala ng 6-digit na code sa bagong address at nagbabalik ng hindi nagbagong user na may `codeSent: true`; kapag inulit ito kasama ang `code` sa loob ng 15 minuto, magagawa ang pagbabago. 400 para sa maling o expired na code, 429 pagkatapos ng sobrang dami ng code o tangka |
| POST | `/updatePassword` | JWT | — | Palitan ang password ng user (min 6 na character) |
| POST | `/updateOptedOut` | JWT | — | Itakda ang opted-out status ng isang tao |
| POST | `/sendInviteEmail` | JWT | People.Edit | Magpadala ng imbitasyon sa email sa isang tao sa simbahang ito (`email`, `personName`, `contextName`). Ang button ay nagbabasa ng **Sign Up** para sa taong walang account at **Log In** para sa umiiral na user. Ang user na hindi pa nakapag-log in ay makakakuha ng link na **Set Your Password** na mag-e-expire sa loob ng 7 araw. Nakapirmi ang template, kaya hindi ito binibilang sa pang-araw-araw na limitasyon ng email ng simbahan. May sarili itong limitasyon sa halip: 5 imbitasyon sa isang araw sa isang address at 300 sa isang araw para sa simbahan (`429` pagkatapos nito) |
| GET | `/search?term=` | JWT | Server.Admin | Maghanap ng lahat ng user ayon sa pangalan/email |
| DELETE | `/` | JWT | — | Burahin ang kasalukuyang account ng user |

## Churches

Batayang path: `/membership/churches`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | I-load ang lahat ng simbahan para sa kasalukuyang user |
| GET | `/current` | JWT | — | Ang sariling simbahan ng tumatawag bilang `{ id, name, subDomain }`, para sa mga client na token lamang ang hawak. 404 kung wala na ang simbahan |
| GET | `/:id` | JWT | — | Kunin ang simbahan ayon sa ID |
| GET | `/:id/getDomainAdmin` | JWT | — | Kunin ang domain admin user para sa isang simbahan |
| GET | `/:id/impersonate` | JWT | Server.Admin | I-impersonate ang isang simbahan (server admin lamang) |
| GET | `/all?term=` | JWT | Server.Admin | Maghanap ng lahat ng simbahan (admin) |
| GET | `/search/?name=` | Public | — | Maghanap ng simbahan ayon sa pangalan |
| GET | `/lookup/?subDomain=&id=` | Public | — | Hanapin ang simbahan ayon sa subdomain o ID |
| POST | `/` | JWT | Settings.Edit | I-update ang detalye ng simbahan |
| POST | `/add` | JWT | — | Magparehistro ng bagong simbahan. Mga kinakailangang field: name, address1, city, state, zip, country |
| POST | `/search` | Public | — | Maghanap ng simbahan ayon sa pangalan (POST variant) |
| POST | `/select` | JWT | — | Piliin/lumipat sa isang simbahan. Body: `{ churchId }` o `{ subDomain }` |
| POST | `/:id/archive` | JWT | Server.Admin | I-archive o i-unarchive ang isang simbahan |
| POST | `/:id/emailApproval` | JWT | Server.Admin | Aprubahan ang simbahan na magpadala ng sarili nitong email (email template, form follow-up, workflow email), o bawiin ang pag-apruba. Body: `{ approved }`. Itinatakda o binubura ang `emailApprovedDate` ng simbahan at ibinabalik ang simbahan. 404 kung wala ang simbahan |
| POST | `/byIds` | Public | — | I-load ang maraming simbahan ayon sa mga ID |
| DELETE | `/deleteAbandoned` | JWT | Server.Admin | Burahin ang mga simbahang inabandona nang 7+ araw |

## Campuses

Batayang path: `/membership/campuses`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang mga campus ng simbahan, nakaayos ayon sa pangalan |
| GET | `/:id` | JWT | — | Kunin ang campus ayon sa ID |
| GET | `/public/:churchId` | Public | — | Mga campus ng simbahan bilang `{ id, name }` lamang, para sa mga pampublikong filter ng campus tulad ng groups browser |
| POST | `/` | JWT | Settings.Edit | Gumawa o mag-update ng mga campus (batch). Mga field: `name`, `address1`, `address2`, `city`, `state`, `zip`, `timezone`, `website` |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang campus. Minamarkahan bilang tinanggal ang row at hindi na lalabas sa alinman sa mga read sa itaas |

## Groups

Batayang path: `/membership/groups`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng grupo |
| GET | `/:id` | JWT | — | Kunin ang grupo ayon sa ID |
| GET | `/search?campusId=&serviceId=&serviceTimeId=` | JWT | — | Maghanap ng grupo ayon sa service filter |
| GET | `/my` | JWT | — | Kunin ang mga grupo para sa kasalukuyang user |
| GET | `/my/:tag` | JWT | — | Kunin ang mga grupo ng kasalukuyang user na sinala ayon sa tag |
| GET | `/tag/:tag` | JWT | — | Kunin ang lahat ng grupo na may partikular na tag |
| GET | `/public/:churchId/:id` | Public | — | Kunin ang pampublikong grupo ayon sa simbahan at ID |
| GET | `/public/:churchId/tag/:tag` | Public | — | Kunin ang mga pampublikong grupo ayon sa tag |
| GET | `/public/:churchId/label?label=` | Public | — | Kunin ang mga pampublikong grupo ayon sa label |
| GET | `/public/:churchId/slug/:slug` | Public | — | Kunin ang pampublikong grupo ayon sa slug |
| GET | `/public/:churchId/list` | Public | — | Ilista ang mga grupo ng simbahan na may tag na `standard`, hindi kasama ang mga naka-archive at confidential. Nakaayos ayon sa kategorya at pagkatapos sa pangalan, kasama ang `memberCount` ng bawat isa |
| GET | `/health/summary` | JWT | GroupMembers.View | Isang row bawat `standard` na grupo: `{ groupId, name, categoryName, memberCount, leaderCount, averageAge, femaleCount, maleCount, joins90, leaves90, churnRate90 }`. Binibilang ng `joins90` at `leaves90` ang nakaraang 90 araw, at ang `churnRate90` ay ang leaves bilang porsyento ng laki ng grupo sa simula ng panahong iyon |
| GET | `/:id/health` | JWT | GroupMembers.View or group leader | Detalye ng kalusugan para sa isang grupo: `{ memberCount, leaderCount, averageAge, joins90, leaves90, churnRate90, monthly, demographics }`. Ang `monthly` ay may `{ month, joins, leaves }` para sa bawat isa sa huling 12 calendar month, at ang `demographics` ay may breakdown ng `gender` at `ageGroups` ng mga miyembro |
| GET | `/:id/plans` | JWT | Group member, Groups.Edit, or Plans.Edit | Mga service plan na naka-link sa grupo sa pamamagitan ng [Associated Groups](#associated-groups) na may content type na `planType`, pinakabagong service date muna. Ang link na may `settings` na `past` o `future` ay naglilimita ng mga plan nito sa gilid na iyon ng ngayon. Nagbabalik ng 403 para sa tumatawag na hindi miyembro at walang alinmang permiso, at `[]` kapag walang naka-link na plan type |
| POST | `/` | JWT | Groups.Edit | Gumawa o mag-update ng mga grupo (awtomatikong gumagawa ng slug). Ang body ay isang array; `400` kapag hindi ito array, o kapag walang `name` at walang `slug` ang isang grupo |
| DELETE | `/:id` | JWT | Groups.Edit | Burahin ang grupo (binubura rin ang mga child team para sa ministry group) |

## Group Members

Batayang path: `/membership/groupmembers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | GroupMembers.View | Kunin ang miyembro ng grupo ayon sa ID |
| GET | `/` | JWT | GroupMembers.View* | Ilista ang mga miyembro ng grupo. I-filter gamit ang `?groupId=`, `?groupIds=`, o `?personId=`. *Pinapayagan din kung nasa grupo ang user o sariling personId ang hinahanap, at para sa `?groupId=` ng sinumang hindi confidential na grupo kapag may Attendance.View o Attendance.Edit ang user (kasama ang mga miyembrong wala pang 13 taong gulang para sa kanila) |
| GET | `/my` | JWT | — | Kunin ang mga membership ng grupo ng kasalukuyang user |
| GET | `/basic/:groupId` | JWT | — (confidential groups: group member or GroupMembers.View) | Kunin ang basic na listahan ng miyembro para sa isang grupo (`id`, `groupId`, `personId`, `displayName`). Para sa confidential na grupo, dapat kabilang ang tumatawag dito o may GroupMembers.View (401 kung hindi). Hindi kasama ang mga kilalang wala pang 13 taong gulang maliban kung may GroupMembers.View, Attendance.View, o Attendance.Edit ang tumatawag, o siya ang lider ng grupo |
| GET | `/public/leaders/:churchId/:groupId` | Public | — | Kunin ang mga lider ng grupo (pampubliko) |
| GET | `/public/:churchId/:groupId` | Public | — | Kunin ang pampublikong roster ng grupo (minimal na field: `personId`, `displayName`, `leader`, photo). Available lamang kapag pumayag ang grupo sa `publicRoster` at hindi naka-archive o confidential; pinapagana nito ang `staffGrid` element ng website builder |
| POST | `/` | JWT | GroupMembers.Edit | Magdagdag o mag-update ng mga miyembro ng grupo |
| POST | `/bulk-add` | JWT | GroupMembers.Edit | Magdagdag ng ilang tao sa isang grupo. Body: `{ groupId, personIds }`. Nilalaktawan ang mga nasa grupo na, at ang iba ay sasali bilang hindi lider. Nagbabalik ng `{ success, addedIds, count, batchId }` (ang `addedIds` ay person id) at nagpapadala ng `group.member.added` para sa bawat isa. 400 kapag kulang ang `groupId` o `personIds`. Maaaring i-undo ang `batchId` sa pamamagitan ng [Batches](#batches) |
| POST | `/bulk-remove` | JWT | GroupMembers.Edit | Alisin ang ilang tao sa isang grupo. Body: `{ groupId, personIds }`. Hindi pinapansin ang mga id na wala sa grupo. Nagbabalik ng `{ success, removedIds, count, batchId }` (ang `removedIds` ay person id) at nagpapadala ng `group.member.removed` para sa bawat isa. 400 kapag kulang ang `groupId` o `personIds`. Maaaring i-undo ang `batchId` sa pamamagitan ng [Batches](#batches) |
| POST | `/self` | JWT | — | Sumali sa grupo bilang naka-sign in na tao. Body: `{ groupId }` (400 kung wala). Gumagana lamang kapag `open` ang `joinPolicy` ng grupo, na siyang default. Nagbabalik ng 409 na may `{ redirect: "request" }` kapag tumatanggap ng join request ang grupo (gamitin ang [Group Join Requests](#group-join-requests)), 403 kapag `closed` ang grupo, ministry ito (may tag na `ministry`, anuman ang `joinPolicy` nito), o confidential na grupong hindi tumatanggap ng request, 404 kapag wala o naka-archive ang grupo, at 401 kapag walang person record ang tumatawag. Ang tumatawag na kasapi na ay nakakakuha ng umiiral na membership. Nagpapadala ng `group.member.added` |
| DELETE | `/:id` | JWT | GroupMembers.Edit | Alisin ang miyembro ng grupo |

## Group Join Requests {#group-join-requests}

Batayang path: `/membership/groupjoinrequests`

Mga kahilingang sumali sa grupong may `joinPolicy` na `request`. Ang `status` ng request ay `pending`, `approved`, `declined`, o `cancelled`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Ang mga request ng naka-sign in na tao, pinakabago muna, bawat isa ay may `id` at `name` ng grupo sa `group` |
| GET | `/group/:groupId` | JWT | GroupMembers.Edit or group leader | Mga nakabinbing request para sa isang grupo, pinakamatanda muna, bawat isa ay may pangalan, larawan, at email ng humihiling sa `person` |
| GET | `/pending` | JWT | GroupMembers.Edit | Bawat nakabinbing request sa simbahan, pinakamatanda muna, kasama ang `person` at `group` |
| POST | `/` | JWT | — | Humiling na sumali sa grupo bilang naka-sign in na tao. Body: `{ groupId, message }` (isang object; opsyonal ang `message` at pinuputol sa 1,000 character). Nagbabalik ng 400 kapag walang `groupId` o hindi tumatanggap ng request ang grupo, 404 kapag wala o naka-archive ang grupo, at 409 kapag kasapi na ang tumatawag. Ang pangalawang request habang may nakabinbin ay nagbabalik ng umiiral na request. Inaabisuhan ang mga lider ng grupo at nagpapadala ng `group.member.requested` |
| POST | `/:id/approve` | JWT | GroupMembers.Edit or group leader | Aprubahan ang nakabinbing request: idinaragdag ang tao sa grupo bilang hindi lider, minamarkahang `approved` ang request, inaabisuhan ang humihiling, at nagpapadala ng `group.member.added`. 404 kung hindi nahanap, 400 kung hindi na nakabinbin |
| POST | `/:id/decline` | JWT | GroupMembers.Edit or group leader | Tanggihan ang nakabinbing request at abisuhan ang humihiling. Body: `{ declineReason }` (opsyonal, pinuputol sa 500 character, at kasama sa abiso). 404 kung hindi nahanap, 400 kung hindi na nakabinbin |
| DELETE | `/:id` | JWT | Requester or GroupMembers.Edit | Kanselahin ang request. Ang nakabinbing request ay minamarkahang `cancelled` sa halip na burahin, at ang na-desisyunan na ay iniiwan kung ano na ito. 404 kung hindi nahanap |

## Associated Groups {#associated-groups}

Batayang path: `/membership/associatedGroups`

Nagli-link ng grupo sa ibang record ayon sa `contentType` at `contentId`. Ginagamit ito ng service plan type (`contentType` na `planType`) para malaman kung aling mga grupo ang makakakita ng kanilang mga plan; tingnan ang `GET /membership/groups/:id/plans`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/content/:contentType/:contentId` | JWT | — | Ang mga grupong naka-link sa isang record, bilang mga row na `{ id, churchId, contentType, contentId, groupId, settings }` |
| GET | `/group/:groupId?contentType=` | JWT | — | Ang mga record na naka-link sa isang grupo. Opsyonal ang `contentType` at pinapaliit ang resulta sa isang uri |
| POST | `/` | JWT | Plans.Edit | Gumawa o mag-update ng mga link (batch). Bawat item: `{ contentType, contentId, groupId, settings }`. Sa `planType` na link, ang `settings` na `past` o `future` ay naglilimita kung aling mga plan ang makikita ng grupo |
| DELETE | `/:id` | JWT | Plans.Edit | Burahin ang link |

## Households

Batayang path: `/membership/households`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View or People.Edit | Ilista ang lahat ng sambahayan |
| GET | `/:id` | JWT | People.View, People.Edit, or own household | Kunin ang sambahayan ayon sa ID |
| POST | `/` | JWT | People.Edit | Gumawa o mag-update ng mga sambahayan |
| DELETE | `/:id` | JWT | People.Edit | Burahin ang sambahayan |

## Household Pickup

Batayang path: `/membership/householdpickup`

Ang mga tao sa pickup list ng sambahayan, bawat isa ay may `status` na `trusted` o `notAuthorized`. Binabasa ng check-in ang listahan para maipakita ng kiosk kung sino ang maaaring kumuha sa check-out.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:householdId` | JWT | People.View, People.Edit, Attendance.Checkin, or own household | Ilista ang mga pickup na tao ng sambahayan, nakaayos ayon sa `status` at pagkatapos ayon sa `name` |
| POST | `/` | JWT | People.Edit | Gumawa o mag-update ng mga pickup na tao (batch). Bawat item: `{ householdId, name, status, personId, relationship, photoUrl, notes }`; opsyonal ang `personId`, `relationship`, `photoUrl`, at `notes` |
| DELETE | `/:id` | JWT | People.Edit | Burahin ang pickup na tao |

## Lists

Batayang path: `/membership/lists`

Mga naka-save na listahan ng tao. Nag-iimbak ang listahan ng `rules` na tree, `{ match, conditions, groups }`, na sinusuri ng server para hanapin ang mga tao nito: ang `match` ay `all`, `any`, o `none`, at bawat kondisyon ay nagpapangalan ng `provider` (`person`, `group`, `form`, `field`, `giving`, `attendance`, o `list`). Tingnan ang [Custom Person Fields](../custom-fields.md#filtering-people-and-saved-lists) para sa mga kondisyon ng custom field. Ang listahang may `scope` na `private` ay pag-aari ng taong lumikha nito; ang iba ay makakakuha ng 404 para dito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Ilista ang mga naka-save na listahan, nakaayos ayon sa kategorya at pagkatapos sa pangalan, bawat isa ay may `createdByPersonName`. Hindi kasama ang mga pribadong listahan ng ibang tao |
| GET | `/:id` | JWT | People.View | Kunin ang listahan ayon sa ID. 404 kung wala ito o pribadong listahan ng iba |
| GET | `/:id/people` | JWT | People.View | Suriin ang mga rule ng listahan at ibalik ang mga tugmang tao. 400 kung walang `rules` ang listahan. Ang listahang may rule na nagfi-filter sa giving ay kailangan din ng Donations.View (401 kung wala) |
| POST | `/preview` | JWT | People.View | Suriin ang mga rule nang hindi sine-save ang listahan at ibalik ang mga tugmang tao. Body: `{ rules, householdInclusion }`; kailangan ang `rules` (400). Ang mga rule na nagfi-filter sa giving ay kailangan din ng Donations.View (401 kung wala) |
| POST | `/` | JWT | People.Edit | Gumawa o mag-update ng mga listahan (batch). Mga field: `name`, `category`, `rules`, `conditions`, `scope` (`org` bilang default, o `private`), `householdInclusion` (`none` bilang default, `children`, o `household`), `autoRefresh`, `notifyOnChange`, at `actions`. Naitatakda ang lumikha kapag ginawa ang listahan at hindi na ito nagbabago. Ang mga rule na nagfi-filter sa giving ay kailangan din ng Donations.View (401 kung wala), at ang pag-update ng listahang hindi makikita ng tumatawag ay nagbabalik ng 404 |
| DELETE | `/:id` | JWT | People.Edit | Burahin ang listahan at ang mga naka-imbak nitong miyembro. 404 para sa pribadong listahan ng iba |

## Person Fields

Batayang path: `/membership/personfields`

Ang mga kahulugan ng custom person field ng simbahan. Tingnan ang [Custom Person Fields](../custom-fields.md) para sa mga uri ng field, format ng value, at kung paano i-filter ang mga tao ayon sa mga ito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | People.View | Ilista ang mga custom person field ng simbahan, nakaayos ayon sa `sort` at pagkatapos sa `name`. Hindi kasama ang mga field na hindi nakakatugon ang tumatawag sa sarili nilang `permissions.view` |
| POST | `/` | JWT | People.Edit | Gumawa o mag-update ng mga field (batch). Bawat item: `{ name, fieldType, choices, sort }`. Pinapalitan ng update ang bawat property, kaya ang hindi pagsama ng `choices` ay nagbubura nito. Ang pagbabago sa field na pag-aari ng isang customization pack, o sa field na may sariling permiso, ay kailangan ng Settings.Edit (403 kung wala) |
| DELETE | `/:id` | JWT | People.Edit | Burahin ang field at bawat value na naka-imbak dito. Ang field na pag-aari ng customization pack ay ina-archive na lamang (nananatili ang mga value), at kailangan ng Settings.Edit |

Simula Nobyembre 2026, ang mga person field na ito ay naka-imbak bilang [custom fields](#custom-fields) na may `entityType` na `person`, kaya patuloy na gumagana ang resource na ito at ang `/personfieldvalues` kasabay ng mga bago.

## Person Field Values

Batayang path: `/membership/personfieldvalues`

Ang nakaimbak para sa bawat tao sa bawat custom field, palaging bilang string. Tingnan ang [Custom Person Fields](../custom-fields.md#field-values).

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/person/:personId` | JWT | People.View | Bawat custom field value na nakaimbak para sa isang tao |
| GET | `/field/:fieldId` | JWT | People.View | Ang value ng isang field para sa bawat taong may value nito |
| POST | `/` | JWT | People.Edit | Magtakda o magbura ng mga value (batch). Bawat item: `{ personId, fieldId, value }`. Itinutugma ang mga value sa tao at field, kaya ang value na umiiral na ay napapalitan, at binubura ng walang laman na `value` ito. Nagbabalik ng bawat value na nakaimbak na ngayon para sa bawat taong nabanggit sa request |

## Customizations

Batayang path: `/membership/customizations`

Ang mga customization pack ng simbahan: mga JSON manifest na nagdedeklara ng custom field at naglalagay ng mga ito sa mga screen ng B1 Admin. Tingnan ang [Customizations](../../../b1-admin/settings/customizations.md) para sa format ng manifest.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/active` | JWT | — | Ang mga naka-enable na pack ng simbahan ayon sa pagkakasunod, para sa rendering. Nagpapadala ng weak ETag, kaya ang hindi nagbagong set ay bumabalik bilang 304 |
| GET | `/` | JWT | Settings.Edit | Bawat pack na may pinakabagong bersyon, estado ng pagka-enable, at pagkakasunod |
| GET | `/:packId/history` | JWT | Settings.Edit | Bawat naka-save na bersyon ng isang pack |
| POST | `/validate` | JWT | Settings.Edit | Suriin ang isang manifest nang hindi ito sine-save. Body: `{ manifest }` (isang object) o `{ manifestJson }` (isang string), kasama ang opsyonal na `packId`. Nagbabalik ng `{ valid, errors, warnings, impact }`, kung saan ang `impact` ay nagbubuod ng magbabago kapag na-publish laban sa pinakabagong bersyon ng pack |
| POST | `/publish` | JWT | Settings.Edit | I-validate at i-save ang bagong bersyon. Body na kapareho ng `/validate`, kasama ang opsyonal na `name` at `sort`. 400 kasama ang mga error kapag hindi wasto. Ang pag-publish ay gumagawa o nag-a-update ng mga field ng pack at ina-archive ang mga field na hindi na nito dineklara (nananatili ang mga value). Nagbabalik ng `{ customization, impact, warnings, fieldSync }` |
| POST | `/reorder` | JWT | Settings.Edit | Itakda ang pagkakasunod ng mga pack. Body: `{ packIds }`. Nananaig ang mga pack na mas huli kapag dalawang pack ang nagdedeklara ng parehong bagay |
| POST | `/:packId/toggle` | JWT | Settings.Edit | I-enable o i-disable ang isang pack. Body: `{ enabled }` |
| POST | `/:packId/rollback/:version` | JWT | Settings.Edit | I-save ang naunang bersyon bilang pinakabagong bersyon ng pack |
| POST | `/trigger-webhook` | JWT | Object view, plus the action's `permissions` | Patakbuhin ang webhook action ng isang pack para sa isang record. Body: `{ webhookKey, entityType, entityId, packId? }`. Naghahatid ng `customization.action` na event sa aktibong [webhook](#webhooks) ng simbahan na may key na iyon. 403 kapag walang naka-enable na pack na may action sa mga screen ng object na iyon, 404 kapag walang tumutugmang webhook na naka-set up |
| DELETE | `/:packId` | JWT | Settings.Edit | Burahin ang pack at ang kasaysayan nito. Ina-archive ang mga field na tanging ang pack na iyon ang nagdeklara; nananatili ang kanilang mga value |

## Custom Fields {#custom-fields}

Batayang path: `/membership/customfields`

Mga kahulugan ng custom field sa anumang uri ng object (`person`, `group`, `fund`, `donation`, `campaign`, at iba pang nakalista sa [Customizations](../../../b1-admin/settings/customizations.md#objects-and-native-fields)). Sumusunod ang access sa sarili ng object na view at edit permission, at maaaring higpitan pa ito ng `config.permissions` ng field.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?entityType=&includeArchived=` | JWT | Object view | Ang mga field ng simbahan, para sa isang uri ng object o para sa bawat uring makikita ng tumatawag. Hindi kasama ang mga naka-archive maliban kung `includeArchived=true`. 400 para sa hindi kilalang `entityType` |
| POST | `/` | JWT | Object edit | Gumawa o mag-update ng isang field o array ng mga ito. Ang item na walang `id` ay itinutugma sa umiiral na field ayon sa `entityType` at key. Ang mga field na pag-aari ng pack, at ang `config.permissions` o `config.memberApp` ng field, ay kailangan ng Settings.Edit |
| DELETE | `/:id?purge=` | JWT | Object edit | I-archive ang field (nananatili ang mga value). Binubura ng `purge=true` (Settings.Edit) ang field at bawat value |

## Custom Field Values

Batayang path: `/membership/customfieldvalues`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/self` | JWT | — | Ang sariling values ng naka-sign in na tao para sa mga person field na minarkahang `memberApp`: `{ fields, values }`. Bawat field ay may `key`, `label`, `type`, `mode` (`view` o `edit`) at ang mga setting ng input nito; minamapa ng `values` ang key ng field sa nakaimbak nitong teksto. 401 kapag walang naka-link na person ang login |
| POST | `/self` | JWT | People.EditSelf | Itakda ang sariling values ng naka-sign in na tao. Body: `[{ fieldKey, value }]`, para sa mga field na minarkahang `edit` lamang. Sinusuri muna ang bawat item bago magsulat ng kahit ano (400 sa unang problema). 403 kapag may directory approval group ang simbahan; magpadala na lang ng `directoryUpdate` task na may mga row na `custom.<key>`. Nagbabalik ng parehong shape ng `GET /self` |
| GET | `/:entityType/:entityId` | JWT | Object view | Bawat value na maaaring makita ng tumatawag para sa isang record |
| POST | `/query` | JWT | Object view | Mga value para sa maraming record nang sabay. Body: `{ entityType, entityIds, fieldKeys? }` |
| POST | `/` | JWT | Object edit | Magtakda o magbura ng mga value (isang item o array). Bawat item ay sinusuri laban sa edit permission ng object at ng field bago may isulat |

## Roles

Batayang path: `/membership/roles`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Roles.View | Kunin ang tungkulin ayon sa ID |
| GET | `/church/:churchId` | JWT | Roles.View | Kunin ang lahat ng tungkulin para sa isang simbahan. Bawat tungkulin ay may kasamang `memberCount`, ang bilang ng magkakaibang user dito |
| POST | `/` | JWT | Roles.Edit | Gumawa o mag-update ng mga tungkulin |
| DELETE | `/:id` | JWT | Roles.Edit | Burahin ang tungkulin (inaalis din ang mga pahintulot at miyembro nito) |

## Role Members

Batayang path: `/membership/rolemembers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Kunin ang mga miyembro ng isang tungkulin. Idagdag ang `?include=users` para isama ang detalye ng user |
| POST | `/` | JWT | Roles.Edit | Magdagdag ng mga miyembro sa isang tungkulin (gumagawa ng user kung hindi pa umiiral ang email) |
| DELETE | `/:id` | JWT | Roles.View | Alisin ang isang miyembro ng tungkulin |
| DELETE | `/self/:churchId/:userId` | JWT | — | Alisin ang sarili mo sa isang simbahan |

## Role Permissions

Batayang path: `/membership/rolepermissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/roles/:id` | JWT | Roles.View | Kunin ang mga pahintulot ng isang tungkulin (gamitin ang `null` bilang ID para sa "Everyone" role) |
| POST | `/` | JWT | Roles.Edit | Gumawa o mag-update ng mga pahintulot ng tungkulin. `400` para sa permiso na `Lessons` (pag-edit ng katalogo ng Lessons.church) maliban kung server admin ang tumatawag; pinapayagan ang sariling permiso ng simbahan na `Schedules` |
| DELETE | `/:id` | JWT | Roles.Edit | Burahin ang isang pahintulot ng tungkulin |

## Permissions

Batayang path: `/membership/permissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Kunin ang kumpletong listahan ng mga available na pahintulot |

Bawat entry ay may `apiName`, `section` (uri ng nilalaman), `action`, at ang mga label na `displaySection` / `displayAction` na ipinapakita ng role editor ng B1Admin. Mga kamakailang dagdag: `MembershipApi` / `People` / `View Names` (**View People Names Only**, sa ilalim ng People and Groups) at `GivingApi` / `Donations` / `Enter` (**Enter Donations**, sa ilalim ng Donations; tingnan ang [Donation Batches](./giving.md#donation-batches)).

## Forms

Batayang path: `/membership/forms`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Ilista ang lahat ng form (nakikita ng admin ang lahat; nakikita ng mga editor ang nakatalaga sa kanila at ang mga hindi-miyembro na form) |
| GET | `/:id` | JWT | Form access | Kunin ang form ayon sa ID |
| GET | `/archived` | JWT | Forms.Admin or Forms.Edit | Ilista ang mga naka-archive na form |
| GET | `/group/:groupId` | JWT | Group member, group leader, or Forms.Admin | Mga stand-alone na form na naka-link sa grupo (`forms.groupId`), hindi kasama ang mga naka-archive, nakaayos ayon sa pangalan. Nagbabalik ng `id`, `name`, `description`, at `open` (nasa loob ng availability window). Ang mga miyembro ay mga bukas na form lamang ang nakukuha; ang mga lider at forms admin ay nakakakuha rin ng mga sarado. Ginagamit ito ng mga naka-link na form sa pahina ng grupo |
| GET | `/standalone/:id?churchId=` | JWT | — | Kunin ang isang standalone na form (ang mga restricted na form ay nangangailangan ng auth) |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Gumawa o mag-update ng mga form. Ang mga stand-alone na form ay tumatanggap ng opsyonal na `photoUrl` (header photo na ipinapakita sa itaas ng form) at `groupId` (naka-link na grupo) |
| POST | `/duplicate/:id` | JWT | Form access | Kopyahin ang form at ang mga tanong nito, at ibalik ang bagong form. Ang kopya ay may pangalan ng orihinal na may idinagdag na ` (Copy)` at hindi naka-archive, at ang `showIf` na kondisyon ng bawat kinopyang tanong ay tumuturo sa kinopyang tanong na pinagbabatayan nito |
| DELETE | `/:id` | JWT | Form access | Burahin ang form |

## Form Submissions

Batayang path: `/membership/formsubmissions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Ilista ang mga submission. I-filter gamit ang `?personId=` o `?formId=` |
| GET | `/my?include=questions,answers` | JWT | — | Sariling saklaw: hanggang 50 stand-alone na form submission (hindi person form) na isinumite ng naka-sign in na miyembro o naka-link sa kanilang tao (`contentType` na `person`, `contentId` = ID ng kanilang tao, halimbawa pagkatapos ng pagbabago ng admin sa tao), pinakabago muna, bawat isa ay may `form.name`. Ikinakabit ng `include` ang mga tanong ng bawat form at ang mga sagot ng submission. Nagbabalik ng `401` kung hindi naka-link ang user sa isang tao. Sinusuportahan nito ang seksyong **My Forms** ng B1 Me page |
| GET | `/group/:groupId` | JWT | Leader of the group | Mga sagot para sa mga lider ng grupo: isang entry bawat naka-link na form at bawat group event na may registration form, bawat isa ay may `form`, `event` (`id`, `title`, `start`; event entries lamang), `questions`, at `submissions` (kasama ang `answers` at `personName`, `null` kapag anonymous) |
| GET | `/:id` | JWT | Forms.Admin, Forms.Edit, or view access | Kunin ang submission ayon sa ID. Idagdag ang `?include=form,questions,answers`. Mababasa rin ito ng mga lider ng naka-link na grupo ng form, at ng mga lider ng grupong kinabibilangan ng registration sa event |
| GET | `/formId/:formId` | JWT | Form access (view) | Kunin ang lahat ng submission para sa isang form (kasama ang form, questions, answers, at `personName`: ang taong tungkol sa submission o nagpadala nito, null kapag hindi alam). May view access ang mga lider ng naka-link na grupo ng form |
| POST | `/` | JWT | — | Isumite ang mga sagot sa form (pinangangasiwaan ang restricted/unrestricted na form, nagpapadala ng email notification). Kapag may `autoCreatePerson` ang form, hinahanap o gumagawa ito ng Guest person ayon sa email at iniuugnay ang submission; kapag may `groupId` ang form, idinaragdag ang taong iyon sa grupo; kapag nakatakda ang `followUpSubject`/`followUpBody`, nagpapadala ito ng templated na follow-up email sa nagsumite. Maliban kung kayang pamahalaan ng tumatawag ang form, palaging nakatakda ang `submittedBy` sa person ng naka-sign in na miyembro (o iiwang walang laman para sa anonymous na submission) |
| POST | `/:id/person` | JWT | Form access | I-link ang submission sa isang tao, o i-unlink ito. Body: `{ personId }`. Kapag may person id (400 kung wala ang taong iyon sa simbahan), nagiging `person` ang `contentType` ng submission at ang `contentId` ay ang id ng tao. Kapag `null`, bumabalik sa `form` ang `contentType` na may id ng form bilang `contentId`, at binubura ang `submittedBy`. Sa alinmang kaso, naitatala ang tumatawag bilang `revisedBy`. Nagbabalik ng na-update na submission; 404 kung wala ito |
| DELETE | `/:id` | JWT | Forms.Admin or Forms.Edit | Burahin ang submission at ang mga sagot nito |

## Questions

Batayang path: `/membership/questions`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Form access | Ilista ang mga tanong para sa isang form. Kailangan ang `?formId=` |
| GET | `/:id` | JWT | Form access | Kunin ang tanong ayon sa ID |
| GET | `/unrestricted?formId=` | JWT | — | Kunin ang mga tanong para sa isang unrestricted na form |
| GET | `/sort/:id/up` | JWT | — | Ilipat paitaas ang isang tanong sa pagkakasunod-sunod |
| GET | `/sort/:id/down` | JWT | — | Ilipat pababa ang isang tanong sa pagkakasunod-sunod |
| POST | `/` | JWT | Form access | Gumawa o mag-update ng mga tanong (awtomatikong nagtatalaga ng sort order) |
| DELETE | `/:id?formId=` | JWT | Form access | Burahin ang isang tanong |

Ang opsyonal na `showIf` ng isang tanong (`{ questionId, value }`, o `null`) ang nagpapagawa rito na kondisyonal: ipinapakita lamang ito ng form kapag nasagutan ang tanong na `questionId`, o, kapag nakatakda ang `value`, kapag nasagutan ito ng value na iyon (para sa Checkbox trigger, kapag kabilang sa mga piniling opsyon ang `value`). Itinatago ng form renderer sa `@churchapps/apphelper` (`QuestionVisibility`) ang mga hindi natugmang tanong, nilalaktawan ang mga ito sa mga pagsusuri ng kinakailangang sagot at bayad, at tinatanggal ang kanilang mga sagot sa submission. Hindi pinapansin ang kondisyong tumuturo sa naburang tanong.

## Answers

Batayang path: `/membership/answers`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Forms.Admin or Forms.Edit | Ilista ang mga sagot. I-filter gamit ang `?formSubmissionId=` |
| POST | `/` | JWT | Forms.Admin or Forms.Edit | Gumawa o mag-update ng mga sagot |

## Member Permissions

Batayang path: `/membership/memberpermissions`

Kinokontrol ang access ng bawat miyembro sa mga partikular na form.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/:id` | JWT | Form access | Kunin ang member permission ayon sa ID |
| GET | `/member/:id` | JWT | Form access | Kunin ang lahat ng pahintulot sa form para sa isang miyembro |
| GET | `/form/:id` | JWT | Form access | Kunin ang lahat ng member permission para sa isang form |
| GET | `/form/:id/my` | JWT | Form access | Kunin ang pahintulot ng kasalukuyang user para sa isang form |
| POST | `/` | JWT | Form access | Gumawa o mag-update ng member permissions |
| DELETE | `/:id?formId=` | JWT | Form access | Burahin ang isang member permission |
| DELETE | `/member/:id?formId=` | JWT | Form access | Burahin ang lahat ng pahintulot ng isang miyembro sa isang form |

## Settings

Batayang path: `/membership/settings`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Kunin ang lahat ng settings para sa simbahan |
| GET | `/public/:churchId` | Public | — | Kunin ang pampublikong settings para sa isang simbahan |
| GET | `/public/:churchId/app-theme` | Public | — | Ang app theme ng simbahan: ang value ng pampublikong setting nitong `appTheme`, na na-parse bilang JSON. Nagbabalik ng `{}` kapag wala ang setting, hindi ito pampubliko, o hindi wasto ang JSON |
| GET | `/public/:churchId/checkin-theme` | Public | — | Ang check-in theme ng simbahan: ang value ng pampublikong setting nitong `checkinTheme`, na na-parse bilang JSON. Nagbabalik ng `{}` kapag wala ang setting, hindi ito pampubliko, o hindi wasto ang JSON |
| POST | `/` | JWT | Settings.Edit | I-save ang settings (sinusuportahan ang pag-upload ng larawan sa base64) |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang setting ayon sa ID |

## Domains

Batayang path: `/membership/domains`

Ang mga route na `authorize`, `hostmap`, `caddy`, at `caddy/init` ay para sa custom-domain proxy at sa mga nagpapatakbo nito, hindi para sa mga client app. Tingnan ang [Caddy Custom-Domain Proxy](../../deployment/caddy-proxy.md) para sa paggamit ng proxy sa mga ito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang lahat ng domain |
| GET | `/:id` | JWT | — | Kunin ang domain ayon sa ID |
| GET | `/lookup/:domainName` | JWT | Own church's domain, or Server.Admin | Hanapin ang domain ayon sa pangalan. Nagbabalik ng `{}` kapag hindi nakarehistro ang domain, at gayundin kapag pag-aari ito ng ibang simbahan maliban kung may Server.Admin ang tumatawag |
| GET | `/public/lookup/:domainName` | Public | — | Pampublikong paghahanap ng domain ayon sa pangalan |
| GET | `/public/owner/:domainName?churchId=` | Public | — | Oo/hindi na tseke kung pag-aari ng simbahan ang domain: `{ owned: true }` kapag nakarehistro ang domain sa `churchId`, kung hindi ay `{ owned: false }`. Hindi kailanman ibinabalik ang nagmamay-ari na simbahan |
| GET | `/health/check` | Internal or JWT | Server.Admin (JWT callers) | Patakbuhin ang health check sa mga hindi pa nasusuring domain. Kailangan ng header na `x-internal-key` na tumutugma sa internal API key ng server, o isang JWT na may Server.Admin (401 kung hindi) |
| GET | `/authorize?domain=` | Public | — | Tinatawag ng Caddy proxy para itanong kung ang isang hostname ay nakarehistrong custom domain. Nagbabalik ng 200 `{ authorized: true }` kapag ang host (o, para sa `www.` na host, ang bare domain nito) ay nasa domains table, at 404 kung hindi. Ang status code lamang ang binabasa ng Caddy |
| GET | `/hostmap` | Internal or JWT | Server.Admin (JWT callers) | Tinatawag ng sync task ng proxy, na walang JWT. Nagbabalik ng `text/plain`: isang sorted at walang-duplicate na linya bawat nakarehistrong domain, na naglalaman ng domain at ng host kung saan ito isinisilbi. Kailangan ng header na `x-internal-key` na tumutugma sa internal API key ng server, o isang JWT na may Server.Admin. |
| GET | `/caddy` | Internal or JWT | Server.Admin (JWT callers) | Para sa mga operator. Binubuo muli ang route list ng proxy mula sa mga nakarehistrong domain, itinutulak sa Caddy admin API kapag may naka-configure ang server, at ibinabalik ang nabuong config bilang JSON. Kailangan ng tugmang header na `x-internal-key` o JWT na may Server.Admin (401 kung hindi) |
| GET | `/caddy/init` | Internal or JWT | Server.Admin (JWT callers) | Para sa mga operator. Isinusulat ang base config ng Caddy (certificate storage, TLS policy, ang HTTPS proxy server, at ang HTTP redirect server) sa pamamagitan ng admin API nito at nagbabalik ng `{ success, results }`, kasama ang `error` at `step` kapag nabigo. Walang ginagawa kapag walang naka-configure na Caddy admin API ang server. Parehong guard ng `/caddy` |
| POST | `/` | JWT | Settings.Edit | Gumawa o mag-update ng mga domain (nagti-trigger ng update sa Caddy) |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang isang domain |

## Sites

Batayang path: `/membership/sites`

Mga karagdagang website para sa simbahan, bawat isa ay may sariling subdomain. Tumuturo ang domain sa isang site sa pamamagitan ng `siteId` nito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ilista ang mga site ng simbahan, nakaayos ayon sa pangalan |
| POST | `/` | JWT | Settings.Edit | Gumawa o mag-update ng mga site (batch). Bawat item ay kailangan ng `name` at `subDomain` na mga maliit na letra at numero lamang (ginagawang lowercase at tinatanggalan ng espasyo muna). Iisa ang namespace ng subdomain ng simbahan at ng site, kaya tinatanggihan ang subdomain na gamit na ng alinmang simbahan o ng ibang site. Kapag may nabigo sa alinmang item, walang nase-save at 400 ang tugon na may array na `errors` |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang site kasama ang website content na pag-aari nito (mga pahina, block, link, at global style), at burahin ang `siteId` sa mga domain na tumuturo rito |

## User Church

Batayang path: `/membership/userchurch`

Pinamamahalaan ang ugnayan ng mga user at simbahan.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/userid/:userId` | JWT | — | Kunin ang user-church record ayon sa user ID |
| GET | `/personid/:personId` | JWT | — | Kunin ang email ng naka-link na user ng isang tao |
| GET | `/logins` | JWT | People.View | Bawat login na naka-link sa isang tao sa simbahan, pinakamatandang account muna: `[{ personId, email, registrationDate }]` |
| GET | `/user/:userId` | JWT | Server.Admin | I-load ang lahat ng simbahan ng isang user |
| POST | `/` | JWT | — | Gumawa ng user-church association |
| PATCH | `/:userId` | JWT | — | I-update ang huling oras ng access at i-log ang access |
| DELETE | `/record/:userId/:churchId/:personId` | JWT | — | Burahin ang isang user-church record |

## Visibility Preferences

Batayang path: `/membership/visibilityPreferences`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/my` | JWT | — | Kunin ang visibility preferences ng kasalukuyang user |
| POST | `/` | JWT | — | I-save ang visibility preferences (visibility ng address, telepono, email) |

## Query

Batayang path: `/membership/query`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/members` | JWT | — | Paghahanap ng miyembro gamit ang natural na wika gamit ang AI. Body: `{ text, subDomain, siteUrl }` |

## Palette

Batayang path: `/membership/palette`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | — | Ang search index sa likod ng command palette ng B1Admin: `{ items }`, kung saan ang bawat item ay `{ n, a, t, u }` (pangalan, opsyonal na alias, uri, at target path). Ang `t` ay `do` (isang aksyon), `jump` (isang pahina), `person`, `group`, `plan`, o `fund`. Kasama lamang ang mabubuksan ng tumatawag: ang mga tao ay nangangailangan ng People.View, ang mga plan ay nangangailangan ng Plans.Edit o pagiging miyembro ng ministry group, ang mga fund ay nangangailangan ng Donations.ViewSummary, at ang mga entry ng aksyon at pahina ay sumusunod sa iba pang permiso ng tumatawag. Palaging kasama ang mga grupo |

## Client Errors

Batayang path: `/membership/clientErrors`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| POST | `/` | JWT | — | I-log ang error sa panig ng client |

## Webhooks {#webhooks}

Batayang path: `/membership/webhooks`

Pamahalaan ang mga outbound webhook subscription ng simbahan at tingnan ang mga delivery ng mga ito. Tingnan ang [Webhooks](../webhooks.md) para sa event catalog, format ng payload, signature, uri ng connector, at mga patakaran sa retry.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Ilista ang mga webhook ng simbahan, pinakabago muna. Wala ang signing `secret` |
| GET | `/events` | JWT | Settings.Edit | Ang mga wastong pangalan ng event, bilang `{ groups, all }`: minamapa ng `groups` ang bawat entity sa mga event nito at ang `all` ay ang flat na listahan |
| GET | `/:id` | JWT | Settings.Edit | Kunin ang isang webhook, walang `secret` nito. 404 kung hindi nahanap |
| GET | `/:id/deliveries` | JWT | Settings.Edit | Ang 50 pinakabagong delivery ng webhook, pinakabago muna |
| GET | `/deliveries/:deliveryId` | JWT | Settings.Edit | Isang delivery, kasama ang payload na ipinadala at ang response na natanggap. 404 kung hindi nahanap |
| POST | `/` | JWT | Settings.Edit | Gumawa (walang `id`) o mag-update (may `id`) ng isang webhook. Isang object ang body, hindi array: `{ name, url, events, active, connectorType, connectorConfig }`. Kailangan ng `events` ng kahit isang wastong pangalan ng event at dapat na publikong `https` address ang `url` (400 kung hindi). Ang `connectorType` ay `standard` (default), `slack`, `discord`, o `mailchimp`. Nasa response lamang ang signing `secret` kapag ginawa ang webhook, at hindi para sa `mailchimp` webhook. 404 kapag nag-u-update ng webhook na wala |
| POST | `/:id/test` | JWT | Settings.Edit | Magpadala ng sample na event ngayon at ibalik ang delivery kasama ang `responseStatus` at `responseBody` nito. Body: `{ event }` (opsyonal; kapag hindi ito isa sa mga event ng webhook, ang unang naka-subscribe na event ang gagamitin). Sinusuri ang mga naka-store na credential ng `mailchimp` webhook sa halip. 404 kung hindi nahanap |
| POST | `/:id/regenerate-secret` | JWT | Settings.Edit | Palitan ang signing secret at ibalik ang `{ id, secret }`. Ito lang ang pagkakataong ibinabalik ang bagong value. 404 kung hindi nahanap |
| POST | `/deliveries/:deliveryId/redeliver` | JWT | Settings.Edit | Pumila ng bagong delivery na may kaparehong event at payload ng naunang isa, at ibalik ito. 404 kung hindi nahanap |
| DELETE | `/:id` | JWT | Settings.Edit | Burahin ang webhook |

## Audit Logs

Batayang path: `/membership/auditlogs`

Itinatala ng audit log kung sino ang nagpalit ng ano. Bawat entry ay may `userId`, `category`, `action`, `entityType`, `entityId`, `details` (JSON string), `ipAddress`, `module`, `batchId`, at `created`.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/?category=&module=&userId=&entityType=&entityId=&startDate=&endDate=&limit=&offset=` | JWT | Settings.Edit | Maghanap sa audit log ng simbahan, pinakabago muna. Opsyonal ang bawat filter. Nagbabalik ng `{ logs, count, limit, offset }`, kung saan ang `count` ay ang kabuuang bilang ng tumutugmang entry. Ang `limit` ay default na 100 at hanggang 1,000 lamang |
| GET | `/person/:personId?limit=&offset=` | JWT | Settings.Edit | Mga entry para sa isang id, pinakabago muna: yaong may `entityType` na `person` at `entityId` na ang id, pati yaong may `userId` na ang id. Ang `limit` ay default na 100 at hanggang 1,000 lamang |

## Batches {#batches}

Batayang path: `/membership/batches`

Pinagsasama-sama ng batch ang sunod-sunod na pagbabago para masuri at ma-undo nang sabay. Magbukas ng isa gamit ang `POST /`, ipadala ang id nito sa header na `X-Batch-Id` sa bawat save o delete, at saka ito kumpletuhin. Habang nasa request ang header, nagtatala ang API ng before at after image ng bawat record na hinahawakan ng request. Ang mga route lamang na maaaring i-undo ang tumatanggap ng header (ang iba ay nagbabalik ng 400 `Route is not batch-capable`), at ang batch na hindi kilala, sarado, o galing sa ibang simbahan ay nagbabalik ng 403. Ang mga bulk route para sa tao at miyembro ng grupo ay nagbubukas at nagkukumpleto ng sarili nilang batch at ibinabalik ang `batchId` nito.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Settings.Edit | Ilista ang mga batch ng simbahan, pinakabago muna (hanggang 500) |
| GET | `/:id/results` | JWT | Batch owner or Settings.Edit | `{ batch, rows }`: ang batch at ang mga audit log entry na naitala rito, pinakamatanda muna. 404 kung hindi nahanap |
| POST | `/` | JWT | — | Magbukas ng batch na pag-aari ng tumatawag. Body: `{ label, source }` (kapwa opsyonal). Nagbabalik ng batch kasama ang `id` at `status` na `open` nito |
| POST | `/:id/complete` | JWT | Batch owner or Settings.Edit | Isara ang bukas na batch at i-save kung ilan ang entry na naitala nito. 400 kung hindi bukas ang batch, 404 kung hindi nahanap |
| POST | `/:id/undo` | JWT | Batch owner or Settings.Edit | Baligtarin ang nakumpletong batch. Bumabalik ang bawat record sa kalagayan nito bago ang batch, at nilalaktawan ang record na nabago muli mula noon. Nagbabalik ng `{ restored, skippedConflicts, failed, status }`, kung saan ang `status` ay `undone` o `partial`. 400 kung hindi nakumpleto ang batch o ginawa ito higit 30 araw na ang nakalipas, 404 kung hindi nahanap |

## GDPR

Batayang path: `/membership/gdpr`

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/people/:personId/export` | JWT | Domain.Admin | Lahat ng nakaimbak tungkol sa isang tao, sa lahat ng module, bilang iisang JSON object: ang tao at household, mga grupo at join request, visibility preferences, custom field value, form permission at submission (kasama ang mga sagot), donasyon at payment record, visit, device, notification, notes, serving assignment, blockout date at task, registration, event RSVP at booking, at mga dokumento. Hindi kasama ang mga pribadong mensahe. Kasama lamang ang mga confidential na tala kapag may People.ViewConfidentialNotes din ang tumatawag; sinasabi ng `confidentialNotesIncluded` kung kasama ang mga ito |
| DELETE | `/people/:personId/anonymize` | JWT | Domain.Admin | Burahin ang personal na data ng isang tao. Nananatili ang record ng tao pero pinapalitan ang pangalan (unang pangalan na `Anonymized`, apelyido na `User`), inaalis ang contact at personal na field, at minarkahang tinanggal at nag-opt out. Binubura ang mga membership ng grupo, payment method at subscription, device, notification, private message, serving assignment, blockout date, registration, dokumento, at larawan. Nananatili ang mga donasyon at visit nang walang tao, at nalilinis ang teksto ng mga mensaheng ipinost ng tao. Inaalis ang login ng tao sa simbahang ito, at binubura kapag walang ibang simbahang gumagamit nito. Nagbabalik ng 400 kapag ang tao ang tanging Domain Admin ng simbahan. Nagpapadala ng `person.destroyed`. Hindi na ito maibabalik |

## Server Health

Batayang path: `/membership/serverHealth`

Diagnostics para sa nagpapatakbo ng server, ginagamit ng server admin page. Kailangan ng bawat route ang Server.Admin permission, na hindi ibinibigay ng alinmang church role o API key scope.

| Method | Path | Auth | Permission | Description |
|--------|------|------|------------|-------------|
| GET | `/` | JWT | Server.Admin | Checklist ng configuration: `{ environment, groups }`, kung saan ang bawat grupo ay naglilista ng mga item bilang `{ key, label, configured, detail }`. Sinasabi nito kung naroon ang bawat setting (mga secret, mail, storage, third-party key, module URL, database connection) at hindi kailanman ibinabalik ang value ng secret. Ang `detail` ay naglalaman lamang ng mga pangalang hindi secret, gaya ng environment, mail system, at file store |
| GET | `/jobs` | JWT | Server.Admin | Estado ng scheduled job: `{ latest, recentFailures }`, ang pinakabagong takbo ng bawat job at ang 25 pinakabagong nabigong takbo |
| GET | `/today` | JWT | Server.Admin | Mga problemang kailangang asikasuhin ng isang tao ngayon: `{ jobs: { problems, recorded, githubUnknown } }`. Inililista ng `problems` ang mga scheduled job na huminto o paulit-ulit na nabibigo bilang `{ job, runsOn, lastSuccess? }` (ang `runsOn` ay `AWS` o `GitHub`), `false` ang `recorded` kapag wala pang job na tumakbo, at `true` ang `githubUnknown` kapag hindi matanong ang GitHub |
| GET | `/migrations` | JWT | Server.Admin | Itinatago para sa mga kliyenteng umiiral na. Nagbabalik ng `{ environment, storage: "sqlite", modules: [] }`. Ina-upgrade ng Api ang sarili nitong database file, kaya walang dapat ilista o patakbuhin |

## Related Pages

- [Authentication & Permissions](./authentication.md) — Daloy ng login, JWT, OAuth, modelo ng permiso
- [Attendance Endpoints](./attendance.md) — Pagsubaybay ng serbisyo at pagbisita
- [Module Structure](../module-structure.md) — Mga pattern ng organisasyon ng code

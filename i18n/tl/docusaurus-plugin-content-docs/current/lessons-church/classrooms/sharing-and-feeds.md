---
title: "Mga Pahina ng Classroom, Feed, at B1 Group"
sidebar_label: "Pagbabahagi at Mga Feed"
description: "Ibahagi ang mga kamakailan o paparating na aralin ng isang classroom ng Lessons.church sa mga magulang at guro, ikonekta ito sa mga B1 group, at kunin ang feed URL para sa digital signage."
---

# Mga Pahina ng Classroom, Feed, at B1 Group

<div class="article-intro">

Bawat classroom sa Lessons.church portal ay may public page, playlist feed, at dalawang opsyonal na link sa mga B1 group. Magkakasama, pinapahintulutan nitong makita ng mga magulang kung ano ang pinag-aralan ng kanilang mga anak, makita ng mga guro kung ano ang paparating, at maipakita ng TV o signage player ang nakaiskedyul na aralin. Tinatalakay ng gabay na ito ang bawat isa at kung saan makikita ang mga link.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- [Mag-set up ng kahit isang classroom](./setting-up-classrooms.md) sa portal
- [Mag-iskedyul ng aralin](./scheduling-lessons.md) dito, para may maipakita ang mga pahina at feed

</div>

## Pagbubukas ng Subscribe Box {#opening-the-subscribe-box}

1. Mag-log in at pumunta sa **Schedules** (ang pahinang **Classroom Management** ng portal).
2. Sa kahong **Classrooms**, i-click ang icon na **Subscribe to feed** (RSS) sa tabi ng isang classroom.
3. Bubukas ang kahong **Subscribe** sa itaas ng iskedyul na may tatlong seksyon: **Display in Your Classroom**, **Use with Digital Signage**, at **Share Your Current Lesson**. I-click ang **Done** para isara ito.

Tiyak sa classroom na na-click mo ang bawat link sa kahon.

## Display sa Iyong Classroom {#display-in-your-classroom}

Ang pinakasimpleng paraan para ipatugtog ang mga nakaiskedyul na aralin sa TV ng classroom ay ang libreng app na [FreePlay](https://freeplay.church). I-pair ito sa iyong simbahan at ipapatugtog nito ang anumang nasa iskedyul ng classroom. Tingnan ang [FreePlay documentation](/docs/freeplay/) para sa setup. Sinusundan ng mga lider ang aralin sa telepono nila sa pamamagitan ng B1 app, na tinatalakay sa [Pagtuturo mula sa B1 App](../presenting/b1-teacher-view.md).

## Gamitin sa Digital Signage {#use-with-digital-signage}

Kung may software ka na para sa digital signage, may playlist feed ang classroom na maaari mong ituro dito:

1. Sa kahong **Subscribe**, sa ilalim ng **Use with Digital Signage**, i-right-click ang **this url** at kopyahin ang link. Ganito ang anyo nito: `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Idagdag ito sa signage software mo. Nagli-link ang kahon sa mga tagubilin ng SignPresenter para sa pagkonekta ng feed ng Lessons.church; gumagana rin nang pareho ang ibang player na tumatanggap ng JSON playlist URL.

Palaging ibinabalik ng feed ang media para sa aralin na kasalukuyang nakaiskedyul sa classroom na iyon, kaya isang beses mo lang itong i-set up at susundan nito ang iskedyul mo.

## Ibahagi ang Kasalukuyang Aralin Mo {#share-your-current-lesson}

May public page ang bawat classroom sa `https://lessons.church/classroom/CLASSROOM_ID`. Walang kailangang mag-log in para mabuksan ito.

- **Para sa mga magulang at estudyante** -- Mag-link sa **pahinang ito** (ang unang link sa ilalim ng **Share Your Current Lesson**). Pinamagatan ito ng pangalan ng classroom kasunod ang **Lesson** at naglilista ng pinakabagong mga aralin, hanggang apat, pinakabago muna. Ipinapakita ng bawat entry ang petsa, larawan ng aralin, pangalan, pamagat, at paglalarawan, at kapag may take-home content para sa magulang ang curriculum, ipinapakita rin nito ang **Bottom line**, **Verse**, **Question**, at anumang opsyonal na tala. Ang pag-click sa entry ay nagbubukas ng buong aralin.
- **Para sa mga guro** -- Ibahagi ang ikalawang link, na nagdaragdag ng `?upcoming=1` sa address. Ang bersyong iyon ay naglilista ng susunod na apat na nakaiskedyul na aralin, pinakamalapit muna, para makapaghanda ang mga guro nang maaga.

:::tip
Ipinapakita ng pahina ang logo ng simbahan mo sa itaas kapag na-upload na ito sa B1 Admin. Sundan ang link na **here** sa kahong Subscribe (binubuksan nito ang mga setting ng B1 Admin) para mag-upload ng isa.
:::

## Pag-ugnay ng Classroom sa mga B1 Group {#linking-a-classroom-to-b1-groups}

May dalawang opsyonal na field ng grupo ang edit form ng classroom na nag-uugnay sa classroom sa B1 app:

1. Sa kahong **Classrooms**, i-click ang icon na **Edit classroom** (lapis).
2. Pumili ng **Volunteer Team (optional)**. Nakalista rito ang mga team ng simbahan mo mula sa B1. Makakakuha ng access sa paparating na mga aralin ng classroom sa B1 app ang mga miyembro ng team na iyon.
3. Pumili ng **Parent/Student Group (optional)**. Nakalista rito ang mga standard na grupo ng simbahan mo. Makakakuha ng access sa mga kamakailang aralin sa B1 app ang mga miyembro ng grupong iyon.
4. I-click ang **Save**.

Iwanang **None** ang alinman sa mga field kung hindi mo ito ginagamit. Tingnan ang [Pagtuturo mula sa B1 App](../presenting/b1-teacher-view.md) para sa nakikita ng mga miyembro ng team.

:::info
Ang mga simbahang nag-iskedyul ng aralin sa pamamagitan ng serving plan ng B1 Admin ay nakakakita ng take-home content para sa magulang sa pahina ng grupo sa B1 sa halip. Ang pahina ng classroom na inilalarawan dito ay para sa mga simbahang nag-iiskedyul sa Lessons.church portal.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Setting Up Classrooms](./setting-up-classrooms.md) -- Gumawa at mag-edit ng mga classroom
- [Scheduling Lessons](./scheduling-lessons.md) -- Ilagay ang mga aralin sa calendar ng classroom
- [Pagtuturo mula sa B1 App](../presenting/b1-teacher-view.md) -- Paano binubuksan ng mga volunteer ang mga aralin sa telepono nila
- [Managing Lessons](../admin/managing-lessons.md) -- Kung saan inilalagay ng mga content admin ang mga field ng take-home para sa magulang

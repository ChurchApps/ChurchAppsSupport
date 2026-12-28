---
title: "Mga Ministry, Team, at Plan Type"
description: "I-set up ang Serving area sa B1 Admin: gumawa ng mga ministry, magdagdag ng serving team at lider, gumawa at mag-edit ng plan type, at ikonekta ang mga content provider bago ka gumawa ng unang plan."
---

# Mga Ministry, Team, at Plan Type

<div class="article-intro">

Nakasabit sa tatlong pundasyon ang lahat sa Serving. Ang **ministry** ay isang departamento gaya ng Worship o Kids; pag-aari nito ang mga plan type, team, at content provider nito. Ang **serving team** ay grupo ng mga volunteer sa loob ng isang ministry kung saan maaaring punan ang mga posisyon. Ang **plan type** ay isang paulit-ulit na uri ng serbisyo sa loob ng isang ministry, gaya ng "Sunday 9 AM" o "Elementary", at dito nakalagay ang mga plan mismo. I-set up ang mga ito nang isang beses at nakabatay dito ang plano ng bawat linggo.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Idagdag ang iyong mga volunteer sa [people directory](../people/adding-people.md)
- Para gumawa ng mga ministry at team, kailangan mo ang permiso na **Edit Groups** (tingnan ang [Roles & Permissions](../settings/roles-permissions.md)); ang mga ministry at team ay mga grupo sa likod ng eksena
- Para gumawa ng mga plan type, kailangan mo ang permiso na **Plans Edit** o maging leader ng ministry

</div>

## Ang Serving Page

Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa ng B1 Admin), palawakin ang **Serving**, at i-click ang **Plans**. Nakaayos ayon sa ministry ang pahina:

- Lumalabas ang iyong mga ministry bilang mga tab sa itaas. I-click ang isang tab para magtrabaho sa ministry na iyon; nagiging titulo ng pahina ang pangalan nito.
- Kung admin ka, tinutukoy ng switch na **Mine** / **All** kung aling mga tab ang makikita mo. Ipinapakita ng **Mine** ang mga ministry na kinabibilangan mo kasama ang anumang ministry na wala pang miyembro; ipinapakita ng **All** ang bawat ministry. Kung pipili ka ng ministry na hindi ka miyembro nito at bumalik sa **Mine**, sasabihin ng pahina *"Your ministries are hidden because you're not a member. Choose "All" above to see them."*
- Kapag may higit sa anim na ministry ang iyong simbahan, lalabas ang kahong **Find a ministry** para ma-filter mo ang mga tab ayon sa pangalan.
- Ang napiling ministry ay nagpapakita ng tatlong card: ang **Plan Types** at **Serving Teams** sa tabi ng isa't isa, at ang **Content Providers** sa ilalim. Makikita lamang ang **Content Providers** card ng mga taong may permiso na **Plans Edit**.

Ang mga staff na hindi admin ay makakakita lamang ng mga ministry na kinabibilangan nila. Maaaring gumawa ng plan type at plan ang mga leader ng isang ministry at pamahalaan ang serving team nito nang walang permiso na Plans Edit. Maaari lamang tingnan ng ibang miyembro nito ang mga plan pero hindi ito mabago.

## Paggawa ng Ministry

1. Sa Serving page, i-click ang **Add Ministry** sa kanang itaas. Magbubukas ang form na **New Ministry** sa ibaba ng mga tab.
2. Maglagay ng **Name** (halimbawa, "Worship" o "Children's Ministry").
3. I-click ang **Add**.

Awtomatikong idinadagdag ka bilang miyembro ng bagong ministry, kaya agad itong lumilitaw sa ilalim ng **Mine**. Ipinapakita lamang ang button na **Add Ministry** sa mga taong may permiso na **Edit Groups**.

### Pag-edit ng Ministry at mga Lider Nito

I-click ang **Edit Ministry** sa itaas ng Serving page para buksan ang group page ng ministry. Grupo ang ministry na may tag na *ministry*, kaya pamahalaan mo ito gaya ng alinmang grupo:

- Magdagdag o mag-alis ng mga staff at volunteer na kabilang dito sa ilalim ng **Members** (tingnan ang [Group Members](../groups/group-members.md)). Maaaring tingnan ng mga miyembro ng ministry ang mga plan nito sa B1 Admin, at maaaring i-edit ng mga leader nito ang mga ito. Hindi makakasali ang mga tao sa isang ministry nang mag-isa sa B1.church, anuman ang nakatakda sa **Enrollment** nito.
- I-click ang bituin (**Make Leader**) sa tabi ng isang miyembro para markahan siyang lider. Ang mga lider ng ministry ang inaabisuhan ng B1 kapag tumanggap o tumanggi ang isang volunteer sa isang takda, kapag hindi na-trim ayon sa inaasahan ang isang nakaiskedyul na leksyon, at kapag nagpapadala ng [leader gap alerts](./plans.md#leader-gap-alerts). Ang hakbang na [Serving Assignment Confirmation](./workflows.md#serving-assignment-confirmations) na walang default na assignee ay bumabalik din sa lider ng ministry.
- Gamitin ang button na **Edit** ng grupo para palitan ang pangalan ng ministry o burahin ito.

## Paggawa ng Serving Team {#creating-serving-teams}

Ang mga serving team ang mga pool ng volunteer na kinukuha ng mga posisyon. Kabilang ang isang team sa isang ministry lamang.

1. Piliin ang tab ng ministry sa Serving page.
2. Sa card na **Serving Teams**, i-click ang **Create Serving Team** (o **New Serving Team** kapag may hindi bababa sa isang team na ang ministry). Magbubukas ang form na **New Team**.
3. Maglagay ng **Name** (halimbawa, "Vocals", "Sound & Media", o "Greeters") at i-click ang **Add**.

Nakalista sa card ang bawat team kasama ang bilang ng **Members** nito. I-click ang pangalan ng team para buksan ito. Dalawang bagay ang ipinapakita ng pahina ng team:

- **Members** -- maghanap ng mga tao at idagdag, alisin, o markahan silang lider gamit ang bituin (**Make Leader**). Tingnan ang [Group Members](../groups/group-members.md).
- **Block-out dates** -- ang mga petsang sinabi ng mga miyembro na hindi sila makakapaglingkod, kasama ang **Add block-out** para maitala ng staff ang petsa sa ngalan ng volunteer. Tingnan ang [Block-Out Dates](./plans.md#block-out-dates).

Kapag nagdagdag ka ng posisyon sa isang plan, pumipili ka ng isa sa mga team na ito bilang **Volunteer Group** nito. Tanging mga miyembro ng team na iyon ang iniaalok sa dialog na **Assign Position** at ginagamit ng **Auto Assign**, kaya panatilihing maliit at tiyak ang mga team (isa para sa vocalist, isa para sa sound, at iba pa) sa halip na isang malaking "Worship" team.

:::tip
Magagamit ng mga posisyon sa anumang plan type ng ministry ang isang team, kaya isang "Sound & Media" team lang ang kailangan mo kahit na mayroon kang plan type para sa 9 AM at 11 AM.
:::

## Paggawa ng Plan Type

Pinagpapangkat ng plan type ang mga plan ng isang paulit-ulit na serbisyo. Ang mga paalala, leader alert, template, associated group, signage feed, at lesson trim ay itinatakda kada plan type.

1. Piliin ang tab ng ministry sa Serving page.
2. Sa card na **Plan Types**, i-click ang **Create Plan Type** (o **Add Plan Type** kapag may umiiral na). Magbubukas ang dialog na **Add Plan Type**.
3. Ilagay ang **Plan Type Name** -- ang pangalan ng serbisyo, gaya ng "Sunday Morning", "Wednesday Youth", o "Elementary".
4. I-click ang **Save**.

Lumilitaw na ngayon ang plan type sa card na may dalawang link: binubuksan ng **Overview** ang grid ng [Plans Overview](./plans-overview.md) para dito, at muling binubuksan ng **Edit** ang dialog. I-click ang pangalan ng plan type para buksan ang pahina nito.

### Ang Pahina ng Plan Type

Nakalista sa pahina ng plan type ang mga plan nito at dito karaniwang nagsisimula ang karamihan ng trabaho bawat linggo. Sa itaas:

- Binabalik ka ng **Plans** sa Serving page.
- Binubuksan ng **Overview** ang [Plans Overview](./plans-overview.md) para sa plan type na ito.
- Dinadala ka ng **Associated Groups** sa seksyon kung saan mo pipiliin kung aling mga grupo ang makakakita ng mga plan na ito sa member app (tingnan ang [Associating Groups with a Plan Type](./plans.md#associating-groups-with-a-plan-type)).
- Binubuksan ng **Digital Signage** ang dialog ng feed para sa mga TV sa lobby (tingnan ang [Digital Signage](./digital-signage.md)).
- Sinisimulan ng **New Plan** ang isang plan (tingnan ang [Creating a Plan](./plans.md#creating-a-plan)).

Sa itaas ng listahan ng plan, binubuksan ng **Schedule Lesson** ang menu ng leksyon (**Schedule Lesson**, **Bulk Schedule**, **Apply Year Plan**; tingnan ang [Scheduling Lessons](./scheduling-lessons.md)) at binubuksan ng **Templates** ang [mga plan template](./plan-templates.md) ng ministry. Lumipat sa pagitan ng mga plan na **Upcoming** at **Past** gamit ang mga pill sa itaas ng table. Ipinapakita ng bawat row ang **Name** ng plan, ang **Service date**, at kung mayroon itong **Service Order**, kasama ang link na **Edit** na nagbubukas ng mga setting ng plan.

### Pag-edit o Pagbura ng Plan Type

1. Sa card na **Plan Types**, i-click ang **Edit** sa tabi ng plan type. Magbubukas ang dialog na **Edit Plan Type**.
2. Palitan ang **Plan Type Name** kung kinakailangan.
3. Kung may naka-save nang [lesson trim](./scheduling-lessons.md#keeping-only-part-of-every-lesson) para sa plan type na ito, may lalabas na linya gaya ng *"Lesson trim: 4 parts kept, saved from Oct 5 (Oct 1, 2026)"* sa ilalim ng pangalan, kasama ang link na **Clear** na nag-aalis nito.
4. Palawakin ang **Reminders** para i-set up ang [mga paalala sa volunteer](./plans.md#volunteer-reminders) at [leader gap alerts](./plans.md#leader-gap-alerts) para sa mga plan ng uring ito, at i-click ang **Save Reminders** sa loob ng seksyong iyon.
5. I-click ang **Save** para panatilihin ang mga pagbabago, o ang **Delete** para burahin ang plan type pagkatapos kumpirmahin.

:::warning
Hindi isa-isang binubura ng pagbura ng plan type ang mga plan nito, pero hindi na nakalista ang mga planong iyon kahit saan sa Serving, at ang sinumang signage feed o FreePlay schedule na nakaturo sa plan type ay hihinto sa paghahanap ng kasalukuyang plan. Ilipat o burahin muna ang mga planong kailangan mo pa.
:::

## Pagkonekta ng mga Content Provider

Ikinokonekta ng card na **Content Providers** sa ilalim ng Serving page ng ministry ang mga pinagmumulan ng curriculum at file -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive, at OneDrive -- para maiiskedyul ang mga leksyon at file sa mga plan ng ministry na ito. I-click ang **Link New Provider** para ikonekta ang isa. Kada ministry ang pagkonekta, kaya magkahiwalay ang sariling account ng isang Youth ministry at ng isang Kids ministry. Tingnan ang [Scheduling Lessons](./scheduling-lessons.md#link-your-lessonschurch-account) para sa hakbang-hakbang at kung ano ang ginagawa ng mga button na **Refresh** at **Unlink**.

## Sino ang Maaaring Gumawa ng Ano

| Gawain | Kailangan |
|---|---|
| Magdagdag ng ministry, magdagdag ng team, palitan ang pangalan o burahin ang alinman, baguhin ang mga miyembro at lider | Permiso na **Edit Groups** |
| Magdagdag, mag-edit, o magbura ng plan type; gumawa at mag-edit ng mga plan, posisyon, takda, oras, at order of service | Permiso na **Plans Edit**, o pagiging leader ng ministry ng plan |
| Magtala ng block-out date para sa isang volunteer sa team page | Permiso na **Plans Edit** |
| Gamitin ang mga tool sa pag-edit ng Plans Overview (mag-assign mula sa grid, Auto-schedule, Email o Text Volunteers) | Permiso na **Plans Edit** (ang mga leader ng ministry at mga miyembrong wala nito ay makakakita ng grid na read-only) |
| Ikonekta o idiskonekta ang isang content provider | Permiso na **Plans Edit** |

## Mga Kaugnay na Artikulo

- [Service Plans](./plans.md) -- gumawa ng mga plan at italaga ang iyong mga team sa mga posisyon
- [Plans Overview](./plans-overview.md) -- tingnan ang staffing ng isang plan type sa maraming linggo
- [Scheduling Lessons](./scheduling-lessons.md) -- ikonekta ang mga provider at mag-iskedyul ng curriculum sa isang plan type
- [Group Members](../groups/group-members.md) -- magdagdag ng mga tao sa mga ministry at team
- [Roles & Permissions](../settings/roles-permissions.md) -- magbigay ng Edit Groups at Plans Edit

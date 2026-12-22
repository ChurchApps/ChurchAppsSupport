---
title: "Engagement Report"
description: "Gamitin ang Engagement report ng B1 Admin para ihambing ang attendance sa nakaraang panahon, makita ang mga unang beses na bisitang bumalik, matukoy ang mga taong huminto sa pagdalo, at subaybayan ang partisipasyon ng grupo at boluntaryo."
---

# Engagement Report

<div class="article-intro">

Inihahambing ng Engagement report ang isang saklaw ng petsa sa parehong bilang ng araw na nauuna rito. Ipinapakita nito kung sino ang dumalo, sino ang unang beses bumisita at bumalik, sino ang dumalo noong nakaraang panahon pero hindi ngayon, kung paano nagbago ang partisipasyon ng grupo, at (para sa mga plan editor) kung ilang tao ang naglingkod sa bawat ministry. Maaaring buksan ang bawat listahan para makita ang mga taong nasa likod ng bilang, at i-export sa spreadsheet.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ang parehong **View Attendance** at **View People** na [permissions](../settings/roles-permissions.md). Kung wala ang isa man, hindi lilitaw ang tab na **Engagement**.
- Kailangan ng bilang na **Volunteers** at ng talahanayang **Ministry volunteers** ang **Edit Plans**.
- Ang report ay binubuo mula sa check-in at naitalang attendance, kaya tiyaking [pare-pareho ang pagsubaybay ng attendance](../attendance/tracking-attendance.md).

</div>

## Pagpapatakbo ng Report {#running-the-report}

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) at piliin ang **People > Attendance**.
2. I-click ang **All years**, pagkatapos piliin ang tab na **Engagement** (pagkatapos ng **Group Attendance**).
3. Nagbubukas ang report sa huling 28 araw, na nagtatapos ngayon. Para baguhin ang panahon, itakda ang **From** at **Through** at i-click ang **Run report**. Maaaring 1 hanggang 366 na araw ang haba ng panahon; kapag lampas doon, naka-disable ang **Run report** at ipapakita ng report ang "Choose a period of 1 to 366 days."

Ipinapakita ng heading ang panahon, kasunod ang "Compared with the same number of days starting" at ang simula ng panahon ng paghahambing. Halimbawa, ang 28-araw na panahon ay inihahambing sa 28 araw na nauna rito. Binibilang ang bawat tao nang isang beses kada petsa, kahit dumalo siya sa higit sa isang serbisyo sa araw na iyon.

## Mga Summary Card {#summary-cards}

Sa itaas, may hilera ng mga card na nagpapakita ng bilang para sa panahon. I-click ang isang card para ilista ang mga taong binibilang nito.

| Card | Sino ang binibilang |
|---|---|
| **Attended** | Lahat ng dumalo kahit isang beses sa panahon. Ipinapakita rin ng card kung ilan ang dumalo sa nakaraang panahon. |
| **First recorded visit** | Mga taong ang unang attendance sa talaan ay nasa panahon ("No earlier visit on file"). |
| **Came back** | Mga unang beses na bisita na dumalo sa higit sa isang petsa sa panahon, kasama ang porsyento ng mga unang bisitang bumalik. |
| **Absent this period** | Mga taong dumalo sa nakaraang panahon pero hindi sa kasalukuyang panahon. |
| **Volunteers** | Mga taong may tinanggap na serving assignment sa planong may petsa sa panahon, sa ministry na hindi confidential. Ipinapakita lamang sa mga may **Edit Plans**. |

Sa ibaba ng mga card, may linyang nag-uulat ng mga sambahayan: ilan ang sambahayang nagkaroon ng unang naitalang pagbisita sa panahon, at ilan sa kanila ang dumalo sa ibang petsa. Maaaring nagpunta ang iba't ibang miyembro ng sambahayan sa magkakaibang pagbisita.

Hindi kasama sa lahat ng bilang ang mga taong tinanggal na sa iyong direktoryo.

## Lingguhang Attendance {#weekly-attendance}

Ipinapakita ng chart na **Weekly attendance** ang bilang ng natatanging tao sa bawat pitong-araw na yugto, na binibilang mula sa petsang **From** (hindi mula Linggo). Maaaring mas maikli sa pitong araw ang huling yugto. I-click ang **Export weeks** para i-download ang petsa ng simula at bilang ng bawat linggo.

## Listahan ng Tao {#people-list}

Sa ilalim ng chart, ipinapakita ng listahan para sa napiling card ang pangalan ng bawat tao, ang **Days attended** sa panahon, ang **Previous days** na dinaluhan sa panahon ng paghahambing, at ang **Last visit in range or comparison**. Nakaayos ayon sa alpabeto ang mga pangalan at naka-link sa record ng tao.

- I-type sa **Find a person** para paliitin ang listahan ayon sa pangalan.
- 25 tao ang ipinapakita sa bawat pagkakataon; i-click ang **Show more** para sa susunod na 25.
- I-click ang **Export people** para i-download bilang CSV file ang listahang tinitingnan mo, kasama ang anumang filter ng pangalan.

## Mga Boluntaryo sa Ministry {#ministry-volunteers}

Makikita rin ng mga may **Edit Plans** ang talahanayang **Ministry volunteers**. Para sa bawat ministry, inilalista nito ang **Volunteers** (mga taong may tinanggap na assignment sa panahon), ang **Previous** (kaparehong bilang para sa panahon ng paghahambing), at ang **Change**, na may pinakamalaking pagtaas sa itaas. Binibilang ang bawat tao nang isang beses kada ministry. Hindi kasama ang mga confidential na ministry. I-click ang **Export ministries** para i-download ang talahanayan.

## Partisipasyon ng Grupo {#group-participation}

Inilalista ng talahanayang **Group participation** ang bawat grupong may attendance session sa alinman sa dalawang panahon:

- **People** -- natatanging taong dumalo sa session sa panahon.
- **Previous** -- kaparehong bilang para sa panahon ng paghahambing.
- **Change** -- ang pagkakaiba, na may pinakamalaking pagtaas na nakalista sa itaas.
- **Peak session** -- ang pinakamaraming tao sa iisang session sa panahon.
- **Capacity** -- ang kapasidad ng grupo, kung may itinakda. Kapag umabot sa 80% o higit pa ng kapasidad ang peak session, mamarkahan ito ng **Near or over limit**.

Naka-link sa grupo ang mga pangalan ng grupo. Hindi kasama ang mga confidential na grupo. I-click ang **Export groups** para i-download ang talahanayan.

:::tip
Gamitin ang **Absent this period** para bumuo ng listahan ng follow-up para sa mga taong huminto na sa pagdalo, at ang **Came back** para makita kung bumabalik ang mga unang beses na bisita.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Attendance Reports](./attendance-reports.md) -- Attendance Trend, Group Attendance, at Group attendance by day
- [Tracking Attendance](../attendance/tracking-attendance.md) -- Paano kinokolekta ang datos ng attendance
- [Roles & Permissions](../settings/roles-permissions.md) -- Ibigay ang mga permission na kailangan ng report

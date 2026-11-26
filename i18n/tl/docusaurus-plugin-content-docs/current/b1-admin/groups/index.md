---
title: "Mga Grupo sa B1 Admin"
sidebar_label: "Groups"
description: "Mag-set up at mag-ayos ng mga grupo sa B1 Admin, kabilang ang mga kategorya, miyembro, calendar, at join request, na may gabay sa paghahanap ng Groups page."
---

# Groups

<div class="article-intro">

Hinahayaan ka ng seksyong **Groups** na ayusin ang mga miyembro ng iyong simbahan sa mga ministry, small group, Bible study, committee, at iba pa. Ang mga grupo ang gulugod ng buhay-komunidad sa iyong simbahan, at binibigyan ka ng seksyong ito ng mga kasangkapang gumawa, mamahala, at makipag-usap sa bawat grupo sa iisang lugar. Tandaan na hiwalay ang **Teams** sa Groups -- ginagamit ang Teams para sa paglilingkod at pag-iiskedyul ng boluntaryo.

</div>

## Pangkalahatang-tanaw {#overview}

Nakaayos ang mga grupo ayon sa **kategorya**. Ang kategorya ay pangunahing label gaya ng "Small Groups," "Ministries," o "Committees." Maaaring maglaman ng maraming grupo ang bawat kategorya, kaya madaling pagsama-samahin ang magkakaugnay na grupo.

Kapag binuksan mo ang Groups page, makikita mo ang kahong **Search groups...**, isang hilera ng mga button ng kategorya, at isang table ng iyong mga grupo. Ipinapakita ng bawat grupo ang kategorya at mga label nito sa ilalim ng pangalan, kasama ang bilang ng miyembro. I-type sa search box para mahanap ang grupo ayon sa pangalan o kategorya, i-click ang **All** o pangalan ng kategorya para i-filter ang listahan (ang limang pinakamalaking kategorya ay ipinapakita bilang button; ang iba ay nasa ilalim ng **More categories**), at i-click ang heading ng column na **Name** o **People** para mag-sort. Kung may higit sa isang [campus](../settings/campuses.md) ang iyong simbahan, may ikalawang hilera ng mga button na nagpapakita lamang ng grupo ng isang campus: i-click ang pangalan ng campus, o ang **All campuses** para ipakita silang lahat. May linyang nagbibilang ng resulta sa itaas ng table (halimbawa, "8 of 24 groups"); i-click ang **Clear filters** sa tabi nito para ipakitang muli ang lahat ng grupo. I-click ang pangalan ng grupo para buksan ang pahina nito -- tingnan ang [The Group Page](./group-page.md) para sa paglilibot.

Ang mga may **Edit Groups** ay makakakita rin ng button na **Show archived** pagkatapos ng mga kategorya, na nagpapalit sa listahan ng mga naka-archive na grupo na may link na **Restore** sa bawat isa. Tingnan ang [Archiving a Group](./creating-groups.md#archiving-a-group).

May mga button sa header ng pahina para sa natitirang bahagi ng seksyon:

- **Group Health** -- Ihambing ang pagiging miyembro at attendance sa lahat ng grupo. Tingnan ang [Groups Health](./groups-health.md). Kailangan ang **View Group Members**.
- **pending requests** (halimbawa, "2 pending requests") -- Lumalabas para sa mga may **Edit Group Members** kapag may mga taong naghihintay na sumali sa grupo. Tingnan ang [Group Join Requests](./group-join-requests.md#for-administrators).
- **Share** -- Kumuha ng link at QR code para sa public groups page ng iyong simbahan. Tingnan ang [Sharing a Group Link](./creating-groups.md#sharing-a-group-link).
- **Export** -- I-download ang listahan ng mga grupo bilang CSV file (`groups.csv`). May isang hilera bawat grupo ito, na may mga column tulad ng **Name**, **Category**, **Campus Id**, **Join Policy**, **Meeting Time**, **Meeting Location**, **Labels**, **Label Count**, **Member Count**, at **Tags**, kasama ang iba pang setting ng grupo. Kailangan ang **Edit Groups**.
- **Add Group** -- Gumawa ng grupo. Tingnan ang [Creating Groups](./creating-groups.md). Kailangan ang **Edit Groups**.

:::info
Mga regular na grupo lamang ang nakalista rito. Ang mga serving team at ministry ay pinamamahalaan mula sa [Serving](../serving/index.md), at ang [mga confidential na grupo](./creating-groups.md#configuring-group-settings) ay nakatago sa sinumang hindi miyembro maliban kung mayroon silang **View Group Members**, **Edit Groups**, o **View People**.
:::

## Ano ang Maaari Mong Gawin {#what-you-can-do}

Narito ang maaari mong magawa sa seksyong Groups:

1. **Gumawa at mag-ayos ng mga grupo** -- Magdagdag ng bagong grupo sa loob ng mga kategorya para maipakita ang istruktura ng iyong simbahan. Tingnan ang [Creating Groups](./creating-groups.md).

2. **Alamin ang paligid ng isang grupo** -- Ipinapakita ng pahina ng bawat grupo ang mga detalye at status flag nito, ang mga aksyon nito, at buod ng mga miyembro, sesyon, calendar, form, tala, at kalusugan nito. Tingnan ang [The Group Page](./group-page.md).

3. **Pamahalaan ang mga miyembro ng grupo** -- Magdagdag at mag-alis ng miyembro, magtalaga ng mga lider, at makipag-usap sa iyong mga grupo. Tingnan ang [Group Members](./group-members.md).

4. **Mag-iskedyul ng mga event** -- Maaaring magkaroon ng sariling calendar ang bawat grupo para sa mga pagpupulong, event, at paulit-ulit na aktibidad. Tingnan ang [Group Calendar](./group-calendar.md).

5. **Pamahalaan ang mga join request** -- Kapag gumagamit ang grupo ng **Request** na join policy, rebyuhin at aprubahan o tanggihan ang mga papasok na request sa pagiging miyembro mula sa mga taong gustong sumali. Tingnan ang [Group Join Requests](./group-join-requests.md).

6. **Magtala ng attendance** -- Ang mga grupong sumusubaybay ng attendance ay may mga sesyon kung saan mo minamarkahan kung sino ang dumating, nagpi-print ng roll sheet, at nag-e-export ng resulta. Tingnan ang [Recording Attendance](../attendance/recording-attendance.md).

7. **Mag-export ng datos ng grupo** -- I-download ang listahan ng miyembro ng alinmang grupo bilang CSV file para sa mga spreadsheet o mailing. Tingnan ang [Group Members](./group-members.md#exporting-group-data) para sa mga tagubilin sa pag-export.

8. **Tingnan ang kalusugan ng grupo** -- Makita ang paglago ng pagiging miyembro, churn, at attendance ng bawat grupo sa iisang table. Tingnan ang [Groups Health](./groups-health.md).

## Sino ang Puwedeng Gumawa ng Ano {#who-can-do-what}

Ipinapakita ng B1 Admin ang bawat button sa mga taong pinapayagan ng kanilang role. Sa madaling sabi: minamanage ng **Edit Groups** ang mismong mga grupo (magdagdag, mag-edit, mag-duplicate, mag-archive, mag-delete, mag-export); sakop ng **View Group Members** at **Edit Group Members** ang pagtingin at pagbabago kung sino ang nasa grupo, pag-apruba ng join request, at pag-email o pag-notify sa mga miyembro; sakop ng **Edit Attendance** at **View Attendance** ang mga sesyon; at ang mga lider ng grupo ay may leader notes, naka-link na form, at pag-print ng roster para sa sarili nilang mga grupo. Nasa [The Group Page](./group-page.md#who-can-do-what) ang buong talaan.

## Pagsisimula {#getting-started}

Para mapuntahan ang Groups, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas ng B1 Admin), i-expand ang **People**, at i-click ang **Groups**. Makikita mo ang lahat ng umiiral mong grupo, na maaari mong i-filter ayon sa kategorya.

:::tip
Kung nagsisimula ka pa lang, magsimula sa paggawa ng ilang kategoryang tumutugma sa istruktura ng iyong simbahan (halimbawa, "Ministries," "Small Groups," "Committees"). Pagkatapos, magdagdag ng mga indibidwal na grupo sa bawat kategorya. Tingnan ang [Creating Groups](./creating-groups.md) para sa hakbang-hakbang na gabay.
:::

:::info
Kailangang umiral na muna ang mga miyembro ng grupo sa iyong [People](../people/adding-people.md) directory bago sila maidagdag sa grupo. Kung ngayon mo lang sine-set up ang B1, [i-import ang datos ng iyong mga miyembro](../people/importing-data.md) bago gumawa ng mga grupo.
:::

---
title: "Live Check-in"
description: "Pangasiwaan ang check-in habang may serbisyo sa B1 Admin: tingnan ang bilang ng tao at staffing ng bawat silid, mag-page ng magulang, ilipat ang bata sa ibang silid, suriin ang mga pickup, mag-print ng evacuation roster, at pamahalaan ang mga nakarehistrong check-in station."
---

# Live Check-in

<div class="article-intro">

**Live Check-in** ang supervision desk para sa serbisyong kasalukuyang nagaganap. Ipinapakita nito ang bilang ng tao sa bawat silid, ang kapasidad, at ang staffing ng mga boluntaryo para sa isang serbisyo, na nire-refresh kada 15 segundo. Pinapayagan nitong mag-page ng magulang, ilipat ang bata sa ibang silid, itama ang uri ng check-in, magpadala ng emergency broadcast, suriin ang mga pickup ngayong araw, at mag-print ng evacuation roster. Ang tab na **Stations** naman ang namamahala sa mga check-in tablet na nakarehistro sa iyong simbahan.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up muna ang iyong [mga serbisyo, oras ng serbisyo, at silid](setup.md) at ang iyong [mga check-in kiosk](check-in.md)
- Para mabuksan ang Live Check-in, kailangan mo ng **View People** at **View Attendance** o **Edit Attendance**. Para sa pag-page, paglipat ng silid, pagtatama ng uri, at emergency broadcast, kailangan ng **Edit Attendance**. Para sa tab na **Stations**, kailangan ng **Edit Church Settings**. Tingnan ang [Roles & Permissions](../settings/roles-permissions.md)
- Kailangan ng pag-page at ng emergency broadcast ang nakakonektang texting provider -- tingnan ang [Page-a-Parent at Emergency Broadcast](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Pagbubukas ng Live Check-in {#opening-live-check-in}

1. Buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), i-expand ang **People**, at i-click ang **Attendance**.
2. I-click ang **Live Check-in** sa kaliwang column.
3. Piliin ang serbisyo sa dropdown na **Service**. Ang mga serbisyong may campus ay ipinapakita ang campus pagkatapos ng pangalan (halimbawa, "Sunday Morning · North Campus"). Ang unang serbisyo ang awtomatikong napipili kapag bumukas ang pahina.

Ipinapakita ng linyang katabi ng dropdown kung kailan huling **Updated** ang datos. Kusang nire-refresh ng pahina ang sarili nito kada 15 segundo; i-click ang **Refresh** para ma-update ito agad. I-click ang back link na **Attendance** para bumalik sa lingguhang buod.

Ang mga tab sa itaas ng pahina ay **Rooms**, **Recent families**, **Pickup history**, **Evacuation roster**, at **Stations**. Ang lahat ng tab maliban sa **Stations** ay nagpapakita lamang ng napiling serbisyo, para sa araw na ito.

:::warning
Kung hindi ma-load ang pahina, ipapakita nito ang **Attendance unavailable. Refresh before using this roster.** Huwag umasa sa lumang listahan sa panahon ng emergency -- i-click ang **Refresh** o gamitin ang iyong papel na backup.
:::

## Mga Silid {#rooms}

Ang tab na **Rooms** ay nagbubukas na may bilang ng mga taong **present** (lahat ng nag-check in sa serbisyo at hindi pa nakukuha, bawat isa ay binibilang nang isang beses) at isang chip na may bilang ng mga **volunteers**. Sa ibaba nito ay may card para sa bawat silid na nakaiskedyul para sa serbisyo:

- **N here** -- mga taong nasa silid na ito para sa napiling serbisyo na hindi pa nakukuha.
- **Closed**, **Full**, **N spots left**, o **No limit** -- ang status ng silid kaugnay ng [kapasidad](checkin-safety.md#room-capacity-and-closing-a-room) nito. Napupuno ang bar habang papalapit sa kapasidad at nagiging pula kapag puno na.
- Linya ng staffing gaya ng "14 total / 15 · 2 volunteers · 1:5 · Need 1 more". Binibilang ng **Total** ang lahat ng nag-check in sa silid ngayong araw sa lahat ng serbisyo, at iyon ang ginagamit ng limitasyon ng kapasidad. Ang **1:5** ay ang [volunteer ratio](checkin-safety.md#volunteer-ratios) ng silid, at lumilitaw ang **Need N more** sa pula kapag kulang ang silid sa ratio o sa minimum na bilang ng boluntaryo.

I-click ang card ng silid para makita ang roster nito. I-type sa **Find a person** para mag-filter ayon sa pangalan, i-click ang **Group settings** para buksan ang grupo ng silid, o i-click ang **All rooms** para bumalik.

Ipinapakita ng bawat row ng tao ang pangalan, ang silid at oras ng serbisyo, ang uri ng check-in, at ang oras ng check-in. Ang mga may **Edit Attendance** ay may tatlong button sa bawat row: **Page parent**, **Move room**, at **Correct type**.

### Pag-page sa Magulang {#paging-a-parent}

1. I-click ang **Page parent** sa row ng bata.
2. I-type ang **Message** (hanggang 480 na character). Mapupunta ang mensahe sa mga karapat-dapat na adult sa sambahayan ng bata.
3. I-click ang **Send page**.

May note sa itaas ng pahina na nag-uulat ng resulta, halimbawa "Sent to 2 phones · 0 failed · 1 skipped". Nilalaktawan ang mga taong nag-opt out sa text o walang mobile number. Kung ipinapakita ng pahina ang **Delivery unconfirmed. Check texting status before sending again.**, tingnan muna ang iyong texting provider bago magpadala ulit, para hindi makatanggap ng doble ang mga magulang.

### Paglipat ng Bata sa Ibang Silid {#moving-a-child-to-another-room}

1. I-click ang **Move room** sa row ng tao.
2. Kung naka-check in ang tao sa higit sa isang oras ng serbisyo, piliin kung alin ang babaguhin sa ilalim ng **Current room**.
3. Piliin ang **Destination**. Tanging mga silid na nagpupulong sa parehong oras ng serbisyo ang nakalista; hindi maaaring piliin ang mga silid na may markang **Closed** o **Full**.
4. Suriin ang edad at grade ng bata laban sa destination na silid, at i-click ang **Confirm move**.

Nananatili ang orihinal na check-in at pickup code sa paglipat. Kinukumpirma ng pahina ang paglipat sa pamamagitan ng **Room updated. Reprint the corrected label at the station.** -- i-reprint ang mga label ng bata mula sa Assisted Check-in o Checkout station (tingnan ang [Reprinting Labels](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

Muling sinusuri ng server ang kapasidad at staffing ng boluntaryo ng destination bago i-save. Kung napuno na ang silid o kulang na sa boluntaryo, ipapakita ng dialog ang **Change unconfirmed. Refresh the roster and check capacity and staffing.** at walang mababago.

### Pagtatama ng Uri ng Check-In {#correcting-a-check-in-type}

Kung nag-check in ang isang tao sa maling [uri](checkin-safety.md#check-in-types) -- halimbawa, isang boluntaryong nag-check in bilang member -- i-click ang **Correct type**, piliin ang tamang uri (**member**, **guest**, o **volunteer**) sa ilalim ng **Correct type**, at i-click ang **Save correction**. Nakakaapekto ang uri sa staffing ng boluntaryo at sa bilang ng guest ng silid.

Mga taong naka-check in pa lamang ang maaari mong baguhin. Kung nakuha na ang tao habang bukas ang dialog, ipapakita nito ang **This visit is no longer active.**

## Emergency Broadcast {#emergency-broadcast}

Ang button na **Emergency broadcast** sa itaas ng pahina (pula) ay nagte-text sa bawat karapat-dapat na adult ng sambahayan na may aktibong check-in sa napiling serbisyo. Kailangan nito ang **Edit Attendance** at makikita lamang sa mga tab na **Rooms**, **Recent families**, at **Evacuation roster** kapag may taong naka-check in.

1. Tiyaking tama ang serbisyong napili sa dropdown na **Service**.
2. I-click ang **Emergency broadcast**.
3. I-type ang **Message** (hanggang 480 na character).
4. I-type ang **SEND** sa field na **Type SEND to confirm**. Mananatiling naka-disable ang button na **Send broadcast** hangga't hindi mo ito nagagawa.
5. I-click ang **Send broadcast**. Iuulat ng pahina kung ilang telepono ang napadalhan, ilan ang pumalya, at ilan ang nilaktawan.

:::warning
Gamitin lamang ang broadcast sa tunay na emergency, gaya ng evacuation, lockdown, o malakas na bagyo. Mapupunta ito sa bawat sambahayan na may taong naka-check in pa rin sa serbisyo.
:::

## Mga Kamakailang Pamilya {#recent-families}

Inilalista ng tab na **Recent families** ang lahat ng naka-check in pa rin sa serbisyo, pinagpangkat ayon sa sambahayan, at ang pinakabagong check-in ang nasa itaas. Gamitin ang **Find a person** para mag-filter ayon sa pangalan. Lumilitaw sa bawat row ang parehong button na **Page parent**, **Move room**, at **Correct type**.

## Kasaysayan ng Pickup {#pickup-history}

Inilalista ng tab na **Pickup history** ang lahat ng nakuha mula sa napiling serbisyo, pinakabago ang nasa itaas. Nagdaragdag ang bawat row ng **Picked up by** na may pangalan ng adult na kumuha at oras ng checkout. Ang mga pickup na naitala gamit ang staff override ay nagpapakita ng **OVERRIDE:** bago ang pangalan (tingnan ang [Verifying Who Is Picking Up](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- I-type sa **Find child or collecting adult** para maghanap ayon sa pangalan ng bata o ng adult.
- Pumili ng **Pickup date** para tingnan ang naunang araw. Hihinto sa awtomatikong pag-refresh ang listahan habang tinitingnan mo ang napiling petsa.

## Evacuation Roster {#evacuation-roster}

Inilalista ng tab na **Evacuation roster** ang lahat ng naka-check in sa napiling serbisyo na hindi pa nakukuha, nakaayos ayon sa silid at pagkatapos ayon sa pangalan, kasama ang silid, oras ng serbisyo, at uri ng check-in ng bawat tao. Ipinapakita ng heading ang bilang, halimbawa "42 people · Sunday Morning".

- I-click ang **Freeze roster** para hindi magbago ang listahan habang ginagawa mo ito. Magbabago ang linya sa tabi ng dropdown na **Service** sa **Frozen**. I-click ang **Resume live** para bumalik sa live na listahan.
- I-click ang **Print roster** para i-print lamang ang listahan, na may checkbox sa tabi ng bawat pangalan at header na nagpapakita ng serbisyo, oras, at bilang ng tao.

Suriin ang bawat tao laban sa aktuwal na bilang ng taong nasa lugar. Ang roster ay para lamang sa napiling serbisyo, kaya mag-print ng isa para sa bawat serbisyong tumatakbo.

## Stations {#stations}

Lumilitaw ang tab na **Stations** para sa mga may **Edit Church Settings**. Inilalista nito ang bawat check-in tablet na [nakarehistro bilang managed station](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) sa B1 Checkin, kasama ang pangalan nito, mode (**Self Check-in**, **Assisted Check-in**, o **Checkout**), ID, at oras ng **Last contact**. Nire-refresh ang listahan kada 30 segundo. Kung walang nakarehistrong tablet, ipapakita nito ang **No registered stations.**

- **Configure** -- bubukas ang **Configure station**, kung saan mo mababago ang **Station name** (hanggang 60 na character) at ang **Station mode**. I-click ang **Save**. Kukunin ng tablet ang pagbabago sa susunod nitong check-in sa server, mga kada 15 segundo, at babalik sa start screen para sa bago nitong mode.
- **Revoke** -- magtatanong ng "Revoke *station name*?" at magbababala na **This device will lose access and must be registered again.** I-click ang **Revoke access**. Magla-log out ang tablet sa susunod nitong check-in sa server.

:::tip
Tapusin muna ang anumang check-in na kasalukuyang ginagawa at linisin ang waiting list ng tablet bago baguhin ang mode ng station. I-revoke ang station kapag itinabi o pinalitan mo na ang tablet -- ang pag-log out lamang sa tablet ay hindi nag-aalis ng rehistro nito.
:::

Kung hindi makumpirma ang pagbabago, ipapakita ng dialog ang **Could not verify the change. Refresh the list.**

## Mga Kaugnay na Artikulo {#related-articles}

- [Attendance](index.md) -- ang lingguhang buod at ang mga listahan ng silid na **Today**
- [Check-In Safety](checkin-safety.md) -- kapasidad, volunteer ratio, uri ng check-in, at mga taong puwedeng kumuha ng bata
- [Admin Settings and Kiosk PIN](../../b1-checkin/getting-started/admin-settings.md) -- mga station mode at pagpaparehistro ng station sa tablet
- [Checking Out & Child Safety](../../b1-checkin/check-in/checking-out.md) -- ang bahagi ng kiosk sa pickup
- [Children's Check-In Guide](../guides/childrens-checkin.md)

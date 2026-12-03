---
title: "Mga Kuwarto, Resource at Pag-iiskedyul"
description: "I-set up ang mga kuwarto, kagamitan, blockout, at event template sa B1 Admin para makahiling ng booking ang mga grupo at ma-approve mo ang mga ito para maiwasan ang dobleng booking."
---

# Mga Kuwarto, Resource at Pag-iiskedyul

<div class="article-intro">

Hinahayaan ka ng Rooms at Resources na subaybayan ang mga espasyo at kagamitan ng iyong simbahan na maaaring i-book. Kapag gustong gamitin ng isang grupo o team ang kuwarto o humiram ng resource para sa isang event, maaari nilang hilingin ito sa pamamagitan ng B1 -- at maaari mong aprubahan o tanggihan ang mga kahilingang iyon para maiwasan ang dobleng booking.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- Kailangan mo ang **Edit Content** permission
- I-set up ang [mga grupo](../groups/creating-groups.md) na ang mga miyembro ay magsusumite ng mga kahilingan sa booking

</div>

## Pagbubukas ng Rooms & Resources {#opening-rooms--resources}

Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Calendars**, at i-click ang **Rooms & Resources** (o pumunta sa **/calendars/rooms**). May apat na tab ang pahina: **Rooms**, **Resources**, **Blockouts**, at **Templates**. Nagbabago ang add button sa itaas ng pahina ayon sa napiling tab (**Add Room**, **Add Resource**, **Add Blockout**, o **Add Template**), at sinasala ng kahon na **Find** ang kasalukuyang listahan: mga kuwarto at resource ayon sa pangalan o kategorya, mga blockout ayon sa kung ano ang sakop ng mga ito o sa dahilan, at mga template ayon sa pangalan ng template o title ng event. Ipinapakita ng linyang gaya ng *3 of 12 rooms* kung ilan ang tumutugma, kasama ang button na **Clear** para i-reset ang paghahanap at anumang filter ng kategorya.

Kapag na-click ang **Add**, bubukas ang form sa ibaba ng listahan; kapag na-click ang **Edit** sa isang row, bubukas ito sa itaas ng listahan. May mga button na **Save** at **Cancel** ang bawat form, at may **Delete** din ang mga na-save na item, na nagtatanong muna ng kumpirmasyon.

## Mga Kuwarto {#rooms}

Ang mga kuwarto ay pisikal na espasyong maaaring i-reserve kasabay ng mga calendar event -- isang santuwaryo, fellowship hall, silid-aralan, at iba pa.

### Pagdaragdag ng Kuwarto {#adding-a-room}

1. Sa **Rooms** tab, i-click ang **Add Room** sa itaas ng pahina.
2. Ilagay ang **Room Name**.
3. Opsyonal na itakda ang **Capacity** (pinakamaraming bilang ng tao) at **Description**. Parehong lumalabas sa tabi ng kuwarto kapag pumipili ang mga tao ng kuwarto para sa event. Maaari ka ring pumili o mag-type ng **Category** (halimbawa Sanctuary, Kitchen, o AV). Ang mga kuwartong may parehong kategorya ay pinagpapangkat sa ilalim ng isang heading kapag pumipili ang mga tao ng kuwarto para sa event, at nagiging filter ang kategorya sa pahinang ito.
4. Magtakda ng **Approval Group** kung kailangan ng pirma sa mga booking. Awtomatikong naaaprubahan ang mga booking na ginawa ng mga miyembro ng grupong iyon; ang booking ng iba ay maghihintay bilang **Pending** hanggang maaprubahan ito sa [Approvals](./approvals.md) page, at makakatanggap ng email ang mga miyembro ng grupo tungkol sa mga bagong kahilingan. Iwanan sa **No approval needed** para awtomatikong maaprubahan ang bawat booking.
5. I-click ang **Save**.

Ipinapakita ng listahan ng Rooms ang **Room Name**, **Category**, **Capacity**, at **Approval Group** ng bawat kuwarto. Kapag may kategorya ang alinmang kuwarto, may lalabas na filter chip para sa bawat kategorya sa ilalim ng mga tab, kasama ang bilang nito, halimbawa *Classroom (6)*, pinakaginagamit muna; i-click ang isa para ipakita lamang ang mga kuwarto ng kategoryang iyon, at i-click itong muli para ipakita silang lahat. Nabubura ang filter ng kategorya kapag lumipat ng tab. Ang mga kuwartong naka-off ay may badge na **Inactive** sa tabi ng pangalan nila.

### Pag-edit o Pagbura ng Kuwarto {#editing-or-deleting-a-room}

I-hover ang isang kuwarto at i-click ang **Edit**, gawin ang mga pagbabago, at i-click ang **Save**. Gamitin ang **Delete** para permanenteng alisin ang kuwarto. Ang pagbura ng kuwarto ay nag-aalis din ng mga booking request nito, kaya hindi na ito lumalabas sa pahinang [Approvals](./approvals.md).

Kung sarado ang isang kuwarto nang ilang panahon -- renovation, season, o walang nakatakdang petsa ng pagbabalik -- i-off ang switch na **Active** nito at i-click ang **Save** sa halip na burahin ito. Pinananatili ng inactive na kuwarto ang mga detalye nito at bawat nakaraang booking, ngunit hindi na ito lumalabas sa mga listahan ng kuwarto kapag may nagsisiskedyul ng event o humihiling ng kuwarto. I-on muli ang switch para maging available ulit ito sa pag-book. Mas mainam ang blockout kapag sarado ang kuwarto sa partikular na mga petsa, dahil nananatili ang kuwarto sa listahan at nagbababala ito tungkol sa mga booking sa mga petsang iyon.

## Mga Resource {#resources}

Ang mga resource ay mga gamit na maaaring i-book kasama ng isang event -- AV equipment, projector, upuan, van, at iba pa.

### Pagdaragdag ng Resource {#adding-a-resource}

1. I-click ang **Resources** tab, pagkatapos ang **Add Resource**.
2. Ilagay ang **Resource Name** at opsyonal na **Description** at **Category**. Pinagpapangkat ng kategorya ang resource sa ilalim ng isang heading kapag pumipili ang mga tao ng resource para sa event, katulad ng ginagawa nito para sa mga kuwarto.
3. Itakda ang **Quantity** na mayroon ka (halimbawa, 3 projector). Isa ang nakukuha ng bawat event bilang default; kapag higit sa isang unit ang resource, nagpapakita ang event editor ng kahon na **Quantity** para makapag-book ang isang event ng ilan, at nagbababala ang B1 kapag mas maraming booking ang mga event sa parehong oras kaysa sa dami mo.
4. Magtakda ng **Approval Group** kung may kailangang pumirma sa paghiram ng resource. Pareho itong gumagana sa mga kuwarto.
5. I-click ang **Save**.

Ipinapakita ng listahan ng Resources ang **Resource Name**, **Category**, **Quantity**, at **Approval Group**, kasama ang parehong category chip ng mga kuwarto. I-edit o burahin ang resource sa parehong paraan ng kuwarto. Mayroon ding switch na **Active** ang resource: i-off ito para alisin ang resource sa mga listahan ng resource nang hindi nawawala ang mga detalye o nakaraang booking nito.

## Mga Blockout {#blockouts}

Pinipigilan ng mga blockout ang pag-book ng mga kuwarto o resource sa ilang partikular na oras -- para sa renovation, nakalaang panahon, o maintenance.

### Pagdaragdag ng Blockout {#adding-a-blockout}

1. I-click ang **Blockouts** tab, pagkatapos ang **Add Blockout**.
2. Sa **Applies To**, pumili ng isang kuwarto, isang resource, o **All rooms & resources**.
3. Itakda ang **Start** at **End** na petsa/oras ng blockout. Hindi paganahin ang **Save** hangga't hindi lumalampas ang end sa start.
4. Opsyonal na magdagdag ng **Reason**. Ipinapakita ito sa [Availability](./availability.md) calendar bilang *Blocked: reason* (kapag walang dahilan, ang pangalan ng kuwarto o resource ang ipinapakita).
5. I-click ang **Save**.

Ipinapakita ng listahan ng Blockouts ang **Applies To**, **Start**, **End**, at **Reason**. Ang mga event na nagbu-book ng naka-blockout na kuwarto o resource ay nagpapakita ng babala ng conflict sa event editor, at ang mga nakabinbing kahilingan para sa oras na iyon ay nagpapakita ng badge na **Conflicts** sa [Approvals](./approvals.md) page. Nagbababala lamang ang blockout pero hindi nito pinipigilan ang pag-save.

## Mga Event Template {#event-templates}

Hinahayaan ka ng mga template na mag-save ng reusable na setup ng event -- title, description, haba, kuwarto, at resource -- para ang mga event na madalas mong gawin ay pareho ang pagkaka-set up sa bawat pagkakataon.

### Pagdaragdag ng Template {#adding-a-template}

1. I-click ang **Templates** tab, pagkatapos ang **Add Template**.
2. Ilagay ang **Template Name** (ipinapakita kapag pumipili ng template).
3. Punan ang **Event Title**, **Event Description**, at **Duration (minutes)** na gagamitin para sa mga bagong event.
4. Opsyonal na lagyan ng tsek ang **Rooms** at **Resources** na i-book. Parehong nakapangkat ayon sa kategorya ang mga listahan at aktibong kuwarto at resource lamang ang ipinapakita. Isang unit lang ang nakukuha ng bawat resource.
5. I-click ang **Save**.

Ipinapakita ng listahan ng Templates ang **Template Name**, **Event Title**, at **Duration (minutes)**.

Kapag gumagawa ng bagong event, piliin ang template sa **Template** box ng event editor para punan ang title, description, kuwarto, at resource, at itakda ang end time mula sa haba ng template (itakda muna ang **Start**; hindi ginagamit ang haba para sa all-day event). Ikaw pa rin ang pipili ng **Group** ng event, at maaari mong baguhin ang anumang pinunan ng template bago i-save. Lumalabas lamang ang **Template** box kapag kahit isang template ay umiiral na.

## Mga Kaugnay na Artikulo {#related-articles}

- [Availability Calendar](./availability.md) — tingnan ang lahat ng booking sa isang sulyap at mag-book ng kuwarto o resource nang direkta
- [Calendar Approvals](./approvals.md) — i-approve o tanggihan ang mga kahilingan sa booking ng kuwarto at resource
- [Creating Calendars](./creating-calendars.md) — mag-set up ng mga calendar ng event
- [Creating Groups](../groups/creating-groups.md) — mag-set up ng mga grupong maaaring mag-book ng kuwarto at resource

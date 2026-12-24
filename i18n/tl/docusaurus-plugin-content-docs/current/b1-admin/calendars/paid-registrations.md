---
title: "Mga Bayad na Registration"
description: "Mag-set up ng bayad na event registration sa B1 Admin: mga presyo ayon sa uri ng dumalo, deposito, add-on, discount code, pay later, waitlist, at pagtatala ng bayad at refund."
---

# Mga Bayad na Registration

<div class="article-intro">

Higit pa sa simpleng bilang ng dadalo ang maaaring gawin ng event registration. Maaari kang magtakda ng mga uri ng dumalo na may presyo (gaya ng Adult at Child) na may opsyonal na deposito at saklaw ng edad, mag-alok ng opsyonal na add-on na may sariling presyo at dami, gumawa ng discount code, at mangolekta ng bayad sa oras ng registration sa pamamagitan ng umiiral na giving provider ng simbahan mo. Maaaring magbayad mamaya ang mga miyembro sa pamamagitan ng cash o tseke kapag pinahintulutan mo ito, at maaaring itala ng staff ang mga bayad na iyon at magbigay ng refund mula sa roster. Kapag napuno ang event, may opsyonal na waitlist na nagpapanatili sa mga interesadong miyembro sa pila at awtomatikong inilalagay sila kapag may bakanteng puwesto.

</div>

## Training Video

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-enable muna ang registration sa event — tingnan ang [Creating Calendars](./creating-calendars.md#enabling-event-registration)
- Kailangan mo ng **Edit Content** permission para mabuksan ang mga Registrations page, **View Registrations** para makita ang roster, at **Edit Registrations** para i-save ang attendee type, selection, at discount code, magdagdag ng attendee, magtala ng bayad at refund, magpadala ng balance reminder, at mag-promote, mag-cancel, mag-restore, o magbura ng registration. Lahat ng tatlo ay nasa **Content** section ng [Roles & Permissions](../settings/roles-permissions.md).
- Para makapangolekta ng bayad online, kailangang naka-configure ang [online giving](../donations/online-giving-setup.md) ng simbahan mo (Stripe, PayPal, o Kingdom Funding). Hindi kailangan ng giving setup ang libreng event. Kung walang online giving, gumagana pa rin ang bayad na registration, pero direktang magbabayad ang tao sa simbahan — tingnan ang [Churches Without Online Giving](#churches-without-online-giving).

</div>

## Pagbubukas ng Mga Setting ng Registration

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), piliin ang **Calendars > Registrations**, at i-click ang event mo (o i-click ang event sa calendar nito at piliin ang **Manage Registrations**).
2. I-click ang **Edit settings**. Ipinapakita ng **Registration Settings** card ang mga pangunahing setting — **Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions**, at **Confirmation Message** — kasama ang **Save Settings** button.
3. Sa ibaba ng mga pangunahing setting ay tatlong accordion: **Attendee Types**, **Selections**, at **Discount Codes**. May kanya-kanyang **Save** button ang bawat isa, hiwalay sa **Save Settings**; nagbababala ang B1 kung susubukan mong umalis nang may hindi pa nase-save na pagbabago. I-click ang **Back to Registrations** para bumalik sa roster.

## Pagkopya ng Setup mula sa Ibang Event {#copying-setup-from-another-event}

Kung inuulit mo ang parehong uri ng event (taunang retreat, o VBS tuwing tag-init), kopyahin ang setup nito sa halip na ilagay muli ang bawat presyo.

1. Buksan ang registration page ng bagong event at i-click ang **Edit settings**.
2. I-click ang **Copy setup from another event** sa itaas ng **Registration Settings** card. Naka-gray out ang button habang may hindi pa nase-save na pagbabago; i-save o itapon muna ang mga ito.
3. Piliin ang event sa **Copy from**. Ipinapakita ng listahan ang bawat ibang event na naka-on ang registration, mula sa pinakabago, kasama ang petsa nito. Kung wala, sasabihin ng dialog na "No other events have registration turned on."
4. I-click ang **Copy Setup**. Kukumpirmahin ng mensaheng "Setup copied from" ang event na pinili mo, at muling ilo-load ang tatlong accordion kasama ang mga kinopyang row.

Dinadala ng kopya ang mga setting na **Capacity**, **Enable Waitlist**, **Tags**, at **Registration Questions**, kasama ang bawat attendee type (kasama ang presyo, deposito, kapasidad, at saklaw ng edad nito), selection, at discount code. Hindi kailanman kinokopya ang mga registration. Kung may attendee type o selection na kaparehong pangalan, o discount code na kaparehong code, ang umiiral na ang mananatili. Hindi kinokopya ang petsa ng pagbubukas at pagsasara ng registration, ang mga switch ng pay later at self-cancel, at ang confirmation message, kaya suriin ang mga ito bago mo buksan ang registration.

## Mga Opsyon sa Pagbabayad at Pagkansela {#payment-and-cancellation-options}

Kinokontrol ng mga setting sa **Registration Settings** card kung paano nagbabayad ang mga miyembro, kung maaari nilang kanselahin online, at kung ano ang nasa confirmation email nila. I-click ang **Save Settings** pagkatapos baguhin ang mga ito.

- **Members can cancel their own registration** -- Naka-on bilang default. Kapag pinatay mo ito, mawawala ang link na **Cancel Registration** sa page ng miyembro na [My Registrations](../../b1-church/events/my-registrations.md), kaya kailangan nilang makipag-ugnayan sa simbahan. Maaari pa ring kanselahin ng staff ang alinmang registration mula sa roster.
- **Allow pay later (cash or check)** -- Naka-off bilang default. Kapag naka-on ito, nag-aalok ang payment step ng bayad na event ng button na **Register and Pay Later** sa ilalim ng card form, kasama ang tala na "Or register now and pay by cash or check at the event." Ang registration ay ise-save bilang **pending** na may buong halaga bilang balanseng dapat bayaran. Palaging pinapayagan ng mga simbahang walang online giving ang pagbabayad mamaya (tingnan ang [Churches Without Online Giving](#churches-without-online-giving)).
- **Confirmation Message** -- Opsyonal na plain text (hanggang 2,000 character) na idinaragdag sa confirmation email ng registration, gaya ng direksyon, mga dadalhin, o meeting link. Napapanatili ang mga line break. Hindi nakakatanggap ng mensaheng ito ang mga taong sumali sa waitlist, dahil wala pa silang puwesto. I-clear ang kahon para ihinto ang pagpapadala nito.

## Mga Attendee Type {#attendee-types}

Hinahayaan ka ng mga attendee type na maningil ng magkaibang presyo para sa iba't ibang uri ng dumalo — at maglimita ng kapasidad ng bawat isa nang hiwalay.

1. Palawakin ang **Attendee Types** accordion at i-click ang **Add Type**.
2. Maglagay ng **Name** (hal. "Adult", "Child", "Student").
3. Magtakda ng **Price**. Gamitin ang 0 para sa libreng uri.
4. Opsyonal na magtakda ng **Deposit** para maningil ng mas mababa sa buong presyo sa pag-sign up (tingnan ang [Deposits](#deposits)).
5. Opsyonal na magtakda ng **Capacity** para sa uri lamang na ito (hal. 20 Child spots lang). Iwanang blangko kung walang limit bawat uri.
6. Opsyonal na magtakda ng **Min age** at **Max age**. Nasa taon ang mga edad at kasama ang mga ito, kaya kasama sa Child type na 0 hanggang 12 ang mga 12 taong gulang. Kapag tinsek ng miyembro ang miyembro ng household na ang birthdate ay pasok sa saklaw ng edad ng isang uri, pipiliin ng signup page ang uring iyon para sa kanila. Maaari pa rin nilang piliin ang ibang uri.
7. Opsyonal na itakda ang **Sort** para kontrolin ang ayos ng mga uri sa listahan.
8. I-click ang **Save**.

Para alisin ang na-save na uri, i-click ang delete icon nito at kumpirmahin ang "Remove this item? This cannot be undone."; agad itong tinatanggal. Ganoon din ang pagtanggal ng selection at discount code. Kailangan ng **Edit Registrations** permission para i-save ang attendee type, selection, at discount code.

Sa panahon ng registration, pumipili ang bawat attendee ng uri; ang mga uring ubos na ay ipinapakitang **Sold out** at hindi maaaring piliin. Ipinapakita ng roster ang uri ng bawat attendee at ang tumatakbong bilang bawat uri.

### Mga Deposito {#deposits}

Hinahayaan ng deposito ang mga tao na ireserba ang puwesto gamit ang bahagi ng presyo at bayaran ang natitira sa ibang pagkakataon. Ilagay ito sa **Deposit** box ng uri. Dapat ito ay higit sa 0 at hindi lalampas sa presyo; ipinapakita ng B1 ang "More than 0, up to the price" at hindi nito sine-save ang uring may maling deposito.

Kapag nagbayad ang isang tao online sa pag-sign up, sisingilin ang bawat attendee ng uring iyon ng deposito sa halip na buong presyo. Sinisingil pa rin nang buo ang mga selection, at hindi kailanman lalampas ang halagang sinisingil sa kabuuan pagkatapos ng anumang discount code. Ipinapakita ng payment step ang **Due today** at **Balance due later** sa ilalim ng kabuuan ng order para malaman ng nagpaparehistro kung magkano ang babayaran niya. Ang natitira ay mananatili sa registration bilang balanseng dapat bayaran, na maaaring bayaran ng miyembro mula sa [My Registrations](../../b1-church/events/my-registrations.md) gamit ang **Complete payment**, o maaari mong itala kapag nagbayad sila nang personal (tingnan ang [Recording Payments and Refunds](#recording-payments-and-refunds)).

Kapag ang deposito ay katumbas ng presyo, buong presyo ang sinisingil. Kung pipiliin ng nagpaparehistro ang **Register and Pay Later**, walang sisingilin sa pag-sign up at buong halaga ang dapat bayaran.

## Mga Selection

Ang mga selection ay opsyonal na may-presyong add-on — mga T-shirt, meal plan, upgrade ng aktibidad.

1. Palawakin ang **Selections** accordion at i-click ang **Add Selection**.
2. Maglagay ng **Name**, opsyonal na **Description**, at **Price** (ang 0 ay ipinapakitang "Free").
3. Opsyonal na magtakda ng **Capacity** (kabuuang available sa lahat ng registration) at **Max Qty** (pinakamaraming maaaring i-order ng isang registration).
4. I-click ang **Save**.

Pumipili ng dami ang mga nagpaparehistro habang nag-sign up, at binibilang ng mga kabuuan ang kapasidad para hindi kailanman lumampas sa available ang benta.

## Mga Discount Code

1. Palawakin ang **Discount Codes** accordion at i-click ang **Add Discount Code**.
2. Ilagay ang **Code** na ita-type ng mga nagpaparehistro.
3. Piliin ang **Type** — **Percent** o **Amount** — at ang **Value** nito.
4. Opsyonal na limitahan ang code gamit ang **Start Date** / **End Date**, **Min Members** (pinakamababang bilang ng attendee sa registration), at **Max Uses**.
5. I-click ang **Save**.

Ipinapakita ng bawat code ang bilang na **Uses** para makita mo kung gaano na kadalas ito nagamit. Agad na nakakatanggap ng feedback ang mga nagpaparehistro kapag nag-apply sila ng code — kasama ang malinaw na mensahe kapag nag-expire na ang code, hindi pa nagsisimula, o nangangailangan ng mas maraming attendee.

## Waitlist {#waitlist}

I-on ang **Enable Waitlist** sa Registration Settings card. Kapag walang sapat na puwesto para sa lahat sa bagong registration:

- Ang mga bagong nagpaparehistro ay inaalok ng puwesto sa waitlist sa halip na tanggihan. Kumpletuhin nila ang parehong signup (nilalaktawan ang bayad habang nasa waitlist).
- Kapag may nagkansela, ang pinakamatagal nang naghihintay na registration na kasya sa mga bakanteng puwesto ay **awtomatikong ipo-promote** at makakatanggap ng email na may nabakanteng puwesto. Kung may utang pa silang balanse, ilalagay ng email ang link papunta sa [My Registrations](../../b1-church/events/my-registrations.md) sa B1 site ng simbahan mo, kung saan maaari nilang tapusin ang bayad.
- Maaari mong i-promote nang manu-mano ang sinuman anumang oras gamit ang aksyong **Promote** sa row na nasa waitlist — kapaki-pakinabang pagkatapos mong itaas ang kapasidad ng event.

:::info
Mananatiling *pending* ang mga na-promote na registration hanggang mabayaran ang anumang balanse; kapag nabayaran ito (o walang babayaran), kukumpirmahin sila.
:::

## Ang Registration Roster {#the-registration-roster}

Sakop ng seksyong ito ang panig ng pera ng roster. Para sa list page, mga column ng roster, filter, **Add Attendee**, **Export CSV**, at ang mga aksyong cancel, restore, promote, at delete nang buo, tingnan ang [Managing Registrations](./managing-registrations.md).

Buksan ang isang event mula sa Registrations page para makita ang bawat registration. Ipinapakita ng title ng card kung ilang registration ang may hawak ng puwesto (halimbawa, *Registrations (18)*). Tanging ang pending at confirmed na registration ang binibilang; kapag may naka-waitlist na tao, idinaragdag ng title ang bilang (halimbawa, *· 3 waitlisted*), at lumalabas din ang parehong bilang sa ilalim ng capacity bar. Ang mas malaking numerong nasa itaas ng capacity bar ay nagbibilang ng **mga tao** -- lahat ng nasa bawat pending o confirmed na registration -- kaya ang pamilyang apat ay binibilang na apat. Ang capacity ay naglilimita sa mga tao, kaya ito ang numerong ihahambing dito. Ipinapakita ng table ang **Name**, **Members**, **Type** (uri ng bawat attendee), **Paid / Total** (may babala ng balanse kapag may utang pa), **Status**, at **Date**, kasama ang mga chip ng bilang bawat uri sa itaas ng table.

- I-click ang details icon ng row para buksan ang **Registration Details** dialog — ang mga miyembro kasama ang kanilang uri, ang mga selection kasama ang dami at presyo, ang paid/balance, isang **Payments** table na naglilista ng bawat bayad at refund (**Amount**, **Method**, **Kind**, **Date**), at ang mga sagot ng nagpaparehistro kapag may tanong ang event. Ipinapakitang negatibong halaga ang mga refund, at lalabas ang "No payments recorded." hanggang may maitala.
- Dina-download ng **Export CSV** ang roster na may mga column para sa mga miyembro, uri ng attendee, selection, paid/total/balance, status, at isang column para sa bawat tanong sa registration. Kung may naka-on kang filter, ang mga registration lamang na nakikita mo ang ie-export.
- Nagtatala ang **Add Attendee** ng offline o telepono na signup para sa sinumang tao sa simbahan mo. Piliin ang tao at, sa bayad na event, ang kanilang attendee type. Hindi sinisingil ang card nila: ang bayad na registration ay ise-save bilang **pending** na may buong halaga bilang balanseng dapat bayaran. Kung may online giving ang simbahan mo, maaaring bayaran ito ng tao mula sa [My Registrations](../../b1-church/events/my-registrations.md); kung wala, kolektahin ito nang personal at [itala ang bayad](#recording-payments-and-refunds). Kailangan mo ng **Edit Registrations** permission para magdagdag ng attendee. Hindi na maidadagdag muli ang taong nasa ibang aktibong registration para sa event.
- Lumalabas ang **Send Balance Reminder** kapag may utang na pera ang sinuman (tingnan ang [Sending Balance Reminders](#sending-balance-reminders)).

### Pag-filter ng Roster

Pinapaliit ng mga filter chip sa itaas ng table ang listahan. I-click ang chip para i-on ito at i-click muli para i-off; maaari mo itong pagsamahin.

- **Confirmed**, **Pending**, **Waitlisted**, at **Cancelled** -- Nagpapakita ng iisang status. Lalabas lamang ang chip kapag may kahit isang registration na may ganoong status.
- Isang chip bawat attendee type -- Lumalabas kapag higit sa isa ang uri sa event. Nagpapakita ng mga registration na may kahit isang attendee ng uring iyon.
- **Balance due** -- Nagpapakita ng mga registration na may utang pa.
- **Unanswered questions only** -- Lumalabas kapag may Registration Questions ang event. Nagpapakita ng mga registration na wala pang sagot.

Kapag walang tugma, sasabihin ng roster na "No registrations match these filters."

### Pag-edit ng Registration {#editing-a-registration}

1. I-click ang details icon ng row para buksan ang **Registration Details**, pagkatapos i-click ang **Edit**. (Hindi maaaring i-edit ang mga kinanselang registration.)
2. Baguhin ang first name, last name, o **Type** ng bawat tao (ipinapakita ng bawat uri ang presyo nito; inaalok din ang **No type**). I-click ang remove icon para alisin ang isang tao, o i-click ang **Add Person** at maghanap ng taong nasa simbahan mo para idagdag sila — hindi kasama sa paghahanap ang mga taong nasa registration na. Kailangan ng bawat tao ng first at last name.
3. Kung may selection ang event, baguhin ang **Qty** ng bawat isa, hanggang sa **Max Qty** ng selection.
4. I-click ang **Save**.

Muling kinakalkula ang kabuuan kapag nag-save ka, pero walang sinisingil o ibinabalik. Kung may natitirang balanse ang bagong kabuuan, maaaring bayaran ito ng miyembro mula sa My Registrations, o maaari kang magtala ng bayad. Kung bumaba ito sa dati nang nabayaran, magtala ng refund para sa pagkakaiba. Umiiral pa rin ang limit ng kapasidad ng uri at selection, kaya sasabihin ng B1 kung puno na ang uri o selection na napili mo.

### Pagkansela, Pagbabalik, at Pagbura

Kasama sa mga icon sa dulo ng bawat row (i-hover para makita ang mga pangalan) ang:

- **Cancel Registration** -- Minamarkahang kinansela ang registration pagkatapos mong kumpirmahin. Ine-email sa nagpaparehistro na nakansela ito, ilalabas ang puwesto nito at, kung may waitlist ang event, awtomatikong ipo-promote ang susunod na tao. Nananatili sa rekord ang mga bayad.
- **Restore** -- Lumalabas sa halip na Cancel sa kinanselang registration. Nagiging **Pending** ulit ito kung may utang pa, o **Confirmed** kung wala. Tinatanggihan ang restore, kasama ang mensahe, kung puno na ang event, puno na ang isa sa mga attendee type nito, wala nang gamit ang discount code nito, o muling nagparehistro na ang tao sa ibang registration.
- **Delete** -- Permanenteng binubura ang registration pagkatapos mong kumpirmahin. Hindi maaaring burahin ang registration na may anumang bayad: ipinapakita ng B1 ang "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."

## Pagtatala ng Bayad at Refund {#recording-payments-and-refunds}

Kapag nagbayad ang isang tao gamit ang cash o tseke, o kailangan mong ibalik ang pera, itala ito sa **Registration Details** dialog para tama ang roster at ang balanse ng miyembro. Kailangan mo ng **Edit Registrations** permission para makita ang mga button na ito.

### Pagtatala ng Bayad na Cash o Tseke

1. Sa roster, i-click ang details icon ng row para buksan ang **Registration Details**.
2. I-click ang **Record Payment**. Lumalabas lamang ang button kapag may balanseng dapat bayaran ang registration at hindi ito kinansela o nasa waitlist.
3. Ilagay ang **Amount**. Nagsisimula ito sa buong balanse at hindi maaaring lumampas sa balanseng dapat bayaran.
4. Piliin ang **Method**: **Cash**, **Check**, o **Other**. Para sa tseke, maaari mong ilagay ang **Check Number**.
5. I-click ang **Record Payment**.

Lilitaw ang bayad sa **Payments** table at bababa ang balanse. Nagiging **confirmed** ang isang **pending** na registration kapag ganap nang nabayaran.

### Pagbabalik ng Online na Bayad

Ang bawat online card payment sa **Payments** table ay may **Refund** button.

1. I-click ang **Refund** sa bayad.
2. Sa **Refund Payment** dialog, ilagay ang **Amount**. Maaari mong ibalik ang buo o bahagi ng bayad, hanggang sa hindi pa naibabalik.
3. I-click ang **Refund**.

Ibinabalik ang refund sa orihinal na card o bank account sa pamamagitan ng payment gateway mo, at hindi na ito mababawi. Kung tatanggihan ito ng gateway, walang maitatala at ipapakita ng B1 ang error.

### Pagtatala ng Refund na Cash o Tseke

Gamitin ang **Record Refund** kapag nagbabalik ka ng pera sa labas ng payment gateway mo (halimbawa, cash sa pinto o tseke mula sa simbahan).

1. Sa **Registration Details**, i-click ang **Record Refund**. Lumalabas ito kapag may anumang halagang nabayaran na ang registration.
2. Ilagay ang **Amount** (blangko ito sa simula; ipinapakita ng dialog ang **Up to** na halagang nabayaran), piliin ang **Method**, at magdagdag ng **Check Number** para sa tseke.
3. I-click ang **Record Refund**.

:::info
Ibinababa ng refund ang halagang nabayaran, kaya maliban kung ibababa mo rin ang kabuuan ng registration, tataas muli ang balanseng dapat bayaran ng halagang ibinalik. Hindi kailanman binabago ng refund ang status ng registration: kanselahin nang hiwalay ang registration kung hindi pupunta ang tao.
:::

## Pagpapadala ng Balance Reminder {#sending-balance-reminders}

Kapag may utang pa ang mga nagpaparehistro, lalabas ang **Send Balance Reminder** button sa itaas ng roster.

1. I-click ang **Send Balance Reminder**.
2. Kumpirmahin ang prompt, na nagsasabi kung ilang nagpaparehistro ang maeemail.

Ang bawat pending o confirmed na nagpaparehistrong may utang ay makakatanggap ng email na nagpapakita ng event, kabuuan nila, ang nabayaran na nila, at ang balanseng dapat bayaran, kasama ang link para magbayad mula sa [My Registrations](../../b1-church/events/my-registrations.md). Nilalaktawan ang waitlisted at kinanselang registration, at hindi maaabot ang mga taong walang email address. Nagpapakita ng mensahe kung ilang reminder ang naipadala. Hindi nagtatala ang B1 ng mga naunang reminder, kaya bawat pag-click ay nag-eemail sa lahat ng may utang pa.

## Paano Gumagana ang Pagbabayad

Dumadaan ang mga bayad sa parehong giving gateway na ginagamit na ng simbahan mo para sa mga donasyon — dumederetso ang detalye ng card sa provider at hindi kailanman dumadaan sa mga server ng B1. Palaging kinakalkula sa server ang mga presyo mula sa mga uri, selection, at discount code na naka-configure mo, kaya hindi maaaring pakialaman ng nagpaparehistro ang kabuuan. Maaaring magbayad gamit ang naka-save na card ang mga naka-log in na miyembro. Ang mga bisita ay naglalagay ng card sa checkout at dapat i-tick ang **I'm not a robot** bago magbayad.

### Mga Simbahang Walang Online Giving {#churches-without-online-giving}

Kung walang naka-set up na giving provider ang simbahan mo, maaari pa ring tumanggap ng registration ang mga bayad na event. Sinasabi ng payment step sa mga nagpaparehistro na hindi available ang online payment at maaari silang magbayad nang direkta sa simbahan, at nagse-save ang button na **Register and Pay Later** ng registration. Ise-save ito bilang **pending** na may buong halaga bilang balanseng dapat bayaran, at makikita ito sa roster na may babala ng balanse. Kapag nagbayad na sila, gamitin ang **Record Payment** sa Registration Details dialog (tingnan ang [Recording Payments and Refunds](#recording-payments-and-refunds)); kapag ganap nang nabayaran ang balanse, magiging confirmed ang registration.

## Mga Kaugnay na Artikulo

- [Creating Calendars](./creating-calendars.md#enabling-event-registration) — i-enable ang registration at ang mga pangunahing setting
- [Managing Registrations](./managing-registrations.md) — ang listahan ng Registrations, mga column ng roster, filter, export, at mga aksyon sa row
- [Online Giving Setup](../donations/online-giving-setup.md) — i-configure ang payment gateway na ginagamit sa checkout
- [Registering for Events](../../b1-church/events/registering.md) — ang nakikita ng mga miyembro kapag nagpa-sign up sila
- [My Registrations](../../b1-church/events/my-registrations.md) — kung paano nagbabayad ng balanse ang mga miyembro, sumasagot sa tanong, at nag-e-edit o nagkakansela ng registration

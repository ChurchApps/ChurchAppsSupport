---
title: "Mga Bayad na Registration"
description: "I-set up ang mga bayad na registration ng event sa B1 Admin: mga may presyong uri ng dadalo, deposito, add-on, discount code, bayad sa ibang pagkakataon, waitlist, at pagtatala ng bayad at refund."
---

# Mga Bayad na Registration

<div class="article-intro">

Maaaring lumampas ang event registration sa simpleng bilang ng dadalo. Maaari kang magtakda ng mga may presyong uri ng dadalo (gaya ng Adult at Child) na may opsyonal na deposito at saklaw ng edad, mag-alok ng opsyonal na add-on na may sariling presyo at dami, gumawa ng discount code, at mangolekta ng bayad sa oras ng registration sa pamamagitan ng umiiral na giving provider ng iyong simbahan. Maaaring magbayad ang mga miyembro sa ibang pagkakataon sa pamamagitan ng cash o check kapag pinahintulutan mo ito, at maaaring itala ng staff ang mga bayad na iyon at magbigay ng refund mula sa roster. Kapag napuno ang isang event, pinananatili ng opsyonal na waitlist ang mga interesadong miyembro sa pila at awtomatikong ipinapasok sila habang may nabakanteng puwesto.

</div>

## Training Video {#training-video}

<YouTube id="eGSZv24Dlzk" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-enable muna ang registration sa event -- tingnan ang [Creating Calendars](./creating-calendars.md#enabling-event-registration)
- Kailangan mo ng **Edit Content** permission para mabuksan ang mga Registrations page, **View Registrations** para makita ang roster, at **Edit Registrations** para i-save ang mga attendee type, pagpili, at discount code, magdagdag ng dadalo, magtala ng bayad at refund, magpadala ng balance reminder, at mag-promote, mag-cancel, mag-restore, o mag-delete ng registration. Nasa **Content** section ng [Roles & Permissions](../settings/roles-permissions.md) ang tatlong ito.
- Para makakolekta ng bayad online, kailangang [naka-configure ang online giving](../donations/online-giving-setup.md) ng iyong simbahan (Stripe, PayPal, o Kingdom Funding). Hindi kailangan ng giving setup ang mga libreng event. Kung walang online giving, gumagana pa rin ang mga bayad na registration, pero direktang magbabayad ang mga tao sa simbahan -- tingnan ang [Mga Simbahang Walang Online Giving](#churches-without-online-giving).

</div>

## Pagbubukas ng Registration Settings {#opening-registration-settings}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), piliin ang **Calendars > Registrations**, at i-click ang iyong event (o i-click ang event sa calendar nito at piliin ang **Manage Registrations**).
2. I-click ang **Edit settings**. Ipinapakita ng **Registration Settings** card ang mga pangunahing setting -- **Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions**, at **Confirmation Message** -- kasama ang button na **Save Settings**.
3. Sa ibaba ng mga pangunahing setting ay may tatlong accordion: **Attendee Types**, **Selections**, at **Discount Codes**. May kanya-kanyang button na **Save** ang bawat isa, hiwalay sa **Save Settings**; magbababala ang B1 kung susubukan mong umalis nang may hindi pa nase-save na pagbabago sa mga ito. I-click ang **Back to Registrations** para bumalik sa roster.

## Pagkopya ng Setup mula sa Ibang Event {#copying-setup-from-another-event}

Kung inuulit mo ang parehong uri ng event (isang taunang retreat, o VBS tuwing tag-init), kopyahin ang setup nito sa halip na ilagay muli ang bawat presyo.

1. Buksan ang registration page ng bagong event at i-click ang **Edit settings**.
2. I-click ang **Copy setup from another event** sa itaas ng **Registration Settings** card. Naka-gray out ang button habang may hindi pa nase-save na pagbabago; i-save o itapon muna ang mga ito.
3. Piliin ang event sa **Copy from**. Nakalista rito ang bawat ibang event na naka-on ang registration, pinakabago muna, kasama ang petsa nito. Kung wala, sinasabi ng dialog na "No other events have registration turned on."
4. I-click ang **Copy Setup**. May mensaheng nagkukumpirmang "Setup copied from" ang event na pinili mo, at muling lalabas ang tatlong accordion na may mga kopyang row.

Dinadala ng kopya ang mga setting na **Capacity**, **Enable Waitlist**, **Tags**, at **Registration Questions**, kasama ang bawat attendee type (kasama ang presyo, deposito, capacity, at saklaw ng edad nito), pagpili, at discount code. Hindi kailanman kinokopya ang mga registration. Kung ang event na ito ay may attendee type o pagpili na may parehong pangalan, o discount code na may parehong code, mananatili ang umiiral na isa. Hindi kinokopya ang petsa ng pagbubukas at pagsasara ng registration, ang mga switch ng pay later at self-cancel, at ang confirmation message, kaya tingnan ang mga ito bago mo buksan ang registration.

## Mga Opsyon sa Bayad at Pagkansela {#payment-and-cancellation-options}

Kinokontrol ng mga setting na ito sa **Registration Settings** card kung paano nagbabayad ang mga miyembro, kung maaari silang mag-cancel online, at kung ano ang sinasabi ng kanilang confirmation email. I-click ang **Save Settings** pagkatapos baguhin ang mga ito.

- **Members can cancel their own registration** -- Naka-on bilang default. Kapag inalis mo ito, hindi na lalabas ang link na **Cancel Registration** sa [My Registrations](../../b1-church/events/my-registrations.md) page ng miyembro, kaya kailangan nilang makipag-ugnayan sa simbahan. Maaari pa ring i-cancel ng staff ang anumang registration mula sa roster.
- **Allow pay later (cash or check)** -- Naka-off bilang default. Kapag naka-on ito, nag-aalok ang payment step ng bayad na event ng button na **Register and Pay Later** sa ibaba ng card form, kasama ang tala na "Or register now and pay by cash or check at the event." Ise-save ang registration bilang **pending** na may buong halaga bilang balanseng dapat bayaran. Palaging pinahihintulutan ng mga simbahang walang online giving ang pagbabayad sa ibang pagkakataon (tingnan ang [Mga Simbahang Walang Online Giving](#churches-without-online-giving)).
- **Confirmation Message** -- Opsyonal na plain text (hanggang 2,000 character) na idinaragdag sa confirmation email ng registration, gaya ng direksyon, mga dadalhin, o meeting link. Pinananatili ang mga line break. Hindi nakakatanggap ng mensaheng ito ang mga sumali sa waitlist, dahil wala pa silang puwesto. Burahin ang laman ng kahon para huminto sa pagpapadala nito.

## Mga Uri ng Dadalo {#attendee-types}

Pinapahintulutan ka ng attendee types na maningil ng iba't ibang presyo para sa iba't ibang uri ng dadalo -- at maglagay ng hiwalay na limitasyon sa bawat isa.

1. I-expand ang **Attendee Types** accordion at i-click ang **Add Type**.
2. Ilagay ang **Name** (hal. "Adult", "Child", "Student").
3. Itakda ang **Price**. Gamitin ang 0 para sa libreng uri.
4. Opsyonal na itakda ang **Deposit** para maningil ng mas mababa sa buong presyo sa oras ng sign-up (tingnan ang [Deposits](#deposits)).
5. Opsyonal na itakda ang **Capacity** para sa uring ito lamang (hal. 20 puwesto lamang para sa Child). Iwanang blangko para walang limitasyon kada uri.
6. Opsyonal na itakda ang **Min age** at **Max age**. Nasa taon ang mga edad at kasama ang mga hangganan, kaya kasama sa Child na 0 hanggang 12 ang 12-taong-gulang. Kapag pumipili ang miyembro ng isang kasambahay na ang petsa ng kapanganakan ay akma sa saklaw ng edad ng isang uri, pipiliin ng sign-up page ang uring iyon para sa kanya. Maaari pa rin siyang pumili ng ibang uri.
7. Opsyonal na itakda ang **Sort** para kontrolin ang pagkakasunod-sunod ng mga uri sa listahan.
8. I-click ang **Save**.

Para alisin ang na-save na uri, i-click ang delete icon nito at kumpirmahin ang "Remove this item? This cannot be undone."; agad itong made-delete. Ganoon din ang pag-alis ng selections at discount codes. Ang pag-save ng attendee types, selections, at discount codes ay nangangailangan ng **Edit Registrations** permission.

Sa panahon ng registration, pumipili ang bawat dadalo ng uri; ang mga uring ubos na ay ipinapakitang **Sold out** at hindi na mapipili. Ipinapakita ng roster ang uri ng bawat dadalo at ang tumatakbong bilang kada uri.

### Mga Deposito {#deposits}

Pinapayagan ng deposito ang mga tao na i-reserve ang puwesto sa pamamagitan ng bahagi ng presyo at bayaran ang natitira sa ibang pagkakataon. Ilagay ito sa kahon na **Deposit** ng uri. Dapat itong mas malaki sa 0 at hindi lalampas sa presyo; ipinapakita ng B1 ang "More than 0, up to the price" at hindi nito sine-save ang uring may hindi wastong deposito.

Kapag may nagbayad online sa oras ng sign-up, ang bawat dadalo ng uring iyon ay sisingilin ng deposito sa halip na buong presyo. Sisingilin pa rin nang buo ang mga pagpili, at ang halagang sisingilin ay hindi kailanman lalampas sa kabuuan pagkatapos ng anumang discount code. Ipinapakita ng payment step ang **Due today** at **Balance due later** sa ilalim ng kabuuan ng order para malaman ng nagpapatala kung magkano ang dapat niyang bayaran. Ang natitira ay mananatili sa registration bilang balanseng dapat bayaran, na maaaring bayaran ng miyembro mula sa [My Registrations](../../b1-church/events/my-registrations.md) gamit ang **Complete payment**, o maaari mo itong itala kapag nagbayad siya nang personal (tingnan ang [Pagtatala ng Bayad at Refund](#recording-payments-and-refunds)).

Ang depositong katumbas ng presyo ay sisingilin ng buong presyo. Kung pipiliin ng nagpapatala ang **Register and Pay Later**, walang sisingilin sa sign-up at buong halaga ang dapat bayaran.

## Mga Pagpili {#selections}

Ang selections ay opsyonal na may presyong add-on -- mga T-shirt, meal plan, upgrade sa aktibidad.

1. I-expand ang **Selections** accordion at i-click ang **Add Selection**.
2. Ilagay ang **Name**, opsyonal na **Description**, at **Price** (ang 0 ay lalabas bilang "Free").
3. Opsyonal na itakda ang **Capacity** (kabuuang available sa lahat ng registration) at **Max Qty** (pinakamaraming maaaring i-order ng isang registration).
4. I-click ang **Save**.

Pumipili ng dami ang mga nagpapatala sa panahon ng sign-up, at binibilang ang mga kabuuan laban sa capacity para hindi kailanman maoversell.

## Mga Discount Code {#discount-codes}

1. I-expand ang **Discount Codes** accordion at i-click ang **Add Discount Code**.
2. Ilagay ang **Code** na ita-type ng mga nagpapatala.
3. Piliin ang **Type** -- **Percent** o **Amount** -- at ang **Value** nito.
4. Opsyonal na limitahan ang code gamit ang **Start Date** / **End Date**, **Min Members** (pinakamababang bilang ng dadalo sa registration), at **Max Uses**.
5. I-click ang **Save**.

Nagpapakita ang bawat code ng bilang na **Uses** para makita mo kung gaano kadalas ito nagamit. Agad na nakakatanggap ng feedback ang mga nagpapatala kapag naglagay sila ng code -- kasama ang malinaw na mensahe kapag nag-expire na ang code, hindi pa nagsisimula, o nangangailangan ng mas maraming dadalo.

## Waitlist {#waitlist}

I-on ang **Enable Waitlist** sa Registration Settings card. Kapag naabot ng event ang capacity:

- Ang mga bagong nagpapatala ay binibigyan ng puwesto sa waitlist sa halip na tanggihan. Kinukumpleto nila ang parehong sign-up (nilalaktawan ang bayad habang nasa waitlist).
- Kapag may nagkansela, ang pinakamatandang nasa waitlist na registration ay **awtomatikong ipinapasok** at tumatanggap ng email na may nabakanteng puwesto. Kung may utang pa silang balanse, ang email ay magli-link sa kanila sa [My Registrations](../../b1-church/events/my-registrations.md) sa B1 site ng iyong simbahan, kung saan maaari nilang kumpletuhin ang bayad.
- Maaari mong manu-manong ipasok ang sinuman anumang oras gamit ang aksyong **Promote** sa row na nasa waitlist -- kapaki-pakinabang pagkatapos mong dagdagan ang capacity ng event.

:::info
Ang mga naipasok na registration ay mananatiling *pending* hanggang mabayaran ang anumang balanse; kapag nabayaran (o walang babayaran), kukumpirmahin sila.
:::

## Ang Listahan ng Mga Nakarehistro {#the-registration-roster}

Buksan ang isang event mula sa Registrations page para makita ang bawat registration. Ipinapakita ng title ng card kung ilang registration ang may hawak ng puwesto laban sa capacity (halimbawa, *Registrations (18 / 20)*). Ang mga pending at confirmed na registration lamang ang binibilang; kapag may nasa waitlist, dinadagdagan ng bilang ang title (halimbawa, *· 3 waitlisted*), at lumalabas din ang parehong bilang sa ilalim ng capacity bar. Ang mas malaking numerong nasa itaas ng capacity bar ay nagbibilang ng **tao** sa halip na registration -- lahat ng nasa bawat pending o confirmed na registration -- kaya ang pamilyang apat ang tao ay binibilang na apat. Ang limitasyon ng capacity mismo ay nagbibilang pa rin ng registration. Ipinapakita ng table ang **Name**, **Members**, **Type** (uri ng bawat dadalo), **Paid / Total** (may babala ng balanse kapag may utang pa), **Status**, at **Date**, kasama ang mga count chip kada uri sa itaas ng table.

Para sa list page, ang mga column ng roster, mga filter, **Add Attendee**, **Export CSV**, at ang buong aksyong cancel, restore, promote, at delete, tingnan ang [Managing Registrations](./managing-registrations.md).

- I-click ang details icon ng isang row para buksan ang dialog na **Registration Details** -- mga miyembro kasama ang kanilang mga uri, mga pagpili kasama ang dami at presyo, bayad/balanse, at **Payments** table na naglilista ng bawat bayad at refund (**Amount**, **Method**, **Kind**, **Date**), at ang mga sagot ng nagpapatala kapag may mga tanong ang event. Lumalabas na negatibong halaga ang mga refund, at lalabas ang "No payments recorded." hanggang may maitala.
- Dina-download ng **Export CSV** ang roster na may mga column para sa mga miyembro, uri ng dadalo, selections, bayad/kabuuan/balanse, status, at isang column para sa bawat registration question. Kapag may naka-on kang filter, ang mga registration lamang na nakikita mo ang ie-export.
- Itinatala ng **Add Attendee** ang sign-up na offline o sa telepono para sa sinumang tao sa iyong simbahan. Piliin ang tao at, sa bayad na event, ang kanyang uri ng dadalo. Hindi siya sisingilin: ang bayad na registration ay nise-save bilang **pending** na may buong halaga bilang balanseng dapat bayaran. Kung may online giving ang iyong simbahan, maaaring bayaran ito ng tao mula sa [My Registrations](../../b1-church/events/my-registrations.md); kung hindi, kolektahin ito nang personal at [itala ang bayad](#recording-payments-and-refunds). Kailangan mo ng **Edit Registrations** permission para makapagdagdag ng dadalo. Hindi na maidadagdag muli ang taong nasa ibang aktibong registration para sa event.
- Lumalabas ang **Send Balance Reminder** kapag may may utang na pera (tingnan ang [Pagpapadala ng Balance Reminder](#sending-balance-reminders)).

### Pag-filter ng Roster

Pinapaliit ng mga filter chip sa itaas ng table ang listahan. I-click ang isang chip para i-on ito at i-click muli para i-off; maaari mo silang pagsamahin.

- **Confirmed**, **Pending**, **Waitlisted**, at **Cancelled** -- Ipinapakita ang isang status. Lumalabas lamang ang chip kapag may kahit isang registration na may ganoong status.
- Isang chip kada uri ng dadalo -- Ipinapakita kapag may higit sa isang uri ang event. Ipinapakita ang mga registration na may kahit isang dadalo ng uring iyon.
- **Balance due** -- Ipinapakita ang mga registration na may utang pa ring pera.
- **Unanswered questions only** -- Lumalabas kapag may Registration Questions ang event. Ipinapakita ang mga registration na wala pang sagot.

Kung walang tumugma, sinasabi ng roster na "No registrations match these filters."

### Pag-edit ng Registration {#editing-a-registration}

1. I-click ang details icon ng row para buksan ang **Registration Details**, pagkatapos i-click ang **Edit**. (Hindi maaaring i-edit ang mga nakanselang registration.)
2. Baguhin ang first name, last name, o **Type** ng bawat tao (ipinapakita ng bawat uri ang presyo nito; inaalok din ang **No type**). I-click ang remove icon para alisin ang isang tao, o i-click ang **Add Person** at hanapin ang isang tao sa iyong simbahan para idagdag siya -- hindi kasama sa paghahanap ang mga taong nasa registration na. Kailangan ng bawat tao ng first at last name.
3. Kung may selections ang event, baguhin ang **Qty** ng bawat isa, hanggang sa **Max Qty** ng selection.
4. I-click ang **Save**.

Kinakalkula muli ang kabuuan kapag nag-save ka, pero walang sinisingil o ni-refund. Kung may natitirang balanse ang bagong kabuuan, maaaring bayaran ito ng miyembro mula sa My Registrations o maaari kang magtala ng bayad. Kung bumaba ito sa halagang nabayaran na niya, magtala ng refund para sa pagkakaiba. Nalalapat pa rin ang capacity ng uri at pagpili, kaya sasabihin sa iyo ng B1 kung puno na ang uri o pagpiling pinili mo.

### Pagkansela, Pag-restore, at Pag-delete

Kasama sa mga icon sa dulo ng bawat row (i-hover para makita ang mga pangalan nito) ang:

- **Cancel Registration** -- Minamarkahan ang registration bilang cancelled pagkatapos mong kumpirmahin. Padadalhan ng email ang nagpapatala na nakansela ito, mabubuksan ang puwesto nito at, kung may waitlist ang event, awtomatikong ipapasok ang susunod na tao. Nananatili sa talaan ang mga bayad.
- **Restore** -- Lumalabas sa halip na Cancel sa nakanselang registration. Nagiging **Pending** ulit ito kung may utang pa, o **Confirmed** kung wala na. Tatanggihan ang restore, na may mensahe, kung puno na ang event, puno na ang isa sa mga uri ng dadalo nito, ubos na ang mga gamit ng discount code nito, o muling nagparehistro ang tao sa ibang registration.
- **Delete** -- Permanenteng inaalis ang registration pagkatapos mong kumpirmahin. Hindi maaaring i-delete ang registration na may anumang bayad: sinasabi ng B1 ang "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."

## Pagtatala ng Bayad at Refund {#recording-payments-and-refunds}

Kapag nagbayad ang isang tao sa pamamagitan ng cash o check, o kailangan mong ibalik ang pera, itala ito sa dialog na **Registration Details** para tama pa rin ang roster at ang balanse ng miyembro. Kailangan mo ng **Edit Registrations** permission para makita ang mga button na ito.

### Pagtatala ng Bayad sa Cash o Check

1. Sa roster, i-click ang details icon ng row para buksan ang **Registration Details**.
2. I-click ang **Record Payment**. Lumalabas lamang ang button kapag may balanseng dapat bayaran ang registration at hindi ito nakansela o nasa waitlist.
3. Ilagay ang **Amount**. Nagsisimula ito sa buong balanse at hindi maaaring lumampas sa balanseng dapat bayaran.
4. Piliin ang **Method**: **Cash**, **Check**, o **Other**. Para sa check, maaari mong ilagay ang **Check Number**.
5. I-click ang **Record Payment**.

Lalabas ang bayad sa **Payments** table at bababa ang balanse. Nagiging **confirmed** ang isang **pending** na registration kapag ganap na itong nabayaran.

### Pag-refund ng Online na Bayad

Ang bawat online na bayad sa card na nasa **Payments** table ay may button na **Refund**.

1. I-click ang **Refund** sa bayad.
2. Sa dialog na **Refund Payment**, ilagay ang **Amount**. Maaari mong i-refund ang buo o bahagi ng bayad, hanggang sa halagang hindi pa naibabalik.
3. I-click ang **Refund**.

Babalik ang refund sa orihinal na card o bank account sa pamamagitan ng payment gateway mo at hindi na ito maaaring bawiin. Kung tumanggi ang gateway, walang maitatala at ipapakita ng B1 ang error.

### Pagtatala ng Refund sa Cash o Check

Gamitin ang **Record Refund** kapag nagbabalik ka ng pera sa labas ng payment gateway mo (halimbawa, cash sa pinto o check mula sa simbahan).

1. Sa **Registration Details**, i-click ang **Record Refund**. Lumalabas ito kapag may anumang halagang nabayaran na ang registration.
2. Ilagay ang **Amount** (blangko ito sa simula; ipinapakita ng dialog ang **Up to** na halagang nabayaran), piliin ang **Method**, at idagdag ang **Check Number** para sa check.
3. I-click ang **Record Refund**.

:::info
Binabawasan ng refund ang halagang nabayaran, kaya maliban na lang kung bababaan mo rin ang kabuuan ng registration, tataas ulit ang balanseng dapat bayaran ng halagang ni-refund. Hindi kailanman binabago ng refund ang status ng registration: i-cancel nang hiwalay ang registration kung hindi na pupunta ang tao.
:::

## Pagpapadala ng Balance Reminder {#sending-balance-reminders}

Kapag may utang pa ring pera ang mga nagpapatala, lalabas ang button na **Send Balance Reminder** sa itaas ng roster.

1. I-click ang **Send Balance Reminder**.
2. Kumpirmahin ang prompt, na nagsasabi kung ilang nagpapatala ang made-email.

Bawat nagpapatalang pending o confirmed at may utang ay nakakatanggap ng email na nagpapakita ng event, kabuuan nila, kung ano na ang nabayaran nila, at balanseng dapat bayaran, kasama ang link para magbayad mula sa [My Registrations](../../b1-church/events/my-registrations.md). Nilalaktawan ang mga nasa waitlist at nakanselang registration, at hindi maaabot ang mga taong walang email address. Nagpapakita ng mensaheng nagsasabi kung ilang reminder ang naipadala. Hindi sinusubaybayan ng B1 ang mga naunang reminder, kaya bawat pag-click ay nag-e-email sa lahat ng may utang pa.

## Paano Gumagana ang Bayad {#how-payment-works}

Dumadaan ang mga bayad sa parehong giving gateway na ginagamit na ng iyong simbahan para sa mga donasyon -- dumidiretso ang detalye ng card sa provider at hindi dumadaan sa mga server ng B1. Palaging kinakalkula sa server ang mga presyo mula sa iyong naka-configure na mga uri, selections, at discount code, kaya hindi maaaring baguhin ng nagpapatala ang kabuuan. Maaaring magbayad ang mga naka-log in na miyembro gamit ang naka-save na card. Naglalagay ng card ang mga bisita sa checkout at kailangang lagyan ng check ang **I'm not a robot** bago magbayad.

### Mga Simbahang Walang Online Giving {#churches-without-online-giving}

Kung walang nakatakdang giving provider ang iyong simbahan, maaari pa ring tumanggap ng registration ang mga bayad na event. Sinasabi ng hakbang ng bayad sa mga nagpapatala na hindi available ang online payment at maaari silang magbayad nang direkta sa simbahan, at may button na **Register and Pay Later** na nagse-save ng registration. Ise-save ito bilang **pending** na may buong halaga bilang balanseng dapat bayaran, at lalabas ito sa roster na may babala ng balanse. Kapag nagbayad sila, gamitin ang **Record Payment** sa dialog na Registration Details (tingnan ang [Pagtatala ng Bayad at Refund](#recording-payments-and-refunds)); kapag ganap nang nabayaran ang balanse, makukumpirma ang registration.

## Mga Kaugnay na Artikulo {#related-articles}

- [Creating Calendars](./creating-calendars.md#enabling-event-registration) — i-enable ang registration at ang mga pangunahing setting
- [Managing Registrations](./managing-registrations.md) — ang listahan ng Registrations, mga column ng roster, filter, export, at row action
- [Online Giving Setup](../donations/online-giving-setup.md) — i-configure ang payment gateway na ginagamit sa checkout
- [Registering for Events](../../b1-church/events/registering.md) — ang nakikita ng mga miyembro kapag nag-sign up sila
- [My Registrations](../../b1-church/events/my-registrations.md) — paano nagbabayad ng balanse ang mga miyembro, sumasagot sa mga tanong, at nag-e-edit o nagkakansela ng registration

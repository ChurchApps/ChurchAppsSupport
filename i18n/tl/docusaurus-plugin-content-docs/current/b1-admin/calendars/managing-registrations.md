---
title: "Pamamahala ng mga Registration"
description: "Gamitin ang mga pahina ng Registrations sa B1 Admin para hanapin ang mga event na tumatanggap ng sign-up, basahin ang roster, i-filter ito, magdagdag ng dumalo, tingnan ang mga sagot, mag-export ng CSV, ibahagi ang link ng event, at kanselahin, ibalik, i-promote, o burahin ang mga registration."
---

# Pamamahala ng mga Registration

<div class="article-intro">

Kapag naka-on na ang registration para sa isang event, dito mo binabantayan sa mga pahina ng **Registrations** sa B1 Admin ang pagdating ng mga sign-up at pinamamahalaan ang roster. Ipinapakita ng pahina ng listahan ang bawat event na tumatanggap ng registration kasama kung gaano na ito kapuno; ang sariling pahina ng event ay nagpapakita ng bawat registration kasama ang mga tao, uri ng dumalo, bayad, at status nito, pati ang mga aksyong kailangan mo sa araw ng event at sa mga linggo bago ito.

</div>

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-on ang registration para sa kahit isang event -- tingnan ang [Enabling Event Registration](./creating-calendars.md#enabling-event-registration)
- Kailangan mo ng **View Registrations** para mabuksan ang mga pahina ng Registrations at makita ang roster. Para mabago ang alinman doon (magdagdag ng dumalo, magkansela, mag-restore, mag-promote, magbura, magtala ng bayad, magpadala ng balance reminder, o mag-edit ng mga uri ng dumalo, pagpili, at discount code), kailangan mo rin ng **Edit Registrations**. Mabubuksan din ng **Edit Content** ang mga pahina, at ito ang nagpapahintulot na baguhin ang mga setting ng registration ng event, pero hindi nito ipinapakita ang roster nang mag-isa. Nasa seksyong **Content** ng [Roles & Permissions](../settings/roles-permissions.md) ang tatlong ito. Mababasa ng lider ng grupo ng event ang roster kahit walang **View Registrations**.

</div>

## Ang Listahan ng Registrations {#the-registrations-list}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa itaas-kaliwa), palawakin ang **Calendars**, at i-click ang **Registrations** (o pumunta sa **/registrations**).
2. Inililista ng pahinang **Event Registrations** ang bawat event na naka-on ang registration sa isang table na may column na **Event**, **Date**, **Registrations**, at **Tags**. Ipinapakita ng column na **Registrations** kung ilang tao ang nakarehistro, o isang bar na `people / capacity` kapag may **Capacity** ang event; nagiging pula ang bar kapag umabot o lumampas sa capacity.
3. I-click ang **Upcoming** (ang default, pinakamalapit muna) o **Past** (pinakabago muna) para magpalit ng listahan. Lumilipat ang event sa **Past** kapag natapos na ito; ang paulit-ulit na event ay nananatiling upcoming habang may paparating pang petsa. Ang linyang nasa itaas ng table ay nagsasabi kung ilang event ang ipinapakita.
4. I-type sa **Search events** para i-filter ayon sa pamagat o tag, at i-click ang **Clear** para i-reset ito.
5. I-click ang pangalan ng event para buksan ang pahina ng registration nito.

Dinadala ka ng button na **Turn on registration** sa itaas (at ang link na **Calendars** sa tabi nito) sa mga calendar mo, dahil sa mismong event naka-on ang registration: i-click ang event sa calendar at piliin ang **Manage Registrations**. Kung wala pang event na may registration, sinasabi ng pahina ang "No events have registration enabled yet." kasama ang parehong shortcut.

## Ang Pahina ng Registration ng Event {#the-events-registration-page}

May dalawang bahagi ang pahina ng event (**/registrations/** kasunod ang id ng event).

Ang **kaliwang column** ay nagpapakita ng pamagat at petsa ng event at ng mga kontrol na ito:

- **Edit settings** -- Binubuksan ang card na **Registration Settings** kapalit ng roster. Dito mo i-on o i-off ang registration at itinatakda ang capacity, mga petsa, tanong, at presyo; tingnan ang [Enabling Event Registration](./creating-calendars.md#enabling-event-registration) at [Paid Registrations](./paid-registrations.md). I-click ang **Registrations** (o ang back link) para bumalik sa roster.
- **Event Registrations** -- Bumabalik sa pahina ng listahan.
- Isang tally na **people registered** na nagbibilang ng mga tao: ang registrant kasama ang lahat sa bawat pending o confirmed na registration, kaya ang pamilyang apat ay binibilang na apat. Kapag may **Capacity**, ipinapakita ito bilang `people / capacity` na may progress bar na nagiging pula kapag puno na. Kung may naka-waitlist, may linyang nagpapakita ng bilang, halimbawa *3 waitlisted*.
- Ang mga **Tags** ng event, kung mayroon.
- Ang seksyong **Reminders** ng event, kung saan maaari kang mag-set up at magpadala ng [event reminders](./event-reminders.md) nang hindi binubuksan ang editor ng event.

Ang **pangunahing bahagi** ay ang card na **Registrations**. Ang pamagat nito ay nagbibilang ng **mga registration**, halimbawa *Registrations (18)*. Maaaring maglaman ang isang registration ng ilang tao, kaya ihambing ang tally na **people registered** sa capacity. Tanging ang pending at confirmed na registration ang binibilang; kapag may naka-waitlist na registration, dinadagdagan ng pamagat ang *· 3 waitlisted*.

## Pagbasa ng Roster {#reading-the-roster}

Isang registration ang bawat row:

| Column | Kahulugan |
|--------|---------|
| **Name** | Lahat ng nasa registration, pinaghihiwalay ng kuwit. Ang registration na hindi ma-load ang mga tao ay nagpapakita ng **Unknown**. |
| **Members** | Ilan ang tao sa registration. |
| **Type** | Ang [mga uri ng dumalo](./paid-registrations.md#attendee-types) ng mga tao rito, kung gumagamit ng mga ito ang event. |
| **Paid / Total** | Para sa mga bayad na event, kung magkano na ang nabayaran laban sa kabuuan, na may natitirang balanse sa warning badge kapag may utang pa. |
| **Status** | **Confirmed**, **Pending** (may hawak na puwesto pero may utang pa), **Waitlisted**, o **Cancelled**. Ipinapakita rin ng waitlisted na registration ang puwesto nito sa pila, halimbawa *#2*. |
| **Date** | Ang araw na ginawa ang registration. |

Kung makita mo ang "You do not have permission to see who has registered.", humingi ng permiso sa administrator para makita ang mga registration; tingnan ang [Roles & Permissions](../settings/roles-permissions.md).

Kapag may mga uri ng dumalo ang event, ipinapakita ng mga chip sa itaas ng table kung ilang aktibong dumalo ang may bawat uri, halimbawa *Adult: 14* at *Child: 9*.

### Pag-filter {#filtering}

I-type ang **Search names** para hanapin ang isang tao sa roster. Pinapaliit ng mga filter chip sa itaas ng table ang listahan. I-click ang chip para i-on ito at i-click muli para i-off; maaari mong pagsamahin ang mga ito.

- **Confirmed**, **Pending**, **Waitlisted**, at **Cancelled** -- Ipinapakita ang isang status. Lumilitaw lamang ang chip kapag may kahit isang registration na may status na iyon.
- Isang chip bawat uri ng dumalo -- Lumilitaw kapag higit sa isang uri ang event. Ipinapakita ang mga registration na may kahit isang dumalo ng uring iyon.
- **Balance due** -- Ipinapakita ang mga registration na may utang pa. Lumilitaw lamang kapag may may utang.
- **Unanswered questions only** -- Lumilitaw kapag may **Registration Questions** ang event. Ipinapakita ang mga registration na hindi pa sumasagot.

Kung walang tumutugma, sinasabi ng roster ang "No registrations match these filters."

## Mga Aksyon sa Roster {#roster-actions}

Ang mga button sa itaas ng card na **Registrations**:

- **Send Balance Reminder** -- Lumilitaw kapag may may utang. Nagpapadala ng email sa bawat pending o confirmed na registrant na may balanse. Tingnan ang [Sending Balance Reminders](./paid-registrations.md#sending-balance-reminders).
- **Add Attendee** -- Nagre-register ng taong nag-sign up offline o sa telepono. Sa event na may mga uri ng dumalo, piliin muna ang **Type** (sinasabi ng pahina ang "Select an attendee type to continue." hanggang gawin mo ito), pagkatapos hanapin ang tao at i-click siya. Agad na sine-save ang registration nila: sa mga libreng event bilang **Confirmed**, sa mga bayad na event bilang **Pending** na may buong halaga bilang balance due (walang sinisingil). Kung puno ang event, **Waitlisted** ang tao kapag may waitlist ang event (at ina-email tungkol dito); kung hindi, makikita mo ang "This event is at capacity. There is no room for everyone on this registration." Ang taong nasa isa pang aktibong registration sa event ay hindi na muling maidadagdag.
- **Share** -- Binubuksan ang public link at QR code ng event para makapagpatala ang mga taong wala sa database mo. Tingnan ang [Sharing an Event's Link](./creating-calendars.md#sharing-an-event-link).
- **Export CSV** -- Dina-download ang file na pinangalanang `registrations-` kasunod ang pamagat ng event. May **Name**, **Members**, **Attendee Types**, **Selections** (kasama ang dami), **Paid**, **Total**, **Balance**, **Status**, **Date** ang bawat row, at isang column bawat tanong sa registration. Tanging ang mga registration na kasalukuyang nakikita ang iniexport, kaya itakda muna ang mga filter. Ang mga bisitang nagpatala nang walang person record ay nakalista bilang **Guest**.

Ang mga icon sa dulo ng bawat row (i-hover para makita ang mga pangalan):

- **Registration Details** -- Nagbubukas ng dialog na may mga taong nasa registration at kanilang mga uri, ang mga pagpili kasama ang dami at presyo, **Paid** at **Balance**, isang table na **Payments**, at ang mga sagot ng registrant kapag may tanong ang event. Mula rito, maaari mong **Edit** ang registration, **Record Payment**, **Record Refund**, o **Refund** ang online payment -- tingnan ang [Editing a Registration](./paid-registrations.md#editing-a-registration) at [Recording Payments and Refunds](./paid-registrations.md#recording-payments-and-refunds).
- **View Answers** -- Lumilitaw kapag may **Registration Questions** ang event at sumagot ang registration na ito. Binubuksan ang naisumiteng form.
- **Promote** -- Lumilitaw sa mga waitlisted na row. Kumpirmahin ang "Promote this waitlisted registrant to confirmed?" para bigyan sila ng puwesto. Ina-email ang tao na may nagbukas na puwesto; kung may utang pa sila, mananatili silang **Pending** hanggang mabayaran ito. Kung walang sapat na puwesto para sa lahat sa registration, makikita mo ang "No spot available to promote" -- itaas muna ang **Capacity**.
- **Cancel Registration** -- Nagtatanong ng "Cancel this registration?" at minamarkahan itong **Cancelled**. Nakakatanggap ang registrant ng cancellation email, napapalaya ang mga puwesto, at kung may waitlist ang event, awtomatikong ipo-promote ang susunod na mga registration na kasya. Nananatili sa talaan ang mga bayad.
- **Restore** -- Lumilitaw sa halip na Cancel sa cancelled na row. Nagiging **Pending** ang registration kung may utang pa ito o **Confirmed** kung wala na. Tumatanggi ang B1, na may mensahe, kapag wala nang sapat na puwesto para sa lahat sa event na ito, puno na ang isang uri ng dumalo rito, ubos na ang discount code nito, o nagpatala muli ang tao sa ibang registration simula noon.
- **Delete** -- Nagtatanong ng "Permanently delete this registration?" at permanenteng inaalis ito. Hindi mabubura ang registration na may anumang bayad: ipinapakita ng B1 ang "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records." Ang pagbura ay nagpapalaya rin ng puwesto para sa waitlist.

:::tip
Sa araw ng event, i-filter ayon sa **Confirmed** at **Pending** at gamitin ang **Export CSV** para sa check-in sheet, o panatilihing bukas ang pahinang ito at gamitin ang **Add Attendee** para sa mga dumarating nang walang paunang sign-up.
:::

## Mga Kaugnay na Artikulo {#related-articles}

- [Enabling Event Registration](./creating-calendars.md#enabling-event-registration) -- i-on ang registration at itakda ang capacity, mga petsa, tanong, at mensahe ng kumpirmasyon
- [Paid Registrations](./paid-registrations.md) -- mga uri ng dumalo, pagpili, discount code, bayad, refund, at balance reminder
- [Event Reminders](./event-reminders.md) -- paalalahanan ang mga registrant bago ang event
- [Registering for Events](../../b1-church/events/registering.md) -- ang nakikita ng mga miyembro kapag nagpapatala
- [My Registrations](../../b1-church/events/my-registrations.md) -- paano nagbabayad ng balanse at nagkakansela ang mga miyembro

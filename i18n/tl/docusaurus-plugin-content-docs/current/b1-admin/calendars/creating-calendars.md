---
title: "Paglikha ng mga Kalendaryo"
description: "Gumawa ng kalendaryo sa B1 Admin, ikabit ang mga grupo o mag-import ng .ics na file, at pamahalaan ang mga event, registration, at tala nito sa iisang lugar."
---

# Paglikha ng mga Kalendaryo

<div class="article-intro">

Ang paggawa ng kalendaryo sa B1 Admin ay nagbibigay-daan sa iyong bumuo ng piniling view ng mga event sa pamamagitan ng pagkakabit ng isa o higit pang grupo. Ang mga event ay pinamamahalaan ng mga lider ng grupo sa loob ng kanilang mga grupo, at ipinapakita ng iyong kalendaryo ang mga event na iyon sa iisang lugar. Ang mga admin na may edit access ay maaaring magdagdag o mag-edit ng event para sa anumang grupo. Ang mga lider ng grupo na hindi admin ay maaari lang mamahala ng event para sa mga grupong pinamumunuan nila.

</div>

## Training Video

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up ang mga [grupo](../groups/creating-groups.md) na gusto mong isama sa iyong kalendaryo
- Kailangan mo ng permiso na **Edit Content**

</div>

## Paggawa ng Bagong Kalendaryo

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Calendars**, at i-click ang **Calendars**.
2. I-click ang **Add Calendar** sa itaas ng page. Bubukas ang bagong calendar form sa ibaba ng listahan ng kalendaryo.
3. Maglagay ng **Calendar Name** (halimbawa, "Youth Ministry Events" o "Main Church Calendar").
4. I-click ang **Create** para i-save ang bagong kalendaryo.

Para palitan ang pangalan o burahin ang kalendaryo sa susunod, i-hover ang row nito sa Calendars page at i-click ang **Edit** (o i-click ang **Edit** sa detail page ng kalendaryo).

## Ang Calendar Detail Page {#the-calendar-detail-page}

Pagkatapos gumawa ng kalendaryo, i-click ang pangalan nito (o i-hover ang row nito at i-click ang **Manage Events**) para buksan ang detail page. May dalawang pangunahing bahagi ang page na ito:

- **Kaliwang column** -- Ang pangalan ng kalendaryo kasama ang mga aksyon nito (**New Event**, **Edit**, **Import .ics**, **Print**, at **Embed code**), isang link sa anumang nakabinbing approval, at ang listahang **Groups in Calendar** na nagpapakita kung aling mga grupo ang kasama sa kalendaryong ito. I-click ang **Remove** sa tabi ng grupo para alisin ito sa kalendaryo.
- **Pangunahing bahagi** -- Ang view na **Calendar Events** na nagpapakita ng mga event mula sa mga nakakabit na grupo, kasama ang mga button na **Subscribe** at **Add Group** sa itaas nito. Gamitin ang **Today**, **Back**, **Next**, at ang mga view na **Month**, **Week**, **Day**, at **Agenda** para mag-navigate. Ang bawat event ay ipinapakita sa kulay ng grupo nito. Awtomatikong pinipili ang mga kulay, at pinananatili ng grupo ang parehong kulay sa bawat kalendaryo.

I-click ang **Print** para sa naipi-print na buwan. Magsisimula ang printout sa light background logo ng iyong simbahan (mula sa [Appearance](../website/appearance.md), kung nagtakda ka nito), ang pangalan ng simbahan, at ang pangalan ng kalendaryo. Ang mga pangalan ng event ay bumababa sa mas maraming linya sa halip na putulin, at napapanatili ang mga kulay ng grupo.

## Pagkakabit ng mga Grupo

Ang mga grupong may event sa kalendaryo ay awtomatikong lumilitaw sa listahang **Groups in Calendar** sa kaliwang bahagi ng detail page.

1. I-click ang **Add Group** sa itaas ng kalendaryo para ikabit ang isang grupo rito.
2. Piliin ang grupo sa **Select a Group**. Kasama sa listahan ang bawat regular na grupo ng iyong simbahan (ang mga grupong ginawa sa pahinang [Groups](../groups/creating-groups.md)), hindi lang ang mga grupong kinabibilangan mo. Hindi nakalista ang mga serving team.
3. Piliin ang **Add all the events of the group**, o ang **Add specific events** at i-click ang bawat event na gusto mo sa maliit na kalendaryong lilitaw ("Click to add"; ang napiling event ay nagiging berde, at ang pag-click ulit dito ay nag-aalis ng pagpili). Ang mga **public** na event lang ng grupo ang iniaalok dito. Kung walang public na event ang grupo, sasabihin ng dialog na "No events found".
4. I-click ang **Save**.

Isang beses lang lumilitaw ang bawat event sa kalendaryo. Kung idaragdag mo ang buong grupo, ang mga event nito na naidagdag mo na nang isa-isa ay isasama sa entry ng grupo, at ang pagpili ng partikular na event mula sa grupong nasa kalendaryo na ay walang idaragdag na bago. Ang mga grupong idinagdag nang buo lang ang nakalista sa ilalim ng **Groups in Calendar**.

### Pag-import ng .ics na File

Gamitin ang **Import .ics** para dalhin ang mga event mula sa Google Calendar, Outlook, Apple Calendar, Planning Center, o anumang iba pang programang kayang mag-export ng `.ics` na file.

1. I-export ang kalendaryo mula sa ibang programa bilang `.ics` na file.
2. Sa calendar detail page, i-click ang **Import .ics**. Bubukas ang dialog na **Import .ics Calendar**.
3. Piliin ang **Group** kung saan dapat mapabilang ang mga na-import na event. Regular na grupo lang ang nakalista.
4. I-click ang **Choose .ics file** at piliin ang file, o i-paste ang teksto ng file sa **Or paste .ics contents here**.
5. I-click ang **Import**. Ang mensaheng tulad ng "Imported 42 events." ay nagkukumpirma ng resulta. Made-disable ang **Import** para sa file na iyon para hindi mo ito ma-import nang dalawang beses; pumili ng ibang file o grupo kung mag-i-import ulit.
6. I-click ang **Close**.

Pinananatili ng bawat event ang pamagat, paglalarawan, lokasyon, simula at wakas, all-day flag, at repeat rule nito mula sa file. Ang mga event na walang pamagat ay tatawaging "(untitled)", at hanggang 500 event ang maaaring i-import mula sa isang file. Ang mga na-import na event ay ginagawang **Public** sa napiling grupo, at idinadagdag ang grupo sa kalendaryong ito (bilang buong entry ng grupo) para agad lumabas ang mga event. Kung walang event ang file, makikita mo ang "No events found in the file."; kung hindi ito mabasa, "Import failed. Check the file contents."

:::info
Ang pag-import ay gumagawa ng totoong event sa grupo, eksaktong parang tinype ng lider ang mga ito. Para sa kalendaryong patuloy na nagbabago, ituro sa mga tao ang [subscription link](./curated-calendar.md#sharing-your-calendar) sa halip, at mag-import lang nang isang beses.
:::

### Pag-alis ng Event sa Kalendaryo

I-click ang event sa kalendaryo, pagkatapos i-click ang **Remove from Calendar**. Inaalis lang nito ang event sa kalendaryong ito -- nananatili ang event sa grupo nito. Kung nasa kalendaryo ang event dahil buong grupo ang idinagdag, ang pag-alis nito ay mag-aalis ng lahat ng event ng grupong iyon sa kalendaryong ito (mananatili pa rin ang mga event sa grupo). Para tuluyang burahin ang event, burahin ito mula sa [kalendaryo ng grupo](../groups/group-calendar.md).

:::tip
Ang pagkakabit ng mga grupo sa iyong kalendaryo ay mabisang paraan para awtomatikong pagsamahin ang mga event. Kapag nagdagdag ang lider ng grupo ng event sa kanilang [grupo](../groups/creating-groups.md), maaari itong dumaloy sa kalendaryo ng buong simbahan nang hindi ka na kailangang gumawa ng dagdag na hakbang.
:::

:::info
Kung gusto mong gumawa ng iisang kalendaryo na kumukuha ng mga event mula sa maraming grupo sa buong simbahan, tingnan ang [Curated Calendar](./curated-calendar.md) para sa mas maayos na paraan.
:::

## Pagdaragdag at Pag-edit ng mga Event {#adding-and-editing-events}

I-click ang **New Event** sa calendar detail page para magdagdag ng event, o i-click ang event sa kalendaryo at pagkatapos i-click ang **Edit** para baguhin ito. Ang form na **New Event** / **Edit Event** ay may mga sumusunod na field:

- **Group** -- Ang grupong kinabibilangan ng event. Nakalista ang mga regular na grupo; hindi nakalista ang mga serving team. Kung may [event templates](./rooms-resources.md#event-templates) ang iyong simbahan, lilitaw din ang kahong **Template**: pumili ng isa para mapunan ang **Title**, **Description**, **Rooms**, at **Resources**, at maitakda ang **End** batay sa tagal ng template (itakda muna ang **Start**; hindi isinasama ang tagal para sa all-day na event). Piliin ang **(no template)** para iwanang pareho ang form.
- **Title**
- **Event photo** -- I-click ang **Add Photo** (o ang walang laman na kahon ng larawan) para pumili o mag-upload ng larawan, na pinuputol sa malapad na 16:9 na hugis. I-click ang **Change Photo** para palitan ito, o ang **Remove Photo** para alisin. Ipinapakita ang larawan sa itaas ng page ng event sa iyong website at bilang tile nito kapag ipinapakita ng Calendar element ang **Upcoming events** (tingnan ang [Showing Events on Your Website](#showing-events-on-your-website)).
- **Description** -- Ipinapakita sa page ng event sa iyong website. Sinusuportahan ang bold text, listahan, at link.
- **Location** -- Opsyonal. Kung saan gaganapin ang event kapag hindi ito nasa isa sa mga nai-book na kuwarto mo, halimbawa "City Park, shelter 3." Ipinapakita ito sa dialog ng event sa kalendaryo, sa ilalim ng **Where** sa page ng event sa iyong website, at sa mga calendar feed at sa calendar file ng event.
- **Start** at **End**, **Repeats**, at **Visibility** (**Public** o **Private**).
- **All day** -- I-on ito para sa event na walang nakatakdang oras. Ang **Start** at **End** ay magiging date picker, at tatakbo ang event mula sa simula ng unang petsa hanggang sa wakas ng huling petsa.
- **Tags** -- Mga label na pinaghihiwalay ng kuwit, tulad ng `youth, students`. Maaaring itakda ang Calendar element sa iyong website na magpakita lamang ng event na may partikular na tag. Ito ang parehong field na **Tags** na makikita sa mga setting ng registration ng event.
- **Who can view notes** at **Who can post notes** -- Sino ang makakabasa at makakadagdag sa mga tala ng event (tingnan ang [Event Notes](#event-notes)). Piliin ang **Staff only** (default), **Group leaders** (mga lider ng grupo ng event), o **Group members** (lahat ng nasa grupo ng event, kasama ang mga lider nito).
- **Rooms** at **Resources** -- Mag-reserve ng espasyo at kagamitan para sa event. Ipinapakita ng bawat listahan ang mga aktibong kuwarto o resource lang, nakapangkat sa ilalim ng heading ng kategorya nila; ipinapakita ng kuwarto ang bilang ng upuan at paglalarawan nito sa ilalim ng pangalan (halimbawa *Seats 120 · Projector and piano*). Lagyan ng tsek ang lahat ng kailangan mo. Para sa resource na may higit sa isa ang iyong simbahan, lilitaw ang kahong **Quantity** sa ibaba ng listahan na may tala tulad ng *3 available*; ilagay kung ilan ang kailangan ng event (hindi dapat lumampas sa mayroon ka). Kapag napili na ang kuwarto o resource, maaari ka ring magdagdag ng **Setup (min before)** at **Teardown (min after)**, o i-on ang **Custom reservation window** -- tingnan ang [Booking a Room or Resource](./availability.md#booking-a-room-or-resource). May babalang nagpapakita ng anumang banggaan sa ibang booking o blockout bago mo i-save. Tingnan ang [Rooms, Resources & Scheduling](./rooms-resources.md) para sa pag-set up ng mga kuwarto at resource.
- **Reminders** -- I-expand ang seksyong ito para magpadala ng paalala bago ang event. Tingnan ang [Event Reminders](./event-reminders.md).

Kailangan ang **Group**, **Title**, **Start**, at **End** para sa bagong event, at dapat mas huli ang end kaysa sa start. I-click ang **Save**. Para burahin ang event, buksan ito sa editor at i-click ang **Delete** (ang pagbura ng paulit-ulit na event ay magtatanong kung sigurado kang burahin ang buong serye).

Ang event na hiniling ng miyembro mula sa **Request an Event** sa B1 app ay walang grupo. Kapag nag-edit ka nito (halimbawa, mula sa [Approvals](./approvals.md)), ipapakita ng **Group** ang **(no group)** at maaari mo itong i-save nang hindi pumipili ng grupo, o pumili ng grupo kung kabilang ito sa isa.

### Mga Paulit-ulit na Event {#repeating-events}

I-tsek ang **Repeats** para maulit ang event. Itakda muna ang **Start**, dahil nakabatay dito ang mga opsyon sa pag-uulit. Lilitaw ang mga field ng pag-uulit sa ibaba ng **Tags**:

- **Interval** at **Frequency** -- Gaano kadalas ito uulitin: bawat *n* na **Day**, **Week**, o **Month**. Halimbawa, ang 2 at **Week** ay kada dalawang linggo.
- Weekly -- Mga button para sa mga araw ng linggo (**S M T W T F S**). Awtomatikong pinipili ang araw ng linggo ng start date; i-click ang iba para idagdag ang mga ito.
- Monthly -- Ang kahong **On** ay nag-aalok ng **Monthly on day** *N* (parehong petsa kada buwan) o **Monthly on the** *second Tuesday* (parehong araw ng linggo kada buwan, kinakalkula mula sa start date).
- **Ends** -- **Never**, **On** isang **End Date**, o **After** ng bilang ng **Occurrences**.

Ipinapakita ng kalendaryo ang bawat petsa ng serye, at chine-check ang mga booking ng kuwarto at resource para sa banggaan sa bawat petsa. Para baguhin o alisin ang isang petsa sa susunod, tingnan ang [Changing One Date of a Recurring Event](#changing-one-date-of-a-recurring-event).

### Pagdodoble ng Event {#duplicating-an-event}

Para gumawa ng katulad na event nang hindi tinitype muli, i-click ang event sa kalendaryo at i-click ang **Duplicate**. Magbubukas ang form na **New Event**, napunan mula sa orihinal:

- Idinadagdag ang "(Copy)" sa dulo ng pamagat.
- Ang start at end ay lilipat sa petsang na-click mo. Para sa paulit-ulit na event, ang occurrence na na-click mo ang gagamitin, hindi ang unang petsa ng serye.
- Kinokopya ang paglalarawan, larawan, lokasyon, grupo, **All day**, visibility, tags, at mga setting ng notes.
- Napipili ang parehong mga kuwarto at resource, kasama ang kanilang quantity at anumang setup at teardown minutes o custom reservation window.

Hindi na inuulit ang kopya at wala itong paalala o setting ng registration. Baguhin ang kailangan mo at i-click ang **Save**. Ang mga booking ng kuwarto at resource nito ay mga bagong kahilingan, kaya ang mga nangangailangan ng approval ay mapupunta sa [Approvals](./approvals.md) tulad ng anumang booking. Walang nase-save kung isara mo ang form nang hindi nagse-save.



### Pagbabago ng Isang Petsa ng Paulit-ulit na Event {#changing-one-date-of-a-recurring-event}

Kapag nag-click ka ng petsa ng paulit-ulit na event sa kalendaryo at pagkatapos ay **Edit**, magtatanong ang pag-save o pagbura kung aling mga petsa ang babaguhin:

- **Just this date** -- Ang petsang na-click mo lang. Sa pag-save, ang petsang iyon ay magiging sarili nitong one-time na event na may iyong mga pagbabago, at mananatiling pareho ang natitirang serye. Sa pagbura, ang petsang iyon lang ang aalisin, at ang mga kuwarto at resource na ina-book ng serye ay palalayain para sa petsang iyon, para maka-book ng ibang event ang mga ito at hindi na ipapakita ng kalendaryong [Availability](./availability.md) na okupado ang mga ito.
- **This and all following dates** -- Magtatapos ang serye sa araw bago ang petsang na-click mo. Sa pag-save, ang iyong mga pagbabago ay magsisimula ng bagong serye mula sa petsang iyon; sa pagbura, aalisin ang mga natitirang petsa.
- **All dates** -- Ang buong serye, gaya ng dati.

Ipinapakita ng form ang unang petsa ng serye, pero inililipat ng **Just this date** at **This and all following dates** ang mga pagbabago mo sa oras papunta sa petsang na-click mo. Ang petsang hiwalay na hinati ay nananatili ang mga kuwarto at resource ng serye, nagkakaroon ng sarili nitong mga booking, at hindi kinokopya ang mga paalala ng serye. Kung magbubukas ka ng paulit-ulit na event nang hindi pumipili ng petsa (halimbawa, mula sa **Approvals**), magtatanong muna ang B1 para kumpirmahin, dahil ina-update ng pag-save ang bawat petsa sa serye.

### Mga Tala ng Event {#event-notes}

May sariling thread ng tala ang bawat event para sa pagpaplano at follow-up. I-click ang event sa calendar detail page; ipinapakita ng dialog ang mga detalye ng event (kasama ang **Location** nito, kung mayroon), ang mga paalala nito, at ang **Notes** nito sa ibaba, kasama ang mga button na **Edit**, **Duplicate**, **Share**, **Manage Registrations**, at **Remove from Calendar**. Mag-type ng tala at i-post ito para idagdag sa thread.

Ang staff na may permiso na mag-edit ng nilalaman o mamahala ng kalendaryo ay laging makakabasa at makakapag-post ng tala ng event. Ang mga setting na **Who can view notes** at **Who can post notes** ng event ang nagtatakda kung makakagawa rin nito ang mga lider o miyembro ng grupo ng event.

### Pagpapakita ng mga Event sa Iyong Website {#showing-events-on-your-website}

Para ilagay ang kalendaryo sa iyong website, magdagdag ng elementong **Calendar** sa isang page at piliin ang kalendaryong ito. Maaaring magpakita ang elemento ng buwanang kalendaryo o grid ng mga tile ng paparating na event, at maaaring limitahan sa mga event na may isang tag. Kapag nag-click ang mga bisita ng event, bubuksan nila ang sarili nitong page ng event. Tingnan ang [Using the Calendar element](../website/page-editor.md#using-the-calendar-element).

## Pag-enable ng Event Registration {#enabling-event-registration}

Maaari kang mag-enable ng registration para sa anumang event sa kalendaryo para makapag-sign up ang mga miyembro sa pamamagitan ng B1 website o mobile app.

1. I-click ang umiiral na event sa kalendaryo (gawin muna ito kung wala pa) at i-click ang **Manage Registrations**. Bubukas ang registration page ng event. (Ang button na **Turn on registration** sa pahinang **Registrations** ay magdadala sa iyo sa mga kalendaryo para pumili ng event.)
2. I-click ang **Edit settings**, pagkatapos i-on ang **Enable Registration** sa card na **Registration Settings**.
3. I-configure ang mga setting ng registration:
   - **Capacity** (opsyonal) -- Magtakda ng pinakamataas na bilang ng mga tao. Bawat taong nasa registration ay binibilang, kaya ang pamilyang apat ay apat na puwesto. Iwanang blangko para walang limitasyon.
   - **Registration Opens** -- Ang petsa at oras kung kailan magiging available ang registration.
   - **Registration Closes** -- Ang petsa at oras kung kailan magsasara ang registration.
   - **Tags** -- Mga label na pinaghihiwalay ng kuwit (hal., "youth, retreat, vbs") para makatulong i-kategorya ang mga event na maaaring i-register.
   - **Registration Questions** -- Opsyonal na ikabit ang isang [form](../forms/creating-forms.md) para masagot ng mga nagpaparehistro ang dagdag na tanong (mga paghihigpit sa pagkain, laki ng T-shirt, emergency contact, atbp.) bilang bahagi ng pag-sign up. Piliin ang **None** para laktawan ang mga tanong.
   - **Enable Waitlist** -- Kapag puno na ang event, papayagan ang mga dagdag na nagpaparehistro na sumali sa waitlist sa halip na tanggihan. Tingnan ang [Paid Registrations](./paid-registrations.md#waitlist).
   - **Members can cancel their own registration** -- Naka-on bilang default. I-off ito kung dapat makipag-ugnayan muna sa simbahan ang mga miyembro para magkansela.
   - **Allow pay later (cash or check)** -- Papayagan ang mga miyembro na magparehistro sa bayad na event ngayon at magbayad nang personal. Tingnan ang [Payment and Cancellation Options](./paid-registrations.md#payment-and-cancellation-options).
   - **Confirmation Message** -- Opsyonal na plain text na idinadagdag sa email ng kumpirmasyon ng registration, gaya ng direksyon o kung ano ang dadalhin.
4. I-click ang **Save Settings**.

:::tip
Mag-iiskedyul ulit ng parehong event? I-click ang **Copy setup from another event** sa itaas ng settings card para kopyahin ang capacity, waitlist, tags, tanong, uri ng attendee, selections, at discount code mula sa naunang event. Tingnan ang [Copying Setup from Another Event](./paid-registrations.md#copying-setup-from-another-event).
:::

Para sa mga bayad na event, binibigyang-daan ka ng parehong settings page na tukuyin ang mga may-presyong **Attendee Types**, opsyonal na **Selections** (mga dagdag), at **Discount Codes**, kung saan kinokolekta ang bayad sa pamamagitan ng giving provider ng iyong simbahan. Tingnan ang [Paid Registrations](./paid-registrations.md) para sa buong gabay.

Kapag naka-enable na ang registration, makikita ng mga miyembro ang button na **Register for this Event** kapag tinitingnan nila ang event sa [B1.church o sa B1 App](../../b1-church/events/registering.md). Kung may ikinabit kang form, makakakita ang mga nagpaparehistro ng hakbang na **Questions** habang nagpaparehistro, at ang kanilang mga sagot ay nase-save kasama ng kanilang registration.

:::info
Gumagana lang ang Registration Questions sa mga form na **hindi** minarkahang Restricted. Awtomatikong nilalaktawan ang restricted na form sa registration sa halip na ipakita, kaya gumamit ng unrestricted na form kapag maglalakip ng tanong sa event.
:::

### Pagbabahagi ng Link ng Event {#sharing-an-event-link}

Para mag-imbita ng mga taong wala sa database ng iyong simbahan, ibahagi ang sariling page ng event. I-click ang event sa kalendaryo at i-click ang **Share**, o i-click ang **Share** sa registration page ng event. Nagpapakita ang dialog ng link ng event at QR code: i-click ang icon ng kopya para kopyahin ang link, o i-click ang **Download PNG** para i-save ang QR code para sa flyer o slide. Ang sinumang may link ay makakakita ng event, maidadagdag ito sa kanilang kalendaryo, at, kapag naka-on ang registration, makakapagparehistro bilang bisita gamit lang ang pangalan at email.

Mananatiling wala sa site calendar mo ang isang **Private** na event pero maibabahagi pa rin ito kapag naka-on na ang registration. Ang private na event na walang registration ay walang public page, kaya walang button na **Share** dito.

Sa B1 App, ang mga event sa kalendaryo ng grupo ay may link na **Share** na nagbubukas ng share sheet ng telepono na may parehong link.

### Pamamahala ng mga Registration

Sa Jump menu, piliin ang **Calendars > Registrations** para makita ang bawat event na naka-enable ang registration at kung gaano ito kapuno, pagkatapos i-click ang isang event para pamahalaan ang listahan nito: magdagdag ng attendee, mag-filter ayon sa status o uri, tingnan ang mga sagot, mag-export ng CSV, at magkansela, magbalik, mag-promote, o magbura ng mga registration. Kailangan ng listahan ang permiso na **View Registrations**, at ang pagbabago nito ay nangangailangan ng **Edit Registrations**. Tingnan ang [Managing Registrations](./managing-registrations.md) para sa buong gabay at [Paid Registrations](./paid-registrations.md) para sa mga bayad at refund.

:::tip
Gamitin ang progress bar ng kapasidad sa pahinang Registrations para subaybayan kung gaano kabilis napupuno ang mga event. Nagiging pula ang bar kapag umabot o lumampas na sa kapasidad ang event.
:::

## Mga Susunod na Hakbang

- [Curated Calendar](./curated-calendar.md) -- Gumawa ng kalendaryong kumukuha mula sa maraming grupo
- [Managing Registrations](./managing-registrations.md) -- Pamahalaan ang listahan: magdagdag ng attendee, mag-filter, mag-export, magkansela, magbalik, at mag-promote
- [Paid Registrations](./paid-registrations.md) -- Mga uri ng attendee, add-on selections, discount code, bayad, at waitlist
- [Event Reminders](./event-reminders.md) -- Magpaalala sa mga miyembro ng grupo o nagparehistro bago ang event
- [Event Registration Guide](../guides/event-registration.md) -- Hakbang-hakbang na gabay sa pag-set up ng registration ng event
- [Calendars Overview](./index.md) -- Bumalik sa pangkalahatang-ideya ng mga kalendaryo

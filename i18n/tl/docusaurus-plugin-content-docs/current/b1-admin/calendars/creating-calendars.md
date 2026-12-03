---
title: "Paggawa ng Calendar"
description: "Gumawa ng calendar sa B1 Admin, ikonekta ang mga grupo o mag-import ng .ics file, at pamahalaan ang mga event, registration, at notes nito mula sa iisang lugar."
---

# Paggawa ng Calendar {#creating-calendars}

<div class="article-intro">

Ang paggawa ng calendar sa B1 Admin ay nagbibigay-daan sa iyo na bumuo ng curated na pagtingin sa mga event sa pamamagitan ng pagkonekta ng isa o higit pang grupo. Pinamamahalaan ng mga group leader ang mga event sa loob ng kanilang mga grupo, at ipinapakita ng iyong calendar ang mga event na iyon sa iisang lugar. Maaaring magdagdag o mag-edit ng event para sa anumang grupo ang mga admin na may edit access. Ang mga group leader na hindi admin ay mga event lamang ng grupong pinamumunuan nila ang maaaring pamahalaan.

</div>

## Training Video {#training-video}

<YouTube id="UM-Wpzfrr-A" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Bago Ka Magsimula</h4>

- I-set up ang [mga grupo](../groups/creating-groups.md) na ang mga event ay gusto mong isama sa iyong calendar
- Kailangan mo ang **Edit Content** permission

</div>

## Paggawa ng Bagong Calendar {#creating-a-new-calendar}

1. Sa B1 Admin, buksan ang [Jump menu](../introduction.md#getting-around-with-the-jump-menu) (ang search bar sa kaliwang itaas), i-expand ang **Calendars**, at i-click ang **Calendars**.
2. I-click ang **Add Calendar** sa itaas ng pahina. Bubukas ang bagong calendar form sa ibaba ng listahan ng calendar.
3. Ilagay ang **Calendar Name** (halimbawa, "Youth Ministry Events" o "Main Church Calendar").
4. I-click ang **Create** para i-save ang bagong calendar.

Para palitan ang pangalan o burahin ang calendar sa susunod, i-hover ang row nito sa Calendars page at i-click ang **Edit** (o i-click ang **Edit** sa detail page ng calendar).

## Ang Calendar Detail Page {#the-calendar-detail-page}

Pagkatapos gumawa ng calendar, i-click ang pangalan nito (o i-hover ang row nito at i-click ang **Manage Events**) para buksan ang detail page. May dalawang pangunahing bahagi ang pahinang ito:

- **Kaliwang column** -- Ang pangalan ng calendar kasama ang mga aksyon nito (**New Event**, **Edit**, **Import .ics**, **Print**, at **Embed code**), isang link sa anumang nakabinbing approval, at ang listahan ng **Groups in Calendar** na nagpapakita kung aling mga grupo ang kasama sa calendar na ito. I-click ang **Remove** sa tabi ng grupo para alisin ito sa calendar.
- **Pangunahing bahagi** -- Ang **Calendar Events** view na nagpapakita ng mga event mula sa mga konektadong grupo, kasama ang **Subscribe** at **Add Group** na buttons sa itaas nito. Gamitin ang **Today**, **Back**, **Next**, at ang mga view na **Month**, **Week**, **Day**, at **Agenda** para lumipat-lipat. Ginuguhit ang bawat event sa kulay ng grupo nito. Awtomatikong pinipili ang mga kulay, at pinananatili ng grupo ang parehong kulay sa bawat calendar.

I-click ang **Print** para sa printable na buwan. Nagsisimula ang printout sa light background logo ng iyong simbahan (mula sa [Appearance](../website/appearance.md), kung nagtakda ka nito), ang pangalan ng simbahan, at ang pangalan ng calendar. Bumababa sa mas maraming linya ang mga pangalan ng event sa halip na putulin, at pinananatili ang mga kulay ng grupo.

## Pagkonekta ng Mga Grupo {#connecting-groups}

Ang mga grupong may event sa calendar ay awtomatikong lumalabas sa listahan ng **Groups in Calendar** sa kaliwang bahagi ng detail page.

1. I-click ang **Add Group** sa itaas ng calendar para iugnay ang isang grupo sa iyong calendar.
2. Piliin ang grupo sa **Select a Group**. Kasama sa listahan ang bawat regular na grupo sa iyong simbahan (ang mga grupong ginawa sa [Groups](../groups/creating-groups.md) page), hindi lamang ang mga grupong kinabibilangan mo. Hindi kasama rito ang mga serving team.
3. Piliin ang **Add all the events of the group**, o ang **Add specific events** at i-click ang bawat event na gusto mo sa maliit na calendar na lilitaw ("Click to add"; nagiging berde ang napiling event, at kapag na-click itong muli ay natatanggal ang pagkakapili). Ang mga **public** na event lamang ng grupo ang iniaalok dito. Kung walang public na event ang grupo, sasabihin ng dialog na "No events found".
4. I-click ang **Save**.

Isang beses lamang lumilitaw sa calendar ang bawat event. Kung idinagdag mo ang buong grupo, anumang event nito na naidagdag mo na nang isa-isa ay isasama sa entry ng grupo, at ang pagpili ng partikular na event mula sa grupong nasa calendar na ay walang idadagdag na bago. Tanging ang mga grupong idinagdag nang buo ang nakalista sa ilalim ng **Groups in Calendar**.

### Pag-import ng .ics File {#importing-an-ics-file}

Gamitin ang **Import .ics** para dalhin ang mga event mula sa Google Calendar, Outlook, Apple Calendar, Planning Center, o anumang ibang programa na kayang mag-export ng `.ics` file.

1. I-export ang calendar mula sa ibang programa bilang `.ics` file.
2. Sa calendar detail page, i-click ang **Import .ics**. Bubukas ang dialog na **Import .ics Calendar**.
3. Piliin ang **Group** kung saan dapat kabilang ang mga na-import na event. Regular na grupo lamang ang nakalista.
4. I-click ang **Choose .ics file** at piliin ang file, o i-paste ang teksto ng file sa **Or paste .ics contents here**.
5. I-click ang **Import**. Ang mensaheng gaya ng "Imported 42 events." ang magkukumpirma ng resulta. Pagkatapos nito, naka-disable na ang **Import** para sa file na iyon para hindi mo ito maimport nang dalawang beses; pumili ng ibang file o grupo kung gusto mong mag-import muli.
6. I-click ang **Close**.

Pinananatili ng bawat event ang title, description, location, start at end, all-day flag, at repeat rule nito mula sa file. Ang mga event na walang title ay pinangalanang "(untitled)", at hanggang 500 event ang maaaring i-import mula sa isang file. Ginagawang **Public** ang mga na-import na event sa piniling grupo, at idinadagdag ang grupo sa calendar na ito (bilang entry ng buong grupo) para agad na lumitaw ang mga event. Kung walang event ang file, makikita mo ang "No events found in the file."; kung hindi ito mabasa, "Import failed. Check the file contents."

:::info
Ang pag-import ay lumilikha ng totoong event sa grupo, eksaktong tulad ng pagta-type ng leader sa mga ito. Para sa calendar na patuloy na nagbabago, ituro sa mga tao ang isang [subscription link](./curated-calendar.md#sharing-your-calendar) at mag-import nang isang beses lamang.
:::

### Pag-alis ng Event sa Calendar {#removing-an-event-from-the-calendar}

I-click ang isang event sa calendar, pagkatapos i-click ang **Remove from Calendar**. Tanging aalisin nito ang event sa calendar na ito -- mananatili ang mismong event sa grupo nito. Kung nasa calendar ang event dahil idinagdag ang buong grupo, ang pag-alis nito ay mag-aalis ng lahat ng event ng grupong iyon sa calendar na ito (mananatili pa rin sa grupo ang mga event). Para permanenteng burahin ang event, burahin ito mula sa [calendar ng grupo](../groups/group-calendar.md).

:::tip
Malakas na paraan ang pagkonekta ng mga grupo sa iyong calendar para awtomatikong pagsamahin ang mga event. Kapag nagdagdag ang isang group leader ng event sa kanilang [grupo](../groups/creating-groups.md), maaari itong dumaloy sa calendar ng buong simbahan nang walang karagdagang gawain mula sa iyo.
:::

:::info
Kung gusto mong gumawa ng iisang calendar na kumukuha ng mga event mula sa maraming grupo sa buong simbahan, tingnan ang [Curated Calendar](./curated-calendar.md) para sa mas maayos na paraan.
:::

## Pagdaragdag at Pag-edit ng Mga Event {#adding-and-editing-events}

I-click ang **New Event** sa calendar detail page para magdagdag ng event, o i-click ang isang event sa calendar at pagkatapos i-click ang **Edit** para baguhin ito. May mga field na ito ang **New Event** / **Edit Event** form:

- **Group** -- Ang grupong kinabibilangan ng event. Regular na grupo lamang ang nakalista; hindi kasama ang mga serving team. Kung may [event templates](./rooms-resources.md#event-templates) ang iyong simbahan, lumilitaw din ang kahon na **Template**: pumili ng isa para punan ang **Title**, **Description**, **Rooms**, at **Resources**, at itakda ang **End** batay sa tagal ng template (itakda muna ang **Start**; hindi ginagamit ang tagal para sa all-day na event). Piliin ang **(no template)** para iwanan ang form na gaya ng dati.
- **Title**
- **Event photo** -- I-click ang **Add Photo** (o ang walang laman na photo box) para pumili o mag-upload ng larawan, na ginupit sa malapad na hugis na 16:9. I-click ang **Change Photo** para palitan ito, o ang **Remove Photo** para alisin ito. Ipinapakita ang larawan sa itaas ng page ng event sa iyong website at bilang tile nito kapag ipinakita ng Calendar element ang **Upcoming events** (tingnan ang [Showing Events on Your Website](#showing-events-on-your-website)).
- **Description** -- Ipinapakita sa page ng event sa iyong website. Sinusuportahan ang bold na teksto, listahan, at link.
- **Location** -- Opsyonal. Kung saan gaganapin ang event kapag hindi ito sa isa sa mga na-book mong kuwarto, halimbawa "City Park, shelter 3." Ipinapakita ito sa dialog ng event sa calendar, sa ilalim ng **Where** sa page ng event sa iyong website, at sa mga calendar feed at sa calendar file ng event.
- **Start** at **End**, **Repeats**, at **Visibility** (**Public** o **Private**).
- **All day** -- I-on ito para sa event na walang itinakdang oras. Nagiging date picker ang **Start** at **End**, at tumatakbo ang event mula sa simula ng unang petsa hanggang sa dulo ng huling petsa.
- **Tags** -- Mga label na pinaghihiwalay ng kuwit, gaya ng `youth, students`. Maaaring itakda ang Calendar element sa iyong website na magpakita lamang ng mga event na may partikular na tag. Ito ang parehong **Tags** field na makikita sa registration settings ng event.
- **Who can view notes** at **Who can post notes** -- Sino ang makakabasa at makakadagdag sa notes ng event (tingnan ang [Event Notes](#event-notes)). Piliin ang **Staff only** (default), **Group leaders** (mga lider ng grupo ng event), o **Group members** (lahat ng nasa grupo ng event, kasama ang mga lider nito).
- **Rooms** at **Resources** -- Mag-reserve ng espasyo at kagamitan para sa event. Makikita sa bawat listahan ang mga aktibong room o resource lamang, nakapangkat sa ilalim ng kanilang category heading; ang room ay nagpapakita ng upuan at description nito sa ilalim ng pangalan (halimbawa *Seats 120 · Projector and piano*). Lagyan ng tsek ang lahat ng kailangan mo. Para sa resource na higit sa isa ang pag-aari ng simbahan, lilitaw ang kahon na **Quantity** sa ibaba ng listahan na may paalalang gaya ng *3 available*; ilagay kung ilan ang kailangan ng event (hindi kailanman higit sa bilang na pagmamay-ari mo). Kapag napili na ang room o resource, maaari ka ring magdagdag ng **Setup (min before)** at **Teardown (min after)**, o i-on ang **Custom reservation window** -- tingnan ang [Booking a Room or Resource](./availability.md#booking-a-room-or-resource). Nagpapakita ang babala ng anumang banggaan sa ibang booking o blockout bago mo i-save. Tingnan ang [Rooms, Resources & Scheduling](./rooms-resources.md) para mag-set up ng mga kuwarto at resource.
- **Reminders** -- I-expand ang seksyong ito para magpadala ng paalala bago ang event. Tingnan ang [Event Reminders](./event-reminders.md).

Kinakailangan ang **Group**, **Title**, **Start**, at **End** para sa bagong event, at dapat mas huli ang end kaysa sa start. I-click ang **Save**. Para burahin ang event, buksan ito sa editor at i-click ang **Delete** (kapag binura ang umuulit na event, hihingi ito ng kumpirmasyon na buong serye ang buburahin).

Ang event na hiniling ng miyembro mula sa **Request an Event** sa B1 app ay walang grupo. Kapag ini-edit mo ito (halimbawa, mula sa [Approvals](./approvals.md)), ipinapakita ng **Group** ang **(no group)** at maaari mo itong i-save nang hindi pumipili ng grupo, o pumili ng grupo kung kabilang ito sa isa.

### Umuulit na Mga Event {#repeating-events}

Lagyan ng tsek ang **Repeats** para maulit ang event. Itakda muna ang **Start**, dahil nakabatay dito ang mga opsyon sa pag-uulit. Lumilitaw ang mga field ng pag-uulit sa ibaba ng **Tags**:

- **Interval** at **Frequency** -- Gaano kadalas ito umuulit: kada *n* na **Day**, **Week**, o **Month**. Halimbawa, 2 at **Week** ay bawat dalawang linggo.
- Lingguhan -- Mga button para sa mga araw ng linggo (**S M T W T F S**). Awtomatikong napipili ang araw ng start date; i-click ang iba para idagdag ang mga ito.
- Buwanan -- Ang kahong **On** ay nag-aalok ng **Monthly on day** *N* (parehong petsa kada buwan) o **Monthly on the** *second Tuesday* (parehong araw ng linggo kada buwan, batay sa start date).
- **Ends** -- **Never**, **On** na may **End Date**, o **After** ng bilang ng **Occurrences**.

Iginuguhit ng calendar ang bawat petsa ng serye, at sinusuri ang mga booking ng room at resource para sa banggaan sa bawat petsa. Para baguhin o alisin ang isang petsa sa hinaharap, tingnan ang [Changing One Date of a Recurring Event](#changing-one-date-of-a-recurring-event).

### Pagdo-duplicate ng Event {#duplicating-an-event}

Para gumawa ng katulad na event nang hindi muling tina-type, i-click ang event sa calendar at i-click ang **Duplicate**. Magbubukas ang form na **New Event** na pinunan mula sa orihinal:

- Idinadagdag ang "(Copy)" sa dulo ng title.
- Ang start at end ay inilipat sa petsang na-click mo. Para sa umuulit na event, ang occurrence na na-click mo ang gagamitin, hindi ang unang petsa ng serye.
- Kinokopya ang description, photo, location, group, **All day**, visibility, tags, at mga setting ng notes.
- Pareho ang mga room at resource na napili, kasama ang kanilang quantity at anumang setup at teardown minutes o custom reservation window.

Hindi umuulit ang kopya at walang reminder o registration settings. Baguhin ang anumang kailangan at i-click ang **Save**. Bagong request ang mga booking ng room at resource nito, kaya ang mga nangangailangan ng approval ay mapupunta sa [Approvals](./approvals.md) gaya ng ibang booking. Walang nase-save kung isasara mo ang form nang hindi nagse-save.

### Pagbabago ng Isang Petsa ng Umuulit na Event {#changing-one-date-of-a-recurring-event}

Kapag nag-click ka ng petsa ng umuulit na event sa calendar at pagkatapos ay **Edit**, magtatanong ang pag-save o pagbura kung aling mga petsa ang babaguhin:

- **Just this date** -- Ang petsang na-click mo lamang. Sa pag-save, ang petsang iyon ay magiging sarili nitong one-time event na may iyong mga pagbabago, at mananatili ang natitirang bahagi ng serye gaya ng dati. Sa pagbura, ang petsang iyon lamang ang aalisin, at ang mga kuwarto at resource na binook ng serye ay mapapalaya para sa petsang iyon, para makapag-book ang ibang event sa mga ito at hindi na ipapakita ng [Availability](./availability.md) calendar na okupado ang mga ito.
- **This and all following dates** -- Magtatapos ang serye sa araw bago ang petsang na-click mo. Sa pag-save, ang iyong mga pagbabago ay magsisimula ng bagong serye mula sa petsang iyon; sa pagbura, aalisin ang natitirang mga petsa.
- **All dates** -- Ang buong serye, gaya ng dati.

Ipinapakita ng form ang unang petsa ng serye, ngunit inililipat ng **Just this date** at **This and all following dates** ang iyong mga pagbabago sa oras papunta sa petsang na-click mo. Ang petsang nahiwalay ay nananatili sa mga kuwarto at resource ng serye, nagkakaroon ng sarili nitong mga booking, at hindi kinokopya ang mga reminder ng serye. Kung magbubukas ka ng umuulit na event nang hindi pumipili ng petsa (halimbawa, mula sa **Approvals**), magtatanong muna ang B1 para kumpirmahin, dahil ina-update ng pag-save ang bawat petsa sa serye.

### Event Notes {#event-notes}

May sariling notes thread ang bawat event para sa pagpaplano at follow-up. I-click ang event sa calendar detail page; ipinapakita ng dialog ang mga detalye ng event (kasama ang **Location** nito, kung mayroon), ang mga reminder nito, at ang **Notes** nito sa ibaba, kasama ang mga button na **Edit**, **Duplicate**, **Share**, **Manage Registrations**, at **Remove from Calendar**. Mag-type ng note at i-post ito para idagdag sa thread.

Palaging nababasa at nakakapag-post ng event notes ang staff na may permission na mag-edit ng content o mag-administer ng calendar. Tinutukoy ng mga setting na **Who can view notes** at **Who can post notes** sa event kung makakagawa rin ito ang mga lider o miyembro ng grupo ng event.

### Pagpapakita ng Mga Event sa Iyong Website {#showing-events-on-your-website}

Para ilagay ang calendar sa iyong website, magdagdag ng **Calendar** element sa isang page at piliin ang calendar na ito. Maaaring magpakita ang element ng buwanang calendar o grid ng mga tile ng paparating na event, at maaaring limitahan sa mga event na may isang tag. Kapag nag-click ang mga bisita ng event, bubukas ang sarili nitong event page. Tingnan ang [Using the Calendar element](../website/page-editor.md#using-the-calendar-element).

## Pagpapagana ng Event Registration {#enabling-event-registration}

Maaari mong paganahin ang registration para sa anumang event sa calendar para makapag-sign up ang mga miyembro sa pamamagitan ng B1 website o mobile app.

1. I-click ang umiiral na event sa calendar (gawin muna ito kung kailangan) at i-click ang **Manage Registrations**. Bubukas ang registration page ng event. (Dinadala ka ng button na **Turn on registration** sa pahina ng **Registrations** sa iyong mga calendar para pumili ng event.)
2. I-click ang **Edit settings**, pagkatapos i-on ang **Enable Registration** sa **Registration Settings** card.
3. I-configure ang mga setting ng registration:
   - **Capacity** (opsyonal) -- Magtakda ng pinakamataas na bilang ng registration. Iwanang blangko para sa walang limitasyon.
   - **Registration Opens** -- Ang petsa at oras kung kailan magiging available ang registration.
   - **Registration Closes** -- Ang petsa at oras kung kailan magsasara ang registration.
   - **Tags** -- Mga label na pinaghihiwalay ng kuwit (hal., "youth, retreat, vbs") para makatulong i-kategorya ang mga event na maaaring i-register.
   - **Registration Questions** -- Opsyonal na maglakip ng [form](../forms/creating-forms.md) para sagutin ng mga nagpapatala ang dagdag na tanong (dietary restrictions, laki ng T-shirt, emergency contact, atbp.) bilang bahagi ng pag-sign up. Piliin ang **None** para laktawan ang mga tanong.
   - **Enable Waitlist** -- Kapag napuno ang event, hahayaan ang mga karagdagang nagpapatala na sumali sa waitlist sa halip na tanggihan. Tingnan ang [Paid Registrations](./paid-registrations.md#waitlist).
   - **Members can cancel their own registration** -- Naka-on bilang default. Patayin ito kung dapat makipag-ugnayan muna sa simbahan ang mga miyembro bago magkansela.
   - **Allow pay later (cash or check)** -- Payagan ang mga miyembrong magpatala sa bayad na event ngayon at magbayad nang personal. Tingnan ang [Payment and Cancellation Options](./paid-registrations.md#payment-and-cancellation-options).
   - **Confirmation Message** -- Opsyonal na plain text na idinadagdag sa confirmation email ng registration, gaya ng direksyon o kung ano ang dadalhin.
4. I-click ang **Save Settings**.

:::tip
Inuulit ang parehong event? I-click ang **Copy setup from another event** sa itaas ng settings card para kopyahin ang capacity, waitlist, tags, questions, attendee types, selections, at discount codes mula sa naunang event. Tingnan ang [Copying Setup from Another Event](./paid-registrations.md#copying-setup-from-another-event).
:::

Para sa mga bayad na event, pinapayagan ka ng parehong settings page na magtakda ng may presyong **Attendee Types**, opsyonal na **Selections** (mga add-on), at **Discount Codes**, na may bayad na kokolektahin sa pamamagitan ng giving provider ng iyong simbahan. Tingnan ang [Paid Registrations](./paid-registrations.md) para sa kumpletong gabay.

Kapag naka-enable na ang registration, makikita ng mga miyembro ang button na **Register for this Event** kapag tiningnan nila ang event sa [B1.church o sa B1 App](../../b1-church/events/registering.md). Kung naglakip ka ng form, makakakita ang mga nagpapatala ng hakbang na **Questions** habang nagpapatala, at ise-save ang kanilang mga sagot kasama ng kanilang registration.

:::info
Ang Registration Questions ay gumagana lamang sa mga form na **hindi** minarkahang Restricted. Awtomatikong nilalaktawan ang restricted na form habang nagpapatala sa halip na ipakita, kaya gumamit ng unrestricted na form kapag naglalakip ng mga tanong sa event.
:::

### Pagbabahagi ng Link ng Event {#sharing-an-event-link}

Para mag-imbita ng mga taong wala sa database ng iyong simbahan, ibahagi ang sariling page ng event. I-click ang event sa calendar at i-click ang **Share**, o i-click ang **Share** sa registration page ng event. Ipinapakita ng dialog ang link ng event at isang QR code: i-click ang copy icon para kopyahin ang link, o i-click ang **Download PNG** para i-save ang QR code para sa flyer o slide. Ang sinumang may link ay makakakita ng event, maidadagdag ito sa kanilang calendar, at, kapag naka-on ang registration, makakapagpatala bilang bisita gamit lamang ang pangalan at email.

Ang **Private** na event ay nananatiling wala sa site calendar mo ngunit maibabahagi pa rin kapag naka-on na ang registration. Ang private na event na walang registration ay walang public page, kaya walang button na **Share** dito.

Sa B1 App, ang mga event sa calendar ng grupo ay may link na **Share** na nagbubukas ng share sheet ng telepono na may parehong link.

### Pamamahala ng Registrations {#managing-registrations}

Sa Jump menu, piliin ang **Calendars > Registrations** para makita ang bawat event na may naka-enable na registration at kung gaano na ito kapuno, pagkatapos i-click ang isang event para pamahalaan ang roster nito: magdagdag ng attendee, mag-filter ayon sa status o type, tingnan ang mga sagot, mag-export ng CSV, at magkansela, magbalik, mag-promote, o magbura ng registration. Kailangan ng roster ang permission na **View Registrations**, at ang pagbabago nito ay nangangailangan ng **Edit Registrations**. Tingnan ang [Managing Registrations](./managing-registrations.md) para sa buong gabay at [Paid Registrations](./paid-registrations.md) para sa bayad at refund.

:::tip
Gamitin ang capacity progress bar sa Registrations page para bantayan kung gaano kabilis napupuno ang mga event. Nagiging pula ang bar kapag nasa o higit pa sa capacity ang event.
:::

## Mga Susunod na Hakbang {#next-steps}

- [Curated Calendar](./curated-calendar.md) -- Gumawa ng calendar na kumukuha mula sa maraming grupo
- [Managing Registrations](./managing-registrations.md) -- Pamahalaan ang roster: magdagdag ng attendee, mag-filter, mag-export, magkansela, magbalik, at mag-promote
- [Paid Registrations](./paid-registrations.md) -- Attendee types, add-on selections, discount codes, bayad, at waitlist
- [Event Reminders](./event-reminders.md) -- Magpaalala sa mga miyembro ng grupo o registrant bago ang event
- [Event Registration Guide](../guides/event-registration.md) -- Gabay na hakbang-hakbang sa pag-set up ng event registration
- [Calendars Overview](./index.md) -- Bumalik sa pangkalahatang-tanaw ng calendars

---
title: "Administrere påmeldinger"
description: "Bruk sidene for påmeldinger i B1 Admin til å finne arrangementer med påmelding, lese deltakerlisten, filtrere den, legge til deltakere, se svar, eksportere CSV, dele arrangementslenken, og avbestille, gjenopprette, flytte opp fra venteliste eller slette påmeldinger."
---

# Administrere påmeldinger

<div class="article-intro">

Når påmelding er slått på for et arrangement, er sidene **Registrations** i B1 Admin der du følger påmeldingene som kommer inn, og jobber med deltakerlisten. Listesiden viser hvert arrangement som tar påmeldinger, og hvor fullt det er. Et arrangements egen side viser hver påmelding med personene, deltakertypene, betalingene og statusen, pluss handlingene du trenger på arrangementsdagen og i ukene før.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Slå på påmelding for minst ett arrangement -- se [Aktivere påmelding til arrangementer](./creating-calendars.md#enabling-event-registration)
- Du trenger **View Registrations** for å åpne sidene for påmeldinger og se deltakerlisten. For å endre noe på den (legge til deltakere, avbestille, gjenopprette, flytte opp, slette, registrere betalinger, sende påminnelser om restbeløp, eller redigere deltakertyper, valg og rabattkoder) trenger du i tillegg **Edit Registrations**. **Edit Content** åpner sidene også, og er det som lar deg endre et arrangements påmeldingsinnstillinger, men den viser ikke deltakerlisten alene. Alle tre finnes i delen **Content** under [Roller og tillatelser](../settings/roles-permissions.md). En leder for arrangementets gruppe kan lese deltakerlisten uten **View Registrations**.

</div>

## Listen over påmeldinger

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) i B1 Admin (søkefeltet øverst til venstre), utvid **Calendars**, og klikk på **Registrations** (eller gå til **/registrations**).
2. Siden **Event Registrations** lister hvert arrangement med påmelding slått på, i en tabell med kolonnene **Event**, **Date**, **Registrations** og **Tags**. Kolonnen **Registrations** viser hvor mange personer som er påmeldt, eller en linje `personer / kapasitet` når arrangementet har en **Capacity**; linjen blir rød når den er full eller over.
3. Klikk på **Upcoming** (standard, tidligst først) eller **Past** (sist først) for å bytte liste. Et arrangement flyttes til **Past** når det er over; et gjentakende arrangement forblir kommende så lenge det har en dato foran seg. Linjen over tabellen viser hvor mange arrangementer som vises.
4. Skriv i **Search events** for å filtrere etter tittel eller merkelapp, og klikk på **Clear** for å nullstille.
5. Klikk på navnet til et arrangement for å åpne påmeldingssiden.

Knappen **Turn on registration** øverst (og lenken **Calendars** ved siden av) tar deg til kalenderne dine, fordi påmelding slås på fra selve arrangementet: klikk på arrangementet i en kalender og velg **Manage Registrations**. Hvis ingen arrangementer har påmelding ennå, står det «No events have registration enabled yet.» med samme snarvei.

## Arrangementets påmeldingsside

Arrangementets side (**/registrations/** etterfulgt av arrangements-ID-en) har to områder.

**Venstre kolonne** viser arrangementets tittel og dato, og disse kontrollene:

- **Edit settings** -- Åpner kortet **Registration Settings** i stedet for deltakerlisten. Her slår du påmelding av eller på og angir kapasitet, datoer, spørsmål og priser; se [Aktivere påmelding til arrangementer](./creating-calendars.md#enabling-event-registration) og [Betalte påmeldinger](./paid-registrations.md). Klikk på **Registrations** (eller tilbakelenken) for å gå tilbake til deltakerlisten.
- **Event Registrations** -- Går tilbake til listesiden.
- En teller **people registered** som teller **personer**: den som registrerte seg, pluss alle på hver ventende eller bekreftede påmelding, slik at en familie på fire teller som fire. Med en **Capacity** står det `personer / kapasitet` med en fremdriftslinje som blir rød når den er full. Hvis noen står på venteliste, viser en linje antallet, for eksempel *3 waitlisted*.
- Arrangementets **Tags**, når det har noen.
- Arrangementets seksjon **Reminders**, der du kan sette opp og sende [påminnelser for arrangementer](./event-reminders.md) uten å åpne redigeringsprogrammet for arrangementer.

Hovedområdet er kortet **Registrations**. Tittelen teller **påmeldinger**, for eksempel *Registrations (18)*. Én påmelding kan gjelde flere personer, så sammenlign i stedet telleren **people registered** med kapasiteten. Bare ventende og bekreftede påmeldinger teller; når påmeldinger står på venteliste, legger tittelen til *· 3 waitlisted*.

## Lese deltakerlisten

Hver rad er én påmelding:

| Kolonne | Betydning |
|--------|---------|
| **Name** | Alle på påmeldingen, skilt med komma. En påmelding der personene ikke kunne lastes, viser **Unknown**. |
| **Members** | Hvor mange personer som er på påmeldingen. |
| **Type** | [deltakertypene](./paid-registrations.md#attendee-types) til personene på den, hvis arrangementet bruker dem. |
| **Paid / Total** | For betalte arrangementer: hva som er betalt av totalen, med det utestående beløpet i et varselmerke når det fortsatt skyldes penger. |
| **Status** | **Confirmed**, **Pending** (holder en plass, men skylder fortsatt penger), **Waitlisted** eller **Cancelled**. En påmelding på venteliste viser også plassen sin i køen, for eksempel *#2*. |
| **Date** | Dagen påmeldingen ble gjort. |

Hvis du ser «You do not have permission to see who has registered.», be en administrator om tillatelse til å se påmeldinger; se [Roller og tillatelser](../settings/roles-permissions.md).

Når arrangementet har deltakertyper, viser brikker over tabellen hvor mange aktive deltakere som har hver type, for eksempel *Adult: 14* og *Child: 9*.

### Filtrering

Skriv inn i **Search names** for å finne en person på deltakerlisten. Filterbrikker over tabellen snevrer inn listen. Klikk på en brikke for å slå den på, og klikk igjen for å slå den av; du kan kombinere dem.

- **Confirmed**, **Pending**, **Waitlisted** og **Cancelled** -- Viser én status. En brikke vises bare når minst én påmelding har den statusen.
- En brikke per deltakertype -- Vises når arrangementet har mer enn én type. Viser påmeldinger med minst én deltaker av den typen.
- **Balance due** -- Viser påmeldinger som fortsatt skylder penger. Vises bare når noen skylder.
- **Unanswered questions only** -- Vises når arrangementet har **Registration Questions**. Viser påmeldinger som ikke har svart ennå.

Hvis ingenting samsvarer, står det «No registrations match these filters.» i deltakerlisten.

## Handlinger på deltakerlisten

Knappene øverst på kortet **Registrations**:

- **Send Balance Reminder** -- Vises når noen skylder penger. Sender e-post til hver ventende eller bekreftet påmeldt med et restbeløp. Se [Sende påminnelser om restbeløp](./paid-registrations.md#sending-balance-reminders).
- **Add Attendee** -- Registrerer noen som meldte seg på frakoblet eller over telefon. På et arrangement med deltakertyper velger du **Type** først (siden sier «Select an attendee type to continue.» helt til du gjør det), søker deretter etter personen og klikker på vedkommende. Påmeldingen lagres med en gang: gratis arrangementer som **Confirmed**, betalte arrangementer som **Pending** med hele beløpet som restbeløp (ingenting belastes). Hvis arrangementet er fullt, står personen på **Waitlisted** når arrangementet har venteliste (og får en e-post om det); ellers ser du «This event is at capacity. There is no room for everyone on this registration.» En person som allerede har en annen aktiv påmelding til arrangementet, kan ikke legges til igjen.
- **Share** -- Åpner arrangementets offentlige lenke og QR-kode, slik at folk utenfor databasen din kan melde seg på. Se [Dele en lenke til arrangementet](./creating-calendars.md#sharing-an-event-link).
- **Export CSV** -- Laster ned en fil som heter `registrations-` pluss arrangementets tittel. Hver rad har **Name**, **Members**, **Attendee Types**, **Selections** (med antall), **Paid**, **Total**, **Balance**, **Status**, **Date** og én kolonne per påmeldingsspørsmål. Bare påmeldingene som vises akkurat nå, eksporteres, så sett filtrene først. Gjester som meldte seg på uten en personpost, listes som **Guest**.

Ikonene på slutten av hver rad (hold musepekeren over for å se navnene):

- **Registration Details** -- Åpner en dialog med personene på påmeldingen og deres typer, valgene med antall og priser, **Paid** og **Balance**, en tabell **Payments**, og svarene til den påmeldte når arrangementet har spørsmål. Herfra kan du **Edit** påmeldingen, **Record Payment**, **Record Refund** eller **Refund** en nettbetaling -- se [Redigere en påmelding](./paid-registrations.md#editing-a-registration) og [Registrere betalinger og refusjoner](./paid-registrations.md#recording-payments-and-refunds).
- **View Answers** -- Vises når arrangementet har **Registration Questions** og denne påmeldingen har svart på dem. Åpner det innsendte skjemaet.
- **Promote** -- Vises på rader på venteliste. Bekreft «Promote this waitlisted registrant to confirmed?» for å gi dem en plass. Personen får en e-post om at en plass ble ledig; skylder de penger, står de på **Pending** til det er betalt. Hvis det ikke er rom for alle på påmeldingen, ser du «No spot available to promote» -- øk **Capacity** først.
- **Cancel Registration** -- Spør «Cancel this registration?» og merker den som **Cancelled**. Den påmeldte får en avbestillings-e-post, plassene frigjøres, og hvis arrangementet har venteliste, flyttes de neste påmeldingene som får plass, opp automatisk. Betalinger blir stående i registeret.
- **Restore** -- Vises i stedet for Cancel på en avbestilt rad. Påmeldingen blir **Pending** hvis den fortsatt skylder penger, eller **Confirmed** hvis ikke. B1 nekter, med en melding, når arrangementet ikke lenger har plass til alle på påmeldingen, en deltakertype på påmeldingen er full, rabattkoden ikke har flere bruk igjen, eller personen har meldt seg på på nytt på en annen påmelding siden.
- **Delete** -- Spør «Permanently delete this registration?» og fjerner den for godt. En påmelding med noen betalinger kan ikke slettes: B1 viser «This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records.» Sletting frigjør også en plass for ventelisten.

:::tip
På arrangementsdagen: filtrer på **Confirmed** og **Pending** og bruk **Export CSV** til et innsjekkingsark, eller hold denne siden åpen og bruk **Add Attendee** for dem som kommer uten å ha meldt seg på.
:::

## Relaterte artikler

- [Aktivere påmelding til arrangementer](./creating-calendars.md#enabling-event-registration) -- slå på påmelding og angi kapasitet, datoer, spørsmål og bekreftelsesmeldingen
- [Betalte påmeldinger](./paid-registrations.md) -- deltakertyper, valg, rabattkoder, betalinger, refusjoner og påminnelser om restbeløp
- [Påminnelser for arrangementer](./event-reminders.md) -- påminn påmeldte før arrangementet
- [Melde seg på arrangementer](../../b1-church/events/registering.md) -- hva medlemmer ser når de melder seg på
- [Mine påmeldinger](../../b1-church/events/my-registrations.md) -- hvordan medlemmer betaler restbeløp og avbestiller

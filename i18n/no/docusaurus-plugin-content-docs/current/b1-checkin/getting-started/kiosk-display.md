---
title: "Kioskvisning, hvilemodus og språk"
sidebar_label: "Visning og språk"
description: "Hvordan B1 Checkin viser menighetens logo, farger, bakgrunnsbilde og hvilemodus-skjermsparer, og hvilke språk kiosken viser."
---

# Kioskvisning, hvilemodus og språk

<div class="article-intro">

B1 Church Checkin henter menighetens profil automatisk: logoen i topptekstfeltet, appfargene, et valgfritt bakgrunnsbilde og en hvilemodus-skjermsparer som spilles mens ingen bruker nettbrettet. Dette settes opp én gang i B1 Admin og gjelder for alle kioskene. Språket i kiosken følger språkinnstillingen på nettbrettet.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Logg inn](./logging-in.md) på kiosken og velg menigheten din
- Profilen settes av en menighetsadministrator i B1 Admin -- se [Tilpasse utseendet til kiosken](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Menighetens logo

Når en menighet er valgt, viser topptekstfeltet på hver skjerm menighetens **lyse logo** fra menighetsinnstillingene i B1 Admin. Hvis ingen logo er lastet opp, vises B1 Church Checkin-logoen i stedet. Den samme logoen vises på [hvileskjermen](#idle-screen) og i menighetslisten når du [velger en menighet](./logging-in.md#selecting-your-church).

Logoen er også den skjulte døren til [Admin-innstillinger](./admin-settings.md): trykk på den sju ganger raskt.

## Farger {#colors}

Kiosken bruker fargene for **lys modus** i menighetens apptema, som settes i B1 Admin under **Mobile > App Theme** (se [App Theme](../../b1-admin/settings/mobile-app.md#app-theme)):

- Hovedfargen (**primary**) fyller topptekstfeltet og hovedknappene, for eksempel **Check In** og **Search**.
- Sekundærfargen (**secondary**) brukes til uthevinger.
- Kontrastfargen for hovedfargen (**contrast**) brukes til tekst på disse knappene.

Hvis menigheten ikke har satt et apptema, bruker kiosken sin standard blå farge.

## Bakgrunnsbilde

Hvis en administrator har lastet opp et kioskbilde for **Background Image**, vises det bak hver kioskskjerm, dempet med et lett lag slik at tekst og knapper forblir lesbare. Fjern bildet i B1 Admin for å gå tilbake til den vanlige bakgrunnen.

## Hvilemodus {#idle-screen}

Hvilemodus er en skjermsparer som spilles på [oppslagsskjermen](../check-in/looking-up-members.md) når kiosken står urørt.

- Den kjører bare når en administrator har slått på **Enable idle screen** og lagt til minst ett lysbilde med et bilde. Uten lysbilder skjer ingenting, uansett hvor lenge kiosken står ubrukt.
- Etter det konfigurerte **Timeout (seconds)** uten berøring på oppslagsskjermen (120 sekunder hvis ingenting er satt), toner lysbildene inn i fullskjerm og zoomer sakte. Hvert lysbilde vises i sin egen **Duration (s)** (10 sekunder hvis ingenting er satt), i rekkefølgen satt i B1 Admin, og showet går i løkke.
- Menighetens logo og en pulserende ledetekst **Tap to check in** vises nederst.
- Trykk hvor som helst for å lukke lysbildene og gå tilbake til oppslagsskjermen.

Hvilemodus vises ikke på andre skjermer. I stedet beskytter kiosken en familie som går midt i en innsjekking med en tidsavbrytelse av hensyn til personvernet. Se [Fjerne en uferdig innsjekking](#clearing-an-unfinished-check-in) nedenfor. [Skjemaet for gjesteregistrering](../check-in/looking-up-members.md#registering-as-a-guest) er unntaket: det lukker seg selv etter 2 minutter uten at det skrives eller berøres.

:::tip
Bruk hvilemodus til kunstverk for en preken-serie, kommende arrangementer, eller et lysbilde med «Welcome -- tap to check in». Bilder vises i fullskjerm, så liggende bilder i nettbrettets bildeforhold ser best ut.
:::

## Fjerne en uferdig innsjekking {#clearing-an-unfinished-check-in}

På oppslags-, husstands-, romvalg-, legg-til-gjest-, skanner-, innsjekking fullført- og utsjekkingsskjermene venter kiosken i to minutter uten berøring. De siste 15 sekundene vises **Still here?** -- *Clearing family details in 15 seconds.* -- og hvis du trykker hvor som helst (**Tap to continue**), forblir skjermen som den er. Hvis ingen trykker, fjerner kiosken familiens opplysninger og går tilbake til startskjermen for sin [stasjonsmodus](./admin-settings.md#self-service-and-manned-stations): oppslagsskjermen, eller utsjekkingstastaturet på en Checkout-stasjon. Ingen blir sjekket inn eller ut når tiden løper ut.

Denne tidsavbrytelsen er innebygd og virker enten hvilemodus er slått på eller ikke.

## Når endringer i utseendet trer i kraft {#when-appearance-changes-take-effect}

Kiosken laster ned innstillingene for logo, farger, bakgrunn og hvilemodus når den starter, og på nytt hver gang [tjenesteskjermen](../check-in/selecting-service.md) åpnes. Etter at du har endret innstillingene i B1 Admin, åpner du [Admin-innstillinger](./admin-settings.md) på kiosken og trykker på **Change Service** (eller starter appen på nytt) for å få endringen med. Det sist nedlastede temaet lagres i hurtigbufferen på nettbrettet, så kiosken ser fortsatt riktig ut hvis den starter uten tilkobling.

## Språk

Kiosken viser skjermene sine på **nettbrettets språk**. Det finnes ingen språkinnstilling inne i appen; endre den i nettbrettets systeminnstillinger og åpne appen på nytt.

Støttede språk er kinesisk, tsjekkisk, nederlandsk, engelsk, filippinsk (tagalog), fransk, tysk, hindi, italiensk, koreansk, norsk, portugisisk, russisk, spansk, swazi og svensk. Et nettbrett som er satt til et annet språk, viser engelsk.

Noen ting å vite:

- Navn, gruppenavn, tjenestenavn og kunngjøringstekst kommer fra dataene dine i B1 Admin og vises slik de er skrevet inn, uansett kioskspråk.
- Tider som **Closed · opens Sun 9:30 AM** formateres etter kioskspråket.
- På utskrevne etiketter skrives teksten for **Check-in Type** (Member, Guest, Volunteer) og alder under to år (for eksempel «18 mo») på kioskspråket. Betingelser i [etikettdesigneren](../../b1-admin/attendance/labels.md), for eksempel «Check-in Type equals Guest», samsvarer fortsatt på ethvert kioskspråk.

## Retning

Appen kjører i **stående** retning på både iPad- og Android-nettbrett. Monter eller stå med nettbrettet loddrett.

## Relaterte artikler

- [Tilpasse utseendet til kiosken](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- B1 Admin-siden for disse innstillingene
- [Admin-innstillinger og kiosk-PIN](./admin-settings.md) -- innstillinger per nettbrett
- [Slå opp medlemmer](../check-in/looking-up-members.md) -- skjermen hvilemodus kjører på

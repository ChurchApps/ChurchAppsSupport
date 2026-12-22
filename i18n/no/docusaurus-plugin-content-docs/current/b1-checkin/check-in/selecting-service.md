---
title: "Velge en gudstjeneste"
description: "Velg gudstjenesten du deltar i på B1 Checkins tjenesteskjerm. Det bestemmer gudstjenestetidene og gruppene som vises resten av innsjekkingen."
---

# Velge en gudstjeneste

<div class="article-intro">

Det første trinnet i hver innsjekking er å velge hvilken gudstjeneste du deltar på. Gudstjenesteskjermbildet vises rett etter at appen er ferdig med å laste, og det avgjør hvilke gudstjenestetider og grupper som er tilgjengelige for resten av innsjekkingsflyten.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Logg inn](../getting-started/logging-in.md) i appen B1 Church Checkin og velg menigheten din
- Sørg for at menighetsadministratoren din har [konfigurert gudstjenester og gudstjenestetider](../../b1-admin/attendance/setup.md) i B1 Admin

</div>

## Slik fungerer det

1. Etter at du har logget inn (eller etter automatisk innlogging ved senere besøk), viser appen **gudstjenesteskjermbildet**.
2. Du ser en liste over alle gudstjenestene som er konfigurert for menigheten din. Hver gudstjeneste vises som en rad med gudstjenestens navn (for eksempel «Søndag formiddag» eller «Onsdag kveld») og, under den, **campus** gudstjenesten hører til.
3. Trykk på gudstjenesten du deltar på. Raden viser en spinner mens gudstjenesten lastes.

Appen laster gudstjenestetidene og gruppene som hører til den gudstjenesten, og tar deg deretter til [oppslagsskjermbildet for medlemmer](./looking-up-members.md), eller til [utsjekkingstastaturet](./checking-out.md) på en Checkout-stasjon.

På en Assisted Check-in-stasjon viser en gudstjeneste som fortsatt har oppføringer på [ventelisten](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage), **Resume waiting list** og antallet under navnet.

## Når innsjekking ikke er åpen

Hvis administratoren din har gitt en gudstjenestetid en [innsjekkingsplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule), lar appen familier velge den gudstjenestetiden bare mens innsjekkingsvinduet er åpent. Gudstjenestetider der vinduet er stengt akkurat nå, vises fortsatt på [husstandsskjermbildet](./household-review.md), men er merket **Stengt** (for eksempel **Stengt · åpner søn 9:30**) i stedet for å tilby en gruppeknapp.

Hvis alle gudstjenestetidene for gudstjenesten du trykket på er stengt, forteller appen deg når innsjekkingen åpner -- for eksempel **«Innsjekking for denne gudstjenesten åpner søn 9:30 AM.»** (Hvis ingen åpningstid kan vises, står det **«Innsjekking er ikke åpen for denne gudstjenesten akkurat nå.»**) Trykk på **Tilbake** for å gå tilbake til gudstjenestelisten og velge en annen gudstjeneste, eller vent til vinduet åpner og prøv igjen. En [Checkout-stasjon](../getting-started/admin-settings.md#self-service-and-manned-stations) ignorerer tidsplanen, siden den bare sjekker folk ut.

:::info
Innsjekkingsvinduene følger tidssonen for gudstjenestens campus. Hvis campusen ikke har en tidssone satt, brukes menighetens tidssone i stedet. Hvis en gudstjenestetid ser ut til å åpne på feil klokkeslett, be administratoren din om å sjekke tidssonen i campus- eller menighetsinnstillingene. På husstandsskjermbildet bruker kiosken også nettbrettets egen klokke for å åpne og stenge gudstjenestetider, så pass på at nettbrettet er satt til riktig klokkeslett og tidssone.
:::

:::info
Gudstjenester konfigureres av menighetsadministratoren din i B1 Admin under delen Oppmøte. Hvis du ikke ser gudstjenesten du forventer, be administratoren din om å kontrollere at den er opprettet i [oppsettet for oppmøte](../../b1-admin/attendance/setup.md).
:::

## Hva som skjer i bakgrunnen

Når du velger en gudstjeneste, henter appen alt resten av flyten trenger:

- **Gudstjenestetidene** for den gudstjenesten (for eksempel kan én gudstjeneste ha et tidspunkt kl. 9:00 og et kl. 11:00), inkludert innsjekkingsvinduene deres.
- **Gruppene** som er tilgjengelige på hver gudstjenestetid (for eksempel Barnehage, Førskole, Barneskole), med aldersgrenser og klassetrinn, kapasitet og om gruppen er stengt.
- **Koblingene mellom gruppe og gudstjenestetid** som avgjør hvilke grupper som er tilgjengelige på hvilke tidspunkter.
- Menighetens **innsjekkingskunngjøring** og **dato for klasseopprykk**.
- Menighetens **etikettmaler** fra [Etikettdesigneren](../../b1-admin/attendance/labels.md). Den siste kopien lagres også på nettbrettet, slik at etiketter fortsatt skrives ut med designet ditt hvis denne nedlastingen mislykkes senere.

Disse dataene holdes i minnet, slik at resten av innsjekkingsprosessen er rask og responsiv. De oppdateres hver gang en gudstjeneste velges, så etter at du har endret grupper eller etiketter i B1 Admin, bruk **Change Service** på kiosken for å få med endringene.

:::tip
Hvis menigheten din bare har én gudstjeneste konfigurert, må du fortsatt trykke på den for å gå videre. Appen velger ikke automatisk en enkelt gudstjeneste.
:::

## Hvis listen er tom eller ikke lastes

- **Ingen gudstjenester er satt opp ennå** -- det finnes ingen gudstjenester i B1 Admin. Opprett dem etter [veiledningen for oppsett av oppmøte](../../b1-admin/attendance/setup.md), og trykk deretter på **Prøv igjen**.
- **Kunne ikke laste gudstjenester.** -- nettbrettet kunne ikke nå serveren. Sjekk Wi-Fi-tilkoblingen og trykk på **Prøv igjen**. Se [Feilsøking og frakoblet atferd](../getting-started/troubleshooting.md).

## Bytte gudstjeneste senere

Kiosken forblir på den valgte gudstjenesten til noen endrer den. For å bytte -- for eksempel fra morgengudstjenesten til et kveldsarrangement -- åpne [Administratorinnstillinger](../getting-started/admin-settings.md) (sju trykk på logoen i toppteksten, pluss PIN-koden hvis en er satt) og trykk på **Bytt gudstjeneste**.

## Neste steg

Etter at du har valgt en gudstjeneste, slår du opp familien din [med telefonnummer eller navn](./looking-up-members.md).

## Relaterte artikler

- [Oppsett for oppmøte](../../b1-admin/attendance/setup.md) -- opprette gudstjenester, gudstjenestetider og innsjekkingsplaner
- [Administratorinnstillinger og PIN-kode for kiosk](../getting-started/admin-settings.md) -- bytte gudstjeneste på en kiosk som kjører
- [Oppslag av medlemmer](./looking-up-members.md)

---
title: "Utsjekking og barnesikkerhet"
description: "Sjekk ut barn på en Assisted Check-in- eller Checkout-stasjon i B1 Checkin med sikkerhetskoder, verifiserte hentepersoner, en bekreftelse på henting og etikettutskrift på nytt."
---

# Utsjekking og barnesikkerhet

<div class="article-intro">

Utsjekking avslutter innsjekkingen av barn: en forelder viser sikkerhetskoden fra hentelappen (eller ansatte finner familien på navn eller telefonnummer), kiosken kontrollerer hvem som henter, og barna sjekkes ut etter en siste bekreftelse. Utsjekkingsstasjoner kontrollerer også godkjente hentepersoner og skriver ut sikkerhetsetiketter på nytt. Tilkalling av foreldre og nødvarslingen sendes fra [Live Check-in](../../b1-admin/attendance/live-check-in.md) i B1 Admin.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Utsjekking er tilgjengelig på stasjoner satt til **Assisted Check-in** eller **Checkout** i kioskens [Administratorinnstillinger](../getting-started/admin-settings.md#self-service-and-manned-stations)
- Barna må være [sjekket inn](./completing-checkin.md) i dag, eller innen de siste 12 timene for et arrangement som går over midnatt. En utskrevet hentelapp med sikkerhetskoden er vanligste måte å gjøre det på, men ansatte kan også finne familien på navn eller telefonnummer

</div>

## Starte en utsjekking

1. På en Assisted Check-in-stasjon trykker du på **Check out** på oppslagsskjermen. En Checkout-stasjon åpnes allerede på **Check Out**-tastaturet.
2. Skriv inn den firesifrede **sikkerhetskoden** fra familiens hentelapp. Du kan skrive den inn, bruke tastaturet på skjermen eller skanne strekkoden på lappen med en USB- eller Bluetooth-skanner — koden sendes automatisk når alle fire tegnene er skrevet inn.
   - Ingen skanner? Trykk på **Skann** under kodefeltet for å bruke nettbrettets kamera i stedet. Hold QR-koden eller strekkoden på hentelappen opp mot kameraet i vinduet «Skann hentekode», så fylles koden inn for deg. Kameraet som er valgt under **Scanner camera** i Administratorinnstillinger, brukes (forkameraet, med mindre du endret det); trykk på vendeknappen for å bytte kamera, eller trykk på **Avbryt** for å gå tilbake til å skrive inn.
3. Kiosken viser barna som er sjekket inn under den koden.

### Finne en familie uten koden

Hvis forelderen har mistet hentelappen eller sjekket inn uten å skrive den ut, kan ansatte slå opp familien i stedet:

1. På skjermen **Check Out** trykker du på **Search by name**.
2. Skriv inn minst 2 bokstaver av familiens etternavn og trykk på **Search**. Vil du bruke et telefonnummer i stedet, trykker du på **Use phone number** og skriver inn minst 4 siffer.
3. Trykk på en person i resultatene. Kiosken finner alle i vedkommendes husstand som er sjekket inn og ikke er sjekket ut ennå.

Hvis ingen i husstanden er sjekket inn, sier kiosken **No one in this household is checked in right now.** Trykk på **New search** for å prøve igjen, eller **Enter code instead** for å gå tilbake til kodetastaturet.

Hvis en kode er skrevet feil, viser kiosken **No active check-ins match that code. Please try again.** og tømmer feltet; et tilkoblingsproblem viser **Couldn't look up that code. Please try again.** Du ser den samme meldingen, enten du søker med kode eller navn, når kiosken ikke kan laste husstandens hentelliste eller ett av barna. Den stopper der, slik at ingen som er merket **Not Authorized** blir oversett. Prøv igjen, og hvis det fortsetter, slå opp familien i B1 Admin og følg menighetens prosedyre for barnesikkerhet. Kodetastaturet tilbyr bare tegnene en kode kan inneholde (sifrene 2–9 og konsonanter), så en kode kan aldri inneholde en vokal eller et 0 eller 1.

:::warning
Når du slår opp en familie på navn, hoppes kontrollen mot sikkerhetskoden over. Følg derfor menighetens prosedyre for barnesikkerhet, for eksempel å sjekke legitimasjon eller bekrefte personen mot husstandens liste over godkjente hentepersoner, før du sjekker ut barn på denne måten.
:::

## Velge hvilke barn som skal sjekkes ut

Under **Checking out** vises hvert barn med en avkrysningsboks, og alle barn er krysset av fra start. Fjern krysset for barn som blir igjen, for eksempel når den ene forelderen henter et småbarn mens en eldre søsken blir til en senere gudstjeneste. Bare de avkrysede barna sjekkes ut; de andre forblir innsjekket og kan sjekkes ut senere med samme kode.

Hvis du fjerner krysset for alle, viser kiosken «Select at least one child to check out.», og hentknappene og **Reprint labels** er deaktivert til du har krysset av for minst ett barn.

## Kontrollere hvem som henter {#verifying-who-is-picking-up}

Utsjekkingsskjermen spør hvem som henter barna:

- **Trusted pickup people** for husstanden vises som kort du kan trykke på, med bilde og relasjon — trykk på personen som står foran deg.
- **Voksne i husstanden** vises også i et bilderutenett.
- Personer merket **Not Authorized** vises aldri i noen av listene.
- **Other** lar deg skrive inn et navn (minst 2 tegn) på noen som ikke står på listen, og deretter trykke på **Check Out**.

Hvis et skrevet navn stemmer med noen som er merket **Not Authorized** for den husstanden – treffet er tolerant for store og små bokstaver, ordrekkefølge og små skrivefeil, og fungerer i alle alfabeter så lenge begge navnene er skrevet i samme alfabet – blokkerer kiosken utsjekkingen med en advarsel **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* En ansatt kan velge **Override** for å fortsette likevel. Den samme advarselen kan vises etter at du trykker **Confirm checkout**, fordi B1 da kontrollerer husstandens nåværende hentingsliste på nytt. Dette fanger opp at noen medarbeidere har merket **Not Authorized** etter at kiosken lastet familien. Oppmøteregistreringen for en overstyring viser hentepersonen som «OVERRIDE: » etterfulgt av det innskrevne navnet og ID-en til stasjonen eller ansattkontoen som registrerte det, slik at avviket er synlig senere. En delt stasjon kan ikke si hvilken frivillig som brukte den, så følg menighetens prosedyre for å notere hvem som godkjente en overstyring.

Når du trykker på en hentperson (eller skriver inn et navn under **Other** og trykker på **Check Out**), åpnes **Confirm pickup**, som lister de valgte barna og *Picking up — Name* (*Override • Picking up — Name* etter en overstyring). Sjekk navnene mot personen foran deg, og trykk deretter på **Confirm checkout**, eller **Cancel** for å gå tilbake. Kiosken viser **Checked out successfully** og går tilbake til startskjermen: oppslagsskjermen på en Assisted Check-in-stasjon, eller kodetastaturet på en Checkout-stasjon. Utsjekkingstidspunktet og hentepersonens navn lagres på hvert barns oppmøteregistrering, og ansatte kan se dem i B1 Admin som **Checked Out** og **Picked Up By**. Se [Innsjekkingsdetaljer](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Godkjente og ikke-autoriserte hentepersoner administreres av kirkens ansatte på hver persons side i B1 Admin — se [Innsjekkingssikkerhet](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Tilkalle en forelder {#paging-a-parent}

Trenger du en forelder under gudstjenesten – en bleieskift, et barn som gråter? Tilkalling er ikke lenger på kiosken. Ansatte med **Edit Attendance** sender tilkallinger fra [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) i B1 Admin: finn barnet i et rom eller under **Recent families**, klikk på **Page parent**, skriv inn meldingen, og klikk på **Send page**.

## Skrive ut etiketter på nytt {#reprinting-labels}

Hvis en navnelapp eller hentelapp er mistet eller skadet, kan ansatte på en Assisted Check-in- eller Checkout-stasjon skrive ut familiens etiketter på nytt fra utsjekkingsskjermen: skriv inn sikkerhetskoden (eller finn familien på navn), kontroller at barna du trenger etiketter for er krysset av, og trykk deretter på **Reprint labels**. Bare etikettene til de avkryssede barna skrives ut. Utskriften bruker samme skriver, etikettmaler og sikkerhetskode som den opprinnelige innsjekkingen, og kiosken bekrefter med **Labels sent to printer**. Ny utskrift sjekker ikke ut noen.

Etter at ansatte [har flyttet et barn til et annet rom](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) i Live Check-in, skriver du ut barnets etiketter på nytt på denne måten, slik at navnelappen viser det nye rommet. Hvis familiens grupper ikke skriver ut etiketter, står det **No labels to print.**

Når du finner en familie etter navn og barna ble sjekket inn til forskjellige tider, beholder hver etikett koden fra sin egen innsjekking. **Reprint labels** er slått av hvis noen av de valgte innsjekkingene mangler en sikkerhetskode på 4 tegn.

Hvis etikettene ikke kan sendes, tilbyr vinduet **Labels need attention** valgene **Retry printing** eller **Continue without printing**.

## Nødvarsling {#emergency-broadcast}

Nødvarslingen, som sender tekstmelding til de voksne i alle husstander som er sjekket inn til en gudstjeneste, er flyttet fra kioskens administratorinnstillinger til [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) i B1 Admin. Hold B1 Admin åpen på en telefon eller datamaskin ved innsjekkingsskranken, slik at ansatte raskt kommer til den. Den samme siden har en [evakueringsliste](../../b1-admin/attendance/live-check-in.md#evacuation-roster) som du kan fryse og skrive ut.

## Relaterte artikler

- [Fullføre innsjekking](./completing-checkin.md) — hvor sikkerhetskoder og hentelapper kommer fra
- [Innsjekkingssikkerhet](../../b1-admin/attendance/checkin-safety.md) — konfigurere kapasitet, forhold, hentepersoner og kravet om leverandør av tekstmeldinger
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — tilkalling av foreldre, nødvarsling og hentehistorikk i B1 Admin
- [Skriveroppsett](../getting-started/printer-setup.md) — konfigurasjon av etikettskriver
- [Administratorinnstillinger og kiosk-PIN](../getting-started/admin-settings.md) — velge stasjonsmodusen Assisted Check-in eller Checkout

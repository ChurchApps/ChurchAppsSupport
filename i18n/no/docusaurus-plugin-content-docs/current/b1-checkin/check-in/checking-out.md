---
title: "Utsjekking og barnesikkerhet"
description: "Sjekk ut barn på en bemannet B1 Checkin-stasjon med sikkerhetskoder, verifiserte henteperson, varsling av foreldre, nye etiketter og nødkunngjøringer."
---

# Utsjekking og barnesikkerhet

<div class="article-intro">

Utsjekking avslutter innsjekkingen av barn: en forelder viser sikkerhetskoden fra hentelappen (eller ansatte finner familien på navn eller telefonnummer), kiosken kontrollerer hvem som henter, og barna sjekkes ut. Betjente stasjoner har også sikkerhetsverktøy — kontroll av godkjente hentepersoner, tekstmeldinger for å tilkalle en forelder, ny utskrift av sikkerhetsetiketter og nødvarsling.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Utsjekking er tilgjengelig på stasjoner som er satt til **betjent** modus i kioskens administratorinnstillinger
- Barna må være [sjekket inn](./completing-checkin.md) i dag. En utskrevet hentelapp med sikkerhetskoden er vanligste måte å gjøre det på, men ansatte kan også finne familien på navn eller telefonnummer
- Tilkalling og nødvarsling krever at kirken har koblet til en leverandør av tekstmeldinger i B1 Admin

</div>

## Starte en utsjekking

1. På en betjent stasjon trykker du på **Sjekk ut** på oppslagsskjermen.
2. Skriv inn den firesifrede **sikkerhetskoden** fra familiens hentelapp. Du kan skrive den inn, bruke tastaturet på skjermen eller skanne strekkoden på lappen med en USB- eller Bluetooth-skanner — koden sendes automatisk når alle fire tegnene er skrevet inn.
   - Ingen skanner? Trykk på **Skann** under kodefeltet for å bruke nettbrettets kamera i stedet. Hold QR-koden eller strekkoden på hentelappen opp mot kameraet i vinduet **Skann hentekode**, så fylles koden inn for deg. Bakkameraet brukes som standard; trykk på vendeknappen for å bytte kamera, eller trykk på **Avbryt** for å gå tilbake til å skrive inn.
3. Kiosken viser barna som er sjekket inn under den koden.

### Finne en familie uten koden

Hvis forelderen har mistet hentelappen eller sjekket inn uten å skrive den ut, kan ansatte slå opp familien i stedet:

1. På skjermen **Check Out** trykker du på **Search by name**.
2. Skriv inn minst 2 bokstaver av familiens etternavn og trykk på **Search**. Vil du bruke et telefonnummer i stedet, trykker du på **Use phone number** og skriver inn minst 4 siffer.
3. Trykk på en person i resultatene. Kiosken finner alle i vedkommendes husstand som er sjekket inn i dag og ikke er sjekket ut ennå.

Hvis ingen i husstanden er sjekket inn, sier kiosken **No one in this household is checked in right now.** Trykk på **New search** for å prøve igjen, eller **Enter code instead** for å gå tilbake til kodetastaturet.

Hvis en kode er skrevet feil, viser kiosken **No active check-ins match that code. Please try again.** og tømmer feltet; et tilkoblingsproblem viser **Couldn't look up that code. Please try again.** Du ser den samme meldingen, enten du søker med kode eller navn, når kiosken ikke kan laste husstandens hentelliste eller ett av barna. Den stopper der, slik at ingen som er merket **Not Authorized** blir oversett. Prøv igjen, og hvis det fortsetter, slå opp familien i B1 Admin og følg menighetens prosedyre for barnesikkerhet. Kodetastaturet tilbyr bare tegnene en kode kan inneholde (sifrene 2–9 og konsonanter), så en kode kan aldri inneholde en vokal eller et 0 eller 1.

:::warning
Når du slår opp en familie på navn, hoppes kontrollen mot sikkerhetskoden over. Følg derfor menighetens prosedyre for barnesikkerhet, for eksempel å sjekke legitimasjon eller bekrefte personen mot husstandens liste over godkjente hentepersoner, før du sjekker ut barn på denne måten.
:::

## Velge hvilke barn som skal sjekkes ut

Under **Checking out** vises hvert barn med en avkrysningsboks, og alle barn er krysset av fra start. Fjern krysset for barn som blir igjen, for eksempel når den ene forelderen henter et småbarn mens en eldre søsken blir til en senere gudstjeneste. Bare de avkrysede barna sjekkes ut; de andre forblir innsjekket og kan sjekkes ut senere med samme kode.

Hvis du fjerner krysset for alle, viser kiosken «Select at least one child to check out.», og hentknappene er deaktivert til du har krysset av for minst ett barn.

## Kontrollere hvem som henter

Utsjekkingsskjermen spør hvem som henter barna:

- **Trusted pickup people** for husstanden vises som kort du kan trykke på, med bilde og relasjon — trykk på personen som står foran deg.
- **Voksne i husstanden** vises også i et bilderutenett.
- **Other** lar deg skrive inn et navn (minst 2 tegn) på noen som ikke står på listen, og deretter trykke på **Check Out**.

Hvis et navn du skriver inn, stemmer med noen som er markert som **Not Authorized** for husstanden – treffet er tolerant for store og små bokstaver, ordrekkefølge og små skrivefeil – blokkerer kiosken utsjekkingen med en advarsel **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* En ansatt kan velge **Override** for å fortsette likevel. Oppmøteregistreringen viser da hentepersonen som «OVERRIDE: » etterfulgt av navnet som ble skrevet inn, slik at avviket er synlig senere.

Når du trykker på en hentepersonen (eller skriver inn et navn under **Other** og trykker på **Check Out**), sjekkes de valgte barna ut. Utsjekkingstidspunktet og hentepersonens navn lagres på hvert barns oppmøteregistrering, og ansatte kan se dem i B1 Admin som **Checked Out** og **Picked Up By**. Se [Innsjekkingsdetaljer](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Godkjente og ikke-autoriserte hentepersoner administreres av kirkens ansatte på hver persons side i B1 Admin — se [Innsjekkingssikkerhet](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Tilkalle en forelder

Trenger du en forelder under gudstjenesten — bleieskift, et barn som gråter? Fra utsjekkingsskjermen på en betjent stasjon kan ansatte sende en **tilkalling**: en tekstmelding til barnets foreldre eller foresatte via kirkens leverandør av tekstmeldinger.

1. Skriv inn barnets sikkerhetskode (eller finn familien på navn), slik at innsjekkingen vises på skjermen.
2. Trykk på **Page parent**.
3. Trykk på den forhåndsdefinerte meldingen — **Please come to Nursery.** (med barnets rom for henting) eller **Please come to check-in.** når ingen rom gjelder — eller skriv inn en **Custom message** og trykk på **Send custom message**.
4. Kiosken viser **Sent to 2 phone(s). 0 skipped.** Foreldre som har reservert seg mot tekstmeldinger eller ikke har mobilnummer, hoppes over. Trykk på **OK** for å lukke.

Hvis kirken ikke har en leverandør av tekstmeldinger, sier kiosken **No SMS provider configured -- set one up in B1Admin Texting settings.**

## Skrive ut etiketter på nytt {#reprinting-labels}

Hvis en navnelapp eller hentelapp er mistet eller skadet, kan ansatte på en betjent stasjon skrive ut familiens etiketter på nytt fra utsjekkingsskjermen: skriv inn sikkerhetskoden (eller finn familien på navn), og trykk deretter på **Reprint labels**. Utskriften bruker samme skriver, etikettmaler og sikkerhetskode som den opprinnelige innsjekkingen, og kiosken bekrefter med **Labels sent to printer**. Hvis familiens grupper ikke skriver ut etiketter, står det **No labels to print.**

Når du finner en familie etter navn og barna ble sjekket inn til forskjellige tider, beholder hver etikett koden fra sin egen innsjekking. **Skriv ut etiketter på nytt** er slått av hvis noen av innsjekkingene på skjermen mangler en sikkerhetskode på 4 tegn.

## Nødvarsling {#emergency-broadcast}

I en nødssituasjon kan ansatte sende tekstmelding til foresatte til **alle innsjekkede barn** i den aktuelle gudstjenesten samtidig:

1. Åpne kioskens [administratorinnstillinger](../getting-started/admin-settings.md) (sju raske trykk på logoen i toppen, pluss PIN-koden hvis den er satt).
2. Trykk på **Emergency broadcast**. Dette alternativet fungerer på alle stasjoner, ikke bare betjente.
3. Trykk på **service** du vil varsle. Kioskens gjeldende gudstjeneste er forhåndsvalgt; meldingen går til foresatte til alle som er sjekket inn til den gudstjenesten i dag.
4. Skriv inn **Message** (minst 2 tegn), og skriv deretter **EMERGENCY** i feltet **Type EMERGENCY to confirm** — knappen **Send broadcast** er deaktivert til du har gjort det.
5. Kiosken viser **Sent to 42 phone(s). 3 skipped.** — hoppet over betyr at personen har reservert seg mot tekstmeldinger, eller at det ikke finnes mobilnummer på fil. Trykk på **OK** for å lukke.

:::warning
Varselet sendes til alle innsjekkede husstander for den valgte gudstjenesten. Bruk det kun ved reelle nødssituasjoner — evakuering, innelåsing, farlig vær.
:::

## Relaterte artikler

- [Fullføre innsjekking](./completing-checkin.md) — hvor sikkerhetskoder og hentelapper kommer fra
- [Innsjekkingssikkerhet](../../b1-admin/attendance/checkin-safety.md) — konfigurere kapasitet, forhold, hentepersoner og kravet om leverandør av tekstmeldinger
- [Skriveroppsett](../getting-started/printer-setup.md) — konfigurasjon av etikettskriver
- [Administratorinnstillinger og kiosk-PIN](../getting-started/admin-settings.md) — slå på betjent stasjonsmodus

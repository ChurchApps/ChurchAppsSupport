---
title: "Betalte påmeldinger"
description: "Sett opp betalte påmeldinger til arrangementer i B1 Admin: prisede deltakertyper, depositum, tilleggsvalg, rabattkoder, betal senere, venteliste, og registrering av betalinger og refusjoner."
---

# Betalte påmeldinger

<div class="article-intro">

Påmelding til arrangementer kan gå utover en enkel deltakerteller. Du kan definere prisede deltakertyper (som Adult og Child) med valgfritt depositum og aldersgrenser, tilby valgfrie tilleggsvalg med egne priser og antall, lage rabattkoder og ta imot betaling ved påmelding via menighetens eksisterende givertjeneste. Medlemmer kan betale senere med kontanter eller sjekk når du tillater det, og ansatte kan registrere disse betalingene og utstede refusjoner fra deltakerlisten. Når et arrangement blir fullt, holder en valgfri venteliste interesserte medlemmer i kø og flytter dem automatisk opp når plasser blir ledige.

</div>

## Opplæringsvideo

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Aktiver påmelding på arrangementet først -- se [Creating Calendars](./creating-calendars.md#enabling-event-registration)
- Du trenger tillatelsen **Edit Content** for å åpne sidene for påmeldinger, **View Registrations** for å se deltakerlisten, og **Edit Registrations** for å lagre deltakertyper, valg og rabattkoder, legge til deltakere, registrere betalinger og refusjoner, sende saldopåminnelser og flytte opp, kansellere, gjenopprette eller slette påmeldinger. Alle tre finnes i seksjonen **Content** i [Roller og tillatelser](../settings/roles-permissions.md).
- For å ta imot betalinger på nett må menigheten din ha [nettbasert giving konfigurert](../donations/online-giving-setup.md) (Stripe, PayPal eller Kingdom Funding). Gratis arrangementer trenger ingen giving-oppsett. Uten nettbasert giving fungerer betalte påmeldinger fortsatt, men folk betaler menigheten direkte. Se [Churches Without Online Giving](#churches-without-online-giving).

</div>

## Åpne innstillinger for påmelding

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), velger **Calendars > Registrations** og klikker på arrangementet ditt (eller klikker på arrangementet i kalenderen og velger **Manage Registrations**).
2. Klikk **Edit settings**. Kortet **Registration Settings** viser de grunnleggende innstillingene -- **Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions** og **Confirmation Message** -- med en knapp **Save Settings**.
3. Under de grunnleggende innstillingene finner du tre trekkspill: **Attendee Types**, **Selections** og **Discount Codes**. Hver har sin egen knapp **Save**, separat fra **Save Settings**. B1 varsler deg hvis du prøver å forlate siden med ulagrede endringer der. Klikk **Back to Registrations** for å gå tilbake til deltakerlisten.

## Kopiere oppsett fra et annet arrangement {#copying-setup-from-another-event}

Hvis du kjører det samme arrangementet igjen (en årlig retrett, eller VBS hver sommer), kopier oppsettet i stedet for å skrive inn alle prisene på nytt.

1. Åpne påmeldingssiden for det nye arrangementet og klikk **Edit settings**.
2. Klikk **Copy setup from another event** øverst på kortet **Registration Settings**. Knappen er gråtonet så lenge du har ulagrede endringer. Lagre eller forkast dem først.
3. Velg arrangementet i **Copy from**. Listen viser alle andre arrangementer med påmelding slått på, nyeste først, hver med datoen sin. Hvis det ikke finnes noen, sier dialogen "No other events have registration turned on."
4. Klikk **Copy Setup**. En melding bekrefter "Setup copied from" arrangementet du valgte, og de tre trekkspillene lastes på nytt med de kopierte radene.

Kopien tar med innstillingene **Capacity**, **Enable Waitlist**, **Tags** og **Registration Questions**, pluss alle deltakertyper (med pris, depositum, kapasitet og aldersgrense), valg og rabattkoder. Påmeldinger kopieres aldri. Hvis dette arrangementet allerede har en deltakertype eller et valg med samme navn, eller en rabattkode med samme kode, beholdes den eksisterende som den er. Åpnings- og stengingsdatoene for påmelding, bryterne for betal senere og avbestilling selv, og bekreftelsesmeldingen kopieres ikke. Sjekk dem derfor før du åpner for påmelding.

## Betalings- og avbestillingsalternativer {#payment-and-cancellation-options}

Disse innstillingene i kortet **Registration Settings** styrer hvordan medlemmer betaler, om de kan avbestille på nett, og hva bekreftelsesen på e-post sier. Klikk **Save Settings** etter å ha endret dem.

- **Members can cancel their own registration** -- Er på som standard. Slår du den av, forsvinner lenken **Cancel Registration** fra medlemmets side [My Registrations](../../b1-church/events/my-registrations.md), og de må kontakte menigheten. Ansatte kan fortsatt avbestille alle påmeldinger fra deltakerlisten.
- **Allow pay later (cash or check)** -- Er av som standard. Når den er på, tilbyr betalingssteget på et betalt arrangement en knapp **Register and Pay Later** under kortskjemaet, med teksten "Or register now and pay by cash or check at the event." Påmeldingen lagres som **pending** med hele beløpet som utestående saldo. Menigheter uten nettbasert giving tillater alltid betaling senere (se [Churches Without Online Giving](#churches-without-online-giving)).
- **Confirmation Message** -- Valgfri ren tekst (opptil 2 000 tegn) som legges til i bekreftelses-e-posten for påmeldingen, for eksempel veibeskrivelse, hva man bør ta med, eller en møtelenke. Linjeskift beholdes. Personer som blir med på ventelisten får ikke meldingen, fordi de ikke har en plass ennå. Tøm boksen for å slutte å sende den.

## Deltakertyper {#attendee-types}

Deltakertyper lar deg ta ulike priser for ulike typer deltakere, og sette en egen grense for hver enkelt.

1. Utvid trekkspillet **Attendee Types** og klikk **Add Type**.
2. Skriv inn et **Name** (f.eks. "Adult", "Child", "Student").
3. Angi en **Price**. Bruk 0 for en gratis type.
4. Angi eventuelt et **Deposit** for å ta mindre enn full pris ved påmelding (se [Deposits](#deposits)).
5. Angi eventuelt en **Capacity** for bare denne typen (f.eks. bare 20 plasser for Child). La feltet stå tomt for ingen grense per type.
6. Angi eventuelt en **Min age** og **Max age**. Aldrene er i år og inkluderende, så en Child-type fra 0 til 12 inkluderer 12-åringer. Når et medlem krysser av for et husstandsmedlem hvis fødselsdato passer innenfor aldersgrensen til en type, velger påmeldingssiden den typen for dem. De kan fortsatt velge en annen type.
7. Angi eventuelt **Sort** for å styre rekkefølgen typene vises i.
8. Klikk **Save**.

For å fjerne en lagret type klikker du på slettikonet og bekrefter "Remove this item? This cannot be undone."; den fjernes med en gang. Valg og rabattkoder fjernes på samme måte. For å lagre deltakertyper, valg og rabattkoder trenger du tillatelsen **Edit Registrations**.

Under påmelding velger hver deltaker en type. Typer som er utsolgt, vises som **Sold out** og kan ikke velges. Deltakerlisten viser hver deltakers type og løpende antall per type.

### Depositum {#deposits}

Et depositum lar folk reservere en plass ved å betale en del av prisen og betale resten senere. Skriv det inn i feltet **Deposit** for typen. Det må være mer enn 0 og høyst lik prisen. B1 viser "More than 0, up to the price" og lagrer ikke en type med ugyldig depositum.

Når noen betaler på nett ved påmelding, belastes hver deltaker av den typen med depositumet i stedet for full pris. Valg belastes fortsatt med full pris, og beløpet som belastes er aldri mer enn totalen etter eventuell rabattkode. Betalingssteget viser **Due today** og **Balance due later** under totalen, slik at den påmeldte vet hva de skylder. Resten ligger på påmeldingen som utestående saldo. Medlemmet kan betale den fra [My Registrations](../../b1-church/events/my-registrations.md) med **Complete payment**, eller du kan registrere den når de betaler på stedet (se [Recording Payments and Refunds](#recording-payments-and-refunds)).

Et depositum lik prisen belaster full pris. Hvis den påmeldte velger **Register and Pay Later**, belastes ingenting ved påmelding, og hele beløpet forfaller.

## Valg

Valg er valgfrie tilleggsprodukter med pris -- T-skjorter, måltidsplaner, oppgraderinger av aktiviteter.

1. Utvid trekkspillet **Selections** og klikk **Add Selection**.
2. Skriv inn et **Name**, en valgfri **Description** og en **Price** (0 vises som "Free").
3. Angi eventuelt en **Capacity** (totalt tilgjengelig på tvers av alle påmeldinger) og en **Max Qty** (det mest én påmelding kan bestille).
4. Klikk **Save**.

De påmeldte velger antall under påmeldingen, og totalene teller mot kapasiteten, slik at du aldri selger for mye.

## Rabattkoder

1. Utvid trekkspillet **Discount Codes** og klikk **Add Discount Code**.
2. Skriv inn **Code** som de påmeldte skal skrive.
3. Velg **Type** -- **Percent** eller **Amount** -- og angi **Value**.
4. Begrens koden eventuelt med en **Start Date** / **End Date**, en **Min Members** (minimum antall deltakere på påmeldingen) og **Max Uses**.
5. Klikk **Save**.

Hver kode viser et antall **Uses**, slik at du ser hvor ofte den er innløst. De påmeldte får umiddelbar tilbakemelding når de bruker en kode, inkludert tydelige meldinger når en kode er utløpt, ikke har startet ennå, eller krever flere deltakere.

## Venteliste {#waitlist}

Slå på **Enable Waitlist** i kortet Registration Settings. Når arrangementet ikke har plass til alle på en ny påmelding:

- Nye påmeldte tilbys en plass på ventelisten i stedet for å bli avvist. De fullfører samme påmelding (betaling hoppes over mens de står på ventelisten).
- Når noen avbestiller, blir den påmeldingen som har ventet lengst og som får plass i de ledige plassene, **flyttet opp automatisk** og får en e-post om at en plass er blitt ledig. Hvis de skylder et beløp, lenker e-posten til [My Registrations](../../b1-church/events/my-registrations.md) på menighetens B1-nettsted, der de kan fullføre betalingen.
- Du kan flytte opp noen manuelt når som helst med handlingen **Promote** på en rad på ventelisten. Dette er nyttig etter at du har økt kapasiteten på arrangementet.

:::info
Oppflyttede påmeldinger forblir *pending* til eventuelt saldo er betalt. Når de betaler (eller det ikke er noe å betale), bekreftes de.
:::

## Deltakerlisten {#the-registration-roster}

Dette avsnittet dekker pengedelen av deltakerlisten. For listesiden, kolonnene i deltakerlisten, filtrene, **Add Attendee**, **Export CSV** og handlingene for å kansellere, gjenopprette, flytte opp og slette fullt ut, se [Managing Registrations](./managing-registrations.md).

Åpne et arrangement fra siden Registrations for å se alle påmeldinger. Korttittelen viser hvor mange påmeldinger som holder en plass (for eksempel *Registrations (18)*). Bare ventende og bekreftede påmeldinger teller. Når personer står på venteliste, legger tittelen til antallet (for eksempel *· 3 waitlisted*), og det samme antallet vises under kapasitetsstolpen. Det større tallet over kapasitetsstolpen teller **personer** i stedet for påmeldinger -- alle på hver pending- eller confirmed-påmelding -- slik at en familie på fire teller som fire. Kapasitetsgrensen gjelder personer, så det er dette tallet du skal sammenligne med kapasiteten. Tabellen viser **Name**, **Members**, **Type** (hver deltakers type), **Paid / Total** (med en saldoadvarsel når det fortsatt skyldes penger), **Status** og **Date**, pluss brikker med antall per type over tabellen.

- Klikk på detaljikonet i en rad for å åpne dialogen **Registration Details** -- medlemmer med sine typer, valg med antall og priser, betalt/saldo, en tabell **Payments** som lister alle betalinger og refusjoner (**Amount**, **Method**, **Kind**, **Date**), og den påmeldtes svar når arrangementet har spørsmål. Refusjoner vises som negative beløp, og "No payments recorded." vises helt til det finnes én.
- **Export CSV** laster ned deltakerlisten med kolonner for medlemmer, deltakertyper, valg, betalt/totalt/saldo, status og én kolonne per påmeldingsspørsmål. Hvis du har filtre slått på, eksporteres bare de påmeldingene du kan se.
- **Add Attendee** registrerer en påmelding som er gjort på stedet eller per telefon for en hvilken som helst person i menigheten din. Velg personen og, på et betalt arrangement, deltakertypen. Kortet deres belastes ikke: en betalt påmelding lagres som **pending** med hele beløpet som utestående saldo. Hvis menigheten har nettbasert giving, kan personen betale fra [My Registrations](../../b1-church/events/my-registrations.md). Ellers må du ta imot betalingen på stedet og [registrere betalingen](#recording-payments-and-refunds). Du trenger tillatelsen **Edit Registrations** for å legge til deltakere. En person som allerede står på en annen aktiv påmelding til arrangementet, kan ikke legges til igjen.
- **Send Balance Reminder** vises når noen skylder penger (se [Sending Balance Reminders](#sending-balance-reminders)).

### Filtrere deltakerlisten

Filterbrikker over tabellen avgrenser listen. Klikk på en brikke for å slå den på, og klikk igjen for å slå den av. Du kan kombinere dem.

- **Confirmed**, **Pending**, **Waitlisted** og **Cancelled** -- Viser én status. En brikke vises bare når minst én påmelding har den statusen.
- Én brikke per deltakertype -- Vises når arrangementet har mer enn én type. Viser påmeldinger med minst én deltaker av den typen.
- **Balance due** -- Viser påmeldinger som fortsatt skylder penger.
- **Unanswered questions only** -- Vises når arrangementet har Registration Questions. Viser påmeldinger uten svar ennå.

Hvis ingenting passer, står det "No registrations match these filters." i listen.

### Redigere en påmelding {#editing-a-registration}

1. Klikk på detaljikonet i raden for å åpne **Registration Details**, og klikk deretter **Edit**. (Avbestilte påmeldinger kan ikke redigeres.)
2. Endre hver persons fornavn, etternavn eller **Type** (hver type viser prisen sin; **No type** tilbys også). Klikk på fjernikonet for å ta noen av, eller klikk **Add Person** og søk etter noen i menigheten din for å legge til dem. Personer som allerede står på påmeldingen, utelates fra søket. Hver person må ha fornavn og etternavn.
3. Hvis arrangementet har valg, endrer du **Qty** for hvert av dem, opp til valgets **Max Qty**.
4. Klikk **Save**.

Totalen beregnes på nytt når du lagrer, men ingenting belastes eller refunderes. Hvis den nye totalen gir et saldo, kan medlemmet betale det fra My Registrations, eller du kan registrere en betaling. Hvis den går under det de allerede har betalt, registrerer du en refusjon for differansen. Kapasiteten for typer og valg gjelder fortsatt, så B1 forteller deg hvis en type eller et valg du valgte er fullt.

### Avbestille, gjenopprette og slette

Ikonene på slutten av hver rad (hold musepekeren for å se navnene deres) inkluderer:

- **Cancel Registration** -- Markerer påmeldingen som avbestilt etter at du har bekreftet. Den påmeldte får en e-post om at den er avbestilt, plassen frigjøres, og hvis arrangementet har venteliste, flyttes neste person opp automatisk. Betalinger forblir registrert.
- **Restore** -- Vises i stedet for Cancel på en avbestilt påmelding. Den blir **Pending** igjen hvis den fortsatt skylder penger, eller **Confirmed** hvis ikke. Gjenoppretting avvises, med en melding, hvis arrangementet nå er fullt, en av deltakertypene er full, rabattkoden ikke har flere bruk igjen, eller personen siden har meldt seg på igjen på en annen påmelding.
- **Delete** -- Fjerner påmeldingen permanent etter at du har bekreftet. En påmelding med betalinger kan ikke slettes: B1 viser "This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records."

## Registrere betalinger og refusjoner {#recording-payments-and-refunds}

Når noen betaler med kontanter eller sjekk, eller du må gi penger tilbake, registrerer du det i dialogen **Registration Details**, slik at deltakerlisten og medlemmets saldo stemmer. Du trenger tillatelsen **Edit Registrations** for å se disse knappene.

### Registrere en betaling med kontanter eller sjekk

1. I deltakerlisten klikker du på detaljikonet i raden for å åpne **Registration Details**.
2. Klikk **Record Payment**. Knappen vises bare når påmeldingen har et utestående saldo og ikke er avbestilt eller på venteliste.
3. Skriv inn **Amount**. Det starter med hele saldoet og kan ikke være mer enn det utestående beløpet.
4. Velg **Method**: **Cash**, **Check** eller **Other**. For en sjekk kan du skrive inn et **Check Number**.
5. Klikk **Record Payment**.

Betalingen vises i tabellen **Payments**, og saldoet går ned. En **pending**-påmelding blir **confirmed** når den er betalt i sin helhet.

### Refundere en nettbetaling

Hver nettbetaling med kort i tabellen **Payments** har en knapp **Refund**.

1. Klikk **Refund** på betalingen.
2. I dialogen **Refund Payment** skriver du inn **Amount**. Du kan refundere hele eller deler av betalingen, opp til det som ikke allerede er refundert.
3. Klikk **Refund**.

Refusjonen går tilbake til det opprinnelige kortet eller bankkontoen via betalingsleverandøren din, og kan ikke angres. Hvis leverandøren avviser den, registreres ingenting, og B1 viser feilmeldingen.

### Registrere en refusjon i kontanter eller med sjekk

Bruk **Record Refund** når du gir penger tilbake utenfor betalingsleverandøren din (for eksempel kontanter ved døren eller en sjekk fra menigheten).

1. I **Registration Details** klikker du på **Record Refund**. Knappen vises når påmeldingen har fått betalt noe.
2. Skriv inn **Amount** (feltet starter tomt; dialogen viser **Up to** det betalte beløpet), velg **Method**, og legg til et **Check Number** for en sjekk.
3. Klikk **Record Refund**.

:::info
En refusjon reduserer det betalte beløpet, så med mindre du også senker totalen for påmeldingen, går utestående saldo opp med det refunderte beløpet. Refusjoner endrer aldri statusen til en påmelding: avbestill påmeldingen separat hvis personen ikke kommer.
:::

## Sende saldopåminnelser {#sending-balance-reminders}

Når påmeldte fortsatt skylder penger, vises en knapp **Send Balance Reminder** over deltakerlisten.

1. Klikk **Send Balance Reminder**.
2. Bekreft ledeteksten, som sier hvor mange påmeldte som får e-post.

Hver påmeldt som er pending eller confirmed og skylder penger, får en e-post som viser arrangementet, totalen, hva de har betalt og utestående saldo, med en lenke for å betale fra [My Registrations](../../b1-church/events/my-registrations.md). Avbestilte påmeldinger og påmeldinger på venteliste hoppes over, og personer uten e-postadresse kan ikke nås. En melding viser hvor mange påminnelser som ble sendt. B1 holder ikke oversikt over tidligere påminnelser, så hvert klikk sender e-post til alle som fortsatt skylder.

## Slik fungerer betaling

Betalinger går gjennom den samme givertjenesten menigheten din allerede bruker til gaver. Kortopplysninger går rett til leverandøren og berører aldri B1s servere. Priser beregnes alltid på serveren ut fra de konfigurerte typene, valgene og rabattkodene, slik at en påmeldt ikke kan manipulere totalen. Innloggede medlemmer kan betale med et lagret kort. Gjester legger inn et kort ved kassen og må krysse av for **I'm not a robot** før de betaler.

### Menigheter uten nettbasert giving {#churches-without-online-giving}

Hvis menigheten din ikke har satt opp en givertjeneste, kan betalte arrangementer likevel ta imot påmeldinger. Betalingssteget forteller de påmeldte at nettbetaling ikke er tilgjengelig, og at de kan betale menigheten direkte. En knapp **Register and Pay Later** lagrer påmeldingen. Den lagres som **pending** med hele beløpet som utestående saldo, og den vises i deltakerlisten med en saldoadvarsel. Når de betaler, bruker du **Record Payment** i dialogen Registration Details (se [Recording Payments and Refunds](#recording-payments-and-refunds)). Når saldoet er betalt i sin helhet, bekreftes påmeldingen.

## Relaterte artikler

- [Creating Calendars](./creating-calendars.md#enabling-event-registration) -- aktiver påmelding og de grunnleggende innstillingene
- [Managing Registrations](./managing-registrations.md) -- listen over påmeldinger, kolonnene i deltakerlisten, filtre, eksporter og radhandlinger
- [Online Giving Setup](../donations/online-giving-setup.md) -- konfigurer betalingsleverandøren som brukes ved kassen
- [Registering for Events](../../b1-church/events/registering.md) -- hva medlemmene ser når de melder seg på
- [My Registrations](../../b1-church/events/my-registrations.md) -- hvordan medlemmer betaler saldoer, svarer på spørsmål og redigerer eller avbestiller påmeldinger

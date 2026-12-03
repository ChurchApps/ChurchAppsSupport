---
title: "Betalte påmeldinger"
description: "Sett opp betalte påmeldinger til hendelser i B1 Admin: prissatte deltakertyper, tilleggsvalg, forskudd, rabattkoder, betaling senere, ventelister, og registrering av betalinger og refusjoner."
---

# Betalte påmeldinger

<div class="article-intro">

Påmelding til hendelser kan gå lenger enn en enkel deltakerteller. Du kan definere prissatte deltakertyper (for eksempel voksen og barn) med valgfritt forskudd og aldersgrenser, tilby valgfrie tilleggsvalg med egne priser og antall, lage rabattkoder, og ta imot betaling ved påmelding via menighetens eksisterende giveleverandør. Medlemmer kan betale senere med kontanter eller sjekk når du tillater det, og ansatte kan registrere disse betalingene og utstede refusjoner fra deltakerlisten. Når en hendelse blir full, holder en valgfri venteliste interesserte medlemmer i kø og flytter dem opp automatisk etter hvert som plasser blir ledige.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="eGSZv24Dlzk" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Aktiver påmelding på hendelsen først – se [Opprette kalendere](./creating-calendars.md#enabling-event-registration)
- Du trenger tillatelsen **Edit Content** for å åpne påmeldingssidene, **View Registrations** for å se deltakerlisten, og **Edit Registrations** for å lagre deltakertyper, valg og rabattkoder, legge til deltakere, registrere betalinger og refusjoner, sende saldopåminnelser, og flytte opp, avlyse, gjenopprette eller slette påmeldinger. Alle tre finnes i delen **Content** under [Roller og tillatelser](../settings/roles-permissions.md).
- For å ta imot betalinger på nett må menigheten din ha [nettbasert giving satt opp](../donations/online-giving-setup.md) (Stripe, PayPal eller Kingdom Funding). Gratis hendelser trenger ikke noe oppsett for giving. Uten nettbasert giving fungerer betalte påmeldinger fortsatt, men folk betaler menigheten direkte – se [Menigheter uten nettbasert giving](#churches-without-online-giving).

</div>

## Åpne innstillingene for påmelding {#opening-registration-settings}

1. I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), velger **Calendars > Registrations**, og klikker på hendelsen din (eller klikker på hendelsen i kalenderen og velger **Manage Registrations**).
2. Klikk **Edit settings**. Kortet **Registration Settings** viser grunnleggende innstillinger – **Enable Registration**, **Capacity**, **Enable Waitlist**, **Members can cancel their own registration**, **Allow pay later (cash or check)**, **Registration Opens/Closes**, **Tags**, **Registration Questions** og **Confirmation Message** – med knappen **Save Settings**.
3. Under de grunnleggende innstillingene finner du tre seksjoner som kan utvides: **Attendee Types**, **Selections** og **Discount Codes**. Hver har sin egen knapp **Save**, separat fra **Save Settings**. B1 varsler deg hvis du forsøker å forlate siden med ulagrede endringer i dem. Klikk **Back to Registrations** for å gå tilbake til deltakerlisten.

## Kopiere oppsettet fra en annen hendelse {#copying-setup-from-another-event}

Hvis du kjører samme type hendelse igjen (en årlig retrett, eller VBS hver sommer), kan du kopiere oppsettet i stedet for å skrive inn alle prisene på nytt.

1. Åpne påmeldingssiden for den nye hendelsen og klikk **Edit settings**.
2. Klikk **Copy setup from another event** øverst på kortet **Registration Settings**. Knappen er nedtonet så lenge du har ulagrede endringer; lagre eller forkast dem først.
3. Velg hendelsen i **Copy from**. Listen viser alle andre hendelser med påmelding slått på, nyeste først, hver med datoen sin. Finnes det ingen, står det «No other events have registration turned on» i dialogen.
4. Klikk **Copy Setup**. En melding bekrefter «Setup copied from» hendelsen du valgte, og de tre seksjonene lastes på nytt med de kopierte radene.

Kopien tar med seg innstillingene **Capacity**, **Enable Waitlist**, **Tags** og **Registration Questions**, pluss alle deltakertyper (med pris, forskudd, kapasitet og aldersgrense), valg og rabattkoder. Påmeldinger kopieres aldri. Hvis denne hendelsen allerede har en deltakertype eller et valg med samme navn, eller en rabattkode med samme kode, beholdes den eksisterende som den er. Datoene for åpning og stenging av påmelding, bryterne for betaling senere og avbestilling selv, og bekreftelsesmeldingen kopieres ikke, så sjekk dem før du åpner påmeldingen.

## Betaling og avbestilling {#payment-and-cancellation-options}

Disse innstillingene i kortet **Registration Settings** styrer hvordan medlemmer betaler, om de kan avbestille på nett, og hva bekreftelses-e-posten deres sier. Klikk **Save Settings** etter å ha endret dem.

- **Members can cancel their own registration** – På som standard. Slår du den av, forsvinner lenken **Cancel Registration** fra medlemmets side [Mine påmeldinger](../../b1-church/events/my-registrations.md), og de må kontakte menigheten. Ansatte kan fortsatt avlyse alle påmeldinger fra deltakerlisten.
- **Allow pay later (cash or check)** – Av som standard. Når den er på, viser betalingssteget for en betalt hendelse en knapp **Register and Pay Later** under kortskjemaet, med teksten «Or register now and pay by cash or check at the event.» Påmeldingen lagres som **pending** med hele beløpet som utestående saldo. Menigheter uten nettbasert giving tillater alltid betaling senere (se [Menigheter uten nettbasert giving](#churches-without-online-giving)).
- **Confirmation Message** – Valgfri ren tekst (opptil 2 000 tegn) som legges til i bekreftelses-e-posten for påmeldingen, for eksempel veibeskrivelse, hva man skal ta med, eller en møtelenke. Linjeskift beholdes. Personer som blir med på ventelisten får ikke meldingen, fordi de ikke har en plass ennå. Tøm feltet for å slutte å sende den.

## Deltakertyper {#attendee-types}

Deltakertyper lar deg ta ulike priser for ulike typer deltakere – og begrense hver type for seg.

1. Utvid seksjonen **Attendee Types** og klikk **Add Type**.
2. Skriv inn et **Name** (f.eks. «Voksen», «Barn», «Elev»).
3. Angi en **Price**. Bruk 0 for en gratis type.
4. Angi eventuelt et **Deposit** for å ta mindre enn full pris ved påmelding (se [Forskudd](#deposits)).
5. Angi eventuelt en **Capacity** for bare denne typen (f.eks. bare 20 plasser for barn). La feltet stå tomt for ingen grense per type.
6. Angi eventuelt en **Min age** og **Max age**. Aldrene er i år, og grensene er inkluderende, så en barnetype på 0 til 12 år inkluderer 12-åringer. Når et medlem krysser av for en husstandsmedlem hvis fødselsdato passer innenfor en types aldersgrense, velger påmeldingssiden den typen for vedkommende. De kan fortsatt velge en annen type.
7. Angi eventuelt **Sort** for å styre rekkefølgen typene vises i.
8. Klikk **Save**.

For å fjerne en lagret type klikker du på slettikonet og bekrefter «Remove this item? This cannot be undone.»; den fjernes med én gang. Valg og rabattkoder fjernes på samme måte. Å lagre deltakertyper, valg og rabattkoder krever tillatelsen **Edit Registrations**.

Under påmeldingen velger hver deltaker en type; typer som er utsolgt, vises som **Sold out** og kan ikke velges. Deltakerlisten viser hver deltakers type og løpende antall per type.

### Forskudd {#deposits}

Et forskudd lar folk reservere en plass ved å betale deler av prisen og betale resten senere. Angi det i typens felt **Deposit**. Det må være større enn 0 og ikke høyere enn prisen; B1 viser «More than 0, up to the price» og lagrer ikke en type med ugyldig forskudd.

Når noen betaler på nett ved påmelding, belastes hver deltaker av den typen med forskuddet i stedet for full pris. Valg belastes fortsatt i sin helhet, og beløpet som belastes er aldri høyere enn totalen etter en eventuell rabattkode. Betalingssteget viser **Due today** og **Balance due later** under totalbeløpet, slik at den påmeldte vet hva de skylder. Resten står på påmeldingen som utestående saldo, som medlemmet kan betale fra [Mine påmeldinger](../../b1-church/events/my-registrations.md) med **Complete payment**, eller som du kan registrere når de betaler på stedet (se [Registrere betalinger og refusjoner](#recording-payments-and-refunds)).

Et forskudd lik prisen belastes full pris. Hvis den påmeldte velger **Register and Pay Later**, belastes ingenting ved påmelding, og hele beløpet forfaller.

## Valg {#selections}

Valg er valgfrie, prissatte tillegg – T-skjorter, måltidspakker, oppgraderinger til aktiviteter.

1. Utvid seksjonen **Selections** og klikk **Add Selection**.
2. Skriv inn et **Name**, en valgfri **Description** og en **Price** (0 vises som «Free»).
3. Angi eventuelt en **Capacity** (totalt tilgjengelig på tvers av alle påmeldinger) og en **Max Qty** (det største antallet én påmelding kan bestille).
4. Klikk **Save**.

Påmeldte velger antall under påmeldingen, og totalene telles mot kapasiteten, slik at du aldri selger for mye.

## Rabattkoder {#discount-codes}

1. Utvid seksjonen **Discount Codes** og klikk **Add Discount Code**.
2. Skriv inn **Code** som de påmeldte skal skrive inn.
3. Velg **Type** – **Percent** eller **Amount** – og angi **Value**.
4. Begrens koden eventuelt med **Start Date** / **End Date**, **Min Members** (minimum antall deltakere på påmeldingen) og **Max Uses**.
5. Klikk **Save**.

Hver kode viser en teller **Uses**, slik at du ser hvor ofte den er brukt. De påmeldte får umiddelbar tilbakemelding når de bruker en kode – inkludert tydelige meldinger når en kode har utløpt, ikke har startet ennå, eller krever flere deltakere.

## Venteliste {#waitlist}

Slå på **Enable Waitlist** i kortet Registration Settings. Når hendelsen når kapasiteten:

- Nye påmeldte får tilbud om en plass på ventelisten i stedet for å bli avvist. De fullfører den samme påmeldingen (betaling hoppes over mens de står på ventelisten).
- Når noen avbestiller, blir den eldste påmeldingen på ventelisten **flyttet opp automatisk**, og får en e-post om at en plass er blitt ledig. Hvis de skylder et beløp, lenker e-posten dem til [Mine påmeldinger](../../b1-church/events/my-registrations.md) på menighetens B1-side, der de kan betale.
- Du kan flytte opp noen manuelt når som helst med handlingen **Promote** på en rad på ventelisten – nyttig etter at du har økt kapasiteten for hendelsen.

:::info
Påmeldinger som er flyttet opp, forblir *ventende* til eventuelt beløp er betalt. Når betalingen er gjort (eller det ikke er noe å betale), bekreftes påmeldingen.
:::

## Deltakerlisten {#the-registration-roster}

Denne seksjonen handler om den økonomiske siden av deltakerlisten. For listesiden, kolonnene i deltakerlisten, filtrene, **Add Attendee**, **Export CSV**, og handlingene avlys, gjenopprett, flytt opp og slett i sin helhet, se [Administrere påmeldinger](./managing-registrations.md).

Åpne en hendelse fra siden Registrations for å se alle påmeldinger. Kortets tittel viser hvor mange påmeldinger som har en plass i forhold til kapasiteten (for eksempel *Registrations (18 / 20)*). Bare ventende og bekreftede påmeldinger teller; når folk står på ventelisten, legges antallet til i tittelen (for eksempel *· 3 waitlisted*), og det samme antallet vises under kapasitetslinjen. Tallet over kapasitetslinjen teller **personer** i stedet for påmeldinger – alle på hver ventende eller bekreftede påmelding – slik at en familie på fire telles som fire. Selve kapasitetsgrensen teller fortsatt påmeldinger. Tabellen viser **Name**, **Members**, **Type** (hver deltakers type), **Paid / Total** (med en saldoadvarsel når det fortsatt skylles penger), **Status** og **Date**, pluss brikker med antall per type over tabellen.

- Klikk på detaljikonet på en rad for å åpne dialogen **Registration Details** – medlemmer med sine typer, valg med antall og priser, betalt/saldo, en tabell **Payments** som lister hver betaling og refusjon (**Amount**, **Method**, **Kind**, **Date**), og den påmeldtes svar når hendelsen har spørsmål. Refusjoner vises som negative beløp, og «No payments recorded.» vises til det finnes en betaling.
- **Export CSV** laster ned deltakerlisten med kolonner for medlemmer, deltakertyper, valg, betalt/totalt/saldo, status og én kolonne per påmeldingsspørsmål. Hvis du har slått på filtre, eksporteres bare de påmeldingene du kan se.
- **Add Attendee** registrerer en påmelding gjort på papir eller telefon for en hvilken som helst person i menigheten din. Velg personen og – på en betalt hendelse – deltakertypen. Kortet deres belastes ikke: en betalt påmelding lagres som **pending** med hele beløpet som utestående saldo. Hvis menigheten din har nettbasert giving, kan personen betale via [Mine påmeldinger](../../b1-church/events/my-registrations.md); ellers må du ta inn betalingen på stedet og [registrere betalingen](#recording-payments-and-refunds). Du trenger tillatelsen **Edit Registrations** for å legge til deltakere. En person som allerede står på en annen aktiv påmelding til hendelsen, kan ikke legges til igjen.
- **Send Balance Reminder** vises når noen skylder penger (se [Sende saldopåminnelser](#sending-balance-reminders)).

### Filtrere deltakerlisten {#filtering-the-roster}

Filterbrikker over tabellen begrenser listen. Klikk en brikke for å slå den på, og klikk den igjen for å slå den av; du kan kombinere dem.

- **Confirmed**, **Pending**, **Waitlisted** og **Cancelled** – Viser én status. En brikke vises bare når minst én påmelding har den statusen.
- Én brikke per deltakertype – Vises når hendelsen har mer enn én type. Viser påmeldinger med minst én deltaker av den typen.
- **Balance due** – Viser påmeldinger som fortsatt skylder penger.
- **Unanswered questions only** – Vises når hendelsen har Registration Questions. Viser påmeldinger uten svar ennå.

Hvis ingenting passer, står det «No registrations match these filters.» i deltakerlisten.

### Redigere en påmelding {#editing-a-registration}

1. Klikk detaljikonet på raden for å åpne **Registration Details**, og klikk deretter **Edit**. (Avlyste påmeldinger kan ikke redigeres.)
2. Endre fornavn, etternavn eller **Type** for hver person (hver type viser prisen sin; **No type** tilbys også). Klikk fjernikonet for å ta noen av, eller klikk **Add Person** og søk etter en person i menigheten din for å legge vedkommende til – personer som allerede står på påmeldingen, utelates fra søket. Alle må ha både fornavn og etternavn.
3. Hvis hendelsen har valg, endrer du **Qty** for hvert valg, opp til valgets **Max Qty**.
4. Klikk **Save**.

Totalen beregnes på nytt når du lagrer, men ingenting belastes eller refunderes. Hvis den nye totalen gir en saldo, kan medlemmet betale den fra Mine påmeldinger, eller du kan registrere en betaling. Hvis den går under det de allerede har betalt, registrerer du en refusjon for differansen. Kapasiteten for typer og valg gjelder fortsatt, så B1 forteller deg hvis en type eller et valg du valgte er fullt.

### Avlyse, gjenopprette og slette {#cancelling-restoring-and-deleting}

Ikonene til høyre på hver rad (hold musepekeren over for å se navnene) inkluderer:

- **Cancel Registration** – Markerer påmeldingen som avlyst etter at du har bekreftet. Den påmeldte får en e-post om at den er avlyst, plassen frigjøres, og hvis hendelsen har venteliste, flyttes neste person opp automatisk. Betalinger beholdes i journalen.
- **Restore** – Vises i stedet for Cancel på en avlyst påmelding. Den blir **Pending** igjen hvis den fortsatt skylder penger, eller **Confirmed** hvis den ikke gjør det. Gjenoppretting avvises, med en melding, hvis hendelsen nå er full, en av deltakertypene er full, rabattkoden ikke har flere bruk igjen, eller personen har meldt seg på på nytt på en annen påmelding.
- **Delete** – Fjerner påmeldingen permanent etter at du har bekreftet. En påmelding med betalinger kan ikke slettes: B1 viser «This registration has payments, so it can't be deleted. Cancel it instead to keep the payment records.»

## Registrere betalinger og refusjoner {#recording-payments-and-refunds}

Når noen betaler med kontanter eller sjekk, eller du må gi penger tilbake, registrerer du det i dialogen **Registration Details**, slik at deltakerlisten og medlemmets saldo stemmer. Du trenger tillatelsen **Edit Registrations** for å se disse knappene.

### Registrere en betaling med kontanter eller sjekk

1. Klikk detaljikonet på raden i deltakerlisten for å åpne **Registration Details**.
2. Klikk **Record Payment**. Knappen vises bare når påmeldingen har en utestående saldo og ikke er avlyst eller på ventelisten.
3. Skriv inn **Amount**. Det starter med hele saldoen og kan ikke være høyere enn utestående saldo.
4. Velg **Method**: **Cash**, **Check** eller **Other**. For en sjekk kan du skrive inn **Check Number**.
5. Klikk **Record Payment**.

Betalingen vises i tabellen **Payments**, og saldoen går ned. En **pending**-påmelding blir **confirmed** når den er betalt i sin helhet.

### Refundere en nettbetaling

Hver kortbetaling på nett i tabellen **Payments** har en knapp **Refund**.

1. Klikk **Refund** på betalingen.
2. Skriv inn **Amount** i dialogen **Refund Payment**. Du kan refundere hele eller deler av betalingen, opp til det som ikke allerede er refundert.
3. Klikk **Refund**.

Refusjonen går tilbake til det opprinnelige kortet eller bankkontoen via betalingsløsningen din, og den kan ikke angres. Hvis løsningen avviser den, registreres ingenting, og B1 viser feilmeldingen.

### Registrere en refusjon med kontanter eller sjekk

Bruk **Record Refund** når du gir penger tilbake utenfor betalingsløsningen (for eksempel kontanter ved døren eller en sjekk fra menigheten).

1. I **Registration Details** klikker du **Record Refund**. Den vises når påmeldingen har fått inn noe betaling.
2. Skriv inn **Amount** (feltet er tomt til å begynne med; dialogen viser **Up to** det betalte beløpet), velg **Method**, og legg til **Check Number** for en sjekk.
3. Klikk **Record Refund**.

:::info
En refusjon senker det betalte beløpet, så med mindre du også senker totalen på påmeldingen, går utestående saldo opp med det refunderte beløpet. Refusjoner endrer aldri statusen til en påmelding: avlys påmeldingen separat hvis personen ikke kommer.
:::

## Sende saldopåminnelser {#sending-balance-reminders}

Når påmeldte fortsatt skylder penger, vises en knapp **Send Balance Reminder** over deltakerlisten.

1. Klikk **Send Balance Reminder**.
2. Bekreft meldingen, som sier hvor mange påmeldte som får e-post.

Hver ventende eller bekreftede påmeldte som skylder penger, får en e-post med hendelsen, totalbeløpet, hva de har betalt og utestående saldo, med en lenke til å betale fra [Mine påmeldinger](../../b1-church/events/my-registrations.md). Påmeldinger på ventelisten og avlyste påmeldinger hoppes over, og personer uten e-postadresse kan ikke nås. En melding viser hvor mange påminnelser som ble sendt. B1 holder ikke oversikt over tidligere påminnelser, så hvert klikk sender e-post til alle som fortsatt skylder.

## Hvordan betaling fungerer {#how-payment-works}

Betalinger går gjennom samme giveløsning som menigheten din allerede bruker til gaver – kortopplysninger sendes direkte til leverandøren og berører aldri B1s servere. Priser beregnes alltid på serveren ut fra de konfigurerte typene, valgene og rabattkodene dine, slik at en påmeldt ikke kan manipulere totalbeløpet. Innloggede medlemmer kan betale med et lagret kort. Gjester legger inn kort ved kassen og må krysse av for **I'm not a robot** før de betaler.

### Menigheter uten nettbasert giving {#churches-without-online-giving}

Hvis menigheten din ikke har satt opp en giveleverandør, kan betalte hendelser fortsatt ta imot påmeldinger. Betalingssteget forteller de påmeldte at nettbetaling ikke er tilgjengelig, og at de kan betale menigheten direkte. Knappen **Register and Pay Later** lagrer påmeldingen. Den lagres som **pending** med hele beløpet som utestående saldo, og den vises i deltakerlisten med en saldoadvarsel. Når de betaler, bruk **Record Payment** i dialogen Registration Details (se [Registrere betalinger og refusjoner](#recording-payments-and-refunds)); når saldoen er betalt i sin helhet, bekreftes påmeldingen.

## Relaterte artikler {#related-articles}

- [Opprette kalendere](./creating-calendars.md#enabling-event-registration) — aktiver påmelding og de grunnleggende innstillingene
- [Administrere påmeldinger](./managing-registrations.md) — listen over påmeldinger, kolonner i deltakerlisten, filtre, eksporter og handlinger på radene
- [Oppsett av nettbasert giving](../donations/online-giving-setup.md) — konfigurer betalingsløsningen som brukes ved kassen
- [Melde seg på hendelser](../../b1-church/events/registering.md) — hva medlemmene ser når de melder seg på
- [Mine påmeldinger](../../b1-church/events/my-registrations.md) — hvordan medlemmer betaler saldo, svarer på spørsmål og redigerer eller avlyser påmeldinger

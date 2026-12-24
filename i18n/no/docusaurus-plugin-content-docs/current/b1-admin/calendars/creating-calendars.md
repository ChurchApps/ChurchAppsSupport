---
title: "Opprette kalendere"
description: "Opprett en kalender i B1 Admin, koble til grupper eller importer .ics-filer, og administrer arrangementene, påmeldingene og notatene fra ett sted."
---

# Opprette kalendere

<div class="article-intro">

Når du oppretter en kalender i B1 Admin, kan du bygge en utvalgt visning av arrangementer ved å koble til en eller flere grupper. Arrangementer administreres av gruppeledere innenfor sine egne grupper, og kalenderen viser disse arrangementene på ett sted. Administratorer med redigeringstilgang kan legge til eller redigere arrangementer for alle grupper. Ledere som ikke er administratorer, kan bare administrere arrangementer for grupper de leder.

</div>

## Opplæringsvideo

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp [gruppene](../groups/creating-groups.md) som arrangementene du vil ha med i kalenderen, tilhører
- Du trenger tillatelsen **Rediger innhold**

</div>

## Opprette en ny kalender

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Kalendere** og klikker **Kalendere**.
2. Klikk **Legg til kalender** øverst på siden. Skjemaet for ny kalender åpnes under kalenderlisten.
3. Skriv inn et **Kalendernavn** (for eksempel "Ungdomsarrangementer" eller "Hovedkalender for menigheten").
4. Klikk **Opprett** for å lagre den nye kalenderen.

Hvis du senere vil gi en kalender nytt navn eller slette den, hold musepekeren over raden i Kalendere-siden og klikk **Rediger** (eller klikk **Rediger** på kalenderens detaljside).

## Kalenderens detaljside {#the-calendar-detail-page}

Etter at du har opprettet en kalender, klikker du på navnet (eller holder musepekeren over raden og klikker **Administrer arrangementer**) for å åpne detaljsiden. Denne siden har to hovedområder:

- **Venstre kolonne** -- Kalenderens navn med handlingene (**Nytt arrangement**, **Rediger**, **Importer .ics**, **Skriv ut** og **Innbyggingskode**), en lenke til eventuelle ventende godkjenninger, og listen **Grupper i kalenderen** som viser hvilke grupper som er med i denne kalenderen. Klikk **Fjern** ved siden av en gruppe for å ta den ut av kalenderen.
- **Hovedområdet** -- Visningen **Kalenderarrangementer** med arrangementer hentet fra tilkoblede grupper, med knappene **Abonner** og **Legg til gruppe** over. Bruk **I dag**, **Tilbake**, **Neste** og visningene **Måned**, **Uke**, **Dag** og **Agenda** for å navigere. Hvert arrangement tegnes i gruppens farge. Farger velges automatisk, og en gruppe beholder den samme fargen i alle kalendere.

Klikk **Skriv ut** for å skrive ut en måned. Utskriften starter med menighetens logo for lys bakgrunn (fra [Utseende](../website/appearance.md), hvis du har valgt en), menighetens navn og kalenderens navn. Arrangementsnavn brytes over flere linjer i stedet for å bli kuttet av, og gruppefargene beholdes.

## Koble til grupper

Grupper som har arrangementer i kalenderen, vises automatisk i listen **Grupper i kalenderen** på venstre side av detaljsiden.

1. Klikk **Legg til gruppe** over kalenderen for å knytte en gruppe til kalenderen.
2. Velg gruppen under **Velg en gruppe**. Listen inneholder alle vanlige grupper i menigheten din (gruppene som er opprettet på [Grupper](../groups/creating-groups.md)-siden), ikke bare dem du er medlem av. Tjenesteteam vises ikke.
3. Velg **Legg til alle arrangementene i gruppen**, eller **Legg til bestemte arrangementer** og klikk på hvert arrangement du vil ha med i den lille kalenderen som vises ("Klikk for å legge til"; et valgt arrangement blir grønt, og et klikk til fjerner det igjen). Bare gruppens **offentlige** arrangementer tilbys her. Hvis gruppen ikke har offentlige arrangementer, står det "Fant ingen arrangementer" i dialogen.
4. Klikk **Lagre**.

Hvert arrangement vises bare én gang i kalenderen. Hvis du legger til en hel gruppe, blir eventuelle arrangementer fra den gruppen du allerede har lagt til enkeltvis, slått sammen til gruppeoppføringen, og hvis du velger bestemte arrangementer fra en gruppe som allerede er i kalenderen, legges ingenting nytt til. Bare grupper som er lagt til som hele grupper, vises under **Grupper i kalenderen**.

### Importere en .ics-fil

Bruk **Importer .ics** for å hente arrangementer fra Google Kalender, Outlook, Apple Kalender, Planning Center eller et annet program som kan eksportere en `.ics`-fil.

1. Eksporter kalenderen fra det andre programmet som en `.ics`-fil.
2. På kalenderens detaljside klikker du **Importer .ics**. Dialogen **Importer .ics-kalender** åpnes.
3. Velg **Gruppen** de importerte arrangementene skal tilhøre. Bare vanlige grupper vises.
4. Klikk **Velg .ics-fil** og velg filen, eller lim teksten fra filen inn i **Eller lim inn .ics-innhold her**.
5. Klikk **Importer**. En melding som "Importerte 42 arrangementer." bekrefter resultatet. **Importer** er deretter deaktivert for den filen, slik at du ikke importerer to ganger; velg en annen fil eller gruppe for å importere på nytt.
6. Klikk **Lukk**.

Hvert arrangement beholder tittel, beskrivelse, sted, start og slutt, heldagsflagget og gjentakelsesregelen fra filen. Arrangementer uten tittel får navnet "(uten tittel)", og opptil 500 arrangementer importeres fra én fil. Importerte arrangementer opprettes som **Offentlige** i den valgte gruppen, og gruppen legges til i denne kalenderen (som en hel gruppe), slik at arrangementene vises med en gang. Hvis filen ikke inneholder noen arrangementer, ser du "Fant ingen arrangementer i filen."; hvis den ikke kan leses, står det "Importen mislyktes. Sjekk innholdet i filen."

:::info
Importering oppretter ekte arrangementer i gruppen, akkurat som om en leder hadde skrevet dem inn selv. For å ta med en kalender som stadig endres, be folk heller bruke en [abonnementslenke](./curated-calendar.md#sharing-your-calendar), og importer bare én gang.
:::

### Fjerne et arrangement fra kalenderen

Klikk på et arrangement i kalenderen, og klikk deretter **Fjern fra kalender**. Dette tar bare arrangementet ut av denne kalenderen -- selve arrangementet forblir i gruppen. Hvis arrangementet er i kalenderen fordi hele gruppen ble lagt til, fjerner det alle gruppens arrangementer fra denne kalenderen (arrangementene forblir i gruppen). For å slette et arrangement for godt, slett det fra [gruppens kalender](../groups/group-calendar.md).

:::tip
Å koble grupper til kalenderen din er en effektiv måte å samle arrangementer automatisk på. Når en gruppeleder legger til et arrangement i sin [gruppe](../groups/creating-groups.md), kan det flyte inn i menighetens felleskalender uten noe ekstra arbeid fra deg.
:::

:::info
Hvis du vil opprette én kalender som henter arrangementer fra mange grupper i hele menigheten, se [Utvalgt kalender](./curated-calendar.md) for en enklere fremgangsmåte.
:::

## Legge til og redigere arrangementer {#adding-and-editing-events}

Klikk **Nytt arrangement** på kalenderens detaljside for å legge til et arrangement, eller klikk på et arrangement i kalenderen og deretter **Rediger** for å endre det. Skjemaet **Nytt arrangement** / **Rediger arrangement** har disse feltene:

- **Gruppe** -- Gruppen arrangementet tilhører. Vanlige grupper vises; tjenesteteam vises ikke. Hvis menigheten din har [arrangementsmaler](./rooms-resources.md#event-templates), vises også en boks for **Mal**: velg en for å fylle inn **Tittel**, **Beskrivelse**, **Rom** og **Ressurser**, og for å sette **Slutt** ut fra malens varighet (sett **Start** først; varigheten ignoreres for et heldagsarrangement). Velg **(ingen mal)** for å la skjemaet være som det er.
- **Tittel**
- **Arrangementsbilde** -- Klikk **Legg til bilde** (eller den tomme bildeboksen) for å velge eller laste opp et bilde, som beskjæres til et bredt 16:9-format. Klikk **Endre bilde** for å erstatte det, eller **Fjern bilde** for å ta det bort. Bildet vises øverst på arrangementets side på nettstedet ditt, og som dets flis når en Kalender-element viser **Kommende arrangementer** (se [Vise arrangementer på nettstedet ditt](#showing-events-on-your-website)).
- **Beskrivelse** -- Vises på arrangementets side på nettstedet ditt. Fet tekst, lister og lenker støttes.
- **Sted** -- Valgfritt. Hvor arrangementet foregår når det ikke er i et av de reserverte rommene dine, for eksempel "City Park, shelter 3." Det vises i arrangementets dialog i kalenderen, under **Hvor** på arrangementets side på nettstedet ditt, og i kalenderfeeder og arrangementets kalenderfil.
- **Start** og **Slutt**, **Gjentas** og **Synlighet** (**Offentlig** eller **Privat**).
- **Hele dagen** -- Slå på dette for et arrangement uten fast tidspunkt. **Start** og **Slutt** blir datovelgere, og arrangementet går fra starten av første dato til slutten av siste dato.
- **Merkelapper** -- Kommaseparerte etiketter, for eksempel `ungdom, studenter`. Et Kalender-element på nettstedet ditt kan settes til kun å vise arrangementer med en bestemt merkelapp. Dette er det samme feltet **Merkelapper** som vises i arrangementets påmeldingsinnstillinger.
- **Hvem kan se notater** og **Hvem kan skrive notater** -- Hvem som kan lese og legge til i arrangementets notater (se [Arrangementsnotater](#event-notes)). Velg **Kun ansatte** (standard), **Gruppeledere** (ledere for arrangementets gruppe) eller **Gruppemedlemmer** (alle i arrangementets gruppe, inkludert ledere).
- **Rom** og **Ressurser** -- Reserver plass og utstyr til arrangementet. Hver liste viser bare aktive rom eller ressurser, gruppert under kategorioverskriftene sine; et rom viser antall plasser og beskrivelse under navnet (for eksempel *120 plasser · Prosjektor og piano*). Kryss av for så mange du trenger. For en ressurs menigheten din eier mer enn én av, vises en boks for **Antall** under listen med en merknad som *3 ledige*; skriv inn hvor mange arrangementet trenger (aldri flere enn du eier). Når et rom eller en ressurs er valgt, kan du også legge til **Oppsett (min før)** og **Nedrigging (min etter)**, eller slå på **Egendefinert reservasjonsvindu** -- se [Booke et rom eller en ressurs](./availability.md#booking-a-room-or-resource). En advarsel viser eventuelle konflikter med andre bookinger eller blokkeringer før du lagrer. Se [Rom, ressurser og planlegging](./rooms-resources.md) for hvordan du setter opp rom og ressurser.
- **Påminnelser** -- Utvid denne delen for å sende påminnelser før arrangementet. Se [Arrangementspåminnelser](./event-reminders.md).

**Gruppe**, **Tittel**, **Start** og **Slutt** må fylles ut for et nytt arrangement, og slutten må være etter starten. Klikk **Lagre**. For å slette et arrangement, åpne det i redigeringsvisningen og klikk **Slett** (ved sletting av et gjentakende arrangement blir du bedt om å bekrefte at hele serien skal slettes).

Et arrangement et medlem har bedt om fra **Be om et arrangement** i B1-appen, har ingen gruppe. Når du redigerer et slikt (for eksempel fra [Godkjenninger](./approvals.md)), viser **Gruppe** **(ingen gruppe)**, og du kan lagre uten å velge en, eller velge en gruppe hvis arrangementet hører til en.

### Gjentakende arrangementer {#repeating-events}

Kryss av for **Gjentas** for at arrangementet skal gjenta seg. Sett **Start** først, fordi gjentakelsesalternativene er basert på den. Feltene for gjentakelse vises under **Merkelapper**:

- **Intervall** og **Frekvens** -- Hvor ofte det gjentas: hver *n*. **dag**, **uke** eller **måned**. For eksempel gir 2 og **uke** annenhver uke.
- Ukentlig -- Knapper for ukedagene (**S M T O T F L**). Ukedagen for startdatoen velges for deg; klikk på andre for å legge dem til.
- Månedlig -- Boksen **På** tilbyr **Månedlig på dag** *N* (samme dato hver måned) eller **Månedlig på den** *andre tirsdagen* (samme ukedag hver måned, beregnet ut fra startdatoen).
- **Slutter** -- **Aldri**, **På** en **Sluttdato**, eller **Etter** et antall **Forekomster**.

Kalenderen tegner hver dato i serien, og rom- og ressursbookinger kontrolleres for konflikter på hver dato. For å endre eller fjerne en enkelt dato senere, se [Endre én dato i et gjentakende arrangement](#changing-one-date-of-a-recurring-event).

### Duplisere et arrangement {#duplicating-an-event}

For å lage et lignende arrangement uten å skrive alt på nytt, klikk arrangementet i kalenderen og klikk **Dupliser**. Et skjema for **Nytt arrangement** åpnes, fylt ut fra originalen:

- Tittelen får "(Kopi)" lagt til på slutten.
- Start og slutt flyttes til datoen du klikket på. For et gjentakende arrangement er det forekomsten du klikket på, ikke seriens første dato.
- Beskrivelse, bilde, sted, gruppe, **Hele dagen**, synlighet, merkelapper og innstillinger for notater kopieres.
- De samme rommene og ressursene velges, med deres antall og eventuelle oppsett- og nedriggingsminutter eller egendefinerte reservasjonsvindu.

Kopien gjentas ikke og har ingen påminnelser eller påmeldingsinnstillinger. Endre det du trenger, og klikk **Lagre**. Rom- og ressursbookingene er nye forespørsler, så de som krever godkjenning, går til [Godkjenninger](./approvals.md) som alle andre bookinger. Ingenting lagres hvis du lukker skjemaet uten å lagre.



### Endre én dato i et gjentakende arrangement {#changing-one-date-of-a-recurring-event}

Når du klikker på en dato i et gjentakende arrangement i kalenderen og deretter **Rediger**, spør lagring eller sletting hvilke datoer som skal endres:

- **Bare denne datoen** -- Bare datoen du klikket på. Ved lagring blir den datoen et eget engangsarrangement med endringene dine, og resten av serien forblir som den var. Ved sletting fjernes bare den datoen, og rommene og ressursene serien reserverer for den datoen frigjøres, slik at andre arrangementer kan booke dem, og [Tilgjengelighet](./availability.md)-kalenderen viser dem ikke lenger som opptatt.
- **Denne og alle påfølgende datoer** -- Serien slutter dagen før datoen du klikket på. Ved lagring starter endringene dine en ny serie fra den datoen; ved sletting fjernes de gjenværende datoene.
- **Alle datoer** -- Hele serien, som før.

Skjemaet viser seriens første dato, men **Bare denne datoen** og **Denne og alle påfølgende datoer** flytter tidsendringene dine til datoen du klikket på. En dato som er delt ut, beholder seriens rom og ressurser, får egne bookinger, og kopierer ikke seriens påminnelser. Hvis du åpner et gjentakende arrangement uten å velge en dato (for eksempel fra **Godkjenninger**), ber B1 deg om å bekrefte i stedet, fordi lagring oppdaterer hver dato i serien.

### Arrangementsnotater {#event-notes}

Hvert arrangement har sin egen notattråd for planlegging og oppfølging. Klikk et arrangement på kalenderens detaljside; dialogen viser arrangementets detaljer (inkludert **Sted**, hvis det har et), påminnelsene og **Notater** under, med knappene **Rediger**, **Dupliser**, **Del**, **Administrer påmeldinger** og **Fjern fra kalender**. Skriv et notat og send det for å legge det til i tråden.

Ansatte med tillatelse til å redigere innhold eller administrere kalendere kan alltid lese og skrive arrangementsnotater. Innstillingene **Hvem kan se notater** og **Hvem kan skrive notater** på arrangementet avgjør om gruppens ledere eller medlemmer også kan det.

### Vise arrangementer på nettstedet ditt {#showing-events-on-your-website}

For å legge en kalender på nettstedet ditt, legg til et **Kalender**-element på en side og velg denne kalenderen. Elementet kan vise en månedskalender eller et rutenett med flisene for kommende arrangementer, og kan begrenses til arrangementer med én merkelapp. Besøkende som klikker på et arrangement, åpner arrangementets egen side. Se [Bruke Kalender-elementet](../website/page-editor.md#using-the-calendar-element).

## Aktivere arrangementspåmelding {#enabling-event-registration}

Du kan aktivere påmelding for ethvert kalenderarrangement, slik at medlemmer kan melde seg på via B1-nettstedet eller mobilappen.

1. Klikk et eksisterende arrangement i kalenderen (opprett det først om nødvendig) og klikk **Administrer påmeldinger**. Arrangementets påmeldingsside åpnes. (Knappen **Slå på påmelding** på siden **Påmeldinger** tar deg til kalendrene dine for å velge et arrangement.)
2. Klikk **Rediger innstillinger**, og slå deretter på **Aktiver påmelding** i kortet **Påmeldingsinnstillinger**.
3. Konfigurer påmeldingsinnstillingene:
   - **Kapasitet** (valgfritt) -- Angi et maksimalt antall personer. Alle på en påmelding teller, så en familie på fire tar fire plasser. La stå tomt for ubegrenset.
   - **Påmelding åpner** -- Dato og klokkeslett da påmelding blir tilgjengelig.
   - **Påmelding stenger** -- Dato og klokkeslett da påmeldingen stenger.
   - **Merkelapper** -- Kommaseparerte etiketter (f.eks. "ungdom, retreat, vbs") for å kategorisere arrangementer som det kan meldes seg på.
   - **Påmeldingsspørsmål** -- Du kan eventuelt knytte et [skjema](../forms/creating-forms.md) til påmeldingen, slik at deltakere svarer på ekstra spørsmål (kosthensyn, T-skjortestørrelse, nødkontakt osv.) som en del av påmeldingen. Velg **Ingen** for å hoppe over spørsmålene.
   - **Aktiver venteliste** -- Når arrangementet blir fullt, kan flere deltakere bli satt på en venteliste i stedet for å bli avvist. Se [Betalte påmeldinger](./paid-registrations.md#waitlist).
   - **Medlemmer kan avbestille sin egen påmelding** -- På som standard. Slå den av hvis medlemmer skal kontakte menigheten for å avbestille.
   - **Tillat betaling senere (kontant eller sjekk)** -- La medlemmer melde seg på et betalt arrangement nå og betale på stedet. Se [Betalings- og avbestillingsalternativer](./paid-registrations.md#payment-and-cancellation-options).
   - **Bekreftelsesmelding** -- Valgfri ren tekst som legges til i bekreftelses-e-posten for påmeldingen, for eksempel veibeskrivelse eller hva man bør ta med.
4. Klikk **Lagre innstillinger**.

:::tip
Setter du opp det samme arrangementet igjen? Klikk **Kopier oppsett fra et annet arrangement** øverst på innstillingskortet for å kopiere kapasitet, venteliste, merkelapper, spørsmål, deltakertyper, valg og rabattkoder fra et tidligere arrangement. Se [Kopiere oppsett fra et annet arrangement](./paid-registrations.md#copying-setup-from-another-event).
:::

For betalte arrangementer lar den samme innstillingssiden deg definere prisede **Deltakertyper**, valgfrie **Valg** (tilleggsvalg) og **Rabattkoder**, med betaling samlet inn gjennom menighetens gaveleverandør. Se [Betalte påmeldinger](./paid-registrations.md) for hele gjennomgangen.

Når påmelding er aktivert, vil medlemmer se en knapp **Meld deg på dette arrangementet** når de ser arrangementet på [B1.church eller i B1-appen](../../b1-church/events/registering.md). Hvis du har knyttet et skjema til, får deltakerne et trinn **Spørsmål** under påmeldingen, og svarene deres lagres sammen med påmeldingen.

:::info
Påmeldingsspørsmål fungerer bare med skjemaer som **ikke** er merket som Begrenset. Et begrenset skjema hoppes over automatisk under påmeldingen i stedet for å vises, så bruk et ubegrenset skjema når du knytter spørsmål til et arrangement.
:::

### Dele et arrangements lenke {#sharing-an-event-link}

For å invitere personer som ikke er i menighetens database, del arrangementets egen side. Klikk arrangementet i kalenderen og klikk **Del**, eller klikk **Del** på arrangementets påmeldingsside. En dialog viser arrangementets lenke og en QR-kode: klikk kopi-ikonet for å kopiere lenken, eller klikk **Last ned PNG** for å lagre QR-koden til en plakat eller et lysbilde. Alle med lenken kan se arrangementet, legge det til i sin kalender og, når påmelding er på, melde seg på som gjest med bare navn og e-post.

Et **Privat** arrangement holder seg utenfor nettstedets kalender, men kan likevel deles når påmelding er slått på. Et privat arrangement uten påmelding har ingen offentlig side, og har derfor ingen knapp **Del**.

I B1-appen har arrangementer i en gruppes kalender en lenke **Del** som åpner telefonens delingsmeny med samme lenke.

### Administrere påmeldinger

I Hurtigmenyen velger du **Kalendere > Påmeldinger** for å se alle arrangementer med påmelding aktivert og hvor fulle de er. Klikk deretter et arrangement for å arbeide med deltakerlisten: legg til deltakere, filtrer etter status eller type, vis svar, eksporter en CSV-fil, og avbestill, gjenopprett, flytt opp eller slett påmeldinger. Deltakerlisten krever tillatelsen **Vis påmeldinger**, og å endre den krever **Rediger påmeldinger**. Se [Administrere påmeldinger](./managing-registrations.md) for den fullstendige gjennomgangen, og [Betalte påmeldinger](./paid-registrations.md) for betalinger og refusjoner.

:::tip
Bruk fremdriftslinjen for kapasitet på siden Påmeldinger for å følge med på hvor raskt arrangementene fylles. Linjen blir rød når et arrangement er på eller over kapasitet.
:::

## Neste steg

- [Utvalgt kalender](./curated-calendar.md) -- Opprett en kalender som henter fra flere grupper
- [Administrere påmeldinger](./managing-registrations.md) -- Arbeid med deltakerlisten: legg til deltakere, filtrer, eksporter, avbestill, gjenopprett og flytt opp
- [Betalte påmeldinger](./paid-registrations.md) -- Deltakertyper, tilleggsvalg, rabattkoder, betalinger og ventelister
- [Arrangementspåminnelser](./event-reminders.md) -- Påminn gruppemedlemmer eller påmeldte før arrangementet
- [Veiledning for arrangementspåmelding](../guides/event-registration.md) -- Trinn-for-trinn-veiledning for oppsett av arrangementspåmelding
- [Oversikt over kalendere](./index.md) -- Gå tilbake til kalenderoversikten

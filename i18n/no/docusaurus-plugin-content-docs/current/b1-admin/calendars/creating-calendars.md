---
title: "Opprette kalendere"
description: "Opprett en kalender i B1 Admin, koble til grupper eller importer .ics-filer, og administrer hendelser, registreringer og notater fra ett sted."
---

# Opprette kalendere

<div class="article-intro">

Når du oppretter en kalender i B1 Admin, kan du bygge en utvalgt oversikt over hendelser ved å koble til én eller flere grupper. Hendelser administreres av gruppeledere i sine egne grupper, og kalenderen viser disse hendelsene samlet på ett sted. Administratorer med redigeringstilgang kan legge til eller redigere hendelser for alle grupper. Gruppeledere uten administratortilgang kan bare administrere hendelser for grupper de leder.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="UM-Wpzfrr-A" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp [gruppene](../groups/creating-groups.md) hvis hendelser du vil ha med i kalenderen
- Du trenger tillatelsen **Edit Content**

</div>

## Opprette en ny kalender {#creating-a-new-calendar}

1. I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Calendars** og klikker **Calendars**.
2. Klikk **Add Calendar** øverst på siden. Skjemaet for ny kalender åpnes under kalenderlisten.
3. Skriv inn et **Calendar Name** (for eksempel «Ungdomsarrangementer» eller «Hovedkalender for menigheten»).
4. Klikk **Create** for å lagre den nye kalenderen.

For å gi nytt navn til eller slette en kalender senere, holder du musepekeren over raden på siden Calendars og klikker **Edit** (eller klikker **Edit** på detaljsiden for kalenderen).

## Detaljsiden for kalenderen {#the-calendar-detail-page}

Etter at du har opprettet en kalender, klikker du på navnet (eller holder musepekeren over raden og klikker **Manage Events**) for å åpne detaljsiden. Denne siden har to hovedområder:

- **Venstre kolonne** – kalenderens navn med handlingene (**New Event**, **Edit**, **Import .ics**, **Print** og **Embed code**), en lenke til eventuelle ventende godkjenninger, og listen **Groups in Calendar** som viser hvilke grupper som er med i denne kalenderen. Klikk **Remove** ved siden av en gruppe for å ta den ut av kalenderen.
- **Hovedområde** – visningen **Calendar Events** med hendelser hentet fra tilkoblede grupper, med knappene **Subscribe** og **Add Group** over. Bruk **Today**, **Back**, **Next** og visningene **Month**, **Week**, **Day** og **Agenda** for å navigere. Hver hendelse vises i farge etter gruppen den tilhører. Farger velges automatisk, og en gruppe beholder samme farge i alle kalendere.

Klikk **Print** for en utskriftsvennlig månedsvisning. Utskriften starter med menighetens logo på lys bakgrunn (fra [Utseende](../website/appearance.md), hvis du har angitt en), menighetens navn og kalenderens navn. Hendelsesnavn brytes over flere linjer i stedet for å kuttes av, og gruppefargene beholdes.

## Koble til grupper {#connecting-groups}

Grupper som har hendelser i kalenderen, vises automatisk i listen **Groups in Calendar** på venstre side av detaljsiden.

1. Klikk **Add Group** over kalenderen for å knytte en gruppe til kalenderen.
2. Velg gruppen i **Select a Group**. Listen inneholder alle vanlige grupper i menigheten (gruppene som er opprettet på siden [Groups](../groups/creating-groups.md)), ikke bare de gruppene du selv er med i. Tjenesteteam vises ikke.
3. Velg **Add all the events of the group**, eller **Add specific events** og klikk på hver hendelse du vil ha med i den lille kalenderen som vises («Click to add»; en valgt hendelse blir grønn, og et nytt klikk fjerner valget). Bare gruppens **offentlige** hendelser tilbys her. Hvis gruppen ikke har offentlige hendelser, står det «No events found» i dialogen.
4. Klikk **Save**.

Hver hendelse vises bare én gang i kalenderen. Hvis du legger til en hel gruppe, blir eventuelle hendelser fra gruppen som du tidligere har lagt til enkeltvis, slått sammen til gruppeoppføringen, og hvis du velger bestemte hendelser fra en gruppe som allerede er i kalenderen, legges det ikke til noe nytt. Bare grupper som er lagt til som helhet, vises under **Groups in Calendar**.

### Importere en .ics-fil {#importing-an-ics-file}

Bruk **Import .ics** for å hente hendelser fra Google Kalender, Outlook, Apple Kalender, Planning Center eller et annet program som kan eksportere en `.ics`-fil.

1. Eksporter kalenderen fra det andre programmet som en `.ics`-fil.
2. Klikk **Import .ics** på detaljsiden for kalenderen. Dialogen **Import .ics Calendar** åpnes.
3. Velg **Group** hendelsene som importeres skal tilhøre. Bare vanlige grupper vises.
4. Klikk **Choose .ics file** og velg filen, eller lim inn filens innhold i **Or paste .ics contents here**.
5. Klikk **Import**. En melding som «Imported 42 events.» bekrefter resultatet. **Import** er deretter deaktivert for den filen, slik at du ikke importerer den to ganger; velg en annen fil eller gruppe for å importere på nytt.
6. Klikk **Close**.

Hver hendelse beholder tittel, beskrivelse, sted, start- og sluttid, heldagsmarkeringen og gjentakelsesregelen fra filen. Hendelser uten tittel får navnet «(untitled)», og opptil 500 hendelser importeres fra én fil. Importerte hendelser opprettes som **Public** i den valgte gruppen, og gruppen legges til i denne kalenderen (som en gruppeoppføring for hele gruppen), slik at hendelsene vises med en gang. Hvis filen ikke inneholder noen hendelser, ser du «No events found in the file.»; hvis den ikke kan leses, ser du «Import failed. Check the file contents.».

:::info
Import oppretter ekte hendelser i gruppen, akkurat som om en leder hadde skrevet dem inn selv. For å ta med en kalender som stadig endrer seg, gi i stedet folk en [abonnementslenke](./curated-calendar.md#sharing-your-calendar) og importer bare én gang.
:::

### Fjerne en hendelse fra kalenderen {#removing-an-event-from-the-calendar}

Klikk på en hendelse i kalenderen, og klikk deretter **Remove from Calendar**. Dette fjerner bare hendelsen fra denne kalenderen – hendelsen selv blir liggende i gruppen sin. Hvis hendelsen er i kalenderen fordi hele gruppen er lagt til, fjerner du alle hendelsene i gruppen fra denne kalenderen (hendelsene blir fortsatt i gruppen). For å slette en hendelse for godt, slett den fra [gruppens kalender](../groups/group-calendar.md).

:::tip
Å koble grupper til kalenderen din er en effektiv måte å samle hendelser automatisk på. Når en gruppeleder legger til en hendelse i sin [gruppe](../groups/creating-groups.md), kan den flyte inn i menighetens felles kalender uten ekstraarbeid fra deg.
:::

:::info
Hvis du vil opprette én kalender som henter hendelser fra mange grupper i hele menigheten, se [Utvalgt kalender](./curated-calendar.md) for en mer strømlinjeformet løsning.
:::

## Legge til og redigere hendelser {#adding-and-editing-events}

Klikk **New Event** på detaljsiden for kalenderen for å legge til en hendelse, eller klikk på en hendelse i kalenderen og deretter **Edit** for å endre den. Skjemaet **New Event** / **Edit Event** har disse feltene:

- **Group** – gruppen hendelsen tilhører. Vanlige grupper vises; tjenesteteam vises ikke. Hvis menigheten din har [hendelsesmaler](./rooms-resources.md#event-templates), vises også en boks **Template**: velg en for å fylle ut **Title**, **Description**, **Rooms** og **Resources**, og for å sette **End** ut fra malens varighet (sett **Start** først; varigheten ignoreres for en heldagshendelse). Velg **(no template)** for å la skjemaet være som det er.
- **Title**
- **Event photo** – klikk **Add Photo** (eller den tomme bildeboksen) for å velge eller laste opp et bilde, beskåret til et bredt format på 16:9. Klikk **Change Photo** for å erstatte det, eller **Remove Photo** for å fjerne det. Bildet vises øverst på hendelsens side på nettstedet ditt, og som flis når et Calendar-element viser **Upcoming events** (se [Vise hendelser på nettstedet ditt](#showing-events-on-your-website)).
- **Description** – vises på hendelsens side på nettstedet ditt. Fet tekst, lister og lenker støttes.
- **Location** – valgfritt. Der hendelsen finner sted når den ikke er i et av lokalene du har booket, for eksempel «City Park, shelter 3». Det vises i hendelsens dialog i kalenderen, under **Where** på hendelsens side på nettstedet ditt, og i kalenderfeedene og hendelsens kalenderfil.
- **Start** og **End**, **Repeats** og **Visibility** (**Public** eller **Private**).
- **All day** – slå på dette for en hendelse uten fast klokkeslett. **Start** og **End** blir datovelgere, og hendelsen varer fra starten av den første datoen til slutten av den siste.
- **Tags** – kommaseparerte etiketter, for eksempel `youth, students`. Et Calendar-element på nettstedet ditt kan settes til å vise bare hendelser med en bestemt etikett. Dette er samme felt **Tags** som vises i hendelsens påmeldingsinnstillinger.
- **Who can view notes** og **Who can post notes** – hvem som kan lese og legge til notater på hendelsen (se [Hendelsesnotater](#event-notes)). Velg **Staff only** (standard), **Group leaders** (ledere for hendelsens gruppe) eller **Group members** (alle i hendelsens gruppe, inkludert lederne).
- **Rooms** og **Resources** – reserver lokaler og utstyr til hendelsen. Hver liste viser bare aktive lokaler eller ressurser, gruppert under kategorioverskriftene; et rom viser antall seter og beskrivelse under navnet (for eksempel *Seats 120 · Projector and piano*). Kryss av så mange du trenger. For en ressurs menigheten eier mer enn én av, vises en boks **Quantity** under listen med en merknad som *3 available*; skriv inn hvor mange hendelsen trenger (aldri flere enn du eier). Når et rom eller en ressurs er valgt, kan du også legge til **Setup (min before)** og **Teardown (min after)**, eller slå på **Custom reservation window** – se [Booke et rom eller en ressurs](./availability.md#booking-a-room-or-resource). En advarsel viser eventuelle konflikter med andre bookinger eller sperrer før du lagrer. Se [Rom, ressurser og planlegging](./rooms-resources.md) for å sette opp rom og ressurser.
- **Reminders** – utvid denne delen for å sende påminnelser før hendelsen. Se [Påminnelser for hendelser](./event-reminders.md).

**Group**, **Title**, **Start** og **End** er påkrevd for en ny hendelse, og sluttidspunktet må være etter starttidspunktet. Klikk **Save**. For å slette en hendelse åpner du den i redigeringsvisningen og klikker **Delete** (når du sletter en gjentakende hendelse, må du bekrefte at hele serien fjernes).

En hendelse som et medlem har bedt om via **Request an Event** i B1-appen, har ingen gruppe. Når du redigerer en slik (for eksempel fra [Approvals](./approvals.md)), viser **Group** **(no group)**, og du kan lagre uten å velge en gruppe, eller velge en gruppe hvis hendelsen hører til en.

### Gjentakende hendelser {#repeating-events}

Kryss av for **Repeats** for at hendelsen skal gjentas. Sett **Start** først, fordi gjentakelsesvalgene er basert på den. Gjentakelsesfeltene vises under **Tags**:

- **Interval** og **Frequency** – hvor ofte den gjentas: hver *n*. **Day**, **Week** eller **Month**. For eksempel gir 2 og **Week** annenhver uke.
- Ukentlig – knapper for ukedagene (**S M T W T F S**). Ukedagen for startdatoen velges for deg; klikk på andre for å legge til dem.
- Månedlig – boksen **On** tilbyr **Monthly on day** *N* (samme dato hver måned) eller **Monthly on the** *second Tuesday* (samme ukedag hver måned, regnet ut fra startdatoen).
- **Ends** – **Never**, **On** en **End Date**, eller **After** et antall **Occurrences**.

Kalenderen tegner hver dato i serien, og rom- og ressursbookinger kontrolleres for konflikter på hver dato. For å endre eller fjerne én enkelt dato senere, se [Endre én dato for en gjentakende hendelse](#changing-one-date-of-a-recurring-event).

### Duplisere en hendelse {#duplicating-an-event}

For å lage en lignende hendelse uten å skrive alt på nytt, klikker du på hendelsen i kalenderen og klikker **Duplicate**. Et skjema **New Event** åpnes, fylt ut fra originalen:

- Tittelen får «(Copy)» lagt til på slutten.
- Start og slutt flyttes til datoen du klikket på. For en gjentakende hendelse er det den forekomsten du klikket på, ikke seriens første dato.
- Beskrivelse, bilde, sted, gruppe, **All day**, synlighet, etiketter og innstillingene for notater kopieres.
- De samme rommene og ressursene velges, med antall og eventuelle minutter for oppsett og opprydding eller det egendefinerte reservasjonsvinduet.

Kopien gjentas ikke og har ingen påminnelser eller påmeldingsinnstillinger. Endre det du trenger, og klikk **Save**. Rom- og ressursbookingene i kopien er nye forespørsler, så de som må godkjennes, går til [Approvals](./approvals.md) som alle andre bookinger. Ingenting lagres hvis du lukker skjemaet uten å lagre.

### Endre én dato for en gjentakende hendelse {#changing-one-date-of-a-recurring-event}

Når du klikker på en dato for en gjentakende hendelse i kalenderen og deretter **Edit**, spør lagring eller sletting hvilke datoer som skal endres:

- **Just this date** – Bare datoen du klikket på. Ved lagring blir den datoen en egen engangshendelse med endringene dine, og resten av serien forblir som den var. Ved sletting fjernes bare den datoen, og rommene og ressursene serien booker for den datoen frigjøres, slik at andre hendelser kan booke dem, og [Tilgjengelighetskalenderen](./availability.md) viser dem ikke lenger som opptatt.
- **This and all following dates** – Serien avsluttes dagen før datoen du klikket på. Ved lagring starter endringene dine en ny serie fra den datoen; ved sletting fjernes de gjenværende datoene.
- **All dates** – Hele serien, som før.

Skjemaet viser seriens første dato, men **Just this date** og **This and all following dates** flytter tidsendringene dine over til datoen du klikket på. En dato som er skilt ut, beholder seriens rom og ressurser, får sine egne bookinger og kopierer ikke seriens påminnelser. Hvis du åpner en gjentakende hendelse uten å velge en dato (for eksempel fra **Approvals**), ber B1 deg i stedet om å bekrefte, fordi lagring oppdaterer alle datoene i serien.

### Hendelsesnotater {#event-notes}

Hver hendelse har sin egen notattråd for planlegging og oppfølging. Klikk på en hendelse på detaljsiden for kalenderen; dialogen viser hendelsens detaljer (inkludert **Location**, hvis den har et), påminnelser og **Notes** under, med knappene **Edit**, **Duplicate**, **Share**, **Manage Registrations** og **Remove from Calendar**. Skriv et notat og legg det ut for å føye det til tråden.

Personer med tillatelse til å redigere innhold eller administrere kalendere kan alltid lese og legge ut hendelsesnotater. Innstillingene **Who can view notes** og **Who can post notes** på hendelsen avgjør om hendelsesgruppens ledere eller medlemmer også kan det.

### Vise hendelser på nettstedet ditt {#showing-events-on-your-website}

For å legge en kalender på nettstedet ditt, legg til et **Calendar**-element på en side og velg denne kalenderen. Elementet kan vise en månedskalender eller et rutenett med flis for kommende hendelser, og kan begrenses til hendelser med én bestemt etikett. Besøkende som klikker på en hendelse, åpner hendelsens egen side. Se [Bruke Calendar-elementet](../website/page-editor.md#using-the-calendar-element).

## Aktivere påmelding til hendelser {#enabling-event-registration}

Du kan aktivere påmelding for en hvilken som helst kalenderhendelse, slik at medlemmer kan melde seg på via B1-nettstedet eller mobilappen.

1. Klikk på en eksisterende hendelse i kalenderen (opprett den først om nødvendig) og klikk **Manage Registrations**. Hendelsens påmeldingsside åpnes. (Knappen **Turn on registration** på siden **Registrations** tar deg til kalenderne dine, der du kan velge en hendelse.)
2. Klikk **Edit settings**, og slå deretter på **Enable Registration** i kortet **Registration Settings**.
3. Konfigurer påmeldingsinnstillingene:
   - **Capacity** (valgfritt) – angi et maksimalt antall påmeldinger. La feltet være tomt for ubegrenset.
   - **Registration Opens** – dato og klokkeslett når påmelding blir tilgjengelig.
   - **Registration Closes** – dato og klokkeslett når påmeldingen stenger.
   - **Tags** – kommaseparerte etiketter (f.eks. «youth, retreat, vbs») for å kategorisere hendelser som kan meldes på.
   - **Registration Questions** – valgfritt: legg ved et [skjema](../forms/creating-forms.md) slik at påmeldte svarer på ekstra spørsmål (kosthensyn, T-skjortestørrelse, nødkontakt osv.) som en del av påmeldingen. Velg **None** for å hoppe over spørsmål.
   - **Enable Waitlist** – når hendelsen blir full, kan flere melde seg på en venteliste i stedet for å bli avvist. Se [Betalte påmeldinger](./paid-registrations.md#waitlist).
   - **Members can cancel their own registration** – er på som standard. Slå det av hvis medlemmer skal kontakte menigheten for å avbestille.
   - **Allow pay later (cash or check)** – la medlemmer melde seg på en betalt hendelse nå og betale på stedet. Se [Betalingsalternativer og avbestilling](./paid-registrations.md#payment-and-cancellation-options).
   - **Confirmation Message** – valgfri ren tekst som legges til i bekreftelses-e-posten for påmeldingen, for eksempel veibeskrivelse eller hva man bør ta med.
4. Klikk **Save Settings**.

:::tip
Skal du sette opp den samme hendelsen igjen? Klikk **Copy setup from another event** øverst i innstillingskortet for å kopiere kapasitet, venteliste, etiketter, spørsmål, deltakertyper, valg og rabattkoder fra en tidligere hendelse. Se [Kopiere oppsett fra en annen hendelse](./paid-registrations.md#copying-setup-from-another-event).
:::

For betalte hendelser lar den samme innstillingssiden deg definere prissatte **Attendee Types**, valgfrie **Selections** (tilleggsvalg) og **Discount Codes**, med betaling via menighetens giveleverandør. Se [Betalte påmeldinger](./paid-registrations.md) for hele gjennomgangen.

Når påmelding er aktivert, ser medlemmer en knapp **Register for this Event** når de viser hendelsen på [B1.church eller i B1-appen](../../b1-church/events/registering.md). Hvis du har lagt ved et skjema, får påmeldte et trinn **Questions** under påmeldingen, og svarene lagres sammen med påmeldingen.

:::info
Registration Questions fungerer bare med skjemaer som **ikke** er merket som Restricted. Et begrenset skjema hoppes automatisk over under påmeldingen i stedet for å vises, så bruk et ubegrenset skjema når du legger ved spørsmål til en hendelse.
:::

### Dele lenken til en hendelse {#sharing-an-event-link}

For å invitere personer som ikke finnes i menighetens database, del hendelsens egen side. Klikk på hendelsen i kalenderen og klikk **Share**, eller klikk **Share** på hendelsens påmeldingsside. En dialog viser hendelsens lenke og en QR-kode: klikk på kopieringsikonet for å kopiere lenken, eller klikk **Download PNG** for å lagre QR-koden til en flyer eller et lysbilde. Alle som har lenken, kan se hendelsen, legge den til i kalenderen sin og, når påmelding er aktivert, melde seg på som gjest med bare navn og e-post.

En **Private**-hendelse holder seg utenfor nettstedets kalender, men kan likevel deles når påmelding er aktivert. En privat hendelse uten påmelding har ingen offentlig side, så den har ingen knapp **Share**.

I B1-appen har hendelser i en gruppes kalender en lenke **Share** som åpner telefonens delingsark med samme lenke.

### Administrere påmeldinger {#managing-registrations}

I hurtigmenyen velger du **Calendars > Registrations** for å se alle hendelser som har påmelding aktivert, og hvor fulle de er, og klikker deretter på en hendelse for å arbeide med påmeldingslisten: legge til deltakere, filtrere etter status eller type, se svar, eksportere en CSV-fil, og avbestille, gjenopprette, flytte opp fra ventelisten eller slette påmeldinger. Å se listen krever tillatelsen **View Registrations**, og å endre den krever **Edit Registrations**. Se [Administrere påmeldinger](./managing-registrations.md) for hele gjennomgangen, og [Betalte påmeldinger](./paid-registrations.md) for betalinger og refusjoner.

:::tip
Bruk kapasitetslinjen på siden Registrations for å følge med på hvor raskt hendelser fylles opp. Linjen blir rød når en hendelse er på eller over kapasiteten.
:::

## Neste steg {#next-steps}

- [Utvalgt kalender](./curated-calendar.md) – opprett en kalender som henter fra flere grupper
- [Administrere påmeldinger](./managing-registrations.md) – arbeid med påmeldingslisten: legg til deltakere, filtrer, eksporter, avbestill, gjenopprett og flytt opp fra ventelisten
- [Betalte påmeldinger](./paid-registrations.md) – deltakertyper, tilleggsvalg, rabattkoder, betalinger og ventelister
- [Påminnelser for hendelser](./event-reminders.md) – påminn gruppemedlemmer eller påmeldte før hendelsen
- [Veiledning for påmelding til hendelser](../guides/event-registration.md) – trinnvis veiledning for oppsett av påmelding til hendelser
- [Oversikt over kalendere](./index.md) – gå tilbake til oversikten over kalendere

---
title: "Arbeidsflyter"
description: "Bygg Kanban-lignende tavler i B1 Admin for å føre personer gjennom oppfølgingssteg med automatiske e-poster, tekstmeldinger og utløsere som legger til personer automatisk."
---

# Arbeidsflyter

<div class="article-intro">

Arbeidsflyter fører personer gjennom en rekke steg på en visuell tavle. Hver person blir et kort som beveger seg fra ett steg til neste — fra oppfølging av en førstegangsgjest, til en medlemsprosess, til en takk til en førstegangsgiver, og alt annet der du må følge mange personer gjennom de samme stadiene. Et steg kan be en frivillig om å gjøre noe (ringe, ta en samtale) **og** kjøre automatiske handlinger på egen hånd — sende en e-post eller tekstmelding, vente noen dager, legge personen til i en gruppe — slik at arbeidsflyter tar seg av både den menneskelige oppfølgingen og arbeidet rundt den. Arbeidsflyter utvider [oppgaver](./tasks.md) til en Kanban-tavle du drar og slipper på, slik at ingen og ingenting faller mellom stolene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Kontroller at personene du vil følge opp, finnes i B1 Admin
- Gjør deg kjent med hvordan [oppgaver](./tasks.md) fungerer, siden hvert kort på en tavle er en oppgave
- For å bruke handlingen **Send Email** må du først opprette e-postmalene du vil sende (administreres under **Innstillinger → E-postmaler**)
- For å bruke handlingen **Send Text** må du først koble til en [tekstmeldingsleverandør](../settings/church-settings.md#texting)
- Du trenger riktig oppgavetillatelse. Å se, redigere kort og administrere arbeidsflyter er separate tillatelsesnivåer (se [Roller og tillatelser](../settings/roles-permissions.md))

</div>

## Se arbeidsflyter {#viewing-workflows}

Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **Serving**, og klikk på **Workflows**. Arbeidsflytene dine vises i en tabell med **Category** og **Status** (**Active** eller **Inactive**) for hver. Hvis du bruker kategorier, lar fanene over listen deg filtrere den etter kategori. Klikk på en arbeidsflyt for å åpne tavlen.

## Opprette en arbeidsflyt {#creating-a-workflow}

1. På siden Workflows klikker du på **Add Workflow**.
2. Velg hvordan du vil starte:
   - **Blank workflow** -- start fra bunnen av og bygg dine egne steg.
   - **From a template** -- start med et ferdig sett med steg som du kan redigere. Innebygde maler inkluderer:
     - **New Visitor Follow-up** -- Send velkomst-e-post → Personlig telefonsamtale → Inviter til neste steg → Connected
     - **Membership Class** -- Express interest → Register for class → Attend class → Complete membership
     - **First-time Giver Thank-you** -- Send thank-you note → Share giving impact → Stewarded
     - **Serving Assignment Confirmation** -- Request and wait for response → Call volunteer about unanswered request (se [Bekreftelse av tjenesteoppdrag](#serving-assignment-confirmations))

   Å bygge stegene i en mal kan ta en stund. Mens det skjer, står knappen **Add Workflow** på **Creating...** og kan ikke klikkes igjen, slik at du ikke ender opp med et duplikat. Hvis noe går galt, viser siden *«The workflow could not be created. Please try again.»*
3. Gi arbeidsflyten et **Name**.
4. Velg eventuelt en **Category** for å gruppere relaterte arbeidsflyter. Velg **+ Add Category** nederst i nedtrekkslisten for å opprette en der og da (skriv inn **New category name** og klikk på haken), eller klikk på blyanten ved siden av en eksisterende kategori i nedtrekkslisten for å gi den nytt navn. Arbeidsflyter uten kategori listes som **Uncategorized**.
   For en tom arbeidsflyt velger du også **Workflow purpose**: **People follow-up** (den vanlige typen) eller **Serving assignment confirmation**. Formålet kan ikke endres etter at arbeidsflyten er opprettet.
5. La arbeidsflyten være **Active** slik at personer kan legges til i den, eller sett den til **Inactive** for å skjule den fra listene for å legge til i arbeidsflyt.
6. Klikk på **Save**.

:::tip
Bruk knappen **Duplicate** på listen Workflows for å kopiere en eksisterende arbeidsflyt – inkludert stegene, automatiske handlingene og rutingen – som utgangspunkt for en ny.
:::

## Bygge tavlen med steg {#building-the-board-with-steps}

Hver arbeidsflyttavle består av **steg**, vist som kolonner fra venstre mot høyre. Åpne en arbeidsflyt og bruk **Add Step** for å opprette hvert stadium i prosessen din.

Når du legger til eller redigerer et steg, kan du konfigurere:

- **Step Name** -- kolonneoverskriften (for eksempel «Welcome Call» eller «Awaiting Registration»).
- **Instructions** -- valgfrie retningslinjer for den som jobber med kortet, for eksempel et telefonmanus eller en sjekkliste. De vises øverst på hvert kort på dette steget (se [Jobbe med tavlen](#working-the-board)). La feltet stå tomt hvis du ikke vil ha noen. Når du dupliserer en arbeidsflyt, kopieres hvert steg sine retningslinjer.
- **Due in (days)** -- setter automatisk en forfallsdato når et kort kommer til dette steget. Kort som har passert forfallsdatoen, merkes **Overdue**.
- **Default assignee** -- personen eller gruppen nye kort på dette steget tilordnes automatisk. Når standardmottakeren er en person, får de et varsel om at et kort er tilordnet dem.
- **Automated actions** -- ting systemet gjør av seg selv når et kort kommer (se nedenfor).
- **Routing** -- hvor kortet går når det forlater steget (se [Ruting](#routing-cards-with-outcomes-and-conditions)).

Dra stegkolonnene i rekkefølgen som samsvarer med prosessen din. Rekkefølgen definerer også standardveien et kort tar når ingen annen ruting gjelder.

:::info
Lagre et nytt steg først. Automatiske handlinger og ruting knyttes til steget, så redigeringsprogrammet låser opp disse delene når steget finnes.
:::

## Automatiske handlinger {#automated-actions}

Hvert steg kan ha en liste med **automatiske handlinger** som kjører av seg selv i det øyeblikket et kort **kommer inn** på steget – før noen rører det. Slik gjør et steg både to ting: ber en frivillig om å gjøre noe *og* tar seg av det rutinemessige arbeidet rundt oppfølgingen.

I redigeringsprogrammet for steget åpner du **Automated actions**, klikker på **Add Action**, velger en type og fyller inn innstillingene. Legg til så mange du trenger; de kjøres **fra topp til bunn i rekkefølge**. Klikk på **Save** for steget for å lagre steget og alle handlingene sammen. Å fjerne en handling med søppelbøtteikonet trer i kraft med en gang.

| Handling | Hva den gjør |
|---|---|
| **Wait** | Setter kortet på pause i et antall dager før det fortsetter (se nedenfor). |
| **Send Email** | Sender personen en e-postmal du velger. Du kan overstyre emnelinjen. |
| **Send Text** | Sender personen en melding du skriver, gjennom menighetens [tekstmeldingsleverandør](../settings/church-settings.md#texting). |
| **Add to Group** | Legger personen til i en [gruppe](../groups/index.md) du velger. |
| **Remove from Group** | Fjerner personen fra en gruppe du velger. |
| **Record Attendance** | Markerer personen som til stede på en gruppes gudstjenestetid som pågår (se nedenfor). |
| **Add to Workflow** | Starter personen på en annen arbeidsflyt – nyttig for å overlevere mellom prosesser. |
| **Add Note** | Registrerer et notat i kortets historikk. |
| **Set Field** | Oppdaterer ett felt på personens post: et innebygd felt eller et av menighetens [egendefinerte felt](../settings/custom-fields.md) (se [Sette et felt](#setting-a-field)). |
| **Call Webhook** | Sender kortets detaljer til en webadresse (URL) du oppgir, for å koble til andre systemer (se [Kalle en webhook](#calling-a-webhook)). |
| **Create Task** | Oppretter en [oppgave](./tasks.md) med **Task title** og en valgfri beskrivelse du skriver inn, tilordnet den du velger. Fyll inn **Task due in days** for å gi oppgaven en forfallsdato. |
| **Notify Person** | Sender en ansatt eller frivillig du velger en e-post og et B1-varsel om kortet (se nedenfor). |

Tabellen følger rekkefølgen på listen over handlingstyper. En ny handling starter som **Wait** til du velger en annen type. Arbeidsflyter for [bekreftelse av tjenesteoppdrag](#serving-assignment-confirmations) tilbyr en litt annen liste, med **Send serving request** i stedet for **Send Email**, **Send Text** og **Add to Workflow**.

Når alle handlingene på et steg er ferdige, **hviler kortet på det steget** slik at en person kan jobbe med det – med mindre steget har en automatisk rute som flytter det videre (se [Helt automatiserte steg](#fully-automated-steps)).

:::info
Automatiske handlinger kjøres bare når et kort kommer gjennom den vanlige flyten – når det først legges til, når et utfall eller en automatisk rute fører det inn, eller etter at en Wait er ferdig. De kjøres **ikke** på nytt når en ansatt drar et kort manuelt over til steget eller sender det tilbake, slik at ingen får den samme e-posten to ganger.
:::

### Sende e-post {#sending-email}

Velg **Send Email**, velg en av e-postmalene dine, og skriv eventuelt inn et eget emne. Når et kort kommer inn på steget, mottar personen e-posten automatisk. (Hvis personen ikke har en e-postadresse registrert, hopper steget ganske enkelt over denne handlingen.) [Flettefelt](../settings/email-templates.md#merge-fields) i malen, for eksempel `{{firstName}}` eller `{{donorNumber}}`, fylles inn med personens egne opplysninger. Hvis en **Donation · Created**-utløser startet arbeidsflyten, fylles gavefeltene `{{amount}}`, `{{giftDate}}`, `{{fund}}` og `{{receipt}}` inn fra den gaven, også på steg som kjører etter en Wait. Se [Flettefelt for gaver](../settings/email-templates.md#gift-merge-fields).

Når e-posten sendes, registrerer kortets historikk **Email sent**. Hvis den ikke kan sendes – for eksempel fordi menighetens e-post ikke er godkjent ennå, eller den daglige grensen er nådd – legges det ikke til noe «Email sent»-punkt.

:::info
E-poster fra arbeidsflyter sendes først når menigheten din er godkjent for å sende gruppe-e-post, og de teller mot menighetens daglige e-postgrense. Se [Slå på gruppe-e-post for menigheten din](../groups/group-members.md#turning-on-group-email-for-your-church). Handlingen **Send Email** varsler deg i redigeringsprogrammet for steget når disse e-postene ikke vil sendes: *«Your church's email hasn't been approved yet...»* hvis godkjenningen fortsatt venter, eller *«Your church's email is paused...»* hvis nylige meldinger har blitt returnert eller meldt som spam.
:::

### Registrere oppmøte {#recording-attendance}

Velg **Record Attendance** og klikk på **Pick group** for å velge gruppen som oppmøtet skal registreres for. Når handlingen kjøres, markeres personen som til stede på den gruppens gudstjenestetid som pågår – akkurat som om vedkommende hadde sjekket inn. Dette er nyttig sammen med en utløser som legger til personer i arbeidsflyten etter hvert som de ankommer, slik at de telles uten en egen innsjekking.

- Oppmøte måles i det øyeblikket kortet ble **opprettet**, så en **Wait** tidligere i arbeidsflyten skyver ikke kortet forbi gudstjenesten.
- Bare gudstjenestetider med en dag og starttid teller. Hvis ingen av gruppens gudstjenestetider pågår på det tidspunktet, registreres ingenting, og kortets historikk noterer **No scheduled service in progress — attendance not recorded**.
- Når oppmøte registreres, viser kortets historikk **Attendance recorded** etterfulgt av gruppens navn. Hvis du kjører handlingen igjen for samme gudstjeneste, telles ikke personen to ganger.

### Varsle en person {#notifying-a-person}

Velg **Notify Person**, klikk på **Pick person**, og skriv eventuelt inn en **Message**. Når et kort kommer inn på steget, får den personen en e-post og et B1-varsel med navnet på personen på kortet, navnene på arbeidsflyten og steget, meldingen din og en lenke for å åpne kortet. Bruk det for å gi en ansatt eller en menighetsleder et varsel på forhånd – for eksempel *«Varsle pastoren når noen når steget Membership Interview.»* Kortets historikk registrerer **Notified** etterfulgt av personens navn.

### Sende en tekstmelding {#sending-a-text}

Velg **Send Text** og skriv inn **Text message** (opptil 1 600 tegn). Hvis menigheten din har lagret [tekstmaler](../settings/email-templates.md), vises en liste **Start from a template** over boksen. Når du velger en, kopieres malens tekst inn i meldingen, og du kan fortsatt redigere den. Steget beholder sin egen kopi, så senere endringer i malen endrer ikke steget. Når et kort kommer inn på steget, mottar personen teksten på mobiltelefonen sin. For å tilpasse meldingen klikker du på en brikke under meldingsboksen – **First Name**, **Last Name**, **Display Name**, **Church Name** eller **Donor Number** – for å sette inn `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` eller `{{donorNumber}}` ved markøren. Hver av dem fylles inn med personens opplysninger når teksten sendes. **Donor Number** er nummeret på personens post, og feltet er tomt hvis personen ikke har ett. Brikkene **Amount**, **Gift Date**, **Fund** og **Receipt** setter inn gavefeltene, som bare fylles inn når en **Donation · Created**-utløser startet arbeidsflyten. For eksempel: `Takk {{firstName}} for gaven din på {{amount}} til {{fund}}!`

- Hvis personen ikke har et mobilnummer registrert, sendes ingen tekst, og kortets historikk registrerer **Text skipped: no mobile phone**.
- Hvis personen har reservert seg, sendes ingen tekst, og kortets historikk registrerer **Text skipped: opted out**.
- Når teksten sendes, registrerer kortets historikk **Text sent**. Hvis sendingen mislykkes – for eksempel fordi ingen tekstmeldingsleverandør er koblet til, eller menigheten er tom for tekstkreditter – logges feilen i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

:::warning
Tekstmeldinger sendes gjennom menighetens egen [tekstmeldingsleverandør](../settings/church-settings.md#texting). Hvis ingen leverandør er koblet til, advarer redigeringsprogrammet for handlinger deg: *«No texting provider is set up»*, og tekstmeldinger sendes ikke.
:::

### Sette et felt {#setting-a-field}

Velg **Set Field**, velg **Field**, og skriv inn **Value** som skal lagres på kortets person.

- **Innebygde felt** vises først, under sine lagrede navn: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` og `zip`. Det du skriver inn i **Value**, lagres slik det er, så bruk samme skrivemåte som B1 bruker (for eksempel *Member* eller *Regular Attendee*).
- **Egendefinerte felt** kommer etter de innebygde og listes med navn. Når menigheten din har egendefinerte felt, deles listen under overskriftene **Person fields** og **Custom fields**. Feltet **Value** samsvarer med feltets type: en liste over alternativene for Multiple Choice, **Yes** eller **No** for Yes/No, en datovelger for Date, en tallboks for Whole Number og Decimal, og en tekstboks for Textbox.

Å bytte til eller fra et egendefinert felt tømmer verdien, fordi verdien til et egendefinert felt bare passer til sin egen type. Når handlingen kjøres, registrerer kortets historikk **Set** etterfulgt av feltet: et egendefinert felts navn, eller et innebygd felts lagrede navn.

Hvis et egendefinert felt slettes mens en handling fortsatt bruker det, viser redigeringsprogrammet for steget *This custom field no longer exists, so nothing will be set. Pick another field.* Helt til du velger et annet felt, mislykkes handlingen hver gang den kjøres. Feilen logges i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

### Kalle en webhook {#calling-a-webhook}

Velg **Call Webhook** og lim inn adressen til det andre systemet i **Webhook URL (https)**. Når et kort kommer inn på steget, sender B1 én HTTP-`POST` til den adressen med en `Content-Type: application/json`-header og denne JSON-kroppen:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` og `stepId` identifiserer kortet og steget det står på. `personId` og `personName` er ID-en og navnet til personen kortet handler om. (På det sjeldne kortet som handler om noe annet, for eksempel gruppen i en **Group · Created**-utløser, inneholder de ID-en og navnet til den posten.) Disse fem feltene er alt B1 sender.

:::warning
Denne forespørselen er **ikke signert**. Den har ingen signaturheader og ingen delt hemmelighet, så det mottakende systemet kan ikke bevise at kallet kom fra B1. Hvis du trenger en signert leveranse som prøves på nytt når den mislykkes, oppretter du i stedet en webhook under **Innstillinger → Utvikler → Webhooks**. Se [Utviklerinnstillinger](../integrations/developer-settings.md#webhooks). Disse webhookene utløses når poster endres i B1 (en person legges til, et skjema sendes inn, og så videre), ikke når et kort kommer inn på et steg.
:::

- Adressen må starte med `https` og må kunne nås fra det offentlige internettet. B1 kaller ikke `localhost`, vertsnavn som slutter på `.local` eller `.internal`, eller adresser som løses til en privat IP, loopback-IP, link-local-IP eller IP for skyens metadata. En adresse som ikke består denne kontrollen, hoppes over: ingenting sendes, og ingenting legges til i kortets historikk.
- B1 sender forespørselen én gang og venter inntil 10 sekunder på at den fullføres. Den følger ikke omdirigeringer og prøver ikke på nytt.
- Når forespørselen er fullført, registrerer kortets historikk **Webhook sent**, uansett hvilken statuskode det andre systemet svarte med. Hvis forespørselen ikke kan fullføres (for eksempel fordi tilkoblingen mislykkes eller tidsavbrytes), logges feilen i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

### Vente noen dager (dryppsekvenser) {#waiting-a-few-days-drip-sequences}

Handlingen **Wait** holder et kort i antall dager du angir. Mens det venter, vises kortet som **Snoozed**. B1 sjekker for ferdige ventetider hvert 30. minutt, så et kort tas opp igjen innen cirka en halv time etter at ventetiden er over. Når ventetiden er over:

1. Eventuelle **gjenværende handlinger på samme steg** kjøres – slik at du kan bygge en dryppsekvens som **Send e-post → Wait 3 days → Send a reminder email**.
2. Deretter, hvis steget har en automatisk rute, går kortet videre; ellers hviler det på steget til en person tar det.

:::tip
En **Wait** helt i starten av et steg er en enkel måte å «holde» et kort før det dukker opp for en frivillig – for eksempel *Wait 7 days, then a coach reaches out*.
:::

## Legge til personer som kort {#adding-people-as-cards}

Det finnes flere måter å sette personer på en tavle:

- **Fra tavlen** -- Klikk på **Add Card** nederst i en stegkolonne og velg en person. Personsøket starter mens du skriver. Hvis ingen samsvarer, og du kan redigere personer, viser søket **No records found** med en lenke **Add New Person**, slik at du kan opprette personen og legge til kortet i ett steg. Du kan også velge en gruppe, og hvert medlem av gruppen legges til som et kort.
- **Fra en persons post** -- Bruk **Add to Workflow** på en persons side for å sette vedkommende inn i en arbeidsflyt.
- **Fra personsøk** -- Velg flere personer og bruk den samlede handlingen **Add to Workflow** for å legge dem alle til på en gang.
- **Automatisk med en utløser** -- Legg til personer når noe skjer, for eksempel en skjemainnsending eller en første gave (se [Utløsere](#triggers) nedenfor).

Å legge til noen for hånd, eller med en handling **Add to Workflow** på et steg, gir aldri personen et nytt åpent kort på samme arbeidsflyt. Hvis de allerede har et åpent kort, hoppes de over (ved en samlet tillegging får bare personene uten et kort nye kort). Når kortet deres er lukket, kan du legge dem til igjen. Utløsere følger i stedet sin egen innstilling **Only once per person**.

## Jobbe med tavlen {#working-the-board}

Åpne en arbeidsflyt for å se tavlen. Hvert kort viser personens navn, hvem det er tilordnet, og en brikke for forfallsdato eller status (**Overdue** eller **Snoozed**). En stegkolonne viser også små merker for automatiske handlinger den kjører, og merknader for rutingen, slik at du får et raskt kart over hvordan kortene flyter. I hver kolonne står kortet som kom inn på steget sist, øverst.

Når tavlen har kort, endrer to menyer over den hva du ser:

- Sorteringsmenyen -- **Newest first** (standard), **Oldest first**, **First name** eller **Last name**. Sorteringen gjelder i hver kolonne.
- Filteret for tilordnet -- **All cards** (standard), **My cards** (kort tilordnet deg), **Unassigned**, eller én person eller gruppe som har kort på denne tavlen. Å endre dette filteret fjerner eventuelle kort du hadde valgt.

- **Flytt et kort** -- Dra et kort fra en kolonne til den neste etter hvert som personen går videre.
- **Åpne et kort** -- Dobbeltklikk på et kort (eller klikk på det) for å åpne detaljpanelet, der du kan endre steget, tilordne det på nytt, legge til notater og se hva som allerede har skjedd.

Hvis kortets steg har [retningslinjer](#building-the-board-with-steps), vises de i en skravert boks øverst i panelet, slik at den som har kortet ser hva som skal gjøres på dette steget. Et kort som en [utløser](#triggers) la til, viser også **Added by trigger:** etterfulgt av utløserens navn.

Fra kortpanelet kan du:

- **Assign** kortet til en annen person eller gruppe. Den nye mottakeren får et varsel om at et kort er tilordnet dem, med mindre du tilordner kortet til deg selv.
- **Snooze** kortet i 1 dag, 3 dager eller 1 uke for midlertidig å skjule forfallsdatoen, eller velg **Pick a date…** og velg en dag i vinduet **Snooze until** (i morgen eller senere), og klikk deretter på **Snooze**. Kortet våkner ved starten av den dagen.
- **Send Back** til forrige steg eller **Skip** til neste steg.
- **Pin assignment** -- behold samme eier på kortet selv når det flyttes mellom steg. Som standard tilordnes kortet på nytt til steget sin standardmottaker når det flyttes til et nytt steg; pinning beholder den nåværende personen som ansvarlig gjennom hele prosessen.
- **Complete** kortet for å avslutte det, eller velg en **Outcome**-knapp hvis steget har utfall konfigurert (se [Ruting](#routing-cards-with-outcomes-and-conditions)).
- **Remove card** -- ta et kort av tavlen uten å fullføre det, for eksempel når noen ble lagt til ved en feil. Etter at du har bekreftet, lukkes kortet og fjernes fra alles liste. Ingen utfall, ruter eller stegshandlinger kjøres, og historikken beholdes med et **Removed**-punkt. For et kort for [bekreftelse av tjenesteoppdrag](#serving-assignment-confirmations) lukker fjerning av kortet forespørselen på samme måte.
- **Legg til notater** og se kortets **Activity** -- en logg over automatiske handlinger som har kjørt (e-poster sendt, ventetider osv.), hver med dato og klokkeslett for når den skjedde.

For et kort om en person viser panelet også personens mobilnummer og e-post som lenker du kan trykke på for å ringe eller sende e-post, pluss en lenke **View profile** hvis du har tillatelse til å se personer. Personen kortet er tilordnet, ser telefon og e-post selv uten tilgang til People. Hvis du kan redigere gruppemedlemmer, åpner et klikk på e-postadressen vinduet **Email**, der du kan laste en lagret mal og sende fra B1 (se [Sende e-post til en person](../people/adding-people.md#emailing-a-person)). Ellers åpnes din egen e-postapp.

Notater lagres sammen med kortet. Alle som kan åpne kortet – inkludert personen eller gruppen det er tilordnet – kan lese notatene og legge til sine egne. Personer som ikke kan åpne kortet, ser ikke notatene.

### Massehandlinger {#bulk-actions}

Kryss av for flere kort for å utføre handlinger på dem samlet. For å velge alle kortene i et steg på en gang, kryss av for boksen **Select all** i stegkolonnens overskrift; kryss av igjen for å fjerne valget. En verktøylinje vises, der du kan **Complete**, **Snooze** (inkludert **Pick a date…**), **Assign** (tilordne på nytt) eller **Move to…** et annet steg for alle valgte kort samtidig.

## Ruting av kort med utfall og betingelser {#routing-cards-with-outcomes-and-conditions}

Ruting styrer hvor et kort går når det forlater et steg. Åpne redigeringsprogrammet for et steg for å konfigurere to typer ruting.

### Utfallsknapper {#outcome-buttons}

Utfall er knapper som vises i kortpanelet når du fullfører et kort på det steget. I stedet for én enkelt knapp **Complete** kan du tilby valg som «Joined a Group» eller «Not Interested». Hvert utfall kan:

- Sende kortet til **et annet steg** i denne arbeidsflyten,
- **Overlevere kortet** til en helt annen arbeidsflyt, eller
- **Lukke** kortet.

Dette lar én beslutning dele personen inn i ulike veier.

### Automatisk ruting (betinget) {#automatic-routing-conditional}

Automatiske ruter flytter et kort videre **i det øyeblikket det kommer inn på et steg** (og etter at de automatiske handlingene er ferdige), uten at noen klikker, hvis personen samsvarer med et sett betingelser. Legg til en rute, velg målsteget, og definer én eller flere **betingelser** (for eksempel en persons kampus, alder eller medlemsstatus). Tekstfelt kan samsvare eksakt eller med **contains**, **starts with** eller **ends with**. En rute uten betingelser samsvarer med alle.

Datobetingelser (Today's Date, Birth Date eller Anniversary) kan sammenligne hele datoen eller bare deler av den – ukedagen, **Day of Month**, **Month** eller antall år som har gått. For en persons Birth Date eller Anniversary tilbyr **Day of Month** et relativt valg **Today**, slik at en betingelse som *Birth Date · Day of Month = Today* samsvarer med personer hvis bursdag faller på dagens dato i måneden. **Month** tilbyr **Previous Month**, **Current Month** og **Next Month**. Relative verdier som disse regnes ut ved hjelp av menighetens tidssone, slik at de stemmer med menighetens kalenderdag og ikke serverens.

Betingelsesgruppen **Giving** har **Lapsed regular giver**, som finner personer som pleide å gi jevnlig og deretter sluttet. Angi tre tall: *Gave in at least* **3** *of the last* **12** *weeks, then nothing in the last* **3** *weeks* (dette er standardverdiene). Ukene telles bakover fra i dag i menighetens tidssone, og en refundert gave teller ikke. Det er mest nyttig på en [tidsplanutløser](#schedule-triggers) – for eksempel en ukentlig regel som legger til personer som har sluttet å gi, på en tavle for pastoral omsorg. Betingelsen ser bare på gavedatoer, aldri beløp, og kort og varsler viser aldri beløp. Fordi den avslører hvem som har sluttet å gi, ser bare personer som kan se gaver dette alternativet, og bare de kan legge det til, endre det eller fjerne det.

Hvis en rutes betingelser av en eller annen grunn ikke kan sjekkes, behandles ruten som ikke samsvarende. Kortet blir på steget (eller følger en annen rute som samsvarer) i stedet for å sitte fast.

:::info
På tavlen viser hver stegkolonne små merknader som beskriver rutingen – for eksempel en utfallsetikett eller «if matches» etterfulgt av en pil til målsteget eller arbeidsflyten.
:::

## Helt automatiserte steg {#fully-automated-steps}

Du kan få et steg til å kjøre helt på egen hånd, uten at noen jobber med det. Gi steget sine **automatiske handlinger** og legg til en **automatisk rute** (uten betingelser) som peker til neste steg. Når et kort kommer inn, kjøres handlingene, og deretter flytter ruten kortet med en gang – kortet går rett gjennom.

:::tip
Kombiner dette med **Wait**: *Send welcome email → Wait 3 days → automatically advance to the "Personal call" step.* E-posten og timingen ordnes for deg, og en frivillig ser kortet først når det er tid for den menneskelige kontakten.
:::

## Utløsere {#triggers}

Utløsere legger personer til i en arbeidsflyt automatisk når noe skjer, slik at du aldri trenger å legge til kort for hånd. På en arbeidsflyttavle klikker du på fanen **Triggers**, og deretter på **Add Trigger**. Gi utløseren et **Name** (det vises på hvert kort den oppretter som **Added by trigger:**), og velg deretter én av to typer med bryteren øverst – **When something happens** eller **On a schedule**. Typen kan ikke endres når utløseren er lagret. Å legge til, redigere, pause og slette utløsere krever tillatelsen til å administrere arbeidsflyter (se [Hvem kan gjøre hva](#who-can-do-what)).

### Hendelsesutløsere {#event-triggers}

Utløses så snart en post endres i B1. Under **When this happens** velger du hendelsen:

| Hendelse | Kortet handler om | Felt du kan samsvare på |
|---|---|---|
| **Person · Created** / **Person · Updated** | personen | **Membership Status**, **Gender**, **Marital Status** |
| **Donation · Created** | giveren | **Amount**, **Method**, **First-Time Donor** (Yes/No), **Donor Membership Status**, **Fund** |
| **Recurring gift · Created** | giveren | **Amount**, **Fund**, **Frequency** (**Weekly**, **Every 2 Weeks**, **Monthly**, **Quarterly**, **Annually**) |
| **Group · Member Joined** / **Group · Member Left** / **Group · Join Requested** | medlemmet | **Group**, **Group Name** |
| **Group · Created** | gruppen | **Group Name**, **Category** |
| **Form · Submitted** | personen skjemaet handler om, ellers den innloggede personen som sendte det inn. En innsending som ikke er knyttet til noen, får et kort oppkalt etter avsenderen eller skjemaet | **Form**, **Submitter Membership Status** |
| **Check-In · Recorded** | personen som sjekket inn | **Group**, **Membership Status** |
| **Event · Registration Created** / **Event · Registration Cancelled** | den påmeldte | **Event**, **Registrant Membership Status** |
| **List · Member Added** / **List · Member Removed** | personen | **List**, **List Name** |

Noen eksempler: legg til alle hvis status blir *Visitor* eller *Guest* (statusen gitt til personer som melder seg selv på) med **Person · Updated**; legg til en førstegangsgave eller en stor gave i en takkearbeidsflyt med **Donation · Created**; takk en giver som forplikter seg til jevnlig giving med **Recurring gift · Created** (den utløses én gang, når den gjentagende gaven settes opp første gang, ikke når den endres senere); eller gjør et «I'm New»-skjema til oppfølging med **Form · Submitted**.

Under **Only if** legger du til betingelser slik at bare samsvarende poster starter et kort. Hver betingelsesrad består av et **Field**, en **Operator** og en **Value**: tekstfelt tilbyr *is*, *is not*, *contains*, *is one of* og *is not one of*; tall tilbyr *is*, *is not*, *greater than*, *less than*, *at least* og *at most*; og valgfelt som Fund, Group eller Membership Status tilbyr *is*, *is not*, *is one of* og *is not one of*, med en nedtrekksliste over menighetens verdier. Velg **Match ALL conditions** eller **Match ANY condition** for å bestemme hvordan flere rader kombineres. Uten rader står det *«Runs for every matching event.»*

### Tidsplanutløsere {#schedule-triggers}

Kjøres jevnlig – velg **Daily**, **Weekly**, **Monthly** eller **Yearly** under **Repeats** – mot et sett betingelser. Bruk dette til tidsbasert oppfølging, for eksempel *alle som har bursdag i dag* (Birth Date · Day of Month = **Today**, med måneden satt til **Current Month**) eller en *månedlig* innsjekkingsoppfølging. Selv uten **Only once per person** legger en tidsplanutløser ikke til samme person igjen innenfor én gjentakelsesperiode (en dag, uke, måned eller år, avhengig av hvor ofte den kjører).

Betingelsene for tidsplanutløsere bruker samme betingelseseditor som [automatisk ruting](#automatic-routing-conditional), inkludert betingelsene for dato, giving og personlige egenskaper. Lagre utløseren først; området **Conditions** tilbyr deretter **Add Condition**, og hver lagret betingelse vises som en brikke du kan fjerne. En tidsplanutløser uten betingelser samsvarer med ingen, så legg alltid til minst én.

Tidsplanutløsere kjører tidlig hver dag i menighetens [tidssone](../settings/church-settings.md#time-zone), innen cirka to timer etter midnatt. En daglig bursdagsregel legger derfor til personer på bursdagen i din lokale kalender, ikke dagen før.

### Innstillinger for alle utløsere {#settings-for-every-trigger}

- **Starting step** som det nye kortet havner på (standard er **First step**).
- **Only once per person** -- slik at samme person ikke legges til i arbeidsflyten to ganger av utløseren. Med dette på (standard) hoppes alle som allerede har et kort på denne arbeidsflyten over.
  - **Add again after their card is closed** -- vises når **Only once per person** er på. Kryss av for å la utløseren legge til noen igjen når deres tidligere kort på denne arbeidsflyten er lukket. En person får fortsatt aldri to åpne kort på arbeidsflyten samtidig. Bruk dette for ting som kan skje mer enn én gang, som en gjest som kommer tilbake eller en årlig prosess.
- **Active** -- slå utløseren av eller på uten å slette den.

:::tip
Kombiner en **Form · Submitted**-utløser med malen **New Visitor Follow-up** for å gjøre «Connect Card»- eller «I'm New»-skjemaet ditt om til en automatisk oppfølgingsprosess.
:::

### Administrere utløsere {#managing-triggers}

Fanen **Triggers** lister hver utløser med hendelsen sin (eller **On a schedule · Weekly** og så videre) og et sammendrag av betingelsene, for eksempel *Match ALL conditions (2)*. Klikk på en utløser for å redigere den. Ikonene på hver rad lar deg:

- **Run now** -- bruk utløseren på personene som allerede samsvarer, i stedet for å vente på neste hendelse. For en tidsplanutløser kjører dette regelen med en gang. For **Person · Created** eller **Person · Updated** sjekker den alle i katalogen din mot betingelsene. For **Group · Member Joined** eller **List · Member Added** legger den til de nåværende medlemmene av gruppen eller listen som er oppgitt i en **Group**- eller **List**-betingelse (utløseren må ha en slik). Andre hendelsestyper kan ikke kjøres på forespørsel. Når den er ferdig, viser en melding *«Applied to 12 people; 3 skipped (already in workflow).»* **Only once per person** og regelen for gjentakelsesperioden gjelder fortsatt.
- **Pause automation** -- stopp utløseren uten å slette den. Å pause setter også eventuelle kjøringer som fortsatt venter, på vent, og raden viser et merke **Paused**. **Resume automation** slår den på igjen og lar de ventende kjøringene fortsette.
- Søppelbøtteikonet sletter utløseren. Kort den allerede har opprettet, blir på tavlen, merket *(deleted trigger)*.

### Utførelseshistorikk {#execution-history}

Under utløserlisten registrerer **Execution History** hver gang en utløser ble utløst, med **When**, hvilken **Trigger**, **Person** den handlet om, en **Status** og hvor mange **Attempts** det tok. Klikk på **Refresh** for å oppdatere listen. Statusene er:

- **Success** -- kortet ble opprettet.
- **Pending** -- det første forsøket mislyktes, og B1 prøver igjen; nye forsøk følger cirka 5 minutter, 30 minutter, 2 timer, 12 timer og 24 timer senere.
- **Failed** -- seks forsøk mislyktes. Hold musepekeren over statusen for å se den siste feilen, og klikk deretter på **Retry** når årsaken er rettet.
- **Paused** -- kjøringen er på vent fordi utløseren er pauset (eller du har pauset denne kjøringen). Bruk **Resume** for å la den fortsette, **Retry** for å forsøke med en gang, eller **Pause** på en ventende kjøring for å holde den tilbake.

En ny kjøring oppretter aldri et nytt kort for samme person: hvis kortet allerede finnes, merkes kjøringen som vellykket, og ingenting legges til.

## Bekreftelse av tjenesteoppdrag {#serving-assignment-confirmations}

En spesiell type arbeidsflyt kan følge opp [tjenesteforespørsler](./plans.md#assigning-team-members) til hver frivillig godtar eller avslår. I stedet for personer sporer hvert kort på denne tavlen **ett oppdrag** – én person i én posisjon på én plan. To roller eller to gudstjenester for samme person gir separate kort. Dette er valgfritt: ingenting endres for en plan før du velger en bekreftelsesarbeidsflyt i innstillingene for planen.

### Sette opp en {#setting-one-up}

1. På siden Workflows klikker du på **Add Workflow** og velger malen **Serving Assignment Confirmation**. (Eller start med **Blank workflow** og sett **Workflow purpose** til **Serving assignment confirmation**.) Å opprette fra malen krever tillatelse til å sende tekstmeldinger, fordi den inkluderer et tekststeg.
2. Gå gjennom stegene. Malen starter med:
   - **Request and wait for response** -- sender tjenesteforespørselen på e-post og tekst, venter 2 dager, sender en påminnelses-e-post, venter 1 dag til og flytter deretter kortet automatisk videre.
   - **Call volunteer about unanswered request** -- et steg der en person ringer den frivillige, forfaller om 1 dag. Sett en **Default assignee** på dette steget. Hvis det ikke har en, går kortet til tjenestens leder, eller til tjenesteteamet hvis det ikke finnes en leder.
3. Rediger ventetidene, meldingene og stegene slik at de passer til menigheten din.
4. Åpne [innstillingene for en plan](./plans.md#plan-settings) og velg denne arbeidsflyten under **Confirmation workflow**.

Disse arbeidsflytene bruker handlingen **Send serving request** i stedet for **Send Email** og **Send Text**. Velg **Email** eller **Text message** og skriv eventuelt en **Request message**. Forespørselen inkluderer alltid rollen, planen, tjenestedatoen og en lenke for å svare; du kan bruke `{{planName}}`, `{{positionName}}` og `{{serviceDate}}` i meldingen din. La meldingen stå tom for å bruke standardforespørselen. Frivillige sine varslingsinnstillinger, samtykke til tekst, tekstmeldingsleverandøren din og menighetens e-postgodkjenning gjelder alle, og ethvert hoppet over eller blokkert forsøk registreres på kortet. **Send Email**, **Send Text** og **Add to Workflow** er ikke tilgjengelige på disse tavlene.

Fanen **Triggers** på en bekreftelsesarbeidsflyt forklarer hvordan kort startes i stedet for å tilby utløsere, og disse arbeidsflytene vises ikke i listene for å legge personer til i arbeidsflyter.

### Hvordan kort startes og lukkes {#how-cards-are-started-and-closed}

- Kort starter når du **varsler** frivillige på en publisert plan (se [Varsle frivillige](./plan-validation.md#notifying-volunteers)). Hvert nytt, ubesvart oppdrag får ett kort. Å lagre, publisere, kopiere eller automatisk fylle en plan kontakter ingen på egen hånd, og planer som er foreløpige, sender ingenting.
- Frivillige får fortsatt det vanlige varselet i appen. Oppfølging på e-post og tekst kommer fra arbeidsflyten.
- Når den frivillige **aksepterer eller avslår**, lukkes kortet automatisk, sammen med eventuelle oppfølgingsoppgaver som er knyttet til det.
- Kortpanelet viser posisjonen, tjenestedatoen og en lenke til planen. I stedet for **Complete** står knappen **Record follow-up done**. Når du klikker på den, registreres det at noen har fulgt opp, men kortet forblir åpent og tilordnet (vist som **Awaiting response**) til den frivillige svarer, eller svarfristen passerer.
- Svarfristen er slutten på den siste gudstjenestetiden som positionens team tjenestegjør i. Hvis planen ikke har passende tider, er det slutten av tjenestedagen. Hvis ingen har svart innen da, lukkes kortet med **Response deadline passed**, og en oppgave **Review unanswered serving request** sendes til kortets nåværende eier eller tjenestelederen, slik at noen kan bestemme hvordan plassen skal dekkes. Oppdraget forblir **Unconfirmed**.
- Å fjerne oppdraget, endre personen, posisjonen eller plandatoen, sette planen tilbake til foreløpig, eller bytte planen til en annen bekreftelsesarbeidsflyt lukker kortet. Et lukket kort gjenåpnes aldri av en ny **Notify**; legg til et nytt oppdrag for å sende en ny forespørsel.

:::info
For forespørsler som sendes gjennom en bekreftelsesarbeidsflyt, går [påminnelser til frivillige](./plans.md#volunteer-reminders) bare til frivillige som har **akseptert**, slik at personer som venter på å svare ikke får påminnelser i tillegg til arbeidsflytens oppfølginger.
:::

## Mine kort {#my-cards}

Frivillige og ansatte trenger ikke lete gjennom alle tavlene for å finne arbeidet sitt. Listen **My Cards** på siden **My Work** viser hvert kort som er tilordnet den innloggede brukeren, på tvers av alle arbeidsflyter. For å komme dit klikker du på **My Cards** øverst på siden Workflows, eller åpner **Serving > My Work** i Hurtigmenyen. Når du klikker på et kort, åpnes detaljpanelet rett på siden My Work, der du kan jobbe med kortet eller fjerne det uten å forlate siden. Hvis du kan se arbeidsflyter, har panelet også en lenke **Open workflow board** til tavlen kortet tilhører.

## Rapporter {#reports}

Åpne en arbeidsflyt og klikk på **Reports** for å se analyser for den arbeidsflyten:

- **Overdue** -- antall kort som har passert forfallsdatoen.
- **Cards per Step** -- hvor mange kort som for øyeblikket står på hvert steg, vist som et søylediagram.
- **Completed (30 days)** -- gjennomstrømning de siste 30 dagene, vist som et linjediagram.

Bruk disse til å finne flaskehalser – for eksempel et steg der kort hoper seg opp og aldri går videre.

## Hvem kan gjøre hva {#who-can-do-what}

Tilgang til arbeidsflyter kommer fra delen **Tasks** i en rolles tillatelser (se [Roller og tillatelser](../settings/roles-permissions.md)), i tre nivåer:

| Du vil... | Trenger |
|---|---|
| Jobbe med kortene som er tilordnet deg (eller gruppene dine) fra **My Work**, legge til notater, fullføre dem | Ingenting ekstra – alle innloggede ansatte har **My Work** |
| Åpne listen **Workflows**, åpne tavler, lese kort, se utløsere og rapporter | **View** for oppgaver og arbeidsflyter |
| Dra og redigere alle kort, legge til kort, bruke massehandlinger, gi nytt navn til eller slette oppgaver | **Edit** for oppgaver og arbeidsflyter (kort og oppgaver) |
| Legge til, redigere, duplisere eller slette arbeidsflyter og steg, konfigurere handlinger og ruting, administrere utløsere, kjøre eller pause automatisering | **Admin** (manage) for oppgaver og arbeidsflyter |

Uten visningsnivået viser siden Workflows *«You do not have access to this section.»*, og et kort åpnet fra **My Work** har ingen lenke **Open workflow board** eller stegliste. Å opprette en arbeidsflyt for **Serving Assignment Confirmation** fra malen krever også tillatelse til å sende tekstmeldinger, fordi malen inkluderer et tekststeg.

## Relaterte artikler {#related-articles}

- [Oppgaver](./tasks.md) -- de enkelte handlingspunktene som arbeidsflytkort bygges på
- [Skjemaer](../forms/index.md) -- bygg skjemaene som kan utløse arbeidsflyter
- [Grupper](../groups/index.md) -- gruppene en handling **Add to Group** kan plassere personer i
- [Tjenesteplaner](./plans.md) -- velg en bekreftelsesarbeidsflyt for en plans tjenesteforespørsler
- [Roller og tillatelser](../settings/roles-permissions.md) -- styr hvem som kan se, redigere og administrere arbeidsflyter

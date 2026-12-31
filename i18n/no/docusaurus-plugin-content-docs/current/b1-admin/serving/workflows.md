---
title: "Arbeidsflyter"
description: "Lag Kanban-lignende tavler i B1 Admin for å følge opp mennesker med steg, automatiske e-poster, tekstmeldinger og utløsere som legger til personer automatisk."
---

# Arbeidsflyter

<div class="article-intro">

Arbeidsflyter flytter mennesker gjennom en serie steg på en visuell tavle. Hver person blir et kort som beveger seg fra ett steg til neste -- fra oppfølging av en gjest som er her for første gang, til en medlemsprosess, til en takk til en som gir for første gang, og alt annet der du må følge mange personer gjennom de samme stadiene. Et steg kan be en frivillig om å gjøre noe (ringe, ha en samtale) **og** kjøre automatiske handlinger på egen hånd -- sende en e-post eller tekstmelding, vente noen dager, legge personen til i en gruppe -- slik at arbeidsflyter håndterer både den menneskelige oppfølgingen og arbeidet rundt den. Arbeidsflyter utvider [Oppgaver](./tasks.md) til en dra-og-slipp-Kanban-tavle, slik at ingen og ingenting faller mellom stolene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sørg for at personene du vil følge opp finnes i B1 Admin
- Gjør deg kjent med hvordan [Oppgaver](./tasks.md) fungerer, siden hvert kort på en tavle er en oppgave
- For å bruke handlingen **Send e-post** må du først lage e-postmalene du vil sende (administreres under **Innstillinger → E-postmaler**)
- For å bruke handlingen **Send tekstmelding** må du først koble til en [tekstmeldingsleverandør](../settings/church-settings.md#texting)
- Du trenger riktig Oppgave-tillatelse. Å se, redigere kort og administrere arbeidsflyter er separate tillatelsesnivåer (se [Roller og tillatelser](../settings/roles-permissions.md))

</div>

## Vise arbeidsflyter

Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **Tjeneste**, og klikk på **Arbeidsflyter**. Arbeidsflytene dine vises i en tabell med hver enkelts **Kategori** og **Status** (**Aktiv** eller **Inaktiv**). Hvis du bruker kategorier, lar fanene over listen deg filtrere den etter kategori. Klikk på en arbeidsflyt for å åpne tavlen.

## Lage en arbeidsflyt

1. På siden Arbeidsflyter klikker du på **Legg til arbeidsflyt**.
2. Velg hvordan du vil starte:
   - **Tom arbeidsflyt** -- start fra bunnen av og bygg dine egne steg.
   - **Fra en mal** -- start med et ferdig sett med steg som du kan redigere. Innebygde maler inkluderer:
     - **Oppfølging av nye besøkende** -- Send velkomst-e-post → Personlig telefonsamtale → Inviter til neste steg → Tilknyttet
     - **Medlemskurs** -- Uttrykk interesse → Meld deg på kurs → Delta på kurs → Fullfør medlemskap
     - **Takk til førstegangsgiver** -- Send takkekort → Del giverens påvirkning → Forvaltet
     - **Bekreftelse av tjenesteoppdrag** -- Be om og vent på svar → Ring frivillig om ubesvart forespørsel (se [Bekreftelser av tjenesteoppdrag](#serving-assignment-confirmations))

   Det kan ta et øyeblikk å bygge stegene i en mal. Mens det pågår, leser knappen **Legg til arbeidsflyt** **Oppretter...** og kan ikke klikkes igjen, slik at du ikke ender opp med et duplikat. Hvis noe går galt, viser siden *"Arbeidsflyten kunne ikke opprettes. Prøv igjen."*
3. Gi arbeidsflyten et **Navn**.
4. Du kan valgfritt tilordne en **Kategori** for å gruppere relaterte arbeidsflyter sammen. Velg **+ Legg til kategori** nederst i rullegardinlisten for å opprette en med en gang (skriv inn **Navn på ny kategori** og klikk på haken), eller klikk på blyanten ved siden av en eksisterende kategori i listen for å gi den nytt navn. Arbeidsflyter uten kategori vises som **Ukategorisert**.
   For en tom arbeidsflyt velger du også **Formål med arbeidsflyten**: **Oppfølging av personer** (den vanlige typen) eller **Bekreftelse av tjenesteoppdrag**. Formålet kan ikke endres etter at arbeidsflyten er opprettet.
5. La arbeidsflyten være **Aktiv** slik at personer kan legges til i den, eller sett den til **Inaktiv** for å skjule den fra listene for å legge til i arbeidsflyt.
6. Klikk på **Lagre**.

:::tip
Bruk knappen **Dupliser** i listen over arbeidsflyter for å kopiere en eksisterende arbeidsflyt -- inkludert steg, automatiske handlinger og ruting -- som utgangspunkt for en ny.
:::

## Bygge tavlen med steg {#building-the-board-with-steps}

Hver arbeidsflyt-tavle består av **steg**, vist som kolonner fra venstre til høyre. Åpne en arbeidsflyt og bruk **Legg til steg** for å opprette hvert stadium i prosessen din.

Når du legger til eller redigerer et steg, kan du konfigurere:

- **Stegnavn** -- kolonneoverskriften (for eksempel "Velkomstsamtale" eller "Venter på registrering").
- **Instruksjoner** -- valgfrie anvisninger til den som jobber med kortet, for eksempel et telefonmanus eller en sjekkliste. De vises øverst på hvert kort på dette steget (se [Arbeide med tavlen](#working-the-board)). La feltet stå tomt hvis du ikke trenger noen. Å duplisere en arbeidsflyt kopierer instruksjonene for hvert steg.
- **Frist i dager** -- setter automatisk en forfallsdato når et kort kommer til dette steget. Kort som er over forfallsdatoen markeres som **Forfalt**.
- **Standard ansvarlig** -- personen eller gruppen som nye kort på dette steget automatisk tilordnes til. Når den standard ansvarlige er en person, får de et varsel og en [e-post](#assignment-emails) om at et kort er tilordnet dem.
- **Automatiske handlinger** -- ting systemet gjør av seg selv når et kort kommer (se nedenfor).
- **Ruting** -- hvor kortet går når det forlater steget (se [Ruting](#routing-cards-with-outcomes-and-conditions)).

Dra stegkolonnene i rekkefølgen som passer prosessen din. Rekkefølgen definerer også standardveien et kort tar når ingen annen ruting gjelder.

:::info
Lagre et nytt steg først. Automatiske handlinger og ruting knyttes til steget, så redigeringsverktøyet låser opp disse delene når steget finnes.
:::

## Automatiske handlinger

Hvert steg kan ha en liste med **automatiske handlinger** som kjører av seg selv i det øyeblikket et kort **kommer inn** på steget -- før noen rører det. Slik kan et steg både be en frivillig om noe *og* ta seg av det rutinemessige arbeidet rundt oppfølgingen.

I steg-redigeringen åpner du **Automatiske handlinger**, klikker på **Legg til handling**, velger en type og fyller ut innstillingene. Legg til så mange du trenger; de kjøres **fra topp til bunn i rekkefølge**. Klikk på **Lagre** for steget for å lagre steget og alle handlingene sammen. Fjerning av en handling med søppelbøtte-ikonet trer i kraft med en gang.

| Handling | Hva den gjør |
|---|---|
| **Vent** | Setter kortet på pause i et antall dager før det fortsetter (se nedenfor). |
| **Send e-post** | Sender personen en e-postmal du velger. Du kan overstyre emnelinjen. |
| **Send tekstmelding** | Sender personen en melding du skriver, via kirkens [tekstmeldingsleverandør](../settings/church-settings.md#texting). |
| **Legg til i gruppe** | Legger personen til i en [gruppe](../groups/index.md) du velger. |
| **Fjern fra gruppe** | Fjerner personen fra en gruppe du velger. |
| **Registrer oppmøte** | Markerer personen som til stede på en gruppes gudstjenestetid som pågår (se nedenfor). |
| **Legg til i arbeidsflyt** | Starter personen på en annen arbeidsflyt -- nyttig for overlevering mellom prosesser. |
| **Legg til notat** | Registrerer et notat i kortets historikk. |
| **Sett felt** | Oppdaterer ett felt på personens post: et innebygd felt eller ett av kirkens [egendefinerte felt](../settings/custom-fields.md) (se [Sette et felt](#setting-a-field)). |
| **Kall webhook** | Sender kortets detaljer til en nettadresse (URL) du oppgir, for kobling til andre systemer (se [Kalle en webhook](#calling-a-webhook)). |
| **Opprett oppgave** | Oppretter en [oppgave](./tasks.md) med **Oppgavetittel** og valgfri beskrivelse du angir, tilordnet den du velger. Fyll inn **Oppgaven forfaller om dager** for å gi oppgaven en forfallsdato. |
| **Varsle person** | Sender en ansatt eller frivillig du velger en e-post og et B1-varsel om kortet (se nedenfor). |

Noen handlinger krever også tillatelsen for å gjøre det samme manuelt. Handlingstypelisten utelater dem du ikke kan legge til:

| Handling | Krever også |
|---|---|
| **Send Email**, **Add to Group**, **Remove from Group** | **Edit Group Members** |
| **Send Text** | **Send tekstmelding** |
| **Record Attendance** | **Rediger oppmøte** eller **Innsjekking** |
| **Call Webhook** | **Rediger menighetsinnstillinger** |
| **Set Field** | Feltets egen redigeringstillatelse, hvis det har en |

Du kan fortsatt lagre et steg som allerede har en av disse handlingene, så lenge du ikke endrer den handlingen. For å duplisere en arbeidsflyt trenger du tillatelsen for hver handling i den.

Tabellen over handlinger følger rekkefølgen i listen over handlingstyper. En ny handling starter som **Vent** til du velger en annen type. [Arbeidsflyter for bekreftelse av tjenesteoppdrag](#serving-assignment-confirmations) tilbyr en litt annen liste, med **Send forespørsel om tjeneste** i stedet for **Send e-post**, **Send tekstmelding** og **Legg til i arbeidsflyt**.

Etter at alle handlingene i et steg er ferdige, **blir kortet liggende på det steget** slik at en person kan jobbe med det -- med mindre steget har en automatisk ruting som flytter det videre (se [Helautomatiserte steg](#fully-automated-steps)).

:::info
Automatiske handlinger kjøres bare når et kort kommer inn gjennom den vanlige flyten -- når det legges til første gang, når et utfall eller en automatisk rute fører det inn, eller etter at en Vent er ferdig. De kjøres **ikke** på nytt når et teammedlem manuelt drar et kort til steget eller sender det tilbake, slik at en person ikke får den samme e-posten to ganger.
:::

### Sende e-post {#sending-email}

Velg **Send e-post**, velg en av e-postmalene dine, og skriv eventuelt en egendefinert emnelinje. Når et kort kommer til steget, mottar personen e-posten automatisk. (Hvis personen ikke har en e-postadresse registrert, hopper steget over denne handlingen, med mindre du slår på [reserveløsningen for familieoverhode](#head-of-household-fallback).) [Flettefelt](../settings/email-templates.md#merge-fields) i malen, for eksempel `{{firstName}}` eller `{{donorNumber}}`, fylles ut med personens egne opplysninger. Hvis en utløser **Donasjon · Opprettet** startet arbeidsflyten, fylles gavefeltene `{{amount}}`, `{{giftDate}}`, `{{fund}}` og `{{receipt}}` ut fra den gaven, selv på steg som kjører etter en Vent. Se [Flettefelt for gaver](../settings/email-templates.md#gift-merge-fields).

Når e-posten sendes, registrerer kortets historikk **E-post sendt**. Hvis den ikke kan sendes -- for eksempel fordi kirkens e-post ikke er godkjent ennå, eller den daglige grensen er nådd -- legges det ikke til noe oppføring for "E-post sendt".

:::info
E-poster fra arbeidsflyter sendes bare etter at kirken din er godkjent til å sende gruppe-e-post, og de teller mot kirkens daglige e-postgrense. Se [Slå på gruppe-e-post for kirken din](../groups/group-members.md#turning-on-group-email-for-your-church). Handlingen **Send e-post** varsler deg i steg-redigeringen når disse e-postene ikke vil bli sendt: *"Kirkens e-post er ikke godkjent ennå..."* hvis godkjenningen fortsatt er under behandling, eller *"Kirkens e-post er satt på pause..."* hvis nylige meldinger har studsa eller blitt rapportert som spam.
:::

### Registrere oppmøte

Velg **Registrer oppmøte** og klikk på **Velg gruppe** for å velge gruppen som oppmøtet skal registreres for. Når handlingen kjøres, markeres personen som til stede for den gruppens gudstjenestetid som pågår -- akkurat som om de hadde sjekket inn. Dette er nyttig sammen med en utløser som legger personer til i arbeidsflyten når de ankommer, slik at de telles uten en egen innsjekking.

- Oppmøte måles i det øyeblikket kortet ble **opprettet**, så en **Vent** tidligere i arbeidsflyten skyver ikke kortet forbi gudstjenesten.
- Bare gudstjenestetider med dag og starttidspunkt telles. Hvis ingen av gruppens gudstjenestetider pågår på det tidspunktet, registreres ingenting, og kortets historikk noterer **Ingen planlagt gudstjeneste pågår -- oppmøte ikke registrert**.
- Når oppmøte registreres, viser kortets historikk **Oppmøte registrert** etterfulgt av gruppens navn. Å kjøre handlingen igjen for samme gudstjeneste teller ikke personen to ganger.

### Varsle en person

Velg **Varsle person**, klikk på **Velg person**, og skriv eventuelt en **Melding**. Når et kort kommer til steget, får den personen en e-post og et B1-varsel med navnet på personen på kortet, navnene på arbeidsflyten og steget, meldingen din og en lenke for å åpne kortet. Bruk det for å gi en ansatt eller ledere i et team en heads-up -- for eksempel *"Varsle pastoren når noen når steget Medlemsintervju."* Kortets historikk registrerer **Varslet** etterfulgt av personens navn.

### Sende en tekstmelding {#sending-a-text}

Velg **Send tekstmelding** og skriv inn **Tekstmelding** (opptil 1 600 tegn). Hvis kirken din har lagret [tekstmaler](../settings/email-templates.md), vises en liste **Start fra en mal** over boksen. Når du velger en, kopieres malens tekst inn i meldingen, og du kan fortsatt redigere den. Steget beholder sin egen kopi, så senere endringer i malen endrer ikke steget. Når et kort kommer til steget, mottar personen teksten på sin mobiltelefon. For å personalisere meldingen klikker du på en brikke under meldingsboksen -- **Fornavn**, **Etternavn**, **Visningsnavn**, **Kirkens navn** eller **Givernummer** -- for å sette inn `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` eller `{{donorNumber}}` ved markøren. Hver av dem fylles ut med personens opplysninger når teksten sendes. **Givernummer** er nummeret på personens post, og er tomt hvis de ikke har et. Brikkene **Beløp**, **Gavedato**, **Fond** og **Kvittering** setter inn gavefeltene, som bare fylles ut når en utløser **Donasjon · Opprettet** startet arbeidsflyten. For eksempel: `Takk {{firstName}} for gaven din på {{amount}} til {{fund}}!`

- Hvis personen ikke har et mobilnummer registrert, sendes ingen tekst, og kortets historikk registrerer **Tekst hoppet over: ingen mobil**.
- Hvis personen har reservert seg, sendes ingen tekst, og kortets historikk registrerer **Tekst hoppet over: reservert**.
- Når teksten sendes, registrerer kortets historikk **Tekst sendt**. Hvis sendingen mislykkes -- for eksempel fordi ingen tekstmeldingsleverandør er koblet til, eller kirken din er tom for tekstmeldingskreditt -- loggføres feilen i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

:::warning
Tekstmeldinger sendes via kirkens egen [tekstmeldingsleverandør](../settings/church-settings.md#texting). Hvis ingen leverandør er koblet til, advarer handlingsredigeringen *"Ingen tekstmeldingsleverandør er satt opp"*, og tekstmeldinger vil ikke bli sendt. Med WhatsApp er teksten begrenset til omtrent 900 tegn og sendes i en mal som Meta har godkjent. Se [WhatsApp-tekstmeldinger](../settings/whatsapp.md#sending-messages).
:::

### Sende til familieoverhodet {#head-of-household-fallback}

Barn og andre familiemedlemmer har ofte ingen e-postadresse eller mobil selv, så en bursdags- eller jubileumshilsen ville aldri nå dem. **Send e-post** og **Send tekstmelding** har hver en avkrysningsboks, **Hvis personen ikke har e-post eller mobil, send til familieoverhodet**. Den er av som standard.

Når den er på, og personen på kortet **verken** har en e-postadresse **eller** et mobilnummer, går e-posten eller teksten i stedet til personen som er merket **Overhode** i husholdningen. Flettefelt som `{{firstName}}` bruker fortsatt familiemedlemmets eget navn, slik at hilsenen leses som om den er til dem.

- Kortets historikk registrerer **E-post sendt til familieoverhode** eller **Tekst sendt til familieoverhode**, etterfulgt av overhodets navn.
- Hvis personen har en e-post, men ikke et mobilnummer (eller omvendt), endres ingenting: de får det de kan motta, og den andre handlingen hoppes over som vanlig.
- Hvis husholdningen ikke har et overhode, eller overhodet mangler e-post (for e-post) eller mobilnummer (for tekst), registrerer kortets historikk **E-post hoppet over: ingen e-post** eller **Tekst hoppet over: ingen mobil**. Et overhode som har reservert seg mot tekster hoppes over med **Tekst hoppet over: reservert**.
- Overhodets eget kort faller aldri tilbake til noen andre.

Innstillingen gjelder per handling, så du kan slå den på for en bursdagshilsen og la den være av for meldinger som bare er ment for personen selv, for eksempel en takk for gaven.

### Sette et felt {#setting-a-field}

Velg **Sett felt**, velg **Felt**, og skriv inn **Verdi** som skal lagres på kortets person.

- **Innebygde felt** vises først, under sine lagrede navn: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` og `zip`. Det du skriver i **Verdi** lagres slik det er, så bruk den stavemåten B1 bruker (for eksempel *Member* eller *Regular Attendee*).
- **Egendefinerte felt** kommer etter de innebygde og listes etter navn. Når kirken din har egendefinerte felt, deles listen under overskriftene **Personfelt** og **Egendefinerte felt**. Verdifeltet samsvarer med feltets type: en liste over alternativene for Flervalg, **Ja** eller **Nei** for Ja/Nei, en datovelger for Dato, en tallboks for Heltall og Desimaltall, og en tekstboks for Tekst.

Å bytte til eller fra et egendefinert felt tømmer verdien, fordi verdien til et egendefinert felt bare passer til sin egen type. Når handlingen kjøres, registrerer kortets historikk **Satt** etterfulgt av feltet: et egendefinert felts navn, eller et innebygd felts lagrede navn.

Hvis et egendefinert felt slettes mens en handling fortsatt bruker det, viser steg-redigeringen *Dette egendefinerte feltet finnes ikke lenger, så ingenting blir satt. Velg et annet felt.* Inntil du velger et annet felt, mislykkes handlingen hver gang den kjøres. Feilen loggføres i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

### Kalle en webhook {#calling-a-webhook}

Velg **Kall webhook** og lim inn adressen til det andre systemet i **Webhook-URL (https)**. Når et kort kommer til steget, sender B1 én HTTP-`POST` til adressen med en `Content-Type: application/json`-header og denne JSON-teksten:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` og `stepId` identifiserer kortet og steget det er på. `personId` og `personName` er id-en og navnet til personen kortet handler om. (På det sjeldne kortet som handler om noe annet, for eksempel gruppen i en utløser **Gruppe · Opprettet**, inneholder de id-en og navnet til den posten.) Disse fem feltene er alt B1 sender.

:::warning
Denne forespørselen er **ikke signert**. Den har ingen signaturheader og ingen delt hemmelighet, så det mottakende systemet kan ikke bevise at kallet kom fra B1. Hvis du trenger en signert levering som forsøkes på nytt når den feiler, oppretter du en webhook under **Innstillinger → Utvikler → Webhooks** i stedet. Se [Utviklerinnstillinger](../integrations/developer-settings.md#webhooks). Disse webhookene utløses når poster endres i B1 (en person legges til, et skjema sendes inn og så videre), ikke når et kort kommer inn i et steg.
:::

- Adressen må starte med `https` og kunne nås fra det offentlige internett. B1 vil ikke kalle `localhost`, vertsnavn som slutter på `.local` eller `.internal`, eller noen adresse som løses til en privat, loopback-, link-local- eller cloud-metadata-IP. En adresse som ikke klarer denne sjekken hoppes over: ingenting sendes, og ingenting legges til i kortets historikk.
- B1 sender forespørselen én gang og venter opptil 10 sekunder på at den fullføres. Den følger ikke omdirigeringer, og den forsøker ikke på nytt.
- Når forespørselen er fullført, registrerer kortets historikk **Webhook sendt**, uansett hvilken statuskode det andre systemet svarte med. Hvis forespørselen ikke kan fullføres (for eksempel fordi tilkoblingen feiler eller tidsavbrudd oppstår), loggføres feilen i kortets historikk, og de gjenværende handlingene på steget kjøres likevel.

### Vente noen dager (dripp-sekvenser)

Handlingen **Vent** holder et kort i det antall dager du setter. Mens det venter, vises kortet som **Utsatt**. B1 sjekker for ferdige ventetider hvert 30. minutt, så et kort tas opp igjen innen omtrent en halv time etter at ventetiden er over. Når ventetiden er over:

1. Alle **gjenværende handlinger på samme steg** kjøres -- slik at du kan bygge en dripp-sekvens som **Send e-post → Vent 3 dager → Send en påminnelses-e-post**.
2. Deretter, hvis steget har en automatisk rute, flytter kortet videre; ellers blir det liggende på steget for at en person skal ta det.

:::tip
En **Vent** helt i starten av et steg er en enkel måte å "holde" et kort før det vises for en frivillig -- for eksempel *Vent 7 dager, og så tar en veileder kontakt*.
:::

## Legge til personer som kort

Det finnes flere måter å sette personer på en tavle:

- **Fra tavlen** -- Klikk på **Legg til kort** nederst i en stegkolonne og velg en person. Personsøket starter mens du skriver. Hvis ingen samsvarer, og du har rett til å redigere personer, viser søket **Fant ingen poster** med en lenke **Legg til ny person**, slik at du kan opprette personen og legge til kortet deres i ett steg. Du kan også velge en gruppe, og hvert medlem av gruppen legges til som et kort.
- **Fra en persons post** -- Bruk **Legg til i arbeidsflyt** på en persons side for å plassere dem på en arbeidsflyt.
- **Fra personsøk** -- Velg flere personer og bruk den samlede handlingen **Legg til i arbeidsflyt** for å legge dem alle til samtidig.
- **Automatisk med en utløser** -- Legg til personer når noe skjer, for eksempel en innsending av et skjema eller en første gave (se [Utløsere](#triggers) nedenfor).

Å legge til noen manuelt, eller med en handling **Legg til i arbeidsflyt** i et steg, gir dem aldri et annet åpent kort på samme arbeidsflyt. Hvis de allerede har et åpent kort, hoppes de over (ved en samlet tillegging får bare personene uten kort nye kort). Når kortet deres er lukket, kan du legge dem til igjen. Utløsere følger i stedet sin egen innstilling **Bare én gang per person**.

## Arbeide med tavlen {#working-the-board}

Åpne en arbeidsflyt for å se tavlen. Hvert kort viser personens navn, hvem det er tilordnet, og en forfalls- eller statusbrikke (**Forfalt** eller **Utsatt**). En stegkolonne viser også små merker for eventuelle automatiske handlinger den kjører, og merknader for ruting, slik at du raskt ser hvordan kortene flyter. Innenfor hver kolonne står kortet som kom inn på steget sist øverst.

Når tavlen har kort, endrer to menyer over den hva du ser:

- Sorteringsmenyen -- **Nyeste først** (standard), **Eldste først**, **Fornavn** eller **Etternavn**. Sorteringen gjelder innenfor hver kolonne.
- Filteret for ansvarlig -- **Alle kort** (standard), **Mine kort** (kort tilordnet deg), **Ikke tilordnet**, eller én person eller gruppe som har kort på denne tavlen. Å endre dette filteret fjerner eventuelle kort du hadde valgt.

- **Flytt et kort** -- Dra et kort fra en kolonne til den neste etter hvert som personen går videre.
- **Åpne et kort** -- Dobbeltklikk på et kort (eller klikk på det) for å åpne detaljskuffen, der du kan endre steg, tilordne på nytt, legge til notater og se gjennom det som allerede har skjedd.

Hvis kortets steg har [instruksjoner](#building-the-board-with-steps), vises de i en skravert boks øverst i skuffen, slik at den som har kortet ser hva de skal gjøre på dette steget. Et kort som en [utløser](#triggers) la til, viser også **Lagt til av utløser:** etterfulgt av utløserens navn.

Fra kortskuffen kan du:

- **Tilordne** kortet til en annen person eller gruppe. Når den nye ansvarlige er en person, får de et varsel og en [e-post](#assignment-emails), med mindre du tilordner kortet til deg selv.
- **Utsett** kortet i 1 dag, 3 dager eller 1 uke for å midlertidig skjule forfallsdatoen, eller velg **Velg en dato…** og velg en dag i vinduet **Utsett til** (i morgen eller senere), og klikk deretter på **Utsett**. Kortet våkner ved starten av den dagen.
- **Send tilbake** til forrige steg eller **Hopp over** til neste steg.
- **Lås tilordning** -- behold samme eier på kortet selv når det flytter mellom steg. Som standard tilordnes kortet på nytt til det nye stegets standard ansvarlige når det flyttes til et nytt steg; låsing beholder den nåværende personen ansvarlig gjennom hele prosessen.
- **Fullfør** kortet for å avslutte det, eller velg en **Utfallsknapp** hvis steget har utfall konfigurert (se [Ruting](#routing-cards-with-outcomes-and-conditions)).
- **Fjern kort** -- ta et kort av tavlen uten å fullføre det, for eksempel når noen er lagt til ved en feil. Etter at du har bekreftet, lukkes kortet og fjernes fra alles liste. Ingen utfall, ruter eller stegs handlinger kjøres, og historikken beholdes med en oppføring **Fjernet**. For et [kort for bekreftelse av tjenesteoppdrag](#serving-assignment-confirmations) lukkes forespørselen på samme måte når kortet fjernes.
- **Legg til notater** og se kortets **Aktivitet** -- en logg over automatiske handlinger som har kjørt (e-poster sendt, ventetider og så videre), hver med dato og klokkeslett for når den skjedde.

For et kort om en person viser skuffen også personens mobil og e-post som lenker du kan trykke på for å ringe eller sende e-post, pluss en lenke **Vis profil** hvis du har tillatelse til å se personer. Personen kortet er tilordnet ser telefonnummeret og e-posten selv uten tilgang til Personer. Hvis du kan redigere gruppemedlemmer, åpner et klikk på e-postadressen vinduet **E-post**, der du kan laste inn en lagret mal og sende fra B1 (se [Sende e-post til en person](../people/adding-people.md#emailing-a-person)); ellers åpnes din egen e-postapp.

Notater lagres sammen med kortet. Alle som kan åpne kortet -- inkludert personen eller gruppen det er tilordnet -- kan lese notatene og legge til sine egne. Personer som ikke kan åpne kortet, kan ikke se notatene. Når noen legger til et notat, varsles personen kortet er tilordnet til (eller alle i den tildelte gruppen), sammen med alle som allerede har skrevet et notat på kortet. Personen som skrev notatet, varsles ikke.

### E-post ved tilordning {#assignment-emails}

Når et kort tilordnes en person, sender B1 dem en e-post med en gang. E-posten viser hvem kortet gjelder, arbeidsflyten og steget, opprettet- og forfallsdatoene, og hvem det er tilordnet. Knappen **Åpne kort** åpner kortet i B1-mobilnettappen. Se [Mine oppgaver](../../b1-church/getting-started/my-tasks.md).

Personer som har slått av e-post for **Oppgaver og oppfølging** i sine [Varslingsinnstillinger](../../b1-church/getting-started/notification-preferences.md), får ikke denne e-posten. Kort som er tilordnet en gruppe, sender ingen e-post.

### Samlede handlinger

Kryss av i flere kort for å handle på dem samlet. For å velge alle kortene på et steg på én gang, kryss av i boksen **Velg alle** i kolonneoverskriften for steget; kryss av igjen for å fjerne markeringen. En verktøylinje vises som lar deg **Fullfør**, **Utsett** (inkludert **Velg en dato…**), **Tilordne** (tilordne på nytt) eller **Flytt til…** et annet steg for alle valgte kort samtidig.

## Ruting av kort med utfall og betingelser {#routing-cards-with-outcomes-and-conditions}

Ruting styrer hvor et kort går når det forlater et steg. Åpne et steg-redigeringsverktøy for å konfigurere to typer ruting.

### Utfallsknapper

Utfall er knapper som vises i kortskuffen når du fullfører et kort på det steget. I stedet for én enkelt knapp **Fullfør** kan du tilby valg som "Ble med i en gruppe" eller "Ikke interessert". Hvert utfall kan:

- Sende kortet til **et annet steg** i denne arbeidsflyten,
- **Overføre kortet** til en helt annen arbeidsflyt, eller
- **Lukke** kortet.

Dette lar én beslutning dele personen inn i ulike veier.

### Automatisk ruting (betinget) {#automatic-routing-conditional}

Automatiske ruter flytter et kort videre **i det øyeblikket det kommer inn på et steg** (og etter at de automatiske handlingene er ferdige), uten at noen klikker, hvis personen oppfyller et sett med betingelser. Legg til en rute, velg målsteget, og definer én eller flere **betingelser** (for eksempel en persons campus, alder eller medlemsstatus). Tekstfelt kan matches eksakt eller med **inneholder**, **starter med** eller **slutter med**. En rute uten betingelser gjelder for alle.

Datobetingelser (Dagens dato, Fødselsdato eller Bryllupsdag) kan sammenligne hele datoen eller bare en del av den -- ukedagen, **Dag i måneden**, **Måned** eller antall år som har gått. For en persons Fødselsdato eller Bryllupsdag tilbyr **Dag i måneden** et relativt valg **I dag**, slik at en betingelse som *Fødselsdato · Dag i måneden = I dag* matcher personer hvis bursdag faller på dagens dag i måneden. **Måned** tilbyr **Forrige måned**, **Denne måneden** og **Neste måned**. Relative verdier som disse beregnes ut fra kirkens tidssone, slik at de stemmer med kirkens kalenderdag og ikke serverens.

Gruppen **Giving** med betingelser har **Tidligere fast giver**, som finner personer som pleide å gi jevnlig og deretter sluttet. Sett tre tall: *Ga minst* **3** *av de siste* **12** *ukene, deretter ingenting de siste* **3** *ukene* (dette er standardverdiene). Ukene telles bakover fra i dag i kirkens tidssone, og en refundert gave teller ikke. Den er mest nyttig på en [tidsplanutløser](#schedule-triggers) -- for eksempel en ukentlig regel som legger tidligere givere til en oppfølgingstavle for pastoral omsorg. Betingelsen ser bare på gavedatoer, aldri på beløp, og kort og varsler viser aldri beløp. Fordi den avslører hvem som har sluttet å gi, ser bare personer som kan se donasjoner dette valget, og kan legge det til, endre det eller fjerne det.

Hvis en rutes betingelser av en eller annen grunn ikke kan sjekkes, behandles ruten som ikke matchende. Kortet blir liggende på steget (eller følger en annen rute som matcher) i stedet for å sitte fast.

:::info
På tavlen viser hver stegkolonne små merknader som beskriver rutingen -- for eksempel en utfallsetikett eller "hvis det samsvarer" etterfulgt av en pil til målsteget eller arbeidsflyten.
:::

## Helautomatiserte steg {#fully-automated-steps}

Du kan la et steg kjøre helt av seg selv, uten at noen arbeider med det. Gi steget sine **automatiske handlinger** og legg til en **automatisk rute** (uten betingelser) som peker til neste steg. Når et kort kommer inn, kjøres handlingene, og deretter flytter ruten kortet med én gang -- kortet går rett gjennom.

:::tip
Kombiner dette med **Vent**: *Send velkomst-e-post → Vent 3 dager → flytt automatisk til steget "Personlig samtale". E-posten og tidspunktet håndteres for deg, og en frivillig ser kortet først når det er på tide med den menneskelige kontakten.*
:::

## Utløsere {#triggers}

Utløsere legger personer automatisk til i en arbeidsflyt når noe skjer, slik at du aldri må legge til kort for hånd. På en arbeidsflyt-tavle klikker du på fanen **Utløsere**, og deretter **Legg til utløser**. Gi utløseren et **Navn** (det vises på hvert kort den lager som **Lagt til av utløser:**), og velg deretter en av to typer med bryteren øverst -- **Når noe skjer** eller **Etter tidsplan**. Typen kan ikke endres når utløseren er lagret. Å legge til, redigere, pause og slette utløsere krever tillatelsen til å administrere arbeidsflyter (se [Hvem kan gjøre hva](#who-can-do-what)).

### Hendelsesutløsere

Utløses så snart en post endres i B1. Under **Når dette skjer** velger du hendelsen:

| Hendelse | Kortet handler om | Felt du kan matche på |
|---|---|---|
| **Person · Opprettet** / **Person · Oppdatert** | personen | **Medlemsstatus**, **Kjønn**, **Sivilstand** |
| **Donasjon · Opprettet** | giveren | **Beløp**, **Metode**, **Førstegangsgiver** (Ja/Nei), **Giverens medlemsstatus**, **Fond** |
| **Fast gave · Opprettet** | giveren | **Beløp**, **Fond**, **Frekvens** (**Ukentlig**, **Annenhver uke**, **Månedlig**, **Kvartalsvis**, **Årlig**) |
| **Gruppe · Medlem ble med** / **Gruppe · Medlem forlot** / **Gruppe · Påmeldingsforespørsel** | medlemmet | **Gruppe**, **Gruppenavn** |
| **Gruppe · Opprettet** | gruppen | **Gruppenavn**, **Kategori** |
| **Skjema · Sendt inn** | personen skjemaet handler om, ellers den innloggede personen som sendte det inn. En innsending knyttet til ingen får et kort oppkalt etter innsenderen eller skjemaet | **Skjema**, **Innsenders medlemsstatus** |
| **Innsjekking · Registrert** | personen som sjekket inn | **Gruppe**, **Medlemsstatus** |
| **Arrangement · Påmelding opprettet** / **Arrangement · Påmelding avlyst** | den påmeldte | **Arrangement**, **Påmeldtes medlemsstatus** |
| **Liste · Medlem lagt til** / **Liste · Medlem fjernet** | personen | **Liste**, **Listenavn** |

Noen eksempler: legg til alle hvis status blir *Besøkende* eller *Gjest* (statusen som gis til personer som melder seg selv på) med **Person · Oppdatert**; legg til en førstegangs- eller stor gave til en takke-arbeidsflyt med **Donasjon · Opprettet**; takk en giver som forplikter seg til fast giving med **Fast gave · Opprettet** (den utløses én gang, når den faste gaven settes opp første gang, ikke når den senere endres); eller gjør et skjema "Jeg er ny" til oppfølging med **Skjema · Sendt inn**.

En **Donation · Created**-utløser starter for en gave som har en giver og en fullført betaling:

- En **Anonymous**-gave starter ingenting. Hvis du senere redigerer den og velger giveren, starter utløseren da.
- En gave på nett som fortsatt er ventende (en bankbetaling som venter på å bli avregnet) eller er avvist, starter ingenting. Den starter utløseren når betalingen fullføres, også for en avvist gave som senere blir forsøkt på nytt med hell.
- For en gave fordelt på flere fond treffer **Fund** *is* (eller *is one of*) når et fond på gaven stemmer, **Fund** *is not* (eller *is not one of*) treffer bare når ingen av fondene gjør det, og **Amount** sammenligner gavens totalbeløp, ikke ett fonds andel.

Under **Bare hvis** legger du til betingelser slik at bare samsvarende poster starter et kort. Hver betingelsesrad består av et **Felt**, en **Operator** og en **Verdi**: tekstfelt tilbyr *er*, *er ikke*, *inneholder*, *er en av*, og *er ikke en av*; tall tilbyr *er*, *er ikke*, *større enn*, *mindre enn*, *minst*, og *høyst*; og valgfelt som Fond, Gruppe eller Medlemsstatus tilbyr *er*, *er ikke*, *er en av* og *er ikke en av* med en rullegardin over kirkens verdier. Velg **Samsvar med ALLE betingelser** eller **Samsvar med NOEN betingelse** for å avgjøre hvordan flere rader kombineres. Uten rader viser utløseren *"Kjøres for hver samsvarende hendelse."*

Å legge til en **Donation**- eller **Recurring gift**-utløser, eller peke en av dem mot en annen arbeidsflyt, krever også tillatelse til å se gaver, fordi hvert kort viser hvem som ga.

### Tidsplanutløsere {#schedule-triggers}

Kjøres jevnlig -- velg **Daglig**, **Ukentlig**, **Månedlig** eller **Årlig** under **Gjentas** -- mot et sett med betingelser. Bruk dem for tidsbasert oppfølging, for eksempel *alle som har bursdag i dag* (Fødselsdato · Dag i måneden = **I dag**, med måneden matchet til **Denne måneden**) eller en *månedlig* innsjekking. Selv uten **Bare én gang per person** vil en tidsplanutløser ikke legge til samme person igjen innenfor én gjentagelsesperiode (en dag, uke, måned eller år, avhengig av hvor ofte den kjører).

Tidsplanbetingelser bruker samme betingelseseditor som [automatisk ruting](#automatic-routing-conditional), inkludert dato-, giving- og personattributtbetingelser. Lagre utløseren først; området **Betingelser** tilbyr deretter **Legg til betingelse**, og hver lagret betingelse vises som en brikke du kan fjerne. En tidsplanutløser uten betingelser matcher ingen, så legg alltid til minst én.

Tidsplanutløsere kjøres tidlig hver dag i kirkens [tidssone](../settings/church-settings.md#time-zone), innen omtrent to timer etter midnatt. En daglig bursdagsregel legger dermed til personer på bursdagen i din lokale kalender, ikke dagen før.

### Innstillinger for alle utløsere

- **Startsteget** det nye kortet havner på (standard er **Første steg**).
- **Bare én gang per person** -- slik at samme person ikke legges til i arbeidsflyten to ganger av utløseren. Når dette er på, hoppes alle som allerede har et kort på arbeidsflyten over. Standard er på for alle nye utløsere unntatt **Donation · Created**, der den er av, slik at en giver takkes for hver gave; slå den på der for en engangsarbeidsflyt, for eksempel en velkomst for første gave.
  - **Legg til igjen etter at kortet er lukket** -- vises når **Bare én gang per person** er på. Kryss av for å la utløseren legge til noen igjen når deres tidligere kort på arbeidsflyten er lukket. En person har fortsatt aldri to åpne kort på arbeidsflyten samtidig. Bruk dette for ting som kan skje mer enn én gang, som en gjest som kommer tilbake, eller en årlig prosess.
- **Aktiv** -- slå utløseren av eller på uten å slette den.

:::tip
Kombiner en utløser **Skjema · Sendt inn** med malen **Oppfølging av nye besøkende** for å gjøre skjemaet "Connect Card" eller "Jeg er ny" om til en automatisk oppfølgingsprosess.
:::

### Administrere utløsere

Fanen **Utløsere** lister opp hver utløser med hendelsen (eller **Etter tidsplan · Ukentlig** og så videre) og en oppsummering av betingelsene, for eksempel *Samsvar med ALLE betingelser (2)*. Klikk på en utløser for å redigere den. Ikonene på hver rad lar deg:

- **Kjør nå** -- bruk utløseren på personene som allerede samsvarer, i stedet for å vente på neste hendelse. For en tidsplanutløser kjører dette regelen med en gang. For **Person · Opprettet** eller **Person · Oppdatert** sjekker den alle i katalogen din mot betingelsene. For **Gruppe · Medlem ble med** eller **Liste · Medlem lagt til** legger den til de nåværende medlemmene av gruppen eller listen som er navngitt i en betingelse **Gruppe** eller **Liste** (utløseren må ha en slik). Andre hendelsestyper kan ikke kjøres på forespørsel. Når den er ferdig, viser en melding *"Brukt på 12 personer; 3 hoppet over (allerede i arbeidsflyt)."* **Bare én gang per person** og regelen for gjentagelsesperiode gjelder fortsatt.
- **Sett automatisering på pause** -- stopp utløseren uten å slette den. Å sette på pause setter også eventuelle kjøringer som venter, på vent, og raden viser et merke **Pauset**. **Gjenoppta automatisering** slår den på igjen og lar de ventende kjøringene fortsette.
- Søppelbøtte-ikonet sletter utløseren. Kort den allerede har laget forblir på tavlen, merket *(slettet utløser)*.

### Utførelseshistorikk

Under utløserlisten registrerer **Utførelseshistorikk** hver gang en utløser ble utløst, med **Når**, hvilken **Utløser**, **Personen** den handlet om, en **Status**, og hvor mange **Forsøk** det tok. Klikk på **Oppdater** for å oppdatere listen. Statusene er:

- **Vellykket** -- kortet ble opprettet.
- **Venter** -- det første forsøket mislyktes og B1 prøver igjen; nye forsøk følger omtrent 5 minutter, 30 minutter, 2 timer, 12 timer og 24 timer senere.
- **Mislyktes** -- seks forsøk mislyktes. Hold musepekeren over statusen for å se den siste feilen, og klikk deretter på **Prøv igjen** når årsaken er rettet.
- **Pauset** -- kjøringen er på vent fordi utløseren ble satt på pause (eller du satte denne kjøringen på pause). Bruk **Gjenoppta** for å la den fortsette, **Prøv igjen** for å forsøke med en gang, eller **Pause** på en ventende kjøring for å holde den tilbake.

En kjøring som prøves igjen oppretter aldri et nytt kort for samme person: hvis kortet allerede finnes, markeres kjøringen som vellykket, og ingenting legges til.

## Bekreftelser av tjenesteoppdrag {#serving-assignment-confirmations}

En spesiell type arbeidsflyt kan følge opp [forespørsler om tjeneste](./plans.md#assigning-team-members) til hver frivillig aksepterer eller avslår. I stedet for personer representerer hvert kort på denne tavlen **ett oppdrag** -- én person i én stilling på én plan. To roller eller to gudstjenester for samme person får egne kort. Dette er valgfritt: ingenting endres for en plan før du velger en bekreftelsesarbeidsflyt i innstillingene.

### Sette opp en

1. På siden Arbeidsflyter klikker du på **Legg til arbeidsflyt** og velger malen **Bekreftelse av tjenesteoppdrag**. (Eller start en **Tom arbeidsflyt** og sett **Formål med arbeidsflyten** til **Bekreftelse av tjenesteoppdrag**.) Å opprette fra malen krever tillatelse til å sende tekstmeldinger, siden den inneholder et tekststeg.
2. Gå gjennom stegene. Malen starter med:
   - **Be om og vent på svar** -- sender forespørselen om tjeneste med e-post og tekstmelding, venter 2 dager, sender en påminnelses-e-post, venter 1 dag til, og flytter deretter kortet videre automatisk.
   - **Ring frivillig om ubesvart forespørsel** -- et steg der en person ringer den frivillige, med frist om 1 dag. Sett en **Standard ansvarlig** på dette steget. Hvis det ikke har en, går kortet til tjenestens leder, eller til tjenestens team hvis det ikke finnes en leder.
3. Rediger ventetidene, meldingene og stegene slik at de passer kirken din.
4. Åpne en [plans innstillinger](./plans.md#plan-settings) og velg denne arbeidsflyten under **Bekreftelsesarbeidsflyt**.

Disse arbeidsflytene bruker handlingen **Send forespørsel om tjeneste** i stedet for **Send e-post** og **Send tekstmelding**. Velg **E-post** eller **Tekstmelding** og skriv eventuelt en **Forespørselsmelding**. Forespørselen inneholder alltid rollen, planen, tjenestedatoen og en lenke for å svare; du kan bruke `{{planName}}`, `{{positionName}}` og `{{serviceDate}}` i meldingen din. La meldingen stå tom for å bruke standardforespørselen. Frivilliges varslingsinnstillinger, samtykke til tekst, tekstmeldingsleverandøren din og kirkens e-postgodkjenning gjelder alle, og ethvert forsøk som hoppes over eller blokkeres, registreres på kortet. **Send e-post**, **Send tekstmelding** og **Legg til i arbeidsflyt** er ikke tilgjengelige på disse tavlene.

Fanen **Utløsere** på en bekreftelsesarbeidsflyt forklarer hvordan kort startes i stedet for å tilby utløsere, og disse arbeidsflytene vises ikke i listene for **Legg til i arbeidsflyt** for personer.

### Hvordan kort startes og lukkes

- Kort starter når du **varsler** frivillige på en publisert plan (se [Varsle frivillige](./plan-validation.md#notifying-volunteers)). Hvert nytt, ubesvart oppdrag får ett kort. Å lagre, publisere, kopiere eller automatisk fylle ut en plan kontakter ingen av seg selv, og foreløpige planer sender ingenting.
- Frivillige får fortsatt det vanlige varselet i appen. E-post- og tekstoppfølging kommer fra arbeidsflyten.
- Når frivilligen er et barn, får foreldrene også forespørselen, og kortets historikk viser hver melding som er sendt til en forelder. Se [Når en frivillig er et barn](./plans.md#child-volunteers).
- Når den frivillige **aksepterer eller avslår**, lukkes kortet deres automatisk, sammen med eventuelle oppfølgingsoppgaver knyttet til det.
- Kortskuffen viser stillingen, tjenestedatoen og en lenke til planen. I stedet for **Fullfør** står knappen **Registrer oppfølging utført**. Når du klikker på den, registreres det at noen har fulgt opp, men kortet forblir åpent og tilordnet (vist som **Venter på svar**) til den frivillige svarer, eller svarfristen passerer.
- Svarfristen er slutten av den siste gudstjenestetiden som stillingens team tjenestegjør i. Hvis planen ikke har passende tider, er det slutten av tjenestedagen. Hvis ingen har svart innen da, lukkes kortet med **Svarfristen passert**, og en oppgave **Gjennomgå ubesvart forespørsel om tjeneste** sendes til kortets nåværende eier eller tjenestelederen, slik at noen kan bestemme hvordan plassen skal dekkes. Oppdraget forblir **Ubekreftet**.
- Å fjerne oppdraget, endre personen, stillingen eller planens dato, sette planen tilbake til foreløpig, eller bytte planen til en annen bekreftelsesarbeidsflyt lukker kortet. Et lukket kort gjenåpnes aldri av en ny **Varsle**; legg til et nytt oppdrag for å sende en ny forespørsel.

:::info
For forespørsler sendt gjennom en bekreftelsesarbeidsflyt går [påminnelser til frivillige](./plans.md#volunteer-reminders) bare til frivillige som har **akseptert**, slik at personer som venter på å svare ikke får påminnelser i tillegg til arbeidsflytens oppfølginger.
:::

## Mine kort

Frivillige og ansatte trenger ikke å lete gjennom alle tavlene for å finne arbeidet sitt. Listen **Mine kort** på siden **Mitt arbeid** viser hvert kort som er tilordnet den nåværende brukeren, på tvers av alle arbeidsflyter. For å komme dit klikker du på **Mine kort** øverst på siden Arbeidsflyter, eller åpner **Tjeneste > Mitt arbeid** i Hurtigmenyen. Ved å klikke på et kort åpnes detaljpanelet rett på siden Mitt arbeid, der du kan arbeide med kortet eller fjerne det uten å forlate siden. Hvis du kan se arbeidsflyter, har panelet også en lenke **Åpne arbeidsflyttavle** til tavlen kortet tilhører.

## Rapporter

Åpne en arbeidsflyt og klikk på **Rapporter** for å se analyser for den arbeidsflyten:

- **Forfalt** -- antall kort som har passert forfallsdatoen.
- **Kort per steg** -- hvor mange kort som for øyeblikket ligger på hvert steg, vist som et søylediagram.
- **Fullført (30 dager)** -- gjennomstrømning de siste 30 dagene, vist som et linjediagram.

Bruk disse for å finne flaskehalser -- for eksempel et steg der kort hoper seg opp og aldri går videre.

## Hvem kan gjøre hva {#who-can-do-what}

Tilgang til arbeidsflyter kommer fra delen **Oppgaver** i en rolles tillatelser (se [Roller og tillatelser](../settings/roles-permissions.md)), i tre nivåer:

| Du vil... | Krever |
|---|---|
| Arbeide med kortene som er tilordnet deg (eller dine grupper) fra **Mitt arbeid**, legge til notater, fullføre dem | Ingenting ekstra -- alle innloggede ansatte har **Mitt arbeid** |
| Åpne listen **Arbeidsflyter**, åpne tavler, lese kort, se utløsere og rapporter | **Se**-tillatelse for oppgaver og arbeidsflyter |
| Dra og redigere alle kort, legge til kort, bruke samlede handlinger, gi nytt navn til eller slette oppgaver | **Rediger**-tillatelse for oppgaver og arbeidsflyter (kort og oppgaver) |
| Legge til, redigere, duplisere eller slette arbeidsflyter og steg, konfigurere handlinger og ruting, administrere utløsere, kjøre eller pause automatisering | **Administrer**-tillatelse for oppgaver og arbeidsflyter |

Uten visningsnivået viser siden Arbeidsflyter *"Du har ikke tilgang til denne delen."*, og et kort åpnet fra **Mitt arbeid** har ingen lenke **Åpne arbeidsflyttavle** eller stegliste. Å opprette en arbeidsflyt for **Bekreftelse av tjenesteoppdrag** fra malen krever også tillatelse til å sende tekstmeldinger, fordi malen inneholder et tekststeg.

## Relaterte artikler

- [Oppgaver](./tasks.md) -- de enkelte handlingspunktene som arbeidsflytkort er bygget på
- [Skjema](../forms/index.md) -- bygg skjemaene som kan utløse arbeidsflyter
- [Grupper](../groups/index.md) -- gruppene en handling **Legg til i gruppe** kan plassere personer i
- [Tjenesteplaner](./plans.md) -- velg en bekreftelsesarbeidsflyt for en plans forespørsler om tjeneste
- [Roller og tillatelser](../settings/roles-permissions.md) -- styr hvem som kan se, redigere og administrere arbeidsflyter

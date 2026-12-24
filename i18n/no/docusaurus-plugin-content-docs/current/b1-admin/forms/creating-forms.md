---
title: "Opprette skjemaer"
description: "Lag egendefinerte skjemaer i B1 Admin for arrangementspåmeldinger, undersøkelser og besøkskort, og del dem via lenke, QR-kode eller utskrift."
---

# Opprette skjemaer

<div class="article-intro">

Lag egendefinerte skjemaer for å samle inn informasjon fra menigheten. Du kan lage skjemaer for påmelding til arrangementer, undersøkelser, besøkskort, medlemssøknader og mer. Skjemaer kan kobles til personer i databasen din, eller brukes som frittstående sider med egen offentlig nettadresse.

</div>

## Opplæringsvideo

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Før du begynner</h4>

- For skjemaer av typen **People** (koblet til personposter) trenger du [personer i databasen din](../people/adding-people.md) først.
- For skjemaer som tar imot **betalinger**, må du ha [Stripe konfigurert for nettgivning](../donations/online-giving-setup.md).

</div>

## Opprette et nytt skjema

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **People** og klikk på **Forms**.
2. Klikk på **Add Form**.
3. Skriv inn et **navn** for skjemaet.
4. Velg skjematypen i nedtrekksmenyen **Associate With** (hjelpeteksten lyder «People forms are filled in from a person's record. Choose Stand Alone to get a shareable link.»):
   - **People** -- Knytter innsendinger til [personposter](../people/adding-people.md) i databasen din. Skjemaer av typen People fylles ut fra personens post, så de får ikke en lenke som kan deles.
   - **Stand Alone** -- Lager et uavhengig skjema med en egen offentlig nettadresse, ideelt for eksterne påmeldinger. Kun frittstående skjemaer tilbyr et [overskriftsbilde](#adding-a-header-photo), en [QR-kode](#sharing-a-form-with-a-qr-code), en [koblet gruppe](#linking-a-form-to-a-group) og **Create a person record from submissions**.
5. For et frittstående skjema kan du fylle ut resten av [egenskapene](#configuring-form-properties) nå, eller senere.
6. Klikk på **Save** for å opprette skjemaet.

Det nye skjemaet vises i listen. Klikk på det for å begynne å legge til spørsmål.

## Skrive ut et tomt skjema {#printing-a-blank-form}

Trenger du en papirkopi å dele ut -- for et besøkskort ved velkomstdisken, eller et skjema som noen uten internettilgang kan fylle ut for hånd? Klikk på **Print** ved siden av et skjema på hovedlisten over Forms for å åpne en forhåndsvisning av **Print Form**, og klikk deretter på **Print**. Tomme felt skrives ut med en strek eller avkrysningsboks for hvert spørsmål, slik at folk kan fylle dem ut for hånd: en boks for spørsmål av typen **Text Area**, avkrysningsbokser for **Yes** og **No** på **Yes/No**-spørsmål, en rund markør for hvert valg under **Multiple Choice**, og en firkant for hvert valg under **Checkbox**. Obligatoriske spørsmål merkes med en stjerne, og **Payment**-spørsmål utelates fra papirkopien, siden de kun kan betales på nettet. Øverst på siden vises menighetens logo (**Light Background Logo** fra [Website > Appearance](../website/appearance.md), hvis du har lastet opp en), med menighetens navn under, og deretter skjemaets navn. Det finnes ingen andre utskriftsvalg -- du skriver ut hele skjemaet, eller ingenting.

## Dele et skjema med en QR-kode {#sharing-a-form-with-a-qr-code}

Frittstående skjemaer har en lenke **QR Code** ved siden av seg på hovedlisten over Forms (arkiverte skjemaer har ikke det). Klikk på den for å åpne en QR-kode for skjemaets offentlige nettadresse, med lenken vist under. Klikk på **Download PNG** for å lagre koden som et bilde du kan skrive ut på kirkeblader eller vise på lysbilder. Den som skanner den, åpner skjemaet på telefonen sin.

For å vise et frittstående skjema på et nettsted du er vert for selv utenfor B1, åpner du skjemaet, klikker på **Embed code** og følger [Bygge inn B1 på ditt eget nettsted](../website/embedding.md).

## Legge til spørsmål {#adding-questions}

1. Åpne skjemaet ditt og gå til fanen **Questions**.
2. Klikk på **Add Question**.
3. Velg en **Field Type**:
   - **Heading** -- En seksjonstittel som deler et langt skjema i deler (se [Legge til seksjonsoverskrifter](#adding-section-headings))
   - **Textbox** -- For korte tekstsvar
   - **Whole Number** og **Decimal** -- For tall
   - **Date** -- For datovalg
   - **Yes/No** -- For et ja- eller nei-svar
   - **Email** -- For e-postadresser
   - **Phone Number** -- For telefonnummer
   - **Text Area** -- For lengre svar
   - **Multiple Choice** -- For å velge ett av flere alternativer
   - **Checkbox** -- For å krysse av for et hvilket som helst antall alternativer
   - **Payment** -- For å ta imot betalinger
   - **File Upload** -- For et dokument eller bilde, for eksempel et førerkort (se [Samle inn filer](#collecting-files)). Vises kun når menigheten din har koblet til sin egen lagring.
4. Skriv inn en **Title** og en valgfri **Description** for spørsmålet. Beskrivelsen vises under spørsmålet når folk fyller ut skjemaet, så bruk den til hint som «Include any allergies we should know about.» Beskrivelser kan være opptil 255 tegn og støtter Markdown: `**bold**`, `*italic*`, lister og lenker som `[our policy](https://example.com)`.
5. Fyll ut de ekstra feltene for typen du valgte:
   - For tekst-, tall-, dato-, e-post- og telefonspørsmål kan du velge en valgfri **Placeholder**, som viser eksempeltekst inne i den tomme boksen.
   - For **Multiple Choice** og **Checkbox** legger du til hvert alternativ under **Choices**: skriv inn en **Value** (det som lagres) og **Text** (det folk ser), og klikk deretter på legg-til-knappen. Klikk på fjernikonet for å ta bort et alternativ. Alternativene vises i den rekkefølgen de står i: bruk pilene opp og ned på en rad for å flytte den, eller, når det er to eller flere, klikk på **Sort A–Z** øverst i listen for å sortere dem alfabetisk etter teksten (tall sorteres numerisk, slik at 2 kommer før 10). Den nye rekkefølgen lagres sammen med spørsmålet.
   - For **Payment** velger du **Fund** pengene skal gå til, og **Amount**. Kryss av for **Let the respondent choose the amount** for å gjøre beløpet til et forslag som personen som fyller ut skjemaet kan endre; hvis hen oppgir 0, sendes skjemaet uten betaling.
6. Kryss av for **Require an answer for this question** hvis feltet er obligatorisk. (Betalingsspørsmål har ikke dette valget.)
7. Klikk på **Save**.
8. Gjenta for å legge til flere spørsmål.

Fanen **Questions** lister hvert spørsmål med type og om det er obligatorisk. Klikk på tittelen på et spørsmål for å redigere det, eller klikk på **Delete** i spørsmålets skjema og bekreft for å fjerne det. Bruk pilene **Move up** og **Move down** på en rad for å endre rekkefølgen spørsmålene vises i.

For å legge til et spørsmål som ligner på et du allerede har, klikker du på kopieringsikonet (**Duplicate question**) på raden. Kopien, med samme type, beskrivelse og valg, legges rett under originalen med «(copy)» etter tittelen, og åpnes for redigering, slik at du kan endre det du trenger.

:::warning
Feltypen **Payment** krever at Stripe er konfigurert. Hvis du ikke har satt opp nettgivning ennå, se [Oppsett av nettgivning](../donations/online-giving-setup.md) før du legger til betalingsfelt. Personer som betaler på et skjema uten å logge inn, må krysse av for **I'm not a robot** før kortet godtas.
:::

### Vise et spørsmål bare når det gjelder {#conditional-questions}

Du kan holde et skjema kort ved å vise et spørsmål bare etter at noen har gitt et bestemt svar, for eksempel å spørre «Hva er allergiene?» bare når «Har barnet ditt allergier?» er besvart med **Yes**.

1. Sett først spørsmålet som avgjør. Bare spørsmål tidligere i listen kan brukes som betingelse.
2. Klikk på tittelen til spørsmålet du vil skjule til det trengs (eller legg til et nytt).
3. Under **Condition** velger du det tidligere spørsmålet. Spørsmål av typene **Heading**, **Payment** og **File Upload** kan ikke velges.
4. Under **Answer** velger du svaret som skal få dette spørsmålet til å vises. For **Yes/No**-, **Multiple Choice**- og **Checkbox**-spørsmål kan du velge et bestemt svar, eller la det stå på hvilket som helst svar. For andre typer, for eksempel et tekstfelt, vises spørsmålet når noe er skrevet inn.
5. Klikk **Save**.

Betingelser kan bygge på hverandre: et spørsmål som selv er betinget, kan avgjøre om et senere spørsmål vises. Hvis et spørsmål er skjult, er alle spørsmål som avhenger av det, skjult også.

### Samle inn filer {#collecting-files}

Et spørsmål av typen **File Upload** lar personen som fyller ut skjemaet, legge ved én fil av typen **PDF**, **JPG** eller **PNG** på opptil 10 MB, for eksempel en kopi av et førerkort eller et politiattest for barn i et frivillig-søknad. Det fungerer kun når menigheten din har koblet til sin egen **Google Drive**, **Dropbox** eller **OneDrive** under [Settings > File Storage](../settings/church-settings.md#file-storage), slik at typen **File Upload** vises i listen **Field Type** når lagringen er tilkoblet. Filer lagres privat i den lagringen og deles aldri offentlig. Besøkende som ikke er innlogget, kan også laste opp, etter den samme kontrollen **I'm not a robot** som skjemaet allerede krever. Etter at du klikker **Send**, viser knappen en lasteindikator og teksten **Sender…**, og hvert spørsmål av typen File Upload viser en fremdriftslinje med prosentandelen som er sendt, til filen er lastet opp.

I tabellen over innsendinger og på en innsending vises svaret som et lenke med filens navn. Ansatte som administrerer skjemaet, kan klikke på den for å åpne filen: med Dropbox eller OneDrive åpnes den via en kortvarig lenke; med Google Drive åpnes den i Drive, så logg inn med Google-kontoen som koblet til lagringen (eller en konto som har fått delt mappen **B1 Files**). CSV-eksporten viser filnavnet, og spørsmål av typen **File Upload** utelates fra [utskriftsversjonen av skjemaet](#printing-a-blank-form). Filene blir værende i lagringen din til innsendingen slettes. Hvis menigheten din senere kobler fra lagringen, ser folk meldingen «File uploads are not available for this form right now.» når de sender et skjema med et spørsmål av typen File Upload.

### Legge til seksjonsoverskrifter {#adding-section-headings}

Velg feltypen **Heading** for å dele et langt skjema i seksjoner, for eksempel «Contact Information» eller «Medical Details». Skriv inn overskriftens **Title** og eventuelt en **Description** med instruksjoner for seksjonen. Overskrifter har ingen placeholder og kan ikke være obligatoriske.

På skjemaet vises en overskrift som en seksjonstittel med beskrivelsen under, og på [utskriftsversjonen](#printing-a-blank-form) skrives den ut som en tittel med en strek under. Overskrifter samler ikke inn et svar, så de utelates fra tabellen over innsendinger, oppsummeringen og CSV-eksporten.

## Administrere medlemmer av skjemaet {#managing-form-members}

Frittstående skjemaer har en fane **Form Members** for å gi personer tilgang til akkurat det skjemaet.

1. Åpne skjemaet ditt og gå til fanen **Form Members**.
2. Under **Add Person** søker du etter en person og klikker på legg-til-ikonet ved siden av navnet. Nye medlemmer starter som **View Only**.
3. I kolonnen **Permission** klikker du på rollen du vil ha:
   - **Admin** -- Kan redigere skjemaet og se alle innsendinger.
   - **View Only** -- Kan se innsendinger, men ikke redigere skjemaet.
4. Slå på **Email Notification** for alle som skal få en e-post hver gang skjemaet sendes inn.

Hvis du vil fjerne noen fra skjemaet, klikker du på **Remove** på raden deres og bekrefter. For å se hvordan medlemmer av skjemaet forholder seg til de menighetsdekkende tillatelsene **Form Admin** og **Edit Forms**, og hva hver av dem kan se, les [Tilgang og tillatelser for skjemaer](./form-access.md).

## Koble et skjema til en gruppe {#linking-a-form-to-a-group}

Du kan koble et frittstående skjema til en gruppe -- for eksempel et bønneskjema for en smågruppe, eller et medisinsk samtykkeskjema for en ungdomstur:

1. Åpne skjemaet og klikk på **Edit Form** (eller klikk på **Edit** ved siden av skjemaet på listen over Forms).
2. Under **Linked group** velger du gruppen, eller lar feltet stå på **None**.
3. Klikk på **Save**.

Når et skjema er koblet:

- **Gruppemedlemmer** ser skjemaet i en seksjon **Forms** på gruppens side på B1.church så lenge skjemaet er åpent, med en knapp **Fill out** som åpner det (se [Gruppedetaljer](../../b1-church/groups/group-details.md#linked-forms)).
- **Gruppeledere** ser også lukkede skjemaer, og kan lese alle svarene i hver innsending og skrive dem ut (én innsending eller **Print all**). Ledere kan bare se svarene -- de kan ikke redigere skjemaet, med mindre de også er [medlemmer av skjemaet](#managing-form-members).
- **I B1 Admin** viser gruppens side en seksjon **Linked forms** som lister hvert koblet skjema som **Open** eller **Closed**. Den vises for gruppens ledere og for personer som kan administrere skjemaer. Se [Gruppemedlemmer](../groups/group-members.md#linked-forms).

Et skjema er stengt når det er utenfor tidsrammen for tilgjengelighet. Arkiverte skjemaer vises ikke på gruppesiden.

### Legge til innsendere i en gruppe automatisk {#automatically-adding-submitters-to-a-group}

Å koble et skjema til en gruppe legger ikke til noen i gruppen av seg selv. For å legge alle som sender inn skjemaet til gruppens medlemsliste, krysser du også av for **Create a person record from submissions** i skjemaets innstillinger og klikker på **Save**.

Hver gang noen sender inn skjemaet, legges den personen som ble funnet eller opprettet, til i gruppen (eksisterende gruppemedlemmer hoppes over). Dette er nyttig for ting som et påmeldingsskjema til leir som automatisk skal bygge opp leirens gruppe med deltakere.

### Sende en oppfølgings-e-post {#sending-a-follow-up-email}

Når **Create a person record from submissions** er avkrysset, kan du også sende en e-post til hver person som sender inn skjemaet. Fyll inn **Follow-up Email Subject** og **Follow-up Email Body** i skjemaets innstillinger. Du kan bruke symbolene `{firstName}` og `{churchName}` i begge. E-posten sendes kun når begge feltene er fylt ut.

Legg til symbolet `{answers}` i teksten for å inkludere en kopi av det personen sendte inn: en tabell med hvert spørsmål og svaret. Ja/nei-spørsmål viser **Yes** eller **No**, svar på flervalg og avkrysning viser valgteksten folk så, og overskrifter og ubesvarte spørsmål utelates. `{answers}` fungerer kun i teksten; i emnefeltet utelates det.

:::info
Oppfølgings-e-poster sendes først når menigheten din er godkjent for å sende gruppe-e-post, og de teller mot menighetens daglige grense for e-post. Se [Slå på gruppe-e-post for menigheten din](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplisere et skjema {#duplicating-a-form}

For å bruke et skjema som utgangspunkt for et nytt, klikker du på **Duplicate** ved siden av skjemaet på listen over Forms og bekrefter. Meldingen **Form duplicated** vises, og B1 lager en nøyaktig kopi av skjemaet -- inkludert alle spørsmål -- som du deretter kan gi nytt navn og redigere uavhengig.

:::tip
Duplisering er nyttig for gjentakende arrangementer der påmeldingsspørsmålene er de samme år etter år. Dupliser fjorårets skjema, oppdater navnet og datoene, så er du klar.
:::

## Konfigurere skjemaegenskaper {#configuring-form-properties}

Du kan oppdatere skjemaets navn og innstillinger når som helst: åpne skjemaet og klikk på **Edit Form** på venstre side av siden, eller klikk på **Edit** ved siden av skjemaet på listen over Forms. Venstre side av skjemasiden viser skjematypen (**People** eller **Stand Alone**) og, for frittstående skjemaer, om det er **Public** eller **Restricted**, og den unike **public URL** som du kan dele med hvem som helst.

Innstillingene under **Edit Form** er:

- **Form Name** -- Navnet som vises i B1 Admin og øverst på skjemaet.
- **Description** *(Stand Alone)* -- Tekst som vises over spørsmålene på den offentlige skjemasiden, nyttig for å fortelle folk hva skjemaet er for før de begynner å fylle det ut. Den støtter Markdown, så du kan bruke `**bold**`, `*italic*`, lister og lenker. Formateringen vises på den offentlige skjemasiden, på skjemasiden i B1 Admin og på den utskrevne versjonen. Ren tekst med linjeskift ser ut som før.
- **Header Photo** *(Stand Alone)* -- Se [Legge til et overskriftsbilde](#adding-a-header-photo).
- **Form Access** *(Stand Alone)* -- **Public** lar alle med lenken fylle ut skjemaet; **Restricted** krever at folk logger inn på menighetens nettsted før de kan åpne det. Se [Hvem kan fylle ut et skjema](./form-access.md#who-can-fill-in-a-form).
- **Set Form Availability Timeframe** *(Stand Alone)* -- Velg **Yes** og angi en **Availability Start Date** og en **Availability End Date** for å ta imot innsendinger kun mellom disse datoene (sluttdatoen regnes med hele). Utenfor dem er skjemaet stengt, men personer som administrerer skjemaet kan fortsatt sende det inn.
- **Thank You Message** -- Det folk ser etter at de har sendt inn (se nedenfor).
- **Display Mode** -- **Standard** viser alle spørsmålene på én side; **Conversational (one question at a time)** går gjennom spørsmålene ett om gangen.
- **Create a person record from submissions** *(Stand Alone)*, **Linked group** og feltene for oppfølgings-e-post -- Se [Koble et skjema til en gruppe](#linking-a-form-to-a-group) og [Sende en oppfølgings-e-post](#sending-a-follow-up-email).

Klikk på **Save** for å beholde endringene dine. For å slette et skjema permanent, klikker du på **Delete** i skjemaets innstillinger og bekrefter; hvis du vil beholde det, men skjule det fra listen, kan du [arkivere](./index.md#what-you-can-do) det i stedet.

### Legge til et overskriftsbilde {#adding-a-header-photo}

Frittstående skjemaer kan vise et **Header Photo** over toppen av skjemaet. I detaljene for skjemaet klikker du på bildeboksen eller **Add Photo**, og velger eller laster opp et bilde (det beskjæres til 16:9-format). Klikk på **Save**. Bildet vises under skjemaets navn, over beskrivelsen, på skjemaets offentlige nettadresse og overalt der skjemaet er bygget inn med nettstedselementet **Form**. Bruk **Change Photo** for å erstatte det, eller **Remove** for å fjerne det.

Bruk feltet **Thank You Message** til å angi hva folk ser etter at de har sendt inn skjemaet, også på skjemaets offentlige nettadresse. Hvis du lar det stå tomt, ser de «Thank you for submitting the form!». For hva medlemmer ser når de åpner et skjema av typen Public eller Restricted, og hvor de tidligere innsendingene deres vises, se [Fylle ut skjemaer](../../b1-church/getting-started/filling-out-forms.md) og [Mine skjemaer](../../b1-church/getting-started/my-forms.md).

:::tip
Frittstående skjemaer passer godt til arrangementspåmeldinger. Del den offentlige nettadressen via e-post eller sosiale medier, eller bygg skjemaet direkte inn på menighetens nettsted.
:::

:::info
For å bygge inn et skjema på B1-nettstedet ditt, gå til nettstedsredigeringen, legg til en ny seksjon og velg elementet **Form**. Velg deretter skjemaet du vil vise. Se [Administrere sider](../website/managing-pages.md) for detaljer om redigering av nettstedet ditt.
:::

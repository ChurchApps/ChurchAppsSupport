---
title: "Legge til personer"
description: "Legg til en person i kirkens database i B1 Admin, fyll ut detaljene deres, og koble familiemedlemmer til husstander for innsjekking og rapportering."
---

# Legge til personer

<div class="article-intro">

Seksjonen Personer er grunnlaget for B1 Admin. Den er kirkens medlemsdatabase. Alle andre funksjoner (grupper, oppmøte, gaver, skjemaer) er knyttet til personposter. Denne veiledningen viser deg hvordan du legger noen til i databasen, redigerer detaljene deres og kobler familiemedlemmer til husstander.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="GtsczJ8JPio" title="Legge til personer og husstander i B1" next="Importere personregisteret ditt i B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å administrere personer. Se [Roller og tillatelser](roles-permissions.md) hvis du er usikker på tilgangsnivået ditt.
- Hvis du legger til mer enn en håndfull personer, bør du vurdere å bruke verktøyet [CSV-import](importing-data.md) i stedet.

</div>

## Legge til en person {#adding-a-person}

1. Gå til dashbordet i B1.church Admin.
2. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **Personer**, og klikk på **Personer**.
3. Klikk på knappen **Legg til person** i sidetoppen. Siden ruller ned til skjemaet **Legg til en ny person** under katalogen.
4. Fyll ut personens **Fornavn** og **Etternavn** (begge er påkrevd). Du kan valgfritt legge til **Tittel**, **E-post** og **Mobiltelefon**, og deretter klikke på **Legg til** (eller trykke **Enter**).

B1 oppretter en ny husstand for personen, med navnet etter etternavnet.

Personens profilside åpnes, klar for at du legger til flere detaljer.

:::tip
Hvis du flytter fra et annet system for kirkeadministrasjon, lar funksjonen [Importer data](importing-data.md) deg hente hele katalogen din fra en CSV-fil. Det er mye raskere enn å legge til personer én og én.
:::

### Advarsler om duplikater {#duplicate-warnings}

Når du skriver inn en e-postadresse i skjemaet **Legg til en ny person**, sjekker B1 for duplikater før lagring. Hvis e-postadressen (eller, når du oppretter en person fra det fulle redigeringsskjemaet, telefonnummeret eller samme fornavn + etternavn + fødselsdato) samsvarer med noen som allerede finnes i databasen din, vises dialogen **Mulig duplikat** før den nye posten lagres. Den viser hver samsvarende person sammen med e-post, telefon og fødselsdato, slik at du kan sammenligne.

- Klikk på **Bruk eksisterende** ved siden av et treff for å bruke den personens post i stedet for å opprette en ny.
- Klikk på **Opprett likevel** for å legge til den nye personen selv om det ble funnet et mulig treff.

Dette sjekker bare duplikater når du oppretter en helt ny person. Redigering av en eksisterende post utløser aldri sjekken. Den forhindrer bare nye duplikater. Den slår ikke sammen to poster som allerede finnes. For å finne og slå sammen poster som allerede er duplisert, bruk [Mulige duplikater](./searching-people.md#possible-duplicates) på siden Personer.

## Redigere detaljer {#editing-details}

1. På personens profilside klikker du på knappen **Rediger** til venstre, under seksjonen **Husstand**.
2. I skjemaet **Personlige detaljer** fyller du ut tilleggsinformasjon, for eksempel en **Tittel** (velg Mr, Mrs, Miss, Ms, Dr, Prof, Rev eller Pastor fra listen, eller skriv din egen, opptil 10 tegn), mellomnavn, kallenavn, **Merknader til navneskilt** (skrives ut på navneskilt ved innsjekking og vises som et advarselsmerke på profilen), **Givernummer**, medlemsstatus (**Besøkende**, **Gjest**, **Fast deltaker**, **Medlem**, **Ansatt**, **Inaktiv** eller **Død**), kjønn, sivilstatus, fødselsdato og bryllupsdag, kampus, adresse, telefonnumre med lokalnummer, og (for barn og elever) klassetrinn og skole. Kryss av for **Skjul meg fra medlemskatalogen** for å utelate personen fra [utskriftskatalogen](./print-directory.md) og appens medlemskatalog. Kryss av for **Deaktiver private meldinger** for å hindre at personen starter eller mottar nye samtaler på tomannshånd i B1-appen; de kan fortsatt delta i gruppesamtaler, eksisterende private samtaler påvirkes ikke, og bare ansatte kan endre denne innstillingen. Den fungerer sammen med den menighetsdekkende innstillingen [Minimumsalder for private meldinger](../settings/mobile-app.md). Eventuelle [egendefinerte felt](../settings/custom-fields.md) vises der menighetens tilpasningspakke plasserer dem (feltene som ble flyttet fra den gamle skjermen for egendefinerte felt, står nederst i skjemaet).
3. Klikk på **Lagre** for å lagre personopplysningene, eller **Avbryt** for å lukke skjemaet uten å lagre.

Hvis du endrer adressen eller hjemmetelefonen til noen som deler husstand med andre, spør B1 om du vil bruke den nye verdien for hele husstanden. Dialogen har tittelen **Oppdater adresse**, **Oppdater hjemmetelefon** eller **Oppdater adresse og hjemmetelefon**, avhengig av hva som ble endret; klikk **Ja** for å kopiere den til alle i husstanden, eller **Nei** for å endre bare denne personen. Telefonnumre du ikke rører, lagres akkurat slik de var, så redigering av et annet felt formaterer dem aldri på nytt. Profilen viser alle numre i samme stil: amerikanske numre som (555) 123-4567, og andre numre med landskoden etterfulgt av et mellomrom. Hvis menigheten din bruker formatet **Lokal (slik den er skrevet)** for telefon i [regionsinnstillingene](../settings/church-settings.md#region-date-and-phone-format), vises numrene akkurat slik de er lagret.

Skjemaet har også en **Slett**-knapp (for å slette personen) og en seksjon **Datahåndtering** for å eksportere eller anonymisere personens data (se [Datasikkerhet](../settings/data-security.md#using-the-data-management-tools)).

Venstre side av profilen viser personens bilde, navn, alder, kjønn, sivilstatus, kampus, medlemsstatus, kontaktopplysninger, eventuelle verdier for [egendefinerte felt](../settings/custom-fields.md) og husstanden. Merkelapper under navnet viser når personen **Har innlogging** (en B1-konto), er **Skjult fra katalog**, har **Reservert mot tekstmeldinger**, har **Private meldinger av**, eller har merknader til navneskilt. **Reservert mot tekstmeldinger** betyr at personen har svart STOP på en av menighetens tekstmeldinger; det er ikke det samme som å skjule dem fra katalogen, og bare personen selv kan fjerne det ved å svare START. Hvis den siste e-posten til personens nåværende adresse ble returnert, vises et lite varselikon ved siden av e-postadressen; hold musepekeren over det for å lese «The last email to this address bounced.» (Bare ansatte som kan se eller redigere personer, ser det.) I husstanden viser medlemmer med medlemsstatus **Inaktiv** eller **Død** denne statusen under bildet sitt. Over husstanden viser **Lagt til** datoen posten ble opprettet (bare for personer som er lagt til siden slutten av oktober 2026). Klikk på bildet for å endre det. Under husstanden finner du knappene **Rediger**, **E-post** og **Tekst** (se under), og noen flere handlinger: **Arbeidsflyt** (legg personen til i en [arbeidsflyt](../serving/workflows.md)), **Slå sammen** (se [Slå sammen dupliserte poster](#merging-duplicate-records)), **Eksporter** (en CSV med detaljene og skjemasvarene deres) og **Eksporter data** (en JSON-kopi av alt B1 har om dem). Se [Eksportere én persons post](./exporting-data.md#exporting-one-persons-record) for begge eksportene. Hvis personen tilhører en husstand, viser seksjonen **Henting** hvem som har lov til å hente barn ved [innsjekking](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Resten av profilen viser en oppsummeringsseksjon for hver type relatert informasjon:

- **Oppmøte**: Viser hvilke av de siste ukene personen var til stede, og de nyeste besøkene. Klikk på **Alle år** for hele besøkshistorikken, inkludert kampus, gudstjeneste, gudstjenestetid, gruppe og en kolonne **Sjekket inn** med tidspunktet for innsjekking ved kiosk (vist som en strek for besøk som er registrert uten innsjekking ved kiosk). Besøk fra innsjekking ved kiosk eller selvinnsjekking kan også vise **Sjekket inn av**, **Sjekket ut** og **Hentet av** (se [Innsjekkingsdetaljer](../attendance/recording-attendance.md#check-in-details)). Klikk på **Skriv ut** for å skrive den ut (utskriften har kirkens logo og navn sentrert øverst, over personens navn). For trender for hele kirken i stedet for én persons historikk, se [Følge oppmøte](../attendance/tracking-attendance.md).
- **Gaver**: Viser årets gaver, inkludert gaver til fond som ikke er fradragsberettigede. Klikk på **Alle år** for hele [gavehistorikken](../donations/person-giving.md), eller **Før en gave** for å registrere en ny. Ansatte kan også gi på personens vegne og administrere gjentakende gaver og betalingsmetoder fra denne visningen; se [Giving på en persons post](../donations/person-giving.md). Hvis kirken din har slått på [personvern for gaver](../settings/church-settings.md#giving-privacy), forblir beløpene skjult til du klikker på **Vis gaver**.
- **Grupper**: Lister personens [gruppemedlemskap](../groups/group-members.md) (hvert navn åpner [gruppens side](../groups/group-page.md)), med **Ble med** og datoen de ble med i hver gruppe når den er registrert.
- **Notater**: Viser nylige notater om personen (pastoral omsorg, oppfølging osv.). Klikk på **Alle notater** for å lese og legge til notater. Hvert notat viser hvem som skrev det, og datoen og klokkeslettet det ble lagt ut. For å formatere et notat markerer du tekst i notatfeltet og velger **Fet**, **Kursiv**, **Punktliste** eller **Nummerert liste** fra den lille popup-menyen (eller trykk **Ctrl+B** / **Ctrl+I**, **Cmd** på Mac). Notatet viser formateringen når det er lagt ut. Når du sletter et notat, må du bekrefte først, fordi det ikke kan angres. For å se nylige notater for alle samtidig, bruk siden [Notater](./notes.md).
- **Leveringsproblemer**: Lister personens siste mislykkede e-poster, tekstmeldinger og appvarsler, med **Dato**, **Kanal** (**E-post**, **Email bounced**, **Marked as spam**, **Text** eller **App notification**), **Adresse** meldingen gikk til, og **Feil**. Innholdet i meldingen vises aldri. Seksjonen vises bare for ansatte som kan redigere personer, og bare når noe har mislyktes. Se [Leveringsproblemer](#delivery-problems) nedenfor.
- **Dokumenter**: Private filer og lenker lagret på personens post, for eksempel en dåpsattest. Se [Dokumenter](#documents) nedenfor.
- **Skjemaer**: Lister personens skjemaer og om hvert av dem er sendt inn (se [Arbeide med skjemaer](#working-with-forms) nedenfor).
- **Forespørsler og påmeldinger**: Lister personens forespørsler om rom og ressurser for [arrangementer](../calendars/approvals.md) (med rommene eller ressursene som er bedt om, og **Venter**, **Godkjent** eller **Avvist**) og personens [påmeldinger til arrangementer](../calendars/paid-registrations.md) (med hvor mange personer de meldte på, og **Påmeldt**, **Venter**, **På venteliste** eller **Kansellert**), nyeste først. De fem siste vises. Klikk på **Alle forespørsler** for hele listen. Du ser forespørsler om arrangementer hvis du kan bruke siden [Kalendergodkjenninger](../calendars/approvals.md), og påmeldinger hvis du kan se påmeldinger. Uten noe av dette er seksjonen skjult.
- **Oppgaver** — De tre nyeste [oppgavene](../serving/tasks.md) om personen, åpne og lukkede, inkludert [arbeidsflyt](../serving/workflows.md)-kort. Hver rad viser datoen oppgaven ble åpnet, oppgavens tittel (klikk på den for å åpne oppgaven), hvem den er tildelt, en etikett **Workflow** for arbeidsflytkort, og **Open** eller **Closed**. Når det finnes flere, vises «showing latest 3»; klikk på **All tasks** for å se alle oppgavene om personen. Seksjonen vises bare for ansatte med tillatelsen Tasks view.

Når du åpner en av disse fullstendige visningene, klikker du på lenken **Tilbake til** med personens navn øverst for å gå tilbake til profilen.

## Legge til en person i en arbeidsflyt {#adding-a-person-to-a-workflow}

Ansatte som kan redigere personer, ser en lenke **Arbeidsflyt** under husstanden på en persons profil. Klikk på den for å åpne dialogen **Legg til i arbeidsflyt**, velg en arbeidsflyt fra listen **Arbeidsflyter** (bare aktive arbeidsflyter tilbys; den innebygde arbeidsflyten for bekreftelse av oppdrag er utelatt), og klikk **Legg til**. Et kort for personen opprettes på arbeidsflytens tavle, og dialogen bekrefter det. For å legge til mange personer samtidig velger du dem på siden Personer og bruker **Handlinger > Legg til i arbeidsflyt** i stedet; se [Masseredigering](./bulk-editing.md#add-to-workflow). Selve arbeidsflytene settes opp under **Tjeneste**; se [Arbeidsflyter](../serving/workflows.md).

## Slå sammen dupliserte poster {#merging-duplicate-records}

Hvis samme person har to poster, slår du dem sammen fra posten du vil beholde. (For å finne duplikater i hele katalogen, bruk [Mulige duplikater](./searching-people.md#possible-duplicates) på siden Personer i stedet.)

1. Åpne posten du vil **beholde**, og klikk **Slå sammen** under husstanden (du må ha tillatelse til å redigere personer). Et panel **Finn person å slå sammen** åpnes over profilen.
2. Skriv inn navnet på den andre personen og søk, og klikk deretter **slå sammen** ved siden av posten som skal fjernes.
3. Dialogen for sammenslåing spør *Slå sammen `<this person>` med `<other person>`?* Der de to postene er uenige – en annen e-post, telefon, adresse, fødselsdato, bilde, husstand osv. – lister dialogen feltet under *Løs feltkonfliktene:* med begge verdiene. Velg verdien som skal beholdes for hvert felt; du kan ikke fortsette før hver konflikt har fått et valg.
4. Klikk **Bekreft**. Knappen viser **Slår sammen...** mens den jobber, og deretter sender B1 deg tilbake til siden Personer.

Alt fra den fjernede posten flyttes over til den du beholder: den andre husstandens medlemmer blir med i denne husstanden, gruppemedlemskap legges til (en gruppe begge postene var med i, beholdes én gang), og oppmøte, gaver, skjemainnsendinger, notater, dokumenter og verdier for [egendefinerte felt](../settings/custom-fields.md) overføres alle, og den fjernede posten slettes. Du kan ikke slå sammen bort din egen post. Klikk **Lukk** på panelet for å avbryte uten å slå sammen.

## Sende e-post til en person {#emailing-a-person}

Hvis personen har en e-postadresse registrert, vises en knapp **E-post** ved siden av **Rediger**, under husstanden til venstre på profilen.

1. På personens profil klikker du på **E-post**.
2. En dialog **E-post** med personens navn i tittelen åpnes. Den viser **Sendes til** med personens adresse.
3. Du kan valgfritt velge en lagret mal fra **Last inn mal (valgfritt)**.
4. Skriv inn et **Emne** og skriv meldingen.
5. Klikk på **Send e-post**.

For å skrive meldingen i ditt eget e-postprogram i stedet, klikk på **Åpne i e-postappen min**.

:::info
Sending fra B1 bruker de samme godkjennings- og døgngrensene som e-post til grupper. Hvis kirken din ikke er godkjent ennå, ber dialogen deg om å be om en gjennomgang. Du kan fortsatt klikke på **Åpne i e-postappen min** i mellomtiden. Se [Slå på gruppe-e-post for kirken din](../groups/group-members.md#turning-on-group-email-for-your-church). Brukere uten tillatelse til å redigere gruppemedlemmer går rett til e-postappen sin når de klikker på **E-post**.
:::

## Sende tekstmelding til en person {#texting-a-person}

Hvis kirken din har en [tekstmeldingsleverandør](../settings/church-settings.md#texting) koblet til, du har tillatelse til å sende tekstmeldinger, og personen har et mobilnummer, vises en knapp **Tekst** ved siden av **E-post**. Klikk på den, skriv inn **Melding**, og klikk på **Send**. Dialogen viser nummeret teksten går til. Se [Sende tekstmeldinger til gruppemedlemmer](../groups/group-members.md#texting-group-members) for hvordan tekstmeldinger fungerer.

### Tekstpåminnelser {#text-reminders}

Oppgave-, arrangements- og tjenestepåminnelser sendes bare som tekstmelding til personer som har slått på tekstmeldinger. Med samme tekstmeldingsleverandør, tillatelse og mobilnummer viser personens post **Text reminders** under mobilnummeret, med **On** eller **Off**. Klikk på **Slå på** for å begynne å sende dem påminnelser som tekstmeldinger, eller **Slå av** for å stoppe. Dette er den samme bryteren som **Text messages** i personens egne [varslingsinnstillinger](../../b1-church/getting-started/notification-preferences.md), så dere kan begge endre den. Noen som har svart STOP på kirkens tekstmeldinger, får fortsatt ingen påminnelser som tekst, selv om **Text reminders** er på; posten deres viser **Reservert mot tekstmeldinger** til de svarer START.

### Leveringsproblemer {#delivery-problems}

Når en e-post, tekstmelding eller appvarsel til en person mislykkes, registrerer B1 det. Ansatte med tillatelse til å redigere personer ser seksjonen **Leveringsproblemer** på personens profil, med de 25 siste feilene, nyeste først. Bruk den til å oppdage en feilskrevet e-postadresse, et nummer som ikke kan motta tekstmeldinger, eller en adresse som ble returnert, og rett deretter kontaktopplysningene med **Rediger**. Appvarsler viser ingen adresse, fordi det bare er en enhetskode.

Seksjonen er skjult når ingenting har mislyktes.

### Dokumenter {#documents}

Seksjonen **Dokumenter** på en persons profil inneholder private filer og lenker for den personen, for eksempel en dåpsattest, en registrering fra medlemsklassen eller en lenke til en bakgrunnssjekk. Ansatte med tillatelse til å se personer kan se listen og laste ned filer. Opplasting, legge til lenker og sletting krever tillatelse til å redigere personer.

**Slik laster du opp en fil:**

1. På personens profil finner du **Dokumenter** og klikker **Last opp**.
2. Velg filen og klikk **Last opp**.

**Slik legger du til en lenke:**

1. Klikk **Legg til lenke**.
2. Skriv inn et **Navn** og **Webadresse** (den må starte med `http://` eller `https://`).
3. Klikk **Legg til lenke**.

Hver fil viser **Navn**, **Størrelse** og datoen den ble **Lagt til**, med handlingen **Last ned**; lenker viser **Åpne**. Klikk **Slett** for å fjerne en fil eller lenke (du blir bedt om å bekrefte, og det kan ikke angres). En linje under listen viser hvor mye av grensen på 100 MB per person som er brukt.

:::info
Personlige dokumenter er private. De lagres alltid i ChurchApps lagring, selv om kirken din bruker en egen leverandør for [fillagring](../settings/church-settings.md), og hver nedlasting bruker en lenke som utløper etter noen minutter. En persons dokumenter og lenker tas med når du eksporterer personens data fra **Datahåndtering**.
:::

## Arbeide med skjemaer {#working-with-forms}

Du kan fylle ut egendefinerte skjemaer direkte fra en persons profil. Dette er brukerdefinerte skjemaer som du kan bygge ved å følge veiledningen [Lage skjemaer](../forms/creating-forms.md).

1. På personens profil finner du seksjonen **Skjemaer**. Den lister hvert skjema, og om det er **Sendt inn** eller **Ikke sendt inn**.
2. Klikk på et skjemanavn for å åpne det (eller klikk på **Alle skjemaer** for å se hele listen).
3. Klikk på **redigeringsikonet** (blyant) for skjemaet, fyll ut detaljene, og klikk på **Lagre**.

Når et skjema er sendt inn, klikker du på **utskriftsikonet** ved siden av det for å skrive ut personens utfylte svar. Når personen har én innsending av et skjema, viser skjemaet **Sendt inn** med datoen over svarene.

Hvis en innsending havnet på feil person, klikker du på ikonet **Bytt person** (to piler) ved siden av den for å flytte den til noen andre eller koble den fra. Se [Bytte personen på en innsending](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Skjemaer som er koblet til en persons profil bruker skjematypen **People**. Hvis du trenger et frittstående skjema (for eksempel en påmelding til et arrangement), se alternativet [Stand Alone form](../forms/creating-forms.md) i veiledningen for skjemaer.
:::

:::tip
Hvis du bare trenger å spore en eller to ekstra opplysninger om personer, for eksempel en dato, et tall eller et ja/nei-svar, bruk [Egendefinerte felt](../settings/custom-fields.md) i stedet for et skjema. De er raskere å fylle ut, og du kan søke i dem direkte i Avansert søk.
:::

## Administrere husstander {#managing-households}

Husstander lar deg koble familiemedlemmer sammen. Dette er særlig nyttig ved [innsjekking](../attendance/check-in.md), der en forelder kan sjekke inn alle barna sine samtidig.

1. På en persons profil klikker du på **Rediger** ved siden av overskriften **Husstand** til venstre.
2. Redigeringsverktøyet for husstanden åpnes. Velg **husstandsrollen** for den nåværende personen (f.eks. Hode, Ektefelle, Barn eller Annen).
3. Klikk på **Legg til**-ikonet for å legge til et nytt husstandsmedlem.
4. Under **Legg til husstandsmedlem** skriver du personens navn i søkefeltet og trykker **Enter** eller klikker på søkeikonet. (Før du skriver, vises en kort liste over **Nylige personer** – de du valgte sist i et personsøk, og deretter de nyeste personene i B1.)
5. Når personen vises i resultatene, klikker du på navnet deres eller legg-til-ikonet ved siden av. Søket forblir åpent med de samme resultatene, slik at du kan legge til flere familiemedlemmer fra ett søk på etternavnet. Personer som allerede er i husstanden, utelates fra resultatene.
6. Velg husstandsrollen til hvert nye medlem og klikk på **Lagre** for å fullføre oppsettet av husstanden. Ingenting lagres før du klikker på **Lagre**.

Hvis personen ikke finnes i B1 ennå, klikker du på **Legg til ny person** under søket i stedet. I tillegg til navn, tittel, e-post og mobiltelefon ber dialogen om **Husstandsrolle** (Head, Spouse, Child eller Other). Den nye personen opprettes og plasseres i denne husstanden med den rollen. Klikk på **Lagre** for å fullføre.

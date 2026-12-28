---
title: "Importere data"
description: "Før eksisterende personer, grupper, oppmøte og gaver inn i B1 Admin med B1 Transfer-verktøyet, eller eksporter en sikkerhetskopi av dataene når som helst."
---

# Importere data

<div class="article-intro">

B1 Transfer-verktøyet gjør det enkelt å hente eksisterende data inn i B1, enten du starter på nytt fra et regneark, flytter fra en annen plattform for menighetsadministrasjon, eller importerer gaveregistreringer. Det kan også brukes til å eksportere eller sikkerhetskopiere data når som helst.

</div>

## Opplæringsvideo

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tilgang til **Settings**.
- Ha dataene dine eksportert og klare fra det forrige systemet før du starter.
- Dette verktøyet er beregnet på første gangs datamigrering. Hvis du allerede har brukt B1 en stund, kan ny import skape dupliserte poster.

</div>

## Åpne Transfer-verktøyet

1. Logg inn på **B1 Admin**.
2. Åpne [Jump-menyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **Settings**, og klikk på **Settings**.
3. Klikk på lenken **Import/Export** under menighetens navn øverst i den venstre innstillingsmenyen.
4. Dette åpner **B1 Transfer**-verktøyet i en ny fane på [transfer.b1.church](https://transfer.b1.church).

Transfer-verktøyet leder deg gjennom fire steg: Source, Preview, Destination og Transfer.

---

## Steg 1 - Velg kilden din

Velg hvor dataene dine kommer fra, eller klikk på **Detect format from file** og la verktøyet foreslå ett.

- **B1 Database** — Leser direkte fra en B1-menighet. Velg **Hosted B1** eller **My own server**, logg inn, og klikk deretter på **Load this church's data**. Se [Flytte mellom Hosted B1 og din egen server](#moving-servers).
- **B1 Backup** — `.sqlite`-filen fra en B1 Backup-eksport. Når du laster den inn i **B1 Database**, gjenopprettes det sikkerhetskopien inneholder, unntatt gjentakende gaver (se [Hva sikkerhetskopien inneholder](./exporting-data.md#b1-backup-contents)). Hvis filen er skadet eller ikke er en B1-sikkerhetskopi, sier verktøyet fra om det, og ingenting importeres. Hvis du vil prøve verktøyet først, bruk lenken for å laste ned en eksempelmenighet.
- **Custom CSV / Excel** — Enhver CSV- eller Excel-fil med personopplysninger. Etter opplasting må du koble kolonnene dine til B1-felt før importen fortsetter.
- **B1 Import Zip** — En zip-fil med CSV-filer i B1s eldre format. Bruk den til å gjenopprette en eksport laget før sikkerhetskopier ble én `.sqlite`-fil 23. desember 2026. Disse zip-filene har ingen notater, kampanjer, løfter eller gjentakende gaver.
- **Breeze** — Personer, tagger (som grupper), bidrag og notater.
- **Planning Center** — Personer, husstander og gaver.
- **Tithe.ly** — Personer, transaksjoner og grupper.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** og **TouchPoint** — Personer og gaver.

Du kan dra og slippe filene dine over opplastingsområdet, eller klikke for å bla etter dem. For de andre plattformene velger du person- og gavefilene **samtidig**; de trenger ikke pakkes i zip først. Hvis en fil ikke kan leses, viser verktøyet feilmeldingen i stedet for å starte på nytt.

---

## Steg 1b - Koble feltene dine (kun Custom CSV / Excel)

Hvis du valgte **Custom CSV / Excel**, viser verktøyet et skjermbilde for feltkobling etter at du har lastet opp filen, før du går videre til forhåndsvisningen.

Hver kolonne i filen din vises sammen med en eksempelverdi. For hver kolonne bruker du rullegardinmenyen til å velge det tilsvarende B1-feltet. Verktøyet registrerer automatisk vanlige kolonnenavn som «First Name», «Email» eller «Zip Code», men du bør gå gjennom hver rad og rette opp det verktøyet har bommet på.

Tilgjengelige B1-felt inkluderer:

- First Name, Last Name, Middle Name, Nickname, Display Name, Title/Prefix, Suffix
- Email, Home Phone, Mobile Phone, Work Phone
- Address Line 1, Address Line 2, City, State, Zip Code
- Birth Date, Anniversary, Gender, Marital Status, Membership Status
- Husstandsrolle (Head, Spouse, Child), Grade
- Navnelappnotater — allergier og andre korte notater som skrives ut på navnelapper, opptil 20 tegn. Lengre notater kuttes, og forhåndsvisningen advarer deg og viser hva som blir igjen
- Household/Family Name — personer med samme verdi her plasseres i samme husstand. Koble denne kolonnen hvis du vil at familier skal holdes sammen; det er ikke nok at personer deler etternavn, og alle uten verdi får sin egen husstand
- Group Name — tilordner personen til en gruppe etter navn
- **Custom Field (match by name)** — lagrer kolonnen i et av menighetens [egendefinerte personfelt](../settings/custom-fields.md). En boks **B1 field name** vises, forhåndsutfylt med kolonneoverskriften. Endre den til feltets navn nøyaktig slik det står i B1 (store og små bokstaver har ingen betydning).
- **Form Answer (custom field)** — lagrer kolonnens verdi som et egendefinert felt knyttet til personens post. Hvis du bruker dette alternativet, blir du bedt om å gi skjemaet et navn.

Datoer kan være i vanlige formater som `9/17/1994` og konverteres automatisk. For egendefinerte felt godtar Ja/Nei-felt verdier som Yes, No, Y, N, True, False, 1 og 0, og flervalgsfelt godtar enten valgteksten eller verdien.

:::info
Opprett de egendefinerte personfeltene dine i B1 Admin (i en [tilpasningspakke](../settings/customizations.md)) før du importerer. Når importen er ferdig, lister steget **Custom Fields** opp kolonnenavn som ikke samsvarer med et B1-felt, og teller verdier som ikke passer til feltets type. Disse verdiene hoppes over, og resten av importen fullføres likevel.
:::

Kolonner du ikke vil importere, kan settes til **(Skip)**. Minst ett navnefelt (First Name eller Last Name) må kobles før du kan gå videre.

Klikk på **Confirm Mapping & Import** for å gå videre til forhåndsvisningen.

---

## Steg 2 - Forhåndsvis dataene dine

Etter opplasting viser verktøyet en forhåndsvisning av alt som skal importeres. Bruk fanene for å gå gjennom hver datatype:

- **People** — Listet etter husstand, med bilder hvis de er med.
- **Groups** — Organisert etter campus, gudstjeneste, tidspunkt og kategori.
- **Attendance** — Datoer for samlinger, grupper og antall besøk.
- **Donations** — Batcher, fond, givere og beløp.
- **Forms** — Skjemanavn og innholdstyper.

Over fanene teller verktøyet **People**, **Households**, **Groups**, **Gifts**, **Attendance** og **Forms** det har lest, og kjører en rekke kontroller. En grønn boks betyr at ingenting hindrer overføringen; en gul boks viser kontrollene som må sjekkes (for eksempel gaver der giveren ikke står i filen) og hvor mange personer som ser ut til å være mulige duplikater av hverandre. En gave med et problem, for eksempel et manglende beløp eller fondbeløp som ikke summerer seg til gavens totalbeløp, identifiseres med beløp, dato, giver, batch og fond, slik at du kan finne den. Hvis gavene kom fra **B1 Database**, retter du dem i B1 Admin og starter deretter på nytt fra første steg. Den nevner også kolonner som inneholder data B1 ikke vil lagre, så behold den opprinnelige filen. Hvis filen har gaver, viser **Giving summary** totalene etter valuta, slik at du kan sammenligne dem med det gamle systemet.

Åpne **Review and repair records** for å rette opp problemer uten å redigere filen. Endringer her gjelder bare for denne overføringen:

- **Find a person** søker etter navn, e-post eller ID. Klikk på **Possible duplicates** for å liste bare personer som ser ut som noen andre i filen.
- Rediger en persons **First name**, **Last name**, **Email** eller **Household key** (personer med samme nøkkel legges i én husstand), eller klikk **Exclude** for å utelate dem. Å utelate en person utelater også gavene, oppmøtet, gruppemedlemskapene og skjemainnsendingene deres.
- **Clean email and phone spacing** fjerner unødvendige mellomrom og gjør e-postadresser små bokstaver.
- Hvis filen har menigheter, velg en **Campus** og klikk **Keep only this campus's people and related records** for å overføre én menighet. Anonyme gaver utelates; felles innstillinger som fond beholdes.
- For gaver der giveren ikke står i filen, velg en person under **Assign all gifts for missing donor** for å gi disse gavene til vedkommende.
- **Reset review edits** angrer alt det ovenfor.

For en veldig stor menighet viser hver fane bare begynnelsen av postene. Alle er likevel med i overføringen.

For å kontrollere at dataene overlever overføringen, klikk på **Test B1 backup**. Verktøyet skriver en B1-sikkerhetskopifil i nettleseren din, leser den tilbake og rapporterer eventuelle forskjeller i antall eller givertotaler. Klikk på **Download test backup** for å beholde filen.

Gå gjennom dette nøye før du fortsetter. Hvis noe ser feil ut, klikk på **Start Over** og rett opp kildefilen.

---

## Steg 3 - Velg målet ditt

Under **Data to include** fjerner du avkryssingen for alt du ikke vil overføre: **People & Households**, **Groups & Members**, **Attendance**, **Donations**, eller **Forms & Submissions**. Velg deretter under **Send it to** hvor du vil at dataene skal havne:

- **B1 Database** — Importerer direkte inn i en B1-menighet, på Hosted B1 eller din egen server. Etter at du har logget inn, sjekker verktøyet de nåværende B1-postene og viser **Review changes to** med menighetens navn (se [Gjennomgå treff med eksisterende personer](#reviewing-matches)), deretter et endelig antall poster som skal legges til. Klikk på **Start Transfer** for å bekrefte.
- **B1 Backup** — Laster ned dataene dine, med bilder, som én `.sqlite`-fil som senere kan gjenopprettes. Filen er ikke kryptert, så hold den privat. Se [Eksportere data](./exporting-data.md#full-data-export-from-settings).
- **Breeze Export Zip** — Konverterer dataene dine til Breeze-format.
- **Planning Center Zip** — Konverterer dataene dine til Planning Center-format.
- **Tithe.ly Export** og **CCB / Pushpay Export** — Konverter dataene dine til formatet disse systemene bruker.

En gave som er fordelt på flere fond, skrives som én rad per fond i Breeze-, Tithe.ly- og CCB / Pushpay-filene, hver med beløpet for det fondet.

### Gjennomgå treff med eksisterende personer {#reviewing-matches}

Når du importerer til **B1 Database**, sammenligner verktøyet hver innkommende person med personene som allerede finnes i B1, og lister sannsynlige treff under **Review possible duplicates**. Hver av dem viser den innkommende og den eksisterende personen side om side (navn, e-post, telefonnumre, adresse, fødselsdag og husstand) og hva de traff på. En fødselsdag som ikke stemmer, merkes i oransje. For hver innkommende person velger du:

- **Keep both** (standard) — legger til den innkommende personen som en ny person.
- **Link existing** — bruker den eksisterende B1-personen og husstanden i stedet for å opprette en ny. Gavene, oppmøtet og andre poster deres knyttes til den personen, og nye slektninger og kontakter for henting i filen blir med i den personens husstand. Hvis koblede slektninger er i forskjellige B1-husstander, velger du hvilken som skal brukes.
- **Merge blank fields** — kobler som **Link existing**, og fyller i tillegg inn telefon, e-post eller fødselsdag der B1 mangler dem hos den eksisterende personen. Ingenting som allerede står i B1 overskrives, og verdier for egendefinerte felt endres ikke.
- **Skip and exclude related records** — utelater personen, sammen med gavene og andre poster.

**Link all unique name and contact matches** kobler alle personer hvis navn og kontaktopplysninger stemmer nøyaktig med én B1-person. **Reset all** går tilbake til **Keep both** for alle. En linje under listen summerer hva som vil bli koblet, oppdatert, hoppet over, og hvor mange gaver som utelates. Hvis noen personer skal slås sammen, må du krysse av for **Apply the reviewed profile updates. Back up B1 first.** før **Start Transfer** blir tilgjengelig.

:::warning
Å kopiere en menighet over seg selv ville duplisere alt. Når dataene kommer fra en B1-menighet, ber verktøyet deg velge en annen server eller menighet som mål.
:::

---

## Steg 4 - Overfør {#step-4---run}

Verktøyet behandler overføringen og viser fremdrift for hvert steg:

- Campuses, Services og Times
- People
- Bilder, og bilder for grupper, hentesteder og skjemaer
- Notater
- Groups og Group Members
- Donations, kampanjer og løfter
- Attendance
- Forms, Questions, Answers og Form Submissions
- Custom Fields (når du har koblet noen Custom Field-kolonner)
- Avslutte filen eller komprimering (når målet er en fil)

Når målet er **B1 Database**, har fremdriftskortet tittelen **Import Progress** og avsluttes med **Import Complete!** (eller **Import Completed with Errors**). For filmål sier de samme meldingene **Export**.

:::info
Ved gjenoppretting av en **B1 Backup** eller **B1 Import Zip** hoppes poster som peker på noe som ikke lenger finnes i filen, over i stedet for at importen stopper. Dette gjelder gruppemedlemskap for personer eller grupper som ikke finnes i filen, oppmøte for slettede grupper eller personer, og koblinger mellom grupper og slettede gudstjenestetidspunkter. Oppmøtesamlinger som aldri var knyttet til et gudstjenestetidspunkt, gjenopprettes likevel. Tilsvarende, når du eksporterer, utelates et bilde som ikke kan lastes ned eller leses, slik at steget **Photos** fortsetter.
:::

Etter at en import til **B1 Database** er ferdig, sammenligner **Verify the transfer** det som nå står i B1 med det som var der før, og det du valgte. Klikk på **Check database counts** for å se forventet og nåværende antall for hver type post, og givertotalene etter valuta, år, giver, fond, batch og status. Et grønt resultat betyr at antall, relasjoner og givertotaler stemmer; ellers bør du gå gjennom forskjellene før du endrer noe annet. **Download count report** lagrer sammenligningen som en JSON-fil; den inkluderer post-ID-er og givertotaler, så hold den privat.

**Recent activity on this browser** lister opptil 20 nylige overføringer (format, tidspunkt og resultat). Det er bare en logg: den kan ikke gjenoppta eller angre en kjøring.

Hvis et trinn mislykkes, stopper overføringen der. For en import forteller meldingen deg at noen poster kan være lagret, og hvilken batch du bør sjekke. Se på denne batchen under **Innstillinger > Batcher** i B1 Admin, og angre den hvis det er nødvendig, før du kjører importen på nytt. Ellers kan du få personer eller gaver inn to ganger. **Undo Import** tilbys også på skjermen for postene B1 bekreftet før feilen.

:::warning
Lukk ikke nettleseren mens overføringen pågår. Vent til alle steg viser som fullført.
:::

---

## Flytte mellom Hosted B1 og din egen server {#moving-servers}

Du kan flytte en menighet fra Hosted B1 til en server du driver selv, eller omvendt:

1. Under **Choose a data source** klikker du på **B1 Database** og velger hvor menigheten er nå: **Hosted B1** eller **My own server**.
2. For din egen server skriver du inn **API address**, vanligvis adressen til B1-nettstedet ditt etterfulgt av `/api`, og klikker på **Connect**. Serveren må bruke HTTPS.
3. Logg inn med kontoen din på den serveren, og klikk deretter på **Load this church's data**.
4. Gjennomgå forhåndsvisningen og klikk på **Continue to Destination**.
5. Klikk på **B1 Database** igjen, velg den andre serveren, og logg inn der. Menigheten må allerede finnes på den serveren.
6. Gå gjennom gjennomgangen, og klikk på **Start Transfer**. Hold fanen åpen til overføringen er ferdig.

Personbilder og bildene for grupper, hentekontakter og skjemaer kopieres til den nye serveren. Innlogginger, roller, betalingsinnstillinger, lagrede kort, nettsidesider, meldinger og planer flyttes ikke, og givere med gjentakende gaver må sette dem opp på nytt.

Hvis du åpner verktøyet fra din egen server, heter valgene **This server**, **Hosted B1** og **Another server**.

---

## Forberede filer fra andre plattformer {#preparing-files-from-other-platforms}

Eksporter hver type data til CSV eller Excel, og velg deretter alle filene samtidig i steg 1. Kolonnene kan stå i hvilken som helst rekkefølge, men behold overskriftsraden og ID-kolonnene. For å ta med bilder legger du til en zip-fil med bilder som er navngitt etter hver persons ID.

| Plattform | Hva du skal eksportere |
|---|---|
| Breeze | **People**, **Tags**, **Contributions** og **Notes**, fra eksportsiden under **Settings**. Behold Breezes filnavn, fordi tagger gjenkjennes på dem. |
| Planning Center | En People-liste (eller alle) som CSV, med kolonnene **Person ID** og **Household**. Gaver som CSV, med giverens **Person ID**. |
| Tithe.ly | Personer, og transaksjoner der kolonnene for navn, e-post, dato, beløp og fond vises. |
| CCB / Pushpay | Individer og rapporten **Transaction Detail**, hver med individ- og familie-ID-ene. Fra Pushpay Giving eksporterer du **Transactions** med betalernes navn og e-postadresser. |
| Elvanto | En personrapport med **Member ID** og familiekolonnene, og rapporten **Transactions** under **Reports > Financial**. Givere kobles til etter navn. |
| FellowshipOne | Rapport **P9400** for personer og **G1050** for gaver. |
| Realm | Et egendefinert søk som **Individual List (.csv)** med **Individual Id** og **Family Id**, og rapporten **Detailed Giving**. |
| Servant Keeper | Personer og bidrag til Excel, med **Individual ID** i hver og **Family ID** for personer. Behold **Account Name**, **Pay Type** og **Batch Date** for bidrag. |
| ACS | **Advanced Export** for personer, med **Individual ID** og **Family ID**, og rapporten **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** med alternativet **Full** for felt, og gaver med **User Id**. |
| Subsplash | **Transactions** fra **Giving**. Givere legges til fra denne filen. |
| TouchPoint | Standard Excel-eksport for personer, med **PeopleId** og **FamilyId**, og givernes detaljer eller bidrag. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch og andre | En personregnearkfil, ved hjelp av **Custom CSV / Excel**. ChurchTrac utelater kolonnenavnene, så legg til en overskriftsrad først. |

Gaver kobles til personer etter ID, eller etter navn og e-post når det ikke finnes noen ID. En navngitt giver som ikke står i personfilen, legges til. Mislykkede, annullerte og refunderte betalinger hoppes over. Forhåndsvisningen viser alt som ble utelatt.

:::warning
Disse plattformene lar deg velge hvilke kolonner som eksporteres, og de kan endre dem når som helst. Sammenlign antall personer og **Giving summary** i forhåndsvisningen med det gamle systemet før du overfører.
:::

---

## Etter importen

Når overføringen er ferdig, bruk noen minutter på å kontrollere dataene dine:

1. Bla gjennom siden [People](../people/adding-people.md) og stikkprøv noen profiler.
2. Bekreft at navn, e-postadresser, telefonnumre og adresser kom korrekt over.
3. Sjekk at husstandsforbindelsene er intakte. Hver persons husstandsrolle (Head, Spouse, Child eller Other) overføres når kilden har en: en B1 Backup, kolonnen **householdRole** i en B1 Import Zip, **Family Role** i Breeze eller Tithe.ly, **Family Position** i CCB / Pushpay, og kolonnen du kobler til **Household Role** i en Custom CSV / Excel-fil. Roller som «Head of Household», «Primary», «Wife» eller «Son» konverteres til tilsvarende B1-rolle. Personer uten rolle i filen settes til **Other**, bortsett fra at et barn som er merket som barn i eksporten, forblir barn; du kan endre rollen fra personens husstand på [People](../people/adding-people.md#managing-households)-siden.
4. Gå gjennom importerte grupper og gaveregistreringer.

Hvis du oppdager problemer, kan du redigere enkeltprofiler fra People-siden. Du kan også kjøre overføringsverktøyet på nytt for å [eksportere dataene dine](exporting-data.md) som en sikkerhetskopi.

Hvis selve importen gikk galt – feil fil, en kolonne som er koblet feil, eller personer som kom inn to ganger – kan du angre hele importen innen 30 dager. Hver import til **B1-databasen** blir lagret som en batch med navnet *Import from `<source>` `<date>`* under **Settings > Batches** i B1 Admin. Klikk **Undo** på den for å fjerne alt importen opprettet, rett deretter opp filen og kjør importen på nytt. Poster som noen har endret etter importen, blir værende. Se [Batcher](../settings/batches.md).

Mens resultatene av en import fortsatt vises på skjermen, har B1 Transfer også en knapp **Angre import** som sletter postene importen opprettet, inkludert alle du har redigert siden. Hvis importen slo sammen felt inn i eksisterende personer, står det **Angre endringer** på knappen; disse feltene går tilbake til de gamle verdiene bare hvis ingen har endret dem siden. Ikke angre også den samme importens batch under **Settings > Batches**. Hvis B1 ikke kan bekrefte at noen av dem ble slettet, sier verktøyet hvor mange. Klikk **Angre import** igjen for å prøve på nytt bare for disse.

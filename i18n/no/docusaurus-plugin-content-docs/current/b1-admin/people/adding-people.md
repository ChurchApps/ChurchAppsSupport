---
title: "Legge til personer"
description: "Legg til en person i menighetens database i B1 Admin, fyll inn detaljene, og koble familiemedlemmer sammen i husstander for innsjekking og rapportering."
---

# Legge til personer

<div class="article-intro">

Personer-delen er grunnlaget for B1 Admin -- det er menighetens medlemsdatabase. Alle andre funksjoner (grupper, oppmøte, gaver, skjemaer) er knyttet til personposter. Denne veiledningen viser deg hvordan du legger til noen i databasen, redigerer detaljene deres og kobler familiemedlemmer sammen i husstander.

</div>

## Opplæringsvideo

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å administrere personer. Se [Roller og tillatelser](roles-permissions.md) hvis du er usikker på tilgangsnivået ditt.
- Hvis du legger til mer enn en håndfull personer, bør du vurdere å bruke [CSV-import](importing-data.md) i stedet.

</div>

## Legge til en person

1. Gå til B1.church Admin-dashbordet.
2. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **People** og klikk **People**.
3. Klikk på knappen **Add Person** i sidehodet. Siden ruller ned til skjemaet **Add a New Person** under katalogen.
4. Fyll inn personens **First Name** og **Last Name** (begge er påkrevd). Legg eventuelt til en **Title**, **Email** og **Mobile Phone**, og klikk deretter **Add** (eller trykk **Enter**).

B1 oppretter en ny husstand for personen, navngitt etter etternavnet.

Personens profilside åpnes, klar for at du legger til flere detaljer.

:::tip
Hvis du flytter fra et annet system for kirkeadministrasjon, lar funksjonen [Import Data](importing-data.md) deg hente hele katalogen din fra en CSV-fil -- mye raskere enn å legge til personer én om gangen.
:::

### Duplikatvarsler {#duplicate-warnings}

Når du skriver inn en e-postadresse på skjemaet **Add a New Person**, sjekker B1 for duplikater før lagring. Hvis e-postadressen (eller, når du oppretter en person fra det fullstendige redigeringsskjemaet, telefonnummeret eller samsvarende fornavn + etternavn + fødselsdato) samsvarer med noen som allerede finnes i databasen din, vises en dialog **Possible Duplicate** før den nye posten lagres. Den lister opp hver samsvarende person sammen med e-post, telefon og fødselsdato, slik at du kan sammenligne.

- Klikk **Use Existing** ved siden av en treff for å bruke den personens post i stedet for å opprette en ny.
- Klikk **Create Anyway** for å legge til den nye personen selv om det ble funnet en mulig treff.

Dette sjekker bare for duplikater når du oppretter en helt ny person -- redigering av en eksisterende post utløser aldri dialogen. Den forhindrer bare nye duplikater; den slår ikke sammen to poster som allerede finnes. For å finne og slå sammen poster som allerede er duplisert, bruk [Possible Duplicates](./searching-people.md#possible-duplicates) på People-siden.

## Redigere detaljer {#editing-details}

1. På personens profilside klikker du på knappen **Edit** til venstre, under **Household**-seksjonen.
2. I skjemaet **Personal Details** fyller du inn tilleggsinformasjon, for eksempel en **Title** (velg Mr, Mrs, Miss, Ms, Dr, Prof, Rev eller Pastor fra listen, eller skriv din egen, opptil 10 tegn), mellomnavn, kallenavn, **Name Tag Notes** (skrives ut på navneskilt ved innsjekking og vises som et varselmerke på profilen), **Donor Number**, medlemsstatus (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive** eller **Deceased**), kjønn, sivilstatus, fødselsdato og bryllupsdag, campus, adresse, telefonnumre med eventuelle innvalgsnumre, og (for barn og elever) klassetrinn og skole. Kryss av for **Hide me from the member directory** for å holde personen utenfor [utskriftskatalogen](./print-directory.md) og appens medlemskatalog. Kryss av for **Disable private messages** for å hindre personen i å starte eller motta nye en-til-en-meldinger i B1-appen; de kan fortsatt delta i gruppesamtaler, eksisterende private samtaler påvirkes ikke, og bare ansatte kan endre denne innstillingen. Den fungerer sammen med den menighetsomfattende innstillingen [Minimum Age for Private Messages](../settings/mobile-app.md). Eventuelle [egendefinerte felt](../settings/custom-fields.md) vises der menighetens tilpasningspakke plasserer dem (feltene som er flyttet over fra den gamle skjermen for egendefinerte felt, ligger nederst i skjemaet).
3. Klikk **Save** for å lagre personopplysningene, eller **Cancel** for å lukke skjemaet uten å lagre.

Hvis du endrer adressen eller hjemmetelefonen til noen som deler husstand med andre, spør B1 om den nye verdien skal brukes for hele husstanden. Dialogen har tittelen **Update Address**, **Update Home Phone** eller **Update Address and Home Phone**, avhengig av hva som ble endret. Klikk **Yes** for å kopiere den til alle i husstanden, eller **No** for å endre bare denne personen. Telefonnumre du ikke rører, lagres akkurat slik de var, så redigering av et annet felt endrer aldri formatet på dem. Profilen viser alle numre i én stil: amerikanske numre som (555) 123-4567, og andre numre med landskoden etterfulgt av et mellomrom. Hvis menigheten din bruker formatet **Local (as typed)** i [Region settings](../settings/church-settings.md#region-date-and-phone-format), vises numrene nøyaktig slik de er lagret.

Skjemaet har også en knapp **Delete** (for å slette personen) og en seksjon **Data Management**, som bare vises for **Domain Admins**, for eksport eller anonymisering av personens data (se [Data Security](../settings/data-security.md#using-the-data-management-tools)).

Venstre side av profilen viser personens bilde, navn, alder, kjønn, sivilstatus, campus, medlemsstatus, kontaktopplysninger, eventuelle verdier for [egendefinerte felt](../settings/custom-fields.md) og husstanden. Merkelapper under navnet viser når personen har **Has login** (en B1-konto), er **Hidden from directory**, har **Opted out of texts**, har **Private messages off**, eller har notater for navneskilt. **Opted out of texts** betyr at personen svarte STOP på en av menighetens tekstmeldinger; det er atskilt fra å skjule dem i katalogen, og bare personen selv kan fjerne det ved å svare START. Hvis den siste e-posten som ble sendt til personens nåværende adresse, ble returnert, vises et lite varselikon ved siden av e-posten; hold musepekeren over det for å lese "The last email to this address bounced." (Bare ansatte som kan se eller redigere personer, ser dette.) I husstanden viser medlemmer med medlemsstatus **Inactive** eller **Deceased** denne statusen under bildet sitt. Over husstanden viser **Added** datoen posten ble opprettet (bare for personer lagt til siden slutten av oktober 2026). Klikk på bildet for å endre det. Under husstanden finner du knappene **Edit**, **Email** og **Text** (se nedenfor) og noen flere handlinger: **Workflow** (legg personen til en [workflow](../serving/workflows.md)), **Merge** (se [Merging Duplicate Records](#merging-duplicate-records)), **Export** (en CSV med detaljene og skjemasvarene deres) og **Export Data** (en JSON-kopi av alt B1 har lagret om dem). Se [Exporting One Person's Record](./exporting-data.md#exporting-one-persons-record) for begge eksportene. Hvis personen tilhører en husstand, viser en seksjon **Pickup** hvem som har lov til å hente barn ved [innsjekking](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).

Resten av profilen viser en oppsummeringsseksjon for hver type relatert informasjon:

- **Attendance** -- Viser hvilke av de siste ukene personen deltok i, og de siste besøkene. Klikk **All years** for hele besøkshistorikken, inkludert campus, gudstjeneste, gudstjenestetid, gruppe og en kolonne **Checked In** med tidspunktet for innsjekking ved kiosk (vises som en strek for besøk som er registrert uten innsjekking ved kiosk). Besøk fra kiosk eller selvinnsjekking kan også vise **Checked In By**, **Checked Out** og **Picked Up By** (se [Check-In Details](../attendance/recording-attendance.md#check-in-details)). Klikk **Print** for å skrive den ut (utskriften har menighetens logo og navn sentrert øverst, over personens navn). For trender for hele menigheten i stedet for én persons historikk, se [Tracking Attendance](../attendance/tracking-attendance.md).
- **Donations** -- Viser årets gaver, inkludert gaver til fond som ikke er fradragsberettigede. Klikk **All years** for hele [gavehistorikken](../donations/person-giving.md), eller **Log a gift** for å registrere en ny gave. Ansatte kan også gi på personens vegne og administrere personens gjentakende gaver og betalingsmetoder fra denne visningen; se [Giving on a Person's Record](../donations/person-giving.md). Hvis menigheten din har slått på [Giving Privacy](../settings/church-settings.md#giving-privacy), forblir beløpene skjult til du klikker **Show giving**.
- **Groups** -- Lister personens [gruppemedlemskap](../groups/group-members.md) (hvert navn åpner [gruppens side](../groups/group-page.md)), med **Joined** og datoen de ble med i hver gruppe når den er registrert.
- **Notes** -- Viser nylige notater om personen (pastoral omsorg, oppfølging osv.). Klikk **All notes** for å lese og legge til notater. Hvert notat viser hvem som skrev det, og datoen og klokkeslettet det ble lagt inn. For å formatere et notat, marker teksten i notatboksen og velg **Bold**, **Italic**, **Bulleted list** eller **Numbered list** fra den lille popupen (eller trykk **Ctrl+B** / **Ctrl+I**, **Cmd** på Mac). Notatet viser formateringen når det er lagt inn. Å slette et notat ber deg bekrefte først, fordi det ikke kan angres. For å se nylige notater for alle på en gang, bruk siden [Notes](./notes.md).
- **Delivery problems** -- Lister personens nyeste mislykkede e-poster, tekstmeldinger og appvarsler, med **Date**, **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text** eller **App notification**), **Address** meldingen gikk til, og **Error**. Meldingsinnholdet vises aldri. Seksjonen vises bare for ansatte som kan redigere personer, og bare når noe har feilet. Se [Delivery Problems](#delivery-problems) nedenfor.
- **Documents** -- Private filer og lenker som ligger på personens post, for eksempel et dåpsbevis. Se [Documents](#documents) nedenfor.
- **Forms** -- Lister personens skjemaer og om hvert enkelt er sendt inn (se [Working with Forms](#working-with-forms) nedenfor).
- **Requests & registrations** -- Lister personens rom- og ressursforespørsler for [arrangementer](../calendars/approvals.md) (med rommene eller ressursene som er bedt om, og **Pending**, **Approved** eller **Rejected**; hvis du er Messaging-administrator, viser en avvist forespørsel også begrunnelsen ansatte ga da de avviste den, for eksempel *Rejected: Fellowship Hall is being painted*) og [påmeldinger til arrangementer](../calendars/paid-registrations.md) (med hvor mange de meldte på, og **Registered**, **Pending**, **Waitlisted** eller **Cancelled**), nyeste først. De fem siste vises. Klikk **All requests** for hele listen. Du ser forespørsler om arrangementer hvis du kan bruke siden [Approvals](../calendars/approvals.md), og påmeldinger hvis du kan se påmeldinger. Uten begge er seksjonen skjult.
- **Tasks** -- De tre nyeste [oppgavene](../serving/tasks.md) om personen, åpne og lukkede, inkludert [workflow](../serving/workflows.md)-kort. Hver rad viser datoen oppgaven ble åpnet, oppgavens tittel (klikk for å åpne den), hvem den er tildelt, en merkelapp **Workflow** for workflow-kort, og **Open** eller **Closed**. Når det finnes flere, vises "showing latest 3". Klikk **All tasks** for å se alle oppgavene om personen. Seksjonen vises bare for ansatte med tillatelsen Tasks view.

Når du åpner en av disse fullstendige visningene, klikker du på lenken **Back to** med personens navn øverst for å gå tilbake til profilen.

## Legge til en person i en workflow

Ansatte som kan redigere personer, ser en lenke **Workflow** under husstanden på en persons profil. Klikk på den for å åpne dialogen **Add to Workflow**, velg en workflow fra listen **Workflows** (bare aktive workflows tilbys; den innebygde workflowen for bekreftelse av oppdrag er utelatt), og klikk **Add**. Et kort for personen opprettes på workflowens tavle, og dialogen bekrefter det. For å legge til mange personer samtidig, velg dem på People-siden og bruk **Actions > Add to Workflow** i stedet. Se [Bulk Editing](./bulk-editing.md#add-to-workflow). Workflows settes opp under **Serving**; se [Workflows](../serving/workflows.md).

## Slå sammen dupliserte poster {#merging-duplicate-records}

Hvis samme person har to poster, slår du dem sammen fra posten du vil beholde. (For å finne duplikater i hele katalogen, bruk [Possible Duplicates](./searching-people.md#possible-duplicates) på People-siden i stedet.)

1. Åpne posten du vil **beholde**, og klikk **Merge** under husstanden (du må ha tillatelse til å redigere personer). Et panel **Find person to merge** åpnes over profilen.
2. Skriv inn den andre personens navn og søk, og klikk deretter **merge** ved siden av posten som skal fjernes.
3. Sammenslåingsdialogen spør *Merge `<this person>` with `<other person>`?* Der de to postene er uenige -- en annen e-post, telefon, adresse, fødselsdato, bilde, husstand og så videre -- lister dialogen feltet under *Please resolve field conflicts:* med begge verdiene. Velg verdien som skal beholdes for hvert felt. Du kan ikke fortsette før hver konflikt har fått et valg.
4. Klikk **Confirm**. Knappen viser **Merging...** mens den arbeider, og deretter går B1 tilbake til People-siden.

Alt fra den fjernede posten flyttes over til den du beholder: den andre husstandens medlemmer blir med i denne husstanden, gruppemedlemskap legges til (en gruppe begge postene var i, beholdes én gang), og oppmøte, gaver, skjemainnsendinger, notater, dokumenter og verdier for [egendefinerte felt](../settings/custom-fields.md) overføres alle. Den fjernede posten slettes. Du kan ikke slå sammen bort din egen post. Klikk **Close** på panelet for å avbryte uten å slå sammen.

## Sende e-post til en person {#emailing-a-person}

Hvis personen har en e-postadresse registrert, vises en knapp **Email** ved siden av **Edit**, under husstanden til venstre på profilen.

1. På personens profil klikker du på **Email**.
2. En dialog **Email** med personens navn i tittelen åpnes og viser **Sending to** med personens adresse.
3. Velg eventuelt en lagret mal fra **Load Template (optional)**.
4. Skriv inn et **Subject** og skriv meldingen.
5. Klikk **Send Email**.

For å skrive meldingen i ditt eget e-postprogram i stedet, klikk **Open in my email app**.

:::info
Sending fra B1 bruker de samme godkjennings- og dagsgrensene som gruppe-e-post. Hvis menigheten din ikke er godkjent ennå, ber dialogen deg om å be om en gjennomgang. Du kan fortsatt klikke **Open in my email app** i mellomtiden. Se [Turning On Group Email for Your Church](../groups/group-members.md#turning-on-group-email-for-your-church). Brukere uten tillatelse til å redigere gruppemedlemmer går rett til e-postprogrammet sitt når de klikker **Email**.
:::

## Sende tekstmelding til en person

Hvis menigheten din har en [tekstmeldingstjeneste](../settings/church-settings.md#texting) tilkoblet, du har tillatelse til å sende tekstmeldinger, og personen har et mobilnummer, vises en knapp **Text** ved siden av **Email**. Klikk på den, skriv inn **Message** og klikk **Send**. Dialogen viser nummeret tekstmeldingen går til. Se [Texting Group Members](../groups/group-members.md#texting-group-members) for hvordan tekstmeldinger fungerer.

### Påminnelser per tekstmelding {#text-reminders}

Påminnelser om oppgaver, arrangementer og tjeneste sendes bare som tekstmelding til personer som har slått på tekstmeldinger. Med samme tekstmeldingstjeneste, tillatelse og mobilnummer viser personens post **Text reminders** under mobilnummeret, med **On** eller **Off**. Klikk **Turn on** for å begynne å sende påminnelser, eller **Turn off** for å stoppe. Dette er den samme bryteren som **Text messages** i personens egne [Notification Preferences](../../b1-church/getting-started/notification-preferences.md), så begge kan endre den. Noen som har svart STOP på menighetens tekstmeldinger, får fortsatt ingen påminnelser som tekstmelding, selv med **Text reminders** på. Posten deres viser **Opted out of texts** til de svarer START.

## Leveringsproblemer {#delivery-problems}

Når en e-post, tekstmelding eller appvarsel til en person mislykkes, registrerer B1 det. Ansatte med tillatelse til å redigere personer ser en seksjon **Delivery problems** på personens profil, som lister de 25 nyeste feilene, nyeste først. Bruk den til å oppdage en feilskrevet e-postadresse, et nummer som ikke kan motta tekstmeldinger, eller en adresse som ble returnert. Rett deretter kontaktopplysningene med **Edit**. Appvarsler viser ingen adresse, fordi den bare er en enhetskode.

Seksjonen er skjult når ingenting har feilet.

## Dokumenter {#documents}

Seksjonen **Documents** på en persons profil inneholder private filer og lenker for den personen, for eksempel et dåpsbevis, en medlemsklasseattest eller en lenke til en bakgrunnssjekk. Ansatte med tillatelse til å se personer kan se listen og laste ned filer. Opplasting, legging til lenker og sletting krever tillatelse til å redigere personer.

**Slik laster du opp en fil:**

1. På personens profil finner du **Documents** og klikker **Upload**.
2. Velg filen og klikk **Upload**.

**Slik legger du til en lenke:**

1. Klikk **Add link**.
2. Skriv inn et **Name** og **Web address** (den må begynne med `http://` eller `https://`).
3. Klikk **Add link**.

Hver fil viser **Name**, **Size** og datoen den ble **Added**, med handlingen **Download**. Lenker viser **Open**. Klikk **Delete** for å fjerne en fil eller lenke (du blir bedt om å bekrefte, og det kan ikke angres). En linje under listen viser hvor mye av grensen på 100 MB per person som er brukt.

:::info
Dokumenter for personer er private. De lagres alltid i ChurchApps-lagring, selv om menigheten din bruker sin egen [fillagringsleverandør](../settings/church-settings.md). Hver nedlasting bruker en lenke som utløper etter noen få minutter. En persons dokumenter og lenker tas med når du eksporterer dataene deres fra **Data Management**.
:::

## Arbeide med skjemaer {#working-with-forms}

Du kan fylle ut egendefinerte skjemaer direkte fra en persons profil. Dette er brukerdefinerte skjemaer som du kan bygge ved å følge veiledningen [Creating Forms](../forms/creating-forms.md).

1. På personens profil finner du seksjonen **Forms**. Den lister hvert skjema sammen med om det er **Submitted** eller **Not submitted**.
2. Klikk på et skjemas navn for å åpne det (eller klikk **All forms** for å se hele listen).
3. Klikk på **redigeringsikonet** (blyant) på skjemaet, fyll inn detaljene og klikk **Save**.

Når et skjema er sendt inn, klikker du på **utskriftsikonet** ved siden av det for å skrive ut personens utfylte svar. Når personen har en enkelt innsending av et skjema, viser skjemaet **Submitted** med datoen over svarene.

Hvis en innsending havnet hos feil person, klikker du på ikonet **Change person** (to piler) ved siden av den for å flytte den til noen andre eller koble den fra. Se [Changing the Person on a Submission](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Skjemaer koblet til en persons profil bruker skjematypen **People**. Hvis du trenger et frittstående skjema (for eksempel en påmelding til et arrangement), se alternativet [Stand Alone form option](../forms/creating-forms.md) i veiledningen for skjemaer.
:::

:::tip
Hvis du bare trenger å spore en eller to ekstra opplysninger om personer -- en dato, et tall, et ja/nei-svar -- bruk [Custom Fields](../settings/custom-fields.md) i stedet for et skjema. De er raskere å fylle ut og kan søkes direkte i Advanced Search.
:::

## Administrere husstander {#managing-households}

Husstander lar deg koble familiemedlemmer sammen. Dette er spesielt nyttig for [innsjekking](../attendance/check-in.md), der en forelder kan sjekke inn alle barna sine samtidig.

1. På en persons profil klikker du på **Edit** ved siden av overskriften **Household** til venstre.
2. Redigeringsverktøyet for husstanden åpnes. Velg **household role** for den nåværende personen (f.eks. Head, Spouse, Child eller Other).
3. Klikk på **Add**-ikonet for å legge til et annet husstandsmedlem.
4. Under **Add Household Member** skriver du personens navn i søkefeltet og trykker **Enter** eller klikker søkeikonet. (Før du skriver, vises en kort liste med **Recent people** -- personene du nylig valgte i et personsøk, og deretter de nyeste personene i B1.)
5. Når personen dukker opp i resultatene, klikker du på navnet eller add-ikonet ved siden av. Søket forblir åpent med de samme resultatene, så du kan legge til flere familiemedlemmer fra ett søk på etternavnet. Personer som allerede er i husstanden, utelates fra resultatene.
6. Velg husstandsrollen til hvert nytt medlem, og klikk **Save** for å fullføre oppsettet av husstanden. Ingenting lagres før du klikker **Save**.

Hvis personen ikke finnes i B1 ennå, klikker du på **Add New Person** under søket i stedet. I tillegg til navn, tittel, e-post og mobilnummer ber dialogen om **Household Role** (Head, Spouse, Child eller Other). Den nye personen opprettes og plasseres i denne husstanden med den rollen. Klikk **Save** for å fullføre.

:::info Hva husstandsrollene styrer
Den som har rollen **Hovedperson** eller **Ektefelle** kan handle på vegne av husstandsmedlemmer med rollen **Barn** i B1-appen: svare på [tjenesteforespørslene deres](../../b1-church/plans/viewing-plans.md#your-childs-schedule), angi blokkeringsdatoene deres og se oppgavene deres. De får også barnets tjenesteforespørsler og påminnelser. Dette stopper når barnets fødselsdato viser at de er 18, og gjelder aldri en Hovedperson eller Ektefelle hvis fødselsdato viser at de er under 18. Sjekk rollene hvis en forelder ikke ser barnet sitt, eller hvis noen ikke skal ha denne tilgangen.
:::

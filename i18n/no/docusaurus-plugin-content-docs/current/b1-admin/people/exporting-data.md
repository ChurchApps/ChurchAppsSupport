---
title: "Eksportere data"
description: "Eksporter personer til CSV, medlemslister for grupper eller en fullstendig sikkerhetskopi av B1-databasen fra B1 Admin, og se hva B1-sikkerhetskopifilen inneholder."
---

# Eksportere data

<div class="article-intro">

B1 Admin lar deg eksportere kirkedataene dine, slik at du kan bruke dem i regneark, dele dem med teamet ditt eller ta en sikkerhetskopi. Enten du trenger en rask liste med navn og e-postadresser, eller en fullstendig databaseeksport, finnes det alternativer som passer behovet ditt.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å se dataene du vil eksportere. Se [Roller og tillatelser](roles-permissions.md) hvis du er usikker på tilgangsnivået ditt.
- For en fullstendig databaseeksport trenger du tilgang til området **Innstillinger**.

</div>

## Eksportere fra siden Personer {#exporting-from-the-people-page}

Den raskeste måten å eksportere katalogen din på er direkte fra siden **Personer**:

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **Personer**, og klikk på **Personer**.
2. Bruk søkefeltet eller filtrene for å snevre inn resultatene du vil eksportere (eller la det være ufiltrert for å eksportere alle). Se [Søke etter personer](searching-people.md) for tips om filtrering.
3. Klikk på knappen **Eksporter** i sidetoppen på siden Personer.
4. En CSV-fil med navnet `people.csv` lastes ned til datamaskinen din. Den inneholder personene som nå er i resultatene dine, med navn, kontaktinformasjon, adresse, klassetrinn og skole, og andre standardfelt. Hvis du ikke har søkt, inneholder eksporten hele katalogen din, selv når siden bare viser den første delen av den.

Hvis **Has Login**, **Login Email** eller **Login Created** [kolonnene](searching-people.md#customizing-columns) er avkrysset på siden People, inkluderer filen dem også.

Filen har også én kolonne for hvert av menighetens [egendefinerte felt](../settings/custom-fields.md), plassert etter standardkolonnene og med feltets navn som overskrift:

- Tekst og tall vises slik de ble registrert, datoer som en kort dato, ja/nei-felt som *Yes* eller *No*, og flervalgsfelt som etikettene til alternativet.
- Cellen er tom for alle som ikke har en verdi, og et felt som ingen har fylt ut, får fortsatt sin kolonne.
- Et egendefinert felt med samme navn som en standardkolonne får teksten (custom) lagt til i overskriften. For eksempel eksporteres et egendefinert felt som heter *Grade*, som *Grade (custom)*.
- En verdi som starter med `=` eller `@`, eller med `+` eller `-` når den ikke er et tall, får et enkelt anførselstegn (`'`) foran seg, slik at Excel og Google Sheets viser den som tekst i stedet for å kjøre den som en formel. Telefonnumre som *+1 555 0100* endres ikke. De andre **Export**-knappene i B1 Admin gjør det samme.
- Hvis B1 ikke kan laste verdiene til et felt, utelates kolonnen, og du ser *Some custom fields could not be loaded and were left out of the export.*

:::tip
Eksporten inneholder alle i de nåværende resultatene dine. Kjør et søk, last inn en [lagret liste](./lists.md), eller bruk **Avansert** søk først for å eksportere akkurat de personene du trenger.
:::

## Fullstendig dataeksport fra Innstillinger {#full-data-export-from-settings}

For en fullstendig eksport av alle B1-dataene dine (ikke bare personer), bruk eksportverktøyet i Innstillinger:

1. I Hurtigmenyen velger du **Innstillinger > Innstillinger**.
2. Klikk på lenken **Import/eksport** under kirkens navn øverst i den venstre innstillingsmenyen.
3. Under **Choose a data source**, klikk på kortet **B1 Database**. Velg **Hosted B1** eller din egen server, logg inn hvis du blir bedt om det, og klikk på **Load this church's data**.
4. Gå gjennom forhåndsvisningen av dataene og klikk på **Fortsett til mål**.
5. Under **Data to include**, la alle avkryssingsboksene være avkrysset for en fullstendig sikkerhetskopi.
6. Under **Send it to**, klikk **B1 Backup**, og klikk deretter **Start Export**.
7. Følg fremdriften til alle trinnene er ferdige.
8. Sikkerhetskopien lastes ned automatisk som én fil med navn etter datoen, for eksempel `B1Backup-2026-12-24.sqlite`. Se etter den i nedlastingsmappen din.

:::warning
Sikkerhetskopifilen er ikke kryptert. Den inneholder kontaktopplysninger, gaveregistreringer og eventuelle konfidensielle notater du kan lese. Oppbevar den like forsiktig som gaveregistrene dine.
:::

### Hva sikkerhetskopien inneholder {#b1-backup-contents}

- personer (med bilder) og husstander, inkludert kontakter for henting i husstander
- notater om personer
- kampuser, gudstjenester og gudstjenestetider
- grupper og gruppemedlemmer
- bilder for grupper, hentekontakter og skjemaer
- fond og gaver, inkludert gaver fordelt på flere fond
- kampanjer og løfter
- gjentakende gaver, kun som en oversikt
- oppmøte
- skjemaer, spørsmål, innsendinger og svar
- egendefinerte felt og verdiene deres
- lagrede personlister

Den inneholder ikke innloggingsdata, roller, lagrede betalingsmetoder, kirke- og betalingsinnstillinger, meldinger, planer og tjenesteplaner, oppgaver, kalendere, nettstedssider, opplastede filer, arkiverte grupper og skjemaer, eller private lister laget av andre.

**Sikkerhetskopien inneholder bare det du har tillatelse til å se.** Hvis rollen din ikke dekker noe, lister B1 Transfer det under **Left out** før du eksporterer, og igjen når filen åpnes. For en fullstendig sikkerhetskopi må noen med full tilgang lage den. Et bilde som ikke kan lastes ned, hoppes over og noteres i filen.

### Gjenopprette en sikkerhetskopi {#restoring-a-backup}

Velg **B1 Backup** som kilde og **B1 Database** som mål (se [Importere data](./importing-data.md)). Husstander, kontakter for henting og lagrede lister gjenskapes sammen med personene. Filtrene for lagrede lister peker til de gjenopprettede gruppene, fondene, kampusene og egendefinerte feltene. Noen ting kommer tilbake på en annen måte:

- **Gjentakende gaver** importeres aldri. Eksisterende planer fortsetter å kjøre hos betalingsleverandøren. Givere som flytter til en ny menighetskonto eller leverandør, må sette opp gaven sin på nytt.
- **Notater** gjenopprettes under navnet til personen som gjør importen, med den opprinnelige forfatteren og datoen på første linje.

:::info
Eksporter laget før 23. desember 2026 var zip-filer med CSV-filer. Du kan fortsatt gjenopprette dem ved å velge **B1 Import Zip** som kilde.
:::

### Få regneark i stedet {#getting-spreadsheets-instead}

Sikkerhetskopien er en databasefil, så Excel og Google Sheets kan ikke åpne den. For filer du kan åpne i et regneark, velg **Breeze Export Zip** (personer, tagger og gaver), **Tithe.ly Export** (personer, grupper og gaver), eller **CCB / Pushpay Export** (personer og gaver) under **Send it to**. Hvis du bare trenger personer, [eksporter fra People-siden](#exporting-from-the-people-page).

## Eksportere én persons registrering {#exporting-one-persons-record}

Profilen til en person har to eksporthandlinger i raden med lenker under husstanden, ved siden av **Workflow** og **Merge**. De gjør forskjellige jobber:

### Export (detaljer og skjemasvar som CSV)

**Export** lager et regneark med detaljene til én person, pluss svarene vedkommende har gitt på [skjemaene for personer](../forms/creating-forms.md) dine. Den vises for ansatte som kan redigere eller administrere skjemaer.

1. Åpne personens registrering og klikk på **Export** under husstanden.
2. Dialogen **Export** lister alle skjemaene for personer som personen har sendt inn. Under **Forms** fjerner du haken for skjemaer du vil utelate, eller bruker **All Forms** for å veksle dem alle. Tabellen til høyre viser en forhåndsvisning av hver **Form**, **Question** og **Answer** som tas med; skriv i **Search** for å finne et spørsmål eller svar, og brikkene over tabellen teller *matching responses* og *forms selected*.
3. Klikk på **Export**. Hvis du fjernet haken for alle skjemaene, står det **Export without forms** på knappen, og filen inneholder bare personopplysningene.

Nedlastingen får navn etter personen (for eksempel `Jane_Smith_details.csv`). Den starter med en seksjon **Person** -- visningsnavn, fornavn, mellomnavn, etternavn og kallenavn, e-post, merknader for navneskilt, giverens nummer, medlemsstatus, kjønn, sivilstand, fødselsdato, jubileum, adresse, hjemme-, jobb- og mobiltelefon (med eventuelle linjenumre), og om personen er skjult fra medlemskatalogen -- etterfulgt av én seksjon per skjema med en rad for hvert spørsmål og svaret på det. Overskrifts- og betalingsspørsmål utelates. Svar med ja/nei står som *Yes* eller *No*, og datoer skrives som korte datoer.

### Export Data (det B1 har lagret, som JSON) {#export-data-what-b1-holds-as-json}

**Export Data** laster ned én JSON-fil med dataene som er lagret om personen på tvers av B1: registreringen, husstanden, gruppemedlemskap, oppmøte, gaver, notater, dokumenter og skjemainnsendinger. Den er ment for innsynsforespørsler etter GDPR, og for å gi et medlem en fullstendig kopi av dataene sine. Private meldinger er ikke med, fordi bare personene i en samtale kan lese dem. Den vises bare for **Domain Admins**, og den samme knappen **Export Data** finnes også i delen **Data Management** i personens redigeringsskjema. Filen får navnet `person-data-<id>.json`. Se [Bruke verktøyene for datahåndtering](../settings/data-security.md#using-the-data-management-tools).

:::tip
Bruk **Export** når en teamleder trenger en persons påmelding eller innsamlingssvar i et regneark. Bruk **Export Data** når personen selv ber om sine data.
:::

## Eksportere gruppedata {#exporting-group-data}

Du kan også eksportere medlemslister for enkeltgrupper. Fra siden **Grupper** åpner du en gruppe og klikker på **nedlastingsikonet** for å eksportere medlemslisten til gruppen. Se [Gruppemedlemmer](../groups/group-members.md) for flere detaljer.

:::info
Eksporterte CSV-filer fungerer med alle store regnearkprogrammer, inkludert Microsoft Excel, Google Sheets og Apple Numbers.
:::

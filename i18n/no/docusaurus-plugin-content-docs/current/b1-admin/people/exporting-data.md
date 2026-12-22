---
title: "Eksportere data"
description: "Eksporter personer til CSV, medlemslister for grupper eller en fullstendig sikkerhetskopi av B1-databasen fra B1 Admin, og se hva B1-eksportzipen inneholder."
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

Filen har også én kolonne for hvert av menighetens [egendefinerte felt](../settings/custom-fields.md), plassert etter standardkolonnene og med feltets navn som overskrift:

- Tekst og tall vises slik de ble registrert, datoer som en kort dato, ja/nei-felt som *Yes* eller *No*, og flervalgsfelt som etikettene til alternativet.
- Cellen er tom for alle som ikke har en verdi, og et felt som ingen har fylt ut, får fortsatt sin kolonne.
- Et egendefinert felt med samme navn som en standardkolonne får teksten (custom) lagt til i overskriften. For eksempel eksporteres et egendefinert felt som heter *Grade*, som *Grade (custom)*.
- Hvis B1 ikke kan laste verdiene til et felt, utelates kolonnen, og du ser *Some custom fields could not be loaded and were left out of the export.*

:::tip
Eksporten inneholder alle i de nåværende resultatene dine. Kjør et søk, last inn en [lagret liste](./lists.md), eller bruk **Avansert** søk først for å eksportere akkurat de personene du trenger.
:::

## Eksportere én persons registrering {#exporting-one-persons-record}

Profilen til en person har to eksporthandlinger i raden med lenker under husstanden, ved siden av **Workflow** og **Merge**. De gjør forskjellige jobber:

### Export (detaljer og skjemasvar som CSV)

**Export** lager et regneark med detaljene til én person, pluss svarene vedkommende har gitt på [skjemaene for personer](../forms/creating-forms.md) dine. Den vises for ansatte som kan redigere eller administrere skjemaer.

1. Åpne personens registrering og klikk på **Export** under husstanden.
2. Dialogen **Export** lister alle skjemaene for personer som personen har sendt inn. Under **Forms** fjerner du haken for skjemaer du vil utelate, eller bruker **All Forms** for å veksle dem alle. Tabellen til høyre viser en forhåndsvisning av hver **Form**, **Question** og **Answer** som tas med; skriv i **Search** for å finne et spørsmål eller svar, og brikkene over tabellen teller *matching responses* og *forms selected*.
3. Klikk på **Export**. Hvis du fjernet haken for alle skjemaene, står det **Export without forms** på knappen, og filen inneholder bare personopplysningene.

Nedlastingen får navn etter personen (for eksempel `Jane_Smith_details.csv`). Den starter med en seksjon **Person** -- visningsnavn, fornavn, mellomnavn, etternavn og kallenavn, e-post, merknader for navneskilt, giverens nummer, medlemsstatus, kjønn, sivilstand, fødselsdato, jubileum, adresse, hjemme-, jobb- og mobiltelefon (med eventuelle linjenumre), og om personen er skjult fra medlemskatalogen -- etterfulgt av én seksjon per skjema med en rad for hvert spørsmål og svaret på det. Overskrifts- og betalingsspørsmål utelates. Svar med ja/nei står som *Yes* eller *No*, og datoer skrives som korte datoer.

### Export Data (alt B1 har lagret, som JSON)

**Export Data** laster ned én JSON-fil med alle dataene som B1 har lagret om personen: registreringen, husstanden, gruppemedlemskap, oppmøte, gaver, notater, dokumenter og skjemainnsendinger. Den er ment for innsynsforespørsler etter GDPR, og for å gi et medlem en fullstendig kopi av dataene sine. Den vises for ansatte som kan redigere personer, og den samme knappen **Export Data** finnes også i delen **Data Management** i personens redigeringsskjema. Filen får navnet `person-data-<id>.json`. Se [Bruke verktøyene for datahåndtering](../settings/data-security.md#using-the-data-management-tools).

:::tip
Bruk **Export** når en teamleder trenger en persons påmelding eller innsamlingssvar i et regneark. Bruk **Export Data** når personen selv ber om sine data.
:::

## Fullstendig dataeksport fra Innstillinger {#full-data-export-from-settings}

For en fullstendig eksport av alle B1-dataene dine (ikke bare personer), bruk eksportverktøyet i Innstillinger:

1. I Hurtigmenyen velger du **Innstillinger > Innstillinger**.
2. Klikk på lenken **Import/eksport** under kirkens navn øverst i den venstre innstillingsmenyen.
3. Under **Choose a data source**, klikk på kortet **B1 Database**.
4. Gå gjennom forhåndsvisningen av dataene og klikk på **Fortsett til mål**.
5. Under **Send it to**, klikk på **B1 Export Zip**, og klikk deretter på **Start Export**.
6. Følg fremdriften til alle elementer viser grønne haker.
7. Eksportfilen lastes ned automatisk. Se etter filen `B1Export` i nedlastingsmappen din.
8. Pakk ut filen for å få tilgang til de enkelte CSV-filene (for eksempel `people.csv`), som du kan åpne i Excel, Google Sheets eller Numbers.

:::info
B1-eksport-zipen er en fullstendig sikkerhetskopi av kirkedataene dine. Den inneholder:

- personer (med bilder) og husstander, inkludert kontakter for henting i husstander
- kampuser, gudstjenester og gudstjenestetider
- grupper og gruppemedlemmer
- fond og gaver, inkludert gaver fordelt på flere fond
- oppmøte
- skjemaer, spørsmål, innsendinger og svar
- egendefinerte felt og verdiene deres
- lagrede personlister

Hvis et personbilde ikke kan lastes ned eller leses under eksporten, hoppes bildet over, og eksporten fortsetter uten det. Hvis en annen del av dataene dine ikke kan leses, viser B1 Transfer en feilmelding i stedet for å lage en ufullstendig sikkerhetskopi.

For å gjenopprette den velger du **B1-import-zip** som kilde og **B1-database** som mål (se [Importere data](./importing-data.md)). Husstander, kontakter for henting og lagrede lister gjenskapes sammen med personene. Filtrene for lagrede lister peker til de gjenopprettede gruppene, fondene, kampusene og egendefinerte feltene.
:::

## Eksportere gruppedata {#exporting-group-data}

Du kan også eksportere medlemslister for enkeltgrupper. Fra siden **Grupper** åpner du en gruppe og klikker på **nedlastingsikonet** for å eksportere medlemslisten til gruppen. Se [Gruppemedlemmer](../groups/group-members.md) for flere detaljer.

:::info
Eksporterte CSV-filer fungerer med alle store regnearkprogrammer, inkludert Microsoft Excel, Google Sheets og Apple Numbers.
:::

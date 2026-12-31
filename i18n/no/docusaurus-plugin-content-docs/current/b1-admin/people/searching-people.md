---
title: "Søke etter personer"
description: "Søk i B1 Admins personkatalog etter navn, sorter og velg kolonner i tabellvisningen, lag filtre med Advanced Search, og eksporter treff til CSV."
---

# Søke etter personer

<div class="article-intro">

Siden **People** viser menighetens katalog som en søkbar liste over husstander, eller som en sorterbar tabell med enkeltpersoner. Du kan raskt finne hvem som helst i menigheten, velge hvilken informasjon som vises, og eksportere resultatene. Effektivt søk er avgjørende for den daglige administrasjonen av menigheten, for eksempel oppfølging av besøkende, klargjøring av kontaktlister og vedlikehold av medlemsposter.

</div>

## Opplæringsvideo

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å se personer. Se [Roller og tillatelser](roles-permissions.md) hvis du er usikker på tilgangsnivået ditt.
- Menighetskatalogen din bør ha personer i seg. Hvis du ikke har lagt til noen ennå, se [Legge til personer](adding-people.md) eller [Importere data](importing-data.md).

</div>

## Husstander og tabellvisninger

Siden People viser katalogen din etter **husstand**, gruppert alfabetisk. Hver rad viser husstandens bilder, navnet (for eksempel "The Smith Family") og navnene på alle i husstanden. Klikk på en husstand for å åpne profilen til husstandens overhode, eller klikk på et medlems navn for å åpne den personen. Et antall over listen viser hvor mange husstander og personer som vises.

Bruk bryteren **View as** over listen for å bytte mellom **Households** og **Table**. Visningen **Table** lister én person per rad, og er der du kan sortere og velge kolonner (se nedenfor). B1 husker valget ditt på denne enheten.

I visningen **Table** vises hver persons medlemsstatus under navnet. Hver av de syv statusene har sin egen farge, den samme som brukes på personens profil. Alle med husstandsrollen **Child** får også en merkelapp **Child** ved siden av statusen. For å merke noen som barn, sett rollen deres i [husstandspanelet](./adding-people.md#managing-households) på profilen deres.

Som standard laster siden den første delen av katalogen. Hvis du har flere personer, klikker du på **Show All Members** under listen for å laste alle.

### Inaktive og avdøde personer

Personer med medlemsstatus **Inactive** eller **Deceased** holdes utenfor siden People som standard, slik at listen viser personene du jobber med i dag. For å se dem slår du på **Include inactive and deceased** ved siden av bryteren **View as**. B1 husker denne innstillingen på denne enheten.

Når et søk utelater samsvarende inaktive eller avdøde personer, står det en linje over resultatene som sier det, for eksempel **3 inactive or deceased people also match**. Klikk **Show** for å inkludere dem. Et søk eller en lagret liste som filtrerer på medlemsstatus selv, for eksempel en liste med **Inactive**, viser alltid statusene den ber om.

## Hurtigsøk

Boksen **Find a household or person** øverst på siden People lar deg finne medlemmer i sanntid:

1. Klikk på **søkeboksen** øverst på siden People.
2. Begynn å skrive et navn.
3. Resultatene filtreres automatisk mens du skriver (det er en kort forsinkelse på omtrent et halvt sekund, slik at søket ikke kjøres for hvert tastetrykk).
4. Listen under oppdateres og viser bare de samsvarende resultatene.

Klikk **Clear** (under søkeboksen) for å tilbakestille søket og vise hele katalogen igjen.

:::tip
Du trenger ikke trykke Enter. Søket kjøres automatisk etter at du har sluttet å skrive.
:::

## Sortere resultater

I visningen **Table** er personer listet etter etternavn, deretter fornavn. Du kan sortere katalogen på en annen måte ved å klikke på en kolonneoverskrift:

1. Klikk på en **kolonneoverskrift** (for eksempel **Name** eller **Email**) for å sortere etter den kolonnen.
2. Klikk på den samme overskriften igjen for å reversere sorteringsrekkefølgen.

Første klikk sorterer kolonnen stigende (A til Å, yngst til eldst, tidligste dato først), og pilen ved siden av overskriften viser retningen. Personer uten verdi i den kolonnen listes alltid sist. Dette gjør det enkelt å finne personer alfabetisk, etter alder eller etter en annen synlig kolonne. B1 husker sorteringen på denne enheten, så tabellen forblir sortert på samme måte etter at du oppdaterer siden eller kommer tilbake senere.

## Tilpasse kolonner {#customizing-columns}

Ikke all informasjon trenger å være synlig samtidig. Du kan velge hvilke kolonner som vises i tabellen:

1. Klikk på ikonet **Select columns** i sidehodet for People. (Kolonner gjelder for visningen **Table**, så når du krysser av en kolonne, bytter siden også til visningen **Table**.)
2. Kryss av eller av for kolonner for å vise eller skjule dem. Fanen **Standard** tilbyr:
   - **Photo** og **Display Name** (vises som standard)
   - **Last Name**, **First Name** og **Middle Name**
   - **Address**, **City**, **State/Province** og **Zip/Postal**
   - **Primary Email** og **Primary Phone** (mobilnummeret, eller hjemme- eller jobbnummeret når det ikke finnes et mobilnummer)
   - **Birth Date**, **Birthday (No Year)** og **Age**
   - **Gender**, **Grade**, **School**, **Membership Status**, **Donor Number**, **Campus**, **Marital Status** og **Anniversary**
   - **Name Tag Notes**
   - **Date Added** -- når personens post ble opprettet
   - **Has Login**, **Login Email** og **Login Created** -- om personen har en B1-konto, e-postadressen de logger inn med, og datoen de opprettet kontoen, som kan være tidligere enn dagen de ble med i menigheten din (vises bare hvis du kan se personer)
   - **Delete Option** -- legger til et slettikon på hver rad (tilbys bare hvis du kan redigere personer)
   **Donor Number** er ikke krysset av som standard. Slå den på hvis menigheten din nummererer sine givere, og klikk på overskriften for å sortere etter den.
3. Tabellen oppdateres umiddelbart for å vise valgene dine. Klikk **Done** (eller **Close**) for å lukke dialogen **Select Columns**. B1 husker kolonnene dine på denne enheten.

### Vise egendefinerte felt som kolonner {#showing-custom-fields-as-columns}

Kolonnevelgeren har to faner: **Standard** holder de innebygde kolonnene listet over, og **Custom** holder menighetens [egendefinerte felt](../settings/custom-fields.md) sammen med spørsmålene fra eventuelle skjemaer for personer. Kryss av et egendefinert felt på fanen **Custom** for å legge det til som kolonne, og hver persons verdi for feltet vises i tabellen. Verdier vises på samme måte som på personens profil: ja/nei-felt viser *Yes* eller *No*, flervalgsfelt viser etiketten til alternativet, og datoer vises som korte datoer. Personer uten verdi for feltet viser en tom celle.


## Eksportere søkeresultater

Du kan laste ned gjeldende søkeresultater som en CSV-fil når som helst:

1. Bruk eventuelle søk eller filtre du ønsker.
2. Klikk på knappen **Export** i sidehodet for People.
3. En CSV-fil lastes ned til datamaskinen din, klar til å åpnes i Excel, Google Sheets eller et hvilket som helst regneark.

For mer informasjon om eksport, se [Eksportere data](./exporting-data.md).

:::tip
For mer avanserte spørringer -- for eksempel å finne alle som ikke har møtt opp de siste tre månedene -- prøv funksjonen [AI Search](./ai-search.md), som lar deg søke med spørsmål i vanlig språk.
:::

## Advanced Search {#advanced-search}

Advanced Search lar deg lage presise filtre ved å kombinere betingelser. Åpne den ved å klikke på **Advanced** under søkeboksen på siden People, utvid deretter en kategori og kryss av feltene du vil filtrere på (du kan klikke på feltets navn eller avkrysningsboksen), og velg en operator og verdi for hvert felt. Kategoriene inkluderer **Names**, **Demographics** (inkludert **Grade** og **School**), **Contact Information**, **Membership & Groups** (medlemsstatus, campus, dato lagt til, has login, gruppemedlemskap og gruppekategori), **Activity** (gaver og oppmøte) og **Custom Fields**.

Det finnes ingen søkeknapp: resultatene oppdateres automatisk omtrent et halvt sekund etter at du endrer et filter, og personene må samsvare med alle filtrene du har krysset av. Filtrene du har slått på, vises som brikker over kategoriene. Klikk på **x** på en brikke for å fjerne det filteret, eller **Clear All** for å fjerne alle. Klikk på **Advanced** igjen for å skjule panelet.

**Membership Status** lar deg velge flere statuser samtidig. Velg **is any of** for å finne personer med noen av de avkryssede statusene (for eksempel Members og Regular Attendees sammen), eller **is none of** for å finne alle unntatt disse statusene (for eksempel alle som ikke er Visitor). **Grade** fungerer på samme måte, med **is any of** / **is none of** og en liste over klassetrinn. **School** er et tekstfilter.

**Group Category** (under **Membership & Groups**, rett etter **Group Member**) finner alle i en gruppe i en kategori. Velg en kategori, for eksempel Homegroups, med **is member of**, eller bruk **is not member of** for å finne personer som ikke er i noen av disse gruppene. Den vises bare hvis du kan se gruppemedlemmer, og menighetens grupper har kategorier. Tjeneste-team vises ikke som kategorier.

**Birth Month** og **Anniversary Month** har et alternativ **This month**. En [lagret liste](./lists.md) som bruker det, følger alltid kalenderen, slik at en liste "Birthdays this month" viser desembers bursdager i desember uten å bli redigert.

For å finne nye personer åpner du **Membership & Groups** og krysser av for **Date Added**. Det starter på **in the last N days** med 30 utfylt, slik at du kan finne alle som er lagt til den siste måneden med ett klikk. Endre antall dager, eller bytt til *equals / after / before* for å velge en dato. **Birth Date** og **Anniversary** tilbyr også **in the last N days**. Date Added registreres bare for personer opprettet siden slutten av oktober 2026. Personer lagt til tidligere har ingen dato, så dette filteret finner dem ikke.

**Has Login** (under **Membership & Groups**) finner personer som har en B1-konto (**Yes**) eller som ikke har en ennå (**No**). Lagre **No**-søket som en [liste](./lists.md) for å holde oversikt over hvem som fortsatt trenger en invitasjon. Det vises bare hvis du kan se personer.

### Finne personer som ikke har gitt

Under **Activity** krysser du av for **Member Donations** og klikker **Configure**. I boksen **Type** velger du:

- **has donated (in general)** eller **has donated to** (velg et **Fund**) for å finne givere, eller
- **has not donated (in general)** eller **has not donated to** (velg et **Fund**) for å finne personer uten gaver i perioden.

Angi datoene **From** og **To**, og klikk **Save**. Filterbrikken viser *Not donated: ...* for valgene "has not". Du kan lagre det som en levende [liste](./lists.md), for eksempel "Regular attendees who haven't given this year." **Member Donations** vises bare for ansatte som kan se gaver.

Kategorien **Custom Fields** lister menighetens [egendefinerte felt](../settings/custom-fields.md) -- personfeltene menigheten definerer i en [tilpasningspakke](../settings/customizations.md) for å spore sin egen informasjon (for eksempel en utløpsdato for bakgrunnssjekk). Operatorene som tilbys, samsvarer med typen til hvert felt: tekstfelt støtter *contains / equals / starts with / ends with*, tallfelt støtter sammenligningsoperatorene, datofelt støtter *equals / after / before*, og ja/nei- og flervalgsfelt lar deg velge en verdi. Ethvert felt du kan filtrere på her, kan lagres som en levende [liste](./lists.md).

## Mulige duplikater {#possible-duplicates}

Ansatte som kan redigere personer, ser knappen **Possible duplicates** i raden med lagrede lister, ved siden av **Everyone**. Klikk på den for å se par av poster som kan være samme person. B1 lister to personer som mulige duplikater når de har samme fornavn og samme e-post eller telefonnummer, eller samme fornavn, etternavn og fødselsdato. (En delt hjemmetelefon eller e-post alene er ikke nok, slik at ektefeller og barn ikke listes.)

Hvert par viser begge personenes navn, e-post, telefon, fødselsdato og datoen de ble **Added**, pluss hva de samsvarte på (for eksempel *Same email, phone*). Klikk på et navn for å åpne personens post.

1. Klikk på **Merge** ved siden av et par.
2. Dialogen for sammenslåing åpnes, med posten som ble lagt til først satt som den du beholder (hvis ett av paret er din egen post, beholdes din i stedet).
3. Løs eventuelle felt der de to postene er forskjellige, og klikk deretter **Confirm**.

Sammenslåing flytter alt fra den andre posten over til den du beholder. Listen lastes på nytt når sammenslåingen er ferdig. Hvis det ikke finnes noen par, står det "No possible duplicates found" på siden. Klikk på **Everyone** for å gå tilbake til katalogen din.

:::tip
Etter en stor [import](./importing-data.md), sjekk **Possible duplicates** for å fange opp personer som kom inn to ganger. For å stoppe nye duplikater etter hvert som de legges til, se [Duplicate Warnings](./adding-people.md#duplicate-warnings).
:::

## Lagre søk som lister

Etter at du har kjørt et søk som gir minst én person, vises knappen **Save as List** i sidehodet for People (for ansatte som kan redigere personer). Klikk på den for å lagre gjeldende spørring under et navn og en eventuell kategori, slik at du kan laste den på nytt raskt i fremtidige økter. Se [Lagrede lister](./lists.md) for fullstendige detaljer.

---
title: "Søke etter personer"
description: "Søk i personkatalogen din i B1 Admin på navn, sorter og velg kolonner i tabellvisningen, lag filtre med avansert søk, og eksporter treff til CSV."
---

# Søke etter personer

<div class="article-intro">

Siden **Personer** viser kirkekatalogen din som en søkbar liste over husstander, eller som en sorterbar tabell over enkeltpersoner. Du kan raskt finne hvem som helst i menigheten din, tilpasse hvilken informasjon som vises, og eksportere resultatene dine. Effektivt søk er avgjørende for daglig kirkeadministrasjon, som oppfølging av besøkende, klargjøring av kontaktlister og vedlikehold av medlemsposter.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="7Y-tN9RmnDQ" title="Søke etter personer og lage lister i B1" next="Egendefinerte felt, masseredigering og eksport i B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å se personer. Se [Roller og tillatelser](roles-permissions.md) hvis du er usikker på tilgangsnivået ditt.
- Kirkekatalogen din bør ha personer i seg. Hvis du ikke har lagt til noen ennå, se [Legge til personer](adding-people.md) eller [Importere data](importing-data.md).

</div>

## Husstands- og tabellvisninger {#households-and-table-views}

Siden Personer lister katalogen din etter **husstand**, gruppert alfabetisk. Hver rad viser husstandens bilder, navnet (for eksempel «Familien Hansen») og navnene til alle i den. Klikk på en husstand for å åpne profilen til husstandens hovedperson, eller klikk på navnet til et medlem for å åpne den personen. Et antall over listen viser hvor mange husstander og personer som vises.

Bruk bryteren **Vis som** over listen for å bytte mellom **Husstander** og **Tabell**. Visningen **Tabell** lister én person per rad, og det er her du kan sortere og velge kolonner (se nedenfor). B1 husker valget ditt på den enheten.

I visningen **Tabell** vises hver persons medlemsstatus under navnet. Hver av de sju statusene har sin egen farge, den samme som brukes på personens profil. Alle som har husstandsrollen **Barn**, viser også en merkelapp **Barn** ved siden av statusen. For å merke noen som barn, sett rollen deres i [husstandspanelet](./adding-people.md#managing-households) på profilen deres.

Som standard laster siden den første delen av katalogen din. Hvis du har flere personer, klikker du på **Vis alle medlemmer** under listen for å laste alle.

## Hurtigsøk {#quick-search}

Boksen **Finn en husstand eller person** øverst på siden Personer lar deg finne medlemmer i sanntid:

1. Klikk i **søkeboksen** øverst på siden Personer.
2. Begynn å skrive et navn.
3. Resultatene filtreres automatisk mens du skriver. Det er en kort forsinkelse på omtrent et halvt sekund, slik at søket ikke kjøres på hvert tastetrykk.
4. Listen under oppdateres og viser bare de treffende resultatene.

Klikk på **Tøm** (under søkeboksen) for å nullstille søket og vise hele katalogen din igjen.

:::tip
Du trenger ikke trykke Enter. Søket kjøres automatisk etter at du slutter å skrive.
:::

## Sortere resultater {#sorting-results}

I visningen **Tabell** listes personer etter etternavn, deretter fornavn. Du kan sortere katalogen på en annen måte ved å klikke på en hvilken som helst kolonneoverskrift:

1. Klikk på en **kolonneoverskrift** (for eksempel **Navn** eller **E-post**) for å sortere etter den kolonnen.
2. Klikk på samme overskrift igjen for å reversere sorteringsrekkefølgen.

Det første klikket sorterer kolonnen stigende (A til Å, yngst til eldst, tidligste dato først), og pilen ved siden av overskriften viser retningen. Personer uten verdi i den kolonnen listes alltid sist. Det gjør det enkelt å finne personer alfabetisk, etter alder eller etter en annen synlig kolonne. B1 husker sorteringen på den enheten, så tabellen forblir sortert på samme måte etter at du laster siden på nytt eller kommer tilbake senere.

## Tilpasse kolonner {#customizing-columns}

Ikke all informasjon trenger å være synlig samtidig. Du kan velge hvilke kolonner som vises i tabellen:

1. Klikk på ikonet **Velg kolonner** i sidetoppen på siden Personer. (Kolonner gjelder for visningen **Tabell**, så når du krysser av for en kolonne, bytter siden også til visningen **Tabell**.)
2. Kryss av eller fjern avkrysningen for kolonner for å vise eller skjule dem. Fanen **Standard** tilbyr:
   - **Bilde** og **Visningsnavn** (vises som standard)
   - **Etternavn**, **Fornavn** og **Mellomnavn**
   - **Adresse**, **By**, **Fylke/provins** og **Postnummer**
   - **Primær e-post** og **Primær telefon** (mobilnummeret, eller hjemme- eller arbeidsnummeret når det ikke finnes mobil)
   - **Fødselsdato**, **Bursdag (uten år)** og **Alder**
   - **Kjønn**, **Klassetrinn**, **Skole**, **Medlemsstatus**, **Givernummer**, **Kampus**, **Sivilstatus** og **Bryllupsdag**
   - **Merknader til navneskilt**
   - **Dato lagt til**: når personens post ble opprettet
   - **Slettealternativ**: legger til et slettikon på hver rad (tilbys bare hvis du kan redigere personer)
   **Givernummer** er ikke avkrysset som standard. Slå det på hvis menigheten nummererer givere sine, og klikk på overskriften for å sortere etter det.
3. Tabellen oppdateres umiddelbart for å vise valgene dine. Klikk på **Ferdig** (eller **Lukk**) for å lukke dialogen **Velg kolonner**. B1 husker kolonnene dine på den enheten.

### Vise egendefinerte felt som kolonner {#showing-custom-fields-as-columns}

Kolonnevelgeren har to faner: **Standard** inneholder de innebygde kolonnene som er listet over, og **Egendefinert** inneholder kirkens [egendefinerte felt](../settings/custom-fields.md) sammen med spørsmålene fra eventuelle skjemaer for personer. Kryss av for et egendefinert felt på fanen **Egendefinert** for å legge det til som en kolonne, og hver persons verdi for det feltet vises i tabellen. Verdier vises på samme måte som på personens profil. Ja/nei-felt viser *Ja* eller *Nei*, flervalgsfelt viser etikettene til alternativene, og datoer vises som korte datoer. Personer uten verdi for feltet får en tom celle.


## Eksportere søkeresultater {#exporting-search-results}

Du kan laste ned de nåværende søkeresultatene dine som en CSV-fil når som helst:

1. Bruk de søkene eller filtrene du vil ha.
2. Klikk på knappen **Eksporter** i sidetoppen på siden Personer.
3. En CSV-fil lastes ned til datamaskinen din, klar til å åpnes i Excel, Google Sheets eller et hvilket som helst regnearkprogram.

For mer informasjon om eksport, se [Eksportere data](./exporting-data.md).

:::tip
For mer avanserte spørringer, som å finne alle som ikke har vært til stede de siste tre månedene, prøv funksjonen [AI-søk](./ai-search.md). Den lar deg søke med spørsmål på vanlig språk.
:::

## Avansert søk {#advanced-search}

Avansert søk lar deg lage presise filtre ved å kombinere betingelser. Åpne det ved å klikke på **Avansert** under søkeboksen på siden Personer. Utvid deretter en kategori og kryss av for feltene du vil filtrere på (du kan klikke på feltets navn eller på avkrysningsboksen), og velg en operator og en verdi for hvert felt. Kategoriene inkluderer **Navn**, **Demografi** (med **Klassetrinn** og **Skole**), **Kontaktinformasjon**, **Medlemskap og grupper** (medlemsstatus, kampus, dato lagt til, gruppemedlemskap og gruppekategori), **Aktivitet** (gaver og oppmøte) og **Egendefinerte felt**.

Det finnes ingen søkeknapp. Resultatene oppdateres automatisk omtrent et halvt sekund etter at du endrer et filter, og personer må treffe alle filtrene du har krysset av for. Filtrene du har slått på, vises som brikker over kategoriene. Klikk på **x** på en brikke for å fjerne det filteret, eller på **Tøm alle** for å fjerne alle. Klikk på **Avansert** igjen for å skjule panelet.

**Medlemsstatus** lar deg velge flere statuser samtidig. Velg **is any of** for å finne personer med en av de avkryssede statusene (for eksempel Medlemmer og Regelmessige deltakere sammen), eller **is none of** for å finne alle unntatt disse statusene (for eksempel alle som ikke er Besøkende). **Klassetrinn** fungerer på samme måte, med **is any of** / **is none of** og en liste over klassetrinn; **Skole** er et tekstfilter.

**Gruppekategori** (under **Medlemskap og grupper**, rett etter **Gruppemedlem**) finner alle i en gruppe i en kategori. Velg en kategori, for eksempel Hjemmegrupper, med **is member of**, eller bruk **is not member of** for å finne personer som ikke er i noen av disse gruppene. Den vises bare hvis du kan se gruppemedlemmer og menighetens grupper har kategorier. Tjenesteteam vises ikke som kategorier.

**Fødselsmåned** og **Bryllupsmåned** har et alternativ **This month**. En [lagret liste](./lists.md) som bruker det, følger kalenderen, slik at en liste med «Bursdager denne måneden» viser desembers bursdager i desember uten å bli redigert.

For å finne nye personer, åpne **Medlemskap og grupper** og kryss av for **Dato lagt til**. Den starter på **i de siste N dagene** med 30 fylt inn, slik at du kan finne alle som er lagt til den siste måneden med ett klikk. Endre antall dager, eller bytt til *er lik / etter / før* for å velge en dato. **Fødselsdato** og **Bryllupsdag** tilbyr også **i de siste N dagene**. Dato lagt til registreres bare for personer som er opprettet siden slutten av oktober 2026. Personer som ble lagt til tidligere, har ingen dato, så dette filteret finner dem ikke.

### Finne personer som ikke har gitt

Under **Aktivitet** krysser du av for **Member Donations** og klikker **Configure**. I boksen **Type** velger du:

- **has donated (in general)** eller **has donated to** (velg et **Fund**) for å finne givere, eller
- **has not donated (in general)** eller **has not donated to** (velg et **Fund**) for å finne personer uten gaver i perioden.

Angi datoene **From** og **To**, og klikk **Save**. Filterbrikken viser *Not donated: ...* for valgene «has not». Du kan lagre det som en levende [liste](./lists.md), for eksempel «Regelmessige deltakere som ikke har gitt i år». **Member Donations** vises bare for ansatte som kan se gaver.

Kategorien **Egendefinerte felt** lister kirkens [egendefinerte felt](../settings/custom-fields.md), de personfeltene menigheten definerer i en [tilpasningspakke](../settings/customizations.md) for å spore sin egen informasjon (for eksempel en utløpsdato for bakgrunnssjekk). Operatorene som tilbys, samsvarer med hvert felts type. Tekstfelt støtter *inneholder / er lik / begynner med / slutter med*, tallfelt støtter sammenligningsoperatorene, datofelt støtter *er lik / etter / før*, og ja/nei- og flervalgsfelt lar deg velge en verdi. Ethvert felt du kan filtrere på her, kan lagres som en levende [liste](./lists.md).

## Mulige duplikater {#possible-duplicates}

Ansatte som kan redigere personer, ser en knapp **Possible duplicates** på raden med lagrede lister, ved siden av **Everyone**. Klikk på den for å se par av poster som kan være samme person. B1 lister to personer som mulige duplikater når de har samme fornavn og samme e-post eller telefonnummer, eller samme fornavn, etternavn og fødselsdato. (Et delt hjemmetelefonnummer eller en delt e-post alene er ikke nok, så ektefeller og barn listes ikke.)

Hvert par viser begge personenes navn, e-post, telefon, fødselsdato og datoen de ble **Added**, pluss hva de matchet på (for eksempel *Same email, phone*). Klikk på et navn for å åpne personens post.

1. Klikk på **Merge** ved siden av et par.
2. Dialogen for sammenslåing åpnes, med posten som ble lagt til først satt som den som beholdes (hvis ett av paret er din egen post, beholdes din i stedet).
3. Løs eventuelle felt der postene er forskjellige, og klikk deretter **Confirm**.

Sammenslåing flytter alt fra den andre posten over til den du beholder. Listen lastes inn på nytt når sammenslåingen er ferdig. Hvis ingen par finnes, står det «No possible duplicates found». Klikk på **Everyone** for å gå tilbake til katalogen din.

:::tip
Etter en stor [import](./importing-data.md) bør du sjekke **Possible duplicates** for å fange opp personer som kom inn to ganger. For å stoppe nye duplikater etter hvert som de legges til, se [Advarsler om duplikater](./adding-people.md#duplicate-warnings).
:::

## Lagre søk som lister {#saving-searches-as-lists}

Etter at du har kjørt et søk som gir minst én person, vises en knapp **Lagre som liste** i sidetoppen på siden Personer (for ansatte som kan redigere personer). Klikk på den for å lagre den nåværende spørringen under et navn og en valgfri kategori, slik at du kan laste den umiddelbart i fremtidige økter. Se [Lagrede lister](./lists.md) for alle detaljer.

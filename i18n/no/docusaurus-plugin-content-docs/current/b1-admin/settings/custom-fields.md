---
title: "Egendefinerte felt"
description: "Registrer ekstra personopplysninger i B1 Admin, for eksempel utløpsdatoer for bakgrunnssjekk eller skjortestørrelser, med egendefinerte felt definert i en tilpasningspakke, og søk og filtrer på dem."
---

# Egendefinerte felt

<div class="article-intro">

**Egendefinerte felt** lar deg registrere din egen informasjon på hver personpost -- ting B1 ikke har et innebygd felt for, som en utløpsdato for bakgrunnssjekk, en T-skjortestørrelse eller status for dåpsundervisning. Du definerer personfelt i en [tilpasningspakke](./customizations.md), fyller inn en verdi på hver persons profil, og søker eller lager lister basert på dem. Dette erstatter den eldre løsningen med å lage et personskjema bare for å lagre ett enkelt stykke egendefinert data.

</div>

## Opplæringsvideo

<YouTube id="yUfDEbp2HQ4" title="Custom Fields, Bulk Editing, and Exporting in B1" next="Creating Groups and Adding Members in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Egendefinerte felt er flyttet til Tilpasninger
B1 Admin har ikke lenger en egen seksjon **Egendefinerte felt** i Innstillinger, så videoen viser en eldre skjermbilde. Personfelt defineres nå i seksjonen **Tilpasninger**, på samme måte som felt på grupper, fond, donasjoner og andre poster. Felt kirken din opprettet på den gamle skjermen ble flyttet over for deg, sammen med verdiene, til en pakke som heter **Egendefinerte personfelt**. Gamle lenker til **/settings/custom-fields** åpner seksjonen Tilpasninger.
:::

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Rediger kirkeinnstillinger** for å åpne Innstillinger, publisere tilpasningspakker og lagre listen over titler. Å fylle inn verdier på en person krever **Redigeringstillatelse** for **Personer**, og alle med visningstillatelse for Personer kan se verdiene. Se [Roller og tillatelser](./roles-permissions.md).
- Bestem hva du vil registrere og hvilken type som passer best (tekst, et tall, en dato, et ja/nei-svar eller en valgliste) før du begynner.

</div>

## Åpne Tilpasninger

I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), velger **Innstillinger > Innstillinger**, og klikker på **Tilpasninger** i listen til venstre for å rulle til den seksjonen. Den viser kirkens tilpasningspakker, med versjonen til hver pakke, en bryter for **Aktivert**, og knapper for å redigere, vise historikk, laste ned eller slette den. Under listen finner du kortet **Titler**, kortet **Medlemsstatuser** og bryteren **Sikkerhetsmodus**.

## Titler

Kortet **Titler** i seksjonen Tilpasninger lister opp titlene som tilbys i boksen **Tittel** når noen legger til eller redigerer en person, i B1 Admin og i B1-appen (profilredigeringen og gjesteregistreringsskjemaet). Listen starter med Mr, Mrs, Miss, Ms, Dr, Prof, Rev og Pastor.

1. Skriv en tittel i **Ny tittel** (opptil 10 tegn), for eksempel *Diakon* eller *Eldste*, og klikk på **Legg til tittel**.
2. For å fjerne en tittel fra listen, klikk på **×** på brikken.
3. Klikk på **Lagre**. En melding *Titler lagret.* bekrefter endringen. Hvis du legger til en tittel som allerede står på listen, vises *Denne tittelen er allerede på listen.*

:::tip
Tittelboksen godtar fortsatt skriving, så ansatte og medlemmer kan skrive inn en tittel som ikke står på listen. Å fjerne en tittel fra listen endrer ikke personer som allerede har den.
:::

## Medlemsstatuser

Alle personer har en **Medlemsstatus**. B1 kommer med syv: Besøkende, Gjest, Fast deltaker, Medlem, Ansatt, Inaktiv og Avdød. Disse innebygde statusene avgjør hvem som vises i medlemskatalogen, hvem som kan åpne sider for kun medlemmer og kun ansatte, og hvis kontaktopplysninger andre medlemmer kan se. Kortet **Medlemsstatuser** i seksjonen Tilpasninger lar deg legge til egne statuser og skjule innebygde statuser kirken din ikke bruker.

**Legge til din egen status**

1. Skriv et navn i **Ny status** (opptil 30 tegn), for eksempel *Loppeteig-frivillig* eller *Diakon*.
2. Velg hva den **Oppfører seg som**: Gjest, Besøkende, Fast deltaker, Medlem, Ansatt eller Inaktiv. Den nye statusen følger alle reglene til statusen du velger. For eksempel vises en status som oppfører seg som Medlem i medlemskatalogen og kan åpne sider for kun medlemmer; en som oppfører seg som Gjest vises aldri i katalogen.
3. Klikk på **Legg til status**, og deretter **Lagre**. En melding *Medlemsstatuser lagret.* bekrefter endringen.

Statusene dine vises deretter i boksen **Medlemsstatus** på redigeringsskjemaet for personer, i samlet redigering, i Avansert søk, i betingelser for lister og automatisering, og som statusbrikken på personen og i listen over personer (i fargen til statusen den oppfører seg som).

**Gi nytt navn til eller fjerne din status**

- Endre navnet i raden og klikk på **Lagre**. Alle som har den statusen flyttes til det nye navnet.
- Endre **Oppfører seg som** og klikk på **Lagre** for å endre hvordan den behandles. Personer som er innlogget får de nye reglene neste gang de logger inn.
- Klikk på søppelbøtte-ikonet for å fjerne en status. En status som personer fortsatt har, vises som *I bruk* med et antall, og kan ikke fjernes; gi den nytt navn, eller bruk [samlet redigering](../people/bulk-editing.md) til å gi disse personene en annen status først.

**Skjule innebygde statuser**

Slå av bryteren ved siden av en innebygd status for å skjule den. En skjult status utelates når du velger en persons status (redigeringsskjemaet og samlet redigering), men:

- Personer som allerede har den beholder den, og redigeringsskjemaet deres viser den fortsatt, slik at lagring av en person aldri endrer statusen deres.
- Avansert søk og betingelser for lister og automatisering tilbyr den fortsatt, slik at du kan finne disse personene.
- Den fungerer fortsatt alle andre steder (katalog, sider for kun medlemmer, kontaktopplysninger).

Gjest og Besøkende kan ikke skjules, fordi B1 gir dem automatisk til nye personer. Innebygde statuser kan ikke gis nytt navn eller fjernes.

## Legge til eller endre et felt

Personfelt ligger i en pakkes JSON under `objects.person.fields`. Hvert felt har en permanent `key`, en `label` (navnet ansatte ser) og en `type`:

| Type | Hva det inneholder | Gammel type for egendefinerte felt |
|---|---|---|
| `text` | Fritekst, kort | Tekstboks |
| `number` | Et heltall | Heltall |
| `decimal` | Et tall som kan inneholde desimaler | Desimaltall |
| `date` | En kalenderdato | Dato |
| `boolean` | Et ja- eller nei-svar | Ja/Nei |
| `select` | En valgliste (oppgi alternativene i `choices`) | Flervalg |

Å erklære et felt oppretter bare feltet. Pakken må også plassere feltet der det vises (for eksempel detaljene ved siden av personens kontaktopplysninger) og der det redigeres (personens skjema **Rediger**). [Tilpasninger](./customizations.md) forklarer hvordan, med komplette eksempler du kan kopiere.

For å legge til et felt blant dem som ble flyttet over fra den gamle skjermen:

1. I seksjonen Tilpasninger klikker du på knappen **Rediger JSON** (blyanten) på pakken **Egendefinerte personfelt**. Hvis kirken din aldri hadde egendefinerte felt, klikker du på **Legg til pakke** i stedet og starter fra en startpakke eller et av eksemplene.
2. Legg til feltet i `objects.person.fields`, og legg det deretter til i `identity.details`-plassen i `person.overview` og i `custom.sections`-plassen i `person.edit`, på samme måte som de eksisterende feltene er listet der.
3. Rett eventuelle feil redigeringsverktøyet viser (hver peker på det nøyaktige stedet i JSON), og klikk deretter på **Publiser**. En melding bekrefter den nye versjonen.

For å gi et felt nytt navn, endre `label`, ikke `key`: verdier lagres etter nøkkel, så en ny nøkkel starter tom.

:::tip
Du trenger ikke skrive JSON selv. Klikk på **Last ned .json** på pakken, gi filen og siden [Tilpasninger](./customizations.md) til en KI-assistent, og beskriv feltet du ønsker. Lim inn svaret i redigeringsverktøyet, som sjekker det før noe publiseres.
:::

## Vise et felt for medlemmer {#showing-a-field-to-members}

Egendefinerte felt er bare for ansatte, med mindre du åpner dem for medlemmer. For å vise et personfelt på hvert medlems egen profil i B1-appen, legg til `memberApp` på feltet i pakken:

- `"memberApp": "view"` -- medlemmer kan se sin egen verdi.
- `"memberApp": "edit"` -- medlemmer kan også endre den.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Publiser pakken, så vises feltet under **Additional info** på medlemmets [profil](../../b1-church/getting-started/editing-your-profile.md#additional-info). Hvis menigheten din har en [godkjenningsgruppe for katalogen](../profile/approving-profile-changes.md), går medlemmenes endringer til den gruppen først. Ellers lagres de med en gang.

:::warning
Et medlem ser alltid sin egen verdi i et felt du merker på denne måten, selv om du har begrenset hvilke ansatte som kan se det. Ikke merk felt som inneholder private notater fra ansatte.
:::

## Fjerne et felt

Slett feltet fra pakken (sammen med stedene det vises) og publiser. Feltet arkiveres: det forsvinner fra profiler, skjemaer og søk, men de lagrede verdiene beholdes. Å slette en hel pakke fungerer på samme måte: felt som bare den pakken definerte arkiveres, og verdiene deres beholdes. Hver pakke beholder versjonshistorikken sin, så **Historikk / Tilbakestill** henter tilbake en tidligere versjon.

## Fylle inn verdier på en person

Hvert felt vises der pakken plasserer det. Feltene som ble flyttet over fra den gamle skjermen for egendefinerte felt, står sammen med de innebygde detaljene på hver persons post.

1. Åpne en persons post i **Personer**.
2. Klikk på knappen **Rediger** til venstre for profilen, under personens kontaktopplysninger.
3. Rull til bunnen av redigeringsskjemaet og fyll inn en verdi for hvert felt. Hvert felt viser innputten som passer til typen -- en datovelger for datofelt, et ja/nei-valg for ja/nei-felt, en valgliste for valgfelt, og så videre.
4. Klikk på **Lagre**. Verdiene for egendefinerte felt lagres sammen med resten av personens opplysninger.

Tilbake på profilen vises alle felt som har en verdi under personens kontaktopplysninger. Felt som er tomme skjules.

:::tip
Det klassiske bruksområdet er sikkerhet for frivillige: lag et **dato**-felt kalt *Bakgrunnssjekk utløper*, registrer datoen for hver frivillig, og bygg deretter en [lagret liste](../people/lists.md) som markerer alle hvis dato har passert.
:::

## Søke og lage lister basert på egendefinerte felt

Egendefinerte felt er fullt søkbare:

1. På siden **Personer** åpner du [Avansert søk](../people/searching-people.md).
2. Utvid kategorien **Egendefinerte felt**.
3. Kryss av for feltet du vil filtrere på, velg en operator, og skriv inn en verdi. Operatorene som tilbys samsvarer med feltets type:
   - **Tekstboks** -- inneholder, er lik, starter med, slutter med.
   - **Heltall / Desimaltall** -- er lik, større enn, større enn eller lik, mindre enn, mindre enn eller lik.
   - **Dato** -- er lik, etter (større enn), før (mindre enn).
   - **Ja/Nei** -- er lik Ja eller Nei.
   - **Flervalg** -- er lik eller inneholder ett av valgene.

Lagre et hvilket som helst søk på egendefinerte felt som en [liste](../people/lists.md). Lister er levende spørringer, så en liste bygget på *Bakgrunnssjekk utløper er før i dag* sjekker alle personer på nytt hver gang du åpner den -- ingen manuelt vedlikehold.

## Vise et egendefinert felt som kolonne

For å se et felts verdier for alle samtidig, legg det til som en kolonne på siden **Personer**. Bytt **Vis som** til **Tabell**, klikk på ikonet **Velg kolonner** i sidetoppen, bytt til fanen **Egendefinert**, og kryss av for feltet. Hver persons verdi vises i sin egen kolonne ved siden av de innebygde. Se [Vise egendefinerte felt som kolonner](../people/searching-people.md#showing-custom-fields-as-columns).

## Eksportere egendefinerte felt

Knappen **Eksporter** på siden **Personer** inkluderer dine egendefinerte felt. Filen `people.csv` får én kolonne for hvert felt, plassert etter standardkolonnene og med feltets navn som overskrift. Datoer skrives som kort dato, ja/nei-svar som *Ja* eller *Nei*, og flervalgssvar som alternativets etikett. Se [Eksportere fra siden Personer](../people/exporting-data.md#exporting-from-the-people-page).

## Sette et egendefinert felt fra en arbeidsflyt

Et [arbeidsflyt](../serving/workflows.md)-steg kan fylle ut et egendefinert felt for deg. Legg til en handling **Sett felt** i steget, velg feltet under **Egendefinerte felt**, og velg verdien. Verdiboksen samsvarer med feltets type, så et ja/nei-felt tilbyr **Ja** og **Nei**, og et flervalgsfelt tilbyr alternativene sine. Se [Sette et felt](../serving/workflows.md#setting-a-field).

Hvis du sletter et egendefinert felt som en handling **Sett felt** bruker, slutter handlingen å sette noe. Steg-redigeringsverktøyet markerer det med *Dette egendefinerte feltet finnes ikke lenger, så ingenting blir satt. Velg et annet felt.*

## Hva som skjer ved sammenslåing

Når du [slår sammen to personposter](../people/adding-people.md), overføres verdiene for egendefinerte felt automatisk. Personen du beholder beholder sine egne verdier; for ethvert felt der bare den fjernede personen hadde en verdi, kopieres verdien over slik at ingenting går tapt.

## Relaterte artikler

- [Søke etter personer](../people/searching-people.md) -- avansert søk, inkludert kategorien Egendefinerte felt, og visning av egendefinerte felt som kolonner
- [Lagrede lister](../people/lists.md) -- lagre et søk på egendefinerte felt og kjør det på nytt live
- [Tilpasninger](./customizations.md) -- skriv pakken som definerer og plasserer feltene dine
- [Roller og tillatelser](./roles-permissions.md) -- hvem som kan definere felt og redigere verdier
- [Opprette skjemaer](../forms/creating-forms.md) -- for innsamling av data med flere spørsmål der et helt skjema passer bedre enn enkeltfelt

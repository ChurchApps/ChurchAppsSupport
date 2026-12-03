---
title: "Egendefinerte felt"
description: "Registrer ekstra opplysninger om personer i B1 Admin, som utløpsdatoer for bakgrunnssjekk eller t-skjortestørrelser, med egendefinerte felt definert i en tilpasningspakke, og søk og filtrer deretter på dem."
---

# Egendefinerte felt

<div class="article-intro">

**Egendefinerte felt** lar deg registrere din egen informasjon på hver personregistrering — ting B1 ikke har et innebygd felt for, som utløpsdato for bakgrunnssjekk, t-skjortestørrelse eller status for dåpsklasse. Du definerer personfelt i en [tilpasningspakke](./customizations.md), fyller inn en verdi på hver persons profil, og søker eller lager lister basert på dem. Dette erstatter den eldre løsningen med å lage et skjema for personer bare for å lagre én enkelt egendefinert opplysning.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="yUfDEbp2HQ4" title="Egendefinerte felt, massredigering og eksport i B1" next="Opprette grupper og legge til medlemmer i B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Egendefinerte felt er flyttet til Tilpasninger
B1 Admin har ikke lenger en egen seksjon for **Egendefinerte felt** i Innstillinger, så videoen viser en eldre skjerm. Personfelt defineres nå i seksjonen **Tilpasninger**, på samme måte som felt på grupper, fond, gaver og andre poster. Felt menigheten din opprettet på den gamle skjermen, ble flyttet over for deg, med verdiene sine, til en pakke som heter **Custom Person Fields**. Gamle lenker til **/settings/custom-fields** åpner seksjonen Tilpasninger.
:::

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Church Settings** for å åpne siden Innstillinger, publisere tilpasningspakker og lagre listen over titler. For å fylle inn verdier på en person trenger du tillatelsen **People** for redigering, og alle med tillatelse til å se personer kan se verdiene. Se [Roller og tillatelser](./roles-permissions.md).
- Bestem hva du vil registrere, og hvilken type som passer best (tekst, et tall, en dato, ja/nei-svar eller en nedtrekksliste) før du begynner.

</div>

## Åpne tilpasninger {#opening-customizations}

I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), velger **Innstillinger > Innstillinger** og klikker på **Tilpasninger** i listen til venstre for å scrolle til den seksjonen. Den lister menighetens tilpasningspakker, med versjonen til hver pakke, en bryter **Aktivert**, og knapper for å redigere, vise historikk, laste ned eller slette den. Under listen finner du kortet **Titler** og bryteren **Safe Mode**.

## Titler {#titles}

Kortet **Titler** i seksjonen Tilpasninger lister opp titlene som tilbys i boksen **Tittel** når noen legger til eller redigerer en person, både i B1 Admin og i B1-appen (profilredigeringen og påmeldingsskjemaet for gjester). Listen starter med Mr, Mrs, Miss, Ms, Dr, Prof, Rev og Pastor.

1. Skriv inn en tittel i **Ny tittel** (opptil 10 tegn), for eksempel *Diakon* eller *Eldste*, og klikk på **Legg til tittel**.
2. For å fjerne en tittel fra listen klikker du på **×** på brikken.
3. Klikk på **Lagre**. Meldingen *Titler lagret.* bekrefter endringen. Hvis du legger til en tittel som allerede står i listen, vises *Den tittelen står allerede i listen.*

:::tip
Boksen for tittel tar fortsatt imot skrevet tekst, slik at ansatte og medlemmer kan skrive inn en tittel som ikke står i listen. Å fjerne en tittel fra listen endrer ikke personer som allerede har den.
:::

## Legge til eller endre et felt {#adding-or-changing-a-field}

Personfelt ligger i en pakkes JSON under `objects.person.fields`. Hvert felt har en fast `key`, en `label` (navnet medarbeidere ser) og en `type`:

| Type | Hva den inneholder | Gammel type for Egendefinerte felt |
|---|---|---|
| `text` | Fri, kort tekst | Tekstboks |
| `number` | Et heltall | Heltall |
| `decimal` | Et tall som kan inneholde desimaler | Desimaltall |
| `date` | En kalenderdato | Dato |
| `boolean` | Et ja- eller nei-svar | Ja/nei |
| `select` | En nedtrekksliste (oppgi alternativene i `choices`) | Flervalg |

Å erklære et felt oppretter det bare. Pakken må også plassere feltet der det vises (for eksempel ved siden av personens kontaktopplysninger) og der det redigeres (skjemaet **Rediger** for personen). [Tilpasninger](./customizations.md) forklarer hvordan, med komplette eksempler du kan kopiere.

Slik legger du til et felt blant dem som ble flyttet over fra den gamle skjermen:

1. I seksjonen Tilpasninger klikker du på knappen **Rediger JSON** (blyant) på pakken **Custom Person Fields**. Hvis menigheten din aldri hadde egendefinerte felt, klikker du på **Legg til pakke** i stedet og starter fra en startpakke eller et av eksemplene.
2. Legg til feltet i `objects.person.fields`, og legg det deretter til i `identity.details`-plassen i `person.overview` og `custom.sections`-plassen i `person.edit`, på samme måte som de eksisterende feltene er listet der.
3. Rett eventuelle feil redigeringsverktøyet viser (hver peker på det nøyaktige stedet i JSON-en), og klikk deretter på **Publiser**. En melding bekrefter den nye versjonen.

For å gi et felt nytt navn endrer du `label`, ikke `key`: verdier lagres etter nøkkel, så en ny nøkkel starter tom.

:::tip
Du trenger ikke skrive JSON-en selv. Klikk på **Last ned .json** på pakken, gi filen og siden [Tilpasninger](./customizations.md) til en KI-assistent, og beskriv feltet du vil ha. Lim svaret inn i redigeringsverktøyet, som kontrollerer det før noe publiseres.
:::

## Fjerne et felt {#removing-a-field}

Slett feltet fra pakken (sammen med stedene det vises) og publiser. Feltet arkiveres: det forsvinner fra profiler, skjemaer og søk, men lagrede verdier beholdes. Å slette en hel pakke fungerer på samme måte: felt som bare den pakken definerte, arkiveres, og verdiene deres beholdes. Hver pakke beholder versjonshistorikken sin, så **History / Rollback** henter tilbake en tidligere versjon.

## Fylle inn verdier på en person {#filling-in-values-on-a-person}

Hvert felt vises der pakken plasserer det. Feltene som ble flyttet over fra den gamle skjermen for egendefinerte felt, står sammen med de innebygde opplysningene på hver persons registrering.

1. Åpne en persons registrering under **Personer**.
2. Klikk på knappen **Rediger** til venstre på profilen, under personens kontaktopplysninger.
3. Scroll til bunnen av redigeringsskjemaet og fyll inn en verdi for hvert felt. Hvert felt viser inndatafeltet som passer typen — en datovelger for datofelt, et ja/nei-valg for ja/nei-felt, en nedtrekksliste for nedtrekkslistefelt, og så videre.
4. Klikk på **Lagre**. Verdiene for egendefinerte felt lagres sammen med resten av personens opplysninger.

Tilbake på profilen vises alle felt som har en verdi under personens kontaktopplysninger. Felt som er tomme, skjules.

:::tip
Det klassiske bruksområdet er sikkerhet for frivillige: opprett et **dato**-felt som heter *Bakgrunnssjekk utløper*, registrer datoen for hver frivillig, og lag deretter en [lagret liste](../people/lists.md) som flagger alle hvis dato er passert.
:::

## Søke og lage lister basert på egendefinerte felt {#searching-and-building-lists-on-custom-fields}

Egendefinerte felt er fullt søkbare:

1. På siden **Personer** åpner du [avansert søk](../people/searching-people.md).
2. Utvid kategorien **Egendefinerte felt**.
3. Kryss av for feltet du vil filtrere på, velg en operator og skriv inn en verdi. Operatorene som tilbys samsvarer med feltets type:
   - **Tekstboks** — inneholder, er lik, starter med, slutter med.
   - **Heltall / Desimaltall** — er lik, større enn, større enn eller lik, mindre enn, mindre enn eller lik.
   - **Dato** — er lik, etter (større enn), før (mindre enn).
   - **Ja/nei** — er lik Ja eller Nei.
   - **Flervalg** — er lik eller inneholder ett av valgene.

Lagre et hvilket som helst søk på egendefinerte felt som en [liste](../people/lists.md). Lister er levende spørringer, så en liste basert på *Bakgrunnssjekk utløper er før i dag* kontrollerer alle personer på nytt hver gang du åpner den — uten manuelt vedlikehold.

## Vise et egendefinert felt som kolonne {#showing-a-custom-field-as-a-column}

For å se verdiene til et felt for alle samtidig, legg det til som kolonne på siden **Personer**. Sett **Vis som** til **Tabell**, klikk på ikonet **Velg kolonner** i sidehodet, bytt til fanen **Egendefinert** og kryss av for feltet. Hver persons verdi vises i sin egen kolonne ved siden av de innebygde. Se [Vise egendefinerte felt som kolonner](../people/searching-people.md#showing-custom-fields-as-columns).

## Eksportere egendefinerte felt {#exporting-custom-fields}

Knappen **Export** på siden **Personer** inkluderer dine egendefinerte felt. Filen `people.csv` får én kolonne for hvert felt, plassert etter standardkolonnene og med feltets navn som overskrift. Datoer skrives som kort dato, ja/nei-svar som *Yes* eller *No*, og svar på flervalg som alternativets etikett. Se [Eksport fra siden Personer](../people/exporting-data.md#exporting-from-the-people-page).

## Sette et egendefinert felt fra en arbeidsflyt {#setting-a-custom-field-from-a-workflow}

Et [arbeidsflyttrinn](../serving/workflows.md) kan fylle inn et egendefinert felt for deg. Legg til en handling **Set Field** i trinnet, velg feltet under **Custom fields**, og velg verdien. Verdiboksen samsvarer med feltets type, slik at et ja/nei-felt tilbyr **Yes** og **No**, og et flervalgsfelt tilbyr alternativene sine. Se [Sette et felt](../serving/workflows.md#setting-a-field).

Hvis du sletter et egendefinert felt som en handling **Set Field** bruker, slutter handlingen å sette noe. Trinneditoren markerer den med *This custom field no longer exists, so nothing will be set. Pick another field.*

## Hva som skjer ved sammenslåing {#what-happens-on-merge}

Når du [slår sammen to personregistreringer](../people/adding-people.md), overføres verdier for egendefinerte felt automatisk. Personen du beholder, beholder sine egne verdier; for ethvert felt der bare den fjernede personen hadde en verdi, kopieres den verdien over, slik at ingenting går tapt.

## Relaterte artikler {#related-articles}

- [Søke etter personer](../people/searching-people.md) — avansert søk, inkludert kategorien Egendefinerte felt, og visning av egendefinerte felt som kolonner
- [Lagrede lister](../people/lists.md) — lagre et søk på egendefinerte felt og kjør det på nytt live
- [Tilpasninger](./customizations.md) — skriv pakken som definerer og plasserer feltene dine
- [Roller og tillatelser](./roles-permissions.md) — hvem som kan definere felt og redigere verdier
- [Opprette skjemaer](../forms/creating-forms.md) — for innsamling av data med flere spørsmål, der et helt skjema passer bedre enn enkeltfelt

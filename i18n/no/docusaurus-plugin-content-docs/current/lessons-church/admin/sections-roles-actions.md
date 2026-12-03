---
title: "Bygge stedsinnhold"
description: "Legg til seksjoner, roller og handlingene Say, Do, Play, Download, Note eller Add-on i et Lessons.church-sted, kopier seksjoner mellom steder, og legg ved medier til Play-handlinger."
---

# Bygge stedsinnhold

<div class="article-intro">

Et sted er én aldersgruppeversjon av en leksjon, og innholdet er et tre av seksjoner, roller og handlinger. Her skriver du selve leksjonen: hva lederen sier, hva barna gjør, og hvilken video som spilles av. Siden åpnes fra fanen **Steder** i en leksjon under **Programadministrasjon**.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Opprett leksjonen](./managing-lessons.md) og legg til minst ett sted i den
- Last opp videoer, lysbilder eller utskrivbart materiale som leksjonen skal bruke under fanen **Filer** først, slik at de er tilgjengelige når du legger til Play-handlinger (se [Administrere filer og medier](./managing-files.md))

</div>

## Åpne stedssiden

1. Under **Admin** velger du programmet, klikker på studiet og klikker på leksjonen for å åpne panelet.
2. Klikk på fanen **Steder** og klikk på stedsnavnet.
3. Sidetittelen viser leksjonen og stedet (for eksempel «Leksjon 1: Barnehage»). Boksen **Leksjonsstruktur** lister seksjonene, med rollene innrykket under og handlingene for hver rolle under dem.

Klikk på en seksjon, rolle eller handling for å åpne skjemaet for redigering over treet.

## Slik henger delene sammen

- **Seksjon** -- En blokk av klassetid, for eksempel «Welcome», «Worship», «Bible Story» eller «Small Group». Seksjoner vises som kort på leksjonssiden og som faner i B1-appen.
- **Rolle** -- Hvem som handler innenfor en seksjon, for eksempel «Leader», «Host» eller «Small Group Leader». Roller grupperer handlingene under seg og setter rekkefølgen deres. Rollenavnene skrives ikke ut på den offentlige leksjonssiden eller i B1-appen; menigheter ser dem på siden **Tilpass leksjon**, der de kan fjerne alle handlingene for en rolle samtidig. Gjør de første ordene i en Say- eller Do-handling tydelige om hvem som handler, når det har betydning.
- **Handling** -- En enkelt instruksjon. Dens **Action Type** styrer hvordan den vises, og om den har med seg medier.

Hvert nivå har et nummer for **Order**. Lavere tall kommer først. Nye elementer får neste nummer automatisk.

## Legge til en seksjon

1. Klikk på knappen **+** i sidehodet og velg **Create New Section**.
2. Fyll ut skjemaet **Create Section**:
   - **Order** -- Plassen blant stedets seksjoner.
   - **Section Name** -- Påkrevd. Hold det kort; det blir en fanetekst på telefoner.
   - **Materials Needed** -- Valgfritt. Vises som **Materials:** under seksjonsnavnet, slik at frivillige kan hente det de trenger.
3. Klikk på **Save**. Et skjema **Create Role** åpnes med én gang for den nye seksjonen.

For å redigere en seksjon senere klikker du på navnet i treet. Redigeringsskjemaet har de samme feltene, pluss en knapp for sletting (søppelbøtte).

## Kopiere en seksjon fra et annet sted

Hvis barnehagestedet trenger den samme blokken «Worship» som barnestedet, kopierer du den i stedet for å skrive den på nytt.

1. Klikk på knappen **+** i sidehodet og velg **Copy Existing Section**.
2. Under **Copy Section From** velger du kildestedet **Venue** (et annet sted i denne leksjonen) og **Section** som skal kopieres.
3. Klikk på **Copy Section**. Seksjonen, rollene og handlingene dupliseres inn i dette stedet.

## Legge til en rolle

1. Klikk på ikonet **Add Role** (+) på en seksjonsrad, eller lagre en ny seksjon.
2. Skriv inn **Order** og **Role Name** (for eksempel «Leader»).
3. Klikk på **Save**. Et skjema **Create Action** åpnes for den nye rollen.

Roller er per seksjon. En leksjon som har en «Leader» i hver seksjon, får en Leader-rolle i hver av dem.

## Legge til handlinger

1. Klikk på ikonet **Add Action** (+) på en rollerad.
2. Velg **Action Type**:

   | Type | Hva de frivillige ser | Innhold |
   |---|---|---|
   | **Say** | Et manus i form av en snakkeboble å lese opp eller gjenfortelle | Markdown-tekst |
   | **Do** | En instruksjon eller aktivitet | Markdown-tekst |
   | **Note** | Bakgrunn eller en påminnelse, ikke lest høyt | Markdown-tekst |
   | **Play** | Et klikkbart medieelement som åpner en video eller et lysbilde, og et lysbilde i presentasjonsmodus | En fil valgt fra **Resource** |
   | **Download** | Ingenting inni seksjonen; pakken som inneholder filen tilbys i stedets liste over **Downloads** | En fil valgt fra **Resource** |
   | **Add-on** | Spilles av som en Play-handling | Et element fra det delte biblioteket [Add-ons](./managing-add-ons.md) |

3. For **Say**, **Do** og **Note** skriver du innholdet i markdown-editoren. Innhold er påkrevd.
4. For **Play** og **Download** velger du en **Resource**. Listen er gruppert under **Lesson**, **Study** og **Program** og inneholder både opplastede ressurser og eksterne videoer (Vimeo). Hvis ressursen har eiendeler (enkeltlysbilder), vises en nedtrekksliste **Asset**; velg ett lysbilde, eller la den stå på **All** for å spille alle eiendelene i rekkefølge. Visningsteksten for handlingen fylles inn fra ressursnavnet; du kan endre den.
5. For **Add-on** velger du **Add-on**. Navnet på den blir visningsteksten.
6. Klikk på **Save**. Et nytt skjema **Create Action** åpnes, slik at du kan fortsette å legge til i samme rolle; klikk på **Cancel** når du er ferdig.

:::tip
Lessons.church gjør om handlingstypene til små bokstaver (`say`, `do`, `note`, `play`) i den offentlige feeden, og Add-on-handlinger blir `play`. Download-handlinger vises ikke i seksjonen i det hele tatt; de mater bare listen Downloads.
:::

## Endre rekkefølge og slette

- Endre feltet **Order** på et hvilket som helst element og lagre for å flytte det. Tallene trenger ikke å være etter hverandre.
- Åpne et element og klikk på knappen for sletting (søppelbøtte) for å fjerne det. Når du sletter en seksjon, fjernes også rollene og handlingene i den.

## Publisere endringer

Offentlige leksjonssider lagres i hurtigbufferen. Etter redigering klikker du på **Clear Cache** i sidehodet, slik at endringen vises på lessons.church med én gang. Når du lagrer et element, tømmes hurtigbufferen også automatisk.

## Relaterte artikler

- [Administrere leksjoner](./managing-lessons.md) -- Leksjonsdetaljer og steder
- [Administrere filer og medier](./managing-files.md) -- Last opp filene som Play- og Download-handlinger bruker
- [Administrere tillegg](./managing-add-ons.md) -- Delte lovsangssanger og spill for Add-on-handlinger
- [Se leksjoner](../browsing/viewing-lessons.md) -- Slik ser en menighet det ferdige stedet

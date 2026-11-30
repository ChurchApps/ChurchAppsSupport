---
title: "Tilgjengelighetskontroll"
description: "Kjør tilgjengelighetskontrollen i B1 Admin-sideeditoren for å finne manglende alternativ tekst, lav fargekontrast, problemer med overskriftsrekkefølge og tomme lenker før du publiserer."
---

# Tilgjengelighetskontroll

<div class="article-intro">

Sideeditoren har en innebygd tilgjengelighetskontroll som går gjennom siden din for de vanligste problemene som hindrer besøkende med skjermlesere eller nedsatt syn i å bruke den. Den kjører på innholdet i editoren, peker deg til seksjonen som må sees på, og forteller deg hva du skal endre.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Åpne en side eller et element i [sideeditoren](./page-editor.md)
- Du trenger tillatelsen **Edit Content** (content.edit)

</div>

## Kjøre kontrollen {#running-the-check}

1. I verktøylinjen i editoren klikker du på ikonet **Check accessibility** (figuren med utstrakte armer, til høyre for **Add Content**). Når siden har problemer, har ikonet et oransje merke med antallet, og verktøytipset leser *N accessibility issues to review*.
2. Panelet **Accessibility** åpnes til høyre med undertittelen **Fix these before publishing your page**. Den øverste linjen viser totalene som *N errors* og *N warnings*.
3. Problemene er gruppert under **Whole page** (problemer som hører til hele siden, for eksempel en manglende H1) og deretter **Section 1**, **Section 2** og så videre i sidens rekkefølge. Hvert problem viser en regelbrikke -- **Missing Alt Text**, **Low Contrast**, **Heading Order** eller **Empty Link Text** -- og en setning som forklarer nøyaktig hva du skal endre.
4. Klikk på ikonet **Show in page** (korshåret) ved siden av en seksjonsoverskrift for å scrolle editoren til den seksjonen og markere den.
5. Rett problemet i seksjonens eller elementets innstillinger og klikk **Save**. Panelet sjekker siden på nytt mens du jobber; når ingenting er igjen, viser det **No accessibility issues found** med merknaden *Images have alt text, colors meet contrast minimums, and headings are in order.*

Klikk på **X** i panelets topp for å lukke det. Merket på verktøylinjeikonet viser fortsatt gjeldende antall mens du redigerer.

## Hva som sjekkes {#what-is-checked}

### Missing Alt Text (feil) {#missing-alt-text-error}

Alternativ tekst er det en skjermleser sier i stedet for et bilde. Kontrollen flagger:

- Et element av typen **Image**, **Text with Photo** eller **Card** som har et bilde, men et tomt **Photo Label**. Melding: *Image is missing alt text. Add a description so screen readers can convey it.*
- Et **Gallery**-bilde uten **Alt Text**. Melding: *Gallery image 2 is missing alt text.* (med bildets plass i galleriet)

For å rette det åpner du elementet og beskriver bildet med en kort frase -- hva det viser og hvorfor det er der. Bilder i vitnesbyrd regnes som dekorative og sjekkes ikke.

### Low Contrast (advarsel) {#low-contrast-warning}

Tekst trenger nok kontrast mot bakgrunnen for å kunne leses. For hver seksjon der **Background** er en bestemt farge (en heksadesimal verdi som `#336699`, ikke en fargeprøve fra paletten), sammenligner kontrollen seksjonens **Text Color** og **Heading Color** mot den. Alt under et forhold på 4,5:1 flagges, for eksempel *Text #EEEEEE on background #FFFFFF has a 1.17:1 contrast ratio, below the 4.5:1 minimum.*

For å rette det åpner du seksjonens **Colors**, velger en kombinasjon fra fanen **Suggested** (disse parene er valgt for kontrast), eller velger en mørkere eller lysere egendefinert farge. Seksjoner som bruker fargeprøver fra paletten eller et bilde som bakgrunn, sjekkes ikke, så sørg selv for at de forblir lesbare -- en mørk **Overlay Color** med høyere **Background Opacity** hjelper teksten å ligge på bilder.

### Heading Order (advarsel) {#heading-order-warning}

Overskrifter gir brukere av skjermlesere en oversikt over siden. Kontrollen leser overskriftene inne i tekst, **Text with Photo** og **Card**-tekst, og beskrivelser i **Expandable**, i sidens rekkefølge, og rapporterer:

- *This page has no H1 heading. Add one top-level heading as the page title.* (listet under **Whole page**)
- *This page has more than one H1 heading. Use a single H1 as the page title.*
- *Heading level jumps from H2 to H4. Increase heading levels one at a time.*

For å rette det åpner du tekstelementet og endrer overskriftsstilen i verktøylinjen for rik tekst: én **Heading 1** for sidetittelen, **Heading 2** for hver hoveddel, **Heading 3** under disse, og så videre. Sider uten overskrifter i det hele tatt flagges ikke.

### Empty Link Text (advarsel) {#empty-link-text-warning}

En lenke som ikke har noe å lese, kunngjøres bare som «link». Kontrollen flagger:

- En lenke i rik tekst uten tekst, tittel eller alternativ tekst for bilde inni seg. Melding: *A link has no readable text. Add text so its purpose is clear.*
- En **Button Link** som har en **URL**, men ingen **Text**. Melding: *This button links to /visit but has no text label.* (med knappens URL)
- Et **Card** som har en **Link URL**, men ingen **Title** og ingen tekst. Melding: *This card links to /groups but has no title or text.* (med kortets URL)

For å rette det gir du knappen eller kortet en etikett som sier hvor den fører («Plan your visit» i stedet for «Click here»), eller fjerner den løse lenken fra teksten.

:::info
Kontrollen dekker bare sideinnholdet ditt. Navigasjonslinjen, bunntekst og elementene som henter inn data fra menigheten (preken, grupper, kalendere) er allerede bygget for å være tilgjengelige. For blokker åpner du blokken i editoren og kjører kontrollen der.
:::

## Relaterte artikler {#related-articles}

- [Bruke sideeditoren](./page-editor.md) -- Hvor kontrollen ligger, og hvordan du redigerer seksjoner og elementer
- [Elementreferanse](./element-reference.md) -- Hvor feltene for alternativ tekst, tittel og lenke for hvert element ligger
- [Utseende](./appearance.md) -- Velg en fargepalett for hele nettstedet med lesbare kombinasjoner

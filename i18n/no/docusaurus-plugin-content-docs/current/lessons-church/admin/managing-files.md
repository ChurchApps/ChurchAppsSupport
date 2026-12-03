---
title: "Administrere filer og medier"
description: "Last opp videoer, lysbilder og utskrifter til et Lessons.church-program, studie eller en leksjon ved hjelp av pakker, ressurser, varianter, eiendeler og eksterne Vimeo-videoer."
---

# Administrere filer og medier

<div class="article-intro">

Hver video, lysbildefil og utskrift en leksjon bruker, ligger under fanen **Files** for et program, studie eller en leksjon. Filer er organisert i pakker (zip-filen en menighet laster ned), ressurser (ett logisk element, for eksempel «Lesson 1 Video») og variantene og eiendelene som inneholder de faktiske filene. Denne veiledningen forklarer strukturen og hvordan du laster opp på hvert nivå.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Ha administratortillatelser for Lessons.church (se [Oversikt over administrasjon](./index.md))
- Ha filene klare: MP4 eller WebM for video, JPEG eller PNG for lysbilder, PDF for utskrifter

</div>

## Åpne fanen Files {#opening-the-files-tab}

1. Velg et program i venstre kolonne under **Admin**. For å jobbe på studie- eller leksjonsnivå klikker du på studiekortet eller leksjonsraden.
2. Klikk på fanen **Files** i høyre panel. Overskriften viser elementets navn etterfulgt av **Files** (for eksempel «Lesson 1 Files»).

Filer knyttet til programnivå er tilgjengelige for hver leksjon i programmet; filer på studienivå for hver leksjon i studiet. Knytt en fil til det laveste nivået som gir mening.

## Slik er filene organisert {#how-files-are-organized}

- **Bundle (pakke)** -- En navngitt gruppe ressurser, for eksempel «Lesson 1 Media» eller «Printables». Lessons.church bygger én zip-fil per pakke, og det er den zip-filen som vises i stedets liste **Downloads** på leksjonssiden.
- **Resource (ressurs)** -- Ett element i en pakke, for eksempel «Countdown Video» eller «Memory Verse Slides». Play- og Download-handlinger peker på ressurser.
- **Variant** -- En nedlastbar versjon av en ressurs, for eksempel MP4 i full oppløsning eller PDF-en. Varianter tilbys for nedlasting og brukes av spilleren når det ikke finnes eiendeler.
- **Asset (eiendel)** -- Ett enkelt lysbilde eller klipp som bare brukes av spilleren. En ressurs med flere bildeeiendeler spilles som et lysbildeshow i [Presenter Mode](../presenting/presenter-mode.md); en Play-handling kan peke på én eiendel eller på **All** av dem.
- **External Video (ekstern video)** -- En Vimeo-video som refereres med ID i stedet for å lastes opp. Lessons.church strømmer den og holder nedlastingslenkene oppdatert.

## Legge til en pakke {#adding-a-bundle}

1. Klikk på **+**-ikonet i Files-overskriften (**Add Bundle or External Video**) og velg **Add Bundle**.
2. Skriv inn et **Bundle Name** og klikk **Save**.

Pakken vises under **Bundles** med en statuslinje: **No zip yet** til den har filer, **Rebuild queued** mens zip-filen lages, og **Zip ready** med når den ble bygget, størrelsen og en lenke **Download** når den er ferdig.

## Legge til en ressurs {#adding-a-resource}

1. Utvid en pakke og klikk på ikonet **Add Resource** (+).
2. Velg **Bundle** (du kan flytte en ressurs til en annen pakke på dette nivået eller over), skriv inn et **Resource Name**, og sett **Looping Video** til **Yes** bare for bakgrunnsløkker som skal gjentas til lederen går videre.
3. Klikk **Save**. Ressursen vises inne i pakken.

## Legge til varianter og eiendeler {#adding-variants-and-assets}

Utvid en ressurs og klikk på ikonet **Add Variant or Asset** (+). Menyen tilbyr:

- **Add Variant (for download/player)** -- Åpner **Edit Variant**. Skriv inn et **Variant Name** (for eksempel «PDF» eller «1080p»), sett **Hidden** til **Yes** hvis filen skal brukes av spilleren, men ikke listes for nedlasting, klikk **Choose File**, velg filen og klikk **Save**. Fremdriftslinjen for opplastingen kjører, og deretter lagres varianten.
- **Add Asset (for player only)** -- Åpner **Edit Asset**. Skriv inn **Order** og **Asset Name**, velg filen og lagre. Skjemaet åpnes igjen slik at du kan legge til neste lysbilde; klikk **Cancel** når du er ferdig.
- **Bulk Add Asset** -- Åpner **Bulk Add Assets**. Klikk **Choose Files**, velg mange bilder samtidig og klikk **Save**. Hver fil blir en eiendel som er oppkalt etter filnavnet, nummerert etter eksisterende eiendeler.

Klikk på navnet til en variant eller eiendel for å gi den nytt navn, erstatte filen eller slette den.

:::tip
For et lysbildesett eksporterer du lysbildene som nummererte JPEG-filer og bruker **Bulk Add Asset**. Lessons.church sorterer dem etter rekkefølgen du valgte, så gi dem navnene 01, 02, 03 før du laster opp.
:::

## Legge til en ekstern video {#adding-an-external-video}

1. Klikk på **+**-ikonet i Files-overskriften og velg **Add External Video (Beta)**.
2. Skriv inn et **Video Name**, la **Provider** stå på **Vimeo**, lim inn Vimeo-**Video Id** (tallet i videoens URL), og sett **Looping Video** hvis den skal gjentas.
3. Klikk **Save**. Videoen vises under **External Videos** og kan velges som **Resource** for Play-handlinger, der den strømmes fra Vimeo.

## Bygge zip-filen på nytt {#rebuilding-a-zip}

Zip-filen for en pakke bygges på nytt i bakgrunnen når filene endres. Hvis en menighet melder om en utdatert nedlasting, klikker du på pakkens ikon **Rebuild Zip** (oppdater). En melding bekrefter at ombyggingen er satt i kø; den er vanligvis ferdig i løpet av noen minutter.

## Slette {#deleting}

Åpne en pakke, ressurs, variant eller eiendel og bruk slettknappen. Når du sletter en pakke eller ressurs, fjernes alt inni den, så bekreftelsen advarer deg før den fortsetter.

## Relaterte artikler {#related-articles}

- [Bygge stedsinnhold](./sections-roles-actions.md) -- Pek Play- og Download-handlinger mot disse ressursene
- [Nedlastinger og materiell](../presenting/downloads.md) -- Hvordan menigheter ser pakkene du publiserer
- [Administrere tillegg](./managing-add-ons.md) -- Medier som deles på tvers av alle programmer

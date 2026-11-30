---
title: "Tredjepartsleverandører"
description: "Legg til en kurrikulumfeed i Open Lesson Format på siden for eksterne leverandører i Lessons.church, og rediger eller slett den slik at menigheten din kan planlegge leksjonene sine."
---

# Tredjepartsleverandører

<div class="article-intro">

Lessons.church støtter eksterne kurrikulumleverandører gjennom Open Lesson Format. Det betyr at menigheten din kan koble til kurrikulum fra andre organisasjoner og planlegge det for klasserommene dine rett ved siden av det innebygde biblioteket. Teamet ditt får dermed kurrikulum fra flere kilder samlet på ett sted.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på Lessons.church med en konto som kan administrere menighetens klasseromsplaner
- Hent feed-URL-en fra den eksterne leverandøren du vil koble til. Den må returnere leksjoner i [Open Lesson Format](./open-lesson-format.md)

</div>

## Legge til en leverandør

1. Logg inn og åpne **Schedules** fra navnemenyen din, og klikk deretter på **External Providers** i sekundærmenyen. Siden **External Lesson Providers** åpnes.
2. Klikk på **Add Provider**. Hvis du ikke har lagt til noen ennå, klikk på **Add First Provider** i stedet.
3. Skriv inn et **Provider Name**. Dette er navnet teamet ditt ser når de velger leverandør.
4. Skriv inn **API URL**. Dette er adressen der leverandøren publiserer kurrikulumet sitt i Open Lesson Format.
5. Klikk på **Save**.

Leverandøren legges kun til for menigheten din. Den vises deretter som et valg under **Provider** når du [planlegger en leksjon](../classrooms/scheduling-lessons.md) for et klasserom, og under **Source** når du lager en [årsplan](./managing-year-plans.md). Lessons.church leser leverandørens katalog hver gang du åpner disse skjemaene, så nytt innhold fra leverandøren dukker opp uten noe mer oppsett.

## Administrere leverandører

Siden **External Lesson Providers** viser alle leverandørene menigheten din har lagt til. Slik endrer du en leverandør:

- **Rediger** -- Klikk på ikonet **Edit provider** (blyant). Skjemaet **Edit Provider** åpnes; endre **Provider Name** eller **API URL** og klikk på **Save**.
- **Slett** -- Klikk på ikonet **Edit provider**, klikk deretter på søppelbøtteikonet for sletting, og bekreft.

## Hva er Open Lesson Format?

Open Lesson Format er en standardisert skjemadefinisjon som beskriver kurrikuluminnhold -- programmer, studier, leksjoner, steder, seksjoner og handlinger -- på en strukturert måte. Enhver organisasjon som publiserer innholdet sitt i dette formatet, kan legges til som leverandør i Lessons.church.

Hvis du er en innholdsleverandør og ønsker å gjøre kurrikulumet ditt tilgjengelig via Lessons.church, finner du den fullstendige skjemadokumentasjonen i veiledningen [Open Lesson Format](./open-lesson-format.md), og du kan bygge filene med [Open Lesson Format-verktøyene](./open-lesson-tools.md).

## Hvorfor bruke tredjepartsleverandører?

- **Flere valg for menigheter** -- Menigheter kan bla gjennom et bredere utvalg av kurrikulum uten å forlate plattformen.
- **Ett sted for alt** -- Frivillige og koordinatorer trenger ikke besøke flere nettsteder for å finne og planlegge leksjoner.
- **Enkelt oppsett** -- Det er bare et navn og en feed-URL som skal til for å legge til en leverandør. Det kreves ingen manuell dataregistrering eller filopplasting.

:::info
Tredjepartsinnhold administreres av den eksterne leverandøren. Hvis du oppdager manglende eller utdatert innhold fra en leverandør, må problemet kanskje løses hos dem.
:::

:::tip
For å lære hvordan leksjoner fra en ekstern leverandør ser ut når de er planlagt, se [Eksterne leverandører](../browsing/external-providers.md) i avsnittet Bla gjennom.
:::

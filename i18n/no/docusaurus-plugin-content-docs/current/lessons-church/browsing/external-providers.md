---
title: "Eksterne leverandører"
description: "Hvordan tredjeparts leverandører av læreplaner deler leksjoner gjennom Open Lesson Format, og hvordan menigheten din legger til en leverandør i Lessons.church og planlegger leksjonene deres."
---

# Eksterne leverandører

<div class="article-intro">

Lessons.church er ikke begrenset til sin egen læreplan. Tredjeparts leverandører av læreplaner kan publisere innholdet sitt gjennom **Open Lesson Format**. Når menigheten din har lagt til en leverandør, kan du planlegge leksjonene deres for klasserommene dine rett ved siden av Lessons.church-biblioteket.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Forstå hvordan innhold er organisert ved å lese [Programmer og studier](./programs-and-studies.md)
- For å legge til en leverandørtilkobling trenger du en [Lessons.church-konto](../getting-started/creating-account.md) med tilgang til menighetens klasseromsplaner

</div>

## Hva er eksterne leverandører?

En ekstern leverandør er en organisasjon som publiserer menighetens læreplan ved hjelp av Open Lesson Format -- en standard som gjør det mulig å dele leksjonsinnhold på tvers av plattformer. Når en leverandør gjør innholdet sitt tilgjengelig i dette formatet, kan Lessons.church lese det og vise leksjonene med samme oppsett som sine egne.

Dette betyr at du får tilgang til et større utvalg av læreplaner uten å måtte besøke flere nettsteder.

## Legge til leverandørtilkoblinger

Hvis menigheten din bruker en læreplanleverandør som støtter Open Lesson Format:

1. Logg inn på Lessons.church-kontoen din.
2. Klikk på **Eksterne leverandører** i navigasjonen.
3. Klikk på **Legg til leverandør**, skriv inn et **Leverandørnavn** og leverandørens **API-URL**, og klikk på **Lagre**.

Se [Tredjeparts leverandører](../admin/third-party-providers.md) for de fullstendige trinnene.

:::info
En ekstern leverandør legges bare til for menigheten din. Programmene deres vises ikke på Lessons.church sin offentlige startside eller i søk.
:::

## Bruke eksternt innhold

Når en leverandør er lagt til, er programmene, studiene og leksjonene deres tilgjengelige når du planlegger:

1. Når du [legger til en leksjon i et klasseroms plan](../classrooms/scheduling-lessons.md), velger du leverandøren under **Leverandør**.
2. Velg **Program**, **Studie**, **Leksjon** og **Lokale** på samme måte som du ville gjort for en Lessons.church-leksjon.
3. I klasseromsplanen klikker du på **Vis leksjon** under en planlagt ekstern leksjon for å åpne den. Den bruker samme oppsett som innebygde leksjoner -- **Start Lesson**, sidepanelet for lokalet, seksjoner, roller, handlinger, videoer og nedlastinger -- på en adresse som begynner med `lessons.church/external/`. Derfra kan du klikke på brødsmulene for å bla i leverandørens studie- og programsider.
4. Frivillige som er koblet til klasserommet, åpner den samme leksjonen fra B1-appen, og klasserommets offentlige side viser den som alle andre leksjoner.

:::note
Leksjoner fra eksterne leverandører kan ikke [tilpasses](../customization/customizing-lessons.md). Bare Lessons.church-leksjoner viser lenken **Tilpass**.
:::

## For innholdsskapere

Hvis du er en utgiver av læreplaner som er interessert i å gjøre innholdet ditt tilgjengelig på Lessons.church, gir Open Lesson Format en standardisert måte å dele programmene, studiene og leksjonene dine på. Kontakt Lessons.church-teamet eller besøk utviklerdokumentasjonen for integrasjonsdetaljer.

:::tip
For trinn-for-trinn-instruksjoner om å legge til, redigere og slette en leverandør, se [Tredjeparts leverandører](../admin/third-party-providers.md).
:::

---
title: "Administrering av leksjoner"
description: "Opprett en leksjon i Lessons.church-administrasjonen med navn, tittel, slug, beskrivelse, kopi til foreldre og trailer, og legg deretter til stedene som holder innholdet."
---

# Administrering av leksjoner

<div class="article-intro">

Leksjoner er de enkelte undervisningsøktene i et studie. Hver leksjon representerer det som skjer under ett klassemøte. Denne veiledningen dekker leksjonens detaljer og steder; seksjonene, rollene og handlingene inne i et sted er beskrevet i [Bygge stedsinnhold](./sections-roles-actions.md).

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Opprett et program](./managing-programs.md) og [legg til et studie](./managing-studies.md) i det
- Ha administratortillatelser for Lessons.church (se [Oversikt over administrasjon](./index.md))

</div>

## Opprette en leksjon

1. Åpne **Admin**, klikk på programmet, og klikk på studiekortet for å utvide leksjonene.
2. Klikk **Add lesson to this study**.
3. Fyll ut skjemaet **Add Lesson**:
   - **Lesson Image** -- Klikk på boksen for å laste opp og beskjære et miniatyrbilde i 16:9.
   - **Live** -- **No** skjuler leksjonen fra den offentlige siden; **Yes** publiserer den.
   - **Order** -- Plassering i studiet.
   - **Lesson Name** -- Påkrevd. Den korte etiketten, vanligvis «Lesson 1», «Lesson 2» og så videre.
   - **Title** -- Den beskrivende tittelen, for eksempel «Jesus Feeds 5,000». Leksjonskort viser begge.
   - **URL Slug** -- Skriv inn en slug og klikk på **Check** før du lagrer. Den fullstendige leksjonsadressen vises når den er sjekket. Hvis en annen leksjon allerede bruker slugen, nevner en advarsel den; endre slugen, eller trykk **Save** igjen for å beholde den.
   - **Description** -- Katalogtekst for lærere som blar på lessons.church. Vises på leksjonskortet og under tittelen på leksjonssiden.
   - **Parent take-home** -- Se nedenfor.
   - **Video Embed URL** -- Valgfri innbyggingsadresse for trailer.
4. Klikk **Save**. Leksjonen vises i studiets liste; klikk på den igjen for å legge til steder.

## Kopi til foreldre

Hver leksjon har en valgfri gruppe felt for **Parent take-home** under Description. Dette er det foreldre ser i B1-gruppen sin etter timen, og på klasserommets offentlige side. Det er ikke en andre leksjonsbeskrivelse.

| Felt | Formål |
|---|---|
| **Bottom line** | Én setning. «God keeps His promises.» |
| **Verse** | Referanse til minnevers og kort tekst. |
| **Question** | Ett spørsmål for bilturen som foreldre kan stille uten en PDF. |
| **Optional note** | Ekstra (bønneemne, familieaktivitet). Markdown. Skjult når den er tom. |

Hovedpoenget og ett spørsmål betyr mer enn en oversikt. La alle fire stå tomme hvis du ikke har noe til foreldrene den uken; da vises ingenting.

Ikke legg kopi til foreldre i **Description**. Description er katalogtekst for lærere.

## Redigere eller slette en leksjon

Klikk på leksjonsraden for å åpne **Edit Lesson**, endre et felt og klikk **Save**. For å fjerne en leksjon klikker du på knappen **Delete lesson** (søppelbøtte) og bekrefter.

## Forstå leksjonsstrukturen

Hver leksjon er organisert i flere lag:

- **Steder** -- Ulike versjoner av leksjonen for ulike aldersgrupper eller oppsett. For eksempel kan du ha et sted «Preschool» og et sted «Elementary» for samme leksjon. Menigheter velger et sted når de planlegger.
- **Seksjoner** -- Delene innenfor et sted, for eksempel «Welcome», «Video», «Bible Story» og «Activity». Seksjonene styrer flyten i klassetiden.
- **Roller og handlinger** -- Innenfor hver seksjon tildeler du roller (for eksempel «Leader» eller «Small Group Leader») og gir hver rolle spesifikke handlinger.

## Legge til et sted

1. Åpne leksjonen og klikk på fanen **Venues** i panelet. (Fanen er tilgjengelig når leksjonen er lagret.)
2. Klikk **Add Venue**.
3. Skriv inn **Order** og et **Venue Name** (for eksempel «Preschool» eller «Elementary»), og klikk deretter **Save**.
4. Stedet vises i listen **Venues**. Klikk på ikonet **Edit Venue** (blyant) for å gi det nytt navn, endre rekkefølgen eller slette det, eller klikk på stedsnavnet for å åpne struktursiden og begynne å legge til seksjoner. Se [Bygge stedsinnhold](./sections-roles-actions.md).

## Leksjonsfiler

Klikk på fanen **Files** for å legge ved ukens medier og utskrifter -- undervisningsvideoen, lysbilder, et aktivitetsark eller en fargeleggingsside. Filer som legges ved her, tilbys i denne leksjonens Play- og Download-handlinger under gruppen **Lesson**. Se [Administrere filer og medier](./managing-files.md).

:::tip
Bygg leksjonen fra frivillighetens perspektiv. Gå gjennom seksjonene og handlingene i rekkefølge, og spør deg selv om en frivillig som er der for første gang kan følge med uten annen forberedelse.
:::

## Relaterte artikler

- [Bygge stedsinnhold](./sections-roles-actions.md) -- Fyll et sted med seksjoner, roller og handlinger
- [Administrere filer og medier](./managing-files.md) -- Last opp leksjonens videoer og utskrifter
- [Administrere studier](./managing-studies.md) -- Organiser leksjoner i studiegrupper
- [Statistikk](./statistics.md) -- Følg med på hvordan leksjonene dine brukes

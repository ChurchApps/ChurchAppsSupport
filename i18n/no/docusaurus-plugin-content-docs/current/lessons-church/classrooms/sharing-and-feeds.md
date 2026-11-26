---
title: "Klassesider, feeder og B1-grupper"
sidebar_label: "Deling og feeder"
description: "Del et Lessons.church-klasseroms nylige eller kommende leksjoner med foreldre og lærere, koble det til B1-grupper, og hent feed-adressen for digital skilting."
---

# Klassesider, feeder og B1-grupper

<div class="article-intro">

Hvert klasserom i Lessons.church-portalen har en offentlig side, en spilleliste-feed og to valgfrie lenker til B1-grupper. Sammen lar de foreldre se hva barna deres har studert, lar lærere se hva som kommer, og lar en TV eller skiltspiller vise den planlagte leksjonen. Denne veiledningen dekker hver av dem og hvor du finner lenkene.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- [Sett opp minst ett klasserom](./setting-up-classrooms.md) i portalen
- [Planlegg en leksjon](./scheduling-lessons.md) til det, slik at sidene og feedene har noe å vise

</div>

## Åpne abonnementsboksen

1. Logg inn og gå til **Schedules** (portalens side **Classroom Management**).
2. I boksen **Classrooms** klikker du på ikonet **Subscribe to feed** (RSS) ved siden av et klasserom.
3. Boksen **Subscribe** åpnes over planen med tre seksjoner: **Display in Your Classroom**, **Use with Digital Signage** og **Share Your Current Lesson**. Klikk på **Done** for å lukke den.

Hver lenke i boksen gjelder for klasserommet du klikket på.

## Vis i klasserommet ditt

Den enkleste måten å spille planlagte leksjoner på en TV i klasserommet er den gratis appen [FreePlay](https://freeplay.church). Koble den til menigheten din, så spiller den det som står i klasseromsplanen. Se [FreePlay-dokumentasjonen](/docs/freeplay/) for oppsett. Ledere følger leksjonen på telefonene sine gjennom B1-appen, beskrevet i [Undervisning fra B1-appen](../presenting/b1-teacher-view.md).

## Bruk med digital skilting

Hvis du allerede kjører programvare for digital skilting, har klasserommet en spilleliste-feed du kan peke den mot:

1. I boksen **Subscribe**, under **Use with Digital Signage**, høyreklikker du på **this url** og kopierer lenken. Den har formen `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Legg den til i skiltprogramvaren din. Boksen lenker til SignPresenters veiledning for å koble til en Lessons.church-feed; andre spillere som godtar en JSON-spillelisteadresse, fungerer på samme måte.

Feeden returnerer alltid mediene for leksjonen som er planlagt for klasserommet akkurat nå, så du setter den opp én gang, og den følger planen din.

## Del den nåværende leksjonen din

Hvert klasserom har en offentlig side på `https://lessons.church/classroom/CLASSROOM_ID`. Ingen trenger å logge inn for å åpne den.

- **For foreldre og elever** -- Lenk til **denne siden** (den første lenken under **Share Your Current Lesson**). Den har klasseromsnavnet etterfulgt av **Lesson** som tittel og lister de nyeste leksjonene, opptil fire, nyeste først. Hvert element viser datoen, leksjonsbildet, navn, tittel og beskrivelse, og når læreplanen inkluderer hjemmeinnhold for foreldre, viser den også **Bottom line**, **Verse**, **Question** og eventuelle valgfrie merknader. Når du klikker på et element, åpnes hele leksjonen.
- **For lærere** -- Del den andre lenken, som legger `?upcoming=1` til adressen. Den versjonen lister de neste fire planlagte leksjonene, tidligst først, slik at lærerne kan forberede seg på forhånd.

:::tip
Siden viser menighetens logo øverst når en er lastet opp i B1 Admin. Følg lenken **here** i boksen Subscribe (den åpner innstillingene i B1 Admin) for å laste opp en.
:::

## Koble et klasserom til B1-grupper

Redigeringsskjemaet for klasserom har to valgfrie gruppefelt som kobler klasserommet til B1-appen:

1. I boksen **Classrooms** klikker du på ikonet **Edit classroom** (blyant).
2. Velg et **Volunteer Team (optional)**. Listen viser menighetens team fra B1. Medlemmer av det teamet får tilgang til klasseromsets kommende leksjoner i B1-appen.
3. Velg en **Parent/Student Group (optional)**. Listen viser menighetens vanlige grupper. Medlemmer av den gruppen får tilgang til nylige leksjoner i B1-appen.
4. Klikk på **Save**.

La et av feltene stå på **None** hvis du ikke bruker det. Se [Undervisning fra B1-appen](../presenting/b1-teacher-view.md) for hva teammedlemmer ser.

:::info
Menigheter som planlegger leksjoner gjennom tjenesteplaner i B1 Admin, ser hjemmeinnhold for foreldre på gruppens side i B1 i stedet. Klasseromssiden som beskrives her, gjelder for menigheter som planlegger i Lessons.church-portalen.
:::

## Relaterte artikler

- [Opprette klasserom](./setting-up-classrooms.md) -- opprett og rediger klasserom
- [Planlegge leksjoner](./scheduling-lessons.md) -- legg leksjoner i klasseromskalenderen
- [Undervisning fra B1-appen](../presenting/b1-teacher-view.md) -- hvordan frivillige åpner leksjoner på telefonene sine
- [Administrere leksjoner](../admin/managing-lessons.md) -- der innholdsadministratorer legger inn feltene for hjemmeinnhold til foreldre

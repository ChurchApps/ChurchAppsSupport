---
title: "Gruppekalender"
description: "Planlegg møter og gjentakende hendelser i en gruppekalender i B1 Admin og B1.church, med masseplanlegging, svar på invitasjoner og kalenderabonnement."
---

# Gruppekalender

<div class="article-intro">

Hver gruppe i B1 kan ha sin egen hendelseskalender. Gruppeledere bruker den til å planlegge møter, aktiviteter og gjentakende hendelser, mens alle gruppemedlemmer kan se kommende hendelser og delta i samtaler om dem. Kalenderen holder gruppen organisert og sørger for at alle er informert om det som kommer.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en gruppe opprettet i B1 Admin med minst ett medlem. Se [Opprette grupper](creating-groups.md) og [Gruppemedlemmer](group-members.md).
- For å legge til eller redigere kalenderhendelser i B1.church må du være utpekt som gruppeleder. Se [Utpeke gruppeledere](group-members.md#designating-group-leaders) for instruksjoner.

</div>

## Åpne gruppekalenderen {#accessing-the-group-calendar}

Medlemmer og gruppeledere ser gruppekalenderen i medlemsappen B1.church. Ansatte kan også planlegge og administrere hendelser fra gruppens side i B1 Admin (se [Masseopprette hendelser i B1 Admin](#bulk-creating-events-in-b1-admin)).

For å åpne kalenderen i B1.church:


1. Fra B1 Admin klikker du på **rullegardinmenyen** øverst til høyre på skjermen.
2. Velg **Switch App**.
3. Velg **B1.church**.
4. Åpne **Groups** (en fane i bunnmenyen på telefon, eller i toppmenyen på datamaskin).
5. Velg gruppen din fra listen.
6. Under **Next event** klikker du **All events** for å åpne gruppens visning **Events**. Bruk bryteren **Calendar** der for en månedsvisning.

:::info
Gruppeledere legger til og redigerer enkelthendelser i B1.church. Hendelsene til den samme gruppen kan også opprettes og administreres i B1 Admin.
:::

## Legge til en hendelse {#adding-an-event}

1. Fra gruppekalenderen klikker du **Add Event**.
2. Skriv inn en **title** for hendelsen.
3. Skriv en kort **description** av hva hendelsen handler om.
4. Du kan eventuelt skrive inn en **Location** for hendelser som holdes utenfor kirken (for eksempel *City Park, shelter 3*). Den vises på hendelsens side i appen.
5. Angi **start time** og **end time**.
6. Klikk **Save** for å legge hendelsen til i kalenderen.

## Sette opp gjentakende hendelser {#setting-up-recurring-events}

Hvis gruppen din møtes etter en fast plan, kan du sette hendelser til å gjentas automatisk:

1. Når du oppretter eller redigerer en hendelse, kryss av i boksen **Recurring**.
2. Velg hvordan hendelsen skal gjentas:
   - **Interval** – angi antall dager mellom hver gang. Hvis du skriver «7», gjentas hendelsen hver 7. dag.
   - **Frequency** – velg å gjenta etter **day**, **week** eller **month**.
3. Lagre hendelsen. Den vises nå i kalenderen ved hver planlagte forekomst.

:::tip
For en gruppe som møtes hver lørdag, sett frekvensen til «week» og velg lørdag. Hendelsen fylles da automatisk ut i kalenderen framover.
:::

## Masseopprette hendelser i B1 Admin {#bulk-creating-events-in-b1-admin}

Gruppens side i B1 Admin har også en seksjon **Calendar** der ansatte kan planlegge en hel sesong med møter på én gang. Å lagre hendelser her krever **Rediger innhold**, eller at du er leder for gruppen:

1. Åpne gruppen i B1 Admin, og klikk **All events** i seksjonen **Calendar**.
2. Klikk **+ Add Events** for å åpne dialogen **Add Recurring Events**.
3. Kontroller **Title** (den starter med gruppens navn) og legg eventuelt til en **Description**.
4. Velg datoene for **First Meeting** og **Last Meeting**, klokkeslettene **Start** og **End**, og hvor ofte den skal **Repeats** – **Weekly** eller **Every 2 Weeks**, på ukedagen for det første møtet. For ett enkelt møte bruker du samme dato for begge.
5. Velg **Visibility** – **Public** eller **Private**.
6. **Skip holidays** er avkrysset som standard, så møtedatoer som faller på en helligdag, blir ikke avkrysset og merkes med navnet på helligdagen.
7. Gå gjennom listen over møtedatoer og fjern krysset for alle du vil hoppe over.
8. La **Allow RSVPs** være avkrysset hvis du vil at medlemmene skal kunne svare på disse hendelsene (se nedenfor), og klikk deretter **Save**.

Hendelseslisten i B1 Admin har knappene **Upcoming** og **Past** over seg. **Upcoming** viser hendelser som ikke er avsluttet ennå, pluss gjentakende serier som fortsatt går, med den nærmeste først. **Past** viser alle tidligere hendelser gruppen har hatt, med den nyeste først. Hver rad viser hendelsens **Title**, **Start**, hvordan den **Repeats** (**One time**, **Weekly** eller **Every 2 Weeks**, med datoen serien går **until**), antallet **Skipped Dates**, **Visibility** og **RSVPs**. Personer med **Rediger innhold** ser en lenke **Delete** på hver rad; klikk på den og bekreft for å fjerne hendelsen og alle forekomstene av den. (Ledere uten den tillatelsen redigerer og sletter gruppens hendelser i B1.church, som beskrevet under.)

## Svar på hendelser (RSVP) {#event-rsvps}

Gruppehendelser kan samle inn svar på invitasjon (RSVP) – et **Yes**, **No** eller **Maybe** for hver forekomst av hendelsen.

- **Allow RSVPs** er på som standard for hendelser som opprettes via dialogen for masseopprettelse. Fjern krysset for å slå av svar for disse hendelsene. Hendelser der svar er slått av, vises som **Disabled** i gruppens hendelsesliste.
- I hendelseslisten for gruppen i B1 Admin viser hver hendelse et sammendrag av svarene (for eksempel «5 yes · 2 maybe · 1 no»). Klikk på det for å åpne deltakerlisten **RSVP Responses**, som viser hvem som er **Going**, **Maybe** eller **Not Going** for hver forekomst.

:::tip
Svar på invitasjon gir ledere et antall deltakere uten formaliteten ved full påmelding. For betalte påmeldinger eller hendelser med kapasitetsgrenser, bruk [påmelding til hendelser](../calendars/creating-calendars.md#enabling-event-registration) i stedet.
:::

## Se kalenderen {#viewing-the-calendar}

Gruppekalenderen har flere visningsalternativer:

- **Month** – se hele måneden et øyeblikk.
- **Week** – fokuser på inneværende uke.
- **Day** – se én dag i detalj.
- **Agenda** – se en liste over kommende hendelser i kronologisk rekkefølge.

Bytt mellom visningene med knappene øverst i kalenderen.

## Hendelsesdetaljer og samtaler {#event-details-and-conversations}

Klikk på en hendelse for å se detaljene. Fra visningen med hendelsesdetaljer:

- **Medlemmer og ledere** kan starte samtaler og skrive kommentarer om hendelsen.
- **Ledere** kan redigere detaljene for hendelsen, endre tidspunkter eller slette hendelsen.

:::warning
Å slette en hendelse fjerner den permanent. Når du redigerer eller sletter en gjentakende hendelse, blir du spurt om du vil endre **Just this date**, **This and all following dates** eller **All dates**, slik at du kan avlyse ett enkelt møte uten å berøre resten av serien.
:::

## Abonnere på kalenderen {#subscribing-to-the-calendar}

Du kan synkronisere gruppekalenderen med din personlige kalender:

1. Fra siden for gruppekalenderen klikker du **Subscribe**.
2. Følg instruksjonene for å legge kalenderen til i Google Kalender, Apple Kalender, Outlook eller en annen kalenderapp som støtter abonnementer.

:::tip
Med et abonnement holder du den personlige timeplanen din synkronisert med gruppens hendelser, uten å måtte sjekke B1 separat. Endringer som gruppelederne gjør, vises automatisk i den synkroniserte kalenderen din.
:::

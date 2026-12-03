---
title: "Grupper i B1 Admin"
sidebar_label: "Grupper"
description: "Sett opp og organiser grupper i B1 Admin, inkludert kategorier, medlemmer, kalendere og forespørsler om å bli med, med en veiledning til å finne siden Groups."
---

# Grupper

<div class="article-intro">

Seksjonen **Groups** lar deg organisere menighetens medlemmer i tjenester, smågrupper, bibelstudier, komiteer og mer. Grupper er ryggraden i fellesskapslivet i menigheten, og denne seksjonen gir deg verktøyene til å opprette, administrere og kommunisere med alle grupper på ett sted. Merk at **Teams** er adskilt fra Groups – Teams brukes til tjenesteplanlegging og planlegging av frivillige.

</div>

## Oversikt {#overview}

Grupper er organisert etter **kategori**. En kategori er en hovedetikett, for eksempel «Smågrupper», «Tjenester» eller «Komiteer». Hver kategori kan inneholde flere grupper, slik at det er enkelt å holde beslektede grupper sammen.

Når du åpner siden Groups, ser du et felt **Search groups...**, en rad med kategoriknapper og en tabell over gruppene dine. Hver gruppe viser kategorien og merkelappene under navnet, sammen med antall medlemmer. Skriv i søkefeltet for å finne en gruppe etter navn eller kategori, klikk **All** eller navnet på en kategori for å filtrere listen (de fem største kategoriene vises som knapper; resten ligger under **More categories**), og klikk på kolonneoverskriften **Name** eller **People** for å sortere. Hvis menigheten din har mer enn én [campus](../settings/campuses.md), gir en andre rad med knapper deg mulighet til å vise bare gruppene til én campus: klikk navnet på en campus, eller **All campuses** for å vise alle. En linje over tabellen teller resultatene (for eksempel «8 of 24 groups»); klikk **Clear filters** ved siden av for å vise alle grupper igjen. Klikk på navnet til en gruppe for å åpne siden – se [Gruppesiden](./group-page.md) for en gjennomgang.

Personer med **Edit Groups** ser også en knapp **Show archived** etter kategoriene. Den bytter listen ut med de arkiverte gruppene dine, med en lenke **Restore** på hver. Se [Arkivere en gruppe](./creating-groups.md#archiving-a-group).

Sidetoppen har knapper for resten av seksjonen:

- **Group Health** – sammenlign medlemstall og oppmøte på tvers av alle grupper. Se [Gruppenes helse](./groups-health.md). Krever **View Group Members**.
- **pending requests** (for eksempel «2 pending requests») – vises for personer med **Edit Group Members** når folk venter på å bli med i en gruppe. Se [Forespørsler om å bli med i grupper](./group-join-requests.md#for-administrators).
- **Share** – få en lenke og QR-kode til menighetens offentlige gruppeside. Se [Dele en gruppelenke](./creating-groups.md#sharing-a-group-link).
- **Export** – last ned listen over grupper som en CSV-fil (`groups.csv`). Den har én rad per gruppe med kolonner som **Name**, **Category**, **Campus Id**, **Join Policy**, **Meeting Time**, **Meeting Location**, **Labels**, **Label Count**, **Member Count** og **Tags**, i tillegg til gruppens øvrige innstillinger. Krever **Edit Groups**.
- **Add Group** – opprett en gruppe. Se [Opprette grupper](./creating-groups.md). Krever **Edit Groups**.

:::info
Listen viser bare vanlige grupper. Tjenesteteam og tjenesteområder administreres fra [Tjeneste](../serving/index.md), og [konfidensielle grupper](./creating-groups.md#configuring-group-settings) er skjult for alle som ikke er medlemmer, med mindre de har **View Group Members**, **Edit Groups** eller **View People**.
:::

## Hva du kan gjøre {#what-you-can-do}

Her er hva du kan gjøre i seksjonen Groups:

1. **Opprette og organisere grupper** – legg til nye grupper innenfor kategorier for å speile hvordan menigheten din er bygget opp. Se [Opprette grupper](./creating-groups.md).

2. **Finne deg frem i en gruppe** – hver gruppes side viser detaljene og statusflaggene, handlingene, og oppsummeringer av medlemmene, øktene, kalenderen, skjemaene, notatene og helsen. Se [Gruppesiden](./group-page.md).

3. **Administrere gruppemedlemmer** – legg til og fjern medlemmer, utpek ledere og kommuniser med gruppene dine. Se [Gruppemedlemmer](./group-members.md).

4. **Planlegge hendelser** – hver gruppe kan ha sin egen kalender for møter, hendelser og gjentakende aktiviteter. Se [Gruppekalender](./group-calendar.md).

5. **Administrere forespørsler om å bli med** – når en gruppe bruker påmeldingspolicyen **Request**, gjennomgår du innkomne forespørsler om medlemskap og godkjenner eller avslår dem. Se [Forespørsler om å bli med i grupper](./group-join-requests.md).

6. **Registrere oppmøte** – grupper som følger oppmøte har økter der du merker hvem som kom, skriver ut oppmøtelister og eksporterer resultatene. Se [Registrere oppmøte](../attendance/recording-attendance.md).

7. **Eksportere gruppedata** – last ned medlemslister for en hvilken som helst gruppe som en CSV-fil, til bruk i regneark eller utsendelser. Se [Gruppemedlemmer](./group-members.md#exporting-group-data) for eksportinstruksjoner.

8. **Sjekke gruppenes helse** – se medlemsvekst, frafall og oppmøte for alle grupper i én tabell. Se [Gruppenes helse](./groups-health.md).

## Hvem kan gjøre hva {#who-can-do-what}

B1 Admin viser hver knapp bare til personer der rollen tillater det. Kort fortalt: **Edit Groups** administrerer selve gruppene (legge til, redigere, duplisere, arkivere, slette, eksportere); **View Group Members** og **Edit Group Members** dekker å se og endre hvem som er i en gruppe, godkjenne forespørsler om å bli med, og sende e-post eller varsle medlemmer; **Edit Attendance** og **View Attendance** dekker økter; og gruppeledere får ledernotater, koblede skjemaer og utskrift av medlemslister for sine egne grupper. Hele tabellen finnes i [Gruppesiden](./group-page.md#who-can-do-what).

## Komme i gang {#getting-started}

For å åpne Groups går du til [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvider **People** og klikker **Groups**. Du ser alle eksisterende grupper, som du kan filtrere etter kategori.

:::tip
Hvis du akkurat er i gang, start med å lage noen kategorier som passer til menighetens struktur (for eksempel «Tjenester», «Smågrupper», «Komiteer»). Legg deretter til enkeltgrupper i hver kategori. Se [Opprette grupper](./creating-groups.md) for en trinnvis gjennomgang.
:::

:::info
Gruppemedlemmer må først finnes i [personregisteret](../people/adding-people.md) ditt før de kan legges til i en gruppe. Hvis du setter opp B1 for første gang, [importer medlemsdataene dine](../people/importing-data.md) før du oppretter grupper.
:::

---
title: "Utvalgt kalender"
description: "Sett opp en utvalgt kalender for hele menigheten i B1 Admin som henter hendelser fra flere grupper, og del den deretter på nettstedet ditt, via ICS-abonnement eller som en nedlasting."
---

# Utvalgt kalender

<div class="article-intro">

En utvalgt kalender samler hendelser fra flere grupper i én felles kalendervisning. Dette er ideelt for å lage en kalender for hele menigheten som viser alt som skjer på tvers av alle tjenester og grupper, samlet på ett sted.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp [gruppene](../groups/creating-groups.md) hvis hendelser du vil ha med
- Sørg for at gruppeledere har lagt til hendelser i sine respektive grupper
- Gjør deg kjent med grunnleggende om [Opprette kalendere](./creating-calendars.md)

</div>

## Opprette en utvalgt kalender {#creating-a-curated-calendar}

1. I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Calendars** og klikker **Calendars**.
2. Klikk **Add Calendar** for å opprette en ny utvalgt kalender.
3. Gi kalenderen et **Calendar Name** (for eksempel «Menighetsarrangementer» eller «Denne uken i menigheten vår»).
4. Klikk **Create** for å lagre den.

## Legge til grupper i kalenderen {#adding-groups-to-your-calendar}

1. Klikk på navnet til den nye kalenderen (eller **Manage Events** på raden) for å åpne den.
2. Klikk **Add Group** over kalenderen. Grupper du legger til, vises i listen **Groups in Calendar** på venstre side av siden.
3. Velg en gruppe i **Select a Group**. Alle vanlige grupper i menigheten vises i listen, også grupper du ikke er medlem av (tjenesteteam er ikke med).
4. Velg **Add all the events of the group**, eller **Add specific events** og klikk på hendelsene du vil ha med. Bare gruppens offentlige hendelser kan velges én og én.
5. Klikk **Save**.
6. Gjenta prosessen for å legge til så mange grupper du vil ha med.

Hver hendelse vises bare én gang, selv om du la den til enkeltvis og også la til hele gruppen. Listen **Groups in Calendar** viser bare grupper som er lagt til med alle hendelsene sine.

For å fjerne noe fra kalenderen klikker du på hendelsen og velger **Remove from Calendar**. Hendelsen blir liggende i gruppen sin. Hvis hendelsen kom fra en hel gruppe, fjerner du alle hendelsene i gruppen fra denne kalenderen.

:::tip
Legg til alle de aktive tjenestegruppene dine for å lage en helhetlig kalender som gir menigheten et fullstendig bilde av alt som skjer i menigheten hver uke.
:::

## Dele kalenderen din {#sharing-your-calendar}

Når den utvalgte kalenderen er satt opp, kan du dele den på flere måter:

- **Legg den inn på nettstedet ditt** – legg til et **Calendar**-element på en side for å vise kalenderen som et månedsrutenett eller som flis med kommende hendelser, eventuelt begrenset til hendelser med én etikett. Hver hendelse lenker til sin egen side på nettstedet ditt. Se [Bruke Calendar-elementet](../website/page-editor.md#using-the-calendar-element).
- **Bygg inn på et nettsted utenfor B1** – klikk **Embed code** på kalenderens side for kode du kan lime inn på et nettsted du er vert for andre steder (se [Bygge inn B1 på ditt eget nettsted](../website/embedding.md)).
- **Abonner via ICS** – klikk **Subscribe** over kalenderen og velg **Copy ICS Link** («Copied to clipboard» bekrefter det). Menigheten din kan lime inn denne lenken i Google Kalender, Apple Kalender, Outlook eller en annen kalenderapp for å holde seg oppdatert. Lenken krever ingen innlogging, så du kan legge den ut på nettstedet ditt eller i et nyhetsbrev; kalenderappen oppdaterer den etter egen plan, vanligvis noen timer. Strømmen inneholder alle offentlige hendelser i kalenderen, både hele gruppens hendelser og de du valgte enkeltvis, og gjentakende hendelser beholder reglene og hoppede datoer sine.
- **Last ned ICS-filen** – klikk **Subscribe** og velg **Download ICS File** for å lagre et engangs-øyeblikksbilde `calendar.ics` som kan importeres til en kalenderapp. I motsetning til lenken oppdateres ikke en nedlastet fil.
- **Skriv ut** – klikk **Print** på kalenderens side for en utskriftsvennlig månedsvisning med menighetens logo og navn øverst. Se [Kalendersiden for detaljer](./creating-calendars.md#the-calendar-detail-page).
- **Del én hendelse** – klikk en hendelse og velg **Share** for dens egen lenke og QR-kode. Se [Dele lenken til en hendelse](./creating-calendars.md#sharing-an-event-link). Hver offentlige hendelsesside tilbyr også en nedlasting *Add to my calendar* av bare den hendelsen.

En [gruppes egen kalender](../groups/group-calendar.md#subscribing-to-the-calendar) har sin egen abonnementslenke, slik at en liten gruppe kan abonnere på bare sine hendelser.

:::info
Når gruppeledere legger til nye hendelser i sine [grupper](../groups/creating-groups.md), dukker disse hendelsene automatisk opp i den utvalgte kalenderen din. Du trenger ikke oppdatere den utvalgte kalenderen manuelt hver gang en ny hendelse legges til.
:::

:::note Private hendelser
Bare **offentlige** hendelser vises i den utvalgte kalenderen på nettstedet ditt og i ICS-abonnementet. I B1 Admin ser ansatte som kan redigere innhold også gruppens **private** hendelser i den utvalgte kalenderen, slik at du kan kontrollere hele timeplanen mens du setter kalenderen sammen.
:::

## Neste steg {#next-steps}

- [Opprette kalendere](./creating-calendars.md) – lær det grunnleggende om å opprette kalendere
- [Oversikt over kalendere](./index.md) – gå tilbake til oversikten over kalendere

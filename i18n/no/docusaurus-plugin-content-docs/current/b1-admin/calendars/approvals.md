---
title: "Kalendergodkjenninger"
description: "Gjennomgå ventende bookingforespørsler for rom og ressurser i B1 Admin, sjekk for konflikter, godkjenn eller avslå dem, og se tilbake på tidligere beslutninger under Historikk."
---

# Kalendergodkjenninger

<div class="article-intro">

Siden Approvals er der administratorer gjennomgår og behandler ventende bookingforespørsler for rom og ressurser, samt kalenderhendelser som må godkjennes før de publiseres.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Konfigurer rom eller ressurser med en **Approval Group** i [Rom og ressurser](./rooms-resources.md)
- Du trenger tillatelsen **Edit Content**, eller **Resolve Calendar Conflicts & Approvals** (begge finnes i seksjonen **Content** i [Roller og tillatelser](../settings/roles-permissions.md)). Uten **Edit Content** vises ikke menyen **Calendars** – åpne i stedet Approvals fra lenken for ventende godkjenninger på **Dashboard** eller fra godkjenningse-posten.

</div>

## Åpne Approvals {#opening-approvals}

I B1 Admin åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Calendars** og klikker **Approvals**. Ventende bookingforespørsler og hendelser som venter på gjennomgang, vises her. Bruk knappene **Pending** og **History** øverst for å bytte mellom forespørsler som fortsatt må avgjøres, og de som allerede er avgjort.

## Bookingforespørsler {#booking-requests}

Når noen booker et rom eller en ressurs som har en **Approval Group**, og personen ikke er medlem av den gruppen, vises forespørselen i seksjonen **Room & Resource Requests**. (Bookinger fra medlemmer av Approval Group godkjennes automatisk.) Medlemmer av Approval Group får også en sammendragsepost med de nye ventende forespørslene for gruppen sin og en lenke til denne siden; sammendrag sendes omtrent hver halvtime, slik at én e-post kan dekke flere forespørsler. Hver rad viser:

- Navnet på hendelsen og dato/klokkeslett
- Rommet eller ressursen som forespørres (med antall for ressurser med flere enheter)
- **Requested by**, personen som ba om den, med lenke til posten deres
- En statusmerkelapp som viser om forespørselen har konflikter

### Konfliktindikatorer {#conflict-indicators}

Hvis en forespørsel overlapper en annen booking eller sperring for samme rom eller ressurs, viser statusen et merke **Conflicts**; hold musepekeren over det for å se detaljene. Forespørsler uten overlapp viser **No conflicts**. Gjennomgå konfliktende forespørsler nøye før du godkjenner noen av dem.

### Godkjenne eller avslå {#approving-or-rejecting}

Hold musepekeren over en bookingforespørsel og klikk **Approve** eller **Reject**. Den som ba om forespørselen, får beskjed om avgjørelsen (se [Avslag med begrunnelse](#rejecting-with-a-reason)), og en melding «Booking approved.» eller «Booking rejected.» bekrefter det. Godkjente bookinger låses til det rommet eller den ressursen for hendelsen; avslåtte bookinger frigjør tidspunktet for andre.

Hver bookingforespørsel har også **Edit**, som åpner hendelsen bookingen tilhører, og **Delete**, som fjerner bare den rom- eller ressursforespørselen etter at du har bekreftet (selve hendelsen forblir). **Delete** krever tillatelsen **Edit Content**. Begge finnes også under **History**.

Når du klikker **Approve**, åpnes en dialog **Approve booking**, slik at du også kan publisere hendelsen i samme steg:

1. Kryss av for **Publish to public calendar** for å gjøre hendelsen offentlig i kalenderen til gruppen. La det stå umerket for å godkjenne bookingen uten å endre synligheten til hendelsen.
2. Når **Publish to public calendar** er avkrysset, kan du eventuelt velge en utvalgt kalender fra **Also add to calendar** for å legge hendelsen til i en av dine [utvalgte kalendere](./curated-calendar.md) også. La det stå på **None** for å hoppe over dette. (Denne boksen vises bare hvis du har tillatelsen **Edit Content**; **Resolve Calendar Conflicts & Approvals** alene kan publisere, men ikke legge til i en utvalgt kalender.)
3. Klikk **Approve**.

## Avslag med begrunnelse {#rejecting-with-a-reason}

Når du klikker **Reject** på en bookings- eller hendelsesforespørsel, åpnes dialogen **Reject Request**, som spør «Are you sure you wish to reject this request?» og har en boks for **Reason (optional)** (opptil 500 tegn).

1. Skriv begrunnelsen hvis du vil at den som ba om forespørselen skal vite hvorfor, for eksempel «Salen blir pusset opp den uken; prøv kapellet.» La feltet stå tomt for å sende bare avgjørelsen.
2. Klikk **Reject**.

Den som ba om forespørselen, får et varsel i B1-appen. Uten begrunnelse står det for eksempel *Your request for Fellowship Hall for "Youth Lock-In" was rejected.*; med begrunnelse følger teksten du skrev etter avgjørelsen, etter et kolon. Godkjenninger sender det samme varselet med *approved*. Varselet lenker til medlemmets side **My Requests**.

## Ventende hendelser {#pending-events}

Hendelser som medlemmer ber om (for eksempel fra **Request an Event** i B1-appen), vises i seksjonen **Event Requests** med dato, **Description** og **Requested by**. Klikk **Approve** for å publisere hendelsen: **Visibility** settes til **Public**, slik at den vises i gruppens kalender. Klikk **Reject** for å avslå den; hendelsen beholdes, men settes til **Private**, og medlemmet får beskjed, med begrunnelsen din hvis du oppgir en (se [Avslag med begrunnelse](#rejecting-with-a-reason)). Klikk **Edit** for å rette opp detaljene i forespørselen før du avgjør, eller **Delete** for å fjerne den helt (etter bekreftelse).

Når et medlem sender inn en forespørsel, får de som kan godkjenne den, et varsel i B1, for eksempel *Donald Clark requested an event: "Youth Retreat"*, som åpner denne siden. Det gjelder de som har tillatelsen **Edit Content** eller **Resolve Calendar Conflicts & Approvals** (eller dine Domain Admins, hvis ingen andre har disse), unntatt medlemmet som ba om forespørselen.

Medlemsforespørsler tilhører ingen gruppe, så redigeringsprogrammet viser **(no group)** under **Group**. Du kan lagre endringene uten å velge en gruppe, eller velge en hvis hendelsen hører til en tjeneste. Medlemmer kan også angi en valgfri **Location** for hendelser utenfor kirkebygget, som vises i redigeringsprogrammets felt **Location**.

:::tip
Sett opp en Approval Group på et rom i [Rom og ressurser](./rooms-resources.md) for å kreve godkjenning for det rommet. Grupper med tilgang kan da be om rommet når de oppretter hendelser, og disse forespørslene havner på denne siden.
:::

## Diskutere en forespørsel med den som ba om den {#discussing-a-request}

For å stille et spørsmål eller gå gjennom detaljer før du avgjør, klikk **Discuss** på en hendelsesforespørsel (under **Pending** eller **History**). Vinduet **Discuss request** viser tittelen på hendelsen og hvem som ba om den, og inneholder en meldingstråd mellom kalenderansvarlige og medlemmet. Skriv meldingen din og send den. Medlemmet ser tråden under **My Requests** i B1-appen og får et varsel når du svarer. Når en forespørsel har meldinger, viser lenken hvor mange, for eksempel **Discuss (3)**.

- Bare den som ba om forespørselen, og ansatte med tillatelsen **Edit Content** eller **Resolve Calendar Conflicts & Approvals**, kan lese eller skrive i tråden. Den er atskilt fra hendelsens interne notater, så medlemmet ser aldri disse.
- Når medlemmet svarer, får de ansatte som har skrevet i tråden, og den som godkjente eller avslo forespørselen, et varsel. Varselet åpner denne siden med tråden for den forespørselen allerede åpen.
- Å diskutere en forespørsel godkjenner eller avslår den ikke. Bruk **Approve** og **Reject** når du er klar.

## Skrive egne instruksjoner for forespørsler {#request-instructions}

Øverst på siden **Request an Event** i B1-appen står det «Staff will approve each room and item.» som standard. Du kan erstatte den linjen med egne retningslinjer for booking, meldingsfrister eller vilkår.

1. I [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) utvider du **Mobile** og klikker **Member portal** (siden **Portal settings**). Du trenger tillatelsen **Edit Church Settings**.
2. Under **Event request page** skriver du teksten din i **Event request instructions** (opptil 1 000 tegn). Linjeskift beholdes.
3. Klikk **Save** nederst på siden.

Medlemmene ser teksten din øverst på siden neste gang de åpner den. Tøm boksen og lagre for å gå tilbake til standardlinjen. Se [Be om hendelser og rom](../../b1-church/events/requesting-events.md) for hva medlemmene ser.

## Endre hvem en forespørsel gjelder {#changing-who-a-request-is-for}

Hvis du har registrert en forespørsel på vegne av et medlem, for eksempel når vedkommende ringte kontoret, står den under ditt navn. Klikk på bytteikonet ved siden av navnet under **Requested by** (i begge seksjonene, på **Pending** eller **History**), søk etter medlemmet og klikk **Move to this person**. Hele forespørselen flyttes: hendelsesforespørselen og alle rom- og ressursbookinger på den. Medlemmet får deretter varselet om godkjenning eller avslag, ser forespørselen under **My Requests** i B1-appen, og den vises i forespørselsdelen av personposten deres. Å flytte en forespørsel endrer ikke om den er godkjent.

## Historikk {#history}

Godkjente og avslåtte forespørsler blir værende på siden. Klikk **History** øverst i Approvals for å se dem; klikk **Pending** for å gå tilbake til de åpne forespørslene.

- **Room & Resource Requests** lister hver avgjorte booking med hendelsen, rommet eller ressursen, **Requested by**, et merke **Approved** eller **Rejected**, og **Decided**, som viser hvem som tok avgjørelsen og på hvilken dato. De sist avgjorte forespørslene vises først.
- **Event Requests** lister hver avgjort hendelse med beskrivelsen, **Requested by**, et merke **Approved** eller **Rejected**, og **Decided**, som viser hvem som tok avgjørelsen og på hvilken dato. Eldre hendelsesforespørsler, avgjort før B1 begynte å registrere dette, viser en strek i stedet.

Du kan endre mening fra Historikk: en godkjent forespørsel har en handling **Reject**, og en avslått forespørsel har en handling **Approve**. Hvis du avslår en hendelsesforespørsel du tidligere har godkjent, fjernes den fra den offentlige kalenderen igjen. Hendelsesforespørsler kan også redigeres eller slettes her.

Klikk på et navn under **Requested by** for å åpne personens post.

## Relaterte artikler {#related-articles}

- [Rom, ressurser og planlegging](./rooms-resources.md) — konfigurer rom og ressurser som kan bookes
- [Opprette kalendere](./creating-calendars.md) — administrer kalendere og hendelser
- [Be om hendelser og rom](../../b1-church/events/requesting-events.md) — hvordan medlemmer sender inn forespørsler

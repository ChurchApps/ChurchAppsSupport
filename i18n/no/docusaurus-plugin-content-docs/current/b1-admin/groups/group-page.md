---
title: "Gruppesiden"
description: "Finn frem på en gruppes side i B1 Admin: detaljer og statusflagg, handlingene Edit, Email, Text, Notify, Share og Duplicate, og seksjonene Members, Sessions, Calendar, Linked forms, Leader notes og Health."
---

# Gruppesiden

<div class="article-intro">

Hver gruppe i B1 Admin har sin egen side. Venstre side viser hva gruppen er og hva den har slått på; høyre side oppsummerer medlemmene, oppmøteøktene, kalenderen, tilknyttede skjemaer, lederens notater og helsen, hver med en lenke inn til hele visningen. Denne siden forklarer hva du finner hvor, hvilke knapper som vises for hvilke tillatelser, og hvordan tjenesteteam og konfidensielle grupper skiller seg fra andre.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger minst én gruppe. Se [Opprette grupper](./creating-groups.md).
- For å åpne hele listen over grupper trenger du **Edit Groups**, **View Group Members** eller **View People** (eller **View People Names Only** sammen med **View Attendance** eller **Edit Attendance**). Gruppeledere uten disse tillatelsene åpner gruppene sine fra **My Groups** på [Dashbordet](../dashboard.md#my-tasks-and-my-groups). Se [Roller og tillatelser](../people/roles-permissions.md).

</div>

## Åpne en gruppe

Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **People**, klikk på **Groups**, og klikk på navnet til gruppen. Grupper åpnes også fra **My Groups** på Dashbordet, fra seksjonen **Groups** på en persons profil, fra listen over **Rooms** på siden [Oppmøte](../attendance/index.md), og fra tabellen [Gruppenes helse](./groups-health.md). Hver gruppe har en nettadresse på formen **/groups/** etterfulgt av ID-en, slik at du kan lage et bokmerke til en gruppe.

## Gruppens detaljer

Venstre kolonne er gruppens identitet:

- Gruppens **bilde** (eller et generisk gruppeikon når ingen er satt), gruppens **navn** og **kategori**. Et tjenesteteam viser **Team** her i stedet for en kategori.
- **Meeting Time** med stor skrift og **Meeting Location** under den, når de er fylt ut.
- Gruppens **beskrivelse**, vist som ren tekst.
- En rad med statusbrikker, hver med en grønn hake når innstillingen er på og et grått kryss når den er av: **Track Attendance**, **Print Nametag**, **Parent Pickup**, **Discussions** og **Announcements**. Av-tilstander er fortsatt synlige, slik at du ser med en gang at en chatstrøm eller et innsjekkingsalternativ er slått av.
- Gruppens **labels**, etterfulgt av **service times** den er tildelt.

Alt dette kommer fra gruppens innstillinger. Se [Konfigurere gruppeinnstillinger](./creating-groups.md#configuring-group-settings) for hva hver av dem betyr og hvordan du endrer dem.

## Handlinger

Under detaljene finner du gruppens handlinger. B1 Admin viser bare dem tillatelsene dine gir deg tilgang til:

| Handling | Hva den gjør | Hvem som ser den |
|--------|--------------|-------------|
| **Edit** | Åpner skjemaet **Group Details**, der du også kan **Archive** eller **Delete** gruppen. Se [Konfigurere gruppeinnstillinger](./creating-groups.md#configuring-group-settings). | **Edit Groups** |
| **Email** | Sender e-post til alle medlemmer som har en e-postadresse. Se [Sende e-post til gruppemedlemmer](./group-members.md#emailing-group-members). | **Edit Group Members** |
| **Text** | Sender tekstmelding til alle medlemmer med mobilnummer som ikke har reservert seg. Se [Sende tekstmeldinger til gruppemedlemmer](./group-members.md#texting-group-members). | **Send Text Messages**, og bare når en [leverandør for tekstmeldinger](../settings/church-settings.md#texting) er koblet til |
| **Notify** | Sender et pushvarsel til medlemmer som bruker B1.church-appen. Se [Sende pushvarsler til gruppemedlemmer](./group-members.md#sending-push-notifications-to-group-members). | **Edit Group Members** |
| **Share** | Viser en lenke og QR-kode til gruppens side på B1.church-nettstedet ditt. Se [Dele en gruppelenke](./creating-groups.md#sharing-a-group-link). | Alle, for vanlige grupper som ikke er konfidensielle eller arkiverte |
| **Duplicate** | Kopierer gruppens innstillinger til en ny gruppe. Se [Duplisere en gruppe](./creating-groups.md#duplicating-a-group). | **Edit Groups** |

Mens du redigerer gruppen, er handlingsknappene skjult til du lagrer eller avbryter.

## Seksjoner

Høyre side av siden har én kort oppsummering per område. Hver oppsummering slutter med en lenke, for eksempel **All members**, som åpner hele visningen på samme sted; klikk på lenken **Back to** med gruppens navn øverst for å gå tilbake til oppsummeringene. (Adressefeltet endres når du flytter deg mellom visninger, så du kan lage et bokmerke eller dele en lenke rett til medlemslisten eller øktene til en gruppe.)

### Members

Viser opptil seks medlemsnavn som brikker, med **Leader** etter hvert lederes navn, deretter et antall medlemmer og ledere, og når folk venter på å bli med, hvor mange forespørsler som er ventende (for eksempel «2 pending»). Navnene er lenker til personposter hvis du kan se personer. Klikk på **All members** for å åpne medlemslisten, der du legger til og fjerner medlemmer, utpeker ledere, godkjenner forespørsler om å bli med, sender meldinger til medlemmer, skriver ut og eksporterer. Se [Gruppemedlemmer](./group-members.md) og [Forespørsler om å bli med i grupper](./group-join-requests.md).

Du trenger **View Group Members**, **View Attendance** eller **Edit Attendance** for å se navnene; ellers vises bare lenken **All members**.

### Sessions

For grupper som følger oppmøte, viser den datoen for siste økt («Latest Mar 3, 2026») og hvor mange økter gruppen har. Klikk på **All sessions** for å åpne øktlisten og registrere oppmøte. Se [Registrere oppmøte](../attendance/recording-attendance.md).

Hvis **Track Attendance** er av, står det i seksjonen «Turn on attendance tracking to record sessions and check-ins for this group.» Personer med **Edit Groups** kan klikke på **Enable Attendance** rett der for å slå det på uten å åpne gruppens innstillinger. Se [Slå på oppmøteregistrering fra gruppesiden](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Calendar

Viser tittelen og datoen for gruppens neste hendelse (merket **Next**), eller den siste (**Last**) når ingenting er planlagt. Klikk på **All events** for å se gruppens hendelser og legge til en hel sesong med møter samtidig. Se [Gruppekalender](./group-calendar.md).

### Linked forms

Vises bare når minst ett frittstående skjema er [koblet til gruppen](../forms/creating-forms.md#linking-a-form-to-a-group), og bare for gruppens ledere og for personer med **Form Admin**. Hvert skjema viser **Open** eller **Closed**. Skjemaadministratorer kan klikke på et skjema for å åpne det, eller **All forms** for å gå til siden Forms. Se [Koblede skjemaer](./group-members.md#linked-forms).

### Leader notes

Vises bare hvis du er leder for denne gruppen. Viser det nyeste notatet og hvor mange det finnes; klikk på **All notes** for å lese og skrive notater som bare gruppens ledere kan se. Se [Lederens notater](./group-members.md#leader-notes).

### Health

Viser «12 members · 3 joined · 1 left in 90 days». Klikk på **See health** for gruppens diagrammer for medlemskap, oppmøte, alder og kjønn. Se [Én gruppes helse](./groups-health.md#one-groups-health). Denne seksjonen krever **View Group Members**.

## Tjenesteteam og tjenesteområder

Tjenesteteam og tjenesteområder fra området [Tjeneste](../serving/index.md) lagres som grupper og åpnes på samme side, men hoppar over oppsummeringene:

- Et **team** åpner rett til medlemslisten, etterfulgt av et kort **Block-out dates** der ansatte med **Edit Plans** registrerer datoene frivillige ikke kan tjene. Se [Datoer for blokkering](../serving/plans.md#block-out-dates). Identitetskolonnen viser **Team** i stedet for en kategori, og bare **Meeting Location** (ingen møtetid, beskrivelse eller statusbrikker). Når du redigerer et team, tilbys bare **Group Name** og **Meeting Location**.
- Et **tjenesteområde** (ministry) åpner rett til medlemslisten.

Team og tjenesteområder har ingen seksjoner for Sessions, Calendar eller Health, og de vises ikke på hovedsiden for grupper; administrer dem fra **Tjeneste**.

## Konfidensielle grupper

En gruppe merket **Confidential group** tas ut av listen over grupper, og siden sender ikke-medlemmer videre til Dashbordet, med mindre de har **View Group Members**, **Edit Groups** eller **View People**. Medlemmer av gruppen kan alltid åpne den. Se [Konfigurere gruppeinnstillinger](./creating-groups.md#configuring-group-settings).

## Hvem kan gjøre hva {#who-can-do-what}

| For å gjøre dette | Du trenger |
|------------|----------|
| Åpne listen over grupper og gruppesidene | **Edit Groups**, **View Group Members** eller **View People**; eller **View People Names Only** sammen med **View Attendance** eller **Edit Attendance**; eller være medlem (for dine egne grupper) |
| Legge til, redigere, duplisere, arkivere, gjenopprette eller slette en gruppe, vise arkiverte grupper, eksportere listen over grupper, slå på **Enable Attendance** | **Edit Groups** |
| Se medlemsnavn, gruppens helse, antallet ventende forespørsler på en gruppe, og skrive ut medlemslister | **View Group Members** (medlemsnavn vises også for personer som kan registrere oppmøte; ledere kan skrive ut medlemslisten for sin egen gruppe) |
| Legge til og fjerne medlemmer, gjøre til eller fjerne ledere, godkjenne eller avslå forespørsler om å bli med, sende e-post eller varsle gruppen, sende en melding i appen til medlemmer, se knappen **pending requests** på siden Groups | **Edit Group Members** |
| Sende tekstmelding til gruppen | **Send Text Messages** pluss en koblet leverandør for tekstmeldinger |
| Åpne et medlems profil fra gruppen | **View People** |
| Legge til økter og lagre oppmøte | **Edit Attendance** |
| Se hvem som deltok på hver økt, og oppmøtetallene | **View Attendance**, eller å lede gruppen |
| Legge til hendelser for gruppen i B1 Admin | **Edit Content**, eller å lede gruppen |
| Slette en gruppehendelse i B1 Admin | **Edit Content** |
| Lese og skrive lederens notater, se koblede skjemaer | Å lede gruppen (koblede skjemaer vises også for **Form Admin**) |

Tillatelsesnavnene er slik de vises i panelet **Edit Permissions**. Se [Konfigurere tillatelser](../settings/roles-permissions.md#configuring-permissions).

## Relaterte artikler

- [Opprette grupper](./creating-groups.md) -- sett opp en gruppe og dens innstillinger
- [Gruppemedlemmer](./group-members.md) -- legg til medlemmer og ledere, og kommuniser med gruppen
- [Gruppekalender](./group-calendar.md) -- planlegg gruppens møter
- [Registrere oppmøte](../attendance/recording-attendance.md) -- økter og oppmøte fra gruppesiden
- [Gruppenes helse](./groups-health.md) -- utvikling i medlemskap og oppmøte

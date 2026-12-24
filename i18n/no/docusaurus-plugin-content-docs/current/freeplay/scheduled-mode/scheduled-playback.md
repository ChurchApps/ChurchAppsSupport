---
title: "Planlagt avspilling på TV-en"
description: "En sammenkoblet FreePlay-TV laster ned uken som kommer og spiller etter klokken, også uten nett. Dekker infopanelet, fjernkontrollknappene og festing av en spilleliste."
---

# Planlagt avspilling på TV-en

<div class="article-intro">

Når en TV er koblet til en kalender, kjører FreePlay den for deg. Den laster ned uken som kommer, bytter innhold til planlagte tidspunkter, og fortsetter å spille fra sin egen lagring hvis internett faller ut. En lærer eller frivillig kan fortsatt pause, hoppe fremover og bakover og navigere med TV-fjernkontrollen.

</div>

## Opplæringsvideo

<YouTube id="HZNTH9RD40I" title="Scheduled Playback on the TV" />

<div class="prereqs">
<h4>Før du begynner</h4>

- [Koble TV-en til en kalender](./pairing-a-screen.md)
- [Legg noe i kalenderen](./scheduling-the-calendar.md), eller angi en standardløkke for skjermens kalender

</div>

## Hva TV-en gjør av seg selv

- **Åpner direkte på programmet** - Når en sammenkoblet TV starter FreePlay, går den rett til den planlagte avspillingen
- **Laster ned på forhånd** - FreePlay laster ned alle filer som er planlagt for de neste 7 dagene, pluss standardløkken, og spiller fra disse nedlastingene. Standardløkken og de neste tre dagene kommer først
- **Spiller etter klokken** - Ved hvert planlagt starttidspunkt bytter skjermen til dette innholdet. Når ingenting er planlagt, spiller den kalenderens standardløkke
- **Sjekker etter endringer** - FreePlay sjekker FreePlay Admin for endringer i kalender, spilleliste og plan omtrent hvert 5. minutt. Innhold i tilkoblede tredjepartsleverandører oppdateres ved oppstart av appen, ved vekking, hvert 15. minutt mens en planlagt leverandørmappe (for eksempel en Dropbox-skiltmappe) aktivt spilles, hver 4. time når den er inaktiv eller spiller spillelister/planer, eller på forespørsel via **Sync now** i FreePlay Admin. Den laster ned det som er nytt, og sletter filer som ikke lenger er i kalenderen
- **Fortsetter når en leverandør er nede** - Hvis en innholdsleverandør ikke kan nås, fortsetter TV-en å spille filene den allerede har for den hendelsen. Når en fil erstattes hos Lessons.church eller ChurchApps, spilles den gamle kopien til den nye er lastet ned
- **Hopper over det som ikke er der ennå** - Et element hvis fil ikke er ferdig nedlastet, hoppes over til den kommer
- **Fikser ødelagte filer** - Hvis en nedlastet fil ikke kan spilles av, tas den ut av rotasjonen og lastes ned på nytt
- **Rapporterer tilbake** - Etter hver sjekk forteller TV-en FreePlay Admin hva den spiller, hvor mye som er lastet ned, og hvor mye lagringsplass som er ledig. Dette er det siden **Screens** viser

En TV slutter å laste ned når det er mindre enn omtrent 300 MB ledig lagring. Se [Nedlastinger og lagring](../getting-started/downloads-and-storage.md).

Før de første filene kommer, viser skjermen **Loading schedule...** eller **Downloading X of Y files**. Hvis ingenting er planlagt og kalenderen ikke har noen standardløkke, vises **Nothing is scheduled right now. Add an event or a default loop to this calendar at freeplay.church.**

## Infopanelet

Trykk på **Back** på fjernkontrollen for å åpne infopanelet. Det lukkes av seg selv etter omtrent 8 sekunder, eller trykk **Back** igjen for å lukke det tidligere. Panelet viser:

- **Øverst til høyre** - **Ready through** etterfulgt av en dato når alt til og med den datoen er lastet ned, eller **Downloading** mens filer fortsatt kommer inn. Under det vises **N of M files downloaded** og en fremdriftslinje
- **Nederst til venstre** - Navnet på det som spilles (eller **Default loop**), **item X of Y**, og **next:** tittelen og tidspunktet for det som kommer
- **Last checked** - En linje som **Schedule checked 3 min ago**, som viser når FreePlay sist sjekket etter endringer i programmet

Panelet har også tre knapper:

- **Keep Playing This** - Behold det nåværende innholdet i en løkke og ignorer kalenderen. Velg **Resume Schedule** for å gå tilbake til programmet. En TV som holder på ett element, slutter også å sjekke klokken, så gjenoppta programmet når du er ferdig
- **Browse Content** - Forlat den planlagte avspilleren og åpne biblioteket til den første tilkoblede leverandøren, eller skjermen **Providers** hvis ingen er tilkoblet
- **Settings** - Åpne FreePlay-innstillingene, der du kan [koble fra eller koble til en annen kalender](./pairing-a-screen.md#changing-or-unpairing-from-the-tv)

Avspillingen fortsetter bak panelet.

:::tip
For å gå tilbake til programmet etter å ha bladd, trykker du på **Back** på fjernkontrollen fra skjermen **Providers**, eller åpner **Settings**, velger **Pair to a calendar** og velger **Back to schedule**. En sammenkoblet TV går også tilbake til den planlagte avspilleren når FreePlay kommer tilbake i forgrunnen, og den åpner alltid på den planlagte avspilleren.
:::

## Fjernkontrollen

| Fjernkontrollknapp | Handling |
|---|---|
| **Select** (center/OK) | Pause eller fortsett, samme som **Play/Pause** |
| **Play/Pause** (eller **Pause** / **Play**) | Pause eller fortsett (fungerer med både kombinerte og separate Play/Pause-knapper på Google TV og HDMI-CEC-fjernkontroller). Et play-ikon vises mens den er pauset |
| **Høyrepil** | Neste lysbilde eller video |
| **Venstrepil** | Forrige lysbilde eller video |
| **Opp-pil** | Åpne lysbildeoversikten for å hoppe til et hvilket som helst lysbilde |
| **Fast Forward** | Hopp 10 sekunder frem i en video |
| **Rewind** | Hopp 10 sekunder tilbake i en video |
| **Back** | Lukk lysbildeoversikten eller infopanelet, eller åpne infopanelet |

Neste og forrige holder seg innenfor innholdet som spilles nå. De går bare rundt fra siste til første element når programmet er satt til å gjenta. Fast Forward og Rewind fungerer bare under en video. De gjør ingenting på et lysbilde.

### Hoppe til et lysbilde

Trykk på **Up** for å åpne lysbildeoversikten. Den viser hvert element i den gjeldende spillelisten eller leksjonen, med det som vises på skjermen merket **NOW PLAYING**. Gå til det du vil ha og trykk på **Select** for å hoppe rett dit, eller trykk på **Back** for å lukke den. Elementer hvis filer ikke er lastet ned, kan ikke hoppes til. Elementet på skjermen starter på nytt fra begynnelsen når oversikten lukkes.

Hvis **Show Slide Titles** er slått på i **Settings**, vises en kort tittelmelding øverst til venstre hver gang et nytt lysbilde eller en ny video lastes. Første gang du åpner den planlagte avspilleren, vises også et kort tips for fjernkontrollen **Scheduled Playback** nederst på skjermen en kort stund.

## Leksjoner med lærerstyrt tempo

Når et program er satt til **Teacher paced**, går bildelysbilder ikke videre av seg selv. Læreren går videre med **Høyrepil**. En video spilles til slutten og går deretter videre til neste element.

En leksjon med lærerstyrt tempo blir stående på skjermen etter planlagt sluttid, til den siste videoen er ferdig -- eller, hvis det siste elementet er et bildelysbilde, til læreren trykker **Høyrepil** for å fullføre det. Da går skjermen videre til det som er planlagt neste. Dette hindrer at en time som går over tiden blir kuttet midt i leksjonen.

## Presentere fra en nettleser {#presenting-from-a-browser}

Du kan også spille en skjerms kalender i en nettleser. I FreePlay Admin åpner du skjermen fra siden **Screens** og klikker på **Present in browser**, eller klikker på **Present** på skjermens rad. Nettleseren følger skjermens kalender på samme måte som TV-en: den bytter innhold til planlagte tidspunkter, går i løkke eller spiller én gang etter som programmet sier, og faller tilbake til kalenderens standardløkke. Leksjoner med lærerstyrt tempo venter på **→**-tasten (eller Neste-knappen), og linjen viser **Paused on last slide** når den siste er nådd.

Flytt musen for å vise kontrollinjen. Den leser **Following Lobby left's calendar · next:** med navnet og tidspunktet for neste program, og angir elementet på skjermen som **2 of 8 — title**. Den har klikkbare knapper for Previous, Play/Pause, Next, Fullscreen og Exit, og skjules igjen etter noen få sekunder. Du kan også bruke **Space** for å pause, **←** / **→** for å hoppe, **F** for fullskjerm og **Esc** for å avslutte. Ved streaming over internett laster nettleseren ikke ned på forhånd slik TV-en gjør, så den trenger en tilkobling hele tiden. Hvis den ikke kan laste en hendelse, sier den **Can't connect to load this event. Trying again…** og prøver igjen hvert 30. sekund. Datamaskinen holdes våken mens du presenterer. FreeShow-innhold spilles bare på en TV.

## Relaterte artikler

- **[Planlegge kalenderen](./scheduling-the-calendar.md)** - Angi hva som spilles, og hva som skjer når det er ferdig tidlig
- **[Administrere skjermer](./managing-screens.md)** - Sjekk nedlastingene til hver skjerm fra FreePlay Admin
- **[Nedlastinger og lagring](../getting-started/downloads-and-storage.md)** - Hvordan FreePlay frigjør plass når en TV er full
- **[Spille av innhold](../content-providers/playing-content.md)** - Kontroller for avspilleren når du spiller av innhold selv

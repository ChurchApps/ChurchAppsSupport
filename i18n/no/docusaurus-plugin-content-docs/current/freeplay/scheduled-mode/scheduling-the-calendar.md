---
title: "Planlegge kalenderen"
description: "Legg til kalendere i FreePlay Admin, koble skjermer til dem, og planlegg ukentlige eller engangshendelser som spiller spillelister, tjenesteplaner eller leverandørmapper, med en standardløkke mellom hendelsene."
---

# Planlegge kalenderen

<div class="article-intro">

Siden **Calendars** i FreePlay Admin styrer hva skjermene dine spiller og når. Hver kalender er en ukentlig plan, vanligvis for ett sted som Lobby eller Kids Wing, og alle skjermer koblet til den spiller det som ligger i den. Legg til en hendelse for en spilleliste, en tjenesteplan eller en leverandørmappe, og still den inn til å gjentas ukentlig eller spilles én gang. Mellom hendelsene spilles kalenderens standardløkke.

</div>

## Opplæringsvideo

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Logg inn på FreePlay Admin på [admin.freeplay.church](https://admin.freeplay.church)
- [Bygg en spilleliste](./building-playlists.md), eller ha en plantype satt opp i B1 Admin

</div>

## Legge til en kalender

1. Gå til **Calendars**.
2. Hvis du ikke har en kalender ennå, klikker du på **Add calendar**. Ellers klikker du på fanen **Add calendar** på slutten av kalenderfanene.
3. Skriv inn et **Name**, vanligvis et sted, for eksempel "Lobby" eller "Kids Wing".
4. Velg en **Default loop**-spilleliste, eller la den stå på **None — screens go dark**. Standardløkken spilles når ingenting er planlagt.
5. Klikk **Add calendar**.

Du kan også legge til en kalender mens du kobler til eller redigerer en skjerm, ved å velge **＋ New calendar…** i feltet **Calendar**, eller ved å velge **Add calendar** fra kommandopaletten (**Ctrl+K** eller **⌘K**).

:::info
Kalendere ble tidligere kalt **screen groups**, og de ble administrert fra en visning **Groups** på siden **Screens**. Hver gruppe er nå en kalender på siden **Calendars**, med de samme skjermene, planen og standardløkken. Gamle lenker til kalenderen eller gruppevisningen åpner siden **Calendars**.
:::

## Lese en kalender

1. Gå til **Calendars**.
2. Velg en kalender fra fanene øverst.
3. Under fanene viser et sammendrag:
   - **Screens on this calendar** - Hver skjerm koblet til den. Klikk på en for å åpne den. Hvis det ikke finnes noen, klikker du på **Pair a screen** for å åpne koblingsskjemaet med denne kalenderen allerede valgt
   - **Between events** - **Plays** etterfulgt av navnet på standardløkken, eller **Screens go dark**. Klikk **Change** eller **Set a default loop** for å velge en
   - **Sync screens** - Vises når det finnes skjermer på kalenderen. Se [How Screens Pick Up Changes](#how-screens-pick-up-changes)
   - **Settings** - Gi kalenderen nytt navn, endre standardløkken eller slette den
4. Ukevisningen går fra mandag til søndag i rader på en halv time, fra kl. 06.00 til kl. 22.00. Hvis en hendelse starter tidligere eller slutter senere, vokser rutenettet for å vise den. En rød linje markerer gjeldende tidspunkt, og dagens kolonne er uthevet.
5. Bruk pilene for å gå til forrige eller neste uke, eller klikk **Today** for å komme tilbake til denne uken.

Undertittelen på siden viser tidssonen som brukes for kalenderen. Hendelser følger menighetens tidssone, som du angir i B1 Admin under [Church Information](../../b1-admin/settings/church-settings.md#time-zone). Hvis menigheten din ikke har en tidssone satt, bruker FreePlay tidssonen til campusen din. Kalenderen og TV-ene dine bruker samme tidssone, så en blokk satt kl. 09.00 på kalenderen spilles kl. 09.00 på skjermen, selv om datamaskinen din er satt til en annen tidssone.

Hendelser er fargekodet etter type. En forklaring viser fargene:

- **Default loop** - Skravert bakgrunn, vist bak alt når kalenderen har en standardløkke
- **Playlist** (spilleliste)
- **Service plan** (tjenesteplan)
- **Provider folder** (leverandørmappe)

Hver blokk viser navnet sitt, og høyere blokker viser også tidspunktene, om den gjentas (**weekly** eller **once**), og hva som skjer når den er ferdig tidlig. Leverandørmapper viser mappens navn.

## Legge til en hendelse

Det finnes tre måter å starte en ny hendelse på:

- Klikk på et tomt sted i kalenderen. Skjemaet åpnes med den dagen og halvtimen som **Start**, og **End** én time senere.
- Klikk på **Add event** i toppteksten. Skjemaet åpnes for i dag, fra kl. 09.00 til kl. 10.00.
- Velg **Add calendar event** fra kommandopaletten (**Ctrl+K** eller **⌘K**).

Tittelen på skjemaet nevner kalenderen, for eksempel **Add event · Lobby**. Den starter med den første spillelisten valgt, ukedagen for dagen du klikket på slått på, og **Loop until the end time**.

Fyll deretter ut skjemaet:

1. **Play** - Velg hva som spilles:
   - **Playlists** - Hvilken som helst spilleliste du har bygget
   - **Service plans** - En plantype fra B1 Admin, merket **(current plan)**. Skjermen spiller ukens plan for plantypen, inkludert GO! Curriculum-leksjoner (også tilpassede), som bruker Go-innloggingen koblet til plantypens tjeneste
   - **Provider folder…** - Åpner **Choose a provider folder**. Bla til en mappe og klikk **Use this folder**. For å velge en annen mappe senere, klikk **Change**
2. **Repeats every week on** - Velg ukedagene denne hendelsen spilles på. For en enkelt dato i stedet, slå på **One time only** (overskriften endres til **Happens once**) og velg **Date**.
3. **Start** og **End** - Tidspunktene hendelsen starter og stopper, i trinn på 5 minutter. Hvis sluttidspunktet er tidligere enn starttidspunktet, kjører hendelsen over midnatt til neste dag, og skjemaet viser **Runs past midnight into the next day.**
4. **How it plays** - Hvordan lysbildene går videre, og hva som skal skje når innholdet er ferdig:
   - **Loop until the end time** - Starter på nytt fra begynnelsen. Passer godt for skiltløkker, kunngjøringer og nedtellinger
   - **Teacher paced** - Lysbildene venter på lærerens fjernkontroll. Leksjonen forblir oppe etter sluttidspunktet til siste lysbilde er ferdig
   - **Play once, then go back to the default loop**
5. For hendelser som gjentas, sett **Starts** til første dato. Under **Ends** velger du **Never**, eller velger **On date** og skriver inn en **End date**.
6. Klikk **Save**.

:::info
**Teacher paced** erstattet det eldre alternativet "hold the last slide". Hendelser som ble lagret med det alternativet, spilles nå som teacher paced.
:::

Hvis noe mangler, forteller skjemaet deg hva du må rette, for eksempel **Pick at least one day, or turn on One time only.** eller **End time can't be the same as start time.**

## Redigere eller slette en hendelse

1. Klikk på hendelsens blokk i kalenderen. Skjemaet **Edit event** åpnes.
2. Endre et felt og klikk **Save**, eller klikk **Delete** for å fjerne hendelsen.
3. For en hendelse som gjentas, spør FreePlay Admin om du vil slette den, eller endre hva som spilles, tidspunktene, eller hvordan den spilles, for **This week only** eller **Every week**. Endringer av dagene eller datoene gjelder alltid hele hendelsen.

## Overlappende hendelser

Hvis to hendelser overlapper, viser skjemaet en advarsel: **Overlaps another event. The one that starts later wins.** Mens den senere hendelsen kjører, spiller skjermene den. Når den er ferdig, går de tilbake til den tidligere hendelsen hvis den fortsatt kjører.

## Gi nytt navn til eller slette en kalender

1. Velg kalenderens fane og klikk **Settings**. Dialogen **Calendar settings** åpnes.
2. Endre **Name** eller **Default loop** og klikk **Save**.
3. For å fjerne kalenderen, klikk **Delete** og bekreft.

:::warning
Å slette en kalender sletter også hendelsene. Skjermer koblet til den blir mørke til du flytter dem til en annen kalender. Bekreftelsen forteller deg hvor mange skjermer som følger den.
:::

For å flytte en skjerm til en annen kalender, rediger skjermen. Se [Editing a Screen](./managing-screens.md#editing-a-screen).

## Hvordan skjermer henter endringer {#how-screens-pick-up-changes}

Koblede skjermer laster ned alt som er planlagt for de neste 7 dagene. De sjekker FreePlay Admin for endringer i kalender, spilleliste og plan omtrent hvert 5. minutt. Innhold i tilkoblede tredjepartsleverandører oppdateres hver gang FreePlay starter eller våkner, hvert 15. minutt mens en planlagt leverandørmappe spilles (for eksempel en Dropbox- eller Google Drive-mappe med skilting), og hvert 4. time når den er inaktiv eller spiller spillelister eller planer.

For å hente nytt leverandørinnhold raskere, klikk **Sync screens** på kalenderen. Hver skjerm på den sjekker for nytt innhold innen 5 minutter. For å synkronisere én enkelt skjerm, klikk **Sync now** på siden dens. Du trenger ikke røre TV-en etter at du har redigert kalenderen. For å se når en skjerm har alt den trenger, sjekk **Ready through** på [Screens-siden](./managing-screens.md).

## Relaterte artikler

- **[Building Playlists](./building-playlists.md)** - Lag spillelistene du planlegger
- **[Pairing a Screen](./pairing-a-screen.md)** - Koble en TV til en kalender
- **[Scheduled Playback on the TV](./scheduled-playback.md)** - Hvordan leksjoner med teacher paced og fjernkontrollen fungerer på TV-en
- **[Managing Screens](./managing-screens.md)** - Flytt en skjerm til en annen kalender og sjekk nedlastingene
- **[Keeping Only Part of Every Lesson](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Kutt hver planlagt leksjon i en plantype ned til de delene rommet ditt spiller

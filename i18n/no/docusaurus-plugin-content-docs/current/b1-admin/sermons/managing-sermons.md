---
title: "Administrere preken"
description: "Administrer prekebiblioteket ditt i B1 Admin: legg til preker fra YouTube, Vimeo eller Facebook, hent detaljene deres, planlegg publiseringsdatoer, legg ved podcast-lyd, og flytt eller slett preker i bulk."
---

# Administrere preken

<div class="article-intro">

Preke-siden viser hele preke-biblioteket ditt. Herfra kan du legge til nye preker, redigere eksisterende oppføringer, organisere innholdet etter spilleliste, og kopiere adressen til podcast-feeden din. Hver preken kan lenke til video som er lagret på YouTube, Vimeo eller Facebook (eller en egendefinert innbyggingsadresse), og ha en lydfil for podcasten din.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Rediger gudstjenester** i delen **Innhold** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Opprett minst én [spilleliste](./playlists.md) for å organisere prekene dine i
- Ha video-ID-ene eller nettadressene klare fra YouTube, Vimeo eller Facebook

</div>

## Se preke-biblioteket ditt

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Preker** og klikker **Preker**. Siden er også tilgjengelig på **/sermons**.
2. Preke-siden viser prekeoppføringene dine i en tabell med hver preken sin **Spilleliste** (eller **Ingen spilleliste**), tittel (**Preken**) og **Publiseringsdato**, nyeste først, med en teller som "11 av 11 preker". Skriv i boksen **Søk i preker etter tittel eller spilleliste...** for å filtrere listen; telleren oppdateres til å vise hvor mange som samsvarer, og "Fant ingen preker" vises når ingen gjør det. Spillelistene dine vises i et panel **Spillelister** ved siden av tabellen (over den på en telefon), med panelet **Podcast-feed** under det. Klikk på navnet til en spilleliste for å vise bare prekene i den: spillelisten blir uthevet, en brikke med navnet dukker opp ved siden av telleren, og søkeboksen søker da i den spillelisten. Klikk spillelisten igjen, eller **×** på brikken, for å vise alle prekene. Når du endrer filteret, fjernes eventuelle preker du hadde merket av.
3. Hold musepekeren over en preke-rad og klikk **Rediger** for å se eller redigere detaljene.

Når biblioteket ditt er tomt, viser tabellen "Ingen preker ennå" med en knapp **Legg til første preken**, som åpner samme skjema som **Legg til preken**.

## Legge til en preken

1. Klikk knappen **Legg til preken** øverst til høyre og velg **Legg til preken** i rullegardinlisten. Skjemaet **Rediger preken** åpnes over listen, med tittelen **Ny preken**, **YouTube** som leverandør, og en varighet på 90 minutter fylt inn for deg.
2. Velg en **Spilleliste** å tilordne preken til (eller la den stå på **Ingen**).
3. Velg **Videoleverandør** -- **YouTube**, **Vimeo**, **Facebook** eller **Egendefinert innbygging-URL**. Vi anbefaler YouTube, da det fungerer best med B1-systemet.
4. Skriv inn videoens **YouTube-ID**, **Vimeo-ID**, **Preke-ID** (Facebook) eller **Preke-innbyggingsadresse**. For YouTube, Vimeo og Facebook kan du lime inn hele videolenken, og B1 beholder bare ID-en:
   - YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, mobile `m.youtube.com`-lenker og YouTube Studio-lenker `studio.youtube.com/video/.../edit` fungerer alle, også delingslenker med ekstra tekst som `?si=...` på slutten. ID-en er strengen etter `v=` (eller etter `/live/` eller `/shorts/`).
   - Vimeo: `vimeo.com/123456789` eller `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **Egendefinert innbygging-URL** tar hele adressen til en innbyggbar spiller og bruker den som den er.
5. For YouTube og Vimeo klikker du **Hent** ved siden av ID-boksen for å importere detaljene om preken automatisk: tittelen, beskrivelsen, publiseringsdatoen, varigheten og miniatyrbildet. Hvis detaljene ikke kan lastes, vises "Kunne ikke hente detaljene for den videoen. Sjekk ID-en, eller fyll dem inn selv." Facebook og egendefinerte adresser har ingen Hent-knapp; fyll inn detaljene selv.
6. Gjør de endringene du ønsker (se [Detaljer om preken](#sermon-details)) og klikk **Lagre**. Skjemaet lukkes, og preken vises i listen.

:::tip
Du kan også legge til en permanent direktesending-adresse ved å velge **Legg til permanent direktesendings-URL** i rullegardinlisten **Legg til preken**. Dette oppretter en varig forbindelse til direktesendingen på YouTube-kanalen din ved hjelp av kanal-ID-en din. Se [Sette opp YouTube-direktesending](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Redigere en preken

1. Klikk **Rediger** på en preke-rad i biblioteket ditt for å åpne detaljene over listen. Permanente direktesendings-URL-er åpner i stedet et skjema **Rediger permanent direktesendings-URL**, som ikke har spilleliste eller publiseringsdato.
2. Oppdater tittel, dato, beskrivelse, miniatyrbilde, varighet, medielenker eller lydfil etter behov.
3. Klikk **Lagre** for å bruke endringene, eller **Avbryt** for å lukke skjemaet.

For å fjerne en preken, åpne den, klikk **Slett**, og bekreft "Er du sikker på at du vil slette denne preken?".

### Legge en preken til i en annen spilleliste

For å vise den samme preken i en andre spilleliste (for eksempel en preke som hører til både en serie og en samling "Best of"), åpne preken, klikk **Legg til i en annen spilleliste**, velg spillelisten i rullegardinlisten som vises (preken sin nåværende spilleliste tilbys ikke), og klikk **Legg til**. Dette lagrer en kopi av preken i den spillelisten, slik at senere endringer i én kopi ikke endrer den andre.

## Slette flere preker samtidig {#deleting-several-sermons-at-once}

For å rydde opp i biblioteket ditt i ett drag -- for eksempel etter en bulkimport som hentet inn videoer du ikke vil ha -- velg prekene og slett dem sammen:

1. Kryss av i boksen i starten av hver preke-rad du vil fjerne. For å velge alle prekene i listen, kryss av i boksen i overskriftsraden. Hvis du skrev i søkeboksen først, velges bare prekene søket viser.
2. Klikk **Slett valgte** over tabellen. Knappen viser hvor mange preker som er valgt, for eksempel **Slett valgte (3)**.
3. I vinduet **Slett valgte preker** kontrollerer du antallet og klikker **Slett** for å bekrefte, eller **Avbryt** for å beholde dem.

Et utvalg kan blande preker fra ulike spillelister og preker med **Ingen spilleliste**. Å endre søketeksten fjerner utvalget. Mens du har en preken eller spilleliste åpen for redigering, er avmerkingsboksene slått av.

Hvis noen preker ikke kan slettes, vises "Noen preker kunne ikke slettes. Prøv igjen." og de prekene forblir valgt, slik at du kan klikke **Slett valgte** igjen for å prøve på nytt.

:::warning
Sletting av preker kan ikke angres. Permanente direktesendings-URL-er har ingen avmerkingsboks og kan ikke slettes i bulk; åpne en med **Rediger** for å fjerne den.
:::

## Flytte flere preker til en spilleliste {#moving-several-sermons-to-a-playlist}

For å organisere biblioteket ditt på nytt i ett drag -- for eksempel etter en bulkimport eller når du deler en lang serie i to -- velg prekene og flytt dem sammen:

1. Kryss av i boksen i starten av hver preke-rad du vil flytte, eller kryss av i boksen i overskriftsraden for å velge alle prekene i listen. For å arbeide med én spillelistes preker, skriv spillelistens navn i søkeboksen først; listen viser da bare den spillelistens preker.
2. Klikk **Flytt til spilleliste** over tabellen. Knappen viser hvor mange preker som er valgt, for eksempel **Flytt til spilleliste (3)**.
3. Velg en spilleliste fra menyen. For å ta prekene ut av spillelisten, velg **Ingen spilleliste**.

En melding som "Flyttet 3 preker til Påskegudstjenester" bekrefter flyttingen, kolonnen **Spilleliste** oppdateres, og utvalget nullstilles. Hvis flyttingen mislykkes, vises "Noen preker kunne ikke flyttes. Prøv igjen." og prekene forblir valgt, slik at du kan prøve igjen. Permanente direktesendings-URL-er har ingen avmerkingsboks og kan ikke flyttes på denne måten.

## Detaljer om preken {#sermon-details}

Hver prekeoppføring kan inneholde:

- **Spilleliste** -- Serien preken hører til, eller **Ingen**. En preken beholder plassen sin i biblioteket hvis du senere sletter spillelisten; den viser da **Ingen spilleliste**.
- **Videoleverandør** og video-ID -- Hvor preke-videoen er lagret: YouTube, Vimeo, Facebook eller en egendefinert innbygging-URL.
- **Publiseringsdato** -- Styrer når preken er synlig. En preken hvis publiseringsdato er i dag eller tidligere (eller som ikke har noen dato) vises på nettstedet ditt, i medlemsappen og i podcast-feeden med en gang; en preken med en fremtidig publiseringsdato er skjult overalt unntatt i B1 Admin til den datoen kommer, og det er slik du planlegger en preken på forhånd. Preker uten dato viser **Ikke planlagt** i listen og sorteres nederst.
- **Total varighet for preken** -- Lengden på preken, angitt som **Minutter** og **Sekunder**. **Hent** fyller det inn for YouTube- og Vimeo-videoer; preker som er hentet inn med en bulkimport fra YouTube, har ingen varighet før du setter en. Medlemsappen viser varigheten ved siden av preken, og podcast-apper bruker den som episodelengde.
- **Miniatyrbilde** -- Et forhåndsvisningsbilde som vises i preke-biblioteket ditt, på nettstedet ditt og i appen. Klikk på bildet for å beskjære eller erstatte det; redigeringsverktøyet beholder et 16:9-format og lagrer et bilde på 640x360. En preken uten miniatyrbilde bruker miniatyrbildet til spillelisten sin i stedet.
- **Tittel** -- Navnet på preken slik besøkende ser det.
- **Beskrivelse** -- Et sammendrag av innholdet i preken.
- **Audio File URL (for podcast)** -- En direkte lenke til **én** MP3- eller M4A-fil for denne preken. Dette er ikke stedet for adressen til en podcast-feed; en feed som limes inn her, spilles ikke av. For å hente inn en hel podcast, bruk [Bulkimport](./bulk-import.md#importing-podcast-episodes). Enten lim inn en URL, eller last opp en MP3- eller M4A-fil (opptil 25 MB). På en ny preken velger du filen og klikker **Lagre**: B1 lagrer preken først, laster deretter opp filen til den og fyller inn boksen. På en preken som allerede er lagret, velger du filen, klikker **Last opp lyd** for å fylle inn boksen, og klikker deretter **Lagre**. Preker med dette feltet (eller en direkte videofillenke) satt er med i [podcast-feeden din](./podcast-feed.md), og medlemmene ser **Lytt** og **Last ned lyd** på dem i appen.

## Lenke til den nyeste preken {#linking-to-the-latest-sermon}

Menighetens nettside har en lenke som alltid åpner den nyeste preken din: `/sermons/latest` (for eksempel `https://yourchurch.b1.church/sermons/latest`). Den går til den offentlige preken med den nyeste **Publiseringsdatoen**, slik at du kan legge den i en navigasjonsmeny, et nyhetsbrev eller en e-postsignatur én gang og aldri oppdatere den. Hvis det ikke finnes noen preker, åpnes preke-siden. Se [Preker](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) for hva besøkende ser.

## Din podcast-feed {#your-podcast-feed}

Når minst én preken har en lyd- eller videofil knyttet til seg, genererer B1 Admin automatisk en podcast-RSS-feed for menigheten din -- det er ingenting du må slå på. Du finner den i panelet **Podcast-feed** ved siden av preke-listen (under panelet **Spillelister**): klikk kopi-ikonet for å kopiere feed-URL-en, og send deretter den URL-en til Apple Podcasts, Spotify eller en annen podcast-katalog. For hva feeden inneholder, hvor tittelen og grafikken kommer fra, og hvordan du sender den inn, se [Podcast-feed](./podcast-feed.md).

:::info
Preker som bare lenker til en innebygd spiller (som en YouTube- eller Vimeo-video-ID), vises ikke i podcast-feeden -- podcast-apper trenger en direkte nedlastbar mediefil. Legg til en **Lydfil-URL** for å ta med en preken.
:::

## Planlegge en preken for direktesending

Etter at du har lagt til en preken, kan du få den til å spilles av på direktesendingssiden din til et gudstjenestetidspunkt:

1. I Hurtigmenyen velger du **Preker > Tider for direktesending**.
2. Legg til eller rediger en gudstjeneste, og velg preken din fra rullegardinlisten **Preken** under **Videoinnstillinger**. La den stå på **Siste preken** for alltid å spille den preken med den nyeste **Publiseringsdatoen**.
3. Preken spilles av på det planlagte gudstjenestetidspunktet (eller tidligere, hvis **Start video tidlig** er satt). Se [Direktesending](./live-streaming.md).

:::info
For å importere flere preker samtidig i stedet for én om gangen, bruk [Bulkimport](./bulk-import.md)-verktøyet til å hente videoer direkte fra YouTube- eller Vimeo-kanalen din, eller episoder fra en podcast-feed.
:::

## Relaterte artikler

- [Spillelister](./playlists.md) -- Organiser preker i serier
- [Podcast-feed](./podcast-feed.md) -- Publiser prekene dine som en podcast
- [Direktesending](./live-streaming.md) -- Konfigurer direktesendingsplanen din
- [Bulkimport](./bulk-import.md) -- Importer flere preker samtidig
- [Preker (medlemmer)](../../b1-church/content/sermons.md) -- Hvordan medlemmer ser og lytter

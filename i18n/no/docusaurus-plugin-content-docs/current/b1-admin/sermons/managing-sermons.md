---
title: "Administrere prekener"
description: "Administrer preken-biblioteket ditt i B1 Admin: legg til prekener fra YouTube, Vimeo eller Facebook, hent detaljer, planlegg publiseringsdatoer, legg ved podcast-lyd, og flytt eller slett prekener i bulk."
---

# Administrere prekener

<div class="article-intro">

Prekensiden viser hele preken-biblioteket ditt. Herfra kan du legge til nye prekener, redigere eksisterende oppføringer, organisere innholdet ditt etter spilleliste, og kopiere adressen til podcast-feeden din. Hver preken kan lenke til video som er lagt ut på YouTube, Vimeo eller Facebook (eller en egendefinert innbyggings-URL), og ha en lydfil for podcasten din.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Services** i delen **Content** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Opprett minst én [spilleliste](./playlists.md) for å organisere prekenene dine i
- Ha video-ID-ene eller URL-ene dine klare fra YouTube, Vimeo eller Facebook

</div>

## Se preken-biblioteket ditt {#viewing-your-sermon-library}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Preken** og klikker på **Preken**. Siden er også tilgjengelig på **/sermons**.
2. Prekensiden viser prekenoppføringene dine i en tabell med hver preken sin **spilleliste** (eller **No Playlist**), tittel (**Preken**) og **publiseringsdato**, nyeste først, med en teller som «11 av 11 prekener». Skriv i boksen **Søk etter prekener på tittel eller spilleliste...** for å filtrere listen; telleren oppdateres til å vise hvor mange som stemmer, og «No sermons found» vises når ingen gjør det. Spillelistene dine vises i panelet **Spillelister** ved siden av tabellen (over den på en telefon), med panelet **Podcast-feed** under. Klikk på navnet til en spilleliste for å vise bare prekenene i den: spillelisten blir uthevet, en brikke med navnet vises ved siden av telleren, og søkeboksen søker deretter bare i den spillelisten. Klikk på spillelisten igjen, eller på **×** på brikken, for å vise alle prekener. Når du endrer filteret, fjernes eventuelle prekener du har krysset av.
3. Hold musepekeren over en prekenrad og klikk på **Rediger** for å se eller redigere detaljene.

Når biblioteket ditt er tomt, viser tabellen «No sermons yet» med en knapp **Add First Sermon** som åpner samme skjema som **Legg til preken**.

## Legge til en preken {#adding-a-sermon}

1. Klikk på knappen **Legg til preken** øverst til høyre og velg **Legg til preken** i nedtrekksmenyen. Et skjema for **Rediger preken** åpnes over listen, med tittelen **New Sermon**, **YouTube** som leverandør og en varighet på 90 minutter utfylt for deg.
2. Velg en **spilleliste** å knytte prekenen til (eller la den stå på **Ingen**).
3. Velg **videoleverandør** -- **YouTube**, **Vimeo**, **Facebook** eller **Egendefinert innbygd URL**. Vi anbefaler YouTube, da det fungerer best med B1-systemet.
4. Skriv inn videoens **YouTube-ID**, **Vimeo-ID**, **preken-ID** (Facebook) eller **URL for innbygging av preken**. For YouTube, Vimeo og Facebook kan du lime inn hele videolenken, og B1 beholder bare ID-en:
   - YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...`, og lenker til YouTube Studio `studio.youtube.com/video/.../edit` fungerer alle. ID-en er strengen etter `v=`.
   - Vimeo: `vimeo.com/123456789` eller `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **Egendefinert innbygd URL** tar hele adressen til en innbyggbar spiller og bruker den som den er.
5. For YouTube og Vimeo klikker du på **Hent** ved siden av ID-boksen for å importere prekendetaljene automatisk: tittelen, beskrivelsen, publiseringsdatoen, varigheten og miniatyrbildet. Hvis detaljene ikke kan lastes, vises «Couldn't fetch that video's details. Check the ID, or fill them in yourself.». For Facebook og egendefinerte URL-er finnes det ingen Hent-knapp; fyll inn detaljene selv.
6. Gjør eventuelle endringer du ønsker (se [Detaljer om prekener](#sermon-details)) og klikk **Lagre**. Skjemaet lukkes, og prekenen vises i listen.

:::tip
Du kan også legge til en permanent direkte-URL ved å velge **Add Permanent Live URL** i nedtrekksmenyen **Legg til preken**. Dette oppretter en vedvarende forbindelse til YouTube-kanalens direktesending ved hjelp av kanal-ID-en din. Se [Oppsett av YouTube-direktesending](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Redigere en preken {#editing-a-sermon}

1. Klikk på **Rediger** på en prekenrad i biblioteket ditt for å åpne detaljene over listen. Permanente direkte-URL-er åpner i stedet et skjema **Edit Permanent Live Url**, som ikke har spilleliste eller publiseringsdato.
2. Oppdater tittel, dato, beskrivelse, miniatyrbilde, varighet, medielenker eller lydfil etter behov.
3. Klikk på **Lagre** for å bruke endringene, eller **Avbryt** for å lukke skjemaet.

For å fjerne en preken åpner du den, klikker på **Slett** og bekrefter «Are you sure you wish to delete this sermon?».

### Legge til en preken i en annen spilleliste {#adding-a-sermon-to-another-playlist}

For å vise den samme prekenen i en andre spilleliste (for eksempel en preken som hører til både en serie og en samling med «Best of»), åpner du prekenen, klikker på **Legg til i en annen spilleliste**, velger spillelisten i nedtrekksmenyen som vises (prekenens nåværende spilleliste tilbys ikke), og klikker på **Legg til**. Dette lagrer en kopi av prekenen i den spillelisten, slik at senere endringer i én kopi ikke endrer den andre.

## Slette flere prekener samtidig {#deleting-several-sermons-at-once}

For å rydde opp i biblioteket ditt i ett pass -- for eksempel etter en masseimport som hentet inn videoer du ikke vil ha -- velger du prekenene og sletter dem sammen:

1. Kryss av boksen i starten av hver prekenrad du vil fjerne. For å velge alle prekenene i listen krysser du av boksen i overskriftsraden. Hvis du skrev i søkeboksen først, velges bare prekenene søket viser.
2. Klikk på **Delete Selected** over tabellen. Knappen viser hvor mange prekener som er valgt, for eksempel **Delete Selected (3)**.
3. I vinduet **Delete selected sermons** kontrollerer du antallet og klikker på **Delete** for å bekrefte, eller **Cancel** for å beholde dem.

Et utvalg kan blande prekener fra ulike spillelister og prekener uten spilleliste (**No Playlist**). Hvis du endrer søketeksten, fjernes utvalget. Mens du har en preken eller spilleliste åpen for redigering, er avkrysningsboksene slått av.

Hvis noen prekener ikke kan slettes, vises «Some sermons could not be deleted. Please try again.», og disse prekenene forblir valgt, slik at du kan klikke **Delete Selected** igjen for å prøve på nytt.

:::warning
Sletting av prekener kan ikke angres. Permanente direkte-URL-er har ingen avkrysningsboks og kan ikke slettes i bulk; åpne en med **Rediger** for å fjerne den.
:::

## Flytte flere prekener til en spilleliste {#moving-several-sermons-to-a-playlist}

For å organisere biblioteket ditt på nytt i ett pass -- for eksempel etter en masseimport eller når du deler en lang serie i to -- velger du prekenene og flytter dem sammen:

1. Kryss av boksen i starten av hver prekenrad du vil flytte, eller kryss av boksen i overskriftsraden for å velge alle prekenene i listen. For å jobbe med prekenene i én spilleliste skriver du spillelistens navn i søkeboksen først; listen viser da bare prekenene i den spillelisten.
2. Klikk på **Move to Playlist** over tabellen. Knappen viser hvor mange prekener som er valgt, for eksempel **Move to Playlist (3)**.
3. Velg en spilleliste fra menyen. For å ta prekenene ut av spillelisten deres, velger du **No Playlist**.

En melding som «Moved 3 sermons to Easter Services» bekrefter flyttingen, kolonnen **Playlist** oppdateres, og utvalget fjernes. Hvis flyttingen mislykkes, vises «Some sermons could not be moved. Please try again.», og prekenene forblir valgt, slik at du kan prøve igjen. Permanente direkte-URL-er har ingen avkrysningsboks og kan ikke flyttes på denne måten.

## Detaljer om prekener {#sermon-details}

Hver prekenoppføring kan inneholde:

- **Spilleliste** -- Serien prekenen tilhører, eller **No Playlist**. En preken beholder sin plass i biblioteket hvis du senere sletter spillelisten; den viser da **No Playlist**.
- **Videoleverandør** og video-ID -- Hvor prekenvideoen ligger: YouTube, Vimeo, Facebook eller en egendefinert innbyggings-URL.
- **Publiseringsdato** -- Styrer når prekenen er synlig. En preken med publiseringsdato i dag eller tidligere (eller uten dato) vises med en gang på nettstedet ditt, i medlemsappen og i podcast-feeden; en preken med fremtidig publiseringsdato er skjult overalt unntatt i B1 Admin til den datoen kommer, og det er slik du planlegger en preken på forhånd. Prekener uten dato viser **Not scheduled** i listen og sorteres nederst.
- **Total varighet på preken** -- Lengden på prekenen, angitt som **Minutes** og **Seconds**. **Hent** fyller den inn for YouTube- og Vimeo-videoer; prekener som kommer inn via en YouTube-masseimport har ingen varighet før du angir en. Medlemsappen viser varigheten ved siden av prekenen, og podcast-apper bruker den som episodelengde.
- **Miniatyrbilde** -- Et forhåndsbilde som vises i preken-biblioteket ditt, på nettstedet ditt og i appen. Klikk på bildet for å beskjære eller erstatte det; redigeringsverktøyet beholder 16:9-format og lagrer et bilde på 640x360. En preken uten miniatyrbilde bruker i stedet miniatyrbildet fra spillelisten.
- **Tittel** -- Prekennavnet som vises for besøkende.
- **Beskrivelse** -- Et sammendrag av prekeninnholdet.
- **URL til lydfil (for podcast)** -- En direkte lenke til **én** MP3- eller M4A-fil for denne prekenen. Dette er ikke stedet for en podcast-feedadresse; en feed som limes inn her, spilles ikke av. For å hente inn en hel podcast, bruk [Masseimport](./bulk-import.md#importing-podcast-episodes). Enten lim inn en URL, eller klikk på **Last opp lyd** når prekenen er lagret, for å laste opp en MP3- eller M4A-fil (opptil 25 MB) og fylle inn feltet automatisk, og klikk deretter **Lagre**. Prekener med dette feltet utfylt (eller en direkte lenke til en videofil) tas med i [podcast-feeden din](./podcast-feed.md), og medlemmene ser **Listen** og **Download audio** på dem i appen.

## Lenke til den nyeste prekenen {#linking-to-the-latest-sermon}

Menighetens nettside har en lenke som alltid åpner den nyeste prekenen: `/sermons/latest` (for eksempel `https://yourchurch.b1.church/sermons/latest`). Den går til den offentlige prekenen med den nyeste **publiseringsdatoen**, slik at du kan legge den i en navigasjonsmeny, et nyhetsbrev eller en e-postsignatur én gang og aldri oppdatere den. Hvis det ikke finnes noen prekener, åpnes siden Preken. Se [Preken](../../b1-church/content/sermons.md#browsing-sermons-on-the-website) for hva besøkende ser.

## Podcast-feeden din {#your-podcast-feed}

Så snart minst én preken har en lyd- eller videofil knyttet til seg, lager B1 Admin automatisk en RSS-podcast-feed for menigheten din -- det er ingenting du må slå på. Finn den i panelet **Podcast-feed** ved siden av prekenlisten (under panelet **Spillelister**): klikk på kopieringsikonet for å kopiere feed-URL-en, og send den deretter til Apple Podcasts, Spotify eller en annen podcastkatalog. For hva feeden inneholder, hvor tittel og omslagsbilde kommer fra, og hvordan den sendes inn, se [Podcast-feed](./podcast-feed.md).

:::info
Prekener som bare lenker til en innbygd spiller (for eksempel en YouTube- eller Vimeo-video-ID) vises ikke i podcast-feeden -- podcast-apper trenger en direkte mediefil som kan lastes ned. Legg til en **URL til lydfil** for å ta med en preken.
:::

## Planlegge en preken for direktesending {#scheduling-a-sermon-for-live-stream}

Etter at du har lagt til en preken, kan du få den til å spilles av på direktesending-siden din på et gudstjenestetidspunkt:

1. I Hurtigmenyen velger du **Preken > Tidspunkt for direktesending**.
2. Legg til eller rediger en gudstjeneste, og under **Videoinnstillinger** velger du prekenen din i nedtrekksmenyen **Preken**. La den stå på **Latest Sermon** for i stedet alltid å spille av prekenen med den nyeste **publiseringsdatoen**.
3. Prekenen spilles av på det planlagte gudstjenestetidspunktet (eller tidligere, hvis **Start Video Early** er satt). Se [Direktesending](./live-streaming.md).

:::info
For å importere flere prekener samtidig i stedet for å legge dem til én etter én, bruk verktøyet [Masseimport](./bulk-import.md) til å hente videoer direkte fra YouTube- eller Vimeo-kontoen din, eller episoder fra en podcast-feed.
:::

## Relaterte artikler {#related-articles}

- [Spillelister](./playlists.md) -- Organiser prekener i serier
- [Podcast-feed](./podcast-feed.md) -- Publiser prekenene dine som en podcast
- [Direktesending](./live-streaming.md) -- Konfigurer planen for direktesending
- [Masseimport](./bulk-import.md) -- Importer flere prekener samtidig
- [Preken (medlemmer)](../../b1-church/content/sermons.md) -- Hvordan medlemmer ser og lytter

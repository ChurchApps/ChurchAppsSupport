---
title: "Podkastfeed"
description: "Publiser prekenene dine som en podkast fra B1 Admin: finn feed-adressen din, legg til lydfiler på prekener, lær hva feeden inneholder, og send den til Apple Podcasts eller Spotify."
---

# Podkastfeed

<div class="article-intro">

B1 Admin lager automatisk en podkast-RSS-feed for menigheten din. Enhver preken som har en direkte lyd- eller videofil knyttet til seg, blir til en episode, slik at medlemmene kan følge prekenene dine i Apple Podcasts, Spotify eller en hvilken som helst annen podkastapp. Det er ingenting å slå på; du trenger bare å knytte lyd til prekenene og gi feed-adressen til katalogene du vil være oppført i.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Services** i delen **Content** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Minst én preken med en **Audio File URL** (eller en direkte lenke til en `.mp3`-, `.m4a`- eller `.mp4`-fil). En feed uten episoder blir avvist av de fleste kataloger.
- Last opp din **Light Background Logo** under [Utseende](../website/appearance.md#logo-and-branding); den brukes som podkastens omslagsbilde.

</div>

## Finne feed-adressen din {#finding-your-feed-url}

1. Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) i B1 Admin (søkefeltet øverst til venstre), utvid **Sermons** og klikk **Sermons**.
2. I kolonnen til høyre, under panelet **Playlists**, finner du panelet **Podcast Feed**. Det viser feed-adressen din, som slutter på `/sermons/rss/` etterfulgt av menighetens ID, og hintet «Submit this URL to Apple Podcasts / Spotify. Only sermons with an audio or video file are included.»
3. Klikk på kopi-ikonet ved siden av adressen. «Podcast feed URL copied» bekrefter at den er på utklippstavlen.

Feeden er offentlig og krever ingen innlogging, så du kan lime den inn i en hvilken som helst podkastapp for å forhåndsvise den før du sender den noe sted.

## Hvilke prekener som er med {#which-sermons-are-included}

Feeden bygges fra det offentlige prekenbiblioteket ditt hver gang en podkastapp ber om den, så den er alltid oppdatert. En preken blir en episode når:

- Den har en **Audio File URL**, eller videolenken er en direkte mediefil som slutter på `.mp3`, `.m4a` eller `.mp4`. Preken som bare innebygger en YouTube-, Vimeo- eller Facebook-spiller, utelates, fordi podkastapper trenger en fil de kan laste ned.
- **Publish Date** er i dag eller tidligere, eller den har ingen publiseringsdato. En preken planlagt til en fremtidig dato blir med i feeden på den datoen.

Hver episode har prekenens **Title**, **Description**, **Publish Date**, **Total Sermon Duration** (vist som episodelengde) og **Thumbnail** (som episodens omslagsbilde). Episodene listes nyeste først.

:::info
Permanente direktesendingsadresser peker til en direkte spiller i stedet for en fil, så de utelates fra feeden.
:::

## Feedens tittel og omslagsbilde {#feed-title-and-artwork}

Podkastens tittel og forfatter er menighetens navn slik det er satt i [Kirkeinnstillinger](../settings/church-settings.md). Showets omslagsbilde er din **Light Background Logo** fra **Website > Appearance**; podkastkataloger forventer kvadratiske omslagsbilder på minst 1400x1400 piksler, så en bred logo kan bli avvist eller beskåret av noen kataloger. Feeden publiseres på engelsk i kategorien **Religion & Spirituality > Christianity**.

## Legge til lyd på en preken {#adding-audio-to-a-sermon}

Det finnes tre måter å få en avspillbar fil på en preken:

- **Lim inn en lenke.** Åpne prekenen med **Edit** og lim inn en direkte lenke til én MP3- eller M4A-fil i **Audio File URL (for podcast)**, og klikk deretter **Save**. Lenken må peke til selve filen (den slutter vanligvis på `.mp3` eller `.m4a`), ikke til en podkastside eller en feed-adresse. Se [Prekendetaljer](./managing-sermons.md#sermon-details).
- **Last opp en fil.** Åpne en preken som allerede er lagret, klikk på **Upload Audio** under boksen **Audio File URL**, velg en MP3- eller M4A-fil (opptil 25 MB), så fylles URL-en inn for deg. Klikk **Save**.
- **Importer en eksisterende podkast.** Hvis prekenene dine allerede er publisert som en podkast et annet sted, velg **Add Sermon > Bulk Import > Podcast RSS Feed** for å hente episodene inn som lydprekener i ett pass. Se [Importere podkastepisoder](./bulk-import.md#importing-podcast-episodes).

En preken kan ha både en video (for nettstedet og appen) og en lydfil (for feeden); feeden bruker lydfilen.

## Sende inn feeden din {#submitting-your-feed}

Hver katalog ber deg om feed-adressen én gang, og sjekker deretter etter nye episoder på sin egen plan.

1. **Apple Podcasts** -- Logg inn på Apple Podcasts Connect, legg til et nytt show med en RSS-feed, og lim inn feed-adressen din. Apple gjennomgår nye show før de listes.
2. **Spotify** -- I Spotify for Podcasters velger du å legge til en podkast du allerede er vert for, og limer inn feed-adressen din; du bekrefter eierskapet via e-post.
3. **Andre apper og kataloger** (Amazon Music, Pocket Casts, Overcast og så videre) -- Hver har et alternativ «add a podcast by RSS» som tar imot samme adresse.

Når du er oppført, dukker nye preken opp i hver app når den neste gang leser feeden din, vanligvis innen noen timer etter prekenens publiseringsdato.

:::tip
Fyll ut **Total Sermon Duration** og et nesten kvadratisk **Thumbnail** på hver preken før du publiserer. Podkastapper viser varigheten i episodelistene og bruker miniatyrbildet som episodebilde.
:::

## Podkastfeed, podkastimport og podkastelementet {#podcast-feed-podcast-import-and-the-podcast-element}

B1 har tre podkastfunksjoner som er lette å forveksle:

- **Podkastfeed** (denne siden) publiserer *dine* preken *ut* til podkastapper.
- **Import av podcast-RSS-feed** i [Bulk Import](./bulk-import.md#importing-podcast-episodes) kopierer episoder fra en podkast du allerede driver *inn* i prekenbiblioteket ditt som lydprekener.
- **Podcast-elementet** i [sideeditoren for nettstedet](../website/page-editor.md) viser episoder fra en hvilken som helst ekstern feed på en side på nettstedet ditt, uten å legge dem til i biblioteket ditt.

## Relaterte artikler {#related-articles}

- [Administrere preken](./managing-sermons.md) -- Legg til preken og knytt lydfiler til dem
- [Masseimport](./bulk-import.md) -- Importer en eksisterende podkasts episoder
- [Utseende](../website/appearance.md) -- Last opp logoen som brukes som podkastens omslagsbilde
- [Preken (for medlemmer)](../../b1-church/content/sermons.md) -- Hvordan medlemmer lytter til lydprekener i appen

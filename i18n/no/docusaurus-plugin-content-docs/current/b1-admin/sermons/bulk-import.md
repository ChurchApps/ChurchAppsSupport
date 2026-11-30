---
title: "Masseimport"
description: "Importer preken-videoer i bulk fra en YouTube-kanal eller Vimeo-kanal, eller podcastepisoder fra en RSS-feed, til B1 Admin, og sorter dem deretter inn i en spilleliste."
---

# Masseimport

<div class="article-intro">

Siden for masseimport lar deg fylle preken-biblioteket ditt raskt ved å importere videoer fra en YouTube- eller Vimeo-kanal, eller episoder fra en podcast-RSS-feed. Dette er den raskeste måten å ta inn eksisterende prekeninnhold på, i stedet for å legge til hver preken én om gangen.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Rediger gudstjenester** i delen **Innhold** i rollen din. Se [Roller og tillatelser](../settings/roles-permissions.md) hvis du ikke har tilgang.
- Opprett minst én [spilleliste](./playlists.md) for å importere prekenene dine til; importen kjører ikke uten en
- Ha YouTube-kanal-ID-en, Vimeo-kanalnavnet eller podcast-feedadressen din klar

</div>

## Velge kilde {#choosing-your-source}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Preken** og klikker på **Preken**. Klikk på **Legg til preken** og velg **Masseimport** fra menyen. Siden åpnes på **/sermons/bulk**.
2. Under **Velg importkilde** ser du tre alternativer:
   - **YouTube** -- «Importer videoer fra YouTube-kanalen din eller spillelistene dine»
   - **Vimeo** -- «Importer videoer fra Vimeo-kontoen din eller showcases»
   - **Podcast RSS Feed** -- Importer episoder fra en podcast-feed som lydprekener
3. Klikk på alternativet for plattformen der prekenene dine ligger (eller klikk på **Importer fra YouTube**, **Importer fra Vimeo** eller **Importer fra Podcast Feed** under beskrivelsen). Klikk på **Tilbake** øverst på siden for å gå tilbake til valget av kilde.

:::tip
Du kan gå tilbake og bytte kilde når som helst, hvis du har videoer på mer enn én plattform.
:::

## Før du importerer {#before-you-import}

Før du importerer videoer trenger du minst én spilleliste å organisere dem i. Hvis du ikke har opprettet noen spillelister ennå:

1. Gå tilbake til siden **Preken** og finn panelet **Spillelister**.
2. Klikk på **Opprett første spilleliste** og fyll inn tittel, beskrivelse, publiseringsdato og miniatyrbilde.
3. Klikk på **Lagre**, og gå deretter tilbake til masseimport ved å klikke på **Legg til preken** og velge **Masseimport**.

Se [Spillelister](./playlists.md) for detaljerte instruksjoner om hvordan du oppretter og administrerer spillelister.

## Importere fra YouTube {#importing-from-youtube}

1. Velg **YouTube** og skriv inn **YouTube Channel ID** -- ID-en som begynner med `UC`, for eksempel `UCfiDl90gAfZMkgbeCqX1WiA`. Dette er ikke kanalens navn, handle eller URL. I YouTube Studio åpner du **Settings > Channel > Advanced settings** og kopierer **Channel ID**.
2. Klikk på **Fetch** (knappen leser **Fetching...** mens den jobber). B1 leser kanalens videoer, nyeste først, opptil de 250 nyeste. Hvis videoene ikke kan lastes, eller kanalen ikke har noen, vises «Couldn't load videos. Check the channel ID and try again.» eller «No videos were found for this channel.».
3. En tabell lister videoene med en avkrysningsboks **Import** og **Title** for hver. Kryss av i boksen ved siden av hver video du vil importere.
4. Velg en spilleliste fra nedtrekkslisten **Import Into Playlist**.
5. Klikk på **Import**. Du sendes tilbake til valget av kilde når den er ferdig, og prekenene vises i biblioteket ditt.

Hver importert video blir en preken med tittel, beskrivelse, publiseringsdato og miniatyrbilde, koblet til YouTube med video-ID-en. Spesialtegn i titler og beskrivelser, som `&`, apostrofer og anførselstegn, vises slik de er skrevet, og ikke som koder som `&amp;`.

:::note
YouTube-importen henter ikke med lengden på hver video, så disse prekenene har ingen **Total Sermon Duration** før du åpner dem og angir en. Bruk **Fetch** på skjemaet **Edit Sermon** for prekenen for å fylle den inn, eller skriv den inn.
:::

## Importere fra Vimeo {#importing-from-vimeo}

1. Velg **Vimeo** og skriv inn **Vimeo Channel ID**. Importen leser en Vimeo-*kanal*: skriv inn den siste delen av kanalens adresse, så for `vimeo.com/channels/staffpicks` skriver du `staffpicks`. Videoer som bare ligger på kontoen din eller i et showcase, og ikke i en kanal, blir ikke funnet; legg dem til i en kanal på Vimeo først.
2. Klikk på **Fetch**. B1 leser alle sidene i kanalen, nyeste først. Hvis kanalen ikke kan lastes eller ikke har noen videoer, vises en melding om det.
3. Kryss av videoene du vil ha under **Import**, velg en spilleliste fra **Import Into Playlist**, og klikk på **Import**.

Hver importert video blir en preken med tittel, beskrivelse, publiseringsdato, miniatyrbilde og varighet, koblet til Vimeo med video-ID-en.

## Hva du kan forvente etter en videoimport {#what-to-expect-after-a-video-import}

Hvis du klikker på **Import** uten å velge en spilleliste, vises «Please select a playlist»; uten at noen videoer er avkrysset, vises «Check at least one video to import.». Klikk på **Cancel** for å gå ut uten å importere.

YouTube- og Vimeo-importene sjekker ikke om en video allerede er i biblioteket ditt. Hvis du kjører den samme importen to ganger, lager du en ny kopi av hver video du krysser av, så kryss bare av de nye videoene ved en gjentatt kjøring, eller fjern ekstra kopier etterpå med [Slett valgte](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
Masseimport er ideell når du kommer i gang og flytter fra en annen plattform. For å legge til enkeltprekener fremover, bruk siden [Administrere prekener](./managing-sermons.md) i stedet.
:::

## Importere podcast-episoder {#importing-podcast-episodes}

Hvis prekenene dine publiseres som en podcast (Spotify for Podcasters / Anchor, Buzzsprout, Podbean og så videre), kan du hente inn episodene som lydprekener.

1. Velg **Podcast RSS Feed** og lim inn feed-adressen din i **Podcast Feed URL**. Slik finner du den:
   - **Spotify for Podcasters (Anchor)** -- **Settings** > **Availability** > **RSS distribution**. Adressen ser slik ut: `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- lenken **RSS Feed** på dashbordet for podcasten din.
   - De fleste andre tjenester viser RSS-feed-adressen på innstillings- eller distribusjonssiden for podcasten.
2. Klikk på **Fetch**. Podcastens navn og omslagsbilde vises over en tabell med episodene (**Import**, **Title**, **Publish Date**), opptil de 200 nyeste. Hvis feeden ikke kan lastes, ikke er en RSS-podcastfeed, eller er større enn 5 MB, vises «Couldn't load the feed. Check the address and try again.»; en feed der episodene mangler mediefiler viser «No episodes were found in this feed.».
3. Nye episoder merkes automatisk for deg. Episoder der lydfilen allerede ligger på en preken i biblioteket ditt, er merket **Already imported** og kan ikke krysses av, så ingenting legges til to ganger.
4. Fjern krysset for episoder du ikke vil ha, velg en spilleliste under **Import Into Playlist**, og klikk på **Import**. Uten spilleliste ser du «Please select a playlist»; uten at noe er avkrysset, «Check at least one episode to import.».

Hver episode blir en lydpreken: tittel, beskrivelse, publiseringsdato, omslagsbilde (episodens eget bilde, eller podcastens) og lengde kopieres, og episodens mediefil blir prekenens **Audio File URL**. Prekenen har ingen videoleverandør. Medlemmer ser **Listen** og **Download audio** på disse prekenene i B1-appen, og de er med i din egen [podkastfeed](./podcast-feed.md).

Import er en engangskopi, ikke en direkte lenke til feeden. Når du publiserer nye episoder, kommer du tilbake og kjører importen igjen med samme feed-adresse; bare de nye episodene merkes.

:::note
Importøren tar hver episodes medlemsfil som prekenens lyd og konverterer den ikke. Hvis podcastens episoder er videofiler, legges de bedre til gjennom YouTube, Vimeo eller [Administrere prekener](./managing-sermons.md), slik at de spilles av i videospilleren.
:::

:::tip
Vil du ha en liste på nettstedet eller i appen din som alltid speiler podcasten din uten å importere på nytt? Legg til **Podcast**-elementet på en side i [sideeditoren for nettstedet](../website/page-editor.md), og legg deretter til den siden som en **Page**-fane i [mobilappen](../settings/mobile-app.md) din.
:::

## Relaterte artikler {#related-articles}

- [Administrere prekener](./managing-sermons.md) -- Rediger detaljene for importerte prekener
- [Spillelister](./playlists.md) -- Opprett og administrer prekenserier
- [Podkastfeed](./podcast-feed.md) -- Publiser prekenene dine som en podkast
- [Direktesending](./live-streaming.md) -- Sett opp direktesending for gudstjenestene dine

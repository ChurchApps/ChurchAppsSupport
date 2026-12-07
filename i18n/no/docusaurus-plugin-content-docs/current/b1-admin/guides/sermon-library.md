---
title: "Veiledning: Bygg ditt prekenarkiv og direktesending"
description: "Importer dine YouTube- eller Vimeo-prekener, organiser dem i spillelister, og sett opp gjentakende direktesendinger med chat i B1 Admin for din kirkes nettside."
---

# Bygg ditt prekenarkiv og din direktesending

<div class="article-intro">

Gjør prekenarkivet ditt tilgjengelig på nettet og sett opp direktesending, fra import av ditt eksisterende YouTube- eller Vimeo-bibliotek til planlegging av gjentakende direktesendte gudstjenester med interaktiv chat. Når du er ferdig, kan menigheten din se tidligere prekener og delta i direktesendte gudstjenester på nettsiden og i mobilappen din.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="WTcIuhBs9ck" title="Bygge ditt prekenarkiv i B1" next="Sette opp direktesending i B1" nextUrl="/docs/b1-admin/sermons/live-streaming" />

<div class="prereqs">
<h4>Før du begynner</h4>

- B1 Admin-konto med tillatelse til innholdsadministrasjon
- YouTube- eller Vimeo-kanal med prekenvideoer, og kanal-ID-en (for import av arkivet ditt)
- YouTube-kanal-ID (for direktesending, finnes i innstillingene i YouTube Studio)

</div>

## Steg 1: Opprett preken-spillelister {#step-1-create-sermon-playlists}

Spillelister organiserer prekenene dine i serier og samlinger, slik at de er enkle å bla gjennom.

Følg veiledningen [Spillelister](../sermons/playlists.md) for å:

1. I [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), velg **Prekener > Prekener** og finn panelet **Spillelister**
2. Klikk på **Legg til spilleliste** (eller **Opprett første spilleliste**) for å lage serier/samlinger som «Søndagsbudskap 2024», «Ekteskapsserien» og «Julegudstjenester»
3. Skriv inn en **Tittel på spilleliste**, **Beskrivelse** og **Publiseringsdato**, klikk på **Legg til miniatyrbilde** for å legge til et bilde, og klikk på **Lagre**

:::tip
Opprett spillelistene før du legger til prekener. Da blir det enklere å organisere prekenene i riktig serie etter hvert som du legger dem til.
:::

## Steg 2: Importer dine eksisterende prekener {#step-2-import-your-existing-sermons}

Hvis du allerede har prekenvideoer på YouTube eller Vimeo, kan du hente dem alle inn samtidig.

Følg veiledningen [Masseimport](../sermons/bulk-import.md) for å:

1. Klikk på **Legg til preken** og velg **Masseimport**, og velg deretter YouTube eller Vimeo
2. Skriv inn din **YouTube-kanal-ID** eller **Vimeo-kanal-ID** og klikk på **Hent** for å liste opp kanalens videoer
3. Kryss av for videoene du vil ha, velg en spilleliste under **Importer til spilleliste**, og klikk på **Importer**

## Steg 3: Legg til enkeltprekener {#step-3-add-individual-sermons}

Til enkeltstående tillegg eller prekener som ikke er en del av en masseimport, legger du dem til én for én.

Følg veiledningen [Administrere prekener](../sermons/managing-sermons.md) for å:

1. Klikk på **Legg til preken** og velg **Legg til preken**
2. Velg en **Spilleliste** og **Videoleverandør** (YouTube, Vimeo, Facebook eller egendefinert innbygd URL), og lim deretter inn videolenken eller -ID-en
3. For YouTube og Vimeo, klikk på **Hent** for å fylle inn tittel, beskrivelse, miniatyrbilde, varighet og publiseringsdato fra videoen, og klikk deretter på **Lagre**

Hvis en import henter inn videoer du ikke vil ha, kryss dem av i preken-listen og klikk **Delete Selected** for å fjerne dem samlet. Se [Slette flere prekener samtidig](../sermons/managing-sermons.md#deleting-several-sermons-at-once).

## Steg 4: Sett opp direktesending {#step-4-set-up-live-streaming}

Koble til YouTube-kanalen din, slik at B1-nettstedet ditt automatisk henter opp direktesendingen din.

Følg veiledningen [Direktesending](../sermons/live-streaming.md) for å:

1. På siden **Prekener**, klikk på **Legg til preken**, velg **Legg til permanent direktesendings-URL**, skriv inn din **YouTube-kanal-ID**, og klikk på **Lagre**
2. I hurtigmenyen, velg **Prekener > Direktesendingstider**, klikk på **Legg til gudstjeneste**, sett **Gudstjenestetid** (f.eks. søndager kl. 10:00) med **Gjentas ukentlig** slått på, og velg din permanente direktesendings-URL i nedtrekksmenyen **Preken**
3. Tilpass fanene på direktesendingssiden (Chat, Bønn og eksterne lenker) på siden **Prekener > Innstillinger**

:::info
Når du starter en direktesending på YouTube, henter B1-direktesendingssiden automatisk opp strømmen. Ingen ekstra steg er nødvendige søndag morgen.
:::

## Steg 5: Vis på nettsiden din {#step-5-display-on-your-website}

Gjør prekenarkivet og direktesendingen din lett tilgjengelig for besøkende.

Følg veiledningen [Sideredigering](../website/page-editor.md) for å:

1. Legge til et **Prekener**-element på en side på B1-nettstedet ditt, slik at besøkende kan bla i arkivet
2. Legge til et **Direktesending**-element for direktesendt gudstjenesteopplevelse

:::tip
Legg til en lenke «Latest Sermon» i navigasjonen på nettstedet ditt som peker til `/sermons/latest`. Den åpner alltid den nyeste prekenen din, så du trenger aldri å oppdatere den. Se [Lenke til den nyeste prekenen](../sermons/managing-sermons.md#linking-to-the-latest-sermon).
:::

## Steg 6: Mobiltilgang {#step-6-mobile-access}

Medlemmer kan se prekener og direktesendte gudstjenester fra alle enheter.

1. Medlemmer kan se prekener på [B1.church og i B1 App](../../b1-church/content/sermons.md)
2. Direktesending med chat fungerer like godt på telefoner og datamaskiner

:::info
Chatfunksjonen i direktesendingen lar den nettbaserte menigheten din delta i sanntid, nesten som om de var i rommet.
:::

## Du er ferdig! {#youre-done}

Prekenarkivet ditt er nå på nettet, og direktesendingen din er konfigurert. Medlemmer kan ta igjen tidligere prekener når som helst og delta i direktesendte gudstjenester hvor som helst. Legg til hver ny preken med **Legg til preken** (eller en ny **Masseimport**) etter at den er publisert på YouTube eller Vimeo.

## Relaterte artikler {#related-articles}

- [Spillelister](../sermons/playlists.md) — organiser prekener i serier
- [Masseimport](../sermons/bulk-import.md) — importer fra YouTube eller Vimeo
- [Administrere prekener](../sermons/managing-sermons.md) — legg til og rediger enkeltprekener
- [Direktesending](../sermons/live-streaming.md) — konfigurer direktesendte gudstjenester
- [Innstillinger for direktesending](../sermons/stream-settings.md) — chat, innholdsfaner og direktesendingssiden
- [Podcastfeed](../sermons/podcast-feed.md) — den automatiske RSS-feeden for podcastapper
- [Prekener (medlemmer)](../../b1-church/content/sermons.md) — medlemmenes opplevelse av prekener
- [Direktesending (medlemmer)](../../b1-church/content/live-streaming.md) — medlemmenes opplevelse av direktesending

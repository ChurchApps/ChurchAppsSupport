---
title: "Bla i preken på B1.church-nettstedet ditt"
sidebar_label: "Preken"
description: "Bla gjennom og se innspilte preken fra menighetens bibliotek på B1.church-nettstedet, sortert i serier eller spillelister. Ingen innlogging nødvendig."
---

# Preken

<div class="article-intro">

Sidene for preken lar deg bla gjennom og se innspilte preken fra menigheten din. Menighetens preken-bibliotek vises med det utseendet og oppsettet menigheten har valgt, slik at utseendet samsvarer med menighetens profil.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger ikke å logge inn for å se preken. Siden Preken er offentlig tilgjengelig.
- Menigheten din må ha lagt til preken-innhold via administrasjonsportalen.

</div>

## Bla i preken på nettstedet {#browsing-sermons-on-the-website}

1. Gå til siden **Preken** fra navigasjonen på menighetens nettsted.
2. Siden åpnes på **Spillelister**: et kort for hver av menighetens prekenserier, med bilde og tittel.
3. Klikk på en spilleliste for å se prekenene i den, hver med bilde og tittel.
4. Klikk på en preken for å spille den av på siden (en preken uten videolenke åpner detaljene uten spiller).

Knappene over listen (**Spillelister**, deretter spillelistens navn, deretter prekenens tittel) tar deg ett steg tilbake. Menigheten din kan velge andre oppsett for prekensiden sin -- et rutenett eller en liste over preken, eller siste preken fremhevet øverst -- med en knapp **Tilbake** etter at du har spilt en av dem. Preken kan være videoer som er lagt ut på plattformer som YouTube, Vimeo eller Facebook.

Hver preken har også en egen side på `/sermons/` etterfulgt av prekenens ID, som du kan dele eller lagre som bokmerke. Siden viser videoen (eller en lydspiller for en preken som bare er lyd), serienavnet, tittelen, datoen og beskrivelsen. Under spilleren sender **Del** adressen til siden («Link copied to clipboard» hvis enheten din ikke kan dele), og en preken med en **URL til lydfil** viser også **Download audio**, som lagrer lydfilen under prekenens tittel med ett klikk, også når lyden er vert hos podkasttjenesten din i stedet for lastet opp til B1.

For alltid å nå den nyeste prekenen, bruk `/sermons/latest` på menighetens nettsted (for eksempel `https://yourchurch.b1.church/sermons/latest`). Den åpner siden til prekenen med den nyeste publiseringsdatoen, så den samme lenken er oppdatert hver uke. Hvis menigheten ikke har noen preken ennå, åpnes siden Preken i stedet.

En preken uten eget bilde viser i stedet bildet til serien (spillelisten), på siden sin, i lenkeforhåndsvisninger når siden deles, og i medlemsportalen.

:::info Podkastfeed
Menighetens preken publiseres også som en podkast (RSS)-feed. Podkastapper og feedlesere kan finne den fra siden til en hvilken som helst preken. Ansatte setter den opp under [Podkastfeed](../../b1-admin/sermons/podcast-feed.md).
:::

## Preken i medlemsportalen {#sermons-in-the-member-portal}

Skjermen **Preken** i medlemsportalen (`/mobile/sermons`) er oppbygd som én side med seksjoner:

- **Se det nyeste** øverst åpner den nyeste prekenen. Når menigheten er direkte, blir den til **Se direkte** og åpner [direktesendingen](./live-streaming.md).
- **Nyeste** -- den nyeste prekenen med bilde, serie, dato og lengde.
- **Direkte** -- vises når en sending pågår eller starter innen de neste 24 timene, med tidspunktet for neste gudstjeneste. Trykk på den for å åpne sendingen.
- **Direkte**-rader viser prekenbeskrivelsen for gudstjenesten med et rødt merke **Live** mens den er direkte, ellers «Next service ·» og tidspunktet.
- **Nylig** -- de neste tre prekenene. Trykk på **Alle preken** for å se alle prekenene, filtrere etter år med årsknappene (vises når det finnes mer enn ett år; **All** fjerner filteret), eller søke i titler og beskrivelser på tvers av alle år («No sermons match your search.» når ingen treffer).
- **Serier** -- menighetens tre nyeste serier, med antall preken i hver. Trykk på **Alle serier** for hele listen, eller trykk på en serie for å åpne den: serisiden viser hvor mange preken den har og lister prekenene dens med den nyeste først, slik at den siste er øverst. **Spill fra start** åpner seriens første (eldste) preken, slik at du fortsatt kan følge en undervisningsserie i rekkefølge.

Trykk på en preken for å åpne den. Serietittelen under tittelen er en lenke til serien. Trykk på bildet eller **Se preken** for å spille den av, **Del** for å sende videoens egen lenke (eller sidens adresse for en preken som bare er lyd -- «Link copied to clipboard» hvis enheten din ikke kan dele), eller **Åpne lenke** for å åpne videoen på dens egen side (deaktivert når det ikke finnes noen videolenke). En preken med en **URL til lydfil** viser også **Listen**, som spiller av lyden direkte i appen, og **Download audio**, som lagrer episoden på telefonen din; lydprekener er merket **Audio** i prekenlistene. Hvis menigheten din publiserer prekenene sine som en podcast, kan en administrator hente inn episodene som lydprekener med [Masseimport](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes), slik at podcasten spilles av direkte i fanen Preken. Å spille av videoen stopper lyden, og omvendt. Under finner du en seksjon **Om** med beskrivelsen, og en liste **I denne serien** med inntil tre andre preken fra serien, med en lenke til **Alle i serien**.

:::tip
Leter du etter en direktesending i stedet for en innspilt preken, kan du se på siden [Direktesending](./live-streaming.md).
:::

## Tilgjengelighet {#availability}

Siden Preken er tilgjengelig når menigheten har lagt til preken-innhold via administrasjonsportalen. Hvis du ikke ser en lenke til **Preken** i navigasjonen til menigheten din, er det kanskje ikke satt opp ennå. Kontakt menighetens administrator for mer informasjon.

---
title: "FreePlay innholdsleverandør"
description: "Hva en innholdsleverandør må levere for å koble et leksjonsbibliotek til FreePlay: logo, innloggingsmodell, katalog- og spilleliste-endepunkter og medieformater."
---

# FreePlay innholdsleverandør

<div class="article-intro">

FreePlay er ChurchApps mediespiller for strømming av leksjoner og annet videoinnhold på telefoner, nettbrett og TV-er. Hvis du har et bibliotek med leksjonsinnhold og vil gjøre det tilgjengelig i FreePlay, dekker denne guiden alt du trenger å tilby.

</div>

## Merkevarebygging

Før integrasjonen kan begynne, trenger vi:

- **Logo** -- Et logobilde i **16:9**-størrelsesforhold (brukes for leverandørkort i FreePlay-grensesnittet)
- **Merkenavn** -- Det foretrukne navnet for å vise organisasjonen din i FreePlay

## API-endepunkter

FreePlay kommuniserer med tjenesten din gjennom et lite sett med REST-endepunkter. Vi skriver en tilpasset adapter for hver leverandør, så den eksakte URL-strukturen er fleksibel -- men informasjonen nedenfor er det vi trenger.

### Autentisering

Velg modellen som passer innholdet ditt:

| Modell | Når den brukes | Hva vi trenger |
|-------|-------------|--------------|
| **Ingen** | Offentlig innhold, ingen pålogging påkrevd | Ingenting -- vi kaller katalogendepunktene dine direkte |
| **OAuth (PKCE)** | Pålogging på web/mobil | Autorisasjons-URL, endepunkt for token-utveksling, klient-ID, omfang |
| **Enhetsflyt** | Foretrukket for TV-apper (brukeren skriver inn en kort kode på telefonen) | Endepunkt for enhetsautorisering, endepunkt for token-polling, klient-ID |

:::tip
Hvis innholdet ditt krever autentisering, returnerer autentiseringsendepunktet en **brukertoken** som FreePlay sender til bla- og leksjonsendepunktene for å autorisere tilgang.
:::

### Bla gjennom / katalog

Et endepunkt (eller sett med endepunkter) som returnerer et **mappetre** med alle tilgjengelige leksjoner.

- Dette kan være ett **enkelt kall** som returnerer hele treet, eller **flere kall** der hvert returnerer ett nivå etter hvert som brukeren navigerer dypere.
- Hvert element i treet bør inneholde:

| Felt | Påkrevd | Beskrivelse |
|-------|-------------|--------------|
| `id` | Ja | En unik identifikator for mappen |
| `name` | Ja | Visningsnavn for mappen |
| `thumbnail` | Anbefalt | En miniatyr-URL i **16:9** |

### Leksjonsspilleliste

Et endepunkt som returnerer **spillelisten med mediefiler** for én leksjon.

Hvert element i spillelisten bør inneholde:

| Felt | Påkrevd | Beskrivelse |
|-------|-------------|--------------|
| `title` | Ja | Visningstittel for mediaelementet |
| `mediaType` | Ja | `video` eller `image` |
| `url` | Ja | Direkte nedlastingslenke til filen (se [Medieformater](#media-formats) nedenfor) |
| `thumbnail` | Anbefalt | Et miniatyrbilde for elementet |
| `duration` | Anbefalt | Varighet i sekunder (for videoer) |

## Medieformater {#media-formats}

FreePlay laster ned filer direkte, så hvert mediaelement må ha en **direkte lenke** (ingen innebygde spillere eller sideomdirigeringer).

| Type | Godkjente formater |
|------|-----------------|
| Video | **MP4** (kreves for avspilling på tvers av Apple- og Android-enheter) |
| Bilde | JPG, PNG eller GIF |

## Notater

- Et **REST-API som returnerer JSON** er det vanlige integrasjonsmønsteret, men siden vi skriver en tilpasset adapter for hver leverandør, kan vi jobbe med omtrent alle API-formater.
- Hvis du er interessert i å bli innholdsleverandør for FreePlay, ta kontakt på [Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) eller åpne en sak på [GitHub](https://github.com/ChurchApps/ChurchAppsSupport/issues).

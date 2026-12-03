---
title: "Presentere og eksportere sanger fra WorshipCommons"
sidebar_label: "Presentere og eksportere"
description: "Led tilbedelse eller vis tekster fra en WorshipCommons-sang i nettleseren, eller eksporter lysbilder til FreeShow, OpenLP, ProPresenter, PowerPoint, OnSong, Planning Center eller B1."
---

# Presentere og eksportere sanger fra WorshipCommons

<div class="article-intro">

WorshipCommons kan vise sangteksten på en skjerm direkte fra nettleseren, uten at du må installere noe. Hvis menigheten allerede bruker presentasjonsprogramvare, kan du i stedet laste ned lysbildene for sangen til FreeShow, OpenLP, ProPresenter eller PowerPoint, kopiere den over til OnSong eller Planning Center, eller legge sangen til i sangbiblioteket i B1 Admin.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Åpne sangens side på [worshipcommons.org](https://worshipcommons.org). Se [Finne sanger](./finding-songs.md).
- For å vise teksten på en TV eller projektor, koble datamaskinen til med en HDMI-kabel (eller cast skjermen).

</div>

## Lede tilbedelse fra nettleseren {#leading-worship-from-the-browser}

**Led tilbedelse** er en visning i fullskjerm som spiller av musikken og viser ordene linje for linje, der hvert ord markeres mens det synges. Den er laget for en liten gruppe, et klasserom eller en husmenighet uten band.

1. På sangsiden velger du tonearten du vil ha, og klikker deretter på **Led tilbedelse**. (Knappen vises når sangen har en melodifil eller en innspilling å synge med.)
2. Se på etiketten ved siden av avspillingsknappen. Den forteller hva som spilles: **Instrumental** (miksen uten vokal, laget av sangens stemmespor), **Demo recording**, **Accompaniment**, eller **Preview (synthesized)** (et piano som spiller melodifilen).
3. Velg **Key**. Listen er delt i **Published keys** (sangens anbefalte tonart er merket **(recommended)**) og **Preview — not yet reviewed** for alle andre tonarter. Når en innspilling spilles, er tonarten låst til tonarten den ble sunget i.
4. Still **Tempo**-glidebryteren (50 %–150 %). BPM-tallet oppdateres når du flytter den.
5. Når sangen spiller en pianoforhåndsvisning, velger du **Piano** eller **Organ**.
6. Klikk på **Verses** for å velge hvilke deler som skal synges. Kryss av eller av for hver, og bruk **↑** og **↓** for å endre rekkefølgen. Listen **Run order** nedenfor viser resultatet og markerer delen du er i.
7. La **Count-in** stå avkrysset for én takt med klikk før musikken starter.
8. Klikk på **▶ Play**. Knappen viser **Counting in…** under nedtellingen og **❚❚ Pause** mens det spilles.

Skjermen viser navnet på gjeldende del, gjeldende linje med de sungne ordene uthevet, og neste linje (eller den første linjen i neste del, med navnet på delen). En fremdriftslinje nederst viser hvor langt du er gjennom versene. Når den siste delen er ferdig, stopper avspillingen og går tilbake til starten.

Bruk **Blank** for å skjule ordene (klikk på skjermen eller trykk **B** for å vise dem igjen), **Contrast** for en skjerm med høy kontrast, og **Fullscreen** for å fylle skjermen. Klikk på **Put this on the TV** for tre raske trinn: koble til en HDMI-kabel eller cast hele skjermen, trykk **F** for fullskjerm, og speil skjermen.

:::tip
Tastatursnarveier: **Space** spill av/pause, **← →** flytt én linje, **↑ ↓** flytt én del, **B** tom skjerm, **H** kontrast, **F** fullskjerm, **Esc** lukker et åpent panel eller går tilbake til sangen. Klikk på **Show keys** eller **Hide keys** nederst på skjermen for å vise eller skjule forklaringen. Se [Tastatursnarveier](./keyboard-shortcuts.md).
:::

:::info
Hvis en sang ikke har tidsstempel for ordene, fordeler Led tilbedelse teksten jevnt utover melodien, slik at **▶ Play** fortsatt fungerer; utheving av ordene blir da omtrentlig. Sanger med alternativet **Word-by-word highlighting** under fanen About & rights følger musikken nøyaktig.
:::

## Projisere tekster {#projecting-lyrics}

**Åpne projektor** viser én del av sangteksten om gangen, og du blar gjennom dem manuelt. Bruk den når du har levende musikere.

1. På sangsiden finner du panelet **Projisering** og klikker på **Åpne projektor**.
2. Trykk **F** eller klikk på **Fullskjerm** for å fylle skjermen.
3. Klikk på skjermen, eller trykk **Space**, **→**, **↓** eller **Page Down**, for å gå til neste lysbilde. Trykk **←**, **↑**, **Page Up** eller **Backspace** for å gå tilbake. **Home** og **End** hopper til første og siste lysbilde. Klikk på et delnavn nederst for å hoppe direkte til det.
4. Trykk **B** (eller **.**) for å tømme skjermen og **H** for høy kontrast.
5. Trykk **Esc** (eller klikk på **← Back to song**) når du er ferdig.

Den nederste linjen viser gjeldende del, antall lysbilder (for eksempel **3 / 7**) og **Next:** med navnet på neste del. Sangens kreditering vises også på skjermen.

## Eksportere lysbilder {#exporting-slides}

Panelet **Projisering** på sangsiden har en knapp for hvert verktøy. Klikk på en knapp for å laste ned sangen:

| Knapp | Hva du får | Slik henter du den inn |
| --- | --- | --- |
| **FreeShow** | En `.show`-fil | I [FreeShow](https://freeshow.app) bruker du **Import** og velger **FreeShow** |
| **PowerPoint** | Et `.pptx`-dokument med hvit tekst på svart bakgrunn, én del per lysbilde | Åpne det i PowerPoint, Keynote eller LibreOffice |
| **OpenLP** | En OpenLyrics-fil (`.xml`) | I OpenLP bruker du **Songs**, deretter **Import**, og velger **OpenLyrics** |
| **ProPresenter** | En vanlig `.txt`-fil med et delnavn før hvert lysbilde | I ProPresenter bruker du **File**, deretter **Import**, deretter **File…** |
| **OnSong / PCO** | Kopierer sangen til utklippstavlen som ChordPro-tekst, med delene som `Verse 1:`-linjer | Lim inn i OnSong eller Planning Center |

Hver eksport er bygget fra samme lysbildemodell som webprojektoren, så det du ser i **Open projector** er det filen inneholder. Akkorder fjernes, og spilleanvisninger som **(2x)** eller **Repeat** utelates. Det siste lysbildet har sangens kreditering og lisensinformasjon. FreeShow- og OpenLyrics-filene inneholder også tittel, forfatter, opphavsrett og CCLI-nummer som metadata.

Merknaden under knappene forteller hvordan lysbildene er delt opp. Hvis sangen har et godkjent skjema for strofer, følger lysbildene dette; ellers følger lysbildene strofene slik de er skrevet.

:::info
Eksporter fra sangsiden bruker sangens opprinnelige tonart og standard rekkefølge for delene. For å eksportere i tonarten du har valgt, med delene du vil ha, og for flere sanger samtidig, lager du en [tjenesteplan](./service-plans.md) og bruker eksportknappene der.
:::

## Legge til WorshipCommons-sanger i B1

Hvis menigheten planlegger gudstjenester i B1 Admin, trenger du ikke laste ned noe. Sanger fra WorshipCommons som er klare til søndag, vises i søket etter sanger i B1 Admin under **WorshipCommons — gratis**. Klikk på en sang for å legge den til i sangbiblioteket ditt, med en lenke tilbake til sangens side på WorshipCommons.

Se [Sanger i B1 Admin](../b1-admin/serving/songs.md#free-songs-from-worshipcommons) for fremgangsmåten.

## Relaterte artikler

- [Sangsiden](./song-page.md) -- Angi tonearten, skriv ut et akkordark og øv
- [Tjenesteplaner](./service-plans.md) -- Planlegg, del og eksporter et helt sett
- [Tastatursnarveier](./keyboard-shortcuts.md) -- Alle taster for Led tilbedelse, projektoren og scenemodus
- [Sanger i B1 Admin](../b1-admin/serving/songs.md) -- Administrer menighetens sangbibliotek

---
title: "Live-innsjekking"
description: "Overvåk innsjekking under en gudstjeneste i B1 Admin: følg romtellinger og bemanning, pipe foreldre, flytt barn mellom rom, gå gjennom henteregistreringer, skriv ut evakueringsliste og administrer registrerte innsjekkingsstasjoner."
---

# Live-innsjekking

<div class="article-intro">

**Live-innsjekking** er overvåkningspunktet for en gudstjeneste som pågår. Det viser hvert rom med antall personer, kapasitet og frivilligbemanning for én gudstjeneste, oppdatert hvert 15. sekund, og lar ansatte pipe en forelder, flytte et barn til et annet rom, rette innsjekkingstype, sende en nødkringkasting, gå gjennom dagens hentinger og skrive ut en evakueringsliste. Fanen **Stasjoner** administrerer innsjekkingsnettbrettene som er registrert for menigheten din.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp dine [tjenester, gudstjenestetider og rom](setup.md) og dine [innsjekkingskiosker](check-in.md)
- For å åpne Live-innsjekking trenger du **Vis personer** og **Vis oppmøte** eller **Rediger oppmøte**. Paging, romflytting, retting av type og nødkringkasting krever **Rediger oppmøte**. Fanen **Stasjoner** krever **Rediger kirkeinnstillinger**. Se [Roller og tillatelser](../settings/roles-permissions.md)
- Paging og nødkringkasting krever en tilkoblet tjeneste for tekstmeldinger -- se [Side-en-forelder og nødkringkasting](checkin-safety.md#page-a-parent-and-emergency-broadcast)

</div>

## Åpne Live-innsjekking {#opening-live-check-in}

1. Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **Personer**, og klikk **Oppmøte**.
2. Klikk **Live-innsjekking** i venstre kolonne.
3. Velg gudstjenesten i nedtrekkslisten **Tjeneste**. Tjenester med en menighetsenhet viser den etter navnet (for eksempel "Søndag formiddag · Nord-menigheten"). Den første tjenesten er valgt når siden åpnes.

Linjen ved siden av nedtrekkslisten viser når dataene sist ble **oppdatert**. Siden oppdaterer seg selv hvert 15. sekund; klikk **Oppdater** for å oppdatere den med en gang. Klikk tilbakelenken **Oppmøte** for å gå tilbake til ukesoppsummeringen.

Fanene øverst på siden er **Rom**, **Nylige familier**, **Henteoversikt**, **Evakueringsliste** og **Stasjoner**. Alle faner unntatt **Stasjoner** viser bare den valgte gudstjenesten, for i dag.

:::warning
Hvis siden ikke kan laste, viser den **Oppmøte utilgjengelig. Oppdater før du bruker denne listen.** Stol ikke på en gammel liste under en nødsituasjon -- klikk **Oppdater** eller bruk din papirkopi.
:::

## Rom {#rooms}

Fanen **Rom** åpner med antall personer som er **til stede** (alle som er innsjekket til gudstjenesten og ikke enda hentet, hver telt én gang) og en brikke med antall **frivillige**. Under dette er det et kort for hvert rom som er planlagt for gudstjenesten:

- **N her** -- personer i dette rommet for den valgte gudstjenesten som ikke er hentet.
- **Stengt**, **Fullt**, **N plasser igjen** eller **Ingen grense** -- rommets status i forhold til [kapasiteten](checkin-safety.md#room-capacity-and-closing-a-room). En stolpe fylles etter hvert som rommet nærmer seg kapasitet, og blir rød når det er fullt.
- En bemanningslinje som "14 totalt / 15 · 2 frivillige · 1:5 · Trenger 1 til". **Totalt** teller alle som er innsjekket til rommet i dag på tvers av alle gudstjenester, som er det kapasitetsgrensen bruker. **1:5** er rommets [frivilligforhold](checkin-safety.md#volunteer-ratios), og **Trenger N til** vises i rødt når rommet mangler frivillige i forhold til forholdstallet eller minimumsantallet.

Klikk på et romkort for å se listen over personer. Skriv i **Finn en person** for å filtrere etter navn, klikk **Gruppeinnstillinger** for å åpne rommets gruppe, eller klikk **Alle rom** for å gå tilbake.

Hver personrad viser navn, rom og gudstjenestetid, innsjekkingstype og innsjekkingstidspunkt. Personer med **Rediger oppmøte** ser også tre knapper på hver rad: **Pip forelder**, **Flytt rom** og **Korriger type**.

### Pipe en forelder {#paging-a-parent}

1. Klikk **Pip forelder** på barnets rad.
2. Skriv en **Melding** (opptil 480 tegn). Meldingen går til de kvalifiserte voksne i barnets husstand.
3. Klikk **Send pip**.

Et notat øverst på siden viser resultatet, for eksempel "Sendt til 2 telefoner · 0 mislyktes · 1 hoppet over". Personer som har reservert seg mot tekstmeldinger eller mangler mobilnummer, hoppes over. Hvis siden viser **Levering ikke bekreftet. Sjekk status for tekstmeldinger før du sender på nytt.**, må du sjekke hos tjenesteleverandøren for tekstmeldinger før du sender på nytt, slik at foreldre ikke får dobbeltmeldinger.

### Flytte et barn til et annet rom {#moving-a-child-to-another-room}

1. Klikk **Flytt rom** på personens rad.
2. Hvis personen er innsjekket til mer enn én gudstjenestetid, velg hvilken du vil endre under **Nåværende rom**.
3. Velg **Destinasjon**. Bare rom som samles til samme gudstjenestetid vises; rom merket **Stengt** eller **Fullt** kan ikke velges.
4. Sjekk barnets alder og klassetrinn mot destinasjonsrommet, og klikk deretter **Bekreft flytting**.

Flyttingen beholder den opprinnelige innsjekkingen og hentekoden. Siden bekrefter med **Rom oppdatert. Skriv ut den korrigerte etiketten på stasjonen på nytt.** -- skriv ut barnets etiketter på nytt fra en stasjon for Assistert innsjekking eller Utsjekking (se [Skrive ut etiketter på nytt](../../b1-checkin/check-in/checking-out.md#reprinting-labels)).

Serveren kontrollerer destinasjonens kapasitet og frivilligbemanning på nytt før lagring. Hvis rommet ble fullt eller ville mangle frivillige, viser dialogen **Endring ikke bekreftet. Oppdater listen og kontroller kapasitet og bemanning.** og ingenting endres.

### Korrigere en innsjekkingstype {#correcting-a-check-in-type}

Hvis noen ble innsjekket med feil [type](checkin-safety.md#check-in-types) -- for eksempel en frivillig som ble innsjekket som medlem -- klikk **Korriger type**, velg riktig type (**medlem**, **gjest** eller **frivillig**) under **Korriger type**, og klikk **Lagre korrigering**. Typen påvirker rommets frivilligbemanning og gjesteantall.

Du kan bare endre personer som fortsatt er innsjekket. Hvis personen ble hentet mens dialogen var åpen, viser den **Dette besøket er ikke lenger aktivt.**

## Nødkringkasting {#emergency-broadcast}

Knappen **Nødkringkasting** øverst på siden (rød) sender tekstmelding til alle kvalifiserte voksne i husstander med aktive innsjekkinger for den valgte gudstjenesten. Den krever **Rediger oppmøte** og er bare tilgjengelig på fanene **Rom**, **Nylige familier** og **Evakueringsliste** mens noen er innsjekket.

1. Kontroller at riktig gudstjeneste er valgt i nedtrekkslisten **Tjeneste**.
2. Klikk **Nødkringkasting**.
3. Skriv **Meldingen** (opptil 480 tegn).
4. Skriv **SEND** i feltet **Skriv SEND for å bekrefte**. Knappen **Send kringkasting** er deaktivert til du gjør det.
5. Klikk **Send kringkasting**. Siden viser hvor mange telefoner som ble sendt til, hvor mange som mislyktes, og hvor mange som ble hoppet over.

:::warning
Bruk kringkastingen bare i ekte nødsituasjoner, for eksempel evakuering, nedstengning eller farlig vær. Den går til hver husstand der noen fortsatt er innsjekket til gudstjenesten.
:::

## Nylige familier {#recent-families}

Fanen **Nylige familier** lister alle som fortsatt er innsjekket til gudstjenesten, gruppert etter husstand, med de nyeste innsjekkingene først. Bruk **Finn en person** for å filtrere etter navn. De samme knappene **Pip forelder**, **Flytt rom** og **Korriger type** vises på hver rad.

## Henteoversikt {#pickup-history}

Fanen **Henteoversikt** lister alle som er hentet fra den valgte gudstjenesten, nyeste først. Hver rad legger til **Hentet av** med navnet på den voksne som hentet, og utsjekkingstidspunktet. Hentinger registrert med en overstyring fra personalet viser **OVERSTYRING:** før navnet (se [Bekrefte hvem som henter](../../b1-checkin/check-in/checking-out.md#verifying-who-is-picking-up)).

- Skriv i **Finn barn eller hentende voksen** for å søke etter barnets navn eller den voksnes navn.
- Velg en **Hentedato** for å se en tidligere dag. Listen slutter å oppdatere seg automatisk mens du ser på en valgt dato.

## Evakueringsliste {#evacuation-roster}

Fanen **Evakueringsliste** lister alle som er innsjekket til den valgte gudstjenesten og ikke er hentet, sortert etter rom og deretter etter navn, med hver persons rom, gudstjenestetid og innsjekkingstype. Overskriften viser antallet, for eksempel "42 personer · Søndag formiddag".

- Klikk **Frys listen** for å stoppe listen fra å endre seg mens du går gjennom den. Linjen ved siden av nedtrekkslisten **Tjeneste** endres til **Frosset**. Klikk **Gå tilbake til live** for å gå tilbake til den levende listen.
- Klikk **Skriv ut liste** for å skrive ut bare listen, med en avkrysningsboks ved siden av hvert navn og en overskrift som viser gudstjenesten, tidspunktet og antall personer.

Kontroller hver person mot det fysiske antallet på stedet. Listen gjelder bare den valgte gudstjenesten, så skriv ut én for hver gudstjeneste som pågår.

## Stasjoner {#stations}

Fanen **Stasjoner** vises for personer med **Rediger kirkeinnstillinger**. Den lister hvert innsjekkingsnettbrett som er [registrert som administrert stasjon](../../b1-checkin/getting-started/admin-settings.md#registering-a-managed-station) i B1 Checkin, med navn, modus (**Selvinnsjekking**, **Assistert innsjekking** eller **Utsjekking**), ID og tidspunktet for **Sist kontakt**. Listen oppdateres hvert 30. sekund. Hvis ingen nettbrett er registrert, viser den **Ingen registrerte stasjoner.**

- **Konfigurer** -- åpner **Konfigurer stasjon**, der du endrer **Stasjonsnavn** (opptil 60 tegn) og **Stasjonsmodus**. Klikk **Lagre**. Nettbrettet henter endringen neste gang det sjekker inn med serveren, omtrent hvert 15. sekund, og går tilbake til startskjermen for sin nye modus.
- **Tilbakekall** -- spør "Tilbakekalle *stasjonsnavn*?" og advarer om at **Denne enheten mister tilgang og må registreres på nytt.** Klikk **Tilbakekall tilgang**. Nettbrettet logger av neste gang det sjekker inn med serveren.

:::tip
Fullfør alle pågående innsjekkinger og tøm nettbrettets venteliste før du endrer en stasjons modus. Tilbakekall en stasjon når du pensjonerer eller erstatter nettbrettet -- å logge av på nettbrettet alene fjerner ikke registreringen.
:::

Hvis en endring ikke kan bekreftes, viser dialogen **Kunne ikke bekrefte endringen. Oppdater listen.**

## Relaterte artikler {#related-articles}

- [Oppmøte](index.md) -- ukesoppsummeringen og romlistene for **I dag**
- [Innsjekkingssikkerhet](checkin-safety.md) -- kapasiteter, frivilligforhold, innsjekkingstyper og personer som kan hente
- [Administratorinnstillinger og kioskPIN](../../b1-checkin/getting-started/admin-settings.md) -- stasjonsmodi og registrering av en stasjon på nettbrettet
- [Utsjekking og barnesikkerhet](../../b1-checkin/check-in/checking-out.md) -- kioskdelen av henting
- [Veiledning for barneinnsjekking](../guides/childrens-checkin.md)

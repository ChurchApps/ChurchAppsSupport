---
title: "Sanger"
description: "Administrer sangbiblioteket for lovsang i B1 Admin: søk etter og legg til sanger, legg til ChordPro-tekster og arrangementer, last opp øveopptak og akkordark som PDF, og eksporter sangbruk for CCLI."
---

# Sanger

<div class="article-intro">

Siden Sanger administrerer sangbiblioteket for lovsang. Hold alle sangdetaljer, tekster og arrangementer samlet på ett sted, slik at lovsangsteamet enkelt kan forberede seg til kommende gudstjenester og holde repertoaret konsekvent.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- I [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) i B1 Admin velger du **Tjeneste > Sanger** for å åpne siden Sanger
- Eventuelt kan du ha [gudstjenesteplanene](./plans.md) dine satt opp, slik at du kan koble sanger direkte inn i [gudstjenesterekkefølgen](./service-order.md)
- Å legge til, redigere, eksportere og slette sanger krever tillatelsen **Edit Content** i delen **Content** i en rolle (se [Roller og tillatelser](../settings/roles-permissions.md)); alle andre kan bla i biblioteket og åpne sanger skrivebeskyttet

</div>

## Bla i sangbiblioteket ditt {#browsing-your-song-library}

Når du åpner siden **Sanger**, listes sangene dine i en tabell. Hver rad viser sangens miniatyrbilde, tittel, artist, varighet og kategori (hvis den har en). Bruk sidekontrollene under listen for å gå gjennom et stort bibliotek (10, 25 eller 50 sanger per side), eller søk for å finne det du trenger.

## Søke etter sanger {#searching-for-songs}

1. Klikk i boksen **Søk i sanger** øverst på siden Sanger.
2. Skriv inn en sangs **tittel** eller **artist**.
3. Listen filtreres mens du skriver, og viser treff fra biblioteket ditt og hvor mange som traff. Klikk på **Tøm** for å vise alle sangene igjen.

### Filtrere etter kategori {#filtering-by-category}

Når noen sang har en [kategori](#song-categories), vises en rad med kategori-brikker under søkefeltet. Klikk på en kategori for å liste bare sangene i den, eller på **All** for å vise alle sangene igjen. De fem mest brukte kategoriene får hver sin brikke; de andre ligger under **More categories**. Kategorifilteret virker sammen med søkefeltet, og **Tøm** nullstiller begge.

## Legge til en sang {#adding-a-song}

1. Klikk på **Legg til sang** øverst på siden Sanger.
2. Under **Søk etter en sang** skriver du inn **tittel eller artist** og trykker **Enter** (eller klikker på søkeikonet). Resultatene kommer fra PraiseCharts-katalogen (dialogen viser **Powered by: PraiseCharts**) og kan suppleres med en seksjon **WorshipCommons — gratis** (se nedenfor).
3. Klikk på sangen du vil ha. B1 legger den til i biblioteket ditt med tittel, artist, tonart og lengde fylt ut, oppretter et første arrangement kalt **(Default)** med tonarten **Default** i sangens tonart, og åpner sangens side.
4. Hvis sangen ikke står i listen, klikker du på **Opprett manuelt**, skriver inn **Song Title** og **Artist** i skjemaet **Create Song**, og klikker på **Save**. Du kan fylle inn resten av detaljene på sangens side.

:::info
Å legge til en sang som allerede er i biblioteket ditt, åpner den eksisterende sangen i stedet for å lage en duplikat.
:::

:::tip
Etter at du har lagt til en sang, klikker du på den for å gjennomgå og oppdatere detaljene, legge til arrangementer, eller koble til eksterne lenker, for eksempel YouTube-videoer eller akkordark.
:::

### Gratis sanger fra WorshipCommons {#free-songs-from-worshipcommons}

Søkeresultatene dine kan også inneholde en seksjon **WorshipCommons — gratis** ved siden av de vanlige resultatene. Dette er publiserte sanger fra [WorshipCommons](https://worshipcommons.org), lisensiert for bruk i gudstjeneste. Opptil 20 vises, med treff i tittelen først. Hvert resultat viser en gjennomgangsmerkelapp, som **Sunday-ready**, og et lisensmerke — **Gratis til gudstjeneste** eller **Offentlig domene** — slik at du kjenner vilkårene før du legger det til.

- Klikk på et WorshipCommons-resultat for å legge det til i biblioteket ditt, akkurat som et vanlig søkeresultat. Ordene, akkordene og kreditteringene kopieres inn i arrangementet, og sangen får en ekstern lenke **WorshipCommons** tilbake til oppføringen sin. Kan notasjonen ikke leses, legges ingenting til, og du ser «This song could not be added. Please try again.»
- Klikk på **Vis på WorshipCommons** for å åpne den opprinnelige oppføringen i en ny fane.
- Hvis du følger en lenke fra WorshipCommons inn i B1 Admin for å legge til en sang, åpner siden **Songs** søkedialogen med bare den sangen i. Når lenken angir en tonart, viser resultatet den tonarten, slik at du kan kontrollere den før du klikker på sangen for å legge den til, og arrangementet legges til i den tonarten. Ingenting legges til før du klikker på den.

Merket forteller deg hvor komplett materialet til en sang er. Ikke alle sanger er **Sunday-ready**, så sjekk ordene og akkordene til de andre før du bruker dem.

For å bla i hele WorshipCommons-biblioteket, skrive ut noter eller eksportere lysbilder, se [WorshipCommons-dokumentasjonen](../../worship-commons/index.md).

## Slette sanger {#deleting-songs}

Kryss av i boksen ved siden av én eller flere sanger (eller boksen i overskriften for å velge alle sangene på den gjeldende siden), klikk deretter på **Slett valgte** i linjen som dukker opp, og bekreft. Klikk på **Tøm** for å fjerne valget. Å slette en sang fjerner arrangementene, tonartene og de opplastede filene; planer som brukte den, beholder sangens navn i gudstjenesterekkefølgen sin, men mister koblingen til akkordarket.

## Eksportere sangene dine {#exporting-your-songs}

To eksporter øverst på siden Sanger laster ned regneark (CSV-filer). Du trenger tillatelse til å redigere sanger for å se dem.

- **Export** laster ned hele sangbiblioteket ditt, med hver sangs **Title**, **Artist**, **CCLI number**, **CCLI link** og **Keys**.
- **Export song usage** lister sangene som er brukt i planene dine over et datointervall, til CCLI-rapporten din:
  1. Klikk på **Export song usage**.
  2. Angi **Start date** og **End date**. Intervallet starter som de siste seks månedene.
  3. Klikk på **Export CSV**.

  Filen lister hver sangs **Title**, **Artist**, **CCLI number**, **Times used** og **Plan dates**. Hvis ingen sanger ble brukt i planer i det intervallet, sier dialogen det i stedet for å laste ned en tom fil.

:::tip
CCLI-nummeret kommer fra sangens **CCLI**-lenke. Legg til en CCLI-lenke for hver sang (se [Eksterne lenker](#external-links) nedenfor), slik at sangbruksrapporten er klar til å kopieres inn i CCLI. En sang telles én gang per plan den står på, selv om den ble sunget i flere gudstjenestetider, og sanger hvis tonart er slettet siden, vises fortsatt under navnet de hadde på planen.
:::

## Vise og redigere en sang {#viewing-and-editing-a-song}

Klikk på tittelen til en sang for å åpne detaljsiden. Sangens tittel, artist og detaljer som album, tonart, lengde, BPM, takt og språk vises til venstre, sammen med arrangementene og de eksterne lenkene. Det valgte arrangementet, med tekster og tonarter, fyller resten av siden. Herfra kan du:

- **Redigere sangdetaljer** -- Klikk på **Rediger** for å endre **Album**, **Language**, **Release Date**, **BPM**, **Key** og lengden i **Seconds**, og klikk deretter på **Save**. Tittelen og artisten kommer fra katalogoppføringen sangen ble lagt til fra, og kan ikke endres her; for å rette en feil tittel legger du til sangen på nytt fra riktig katalogoppføring (eller med **Opprett manuelt**), og sletter denne. Klikk på **Ferdig** for å forlate redigeringsvisningen. For å fjerne sangen fra biblioteket ditt, klikker du på **Rediger** og deretter **Slett sang**.
- **Angi en kategori** -- Klikk på **Rediger**, og skriv inn eller velg en kategori i kortet **Category**, for eksempel «Sunday», «Christmas» eller «Youth» (opptil 50 tegn), og klikk på **Save**. Listen foreslår kategoriene menigheten din allerede bruker. Tøm boksen og lagre for å fjerne kategorien. Se [Sangkategorier](#song-categories).
- **Administrere arrangementer** -- Hver sang kan ha flere arrangementer (for eksempel ulike tonarter eller versjoner). Klikk på **Legg til arrangement** for å opprette ett som heter «New Arrangement» med tonarten **Default** i sangens tonart, og klikk på et arrangements navn under **Arrangementer** for å åpne det. For å starte et nytt arrangement fra et eksisterende, klikker du på **Duplicate** ved siden av arrangementets navn (se [Duplisere et arrangement](#duplicating-an-arrangement)).
- **Legge til tekster** -- Klikk på **Rediger** ved siden av arrangementets navn for å endre **Arrangement Name**, **BPM**, **Meter**, **Length** (i sekunder), **Sequence** og **Lyrics**. Skriv inn tekstene med ChordPro-notasjon (for eksempel `[G]Amazing grace`, med seksjonsoverskrifter som `[Verse 1]`). En direkte forhåndsvisning ved siden av redigeringsverktøyet viser det formaterte akkordarket mens du skriver, slik at du ser nøyaktig hva teamet ditt vil se. Det samme skjemaet har en knapp **Delete** som fjerner arrangementet.
- **Set the key** -- Angi musikalsk tonart for hvert arrangement med **tonartvelgeren** over teksten. Velgeren lister tonartene slik musikere vanligvis skriver dem (C, Db, D, Eb, E, F, F#, G, Ab, A, Bb, B). Når sangens tonart er moll (for eksempel **Am** eller **F#m**), lister velgeren molltonarter i stedet (Cm, C#m, Dm, Ebm, Em, Fm, F#m, Gm, G#m, Am, Bbm, Bm), slik at en mollsang forblir moll når du endrer tonarten. Når du endrer tonart, transponeres de viste akkordene med en gang, både på arrangementsiden og når sangen åpnes fra en gudstjenesteplan, slik at teamet ditt alltid ser akkorder i den tonarten de faktisk spiller i. Akkordene skrives i samsvar med tonarten: tonarter med b, som Bb eller Eb (og molltonarter som Dm, Gm eller Cm), viser akkordnavn med b (Bb, Eb, Ab) i stedet for kryss. Utvidede akkorder som **C6/9** følger resten av noten. Velgeren vises bare når sangen har en tonart lagret i detaljene sine.
- **Legge til eksterne lenker** -- Se [Eksterne lenker](#external-links) nedenfor. Lenker til akkordark eller noter som ligger andre steder, legges under en tonart i stedet (se **Administrere tonarter**).
- **Administrere tonarter** -- Under **Keys** klikker du på **Add key** for å legge til en tonart arrangementet spilles i: skriv inn **Key Signature** og en valgfri **Label (optional)**, for eksempel «Johns tonart», og klikk på **Save**. Tonarter vises som faner med etiketten og tonarten (for eksempel «Default · G»). Velg en tonart og klikk på **Edit** ved siden av overskriften **Keys** for å endre eller slette den, eller klikk på **Add Files** for å **Import files from PraiseCharts**, **Add external link** for den tonarten (for eksempel et akkordark i den tonarten), eller **Upload Audio or Chart PDF**.

### Sangkategorier {#song-categories}

Kategorier lar deg sortere biblioteket i grupper som «Sunday», «Christmas», «Hymns» eller «Youth». Hver sang kan ha én kategori. Den vises i sangens detaljer på siden, og ved siden av artisten og lengden i sangslisten, og du kan [filtrere listen etter kategori](#filtering-by-category). Kategorier hører til menighetens egen kopi av sangen, så de endrer ikke sangens katalogdetaljer. Det finnes ingen egen liste å sette opp: en kategori finnes så lenge minst én sang bruker den.

### Eksterne lenker {#external-links}

Eksterne lenker peker teamet ditt til sangen hos strømme- og lisenstjenester. De hører til sangen (ikke til ett arrangement) og vises som logobrikker under **External Links** på sangens side.

1. Klikk på **Rediger** ved siden av **External Links** (eller **Add First Link** når sangen ikke har noen).
2. Klikk på ikonet **+**, velg **Service** -- **Apple**, **CCLI**, **Genius**, **Hymnary**, **MusicBrainz**, **Spotify** eller **YouTube** -- og lim inn tjenestens **Id** for sangen. Plassholderen viser hvordan Id-en ser ut: et CCLI-sangnummer som `6016351`, en YouTube-video-ID som `XtwIT8JjddM`, en Spotify-spor-ID, slutten av en Apple Music-albumadresse, og så videre. B1 bygger den fullstendige lenken fra tjenesten og Id-en.
3. Klikk på **Save**. Klikk på navnet på en eksisterende lenkes tjeneste for å endre eller **Delete** den.
4. Klikk på haken (**Done**) for å gå tilbake til sangen.

En sang lagt til fra PraiseCharts får også en **PraiseCharts**-brikke automatisk. **CCLI**-lenken er spesiell: Id-en er sangens CCLI-nummer, som [eksportene](#exporting-your-songs) bruker til CCLI-rapporten din.

### Importere fra PraiseCharts {#importing-from-praisecharts}

Sanger lagt til fra PraiseCharts-katalogen kan hente PraiseCharts' egne akkordark, tekster og lyd:

- **Tekster** -- når et arrangement ikke har tekster ennå, og sangen kom fra PraiseCharts, spør et banner over teksten *«Would you like to import the text lyrics from PraiseCharts?»*. Klikk på **Import** for å fylle arrangementets tekster med sangens seksjoner (du kan deretter legge til akkorder med ChordPro-notasjon).
- **Akkordark og lyd** -- velg en tonart og velg **Add Files > Import files from PraiseCharts**. Dialogen **Add Products from PraiseCharts** lister produktene som finnes for den tonarten -- akkordark, leadark, vokalark, øvespor og så videre -- med filtype og pris ved siden av. Utvid en pakke for å se hva den inneholder. Klikk på **Download** for produkter du allerede eier, **Free** for gratis, eller prisknappen for å kjøpe ett; kjøp åpner PraiseCharts i et popup-vindu, og listen oppdateres når du kommer tilbake. Klikk på **Close** når du er ferdig.
- Alt du har lastet ned for en tonart vises deretter under **Available Downloads** på den tonartens fane, i sangdialogen på planer, og under **Files** når teamet ditt åpner sangen fra en plan i medlemsappen.

:::info
PraiseCharts-produkter er knyttet til din egen PraiseCharts-konto. Hvis dialogen sier *«You do not have a linked PraiseCharts account»*, følger du lenken **profile** i den og kobler til PraiseCharts-påloggingen din under [profilen din](../profile/managing-profile.md) først.
:::

## Arrangementer {#arrangements}

Et arrangement representerer en bestemt versjon av en sang — for eksempel en raskere moderne versjon kontra et roligere akustisk opptak, eller samme sang i en annen tonart for et annet team. Hvert arrangement av samme sang deler sangtittel og artist, men har sine egne uavhengige innstillinger:

- **Tonart** — tonarten arrangementet fremføres i
- **BPM** — tempo i slag per minutt
- **Lengde** — varighet i sekunder
- **Takt** — taktart (f.eks. 4/4, 3/4, 6/8)
- **Rekkefølge** — akkord- og seksjonsstrukturen (f.eks. Intro → Vers → Refreng → Bro)
- **Tekster** — for visning eller projisering
- **Eksterne lenker** — akkordark, YouTube-innspillinger, noter eller andre ressurser

Når du legger til en sang i en [gudstjenesterekkefølge](./service-order.md), kan du velge hvilket arrangement som skal brukes for den bestemte gudstjenesten, slik at teamet ditt alltid øver på og spiller riktig versjon.

### Duplisere et arrangement {#duplicating-an-arrangement}

For å lage en ny versjon av et arrangement uten å skrive det av på nytt, åpner du arrangementet og klikker på **Duplicate** ved siden av navnet. B1 lager et nytt arrangement av samme sang, oppkalt etter originalen med «(copy)» lagt til (eller «(copy 2)» og så videre hvis navnet er tatt), og åpner det. Kopien får originalens BPM, takt, lengde, rekkefølge, tekster, tonarter og den enkelte tonartens eksterne lenker. Opplastede lydspor og akkord-PDF-er blir værende hos det opprinnelige arrangementet. Klikk på **Edit** for kopien for å gi den nytt navn og gjøre endringene dine.

### Øveopptak og akkord-PDF-er {#rehearsal-audio-and-chart-pdfs}

Lovsangsadministratorer kan legge til et øvespor med lyd eller et akkordark som PDF på et arrangement, slik at teamet kan lytte og lese i forkant av øvingen:

1. Åpne sangen og velg arrangementet.
2. Under **Keys** velger du en tonart (klikk på **Add key** først hvis arrangementet ikke har noen), klikker på **Add Files**, og velger **Upload Audio or Chart PDF**.
3. Velg en MP3-, M4A- eller AAC-lydfil (opptil 25 MB — WAV godtas ikke, for å holde lagringsbruken i sjakk), eller et akkordark som PDF (opptil 4 MB).
4. Klikk på **Save**.

Lydspor spilles av direkte der arrangementet vises — på arrangementsiden i B1 Admin, og i gudstjenesteplanen når et teammedlem åpner sangen i B1.church-medlemsportalen. Planelementer med lyd viser et nodeikon i stedet for et miniatyrbilde.

Akkord-PDF-er listes under **Chart PDFs** i panelet **Keys**. Klikk på en for å åpne den i en ny fane, eller klikk på søppelbøtteikonet for å slette den. Teammedlemmer ser akkordarket under **Files** når de åpner sangen fra en plan i medlemsportalen (se [Vise sangtekster og akkorder](../../b1-church/plans/service-order.md#viewing-song-lyrics-and-chords)).

Opplastede filer hører til arrangementet, ikke til én tonart, så de vises på hver tonartfane. Å slette arrangementet fjerner også de opplastede filene.

:::info
Hvis opplastingen avvises, forteller meldingen deg hvorfor: filen er ikke en støttet type, **This file is not a valid PDF.**, eller **PDF is too large. Maximum size is 4 MB.**
:::

For å skrive ut akkordarket for hver sang sammen med planen, kryss av for **Include chord charts** når du skriver ut (se [Skrive ut planer](./plans.md#printing-plans)).

:::info
Sanger fra biblioteket ditt kan legges direkte til en [gudstjenesterekkefølge](./service-order.md) i en plan, og kobler sangdetaljene og det valgte arrangementet til den bestemte gudstjenesten.
:::

## Neste steg {#next-steps}

- Legg til sanger i [gudstjenesterekkefølgen](./service-order.md) når du bygger ut en [gudstjenesteplan](./plans.md)
- Skriv ut akkordark for alle sangene i en plan med [Skrive ut planer](./plans.md#printing-plans)
- Koordiner med lovsangsteamet ditt ved hjelp av [oppgaver](./tasks.md) for sangforberedelser og øving

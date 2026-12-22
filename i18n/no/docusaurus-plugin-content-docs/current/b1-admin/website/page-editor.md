---
title: "Bruke sideeditoren"
description: "Bygg nettsider i B1 Admins sideeditor: legg til seksjoner og elementer, stil dem, forhåndsvis på mobil, publiser utkast, og bruk angre og redigeringshistorikk."
---

# Bruke sideeditoren

<div class="article-intro">

Sideeditoren i B1 er en visuell dra-og-slipp-bygger som lar deg designe sidene på menighetens nettsted uten å skrive kode. Du kan legge til seksjoner og innholdsblokker, tilpasse stiler, forhåndsvise arbeidet ditt og angre endringer -- alt fra nettleseren din.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="m2B_JxmfFm4" title="Redigere sider og navigasjon i B1" next="Koble til et eget domene i B1" nextUrl="/docs/b1-admin/settings/custom-domain" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Fullfør [førstegangsoppsettet](./initial-setup.md) for å konfigurere nettstedet ditt
- Opprett minst én side i [Administrere sider](./managing-pages.md)
- Du trenger tillatelsen **content.edit** for å åpne editoren

</div>

## Åpne editoren {#opening-the-editor}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Nettside** og klikker på **Sider**.
2. Finn siden du vil redigere i tabellen Sider og klikk på **Rediger innhold**.

Editoren åpnes i fullskjermmodus med en live forhåndsvisning av siden din. Verktøylinjen øverst har, fra venstre mot høyre:

- **Avslutt** -- forlater editoren og åpner sidens [forhåndsvisning](./managing-pages.md#the-page-preview-screen) (eller listen over blokker når du redigerer en blokk).
- Etiketten **Page** eller **Block** med navnet, og for sider en statusbrikke: **Live on save**, **Published** eller **Unpublished changes** (se [Lagre og publisere](#saving-and-publishing)).
- **Angre** og **Gjør om**, og deretter lagringsstatusen: **Saving…**, **All changes saved** med hvor lenge siden, eller **Couldn't save**.
- **Publiser** (bare for sider), knappene for forhåndsvisning på **Desktop** og **Mobil**, og **Legg til innhold**.
- Ikonet **Sjekk tilgjengelighet**, som viser et antall når siden har problemer (se [Tilgjengelighetssjekkeren](./accessibility-checker.md)).
- Menyen **Mer** (⋮) med **View history**, **Discard unpublished changes** og **Turn off publishing** (begge bare på en publisert side), **Edit site footer** (åpner [bunnteksten din](./blocks.md#your-site-footer-is-a-block)), og **Help**.

Klikk på **Legg til innhold** for å åpne panelet **Legg til elementer** til venstre; klikk på en seksjon eller et element for å åpne innstillingene for det til høyre.

**Help** åpner **Page editor basics**, et kort kort med tips for å legge til, redigere og flytte innhold, angre og historikk, og hurtigtastene, pluss en lenke **Full documentation** til dette nettstedet.

Du kan også redigere på telefon eller annen smal skjerm (omtrent 900 piksler bred eller smalere). Der vises siden alltid i telefonoppsettet (bryteren **Desktop**/**Mobile** for forhåndsvisning er skjult), verktøylinjen bryter over flere linjer, og verktøylinjen for hver seksjon vises hele tiden i stedet for å dukke opp ved pekeren. Panelet **Add Elements** og innstillingspanelet fyller hver sin skjerm mens de er åpne; når du velger et element i **Add Elements**, lukkes panelet slik at du ser siden igjen, og **Esc** lukker det også.

:::info
Editoren vises alltid i lys modus, uavhengig av temainnstillingen i B1 Admin, og bruker overskrifts- og brødtekstskriftene du valgte i [Utseende](./appearance.md). Dette sikrer at forhåndsvisningen stemmer med hvordan siden din vil se ut for besøkende.
:::

## Sidestruktur: seksjoner og elementer {#page-structure-sections-and-elements}

Hver side er bygget av to nivåer:

- **Seksjoner** -- De øverste beholderne som deler siden inn i horisontale bånd (for eksempel en hovedseksjon, en innholdsblokk eller en bunnstripe). Hver side må ha minst én seksjon før du kan legge til innhold.
- **Elementer** -- De enkelte innholdsbitene som plasseres inne i en seksjon, for eksempel tekst, bilder, knapper, kort, skjemaer og kalendere.

### Legge til en seksjon {#adding-a-section}

1. På en tom side klikker du på **Add your first section** i boksen **This page is empty**. Ellers klikker du på **Legg til innhold** og drar **Seksjon** inn på siden, eller holder musepekeren mellom to seksjoner og klikker på **+**-knappen (**Legg til seksjon**) som dukker opp på linjen mellom dem.
2. I dialogen **Velg et seksjonsoppsett** velger du hvordan du vil starte:
   - **Fra en mal** -- klikk på et malkort for å sette det inn som en ferdigstilt, forhåndsutfylt seksjon. Bruk brikkene øverst (**All**, **Hero**, **About**, **Services**, **People**, **Media**, **Giving**, **Call to Action**) for å filtrere etter kategori. Malene er:
     - **Hero** -- **Centered Hero**, **Split Hero**, **Gradient Hero**
     - **About** -- **Welcome**, **About Us**, **Our Story**, **Testimony**
     - **Services** -- **Service Times**, **Find Us**
     - **People** -- **Meet the Team**, **Ministries**, **Browse Groups**, **Group List**, **FAQ**
     - **Media** -- **Latest Sermons**, **Watch Online**
     - **Giving** -- **Giving Banner**, **Ways to Give**
     - **Call to Action** -- **Call to Action**, **Connect**, **Photo Gallery**, **Verse Banner**
   - **Blank Section** -- en tom seksjon å bygge fra bunnen av. For å dele den i kolonner legger du til et **Rad**-element inni den.
3. Den nye seksjonen vises i forhåndsvisningen. Klikk på den for å velge den og konfigurere bakgrunn, farger og andre stilalternativer.

Når du holder musepekeren over en seksjon, vises verktøylinjen øverst til høyre: et dra-håndtak (**Drag to reorder**), **Seksjonsinnstillinger**, **Flytt seksjon opp**, **Flytt seksjon ned**, **Dupliser seksjon**, **Prøv et annet oppsett** og **Slett seksjon**. Ved å dobbeltklikke på en tom del av en seksjon åpnes innstillingene også.

### Bytte oppsett for en seksjon {#switching-a-sections-layout}

Har du allerede bygget en seksjon, men vil ha en annen struktur? Klikk på **Prøv et annet oppsett** på seksjonens verktøylinje. Dialogen **Switch Section Layout** viser det samme malgalleriet; velg ett, og de eksisterende overskriftene, tekstene, knappene og bildene dine helles inn i det nye oppsettet. Som dialogen advarer om: *Extra content that doesn't fit the new layout is dropped. Use undo to restore it.* Knappen tilbys bare for seksjoner som har innhold å ta med seg, og ikke for seksjoner fra [gjenbrukbare blokker](./blocks.md).

### Legge til elementer i en seksjon {#adding-elements-to-a-section}

1. Klikk på **Legg til innhold** for å åpne panelet **Legg til elementer**. Bruk **Søk i elementer** eller fanene (**Alle**, **Vanlige**, **Media**, **Menighet**, **Avansert** og **Blokker** når du har [gjenbrukbare blokker](./blocks.md)) for å finne et element.
2. Dra elementet inn i en seksjon i forhåndsvisningen (et mål **Drop here to add element** vises der det kan plasseres), eller velg et element på siden og klikk deretter på et kort for å legge det nye elementet rett etter det. Hold musepekeren over et kort for å lese beskrivelsen på én linje. Elementene er (se [Elementreferansen](./element-reference.md) for alle innstillingene til hvert av dem):
   - **Rad** -- Deler en seksjon i kolonner ved siden av hverandre
   - **Boks** -- Grupperer elementer sammen i en stilisert beholder
   - **Karusell** -- Blar gjennom et sett med lysbilder i full bredde
   - **Mellomrom** -- Legger til tomt vertikalt rom
   - **Tekst** -- Overskrifter, avsnitt og rik tekst
   - **Bilde** -- Last opp eller lenk til et bilde
   - **Knapplenke** -- En klikkbar knapp for oppfordring til handling
   - **Kort** -- Et bilde med tittel og beskrivelse
   - **Skjema** -- Bygg inn et [skjema](../forms/creating-forms.md) direkte på siden. Hvis skjemaet har et [overskriftsbilde](../forms/creating-forms.md#adding-a-header-photo), vises det over spørsmålene
   - **Kalender** -- Vis en arrangementskalender
   - **Utvidbar** -- Spørsmål og svar i form av trekkspillblokker
   - **Video** -- Bygg inn en video med URL
   - **Gruppeoversikt** -- En filtrerbar katalog over alle menighetens grupper med valgfritt søk, kategorifilter og etikettfilter. Dens **oppsett** kan være **Rutenett** (standard) eller **Rulling (automatisk)** -- se [Rulleoppsett](#scrolling-layouts)
   - **Gruppeliste** -- Fliser for de offentlige gruppene dine, eventuelt bare gruppene med en gitt etikett. Dens **oppsett** kan være **Rutenett** (standard; opptil tre fliser per rad) eller **Rulling (automatisk)** -- se [Rulleoppsett](#scrolling-layouts)
   - **Ikonfunksjon** -- Et ikon med tittel og kort beskrivelse, for fremhevinger av tjenester eller tiltak
   - **Galleri** -- Et rutenett med flere bilder eller et murverksoppsett
   - **Vitnesbyrd** -- Ett eller flere sitater med navn på forfatter, rolle og bilde
   - **Sosiale ikoner** -- Lenkede ikoner for menighetens profiler i sosiale medier: Facebook, Instagram, WhatsApp, YouTube, X, TikTok, Vimeo og Podcast. Fyll inn en lenke for hver du vil vise; for **WhatsApp** bruker du en `https://wa.me/`-lenke med nummeret ditt eller en invitasjonslenke til en gruppe
   - **Nedtelling** -- En timer som teller ned til en dato eller et ukentlig gudstjenestetidspunkt
   - **Statistikk** -- En rad med store tall og etiketter (medlemmer, år, menighetsenheter)
   - **Kampanjefremdrift** -- En live fremdriftslinje for en giving-kampanje, som viser totalt innsamlet beløp mot et fondsmål
   - **Stabsrutenett** -- Bildekort for medlemmene i en gruppe; gruppen må ha alternativet **offentlig liste** slått på
   - **Gudstjenestetider** -- Menighetsenhetenes gudstjenesteplan, hentet automatisk fra oppsettet for oppmøte
   - **Preken** -- Preken-biblioteket ditt, som en fullstendig nettleser eller et rutenett, en liste eller en fremhevet nyeste-oppsett
   - **Sted** -- Et innbygd kart sentrert på menighetens adresse
   - **Tabell** -- Et enkelt rutenett med rader og kolonner for tabelldata
   - **Tekst med bilde** -- Tekst og et bilde side om side
   - **Logo** -- Menighetens logo, hentet fra [Utseende](./appearance.md)
   - **Strøm** -- Din spiller for direktesending, innbygd direkte på siden
   - **Podcast** -- En liste over episoder hentet fra en ekstern podcast-RSS-feed-URL du oppgir, med innstillinger for hvor mange episoder som vises, og om datoer og beskrivelser skal vises. Hver episode på det live nettstedet har en lydspiller, en lenke for **Last ned** som lagrer episodens lydfil under episodetittelen, og en knapp **Share** som sender episodens side (eller lydfilen når feeden ikke har en sidelenke), og kopierer lenken der enheten ikke kan dele. Dette er for å vise frem en hvilken som helst podcast-feed på nettstedet ditt; for å publisere dine egne prekener som podcast, se [Administrere prekener](../sermons/managing-sermons.md#your-podcast-feed) i stedet
   - **Gave** -- Et fullstendig givingsskjema innbygd på siden
   - **Gavelenke** -- En knapp som åpner gavesiden din
   - **HTML** -- Din egen rå HTML, for avanserte bruksområder som å bygge inn en tredjepartswidget (se [Bruke HTML-elementet](#using-the-html-element))
   - **Innebygd side** -- Bygg inn en annen nettside via URL i en ramme
3. Konfigurer elementet ved hjelp av innstillingspanelet som vises.

### Bruke HTML-elementet {#using-the-html-element}

**HTML**-elementet har to bokser:

- **HTML-innhold** -- Markupen som skal vises på siden. Eventuelle `<script>`-tagger du legger inn her, kjøres på det live nettstedet ditt.
- **JavaScript (uten script-tagg)** -- Skriptkode som kjøres når siden lastes. Du kan også lime inn en leverandørs innbyggingskode her, med `<script>`-taggene inkludert, og den kjøres på det live nettstedet.

Hvis du limer inn bare en webadresse (for eksempel en bildelenke) i JavaScript-boksen, blir boksen rød med advarselen *«Dette er en webadresse, ikke JavaScript.»* En nakenadresse i den boksen gjør ingenting. For å vise et bilde bruker du et **Bilde**-element, eller legger `<img src="...">` i **HTML-innhold**.

### Bruke kalenderelementet {#using-the-calendar-element}

**Kalender**-elementet viser arrangementer fra en av kalenderne dine:

1. Under **Velg** velger du **Gruppekalender** (en gruppes arrangementer -- listen viser grupper du er medlem av) eller **Kuratert kalender** (en kalender du har laget under **Kalendere**; se [Kuratert kalender](../calendars/curated-calendar.md)).
2. Under **Velg kalender** velger du gruppen eller kalenderen.
3. Under **Visning** velger du hvordan den skal vises:
   - **Månedskalender** -- Et månedsrutenett besøkende kan bla gjennom. Hvert arrangement har farge etter gruppen det tilhører, slik at en gruppes arrangementer har samme farge i hver kalender. B1 velger fargene automatisk; det er ingenting å sette opp.
   - **Kommende arrangementer** -- Et rutenett med fliser for de neste kommende arrangementene (12 som standard; endre det med innstillingen **Number of Events**), der et gjentakende arrangement vises én gang på sin neste dato. Hver flis viser arrangementets bilde (eller tittelen på temaets mørke farge når det ikke har bilde), et datomerke, dag og tidspunkt, og første linje i beskrivelsen. En knapp for **Abonner** over flisene lar besøkende kopiere kalenderens ICS-lenke eller laste den ned. Det finnes en innstilling for **Oppsett** for denne visningen: **Rutenett** (standard) eller **Rulling (automatisk)**, som plasserer flisene i én rad som ruller av seg selv (se [Rulleoppsett](#scrolling-layouts)). For en **Kuratert kalender** slår du på innstillingen **Gruppemerke** for å vise hvert arrangements gruppenavn i øverste høyre hjørne av flisen, i gruppens kalenderfarge. Arrangementer fra arkiverte eller konfidensielle grupper får ikke merke.
4. For å vise bare noen av arrangementene skriver du inn en etikett under **Bare arrangementer med etikett** -- for eksempel `youth`. Bare arrangementer der **Etiketter** inneholder det ordet vises. La feltet stå tomt for å vise alle arrangementene. Etiketter settes på hvert arrangement; se [Legge til og redigere arrangementer](../calendars/creating-calendars.md#adding-and-editing-events).

I begge visningene åpner et klikk på et arrangement sin egen side på nettstedet ditt. Arrangementssiden viser bildet, tittelen, dato og klokkeslett og beskrivelsen, i tillegg til en boks med **Når** (inkludert gjentakelsesmønsteret for et gjentakende arrangement) og **Hvor** (rommene som er reservert for det). Den har også en knapp **Meld deg på dette arrangementet** når påmelding er slått på, og en lenke **Legg til i min kalender** som laster ned arrangementet som en kalenderfil. Siden er satt opp slik at søkemotorer kan vise arrangementets dato og detaljer i resultatene. Arrangementssider fra kuraterte kalendere som vises på sidene dine (for arrangementer de neste seks månedene), står også i nettstedkartet ditt, slik at søkemotorer kan finne dem.

### Rulleoppsett {#scrolling-layouts}

Oppsettet **Rulling (automatisk)** på **Gruppeoversikt**, **Gruppeliste** og visningen **Kommende arrangementer** i Kalender-elementet plasserer flisene i én rad i stedet for et rutenett. På telefon fyller hver flis raden; på datamaskin får to fliser plass ved siden av hverandre. Når det er flere fliser enn det som får plass, gjør raden følgende:

- Går videre én flis omtrent hvert fjerde sekund, og starter igjen fra første flis etter den siste.
- Stopper mens en besøkende holder musepekeren over, berører eller tabulerer seg inn i den, og fortsetter noen sekunder senere.
- Viser en rad med prikker under, én per flis, med prikken for gjeldende flis fylt ut. Besøkende kan klikke på en prikk for å hoppe til den flisen.

På enheter der redusert bevegelse er slått på, står raden stille, og besøkende sveiper eller ruller den selv. Hvis alle flisene får plass, beveger ikke raden seg, og det vises ingen prikker.

### Velge og ordne elementer {#selecting-and-arranging-elements}

Klikk på et element for å velge det. En tynn kontur markerer valget, en liten verktøylinje vises over det med **Duplicate**, **Move up**, **Move down** og **Delete**, og elementets innstillinger åpnes i panelet til høyre. Panelhodet viser en brødsmule over hvor elementet står -- for eksempel **Section > Row > Column > Image** -- og du kan klikke på hvilken som helst del av den for å hoppe til den seksjonen, raden eller kolonnen (panelet kaller en valgt kolonne en **Layout container**). Trykk **Esc** for å fjerne valget.

Mens et element er valgt, kan du også dra de små håndtakene på kantene for å endre avstanden direkte på siden: de blå håndtakene setter margin (plass utenfor elementet), og de oransje håndtakene setter padding (plass inni elementet). Et tooltip viser verdien mens du drar.

For å endre rekkefølgen drar du seksjoner eller elementer med håndtaket (seks prikker) for å flytte dem. Du kan dra elementer innenfor en seksjon eller flytte dem mellom seksjoner; mens du drar, vises målene **Scroll Up** og **Scroll Down** øverst og nederst på en lang side, slik at du kan nå resten av den. Å slette et element eller en seksjon ber deg bekrefte (**Delete element?** / **Delete section?**); begge kan angres med **Undo** rett etterpå.

### Hurtigtaster {#keyboard-shortcuts}

- **Ctrl+Z** / **Cmd+Z** -- Angre; **Ctrl+Shift+Z** (eller **Ctrl+Y**) / **Cmd+Shift+Z** -- Gjør om
- **Delete** eller **Backspace** -- slett det valgte elementet (etter bekreftelse)
- **Ctrl+D** / **Cmd+D** -- dupliser det valgte elementet
- **Alt+Opp** / **Alt+Ned** -- flytt det valgte elementet opp eller ned
- **Esc** -- fjern valget og lukk innstillingspanelet

Hurtigtastene ignoreres mens du skriver i en tekstboks, så de forstyrrer ikke redigeringen av innholdet.

## Stile siden din {#styling-your-page}

### Seksjonsstiler {#section-styles}

Klikk på en seksjon (eller på knappen **Seksjonsinnstillinger**) for å åpne panelet **Edit Section**. Du kan angi:

- **ID** -- et valgfritt ankernavn for seksjonen, for eksempel `staff`. Besøkende kan da hoppe rett dit med en lenke som `/about#staff`, og en navigasjonslenke kan peke dit på samme måte.
- **CSS class** -- valgfrie klassenavn for seksjonen, adskilt med mellomrom, som du kan style under **Egendefinert CSS** i [Utseende](./appearance.md#custom-css-and-javascript).
- **Current Colors** -- et eksempel viser seksjonens nåværende bakgrunns- og tekstfarger. Under fanen **Suggested** klikker du på en av kombinasjonene som er laget av [paletten](./appearance.md#color-palette) din; bare kombinasjoner med nok kontrast tilbys, og en passende lenkefarge velges for deg. Under fanen **Custom** setter du **Background Type** -- **Color** (en fargevelger, en rad med gråtoner, paletfargene dine, eller en skrevet verdi i **Background**), **Image** (**Select photo** fra galleriet ditt) eller **Youtube Video** (skriv inn **Youtube ID**) -- og velger **Heading Color**, **Text Color** og **Link Color** fra paletfargene dine. Med et bildebakgrunn klikker du på bildet for å sette **Focal Point** (delen som holdes synlig når bildet beskjæres), og bruker **Background Opacity** (0 til 1) og **Overlay Color** for å farge bildet slik at teksten forblir lesbar.
- **Visibility** -- **Hide on desktop** eller **Hide on mobile**.
- **Styles** -- overstyringer per seksjon for border, farge, skrift, høyde, linjehøyde, margin, padding og bredde, for **All**, **Desktop Only** eller **Mobile Only** (se [Stiler for én seksjon eller ett element](#styles-for-one-section-or-element)).
- **Animations** -- en **On Show Animation** og **On Show Speed** for når seksjonen scroller inn i synsfeltet (de samme valgene som for elementer; se [Animasjonsgruppen](./element-reference.md#animation-group)).
- **Shape Dividers** -- en **Top Divider** og **Bottom Divider**. Velg en **Shape** (**None**, **Wave**, **Waves**, **Slant**, **Curve**, **Triangle** eller **Peaks**), og deretter **Color**, en **Style** på **Filled shape** (standard, et helfarget bånd) eller **Lines** (kanten til formen tegnet som tynne linjer, med en **Accent line color** for den siste linjen), **Height** i piksler (standard 60) og **Flip Horizontally** for å speile den.

Klikk på **Save** for å lagre endringene, eller **Cancel** for å forkaste dem. Panelhodet har også **Duplicate** (lager en kopi av seksjonen under den) og **Convert To**, som kopierer seksjonen til en ny [gjenbrukbar seksjonsblokk](./blocks.md) etter at du har gitt blokken et navn. **Delete** fjerner seksjonen og alt i den.

En seksjon som er en plassert [seksjonsblokk](./blocks.md), viser bare en liste **Block** for å velge hvilken blokk som vises; rediger innholdet i blokken fra **Website > Blocks**.

### Elementinnstillinger {#element-settings}

Klikk på et hvilket som helst element for å åpne panelet **Edit Element**. De fleste elementer har tre grupper -- **Content** (elementets egne felt), **Style** (overstyringer for avstand, størrelse, kant, farge og skrift) og **Animation** -- pluss en gruppe **Advanced** med en boks for **CSS class**, og bryterne **Hide on desktop** og **Hide on mobile** øverst. Klikk **Save** for å beholde endringene. Alle elementenes **Content**-felt er listet i [Elementreferansen](./element-reference.md).

### Stiler for én seksjon eller ett element {#styles-for-one-section-or-element}

For mer finjustert kontroll åpner du panelet **Stiler** i innstillingene til en seksjon eller gruppen **Style** i innstillingene til et element, og klikker på **Legg til en stil** under **All**, **Desktop Only** eller **Mobile Only**. Velg en **Property** (for eksempel **Padding Top**, **Font Size**, **Background Color** eller **Text Shadow**), skriv inn en verdi og klikk **Update**; klikk på en eksisterende stil for å endre den, eller **Delete** for å fjerne den. Hver stil gjelder bare for den seksjonen eller det elementet, så den påvirker ikke resten av siden. Hele egenskapslisten finnes i [Elementreferansen](./element-reference.md#style-group).

:::tip
Hvis du trenger å bruke stiler på hele nettstedet ditt -- for eksempel en egendefinert skrift eller en global farge -- bruk innstillingene under [Utseende](./appearance.md) i stedet for egendefinert CSS på enkeltsider.
:::

## Forhåndsvise siden din {#previewing-your-page}

Bruk forhåndsvisningskontrollene i verktøylinjen for å sjekke hvordan siden ser ut i ulike skjermstørrelser:

- **Desktop** -- Visning i nettleser i full bredde
- **Mobil** -- Smal visning i telefonstørrelse

På telefon stables kolonnene i en rad oppå hverandre i full bredde, med mindre du setter en **mobilbredde** for dem i radens innstillinger. Lister med prekener og podcast-episoder stabler også teksten for hver episode under miniatyrbildet på telefon.

For å se den live siden akkurat slik besøkende ser den, gå tilbake til listen over sider og klikk på sidens sti. Den åpnes i en ny nettleserfane.

## Sjekke tilgjengelighet {#checking-accessibility}

Klikk på ikonet **Sjekk tilgjengelighet** i verktøylinjen (det viser et antall når problemer blir funnet) for å åpne panelet **Accessibility**, som lister bilder uten alternativ tekst, lav fargekontrast, overskrifter i feil rekkefølge og lenker uten tekst, gruppert etter seksjon med en knapp **Show in page** for hvert problem. Se [Tilgjengelighetssjekkeren](./accessibility-checker.md) for hver regel og hvordan du fikser den.

## Angre endringer {#undoing-changes}

Editoren holder automatisk oversikt over redigeringshistorikken din. Bruk knappene i verktøylinjen eller hurtigtastene for å navigere:

- **Angre** (Ctrl+Z / Cmd+Z) -- Tilbakefør den siste handlingen din
- **Gjør om** (Ctrl+Shift+Z eller Ctrl+Y / Cmd+Shift+Z) -- Utfør en angret handling på nytt

Du kan også hoppe tilbake til et tidligere punkt. Åpne menyen **Mer** (⋮) i verktøylinjen og klikk på **Vis historikk**. Dialogen **Redigeringshistorikk** lister hver endring med tidspunkt, og markerer der du er nå med **(gjeldende)**. Klikk på en oppføring (eller knappen **Gjenopprett til dette punktet**) for å sette siden tilbake slik den var på det tidspunktet.

:::info
Endringer som er gjort etter punktet du gjenopprettet, blir værende i historikken, slik at du kan bruke **Gjør om** eller velge en senere oppføring for å gå fremover igjen. Når du gjør en ny redigering, erstattes disse senere oppføringene av den.
:::

## Lagre og publisere {#saving-and-publishing}

Å flytte, duplisere og slette seksjoner og elementer, dra avstandshåndtak og legge til innhold lagres så snart du gjør det; endringer du gjør i et innstillingspanel lagres når du klikker på knappen **Save** i det. Statusindikatoren i verktøylinjen viser **Saving…** mens en lagring pågår, **All changes saved** (med hvor lenge siden) når alt er lagret, eller **Couldn't save** hvis en lagring mislyktes – sjekk da tilkoblingen og prøv endringen igjen.

### Utkast- og publiseringsstatus {#draft-and-published-state}

Sider kan ha en **publisert**-status, som styrer når besøkende ser endringene dine. Verktøylinjen viser en statusbrikke med gjeldende tilstand:

- **Live ved lagring** -- Siden bruker ikke en publiseringsarbeidsflyt. Hver lagret endring går live med en gang. Dette er standard for nye sider.
- **Upublisert endring** -- Siden har vært publisert før, men du har gjort endringer siden siste publisering. Besøkende ser fortsatt den sist publiserte versjonen.
- **Publisert** -- Siden er live, og det lagrede innholdet ditt samsvarer med det besøkende ser.

For å publisere endringene dine klikker du på knappen **Publiser** i verktøylinjen. Siden blir live med en gang.

For å gå tilbake til sist publiserte versjon uten å påvirke det besøkende ser, åpner du overløpsmenyen (⋮) og klikker på **Forkast upublisert endring**.

For å slutte å bruke publiseringsarbeidsflyten, åpner du overløpsmenyen og klikker på **Slå av publisering**. Redigeringer går da live med en gang igjen.

:::tip
Bruk utkast-/publiseringsarbeidsflyten når du vil forberede en side -- for eksempel til et kommende arrangement -- og bare gjøre den live i riktig øyeblikk. Bygg og forhåndsvis siden, og klikk deretter på Publiser når du er klar.
:::

## Relaterte artikler {#related-articles}

- [Elementreferansen](./element-reference.md) -- Alle elementer og hver av innstillingene deres
- [Tilgjengelighetssjekkeren](./accessibility-checker.md) -- Hva editoren sjekker, og hvordan du retter hvert problem
- [Gjenbrukbare blokker](./blocks.md) -- Lag innhold én gang og plasser det på mange sider
- [Administrere sider](./managing-pages.md) -- Lag sider, sett URL-er og administrer navigasjonen på nettstedet
- [Utseende](./appearance.md) -- Angi farger, skrifter og merkevare for hele nettstedet
- [Filer](./files.md) -- Last opp bilder og dokumenter til bruk i editoren
- [Lage skjemaer](../forms/creating-forms.md) -- Bygg skjemaer du kan bygge inn på sider

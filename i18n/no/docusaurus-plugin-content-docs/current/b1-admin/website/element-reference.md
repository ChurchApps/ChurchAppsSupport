---
title: "Elementreferanse"
description: "Hvert element i sideeditoren i B1 Admin med hver av innstillingene: oppsett, tekst, medier, menighetsdata, giving, skjemaer, kalendere og avanserte innbygginger."
---

# Elementreferanse

<div class="article-intro">

Elementer er byggeklossene du legger inn i en seksjon i [sideeditoren](./page-editor.md). Denne siden lister hvert element i panelet **Legg til elementer** og hver innstilling i gruppen **Content**, slik at du vet hva hvert felt gjør før du fyller det ut. Gruppene **Style** og **Animation** er like for de fleste elementer og beskrives én gang til slutt.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Content** (content.edit) for å åpne editoren
- Les [Bruke sideeditoren](./page-editor.md) først for hvordan du legger til, velger, flytter og stiler elementer
- Last opp bildene og dokumentene du planlegger å bruke under [Filer](./files.md); knappene **Select Photo** nedenfor åpner det samme galleriet. Fanen **Stock Photos** lar deg også søke etter gratis Pexels-bilder, og under **Website templates · AI-generated images** de tolv AI-genererte bildene som [nettstedsmalene](./site-templates.md) bruker (skriver du et søkeord, innsnevres også disse). Når du velger et søkt bilde eller et malbilde, åpnes beskjæringsverktøyet slik at du kan ramme det inn først.

</div>

## Hvordan elementinnstillinger fungerer

Klikk på et element for å velge det: en flytende verktøylinje vises over det, og innstillingene åpnes i panelet til høyre (dobbeltklikk åpner innstillingene også). Panelet har:

- **Synlighet:** brytere øverst -- **Hide on desktop** og **Hide on mobile** -- som skjuler elementet bare på den skjermstørrelsen.
- **Content** -- elementets egne felt, listet nedenfor for hvert element.
- **Style** -- overstyringer per element for avstand, størrelse, kant, farge og skrift (se [Style-gruppen](#style-group)).
- **Animation** -- en effekt som spilles av når elementet scroller inn i synsfeltet (se [Animasjonsgruppen](#animation-group)).
- **Advanced** -- en boks for **CSS class** (se [Avansert-gruppen](#advanced-group)).

Klikk **Save** nederst i panelet for å beholde endringene, eller **Cancel** for å forkaste dem. **Delete** fjerner elementet; lenken **Duplicate** i panelhodet lager en kopi rett etter det. Hvis du klikker på et annet element mens panelet har ulagrede endringer, spør editoren **Discard changes?** -- velg **Keep editing** eller **Discard**.

Felt merket «rich text» åpner en formateringsverktøylinje for overskrifter, fet og kursiv tekst, lister, lenker og justering. Alt du skriver der, lagres som HTML.

:::info
Panelet **Legg til elementer** sorterer elementene i faner: **Common** (oppsett- og innholdselementer), **Media**, **Church** (elementer som henter data fra resten av B1), og **Advanced**. **All** viser alt, og en fane **Blocks** vises når du har minst én [gjenbrukbar blokk](./blocks.md). Overskriftene nedenfor følger disse fanene.
:::

## Common: oppsettelementer

### Row

Deler en seksjon i kolonner ved siden av hverandre. Legg andre elementer inn i hver kolonne.

- **Common Options** -- **Halves** (to like kolonner), **Thirds**, **Quarters**, **Fifths** (fem like kolonner) eller **Custom**.
- **Custom** -- en tabell med én rad per kolonne. Hver kolonnes **Width** er i tolvtedeler av siden (**1 - 1/12th** til **12 - Full**). Klikk **Add Column** eller **Remove** for å endre antall kolonner. Breddene må summere seg til 12; tabellen viser **Total: 12/12** i grønt når de gjør det, og raden kan ikke lagres før de gjør det.
- **Make all columns the same width** -- vises sammen med **Custom**. Kryss av for å tegne alle kolonnene med samme bredde på desktop, uansett hvilke bredder du valgte. Det er nyttig for fem eller syv kolonner, som tolvtedeler ikke kan dele jevnt.
- **Preview** -- en fargelinje som viser de resulterende kolonnebreddene.
- **Show Mobile Sizes** -- åpner tabellen **Customize Mobile Layout**, med en **Mobile Width** for hver kolonne (**12 - whole** som standard, slik at kolonnene stables på telefoner). Mobilbreddene må ikke summere seg til 12; for eksempel sitter to kolonner satt til 6 ved siden av hverandre på en telefon.
- **Show Mobile Order** -- åpner tabellen **Customize Mobile Order**, der du gir hver kolonne en **Mobile Order**-posisjon, slik at for eksempel en bildekolonne vises over teksten sin på telefoner selv om den er til høyre på datamaskin.

Hvis du endrer antall kolonner, legges kolonner til eller fjernes på siden; innholdet i en fjernet kolonne slettes.

### Box

En stilisert beholder som grupperer andre elementer. Legg elementer inn i boksen.

- **Rounded Corners** -- runder av hjørnene på boksen.
- **Translucent** -- gjør bakgrunnen til boksen delvis gjennomsiktig, slik at seksjonen bak skinner gjennom.
- I gruppen **Style** har en boks også den samme velgeren **Current Colors** som en seksjon: en fane **Suggested** med paletkombinasjoner, og en fane **Custom** med **Background Type** (**Color**, **Image** eller **Youtube Video**), **Heading Color**, **Text Color** og **Link Color**. Med et bildebakgrunn kan du også klikke på bildet for å sette **Focal Point**, og sette en **Background Opacity** og **Overlay Color**. Se [Seksjonsstiler](./page-editor.md#section-styles) for hva hver av disse gjør.

### Carousel

Blar gjennom et sett med lysbilder i full bredde. Hvert lysbilde er en beholder: bruk prikkene under karusellen i editoren for å bytte til et lysbilde, og legg deretter elementer inn i det.

- **Height (px)** -- høyden på karusellen (standard 250).
- **Slides** -- hvor mange lysbilder du vil ha. Å øke tallet legger til tomme lysbilder; å senke det sletter de siste lysbildene og innholdet deres.
- **Animation** -- **Fade** eller **Slide** mellom lysbildene.
- **Autoplay** -- gå videre automatisk. Når det er på, angi **Slide Interval (seconds)** (standard 4).

### White Space

Et tomt mellomrom.

- **Height (px)** -- hvor høyt mellomrommet er (standard 25).

## Common: innholdselementer

### Text

Et formatert tekstblokk.

- **Text Alignment** -- **Left**, **Center** eller **Right**.
- Rich text-editoren for selve innholdet. Bruk overskriftsstilene her for sidens overskrifter; [tilgjengelighetssjekkeren](./accessibility-checker.md) ser på disse overskriftene når den sjekker rekkefølgen på dem.

### Text with Photo

Tekst ved siden av (eller over eller under) et bilde.

- **Select Photo** -- velg et bilde fra galleriet ditt eller last opp et.
- **Photo Label** -- bildets alternative tekst, som leses av skjermlesere og vises hvis bildet ikke kan lastes. Kreves av tilgjengelighetssjekkeren når et bilde er satt.
- **Photo Position** -- **Left**, **Right**, **Top** eller **Bottom** for teksten.
- **Text Alignment** -- **Left**, **Center** eller **Right**.
- Rich text-editoren for teksten.

### Card

Et titlet kort med bilde, tekst og en valgfri lenke.

- **Select Photo** og **Photo Label** -- kortets bilde og dets alternative tekst.
- **Link URL (optional)** -- hvor bildet og tittelen lenker til. Tilgjengelighetssjekkeren advarer hvis et kort har en lenke, men ingen tittel eller tekst.
- **Title Alignment** -- justering av tittelen (standard midtstilt).
- **Title** -- kortets overskrift.
- **Text Alignment** og rich text-editoren for kortets innhold.

### Expandable

Et spørsmål som utvides og viser svaret, for innhold i FAQ-stil. Legg til ett Expandable per spørsmål.

- **Heading Type** -- **Heading** viser tittelen som en liten overskrift med en pil; **Link** viser den som en midtstilt lenke.
- **Title** -- spørsmålet eller etiketten besøkende klikker på.
- Rich text-editoren for svaret.
- **Icon Color** -- fargen på utvidelsespilen.

### Icon Feature

Et ikon med en kort overskrift og beskrivelse, for å fremheve tjenester eller funksjoner.

- **Choose Icon** -- åpner ikonvelgeren.
- **Title** -- overskriften.
- Rich text-editoren for beskrivelsen.
- **Icon Color**.
- **Icon Size** -- **Small**, **Medium** eller **Large**.
- **Text Alignment**.

### Testimonial

Ett eller flere sitater med attribusjon.

- **Display Mode** -- **Show All** lister alle sitatene; **Rotate** viser ett om gangen og toner over til neste hvert par sekund (det står stille for besøkende som har bedt enheten sin redusere bevegelse).
- **Quotes** -- klikk **Add Quote** for hvert sitat og fyll inn **Select Photo** (valgfritt), **Quote**, **Author** og **Role** (for eksempel «Member since 2015»). Bruk søppelbøtteikonet for å fjerne et sitat.

### Social Icons

Lenkede ikoner for menighetens profiler i sosiale medier. Bare nettverkene du fyller inn vises.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** -- en lenke for hver. For **WhatsApp** bruker du en `https://wa.me/`-lenke med nummeret ditt eller en invitasjonslenke til en gruppe.
- **Icon Style** -- **Filled** (fargede sirkel med hvitt ikon) eller **Outlined** (sirkel med kant).
- **Size** -- **Small**, **Medium** eller **Large**.
- **Alignment** -- **Left**, **Center** eller **Right**.
- **Color** -- fargen på sirkelen (filled) eller ikonet og kanten (outlined).

### Countdown

En timer som teller ned til en dato eller til din neste ukentlige gudstjeneste.

- **Mode** -- **Weekly Service** teller ned til neste forekomst av en **Day of Week** og **Time** (standard søndag kl. 10.00) i besøkendes lokale tid, og starter på nytt for neste uke omtrent en time etter at gudstjenesten har begynt. **Specific Date** teller ned til en **Target Date** og klokkeslett.
- **Title** -- en valgfri overskrift over timeren.
- **Completed Text** -- vises når tidspunktet kommer (standard «Starting now!»).
- **Show Days** og **Show Hours** -- fjern avkrysningen for å skjule disse feltene og telle bare i de mindre enhetene.

### Stats

En rad med store tall og etiketter.

- **Columns** -- 2, 3 eller 4 per rad.
- **Stats** -- klikk **Add Stat** for hvert tall og fyll inn **Prefix** (for eksempel `$`), **Value**, **Suffix** (for eksempel `+` eller `%`) og **Label** (for eksempel «Members»).

### Table

Rader og kolonner med enkle data.

- **Rows** og **Columns** -- rutenettets størrelse. Skriv et tall og trykk Enter eller klikk utenfor for å endre størrelsen; nye celler starter tomme, og fjernede celler slettes.
- **First Row is Header** -- **Yes** formaterer første rad som kolonneoverskrifter.
- **Text formatting** -- **Yes** lar deg formatere celler (fet, lenker, lister). Klikk på en celle for å åpne redigeringen, og **Done** for å lukke den. **No** gir enkle tekstbokser.
- **Size** -- **Medium** eller **Small** radhøyde.
- Rutenettet av celler under innstillingene er der du skriver innholdet.

### Button Link

En knapp for oppfordring til handling.

- **Text** -- knappens tekst. Tilgjengelighetssjekkeren advarer hvis knappen har en URL, men ingen tekst.
- **URL** -- hvor den går (en sti som `/visit` eller en full adresse).
- **Variant** -- **Contained** (fylt), **Outlined** eller **Text only** (uten bakgrunn eller kant).
- **Color** -- **Primary**, **Secondary**, **Error**, **Warning**, **Info** eller **Success**, hentet fra [de semantiske fargene i paletten din](./appearance.md#color-palette).
- **Shape** -- **Theme default**, **Square**, **Rounded** eller **Pill**.
- **Alignment** -- **Default**, **Left**, **Center** eller **Right** innenfor kolonnen.
- **Choose icon** -- legg til et ikon ved siden av teksten fra ikonvelgeren; **No icon** fjerner det.
- **Open in new tab**.
- **Full Width** -- strekk knappen over hele kolonnen.
- **Second button (optional)** -- en **Text** og **URL** for en andre knapp som vises ved siden av den første, med samme farge og form. Når du fyller inn en av dem, kan du også velge egen **Variant** (**Outlined** som standard), **Choose icon** og **Open in new tab**. La begge stå tomme for én knapp.

## Media

### Image

Et enkelt bilde, eventuelt lenket.

- **Select Photo** -- velg fra galleriet ditt eller last opp.
- **Photo Label** -- den alternative teksten. Kreves av tilgjengelighetssjekkeren.
- **Link URL (optional)** -- gjør bildet til en lenke.
- **Open link in new tab**.
- **Do not resize image** -- vis bildet i naturlig størrelse i stedet for å skalere det til kolonnen.
- **Enable Lightbox** -- når bildet klikkes, åpnes det i fullskjerm. Dette slås av automatisk mens en **Link URL** er satt.
- **Image Alignment** -- **Left**, **Center** eller **Right**.

### Video

En innbygd videospiller.

- **Type** -- **YouTube** eller **Vimeo**.
- **ID** -- bare videoens ID, ikke hele adressen. For YouTube er det delen etter `watch?v=` (for eksempel `dQw4w9WgXcQ`); for Vimeo er det tallet etter `vimeo.com/`.

### Gallery

Et rutenett med bilder.

- **Layout** -- **Grid** (bildene beholder formen sin), **Masonry** (et forskjøvet kolonneoppsett), **Square** (hvert bilde beskjæres kvadratisk) eller **Wide** (hvert bilde beskjæres til en bred rektangel).
- **Columns** -- 2, 3 eller 4.
- **Spacing** -- **Small**, **Medium** eller **Large** mellomrom.
- **Photos** -- klikk **Add Photo**, deretter **Select Image** (eller lim inn en **Image URL**), og fyll inn **Alt Text** og en valgfri **Caption**. Tilgjengelighetssjekkeren flagger galleribilder uten alternativ tekst. Bruk søppelbøtteikonet for å fjerne et bilde.

### Location

Et kart sentrert på en adresse.

- **Address** -- stedet som skal geokodes og sentreres på (for eksempel `City Hall, New York, NY`).
- **Label** -- en merkelapp for markøren, for eksempel menighetens navn; markøren vises bare når dette er satt.
- **Zoom Level** -- en glidebryter fra 8 (by) til 20 (bygning); glidebryteren starter på 15.

## Church

### Logo

Menighetens logo fra [Utseende](./appearance.md#logo-and-branding). Det er ingenting å laste opp her.

- **Link URL (optional)** -- hvor logoen lenker til, for eksempel `/`.

### Sermons

Preken-biblioteket ditt.

- **Layout** -- **Browse (playlists)** er den fullstendige interaktive nettleseren (spilleliste, deretter preken, deretter video). **Grid** og **List** viser et flatt sett med prekener, og **Featured Latest** viser ett stort kort for din nyeste preken.
- For **Grid**, **List** og **Featured Latest**: **Playlist** begrenser prekenene til én [spilleliste](../sermons/playlists.md) (**All Playlists** som standard); **Number of Sermons** (bare rutenett og liste, standard 6); **Show Titles** og **Show Dates**.

### Podcast

Episoder fra en podcast-feed, hver med en lydspiller, en lenke for **Download** og en knapp **Share** som sender episodens side (eller lydfilen når feeden ikke har en sidelenke).

- **Podcast RSS Feed URL** -- feed-adressen fra Apple Podcasts, Spotify for Creators, Buzzsprout eller lignende. Ingenting vises før dette er satt.
- **Episodes to show** -- standard 10.
- **Show Dates** og **Show Descriptions**.

Dette elementet er for å fremheve en hvilken som helst podcast på nettstedet ditt. For å publisere dine egne prekener som podcast, se [Administrere prekener](../sermons/managing-sermons.md#your-podcast-feed).

### Stream

Spilleren for din [direktesending](../sermons/live-streaming.md).

- **Mode** -- **Video Only**, eller **Video and Interaction** for å ta med chat ved siden av videoen.
- **Offline Content** -- hva som vises når du ikke sender: **Next Service Time** (en nedtelling til neste gudstjeneste), **Hide** (ingenting) eller **Block** (en [gjenbrukbar blokk](./blocks.md) du velger fra listen **Block** som dukker opp).

### Donation

Et fullstendig giving-skjema på siden. Krever at [nettgiving](../donations/online-giving-setup.md) er satt opp.

- **Gift Options** -- **Allow single (one-time) gifts** og **Allow recurring gifts**. Fjern avkrysningen for den ene for å tilby bare den andre.
- **Fund Options** -- **Show fund selector to donors**; **Limit to specific funds** (velg hvilke [fond](../donations/funds.md) givere kan velge mellom; la det stå tomt for å tillate alle); **Default fund** (forhåndsvalgt når siden lastes). Skjul fondvelgeren og angi et standardfond for å sende alle gaver fra denne siden til ett fond.

### Donate Link

Knapper som åpner giving-siden din med et beløp og et fond allerede valgt.

- **Url** -- siden som inneholder **Donation**-elementet ditt, vanligvis `/donate`.
- **Text** -- overskriften over knappene (standard «DONATE NOW»).
- **Funds** -- fondet hver knapp gir til.
- **Donation Amounts** -- skriv inn en **Amount** og klikk **Add** for hvert foreslått beløp, opptil fem. Klikk på x-en på en brikke for å fjerne den.

### Form

Bygger inn et av [skjemaene](../forms/creating-forms.md) dine.

- **Select** -- skjemaet som skal vises. Bare frittstående skjemaer vises (skjemaer knyttet til personer eller grupper utelates). Hvis du ikke har noen ennå, lenker panelet til **Create a new form**. Hvis skjemaet har et [overskriftsbilde](../forms/creating-forms.md#adding-a-header-photo), vises det over spørsmålene.

### Calendar

Arrangementer fra en gruppekalender eller en kuratert kalender. Se [Bruke kalenderelementet](./page-editor.md#using-the-calendar-element) for hele gjennomgangen.

- **Select** -- **Group Calendar** eller **Curated Calendar**, deretter **Select Calendar**.
- **Display** -- **Month calendar** eller **Upcoming events**.
- For **Upcoming events**: **Layout** (**Grid** eller **Scrolling (automatic)**), **Number of Events** (standard 12), og for en kuratert kalender **Group badge** (**Hidden** eller **Show the group on each event**).
- **Only events tagged** -- vis bare arrangementer med denne etiketten; la det stå tomt for å vise alle arrangementene.

### Group List

Fliser for de offentlige gruppene dine.

- **Label** -- vis bare grupper med denne etiketten (for eksempel `Small Groups`); la det stå tomt for alle offentlige grupper.
- **Layout** -- **Grid** eller **Scrolling (automatic)** (se [Rulleoppsett](./page-editor.md#scrolling-layouts)).

### Groups Browser

En søkbar, filtrerbar katalog over gruppene dine.

- **Heading (optional)** -- vises over filterraden, for eksempel «Find a Group».
- **Pre-filter category (optional)** -- begrens katalogen til én kategori; dette skjuler også kategorirullegardinen.
- **Pre-filter label (optional)** -- begrens den til grupper med én etikett (**Any label** som standard).
- **Show search box** og **Show category dropdown** -- **Yes** eller **No**.
- **Layout** -- **Grid** eller **Scrolling (automatic)**.

### Campaign Progress

En live fremdriftslinje for et giving-mål.

- **Fund** -- fondet hvis gaver teller mot målet.
- **Goal Amount** -- målet. Prosentandelen vises bare når et mål er satt.
- **Title** -- valgfri overskrift.
- **Start Date** og **End Date** -- teller bare gaver innenfor dette vinduet; la det stå tomt for å telle alt.
- **Show Amounts** -- fjern avkrysningen for å vise bare prosentandelen, uten de innsamlede og målbeløpene.
- **Donate URL** -- legger til en knapp **Give** under linjen som åpner denne adressen.

### Staff Grid

Bildekort for medlemmene i en gruppe.

- **Group** -- gruppen som skal vises. Innstillingen **Show roster on website** må være **Yes** (se [Konfigurere gruppeinnstillinger](../groups/creating-groups.md#configuring-group-settings)); ellers vises ingenting.
- **Columns** -- 2, 3 eller 4.
- **Show Roles** -- vis rollebrikken til hver leder.

### Service Times

Campusenes gudstjenesteplan, fra oppsettet for oppmøte.

- **Title** -- overskriften (standard «Service Times»).
- **Show Campus** -- fjern avkrysningen for å skjule campusnavn, for eksempel for en menighet med ett campus.

## Advanced

### HTML

Din egen markup, for tredjepartswidgeter og innbygginger.

- **HTML Content** -- markupen som skal gjengis. Eventuelle `<script>`-tagger her kjøres på det live nettstedet.
- **JavaScript (exclude script tag)** -- skriptkode som kjøres når siden lastes. Se [Bruke HTML-elementet](./page-editor.md#using-the-html-element) for advarselen som vises hvis du limer inn en nakenadresse her.

### Embedded Page

En annen nettside vist i en ramme.

- **Source** -- sidens fullstendige adresse.
- **Height (px)** -- høyden på rammen (standard 1000).

## Blocks

Et **Block**-element er en [gjenbrukbar blokk](./blocks.md) plassert på en side. Den eneste innstillingen er **Block**, blokken som skal vises. Rediger selve blokken fra **Website > Blocks** for å endre hva som vises overalt den brukes.

## Style-gruppen {#style-group}

Gruppen **Style** lar deg overstyre utseendet til ett element uten å røre resten av nettstedet. Stiler listes under tre plattformer -- **All**, **Desktop Only** og **Mobile Only** -- og du klikker **Add a style** under plattformen du vil ha. Hver stil er én **Property** og en verdi; klikk på en eksisterende stil for å endre den, og bruk **Delete** i stilskjemaet for å fjerne den.

Egenskapene som tilbys avhenger av elementet. Hele listen er:

| Property | Verdi |
|---|---|
| **Border Color**, **Background Color**, **Color** | En farge fra velgeren |
| **Border Radius**, **Border Width** | Piksler |
| **Border Style** | none, solid, dotted, dashed, double, groove, ridge, inset, outset |
| **Font Family** | Et skriftnavn, for eksempel `Roboto` |
| **Font Size**, **Line Height** | Piksler |
| **Font Style** | normal eller italic |
| **Height**, **Width**, **Min Width**, **Min Height**, **Max Width**, **Max Height** | Piksler |
| **Margin**, **Margin Top**, **Margin Right**, **Margin Bottom**, **Margin Left** | Piksler med plass utenfor elementet |
| **Padding**, **Padding Top**, **Padding Right**, **Padding Bottom**, **Padding Left** | Piksler med plass inni elementet |
| **Text Shadow** | **Offset X - px**, **Offset Y - px**, **Blur Radius - px**, og en farge (sett uskarphet til 0 for å fjerne skyggen) |

Tekstelementer (Text, Icon Feature, Social Icons) tilbyr bare skrift, farge, avstand og tekstskygge; oppsett- og medieelementer tilbyr også størrelses- og kantalternativer. **Donate Link** tilbyr bare kantstiler.

:::tip
Du kan også dra et elements margin og padding direkte på siden. Velg elementet og dra de blå (margin) eller oransje (padding) håndtakene på kantene; verdien låses til avstandstrinnene (xs, sm, md, lg, xl, xxl), og et tooltip viser trinnet og pikslene. For endringer på hele nettstedet, bruk [Utseende](./appearance.md) i stedet for å style elementer ett for ett.
:::

## Animasjonsgruppen {#animation-group}

- **On Show Animation** -- **None**, **Slide Left**, **Slide Right**, **Slide Up**, **Slide Down**, **Fade In**, **Grow**, **Shrink**, **Pulse**, **Colorize** eller **Focus**. Effekten spilles når elementet scroller inn i synsfeltet.
- **On Show Speed** -- **Slow**, **Normal** eller **Fast**.

Klikk **Update** i animasjonsskjemaet for å bruke den, og deretter **Save** på elementet.

## Avansert-gruppen {#advanced-group}

Hvert element har en gruppe **Advanced** med ett felt, **CSS class**: klassenavn adskilt med mellomrom som legges til elementet på nettstedet ditt. Skriv de tilhørende reglene under **Custom CSS** i [Utseende](./appearance.md#custom-css-and-javascript) for å style elementet, eller flere elementer som deler en klasse, på måter som gruppen **Style** ikke tilbyr. Seksjoner har det samme feltet **CSS class** (se [Seksjonsstiler](./page-editor.md#section-styles)).

## Relaterte artikler

- [Bruke sideeditoren](./page-editor.md) -- Legg til, flytt og stil seksjoner og elementer
- [Gjenbrukbare blokker](./blocks.md) -- Lag innhold én gang og plasser det på mange sider
- [Tilgjengelighetssjekkeren](./accessibility-checker.md) -- Hva editoren sjekker før du publiserer
- [Filer](./files.md) -- Last opp bildene og dokumentene elementene dine bruker

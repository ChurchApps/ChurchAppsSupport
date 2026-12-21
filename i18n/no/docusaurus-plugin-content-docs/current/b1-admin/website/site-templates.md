---
title: "Nettstedsmaler og AI-sider"
description: "Bygg et B1-nettsted for menigheten raskt: lag et sett med sider fra en nettstedsmal, eller beskriv en side og la AI lage et utkast til seksjonene som du kan redigere."
---

# Nettstedsmaler og AI-sider

<div class="article-intro">

Du må ikke starte hver side fra en tom seksjon. En **nettstedsmal** lager et helt startnettsted -- flere sider med ferdige seksjoner og tilsvarende navigasjonslenker -- i ett steg. Sidetypen **AI** lager et utkast til én side ut fra en kort beskrivelse av hva du ønsker, med det B1 allerede vet om menigheten din. Begge gir deg vanlige sider som du deretter fullfører i [sideeditoren](./page-editor.md).

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Content** (content.edit)
- Fyll inn menighetens navn og adresse under [Menighetsinnstillinger](../settings/church-settings.md) -- malene og AI-en bruker dem på sidene de lager
- Hvis menigheten din har mer enn ett nettsted, velger du riktig nettsted i nettstedsvelgeren først; sider lages på det valgte nettstedet

</div>

## Starte fra en nettstedsmal {#site-templates}

1. Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvid **Website**, og klikk på **Pages**.
2. Klikk på **Start From a Template** (ved siden av **Add Page**). Dialogen **Start From a Template** lister hver mal med en liten forhåndsvisning av forsiden i malens farger, en beskrivelse på én linje og hvor mange sider den lager.
3. Klikk på en mal for å åpne detaljvisningen. Klikk på en sides knapp (**Home**, **About Us** og så videre) for å forhåndsvise den siden, og klikk på **Desktop** eller **Phone** for å se hvordan den ser ut på en bred skjerm, eller hvordan kolonnene stables på en telefon. Malens overskrifts- og brødtekstskrifter står ved siden av disse knappene. Forhåndsvisningen bruker eksempelinnhold (*Preview uses sample content. Review times, address, events and photos before sharing your pages.*), og hvis nettstedet ditt allerede har en lagret fargepalett, vises merknaden *Your current site colors and fonts will be kept.* En side du allerede har på samme sti (for eksempel en eksisterende `/about`) merkes **Already exists**, og merknaden *Pages you already have are left untouched.* vises. Under forhåndsvisningene lister *These links will be added to your navigation menu.* navigasjonslenkene som er nye for nettstedet ditt.
4. For en av de seks [nettsidesamlingene](#website-collections) kan du også velge en **Events calendar** før du oppretter nettstedet (se nedenfor).
5. Klikk på **Create Site**. Dialogen viser **Creating Home...**, **Creating About Us...** og så videre mens den jobber; klikk på **Back** for å velge en annen mal, eller **Cancel** for å gå ut uten å lage noe.
6. Når den er ferdig, åpnes den første siden som ble laget, på forhåndsvisningsskjermen. Klikk på **Edit Content** for å begynne å erstatte plassholdertekst og bilder.

### Hva hver mal lager

De seks første malene er nettsidesamlingene som beskrives nedenfor. De andre bygger sidene sine fra det samme biblioteket med [seksjonsmaler](./page-editor.md#adding-a-section) (hero, velkommen, gudstjenestetider, finn oss, møt teamet og så videre), ordnet ulikt og med et annet fargeskjema. Navigasjonslenker merket «link only» peker til B1s innebygde sider og lager ingen egen side.

| Mal | Beskrivelse | Sider som lages | Navigasjonslenker |
|---|---|---|---|
| **Harbor** | Havglass og dyp turkis, med søndagsdetaljer for førstegangsbesøkende. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Hearth** | Varm leire og kremfarger for en menighet bygget rundt felles måltider. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Grove** | Bladgrønt og avrundede kort for familieministeriene. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Signal** | Konsertbelysning og fet typografi for en forside der budskapet står først. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Commons** | Kobolt og solgul for praktisk tjeneste i nabolaget. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Chapel** | Glassmaleri, oliventoner og rolige serifskrifter for stille tilbedelse. | Home, Plan Your Visit, Connect, Events, Messages | Home, Visit, Connect, Events, Sermons |
| **Classic** | Tradisjonell skrift med en dyp marineblå palett. | Home, About Us, Plan Your Visit | Home, About, Visit, Sermons (link only), Give (link only) |
| **Simple** | Rene, ryddige sider som laster raskt. | Home, About Us | Home, About, Give (link only) |
| **Modern** | Avrundede kort og en lys indigofarge. | Home, About Us, Connect | Home, About, Connect, Sermons (link only), Give (link only) |
| **Visitor Focused** | Bygget rundt planlegging av et første besøk. | Home, Plan Your Visit, About Us | Home, Visit, About, Sermons (link only), Give (link only) |
| **Community** | Varm og grønn, med grupper i fokus. | Home, Connect, About Us, Plan Your Visit | Home, Connect, About, Visit, Give (link only) |
| **Media First** | Dristig og mørk, bygget rundt preken og strømming. | Home, About Us | Home, About, Sermons, Live, Give (alle tre link only) |
| **Heritage** | Varme nøytrale farger og klassisk skrift for en etablert menighet. | Home, About Us | Home, About, Sermons (link only), Give (link only) |

Sidene opprettes på `/`, `/about`, `/visit`, `/connect`, `/gather` (Events) og `/messages` (samlingenes Messages-side, som lenken **Sermons** peker til). Oppføringene som bare er lenker, peker til `/sermons`, `/donate` og `/stream`, som B1 genererer fra [preken-biblioteket](../sermons/managing-sermons.md), [nettbasert giving](../donations/online-giving-setup.md) og [direktesending](../sermons/live-streaming.md).

### Nettsidesamlinger {#website-collections}

**Harbor**, **Hearth**, **Grove**, **Signal**, **Commons** og **Chapel** har hver sin layout, typografi, bildestil og mobilvisning, og hver bygger de samme fem sidene: Home, Plan Your Visit, Connect, Events og Messages. Hver seksjon er en vanlig seksjon som du kan redigere i sideeditoren.

- Messages-siden (og meldingsseksjonen på forsidene til Harbor, Hearth, Signal og Chapel) viser dine egne [prekener](../sermons/managing-sermons.md), og Connect-siden lister [gruppene](../groups/creating-groups.md) dine med søk og kategorier.
- Events-siden og arrangementsseksjonene starter med redigerbare eksempelarrangementer. Hvis menigheten din har [kuraterte kalendere](../calendars/curated-calendar.md), velger du en i menyen **Events calendar** (standarden er **Editable examples**), og seksjonene på de nye sidene viser da kommende arrangementer fra den kalenderen i stedet.
- Bildene til hver samling er AI-genererte illustrasjoner av en fiktiv menighet. Bytt dem ut med egne bilder før du deler nettstedet ditt. De er også tilgjengelige på fanen **Stock Photos** når du velger et bilde (se [Elementreferanse](./element-reference.md)).
- Den distinkte stilen til en samling legges til i **Custom CSS** under [Appearance](./appearance.md#custom-css-and-javascript) når den oppretter sider. Eksisterende custom CSS beholdes, og stilen gjelder bare for sider laget fra den samlingen. Fordi forhåndsvisningen viser samlingens egen palett og skrifter, gir det nærmeste resultatet å starte med et nettsted uten lagrede farger.

:::info
En mal bruker bare sine farger og skrifttyper på et nettsted som aldri har hatt en fargepalett lagret. Når du har lagret din egen palett under [Utseende](./appearance.md), lar bruk av en mal fargene og skriftene dine være. Maler overskriver aldri sider du allerede har, og en navigasjonslenke hoppes over når du allerede har en med samme sti eller samme tekst.
:::

:::tip
Malene er et utgangspunkt, ikke en låsing. Etter at du har brukt en, kan du legge til, fjerne og endre rekkefølgen på seksjoner, [bytte en seksjon til en annen layout](./page-editor.md#switching-a-sections-layout), og endre alle farger og skrifter.
:::

## Lage en side med AI {#ai}

Sidetypen **AI** skriver et første utkast til én side -- seksjonene, overskriftene, teksten og bildene -- ut fra en beskrivelse du skriver.

1. På skjermen **Pages** klikker du på **Add Page**.
2. Under **Page Type** klikker du på **AI**.
3. Skriv inn **Page Title**. Sidens sti lages av tittelen, slik som for alle andre sider.
4. I beskrivelsesboksen beskriver du siden du ønsker. Ledeteksten lyder: *Describe the page you want. Real details (dates, times, names, who it is for) make it better. Anything you leave out will be filled in with a reasonable guess for you to edit.* Beskrivelsen må være minst 10 tegn. Dialogen tilbyr tre eksempler:
   - *Create a welcoming homepage with our church name, mission statement, service times, and a donation button*
   - *Build a ministries page showing our youth group, worship team, and community outreach with photos*
   - *Make a contact page with a map to our location, phone number, email form, and social media links*
5. Klikk på **Save**. En fremdriftslinje går gjennom **Gathering church information...**, **Planning your page structure...**, **Generating 5 sections...** (med antallet seksjoner som er planlagt), **Creating page sections and elements...** og **Opening your new page...** mens siden planlegges og skrives.
6. Den nye siden åpnes på forhåndsvisningsskjermen. Klikk på **Edit Content** for å gå gjennom hver seksjon, rette det AI-en gjettet, og erstatte lagerbilder med dine egne.

### Hva AI-en bruker

Ved siden av beskrivelsen din får generatoren menighetens navn og adresse, nettstedets fargepalett, gudstjenestetidene og gruppene dine der du har satt dem opp, og om det skal søkes etter bilder. Den planlegger sideoppsettet først, skriver deretter hver seksjon, og fyller ut det den ikke kan vite (en pastors navn, en dato) med en plausibel plassholder som du bør sjekke og redigere.

Hvis nettstedet ditt ikke har noen sider ennå når du lager en, velger AI-en også en startpalett og et skriftpar for nettstedet, og lagrer dem under [Utseende](./appearance.md). Et nettsted som allerede har sider, beholder det eksisterende utseendet.

### Hvis generering mislykkes

Dialogen viser problemet over beskrivelsesboksen -- for eksempel *Please provide a detailed description (at least 10 characters).*, *Failed to generate page outline* eller *All sections failed to generate. Please try again.* Ingenting lages når generering mislykkes; juster beskrivelsen og klikk på **Save** igjen.

:::warning
Les en AI-utarbeidet side nøye før du publiserer den. Den er skrevet slik at den høres ferdig ut, så en gjettet detalj (et tidspunkt, et navn, et telefonnummer) kan se riktig ut uten å være riktig. Bruk **Page Settings** for å legge til en [metabeskrivelse](./managing-pages.md#page-settings) når innholdet er endelig.
:::

## Relaterte artikler

- [Administrere sider](./managing-pages.md) -- sideinnstillinger, navigasjon og de andre sidetypene
- [Bruke sideeditoren](./page-editor.md) -- fullfør sidene malen eller AI-en laget
- [Utseende](./appearance.md) -- endre fargene og skriftene malen satte
- [Elementreferanse](./element-reference.md) -- innstillinger for hvert element de genererte seksjonene inneholder

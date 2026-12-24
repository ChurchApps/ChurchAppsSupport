---
title: "Innstillinger for mobilappen"
description: "Konfigurer navigasjonsfanene, flisene på startskjermen, innloggingsmeldingen, instruksjoner for arrangementsforespørsler, appfarger, push-varsler og personvern for medlemskatalogen for B1.church-medlemsappen i B1 Admin."
---

# Innstillinger for mobilappen

<div class="article-intro">

Siden for innstillinger for mobilappen lar deg konfigurere navigasjonsfanene som vises i **B1.church-mobilopplevelsen (PWA)** for medlemmene i menigheten din. Du bestemmer hvilke faner som er synlige, hva de lenker til, og hvordan de vises.

</div>

## Opplæringsvideo

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Faner som konfigureres her, vises i B1-appen, som medlemmer kan [installere som en Progressive Web App (PWA)](../../b1-church/getting-started/installing-pwa.md). Del installasjonssiden for menigheten din — `https://yourchurchname.b1.church/mobile/install` — med medlemmene; den veileder dem gjennom installasjonen av appen på enheten sin, uten at det er nødvendig å laste ned fra App Store eller Google Play. Boksen **Install link** øverst på siden **Member portal** gir deg denne lenken og en QR-kode (se [Dele installasjonslenken](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Før du begynner</h4>

- **Navigation** og **Push Notifications** krever tillatelsen **Edit Content**; **App Theme**, **Member portal** og **B1 CheckIn** krever **Edit Church Settings**; **Labels** krever **Edit Attendance**. Se [Roller og tillatelser](./roles-permissions.md) hvis du ikke har tilgang.
- Konfigurer [kirkeinnstillingene](./church-settings.md) først, inkludert kirkens navn og merkevare

</div>

## Åpne navigasjonsinnstillingene

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre) og utvider **Mobile**.
2. Klikk på **Navigation** (`/mobile/navigation`). Du trenger tillatelsen **Edit Content** for å se den. Hvis du åpner `/mobile` uten å velge noe, havner du her når du har denne tillatelsen, og ellers på **App Theme**.
3. Listen **App Tabs** viser de nåværende fanene i rekkefølge. Hver rad viser fanens ikon eller bilde, navnet, et merke med synlighet, og hva den åpner: adressen for en fane av typen **External URL**, typen for andre faner, eller **Folder · 3 tabs** (antall faner den inneholder) for en mappe. Faner inne i en mappe er innrykket under den. Merknaden over listen minner om at de tre første fanene vises i telefonens fanelinje, og resten ligger under **More**.

Mobilmenyen inneholder også **App Theme**, **Member portal**, **B1 CheckIn**, **Labels** og **Push Notifications**. App Theme og Member portal forklares nedenfor; se [Push-varsler](#push-notifications) for å planlegge varsler. **B1 CheckIn** inneholder innstillingene for kioskskjermen: QR-registrering av gjester, [kunngjøringen ved innsjekking](../attendance/check-in.md#check-in-announcement) som familier ser før de velger hvem de skal sjekke inn, og kioskens tema. Se [Innsjekking](../attendance/check-in.md).

## Legge til en ny fane {#adding-a-new-tab}

1. Klikk på knappen **Add Tab** øverst på siden.
2. Fyll inn detaljene for fanen:
   - **Tab Name** -- Teksten som vises på fanen (for eksempel «Sermons» eller «Give»).
   - **Icon** -- Klikk på ikonknappen til høyre i feltet **Tab Name** (merket **Change**) for å åpne ikonvelgeren og velge et ikon. En ny fane starter med et lenkeikon; velg et annet hvis du vil.
   - **Image** -- Klikk på **Select Image** (eller **Change Image**) for å gi fanen et bilde. Bildet beskjæres til 16:9 når du velger det, og lagres i opptil 1280 × 720 piksler, så start med et bilde som er minst like stort, og hold ord og logoer unna kantene. Faner med bilde vises som bildeflis på appens startskjerm -- se [Fliser på startskjermen](#home-screen-tiles). Hvis du vil fjerne bildet, klikker du på **Remove Image** og lagrer; fanen vises da som en vanlig fane, ikke som en flis på startskjermen.
   - **Tab Type** -- **Bible**, **Live Stream**, **Verse of the Day**, **Sermons**, **Check-in**, **Donation**, **Member Directory**, **My Groups**, **Volunteer Opportunities**, **Serving Plans**, **Songs**, **Registrations**, **Requests**, **External URL**, **Internal Page** eller **Folder**. **Songs** åpner en søkbar liste over alle sanger i biblioteket ditt (fra **Serving > Songs**); når man trykker på en tone, vises tekst og akkorder, filer og lyd, den samme visningen som en plan åpner (se [Sangbiblioteket](/docs/b1-church/plans/songs) for hva medlemmene ser). **Registrations** åpner medlemmets påmeldinger til arrangementer; **Requests** åpner Mine forespørsler, der et medlem kan be om et arrangement og se status på tidligere forespørsler. Sett Visibility til Logged-in Users eller Members & Staff for disse, siden de krever at medlemmet er innlogget. For **Songs** kan du velge Serving Team Members eller Specific Groups (for eksempel worshipteamet ditt) for å begrense hvem som ser sangbiblioteket.
   - **URL** -- Vises for faner av typen **External URL**: adressen til nettsiden fanen åpner.
   - **Page** -- Vises for faner av typen **Internal Page**: velg en av sidene på nettstedet ditt.
   - **Short navigation label (optional)** -- Et kortere navn for fanelinjen på telefonen og overskriften på datamaskinen, opptil 24 tegn, for en lang **Tab Name** som ellers ville blitt kuttet av (for eksempel «Groups» for «My Small Groups»). Feltet viser en forhåndsvisning i bredden til en telefonfane. Appens side **More**, og skjermlesere, bruker fortsatt hele **Tab Name**. Det vises for innebygde fanetyper og mapper, men ikke for **External URL**-, **Internal Page**- eller **Verse of the Day**-faner, eller for faner inne i en mappe.
   - **Parent tab** -- Plasser fanen inne i en fane av typen **Folder**, eller la den stå på **None (top level)**. Se [Hvor fanene vises](#where-these-tabs-appear).
   - **Visibility** -- Hvem som kan se denne fanen: **Everyone (including anonymous)**, **Logged-in Users**, **Members & Staff**, **Staff Only**, **Serving Team Members** eller **Specific Groups...** (kryss deretter av gruppene under **Select Groups:**). For en fane av typen **Member Directory** styrer dette kun hvem som ser selve fanen; hvem som kan åpne katalogen, settes med **Show in Directory** på siden Member portal (se [Innstillinger for medlemskatalog og meldinger](#member-directory--messaging-settings)).
3. Klikk på **Save Tab** for å legge fanen til i appen (knappen viser **Saving...** mens den jobber), eller **Cancel** for å forkaste. En fane du flytter inn i eller ut av en mappe, havner nederst i den nye listen.

## Redigere en eksisterende fane

1. Klikk på blyantikonet (redigeringsikonet) på en fane i listen **App Tabs**.
2. Oppdater fanens navn, ikon, bilde, type eller synlighetsinnstillinger.
3. Klikk på **Save Tab** for å lagre endringene. Hvis du vil fjerne fanen, klikker du på **Delete Tab** nederst i skjemaet og bekrefter. Når du sletter en mappe, eller endrer **Tab Type** på en mappe til noe annet, flyttes fanene i mappen tilbake til øverste nivå.

## Endre rekkefølgen på fanene

Du kan endre rekkefølgen fanene vises i i mobilappen. Bruk pilene **Move Up** og **Move Down** på hver fane for å flytte dem. Faner inne i en mappe flyttes innenfor den mappen. Rekkefølgen som vises på denne siden, er den samme som medlemmene ser i appen.

:::info
Noen faner kan vises automatisk når bestemte vilkår er oppfylt -- for eksempel kan en fane av typen Live Stream vises når en sending er aktiv. Faner du legger til manuelt, gir deg full kontroll over hva medlemmene ser til enhver tid.
:::

:::tip
Hold antallet faner overkommelig. Tre til fem faner fungerer bra for de fleste menigheter. For mange faner kan gjøre navigasjonen forvirrende for medlemmene.
:::

## App Theme {#app-theme}

**Mobile > App Theme** (`/mobile/theme`) angir fargene som brukes i B1-appen, medlemsportalen og innsjekkingskioskten. Du trenger tillatelsen **Edit Church Settings**.

1. Utvid **Light Mode** eller **Dark Mode**.
2. For hver farge -- **Background**, **Surface**, **Primary**, **Primary Contrast** (tekst på primærfargede knapper og overskrifter), **Secondary** og **Text Color** -- klikk på fargeprøven for å velge en farge, eller skriv den inn i feltet **Hex**. **Preview** nedenfor viser en overskrift, et kort med sekundær tekst, en knapp ved siden av en **Disabled**-knapp, og en **Selected tab** slik den ser ut i appens fanelinje. Hvis en farge er vanskelig å lese mot bakgrunnen (under et kontrastforhold på 4,5 til 1), viser en merknad over forhåndsvisningen hvilken farge det gjelder, for eksempel *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.* Selve appen bytter også inn en lesbar farge (hvit, svart, eller en mørkere eller lysere nyanse) der en lagret farge ville vært for vanskelig å lese mot bakgrunnen.
3. Klikk på **Save**.

Klikk på **Reset to Defaults** for å sette standardfargene tilbake i skjemaet, og deretter på **Save** for å beholde dem. Den egne temainnstillingen **Custom** i B1 Admin bruker også den lyse primærfargen -- se [Administrere profilen din](../profile/managing-profile.md). Innsjekkingskioskten i B1 Checkin bruker alltid fargene i **Light Mode** -- se [Skjermvisning i kiosken](../../b1-checkin/getting-started/kiosk-display.md#colors).

For å style medlemsappen utover disse fargene, utvid **App CSS**, skriv inn CSS-en din, og klikk **Lagre**. Den gjelder bare inne i medlemsappen, ikke på nettstedet ditt eller innsjekkingskiosken. Nettstedets **Custom CSS** (under **Website > Appearance**) gjelder ikke i appen, så stiler for appen hører hjemme her. Start hver regel med `.mobileAppRoot` (for eksempel `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Tøm boksen og klikk **Lagre** for å fjerne den. **Reset to Defaults** tømmer den ikke.

For å kjøre egne skript i medlemsappen, utvid **App JavaScript**. Helt til du endrer boksen og lagrer den, viser den nettstedets **Custom HTML** (under **Website > Appearance**), og appen fortsetter å kjøre den, som den alltid har gjort. Når du endrer boksen og klikker **Save**, kjører appen bare det som står i denne boksen, og kjører ikke lenger nettstedets Custom HTML, så de to kan være forskjellige. Bruk samme format som Custom HTML, med kode inne i `<script>`-tagger. Det kjører bare i medlemsappen, ikke på nettstedet ditt. Hvis boksen lagres tom, kjører ingen skript i appen. Skript som endrer appskjermer, avhenger av hvordan disse skjermene er bygget, noe som kan endre seg når appen forbedres, så skriv dem slik at de ikke gjør noe når et element mangler.

## Dele installasjonslenken {#sharing-the-install-link}

Siden **Member portal** (`/mobile/b1-mobile`) åpnes med en boks for **Install link** som inneholder lenken til menighetens installasjonsside for appen. Medlemmene åpner den på telefonen sin for å få appen.

1. I hurtigmenyen utvider du **Mobile** og klikker på **Member portal**.
2. I boksen **Install link** øverst klikker du på lenken for å åpne installasjonssiden selv, eller på **Copy** for å kopiere den (knappen viser kort **Copied**) og lime den inn i en e-post, en tekstmelding eller et innlegg på sosiale medier.
3. Klikk på **QR Code** for å vise en QR-kode for lenken. Klikk på **Download PNG** for å lagre den som et bilde, eller på kopieringsikonet under koden for å kopiere lenken. Klikk på **Close** når du er ferdig.

Den som skanner koden, havner på installasjonssiden for menighetens app.

:::tip
Legg QR-koden i kirkebladet eller på en lysbilde før eller etter gudstjenesten, slik at folk kan installere appen med en gang.
:::

## Innstillinger for medlemskatalog og meldinger {#member-directory--messaging-settings}

Elementet **Member portal** i samme mobilseksjon (`/mobile/b1-mobile`, med tittelen **Portal settings**) inneholder innstillingene som styrer medlemskatalogen og private meldinger i B1.church. Du trenger tillatelsen **Edit Church Settings**. Endrer du noen av innstillingene nedenfor, klikker du på **Save** nederst på siden:

- **Directory Approval Group** -- Gruppen som godkjenner oppdateringer i medlemskatalogen og [forespørsler om sletting av konto](../profile/account-deletion.md), før de trer i kraft.
- **Show in Directory** -- Hvem som kan åpne medlemskatalogen og hvem som er oppført i den: **Admins Only**, **Members and Above** (standard), **Regular Attendees and Above** eller **Visitors and Above**. Personer hvis medlemsstatus er lavere enn nivået du velger, ser ikke katalogen og er ikke oppført i den. **Admins Only** stenger katalogen for alle unntatt ansatte med tillatelsen People > View (en medlemsstatus som Staff alene er ikke nok); disse kan alltid åpne katalogen og se alle, uavhengig av denne innstillingen. Gjester tas aldri med, siden den som registrerer seg selv på nettet, begynner som gjest.
- **Directory Opens To** -- Om katalogen først lister **People** (standard) eller **Households**. Medlemmer kan bytte mellom de to.
- **Visibility Preference** -- Angir standarden for hele menigheten for medlemmer som ikke har valgt sin egen innstilling ennå. **Address**, **Phone Number** og **Email** har hver sin nedtrekksmeny (alle starter på **Members**), med de samme fem nivåene som brukes overalt der synlighet kan settes:
  - **Everyone** -- synlig for alle, også anonyme besøkende
  - **Members** -- synlig kun for personer med en medlems- eller stabsoppføring
  - **Groups Only** -- synlig kun for personer som deler en gruppe med denne personen, samt ansatte
  - **My Group Leaders and Staff** -- synlig kun for ledere i en gruppe denne personen er med i, samt ansatte
  - **Staff Only** -- synlig kun for ansatte (alle med medlemsstatusen Staff, eller som har tillatelsen People > View), og for personen selv

  «Staff» i disse nivåene betyr alle med medlemsstatusen Staff eller med tillatelsen People > View. Gruppeendringer trer i kraft med en gang: den som blir med i en gruppe, eller gjort til gruppeleder, kan se de tilsvarende detaljene **Groups Only** eller **My Group Leaders and Staff** for gruppens medlemmer uten å logge ut og inn igjen.

  Medlemmene kan overstyre disse standardene for sin egen oppføring under fanen **Privacy** i profilen sin i B1.church-PWA-en -- se [Redigere profilen din](/docs/b1-church/getting-started/me-page).
- **Minimum Age for Private Messages** -- En barnesikkerhetsinnstilling. B1 åpner ikke en **ny** privat meldingstråd når en av personene er yngre enn denne alderen, basert på fødselsdatoen (rollen i husstanden brukes som reserve når det ikke finnes fødselsdato). Personer under denne alderen er fortsatt fullt synlige i katalogen -- det er kun direktemeldinger som blokkeres, i **begge retninger**, for alle, også ansatte. Gruppesamtaler og meldinger til et barns foreldre fungerer fortsatt. Valgene er Off, 13, 16 eller 18; standarden er **18**. Eksisterende samtaler påvirkes ikke. Hvis du vil blokkere private meldinger for én bestemt person uansett alder, krysser du av for **Disable private messages** på skjemaet [Personlige detaljer](../people/adding-people.md#editing-details) for personen; det fungerer også når denne innstillingen er Off.

:::tip
Fordi aldersbegrensningen bygger på fødselsdatoer, må du sørge for at fødselsdatoer er fylt inn for barn i menigheten din. Denne innstillingen hører til samme gruppe av barnesikkerhetskontroller som [sikkerhetskontrollene ved innsjekking](../attendance/checkin-safety.md).
:::

### Innloggingsmelding på startskjermen {#home-screen-sign-in-prompt}

Besøkende som åpner appens [startskjerm](/docs/b1-church/getting-started/navigating#home) uten å logge inn, ser en kort melding -- som standard *«Sign in to see your groups, giving, and more.»* -- ved siden av en knapp **Sign In**. Innstillingene **Home screen sign-in prompt** på samme side for Member portal (`/mobile/b1-mobile`) lar deg endre den:

- **Show sign-in prompt on the app home screen** -- Slå av dette for å skjule både meldingen og knappen **Sign In** fra startskjermen. Besøkende kan fortsatt logge inn fra appmenyen.
- **Sign-in prompt text** -- Erstatt standardteksten med din egen melding (opptil 150 tegn). La feltet stå tomt for å bruke standarden. Dette feltet er deaktivert når meldingen er slått av.

Klikk på **Save** for å ta endringene i bruk. En melding om **Saved** bekrefter endringen. Ved lagring oppdateres appens hurtigbuffer med innstillinger, slik at endringen vises neste gang startskjermen lastes.

### Instruksjoner for arrangementsforespørsler {#event-request-instructions}

Medlemmer som åpner **Request an Event** i appen (se [Be om arrangementer og rom](../../b1-church/events/requesting-events.md)) ser en kort merknad øverst på siden. Som standard står det *«Staff will approve each room and item.»* Innstillingen **Event request page** på siden Member portal (`/mobile/b1-mobile`) lar deg erstatte den:

- **Event request instructions** -- Din egen tekst, opptil 1 000 tegn, som vises i stedet for standarden. Bruk den til retningslinjer for booking, hvor mye varsel du trenger, eller vilkår medlemmene godtar ved å sende forespørselen. La feltet stå tomt for å beholde standardsetningen.

Klikk på **Save** for å ta endringene i bruk. Selve forespørslene behandles under [Godkjenninger i kalenderen](../calendars/approvals.md).

### Fliser på startskjermen {#home-screen-tiles}

Faner som har et bilde (se **Image** under [Legge til en ny fane](#adding-a-new-tab)) vises på appens [startskjerm](/docs/b1-church/getting-started/navigating#home) som bildefliser, i en seksjon med menighetens navn som overskrift. Dette gjelder også en fane for Verse of the Day, hvis du gir den et bilde. Fanene med bilder vises også i fanelinjen.

På telefoner viser rutenettoppsettene og bildefanene inne i en mappe hele 16:9-bildet, akkurat som forhåndsvisningen i B1 Admin gjør. Oppsett med rulling bruker litt smalere fliser, så det kuttes litt fra venstre og høyre. Faner som vises i en liste, har en liten kvadratisk miniatyr fra midten av bildet.

Innstillingen **Home screen tiles** på samme side for Member portal (`/mobile/b1-mobile`) styrer hvordan disse fliser er plassert. Velg en **Layout**:

- **Grid** -- To fliser per rad (standard). Når antallet fliser er oddetall, strekker den første flisen seg over hele bredden.
- **Scrolling row** -- En rad med fliser som medlemmene sveiper sidelengs.
- **Scrolling (automatic)** -- Den samme sidelengs raden, men den beveger seg også av seg selv, og går videre til neste flis omtrent hvert fjerde sekund og fortsetter fra første flis etter den siste. Den stopper når et medlem berører, holder musepekeren over eller tabber inn i raden, og fortsetter noen sekunder senere. På enheter som har redusert bevegelse slått på, står raden stille og fungerer som **Scrolling row**.
- **List** -- En liste med et lite bildeminiatyr ved siden av navnet på hver fane.
- **Grid and list** -- De tre første bildefanene som et rutenett, der den første flisen strekker seg over hele bredden, og de neste tre listet under med en liten miniatyr ved siden av hvert navn. Når det er mer enn tre, viser overskriften for seksjonen en lenke **All** som åpner appens side **More**, som lister alle fanene.
- **Scrolling (automatic) and list** -- Alle bildefanene i den selvgående raden beskrevet over, der de tre første også listes under, med samme lenke **All** når det er mer enn tre.

I begge rullelayoutene, når det er flere fliser enn det får plass på skjermen, vises en rad med prikker under flisene, én per flis, der den gjeldende flisen har fylt prikk. Medlemmene kan trykke på en prikk for å hoppe til den flisen.

Klikk på **Save** for å ta endringene i bruk.

### Seksjoner på startskjermen {#home-screen-sections}

Innloggede medlemmer ser alltid sin egen oppmøtehistorikk og innsendte skjemaer på [Me-siden](/docs/b1-church/getting-started/me-page). Bryterne **Home screen sections** på samme side for Member portal (`/mobile/b1-mobile`) kan vise dem på startskjermen også:

- **Show My Attendance on Home** -- Legger til en seksjon **My Attendance** med hvor mange ganger medlemmet var til stede de siste 90 dagene, de to siste besøkene, og en lenke **History** til hele oppmøtelisten.
- **Show My Forms on Home** -- Legger til en seksjon **My Forms** med medlemmets to siste skjemainnsendinger og en lenke **All forms**.

Begge er av som standard. En seksjon vises kun for medlemmer som er innlogget og har minst én oppføring å vise.

- **Show News on Home** -- Legger til en seksjon **News** rett under hilsenen, som viser de fem siste publiserte [blogginnleggene](../website/blog.md) dine som bildekort i en rad som beveger seg av seg selv. Når man trykker på et kort, åpnes hele innlegget i appen, og en lenke **All news** lister de nyeste innleggene dine (se [Nyheter](/docs/b1-church/content/news) for visningen medlemmene ser). Når den er slått på, kan du velge **Only these categories** og krysse av for én eller flere bloggkategorier (for eksempel *Announcements* og *Events*), slik at bare innlegg i disse kategoriene vises. Velg **All posts** for å fjerne avkryssingene og vise alt. Nyheter vises for alle som åpner appen, innlogget eller ikke, fordi blogginnlegg er offentlige på nettstedet ditt. Den er av som standard, og vises bare når du har minst ett publisert innlegg.

### Verse of the Day {#verse-of-the-day}

Slå på **Show the Verse of the Day over a picture on Home** for å legge et bilde bak verset på appens [Hjemskjerm](/docs/b1-church/getting-started/navigating#home), med verset i hvitt oppå. Bildet endrer seg hver dag for å passe til verset. Den er av som standard, og viser verset som ren tekst, og den har bare betydning hvis appen har en fane for Verse of the Day. Hvis bildet ikke kan lastes, ser medlemmene ren tekst.

Slå på **Add church name to shared Verse of the Day images** for å sette menighetens navn nederst på bildet av [Verse of the Day](/docs/b1-church/content/verse-of-the-day) når noen deler eller laster det ned fra appen eller nettstedet ditt. Den er av som standard.

Klikk på **Save** for å ta endringene i bruk.

## Push-varsler {#push-notifications}

**Mobile > Push Notifications** (`/mobile/notifications`) sender eller planlegger et push-varsel til personer som har B1-appen installert med varsler slått på. Du trenger **Edit Content** for å sende til alle, eller **Edit Group Members** for å sende til en gruppe.

1. Klikk på **Send Notification**.
2. Velg **Audience**: **Everyone with the app**, eller en av gruppene dine. B1 viser hvor mange som vil nå med push-varselet, og hvor mange som har slått av push; du utelates selv fra ditt eget push-varsel.
3. Skriv inn en **Title** (opptil 80 tegn) og **Message** (opptil 240 tegn), og eventuelt en **Open link or flyer URL** (en `https`-adresse eller en bane i appen, for eksempel `/groups`) og en **Image URL** (en `https`-adresse). Dette er de samme feltene som for et [gruppevarsel](../groups/group-members.md#sending-push-notifications-to-group-members). En forhåndsvisning under feltene viser hvordan varselet vil se ut.
4. Under **When** lar du **Send now** stå, eller velger **Schedule for later** og velger et tidspunkt i fremtiden under **Send at**.
5. Klikk på **Send Notification** (eller **Schedule Notification**).

Siden viser **Scheduled**-varsler (med **Edit**, **Send now** og **Cancel** på hvert; når du redigerer et varsel, kan du endre teksten, lenkene og tidspunktet, men ikke **Audience**, og knappen heter **Save Changes**) og **Recent**-varsler med status, for eksempel *Sent: 12 of 15*, *Cancelled* eller *Missed (the send time passed)*. Klikk på **Remove** for å fjerne et ferdig varsel fra listen, eller **Clear all** for å fjerne alle sendte, mislykkede og kansellerte varsler. Tidspunktene vises i menighetens [tidssone](./church-settings.md#time-zone), eller i datamaskinens tidssone hvis menigheten ikke har satt en. Hvem som mottar et planlagt varsel, beregnes på nytt når det sendes.

Et varsel som er mer enn 30 minutter forsinket når B1 forsøker å sende det, merkes *Missed* og sendes ikke; et varsel som mislykkes tre ganger, viser *Failed* med feilmeldingen. Å fjerne et varsel fra listen tar det ikke tilbake fra dem som allerede har fått det. Når et push-varsel ikke har en lenke, åpner trykk på det appens varselliste for et varsel til hele menigheten, eller gruppens side for et gruppevarsel. Medlemmer som har slått av **Church Announcements** i sine [varselinnstillinger](../../b1-church/getting-started/notification-preferences.md), får ikke disse varslene, enten de går til alle eller til en gruppe.

## Hvor fanene vises {#where-these-tabs-appear}

Fanene du konfigurerer her, vises i **B1.church-PWA-en** som medlemmene installerer fra en hvilken som helst side på `https://yourchurchname.b1.church`. Endringer du gjør på denne siden, vises neste gang et medlem åpner appen.

På en telefon viser nederste fanelinje **Home**, opptil tre av fanene dine og **More**; på en datamaskin viser overskriften opptil fem, så mange som får plass i vinduet. En fane med en **Short navigation label** bruker den på begge steder. Innebygde skjermer (som Sermons, Giving eller Groups) får plassene først, og **Internal Page**-faner fyller de plassene som er ledige. **External URL**- og **Verse of the Day**-faner får aldri en plass. Hver fane, også de som ikke får plass, står på appens side **More**.

Faner som ligger inne i en fane av typen **Folder**, er unntaket: de vises kun på mappens egen skjerm, som medlemmene åpner ved å trykke på mappen. Den skjermen viser hver fane med bilde som et fullbredde bildebanner, med faner uten bilde listet under. En mappe som ikke inneholder faner et medlem kan se, er skjult for det medlemmet. Se [Mappefaner](../../b1-church/getting-started/navigating.md#folder-tabs). Se [Navigere i B1App](../../b1-church/getting-started/navigating.md) for hva medlemmene ser.

## Neste steg

- [Kirkeinnstillinger](./church-settings.md) -- Konfigurer informasjon om menigheten og merkevarebygging
- [Roller og tillatelser](./roles-permissions.md) -- Administrer tilgang for teamet ditt
- [Innsjekking](../attendance/check-in.md) -- Siden **B1 CheckIn**: QR-registrering av gjester, kunngjøringen ved innsjekking og kioskens tema
- [Etiketter for innsjekking](../attendance/labels.md) -- Utform navneskiltene og utleveringslappene som kiosken skriver ut
- [Be om arrangementer og rom](../../b1-church/events/requesting-events.md) -- Hva medlemmene ser på siden Request an Event

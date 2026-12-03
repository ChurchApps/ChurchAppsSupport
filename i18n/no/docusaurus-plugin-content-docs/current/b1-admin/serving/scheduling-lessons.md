---
title: "Planlegge leksjoner fra Lessons.church i B1 Admin"
sidebar_label: "Planlegge leksjoner"
description: "Koble Lessons.church til B1 Admin, og planlegg deretter leksjoner, planlegg en serie i bulk, eller bruk en årsplan på tjenestens gudstjenesteplaner."
---

# Planlegge leksjoner fra Lessons.church

<div class="article-intro">

B1 Admin integreres direkte med [Lessons.church](https://lessons.church), slik at du kan planlegge undervisningsmateriell for klasserommene dine rett inne i gudstjenesteplanene dine. Dette holder alt — frivillige, oppdrag og leksjonsinnhold — samlet på ett sted.

</div>

## Opplæringsvideo {#training-video}

<YouTube id="weuZJQwA6w0" title="Gjenbruke en leksjonsutklipp for hver uke i B1" next="Plan-maler, oppgaver og arbeidsflyter i B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Før du begynner</h4>

- Sett opp tjenestene dine i tjenesteområdet
- Ha en aktiv [Lessons.church](https://lessons.church)-konto — registrer deg der først hvis menigheten din ikke har en ennå

</div>

:::tip Følg en veiledet gjennomgang
Vil du se hele oppsettet fra start til slutt? Vår **<a href="/guides/freeplay-b1admin" target="_blank">steg-for-steg-veiledning</a>** dekker å koble til leverandører, planlegge en leksjon og koble FreePlay til TV-en i klasserommet — med korte videoer og skriftlige trinn du kan krysse av etter hvert som du går gjennom dem.
:::

## Steg 1 — Koble til Lessons.church-kontoen din {#link-your-lessonschurch-account}

Dette er et engangsoppsett per tjeneste. Du må koble til Lessons.church-kontoen din før du kan bla i og planlegge innhold.

1. Logg inn på [B1 Admin](https://admin.b1.church/) og gå til **Tjeneste**
2. Åpne tjenesten du vil koble til (f.eks. Barnetjeneste)
3. Scroll ned til delen **Innholdsleverandører**
4. Klikk på **Koble til ny leverandør**
5. Velg **Lessons.church** fra listen
6. Et skjermbilde for enhetsautorisering vises med en kode
7. Gå til [lessons.church](https://lessons.church), logg inn og skriv inn koden for å godkjenne tilkoblingen
8. Når den er godkjent, ser du **Koblet til** under Lessons.church i B1 Admin

:::info
Delen Innholdsleverandører gjelder per tjeneste. Hvis du driver flere tjenester (f.eks. barn og ungdom), må du koble til Lessons.church for hver enkelt av dem.
:::

Lessons.church er ikke det eneste alternativet. Den samme listen **Koble til ny leverandør** tilbyr også andre kilder for undervisningsmateriell og filer, blant annet SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive og OneDrive. Koble til hvilken som helst av dem på samme måte, og de vises som leverandører du kan bytte til når du velger en leksjon. Leverandører som krever innlogging, bruker en av to flyter: en enhetskode du skriver inn på leverandørens nettsted (som for Lessons.church over), eller et innloggingsvindu (tillat popup-vinduer for B1 Admin hvis dialogen melder *«Failed to open popup. Please allow popups for this site.»*). En leverandør som ikke krever konto, kobles til så snart du velger den.

### Administrere koblede leverandører

Hver koblet leverandør vises på kortet **Content Providers** med logoen, ordet **Linked** og, for kontoer som utløper, en dato **Expires:**. Når en innlogging har utløpt, står det i stedet **Token expired - please re-link**, og leksjoner fra den leverandøren slutter å lastes til du fikser det.

- Klikk på **Refresh**-ikonet for å logge inn hos leverandøren på nytt uten å koble den fra. Bruk dette når du ser **Token expired**, eller når leverandørens innhold slutter å dukke opp.
- Klikk på **Unlink** for å koble leverandøren fra denne tjenesten. Planer som allerede inneholder leksjoner fra den, beholder gudstjenesterekkefølgen sin, men nye leksjoner kan ikke hentes frem før den er koblet til igjen.
- **Link New Provider** tilbyr bare leverandører som ikke er koblet til ennå.

### Legge til en egendefinert leverandør {#adding-a-custom-provider}

Hvis menigheten din publiserer sitt eget mediebibliotek som en leverandørkonfigurasjonsfil (en `.json`-fil på en `https://`-adresse), kan du legge den til i listen **Link New Provider** for alle tjenestene i menigheten din. Du trenger tillatelsen **Edit Church Settings**.

1. Åpne seksjonen Content Providers i Innstillinger. Klikk enten på **Custom Providers** nederst i vinduet **Link New Provider**, eller velg **Settings > Settings** fra [Jump-menyen](../introduction.md#getting-around-with-the-jump-menu) og klikk på **Content Providers** i listen til venstre.
2. Klikk på **Add Provider**.
3. Skriv inn filens adresse i **Config URL** og klikk på **Add Provider**. B1 Admin laster inn og sjekker filen først. En adresse som ikke begynner med `https://`, eller en fil som ikke er en gyldig leverandørkonfigurasjon, avvises med en melding som forklarer hvorfor.

Leverandøren vises deretter i hver tjenestes liste **Link New Provider**, og på kortet **Content Providers** når den er koblet til, med etiketten **Custom**. Koble den til på samme måte som alle andre leverandører.

Tilbake i delen Content Providers i Innstillinger vises hver egendefinerte leverandør med navn og adresse. Etiketten **Could not reach URL** betyr at B1 Admin ikke klarte å laste inn filen forrige gang den prøvde. Klikk på **Refresh config** etter at du har endret filen, slik at B1 Admin henter den nye versjonen, eller på **Delete** for å fjerne leverandøren fra menigheten din.

:::info
Formatet for leverandørfilen er beskrevet i [veiledningen for egendefinerte leverandører](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (lenken **Learn how to create one** i skjemaet for å legge til). Den samme filen kan også legges til på en FreePlay-TV; se [Legge til en egendefinert leverandør](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) i FreePlay-dokumentasjonen. Egendefinerte leverandører du legger til her, vises også på siden **Providers** i FreePlay Admin, og de du legger til der, vises her (se [Egendefinerte leverandører](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Steg 2 — Planlegg en leksjon {#step-2--schedule-a-lesson}

Når du er koblet til, kan du planlegge leksjoner direkte fra planene.

1. I B1 Admin går du til **Tjeneste → Planer**
2. Velg fanen for tjenesten din og klikk på **Legg til plantype** (eller **Opprett plantype** hvis tjenesten ikke har noen ennå) — gi plantypen et navn, for eksempel Barnekirke eller Søndagsskole
3. Klikk på plantypen du nettopp laget, og klikk på **Planlegg leksjon**. Fra den menyen kan du planlegge én leksjon, planlegge en serie i bulk, eller bruke **Bruk årsplan** for å legge inn en publisert årssekvens fra Lessons.church.
4. Velg **planlagt dato** for leksjonen (er som standard neste søndag)
5. Klikk på **Velg leksjon** — en dialog for innholdsbla åpnes
6. Dialogen åpnes med **Lessons.church** valgt som leverandør (eller leverandøren som ble brukt for tidligere leksjoner for denne plantypen). Hvis du har koblet til andre leverandører, kan du bytte mellom dem øverst i dialogen
7. Bla gjennom innholdet:
   - Velg et **program** (f.eks. «Bibelhistorier for barn»)
   - Velg en **studie** innenfor det programmet (f.eks. «Skapelsen og de tidlige historiene»)
   - Velg den bestemte **leksjonen**
   - Velg **Aldersgruppe** — dette er aldersgruppeversjonen av leksjonen

   Andre leverandører organiserer innhold annerledes. For eksempel starter **GO! Curriculum** med **Barnetrinn** eller **Førskole**, deretter en serie, og deretter selve leksjonen — der er ingen aldersgruppe å velge.
8. Klikk på **Knytt leksjon** for å bekrefte
9. Velg **kopialternativ** for de frivillige:
   - **Ingenting** — ny plan, ingen frivillige overføres
   - **Bare posisjoner** — kopierer frivillige roller fra forrige plan, men ikke hvem som er tilordnet
   - **Posisjoner og oppdrag** — kopierer både rollene og de tilordnede frivillige *(vanligst)*
10. Klikk på **Lagre**

Planen opprettes og navngis automatisk (f.eks. «23. feb - Barnetrinn»). De frivillige kan åpne planen for å se oppdragene sine og gjennomgå leksjonsinnholdet før søndag.

:::warning
Pass på at du velger riktig **aldersgruppe** for aldersgruppen i klasserommet ditt. Hvis du velger feil aldersgruppe, vil de frivillige se innhold laget for et annet alderstrinn.
:::

## Planlegg en serie i bulk {#bulk-schedule-a-series}

For å planlegge flere leksjoner fra samme serie samtidig, klikk på **Planlegg leksjon → Planlegg i bulk**:

1. Under **Startleksjon** klikker du på **Velg leksjon** og velger den første leksjonen du vil planlegge
2. Angi **startdato** og velg et **intervall** (**Ukentlig** eller **Annenhver uke**)
3. Velg hva som skal kopieres fra forrige plan (**Ingenting**, **Bare posisjoner** eller **Posisjoner og oppdrag**)
4. Gå gjennom listen — startleksjonen og resten av serien, hver med en dato. Fjern avkrysningen for alle du vil hoppe over
5. Klikk på **Lagre** for å opprette én plan per leksjon

For Lessons.church viser listen også **aldersgruppen** hver leksjon vil bruke, matchet etter navn med aldersgruppen du valgte for startleksjonen (hvis en leksjon ikke har den aldersgruppen, brukes en annen og merkes **erstattet**). Leverandører hvis leksjoner ikke har et aldersgruppenivå, som GO! Curriculum, planlegger leksjonene direkte, og kolonnen for aldersgruppe er skjult.

## Behold bare en del av hver leksjon {#keeping-only-part-of-every-lesson}

Hvis klasserommet ditt bruker de samme delene av hver leksjon (for eksempel åpningsvideoen, bibelverset å huske og historiespørsmålene) og kjører resten live, kan du lagre det utklippet én gang per plantype i stedet for å redigere hver plan:

1. Åpne planen for én planlagt leksjon, klikk på **Rediger gudstjenesterekkefølge**, og klikk på **Tilpass**
2. Slett seksjonene du ikke bruker, som du normalt ville gjort. For å beholde bare ett steg i en seksjon, som bibelvers-videoen, utvider du seksjonen til stegene og sletter de andre
3. Under gudstjenesterekkefølgen klikker du på **Bruk dette for hver leksjon i Barnetrinn** (lenken bruker navnet på plantypen din)
4. Kryss av i listen over deler som skal beholdes. La **Trim også de kommende leksjonene som allerede er planlagt** være avkrysset for å klippe ned leksjonene du allerede har planlagt i denne plantypen (dette erstatter gudstjenesterekkefølgen deres)
5. Klikk på **Lagre**

Fra da av kommer hver leksjon som planlegges i den plantypen med **Planlegg leksjon**, **Planlegg i bulk**, **Bruk årsplan** eller **Knytt leksjon** (på en plans gudstjenesterekkefølge) allerede klippet til de samme delene, slik at FreePlay bare spiller av de delene på TV-en i klasserommet. Deler matches etter navn, så en seksjon som er litt omdøpt («Bibelhistoriespørsmål» i stedet for «Store bibelhistoriespørsmål») blir fortsatt funnet. Et steg inne i en seksjon hvis navn endrer seg hver uke, som en video med bibelvers som er oppkalt etter referansen, beholdes etter plassen i seksjonen.

Når en leksjon ikke passer mønsteret (en del mangler, har ingen video eller bilde den uken, eller ble beholdt etter plass i stedet for navn), klippes planen likevel ned til det som ble matchet, og den merkes: en advarsel vises under planen i planlisten og øverst på planssiden, og lederne i tjenesten får et varsel. Kontroller den planens gudstjenesterekkefølge før søndag. Advarselen forsvinner når du redigerer gudstjenesterekkefølgen eller klikker på **Avvis**. Hvis ingenting i en leksjon matcher, beholdes leksjonen hel, men merkes.

Planer som allerede har en gudstjenesterekkefølge, endres ikke når de planlegges. For å endre det lagrede utklippet, tilpass en annen plan og klikk på **Erstatt det lagrede utklippet for Barnetrinn** (igjen oppkalt etter plantypen din). For å slutte å klippe, åpner du plantypens **Rediger**-dialog og klikker på **Tøm** ved siden av **Leksjonsutklipp**.

## GO! Curriculum-lederveiledninger {#go-curriculum-leader-guides}

Når du planlegger en GO! Curriculum-leksjon, bygges planens gudstjenesterekkefølge opp fra leksjonens lederveiledning for **Stor gruppe**: hver del av veiledningen blir en seksjon, og hvert steg inni den listes med sin type (for eksempel si, gjør, spill eller merknad) og sin tekst. Steg som spiller av en video eller annet medium har med seg den filen, slik at den spilles i rekkefølge. (En leksjon uten veiledning for Stor gruppe faller tilbake til en enkel liste over mediefilene sine.)

Hver serie som har materiell for smågrupper, starter også med en mappe for **Smågruppeveiledninger**. Åpne den og velg en leksjon for å planlegge den leksjonens veiledning for **Smågruppe**, navngitt slik som «Leksjonsnavn - Smågruppe» — nyttig for en egen plantype for smågrupper. Smågruppeveiledninger består mest av diskusjonssteg og har vanligvis ingen media. Fordi mappen står først i listen, plukkes den aldri opp når du planlegger en serie i bulk fra en av leksjonene.
## Bruk en årsplan {#apply-a-year-plan}

Hvis en utgiver av undervisningsmateriell har publisert en årsplan på Lessons.church, kan du laste hele sekvensen inn på denne plantypen i ett steg:

1. Klikk på **Planlegg leksjon → Bruk årsplan**
2. Velg den publiserte årsplanen
3. Hvis planen er knyttet til kalenderen (for eksempel Ark Kids), velger du **målåret**. Påske- og juleserier havner på det årets datoer. Juster første og siste dato for undervisning hvis du bare planlegger en del av året.
4. Hvis planen ikke er knyttet til kalenderen, angir du første undervisningsdato (uke 1 havner på den datoen; senere uker er sju dager fra hverandre) og hvor mange uker som skal skrives (12, 24, 44 eller 52)
5. Kopier eventuelt frivillige posisjoner fra forrige plan
6. Forhåndsvis listen. Fjern avkrysningen for uker du ikke vil ha — senere leksjoner i det tidsrommet flyttes til neste ledige søndag i stedet for å etterlate et hull. Datoer som allerede har en plan, hoppes over på samme måte for kalenderbundne planer.
7. Lagre. Hver uke blir en tjenesteplan du kan redigere som vanlig — endre leksjonen, de frivillige eller datoen — og FreePlay vil spille det som ligger på den ukens plan.

:::tip
**Planlegg i god tid** — Du kan planlegge flere uker med leksjoner samtidig, slik at teamet ditt kan forberede seg på forhånd. Bruk listen over tidligere leksjoner i planvisningen for å unngå å gjenta innhold ved et uhell.
:::

## Tilpasse leksjonsinnhold {#customizing-lesson-content}

Når en leksjon er planlagt, kan du skreddersy den for klasserommet ditt — fjerne seksjoner som ikke passer, skjule roller rommet ditt ikke bruker, eller endre rekkefølgen på innholdet for å passe din foretrukne flyt. Tilpasninger kan lagres for bare ett klasserom, eller brukes på alle klasserommene i menigheten din.

Se veiledningen [Tilpasse leksjoner](/docs/lessons-church/customization/customizing-lessons) for trinn-for-trinn-instruksjoner.

## Spille leksjoner på TV i klasserommet med FreePlay {#playing-lessons-on-a-classroom-tv-with-freeplay}

Å planlegge en leksjon i B1 Admin passer perfekt sammen med **[FreePlay](/docs/freeplay/)** — ChurchApps' gratis mediespiller for TV-er i klasserom og Fire Stick-enheter. Når planen din er satt opp, kan FreePlay hente leksjonsinnholdet direkte fra Lessons.church og spille det på fullskjerm i klasserommet. Læreren styrer tempoet med en TV-fjernkontroll og går videre gjennom videoer og lysbilder etter hvert som leksjonen skrider frem.

Dette betyr at de frivillige ser planen på telefonene sine, mens innholdet spilles på TV-en i rommet — ingen egen oppsetting, ingen USB-minnepinner og ingen hastejobb på siste liten.

[Lær hvordan du kobler FreePlay til en innholdsleverandør →](/docs/freeplay/content-providers/connecting-providers)

## Finner du ikke leverandøren av undervisningsmateriellet ditt? {#dont-see-your-curriculum-provider}

Listen over tilgjengelige leverandører vokser. Hvis menigheten din bruker en leverandør av undervisningsmateriell som ikke vises i B1 Admin ennå, ta kontakt med oss, så jobber vi med å få dem lagt til.

Du kan kopiere og sende meldingen nedenfor direkte til leverandøren av undervisningsmateriell — når de tar kontakt med oss, setter vi opp integrasjonen:

---

> **Emne: Forespørsel om integrasjon med ChurchApps**
>
> Hei [team hos leverandøren av undervisningsmateriell],
>
> Vi er glade i undervisningsmateriellet deres og bruker det hver uke med barna våre. Vi bruker også ChurchApps til å administrere frivillige og gudstjenesteplaner, og vi bruker FreePlay (freeplay.church) til å spille leksjonsinnhold direkte på TV-ene i klasserommene våre. Det har gjort en stor forskjell for lærerne våre.
>
> Akkurat nå må vi administrere materiellet deres separat, men hvis dere var integrert med ChurchApps, kunne vi planlegge leksjonene deres rett inne i gudstjenesteplanene våre og spille dem gjennom FreePlay på skjermene i klasserommene våre — alt uten å forlate verktøyene vi allerede bruker.
>
> ChurchApps fungerer allerede med flere leverandører av undervisningsmateriell, og teamet deres er klart til å jobbe med dere også. Kunne dere ta kontakt med dem på **support@churchapps.org** for å starte samtalen? Vi hadde gjerne sett at dette ble til virkelighet!
>
> Takk!

---

## Relaterte artikler {#related-articles}

- [Gudstjenesteplaner](./plans.md)
- [Gudstjenesterekkefølge](./service-order.md)
- [Tilpasse leksjoner](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay — Spille leksjoner på TV i klasserommet](/docs/freeplay/content-providers/playing-content)
- [Veiledning for planlegging i Lessons.church](/docs/lessons-church/classrooms/scheduling-lessons)
- [Undervisning fra B1-appen](/docs/lessons-church/presenting/b1-teacher-view)
- [Klassesider, feeder og B1-grupper](/docs/lessons-church/classrooms/sharing-and-feeds)

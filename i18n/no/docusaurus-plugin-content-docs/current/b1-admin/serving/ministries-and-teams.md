---
title: "Tjenesteområder, team og plantyper"
description: "Sett opp tjenesteområdet i B1 Admin: opprett tjenesteområder, legg til tjenestelag og ledere, opprett og rediger plantyper, og koble til innholdsleverandører før du lager din første plan."
---

# Tjenesteområder, team og plantyper

<div class="article-intro">

Alt i tjenesteområdet bygger på tre byggeklosser. Et **tjenesteområde** er en avdeling, for eksempel Tilbedelse eller Barn; det eier sine plantyper, team og innholdsleverandører. Et **tjenestelag** er en gruppe frivillige innenfor et tjenesteområde som posisjoner kan fylles fra. En **plantype** er en gjentakende type gudstjeneste innenfor et tjenesteområde, for eksempel «Søndag kl. 09.00» eller «Barneklubb», og den inneholder selve planene. Sett disse opp én gang, så bygger hver ukes plan på dem.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Legg til de frivillige dine i [personkatalogen](../people/adding-people.md)
- For å opprette tjenesteområder og team trenger du tillatelsen **Rediger grupper** (se [Roller og tillatelser](../settings/roles-permissions.md)); tjenesteområder og team er grupper i bakgrunnen
- For å opprette plantyper trenger du enten tillatelsen **Planer: Rediger** eller å være leder for tjenesteområdet

</div>

## Tjenestesiden

Åpne [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre i B1 Admin), utvid **Tjeneste** og klikk på **Planer**. Siden er organisert etter tjenesteområde:

- Tjenesteområdene dine vises som faner øverst. Klikk på en fane for å arbeide i det tjenesteområdet; navnet blir sidetittelen.
- Hvis du er administrator, bestemmer bryteren **Mine** / **Alle** hvilke faner du ser. **Mine** viser tjenesteområdene du er medlem av, pluss alle tjenesteområder uten medlemmer ennå; **Alle** viser alle tjenesteområdene. Hvis du velger et tjenesteområde du ikke er medlem av, og bytter tilbake til **Mine**, forteller siden deg: *«Tjenesteområdene dine er skjult fordi du ikke er medlem. Velg «Alle» ovenfor for å se dem.»*
- Når menigheten din har mer enn seks tjenesteområder, vises en boks **Finn et tjenesteområde**, slik at du kan filtrere fanene på navn.
- Det valgte tjenesteområdet viser tre kort: **Plantyper** og **Tjenestelag** ved siden av hverandre, og **Innholdsleverandører** under. Kortet **Innholdsleverandører** vises bare for personer med tillatelsen **Planer: Rediger**.

Ansatte som ikke er administratorer, ser bare tjenesteområdene de er medlem av. Ledere for et tjenesteområde kan opprette plantyper og planer og administrere tjenestelaget for det uten tillatelsen Planer: Rediger. Andre medlemmer kan se planene, men ikke endre dem.

## Opprette et tjenesteområde

1. På tjenestesiden klikker du på **Legg til tjenesteområde** øverst til høyre. Skjemaet **Nytt tjenesteområde** åpnes under fanene.
2. Skriv inn et **Navn** (for eksempel «Tilbedelse» eller «Barnearbeid»).
3. Klikk på **Legg til**.

Du blir automatisk lagt til som medlem av det nye tjenesteområdet, slik at det vises under **Mine** med én gang. Knappen **Legg til tjenesteområde** vises bare for personer med tillatelsen **Rediger grupper**.

### Redigere et tjenesteområde og dets ledere

Klikk på **Rediger tjenesteområde** øverst på tjenestesiden for å åpne gruppesiden til tjenesteområdet. Et tjenesteområde er en gruppe med *tjenesteområde*-merket, så du administrerer det som enhver annen gruppe:

- Legg til eller fjern ansatte og frivillige som hører til under **Medlemmer** (se [Gruppemedlemmer](../groups/group-members.md)). Medlemmer av et tjenesteområde kan se planene sine i B1 Admin, og lederne kan redigere dem. Personer kan ikke bli med i et tjenesteområde selv på B1.church, uansett hva innstillingen **Enrollment** sier.
- Klikk på stjernen (**Gjør til leder**) ved siden av et medlem for å merke dem som leder. Tjenesteområdelederne er de B1 varsler når en frivillig godtar eller avslår et oppdrag, når en planlagt leksjon ikke kunne kortes ned som forventet, og når [varsler om lederhull](./plans.md#leader-gap-alerts) sendes ut. Et steg for [bekreftelse av tjenesteoppdrag](./workflows.md#serving-assignment-confirmations) i en arbeidsflyt uten standardmottaker faller også tilbake til tjenesteområdets leder.
- Bruk gruppens knapp **Rediger** for å gi tjenesteområdet nytt navn eller slette det.

## Opprette tjenestelag {#creating-serving-teams}

Tjenestelag er gruppene med frivillige som posisjoner henter fra. Et lag hører til ett tjenesteområde.

1. Velg tjenesteområdets fane på tjenestesiden.
2. I kortet **Tjenestelag** klikker du på **Opprett tjenestelag** (eller **Nytt tjenestelag** når tjenesteområdet har minst ett lag). Skjemaet **Nytt lag** åpnes.
3. Skriv inn et **Navn** (for eksempel «Vokal», «Lyd og media» eller «Velkomstteam») og klikk på **Legg til**.

Kortet viser hvert lag med antall **Medlemmer**. Klikk på et lags navn for å åpne det. Siden til et lag viser to ting:

- **Medlemmer** -- søk etter personer og legg dem til, fjern dem, eller merk dem som ledere med stjernen (**Gjør til leder**). Se [Gruppemedlemmer](../groups/group-members.md).
- **Datoer for fravær** -- datoene medlemmene har sagt at de ikke kan tjene, med **Legg til fravær** slik at ansatte kan registrere en dato på vegne av en frivillig. Se [Datoer for fravær](./plans.md#block-out-dates).

Når du legger til en posisjon i en plan, velger du ett av disse lagene som **Frivilliggruppe**. Bare medlemmene av det laget tilbys i dialogen **Tildel posisjon**, og de brukes av **Automatisk tildeling**. Hold derfor lagene små og spesifikke (ett for vokalister, ett for lyd osv.) i stedet for ett stort «Tilbedelse»-lag.

:::tip
Et lag kan brukes av posisjoner i alle plantyper i tjenesteområdet, så du trenger bare ett lag for «Lyd og media», selv om du har både en plan kl. 09.00 og en plan kl. 11.00.
:::

## Opprette en plantype

En plantype samler planene for én gjentakende gudstjeneste. Påminnelser, varsler til ledere, maler, tilknyttede grupper, feed for digital skilting og kutting av leksjoner settes alle per plantype.

1. Velg tjenesteområdets fane på tjenestesiden.
2. I kortet **Plantyper** klikker du på **Opprett plantype** (eller **Legg til plantype** når en finnes). Dialogen **Legg til plantype** åpnes.
3. Skriv inn **Navn på plantype** -- navnet på gudstjenesten, for eksempel «Søndag morgen», «Onsdag ungdom» eller «Barneklubb».
4. Klikk på **Lagre**.

Plantypen vises nå i kortet med to lenker: **Oversikt** åpner [Planoversikten](./plans-overview.md) for den, og **Rediger** åpner dialogen igjen. Klikk på plantypens navn for å åpne siden for plantypen.

### Siden for plantypen

Siden for plantypen viser planene og er der mesteparten av arbeidet fra uke til uke starter. Øverst finner du:

- **Planer** går tilbake til tjenestesiden.
- **Oversikt** åpner [Planoversikten](./plans-overview.md) for denne plantypen.
- **Tilknyttede grupper** hopper til delen der du velger hvilke grupper som ser disse planene i medlemsappen (se [Tilknytte grupper til en plantype](./plans.md#associating-groups-with-a-plan-type)).
- **Digital skilting** åpner dialogen for feed til TV-er i lobbyen (se [Digital skilting](./digital-signage.md)).
- **Ny plan** starter en plan (se [Opprette en plan](./plans.md#creating-a-plan)).

Over planlisten åpner **Planlegg leksjon** leksjonsmenyen (**Planlegg leksjon**, **Planlegg i bulk**, **Bruk årsplan**; se [Planlegge leksjoner](./scheduling-lessons.md)), og **Maler** åpner [plan-malene](./plan-templates.md) for tjenesteområdet. Bytt mellom **Kommende** og **Tidligere** planer med knappene over tabellen. Hver rad viser planens **Navn**, **Tjenestedato** og om den har en **Gudstjenesteorden**, med en lenke **Rediger** som åpner innstillingene for planen.

### Redigere eller slette en plantype

1. I kortet **Plantyper** klikker du på **Rediger** ved siden av plantypen. Dialogen **Rediger plantype** åpnes.
2. Endre **Navn på plantype** hvis det trengs.
3. Hvis en [kutting av leksjoner](./scheduling-lessons.md#keeping-only-part-of-every-lesson) er lagret for denne plantypen, vises en linje som *«Kutting av leksjoner: 4 deler beholdt, lagret fra 5. okt. (1. okt. 2026)»* under navnet, med en lenke **Fjern** som sletter den.
4. Utvid **Påminnelser** for å sette opp [påminnelser til frivillige](./plans.md#volunteer-reminders) og [varsler om lederhull](./plans.md#leader-gap-alerts) for planer av denne typen, og klikk på **Lagre påminnelser** inne i den delen.
5. Klikk på **Lagre** for å beholde endringene, eller på **Slett** for å fjerne plantypen etter bekreftelse.

:::warning
Når du sletter en plantype, slettes ikke planene én for én, men de vises ikke lenger noe sted i tjenesteområdet, og eventuelt feed for digital skilting eller tidsplan i FreePlay som peker på plantypen, finner ikke lenger en gjeldende plan. Flytt eller slett først de planene du fortsatt trenger.
:::

## Koble til innholdsleverandører

Kortet **Innholdsleverandører** nederst på tjenesteområdets tjenestesiden kobler til kilder for læreplaner og filer -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive og OneDrive -- slik at leksjoner og filer kan planlegges inn i dette tjenesteområdets planer. Klikk på **Koble til ny leverandør** for å koble til en. Tilkoblingen gjelder per tjenesteområde, så et ungdomsområde og et barneområde kobler til hver sin konto. Se [Planlegge leksjoner](./scheduling-lessons.md#link-your-lessonschurch-account) for trinnvise instruksjoner og for hva knappene **Oppdater** og **Koble fra** gjør.

## Hvem kan gjøre hva

| Oppgave | Krever |
|---|---|
| Legge til et tjenesteområde, legge til et lag, gi nytt navn til eller slette noe av dette, endre medlemmer og ledere | Tillatelsen **Rediger grupper** |
| Legge til, redigere eller slette en plantype; opprette og redigere planer, posisjoner, tildelinger, tidspunkter og gudstjenesteorden | Tillatelsen **Planer: Rediger**, eller å være leder for planens tjenesteområde |
| Registrere datoer for fravær for en frivillig på lagsiden | Tillatelsen **Planer: Rediger** |
| Bruke redigeringsverktøyene i Planoversikten (tildele fra rutenettet, Automatisk planlegging, e-post eller tekst til frivillige) | Tillatelsen **Planer: Rediger** (tjenesteledere og medlemmer uten den ser rutenettet skrivebeskyttet) |
| Koble til eller fra en innholdsleverandør | Tillatelsen **Planer: Rediger** |

## Relaterte artikler

- [Gudstjenesteplaner](./plans.md) -- opprett planer og tildel lagene dine til posisjoner
- [Planoversikt](./plans-overview.md) -- se bemanningen for en plantype over mange uker
- [Planlegge leksjoner](./scheduling-lessons.md) -- koble til leverandører og planlegg læreplaner inn i en plantype
- [Gruppemedlemmer](../groups/group-members.md) -- legg til personer i tjenesteområder og lag
- [Roller og tillatelser](../settings/roles-permissions.md) -- gi tillatelsene Rediger grupper og Planer: Rediger

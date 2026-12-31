---
title: "Referanse for giveinnstillinger"
description: "Hvert felt i B1 Admins seksjon Settings > Giving forklart: betalingsleverandør og nøkler, bryteren for transaksjonsgebyr, valuta, satser for behandlingsgebyr, oppgavevalg og personvern for gaver."
---

# Referanse for giveinnstillinger

<div class="article-intro">

All konfigurasjon av menighetens giving ligger i én seksjon under **Settings**. Denne siden gjennomgår hvert felt i **Settings > Giving** og den tilhørende seksjonen **Giving privacy**, forklarer hva hvert av dem gjør, og viser deg til artikkelen som dekker det i dybden. Bruk den når du er usikker på hva en innstilling endrer før du rører ved den.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger tillatelsen **Edit Settings** under **Donations**. Seksjonen **Giving** vises ikke på siden Settings uten den
- Ha leverandørens API-nøkler for hånden hvis du kobler til en betalingsløsning (se [Oppsett av nettbasert giving](online-giving-setup.md))

</div>

## Åpne seksjonen

Åpne [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), klikk på **Settings**, og klikk på **Giving** i listen til venstre (knappen **Statement format** på siden Giving Statements tar deg hit også). Visningen som bare kan leses, viser leverandør og valuta, for eksempel «Stripe · USD». Klikk på **Edit** for å endre noe. Alle feltene nedenfor lagres sammen når du klikker på **Save**, og **Cancel** forkaster endringene.

## E-post når innstillingene for gaver endres {#change-alerts}

Når en endring kan påvirke hvor gavene dine går, sender B1 e-post til alle som kan redigere menighetens innstillinger. E-posten, «Your online giving settings changed», forteller hvem som gjorde endringen og hva den besto i: gavebehandling satt opp eller fjernet, en ny leverandør, nye kontonøkler, en annen modus eller andre leverandørinnstillinger. Nøklene tas aldri med. Endringer av bare gebyrer eller valuta, eller lagring uten endringer, sender ingenting.

Hvis du får denne e-posten og ikke ventet den, sjekk seksjonen **Giving** og spør personen som er nevnt i den.

## Betalingsløsning

### Leverandør

Hvilket selskap som behandler de nettbaserte gavene dine: **None**, **Stripe**, **Kingdom Funding**, **Paystack** eller **PawaPay** (mobilpenger). **PayPal** vises bare hvis menigheten din allerede var koblet til den; den tilbys ikke for nye oppsett. Når du velger en leverandør, vises leverandørens oppsettsetning med en lenke til dashbordet og feltene nedenfor.

Velg **None** for å slå av nettbasert giving. B1 fjerner den lagrede betalingsløsningen (inkludert nøklene), og giveskjemaet på nettsiden slutter å ta imot gaver. Registrerte gaver påvirkes ikke, og du kan fortsatt velge en **Currency** for gavene du skriver inn for hånd.

### Nøkkelfelt

Feltene avhenger av leverandøren:

| Leverandør | Felt |
|----------|--------|
| Stripe | **Public Key**, **Secret Key** |
| Kingdom Funding | **Tokenization Key**, **Source Key**, **Webhook Key** |
| Paystack | **Public Key**, **Secret Key** |
| PawaPay | **Mode** (**Live** eller **Test (sandbox)**), **API Token** |
| PayPal (eksisterende menigheter) | **Client ID**, **Client Secret** |

Hemmelige felt vises aldri igjen etter lagring; de vises som `********`. La et hemmelig felt stå tomt for å beholde den lagrede verdien, eller lim inn en ny nøkkel for å erstatte den. Første gang du velger en leverandør, og hver gang du bytter fra én leverandør til en annen, er den hemmelige nøkkelen påkrevd, og B1 nekter å lagre med meldingen «Please enter the secret/private key for this provider before saving.»

For Kingdom Funding, Paystack og PawaPay vises en **webhook-URL** under leverandørsetningen, med en kopieringsknapp; lim den inn i leverandørens dashbord, slik at B1 får vite om fullførte og gjentakende betalinger. Hvis **Webhook Key** for Kingdom Funding mangler, viser en advarsel at betalingsoppdateringer blir avvist: skriv inn nøkkelen og lagre, og bruk deretter **Import Missing Gifts** for å hente inn alt B1 ikke ble informert om. Stripe krever ikke noe manuelt webhook-trinn: B1 registrerer sin egen webhook hos Stripe når du lagrer, og det er også grunnen til at ny lagring oppdaterer hvilke hendelser Stripe sender (se [Mislykkede gaver](failed-gifts.md)).

### Bryteren for transaksjonsgebyr {#transaction-fee-switch}

Bryteren **Transaction Fee** (hjelpeikonet sier «Automatically forces users to cover the transaction fees») styrer om det er givers valg å dekke behandlingsgebyret, eller om det er påkrevd:

- **Av** (standard) -- giveskjemaet viser en avkrysningsboks: «I'll generously add ... to cover the transaction fees so you can keep 100% of my donation.» Giverne bestemmer.
- **På** -- gebyret legges alltid til. Skjemaet viser «Transaction fees of ... are applied.» uten avkrysningsboks, og **Total Donation Amount** inkluderer gebyret.

Uansett beregnes gebyret ut fra satsene under [Gebyrer og oppgaver](#fees-and-statements), gaven registreres til fondsbeløpet giveren valgte, og det ekstra beløpet vises som **Transaction Fee** i takk-e-posten til giveren. B1 tar ingen andel selv.

### Valuta

Valutaen menigheten din gir og registrerer i. Når en leverandør er valgt, inneholder listen valutaene som leverandøren støtter, og en merknad minner deg på å aktivere samme valuta i leverandørens dashbord. Med **None** vises alle valutaer med merknaden «The currency your church records gifts in.» Se [Velge valuta](online-giving-setup.md#choosing-your-currency) og [Flervalutastøtte](multi-currency.md).

## Gebyrer og oppgaver {#fees-and-statements}

### Satser for behandlingsgebyr {#processing-fee-rates}

Disse satsene brukes til å beregne gebyret som vises til givere (og til betalte påmeldinger til arrangementer). Feltene som vises, avhenger av leverandøren:

| Leverandør | Felt | Startverdier |
|----------|--------|-----------------|
| Stripe | **Flat Rate [ Credit Card ]**, **Transaction Fee [ Credit Card ]** (prosent) | Stripes standardsats for valutaen din, for eksempel 0.30 og 2.9 i USD |
| Stripe, kun USD | **Flat Rate [ ACH ]** (prosent), **Hard limit [ ACH ]** (beløp) | 0.8 og 5 |
| PayPal | **Flat Rate [ PayPal ]**, **Transaction Fee [ PayPal ]** | 0.30 og 2.9 |
| Kingdom Funding | **Flat Rate [ Kingdom Funding ]**, **Transaction Fee [ Kingdom Funding ]** | 0.30 og 2.9 |
| PawaPay | **Flat Rate [ Mobile Money ]**, **Transaction Fee [ Mobile Money ]** | Tom (ingen avgift tilbys før du legger inn satsene dine) |
| Kingdom Funding, bankgaver | **Flat Rate [ Kingdom Funding ACH ]**, **Transaction Fee [ Kingdom Funding ACH ]** | Tomt (bankgaver bruker kortsatsene til Kingdom Funding) |

Kortgebyret beregnes slik at menigheten din får hele gaven etter at behandleren har tatt sin andel: `(gift + flat rate) / (1 − percent) − gift`. For en kortgave på 100,00 med 0,30 og 2,9 % blir giveren bedt om 3,30. ACH-gebyret for Stripe beregnes på samme måte ut fra ACH-prosenten (uten fast beløp), og begrenses deretter av **Hard limit**: for en bankgave på 100,00 med 0,8 % blir giveren bedt om 0,81. Hvis du har forhandlet frem satser med leverandøren din, legger du dem inn her, slik at beløpet du ber givere om, stemmer med det du faktisk belastes. Hvis du tømmer et felt, settes standardverdien tilbake.

### Bankgebyr for Kingdom Funding (ACH) {#kingdom-funding-ach-fees}

Med Kingdom Funding bruker kortgaver **Flat Rate [ Kingdom Funding ]** og **Transaction Fee [ Kingdom Funding ]**, mens bankkontogaver (ACH) bruker **Flat Rate [ Kingdom Funding ACH ]** og **Transaction Fee [ Kingdom Funding ACH ]**. Hjelpeteksten under feltene oppsummerer det: «Leave the ACH fields empty to charge the card fee, or enter 0 for no fee.»

- **Tomt** (standard) -- den delen av bankgebyret bruker kortverdien, vist i grått i det tomme feltet. Hvert ACH-felt faller tilbake på seg selv, så du kan bare angi prosenten og beholde den faste kortsatsen.
- **0** -- ingen gebyr for den delen. Skriv 0 i begge ACH-feltene for å ta ingen gebyr for bankgaver.
- **Annen verdi** -- brukes for bankgaver i stedet for kortverdien.

Bankgebyret bruker samme formel som kortgebyret, slik at menigheten får hele gaven. For eksempel, med **Transaction Fee [ Kingdom Funding ACH ]** på 3 og **Flat Rate [ Kingdom Funding ACH ]** på 0, blir giveren bedt om 3,09 for en bankgave på 100,00. På gaveskjemaet følger gebyret giverens valg av **Card** / **Bank (ACH)**, og beregnes på nytt når de bytter.

:::info
Endrer du **Currency**, fylles kortgebyrfeltene på nytt med leverandørens standardsatser for den valutaen, men bare hvis du aldri har lagret egne verdier. Satser du har lagret, beholdes.
:::

### Oppgavefelt {#statement-fields}

Resten av seksjonen styrer utskrevne giveroppgaver og hva medlemmene ser av sin egen historikk:

- **Statement Format** -- **Standard**, **Canada - CRA official receipt**, **Australia** eller **New Zealand**. Se [Kvitteringsformater for Canada, Australia og New Zealand](giving-statements.md#receipt-formats-for-canada-australia-and-new-zealand).
- **Tax ID** (kalt **CRA Registration Number**, **ABN** eller **NZ Charity Registration Number** for disse formatene) og **Organization Address** -- se [Tax ID og organisasjonsadresse](giving-statements.md#tax-id-and-organization-address).
- **Authorized Signatory Name** og, for Canada, **City of Issue** -- vises bare for landsformatene.
- **Member Giving History** -- **All years**, **Through 2025** (eller et annet år), eller **Hidden**. Se [Hva medlemmene ser i B1.church](giving-statements.md#what-members-see-in-b1church).
- **Statement Year Starts In** -- den første måneden i oppgaveåret ditt; **January** med mindre skatteåret ditt er annerledes. Se [Startmåned for oppgaveåret](giving-statements.md#statement-year-start-month).
- **Tax Disclaimer** -- din egen tekst i stedet for setningen om at det ikke er gitt noen varer eller tjenester. Se [Skatteforbehold](giving-statements.md#tax-disclaimer).
- **Giving Note** -- skrives ut nederst på oppgavene og vises på medlemmenes givingsider, for eksempel retningslinjene for refusjon.

## Personvern for gaver

**Giving privacy** er en egen seksjon i listen under Settings, rett under **Giving**. Den ene bryteren, **Hide giving on person records until clicked**, holder beløpene skjult på personposten til noen med tilgang til giving klikker på **Show giving**. Oppsummeringsraden for seksjonen viser **Shown** eller **Hidden until clicked**. Se [Personvern for gaver](../settings/church-settings.md#giving-privacy) for gjennomgangen, og [Giving på en persons post](person-giving.md) for hvordan kortet ser ut i begge tilfeller.

## Relaterte artikler

- [Oppsett av nettbasert giving](online-giving-setup.md) -- trinnvis tilkobling av leverandøren
- [Giveroppgaver](giving-statements.md) -- oppgaveinnstillingene i dybden
- [Flervalutastøtte](multi-currency.md) -- hvordan valutainnstillingen påvirker totalbeløpene
- [Menighetsinnstillinger](../settings/church-settings.md) -- resten av siden Settings

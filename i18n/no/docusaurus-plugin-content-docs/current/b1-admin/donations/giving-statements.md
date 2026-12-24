---
title: "Gaveoversikter"
description: "Lag årlige gaveoversikter for alle givere i B1 Admin, og last dem ned som CSV-filer eller skriv dem ut for utsending med skattefradragsberettigede summer."
---

# Gaveoversikter

<div class="article-intro">

Ved slutten av hvert år trenger giverne dine en oppsummering av sin skattefradragsberettigede giving til sine egne arkiver. B1 Admin gjør det enkelt å lage disse oversiktene for alle givere samtidig, og sparer deg for mange timer manuelt arbeid.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Kontroller at dine [fond](funds.md) er riktig merket som **Tax Deductible** – bare gaver til skattefradragsberettigede fond vises på oversiktene
- Sørg for at alle gaver er [registrert](recording-donations.md), og at eventuelle nettransaksjoner er [importert fra Stripe](stripe-import.md)
- Du trenger tillatelsen **View Donation Summaries** for å åpne siden, og **View Donations** for at gavene for året skal lastes; endring av oversiktsinnstillingene krever **Edit Settings**

</div>

## Åpne gaveoversikter {#accessing-giving-statements}

1. I **B1 Admin** åpner du [hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre) og utvider **Donations**.
2. Klikk **Giving Statements**. Siden **Batch Giving Statements** åpnes.

## Lage oversikter {#generating-statements}

1. I panelet **Select Year** velger du **Year** i nedtrekkslisten. Du kan velge inneværende år eller et av de fem foregående årene. Hvis oversiktsåret ditt ikke starter i januar (se [Startmåned for oversiktsåret](#statement-year-start-month)), viser hvert valg hele perioden, for eksempel «July 2025 – June 2026».
2. Siden laster bare gavene som er datert i oversiktsåret (1. januar til 31. desember, hvis du ikke har endret startmåneden), slik at den åpnes raskt selv om menigheten din har mange års givehistorikk. Når du velger et annet år, oppdateres oppsummeringen med gavene for det året. Panelet **Summary** under året viser statistikk for det året, og teller de samme gavene som oversiktene inkluderer (gaver som bare er gitt til fond som ikke er skattefradragsberettiget, utelates):
   - **Total Donors** – antall personer som ga
   - **Total Donations** – antall enkeltgaveregistreringer
   - **Total Amount** – samlet beløp for deres giving

## Laste ned oversikter {#downloading-statements}

Panelet **Download Options** gir deg to alternativer for å få oversiktene ut til giverne:

### Last ned som CSV-filer {#download-as-csv-files}

Under **Individual CSV Files** klikker du **Download ZIP** (knappen viser antall filer) for å laste ned en ZIP-fil med en egen CSV-fil for hver giver. Dette er nyttig hvis du vil sende oversiktene enkeltvis på e-post eller importere dem til et annet system.

ZIP-filen heter `giving_statements_2026.zip`. Inni den har hver fil navnet `LastName_FirstName_<person id>_2026_donations.csv` og har én rad per fond giveren ga til for hver gave, med kolonnene `amount`, `donationDate`, `fundName`, `method`, `methodDetails` og `memo`. Interne notater er ikke med. Anonyme gaver har ingen giver og er ikke med i ZIP-filen.

### Skriv ut alle oversikter {#print-all-statements}

Under **Printable Statements** klikker du **Print All** (knappen viser antall oversikter) for å åpne en utskriftsvennlig visning av alle givernes oversikter for valgt år i nettleseren. Mens den lastes, ser du «Loading statements...»; klikk deretter **Print** øverst til høyre (eller bruk nettleserens utskriftsfunksjon) for å sende dem til skriveren, eller **Close** for å gå tilbake. Hver oversikt starter på en ny side, slik at de er klare til å brettes og sendes i post, og oversiktene er sortert etter giverens etternavn, deretter fornavn. Når utskriftsdialogen lukkes, går siden tilbake til Giving Statements av seg selv.

Hvis du har lastet opp en **Light Background Logo** under [Nettside > Utseende](../website/appearance.md), skrives den ut midtstilt øverst på hver oversikt, over oversiktens tittel. Dette gjelder for **Print All**, for oversikten til én giver som skrives ut fra personposten, og for oversiktene medlemmene selv skriver ut fra siden **Giving** på B1.church.

:::tip
Kjør oversiktene tidlig i januar mens registreringene dine er friske. Kontroller at fondene dine er riktig merket som skattefradragsberettiget før du lager oversiktene – bare gaver til skattefradragsberettigede fond er med.
:::

:::info
Gaveoversikter inkluderer bare gaver tilordnet fond der innstillingen **Tax Deductible** er slått på. Hvis et fond ikke er merket som skattefradragsberettiget, vises ikke gavene til fondet på oversikten. Du kan administrere denne innstillingen på siden [Fond](funds.md).
:::

## Hva som står på en oversikt {#whats-on-a-statement}

Hver oversikt – fra **Print All**, en enkelt givers **Statement** på [personposten](person-giving.md#the-giving-view), eller den medlemmet skriver ut i B1.church – bruker samme oppsett:

1. Menighetens logo (hvis lastet opp) og tittelen **2026 Annual Giving Statement**, periodelinjen («Period: Jan 1 - Dec 31, 2026», eller de nøyaktige datoene for et oversiktsår som ikke starter i januar), og datoen og klokkeslettet den ble utstedt.
2. **Donor Information** – giverens navn, adresse, mobiltelefon, e-post og **Donor Number** når de har et, ved siden av **Organization**, menighetens navn og adresse (eller **Organization Address** og **Tax ID** fra oversiktsinnstillingene).
3. For formatene for Canada, Australia og New Zealand: den offisielle kvitteringsblokken.
4. **Statement Summary** – tallet **Total Contributions** og en tabell **Fund Breakdown** med totalen gitt til hvert fond.
5. **Contribution Details** – hver gave med **Date**, **Method**, **Fund**, **Memo** (bare når minst én gave har et) og **Amount**, avsluttet med en rad **Total Contributions**.
6. **Pledge Progress** – bare for givere med et [kampanjeløfte](campaigns.md) eller gaver til et kampanjefond: hver **Campaign** med beløpet **Pledged**, beløpet **Given** og løftets **Status**.
7. En **Note** om at oversikten oppsummerer bidrag mottatt i løpet av året, skatteforbeholdet, og din **Giving Note** hvis du har angitt en.

En gave som bare gikk til fond som ikke er skattefradragsberettiget, utelates helt. En gave delt mellom et skattefradragsberettiget og et ikke-skattefradragsberettiget fond listes med begge linjene, og i landsformatene rapporteres den ikke-skattefradragsberettigede delen separat som «Gifts not eligible for a tax receipt».

## Oversiktsinnstillinger {#statement-settings}

Klikk **Statement format** øverst på siden Giving Statements, eller gå til **Settings** og klikk redigeringsknappen i seksjonen **Giving**. Oversiktsfeltene ligger under **Fees & statements**. Klikk **Save** når du er ferdig. Disse innstillingene gjelder for **Print All**, en enkelt givers oversikt som skrives ut fra personposten, enkeltgavekvitteringer, og oversiktene medlemmene skriver ut fra B1.church.

### Tax ID og organisasjonsadresse {#tax-id-and-organization-address}

På formatet **Standard** fyller du inn **Tax ID** (organisasjonsnummer eller annet skattenummer) og **Organization Address** for å skrive dem ut på alle oversikter og kvitteringer:

- **Organization Address** erstatter kirkeadressen fra menighetsprofilen i Organization-boksen øverst på oversikten. La den stå tom for å fortsette å bruke adressen fra menighetsprofilen.
- **Tax ID** skrives ut under adressen som «Tax ID: ...». La den stå tom, så skrives ingen Tax ID-linje ut.

For formatene for Canada, Australia og New Zealand har samme boks en etikett med landets registreringsnummer, og begge verdiene skrives ut i den offisielle kvitteringsblokken i stedet (se nedenfor).

### Skatteforbehold {#tax-disclaimer}

Hver oversikt avsluttes med en standardsetning om at menigheten din er en registrert ideell organisasjon, og at det ikke ble gitt varer eller tjenester i bytte mot gavene, bortsett fra immaterielle religiøse goder. For å bruke din egen formulering skriver du den inn i **Tax Disclaimer**. Teksten din erstatter standardsetningen på oversikter og kvitteringer. Skriv `{churchName}` der du vil at menighetens navn skal settes inn. La boksen stå tom for å beholde standardformuleringen.

Forbeholdet skrives ut som ren tekst, og linjeskift beholdes. På en enkeltgavekvittering følger det samme regel som standardsetningen: det utelates når en del av gaven gikk til et fond som ikke er skattefradragsberettiget.

### Startmåned for oversiktsåret {#statement-year-start-month}

Hvis skatteåret eller regnskapsåret ditt ikke følger kalenderåret, setter du **Statement Year Starts In** til første måned, for eksempel **July** for et år fra juli til juni. Den står på **January**, og menigheter som lar den stå der, ser ingen endring.

Med en annen måned valgt:

- Et oversiktsår får navn etter det året det starter i. Med en start i juli dekker «2025» 1. juli 2025 til 30. juni 2026, og vises som «2025–2026».
- Oversiktstittelen blir «2025–2026 Annual Giving Statement», og periodelinjen viser de nøyaktige datoene, for eksempel «Period: Jul 1, 2025 - Jun 30, 2026».
- Listen **Year** på denne siden, årsknappene på en persons giving-visning i **People**, listen **Member Giving History**, og medlemmenes historikk og oversikter i B1.church bruker alle disse oversiktsårene.

Enkeltgavekvitteringer påvirkes ikke, siden de dekker én enkelt gave.

## Givernummer på oversikter {#donor-numbers-on-statements}

Hvis en person har et **Donor Number** på [personposten](../people/adding-people.md), skrives det ut under navnet og adressen som «Donor Number: ...» på oversikten, i **Print All** og på enkeltgavekvitteringer. Medlemmer ser det også på oversiktene de skriver ut fra B1.church. Personer uten givernummer skrives ut som før.

## Gavenotater på oversikter {#gift-memos-on-statements}

Hver oversikt lister hver gave med dato, metode, fond og beløp. Når minst én gave på en oversikt har et **Memo**, legges det til en kolonne **Memo** etter fondet, slik at giveren kan se hva hver gave var ment for. Oversikter uten notater beholder oppsettet med fire kolonner. Et gaves **Notes** er interne og vises aldri på en oversikt. CSV-filene i ZIP-filen tar med memoet som siste kolonne.

For å få et formål med på oversikten, skriv det inn som gavens **Memo** når du [registrerer gaven](recording-donations.md), eller gi den et eget [fond](funds.md) hvis du vil ha den summert separat.

## Naturalgaver i giveroppgaver {#in-kind-gifts}

En naturalgave [registrert uten beløp](recording-donations.md#in-kind-gifts) står oppført med gjenstanden i kolonnen **Method** («In-Kind - Upright piano») og en tom **Amount**. Den legger ingenting til i **Total Contributions**, og et fond som bare har mottatt slike gaver, er utelatt fra **Fund Breakdown**. Kvitteringer for enkeltgaver og giveroppgaven et medlem skriver ut i B1.church, fungerer på samme måte. I CSV-filene i ZIP-filen er beløpet 0, og gjenstanden står i kolonnen `methodDetails`. En naturalgave som er registrert med et beløp, skrives ut med det beløpet og telles i summene.

## Kvitteringsformater for Canada, Australia og New Zealand {#receipt-formats-for-canada-australia-and-new-zealand}

Menigheter utenfor USA kan bytte oversikten til landets offisielle kvitteringsoppsett. Åpne [oversiktsinnstillingene](#statement-settings) og sett **Statement Format** (som starter på **Standard**) til **Canada - CRA official receipt**, **Australia** eller **New Zealand**, og fyll deretter inn feltene for det formatet: registreringsnummeret ditt (**CRA Registration Number**, **ABN** eller **NZ Charity Registration Number**), **Organization Address**, **Authorized Signatory Name** og for Canada **City of Issue**. Klikk **Save**.

Oversiktene får da den teksten skattemyndigheten forventer (for Canada, «Official Receipt for Income Tax Purposes» med CRA-referansen), et kvitteringsnummer i formen `YEAR-DONORID`, det kvalifiserende beløpet som bare telles fra skattefradragsberettigede fond, og en egen linje for eventuelle gaver til fond som ikke er skattefradragsberettiget. Givere ser den samme kvitteringsblokken når de skriver ut sin egen oversikt fra B1.church.

## Hva medlemmene ser i B1.church {#what-members-see-in-b1church}

Den samme innstillingsseksjonen **Giving** styrer hva medlemmene ser på sin egen giving-side i B1.church:

- **Member Giving History** velger hvilke år medlemmene kan se. **All years** er standard. **Through 2025** (eller et annet år, vist som **Through 2025–2026** når [oversiktsåret](#statement-year-start-month) ditt ikke starter i januar) stopper ved det året, slik at medlemmene ikke kan vise eller skrive ut et senere år før du gir tillatelse. Bruk dette for å holde inneværende år tilbake mens du fullfører rettelser og refusjoner. **Hidden** fjerner giverhistorikk, årssummer og utskrift av oversikter helt. Medlemmer kan fortsatt gi.
- **Giving Note** er en kort melding som vises på medlemmets giving-side og i givehistorikken, og skrives ut nederst på alle gaveoversikter, også oversiktene du skriver ut her. Bruk den til ting som refusjonspolicyen din.

Disse innstillingene endrer bare hva medlemmene ser. Du kan fortsatt skrive ut ethvert år fra denne siden.

## Neste steg {#next-steps}

Hvis du må gå gjennom gavedetaljer før du lager oversiktene, gå til siden [Gaverapporter](donation-reports.md) eller se enkelte [batcher](batches.md). For å skrive ut eller skrive ut på nytt én givers oversikt, åpner du personposten og bruker **Statement** i giving-visningen – se [Giving på en persons post](person-giving.md). Alle oversiktsinnstillingene finnes også i [Referanse for giving-innstillinger](giving-settings.md#statement-fields).

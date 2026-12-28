---
title: "Veiledning: Sett opp online gaver"
description: "Sett opp online gaver i B1 Admin ved å opprette gavefond, koble til Stripe og legge til en Gi-side på B1.church-nettstedet ditt for medlemmer."
---

# Sett opp online gaver

<div class="article-intro">

Gå gjennom alt som trengs for å ta imot online gaver i menigheten din -- fra å opprette gavefond, til å koble til Stripe for betalingsbehandling, til å dele gavesiden med menigheten din. Når du er ferdig, kan medlemmene gi online via nettstedet og mobilappen din.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- B1 Admin-konto med administratortilgang -- se [Roller og tillatelser](../people/roles-permissions.md)
- En Stripe-konto (opprett en gratis på [stripe.com](https://stripe.com) hvis du trenger det)

</div>

## Steg 1: Opprett gavefond

Fond er kategoriene givere kan gi til. Du trenger minst ett fond før du kan ta imot gaver.

Følg veiledningen om [Fond](../donations/funds.md) for å sette opp gavekategoriene dine:

1. I [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu), velg **Gaver > Fond** og klikk **Legg til fond**
2. Opprett de vanligste fondene dine (f.eks. "Generelt fond", "Byggefond", "Misjon")
3. Kryss av for **Skattefradragsberettiget** på fond der gavene skal med på årsoppgavene for gaver, og la **Synlig for givere** være avkrysset på fond givere skal kunne velge på nett
4. Legg eventuelt til en **Beskrivelse** for hvert fond. Givere ser den under fondet på gaveskjemaet

:::tip
Du kan legge til flere fond når som helst. Start med de vanligste gavekategoriene dine.
:::

## Steg 2: Koble til Stripe

Stripe håndterer all betalingsbehandling. Du kobler Stripe-kontoen din til B1 Admin, slik at gavene går inn på bankkontoen din.

Følg veiledningen [Oppsett av online gaver](../donations/online-giving-setup.md) for å koble til Stripe:

1. Logg inn på Stripe-dashbordet ditt og gå til **Utviklere > API-nøkler** for å finne din **Publiserbar nøkkel** og **Hemmelig nøkkel**
2. I B1 Admin går du til **Innstillinger**, klikker **Rediger** i delen **Giving**, og setter **Leverandør** til **Stripe**
3. Lim den publiserbare nøkkelen inn i **Offentlig nøkkel** og den hemmelige nøkkelen i **Hemmelig nøkkel**, kontroller **Valuta**, og klikk **Lagre**

B1 støtter også **Kingdom Funding**, **Paystack** (for menigheter i Afrika) og **PawaPay** (mobilpenger i Afrika) som gaveleverandører — se [Oppsett av online gaver](../donations/online-giving-setup.md).

:::warning
Stripe viser den hemmelige nøkkelen din bare én gang. Kopier og lagre den før du forlater Stripe-dashbordet. Hvis du mister den, må du lage en ny.
:::

## Steg 3: Legg til en gaveside på nettstedet ditt

Gjør det enkelt å gi ved å legge til en gaveside på B1-nettstedet ditt.

Følg veiledningene [Oppsett av online gaver](../donations/online-giving-setup.md) og [Administrere sider](../website/managing-pages.md) for å:

1. Legge til en fane **Gave** på B1.church-nettstedet ditt (eller et element **Gave** på en side i nettstedsbyggeren)
2. Gaveadressen din blir: `https://dittundernavn.b1.church/donate`
3. Medlemmer kan gi uten å logge inn (offentlig side), eller logge inn for å bruke lagrede betalingsmetoder og se gavehistorikken sin
4. For å sende givere rett til ett fond, klikk **Gavelenke** på det fondet under **Gaver > Fond** for å kopiere en lenke (eller laste ned en QR-kode) med fondet og beløpet forhåndsutfylt. For en lenke til selve gaveskjemaet, klikk **Lenke til gaveside** øverst på siden Fond
5. Kryss av for **Start som gjentakende gave** i en av dialogene for at skjemaet skal åpne på **Gjentakende**, for eksempel for en "gi månedlig"-oppfordring (se [Lenker som starter på en gjentakende gave](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Steg 4: Gjør en testgave

Før du kunngjør det for menigheten din, kontroller at alt fungerer.

1. Gjør en liten testgave for å kontrollere at flyten fungerer fra start til slutt
2. Kontroller at gaven vises i B1 Admin under **Gaver > Batcher**

:::tip
For å verifisere uten ekte belastninger, kan du først lagre Stripes testnøkler, og deretter erstatte dem med de ekte nøklene dine under **Innstillinger > Giving** før du kunngjør det for menigheten din.
:::

## Steg 5: Kunngjør for menigheten din

Gi beskjed slik at medlemmene vet at de kan gi online.

1. Del gaveadressen via nettstedet ditt, e-postnyhetsbrev, menighetsblader og sosiale medier
2. Medlemmer kan også gi via [B1-appen](../../b1-church/giving/index.md) -- gavefunksjonen er innebygd

:::info
Medlemmer som logger inn kan lagre betalingsmetoder, sette opp gjentakende gaver og se gavehistorikken sin. Anonym giving fungerer også -- ingen innlogging kreves.
:::

## Steg 6: Løpende administrasjon

Hold gaveregistreringene dine oppdatert, og lag rapporter gjennom hele året.

1. Online gaver registreres automatisk. Bruk [Importer manglende gaver](../donations/stripe-import.md) for å fange opp eventuelle Stripe- eller Kingdom Funding-transaksjoner som ikke ble synkronisert -- klikk **Forhåndsvisning** for å se hva som mangler, og deretter **Importer manglende**
2. [Vis gaverapporter](../donations/donation-reports.md) under **Gaver > Oppsummering** for å følge gavetrender og totaler per fond
3. Sjekk **Gaver > Mislykkede gaver** for gjentakende gaver der kortet ble avvist, og klikk **Prøv igjen** når giveren har oppdatert betalingsmetoden sin
4. [Lag årsoppgaver for gaver](../donations/giving-statements.md) for givernes skattedokumentasjon

:::tip
Kjør en forhåndsvisning av Importer manglende gaver før du avslutter hver måned, slik at registreringene dine samsvarer med betalingsleverandøren din. Se [veiledningen for årsrapporter](./year-end-reports.md) for hele prosessen ved årsslutt.
:::

## Du er ferdig!

Menigheten din tar nå imot online gaver. Medlemmene kan gi via nettstedet ditt, B1-appen, eller en hvilken som helst enhet med nettleser. Alle gaver registreres automatisk i B1 Admin.

## Relaterte artikler

- [Fond](../donations/funds.md) — opprett og administrer gavekategorier
- [Referanse for gaveinnstillinger](../donations/giving-settings.md) — alle leverandører, gebyrer og oppgavefelt, inkludert bryteren **Transaksjonsgebyr** som krever at givere dekker gebyrene
- [Mislykkede gaver](../donations/failed-gifts.md) — hva som skjer når et gjentakende kort avvises
- [Batcher](../donations/batches.md) — organiser gaver i grupper
- [Registrere gaver](../donations/recording-donations.md) — før inn kontant- og sjekkgaver manuelt
- [Importer manglende gaver](../donations/stripe-import.md) — hent inn nettransaksjoner i B1 Admin
- [Gaverapporter](../donations/donation-reports.md) — se gavetrender og totaler
- [Årsoppgaver for gaver](../donations/giving-statements.md) — lag skatteoppgaver for året
- [Gi gaver](../../b1-church/giving/making-donations.md) — givers opplevelse på B1.church og i B1-appen

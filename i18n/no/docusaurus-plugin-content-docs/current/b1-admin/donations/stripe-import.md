---
title: "Importer manglende gaver"
description: "Hent inn Stripe- eller Kingdom Funding-gaver som aldri nådde B1 Admin, til registreringene dine med en import som viser forhåndsvisning først og merker hver enkelt som ny, allerede importert eller hoppet over."
---

# Importer manglende gaver

<div class="article-intro">

Hvis du tar imot online gaver via Stripe eller Kingdom Funding, lar verktøyet Importer manglende gaver deg hente inn gaver som betalingsleverandøren din mottok, men som B1 Admin aldri registrerte, slik at alle gavedataene dine ligger på ett sted. Dette er spesielt nyttig for å fange opp transaksjoner som ikke ble synkronisert automatisk.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Fullfør [Oppsett av online gaver](online-giving-setup.md) for å koble Stripe eller Kingdom Funding til B1 Admin. Menyelementet **Importer manglende gaver** og lenken på siden Batcher vises bare når menighetens gaveleverandør er Stripe eller Kingdom Funding, og bare for personer som kan redigere gaver
- Kontroller at du har gaver i Stripe- eller Kingdom Funding-dashbordet for datoperioden du vil importere

</div>

## Slik fungerer det

Importprosessen bruker en arbeidsflyt i to steg: først forhåndsviser du hva som ville blitt importert, og deretter bekrefter du importen. Denne tørrkjøringen lar deg gå gjennom alt før det opprettes noen data.

## Importere transaksjoner

1. I **B1 Admin** går du til **Gaver > Importer manglende gaver**. (Du kan også klikke **Importer manglende gaver** øverst på siden **Batcher**.)
2. Siden **Importer manglende gaver** åpnes.
3. Under **Velg datoperiode** angir du **Startdato** og **Sluttdato** for transaksjonene du vil importere. Perioden starter 1. januar i år og går til i dag.
4. Klikk **Forhåndsvisning** for å kjøre en tørrkjøringskontroll. **Importer manglende** er deaktivert til en forhåndsvisning finner nye transaksjoner, og hvis du endrer en av datoene, fjernes forhåndsvisningen, slik at du må forhåndsvise den nye perioden først.

:::info Hvor langt tilbake Stripe går
For Stripe går listen tilbake til 1. februar 2026 for engangsgaver. Gjentakende gaver kan bare importeres for de siste rundt 30 dagene, fordi det er så lenge Stripe beholder postene B1 trenger for dem. En eldre gjentakende belastning vises som **Hoppet over**, selv om B1 aldri registrerte den, så sjekk giverens post og [legg til gaven manuelt](recording-donations.md) hvis den mangler.
:::

## Gå gjennom forhåndsvisningen

Forhåndsvisningen viser hver transaksjon med **Hendelses-ID** (Stripe-hendelsen, eller Kingdom Funding-transaksjons-ID-en), **Type**, **Beløp**, **Dato** og en **Status**:

- **Ny** -- denne transaksjonen er ikke importert ennå, og den vil bli tatt med hvis du fortsetter.
- **Allerede importert** -- denne transaksjonen finnes allerede i B1 Admin, og den hoppes over. B1 samsvarer på tre måter: hendelsen eller transaksjonen er allerede behandlet, transaksjons-ID-en står på en gave (slik gjenkjennes banke-gaver som gjør opp flere dager senere; kolonnen **Notater** sier "Samsvarte med eksisterende gave etter transaksjons-ID"), eller en gave med samme beløp, dato og giver finnes allerede ("Samsvarte med eksisterende gave etter beløp/dato/person").
- **Hoppet over** -- denne transaksjonen blir ikke importert. Kolonnen **Notater** forklarer hvorfor:
  - "Abonnementshendelse - håndtert av invoice.paid" (kun Stripe): belastningen hører til en gjentakende gave. Stripe rapporterer disse to ganger, én gang som belastning og én gang som betalt faktura, og B1 registrerer fakturaen.
  - "Refundert i Stripe - ikke importert" eller "Tvist i Stripe - ikke importert": noe eller alle pengene er tilbakebetalt, eller giverens bank bestrider beløpet. Hvis en del av gaven skal telle, [legg den til manuelt](recording-donations.md).
  - "Betaling for arrangementspåmelding": betalingen var for et arrangement, ikke en gave.

Mislykkede belastninger vises ikke i det hele tatt.

Et sammendrag øverst viser det totale **Totalt** antallet hendelser, og hvor mange som er **Nye**, **Allerede importert** og **Hoppet over**. Hvis en hendelse ikke kunne leses, vises et antall **Feil**, og hendelsens rad viser meldingen i kolonnen **Notater**.

:::info
Forhåndsvisningssteget oppretter ikke noen poster. Det er en skrivebeskyttet kontroll, slik at du kan verifisere hva som vil skje før du bekrefter.
:::

## Fullføre importen

1. Gå gjennom forhåndsvisningsresultatene og sammendragstallene.
2. Klikk **Importer manglende** for å importere alle transaksjoner merket **Ny**.
3. Når importen er ferdig, blir listen **Importresultater**: hver transaksjon som ble lagt til, viser **Importert**, og sammendraget legger til et antall **Importert**. En transaksjon som ikke kunne lagres, viser **Feil** med årsaken i **Notater**; resten blir likevel importert.

Importerte gaver registreres på personen som er koblet til Stripe-kunden eller Kingdom Funding-betalingsmetoden som er lagret (eller som anonyme når det ikke finnes noen, slik at du kan tilordne giveren etterpå), i gjeldende batch, og uten navn i **Registrert av**. En Kingdom Funding-gave går til fondene for giverens gjentakende gave når de har en, og til Generelt fond ellers.

## Tips for å bruke Importer manglende gaver

- Kjør importen regelmessig (ukentlig eller månedlig) for å holde registreringene dine oppdatert.
- Hvis en transaksjon vises som **Allerede importert**, betyr det at B1 Admin allerede har en samsvarende registrering -- ingen handling er nødvendig.
- Bruk filteret for datoperiode for å fokusere på en bestemt periode hvis du leter etter bestemte transaksjoner.

:::tip
Etter importen går du til siden [Batcher](batches.md) for å kontrollere at de importerte gavene vises riktig, og at summene samsvarer med det du ser i Stripe- eller Kingdom Funding-dashbordet.
:::

## Neste steg

- Sjekk [Gaverapporter](donation-reports.md) for å se de importerte transaksjonene sammen med andre gavedata
- Sørg for at importerte gaver er tilordnet riktige [fond](funds.md) for nøyaktige [årsoppgaver for gaver](giving-statements.md)

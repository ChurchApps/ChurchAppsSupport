---
title: "Utskriftskatalog"
description: "Lag en utskrivbar medlemskatalog gruppert etter husstand fra B1 Admin, med bilder, kontaktinformasjon og bursdager, tilpasset papir i letter-størrelse."
---

# Utskriftskatalog

<div class="article-intro">

Funksjonen Utskriftskatalog lager en formatert, utskrivbar medlemskatalog for kirken din. Den organiserer medlemmene etter husstand, inkluderer kontaktinformasjon og bilder, og er laget for å se profesjonell ut når den skrives ut på standard papir i letter-størrelse.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Du trenger en aktiv B1 Admin-konto med tillatelse til å se personer.
- Personene i katalogen din bør ha bilder og kontaktinformasjon utfylt for best resultat.

</div>

## Åpne utskriftskatalogen {#opening-the-print-directory}

1. Gå til **Personer** i B1 Admin.
2. Klikk på **Utskriftskatalog** i sidetoppen på siden Personer.
3. Utskriftskatalogen åpnes i en ny nettleserfane og laster katalogdataene dine.
4. Velg hva som skal tas med (se under), og klikk deretter på **Skriv ut** i linjen øverst på siden for å åpne nettleserens utskriftsdialog. Klikk på **Lukk** for å gå tilbake til siden Personer uten å skrive ut.

:::tip
Katalogen åpnes i en egen fane, slik at du kan skrive den ut uten å forlate siden Personer. Når utskriftsdialogen lukkes, bytter fanen til siden Personer, slik at du kan lukke den eller fortsette å jobbe der.
:::

### Velge hva som skal tas med {#choosing-what-to-include}

Linjen øverst i katalogen har et avkrysningsfelt **Inkluder** for hver type informasjon: **Bilder**, **Adresse**, **Telefon**, **E-post**, **Bursdager** og **Bryllupsdager**. Alle er krysset av første gang. Fjern krysset for det du vil utelate, så oppdateres forhåndsvisningen under med en gang. Linjen selv skrives ikke ut.

B1 husker valgene dine i denne nettleseren, slik at neste katalog du skriver ut, starter med de samme feltene.

## Hva som tas med {#what-gets-included}

Utskriftskatalogen inkluderer alle **aktive medlemmer** i kirken din. Nærmere bestemt:

- Personer med medlemsstatus **Inaktiv**, **Besøkende** eller **Død** utelates automatisk.
- Personer som har **valgt bort** katalogen, utelates.
- Alle andre grupperes etter **husstand**.

### Skrive ut bare søkeresultatene dine {#printing-only-your-search-results}

Etter at du har kjørt et søk på siden Personer (et hurtigsøk, et [avansert søk](./searching-people.md#advanced-search), en [lagret liste](./lists.md) eller et [AI-søk](./ai-search.md)), endres knappen **Utskriftskatalog** til **Skriv ut resultater**. Når du klikker på den, skrives det ut en katalog over bare personene i resultatene dine i stedet for hele kirken, med samme oppsett.

Når du skriver ut søkeresultater, gjelder ikke filteret for medlemsstatus ovenfor. Alle du søkte etter, er med, også besøkende og inaktive personer. Personer som har valgt bort katalogen, utelates fortsatt. For å gå tilbake til å skrive ut hele katalogen, tøm søket først.

## Katalogoppsettet {#directory-layout}

Den utskrevne katalogen har to deler:

### Forside {#cover-page}

Den første siden inneholder:
- Kirkens logo, hvis en er satt
- Kirkens navn
- Tittelen «Medlemskatalog»
- Inneværende år
- Kirkens by og region
- Datoen den ble skrevet ut, og et antall husstander som er med

### Medlemsoppføringer {#member-listings}

De resterende sidene lister husstandene alfabetisk etter etternavn. Hvert husstandskort viser:

- **Visningsnavn for husstanden**: For eksempel «Familien Hansen», «John og Jane Doe», eller bare navnet til personen for enkeltpersoner. Hvis husstanden har et navn lagret i B1, brukes det som familiens etternavn. En forelder og et barn i samme husstand skrives ut som en familie («Familien Hansen»); «John og Jane Doe» brukes bare for to voksne.
- **Bilder**: Runde miniatyrbilder for hvert husstandsmedlem, med fornavnet under. Et medlem hvis etternavn er annerledes enn husstandens, viser også sitt eget etternavn (for eksempel «Emma Jones» i «Familien Hansen»).
- **Adresse**: Gateadresse, by, region og postnummer
- **Telefon**: Alle hjemme-, mobil- og jobbnumre i husstanden. Når flere personer er i husstanden, merkes hvert nummer med fornavnet til medlemmet det tilhører (for eksempel «Jane: 555-0142»). Et nummer som flere medlemmer deler, skrives ut én gang uten navn.
- **E-post**: Hvert medlems e-postadresse, merket på samme måte
- **Bursdager**: Hvert medlems fornavn og bursdag (måned og dag)
- **Bryllupsdag**: Hvis registrert

Medlemmene listes i husstandsrekkefølge: **Hode**, deretter **Ektefelle**, deretter **Barn** (eldst først), og deretter andre i husstanden. Hvis du slår av **Bilder**, listes medlemmenes navn under husstandsnavnet i stedet, med mindre husstandsnavnet allerede inneholder dem (som i «John og Jane Doe»).

Husstandene er organisert i **alfabetiske seksjoner** (A, B, C, ...), med en dekorativ seksjonsoverskrift foran hver bokstavgruppe. To husstandskort vises side om side på hver rad.

## Utskriftsinnstillinger {#print-settings}

Katalogen er formatert for **papir i letter-størrelse** (8,5" × 11") med 0,5 tommers marger. Når nettleserens utskriftsdialog vises:

- La papirstørrelsen være satt til **Letter**
- Aktiver **Bakgrunnsgrafikk** (noen ganger kalt «Skriv ut bakgrunner») i nettleserens utskriftsinnstillinger hvis du vil at seksjonsoverskriftene skal skrives ut med fargene sine
- Stående retning anbefales

:::info
Katalogen respekterer sideskift. Husstandskort skrives ut to per rad, og en rad deles aldri over flere sider, slik at en families kort alltid står på én side. Overskriften for en bokstav skrives alltid ut på samme side som de første husstandene under den.
:::

## Relaterte artikler {#related-articles}

- [Søke etter personer](./searching-people.md): filtrer katalogen din før utskrift
- [Eksportere data](./exporting-data.md): eksporter katalogdata som regneark i stedet
- [Legge til personer](./adding-people.md): legg til eller oppdater medlemsposter

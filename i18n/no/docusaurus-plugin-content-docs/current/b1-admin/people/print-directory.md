---
title: "Utskriftskatalog"
description: "Skriv ut en medlemskatalog gruppert etter husstand fra B1 Admin, velg hvilke felt som skal med, og se hvordan hvert husstandskort ser ut på papir i letter-størrelse."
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
3. Utskriftskatalogen åpnes i en ny nettleserfane og laster katalogen din, med en verktøylinje øverst.
4. Under **Include** krysser du av for feltene du vil ha på hvert husstandskort (se [Velge hva som skal med](#choosing-what-to-include)).
5. Klikk **Print** for å åpne nettleserens utskriftsdialog.

Verktøylinjen vises bare på skjermen; den skrives ikke ut. Når utskriftsdialogen lukkes, bytter fanen tilbake til siden Personer. Klikk **Close** for å gå tilbake til siden Personer uten å skrive ut.

:::tip
Katalogen åpnes i en egen fane, slik at du kan skrive den ut uten å forlate siden Personer.
:::

## Velge hva som skal med {#choosing-what-to-include}

Verktøylinjen har en avkrysningsboks for hver del av et husstandskort: **Photos**, **Address**, **Phone**, **Email**, **Birthdays** og **Anniversaries**. Alle er avkrysset første gang du åpner den. Fjern krysset for det du vil utelate; forhåndsvisningen oppdateres med en gang, og feltet utelates på hvert husstandskort.

B1 husker valgene dine i den nettleseren, så neste katalog du skriver ut bruker de samme feltene.

## Hva som tas med {#what-gets-included}

Utskriftskatalogen inkluderer alle **aktive medlemmer** i kirken din. Nærmere bestemt:

- Personer med medlemsstatus **Inaktiv**, **Besøkende** eller **Død** utelates automatisk.
- Personer som har **valgt bort** katalogen (**Hide me from the member directory** på personposten), utelates. Å melde seg av tekstmeldinger ved å svare STOP fjerner ikke noen fra katalogen.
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

- **Husstandsnavn**: En enkeltperson vises med sitt eget navn. To voksne uten barn vises som et par, for eksempel «John & Jane Doe». Større husstander, og husstander med et barn (også en forelder og ett barn), vises som «The Smith Family». Hvis husstanden har et navn lagret i B1, brukes det navnet som etternavn.
- **Bilder**: Runde miniatyrbilder for hvert husstandsmedlem, med fornavnet under. Et medlem som har et annet etternavn enn husstanden, vises med hele navnet (for eksempel «Emma Jones» i Smith-husstanden).
- **Navn**: Når **Photos** ikke er avkrysset, lister en linje under husstandsnavnet medlemmene med fornavn (og etternavn når det er et annet), med mindre husstandsnavnet allerede nevner alle.
- **Hjem**: Gateadresse, by, region og postnummer
- **Telefon**: Hvert medlems hjemme-, mobil- og jobbnummer, ett per linje, med medlemmets fornavn foran (for eksempel «Jane: (555) 123-4567»). Et nummer som flere medlemmer deler, som et hjemmenummer, skrives ut én gang uten navn. En husstand med én person skriver ut numrene uten navn.
- **E-post**: Hvert medlems e-postadresse, listet på samme måte som telefonnumrene
- **Bursdager**: Hvert medlems fornavn og bursdag (måned og dag)
- **Bryllupsdag**: Hvis registrert

Medlemmene listes i samme rekkefølge som i husstanden på personposten: Head, Spouse, Children, deretter andre, med de eldste først.

Husstandene er organisert i **alfabetiske seksjoner** (A, B, C, ...), med en dekorativ seksjonsoverskrift foran hver bokstavgruppe. To husstandskort vises side om side på hver rad.

## Utskriftsinnstillinger {#print-settings}

Katalogen er formatert for **papir i letter-størrelse** (8,5" × 11") med 0,5 tommers marger. Når nettleserens utskriftsdialog vises:

- La papirstørrelsen være satt til **Letter**
- Aktiver **Bakgrunnsgrafikk** (noen ganger kalt «Skriv ut bakgrunner») i nettleserens utskriftsinnstillinger hvis du vil at seksjonsoverskriftene skal skrives ut med fargene sine
- Stående retning anbefales

:::info
Katalogen respekterer sideskift. Hver rad med to husstandskort holdes sammen på én side, og seksjonsoverskrifter skilles ikke fra husstandene som følger etter dem.
:::

## Relaterte artikler {#related-articles}

- [Søke etter personer](./searching-people.md): filtrer katalogen din før utskrift
- [Eksportere data](./exporting-data.md): eksporter katalogdata som regneark i stedet
- [Legge til personer](./adding-people.md): legg til eller oppdater medlemsposter

---
title: "Filer"
description: "Last opp, bla gjennom og administrer bilder og dokumenter til menighetens nettside i B1 Admin, inkludert kobling til ekstern lagring for mer plass."
---

# Filer

<div class="article-intro">

Siden Filer er det sentrale lageret for all media og alle dokumenter som brukes på menighetens nettside. Herfra kan du laste opp, bla gjennom og administrere hvert bilde, dokument og mediefil nettstedet ditt trenger.

</div>

<div class="prereqs">
<h4>Før du begynner</h4>

- Fullfør [førstegangsoppsettet](./initial-setup.md) for nettstedet ditt
- Optimaliser bilder før du laster dem opp, for raskere sidelasting
- Klargjør filene dine i vanlige webformater (PNG, JPG, PDF osv.)

</div>

## Laste opp filer {#uploading-files}

1. I B1 Admin åpner du [Hurtigmenyen](../introduction.md#getting-around-with-the-jump-menu) (søkefeltet øverst til venstre), utvider **Nettside** og klikker på **Filer**.
2. Klikk på **Last opp filer** øverst på siden, eller på **Velg fil** i panelet **Last opp filer** til høyre, og velg én eller flere filer fra datamaskinen din.
3. Filene lastes opp med en gang du velger dem, én etter én (en fremdriftslinje viser filen som sendes), og vises i filtabellen. Hvis en fil mislykkes, for eksempel fordi lagringsplassen er full, stopper opplastingen der, med filens navn og årsaken. Filer som allerede er sendt, forblir i tabellen, og de resterende vises fortsatt i listen, slik at du kan prøve igjen. En enkelt fil kan være opptil 25 MB; en større fil avvises med en opplastingsfeil.

Panelet Last opp filer viser også hvor mye lagringsplass du bruker. 100 MB er gratis; når den er full, skjules opplastingsknappene til du sletter filer eller legger til plass. For å få mer kobler du til din egen Google Drive, Dropbox eller S3-kompatibel bøtte under **Innstillinger**, i delen **Fillagring**. Filer går da til din tilkoblede konto, og panelet viser **Lagret i din tilkoblede konto**.

:::tip
For best resultat bør du optimalisere bilder før du laster dem opp. Mindre filstørrelser gjør at nettstedet ditt laster raskere for besøkende. Verktøy som TinyPNG eller Squoosh kan komprimere bilder uten merkbart kvalitetstap.
:::

## Bla gjennom filer {#browsing-files}

Filtabellen lister hver opplastet fil med **navn** og **størrelse**. Klikk på navnet til en fil for å åpne den i en ny fane. Gi filene tydelige, beskrivende navn før du laster dem opp, slik at teamet ditt raskt finner dem.

## Bruke filer på nettstedet ditt {#using-files-on-your-website}

1. Finn filen i filtabellen.
2. Klikk på **Kopier lenke** for å kopiere URL-en til filen (knappen endres til **Lenke kopiert**). Du kan lime inn denne URL-en i bildeelementer, nedlastingslenker eller hvor som helst annet som godtar en fil-URL.
3. Filer du laster opp her, er tilgjengelige for bruk på alle sidene og innholdsblokkene på nettstedet ditt.

:::info
Når du bygger sider i [Administrere sider](./managing-pages.md), kan du referere til enhver fil som er lastet opp her, med URL-en. Dette holder all media organisert på ett sentralt sted.
:::

## Slette filer {#deleting-files}

1. Finn filen du vil fjerne i filtabellen.
2. Klikk på **Slett** ved siden av den og bekreft for å fjerne den permanent fra biblioteket ditt.
3. Pass på at filen ikke brukes på en side akkurat nå før du sletter den, siden dette vil ødelegge lenker eller bilder som refererer til den.

:::warning
Slettede filer kan ikke gjenopprettes. Kontroller dobbelt at en fil ikke lenger brukes på noen side før du fjerner den.
:::

## Neste steg {#next-steps}

- [Administrere sider](./managing-pages.md) -- Legg til opplastede filer på nettstedets sider
- [Utseende](./appearance.md) -- Tilpass nettstedets visuelle tema

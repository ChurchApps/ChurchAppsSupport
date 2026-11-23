---
title: "Stampa dell'anagrafe"
description: "Genera dall'anagrafe di B1 Admin un elenco dei membri stampabile, raggruppato per nucleo familiare, con foto, dati di contatto e compleanni, dimensionato per la carta letter."
---

# Stampa dell'anagrafe

<div class="article-intro">

La funzione Stampa dell'anagrafe genera un'anagrafe dei membri formattata e stampabile per la tua chiesa. Raggruppa i membri per nucleo familiare, include dati di contatto e foto ed è pensata per avere un aspetto professionale quando viene stampata su carta di formato letter standard.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve un account B1 Admin attivo con il permesso di visualizzare le persone.
- Per risultati migliori, le persone nell'anagrafe dovrebbero avere foto e dati di contatto compilati.

</div>

## Aprire la stampa dell'anagrafe {#opening-the-print-directory}

1. Vai su **Persone** in B1 Admin.
2. Clicca su **Stampa anagrafe** nell'intestazione della pagina Persone.
3. La stampa dell'anagrafe si apre in una nuova scheda del browser e carica i dati dell'anagrafe.
4. Scegli cosa includere (vedi sotto), poi clicca su **Stampa** nella barra in cima alla pagina per aprire la finestra di stampa del browser. Clicca su **Chiudi** per tornare alla pagina Persone senza stampare.

:::tip
L'anagrafe si apre in una scheda separata, così puoi stamparla senza lasciare la pagina Persone. Quando chiudi la finestra di stampa, quella scheda torna alla pagina Persone: puoi chiuderla oppure continuare a lavorare lì.
:::

### Scegliere cosa includere {#choosing-what-to-include}

La barra in cima all'anagrafe ha una casella **Includi** per ciascun tipo di informazione: **Foto**, **Indirizzo**, **Telefono**, **Email**, **Compleanni** e **Anniversari**. Sono tutte selezionate la prima volta. Deseleziona quelle che vuoi escludere, e l'anteprima sotto si aggiorna subito. La barra stessa non viene stampata.

B1 ricorda le tue scelte in questo browser, così la prossima anagrafe che stamperai parte con gli stessi campi.

## Cosa viene incluso {#what-gets-included}

La stampa dell'anagrafe include tutti i **membri attivi** della tua chiesa. In particolare:

- Le persone con stato di membership **Inattivo**, **Visitatore** o **Deceduto** vengono escluse automaticamente.
- Le persone che hanno **scelto di non comparire** nell'anagrafe vengono escluse.
- Tutti gli altri sono raggruppati per **nucleo familiare**.

### Stampare solo i risultati della ricerca {#printing-only-your-search-results}

Dopo aver eseguito una ricerca nella pagina Persone -- una ricerca rapida, una [Ricerca avanzata](./searching-people.md#advanced-search), una [Lista salvata](./lists.md) oppure una [Ricerca AI](./ai-search.md) -- il pulsante **Stampa anagrafe** diventa **Stampa risultati**. Cliccandolo si stampa un'anagrafe con solo le persone dei risultati anziché l'intera chiesa, usando lo stesso layout.

Quando stampi i risultati di una ricerca, il filtro sullo stato di membership qui sopra non si applica: sono incluse tutte le persone cercate, anche i Visitatori o gli Inattivi. Le persone che hanno scelto di non comparire nell'anagrafe restano comunque escluse. Per tornare alla stampa dell'anagrafe completa, cancella prima la ricerca.

## Layout dell'anagrafe {#directory-layout}

L'anagrafe stampata ha due parti:

### Copertina {#cover-page}

La prima pagina include:
- Il logo della tua chiesa, se impostato
- Il nome della tua chiesa
- Il titolo "Anagrafe dei membri"
- L'anno in corso
- La città e la provincia della tua chiesa
- La data di stampa e il numero di nuclei familiari inclusi

### Schede dei membri {#member-listings}

Le pagine successive elencano i nuclei familiari in ordine alfabetico per cognome. Ogni scheda di nucleo mostra:

- **Nome visualizzato del nucleo** -- Ad esempio, "Famiglia Rossi", "Giovanni e Maria Bianchi", oppure solo il nome della persona per i singoli. Se il nucleo ha un nome salvato in B1, quel nome viene usato come cognome della famiglia. Un genitore e un figlio dello stesso nucleo vengono stampati come famiglia ("Famiglia Rossi"); "Giovanni e Maria Bianchi" si usa solo per due adulti.
- **Foto** -- Miniature circolari per ogni membro del nucleo, con il nome di battesimo sotto. Un membro il cui cognome è diverso da quello del nucleo mostra anche il proprio cognome (ad esempio "Emma Jones" in "Famiglia Rossi").
- **Indirizzo** -- Via, città, provincia e CAP
- **Telefono** -- Ogni numero di casa, cellulare e lavoro del nucleo. Quando nel nucleo ci sono più persone, ogni numero è etichettato con il nome di battesimo del membro a cui appartiene (ad esempio "Jane: 555-0142"). Un numero condiviso da più membri viene stampato una sola volta, senza nome.
- **Email** -- L'email di ciascun membro, etichettata allo stesso modo
- **Compleanni** -- Il nome di battesimo e il compleanno (giorno e mese) di ciascun membro
- **Anniversario** -- Se registrato

I membri sono elencati nell'ordine del nucleo: il Capofamiglia, poi il Coniuge, poi i Figli (dal più grande), quindi chiunque altro del nucleo. Se disattivi **Foto**, i nomi dei membri vengono elencati sotto il nome del nucleo, a meno che il nome del nucleo non li includa già (come in "Giovanni e Maria Bianchi").

I nuclei familiari sono organizzati in **sezioni alfabetiche** (A, B, C, ...) con un'intestazione decorativa prima di ogni gruppo di lettere. Due schede di nucleo compaiono affiancate in ogni riga.

## Impostazioni di stampa {#print-settings}

L'anagrafe è formattata per la **carta di formato letter** (8,5" × 11") con margini di 0,5 pollici. Quando compare la finestra di stampa del browser:

- Lascia il formato carta impostato su **Letter**
- Attiva **Grafica di sfondo** (a volte chiamata "Stampa sfondi") nelle impostazioni di stampa del browser, se vuoi che le intestazioni di sezione vengano stampate con il loro colore
- Si consiglia l'orientamento verticale

:::info
L'anagrafe rispetta le interruzioni di pagina. Le schede dei nuclei familiari sono stampate due per riga, e una riga non viene mai divisa tra due pagine, quindi la scheda di un nucleo resta sempre su una stessa pagina. L'intestazione di una lettera viene sempre stampata nella stessa pagina dei primi nuclei sotto di essa.
:::

## Articoli correlati {#related-articles}

- [Cercare persone](./searching-people.md) -- Filtra l'anagrafe prima di stampare
- [Esportare dati](./exporting-data.md) -- Esporta i dati dell'anagrafe come foglio di calcolo
- [Aggiungere persone](./adding-people.md) -- Aggiungi o aggiorna le schede dei membri

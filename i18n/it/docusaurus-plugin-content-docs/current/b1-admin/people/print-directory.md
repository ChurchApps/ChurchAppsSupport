---
title: "Stampa dell'anagrafe"
description: "Stampa dall'anagrafe di B1 Admin un elenco dei membri raggruppato per nucleo familiare, scegli quali campi includere e vedi come è impaginata ogni scheda di famiglia su carta letter."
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
3. La stampa dell'anagrafe si apre in una nuova scheda del browser e carica l'anagrafe, con una barra degli strumenti in alto.
4. Sotto **Includi**, seleziona i campi che vuoi su ogni scheda di nucleo (vedi [Scegliere cosa includere](#choosing-what-to-include)).
5. Clicca su **Stampa** per aprire la finestra di stampa del browser.

La barra degli strumenti è visibile solo sullo schermo; non viene stampata. Quando chiudi la finestra di stampa, la scheda torna alla pagina Persone. Clicca su **Chiudi** per tornare alla pagina Persone senza stampare.

:::tip
L'anagrafe si apre in una scheda separata, così puoi stamparla senza lasciare la pagina Persone.
:::

## Scegliere cosa includere {#choosing-what-to-include}

La barra degli strumenti ha una casella per ciascuna parte di una scheda di nucleo: **Foto**, **Indirizzo**, **Telefono**, **Email**, **Compleanni** e **Anniversari**. Sono tutte selezionate la prima volta che la apri. Deseleziona quelle che vuoi lasciare fuori; l'anteprima si aggiorna subito e il campo viene omesso da ogni scheda di nucleo.

B1 ricorda le tue scelte in quel browser, quindi la prossima anagrafe che stampi userà gli stessi campi.

## Cosa viene incluso {#what-gets-included}

La stampa dell'anagrafe include tutti i **membri attivi** della tua chiesa. In particolare:

- Le persone con stato di membership **Inattivo**, **Visitatore** o **Deceduto** vengono escluse automaticamente.
- Le persone che hanno **scelto di non comparire** nell'anagrafe (**Nascondi di me nell'anagrafe dei membri** nella loro scheda) vengono escluse. Rinunciare ai messaggi rispondendo STOP non rimuove nessuno dall'anagrafe.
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

- **Nome del nucleo** -- Una singola persona mostra il proprio nome. Due adulti senza figli compaiono come coppia, ad esempio "Giovanni e Maria Bianchi". I nuclei più numerosi, e qualsiasi nucleo con un figlio (anche un genitore con un figlio), compaiono come "La famiglia Rossi". Se il nucleo ha un nome salvato in B1, quel nome viene usato per il cognome.
- **Foto** -- Miniature circolari per ogni membro del nucleo, con il nome di battesimo sotto. Un membro il cui cognome è diverso da quello del nucleo mostra il nome completo (ad esempio, "Emma Jones" nel nucleo Rossi).
- **Nomi** -- Quando **Foto** è deselezionata, una riga sotto il nome del nucleo elenca i membri per nome di battesimo (e per cognome quando è diverso), a meno che il nome del nucleo non nomini già tutti.
- **Casa** -- Via, città, provincia e CAP
- **Telefono** -- I numeri di casa, cellulare e lavoro di ogni membro, uno per riga, con il nome di battesimo del membro davanti (ad esempio, "Jane: (555) 123-4567"). Un numero condiviso da più membri, come un telefono di casa, viene stampato una sola volta senza nome. In un nucleo di una sola persona i numeri vengono stampati senza nomi.
- **Email** -- L'indirizzo email di ogni membro, elencato allo stesso modo dei numeri di telefono
- **Compleanni** -- Il nome di battesimo e il compleanno (giorno e mese) di ciascun membro
- **Anniversario** -- Se registrato

I membri sono elencati nello stesso ordine del nucleo nella scheda della persona: Capofamiglia, Coniuge, Figli, poi gli altri, con i membri più anziani per primi.

I nuclei familiari sono organizzati in **sezioni alfabetiche** (A, B, C, ...) con un'intestazione decorativa prima di ogni gruppo di lettere. Due schede di nucleo compaiono affiancate in ogni riga.

## Impostazioni di stampa {#print-settings}

L'anagrafe è formattata per la **carta di formato letter** (8,5" × 11") con margini di 0,5 pollici. Quando compare la finestra di stampa del browser:

- Lascia il formato carta impostato su **Letter**
- Attiva **Grafica di sfondo** (a volte chiamata "Stampa sfondi") nelle impostazioni di stampa del browser, se vuoi che le intestazioni di sezione vengano stampate con il loro colore
- Si consiglia l'orientamento verticale

:::info
L'anagrafe rispetta le interruzioni di pagina. Ogni riga di due schede di nucleo resta insieme su una pagina, e le intestazioni di sezione non vengono separate dai nuclei che le seguono.
:::

## Articoli correlati {#related-articles}

- [Cercare persone](./searching-people.md) -- Filtra l'anagrafe prima di stampare
- [Esportare dati](./exporting-data.md) -- Esporta i dati dell'anagrafe come foglio di calcolo
- [Aggiungere persone](./adding-people.md) -- Aggiungi o aggiorna le schede dei membri

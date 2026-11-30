---
title: "Gestire i fondi"
description: "Crea e organizza i fondi per le donazioni in B1 Admin, imposta lo stato di deducibilità fiscale e la visibilità per i donatori, e consulta i totali dei fondi e lo storico delle offerte per il reporting."
---

# Gestire i fondi

<div class="article-intro">

I fondi ti permettono di classificare le donazioni in base allo scopo, così puoi monitorare quanto riceve la tua chiesa per ciascun ambito del ministero. Fondi comuni sono il Fondo generale, il Fondo edificio, le Missioni e il Ministero giovanile, ma puoi crearne quanti ne servono.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti servono il permesso **Visualizza riepiloghi donazioni** per aprire la pagina dei fondi, **Visualizza donazioni** per aprire la pagina di dettaglio di un fondo o il suo **Link per donare**, e **Modifica donazioni** per aggiungere, modificare o eliminare i fondi (vedi [Chi può vedere cosa](index.md#who-can-see-what))
- Decidi quali categorie di donazione servono alla tua chiesa e se ciascuna debba essere fiscalmente deducibile

</div>

## La pagina dei fondi {#the-funds-page}

Vai su **Donazioni > Fondi** per vedere l'elenco di tutti i tuoi fondi. Ogni riga mostra il nome del fondo e il suo **Stato fiscale** (fiscalmente deducibile o non deducibile), che determina se le donazioni a quel fondo compaiono nelle [ricevute di donazione](giving-statements.md) di fine anno.

## Creare un nuovo fondo {#creating-a-new-fund}

1. Fai clic su **Aggiungi fondo** in cima alla pagina.
2. Inserisci un nome per il fondo (ad esempio "Fondo edificio").
3. Facoltativo: inserisci una **Descrizione** (fino a 500 caratteri; sotto la casella un contatore mostra quanti ne hai usati), ad esempio a cosa serve il fondo. I donatori la vedono sotto il fondo nel modulo di donazione.
4. Seleziona la casella **Fiscalmente deducibile** se le donazioni a questo fondo devono comparire nelle ricevute di donazione. La nota sotto la casella cambia di conseguenza: "Registra donazioni." se è selezionata, oppure "Registra operazioni diverse dalle donazioni, come iscrizioni al campo, magliette, biglietti per eventi, ecc." se non lo è. Le offerte ai fondi non deducibili restano comunque elencate nelle donazioni del donatore sulla sua scheda persona, e la ricevuta di una singola offerta per questi fondi non riporta la dicitura "nessun bene o servizio".
5. Lascia selezionata la casella **Visibile ai donatori** per mostrare il fondo nei moduli di donazione pubblici e per i membri, oppure deselezionala per nascondere il fondo ai donatori continuando a usarlo per le donazioni registrate manualmente.
6. Fai clic su **Salva**.

Il nuovo fondo compare subito nel tuo elenco ed è disponibile quando inserisci le donazioni.

## Modificare ed eliminare i fondi {#editing-and-deleting-funds}

- Per modificare un fondo, fai clic su **Modifica** sulla sua riga. Puoi cambiare il nome o la **Descrizione**, attivare o disattivare l'impostazione di deducibilità fiscale, oppure attivare o disattivare **Visibile ai donatori** per mostrarlo o nasconderlo nei moduli di donazione.
- Per eliminare un fondo, apri il modulo di modifica, fai clic su **Elimina** e conferma.
- Per condividere un link che apre la tua pagina delle donazioni con questo fondo già selezionato, fai clic su **Link per donare** sulla sua riga (vedi [Link con fondo e importo preimpostati](online-giving-setup.md#links-with-a-preset-fund-and-amount)).
- Per condividere un link alla pagina delle donazioni stessa, senza alcun fondo selezionato, fai clic su **Link alla pagina delle donazioni** in cima alla pagina. Entrambe le finestre mostrano un codice QR e l'opzione **Inizia come donazione ricorrente**.

## Descrizioni dei fondi nel modulo di donazione {#fund-descriptions-on-the-giving-form}

Quando un donatore sceglie un fondo nel modulo di donazione pubblico o per i membri, la **Descrizione** del fondo appare sotto di esso in caratteri più piccoli. Compare anche quando un donatore apre il link per donare di un fondo. Usala per spiegare a cosa serve il fondo, ad esempio "Copre le borse di studio per il campo estivo dei giovani." La descrizione è testo semplice, quindi link e formattazione vengono mostrati così come li scrivi. Se la lasci vuota, non appare nulla di aggiuntivo.

:::warning
Eliminare un fondo non rimuove le donazioni che gli erano state assegnate in precedenza. Quei record restano nel sistema, ma il fondo non sarà più disponibile per nuove donazioni.
:::

:::info
I fondi nascosti ai donatori mostrano un badge **Nascosto** accanto al loro nome in questo elenco. I fondi nascosti continuano a funzionare per le donazioni registrate manualmente in B1 Admin -- semplicemente non compaiono come opzione nei moduli di donazione pubblici o per i membri. Un fondo nascosto accetta comunque donazioni online tramite il proprio **Link per donare**, quindi puoi organizzare una raccolta riservata condividendo il link o il codice QR con un gruppo più ristretto, senza elencare il fondo per tutti.
:::

## Visualizzare i dettagli del fondo {#viewing-fund-details}

Fai clic sul **nome di un fondo** per aprire la sua pagina di dettaglio (il nome è un link solo per chi ha **Visualizza donazioni**). Questa pagina mostra:

- **Riepilogo** -- una riga sotto il titolo della pagina con il numero di offerte, il numero di donatori e l'importo totale per il periodo visualizzato. Se le offerte sono state fatte in più valute, il totale viene convertito nella valuta della tua chiesa e contrassegnato con "Convertito al tasso di cambio attuale"
- **Pulsanti degli anni** -- gli ultimi dieci anni; la pagina si apre sull'anno in corso e facendo clic su un anno vengono mostrate le donazioni dal 1° gennaio al 31 dicembre di quell'anno solare
- **Filtro per intervallo di date** -- imposta una **Data di inizio** e una **Data di fine** e fai clic su **Filtra** per restringere i risultati a un periodo specifico
- **Storico delle donazioni** -- un elenco delle donazioni a questo fondo con la **Data**, un link **Visualizza lotto**, il **Donatore** (collegato alla sua scheda persona se puoi visualizzare le persone, oppure **Anonimo**) e l'**Importo** nella valuta in cui è stato donato. Fai clic su **Esporta** sopra l'elenco per scaricarlo come CSV.

Questa vista è utile quando devi riferire su una specifica iniziativa di raccolta o verificare i progressi verso un obiettivo di raccolta fondi.

## Ordinare ed esportare {#sorting-and-exporting}

- Usa le intestazioni di colonna per ordinare i fondi per nome.
- Fai clic su **Esporta** in cima alla pagina per scaricare l'elenco dei fondi come foglio di calcolo (CSV).

:::tip
Configura i tuoi fondi prima di iniziare a [registrare le donazioni](recording-donations.md). Avere tutti i fondi pronti fin dall'inizio garantisce che le donazioni vengano classificate correttamente sin da subito.
:::

## Prossimi passi {#next-steps}

Una volta configurati i fondi, puoi assegnarli alle donazioni quando [registri le donazioni](recording-donations.md) in un lotto. Assicurati di contrassegnare come fiscalmente deducibili i fondi appropriati prima di generare le [ricevute di donazione](giving-statements.md).

---
title: "Importa offerte mancanti"
description: "Recupera le offerte di Stripe o Kingdom Funding che non sono mai arrivate in B1 Admin e registrale nei tuoi dati con un'importazione in anteprima che contrassegna ciascuna come nuova, già importata o saltata."
---

# Importa offerte mancanti

<div class="article-intro">

Se accetti donazioni online tramite Stripe o Kingdom Funding, lo strumento Importa offerte mancanti ti permette di importare le offerte che il tuo gateway di pagamento ha ricevuto ma che B1 Admin non ha mai registrato, così tutti i tuoi dati sulle offerte stanno in un unico posto. È particolarmente utile per recuperare le transazioni che non sono state sincronizzate automaticamente.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Completa la [Configurazione delle donazioni online](online-giving-setup.md) per collegare Stripe o Kingdom Funding a B1 Admin. La voce di menu **Importa offerte mancanti** e il link nella pagina Lotti compaiono solo quando il gateway di donazioni della tua chiesa è Stripe o Kingdom Funding, e solo per le persone che possono modificare le donazioni
- Verifica di avere donazioni nella dashboard di Stripe o Kingdom Funding per l'intervallo di date che vuoi importare

</div>

## Come funziona

Il processo di importazione usa un flusso in due passaggi: prima visualizzi in anteprima ciò che verrebbe importato, poi confermi l'importazione. Questo approccio di simulazione ti permette di controllare tutto prima che venga creato qualsiasi dato.

## Importare le transazioni

1. In **B1 Admin**, vai su **Donazioni > Importa offerte mancanti**. (Puoi anche fare clic su **Importa offerte mancanti** in cima alla pagina **Lotti**.)
2. Si apre la pagina **Importa offerte mancanti**.
3. Sotto **Seleziona intervallo di date**, imposta la **Data di inizio** e la **Data di fine** per le transazioni che vuoi importare. L'intervallo parte dal 1° gennaio di quest'anno fino a oggi.
4. Fai clic su **Anteprima** per eseguire un controllo a secco. **Importa mancanti** resta disattivato finché un'anteprima non trova nuove transazioni, e cambiare una delle due date cancella l'anteprima così da visualizzare in anteprima prima il nuovo intervallo.

## Controllare l'anteprima

L'anteprima elenca ogni transazione con il suo **ID evento** (l'evento Stripe, oppure l'ID della transazione di Kingdom Funding), il **Tipo**, l'**Importo**, la **Data** e uno **Stato**:

- **Nuova** -- questa transazione non è ancora stata importata e verrà inclusa se procedi.
- **Già importata** -- questa transazione esiste già in B1 Admin e verrà saltata. B1 la riconosce in tre modi: l'evento o la transazione sono già stati elaborati, l'ID della transazione è presente su un'offerta (è così che vengono riconosciute le offerte bancarie che si accreditano dopo alcuni giorni; la colonna **Note** dice "Corrisponde a una donazione esistente per ID transazione"), oppure esiste già un'offerta con lo stesso importo, data e donatore ("Corrisponde a una donazione esistente per importo/data/persona").
- **Saltata** -- (solo Stripe) un addebito che appartiene a un'offerta ricorrente. Stripe segnala questi due volte, una come addebito e una come fattura pagata; B1 registra la fattura, quindi l'addebito viene saltato con la nota "Evento di abbonamento - gestito da invoice.paid". Kingdom Funding segnala ogni addebito ricorrente una sola volta, quindi non viene saltato nulla. I rimborsi e gli addebiti non riusciti non vengono elencati affatto.

In cima, un riepilogo mostra il **Totale** di eventi e quanti sono **Nuovi**, **Già importati** e **Saltati**. Se un evento non può essere letto, compare un conteggio di **Errori** e la riga dell'evento mostra il messaggio nella colonna **Note**.

:::info
Il passaggio di anteprima non crea alcun record. È un controllo di sola lettura, così puoi verificare cosa accadrà prima di procedere.
:::

## Completare l'importazione

1. Controlla i risultati dell'anteprima e i totali di riepilogo.
2. Fai clic su **Importa mancanti** per importare tutte le transazioni contrassegnate come **Nuove**.
3. Al termine dell'importazione, l'elenco diventa **Risultati importazione**: ogni transazione aggiunta mostra **Importata**, e il riepilogo aggiunge un conteggio **Importate**. Una transazione che non è stato possibile salvare mostra **Errore** con il motivo in **Note**; le altre vengono comunque importate.

Le offerte importate vengono registrate a nome della persona collegata al cliente Stripe o al metodo di pagamento salvato di Kingdom Funding (oppure come anonime se non ce n'è uno, così puoi assegnare il donatore in seguito), nel lotto corrente, e senza un nome in **Inserito da**. Un'offerta Kingdom Funding va sui fondi dell'offerta ricorrente del donatore quando ne ha una, altrimenti sul Fondo generale.

## Suggerimenti per usare Importa offerte mancanti

- Esegui l'importazione regolarmente (ogni settimana o ogni mese) per mantenere i tuoi registri aggiornati.
- Se una transazione compare come **Già importata**, significa che B1 Admin ha già un record corrispondente -- non serve alcuna azione.
- Usa il filtro dell'intervallo di date per concentrarti su un periodo specifico se cerchi transazioni particolari.

:::tip
Dopo l'importazione, visita la pagina [Lotti](batches.md) per verificare che le donazioni importate compaiano correttamente e che i totali corrispondano a ciò che vedi nella tua dashboard di Stripe o Kingdom Funding.
:::

## Passi successivi

- Consulta i [Report sulle donazioni](donation-reports.md) per esaminare le transazioni importate insieme agli altri dati sulle offerte
- Assicurati che le donazioni importate siano assegnate ai [fondi](funds.md) corretti per [rendiconti delle offerte](giving-statements.md) accurati

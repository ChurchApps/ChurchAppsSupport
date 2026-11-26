---
title: "Iscrizioni a pagamento"
description: "Configura in B1 Admin le iscrizioni agli eventi a pagamento: tipi di partecipante con prezzo, acconti, extra, codici sconto, pagamento successivo, liste d'attesa e registrazione di pagamenti e rimborsi."
---

# Iscrizioni a pagamento

<div class="article-intro">

Le iscrizioni agli eventi possono andare oltre un semplice conteggio. Puoi definire tipi di partecipante con prezzo (come Adulto e Bambino), con acconti e fasce d'età facoltativi, offrire extra facoltativi con prezzi e quantità propri, creare codici sconto e riscuotere il pagamento in fase di iscrizione tramite il fornitore di donazioni già in uso dalla tua chiesa. I membri possono pagare più tardi in contanti o con assegno, se lo consenti, e il personale può registrare questi pagamenti ed emettere rimborsi dal registro. Quando un evento è al completo, una lista d'attesa facoltativa tiene in fila i membri interessati e li promuove automaticamente man mano che si liberano posti.

</div>

## Video di formazione {#training-video}

<YouTube id="eGSZv24Dlzk" title="Iscrizioni agli eventi ed eventi a pagamento in B1" next="Lanciare il sito web della tua chiesa in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Attiva prima le iscrizioni per l'evento -- vedi [Creare calendari](./creating-calendars.md#enabling-event-registration)
- Ti serve il permesso **Modifica contenuti** per aprire le pagine Iscrizioni, **Visualizza iscrizioni** per vedere il registro e **Modifica iscrizioni** per salvare tipi di partecipante, selezioni e codici sconto, aggiungere partecipanti, registrare pagamenti e rimborsi, inviare solleciti di saldo e promuovere, annullare, ripristinare o eliminare iscrizioni. Tutti e tre si trovano nella sezione **Contenuti** di [Ruoli e autorizzazioni](../settings/roles-permissions.md).
- Per raccogliere pagamenti online, la tua chiesa deve avere [le donazioni online configurate](../donations/online-giving-setup.md) (Stripe, PayPal o Kingdom Funding). Gli eventi gratuiti non richiedono alcuna configurazione delle donazioni. Senza donazioni online, le iscrizioni a pagamento funzionano comunque, ma le persone pagano direttamente la chiesa -- vedi [Chiese senza donazioni online](#churches-without-online-giving).

</div>

## Aprire le impostazioni di iscrizione {#opening-registration-settings}

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), scegli **Calendari > Iscrizioni** e fai clic sul tuo evento (oppure fai clic sull'evento nel suo calendario e scegli **Gestisci iscrizioni**).
2. Fai clic su **Modifica impostazioni**. La scheda **Impostazioni iscrizione** mostra le opzioni di base -- **Abilita iscrizioni**, **Capienza**, **Attiva lista d'attesa**, **I membri possono annullare la propria iscrizione**, **Consenti il pagamento successivo (contanti o assegno)**, **Apertura/Chiusura iscrizioni**, **Tag**, **Domande di iscrizione** e **Messaggio di conferma** -- con un pulsante **Salva impostazioni**.
3. Sotto le opzioni di base ci sono tre sezioni a fisarmonica: **Tipi di partecipante**, **Selezioni** e **Codici sconto**. Ciascuna ha un proprio pulsante **Salva**, separato da **Salva impostazioni**; B1 ti avvisa se provi a uscire con modifiche non salvate al loro interno. Fai clic su **Torna alle iscrizioni** per tornare all'elenco.

## Copiare la configurazione da un altro evento {#copying-setup-from-another-event}

Se organizzi di nuovo lo stesso tipo di evento (un ritiro annuale o il CRE ogni estate), copia la sua configurazione invece di reinserire ogni prezzo.

1. Apri la pagina di iscrizione del nuovo evento e fai clic su **Modifica impostazioni**.
2. Fai clic su **Copia configurazione da un altro evento** in cima alla scheda **Impostazioni iscrizione**. Il pulsante è disattivato finché hai modifiche non salvate; salvale o scartale prima.
3. Scegli l'evento in **Copia da**. L'elenco mostra ogni altro evento con le iscrizioni attive, dal più recente, ciascuno con la sua data. Se non ce n'è nessuno, la finestra dice "Nessun altro evento ha le iscrizioni attive."
4. Fai clic su **Copia configurazione**. Un messaggio conferma "Configurazione copiata da" l'evento scelto, e le tre sezioni a fisarmonica si ricaricano con le righe copiate.

La copia porta con sé le impostazioni **Capienza**, **Attiva lista d'attesa**, **Tag** e **Domande di iscrizione**, oltre a ogni tipo di partecipante (con prezzo, acconto, capienza e fascia d'età), selezione e codice sconto. Le iscrizioni non vengono mai copiate. Se questo evento ha già un tipo di partecipante o una selezione con lo stesso nome, o un codice sconto con lo stesso codice, quello esistente viene mantenuto così com'è. Le date di apertura e chiusura delle iscrizioni, gli interruttori per il pagamento successivo e per l'annullamento da parte dei membri e il messaggio di conferma non vengono copiati, quindi controllali prima di aprire le iscrizioni.

## Opzioni di pagamento e annullamento {#payment-and-cancellation-options}

Queste impostazioni nella scheda **Impostazioni iscrizione** controllano come i membri pagano, se possono annullare online e cosa dice l'email di conferma. Fai clic su **Salva impostazioni** dopo averle modificate.

- **I membri possono annullare la propria iscrizione** -- Attivo per impostazione predefinita. Se lo disattivi, il link **Annulla iscrizione** non compare più nella pagina [Le mie iscrizioni](../../b1-church/events/my-registrations.md) del membro, che quindi dovrà contattare la chiesa. Il personale può comunque annullare qualsiasi iscrizione dal registro.
- **Consenti il pagamento successivo (contanti o assegno)** -- Disattivato per impostazione predefinita. Quando è attivo, il passaggio di pagamento di un evento a pagamento offre un pulsante **Iscriviti e paga più tardi** sotto il modulo della carta, con la nota "Oppure iscriviti ora e paga in contanti o con assegno durante l'evento." L'iscrizione viene salvata come **in attesa** con l'intero importo come saldo dovuto. Le chiese senza donazioni online consentono sempre il pagamento successivo (vedi [Chiese senza donazioni online](#churches-without-online-giving)).
- **Messaggio di conferma** -- Testo semplice facoltativo (fino a 2.000 caratteri) aggiunto all'email di conferma dell'iscrizione, ad esempio indicazioni stradali, cosa portare o un link alla riunione. Gli a capo vengono mantenuti. Chi entra in lista d'attesa non riceve il messaggio, perché non ha ancora un posto. Svuota la casella per smettere di inviarlo.

## Tipi di partecipante {#attendee-types}

I tipi di partecipante ti permettono di applicare prezzi diversi a diverse categorie di partecipanti -- e di limitare ciascuna separatamente.

1. Espandi la sezione a fisarmonica **Tipi di partecipante** e fai clic su **Aggiungi tipo**.
2. Inserisci un **Nome** (ad esempio "Adulto", "Bambino", "Studente").
3. Imposta un **Prezzo**. Usa 0 per un tipo gratuito.
4. Facoltativamente imposta un **Acconto** per far pagare meno del prezzo intero al momento dell'iscrizione (vedi [Acconti](#deposits)).
5. Facoltativamente imposta una **Capienza** solo per questo tipo (ad esempio solo 20 posti Bambino). Lascia vuoto per nessun limite per tipo.
6. Facoltativamente imposta **Età minima** e **Età massima**. Le età sono in anni e includono i limiti, quindi un tipo Bambino da 0 a 12 anni comprende chi ne ha 12. Quando un membro seleziona un componente della famiglia la cui data di nascita rientra nella fascia d'età di un tipo, la pagina di iscrizione sceglie quel tipo per lui. Può comunque scegliere un tipo diverso.
7. Facoltativamente imposta **Ordine** per controllare l'ordine in cui vengono elencati i tipi.
8. Fai clic su **Salva**.

Per rimuovere un tipo salvato, fai clic sulla sua icona di eliminazione e conferma "Rimuovere questo elemento? Non si può annullare."; viene rimosso subito. Le selezioni e i codici sconto si rimuovono allo stesso modo. Per salvare tipi di partecipante, selezioni e codici sconto serve il permesso **Modifica iscrizioni**.

Durante l'iscrizione, ogni partecipante sceglie un tipo; i tipi esauriti sono mostrati come **Esaurito** e non possono essere selezionati. Il registro mostra il tipo di ciascun partecipante e i conteggi progressivi per tipo.

### Acconti {#deposits}

Un acconto permette di riservare un posto pagando una parte del prezzo e saldando il resto più tardi. Inseriscilo nella casella **Acconto** del tipo. Deve essere maggiore di 0 e non superiore al prezzo; B1 mostra "Maggiore di 0, fino al prezzo" e non salva un tipo con un acconto non valido.

Quando qualcuno paga online in fase di iscrizione, ogni partecipante di quel tipo viene addebitato dell'acconto invece del prezzo intero. Le selezioni continuano ad essere addebitate per intero, e l'importo addebitato non supera mai il totale dopo l'eventuale codice sconto. Il passaggio di pagamento mostra **Da pagare oggi** e **Saldo da pagare in seguito** sotto il totale dell'ordine, così chi si iscrive sa cosa deve. Il resto resta sull'iscrizione come saldo dovuto, che il membro può pagare da [Le mie iscrizioni](../../b1-church/events/my-registrations.md) con **Completa pagamento**, oppure che puoi registrare quando paga di persona (vedi [Registrare pagamenti e rimborsi](#recording-payments-and-refunds)).

Un acconto pari al prezzo addebita il prezzo intero. Se chi si iscrive sceglie **Iscriviti e paga più tardi**, in fase di iscrizione non viene addebitato nulla e l'intero importo resta dovuto.

## Selezioni {#selections}

Le selezioni sono extra facoltativi a pagamento -- magliette, piani pasto, potenziamenti per le attività.

1. Espandi la sezione a fisarmonica **Selezioni** e fai clic su **Aggiungi selezione**.
2. Inserisci un **Nome**, una **Descrizione** facoltativa e un **Prezzo** (0 viene mostrato come "Gratuito").
3. Facoltativamente imposta una **Capienza** (totale disponibile su tutte le iscrizioni) e una **Qtà max** (il massimo che una singola iscrizione può ordinarne).
4. Fai clic su **Salva**.

Chi si iscrive sceglie le quantità durante la registrazione, e i totali contano nella capienza, così non vendi mai più del disponibile.

## Codici sconto {#discount-codes}

1. Espandi la sezione a fisarmonica **Codici sconto** e fai clic su **Aggiungi codice sconto**.
2. Inserisci il **Codice** che chi si iscrive digiterà.
3. Scegli il **Tipo** -- **Percentuale** oppure **Importo** -- e il suo **Valore**.
4. Facoltativamente limita il codice con una **Data di inizio** / **Data di fine**, un **Minimo di membri** (numero minimo di partecipanti nell'iscrizione) e **Utilizzi massimi**.
5. Fai clic su **Salva**.

Ogni codice mostra un conteggio **Utilizzi** così puoi vedere quante volte è stato riscattato. Chi si iscrive riceve un riscontro immediato quando applica un codice -- inclusi messaggi chiari quando un codice è scaduto, non ancora attivo o richiede più partecipanti.

## Lista d'attesa {#waitlist}

Attiva **Attiva lista d'attesa** nella scheda Impostazioni iscrizione. Quando l'evento raggiunge la capienza:

- Ai nuovi iscritti viene offerto un posto in lista d'attesa invece di essere respinti. Completano la stessa iscrizione (il pagamento viene saltato finché sono in lista d'attesa).
- Quando qualcuno annulla, l'iscrizione più vecchia in lista d'attesa viene **promossa automaticamente** e riceve un'email che avvisa che si è liberato un posto. Se deve un saldo, l'email lo collega a [Le mie iscrizioni](../../b1-church/events/my-registrations.md) sul sito B1 della tua chiesa, dove può completare il pagamento.
- Puoi promuovere manualmente qualcuno in qualsiasi momento con l'azione **Promuovi** su una riga in lista d'attesa -- utile dopo aver aumentato la capienza dell'evento.

:::info
Le iscrizioni promosse restano *in attesa* finché non viene pagato l'eventuale saldo; il pagamento (o l'assenza di importi da pagare) le conferma.
:::

## Il registro delle iscrizioni {#the-registration-roster}

Questa sezione riguarda la parte economica del registro. Per la pagina dell'elenco, le colonne del registro, i filtri, **Aggiungi partecipante**, **Esporta CSV** e le azioni di annullamento, ripristino, promozione ed eliminazione nel dettaglio, vedi [Gestire le iscrizioni](./managing-registrations.md).

Apri un evento dalla pagina Iscrizioni per vedere ogni iscrizione. Il titolo della scheda mostra quante iscrizioni occupano un posto rispetto alla capienza (ad esempio *Iscrizioni (18 / 20)*). Contano solo le iscrizioni in attesa e confermate; quando ci sono persone in lista d'attesa, il titolo aggiunge il conteggio (ad esempio *· 3 in lista d'attesa*), e lo stesso conteggio compare sotto la barra della capienza. Il numero più grande sopra la barra della capienza conta **persone** anziché iscrizioni -- tutti quelli presenti in ciascuna iscrizione in attesa o confermata -- quindi una famiglia di quattro persone conta come quattro. Il limite di capienza, invece, continua a contare le iscrizioni. La tabella mostra **Nome**, **Membri**, **Tipo** (il tipo di ciascun partecipante), **Pagato / Totale** (con un avviso di saldo quando restano somme da pagare), **Stato** e **Data**, oltre ai chip con il conteggio per tipo sopra la tabella.

- Fai clic sull'icona dei dettagli di una riga per aprire la finestra **Dettagli iscrizione** -- i membri con i loro tipi, le selezioni con quantità e prezzi, pagato/saldo, una tabella **Pagamenti** che elenca ogni pagamento e rimborso (**Importo**, **Metodo**, **Tipo**, **Data**) e le risposte di chi si è iscritto quando l'evento ha delle domande. I rimborsi compaiono con importi negativi, e finché non c'è un pagamento compare "Nessun pagamento registrato."
- **Esporta CSV** scarica il registro con colonne per membri, tipi di partecipante, selezioni, pagato/totale/saldo, stato e una colonna per ogni domanda di iscrizione. Se hai attivato dei filtri, vengono esportate solo le iscrizioni che vedi.
- **Aggiungi partecipante** registra un'iscrizione fatta di persona o per telefono per qualsiasi persona della tua chiesa. Scegli la persona e, per un evento a pagamento, il suo tipo di partecipante. Il suo addebito non viene effettuato: un'iscrizione a pagamento viene salvata come **in attesa** con l'intero importo come saldo dovuto. Se la tua chiesa ha le donazioni online, la persona può pagarlo da [Le mie iscrizioni](../../b1-church/events/my-registrations.md); altrimenti riscuoti di persona e [registra il pagamento](#recording-payments-and-refunds). Per aggiungere partecipanti ti serve il permesso **Modifica iscrizioni**. Una persona che è già in un'altra iscrizione attiva per l'evento non può essere aggiunta di nuovo.
- **Invia sollecito di saldo** compare quando qualcuno deve dei soldi (vedi [Inviare solleciti di saldo](#sending-balance-reminders)).

### Filtrare il registro

I chip di filtro sopra la tabella restringono l'elenco. Fai clic su un chip per attivarlo e di nuovo per disattivarlo; puoi combinarli.

- **Confermate**, **In attesa**, **In lista d'attesa** e **Annullate** -- Mostrano uno stato. Un chip compare solo quando almeno un'iscrizione ha quello stato.
- Un chip per tipo di partecipante -- Compare quando l'evento ha più di un tipo. Mostra le iscrizioni con almeno un partecipante di quel tipo.
- **Saldo da pagare** -- Mostra le iscrizioni che devono ancora dei soldi.
- **Solo domande senza risposta** -- Compare quando l'evento ha Domande di iscrizione. Mostra le iscrizioni senza ancora alcuna risposta.

Se nulla corrisponde, il registro dice "Nessuna iscrizione corrisponde a questi filtri."

### Modificare un'iscrizione {#editing-a-registration}

1. Fai clic sull'icona dei dettagli della riga per aprire **Dettagli iscrizione**, poi fai clic su **Modifica**. (Le iscrizioni annullate non possono essere modificate.)
2. Modifica nome, cognome o **Tipo** di ciascuna persona (ogni tipo mostra il suo prezzo; è disponibile anche **Nessun tipo**). Fai clic sull'icona di rimozione per togliere qualcuno, oppure fai clic su **Aggiungi persona** e cerca qualcuno della tua chiesa per aggiungerlo -- le persone già presenti nell'iscrizione non compaiono nella ricerca. Ogni persona deve avere nome e cognome.
3. Se l'evento ha delle selezioni, cambia la **Qtà** di ciascuna, fino alla **Qtà max** della selezione.
4. Fai clic su **Salva**.

Il totale viene ricalcolato al salvataggio, ma non viene addebitato né rimborsato nulla. Se il nuovo totale lascia un saldo, il membro può pagarlo da Le mie iscrizioni oppure puoi registrare un pagamento. Se scende sotto quanto ha già pagato, registra un rimborso per la differenza. Si applicano ancora le capienze di tipi e selezioni, quindi B1 ti avvisa se un tipo o una selezione scelti sono esauriti.

### Annullare, ripristinare ed eliminare

Le icone alla fine di ogni riga (passa con il mouse per vederne i nomi) includono:

- **Annulla iscrizione** -- Contrassegna l'iscrizione come annullata dopo la tua conferma. Chi si è iscritto riceve un'email di annullamento, il suo posto viene liberato e, se l'evento ha una lista d'attesa, la persona successiva viene promossa automaticamente. I pagamenti restano registrati.
- **Ripristina** -- Compare al posto di Annulla su un'iscrizione annullata. Torna **In attesa** se deve ancora dei soldi, oppure **Confermata** se non ne deve. Il ripristino viene rifiutato, con un messaggio, se l'evento nel frattempo è al completo, se uno dei suoi tipi di partecipante è al completo, se il codice sconto non ha più utilizzi disponibili, o se la persona nel frattempo si è iscritta di nuovo con un'altra iscrizione.
- **Elimina** -- Rimuove definitivamente l'iscrizione dopo la conferma. Un'iscrizione con pagamenti non può essere eliminata: B1 mostra "Questa iscrizione ha dei pagamenti, quindi non può essere eliminata. Annullala per conservare la registrazione dei pagamenti."

## Registrare pagamenti e rimborsi {#recording-payments-and-refunds}

Quando qualcuno paga in contanti o con assegno, oppure devi restituire dei soldi, registralo nella finestra **Dettagli iscrizione** così il registro e il saldo del membro restano corretti. Per vedere questi pulsanti ti serve il permesso **Modifica iscrizioni**.

### Registrare un pagamento in contanti o con assegno

1. Nel registro, fai clic sull'icona dei dettagli della riga per aprire **Dettagli iscrizione**.
2. Fai clic su **Registra pagamento**. Il pulsante compare solo quando l'iscrizione ha un saldo dovuto e non è annullata o in lista d'attesa.
3. Inserisci l'**Importo**. Parte dal saldo intero e non può superare il saldo dovuto.
4. Scegli il **Metodo**: **Contanti**, **Assegno** o **Altro**. Per un assegno puoi inserire il **Numero di assegno**.
5. Fai clic su **Registra pagamento**.

Il pagamento compare nella tabella **Pagamenti** e il saldo diminuisce. Un'iscrizione **in attesa** diventa **confermata** quando viene pagata per intero.

### Rimborsare un pagamento online

Ogni pagamento con carta online nella tabella **Pagamenti** ha un pulsante **Rimborsa**.

1. Fai clic su **Rimborsa** sul pagamento.
2. Nella finestra **Rimborsa pagamento**, inserisci l'**Importo**. Puoi rimborsare tutto o parte del pagamento, fino a ciò che non è già stato rimborsato.
3. Fai clic su **Rimborsa**.

Il rimborso torna sulla carta o sul conto bancario originale tramite il tuo gateway di pagamento e non può essere annullato. Se il gateway lo rifiuta, non viene registrato nulla e B1 mostra l'errore.

### Registrare un rimborso in contanti o con assegno

Usa **Registra rimborso** quando restituisci denaro al di fuori del gateway di pagamento (ad esempio contanti alla porta o un assegno della chiesa).

1. In **Dettagli iscrizione**, fai clic su **Registra rimborso**. Compare appena l'iscrizione ha un importo pagato.
2. Inserisci l'**Importo** (inizia vuoto; la finestra mostra **Fino a** l'importo pagato), scegli il **Metodo** e aggiungi il **Numero di assegno** per un assegno.
3. Fai clic su **Registra rimborso**.

:::info
Un rimborso riduce l'importo pagato, quindi, a meno che tu non riduca anche il totale dell'iscrizione, il saldo dovuto torna a salire dell'importo rimborsato. I rimborsi non cambiano mai lo stato di un'iscrizione: se la persona non viene, annulla l'iscrizione separatamente.
:::

## Inviare solleciti di saldo {#sending-balance-reminders}

Quando chi si è iscritto deve ancora dei soldi, sopra il registro compare un pulsante **Invia sollecito di saldo**.

1. Fai clic su **Invia sollecito di saldo**.
2. Conferma la richiesta, che indica quante persone riceveranno l'email.

Ogni iscritto in attesa o confermato che deve dei soldi riceve un'email con l'evento, il suo totale, quanto ha pagato e il saldo dovuto, con un link per pagare da [Le mie iscrizioni](../../b1-church/events/my-registrations.md). Le iscrizioni in lista d'attesa e annullate vengono saltate, e chi non ha un indirizzo email non può essere raggiunto. Un messaggio indica quanti solleciti sono stati inviati. B1 non tiene traccia dei solleciti precedenti, quindi ogni clic invia un'email a tutti quelli che devono ancora pagare.

## Come funzionano i pagamenti

I pagamenti passano dallo stesso gateway di donazioni che la tua chiesa usa già per le donazioni -- i dati della carta vanno direttamente al fornitore e non passano mai dai server di B1. I prezzi vengono sempre calcolati sul server a partire dai tipi, dalle selezioni e dai codici sconto configurati, quindi chi si iscrive non può alterare il totale. I membri che hanno effettuato l'accesso possono pagare con una carta salvata. Gli ospiti inseriscono una carta al momento del pagamento e devono spuntare la casella **Non sono un robot** prima di pagare.

### Chiese senza donazioni online {#churches-without-online-giving}

Se la tua chiesa non ha un fornitore di donazioni configurato, gli eventi a pagamento possono comunque accettare iscrizioni. Il passaggio di pagamento comunica a chi si iscrive che il pagamento online non è disponibile e che può pagare direttamente la chiesa, e un pulsante **Iscriviti e paga più tardi** salva l'iscrizione. Viene salvata come **in attesa** con l'intero importo come saldo dovuto, e compare nel registro con un avviso di saldo. Quando paga, usa **Registra pagamento** nella finestra Dettagli iscrizione (vedi [Registrare pagamenti e rimborsi](#recording-payments-and-refunds)); quando il saldo viene pagato per intero, l'iscrizione viene confermata.

## Articoli correlati {#related-articles}

- [Creare calendari](./creating-calendars.md#enabling-event-registration) — attiva le iscrizioni e le impostazioni di base
- [Gestire le iscrizioni](./managing-registrations.md) — il registro, i filtri, le esportazioni e le azioni di riga
- [Configurazione delle donazioni online](../donations/online-giving-setup.md) — configura il gateway di pagamento usato al checkout
- [Iscriversi agli eventi](../../b1-church/events/registering.md) — cosa vedono i membri quando si iscrivono
- [Le mie iscrizioni](../../b1-church/events/my-registrations.md) — come i membri pagano i saldi e modificano le iscrizioni

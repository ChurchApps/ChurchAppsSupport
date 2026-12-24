---
title: "Iscrizioni a pagamento"
description: "Configura le iscrizioni a pagamento agli eventi in B1 Admin: tipi di partecipante con prezzo, caparre, extra, codici sconto, pagamento differito, liste d'attesa e registrazione di pagamenti e rimborsi."
---

# Iscrizioni a pagamento

<div class="article-intro">

L'iscrizione a un evento può andare oltre un semplice conteggio dei partecipanti. Puoi definire tipi di partecipante con un prezzo (ad esempio Adulto e Bambino) con caparre e fasce d'età facoltative, offrire extra opzionali con prezzi e quantità propri, creare codici sconto e riscuotere il pagamento al momento dell'iscrizione tramite il fornitore di donazioni già attivo nella tua chiesa. I membri possono pagare più tardi in contanti o con assegno, se lo consenti, e il personale può registrare questi pagamenti ed emettere rimborsi dall'elenco dei partecipanti. Quando un evento è al completo, una lista d'attesa facoltativa mantiene in fila i membri interessati e li promuove automaticamente man mano che si liberano posti.

</div>

## Video tutorial

<YouTube id="PYgUqmrCE78" title="Event Registration and Paid Events in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Attiva prima l'iscrizione per l'evento — vedi [Creare calendari](./creating-calendars.md#enabling-event-registration)
- Ti serve il permesso **Modifica contenuti** per aprire le pagine Iscrizioni, **Visualizza iscrizioni** per vedere l'elenco dei partecipanti e **Modifica iscrizioni** per salvare tipi di partecipante, selezioni e codici sconto, aggiungere partecipanti, registrare pagamenti e rimborsi, inviare promemoria per il saldo e promuovere, annullare, ripristinare o eliminare le iscrizioni. Tutti e tre si trovano nella sezione **Contenuti** di [Ruoli e permessi](../settings/roles-permissions.md).
- Per riscuotere pagamenti online, la tua chiesa deve avere [le donazioni online configurate](../donations/online-giving-setup.md) (Stripe, PayPal o Kingdom Funding). Gli eventi gratuiti non richiedono alcuna configurazione delle donazioni. Senza donazioni online, le iscrizioni a pagamento funzionano comunque, ma le persone pagano direttamente alla chiesa — vedi [Chiese senza donazioni online](#churches-without-online-giving).

</div>

## Aprire le impostazioni di iscrizione

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), scegli **Calendari > Iscrizioni** e clicca sul tuo evento (oppure clicca sull'evento nel suo calendario e scegli **Gestisci iscrizioni**).
2. Clicca su **Modifica impostazioni**. La scheda **Impostazioni di iscrizione** mostra le opzioni di base — **Abilita iscrizione**, **Capienza**, **Abilita lista d'attesa**, **I membri possono annullare la propria iscrizione**, **Consenti pagamento differito (contanti o assegno)**, **Apertura/Chiusura iscrizioni**, **Tag**, **Domande di iscrizione** e **Messaggio di conferma** — con un pulsante **Salva impostazioni**.
3. Sotto le opzioni di base ci sono tre fisarmoniche: **Tipi di partecipante**, **Selezioni** e **Codici sconto**. Ognuna ha un proprio pulsante **Salva**, separato da **Salva impostazioni**; B1 ti avvisa se stai uscendo con modifiche non salvate. Clicca su **Torna alle iscrizioni** per tornare all'elenco dei partecipanti.

## Copiare la configurazione da un altro evento {#copying-setup-from-another-event}

Se organizzi di nuovo lo stesso tipo di evento (un ritiro annuale o il VBS ogni estate), copia la sua configurazione invece di reinserire ogni prezzo.

1. Apri la pagina di iscrizione del nuovo evento e clicca su **Modifica impostazioni**.
2. Clicca su **Copia configurazione da un altro evento** in alto nella scheda **Impostazioni di iscrizione**. Il pulsante è disattivato finché hai modifiche non salvate; salvale o scartale prima.
3. Scegli l'evento in **Copia da**. L'elenco mostra ogni altro evento con l'iscrizione attiva, dal più recente, ciascuno con la sua data. Se non ce n'è nessuno, la finestra dice "Nessun altro evento ha l'iscrizione attiva."
4. Clicca su **Copia configurazione**. Un messaggio conferma "Configurazione copiata da" l'evento scelto, e le tre fisarmoniche si ricaricano con le righe copiate.

La copia porta con sé le impostazioni **Capienza**, **Abilita lista d'attesa**, **Tag** e **Domande di iscrizione**, oltre a ogni tipo di partecipante (con prezzo, caparra, capienza e fascia d'età), selezione e codice sconto. Le iscrizioni non vengono mai copiate. Se questo evento ha già un tipo di partecipante o una selezione con lo stesso nome, oppure un codice sconto con lo stesso codice, quello esistente viene mantenuto così com'è. Le date di apertura e chiusura delle iscrizioni, le opzioni di pagamento differito e di annullamento autonomo e il messaggio di conferma non vengono copiati, quindi verificali prima di aprire le iscrizioni.

## Opzioni di pagamento e annullamento {#payment-and-cancellation-options}

Queste impostazioni nella scheda **Impostazioni di iscrizione** controllano come i membri pagano, se possono annullare online e cosa dice l'email di conferma. Clicca su **Salva impostazioni** dopo averle modificate.

- **I membri possono annullare la propria iscrizione** -- Attivo per impostazione predefinita. Se lo disattivi, il link **Annulla iscrizione** non compare più nella pagina [Le mie iscrizioni](../../b1-church/events/my-registrations.md) del membro, che quindi deve contattare la chiesa. Il personale può comunque annullare qualsiasi iscrizione dall'elenco dei partecipanti.
- **Consenti pagamento differito (contanti o assegno)** -- Disattivato per impostazione predefinita. Quando è attivo, il passaggio del pagamento su un evento a pagamento mostra un pulsante **Iscriviti e paga dopo** sotto il modulo della carta, con la nota "Oppure iscriviti ora e paga in contanti o con assegno all'evento." L'iscrizione viene salvata come **in attesa** con l'intero importo come saldo dovuto. Le chiese senza donazioni online consentono sempre il pagamento differito (vedi [Chiese senza donazioni online](#churches-without-online-giving)).
- **Messaggio di conferma** -- Testo semplice facoltativo (fino a 2.000 caratteri) aggiunto all'email di conferma dell'iscrizione, come indicazioni stradali, cosa portare o un link a una riunione. Le interruzioni di riga vengono mantenute. Chi si unisce alla lista d'attesa non riceve il messaggio, perché non ha ancora un posto. Svuota la casella per smettere di inviarlo.

## Tipi di partecipante {#attendee-types}

I tipi di partecipante ti permettono di applicare prezzi diversi a diversi tipi di partecipanti e di limitare separatamente ciascuno di essi.

1. Espandi la fisarmonica **Tipi di partecipante** e clicca su **Aggiungi tipo**.
2. Inserisci un **Nome** (ad esempio "Adulto", "Bambino", "Studente").
3. Imposta un **Prezzo**. Usa 0 per un tipo gratuito.
4. Facoltativamente, imposta una **Caparra** per addebitare meno dell'intero prezzo all'iscrizione (vedi [Caparre](#deposits)).
5. Facoltativamente, imposta una **Capienza** solo per questo tipo (ad esempio solo 20 posti Bambino). Lascia vuoto per nessun limite per tipo.
6. Facoltativamente, imposta **Età minima** ed **Età massima**. Le età sono espresse in anni e sono incluse, quindi un tipo Bambino da 0 a 12 anni comprende chi ha 12 anni. Quando un membro seleziona un componente del nucleo familiare la cui data di nascita rientra nella fascia d'età di un tipo, la pagina di iscrizione seleziona quel tipo per lui. Può comunque scegliere un tipo diverso.
7. Facoltativamente, imposta **Ordine** per controllare l'ordine in cui vengono elencati i tipi.
8. Clicca su **Salva**.

Per rimuovere un tipo salvato, clicca sulla sua icona di eliminazione e conferma "Rimuovere questo elemento? Non è possibile annullare l'operazione."; viene rimosso subito. Le selezioni e i codici sconto si rimuovono allo stesso modo. Salvare tipi di partecipante, selezioni e codici sconto richiede il permesso **Modifica iscrizioni**.

Durante l'iscrizione, ogni partecipante sceglie un tipo; i tipi esauriti sono mostrati come **Esaurito** e non possono essere selezionati. L'elenco dei partecipanti mostra il tipo di ciascun partecipante e i conteggi progressivi per tipo.

### Caparre {#deposits}

La caparra permette di tenere un posto pagando una parte del prezzo e saldando il resto in seguito. Inseriscila nella casella **Caparra** del tipo. Deve essere maggiore di 0 e non superiore al prezzo; B1 mostra "Maggiore di 0, fino al prezzo" e non salva un tipo con una caparra non valida.

Quando qualcuno paga online all'iscrizione, ogni partecipante di quel tipo viene addebitato della caparra invece dell'intero prezzo. Le selezioni vengono ancora addebitate per intero, e l'importo addebitato non è mai superiore al totale dopo qualsiasi codice sconto. Il passaggio del pagamento mostra **Da pagare oggi** e **Saldo da pagare più tardi** sotto il totale dell'ordine, così chi si iscrive sa cosa deve. Il resto rimane sull'iscrizione come saldo dovuto, che il membro può pagare da [Le mie iscrizioni](../../b1-church/events/my-registrations.md) con **Completa il pagamento**, oppure che tu puoi registrare quando paga di persona (vedi [Registrare pagamenti e rimborsi](#recording-payments-and-refunds)).

Una caparra pari al prezzo addebita l'intero prezzo. Se chi si iscrive sceglie **Iscriviti e paga dopo**, all'iscrizione non viene addebitato nulla e l'intero importo è dovuto.

## Selezioni

Le selezioni sono extra opzionali a pagamento — magliette, piani pasto, potenziamenti di attività.

1. Espandi la fisarmonica **Selezioni** e clicca su **Aggiungi selezione**.
2. Inserisci un **Nome**, una **Descrizione** facoltativa e un **Prezzo** (0 viene mostrato come "Gratuito").
3. Facoltativamente, imposta una **Capienza** (totale disponibile su tutte le iscrizioni) e una **Quantità massima** (il massimo che una singola iscrizione può ordinare).
4. Clicca su **Salva**.

Chi si iscrive sceglie le quantità durante l'iscrizione, e i totali contano sulla capienza, così non vendi mai più posti di quanti ne hai.

## Codici sconto

1. Espandi la fisarmonica **Codici sconto** e clicca su **Aggiungi codice sconto**.
2. Inserisci il **Codice** che chi si iscrive digiterà.
3. Scegli il **Tipo** — **Percentuale** o **Importo** — e il suo **Valore**.
4. Facoltativamente, limita il codice con una **Data di inizio** / **Data di fine**, un **Min. partecipanti** (numero minimo di partecipanti nell'iscrizione) e un **Utilizzi massimi**.
5. Clicca su **Salva**.

Ogni codice mostra un conteggio **Utilizzi**, così puoi vedere quante volte è stato usato. Chi si iscrive riceve un riscontro immediato quando applica un codice, incluse indicazioni chiare se il codice è scaduto, non ancora iniziato o richiede più partecipanti.

## Lista d'attesa {#waitlist}

Attiva **Abilita lista d'attesa** nella scheda Impostazioni di iscrizione. Quando l'evento non ha posto per tutti in una nuova iscrizione:

- Ai nuovi iscritti viene offerto un posto in lista d'attesa invece di essere respinti. Completano la stessa procedura di iscrizione (il pagamento viene saltato finché sono in lista d'attesa).
- Quando qualcuno annulla, l'iscrizione in lista d'attesa più vecchia che rientra nei posti liberi viene **promossa automaticamente** e riceve un'email che comunica che si è liberato un posto. Se devono un saldo, l'email li porta a [Le mie iscrizioni](../../b1-church/events/my-registrations.md) sul sito B1 della tua chiesa, dove possono completare il pagamento.
- Puoi promuovere manualmente qualcuno in qualsiasi momento con l'azione **Promuovi** su una riga in lista d'attesa — utile dopo aver aumentato la capienza dell'evento.

:::info
Le iscrizioni promosse restano *in attesa* finché il saldo non viene pagato; il pagamento (o l'assenza di un saldo da pagare) le conferma.
:::

## L'elenco dei partecipanti {#the-registration-roster}

Questa sezione riguarda la parte economica dell'elenco. Per la pagina di elenco, le colonne, i filtri, **Aggiungi partecipante**, **Esporta CSV** e le azioni di annullamento, ripristino, promozione ed eliminazione in dettaglio, vedi [Gestire le iscrizioni](./managing-registrations.md).

Apri un evento dalla pagina Iscrizioni per vedere tutte le iscrizioni. Il titolo della scheda mostra quante iscrizioni occupano un posto (ad esempio *Iscrizioni (18)*). Contano solo le iscrizioni in sospeso e confermate; quando ci sono persone in lista d'attesa, il titolo aggiunge il conteggio (ad esempio *· 3 in lista d'attesa*), e lo stesso conteggio compare sotto la barra della capienza. Il numero più grande sopra la barra della capienza conta **persone** -- tutti i partecipanti di ogni iscrizione in sospeso o confermata -- quindi una famiglia di quattro persone conta come quattro. La capienza limita le persone, quindi questo è il numero da confrontare con essa. La tabella mostra **Nome**, **Membri**, **Tipo** (il tipo di ciascun partecipante), **Pagato / Totale** (con un avviso di saldo quando restano somme da pagare), **Stato** e **Data**, più i chip con i conteggi per tipo sopra la tabella.

- Clicca sull'icona dei dettagli di una riga per aprire la finestra **Dettagli iscrizione** — membri con i rispettivi tipi, selezioni con quantità e prezzi, pagato/saldo, una tabella **Pagamenti** che elenca ogni pagamento e rimborso (**Importo**, **Metodo**, **Tipo**, **Data**) e le risposte di chi si è iscritto quando l'evento ha delle domande. I rimborsi compaiono come importi negativi, e "Nessun pagamento registrato." compare finché non ce n'è uno.
- **Esporta CSV** scarica l'elenco con colonne per membri, tipi di partecipante, selezioni, pagato/totale/saldo, stato e una colonna per ogni domanda di iscrizione. Se hai attivato dei filtri, vengono esportate solo le iscrizioni che puoi vedere.
- **Aggiungi partecipante** registra un'iscrizione offline o telefonica per qualsiasi persona della tua chiesa. Scegli la persona e, per un evento a pagamento, il suo tipo di partecipante. La sua carta non viene addebitata: un'iscrizione a pagamento viene salvata come **in attesa** con l'intero importo come saldo dovuto. Se la tua chiesa ha le donazioni online, la persona può pagare da [Le mie iscrizioni](../../b1-church/events/my-registrations.md); altrimenti riscuoti di persona e [registra il pagamento](#recording-payments-and-refunds). Per aggiungere partecipanti serve il permesso **Modifica iscrizioni**. Una persona che è già in un'altra iscrizione attiva per l'evento non può essere aggiunta di nuovo.
- **Invia promemoria per il saldo** compare quando qualcuno deve dei soldi (vedi [Inviare promemoria per il saldo](#sending-balance-reminders)).

### Filtrare l'elenco

I chip con i filtri sopra la tabella restringono l'elenco. Clicca su un chip per attivarlo e cliccalo di nuovo per disattivarlo; puoi combinarli.

- **Confermata**, **In attesa**, **In lista d'attesa** e **Annullata** -- Mostrano un solo stato. Un chip compare solo quando almeno un'iscrizione ha quello stato.
- Un chip per ogni tipo di partecipante -- Mostrato quando l'evento ha più di un tipo. Mostra le iscrizioni con almeno un partecipante di quel tipo.
- **Saldo dovuto** -- Mostra le iscrizioni che devono ancora dei soldi.
- **Solo domande senza risposta** -- Mostrato quando l'evento ha Domande di iscrizione. Mostra le iscrizioni senza ancora alcuna risposta.

Se nulla corrisponde, l'elenco dice "Nessuna iscrizione corrisponde a questi filtri."

### Modificare un'iscrizione {#editing-a-registration}

1. Clicca sull'icona dei dettagli della riga per aprire **Dettagli iscrizione**, poi clicca su **Modifica**. (Le iscrizioni annullate non possono essere modificate.)
2. Cambia il nome, il cognome o il **Tipo** di ogni persona (ogni tipo mostra il suo prezzo; è disponibile anche **Nessun tipo**). Clicca sull'icona di rimozione per togliere qualcuno, oppure clicca su **Aggiungi persona** e cerca qualcuno della tua chiesa per aggiungerlo — le persone già presenti nell'iscrizione sono escluse dalla ricerca. Ogni persona deve avere nome e cognome.
3. Se l'evento ha delle selezioni, cambia la **Qtà** di ciascuna, fino alla **Quantità massima** della selezione.
4. Clicca su **Salva**.

Il totale viene ricalcolato al salvataggio, ma non viene addebitato né rimborsato nulla. Se il nuovo totale lascia un saldo, il membro può pagarlo da Le mie iscrizioni oppure puoi registrare un pagamento. Se scende sotto quanto ha già pagato, registra un rimborso per la differenza. La capienza di tipi e selezioni continua ad applicarsi, quindi B1 ti avvisa se un tipo o una selezione scelti sono esauriti.

### Annullare, ripristinare ed eliminare

Le icone alla fine di ogni riga (passa sopra con il mouse per vederne il nome) includono:

- **Annulla iscrizione** -- Segna l'iscrizione come annullata dopo la tua conferma. A chi si è iscritto viene inviata un'email che comunica l'annullamento, il suo posto viene liberato e, se l'evento ha una lista d'attesa, la persona successiva viene promossa automaticamente. I pagamenti restano registrati.
- **Ripristina** -- Mostrato al posto di Annulla su un'iscrizione annullata. Torna **In attesa** se deve ancora dei soldi, oppure **Confermata** se non ne deve. Il ripristino viene rifiutato, con un messaggio, se l'evento è ora al completo, se uno dei suoi tipi di partecipante è al completo, se il suo codice sconto non ha più utilizzi disponibili, oppure se la persona nel frattempo si è iscritta di nuovo a un'altra iscrizione.
- **Elimina** -- Rimuove in modo permanente l'iscrizione dopo la conferma. Un'iscrizione con pagamenti non può essere eliminata: B1 mostra "Questa iscrizione ha dei pagamenti, quindi non può essere eliminata. Annullala invece, per conservare le registrazioni dei pagamenti."

## Registrare pagamenti e rimborsi {#recording-payments-and-refunds}

Quando qualcuno paga in contanti o con assegno, oppure devi restituire del denaro, registralo nella finestra **Dettagli iscrizione** così l'elenco e il saldo del membro restano corretti. Per vedere questi pulsanti serve il permesso **Modifica iscrizioni**.

### Registrare un pagamento in contanti o con assegno

1. Nell'elenco, clicca sull'icona dei dettagli della riga per aprire **Dettagli iscrizione**.
2. Clicca su **Registra pagamento**. Il pulsante compare solo quando l'iscrizione ha un saldo dovuto e non è annullata o in lista d'attesa.
3. Inserisci l'**Importo**. Parte dall'intero saldo e non può superare il saldo dovuto.
4. Scegli il **Metodo**: **Contanti**, **Assegno** o **Altro**. Per un assegno, puoi inserire il **Numero dell'assegno**.
5. Clicca su **Registra pagamento**.

Il pagamento compare nella tabella **Pagamenti** e il saldo diminuisce. Un'iscrizione **in attesa** diventa **confermata** quando viene pagata per intero.

### Rimborsare un pagamento online

Ogni pagamento online con carta nella tabella **Pagamenti** ha un pulsante **Rimborsa**.

1. Clicca su **Rimborsa** sul pagamento.
2. Nella finestra **Rimborso pagamento**, inserisci l'**Importo**. Puoi rimborsare tutto o parte del pagamento, fino a quanto non è già stato rimborsato.
3. Clicca su **Rimborsa**.

Il rimborso torna sulla carta o sul conto bancario originale tramite il tuo gateway di pagamento e non può essere annullato. Se il gateway lo rifiuta, non viene registrato nulla e B1 mostra l'errore.

### Registrare un rimborso in contanti o con assegno

Usa **Registra rimborso** quando restituisci denaro al di fuori del tuo gateway di pagamento (ad esempio contanti alla porta o un assegno della chiesa).

1. In **Dettagli iscrizione**, clicca su **Registra rimborso**. Compare quando l'iscrizione ha un importo pagato.
2. Inserisci l'**Importo** (parte vuoto; la finestra mostra **Fino a** l'importo pagato), scegli il **Metodo** e aggiungi un **Numero dell'assegno** per un assegno.
3. Clicca su **Registra rimborso**.

:::info
Un rimborso riduce l'importo pagato, quindi, a meno che tu non riduca anche il totale dell'iscrizione, il saldo dovuto torna a salire dell'importo rimborsato. I rimborsi non cambiano mai lo stato di un'iscrizione: annulla l'iscrizione separatamente se la persona non partecipa.
:::

## Inviare promemoria per il saldo {#sending-balance-reminders}

Quando chi si è iscritto deve ancora dei soldi, sopra l'elenco compare il pulsante **Invia promemoria per il saldo**.

1. Clicca su **Invia promemoria per il saldo**.
2. Conferma la richiesta, che indica quante persone riceveranno un'email.

Ogni iscritto in attesa o confermato che deve dei soldi riceve un'email con l'evento, il suo totale, quanto ha pagato e il saldo dovuto, con un link per pagare da [Le mie iscrizioni](../../b1-church/events/my-registrations.md). Le iscrizioni in lista d'attesa e annullate vengono saltate, e le persone senza indirizzo email non possono essere raggiunte. Un messaggio mostra quanti promemoria sono stati inviati. B1 non tiene traccia dei promemoria precedenti, quindi ogni clic invia un'email a tutti quelli che devono ancora dei soldi.

## Come funziona il pagamento

I pagamenti passano dallo stesso gateway di donazioni che la tua chiesa già usa — i dati della carta vanno direttamente al fornitore e non passano mai dai server di B1. I prezzi vengono sempre calcolati sul server a partire dai tipi, dalle selezioni e dai codici sconto configurati, quindi chi si iscrive non può manomettere il totale. I membri che hanno effettuato l'accesso possono pagare con una carta salvata. Gli ospiti inseriscono la carta al checkout e devono spuntare la casella **Non sono un robot** prima di pagare.

### Chiese senza donazioni online {#churches-without-online-giving}

Se la tua chiesa non ha un fornitore di donazioni configurato, gli eventi a pagamento possono comunque accettare iscrizioni. Il passaggio del pagamento informa chi si iscrive che il pagamento online non è disponibile e che può pagare direttamente la chiesa, e un pulsante **Iscriviti e paga dopo** salva l'iscrizione. Viene salvata come **in attesa** con l'intero importo come saldo dovuto, e compare nell'elenco con un avviso di saldo. Quando pagano, usa **Registra pagamento** nella finestra Dettagli iscrizione (vedi [Registrare pagamenti e rimborsi](#recording-payments-and-refunds)); quando il saldo è pagato per intero, l'iscrizione viene confermata.

## Articoli correlati

- [Creare calendari](./creating-calendars.md#enabling-event-registration) — attivare l'iscrizione e le impostazioni di base
- [Gestire le iscrizioni](./managing-registrations.md) — l'elenco delle iscrizioni, le colonne, i filtri, le esportazioni e le azioni sulle righe
- [Configurazione delle donazioni online](../donations/online-giving-setup.md) — configurare il gateway di pagamento usato al checkout
- [Iscriversi agli eventi](../../b1-church/events/registering.md) — cosa vedono i membri quando si iscrivono
- [Le mie iscrizioni](../../b1-church/events/my-registrations.md) — come i membri pagano i saldi, rispondono alle domande e modificano o annullano le iscrizioni

---
title: "Gestire le iscrizioni"
description: "Usa le pagine Iscrizioni in B1 Admin per trovare gli eventi con iscrizioni aperte, leggere l'elenco dei partecipanti, filtrarlo, aggiungere partecipanti, vedere le risposte, esportare un CSV, condividere il link dell'evento e annullare, ripristinare, promuovere o eliminare le iscrizioni."
---

# Gestire le iscrizioni

<div class="article-intro">

Una volta attive le iscrizioni per un evento, le pagine **Iscrizioni** di B1 Admin sono il punto in cui segui le adesioni che arrivano e gestisci l'elenco dei partecipanti. La pagina di elenco mostra ogni evento che accetta iscrizioni con il livello di riempimento; la pagina di un evento mostra ogni iscrizione con le persone coinvolte, i tipi di partecipante, i pagamenti e lo stato, oltre alle azioni che ti servono il giorno dell'evento e nelle settimane precedenti.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Attiva le iscrizioni per almeno un evento -- vedi [Attivare le iscrizioni agli eventi](./creating-calendars.md#enabling-event-registration)
- Ti serve il permesso **Visualizza iscrizioni** per aprire le pagine Iscrizioni e vedere l'elenco. Per modificare qualsiasi cosa al suo interno (aggiungere partecipanti, annullare, ripristinare, promuovere, eliminare, registrare pagamenti, inviare promemoria del saldo o modificare tipi di partecipante, selezioni e codici sconto) ti serve anche **Modifica iscrizioni**. **Modifica contenuti** apre anch'essa le pagine ed è ciò che ti permette di cambiare le impostazioni di iscrizione di un evento, ma da sola non mostra l'elenco. Tutti e tre si trovano nella sezione **Contenuti** di [Ruoli e permessi](../settings/roles-permissions.md). Un leader del gruppo dell'evento può leggere l'elenco senza **Visualizza iscrizioni**.

</div>

## L'elenco delle iscrizioni {#the-registrations-list}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Calendari** e fai clic su **Iscrizioni** (oppure vai su **/registrations**).
2. La pagina **Iscrizioni agli eventi** elenca ogni evento con le iscrizioni attive in una tabella con le colonne **Evento**, **Data**, **Iscrizioni** e **Tag**. La colonna **Iscrizioni** mostra quante persone sono iscritte, oppure una barra `persone / capienza` quando l'evento ha una **Capienza**; la barra diventa rossa quando è al limite o lo supera.
3. Fai clic su **In arrivo** (predefinito, il più vicino per primo) o **Passati** (il più recente per primo) per cambiare elenco. Un evento passa in **Passati** quando è terminato; un evento ricorrente resta in arrivo finché ha un'altra data davanti. La riga sopra la tabella indica quanti eventi sono mostrati.
4. Scrivi in **Cerca eventi** per filtrare per titolo o tag, e fai clic su **Cancella** per azzerare il filtro.
5. Fai clic sul nome di un evento per aprire la sua pagina di iscrizione.

Il pulsante **Attiva iscrizioni** in alto (e il link **Calendari** accanto) ti porta ai tuoi calendari, perché le iscrizioni si attivano dall'evento stesso: fai clic sull'evento in un calendario e scegli **Gestisci iscrizioni**. Se nessun evento ha ancora le iscrizioni, la pagina dice "Nessun evento ha ancora le iscrizioni attivate." con la stessa scorciatoia.

## La pagina di iscrizione di un evento {#the-events-registration-page}

La pagina dell'evento (**/registrations/** seguito dall'ID dell'evento) ha due aree.

La **colonna sinistra** mostra il titolo e la data dell'evento e questi controlli:

- **Modifica impostazioni** -- Apre la scheda **Impostazioni iscrizione** al posto dell'elenco. Qui attivi o disattivi le iscrizioni e imposti capienza, date, domande e prezzi; vedi [Attivare le iscrizioni agli eventi](./creating-calendars.md#enabling-event-registration) e [Iscrizioni a pagamento](./paid-registrations.md). Fai clic su **Iscrizioni** (o sul link di ritorno) per tornare all'elenco.
- **Iscrizioni agli eventi** -- Torna alla pagina di elenco.
- Un conteggio **persone iscritte**: il titolare dell'iscrizione più tutti quelli presenti in ogni iscrizione in sospeso o confermata, quindi una famiglia di quattro persone conta come quattro. Con una **Capienza** mostra `persone / capienza` con una barra di avanzamento che diventa rossa quando è piena. Se qualcuno è in lista d'attesa, una riga mostra il numero, ad esempio *3 in lista d'attesa*.
- I **Tag** dell'evento, quando ne ha.
- La sezione **Promemoria** dell'evento, dove puoi impostare e inviare i [promemoria per gli eventi](./event-reminders.md) senza aprire l'editor dell'evento.

L'**area principale** è la scheda **Iscrizioni**. Il titolo conta le **iscrizioni**, ad esempio *Iscrizioni (18)*. Un'iscrizione può riguardare più persone, quindi per confrontare con la capienza usa invece il conteggio delle **persone iscritte**. Contano solo le iscrizioni in sospeso e confermate; quando ci sono iscrizioni in lista d'attesa, il titolo aggiunge *· 3 in lista d'attesa*.

## Leggere l'elenco {#reading-the-roster}

Ogni riga è un'iscrizione:

| Colonna | Significato |
|--------|---------|
| **Nome** | Tutte le persone dell'iscrizione, separate da virgole. Un'iscrizione le cui persone non possono essere caricate mostra **Sconosciuto**. |
| **Membri** | Quante persone sono presenti nell'iscrizione. |
| **Tipo** | I [tipi di partecipante](./paid-registrations.md#attendee-types) delle persone presenti, se l'evento li usa. |
| **Pagato / Totale** | Per gli eventi a pagamento, quanto è stato pagato rispetto al totale, con il saldo dovuto in un badge di avviso quando resta denaro da pagare. |
| **Stato** | **Confermata**, **In sospeso** (occupa un posto ma deve ancora del denaro), **In lista d'attesa** o **Annullata**. Un'iscrizione in lista d'attesa mostra anche la sua posizione in fila, ad esempio *#2*. |
| **Data** | Il giorno in cui è stata fatta l'iscrizione. |

Se vedi "Non hai il permesso per vedere chi si è iscritto.", chiedi a un amministratore il permesso di visualizzare le iscrizioni; vedi [Ruoli e permessi](../settings/roles-permissions.md).

Quando l'evento ha tipi di partecipante, delle etichette sopra la tabella mostrano quanti partecipanti attivi ha ciascun tipo, ad esempio *Adulto: 14* e *Bambino: 9*.

### Filtrare {#filtering}

Digita in **Cerca nomi** per trovare una persona nell'elenco. Le etichette di filtro sopra la tabella restringono l'elenco. Fai clic su un'etichetta per attivarla e di nuovo per disattivarla; puoi combinarle.

- **Confermata**, **In sospeso**, **In lista d'attesa** e **Annullata** -- Mostrano uno stato. Un'etichetta compare solo quando almeno un'iscrizione ha quello stato.
- Un'etichetta per ogni tipo di partecipante -- Mostrata quando l'evento ha più di un tipo. Mostra le iscrizioni con almeno un partecipante di quel tipo.
- **Saldo dovuto** -- Mostra le iscrizioni che devono ancora denaro. Compare solo quando qualcuno deve pagare.
- **Solo domande senza risposta** -- Compare quando l'evento ha **Domande di iscrizione**. Mostra le iscrizioni che non hanno ancora risposto.

Se nulla corrisponde, l'elenco dice "Nessuna iscrizione corrisponde a questi filtri."

## Azioni sull'elenco {#roster-actions}

I pulsanti in alto della scheda **Iscrizioni**:

- **Invia promemoria del saldo** -- Compare quando qualcuno deve denaro. Invia un'email a ogni iscritto in sospeso o confermato con un saldo. Vedi [Inviare promemoria del saldo](./paid-registrations.md#sending-balance-reminders).
- **Aggiungi partecipante** -- Registra qualcuno che si è iscritto di persona o per telefono. Su un evento con tipi di partecipante, scegli prima il **Tipo** (la pagina dice "Seleziona un tipo di partecipante per continuare." finché non lo fai), poi cerca la persona e fai clic su di essa. La sua iscrizione viene salvata subito: per gli eventi gratuiti come **Confermata**, per gli eventi a pagamento come **In sospeso** con l'importo intero come saldo dovuto (non viene addebitato nulla). Se l'evento è al completo, la persona finisce **In lista d'attesa** quando l'evento ha una lista d'attesa (e riceve un'email in proposito); altrimenti compare "Questo evento ha raggiunto la capienza. Non c'è posto per tutti in questa iscrizione." Una persona già presente in un'altra iscrizione attiva all'evento non può essere aggiunta di nuovo.
- **Condividi** -- Apre il link pubblico dell'evento e il codice QR, così chi è fuori dal tuo database può iscriversi. Vedi [Condividere il link di un evento](./creating-calendars.md#sharing-an-event-link).
- **Esporta CSV** -- Scarica un file chiamato `registrations-` seguito dal titolo dell'evento. Ogni riga ha **Nome**, **Membri**, **Tipi di partecipante**, **Selezioni** (con le quantità), **Pagato**, **Totale**, **Saldo**, **Stato**, **Data** e una colonna per ogni domanda di iscrizione. Vengono esportate solo le iscrizioni attualmente mostrate, quindi imposta prima i filtri. Gli ospiti iscritti senza una scheda persona compaiono come **Ospite**.

Le icone alla fine di ogni riga (passa il mouse per vedere il nome):

- **Dettagli iscrizione** -- Apre una finestra con le persone dell'iscrizione e i loro tipi, le selezioni con quantità e prezzi, **Pagato** e **Saldo**, una tabella **Pagamenti** e le risposte del titolare quando l'evento ha domande. Da qui puoi **Modifica** l'iscrizione, **Registra pagamento**, **Registra rimborso** oppure **Rimborsa** un pagamento online -- vedi [Modificare un'iscrizione](./paid-registrations.md#editing-a-registration) e [Registrare pagamenti e rimborsi](./paid-registrations.md#recording-payments-and-refunds).
- **Visualizza risposte** -- Compare quando l'evento ha **Domande di iscrizione** e questa iscrizione le ha compilate. Apre il modulo inviato.
- **Promuovi** -- Compare sulle righe in lista d'attesa. Conferma "Promuovere questo iscritto in lista d'attesa a confermato?" per dargli un posto. La persona riceve un'email che informa che si è liberato un posto; se deve dei soldi resta **In sospeso** finché non paga. Se non c'è posto per tutti nell'iscrizione compare "Nessun posto disponibile da promuovere" -- aumenta prima la **Capienza**.
- **Annulla iscrizione** -- Chiede "Annullare questa iscrizione?" e la segna come **Annullata**. Il titolare riceve un'email di annullamento, i posti si liberano e, se l'evento ha una lista d'attesa, le iscrizioni successive che rientrano nei posti liberi vengono promosse automaticamente. I pagamenti restano registrati.
- **Ripristina** -- Compare al posto di Annulla su una riga annullata. L'iscrizione diventa **In sospeso** se deve ancora denaro, oppure **Confermata** se non ne deve. B1 rifiuta, con un messaggio, quando l'evento non ha più posto per tutti, un tipo di partecipante è esaurito, il suo codice sconto non ha più utilizzi, oppure la persona si è iscritta di nuovo in un'altra iscrizione nel frattempo.
- **Elimina** -- Chiede "Eliminare definitivamente questa iscrizione?" e la rimuove per sempre. Un'iscrizione con dei pagamenti non può essere eliminata: B1 mostra "Questa iscrizione ha dei pagamenti, quindi non può essere eliminata. Annullala invece per conservare i registri dei pagamenti." Eliminarla libera anche un posto per la lista d'attesa.

:::tip
Il giorno dell'evento, filtra per **Confermata** e **In sospeso** e usa **Esporta CSV** per ottenere un foglio di registrazione, oppure tieni aperta questa pagina e usa **Aggiungi partecipante** per chi si presenta senza iscrizione.
:::

## Articoli correlati {#related-articles}

- [Attivare le iscrizioni agli eventi](./creating-calendars.md#enabling-event-registration) -- attiva le iscrizioni e imposta capienza, date, domande e messaggio di conferma
- [Iscrizioni a pagamento](./paid-registrations.md) -- tipi di partecipante, selezioni, codici sconto, pagamenti, rimborsi e promemoria del saldo
- [Promemoria per gli eventi](./event-reminders.md) -- ricorda agli iscritti prima dell'evento
- [Iscriversi agli eventi](../../b1-church/events/registering.md) -- cosa vedono i membri quando si iscrivono
- [Le mie iscrizioni](../../b1-church/events/my-registrations.md) -- come i membri pagano i saldi e annullano

---
title: "Flussi di lavoro"
description: "Crea bacheche in stile Kanban in B1 Admin per guidare le persone attraverso i passaggi di follow-up con email, SMS e attivatori automatici che aggiungono persone in automatico."
---

# Flussi di lavoro

<div class="article-intro">

I flussi di lavoro fanno avanzare le persone attraverso una serie di passaggi su una bacheca visiva. Ogni persona diventa una scheda che si sposta da un passaggio al successivo -- dal follow-up di un primo ospite, a un processo di adesione, al ringraziamento per un primo donatore, e a qualsiasi altra situazione in cui devi seguire molte persone attraverso le stesse fasi. Un passaggio può chiedere a un volontario di fare qualcosa (fare una telefonata, avere una conversazione) **e** eseguire azioni automatiche per conto proprio -- inviare un'email o un SMS, attendere alcuni giorni, aggiungere la persona a un gruppo -- così i flussi di lavoro gestiscono sia il follow-up umano sia le attività ripetitive che lo circondano. I flussi di lavoro estendono le [Attività](./tasks.md) in una bacheca Kanban con trascinamento, così nessuno e nessuna cosa va perduta.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Assicurati che le persone che vuoi seguire esistano in B1 Admin
- Familiarizza con il funzionamento delle [Attività](./tasks.md), perché ogni scheda su una bacheca è un'attività
- Per usare l'azione **Invia email**, crea prima i modelli di email che vuoi inviare (gestiti in **Impostazioni → Modelli email**)
- Per usare l'azione **Invia SMS**, collega prima un [fornitore di SMS](../settings/church-settings.md#texting)
- Ti serve il permesso Attività appropriato. Visualizzare, modificare le schede e gestire i flussi di lavoro sono livelli di permesso separati (vedi [Ruoli e permessi](../settings/roles-permissions.md))

</div>

## Visualizzare i flussi di lavoro

Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin), espandi **Servizio** e fai clic su **Flussi di lavoro**. I tuoi flussi di lavoro sono elencati in una tabella che mostra la **Categoria** e lo **Stato** di ciascuno (**Attivo** o **Inattivo**). Se usi le categorie, le schede sopra l'elenco ti permettono di filtrarlo per categoria. Fai clic su un flusso di lavoro per aprire la sua bacheca.

## Creare un flusso di lavoro

1. Nella pagina Flussi di lavoro, fai clic su **Aggiungi flusso di lavoro**.
2. Scegli come iniziare:
   - **Flusso di lavoro vuoto** -- parti da zero e costruisci i tuoi passaggi.
   - **Da un modello** -- parti da un insieme di passaggi già pronti che puoi modificare. I modelli integrati includono:
     - **Follow-up nuovo visitatore** -- Invia email di benvenuto → Telefonata personale → Invito al passo successivo → Collegato
     - **Corso di adesione** -- Esprimi interesse → Iscriviti al corso → Partecipa al corso → Completa l'adesione
     - **Ringraziamento per il primo dono** -- Invia biglietto di ringraziamento → Condividi l'impatto della donazione → Accompagnato
     - **Conferma incarico di servizio** -- Richiedi e attendi risposta → Chiama il volontario per la richiesta senza risposta (vedi [Conferme degli incarichi di servizio](#serving-assignment-confirmations))

   Costruire i passaggi di un modello può richiedere un momento. Mentre lavora, il pulsante **Aggiungi flusso di lavoro** riporta **Creazione in corso...** e non può essere cliccato di nuovo, così non creerai un duplicato. Se qualcosa va storto, la pagina mostra *"Impossibile creare il flusso di lavoro. Riprova."*
3. Assegna al flusso di lavoro un **Nome**.
4. Facoltativamente, assegna una **Categoria** per raggruppare flussi di lavoro correlati. Scegli **+ Aggiungi categoria** in fondo al menu a tendina per crearne una al volo (digita il **Nuovo nome categoria** e fai clic sul segno di spunta), oppure fai clic sulla matita accanto a una categoria esistente nel menu per rinominarla. I flussi di lavoro senza categoria sono elencati come **Senza categoria**.
   Per un flusso di lavoro vuoto, scegli anche la sua **Finalità del flusso di lavoro**: **Follow-up persone** (il tipo più comune) oppure **Conferma incarico di servizio**. La finalità non può essere modificata dopo la creazione del flusso di lavoro.
5. Lascia il flusso di lavoro **Attivo** così le persone possono essere aggiunte, oppure impostalo su **Inattivo** per nasconderlo dagli elenchi di aggiunta al flusso di lavoro.
6. Fai clic su **Salva**.

:::tip
Usa il pulsante **Duplica** nell'elenco dei flussi di lavoro per copiare un flusso di lavoro esistente -- inclusi i suoi passaggi, le azioni automatiche e l'instradamento -- come punto di partenza per uno nuovo.
:::

## Costruire la bacheca con i passaggi {#building-the-board-with-steps}

Ogni bacheca di flusso di lavoro è composta da **passaggi**, mostrati come colonne da sinistra a destra. Apri un flusso di lavoro e usa **Aggiungi passaggio** per creare ogni fase del tuo processo.

Quando aggiungi o modifichi un passaggio, puoi configurare:

- **Nome passaggio** -- l'intestazione della colonna (per esempio "Chiamata di benvenuto" o "In attesa di iscrizione").
- **Istruzioni** -- indicazioni facoltative per chi lavora la scheda, come uno script telefonico o una checklist. Compaiono in cima a ogni scheda di questo passaggio (vedi [Lavorare sulla bacheca](#working-the-board)). Lascia vuoto se non servono. Duplicare un flusso di lavoro copia le istruzioni di ogni passaggio.
- **Scade tra (giorni)** -- imposta automaticamente una data di scadenza quando una scheda entra in questo passaggio. Le schede oltre la data di scadenza sono segnalate come **In ritardo**.
- **Assegnatario predefinito** -- la persona o il gruppo a cui vengono assegnate automaticamente le nuove schede di questo passaggio. Quando l'assegnatario predefinito è una persona, riceve una notifica e un'[email](#assignment-emails) che una scheda le è stata assegnata.
- **Azioni automatiche** -- operazioni che il sistema esegue da solo quando una scheda arriva (vedi sotto).
- **Instradamento** -- dove va la scheda quando lascia il passaggio (vedi [Instradamento](#routing-cards-with-outcomes-and-conditions)).

Trascina le colonne dei passaggi nell'ordine che corrisponde al tuo processo. L'ordine definisce anche il percorso predefinito che una scheda segue quando non si applica nessun altro instradamento.

:::info
Salva prima il nuovo passaggio. Le azioni automatiche e l'instradamento sono collegati al passaggio, quindi l'editor sblocca quelle sezioni solo quando il passaggio esiste.
:::

## Azioni automatiche

Ogni passaggio può contenere un elenco di **azioni automatiche** che vengono eseguite da sole nel momento in cui una scheda **entra** nel passaggio -- prima che qualcuno la tocchi. È così che un passaggio sollecita un volontario *e* si occupa del lavoro di routine che circonda il follow-up.

Nell'editor del passaggio, apri **Azioni automatiche**, fai clic su **Aggiungi azione**, scegli un tipo e compila le sue impostazioni. Aggiungine quante ne servono; vengono eseguite **dall'alto verso il basso, in ordine**. Fai clic su **Salva** nel passaggio per salvare il passaggio e tutte le sue azioni insieme. Rimuovere un'azione con la sua icona del cestino ha effetto immediato.

| Azione | Cosa fa |
|---|---|
| **Attendi** | Mette in pausa la scheda per un numero di giorni prima di proseguire (vedi sotto). |
| **Invia email** | Invia alla persona un modello di email a tua scelta. Puoi sostituire l'oggetto. |
| **Invia SMS** | Invia alla persona un messaggio che scrivi, tramite il [fornitore di SMS](../settings/church-settings.md#texting) della tua chiesa. |
| **Aggiungi a gruppo** | Aggiunge la persona a un [gruppo](../groups/index.md) che scegli. |
| **Rimuovi da gruppo** | Rimuove la persona da un gruppo che scegli. |
| **Registra presenza** | Segna la persona come presente al culto di un gruppo in corso (vedi sotto). |
| **Aggiungi a flusso di lavoro** | Avvia la persona su un altro flusso di lavoro -- utile per passare la gestione tra processi. |
| **Aggiungi nota** | Registra una nota nella cronologia della scheda. |
| **Imposta campo** | Aggiorna un campo nel record della persona: un campo predefinito o uno dei [campi personalizzati](../settings/custom-fields.md) della chiesa (vedi [Impostare un campo](#setting-a-field)). |
| **Chiama webhook** | Invia i dettagli della scheda a un indirizzo web (URL) che fornisci, per collegarsi ad altri sistemi (vedi [Chiamare un webhook](#calling-a-webhook)). |
| **Crea attività** | Crea un'[attività](./tasks.md) con il **Titolo attività** e la descrizione facoltativa che inserisci, assegnata alla persona che scegli. Compila **Attività scade tra (giorni)** per dare all'attività una data di scadenza. |
| **Notifica persona** | Invia a un membro dello staff o a un volontario che scegli un'email e una notifica B1 sulla scheda (vedi sotto). |

Alcune azioni richiedono anche l'autorizzazione per fare la stessa cosa a mano. L'elenco dei tipi di azione esclude quelle che non puoi aggiungere:

| Azione | Richiede anche |
|---|---|
| **Invia email**, **Aggiungi al gruppo**, **Rimuovi dal gruppo** | **Edit Group Members** |
| **Invia SMS** | **Send Text Messages** |
| **Registra presenza** | **Edit Attendance** o **Checkin** |
| **Chiama webhook** | **Edit Church Settings** |
| **Imposta campo** | Il permesso di modifica del campo stesso, se ne ha uno |

Puoi comunque salvare un passaggio che ha già una di queste azioni, purché non cambi quell'azione. Per duplicare un flusso di lavoro, ti serve l'autorizzazione per ogni azione al suo interno.

La tabella delle azioni segue l'ordine dell'elenco dei tipi di azione. Una nuova azione parte come **Attendi** finché non scegli un altro tipo. I flussi di lavoro [Conferma incarico di servizio](#serving-assignment-confirmations) offrono un elenco leggermente diverso, con **Invia richiesta di servizio** al posto di **Invia email**, **Invia SMS** e **Aggiungi a flusso di lavoro**.

Dopo che tutte le azioni di un passaggio sono terminate, la scheda **resta su quel passaggio** così una persona può occuparsene -- a meno che il passaggio non abbia un instradamento automatico che la sposta oltre (vedi [Passaggi completamente automatizzati](#fully-automated-steps)).

:::info
Le azioni automatiche vengono eseguite solo quando una scheda arriva attraverso il flusso normale -- quando viene aggiunta per la prima volta, quando un esito o un instradamento automatico la porta dentro, oppure dopo che un'Attesa è terminata. **Non** vengono rieseguite quando un membro dello staff trascina manualmente una scheda sul passaggio o la rimanda indietro, così una persona non riceve la stessa email due volte.
:::

### Invio di email {#sending-email}

Scegli **Invia email**, seleziona uno dei tuoi modelli di email e, facoltativamente, scrivi un oggetto personalizzato. Quando una scheda entra nel passaggio, la persona riceve quell'email in automatico. (Se la persona non ha un indirizzo email registrato, il passaggio salta semplicemente questa azione, a meno che tu non attivi l'[alternativa al capofamiglia](#head-of-household-fallback).) I [campi unione](../settings/email-templates.md#merge-fields) nel modello, come `{{firstName}}` o `{{donorNumber}}`, vengono compilati con i dati della persona. Se un attivatore **Donazione · Creata** ha avviato il flusso di lavoro, i campi della donazione `{{amount}}`, `{{giftDate}}`, `{{fund}}` e `{{receipt}}` vengono compilati da quella donazione, anche nei passaggi che vengono eseguiti dopo un'Attesa. Vedi [Campi unione della donazione](../settings/email-templates.md#gift-merge-fields).

Quando l'email viene inviata, la cronologia della scheda registra **Email inviata**. Se non può essere inviata -- per esempio perché l'email della chiesa non è ancora approvata o è stato raggiunto il limite giornaliero -- non viene aggiunta nessuna voce "Email inviata".

:::info
Le email dei flussi di lavoro vengono inviate solo dopo che la tua chiesa è stata approvata per inviare email di gruppo, e contano nel limite giornaliero di email della chiesa. Vedi [Attivare le email di gruppo per la tua chiesa](../groups/group-members.md#turning-on-group-email-for-your-church). L'azione **Invia email** ti avvisa nell'editor del passaggio quando queste email non verranno inviate: *"L'email della tua chiesa non è ancora stata approvata..."* se l'approvazione è in attesa, oppure *"L'email della tua chiesa è sospesa..."* se di recente sono stati rimbalzati messaggi o sono stati segnalati come spam.
:::

### Registrare la presenza

Scegli **Registra presenza** e fai clic su **Scegli gruppo** per selezionare il gruppo di cui registrare la presenza. Quando l'azione viene eseguita, la persona viene segnata come presente per il culto di quel gruppo che è in corso -- esattamente come se avesse fatto il check-in. È utile con un attivatore che aggiunge le persone al flusso di lavoro man mano che arrivano, così vengono conteggiate senza un check-in separato.

- La presenza viene misurata nel momento in cui la scheda è stata **creata**, quindi un'**Attesa** precedente nel flusso di lavoro non la sposta oltre il culto.
- Contano solo gli orari di culto con giorno e ora di inizio. Se nessuno degli orari del gruppo è in corso in quel momento, non viene registrato nulla e la cronologia della scheda riporta **Nessun culto in corso — presenza non registrata**.
- Quando la presenza viene registrata, la cronologia della scheda mostra **Presenza registrata** seguito dal nome del gruppo. Eseguire di nuovo l'azione per lo stesso culto non conta due volte la persona.

### Notificare una persona

Scegli **Notifica persona**, fai clic su **Scegli persona** e, facoltativamente, scrivi un **Messaggio**. Quando una scheda entra nel passaggio, quella persona riceve un'email e una notifica B1 con il nome della persona sulla scheda, i nomi del flusso di lavoro e del passaggio, il tuo messaggio e un link per aprire la scheda. Usala per avvisare un membro dello staff o un responsabile di ministero -- per esempio, *"Avvisa il pastore quando qualcuno raggiunge il passaggio Colloquio per l'adesione."* La cronologia della scheda registra **Notificato** seguito dal nome della persona.

### Inviare un SMS {#sending-a-text}

Scegli **Invia SMS** e scrivi il **Messaggio di testo** (fino a 1.600 caratteri). Se la tua chiesa ha salvato dei [modelli di SMS](../settings/email-templates.md), sopra la casella compare un elenco **Parti da un modello**. Scegliendone uno, il testo del modello viene copiato nel messaggio, e puoi comunque modificarlo. Il passaggio mantiene una sua copia, quindi le modifiche successive al modello non cambiano il passaggio. Quando una scheda entra nel passaggio, la persona riceve quel messaggio sul cellulare. Per personalizzare il messaggio, fai clic su un'etichetta sotto la casella del messaggio -- **Nome**, **Cognome**, **Nome visualizzato**, **Nome della chiesa** o **Numero donatore** -- per inserire `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` o `{{donorNumber}}` alla posizione del cursore. Ognuna viene compilata con i dati della persona quando il messaggio viene inviato. **Numero donatore** è il numero presente nel record della persona, e resta vuoto se non ne ha uno. Le etichette **Importo**, **Data donazione**, **Fondo** e **Ricevuta** inseriscono i campi della donazione, che vengono compilati solo quando un attivatore **Donazione · Creata** ha avviato il flusso di lavoro. Per esempio, `Grazie {{firstName}} per la tua donazione di {{amount}} a {{fund}}!`

- Se la persona non ha un cellulare registrato, non viene inviato alcun SMS e la cronologia della scheda registra **SMS saltato: nessun cellulare**.
- Se la persona ha revocato il consenso, non viene inviato alcun SMS e la cronologia della scheda registra **SMS saltato: consenso revocato**.
- Quando l'SMS viene inviato, la cronologia della scheda registra **SMS inviato**. Se l'invio non riesce -- per esempio perché non è collegato alcun fornitore di SMS o la chiesa ha esaurito i crediti SMS -- il problema viene registrato nella cronologia della scheda e le restanti azioni del passaggio vengono comunque eseguite.

:::warning
Gli SMS vengono inviati tramite il [fornitore di SMS](../settings/church-settings.md#texting) della tua chiesa. Se non è collegato nessun fornitore, l'editor dell'azione mostra l'avviso *"Nessun fornitore di SMS configurato"* e gli SMS non verranno inviati. Con WhatsApp, il testo è limitato a circa 900 caratteri e viene inviato con un modello approvato da Meta. Vedi [Invio di messaggi WhatsApp](../settings/whatsapp.md#sending-messages).
:::

### Inviare al capofamiglia {#head-of-household-fallback}

I figli e gli altri familiari spesso non hanno un indirizzo email o un cellulare propri, quindi un messaggio di auguri per il compleanno o l'anniversario non li raggiungerebbe mai. **Invia email** e **Invia SMS** hanno ciascuno una casella di controllo, **Se la persona non ha email o cellulare, invia al capofamiglia**. È disattivata per impostazione predefinita.

Quando è attiva e la persona sulla scheda **non** ha né un indirizzo email **né** un cellulare, l'email o l'SMS va invece alla persona contrassegnata come **Capofamiglia** nel suo nucleo familiare. I campi unione come `{{firstName}}` usano comunque il nome del familiare, così il saluto suona come rivolto a lui.

- La cronologia della scheda registra **Email inviata al capofamiglia** oppure **SMS inviato al capofamiglia**, seguito dal nome del capofamiglia.
- Se la persona ha un'email ma non un cellulare (o viceversa), non cambia nulla: riceve ciò che può ricevere, e l'altra azione viene saltata come al solito.
- Se il nucleo familiare non ha un capofamiglia, oppure il capofamiglia non ha un'email (per l'email) o un cellulare (per l'SMS), la cronologia della scheda registra **Email saltata: nessuna email** oppure **SMS saltato: nessun cellulare**. Un capofamiglia che ha revocato il consenso agli SMS viene saltato con **SMS saltato: consenso revocato**.
- La scheda del capofamiglia stesso non ricade mai su nessun altro.

L'impostazione vale per ogni singola azione, quindi puoi attivarla per un messaggio di auguri di compleanno e lasciarla disattivata per i messaggi destinati solo alla persona, come un ringraziamento per una donazione.

### Impostare un campo {#setting-a-field}

Scegli **Imposta campo**, seleziona il **Campo** e inserisci il **Valore** da salvare sulla persona della scheda.

- I **campi predefiniti** sono elencati per primi, con i loro nomi memorizzati: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` e `zip`. Qualsiasi cosa tu scriva nel **Valore** viene salvata così com'è, quindi usa l'ortografia che B1 utilizza (per esempio *Member* o *Regular Attendee*).
- I **campi personalizzati** vengono dopo quelli predefiniti e sono elencati per nome. Quando la tua chiesa ha dei campi personalizzati, l'elenco è diviso sotto le intestazioni **Campi persona** e **Campi personalizzati**. Il campo **Valore** corrisponde al tipo del campo: un elenco delle opzioni per Scelta multipla, **Sì** o **No** per Sì/No, un selettore di data per Data, una casella numerica per Numero intero e Decimale, e una casella di testo per Testo.

Passare a un campo personalizzato o da un campo personalizzato cancella il valore, perché il valore di un campo personalizzato è valido solo per il proprio tipo. Quando l'azione viene eseguita, la cronologia della scheda registra **Impostato** seguito dal campo: il nome di un campo personalizzato, oppure il nome memorizzato di un campo predefinito.

Se un campo personalizzato viene eliminato mentre un'azione lo usa ancora, l'editor del passaggio mostra *Questo campo personalizzato non esiste più, quindi non verrà impostato nulla. Scegli un altro campo.* Finché non scegli un altro campo, l'azione fallisce ogni volta che viene eseguita. Il problema viene registrato nella cronologia della scheda e le restanti azioni del passaggio vengono comunque eseguite.

### Chiamare un webhook {#calling-a-webhook}

Scegli **Chiama webhook** e incolla l'indirizzo dell'altro sistema in **URL del webhook (https)**. Quando una scheda entra nel passaggio, B1 invia una sola richiesta HTTP `POST` a quell'indirizzo con un'intestazione `Content-Type: application/json` e questo corpo JSON:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` e `stepId` identificano la scheda e il passaggio in cui si trova. `personId` e `personName` sono l'id e il nome della persona a cui si riferisce la scheda. (Sulla rara scheda che riguarda qualcos'altro, come il gruppo di un attivatore **Gruppo · Creato**, contengono l'id e il nome di quel record.) Questi cinque campi sono tutto ciò che B1 invia.

:::warning
Questa richiesta **non è firmata**. Non contiene un'intestazione di firma né un segreto condiviso, quindi il sistema ricevente non può verificare che la chiamata provenga da B1. Se ti serve una consegna firmata che viene riprovata in caso di errore, crea un webhook in **Impostazioni → Sviluppatore → Webhook** invece. Vedi [Impostazioni sviluppatore](../integrations/developer-settings.md#webhooks). Quei webhook si attivano quando i record cambiano in B1 (una persona viene aggiunta, un modulo viene inviato, e così via), non quando una scheda entra in un passaggio.
:::

- L'indirizzo deve iniziare con `https` ed essere raggiungibile da internet pubblico. B1 non chiamerà `localhost`, nomi host che terminano con `.local` o `.internal`, né alcun indirizzo che si risolva in un IP privato, di loopback, link-local o di metadati cloud. Un indirizzo che non supera questo controllo viene saltato: non viene inviato nulla e non viene aggiunto nulla alla cronologia della scheda.
- B1 invia la richiesta una sola volta e attende fino a 10 secondi che si completi. Non segue i reindirizzamenti e non riprova.
- Quando la richiesta si completa, la cronologia della scheda registra **Webhook inviato**, qualunque sia il codice di stato con cui l'altro sistema ha risposto. Se la richiesta non può essere completata (per esempio se la connessione fallisce o va in timeout), il problema viene registrato nella cronologia della scheda e le restanti azioni del passaggio vengono comunque eseguite.

### Attendere alcuni giorni (sequenze di invio programmate)

L'azione **Attendi** trattiene una scheda per il numero di giorni che imposti. Mentre attende, la scheda appare come **Posticipata**. B1 controlla le attese concluse ogni 30 minuti, quindi una scheda riprende entro circa mezz'ora dalla fine dell'attesa. Quando l'attesa è terminata:

1. Eventuali **azioni rimanenti sullo stesso passaggio** vengono eseguite -- così puoi costruire una sequenza come **Invia email → Attendi 3 giorni → Invia un'email di promemoria**.
2. Poi, se il passaggio ha un instradamento automatico, la scheda prosegue; altrimenti resta sul passaggio in attesa che una persona la prenda in carico.

:::tip
Un'**Attesa** all'inizio di un passaggio è un modo semplice per "trattenere" una scheda prima che arrivi a un volontario -- per esempio, *Attendi 7 giorni, poi un coach ti contatta*.
:::

## Aggiungere persone come schede

Ci sono diversi modi per inserire persone in una bacheca:

- **Dalla bacheca** -- Fai clic su **Aggiungi scheda** in fondo a una colonna di passaggio e scegli una persona. La ricerca persone inizia mentre digiti. Se nessuno corrisponde e puoi modificare le persone, la ricerca mostra **Nessun record trovato** con un link **Aggiungi nuova persona**, così puoi creare la persona e aggiungere la sua scheda in un solo passaggio. Puoi anche scegliere un gruppo, e ogni membro di quel gruppo viene aggiunto come scheda.
- **Dal record di una persona** -- Usa **Aggiungi a flusso di lavoro** nella pagina di una persona per inserirla in un flusso di lavoro.
- **Dalla ricerca Persone** -- Seleziona più persone e usa l'azione multipla **Aggiungi a flusso di lavoro** per aggiungerle tutte insieme.
- **Automaticamente con un attivatore** -- Aggiungi persone quando succede qualcosa, come un invio di modulo o un primo dono (vedi [Attivatori](#triggers) più sotto).

Aggiungere qualcuno a mano, o con un'azione del passaggio **Aggiungi a flusso di lavoro**, non gli crea mai una seconda scheda aperta sullo stesso flusso di lavoro. Se ha già una scheda aperta, viene saltata (in un'aggiunta multipla, solo le persone senza scheda ricevono una nuova scheda). Una volta chiusa la scheda, puoi aggiungerla di nuovo. Gli attivatori seguono invece la propria impostazione **Solo una volta per persona**.

## Lavorare sulla bacheca {#working-the-board}

Apri un flusso di lavoro per vedere la sua bacheca. Ogni scheda mostra il nome della persona, a chi è assegnata e un'etichetta di scadenza o stato (**In ritardo** o **Posticipata**). Una colonna di passaggio mostra anche piccoli badge per le azioni automatiche che esegue e annotazioni per il suo instradamento, offrendo una mappa immediata di come scorrono le schede. All'interno di ogni colonna, la scheda entrata nel passaggio più di recente si trova in cima.

Quando la bacheca contiene schede, due menu sopra di essa cambiano ciò che vedi:

- Il menu di ordinamento -- **Più recenti prima** (predefinito), **Più vecchie prima**, **Nome** o **Cognome**. L'ordinamento si applica all'interno di ogni colonna.
- Il filtro per assegnatario -- **Tutte le schede** (predefinito), **Le mie schede** (schede assegnate a te), **Non assegnate**, oppure una persona o un gruppo che ha schede su questa bacheca. Cambiare questo filtro deseleziona le schede che avevi selezionato.

- **Sposta una scheda** -- Trascina una scheda da una colonna alla successiva man mano che la persona avanza.
- **Apri una scheda** -- Fai doppio clic su una scheda (o fai clic su di essa) per aprire il suo pannello dei dettagli, dove puoi cambiare il passaggio, riassegnarla, aggiungere note e rivedere ciò che è già accaduto.

Se il passaggio della scheda ha delle [istruzioni](#building-the-board-with-steps), compaiono in un riquadro ombreggiato in cima al pannello, così chi ha la scheda vede cosa fare in questo passaggio. Una scheda aggiunta da un [attivatore](#triggers) mostra anche **Aggiunta dall'attivatore:** seguito dal nome dell'attivatore.

Dal pannello della scheda puoi:

- **Assegnare** la scheda a un'altra persona o gruppo. Quando il nuovo assegnatario è una persona, riceve una notifica e un'[email](#assignment-emails), a meno che tu non assegni la scheda a te stesso.
- **Posticipare** la scheda di 1 giorno, 3 giorni o 1 settimana per nascondere temporaneamente la sua scadenza, oppure scegliere **Scegli una data…** e selezionare un giorno nella finestra **Posticipa fino a** (domani o più avanti), poi fare clic su **Posticipa**. La scheda si riattiva all'inizio di quel giorno.
- **Rimanda indietro** al passaggio precedente oppure **Salta** al passaggio successivo.
- **Blocca assegnazione** -- mantiene lo stesso responsabile sulla scheda anche quando si sposta tra i passaggi. Per impostazione predefinita, spostare una scheda in un nuovo passaggio la riassegna all'assegnatario predefinito di quel passaggio; bloccare l'assegnazione mantiene la persona attuale responsabile per tutto il percorso.
- **Completare** la scheda per chiuderla, oppure scegliere un pulsante **Esito** se il passaggio ha degli esiti configurati (vedi [Instradamento](#routing-cards-with-outcomes-and-conditions)).
- **Rimuovi scheda** -- toglie una scheda dalla bacheca senza completarla, per esempio quando una persona è stata aggiunta per errore. Dopo la conferma, la scheda viene chiusa e rimossa dall'elenco di tutti. Non viene eseguito nessun esito, instradamento o azione del passaggio, e la sua cronologia viene conservata con una voce **Rimossa**. Per una scheda [conferma incarico di servizio](#serving-assignment-confirmations), rimuoverla chiude la richiesta nello stesso modo.
- **Aggiungi note** e consulta l'**Attività** della scheda -- un registro delle azioni automatiche eseguite (email inviate, attese, ecc.), ciascuna con data e ora.

Per una scheda relativa a una persona, il pannello mostra anche il cellulare e l'email di quella persona come link su cui toccare per chiamarla o inviarle un'email, più un link **Visualizza profilo** se hai il permesso di visualizzare le persone. La persona a cui la scheda è assegnata vede il telefono e l'email anche senza accesso a Persone. Se puoi modificare i membri del gruppo, fare clic sull'indirizzo email apre la finestra **Email**, dove puoi caricare un modello salvato e inviare da B1 (vedi [Inviare un'email a una persona](../people/adding-people.md#emailing-a-person)); altrimenti si apre la tua app di posta.

Le note vengono salvate con la scheda. Chiunque possa aprire la scheda -- inclusa la persona o il gruppo a cui è assegnata -- può leggere le note e aggiungerne di proprie. Chi non può aprire la scheda non vede le sue note. Quando qualcuno aggiunge una nota, vengono avvisati la persona a cui è assegnata la scheda (o tutti nel gruppo assegnato), insieme a chiunque abbia già scritto una nota sulla scheda. La persona che ha scritto la nota non riceve alcun avviso.

### Email di assegnazione {#assignment-emails}

Quando una scheda viene assegnata a una persona, B1 le invia subito un'email. L'email indica di chi riguarda la scheda, il flusso di lavoro e il passaggio, le date di creazione e di scadenza, e a chi è assegnata. Il suo pulsante **Apri scheda** apre la scheda nell'app web mobile di B1. Vedi [Le mie attività](../../b1-church/getting-started/my-tasks.md).

Chi ha disattivato le email per **Attività e follow-up** nelle proprie [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) non riceve questa email. Le schede assegnate a un gruppo non ne inviano una.

### Azioni multiple

Seleziona le caselle di più schede per agire su di esse insieme. Per selezionarle tutte in un colpo solo in un passaggio, spunta la casella **Seleziona tutto** nell'intestazione della colonna di quel passaggio; spuntala di nuovo per deselezionarle. Compare una barra degli strumenti che ti permette di **Completare**, **Posticipare** (incluso **Scegli una data…**), **Assegnare** (riassegnare) o **Spostare in…** un altro passaggio per tutte le schede selezionate insieme.

## Instradare le schede con esiti e condizioni {#routing-cards-with-outcomes-and-conditions}

L'instradamento controlla dove va una scheda quando lascia un passaggio. Apri l'editor di un passaggio per configurare due tipi di instradamento.

### Pulsanti di esito

Gli esiti sono pulsanti mostrati nel pannello della scheda quando stai completando una scheda su quel passaggio. Invece di un singolo pulsante **Completa**, puoi offrire delle scelte come "Entrato in un gruppo" o "Non interessato". Ogni esito può:

- Inviare la scheda a **un altro passaggio** di questo flusso di lavoro,
- **Passare la scheda** a un flusso di lavoro diverso, oppure
- **Chiudere** la scheda.

Questo permette a una sola decisione di indirizzare la persona su percorsi diversi.

### Instradamento automatico (condizionale) {#automatic-routing-conditional}

Gli instradamenti automatici spostano una scheda in avanti **nel momento stesso in cui entra in un passaggio** (e dopo che le sue azioni automatiche sono terminate), senza che nessuno faccia clic, se la persona corrisponde a un insieme di condizioni. Aggiungi un instradamento, scegli il passaggio di destinazione e definisci una o più **condizioni** (per esempio il campus, l'età o lo stato di membro di una persona). I campi di testo possono essere confrontati esattamente oppure con **contiene**, **inizia con** o **finisce con**. Un instradamento senza condizioni corrisponde a tutti.

Le condizioni sulle date (Data odierna, Data di nascita o Anniversario) possono confrontare la data completa oppure solo una sua parte -- il giorno della settimana, il **Giorno del mese**, il **Mese** o gli anni trascorsi. Per la Data di nascita o l'Anniversario di una persona, **Giorno del mese** offre l'opzione relativa **Oggi**, quindi una condizione come *Data di nascita · Giorno del mese = Oggi* corrisponde alle persone il cui compleanno cade nel giorno del mese odierno. **Mese** offre **Mese precedente**, **Mese corrente** e **Mese successivo**. I valori relativi come questi vengono calcolati usando il fuso orario della tua chiesa, così coincidono con il giorno del calendario della chiesa e non con quello del server.

Il gruppo di condizioni **Offerte** include **Donatore abituale perso**, che trova le persone che donavano regolarmente e poi hanno smesso. Imposta tre numeri: *Ha donato almeno* **3** *volte nelle ultime* **12** *settimane, poi nulla nelle ultime* **3** *settimane* (questi sono i valori predefiniti). Le settimane vengono contate a ritroso da oggi nel fuso orario della tua chiesa, e una donazione rimborsata non conta. È più utile in un [attivatore programmato](#schedule-triggers) -- per esempio una regola settimanale che aggiunge i donatori persi a una bacheca di follow-up di cura pastorale. La condizione guarda solo le date delle donazioni, mai gli importi, e le schede e gli avvisi non mostrano mai gli importi. Poiché rivela chi ha smesso di donare, solo le persone che possono visualizzare le donazioni vedono questa opzione e possono aggiungerla, modificarla o rimuoverla.

Se le condizioni di un instradamento non possono essere verificate per qualche motivo, quell'instradamento viene considerato non corrispondente. La scheda resta sul passaggio (oppure segue un altro instradamento che corrisponde) invece di restare bloccata.

:::info
Sulla bacheca, ogni colonna di passaggio mostra piccole annotazioni che descrivono il suo instradamento -- per esempio un'etichetta di esito oppure "se corrisponde" seguito da una freccia verso il passaggio o il flusso di lavoro di destinazione.
:::

## Passaggi completamente automatizzati {#fully-automated-steps}

Puoi far eseguire un passaggio interamente da solo, senza che nessuno lo lavori. Dai al passaggio le sue **azioni automatiche** e aggiungi un **instradamento automatico** (senza condizioni) che punti al passaggio successivo. Quando una scheda entra, le azioni vengono eseguite e poi l'instradamento la fa avanzare immediatamente -- la scheda passa dritta attraverso.

:::tip
Combinalo con **Attendi**: *Invia email di benvenuto → Attendi 3 giorni → avanza automaticamente al passaggio "Chiamata personale".* L'email e i tempi sono gestiti per te, e un volontario vede la scheda solo quando è il momento del contatto umano.
:::

## Attivatori {#triggers}

Gli attivatori aggiungono persone a un flusso di lavoro automaticamente quando succede qualcosa, così non devi mai aggiungere schede a mano. Su una bacheca di flusso di lavoro, fai clic sulla scheda **Attivatori**, poi su **Aggiungi attivatore**. Dai all'attivatore un **Nome** (appare su ogni scheda che crea come **Aggiunta dall'attivatore:**), poi scegli uno dei due tipi con l'interruttore in alto -- **Quando succede qualcosa** oppure **Su una pianificazione**. Il tipo non può essere cambiato una volta salvato l'attivatore. Aggiungere, modificare, mettere in pausa ed eliminare gli attivatori richiede il permesso di gestione dei flussi di lavoro (vedi [Chi può fare cosa](#who-can-do-what)).

### Attivatori di evento

Si attivano non appena un record cambia in B1. In **Quando succede questo**, scegli l'evento:

| Evento | La scheda riguarda | Campi su cui puoi confrontare |
|---|---|---|
| **Persona · Creata** / **Persona · Aggiornata** | la persona | **Stato di membro**, **Genere**, **Stato civile** |
| **Donazione · Creata** | il donatore | **Importo**, **Metodo**, **Donatore per la prima volta** (Sì/No), **Stato di membro del donatore**, **Fondo** |
| **Donazione ricorrente · Creata** | il donatore | **Importo**, **Fondo**, **Frequenza** (**Settimanale**, **Ogni 2 settimane**, **Mensile**, **Trimestrale**, **Annuale**) |
| **Gruppo · Membro entrato** / **Gruppo · Membro uscito** / **Gruppo · Richiesta di partecipazione** | il membro | **Gruppo**, **Nome gruppo** |
| **Gruppo · Creato** | il gruppo | **Nome gruppo**, **Categoria** |
| **Modulo · Inviato** | la persona a cui si riferisce il modulo, oppure altrimenti la persona connessa che l'ha inviato. Un invio non collegato a nessuno genera una scheda intitolata con il nome di chi ha inviato o del modulo | **Modulo**, **Stato di membro di chi ha inviato** |
| **Check-in · Registrato** | la persona che ha fatto il check-in | **Gruppo**, **Stato di membro** |
| **Evento · Iscrizione creata** / **Evento · Iscrizione annullata** | la persona iscritta | **Evento**, **Stato di membro dell'iscritto** |
| **Elenco · Membro aggiunto** / **Elenco · Membro rimosso** | la persona | **Elenco**, **Nome elenco** |

Alcuni esempi: aggiungere chiunque il cui stato diventa *Visitatore* o *Ospite* (lo stato assegnato alle persone che si registrano da sole) con **Persona · Aggiornata**; aggiungere un primo dono o un dono importante a un flusso di ringraziamento con **Donazione · Creata**; ringraziare un donatore che si impegna in una donazione regolare con **Donazione ricorrente · Creata** (si attiva una sola volta, quando la donazione ricorrente viene impostata per la prima volta, non quando viene modificata in seguito); oppure trasformare un modulo "Sono nuovo" in un follow-up con **Modulo · Inviato**.

Un attivatore **Donazione · Creata** parte per un'offerta che ha un donatore e un pagamento completato:

- Un'offerta **Anonima** non avvia nulla. Se in seguito la modifichi e scegli il donatore, l'attivatore parte in quel momento.
- Un'offerta online ancora in sospeso (un pagamento bancario in attesa di regolamento) o rifiutata non avvia nulla. Avvia l'attivatore quando il pagamento viene completato, anche per un'offerta rifiutata e poi riprovata con successo.
- Per un'offerta ripartita su più fondi, **Fondo** *è* (o *è uno di*) corrisponde se un fondo qualsiasi dell'offerta corrisponde, **Fondo** *non è* (o *non è uno di*) corrisponde solo se nessuno dei suoi fondi corrisponde, e **Importo** confronta il totale dell'offerta, non la quota di un fondo.

Sotto **Solo se**, aggiungi condizioni in modo che solo i record corrispondenti avviino una scheda. Ogni riga di condizione è composta da un **Campo**, un **Operatore** e un **Valore**: i campi di testo offrono *è*, *non è*, *contiene*, *è uno di*, e *non è uno di*; i numeri offrono *è*, *non è*, *maggiore di*, *minore di*, *almeno* e *al massimo*; i campi a scelta come Fondo, Gruppo o Stato di membro offrono *è*, *non è*, *è uno di* e *non è uno di*, con un menu a tendina dei valori della tua chiesa. Scegli **Corrispondi a TUTTE le condizioni** oppure **Corrispondi a ALMENO UNA condizione** per decidere come si combinano più righe. Senza righe, l'attivatore *"Si attiva per ogni evento corrispondente."*

L'aggiunta di un trigger **Donation** o **Recurring gift**, oppure il collegamento di uno di essi a un altro flusso di lavoro, richiede anche l'autorizzazione a visualizzare le donazioni, perché ogni scheda mostra chi ha donato.

### Attivatori programmati {#schedule-triggers}

Si attivano su base ricorrente -- scegli **Giornaliero**, **Settimanale**, **Mensile** o **Annuale** in **Ripeti** -- in base a un insieme di condizioni. Usali per attività di contatto legate al tempo, come *tutti quelli che compiono gli anni oggi* (Data di nascita · Giorno del mese = **Oggi**, con il mese corrispondente a **Mese corrente**) oppure un controllo mensile. Anche senza **Solo una volta per persona**, un attivatore programmato non aggiunge di nuovo la stessa persona entro un singolo periodo di ripetizione (un giorno, una settimana, un mese o un anno, a seconda della frequenza di esecuzione).

Le condizioni programmate usano lo stesso editor delle condizioni dell' [instradamento automatico](#automatic-routing-conditional), comprese le condizioni su date, donazioni e attributi personali. Salva prima l'attivatore; l'area **Condizioni** offre allora **Aggiungi condizione**, e ogni condizione salvata appare come un'etichetta che puoi rimuovere. Un attivatore programmato senza condizioni non corrisponde a nessuno, quindi aggiungine sempre almeno una.

Gli attivatori programmati vengono eseguiti all'inizio di ogni giorno nel [fuso orario](../settings/church-settings.md#time-zone) della tua chiesa, entro circa due ore dopo la mezzanotte. Una regola giornaliera per i compleanni quindi aggiunge le persone il giorno del loro compleanno nel calendario locale, non il giorno prima.

### Impostazioni per ogni attivatore

- Il **Passaggio iniziale** su cui atterra la nuova scheda (predefinito **Primo passaggio**).
- **Solo una volta per persona** -- così la stessa persona non viene aggiunta due volte al flusso di lavoro dall'attivatore. Con questa opzione attiva, chiunque abbia già una scheda su questo flusso di lavoro viene saltato. È attiva per ogni nuovo attivatore tranne **Donazione · Creata**, dove è disattiva così un donatore viene ringraziato per ogni offerta; attivala lì per un flusso di lavoro una tantum, come un benvenuto per la prima offerta.
  - **Aggiungi di nuovo dopo la chiusura della scheda** -- compare quando **Solo una volta per persona** è attiva. Selezionala per permettere all'attivatore di aggiungere di nuovo una persona una volta chiusa la sua scheda precedente su questo flusso di lavoro. Una persona non avrà comunque mai due schede aperte contemporaneamente sul flusso di lavoro. Usala per situazioni che possono accadere più volte, come un ospite che ritorna o un processo annuale.
- **Attivo** -- attiva o disattiva l'attivatore senza eliminarlo.

:::tip
Abbina un attivatore **Modulo · Inviato** al modello **Follow-up nuovo visitatore** per trasformare il tuo modulo "Scheda di contatto" o "Sono nuovo" in una pipeline di follow-up automatica.
:::

### Gestire gli attivatori

La scheda **Attivatori** elenca ogni attivatore con il suo evento (oppure **Su una pianificazione · Settimanale**, e così via) e un riepilogo delle sue condizioni, come *Corrispondi a TUTTE le condizioni (2)*. Fai clic su un attivatore per modificarlo. Le icone su ogni riga ti permettono di:

- **Esegui ora** -- applica l'attivatore alle persone che già corrispondono, invece di aspettare il prossimo evento. Per un attivatore programmato, questo esegue subito la regola. Per **Persona · Creata** o **Persona · Aggiornata** controlla tutti nella tua directory rispetto alle condizioni. Per **Gruppo · Membro entrato** o **Elenco · Membro aggiunto** aggiunge i membri attuali del gruppo o dell'elenco indicato in una condizione **Gruppo** o **Elenco** (l'attivatore deve averne una). Gli altri tipi di evento non possono essere eseguiti a richiesta. Al termine compare un messaggio: *"Applicato a 12 persone; 3 saltate (già nel flusso di lavoro)."* **Solo una volta per persona** e la regola del periodo di ripetizione continuano ad applicarsi.
- **Metti in pausa l'automazione** -- ferma l'attivatore senza eliminarlo. Mettere in pausa blocca anche le sue esecuzioni ancora in attesa, e la riga mostra un badge **In pausa**. **Riprendi l'automazione** lo riattiva e fa proseguire le esecuzioni trattenute.
- L'icona del cestino elimina l'attivatore. Le schede che ha già creato restano sulla bacheca, contrassegnate *(attivatore eliminato)*.

### Cronologia delle esecuzioni

Sotto l'elenco degli attivatori, **Cronologia delle esecuzioni** registra ogni volta che un attivatore si è attivato, con **Quando**, quale **Attivatore**, la **Persona** a cui si riferiva, uno **Stato** e quanti **Tentativi** ha richiesto. Fai clic su **Aggiorna** per aggiornare l'elenco. Gli stati sono:

- **Riuscito** -- la scheda è stata creata.
- **In attesa** -- il primo tentativo è fallito e B1 riproverà; i nuovi tentativi avvengono circa 5 minuti, 30 minuti, 2 ore, 12 ore e 24 ore dopo.
- **Fallito** -- sei tentativi sono falliti. Passa il mouse sullo stato per vedere l'ultimo errore, poi fai clic su **Riprova** una volta risolta la causa.
- **In pausa** -- l'esecuzione è in attesa perché il suo attivatore è stato messo in pausa (oppure hai messo in pausa questa esecuzione). Usa **Riprendi** per farla proseguire, **Riprova** per tentarla subito, oppure **Pausa** su un'esecuzione in attesa per trattenerla.

Un'esecuzione riprovata non crea mai una seconda scheda per la stessa persona: se la scheda esiste già, l'esecuzione viene segnata come riuscita e non viene aggiunto nulla.

## Schede di conferma degli incarichi di servizio {#serving-assignment-confirmations}

Un tipo speciale di flusso di lavoro può fare il follow-up sulle [richieste di servizio](./plans.md#assigning-team-members) finché ogni volontario non accetta o rifiuta. Invece delle persone, ogni scheda su questa bacheca tiene traccia di **un incarico** -- una persona in un ruolo su un piano. Due ruoli o due culti per la stessa persona ricevono schede separate. È un'opzione da attivare: non cambia nulla per un piano finché non selezioni un flusso di lavoro di conferma nelle sue impostazioni.

### Configurarne uno

1. Nella pagina Flussi di lavoro, fai clic su **Aggiungi flusso di lavoro** e scegli il modello **Conferma incarico di servizio**. (Oppure inizia un **Flusso di lavoro vuoto** e imposta la sua **Finalità del flusso di lavoro** su **Conferma incarico di servizio**.) Creare dal modello richiede il permesso di inviare SMS, perché include un passaggio SMS.
2. Controlla i passaggi. Il modello inizia con:
   - **Invia la richiesta e attendi risposta** -- invia la richiesta di servizio via email e via SMS, attende 2 giorni, invia un'email di promemoria, attende 1 giorno in più, poi sposta automaticamente la scheda in avanti.
   - **Chiama il volontario per la richiesta senza risposta** -- un passaggio in cui una persona chiama il volontario, con scadenza tra 1 giorno. Imposta un **Assegnatario predefinito** su questo passaggio. Se non ne ha uno, la scheda va al responsabile del ministero, oppure al team del ministero se non c'è.
3. Modifica le attese, i messaggi e i passaggi in base alle esigenze della tua chiesa.
4. Apri le [impostazioni di un piano](./plans.md#plan-settings) e scegli questo flusso di lavoro in **Flusso di lavoro di conferma**.

Questi flussi di lavoro usano un'azione **Invia richiesta di servizio** al posto di **Invia email** e **Invia SMS**. Scegli **Email** oppure **Messaggio di testo** e, facoltativamente, scrivi un **Messaggio di richiesta**. La richiesta include sempre il ruolo, il piano, la data del servizio e un link per rispondere; puoi usare `{{planName}}`, `{{positionName}}` e `{{serviceDate}}` nel tuo messaggio. Lascia il messaggio vuoto per usare la richiesta predefinita. Le preferenze di notifica dei volontari, il consenso agli SMS, il tuo fornitore di SMS e l'approvazione email della chiesa si applicano tutti, e ogni tentativo saltato o bloccato viene registrato sulla scheda. **Invia email**, **Invia SMS** e **Aggiungi a flusso di lavoro** non sono disponibili su queste bacheche.

La scheda **Attivatori** di un flusso di lavoro di conferma spiega come vengono avviate le schede invece di offrire attivatori, e questi flussi di lavoro non compaiono negli elenchi **Aggiungi a flusso di lavoro** per le persone.

### Come vengono avviate e chiuse le schede

- Le schede iniziano quando **Notifichi** i volontari di un piano pubblicato (vedi [Notificare i volontari](./plan-validation.md#notifying-volunteers)). Ogni nuovo incarico senza risposta riceve una scheda. Salvare, pubblicare, copiare o riempire automaticamente un piano non contatta nessuno di per sé, e i piani in bozza non inviano nulla.
- I volontari ricevono comunque il consueto avviso nell'app. Il follow-up via email e SMS viene dal flusso di lavoro.
- Quando il volontario è un bambino, anche i suoi genitori ricevono la richiesta, e la cronologia della scheda mostra ogni messaggio inviato a un genitore. Vedi [Quando un volontario è un bambino](./plans.md#child-volunteers).
- Quando il volontario **accetta o rifiuta**, la sua scheda si chiude automaticamente, insieme a eventuali attività di follow-up collegate.
- Il pannello della scheda mostra il ruolo, la data del servizio e un link al piano. Invece di **Completa**, il pulsante dice **Registra follow-up effettuato**. Fare clic registra che qualcuno ha fatto il follow-up, ma la scheda resta aperta e assegnata (mostrata come **In attesa di risposta**) finché il volontario non risponde o non scade la scadenza di risposta.
- La scadenza di risposta è la fine dell'ultimo orario di culto in cui il team del ruolo presta servizio. Se il piano non ha orari corrispondenti, è la fine della giornata di servizio. Se nessuno ha risposto entro quel momento, la scheda si chiude con **Scadenza di risposta superata** e un'attività **Verifica richiesta di servizio senza risposta** va al responsabile attuale della scheda o al responsabile del ministero, così qualcuno può decidere come coprire il posto. L'incarico resta **Non confermato**.
- Rimuovere l'incarico, cambiarne la persona, il ruolo o la data del piano, riportare il piano allo stato di bozza, oppure passare il piano a un flusso di lavoro di conferma diverso chiude la scheda. Una scheda chiusa non viene mai riaperta da un altro **Notifica**; aggiungi un nuovo incarico per inviare una nuova richiesta.

:::info
Per le richieste inviate tramite un flusso di lavoro di conferma, i [promemoria ai volontari](./plans.md#volunteer-reminders) vengono inviati solo ai volontari che hanno **accettato**, così le persone in attesa di rispondere non ricevono promemoria in aggiunta ai follow-up del flusso di lavoro.
:::

## Le mie schede

I volontari e lo staff non devono cercare tra tutte le bacheche per trovare il proprio lavoro. L'elenco **Le mie schede** nella pagina **Il mio lavoro** mostra ogni scheda assegnata all'utente corrente in tutti i flussi di lavoro. Per arrivarci, fai clic su **Le mie schede** in alto nella pagina Flussi di lavoro, oppure apri **Servizio > Il mio lavoro** nel menu Jump. Fare clic su una scheda apre il suo pannello dei dettagli direttamente nella pagina Il mio lavoro, dove puoi lavorare la scheda o rimuoverla senza lasciare la pagina. Se puoi visualizzare i flussi di lavoro, il pannello include anche un link **Apri bacheca del flusso di lavoro** verso la bacheca a cui appartiene la scheda.

## Report

Apri un flusso di lavoro e fai clic su **Report** per vedere le statistiche di quel flusso di lavoro:

- **In ritardo** -- il numero di schede oltre la data di scadenza.
- **Schede per passaggio** -- quante schede si trovano attualmente su ogni passaggio, mostrate come grafico a colonne.
- **Completate (30 giorni)** -- la produttività degli ultimi 30 giorni, mostrata come grafico a linee.

Usali per individuare i colli di bottiglia -- per esempio un passaggio in cui le schede si accumulano senza mai avanzare.

## Chi può fare cosa {#who-can-do-what}

L'accesso ai flussi di lavoro deriva dalla sezione **Attività** dei permessi di un ruolo (vedi [Ruoli e permessi](../settings/roles-permissions.md)), in tre livelli:

| Vuoi... | Richiede |
|---|---|
| Lavorare le schede assegnate a te (o ai tuoi gruppi) da **Il mio lavoro**, aggiungere note, completarle | Niente di extra -- ogni membro dello staff connesso ha **Il mio lavoro** |
| Aprire l'elenco **Flussi di lavoro**, aprire le bacheche, leggere le schede, vedere attivatori e report | Permesso **Visualizza** per attività e flussi di lavoro |
| Trascinare e modificare qualsiasi scheda, aggiungere schede, usare le azioni multiple, rinominare o eliminare attività | Permesso **Modifica** per attività e flussi di lavoro (schede e attività) |
| Aggiungere, modificare, duplicare o eliminare flussi di lavoro e passaggi, configurare azioni e instradamento, gestire attivatori, eseguire o mettere in pausa l'automazione | Permesso **Amministrazione** (gestione) per attività e flussi di lavoro |

Senza il livello di visualizzazione, la pagina Flussi di lavoro mostra *"Non hai accesso a questa sezione."*, e una scheda aperta da **Il mio lavoro** non ha il link **Apri bacheca del flusso di lavoro** né l'elenco dei passaggi. Creare un flusso di lavoro **Conferma incarico di servizio** dal suo modello richiede anche il permesso di inviare SMS, perché il modello include un passaggio SMS.

## Articoli correlati

- [Attività](./tasks.md) -- le singole azioni su cui si basano le schede dei flussi di lavoro
- [Moduli](../forms/index.md) -- crea i moduli che possono attivare i flussi di lavoro
- [Gruppi](../groups/index.md) -- i gruppi in cui un'azione **Aggiungi a gruppo** può inserire le persone
- [Piani di servizio](./plans.md) -- scegli un flusso di lavoro di conferma per le richieste di servizio di un piano
- [Ruoli e permessi](../settings/roles-permissions.md) -- controlla chi può visualizzare, modificare e gestire i flussi di lavoro

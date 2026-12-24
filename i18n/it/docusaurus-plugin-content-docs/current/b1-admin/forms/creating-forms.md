---
title: "Creare moduli"
description: "Crea moduli personalizzati in B1 Admin per iscrizioni agli eventi, sondaggi e schede visitatori, poi condividili tramite link, codice QR o stampa."
---

# Creare moduli

<div class="article-intro">

Crea moduli personalizzati per raccogliere informazioni dalla tua comunità. Puoi creare moduli per iscrizioni agli eventi, sondaggi, schede visitatori, domande di adesione e altro. I moduli possono essere collegati ai profili delle persone nel tuo database oppure usati come pagine indipendenti con un proprio URL pubblico.

</div>

## Video di formazione

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Per i moduli **Persone** (collegati ai profili delle persone), ti servono prima [le persone nel tuo database](../people/adding-people.md).
- Per i moduli che raccolgono **pagamenti**, devi avere [Stripe configurato per le donazioni online](../donations/online-giving-setup.md).

</div>

## Creare un nuovo modulo

1. Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin), espandi **Persone** e clicca su **Moduli**.
2. Clicca su **Aggiungi modulo**.
3. Inserisci un **nome** per il tuo modulo.
4. Scegli il tipo di modulo dal menu a tendina **Associa a** (il testo di aiuto dice "I moduli Persone vengono compilati dal profilo di una persona. Scegli Autonomo per ottenere un link condivisibile."):
   - **Persone** -- Associa le risposte ai [profili delle persone](../people/adding-people.md) nel tuo database. I moduli Persone vengono compilati a partire dal profilo di una persona, quindi non ottengono un link condivisibile.
   - **Autonomo** -- Crea un modulo indipendente con un proprio URL pubblico, ideale per iscrizioni esterne. Solo i moduli Autonomi offrono una [foto di intestazione](#adding-a-header-photo), un [codice QR](#sharing-a-form-with-a-qr-code), un [gruppo collegato](#linking-a-form-to-a-group) e **Crea un profilo persona dalle risposte**.
5. Per un modulo Autonomo, puoi compilare ora il resto delle sue [proprietà](#configuring-form-properties) oppure più tardi.
6. Clicca su **Salva** per creare il modulo.

Il nuovo modulo comparirà nell'elenco. Cliccaci sopra per iniziare ad aggiungere domande.

## Stampare un modulo vuoto {#printing-a-blank-form}

Ti serve una copia cartacea da distribuire -- per una scheda visitatori al banco di accoglienza, o per un modulo che qualcuno senza accesso a internet può compilare a mano? Clicca su **Stampa** accanto a un modulo nell'elenco principale dei Moduli per aprire un'anteprima **Stampa modulo**, poi clicca su **Stampa**. I campi vuoti vengono stampati con una linea o una casella per ogni domanda, così le persone possono compilarli a mano: un riquadro per le domande **Area di testo**, le caselle **Sì** e **No** per le domande **Sì/No**, un cerchio per ogni scelta in **Scelta multipla** e un quadratino per ogni scelta in **Casella di controllo**. Le domande obbligatorie sono contrassegnate con un asterisco, e le domande **Pagamento** vengono omesse dalla copia cartacea perché possono essere pagate solo online. In cima alla pagina compaiono il logo della chiesa (il **Logo per sfondo chiaro** di [Sito web > Aspetto](../website/appearance.md), se ne hai caricato uno) con il nome della chiesa sotto, poi il nome del modulo. Non ci sono altre opzioni di stampa: stampi tutto il modulo oppure niente.

## Condividere un modulo con un codice QR {#sharing-a-form-with-a-qr-code}

I moduli Autonomi hanno un link **Codice QR** accanto a loro nell'elenco principale dei Moduli (i moduli archiviati no). Cliccalo per aprire un codice QR dell'URL pubblico del modulo, con il link mostrato sotto. Clicca su **Scarica PNG** per salvare il codice come immagine da stampare sui bollettini o mostrare sulle diapositive. Chiunque lo scansiona apre il modulo sul proprio telefono.

Per mostrare un modulo Autonomo all'interno di un sito web ospitato al di fuori di B1, apri il modulo, clicca su **Codice di incorporamento** e segui [Incorporare B1 nel tuo sito web](../website/embedding.md).

## Aggiungere domande {#adding-questions}

1. Apri il tuo modulo e vai alla scheda **Domande**.
2. Clicca su **Aggiungi domanda**.
3. Seleziona un **Tipo di campo**:
   - **Intestazione** -- Un titolo di sezione che divide un modulo lungo in parti (vedi [Aggiungere intestazioni di sezione](#adding-section-headings))
   - **Casella di testo** -- Per risposte brevi
   - **Numero intero** e **Decimale** -- Per i numeri
   - **Data** -- Per la selezione di una data
   - **Sì/No** -- Per una risposta sì o no
   - **Email** -- Per indirizzi email
   - **Numero di telefono** -- Per l'inserimento di un telefono
   - **Area di testo** -- Per risposte più lunghe
   - **Scelta multipla** -- Per scegliere una tra più opzioni
   - **Casella di controllo** -- Per spuntare un numero qualsiasi di opzioni
   - **Pagamento** -- Per raccogliere pagamenti
   - **Caricamento file** -- Per un documento o una foto, ad esempio una patente di guida (vedi [Raccogliere file](#collecting-files)). Compare solo quando la tua chiesa ha collegato il proprio spazio di archiviazione.
4. Inserisci un **Titolo** e una **Descrizione** facoltativa per la domanda. La descrizione compare sotto la domanda quando le persone compilano il modulo, quindi usala per suggerimenti come "Indica eventuali allergie di cui dovremmo essere a conoscenza." Le descrizioni possono arrivare a 255 caratteri e supportano il Markdown: `**grassetto**`, `*corsivo*`, elenchi e link come `[la nostra politica](https://example.com)`.
5. Compila i campi extra per il tipo scelto:
   - Per le domande di testo, numero, data, email e telefono, un **Segnaposto** facoltativo mostra un testo di esempio dentro la casella vuota.
   - Per **Scelta multipla** e **Casella di controllo**, aggiungi ogni opzione in **Scelte**: inserisci un **Valore** (cosa viene salvato) e un **Testo** (cosa vedono le persone), poi clicca sul pulsante di aggiunta. Clicca sull'icona di rimozione per togliere un'opzione. Le opzioni vengono mostrate nell'ordine in cui sono elencate: usa le frecce su e giù su una riga per spostarla oppure, quando ce ne sono due o più, clicca su **Ordina A–Z** in cima all'elenco per metterle in ordine alfabetico in base al loro testo (i numeri vengono ordinati numericamente, quindi 2 viene prima di 10). Il nuovo ordine viene salvato con la domanda.
   - Per **Pagamento**, scegli il **Fondo** a cui va il denaro e l'**Importo**. Seleziona **Lascia che chi risponde scelga l'importo** per rendere quell'importo un suggerimento che la persona può modificare; se inserisce 0 il modulo viene inviato senza pagamento.
6. Seleziona **Richiedi una risposta per questa domanda** se il campo è obbligatorio. (Le domande di pagamento non hanno questa opzione.)
7. Clicca su **Salva**.
8. Ripeti per aggiungere altre domande.

La scheda **Domande** elenca ogni domanda con il suo tipo e se è obbligatoria. Clicca sul titolo di una domanda per modificarla, oppure clicca su **Elimina** nel modulo della domanda e conferma per rimuoverla. Usa le frecce **Sposta su** e **Sposta giù** su una riga per cambiare l'ordine in cui compaiono le domande.

Per aggiungere una domanda simile a una che hai già, clicca sull'icona di copia (**Duplica domanda**) sulla sua riga. La copia, con lo stesso tipo, descrizione e scelte, viene posizionata subito sotto l'originale con "(copia)" dopo il titolo, e si apre in modifica così puoi cambiare ciò che ti serve.

:::warning
Il tipo di campo **Pagamento** richiede che Stripe sia configurato. Se non hai ancora impostato le donazioni online, vedi [Configurazione delle donazioni online](../donations/online-giving-setup.md) prima di aggiungere campi di pagamento. Chi paga su un modulo senza aver effettuato l'accesso deve spuntare la casella **Non sono un robot** prima che la carta venga accettata.
:::

### Mostrare una domanda solo quando serve {#conditional-questions}

Puoi rendere un modulo più breve mostrando una domanda solo dopo una certa risposta, ad esempio chiedendo "Quali sono le allergie?" solo quando alla domanda "Tuo figlio ha allergie?" si risponde **Sì**.

1. Inserisci per primo la domanda che decide. Possono essere usate come condizione solo le domande precedenti nell'elenco.
2. Fai clic sul titolo della domanda che vuoi nascondere finché non serve (oppure aggiungine una nuova).
3. In **Condizione**, scegli la domanda precedente. Le domande di tipo **Intestazione**, **Pagamento** e **Caricamento file** non possono essere scelte.
4. In **Risposta**, scegli la risposta che deve far comparire questa domanda. Per le domande **Sì/No**, **Scelta multipla** e **Casella di controllo** puoi scegliere una risposta specifica oppure lasciare "qualsiasi risposta". Per altri tipi, come una casella di testo, la domanda compare appena viene inserito qualcosa.
5. Fai clic su **Salva**.

Le condizioni possono basarsi l'una sull'altra: una domanda che è a sua volta condizionale può decidere se ne compare una successiva. Se una domanda è nascosta, nascoste sono anche tutte le domande che dipendono da essa.

### Raccogliere file {#collecting-files}

Una domanda **Caricamento file** permette a chi compila il modulo di allegare un solo file **PDF**, **JPG** o **PNG** fino a 10 MB, ad esempio una copia della patente di guida o un certificato per lavorare con i minori per una candidatura di volontariato. Funziona solo quando la tua chiesa ha collegato il proprio **Google Drive**, **Dropbox** o **OneDrive** in [Impostazioni > Archiviazione file](../settings/church-settings.md#file-storage), quindi il tipo **Caricamento file** compare nell'elenco **Tipo di campo** solo dopo che l'archiviazione è collegata. I file vengono salvati in privato in quell'archiviazione e non vengono mai condivisi pubblicamente. Anche i visitatori che non hanno effettuato l'accesso possono caricare file, dopo la stessa verifica **Non sono un robot** che il modulo già richiede. Dopo **Invia**, il pulsante mostra una rotellina e riporta **Invio in corso…**, e ogni domanda Caricamento file mostra una barra di avanzamento con la percentuale inviata finché il file non è stato caricato.

Nella tabella delle risposte e in una singola risposta, il valore mostra il nome del file come link. Il personale che gestisce il modulo può cliccarlo per aprire il file: con Dropbox o OneDrive si apre tramite un link a breve scadenza; con Google Drive si apre in Drive, quindi accedi con l'account Google che ha collegato l'archiviazione (o uno con cui è stata condivisa la cartella **B1 Files**). L'esportazione CSV mostra il nome del file, e le domande **Caricamento file** vengono omesse dal [modulo stampato](#printing-a-blank-form). I file restano nella tua archiviazione finché la risposta non viene eliminata. Se in seguito la tua chiesa scollega l'archiviazione, le persone vedono "Al momento i caricamenti di file non sono disponibili per questo modulo." quando inviano un modulo con una domanda Caricamento file.

### Aggiungere intestazioni di sezione {#adding-section-headings}

Scegli il tipo di campo **Intestazione** per dividere un modulo lungo in sezioni, come "Informazioni di contatto" o "Dettagli medici". Inserisci il **Titolo** dell'intestazione e, facoltativamente, una **Descrizione** con le istruzioni per quella sezione. Le intestazioni non hanno segnaposto e non possono essere obbligatorie.

Nel modulo, un'intestazione viene mostrata come titolo di sezione con la sua descrizione sotto, e nel [modulo stampato](#printing-a-blank-form) viene stampata come titolo con una linea sotto. Le intestazioni non raccolgono una risposta, quindi vengono escluse dalla tabella delle risposte, dal riepilogo e dall'esportazione CSV.

## Gestire i membri del modulo {#managing-form-members}

I moduli Autonomi hanno una scheda **Membri del modulo** per dare alle persone accesso solo a quel modulo.

1. Apri il tuo modulo e vai alla scheda **Membri del modulo**.
2. In **Aggiungi persona**, cerca una persona e clicca sull'icona di aggiunta accanto al suo nome. I nuovi membri partono come **Solo visualizzazione**.
3. Nella colonna **Permesso**, clicca sul ruolo che vuoi:
   - **Amministratore** -- Può modificare il modulo e visualizzare tutte le risposte.
   - **Solo visualizzazione** -- Può visualizzare le risposte ma non può modificare il modulo.
4. Attiva **Notifica via email** per chiunque debba ricevere un'email ogni volta che il modulo viene inviato.

Per rimuovere qualcuno dal modulo, clicca su **Rimuovi** nella sua riga e conferma. Per capire come i membri del modulo si confrontano con i permessi a livello di chiesa **Amministratore moduli** e **Modifica moduli**, e cosa può vedere ciascuno, leggi [Accesso e permessi dei moduli](./form-access.md).

## Collegare un modulo a un gruppo {#linking-a-form-to-a-group}

Puoi collegare qualsiasi modulo Autonomo a un gruppo -- ad esempio un modulo per richieste di preghiera per un piccolo gruppo, o una liberatoria medica per una gita dei giovani:

1. Apri il modulo e clicca su **Modifica modulo** (oppure clicca su **Modifica** accanto al modulo nell'elenco dei Moduli).
2. In **Gruppo collegato**, seleziona il gruppo, oppure lascialo su **Nessuno**.
3. Clicca su **Salva**.

Una volta collegato un modulo:

- **I membri del gruppo** vedono il modulo in una sezione **Moduli** nella pagina del gruppo su B1.church mentre il modulo è aperto, con un pulsante **Compila** che lo apre (vedi [Dettagli del gruppo](../../b1-church/groups/group-details.md#linked-forms)).
- **I leader del gruppo** vedono anche i moduli chiusi, e possono leggere le risposte di ogni invio e stamparle (una singola risposta oppure **Stampa tutto**). I leader possono solo visualizzare le risposte -- non possono modificare il modulo a meno che non siano anche [membri del modulo](#managing-form-members).
- **In B1 Admin**, la pagina del gruppo mostra una sezione **Moduli collegati** che elenca ogni modulo collegato come **Aperto** o **Chiuso**. Compare per i leader del gruppo e per le persone che possono amministrare i moduli. Vedi [Membri del gruppo](../groups/group-members.md#linked-forms).

Un modulo è chiuso quando è al di fuori del suo periodo di disponibilità. I moduli archiviati non vengono mostrati nella pagina del gruppo.

### Aggiungere automaticamente chi invia il modulo a un gruppo {#automatically-adding-submitters-to-a-group}

Collegare un modulo a un gruppo non aggiunge nessuno da solo. Per aggiungere ogni persona che invia il modulo all'elenco del gruppo collegato, seleziona anche **Crea un profilo persona dalle risposte** nelle impostazioni del modulo e clicca su **Salva**.

Ogni volta che qualcuno invia il modulo, la persona trovata o appena creata viene aggiunta al gruppo (i membri già presenti nel gruppo vengono saltati). Questo è utile per cose come un modulo di iscrizione a un campo estivo che deve costruire automaticamente l'elenco del gruppo del campo.

### Inviare un'email di follow-up {#sending-a-follow-up-email}

Con **Crea un profilo persona dalle risposte** selezionato, puoi anche inviare un'email a ogni persona che invia il modulo. Compila **Oggetto dell'email di follow-up** e **Testo dell'email di follow-up** nelle impostazioni del modulo. In entrambi puoi usare i segnaposto `{firstName}` e `{churchName}`. L'email viene inviata solo quando entrambi i campi sono compilati.

Aggiungi il segnaposto `{answers}` nel testo per includere una copia di ciò che la persona ha inviato: una tabella con ogni domanda e la relativa risposta. Le domande Sì/No mostrano **Sì** o **No**, le risposte a scelta multipla e a casella di controllo mostrano il testo della scelta visto dalle persone, e le intestazioni e le domande lasciate vuote vengono saltate. `{answers}` funziona solo nel testo; nell'oggetto viene omesso.

:::info
Le email di follow-up vengono inviate solo dopo che la tua chiesa è stata approvata per inviare email di gruppo, e contano nel limite giornaliero di email della chiesa. Vedi [Attivare l'email di gruppo per la tua chiesa](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Duplicare un modulo {#duplicating-a-form}

Per riutilizzare un modulo come punto di partenza per uno nuovo, clicca su **Duplica** accanto al modulo nell'elenco dei Moduli e conferma. Compare un messaggio **Modulo duplicato** e B1 crea una copia esatta del modulo -- incluse tutte le domande -- che puoi poi rinominare e modificare in modo indipendente.

:::tip
La duplicazione è utile per eventi ricorrenti in cui le domande di iscrizione restano le stesse di anno in anno. Duplica il modulo dell'anno scorso, aggiorna il nome e le date, e sei pronto.
:::

## Configurare le proprietà del modulo {#configuring-form-properties}

Puoi aggiornare il nome e le impostazioni del modulo in qualsiasi momento: apri il modulo e clicca su **Modifica modulo** sul lato sinistro della pagina, oppure clicca su **Modifica** accanto al modulo nell'elenco dei Moduli. Il lato sinistro della pagina del modulo mostra il tipo di modulo (**Persone** o **Autonomo**) e, per i moduli Autonomi, se è **Pubblico** o **Limitato** e il suo **URL pubblico** univoco che puoi condividere con chiunque.

Le impostazioni di **Modifica modulo** sono:

- **Nome del modulo** -- Il nome mostrato in B1 Admin e in cima al modulo.
- **Descrizione** *(Autonomo)* -- Testo mostrato sopra le domande nella pagina pubblica del modulo, utile per spiegare alle persone a cosa serve il modulo prima che inizino a compilarlo. Supporta il Markdown, quindi puoi usare `**grassetto**`, `*corsivo*`, elenchi e link. La formattazione viene mostrata nella pagina pubblica del modulo, nella pagina del modulo in B1 Admin e nel modulo stampato. Il testo semplice con a capo appare come prima.
- **Foto di intestazione** *(Autonomo)* -- Vedi [Aggiungere una foto di intestazione](#adding-a-header-photo).
- **Accesso al modulo** *(Autonomo)* -- **Pubblico** permette a chiunque abbia il link di compilare il modulo; **Limitato** richiede alle persone di accedere al sito della tua chiesa prima di poterlo aprire. Vedi [Chi può compilare un modulo](./form-access.md#who-can-fill-in-a-form).
- **Imposta periodo di disponibilità del modulo** *(Autonomo)* -- Scegli **Sì** e imposta una **Data di inizio disponibilità** e una **Data di fine disponibilità** per accettare risposte solo in quelle date (la data di fine vale per intero). Al di fuori di esse il modulo è chiuso, anche se chi gestisce il modulo può comunque inviarlo.
- **Messaggio di ringraziamento** -- Ciò che le persone vedono dopo l'invio (vedi sotto).
- **Modalità di visualizzazione** -- **Standard** mostra ogni domanda in un'unica pagina; **Conversazionale (una domanda alla volta)** scorre le domande una per una.
- **Crea un profilo persona dalle risposte** *(Autonomo)*, **Gruppo collegato** e i campi dell'email di follow-up -- Vedi [Collegare un modulo a un gruppo](#linking-a-form-to-a-group) e [Inviare un'email di follow-up](#sending-a-follow-up-email).

Clicca su **Salva** per mantenere le modifiche. Per eliminare definitivamente un modulo, clicca su **Elimina** nelle impostazioni del modulo e conferma; per conservarlo ma nasconderlo dall'elenco, [archivialo](./index.md#what-you-can-do).

### Aggiungere una foto di intestazione {#adding-a-header-photo}

I moduli Autonomi possono mostrare una **Foto di intestazione** in cima al modulo. Nei dettagli del modulo, clicca sul riquadro della foto o su **Aggiungi foto**, poi scegli o carica un'immagine (viene ritagliata con proporzioni 16:9). Clicca su **Salva**. La foto compare sotto il nome del modulo, sopra la descrizione, nella pagina dell'URL pubblico del modulo e ovunque il modulo sia incorporato con l'elemento **Modulo** del sito web. Usa **Cambia foto** per sostituirla o **Rimuovi** per toglierla.

Usa il campo **Messaggio di ringraziamento** per impostare ciò che le persone vedono dopo aver inviato il modulo, anche nella pagina dell'URL pubblico. Se lo lasci vuoto, vedono "Grazie per aver inviato il modulo!" Per ciò che i membri vedono quando aprono un modulo Pubblico o Limitato, e dove compaiono le loro risposte passate, vedi [Compilare i moduli](../../b1-church/getting-started/filling-out-forms.md) e [I miei moduli](../../b1-church/getting-started/my-forms.md).

:::tip
I moduli Autonomi sono ottimi per le iscrizioni agli eventi. Condividi l'URL pubblico via email, sui social, oppure incorpora il modulo direttamente nel sito web della tua chiesa.
:::

:::info
Per incorporare un modulo nel tuo sito web B1, vai all'editor del sito, aggiungi una nuova sezione e seleziona l'elemento **Modulo**. Poi scegli il modulo da mostrare. Vedi [Gestire le pagine](../website/managing-pages.md) per i dettagli su come modificare il tuo sito web.
:::

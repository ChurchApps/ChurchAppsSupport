---
title: "Pianificare le lezioni da Lessons.church in B1 Admin"
sidebar_label: "Pianificare le lezioni"
description: "Collega Lessons.church a B1 Admin, poi pianifica le lezioni, programma in blocco una serie o applica un piano annuale ai piani di servizio di un ministero."
---

# Pianificare le lezioni da Lessons.church

<div class="article-intro">

B1 Admin si integra direttamente con [Lessons.church](https://lessons.church), così puoi pianificare il materiale didattico per le tue classi direttamente all'interno dei piani di servizio. In questo modo tutto -- volontari, assegnazioni e contenuto delle lezioni -- resta in un unico posto.

</div>

## Video di formazione {#training-video}

<YouTube id="weuZJQwA6w0" title="Riutilizzare una selezione di lezione per ogni settimana in B1" next="Modelli di piano, attività e flussi di lavoro in B1" nextUrl="/docs/b1-admin/serving/plan-templates" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i tuoi ministeri nell'area Servizio
- Disponi di un account attivo su [Lessons.church](https://lessons.church) -- se la tua chiesa non ne ha ancora uno, registrati prima lì

</div>

:::tip Segui una guida passo passo
Vuoi vedere l'intera configurazione dall'inizio alla fine? La nostra **<a href="/guides/freeplay-b1admin" target="_blank">guida passo passo</a>** spiega come collegare i fornitori, pianificare una lezione e collegare FreePlay alla TV della tua classe, con brevi video e istruzioni scritte che puoi spuntare man mano che procedi.
:::

## Passaggio 1 -- Collega il tuo account Lessons.church {#link-your-lessonschurch-account}

Questa è una configurazione una tantum per ogni ministero. Devi collegare il tuo account Lessons.church prima di poter sfogliare e pianificare i contenuti.

1. Accedi a [B1 Admin](https://admin.b1.church/) e vai su **Servizio**
2. Apri il ministero che vuoi collegare (ad esempio, Ministero dei bambini)
3. Scorri fino alla sezione **Fornitori di contenuti**
4. Fai clic su **Collega nuovo fornitore**
5. Seleziona **Lessons.church** dall'elenco
6. Comparirà una schermata di autorizzazione del dispositivo con un codice
7. Vai su [lessons.church](https://lessons.church), accedi e inserisci il codice per autorizzare il collegamento
8. Una volta approvato, vedrai **Collegato** sotto Lessons.church in B1 Admin

:::info
La sezione Fornitori di contenuti è specifica per ogni ministero. Se gestisci più ministeri (ad esempio, Bambini e Giovani), dovrai collegare Lessons.church separatamente per ciascuno.
:::

Lessons.church non è l'unica opzione. Lo stesso elenco **Collega nuovo fornitore** offre anche altre fonti di curriculum e di file, tra cui SignPresenter, The Bible Project, Jesus Film Project, GO! Curriculum, Dropbox, Google Drive e OneDrive. Collegali allo stesso modo: compariranno come fornitori a cui puoi passare quando selezioni una lezione. I fornitori che richiedono un accesso usano uno di due flussi: un codice dispositivo da inserire sul sito del fornitore (come per Lessons.church sopra), oppure una finestra popup di accesso (consenti i popup per B1 Admin se la finestra segnala *"Impossibile aprire il popup. Consenti i popup per questo sito."*). Un fornitore che non richiede un account viene collegato non appena lo selezioni.

### Gestire i fornitori collegati {#managing-linked-providers}

Ogni fornitore collegato è elencato nella scheda **Fornitori di contenuti** con il suo logo, la parola **Collegato** e, per gli account che scadono, una data **Scade:**. Quando un accesso è scaduto, la riga riporta invece **Token scaduto - ricollega il fornitore**, e le lezioni di quel fornitore smettono di caricarsi finché non lo sistemi.

- Fai clic sull'icona **Aggiorna** per accedere di nuovo al fornitore senza scollegarlo. Usala quando vedi **Token scaduto** o quando i contenuti del fornitore smettono di comparire.
- Fai clic su **Scollega** per disconnettere il fornitore da questo ministero. I piani che contengono già le sue lezioni mantengono l'ordine del servizio, ma le nuove lezioni non possono essere sfogliate finché non viene ricollegato.
- **Collega nuovo fornitore** offre solo i fornitori che non sono ancora collegati.

### Aggiungere un fornitore personalizzato {#adding-a-custom-provider}

Se la tua chiesa pubblica una propria libreria multimediale come file di configurazione del fornitore (un file `.json` ospitato a un indirizzo `https://`), puoi aggiungerla all'elenco **Collega nuovo fornitore** per ogni ministero della tua chiesa. Ti serve il permesso **Modifica impostazioni della chiesa**.

1. Apri la sezione Fornitori di contenuti delle Impostazioni. Fai clic su **Fornitori personalizzati** in fondo alla finestra **Collega nuovo fornitore**, oppure scegli **Impostazioni > Impostazioni** dal [menu Jump](../introduction.md#getting-around-with-the-jump-menu) e fai clic su **Fornitori di contenuti** nell'elenco a sinistra.
2. Fai clic su **Aggiungi fornitore**.
3. Inserisci l'indirizzo del file in **URL configurazione** e fai clic su **Aggiungi fornitore**. B1 Admin carica e verifica prima il file. Un indirizzo che non inizia con `https://`, oppure un file che non è una configurazione valida di fornitore, viene rifiutato con un messaggio che spiega il motivo.

Il fornitore compare poi nell'elenco **Collega nuovo fornitore** di ogni ministero e, una volta collegato, nella sua scheda **Fornitori di contenuti**, con l'etichetta **Personalizzato**. Collegalo come qualsiasi altro fornitore.

Tornando alla sezione Fornitori di contenuti delle Impostazioni, ogni fornitore personalizzato è elencato con il suo nome e il suo indirizzo. L'etichetta **Impossibile raggiungere l'URL** indica che B1 Admin non è riuscito a caricare il file l'ultima volta che ci ha provato. Fai clic su **Aggiorna configurazione** dopo aver modificato il file, così B1 Admin carica la nuova versione, oppure su **Elimina** per rimuovere il fornitore dalla tua chiesa.

:::info
Il formato del file del fornitore è descritto nella [guida ai fornitori personalizzati](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) (il link **Scopri come crearne uno** nel modulo di aggiunta). Lo stesso file può essere aggiunto anche a una TV con FreePlay; vedi [Aggiungere un fornitore personalizzato](../../freeplay/content-providers/connecting-providers.md#adding-a-custom-provider) nella documentazione di FreePlay. I fornitori personalizzati che aggiungi qui compaiono anche nella pagina **Providers** di FreePlay Admin, e quelli aggiunti lì compaiono qui (vedi [Fornitori personalizzati](../../freeplay/scheduled-mode/building-playlists.md#custom-providers)).
:::

## Passaggio 2 -- Pianifica una lezione {#step-2--schedule-a-lesson}

Una volta collegato, puoi pianificare le lezioni direttamente dai Piani.

1. In B1 Admin, vai su **Servizio → Piani**
2. Seleziona la scheda del tuo ministero e fai clic su **Aggiungi tipo di piano** (oppure **Crea tipo di piano** se il ministero non ne ha ancora) -- assegna al tipo di piano un nome come Chiesa dei bambini o Scuola domenicale
3. Fai clic sul tipo di piano appena creato e fai clic su **Pianifica lezione**. Da quel menu puoi pianificare una lezione, programmare in blocco una serie oppure **Applica piano annuale** per inserire una sequenza annuale pubblicata da Lessons.church.
4. Seleziona la **Data pianificata** per la lezione (per impostazione predefinita è la domenica successiva)
5. Fai clic su **Seleziona lezione** -- si apre una finestra per sfogliare i contenuti
6. La finestra si apre con **Lessons.church** selezionato come fornitore (oppure il fornitore usato per le lezioni precedenti di questo tipo di piano). Se hai collegato altri fornitori, puoi passare dall'uno all'altro in cima alla finestra
7. Sfoglia i contenuti:
   - Seleziona un **Programma** (ad esempio, "Storie bibliche per bambini")
   - Seleziona uno **Studio** all'interno di quel programma (ad esempio, "La creazione e le prime storie")
   - Seleziona la **Lezione** specifica
   - Seleziona il **Livello** -- ovvero la versione della lezione per la fascia d'età

   Gli altri fornitori organizzano i contenuti in modo diverso. Ad esempio, **GO! Curriculum** parte da **Elementari** o **Prescolare**, poi da una serie, e infine dalla lezione stessa -- qui non c'è alcun livello da scegliere.
8. Fai clic su **Associa lezione** per confermare
9. Scegli la tua **opzione di copia** per i volontari:
   - **Niente** -- piano nuovo, senza volontari riportati
   - **Solo posizioni** -- copia i ruoli dei volontari dal piano precedente, ma non chi è assegnato
   - **Posizioni e assegnazioni** -- copia sia i ruoli sia i volontari assegnati *(la scelta più comune)*
10. Fai clic su **Salva**

Il piano viene creato e denominato automaticamente (ad esempio, "23 feb - Elementari"). I volontari possono aprire il piano per vedere le proprie assegnazioni e rivedere il contenuto della lezione prima della domenica.

:::warning
Assicurati di selezionare il **Livello** corretto per la fascia d'età della tua classe. Scegliere il livello sbagliato significa che i tuoi volontari vedranno contenuti pensati per un'altra fascia d'età.
:::

## Programmare in blocco una serie {#bulk-schedule-a-series}

Per pianificare contemporaneamente più lezioni della stessa serie, fai clic su **Pianifica lezione → Programmazione in blocco**:

1. Sotto **Lezione di partenza**, fai clic su **Seleziona lezione** e scegli la prima lezione che vuoi pianificare
2. Imposta la **Data di inizio** e scegli un **Intervallo** (**Settimanale** o **Ogni due settimane**)
3. Scegli cosa copiare dal piano precedente (**Niente**, **Solo posizioni** oppure **Posizioni e assegnazioni**)
4. Controlla l'elenco -- la lezione di partenza e il resto della sua serie, ciascuna con una data. Deseleziona quelle che vuoi saltare
5. Fai clic su **Salva** per creare un piano per ogni lezione

Per Lessons.church, l'elenco mostra anche il **Livello** che ciascuna lezione userà, abbinato per nome al livello scelto per la lezione di partenza (se una lezione non ha quel livello, ne viene usato un altro e viene contrassegnato come **sostituito**). I fornitori le cui lezioni non prevedono un livello, come GO! Curriculum, pianificano le lezioni direttamente e la colonna Livello è nascosta.

## Mantenere solo una parte di ogni lezione {#keeping-only-part-of-every-lesson}

Se la tua classe usa le stesse parti di ogni lezione (ad esempio il video di apertura, il versetto da memorizzare e le domande sulla storia) e svolge il resto dal vivo, puoi salvare questa selezione una sola volta per ogni tipo di piano, invece di modificare ogni piano:

1. Apri il piano di una lezione pianificata, fai clic su **Modifica ordine del servizio** e fai clic su **Personalizza**
2. Elimina le sezioni che non usi, come faresti normalmente. Per mantenere un solo passaggio di una sezione, come il video del versetto da memorizzare, espandi quella sezione nei suoi passaggi ed elimina gli altri
3. Sotto l'ordine del servizio, fai clic su **Usa questo per ogni lezione in Elementari** (il collegamento riporta il nome del tuo tipo di piano)
4. Controlla l'elenco delle parti da mantenere. Lascia selezionato **Riduci anche le lezioni future già pianificate** per applicare la selezione alle lezioni già pianificate in questo tipo di piano (questo sostituisce il loro ordine del servizio)
5. Fai clic su **Salva**

Da quel momento in poi, ogni lezione pianificata in quel tipo di piano con **Pianifica lezione**, **Programmazione in blocco**, **Applica piano annuale** oppure **Associa lezione** (nell'ordine del servizio di un piano) arriva già ridotta alle stesse parti, così FreePlay riproduce sulla TV della classe solo quelle parti. Le parti vengono abbinate per nome, quindi una sezione leggermente rinominata ("Domande sulla storia biblica" invece di "Grandi domande sulla storia biblica") viene comunque trovata. Un passaggio all'interno di una sezione il cui nome cambia ogni settimana, come un video del versetto da memorizzare che prende il nome dal suo riferimento, viene mantenuto in base alla sua posizione nella sezione.

Quando una lezione non rientra nello schema (una parte manca, non ha un video o un'immagine in quella settimana, oppure è stata mantenuta in base alla posizione anziché al nome), quel piano viene comunque ridotto a ciò che è stato abbinato e viene segnalato: compare un avviso sotto il piano nell'elenco dei piani e in cima alla pagina del piano, e i responsabili del ministero ricevono una notifica. Controlla l'ordine del servizio di quel piano prima della domenica. L'avviso scompare quando modifichi l'ordine del servizio o fai clic su **Ignora**. Se nulla di una lezione corrisponde, la lezione viene lasciata intera e segnalata.

I piani che hanno già un ordine del servizio non vengono modificati quando vengono pianificati. Per cambiare la riduzione salvata, personalizza un altro piano e fai clic su **Sostituisci la riduzione salvata per Elementari** (anche in questo caso con il nome del tuo tipo di piano). Per interrompere la riduzione, apri la finestra **Modifica** del tipo di piano e fai clic su **Cancella** accanto a **Riduzione lezione**.

## Guide per i leader di GO! Curriculum {#go-curriculum-leader-guides}

Quando pianifichi una lezione di GO! Curriculum, l'ordine del servizio del piano viene costruito a partire dalla guida per il leader del **Gruppo grande** della lezione: ogni parte della guida diventa una sezione, e ogni passaggio al suo interno viene elencato con il proprio tipo (come dire, fare, suonare o nota) e il proprio testo. I passaggi che riproducono un video o altri contenuti multimediali portano con sé il file, così viene riprodotto in ordine. (Una lezione senza una guida per il Gruppo grande ripiega su un semplice elenco dei suoi file multimediali.)

Ogni serie che include materiale per piccoli gruppi inizia anche con una cartella **Guide per piccoli gruppi**. Aprila e scegli una lezione per pianificare la guida **Piccolo gruppo** di quella lezione, denominata come "Nome lezione - Piccolo gruppo" -- utile per un tipo di piano separato dedicato ai piccoli gruppi. Le guide per piccoli gruppi consistono per lo più in passaggi di discussione e di solito non hanno contenuti multimediali. Poiché la cartella compare per prima nell'elenco, la programmazione in blocco di una serie a partire da una delle sue lezioni non la include mai.
## Applicare un piano annuale {#apply-a-year-plan}

Se un editore di curriculum ha pubblicato un piano annuale su Lessons.church, puoi caricare l'intera sequenza su questo tipo di piano in un solo passaggio:

1. Fai clic su **Pianifica lezione → Applica piano annuale**
2. Scegli il piano annuale pubblicato
3. Se il piano è ancorato al calendario (ad esempio Ark Kids), scegli l'**anno di destinazione**. Gli studi di Pasqua e Natale cadono nelle date di quell'anno. Modifica la data della prima e dell'ultima lezione se stai pianificando solo una parte dell'anno
4. Se il piano non è ancorato al calendario, imposta la data della prima lezione (la settimana 1 cade in quella data; le settimane successive distano sette giorni l'una dall'altra) e quante settimane generare (12, 24, 44 o 52)
5. Se vuoi, copia le posizioni dei volontari dal piano precedente
6. Visualizza l'anteprima dell'elenco. Deseleziona le settimane che non vuoi -- le lezioni successive in quel periodo si spostano alla domenica libera successiva invece di lasciare un vuoto. Le date che hanno già un piano vengono saltate allo stesso modo per i piani ancorati al calendario
7. Salva. Ogni settimana diventa un piano di servizio che puoi modificare come al solito -- cambiare la lezione, i volontari o la data -- e FreePlay riprodurrà ciò che è presente nel piano di quella settimana

:::tip
**Pianifica in anticipo** -- Puoi pianificare più settimane di lezioni in una volta sola, così il tuo team può prepararsi per tempo. Usa l'elenco delle lezioni passate nella vista del piano per evitare di ripetere per errore contenuti già usati.
:::

## Personalizzare il contenuto della lezione {#customizing-lesson-content}

Una volta pianificata una lezione, puoi adattarla alla tua classe specifica: rimuovere le sezioni che non si applicano, nascondere i ruoli che la tua aula non usa oppure riordinare i contenuti per seguire il flusso che preferisci. Le personalizzazioni possono essere salvate solo per una classe oppure applicate a tutte le classi della tua chiesa.

Per istruzioni passo passo, consulta la guida [Personalizzare le lezioni](/docs/lessons-church/customization/customizing-lessons).

## Riprodurre le lezioni sulla TV della classe con FreePlay {#playing-lessons-on-a-classroom-tv-with-freeplay}

Pianificare una lezione in B1 Admin si abbina perfettamente a **[FreePlay](/docs/freeplay/)** -- il lettore multimediale gratuito di ChurchApps per le TV delle classi e i Fire Stick. Quando il piano è configurato, FreePlay può prelevare il contenuto della lezione direttamente da Lessons.church e riprodurlo a schermo intero in classe. L'insegnante controlla il ritmo con un telecomando della TV, passando da un video a una diapositiva man mano che la lezione procede.

In questo modo i tuoi volontari vedono il piano sui loro telefoni mentre il contenuto viene riprodotto sulla TV della sala -- nessuna configurazione separata, nessuna chiavetta USB, nessuna corsa dell'ultimo minuto.

[Scopri come collegare FreePlay a un fornitore di contenuti →](/docs/freeplay/content-providers/connecting-providers)

## Non trovi il tuo fornitore di curriculum? {#dont-see-your-curriculum-provider}

L'elenco dei fornitori disponibili è in crescita. Se la tua chiesa usa un fornitore di curriculum che non compare ancora in B1 Admin, contattaci e ci occuperemo di aggiungerlo.

Puoi copiare e inviare direttamente al tuo fornitore di curriculum il messaggio qui sotto -- una volta che ci contatteranno, configureremo l'integrazione:

---

> **Oggetto: Richiesta di integrazione con ChurchApps**
>
> Gentile Team [Fornitore di curriculum],
>
> Amiamo il vostro curriculum e lo usiamo ogni settimana con i nostri bambini. Usiamo anche ChurchApps per gestire i volontari e i piani di servizio, e usiamo FreePlay (freeplay.church) per riprodurre direttamente sulle TV delle nostre classi il contenuto delle lezioni. Per i nostri insegnanti è stato un vero cambiamento.
>
> Al momento dobbiamo gestire il vostro curriculum separatamente, ma se foste integrati con ChurchApps potremmo pianificare le vostre lezioni direttamente nei nostri piani di servizio e riprodurle con FreePlay sugli schermi delle nostre classi -- senza mai uscire dagli strumenti che già usiamo.
>
> ChurchApps collabora già con diversi fornitori di curriculum e il suo team è pronto a lavorare anche con voi. Potreste contattarli a **support@churchapps.org** per avviare la conversazione? Saremmo molto felici di vedere realizzato questo progetto!
>
> Grazie!

---

## Articoli correlati {#related-articles}

- [Piani di servizio](./plans.md)
- [Ordine del servizio](./service-order.md)
- [Personalizzare le lezioni](/docs/lessons-church/customization/customizing-lessons)
- [FreePlay -- Riprodurre le lezioni sulla TV di una classe](/docs/freeplay/content-providers/playing-content)
- [Guida alla pianificazione di Lessons.church](/docs/lessons-church/classrooms/scheduling-lessons)
- [Insegnare dall'app B1](/docs/lessons-church/presenting/b1-teacher-view)
- [Pagine delle classi, feed e gruppi B1](/docs/lessons-church/classrooms/sharing-and-feeds)

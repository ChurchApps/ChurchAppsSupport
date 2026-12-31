---
title: "Piani di servizio"
description: "Configura la pianificazione dei volontari in B1 Admin: crea piani di servizio per data, copia dalle settimane precedenti, assegna i membri del team alle posizioni e gestisci scadenze di iscrizione e promemoria."
---

# Piani di servizio

<div class="article-intro">

I piani di servizio organizzano chi serve e quando. Ogni piano è legato a una data e a un ministero specifici, rendendo facile coordinare i tuoi team di volontari settimana per settimana e assicurare che ogni servizio sia completamente coperto.

</div>

## Video di formazione {#training-video}

<YouTube id="_ekj0UR6H5g" title="Creare piani e pianificare i volontari in B1" next="Creare l'ordine del servizio e la libreria dei canti in B1" nextUrl="/docs/b1-admin/serving/service-order" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i tuoi [ministeri, team e tipi di piano](./ministries-and-teams.md) nell'area Servizio
- Assicurati che i volontari siano stati aggiunti alla tua [rubrica delle persone](../people/adding-people.md) e assegnati ai team

</div>

## Accedere ai piani {#accessing-plans}

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Servizio** e fai clic su **Piani**.
2. Seleziona una **scheda del ministero** in cima alla pagina.
3. Fai clic su un **tipo di piano** per vedere l'elenco dei piani di quel tipo. Usa **Prossimi** e **Passati** sopra l'elenco per passare dai piani futuri a quelli precedenti. **Prossimi** elenca i piani da oggi in avanti, dal più vicino, con i piani senza data alla fine. **Passati** elenca solo i piani precedenti, dal più recente.
4. Fai clic su un piano specifico per aprirlo.

Ogni pagina di piano mostra dei collegamenti per tornare al suo tipo di piano e a **Piani**, così puoi risalire senza usare il pulsante Indietro del browser.

Per passare al piano precedente o successivo, usa le frecce ai lati della data del servizio in cima alla pagina. Scorrono i piani dello stesso tipo in ordine di data del servizio e ti tengono nella stessa pagina: se sei sull'ordine del servizio o sulla pagina del team di servizio, la freccia apre la stessa pagina del piano vicino. Passa il mouse su una freccia per vedere a quale piano porta.

:::info
Per gestire i piani non serve l'accesso amministrativo completo. Un responsabile di un ministero può accedere a Servizio e creare, modificare e pianificare i piani di quel ministero senza bisogno dell'autorizzazione Modifica piani. Gli altri membri del ministero possono visualizzarne i piani ma non modificarli. Gli editor con il ruolo Modifica piani possono gestire i piani di tutti i ministeri.
:::

## Creare un piano {#creating-a-plan}

1. Dalla pagina del tipo di piano, fai clic su **Nuovo piano** in cima alla pagina. Si apre il modulo **Aggiungi un piano**.
2. Seleziona la **Data del servizio**. Il nome del piano inizia come la data e segue la data quando la cambi. Digita un nome tuo per sostituirlo; B1 poi lascia il nome invariato. Se la tua chiesa ha più di un campus, puoi anche scegliere il **Campus** del piano.
3. Se il tuo ministero ha dei [modelli](./plan-templates.md), puoi sceglierne uno in **Inizia da un modello** per compilare in un solo passaggio l'ordine del servizio, le posizioni e le note.
4. Altrimenti, se vuoi copiare da un piano precedente, usa **Copia dal piano precedente** per scegliere **Solo posizioni** oppure **Posizioni e assegnazioni**. Se non vuoi copiare, scegli **Niente**. Puoi anche selezionare **Copia ordine del servizio**. Quando copi da un piano precedente, il nuovo piano conserva anche le **Note**, la **Scadenza iscrizioni**, l'impostazione **Mostra i nomi dei volontari nella pagina di iscrizione** e l'impostazione di sostituzione automatica di quel piano, così non devi reinserirle ogni settimana. Puoi modificarle tutte nelle impostazioni del nuovo piano.
5. Per creare più piani in una volta mentre copi, scegli **Ripeti ogni** e la **Frequenza** (Giorno, Settimana o Mese), quindi inserisci il **Numero di piani** (fino a 12). Per il mese, **Il** ti permette di mantenere lo stesso giorno del mese oppure lo stesso giorno della settimana, come il secondo sabato. B1 elenca le date prima del salvataggio e crea un piano per ogni data, ciascuno copiato da quello precedente. Se il nome contiene la data del primo piano, ogni nuovo piano riceve la propria data nello stesso punto, scritta come l'hai scritta tu: "Easter Series, January 03, 2027" diventa "Easter Series, January 10, 2027". Un nome senza data viene copiato invariato.
6. Se vuoi, imposta la **Scadenza iscrizioni (ore prima del servizio)**. Un nuovo piano parte con la scadenza del piano precedente, che puoi modificare qui. Lascia il campo vuoto per nessuna scadenza. Vedi [Impostazioni del piano](#plan-settings) per capire come viene calcolata la scadenza.
7. Salva il piano. Ora puoi iniziare ad assegnare i membri del team e a costruire l'[ordine del servizio](./service-order.md).

:::tip
Le impostazioni di ripetizione sono disponibili solo quando stai copiando qualcosa dal piano precedente (posizioni, assegnazioni o ordine del servizio).
:::

## La pagina del piano {#the-plan-page}

Quando apri un piano, in cima compaiono il suo ministero e il tipo di piano, il nome e la data del servizio, con i pulsanti **Stampa** e **Modifica dettagli**. La pagina ti offre una panoramica dell'intero piano:

- I riquadri **Durata**, **Team di servizio** e **Risposte** mostrano la lunghezza dell'ordine del servizio, quante posizioni sono coperte (ad esempio, "10 su 13 coperte") e quanti volontari hanno accettato, sono in attesa o hanno rifiutato.
- **Ordine del servizio** mostra i primi elementi dell'[ordine del servizio](./service-order.md) con le rispettive durate. Fai clic su **Modifica ordine del servizio** per aprire l'ordine completo nella sua pagina.
- **Team di servizio** elenca ogni posizione per categoria, con i volontari assegnati e quanti ne servono ancora. Se qualcosa richiede attenzione, compare una riga come "1 conflitto · 3 non notificati" con un collegamento **Verifica**. Fai clic su **Gestisci il team di servizio** per aprire la pagina completa del team.
- **Orari** elenca gli orari del servizio e delle prove del piano. Vedi [Orari del servizio](#service-times).
- **Note** contiene le note per l'intero team. Fai clic su **Modifica**, scrivi le tue note e fai clic su **Salva note**.

Le pagine dell'ordine del servizio e del team di servizio hanno ciascuna un collegamento **Torna al piano** che ti riporta alla panoramica.

## Orari del servizio {#service-times}

Gli orari indicano a B1 quando si svolgono il servizio e le eventuali prove. Vengono usati per la scadenza delle iscrizioni, la [verifica del piano](./plan-validation.md), i promemoria per i volontari e gli orari effettivi nell'ordine del servizio.

1. Nella pagina del piano, fai clic su **Aggiungi orario** accanto a **Orari**.
2. Scegli il **Tipo**: **Servizio**, **Prova** oppure **Altro**.
3. Inserisci un **Nome visualizzato** (ad esempio, "Servizio domenicale" oppure "Prova").
4. Imposta l'**Orario di inizio** e l'**Orario di fine**.
5. Sotto **Team di servizio necessari**, seleziona le categorie di posizioni (ad esempio, Lode o Tecnica) che prestano servizio in quell'orario.
6. Fai clic su **Salva**.

Fai clic sul nome di un orario per modificarlo o eliminarlo.

## Assegnare i membri del team {#assigning-team-members}

1. Apri un piano e fai clic su **Gestisci il team di servizio**.
2. Fai clic su **Aggiungi posizione**. Nella finestra **Aggiungi una posizione**, scegli o digita un **Nome categoria** (ad esempio, Lode o Accoglienza), inserisci il **Nome** della posizione e il **Numero di volontari**, poi scegli un **Gruppo di volontari**. Per permettere a chiunque della chiesa di coprire la posizione (non solo ai membri di un team), lascia il **Gruppo di volontari** impostato su **Nessuno**. Seleziona **Consenti l'autoiscrizione** per permettere ai volontari di iscriversi autonomamente ai posti liberi, e aggiungi una **Descrizione** facoltativa che i volontari vedono quando sfogliano le opportunità di iscrizione. Fai clic su **Salva**.
3. Fai clic sul collegamento **Persone necessarie** accanto alla posizione (ad esempio, "2 persone necessarie").
4. Nella finestra **Assegna posizione**, fai clic sul nome di un membro del team per assegnarlo. In un team numeroso, digita nella casella **Cerca nel team** per filtrare l'elenco per nome; l'elenco scorre all'interno della finestra, così **Fatto** resta visibile. Se il Gruppo di volontari della posizione è impostato su **Nessuno**, cerca chiunque nella tua chiesa e fai clic sull'icona di aggiunta persona accanto al nome. Fai clic su **Fatto** quando hai finito.
5. I volontari assegnati compaiono accanto alla posizione. Un puntino verde sulla loro foto indica che hanno accettato, mentre un puntino rosso indica che hanno rifiutato. Un volontario che ha bloccato la data del piano mostra un badge rosso **Non disponibile** (vedi [Date di indisponibilità](#block-out-dates)). Quando un volontario accetta o rifiuta, i responsabili del ministero del piano ricevono una notifica. Se il volontario ha indicato un motivo del rifiuto, è incluso alla fine di quella notifica (ad esempio, "...Motivo: Fuori città").
6. Notifica i volontari dal pannello **Verifica** (vedi [Notificare i volontari](./plan-validation.md#notifying-volunteers)). Se il piano usa un [flusso di conferma](#plan-settings), la notifica avvia anche una scheda del flusso di lavoro che segue ogni richiesta fino a quando il volontario risponde.

Per modificare o rimuovere un'assegnazione, fai clic sul nome del volontario e poi su **Elimina** nella finestra **Modifica assegnazione**. Per modificare una posizione, fai clic sul suo nome; **Elimina** nella finestra **Modifica posizione** rimuove la posizione e annulla la pianificazione di chiunque vi fosse assegnato.

Ogni posizione mostra un'etichetta con il conteggio (ad esempio, "2/3", oppure "1/2 iscrizione" per le posizioni ad autoiscrizione), così puoi vedere a colpo d'occhio quanti posti sono coperti. In cima alla pagina del team di servizio, un riepilogo ("X posizioni su Y coperte") mostra la copertura complessiva del piano, insieme a quante ne servono ancora; diventa **Completamente coperto** quando ogni posizione è assegnata.

:::tip
Configura i tuoi [team di servizio](./ministries-and-teams.md#creating-serving-teams) prima di creare i piani. In questo modo avrai già un gruppo di volontari da cui attingere per le assegnazioni. Nell'elenco delle posizioni, il team da cui attinge una posizione è indicato tra parentesi dopo il nome della posizione.
:::

### Scegliere chi assegnare {#choosing-who-to-assign}

La finestra **Assegna posizione** ti aiuta a distribuire il carico tra il team:

- Sotto ogni nome, **Ultimo servizio** mostra la data in cui quella persona ha prestato servizio l'ultima volta in un piano precedente a questo (le assegnazioni rifiutate non contano). Chi non ha mai prestato servizio mostra **Non ha ancora servito**.
- Un badge **In servizio quel giorno** indica che la persona è già assegnata altrove nello stesso giorno. Passa il mouse sopra per vedere l'altra posizione e il piano.
- Un badge **Non disponibile** indica che la persona ha bloccato la data. Passa il mouse sopra per vedere le date.

L'elenco mette prima le persone libere, poi quelle già in servizio quel giorno, poi quelle non disponibili. All'interno di ogni gruppo, chi ha prestato servizio meno di recente compare per primo, lo stesso ordine usato dall'Assegnazione automatica. Puoi comunque scegliere chiunque nell'elenco, comprese le persone contrassegnate **In servizio quel giorno** o **Non disponibile**.

### Assegnazione automatica {#auto-assign}

Fai clic su **Assegna automaticamente** nella pagina del team di servizio per riempire ogni posto libero con il Gruppo di volontari della posizione. Le posizioni senza Gruppo di volontari vengono saltate. Per annullare i volontari appena aggiunti, fai clic su **Annulla assegnazione automatica**. Puoi anche riempire molti piani in una volta sola dalla [Panoramica dei piani](./plans-overview.md#auto-scheduling-from-the-overview).

### Preferenze di pianificazione {#scheduling-preferences}

Nella finestra **Assegna posizione**, fai clic sull'icona dei cursori accanto a un membro del team per impostare le sue **Preferenze di pianificazione**: **Massimo di volte al mese**, **Orari di servizio preferiti** e **Pianificazione per nucleo familiare** (pianifica il nucleo familiare insieme, oppure non nello stesso giorno). La [verifica del piano](./plan-validation.md) ti avvisa quando un'assegnazione va contro queste preferenze.

I volontari possono anche impostare le proprie preferenze dalla pagina **Piani** dell'app per i membri (vedi [Preferenze di pianificazione](../../b1-church/plans/viewing-plans.md#scheduling-preferences)). Entrambi i punti modificano le stesse preferenze.

### Date di indisponibilità {#block-out-dates}

I volontari di solito inseriscono le date in cui non possono prestare servizio nella pagina **Piani** dell'app per i membri. Per i volontari che non lo fanno, il personale può registrare le date di indisponibilità per loro nella pagina del team:

1. In **Servizio**, seleziona la scheda del ministero e fai clic sul nome del team nell'elenco **Team di servizio**.
2. Sotto i membri del team, la scheda **Date di indisponibilità** elenca le prossime date di indisponibilità di ciascun membro, con le date **Da** e **A**.
3. Fai clic su **Aggiungi indisponibilità**, scegli il **Membro del team**, imposta le date **Da** e **A** e fai clic su **Salva**.
4. Per rimuoverne una, fai clic sull'icona del cestino nella sua riga e conferma.

Aggiungere e rimuovere date di indisponibilità nella pagina del team richiede l'autorizzazione Modifica piani.

Quando un volontario ha bloccato la data di un piano, accanto al suo nome compare un badge rosso **Non disponibile** nell'elenco delle posizioni del team di servizio, nella finestra **Assegna posizione** e nella griglia della [Panoramica dei piani](./plans-overview.md). Passa il mouse sul badge per vedere le date bloccate. Anche il pannello [Verifica](./plan-validation.md#blockout-dates) segnala il conflitto.

### Copiare le posizioni in un piano vuoto {#copying-positions-into-an-empty-plan}

Se un piano non ha ancora posizioni e c'è un piano precedente dello stesso tipo, nella pagina del team di servizio compare un collegamento **Copia dal piano precedente**. Scegli **Solo posizioni** oppure **Posizioni e assegnazioni** per riempire il piano aperto con le posizioni (e i volontari) del piano precedente. La copia va nel piano corrente; non crea un secondo piano per la stessa data.

## Impostazioni del piano {#plan-settings}

Ogni piano ha delle impostazioni aggiuntive che puoi configurare facendo clic su **Modifica** accanto al piano nell'elenco del tipo di piano, oppure su **Modifica dettagli** in cima alla pagina del piano. Fai clic su **Fatto** (oppure sul nome del piano sopra il modulo) per tornare al piano. Lo stesso modulo ha un pulsante **Elimina** che elimina il piano, incluse le sue posizioni, le assegnazioni e l'ordine del servizio. Le impostazioni includono:

- **Scadenza iscrizioni (ore prima del servizio)** -- il numero di ore prima del servizio in cui si chiudono le iscrizioni dei volontari. Le ore vengono conteggiate a ritroso dal primo orario di **Servizio** del piano (le prove e gli altri orari vengono saltati, a meno che il piano non abbia nient'altro), quindi una scadenza di 2 ore per un servizio alle 10:00 chiude le iscrizioni alle 8:00 di quella mattina. Se il piano non ha orari, la scadenza viene conteggiata dalle 9:00 della data del servizio, nel fuso orario della tua chiesa. Una volta trascorsa, i volontari non possono né iscriversi né ritirarsi. Inserisci un numero negativo per tenere aperte le iscrizioni anche dopo l'inizio del servizio. Lascia il campo vuoto, o cancellalo, per nessuna scadenza.
- **Flusso di conferma** -- scegli un [flusso di lavoro di conferma delle assegnazioni di servizio](./workflows.md#serving-assignment-confirmations) per seguire via email e SMS le richieste di servizio di questo piano, finché ogni volontario non accetta o rifiuta. Quando **Notifichi** i volontari di un piano pubblicato, ogni nuova richiesta ottiene una propria scheda nella bacheca di quel flusso di lavoro, e una nota sopra il collegamento di notifica dice *"Le nuove richieste usano il flusso di conferma."* Lascia su **Usa le notifiche di assegnazione esistenti** per mantenere le notifiche abituali. Nell'elenco compaiono solo i flussi di conferma attivi; creane uno prima da **Servizio > Flussi di lavoro**.
- **Mostra i nomi dei volontari nella pagina di iscrizione** -- quando è selezionata, i volontari che hanno effettuato l'accesso possono vedere chi è già iscritto a ciascuna posizione nella pagina di iscrizione di B1.church. I nomi non vengono mai mostrati ai visitatori che non hanno effettuato l'accesso. Controlla anche se i volontari che coprono ogni elemento dell'ordine del servizio vengono stampati accanto a esso (vedi [Stampare i piani](#printing-plans)).
- **In bozza** -- nasconde le assegnazioni ai volontari finché non sei pronto a pubblicare il calendario. Mentre un piano è in bozza, il pannello **Verifica** nella pagina del team di servizio mostra un pulsante **Pubblica piano** (oppure **Pubblica e notifica** se i volontari non sono ancora stati notificati) che rende visibili le assegnazioni.
- **Sostituzione automatica in caso di rifiuto** -- quando è selezionata, se un volontario assegnato rifiuta la propria posizione, B1 contatta automaticamente la persona disponibile successiva nell'elenco del team e le chiede se può prestare servizio. Il processo continua nell'elenco finché qualcuno non accetta, mantenendo le posizioni coperte senza necessità di follow-up manuali.

:::tip
Nella pagina di iscrizione per i membri, le posizioni aperte di ogni piano sono elencate per categoria e poi per nome. I membri vedono tutte le settimane future con posizioni aperte, a meno che tu non attivi **Mostra solo la settimana successiva di ogni tipo di piano** in [Impostazioni > Iscrizione dei volontari](../settings/church-settings.md#volunteer-signup).
:::

## Quando un volontario è un bambino {#child-volunteers}

I genitori possono rispondere per un figlio che presta servizio. Quando pianifichi qualcuno con il ruolo familiare **Figlio**, il **Capofamiglia** e il **Coniuge** della sua famiglia ricevono anche le richieste di servizio, i programmi via email, gli SMS e i promemoria, con il nome del figlio all'inizio (ad esempio, "Per Emma: ..."). Il genitore può accettare o rifiutare, aggiungere date di indisponibilità e impostare le preferenze di pianificazione per il figlio nell'app B1. Quando rispondono, i responsabili sono informati di chi ha risposto, ad esempio "Sarah (per Emma) ha accettato".

Funziona anche se il figlio non ha email, telefono o accesso. Se un figlio e un genitore condividono un indirizzo email o un numero di telefono, quell'indirizzo o numero riceve un solo messaggio, non due. Perché questo funzioni, i ruoli familiari devono essere corretti; vedi [Gestione dei nuclei familiari](../people/adding-people.md#managing-households). Per ciò che vedono i genitori, vedi [Gestire il programma di tuo figlio](../../b1-church/plans/viewing-plans.md#your-childs-schedule).

## Promemoria per i volontari {#volunteer-reminders}

B1 può inviare automaticamente promemoria ai volontari prima dei servizi per cui sono programmati, così non devi rincorrere il team ogni settimana. I promemoria vanno a **tutti i programmati** -- sia a quelli che hanno confermato sia a quelli che non hanno ancora risposto. Fa eccezione una richiesta inviata tramite un [flusso di conferma](./workflows.md#serving-assignment-confirmations): quel volontario riceve i promemoria solo dopo aver accettato, poiché fino ad allora il flusso di lavoro si occupa dei solleciti. Ogni email di promemoria include la posizione (o le posizioni) del volontario, la data del servizio, le note del piano e il tuo messaggio personalizzato.

Tempistica e contenuto dei promemoria si impostano per **tipo di piano**, così ogni tipo di servizio può avere la propria programmazione.

1. Dall'area **Servizio**, seleziona il ministero che contiene il tipo di piano.
2. Nell'elenco **Tipi di piano**, fai clic su **Modifica** accanto al tipo di piano.
3. Espandi la sezione **Promemoria** e attiva **Invia promemoria per i piani di questo tipo**.
4. Sotto **Quando devono essere inviati i promemoria?**, scegli fino a tre tempistiche. Usa le scelte rapide (**7 giorni prima**, **3 giorni prima**, **2 giorni prima**, **1 giorno prima**, **Il giorno stesso**) oppure digita un qualsiasi numero di giorni fino a 14 nella casella **Altro** e fai clic su **Aggiungi**. Per un servizio domenicale, 6 giorni prima è il lunedì.
5. Imposta l'**Orario del giorno** in cui vengono inviati i promemoria.
6. Se vuoi, aggiungi un **Messaggio**. Lascialo vuoto per usare il testo predefinito del promemoria.
7. Sotto **Invia tramite**, scegli **Notifica push**, **Email** e, se la tua chiesa ha collegato un [fornitore di SMS](../settings/church-settings.md#texting), **SMS**.
8. Fai clic su **Salva promemoria**.

I promemoria sono disattivati per un tipo di piano finché non li attivi.

:::tip
I volontari che non hanno ancora confermato trovano i pulsanti **Accetta** e **Rifiuta** direttamente nell'email di promemoria, così possono rispondere senza accedere.
:::

### Promemoria via SMS {#text-reminders}

L'opzione **SMS** compare solo quando la tua chiesa ha collegato un fornitore di SMS. Gli SMS vengono inviati tramite il fornitore di SMS della tua chiesa, e ogni messaggio può comportare un costo per la chiesa. Un volontario riceve un promemoria via SMS solo se ha attivato **Messaggi di testo** nelle sue [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) e ha un numero di cellulare nel suo profilo. Un genitore che riceve i promemoria di un figlio ha bisogno di entrambi questi elementi nel proprio profilo. Il personale con il permesso di inviare SMS può attivare **Promemoria via SMS** per un volontario dalla [scheda](../people/adding-people.md#text-reminders) del volontario. Ogni SMS inizia con il nome della tua chiesa, è contenuto in un unico messaggio e termina con "Rispondi STOP per disiscriverti." Chi risponde STOP smette di ricevere SMS dalla tua chiesa. Perché le risposte STOP arrivino a B1, incolla l'**URL del webhook per i messaggi in arrivo (STOP)** dalle tue [impostazioni SMS](../settings/church-settings.md#texting) nel webhook dei messaggi in arrivo del tuo fornitore.

Per inviare subito un SMS a tutti i programmati in un intervallo di date, usa **Invia SMS ai volontari** nella [Panoramica dei piani](./plans-overview.md#texting-everyone-scheduled).

:::info
Ogni promemoria viene inviato una sola volta. I promemoria via SMS si aggiungono a quelli via notifica push ed email, non li sostituiscono.
:::

### Avvisi per i responsabili sulle lacune {#leader-gap-alerts}

La stessa sezione **Promemoria** può anche avvisare i responsabili del ministero quando un piano non è ancora completamente coperto.

1. Apri la sezione **Promemoria** del tipo di piano come sopra.
2. Attiva **Avvisa i responsabili del ministero sulle lacune di pianificazione**.
3. Inserisci quanti giorni prima del servizio deve partire l'avviso (da 0 a 14; il valore iniziale è 3).
4. Fai clic su **Salva promemoria**.

I responsabili del ministero del piano (i membri contrassegnati come responsabili del ministero) ricevono ciascuno una notifica push e un'email con l'elenco delle posizioni non coperte e delle persone che non hanno confermato, con un collegamento al piano. Non viene inviato nulla quando il piano è completamente pianificato, e ogni piano riceve l'avviso una sola volta. L'avviso parte all'**Orario del giorno** impostato per i promemoria (alle 9:00 se non lo cambi), e viene salvato separatamente dai promemoria per i volontari, così puoi usare l'uno senza l'altro.

## Associare gruppi a un tipo di piano {#associating-groups-with-a-plan-type}

Sotto l'elenco dei piani nella pagina del tipo di piano, la sezione **Gruppi associati** ti permette di decidere quali gruppi possono vedere i piani di questo tipo dal loro portale membri. È un modo rapido per mostrare i prossimi servizi ai team giusti senza concedere l'accesso amministrativo.

1. Nella pagina del tipo di piano, fai clic su **Gruppi associati** in cima alla pagina (oppure scorri fino a quella sezione).
2. Fai clic su **Aggiungi gruppo** e scegli un gruppo dal menu a discesa.
3. Nella colonna **Mostra**, scegli se i membri di quel gruppo devono vedere **Solo i piani passati**, **Solo i piani futuri** oppure **Piani passati e futuri** per questo tipo di piano.
4. Ripeti per associare altri gruppi, oppure fai clic sull'icona del cestino per rimuovere un gruppo.

:::info
Nel selettore compaiono solo i gruppi contrassegnati come **Standard**. I membri di un gruppo associato vedono automaticamente i piani di questo tipo nella pagina del gruppo nel portale membri di B1, limitati alla finestra temporale che hai selezionato.
:::

Se i piani sono lezioni di Lessons.church, i membri del gruppo associato vedono anche una scheda **La lezione di questa settimana** nella pagina del gruppo (riga finale, versetto e una domanda per i genitori). Associa qui un gruppo di genitori e imposta il filtro su **Solo i piani passati**, così la lezione di oggi viene inclusa. I team dei volontari di solito usano **Solo i piani futuri** oppure **Piani passati e futuri**.

## Stampare i piani {#printing-plans}

Puoi stampare un piano da distribuire al team. Apri il piano e fai clic su **Stampa** in cima alla pagina per generare una versione stampabile che include le assegnazioni e l'ordine del servizio. In cima alla stampa compaiono il logo della tua chiesa (il **Logo per sfondo chiaro** di [Sito web > Aspetto](../website/appearance.md), se ne hai caricato uno) con il nome della chiesa sotto, e il nome del piano, così i fogli sciolti si riconoscono facilmente. È utile da distribuire alle prove o da affiggere in un'area comune.

Quando il piano ha più di un orario del servizio, la stampa contiene una colonna degli orari per ogni servizio, intestata con il suo orario di inizio. Un elemento escluso da un servizio (vedi [Includere gli elementi in orari di servizio specifici](./service-order.md#including-items-in-specific-service-times)) mostra un trattino nella colonna di quel servizio.

Per dare ai tuoi musicisti gli spartiti nella stessa stampa, seleziona **Includi spartiti** in cima alla pagina di stampa. Ogni canto nell'ordine del servizio viene aggiunto in una pagina a sé dopo il piano, con titolo, artista, tonalità e sequenza, e con testo e accordi trasposti nella tonalità scelta per il canto nel piano. Solo i canti il cui arrangiamento ha un testo in B1 ricevono uno spartito. La casella compare solo quando il piano ha canti, e B1 Admin ricorda la tua scelta su quel browser.

La stampa omette tutto ciò che sarebbe vuoto. Se non ci sono volontari assegnati, non c'è un riquadro del team e l'ordine del servizio usa tutta la larghezza della pagina. Se nessun elemento ha una durata, la colonna **Durata** viene omessa, e se il piano non ha orari del servizio né durate, viene omessa anche la colonna **Orario**. Per eliminare la barra nera di intestazione **Ordine del servizio** con la data del servizio, deseleziona **Mostra intestazione Ordine del servizio** in cima alla pagina di stampa; B1 Admin ricorda la tua scelta in quel browser.

La pagina di stampa si apre in una nuova scheda del browser con i pulsanti **Stampa** e **Chiudi** in cima. **Stampa** apre la finestra di stampa del browser; quando finisci di stampare (o annulli), la scheda torna al piano.

### Stampare un piano di lezione {#printing-a-lesson-plan}

Quando il piano è collegato a una lezione di un fornitore di contenuti (vedi [Pianificare le lezioni](./scheduling-lessons.md)), **Stampa** apre invece un'**Anteprima di stampa** a schermo intero, perché una lezione si stampa meglio come copione che come scaletta. Usa le schede **Formato:** in cima per scegliere un layout:

- **Lessons.church** -- una scheda per ogni sezione della lezione, con il nome della sezione e l'elenco **Materiali:**, seguito da ogni riga e dai suoi contenuti multimediali.
- **Codice colore** -- una guida compatta per il responsabile. Il nome della lezione, il luogo e l'immagine aprono la pagina; dentro ogni sezione, le righe consecutive dello stesso tipo sono raggruppate sotto un'etichetta in grassetto come **DICI**, **FAI** o **RIPRODUCI**, così un insegnante trova a colpo d'occhio la prossima parte parlata.
- **Copione** -- la stessa intestazione seguita da ogni riga di ogni sezione in ordine, con lo stile del tipo di riga, per una lettura continua.
- **Ordine del servizio** -- la scaletta normale descritta sopra, con il riquadro del team, gli orari e le opzioni **Mostra l'intestazione Ordine del servizio** e **Includi spartiti**.

I formati per lezione includono solo le sezioni e le righe che hai mantenuto nel piano: tutto ciò che hai tolto modificando una [sezione di lezione](./service-order.md#editing-a-lesson-section) viene omesso anche dalla stampa. Fai clic su **Stampa** nella barra degli strumenti dell'anteprima per inviare il formato scelto alla stampante, oppure su **Chiudi** per tornare al piano.

:::info
I piani sono organizzati per ministero. Assicurati di essere sulla scheda del ministero corretta prima di creare o visualizzare i piani.
:::

## Passaggi successivi {#next-steps}

- Aggiungi ministeri, team di servizio e tipi di piano in [Ministeri, team e tipi di piano](./ministries-and-teams.md)
- Usa la [Panoramica dei piani](./plans-overview.md) per vedere tutte le assegnazioni future su più settimane in un'unica griglia, individuare le posizioni non coperte e assegnare i volontari direttamente dalla griglia
- Salva la struttura di un piano come [Modello di piano](./plan-templates.md) per applicarla ai piani futuri con un solo clic
- Completa il tuo [Ordine del servizio](./service-order.md) con canti, letture e altri elementi
- Aggiungi i [canti](./songs.md) dalla tua libreria direttamente all'ordine del servizio
- Usa le [Attività](./tasks.md) per assegnare ai membri del team le azioni di follow-up
- Mostra i contenuti della lezione in corso su una TV nell'atrio con la [Segnaletica digitale](./digital-signage.md)

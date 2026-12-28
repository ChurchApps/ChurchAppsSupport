---
title: "Importare dati"
description: "Porta in B1 Admin persone, gruppi, presenze e donazioni esistenti con lo strumento B1 Transfer, oppure esporta un backup dei dati in qualsiasi momento."
---

# Importare dati

<div class="article-intro">

Lo strumento B1 Transfer rende semplice portare i tuoi dati esistenti in B1, che tu stia partendo da zero con un foglio di calcolo, migrando da un'altra piattaforma di gestione della chiesa o importando registri di donazioni. Può anche essere usato per esportare o creare un backup dei tuoi dati in qualsiasi momento.

</div>

## Video di formazione

<YouTube id="5oxL7aHosrw" title="Importing Your People Database in B1" next="Searching People and Building Lists in B1" nextUrl="/docs/b1-admin/people/searching-people" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve un account attivo di B1 Admin con accesso alle **Impostazioni**.
- Prima di iniziare, esporta i tuoi dati dal sistema precedente e tienili pronti.
- Questo strumento è pensato per la migrazione iniziale dei dati. Se usi già B1 da tempo, reimportare potrebbe creare record duplicati.

</div>

## Accedere allo strumento di trasferimento

1. Accedi a **B1 Admin**.
2. Apri il [menu di navigazione rapida](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Impostazioni** e clicca su **Impostazioni**.
3. Clicca sul link **Importa/Esporta** sotto il nome della tua chiesa, in cima al menu Impostazioni a sinistra.
4. Si aprirà lo strumento **B1 Transfer** in una nuova scheda all'indirizzo [transfer.b1.church](https://transfer.b1.church).

Lo strumento di trasferimento ti guida attraverso quattro passaggi: Origine, Anteprima, Destinazione e Trasferimento.

---

## Passo 1 - Scegli l'origine

Seleziona da dove provengono i tuoi dati, oppure fai clic su **Rileva formato dal file** e lascia che lo strumento ne suggerisca uno.

- **Database B1** — Legge direttamente da una chiesa B1. Scegli **Hosted B1** o **Il mio server**, accedi, quindi fai clic su **Carica i dati di questa chiesa**. Vedi [Spostarsi tra Hosted B1 e il proprio server](#moving-servers).
- **Backup B1** — Il file `.sqlite` di un'esportazione di backup B1. Caricandolo nel **Database B1** vengono ripristinate le informazioni contenute nel backup, tranne le donazioni ricorrenti (vedi [Cosa contiene il backup](./exporting-data.md#b1-backup-contents)). Se il file è danneggiato o non è un backup B1, lo strumento lo segnala e non viene importato nulla. Per provare prima lo strumento, usa il link per scaricare una chiesa di esempio.
- **CSV / Excel personalizzato** — Qualsiasi file CSV o Excel contenente dati di persone. Dopo il caricamento, dovrai associare le colonne ai campi di B1 prima che l'importazione prosegua.
- **Zip di importazione B1** — Un file zip di CSV nel formato precedente di B1. Usalo per ripristinare un'esportazione fatta prima che i backup diventassero un unico file `.sqlite`, il 23 dicembre 2026. Questi zip non contengono note, campagne, impegni o donazioni ricorrenti.
- **Breeze** — Persone, tag (come gruppi), contributi e note.
- **Planning Center** — Persone, nuclei familiari e donazioni.
- **Tithe.ly** — Persone, transazioni e gruppi.
- **CCB / Pushpay**, **Elvanto**, **FellowshipOne**, **Realm**, **Servant Keeper**, **ACS**, **ShelbyNext**, **Subsplash** e **TouchPoint** — Persone e donazioni.

Puoi trascinare i file nell'area di caricamento oppure cliccare per cercarli. Per le altre piattaforme, scegli insieme i file delle persone e delle donazioni; non serve comprimerli prima. Se un file non può essere letto, lo strumento mostra l'errore invece di ricominciare da capo.

---

## Passo 1b - Associa i campi (solo per CSV / Excel personalizzato)

Se hai selezionato **CSV / Excel personalizzato**, dopo il caricamento del file lo strumento mostra una schermata di associazione dei campi prima di passare all'anteprima.

Ogni colonna del file è elencata insieme a un valore di esempio. Per ciascuna colonna, usa il menu a tendina per scegliere il campo B1 corrispondente. Lo strumento riconosce automaticamente i nomi di colonna comuni come "First Name", "Email" o "Zip Code", ma dovresti controllare ogni riga e correggere ciò che non ha riconosciuto.

I campi di B1 disponibili includono:

- Nome, Cognome, Secondo nome, Soprannome, Nome visualizzato, Titolo/Prefisso, Suffisso
- Email, Telefono di casa, Cellulare, Telefono di lavoro
- Indirizzo riga 1, Indirizzo riga 2, Città, Stato/Provincia, CAP
- Data di nascita, Anniversario, Sesso, Stato civile, Stato di appartenenza
- Ruolo nel nucleo familiare (Capofamiglia, Coniuge, Figlio), Classe
- Note per il cartellino — allergie e altre brevi note stampate sui cartellini con il nome, fino a 20 caratteri. Le note più lunghe vengono tagliate, e l'anteprima ti avvisa e mostra cosa resterà
- Nome della famiglia — le persone con lo stesso valore qui vengono inserite nello stesso nucleo familiare. Mappa questa colonna se vuoi che le famiglie restino unite; condividere un cognome non basta, e chi non ha un valore ottiene un nucleo familiare proprio
- Nome del gruppo — assegna la persona a un gruppo tramite il nome
- **Campo personalizzato (corrispondenza per nome)** — salva la colonna in uno dei [campi personalizzati delle persone](../settings/custom-fields.md) della tua chiesa. Compare una casella **Nome del campo B1**, precompilata con l'intestazione della colonna. Modificala con il nome del campo esattamente come appare in B1 (le maiuscole non contano).
- **Risposta a modulo (campo personalizzato)** — salva il valore di quella colonna come campo personalizzato collegato al record della persona. Se usi questa opzione, ti verrà chiesto di dare un nome al modulo.

Le date possono essere in formati comuni come `9/17/1994` e vengono convertite automaticamente. Per i campi personalizzati, i campi Sì/No accettano valori come Yes, No, Y, N, True, False, 1 e 0, mentre i campi a scelta multipla accettano sia il testo della scelta sia il suo valore.

:::info
Crea i campi personalizzati delle persone in B1 Admin (in un [pacchetto di personalizzazione](../settings/customizations.md)) prima di importare. Al termine dell'importazione, il passaggio **Campi personalizzati** elenca i nomi di colonna che non corrispondono a un campo di B1 e conta i valori che non rientrano nel tipo di campo. Quei valori vengono saltati, e il resto dell'importazione viene completato comunque.
:::

Le colonne che non vuoi importare possono essere impostate su **(Salta)**. Almeno uno dei campi nome (Nome o Cognome) deve essere associato prima di poter proseguire.

Clicca su **Conferma associazione e importa** per passare all'anteprima.

---

## Passo 2 - Anteprima dei dati

Dopo il caricamento, lo strumento mostra un'anteprima di tutto ciò che verrà importato. Usa le schede per controllare ciascun tipo di dato:

- **Persone** — Elencate per famiglia, con le foto se incluse.
- **Gruppi** — Organizzati per campus, servizio, orario e categoria.
- **Presenze** — Date delle sessioni, gruppi e numero di visite.
- **Donazioni** — Lotti, fondi, donatori e importi.
- **Moduli** — Nomi dei moduli e tipi di contenuto.

Sopra le schede, lo strumento conta le **Persone**, i **Nuclei familiari**, i **Gruppi**, le **Donazioni**, le **Presenze** e i **Moduli** che ha letto, ed esegue una serie di controlli. Una casella verde significa che nulla blocca il trasferimento; una casella gialla elenca i controlli che richiedono attenzione (ad esempio, donazioni il cui donatore non è nel file) e quante persone sembrano possibili duplicati l'una dell'altra. Un'offerta con un problema, come un importo mancante o importi dei fondi che non corrispondono al totale, viene indicata con importo, data, donatore, lotto e fondo così puoi trovarla. Se le donazioni provengono dal **Database B1**, correggile in B1 Admin e poi ricomincia dal primo passo. Indica anche le colonne che contengono dati che B1 non salverà, quindi conserva il file originale. Se il file contiene donazioni, **Riepilogo donazioni** mostra i totali per valuta così puoi confrontarli con il vecchio sistema.

Apri **Verifica e correggi i record** per risolvere i problemi senza modificare il file. Le modifiche qui valgono solo per questo trasferimento:

- **Trova una persona** cerca per nome, email o ID. Fai clic su **Possibili duplicati** per elencare solo le persone che sembrano essere qualcun altro nel file.
- Modifica **Nome**, **Cognome**, **Email** o **Chiave del nucleo familiare** di una persona (le persone con la stessa chiave vengono messe in un unico nucleo familiare), oppure fai clic su **Escludi** per lasciarle fuori. Escludere una persona lascia fuori anche le sue donazioni, presenze, appartenenze ai gruppi e moduli inviati.
- **Pulisci spaziatura di email e telefono** elimina gli spazi superflui e scrive in minuscolo gli indirizzi email.
- Se il file contiene campus, scegli un **Campus** e fai clic su **Mantieni solo le persone e i record collegati di questo campus** per trasferire un solo campus. Le donazioni anonime vengono escluse; le impostazioni condivise come i fondi restano.
- Per le donazioni il cui donatore non è nel file, scegli una persona sotto **Assegna tutte le donazioni per donatore mancante** per attribuire loro quelle donazioni.
- **Ripristina le modifiche di revisione** annulla tutto quanto sopra.

Per una chiesa molto grande, ogni scheda elenca solo l'inizio dei record. Tutti vengono comunque inclusi nel trasferimento.

Per verificare che i dati sopravvivano al trasferimento, fai clic su **Testa il backup B1**. Lo strumento scrive nel browser un file di backup B1, lo rilegge e segnala eventuali differenze nei conteggi o nei totali delle donazioni. Fai clic su **Scarica backup di prova** per conservare quel file.

Controlla attentamente prima di proseguire. Se qualcosa non va, clicca su **Ricomincia** e correggi il file di origine.

---

## Passo 3 - Scegli la destinazione

In **Dati da includere**, deseleziona ciò che non vuoi trasferire: **Persone e nuclei familiari**, **Gruppi e membri**, **Presenze**, **Donazioni** o **Moduli e invii**. Poi, in **Invia a**, seleziona dove vuoi che vadano i dati:

- **Database B1** — Importa direttamente in una chiesa B1, su Hosted B1 o sul tuo server. Dopo aver effettuato l'accesso, lo strumento controlla i record B1 attuali e mostra **Rivedi le modifiche a** il nome della tua chiesa (vedi [Rivedere le corrispondenze con persone esistenti](#reviewing-matches)), poi il conteggio finale dei record da aggiungere. Fai clic su **Avvia trasferimento** per confermare.
- **Backup B1** — Scarica i tuoi dati, foto incluse, come un unico file `.sqlite` che potrà essere ripristinato in seguito. Il file non è cifrato, quindi tienilo riservato. Vedi [Esportare dati](./exporting-data.md#full-data-export-from-settings).
- **Zip di esportazione Breeze** — Converte i tuoi dati nel formato Breeze.
- **Zip di Planning Center** — Converte i tuoi dati nel formato Planning Center.
- **File di esportazione Tithe.ly** e **File di esportazione CCB / Pushpay** — Converti i tuoi dati nel formato usato da questi sistemi.

Un'offerta suddivisa tra più fondi viene scritta come una riga per fondo nei file Breeze, Tithe.ly e CCB / Pushpay, ciascuna con l'importo di quel fondo.

### Rivedere le corrispondenze con persone esistenti {#reviewing-matches}

Quando importi nel **Database B1**, lo strumento confronta ogni persona in arrivo con le persone già presenti in B1 ed elenca le probabili corrispondenze in **Rivedi i possibili duplicati**. Ciascuna mostra la persona in arrivo e quella esistente affiancate (nome, email, telefoni, indirizzo, compleanno e nucleo familiare) e su cosa corrispondono. Un compleanno che non coincide è segnalato in arancione. Per ogni persona in arrivo, scegli:

- **Mantieni entrambe** (predefinito) — aggiunge la persona in arrivo come nuova.
- **Collega esistente** — usa la persona e il nucleo familiare B1 esistenti invece di crearne uno nuovo. Le sue donazioni, presenze e altri record vengono collegati a quella persona, e gli eventuali nuovi parenti e contatti per il ritiro nel file entrano nel nucleo familiare di quella persona. Se i parenti collegati si trovano in nuclei familiari B1 diversi, scegli quale usare.
- **Unisci i campi vuoti** — collega come **Collega esistente**, e inoltre compila il telefono, l'email o il compleanno della persona esistente dove B1 non ne ha. Nulla di già presente in B1 viene sovrascritto, e i valori dei campi personalizzati non vengono modificati.
- **Salta ed escludi i record collegati** — lascia fuori la persona, insieme alle sue donazioni e agli altri record.

**Collega tutte le corrispondenze univoche di nome e contatto** collega ogni persona il cui nome e recapiti coincidono con esattamente una persona B1. **Ripristina tutto** riporta **Mantieni entrambe** per tutti. Una riga sotto l'elenco riepiloga quante persone verranno collegate, aggiornate e saltate, e quante donazioni sono escluse. Se qualche persona verrà unita, seleziona **Applica gli aggiornamenti di profilo rivisti. Prima fai un backup di B1.** prima che **Avvia trasferimento** diventi disponibile.

:::warning
Copiare una chiesa su se stessa duplicherebbe tutto. Quando i dati provengono da una chiesa B1, lo strumento ti chiede di scegliere un altro server o un'altra chiesa come destinazione.
:::

---

## Passo 4 - Trasferimento {#step-4---run}

Lo strumento elabora il trasferimento e mostra l'avanzamento di ciascun passaggio:

- Campus, Servizi e Orari
- Persone
- Foto, e immagini di gruppi, ritiri e moduli
- Note
- Gruppi e membri dei gruppi
- Donazioni, Campagne e Impegni
- Presenze
- Moduli, Domande, Risposte e Invii dei moduli
- Campi personalizzati (quando hai associato delle colonne di campo personalizzato)
- Completamento del file oppure Compressione (quando la destinazione è un file)

Quando la destinazione è **Database B1**, la scheda di avanzamento si intitola **Avanzamento importazione** e termina con **Importazione completata!** (oppure **Importazione completata con errori**). Per le destinazioni in file, gli stessi messaggi dicono **Esportazione**.

:::info
Quando ripristini un **Backup B1** o uno **Zip di importazione B1**, i record che puntano a qualcosa non più presente nel file vengono saltati invece di interrompere l'importazione: appartenenze ai gruppi di persone o gruppi che non sono nel file, presenze per gruppi o persone eliminati, e collegamenti tra gruppi e orari di servizio eliminati. Le sessioni di presenza che non erano mai state collegate a un orario di servizio vengono comunque ripristinate. Allo stesso modo, durante l'esportazione una foto che non può essere scaricata o letta viene omessa, così il passaggio **Foto** prosegue.
:::

Dopo che un'importazione nel **Database B1** termina, **Verifica il trasferimento** confronta ciò che ora è in B1 con ciò che c'era prima e con ciò che hai selezionato. Fai clic su **Controlla i conteggi del database** per vedere il valore atteso e quello attuale per ogni tipo di record e i totali delle donazioni per valuta, anno, donatore, fondo, lotto e stato. Un risultato verde significa che conteggi, relazioni e totali delle donazioni coincidono; altrimenti controlla le differenze prima di modificare altro. **Scarica report dei conteggi** salva il confronto come file JSON; include gli ID dei record e i totali delle donazioni, quindi conservalo in modo riservato.

**Attività recente su questo browser** elenca fino a 20 trasferimenti recenti (formato, orario ed esito). È solo un registro: non può riprendere né annullare un'esecuzione.

Se un passaggio fallisce, il trasferimento si interrompe lì. Per un'importazione, il messaggio ti indica che alcuni record potrebbero essere stati salvati e quale batch controllare. Controlla quel batch in **Impostazioni > Batch** in B1 Admin e, se necessario, annullalo prima di eseguire di nuovo l'importazione. Altrimenti potresti importare persone o donazioni due volte. **Annulla importazione** viene anche proposto sullo schermo per i record che B1 ha confermato prima del fallimento.

:::warning
Non chiudere il browser mentre il trasferimento è in corso. Attendi finché tutti i passaggi non risultano completati.
:::

---

## Spostarsi tra Hosted B1 e il proprio server {#moving-servers}

Puoi spostare una chiesa da Hosted B1 a un server che gestisci tu, oppure viceversa:

1. In **Scegli un'origine dati**, fai clic su **Database B1** e scegli dove si trova ora la chiesa: **Hosted B1** o **Il mio server**.
2. Per il tuo server, inserisci il suo **indirizzo API**, di solito l'indirizzo del tuo sito B1 seguito da `/api`, e fai clic su **Connetti**. Il server deve usare HTTPS.
3. Accedi con il tuo account su quel server, poi fai clic su **Carica i dati di questa chiesa**.
4. Controlla l'anteprima e fai clic su **Continua verso la destinazione**.
5. Fai di nuovo clic su **Database B1**, scegli l'altro server e accedi lì. La chiesa deve già esistere su quel server.
6. Controlla la revisione, poi fai clic su **Avvia trasferimento**. Lascia la scheda aperta finché non termina.

Le foto delle persone e le immagini di gruppi, contatti di ritiro e moduli vengono copiate sul nuovo server. Accessi, ruoli, impostazioni di pagamento, carte salvate, pagine del sito, messaggi e piani non vengono spostati, e i donatori con donazioni ricorrenti devono configurarle di nuovo.

Se apri lo strumento dal tuo server, le scelte sono **Questo server**, **Hosted B1** e **Un altro server**.

---

## Preparare file da altre piattaforme {#preparing-files-from-other-platforms}

Esporta ciascun tipo di dati in CSV o Excel, poi scegli tutti i file insieme nel Passo 1. Le colonne possono essere in qualsiasi ordine, ma conserva la riga di intestazione e le colonne ID. Per importare le foto, aggiungi uno zip di immagini con il nome dell'ID di ciascuna persona.

| Piattaforma | Cosa esportare |
|---|---|
| Breeze | **People**, **Tags**, **Contributions** e **Notes**, dalla pagina di esportazione in **Impostazioni**. Mantieni i nomi dei file di Breeze, perché i tag vengono riconosciuti da quelli. |
| Planning Center | Una lista di persone (o tutti) in CSV, con le colonne **Person ID** e **Household**. Donazioni in CSV, con il **Person ID** del donatore. |
| Tithe.ly | Persone, e transazioni con le colonne nome, email, data, importo e fondo visibili. |
| CCB / Pushpay | Individui e il rapporto **Transaction Detail**, ciascuno con gli ID dell'individuo e della famiglia. Da Pushpay Giving, esporta le **Transactions** con i nomi e le email dei pagatori. |
| Elvanto | Un rapporto di persone con **Member ID** e le colonne della famiglia, e il rapporto **Transactions** sotto **Reports > Financial**. I loro donatori vengono abbinati per nome. |
| FellowshipOne | Rapporto **P9400** per le persone e **G1050** per le donazioni. |
| Realm | Una query personalizzata come **Individual List (.csv)** con **Individual Id** e **Family Id**, e il rapporto **Detailed Giving**. |
| Servant Keeper | Persone e contributi in Excel, con **Individual ID** in ciascuno e **Family ID** per le persone. Mantieni **Account Name**, **Pay Type** e **Batch Date** per i contributi. |
| ACS | **Advanced Export** per le persone, con **Individual ID** e **Family ID**, e il rapporto **Gift Detail Listing**. |
| ShelbyNext | **Export People to CSV** con l'opzione di campo **Full**, e le donazioni con **User Id**. |
| Subsplash | **Transactions** da **Giving**. I donatori vengono aggiunti da questo file. |
| TouchPoint | L'esportazione Excel standard per le persone, con **PeopleId** e **FamilyId**, e i dettagli dei donatori o i contributi. |
| ChurchTrac, Rock RMS, Shelby v5, Church Windows, PowerChurch e altri | Un foglio di persone, usando **CSV / Excel personalizzato**. ChurchTrac non include i nomi delle colonne, quindi aggiungi prima una riga di intestazione. |

Le donazioni vengono abbinate alle persone tramite ID, oppure tramite nome ed email quando manca l'ID. Un donatore con nome che non è nel file delle persone viene aggiunto. I pagamenti non riusciti, annullati e rimborsati vengono saltati. L'anteprima elenca tutto ciò che è stato escluso.

:::warning
Queste piattaforme ti permettono di scegliere quali colonne esportare e possono cambiarle in qualsiasi momento. Confronta il numero di persone e il **Riepilogo donazioni** nell'anteprima con il tuo vecchio sistema prima di trasferire.
:::

---

## Dopo l'importazione

Al termine del trasferimento, dedica qualche minuto a verificare i dati:

1. Consulta la pagina [Persone](../people/adding-people.md) e controlla a campione alcune schede.
2. Verifica che nomi, email, numeri di telefono e indirizzi siano stati importati correttamente.
3. Controlla che i collegamenti familiari siano integri. Il ruolo di ciascuna persona nella famiglia (Capofamiglia, Coniuge, Figlio o Altro) viene mantenuto quando la fonte lo prevede: un Backup B1, la colonna **householdRole** in uno Zip di importazione B1, **Family Role** in Breeze o Tithe.ly, **Family Position** in CCB / Pushpay, e la colonna che associ a **Ruolo nel nucleo familiare** in un file CSV / Excel personalizzato. Ruoli come "Head of Household", "Primary", "Wife" o "Son" vengono convertiti nel ruolo B1 corrispondente. Alle persone senza un ruolo nel file viene assegnato **Altro**, tranne che un bambino indicato come tale nell'esportazione resta un figlio; puoi cambiare il ruolo dalla famiglia della persona nella pagina [Persone](../people/adding-people.md#managing-households).
4. Controlla gruppi e registri delle offerte importati.

Se noti dei problemi, puoi modificare le singole schede dalla pagina Persone. Puoi anche eseguire di nuovo lo strumento di trasferimento per [esportare i tuoi dati](exporting-data.md) come backup.

Se l'importazione stessa è andata storta -- il file sbagliato, una colonna associata male, persone registrate due volte -- puoi annullare l'intera importazione entro 30 giorni. Ogni importazione nel **Database B1** viene registrata come lotto dal nome *Importazione da `<origine>` `<data>`* in **Impostazioni > Lotti** di B1 Admin; fai clic su **Annulla** per rimuovere tutto ciò che l'importazione ha creato, poi correggi il file ed esegui di nuovo l'importazione. I record modificati da qualcuno dopo l'importazione vengono lasciati al loro posto. Vedi [Lotti](../settings/batches.md).

Mentre i risultati di un'importazione sono ancora visualizzati, B1 Transfer offre anche un pulsante **Annulla importazione** che elimina i record creati dall'importazione, compresi quelli che nel frattempo hai modificato. Se l'importazione ha unito campi a persone esistenti, il pulsante dice **Annulla modifiche**; quei campi tornano ai valori precedenti solo se nessuno li ha cambiati da allora. Non annullare anche il lotto della stessa importazione in **Impostazioni > Lotti**. Se B1 non riesce a confermare che alcuni di essi sono stati eliminati, lo strumento indica quanti sono. Fai clic di nuovo su **Annulla importazione** per riprovare solo su quelli.

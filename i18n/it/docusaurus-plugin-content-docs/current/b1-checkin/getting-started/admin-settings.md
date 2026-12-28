---
title: "Impostazioni amministratore e PIN del chiosco"
sidebar_label: "Impostazioni amministratore"
description: "Apri le Impostazioni amministratore nascoste di un chiosco B1 Checkin, proteggile con un PIN, scegli le modalità Self Check-in, Check-in assistito o Check-out, registra una postazione gestita, esegui la diagnostica della postazione e disconnetti il tablet."
---

# Impostazioni amministratore e PIN del chiosco

<div class="article-intro">

Ogni tablet di B1 Church Checkin ha una schermata nascosta **Impostazioni amministratore** per il volontario o il membro dello staff che se ne occupa. Da lì scegli la modalità della postazione, cambi il culto o la stampante, testi la postazione, proteggi il chiosco con un PIN, scegli la fotocamera dello scanner, fai partire il tablet dallo scanner con la fotocamera, registri il tablet come postazione gestita o esci. Queste impostazioni risiedono sul tablet stesso, quindi ogni chiosco può essere configurato in modo diverso.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Accedi](./logging-in.md) al chiosco e seleziona la tua chiesa
- Conosci il PIN del chiosco -- non c'è modo di reimpostarlo dall'interno dell'app

</div>

## Aprire le impostazioni amministratore {#opening-admin-settings}

Le Impostazioni amministratore sono volutamente nascoste, così le famiglie che usano il chiosco non possono cambiarne la configurazione.

1. Tocca il **logo della chiesa** nell'intestazione **sette volte** in rapida successione. Fai una pausa di più di due secondi e il conteggio ricomincia da capo. Il gesto funziona solo dopo che è stata selezionata una chiesa.
2. Se è impostato un PIN del chiosco, compare la finestra **Inserisci PIN amministratore**. Digita il PIN sul tastierino numerico e tocca **OK**.
3. Si apre la schermata **Impostazioni amministratore**.

Tocca **Torna al chiosco** in basso per uscire. Il chiosco cancella eventuali famiglie in corso e torna alla schermata iniziale della sua modalità (la schermata di ricerca, o il tastierino di check-out su una postazione Check-out), oppure alla schermata dei servizi se non è ancora selezionato alcun servizio.

:::tip
Una volta selezionato un servizio, un piccolo indicatore di stato della stampante compare sul bordo destro dell'intestazione. Toccandolo si apre direttamente le [impostazioni della stampante](./printer-setup.md); se è impostato un PIN, prima compare la richiesta del PIN. Vedi [Stato della stampante nell'intestazione](./printer-setup.md#the-printer-status-dot).
:::

## Le opzioni delle impostazioni amministratore {#the-admin-settings-options}

La schermata ha due parti: **Modalità postazione** in alto e **Impostazioni dispositivo** sotto.

| Opzione | Cosa fa |
|---|---|
| **Modalità postazione** | Scegli **Self Check-in**, **Check-in assistito** o **Check-out**. Vedi [Modalità postazione](#self-service-and-manned-stations). |
| **Cambia culto** | Torna alla [schermata dei culti](../check-in/selecting-service.md) per scegliere un culto diverso per questo chiosco. |
| **Cambia stampante** | Apre le [impostazioni della stampante](./printer-setup.md) per cercare, selezionare e provare una stampante di etichette. |
| **Diagnostica postazione** | Verifica la connessione, il culto, la fotocamera e la stampante. Vedi [Diagnostica della postazione](#station-diagnostics). |
| **Imposta PIN amministratore** / **Cambia PIN amministratore** | Crea o cambia il PIN che protegge le Impostazioni amministratore. Vedi [Proteggere il chiosco con un PIN](#protecting-the-kiosk-with-a-pin). |
| **Fotocamera scanner** | Mostra **Anteriore** o **Posteriore**. Tocca per cambiare quale fotocamera aprono gli scanner di codici. La fotocamera anteriore è quella predefinita, per un tablet rivolto verso la famiglia. |
| **Avvia con lo scanner** | Interruttore. Apre lo scanner con la fotocamera invece del tastierino, e vi torna dopo ogni check-in. Non mostrato in modalità Check-out. Vedi [Avviare con lo scanner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Registra postazione** | Trasforma questo tablet in una postazione gestita con un proprio accesso al dispositivo. Mostrato solo finché il tablet non è registrato. Vedi [Registrare una postazione gestita](#registering-a-managed-station). |
| **Server** | Mostra **Standard server**, oppure l'indirizzo del server B1 della tua chiesa. Cambialo solo se la tua chiesa gestisce un proprio server; il cambio disconnette il tablet. Vedi [Usare il proprio server B1](./logging-in.md#using-your-own-b1-server). |
| **Esci** | Disconnette il tablet. Vedi [Uscire](#logging-out). |

Il numero di versione dell'app è mostrato in fondo alla schermata. Tienilo a portata di mano se contatti il supporto.

:::info
L'opzione **Avviso di emergenza** non è più sul chiosco. Il personale ora invia avvisi di emergenza e chiamate ai genitori da [Check-in in tempo reale](../../b1-admin/attendance/live-check-in.md) in B1 Admin.
:::

## Proteggere il chiosco con un PIN {#protecting-the-kiosk-with-a-pin}

Il chiosco chiede un PIN durante la configurazione: subito dopo che [selezioni la tua chiesa](./logging-in.md#selecting-your-church), e ogni volta che l'app si avvia su un tablet senza PIN, la schermata **Imposta PIN amministratore** chiede di *Creare un PIN di 4-6 cifre per proteggere le impostazioni amministratore* prima che si apra la schermata dei servizi.

### Impostare un PIN {#setting-a-pin}

1. Nella schermata **Imposta PIN amministratore** (oppure in Impostazioni amministratore, **Imposta PIN amministratore**), digita **da 4 a 6 cifre** sul tastierino numerico sotto **Inserisci un PIN**. I sei cerchi sopra il tastierino si riempiono mentre digiti; gli ultimi due sono tratteggiati perché sono facoltativi. Tocca **Continua**. Un PIN più corto di quattro cifre mostra **Il PIN deve avere almeno 4 cifre**.
2. Sotto **Conferma il tuo PIN**, digita di nuovo le stesse cifre e tocca **Conferma il tuo PIN**. Se i due inserimenti non coincidono, l'app mostra **I PIN non corrispondono. Riprova.** e cancella il secondo inserimento.

Il PIN entra in vigore subito. Da ora in poi il gesto dei sette tocchi e l'indicatore della stampante nell'intestazione chiederanno il PIN.

### Cambiare il PIN {#changing-the-pin}

1. Apri le Impostazioni amministratore (inserendo il PIN attuale) e tocca **Cambia PIN amministratore**.
2. Inserisci il **PIN attuale** e tocca **OK**.
3. Inserisci il **nuovo PIN** e tocca **Continua**, poi confermalo.

### PIN errato e blocco {#wrong-pin-and-lockout}

Ogni inserimento errato mostra **PIN non corretto. Riprova.** con il numero di tentativi rimasti. Dopo **tre** tentativi errati il tastierino si blocca per **30 secondi** con un conto alla rovescia e il messaggio **Troppi tentativi falliti. Attendi.** Il conteggio si azzera quando il blocco termina o quando viene inserito un PIN corretto.

:::warning
Non esiste un'opzione "PIN dimenticato". Il PIN è memorizzato solo sul tablet, quindi se nessuno lo ricorda l'unico modo per tornare nelle Impostazioni amministratore è cancellare i dati dell'app oppure disinstallarla e reinstallarla, poi [accedere](./logging-in.md) e configurare di nuovo il chiosco. Annota il PIN in un punto che il tuo team di check-in possa trovare.
:::

### Rimuovere il PIN {#removing-the-pin}

Il PIN non può essere rimosso da solo. [Uscire](#logging-out) cancella il PIN insieme alla selezione della chiesa; dopo aver effettuato di nuovo l'accesso e scelto la chiesa, il chiosco chiede un nuovo PIN.

## Modalità postazione {#self-service-and-manned-stations}

Sotto **Modalità postazione**, tocca una delle tre modalità. La scelta vale solo per questo tablet e viene ricordata dopo i riavvii.

| Modalità | Mostrata sul tablet come | Cosa fa la postazione |
|---|---|---|
| **Self Check-in** | *Le famiglie fanno il check-in da sole e stampano le etichette.* | Il default. Le famiglie cercano o scansionano, scelgono le aule e stampano le proprie etichette. Su questa postazione non c'è check-out. |
| **Check-in assistito** | *Aiuta le famiglie, gestisce gli arrivi in attesa e gestisce i ritiri.* | Per un banco presidiato da un volontario. Aggiunge gli strumenti di check-out, la modifica dei profili e la lista d'attesa (vedi sotto). |
| **Check-out** | *Verifica i ritiri e torna al tastierino del codice.* | Un banco solo per i ritiri. La postazione si apre sul tastierino del codice di [check-out](../check-in/checking-out.md) invece che sulla schermata di ricerca e vi torna dopo ogni ritiro. Non può fare il check-in di nessuno. |

**Check-in assistito** aggiunge questi strumenti:

- Un pulsante **Check out** nella [schermata di ricerca](../check-in/looking-up-members.md), che apre il [flusso di check-out](../check-in/checking-out.md) con inserimento del codice di sicurezza, scansione e ricerca per nome o telefono.
- Un'**icona a matita** su ogni scheda dei membri del nucleo familiare per [modificare il profilo della persona](../check-in/household-review.md#editing-a-profile-manned-stations) -- nome, data di nascita, cellulare, email e note del cartellino. Le postazioni registrate non mostrano la matita.
- **Ristampa etichette** nella schermata di check-out.
- **Elenco arrivi**, una lista d'attesa per le famiglie che arrivano mentre il chiosco non riesce a raggiungere il server. Vedi [Tenere una lista d'attesa durante un'interruzione](./troubleshooting.md#keeping-a-waiting-list-during-an-outage).

Una postazione **Check-out** ha anche check-out, ristampa, scansione e ricerca per nome. Poiché non fa mai il check-in di nessuno, ignora la finestra di check-in del culto e si apre anche quando tutte le finestre di check-in degli orari di culto sono chiuse.

:::tip
Una configurazione comune prevede uno o due chioschi Self Check-in nell'atrio, una postazione di check-in assistito al banco dei bambini per domande ed etichette smarrite, e una postazione Check-out vicino alle porte delle aule al momento del ritiro.
:::

Una volta che un tablet è [registrato](#registering-a-managed-station), la sua modalità è gestita da B1 Admin e le opzioni di modalità sul tablet sono disattivate (in grigio). La schermata mostra **Gestito in B1Admin** e il nome della postazione.

## Diagnostica della postazione {#station-diagnostics}

Tocca **Diagnostica postazione** per verificare la postazione prima di aprire il check-in. La schermata controlla:

- **API Membership** e **API Attendance** -- **Connesso**, oppure **Controlla connessione o permessi** se il tablet non riesce a raggiungere il server o l'account non ha accesso. Tocca **Esegui di nuovo i controlli** per ripeterli.
- **Culto** -- i nomi degli orari del culto selezionato, oppure **Seleziona un culto**.
- **Fotocamera** -- tocca **Prova fotocamera** per aprire un'anteprima con la fotocamera dello scanner selezionata. Riporta **Anteprima aperta**, **Permesso negato** oppure **Fotocamera non disponibile**.
- **Stampante etichette** -- il modello di stampante selezionato, oppure **Nessuna stampante selezionata**. Tocca **Stampa etichetta di prova** per stampare una breve etichetta di prova, poi controlla l'etichetta stessa: **Driver confermato · controlla l'etichetta** significa che la stampante l'ha accettata. In un browser web questa riga riporta **Richiede l'app nativa**.

## Registrare una postazione gestita {#registering-a-managed-station}

Per impostazione predefinita un chiosco resta connesso con l'account dello staff che ha effettuato l'accesso, e può fare tutto ciò che i permessi di quell'account consentono. Registrare il tablet sostituisce quell'accesso con un accesso di dispositivo proprio, che può svolgere solo le attività del chiosco consentite dalla sua modalità. Le postazioni registrate si elencano, si rinominano, cambiano modalità e si revocano dalla scheda **Postazioni** di [Check-in in tempo reale](../../b1-admin/attendance/live-check-in.md#stations) in B1 Admin.

L'account con cui si accede al chiosco deve avere il permesso **Modifica impostazioni chiesa** per registrare una postazione.

1. Termina eventuali check-in in corso e svuota la lista d'attesa.
2. In **Modalità postazione**, scegli la modalità che questa postazione deve usare.
3. Tocca **Registra postazione**.
4. Digita un **Nome postazione** (fino a 60 caratteri), ad esempio "Check-out nido", e tocca **Registra dispositivo**.

Il chiosco sostituisce l'accesso dello staff con quello della postazione e torna alla sua schermata iniziale. Se la registrazione non riesce, mostra **Registrazione non riuscita. Controlla la connessione e il permesso Modifica impostazioni.**

Dopo la registrazione:

- L'app nativa mantiene la registrazione tra i riavvii e accede automaticamente con essa. In un browser web la registrazione dura solo fino al ricaricamento della pagina.
- La postazione verifica con il server circa ogni 15 secondi. Quando qualcuno cambia la sua modalità in B1 Admin, la postazione cancella la famiglia sullo schermo e passa alla schermata iniziale della nuova modalità. Quando la postazione viene revocata, si disconnette e torna alla schermata di accesso.
- La postazione può comunque cercare famiglie, farne il check-in, aggiungere ospiti e registrare i ritiri secondo la sua modalità, ma non può modificare i profili.
- Se si accede di nuovo sul tablet con un account dello staff, la registrazione della postazione viene rimossa dal tablet. Revoca la vecchia registrazione in B1 Admin perché non resti elencata.

:::warning
Disconnettersi da un tablet registrato non revoca la sua registrazione sul server. Quando dismetti o sostituisci un tablet, revocalo dalla scheda **Postazioni** di Check-in in tempo reale.
:::

## Avviare con lo scanner {#starting-on-the-scanner}

Attiva **Avvia con lo scanner** su una postazione dove la maggior parte delle famiglie [fa il check-in dal telefono](../../b1-church/checkin/self-checkin.md) e ha solo bisogno di stampare le etichette. La schermata di ricerca si apre direttamente sullo scanner con la fotocamera e vi resta dopo la stampa delle etichette di ogni famiglia. I dettagli sono in [Scansionare un codice di check-in dal telefono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Uscire {#logging-out}

1. Apri le Impostazioni amministratore e tocca **Esci**.
2. Una finestra chiede **Sei sicuro di voler uscire?** e avvisa: *Uscendo cancelli le liste d'attesa di questa postazione per tutti i culti. Completa prima eventuali check-in in sospeso.* Tocca **Esci** per confermare oppure **Annulla** per restare connesso.

Uscire rimuove l'accesso salvato (o la registrazione della postazione), la selezione della chiesa, il PIN del chiosco e qualsiasi lista d'attesa, reimposta la modalità della postazione su **Self Check-in** e riporta alla [schermata di accesso](./logging-in.md). Le impostazioni della stampante, **Fotocamera scanner**, **Avvia con lo scanner** e **Server** restano sul tablet, quindi dopo il nuovo accesso non devi configurare di nuovo la stampante.

:::warning
Esci solo quando devi cambiare account o chiesa. Un chiosco disconnesso richiede l'email dell'account, la password e l'eventuale codice a due fattori prima di poter registrare qualcuno.
:::

## Cosa viene memorizzato sul tablet {#what-is-stored-on-the-tablet}

| Elemento | Dove viene impostato | Cancellato da |
|---|---|---|
| Token di accesso (non la tua password), o la registrazione della postazione | [Accesso](./logging-in.md) o **Registra postazione** | Uscire |
| Chiesa selezionata e il suo logo | Selezione della chiesa | Uscire |
| PIN del chiosco e blocco | Impostazioni amministratore | Uscire |
| Modalità postazione | Impostazioni amministratore (o B1 Admin per una postazione registrata) | Uscire, che la reimposta a Self Check-in |
| Lista d'attesa (solo le ultime quattro cifre del telefono, per un massimo di due ore) | Elenco arrivi su una postazione di check-in assistito | Rimozione di ogni voce, scadenza o Uscire |
| Stampante selezionata | [Impostazioni della stampante](./printer-setup.md) | Scegliere **Nessuna stampante** |
| Fotocamera scanner, Avvia con lo scanner | Impostazioni amministratore | Cambiare l'impostazione |
| Indirizzo del server, se la tua chiesa ne gestisce uno proprio | Schermata di accesso o Impostazioni amministratore | **Usa il server standard** |
| Modelli di etichetta in cache e tema del chiosco | Scaricati automaticamente | Aggiornati a ogni caricamento |

## Articoli correlati {#related-articles}

- [Accedere](./logging-in.md) -- accedere e selezionare una chiesa
- [Configurazione della stampante](./printer-setup.md) -- scegliere e provare una stampante di etichette
- [Check-out e sicurezza dei bambini](../check-in/checking-out.md) -- gli strumenti delle postazioni di check-in assistito e Check-out
- [Check-in in tempo reale](../../b1-admin/attendance/live-check-in.md) -- supervisione delle aule e gestione delle postazioni registrate in B1 Admin
- [Schermo del kiosk, schermata di inattività e lingua](./kiosk-display.md) -- le impostazioni valide per tutta la chiesa che questo chiosco rispetta

---
title: "Risoluzione dei problemi e comportamento offline"
sidebar_label: "Risoluzione dei problemi"
description: "Risolvi i problemi comuni del chiosco B1 Checkin: nessun culto, ricerche non riuscite, etichette che non si stampano, accesso alla fotocamera, PIN dimenticati e cosa il chiosco può e non può fare senza internet."
---

# Risoluzione dei problemi e comportamento offline

<div class="article-intro">

La maggior parte dei problemi del chiosco dipende da una di tre cause: il tablet ha perso la connessione internet, la stampante non è raggiungibile, oppure in B1 Admin manca ancora qualche impostazione. Questa pagina elenca i messaggi che mostra il chiosco, cosa significa ciascuno e cosa fare.

</div>

## Il chiosco ha bisogno di una connessione internet {#the-kiosk-needs-an-internet-connection}

B1 Church Checkin comunica con i server di ChurchApps per ogni passaggio: caricare i culti, cercare le famiglie, salvare i check-in e registrare i ritiri. **Non** accoda i check-in quando è offline. Se il Wi-Fi cade durante un culto, le famiglie non possono fare il check-in finché non torna, e tutto ciò che hanno toccato durante l'interruzione non viene registrato. Una postazione di check-in assistito può tenere una [lista d'attesa](#keeping-a-waiting-list-during-an-outage), così il personale sa chi far entrare quando la connessione torna.

Il chiosco mostra **Sei a posto!** e stampa le etichette solo dopo che il server conferma il check-in, così una famiglia non se ne va mai con etichette per un check-in non salvato.

Ciò che il chiosco conserva sul tablet per poter ripartire senza problemi:

- Il **token di accesso**, la chiesa selezionata, la stampante, il PIN e le impostazioni della postazione, così si riavvia senza chiedere nulla.
- Le impostazioni del **logo, dei colori e della schermata di inattività** della chiesa, così continua ad apparire corretto mentre si riconnette.
- I **modelli di etichetta** scaricati più di recente, così le etichette si stampano ancora con il tuo design se il download del modello fallisce in un dato caricamento.

Se il tablet si avvia senza connessione, la schermata di avvio non può accedere e ripiega sulla schermata di accesso. Ripristina la connessione e riapri l'app invece di digitare di nuovo la password; l'accesso salvato è ancora sul tablet.

### Tenere una lista d'attesa durante un'interruzione {#keeping-a-waiting-list-during-an-outage}

Su una postazione di [check-in assistito](./admin-settings.md#self-service-and-manned-stations), la schermata di ricerca ha un pulsante **Elenco arrivi** che mostra anche se il chiosco riesce a raggiungere il server. Quando il chiosco non riesce a raggiungere il server, il pulsante riporta **Offline**; quando il server risponde di nuovo, riporta **Connesso**. Quando ci sono famiglie in attesa mostra il conteggio, ad esempio **Offline · 3 in attesa**.

1. Tieni aperto il tablet con l'accesso effettuato e tieni i bambini con i rispettivi tutori.
2. Tocca **Elenco arrivi**. Si apre la finestra **In attesa di check-in**.
3. Digita le **ultime quattro cifre del telefono** di ogni famiglia che arriva e tocca **Aggiungi alla lista d'attesa**. La lista mostra l'orario di ogni voce e l'orario in cui scade.
4. Quando il chiosco mostra **Connesso**, tocca **Cerca** su una voce. Il chiosco esegue una ricerca telefonica con quelle cifre. Verifica di avere il nucleo familiare giusto e se qualcuno è già registrato, poi fai il check-in come al solito.
5. Tocca **Rimuovi** sulla voce quando la famiglia è stata registrata.

La lista d'attesa è solo un promemoria. Non registra nessun check-in, non stampa etichette o codici di ritiro, né consente il check-out. Memorizza solo le ultime quattro cifre del telefono, su questo tablet, per un massimo di due ore, e contiene fino a 50 voci. Più famiglie possono avere le stesse ultime quattro cifre, quindi conferma sempre il nucleo. Se la lista non può essere salvata, la finestra dice **Impossibile aggiornare la lista. Controlla la memoria del dispositivo o usa una lista cartacea.**

Se la postazione si riavvia, riconnettiti, accedi sullo stesso tablet con lo stesso account dello staff e seleziona la chiesa. Nella schermata dei servizi, un servizio con voci mostra **Riprendi lista d'attesa** con il conteggio; sceglilo e apri di nuovo l'**Elenco arrivi**. Uscire cancella la lista d'attesa per ogni servizio, quindi completala prima. Passare la postazione a Self Check-in nasconde la lista.

## Messaggi di avvio {#startup-messages}

La schermata di avvio indica cosa sta facendo: **Inizializzazione...**, **Controllo aggiornamenti...**, **Download dell'aggiornamento...**, **Accesso in corso...** e **Caricamento dei dati della chiesa...**.

- L'app controlla un aggiornamento over-the-air a ogni avvio e lo installa prima di proseguire. Se il controllo fallisce (ad esempio per mancanza di connessione), continua con la versione già installata.
- Se il tablet si avvia prima che il Wi-Fi sia pronto, mostra **Impossibile connettersi. Nuovo tentativo...** e riprova ogni 5 secondi. Mantiene il suo accesso e la configurazione della postazione, quindi non devi fare altro che attendere.
- Se l'accesso salvato non è più valido, il chiosco torna alla [schermata di accesso](./logging-in.md).

## Messaggi sul chiosco e cosa fare {#messages-on-the-kiosk-and-what-to-do}

| Messaggio | Dove | Causa e rimedio |
|---|---|---|
| **Nessun accesso al check-in** | Selezione della chiesa | L'account non ha una chiesa in cui possiede l'autorizzazione **Checkin** o **Modifica presenze**. Chiedi a un amministratore di aggiungerla in **Impostazioni > Ruoli** -- vedi [Account del chiosco di check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Tocca **Esci** e accedi di nuovo una volta aggiunta. |
| **Impossibile caricare i culti.** | Schermata dei culti | Il tablet non riesce a raggiungere il server. Controlla il Wi-Fi e tocca **Riprova**. |
| **Nessun culto ancora configurato** | Schermata dei culti | In B1 Admin non esiste alcun culto. Vedi la [guida alla configurazione delle presenze](../../b1-admin/attendance/setup.md). |
| **Il check-in per questo culto si apre ...** / **Il check-in non è aperto per questo culto in questo momento.** | Schermata dei culti | Ogni orario di culto ha una [pianificazione del check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) e tutte le finestre sono chiuse. Attendi, scegli un altro culto, oppure chiedi a un amministratore di allargare la finestra. Assicurati che l'orologio e il fuso orario del tablet siano corretti. |
| **Impossibile completare la ricerca. Riprova.** | Ricerca | La richiesta di ricerca non è riuscita. Controlla la connessione e tocca **Riprova**. |
| **Nessuna corrispondenza trovata** | Ricerca | Nessuna persona corrisponde alle cifre o alle lettere digitate. Prova l'altra modalità di ricerca, oppure aggiungi la famiglia in B1 Admin. I visitatori alla prima volta possono usare [Registrati come ospite](../check-in/looking-up-members.md#registering-as-a-guest), se è attivo. |
| **Nessun membro del nucleo familiare trovato** | Nucleo familiare | Il nucleo familiare della persona è caricato vuoto. Controlla il nucleo familiare della persona in B1 Admin. |
| **Nessun gruppo disponibile per questo orario** | Selezione del gruppo | Nessun gruppo è collegato a quell'orario di culto. Vedi la [configurazione delle presenze](../../b1-admin/attendance/setup.md). |
| **Impossibile fare il check-in adesso** | Check-in completato | Un'aula è piena, chiusa, senza abbastanza volontari, oppure la sua finestra è chiusa. Tocca **Cambia aule** e sceglinene un'altra. Vedi [Aule piene e rapporti con i volontari](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Check-in non confermato** | Check-in completato | Il chiosco non è riuscito a confermare il check-in con il server, di solito perché la connessione è caduta. Nessuna etichetta viene stampata. Tieni i bambini con la famiglia, tocca **Torna alla ricerca**, cerca di nuovo la famiglia e controlla se qualcuno mostra già **Già registrato** prima di fare di nuovo il check-in. Vedi [Se qualcosa va storto](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Etichette da controllare** | Dopo il check-in, la ristampa o la stampa di prova | Il check-in è stato salvato, ma le etichette non sono state inviate alla stampante. Controlla la stampante, poi tocca **Riprova stampa** (questo invia di nuovo l'intero set, quindi alcune etichette potrebbero stamparsi due volte) oppure **Continua senza stampare**. In un browser web indica che la stampa richiede una postazione nativa. |
| **Impossibile aggiungere l'ospite. Riprova.** | Aggiungi ospite | La scheda della persona non può essere salvata. Controlla la connessione e tocca di nuovo **Aggiungi ospite**. |
| **Nessun check-in attivo corrisponde a quel codice.** | Scansione / Check-out | Il codice non è stato trovato tra i check-in attivi di oggi. Vedi [Scansionare un codice di check-in dal telefono](../check-in/scanning-codes.md). |
| **Registrazione non riuscita. Controlla la connessione e il permesso Modifica impostazioni.** | Registra postazione | Il chiosco non è riuscito a registrarsi come postazione gestita. L'account con cui si accede deve avere **Modifica impostazioni chiesa**. Vedi [Registrare una postazione gestita](./admin-settings.md#registering-a-managed-station). |

## Le etichette non si stampano {#labels-are-not-printing}

1. Guarda lo **stato della stampante** sul bordo destro dell'intestazione, ad esempio **Ultima stampa OK**, **Non rilevata** o **Errore di stampa**. **Nessuna stampante** significa che su questo tablet è selezionato **Nessuna stampante**. Vedi [Stato della stampante nell'intestazione](./printer-setup.md#the-printer-status-dot).
2. Apri le [impostazioni della stampante](./printer-setup.md) (tocca lo stato della stampante, oppure **Cambia stampante** in [Impostazioni amministratore](./admin-settings.md)) e tocca **Stampa di prova**, oppure usa **Stampa etichetta di prova** in [Diagnostica della postazione](./admin-settings.md#station-diagnostics). Un'etichetta di prova dovrebbe stamparsi in pochi secondi.
3. Se la prova fallisce:
   - Verifica che la stampante sia accesa e sulla **stessa rete Wi-Fi** del tablet. Il chiosco stampa attraverso la rete, non tramite USB o Bluetooth.
   - Tocca **Cerca di nuovo**. Se la stampante non viene trovata, [inseriscila tramite indirizzo IP](./printer-setup.md#entering-a-printer-by-ip-address). Le stampanti che ricevono un nuovo indirizzo dal router ogni volta che si accendono smetteranno di stampare finché non vengono riselezionate, quindi assegna alla stampante un indirizzo riservato.
   - Le stampanti Brother QL stampano solo se il rotolo caricato corrisponde alla dimensione dell'etichetta, **DK-1201 (1,1" x 3,5")**. Un rotolo sbagliato fallisce senza avvisi.
   - Se una stampante ZPL, TSPL o ESC/POS stampa righe di codice, nulla o un'etichetta di dimensione sbagliata, scegli un altro linguaggio o un'altra risoluzione. Vedi [Inserire una stampante tramite indirizzo IP](./printer-setup.md#entering-a-printer-by-ip-address).
   - Dopo aver cambiato la selezione, tocca **Salva e riavvia**.
4. Espandi **Diagnostica** in fondo alle impostazioni della stampante per vedere il registro della stampante. Registra ogni lavoro di stampa, quante etichette sono state prodotte e ogni errore restituito dal driver della stampante. Tocca **Condividi** per inviare il registro al tuo contatto di supporto, oppure **Cancella** per ricominciare.

Se il check-in è terminato ma non sono uscite etichette e la famiglia se n'è già andata, una [postazione di check-in assistito o Check-out](../check-in/checking-out.md#reprinting-labels) può ristampare le loro etichette dalla schermata di check-out usando il codice di sicurezza.

Se un check-in non ha prodotto **nessuna etichetta** ma la stampante funziona, probabilmente i gruppi scelti non hanno attivato **Stampa cartellino** o **Ritiro genitori**. La scansione di un check-in dal telefono mostra allora **Sei registrato! Non servono etichette.** Vedi [Stampa delle etichette](../check-in/completing-checkin.md#label-printing).

## Problemi con la fotocamera {#camera-problems}

Lo scanner ha bisogno dell'accesso alla fotocamera. La prima volta che si apre, il tablet chiede il permesso; tocca **Consenti**. Se il chiosco mostra **È necessario l'accesso alla fotocamera per scansionare i codici di check-in.**, tocca **Consenti fotocamera**. Se questo pulsante manca, il permesso è stato negato in modo permanente: apri le impostazioni di sistema del tablet, trova l'app B1 Checkin e consenti la fotocamera lì.

Se la fotocamera punta nella direzione sbagliata, tocca il pulsante **capovolgi** nell'angolo della vista della fotocamera. Sia lo scanner di ricerca sia quello di check-out si avviano con la fotocamera scelta in **Fotocamera scanner** in [Impostazioni amministratore](./admin-settings.md#the-admin-settings-options) -- **Anteriore** per impostazione predefinita, per un tablet rivolto verso la famiglia. Per controllare la fotocamera prima di un culto, usa **Prova fotocamera** in [Diagnostica della postazione](./admin-settings.md#station-diagnostics).

## PIN del chiosco dimenticato {#forgotten-kiosk-pin}

Nell'app non esiste un reset del PIN. Cancella i dati dell'app oppure disinstallala e reinstallala, poi [accedi](./logging-in.md) e configurala di nuovo. Vedi [Proteggere il chiosco con un PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Una postazione registrata si è disconnessa da sola {#a-registered-station-signed-itself-out}

Una [postazione gestita](./admin-settings.md#registering-a-managed-station) torna alla schermata di accesso quando la sua registrazione è stata revocata in B1 Admin sotto **Check-in in tempo reale > Postazioni**. Accedi con un account dello staff e registra di nuovo il tablet se deve continuare a funzionare. Se la sua modalità è cambiata da sola, qualcuno l'ha cambiata nella scheda **Postazioni**; la postazione passa alla nuova modalità entro circa 15 secondi.

## Il chiosco mostra il culto, la chiesa o l'identità visiva sbagliati {#the-kiosk-shows-the-wrong-service-church-or-branding}

- **Culto sbagliato** -- apri [Impostazioni amministratore](./admin-settings.md) e tocca **Cambia culto**.
- **Chiesa sbagliata** -- tocca **Esci** in Impostazioni amministratore, accedi e scegli la chiesa giusta.
- **Logo o colori vecchi** -- tocca **Cambia culto** oppure riavvia l'app così il chiosco ricarica il tema. Vedi [Quando le modifiche all'aspetto hanno effetto](./kiosk-display.md#when-appearance-changes-take-effect).

## Ricevere assistenza {#getting-help}

Scrivi a [support@churchapps.org](mailto:support@churchapps.org) indicando il **numero di versione** dell'app (mostrato in fondo alla schermata di accesso e nella schermata Impostazioni amministratore), il modello del tablet, il modello della stampante e una copia del registro **Diagnostica** se il problema riguarda la stampa.

## Articoli correlati {#related-articles}

- [Configurazione della stampante](./printer-setup.md)
- [Impostazioni amministratore e PIN del chiosco](./admin-settings.md)
- [Completare il check-in](../check-in/completing-checkin.md)
- [Sicurezza del check-in](../../b1-admin/attendance/checkin-safety.md)

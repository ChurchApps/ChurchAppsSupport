---
title: "Impostazioni amministratore e PIN del chiosco"
sidebar_label: "Impostazioni amministratore"
description: "Apri le Impostazioni amministratore nascoste di un chiosco B1 Checkin, proteggile con un PIN, passa tra le modalità self-service e postazione con personale, e disconnetti il tablet."
---

# Impostazioni amministratore e PIN del chiosco

<div class="article-intro">

Ogni tablet di B1 Church Checkin ha una schermata nascosta **Impostazioni amministratore** per il volontario o il membro dello staff che se ne occupa. Da lì puoi cambiare il culto o la stampante, proteggere il chiosco con un PIN, attivare gli strumenti per le postazioni con personale, far partire il tablet dallo scanner con la fotocamera, inviare un avviso di emergenza o disconnetterti. Queste impostazioni risiedono sul tablet stesso, quindi ogni chiosco può essere configurato in modo diverso.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Accedi](./logging-in.md) al chiosco e seleziona la tua chiesa
- Se è già stato impostato un PIN del chiosco, conoscilo -- non c'è modo di reimpostarlo dall'interno dell'app

</div>

## Aprire le impostazioni amministratore {#opening-admin-settings}

Le Impostazioni amministratore sono volutamente nascoste, così le famiglie che usano il chiosco non possono cambiarne la configurazione.

1. Tocca il **logo della chiesa** nell'intestazione **sette volte** in rapida successione. Fai una pausa di più di due secondi e il conteggio ricomincia da capo.
2. Se è impostato un PIN del chiosco, compare la finestra **Inserisci PIN amministratore**. Digita il PIN sul tastierino numerico e tocca **OK**.
3. Si apre la schermata **Impostazioni amministratore**.

Tocca **Torna al chiosco** in basso per tornare alla schermata da cui sei partito.

:::tip
Quando è selezionata una stampante, sul bordo destro dell'intestazione compare un piccolo punto di stato. Toccandolo si apre direttamente le [impostazioni della stampante](./printer-setup.md); se è impostato un PIN, prima compare la richiesta del PIN.
:::

## Le opzioni delle impostazioni amministratore {#the-admin-settings-options}

| Opzione | Cosa fa |
|---|---|
| **Cambia culto** | Torna alla [schermata dei culti](../check-in/selecting-service.md) per scegliere un culto diverso per questo chiosco. |
| **Cambia stampante** | Apre le [impostazioni della stampante](./printer-setup.md) per cercare, selezionare e provare una stampante di etichette. |
| **Imposta PIN amministratore** / **Cambia PIN amministratore** | Crea o cambia il PIN che protegge le Impostazioni amministratore. L'etichetta dice **Imposta PIN amministratore** finché non esiste un PIN. Vedi [Proteggere il chiosco con un PIN](#protecting-the-kiosk-with-a-pin). |
| **Avviso di emergenza** | Invia un SMS ai tutori di ogni famiglia registrata a un culto. Vedi [Avviso di emergenza](../check-in/checking-out.md#emergency-broadcast). |
| **Modalità postazione con personale** | Interruttore. Aggiunge a questa postazione il check-out, la chiamata, la ristampa e la modifica dei profili. Vedi [Self-service e postazioni con personale](#self-service-and-manned-stations). |
| **Avvia con lo scanner** | Interruttore. Apre lo scanner con la fotocamera invece del tastierino, e vi torna dopo ogni check-in. Vedi [Avviare con lo scanner](../check-in/scanning-codes.md#starting-on-the-scanner). |
| **Esci** | Disconnette il tablet dall'account del chiosco. Vedi [Uscire](#logging-out). |

Il numero di versione dell'app è mostrato in fondo alla schermata. Tienilo a portata di mano se contatti il supporto.

## Proteggere il chiosco con un PIN {#protecting-the-kiosk-with-a-pin}

Senza un PIN, chiunque conosca il gesto dei sette tocchi può aprire le Impostazioni amministratore. Un PIN è fortemente consigliato su qualsiasi tablet lasciato in un atrio.

### Impostare un PIN {#setting-a-pin}

1. Apri le Impostazioni amministratore e tocca **Imposta PIN amministratore**.
2. Sotto **Inserisci un PIN**, digita **da 4 a 6 cifre** sul tastierino numerico. I sei cerchi sopra il tastierino si riempiono mentre digiti; gli ultimi due sono tratteggiati perché sono facoltativi. Tocca **Continua**. Un PIN più corto di quattro cifre mostra **Il PIN deve avere almeno 4 cifre**.
3. Sotto **Conferma il tuo PIN**, digita di nuovo le stesse cifre e tocca **Conferma il tuo PIN**. Se i due inserimenti non coincidono, l'app mostra **I PIN non corrispondono. Riprova.** e cancella il secondo inserimento.

Il PIN entra in vigore subito. Da ora in poi il gesto dei sette tocchi e il punto di stato della stampante nell'intestazione chiederanno il PIN.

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

Il PIN non può essere rimosso da solo. [Uscire](#logging-out) cancella il PIN insieme alla selezione della chiesa; dopo aver effettuato di nuovo l'accesso, il chiosco è sbloccato finché non imposti un nuovo PIN.

## Self-service e postazioni con personale {#self-service-and-manned-stations}

Ogni chiosco parte in modalità **self-service**, in cui le famiglie fanno tutto il check-in da sole. Attivando la **Modalità postazione con personale** si aggiungono strumenti pensati per una postazione presidiata da un volontario:

- Un pulsante **Check out** nella [schermata di ricerca](../check-in/looking-up-members.md), che apre il [flusso di check-out](../check-in/checking-out.md) con inserimento del codice di sicurezza, scansione e ricerca per nome o telefono.
- Un'**icona matita** su ogni scheda dei membri del nucleo familiare, per [modificare il profilo della persona](../check-in/household-review.md#editing-a-profile-manned-stations) -- nome, data di nascita, cellulare, email e note del cartellino.
- I pulsanti **Chiama il genitore** e **Ristampa etichette** nella schermata di check-out.

L'interruttore vale solo per questo tablet ed è ricordato anche dopo i riavvii. Tocca la riga o l'interruttore per cambiarlo; la modifica ha effetto la volta successiva in cui viene mostrata la schermata di ricerca.

:::tip
Una configurazione comune prevede uno o due chioschi self-service nell'atrio più una postazione con personale alla postazione di check-in dei bambini, per check-out, domande ed etichette smarrite.
:::

## Avviare con lo scanner {#starting-on-the-scanner}

Attiva **Avvia con lo scanner** su una postazione dove la maggior parte delle famiglie [fa il check-in dal telefono](../../b1-church/checkin/self-checkin.md) e ha solo bisogno di stampare le etichette. La schermata di ricerca si apre direttamente sullo scanner con la fotocamera e vi resta dopo la stampa delle etichette di ogni famiglia. I dettagli sono in [Scansionare un codice di check-in dal telefono](../check-in/scanning-codes.md#starting-on-the-scanner).

## Uscire {#logging-out}

1. Apri le Impostazioni amministratore e tocca **Esci**.
2. Una finestra **Menu segreto** chiede **Sei sicuro di voler uscire?** Tocca **Esci** per confermare oppure **Annulla** per restare connesso.

Uscire rimuove l'accesso salvato, la selezione della chiesa e il PIN del chiosco, e riporta alla [schermata di accesso](./logging-in.md). Le impostazioni della stampante, **Modalità postazione con personale** e **Avvia con lo scanner** restano sul tablet, quindi dopo il nuovo accesso non devi configurare di nuovo la stampante.

:::warning
Esci solo quando devi cambiare account o chiesa. Un chiosco disconnesso richiede l'email dell'account, la password e l'eventuale codice a due fattori prima di poter registrare qualcuno.
:::

## Cosa viene memorizzato sul tablet {#what-is-stored-on-the-tablet}

| Elemento | Dove viene impostato | Cancellato da |
|---|---|---|
| Token di accesso (non la tua password) | [Accesso](./logging-in.md) | Uscire |
| Chiesa selezionata e il suo logo | Selezione della chiesa | Uscire |
| PIN del chiosco e blocco | Impostazioni amministratore | Uscire |
| Stampante selezionata | [Impostazioni della stampante](./printer-setup.md) | Scegliere **Nessuna stampante** |
| Modalità postazione con personale, Avvia con lo scanner | Impostazioni amministratore | Disattivare l'interruttore |
| Modelli di etichetta in cache e tema del chiosco | Scaricati automaticamente | Aggiornati a ogni caricamento |

## Articoli correlati {#related-articles}

- [Accedere](./logging-in.md) -- accedere e selezionare una chiesa
- [Configurazione della stampante](./printer-setup.md) -- scegliere e provare una stampante di etichette
- [Check-out e sicurezza dei bambini](../check-in/checking-out.md) -- gli strumenti della postazione con personale
- [Schermo del kiosk, schermata di inattività e lingua](./kiosk-display.md) -- le impostazioni valide per tutta la chiesa che questo chiosco rispetta

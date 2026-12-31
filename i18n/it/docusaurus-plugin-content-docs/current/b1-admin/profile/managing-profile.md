---
title: "Gestire il tuo profilo"
description: "Aggiorna il tuo account ChurchApps in B1 Admin: modifica nome, email e password, attiva l'accesso a due fattori, scegli un tema oppure elimina il tuo account."
---

# Gestire il tuo profilo

<div class="article-intro">

La pagina Profilo ti permette di modificare le impostazioni personali del tuo account. Il tuo profilo è condiviso tra tutti i prodotti ChurchApps, quindi qualsiasi modifica fatta qui si riflette ovunque usi ChurchApps.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Devi aver effettuato l'accesso al tuo account ChurchApps
- Tieni pronti il nuovo indirizzo email o la nuova password, se intendi aggiornarli

</div>

## Aprire il tuo profilo {#opening-your-profile}

Fai clic sulla tua foto profilo in alto a destra in B1 Admin e scegli **Modifica profilo**. La pagina Profilo mostra il tuo nome e la tua email a sinistra, e le sezioni **Account collegati**, **Accesso a due fattori** ed **Eliminazione account** a destra. Quando il browser può installare B1 Admin come app, sopra **Account collegati** compare un pulsante **Installa B1Admin** (vedi [Installare B1 Admin come app](../introduction.md#installing-b1-admin)). Dove il dispositivo lo supporta, una sezione **Notifiche su questo dispositivo** ha un interruttore **Notifiche push** (vedi [Notifiche push su questo dispositivo](../notifications.md#push-notifications)).

## Informazioni del profilo {#profile-information}

La pagina Profilo mostra il tuo nome e l'indirizzo email a sinistra, con un pulsante **Modifica** sotto. Clicca su **Modifica** per aprire il modulo **Modifica account**, che contiene i tuoi dati di base:

1. **Email** -- Il tuo indirizzo email, usato per l'accesso e per ricevere le notifiche.
2. **Nome** e **Cognome** -- Il nome che compare su tutti i servizi ChurchApps.
3. **Password attuale**, **Nuova password** e **Conferma password** -- Compilali solo se vuoi cambiare la password; lasciali vuoti per mantenere quella attuale.

Per aggiornare i dati, modifica i campi e clicca sul pulsante **Salva modifiche**. Un messaggio **Modifiche salvate.** conferma l'aggiornamento. Clicca su **Annulla** (oppure sul link **Torna a** con il tuo nome) per tornare al profilo senza salvare. Clicca sull'icona dell'occhio in un campo password per mostrare o nascondere quello che hai digitato.

## Modificare la tua email {#changing-your-email}

B1 verifica che tu sia il titolare di un nuovo indirizzo email prima che tu possa accedere con esso.

1. Nella pagina Profilo, fai clic su **Modifica**.
2. Scrivi il nuovo indirizzo in **Email** e fai clic su **Salva modifiche**. B1 invia un codice a 6 cifre al nuovo indirizzo e compare un campo **Codice email**.
3. Inserisci il codice e fai clic di nuovo su **Salva modifiche**.

Il tuo vecchio indirizzo continua a funzionare finché non inserisci il codice. Il codice vale per 15 minuti. Se scade, ricarica la pagina e ricomincia.

## Cambiare la password {#changing-your-password}

1. Nella pagina Profilo, clicca su **Modifica**.
2. Inserisci la tua **Password attuale**.
3. Inserisci la nuova password nel campo **Nuova password**.
4. Reinseriscila nel campo **Conferma password**.
5. Clicca su **Salva modifiche**.

:::info
La password deve essere lunga almeno 8 caratteri. Assicurati che il campo della password e quello della conferma coincidano esattamente. Per cambiarla devi confermare la password attuale: se non la ricordi, usa invece il link **Password dimenticata** nella pagina di accesso.
:::

## Account collegati {#linked-accounts}

La sezione **Account collegati** mostra i servizi esterni che puoi collegare al tuo account ChurchApps. Al momento si tratta di **PraiseCharts**, usato per cercare canti e scaricare spartiti e schemi per i [canti](../serving/songs.md) nel Servizio. Indica **Collegato** oppure **Non collegato**:

- Clicca su **Collega** e accedi a PraiseCharts nella finestra che si apre, per collegare il tuo account.
- Clicca su **Registrati** per creare prima un account PraiseCharts.
- Clicca su **Scollega** per disconnetterlo.

## Accesso a due fattori {#two-factor-sign-in}

L'accesso a due fattori aggiunge un secondo passaggio all'accesso: dopo la password (oppure dopo l'accesso con Google, Microsoft o con il link via email), inserisci anche un codice a 6 cifre da un'app di autenticazione sul telefono, come Google Authenticator, Microsoft Authenticator, 1Password o Authy. È facoltativo e disattivato per impostazione predefinita. Una volta attivato, si applica a ogni accesso ChurchApps che usa il tuo account -- B1 Admin, il sito e l'app B1.church della tua chiesa, B1 Church Checkin, Lessons.church, FreePlay e gli altri.

### Attivarlo {#turning-it-on}

1. Nella pagina Profilo, trova la sezione **Accesso a due fattori** e clicca su **Attiva**.
2. Scansiona il codice QR con la tua app di autenticazione. Se non riesci a scansionarlo, digita nell'app la chiave mostrata sotto **Non riesci a scansionare? Inserisci questa chiave:**.
3. Inserisci il **codice a 6 cifre** mostrato dall'app e clicca su **Verifica**.
4. B1 Admin mostra dieci **codici di backup**. Ognuno ti permette di accedere una volta se perdi il telefono. Clicca su **Copia** oppure annotali, conservali in un posto sicuro e clicca su **Li ho salvati**.

:::warning
I codici di backup vengono mostrati una sola volta. Se perdi il telefono e non hai più codici di backup, un amministratore del server ChurchApps dovrà disattivare per te l'accesso a due fattori, dopo aver verificato la tua identità.
:::

Quando l'accesso a due fattori è attivo, la sezione mostra **Attivo** e indica quanti codici di backup ti restano.

### Accedere con un codice {#signing-in-with-a-code}

Dopo aver inserito la password, la schermata di accesso chiede un codice. Inserisci il codice a 6 cifre della tua app di autenticazione, oppure uno dei tuoi codici di backup, e invia. Ogni codice di backup funziona una sola volta. Se il codice è errato, vedrai "Codice non valido. Riprova." Dopo troppi codici errati, gli accessi al tuo account vengono sospesi per un po'.

Restare connesso su un dispositivo su cui hai già effettuato l'accesso non richiede di nuovo un codice: il codice viene chiesto solo quando accedi da zero.

### Disattivarlo {#turning-it-off}

1. Nella sezione **Accesso a due fattori**, clicca su **Disattiva**.
2. Inserisci un codice attuale dalla tua app di autenticazione, oppure un codice di backup.
3. Clicca su **Verifica**.

:::info
L'accesso a due fattori non può essere configurato sugli account demo, quindi la sezione è nascosta lì.
:::

## Preferenze del tema {#theme-preferences}

B1 Admin ti permette di scegliere un tema di colori e una modalità di visualizzazione chiara o scura:

1. Clicca sulla tua foto profilo in alto a destra in B1 Admin per aprire il menu utente.
2. Sotto **Preferenze tema**, scegli un tema:
   - **Predefinito** -- L'aspetto attuale di B1 Admin: pannelli con bordo su uno sfondo pulito. I nuovi utenti vedono questo tema finché non ne scelgono un altro.
   - **Classico** -- L'aspetto precedente di B1 Admin, con un banner colorato nella pagina, schede con ombra e sfondo grigio. Se usavi B1 Admin su questo dispositivo prima dell'arrivo del nuovo aspetto e non hai mai scelto un tema, resti su Classico.
   - **Personalizzato** -- L'aspetto Predefinito costruito con il colore della tua chiesa. Usa il colore principale della modalità chiara di **Mobile > Tema dell'app**, oppure il colore principale del tuo sito web se non è impostato alcun colore per l'app, così B1 Admin corrisponde all'app dei membri.
3. Sotto i temi, scegli **Modalità chiara** oppure **Modalità scura**.
4. L'interfaccia si aggiorna subito in base alla tua scelta.

Le tue scelte vengono ricordate su quel dispositivo e browser.

## Eliminazione dell'account {#account-deletion}

Nella sezione **Eliminazione account** della pagina Profilo trovi l'opzione per eliminare il tuo account.

- Se la tua chiesa **non** ha configurato un Gruppo di approvazione dell'anagrafe, la sezione mostra l'avviso *"Attenzione, queste azioni sono permanenti"*. Clicca su **Elimina il mio account** e conferma: il tuo account e i dati associati vengono rimossi immediatamente e vieni disconnesso. Non può essere annullato.
- Se la tua chiesa **ha** configurato un Gruppo di approvazione dell'anagrafe, la sezione indica che la chiesa verifica le richieste di eliminazione. Clicca su **Elimina il mio account**, poi su **Invia richiesta**: la richiesta viene inviata a quel gruppo per la verifica. Il pulsante è disattivato mentre la richiesta è in attesa, e riceverai una notifica quando la chiesa l'approva o la rifiuta. Vedi [Verificare le richieste di eliminazione dell'account](./account-deletion.md) per sapere cosa succede dopo.

:::warning
L'eliminazione dell'account -- immediata oppure approvata dalla tua chiesa -- è permanente e non può essere annullata.
:::

:::info
Se sei l'unico **Amministratore di dominio** della tua chiesa, B1 non eliminerà il tuo account. Mostra il messaggio "Sei l'unico Amministratore di dominio per *chiesa*. Rendi un altro utente Amministratore di dominio prima di eliminare il tuo account." Aggiungi prima un altro utente agli **Amministratori di dominio**. Vedi [Ruoli e permessi](../settings/roles-permissions.md) per i dettagli sulla gestione dei ruoli amministrativi.
:::

:::info
La modifica del profilo è disattivata in modalità demo. Se stai usando un account demo, non potrai modificare le impostazioni del profilo.
:::

## Passaggi successivi {#next-steps}

- [Gestire i dispositivi](./devices.md) -- Visualizza e gestisci gli schermi ChurchAppsPlayer e FreePlay collegati

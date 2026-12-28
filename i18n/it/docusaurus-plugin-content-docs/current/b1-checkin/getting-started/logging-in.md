---
title: "Accedere a B1 Church Checkin"
sidebar_label: "Accesso"
description: "Accedi all'app kiosk B1 Church Checkin con il tuo account ChurchApps, inserisci un codice di verifica in due passaggi se serve, scegli la tua chiesa e scopri l'accesso automatico sul tablet per il check-in."
---

# Accesso

<div class="article-intro">

Prima di poter usare il kiosk per il check-in, devi accedere con un account ChurchApps che abbia accesso alla tua chiesa. Questa pagina spiega il primo accesso, i codici di verifica in due passaggi, la selezione della chiesa, il comportamento dell'accesso automatico e il link all'informativa sulla privacy.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installa B1 Church Checkin sul tuo tablet iPad o Android (vedi [Per iniziare](./index.md))
- Tieni a portata di mano l'email e la password del tuo account ChurchApps
- L'account deve avere l'autorizzazione **Checkin** (o **Modifica presenze**) per la tua chiesa. Un amministratore la aggiunge in B1 Admin, in **Impostazioni > Ruoli** -- vedi [Account per il kiosk di check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)

</div>

## Primo accesso

1. Apri l'app B1 Church Checkin. Dopo la schermata di avvio vedrai la scheda di accesso **Bentornato** con il logo di B1 Church Checkin.
2. Inserisci la tua **email** nel campo **Email**.
3. Inserisci la tua **password** nel campo **Password**. Tocca l'icona dell'occhio per mostrare o nascondere ciò che hai digitato.
4. Tocca **Accedi**.

L'app verifica le tue credenziali e ti fa accedere. Se un campo è vuoto o l'email non è valida, il campo mostra un messaggio come **Inserisci il tuo indirizzo email**. Se email o password non sono corrette, compare un banner **Accesso non riuscito.** e la scheda trema.

### Codici di verifica in due passaggi

Se per l'account è attiva la [verifica in due passaggi](../../b1-admin/profile/managing-profile.md#two-factor-sign-in), la scheda cambia e mostra **Inserisci il codice a 6 cifre della tua app di autenticazione, oppure uno dei tuoi codici di backup.** Digita il codice nel campo **Codice o codice di backup** e tocca di nuovo **Accedi**. Un codice sbagliato mostra **Il codice non è valido. Riprova.**; tocca **Indietro** per tornare ai campi di email e password.

Il codice serve solo per il primo accesso; dopodiché il kiosk resta connesso.

:::info
Sono le stesse email e password che usi per B1 Admin o per qualsiasi altro prodotto ChurchApps. Non ti serve un account separato per il kiosk di check-in, anche se molte chiese creano un account dedicato al kiosk con la sola autorizzazione **Checkin**.
:::

### Informativa sulla privacy

Sotto il pulsante **Accedi** la scheda riporta **Accedendo, confermo di aver letto l'informativa sulla privacy**. Tocca **informativa sulla privacy** per aprire l'informativa sulla privacy di ChurchApps all'interno dell'app; tocca la freccia indietro per tornare alla schermata di accesso. Il numero di versione dell'app è mostrato sotto la scheda.

## Selezionare la tua chiesa {#selecting-your-church}

Dopo un accesso riuscito, la schermata **Seleziona una chiesa** elenca le chiese in cui il tuo account ha l'autorizzazione **Checkin** o **Modifica presenze**. Le chiese in cui hai solo altre autorizzazioni non vengono incluse. Ogni chiesa è mostrata con il nome e il logo (se configurato in B1 Admin).

- Se il tuo account è collegato a **una sola chiesa**, vedrai comunque la schermata di selezione. Tocca la tua chiesa per continuare.
- Se il tuo account è collegato a **più chiese**, tocca quella che vuoi che questo kiosk serva. Con più di otto chiese compare una casella **Cerca** sopra l'elenco per filtrare per nome.
- Se **nessuna chiesa** è idonea, la schermata mostra **Nessun accesso al check-in** -- *Il tuo account ha bisogno dell'autorizzazione Check-in per usare questo kiosk. Chiedi all'amministratore della chiesa di aggiungerla a uno dei tuoi ruoli.* Tocca **Esci**, fai aggiungere l'autorizzazione e accedi di nuovo.

Una volta selezionata la chiesa, l'app carica il logo e le impostazioni di aspetto di quella chiesa. Se questo tablet non ha ancora un PIN del chiosco, la schermata **Imposta PIN amministratore** ti chiede di crearne uno di 4-6 cifre (vedi [Proteggere il chiosco con un PIN](./admin-settings.md#protecting-the-kiosk-with-a-pin)). Poi l'app apre la [schermata dei servizi](../check-in/selecting-service.md). Il logo della tua chiesa compare nell'intestazione in tutte le schermate successive; vedi [Schermo del kiosk, schermata di inattività e lingua](./kiosk-display.md).

Se il caricamento della chiesa non riesce, compare il messaggio **Impossibile caricare i servizi.**; controlla la connessione e tocca di nuovo la chiesa.

## Accesso automatico nelle visite successive

Dopo il primo accesso riuscito, l'app conserva sul tablet un token di accesso sicuro e la chiesa selezionata. Non memorizza la tua password. Alle aperture successive la schermata di avvio mostra l'avanzamento -- **Controllo degli aggiornamenti...**, **Accesso in corso...**, **Caricamento dei dati della chiesa...** -- e poi:

- Ti riconnette automaticamente con il token salvato.
- Ripristina la chiesa salvata e ti porta direttamente alla **schermata dei servizi** (oppure a **Imposta PIN amministratore** prima, se il tablet non ha un PIN).
- Torna alla schermata di **selezione della chiesa** se avevi già effettuato l'accesso ma non avevi mai scelto una chiesa.
- Torna alla **schermata di accesso** se l'accesso salvato non è più valido o il tablet non ha connessione. Quando la connessione torna, chiudere e riaprire l'app di solito ti riconnette senza doverti riscrivere nulla.

Un tablet [registrato come postazione gestita](./admin-settings.md#registering-a-managed-station) accede con la propria registrazione di postazione invece che con un account dello staff. Se la postazione è stata revocata in B1 Admin, l'app si apre sulla schermata di accesso; accedi con un account dello staff e registra di nuovo il tablet se deve continuare a funzionare come postazione.

:::tip
Poiché il kiosk accede automaticamente, ti basta inserire le credenziali una sola volta durante la configurazione iniziale. Dopodiché, il tablet può essere acceso e sarà subito pronto all'uso.
:::

## Usare il proprio server B1 {#using-your-own-b1-server}

Salta questa sezione a meno che la tua chiesa [gestisca un proprio server B1](../../developer/deployment/docker.md). L'app si connette ai server standard di ChurchApps, a meno che tu non lo modifichi.

1. Nella schermata di accesso, tocca **Server** sotto la scheda di accesso. Su un tablet già connesso, apri [Impostazioni amministratore](./admin-settings.md) e tocca **Server**.
2. Digita il tuo **Indirizzo del server**, ad esempio `https://church.example.org/api`. Deve essere un indirizzo `https://` con un certificato di cui il tablet si fida. Puoi omettere `https://`, e se digiti solo l'indirizzo del tuo sito, l'app prova anche con `/api` alla fine.
3. Tocca **Connetti**. L'app verifica che un server B1 risponda a quell'indirizzo.
4. Se il tablet era connesso o ha ancora un PIN, una finestra **Cambiare server?** avvisa che *This station will sign out and clear its PIN and waiting lists.* Tocca **Cambia server** per continuare.
5. Accedi con un account sul tuo server.

L'indirizzo in uso è mostrato accanto a **Server** nella schermata di accesso. Per tornare indietro, apri la stessa schermata e tocca **Usa il server standard**.

| Messaggio | Cosa fare |
|---|---|
| **Enter a secure address, such as https://church.example.org/api** | L'indirizzo non è valido oppure inizia con `http://`. |
| **Couldn't reach that address. Check the spelling and that the server is running.** | Nessuna risposta. Controlla l'indirizzo, il server e la Wi-Fi del tablet. |
| **That address answered, but it isn't a B1 server.** | Ha risposto un sito web, ma non l'API di B1. Includi il percorso dell'API, di solito `/api`. |

:::info
- La [registrazione degli ospiti tramite codice QR](../../b1-admin/attendance/check-in.md#guest-registration-via-qr-code) non viene mostrata su un tablet che usa un proprio indirizzo del server, perché l'app non conosce l'indirizzo del tuo sito per i membri. I volontari possono comunque [aggiungere ospiti](../check-in/adding-guests.md) dal chiosco.
- Se non vedi **Server**, aggiorna B1 Church Checkin dallo store delle app.
:::

## Impostazioni amministrative

Le Impostazioni amministratore sono nascoste dietro il logo dell'intestazione: tocca il **logo della chiesa sette volte** in rapida successione e inserisci il PIN del chiosco se ne è stato impostato. Da lì puoi scegliere la modalità della postazione (Self Check-in, Check-in assistito o Check-out), cambiare il culto o la stampante, eseguire la diagnostica della postazione, cambiare il PIN, scegliere la fotocamera dello scanner, avviare lo scanner, registrare il tablet come postazione gestita, cambiare il server o disconnetterti. Vedi [Impostazioni amministratore e PIN del kiosk](./admin-settings.md) per ogni opzione.

:::warning
Uscire cancella l'accesso salvato, la selezione della chiesa e il PIN del kiosk. Dovrai inserire di nuovo email e password per usare di nuovo il kiosk. Esci solo quando devi cambiare account o riconfigurare il kiosk.
:::

## Passaggi successivi

Una volta effettuato l'accesso, [configura una stampante](./printer-setup.md), [imposta un PIN del kiosk](./admin-settings.md#protecting-the-kiosk-with-a-pin) oppure passa direttamente al [flusso di lavoro del check-in](../check-in/index.md).

## Articoli correlati

- [Impostazioni di amministrazione e PIN del kiosk](./admin-settings.md)
- [Account per il kiosk di check-in](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts)
- [Risoluzione dei problemi e funzionamento offline](./troubleshooting.md)

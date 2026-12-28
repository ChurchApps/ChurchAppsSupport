---
title: "Promemoria degli eventi"
description: "Configura in B1 Admin i promemoria degli eventi per notifiche push, email e SMS, scegliendo tempistica, destinatari e un messaggio personalizzato così le persone vengono avvisate in tempo."
---

# Promemoria degli eventi

<div class="article-intro">

I promemoria degli eventi avvisano automaticamente le persone giuste prima che un evento abbia luogo -- ad esempio, "Non mancare! Il workshop di salute inizia domani alle 9:00." Configuri un promemoria una sola volta sull'evento, e B1 lo invia nei tempi previsti tramite notifiche push, email e, se la tua chiesa ha attivato l'invio di SMS, messaggi di testo. I membri possono controllare quali promemoria ricevere dalle proprie [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md).

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Crea l'evento per cui vuoi inviare i promemoria (vedi [Creare calendari](./creating-calendars.md))
- Per raggiungere gli iscritti, [attiva le iscrizioni](./creating-calendars.md) per l'evento
- Per raggiungere un intero gruppo, assicurati che l'evento appartenga a un [gruppo](../groups/creating-groups.md) con dei membri

</div>

## Configurare un promemoria {#setting-up-a-reminder}

Configuri i promemoria nella sezione **Promemoria** dell'evento. Espandila per vedere le impostazioni.

- Quando **crei un nuovo evento**, espandi la sezione **Promemoria** in fondo all'editor **Nuovo evento**; il promemoria viene salvato quando salvi l'evento.
- Per un **evento già esistente**, usa la sezione **Promemoria** in uno di questi punti, e fai clic sul pulsante **Salva** all'interno della sezione: la finestra che si apre quando fai clic sull'evento in un calendario, l'editor **Modifica evento** oppure la pagina di iscrizione dell'evento (**Calendari > Iscrizioni**, poi l'evento).

1. Attiva **Abilita promemoria**.
2. Scegli **Quando (fino a 3)** per l'invio: **7 giorni prima**, **3 giorni prima**, **1 giorno prima** e **Il giorno stesso**. **1 giorno prima** è selezionato per impostazione predefinita. Una volta scelti tre, gli altri sono disabilitati e la sezione mostra "Massimo 3 orari selezionati" finché non ne deselezioni uno. **Salva** è disabilitato finché non è scelto nessun orario.
3. Imposta l'**Ora del giorno** in cui deve partire il promemoria (il valore predefinito è **9:00**, nel [fuso orario](../settings/church-settings.md#time-zone) della tua chiesa).
4. Scegli **Chi** deve ricevere il promemoria (vedi [Chi riceve il promemoria](#who-gets-reminded) più sotto).
5. Facoltativamente aggiungi un **Messaggio (facoltativo)**. Lascialo vuoto per usare il testo predefinito, oppure scrivi il tuo -- puoi includere `{{eventTitle}}` e verrà sostituito con il nome dell'evento.
6. Scegli i **Canali**: notifica **Push** ed **Email** (entrambi attivi per impostazione predefinita) e, se la tua chiesa ha collegato un [fornitore di SMS](../settings/church-settings.md#texting), **SMS**.
7. Fai clic su **Salva** (oppure salva il nuovo evento).

Per interrompere i promemoria di un evento, disattiva **Abilita promemoria** e salva.

Su un evento già salvato, un'**anteprima in tempo reale** mostra approssimativamente quante persone riceveranno il promemoria (*~24 persone riceveranno il promemoria*), quanti partecipanti non possono essere raggiunti (*2 partecipanti non collegati*) e i prossimi orari di invio previsti (*Prossimi: 3 mar, 9:00, 9 mar, 9:00*) mentre apporti modifiche -- così puoi verificare che il promemoria sia corretto prima di salvarlo. Un evento appena creato non ha anteprima finché non viene salvato.

### Invio immediato di un promemoria {#send-now}

Accanto a **Salva**, su un evento già salvato, c'è il pulsante **Invia ora**. Invia subito il promemoria a tutti quelli coperti dall'impostazione **Chi**, usando i canali selezionati -- utile per una modifica dell'ultimo minuto o per un promemoria che hai dimenticato di programmare. **Invia ora** è disponibile solo quando il promemoria è stato salvato con **Abilita promemoria** attivo; salva prima le modifiche così messaggio e destinatari sono aggiornati. Subito dopo compare una riga con l'esito, ad esempio *Inviato a 24 persone*, oppure, con il canale **SMS** attivo, *Inviato a 24 persone · 20 con SMS, 4 saltate*, seguito dal motivo per cui gli SMS sono stati saltati. Inviare ora non modifica i promemoria programmati, che partiranno comunque all'orario impostato.

## Chi riceve il promemoria {#who-gets-reminded}

L'impostazione **Chi** determina a chi viene inviato il promemoria:

- **Solo iscritti** -- Tutte le persone iscritte all'evento collegate a una scheda persona. Questo è il valore predefinito quando per l'evento sono attive le iscrizioni, così un promemoria per un piccolo evento con iscrizione non finisce mai per sbaglio a un intero gruppo.
- **Capifamiglia / solo iscritti** -- Un promemoria per ogni iscrizione (la persona che si è iscritta), invece di ogni membro della famiglia presente nell'iscrizione.
- **Membri del gruppo** -- Tutti nel gruppo dell'evento. Questo è il valore predefinito quando l'evento non usa le iscrizioni.
- **Automatico** -- Usa gli iscritti quando le iscrizioni sono attive, altrimenti il gruppo.

:::info
Gli ospiti aggiunti solo con il nome (senza una scheda persona collegata) non possono ricevere un promemoria, perché non c'è un account, un dispositivo o un'email a cui inviarlo. L'anteprima ti indica quanti partecipanti rientrano in questa categoria, così non ci sono sorprese. Anche i membri che hanno rinunciato alle comunicazioni vengono saltati.
:::

## Quando vengono inviati i promemoria {#when-reminders-are-sent}

- I promemoria partono all'**ora del giorno che hai scelto**, nel fuso orario locale della tua chiesa, per ciascuno dei tempi selezionati.
- Se **cambi la data o l'ora dell'evento**, i promemoria in attesa vengono riprogrammati automaticamente -- non devi modificare il promemoria.
- Se **elimini l'evento** (oppure annulli una singola occorrenza di un evento ricorrente), i suoi promemoria in attesa vengono annullati automaticamente.
- Gli eventi ricorrenti sono gestiti automaticamente: ogni occorrenza futura riceve il proprio promemoria.

:::tip
Con **Push** ed **Email** entrambi selezionati, ogni promemoria viene consegnato come notifica push ai dispositivi su cui il membro ha effettuato l'accesso e come email nello stesso momento -- l'email non viene trattenuta per chi non riceve la push. I membri scelgono quali canali li raggiungono effettivamente, per tipo di notifica, nelle proprie [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md), quindi chi ha disattivato le email per i promemoria degli eventi riceverà solo la push.
:::

## Promemoria via SMS {#text-reminders}

Il canale **SMS** compare solo quando la tua chiesa ha collegato un fornitore di SMS. Gli SMS vengono inviati tramite il fornitore di SMS della tua chiesa, e ogni messaggio può avere un costo per la chiesa. Vengono inviati in aggiunta a eventuali promemoria push o email, e solo alle persone che:

- Hanno attivato **Messaggi di testo** nelle proprie [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md), e
- Hanno un numero di cellulare nel proprio profilo.

Il personale con il permesso di inviare SMS può attivare **Promemoria via SMS** per una persona dalla [scheda](../people/adding-people.md#text-reminders) della persona, nella riga sotto il suo numero di cellulare. Quando fai clic su **Invia ora** per un promemoria che include **SMS**, B1 mostra quante persone hanno ricevuto il messaggio e quante sono state saltate, ad esempio *Inviato a 2 persone · 1 con SMS, 1 saltata*.

Ogni SMS inizia con il nome della tua chiesa, è contenuto in un singolo messaggio e termina con "Rispondi STOP per disiscriverti." Chi risponde STOP smette di ricevere SMS dalla tua chiesa. Perché le risposte STOP arrivino a B1, incolla l'**URL del webhook dei messaggi in arrivo (STOP)** dalle tue [impostazioni SMS](../settings/church-settings.md#texting) nel webhook dei messaggi in arrivo del tuo fornitore.

Se la tua chiesa invia messaggi tramite [WhatsApp](../settings/whatsapp.md), il canale è indicato come **WhatsApp** nell'app B1, e i promemoria vengono inviati con il tuo modello approvato **Reminder**.

## Cosa possono controllare i membri {#what-members-can-control}

I promemoria rispettano sempre le [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) di ciascun membro. Un membro può:

- Disattivare i **Promemoria eventi** per push, email o SMS, mantenendo attive le altre notifiche.
- Attivare o disattivare i promemoria via SMS con **Messaggi di testo**.
- Impostare le **ore di silenzio** così le notifiche non urgenti attendono un orario ragionevole.

Non puoi sostituirti alla scelta di un membro di non ricevere i promemoria degli eventi -- questo mantiene B1 conforme alle regole anti-spam e lascia ai membri il controllo della propria casella di posta.

## Promemoria per il servizio {#serving-reminders}

I volontari programmati in un piano ricevono un **promemoria di servizio** separato con i dettagli del piano e, se non hanno ancora risposto, i pulsanti **Accetta / Rifiuta** direttamente nell'email. Questi promemoria si configurano sul tipo di piano anziché su un evento del calendario, e possono anche essere inviati via SMS -- vedi [Promemoria per i volontari](../serving/plans.md#volunteer-reminders) e [Volontari della domenica](../guides/sunday-volunteers.md) per capire come funzionano la programmazione dei volontari e i promemoria.

## Prossimi passi {#next-steps}

- [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) -- Cosa possono controllare i membri
- [Gestire le iscrizioni](./managing-registrations.md) -- La pagina delle iscrizioni dove si possono impostare anche i promemoria
- [Guida alle iscrizioni agli eventi](../guides/event-registration.md) -- Configura le iscrizioni così i promemoria possono raggiungere i partecipanti
- [Creare calendari](./creating-calendars.md) -- Torna alla configurazione dei calendari

---
title: "Chiavi API, webhook e app collegate"
sidebar_label: "Impostazioni sviluppatore"
description: "Usa la sezione Sviluppatore delle Impostazioni di B1 Admin per creare chiavi API con ambiti limitati, configurare webhook con connettori Slack, Discord, Mailchimp o JSON grezzo, controllare le consegne e revocare le app collegate."
---

# Chiavi API, webhook e app collegate

<div class="article-intro">

Ogni integrazione di questa sezione si attiva da un unico punto di B1 Admin: la sezione **Sviluppatore** delle **Impostazioni**. Le sue tre schede ti permettono di creare **Chiavi API** per gli strumenti che chiamano B1, di creare **Webhook** che inviano gli eventi di B1 verso altri strumenti e di controllare le **App collegate** a cui è stato concesso l'accesso alla tua chiesa. Questa pagina illustra ogni scheda campo per campo; i dettagli tecnici di payload e firme si trovano nel [riferimento per sviluppatori](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica impostazioni chiesa** (il permesso **Impostazioni** > **Modifica** in [Ruoli e permessi](../settings/roles-permissions.md)). Ogni scheda della sezione Sviluppatore, e ogni azione al suo interno, verifica questo permesso.
- Sappi quale integrazione stai configurando: le pagine sotto [Integrazioni](./index.md) indicano se serve una chiave API, un webhook o nessuno dei due.

</div>

## Aprire la sezione Sviluppatore

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Impostazioni** e fai clic su **Impostazioni**.
2. Nell'elenco **Configurazione**, fai clic su **Sviluppatore**. La sezione si apre con tre schede a pillola: **Chiavi API**, **Webhook** e **App collegate**.

Puoi anche andare direttamente lì: **/settings/developer** apre la sezione sulla scheda **Chiavi API**, e **/settings/webhooks** la apre sulla scheda **Webhook**. Entrambi gli indirizzi reindirizzano alla pagina Impostazioni con la sezione Sviluppatore selezionata.

## Chiavi API

Una chiave API permette a un altro programma di agire in B1 per tuo conto. Usane una per [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude con una chiave](./claude.md) o per i tuoi script.

La scheda **Chiavi API** elenca ogni chiave con il **Nome**, la **Chiave** (il prefisso `cak_` seguito dai primi caratteri e da puntini di sospensione; la chiave completa non viene mostrata più), gli **Ambiti** (un chip per ambito), **Ultimo utilizzo** e **Scadenza**. Un trattino indica che la chiave non è mai stata usata o non scade mai. Quando non hai ancora chiavi, la scheda dice *Nessuna chiave API ancora.*

### Creare una chiave

1. Fai clic su **Nuova chiave API**.
2. Compila il modulo:
   - **Nome** -- Un'etichetta che dice a cosa serve la chiave, come *Integrazione Zapier*. Obbligatorio.
   - **Scadenza** -- Una data facoltativa dopo la quale la chiave smette di funzionare. *Lascia vuoto per una chiave che non scade mai.*
   - **Ambiti** -- Seleziona almeno uno. Gli ambiti sono raggruppati per risorsa (**persone**, **gruppi**, **donazioni**, **presenze**, **moduli**, **contenuti**, **messaggi**, **ruoli**, **impostazioni**, **flussi di lavoro**). Un ambito `write` include il `read` corrispondente. Vedi [Scegliere gli ambiti](#choosing-scopes).
3. Fai clic su **Salva**. Se manca il nome o non è selezionato alcun ambito, vedi *Il nome è obbligatorio* oppure *Seleziona almeno un ambito*.
4. Una finestra **Chiave API** mostra la chiave completa con la nota *Copia ora la tua chiave API: non verrà più mostrata.* Fai clic su **Copia** (diventa **Copiata**) e incolla la chiave nello strumento che stai collegando, poi fai clic su **Chiudi**.

:::warning
B1 memorizza solo un hash della chiave, quindi dopo aver chiuso la finestra non è più possibile vederla. Se la perdi, elimina la chiave e creane una nuova.
:::

Una chiave è legata alla persona che l'ha creata. Non può mai fare più di quanto consente il ruolo di quella persona, e gli ambiti la limitano ulteriormente. Se chi l'ha creata perde un permesso, anche ogni chiave da lui creata lo perde.

### Scegliere gli ambiti {#choosing-scopes}

| Ambito | Consente alla chiave di... |
|---|---|
| `people:read` / `people:write` | Vedere / aggiungere e modificare persone e nuclei familiari |
| `groups:read` / `groups:write` | Vedere / modificare gruppi e membri dei gruppi |
| `donations:read` / `donations:write` | Vedere / registrare donazioni |
| `attendance:read` / `attendance:write` | Vedere / registrare presenze, sessioni e check-in |
| `forms:write` | Gestire i moduli e i loro invii (non esiste un ambito di sola lettura separato) |
| `content:read` / `content:write` | Vedere / modificare i contenuti del sito web, le iscrizioni e le impostazioni di streaming |
| `messaging:read` / `messaging:write` | Leggere i messaggi / anche inviare SMS |
| `roles:read` / `roles:write` | Vedere / modificare i ruoli |
| `settings:read` / `settings:write` | Vedere / modificare le impostazioni della chiesa. **Obbligatorio** per Zapier, che registra i webhook per te |
| `workflows:read` / `workflows:write` | Vedere / eseguire e modificare i [flussi di lavoro](../serving/workflows.md) |

Dai a ogni chiave solo gli ambiti di cui ha bisogno la sua integrazione. Uno script che legge solo la tua rubrica ha bisogno di `people:read`, non di `settings:write`; uno Zap che si attiva alla creazione di nuove persone ha bisogno di `settings:write` più `people:read`.

### Eliminare una chiave

Fai clic sull'icona di eliminazione alla fine della riga della chiave e conferma *Eliminare la chiave API "nome"? Qualsiasi integrazione che la usa smetterà di funzionare.* L'accesso termina subito; nient'altro in B1 cambia. Non esiste un modulo di modifica per le chiavi: per cambiare gli ambiti o la scadenza di una chiave, creane una nuova ed elimina quella vecchia.

## Webhook {#webhooks}

Un webhook invia un messaggio fuori da B1 ogni volta che accade qualcosa che hai scelto: una persona viene aggiunta, arriva una donazione, viene inviato un modulo, e così via. B1 lo consegna a un URL che fornisci oppure, con un connettore, direttamente in Slack, Discord o Mailchimp.

La scheda **Webhook** elenca ogni webhook con il **Nome**, l'**URL**, il numero di **Eventi** e lo **Stato** (**Attivo** o **Disattivato**). Fai clic su una riga, o sulla sua icona di modifica, per aprirlo; l'icona di eliminazione lo rimuove dopo conferma *Eliminare il webhook "nome"?*. Se non ne hai ancora configurati, la scheda dice *Nessun webhook ancora -- Crea un webhook per avvisare strumenti esterni quando cambiano persone, gruppi o nuclei familiari.*

### Creare un webhook

1. Fai clic su **Nuovo webhook**.
2. Inserisci un **Nome**, per esempio *Zapier — nuovi membri*. Obbligatorio.
3. Scegli un **Tipo di connettore**. Questo decide cosa invia B1 e quali campi compaiono di seguito:
   - **Standard (JSON grezzo)** -- Un messaggio JSON firmato verso qualsiasi indirizzo HTTPS. Usalo per il tuo server o per qualsiasi strumento di automazione che accetti webhook in ingresso. Inserisci l'**URL del payload**.
   - **Slack** -- Messaggi di chat leggibili pubblicati in un canale Slack. Incolla l'URL Incoming Webhook del canale in **URL del payload**. Vedi [Slack e Discord](./slack-discord.md).
   - **Discord** -- Lo stesso per l'URL Incoming Webhook di un canale Discord.
   - **Mailchimp** -- Nessun URL. Inserisci la tua **Chiave API di Mailchimp** (*Si trova in Mailchimp in Account > Extra > Chiavi API. Viene memorizzata cifrata.*) e l'**ID del pubblico** (*Si trova in Mailchimp in Pubblico > Impostazioni > Nome del pubblico e predefiniti.*). Scegliere Mailchimp preseleziona anche gli eventi di persona, membro del gruppo e membro della lista che può sincronizzare, e nasconde gli altri. Vedi [Mailchimp](./services/mailchimp.md).
4. Lascia **Attivo** acceso. Disattivalo per conservare la configurazione del webhook senza inviare nulla.
5. Sotto **Eventi**, seleziona ogni evento che il webhook deve ricevere (almeno uno). Vedi [Eventi a cui puoi iscriverti](#webhook-events).
6. Fai clic su **Salva**. B1 verifica il modulo (*Il nome è obbligatorio*, *L'URL è obbligatorio*, *La chiave API è obbligatoria*, *L'ID del pubblico è obbligatorio*, *Seleziona almeno un evento*) e, per un **URL del payload**, rifiuta indirizzi che non usano `https`, che puntano a `localhost` o a una rete privata, o che non si risolvono. Per Mailchimp, B1 verifica la chiave e il pubblico presso Mailchimp prima di salvare.
7. Per un webhook **Standard**, **Slack** o **Discord**, compare una sola volta una finestra **Segreto di firma**: *Copia ora il tuo segreto di firma: non verrà più mostrato. Usalo per verificare l'intestazione X-B1-Signature di ogni consegna.* Fai clic su **Copia**, conserva il segreto con la tua integrazione, poi su **Chiudi**. Slack, Discord e la maggior parte degli strumenti di automazione ignorano la firma, quindi ti serve il segreto solo se il tuo codice verificherà le consegne (vedi [Verificare le firme](/docs/developer/api/webhooks#verifying-signatures)). I webhook Mailchimp non hanno segreto.

:::info
Zapier crea qui i propri webhook quando attivi uno Zap (con nomi come *Zapier — person.created*) e li rimuove quando lo disattivi. Non devi aggiungerli a mano, ma compaiono in questo elenco e puoi controllarne le consegne come tutti gli altri.
:::

### Eventi a cui puoi iscriverti {#webhook-events}

Gli eventi sono raggruppati in base al record che descrivono:

| Gruppo | Eventi |
|---|---|
| Persone | `person.created`, `person.updated`, `person.destroyed` |
| Gruppi | `group.created`, `group.updated`, `group.destroyed` |
| Membri dei gruppi | `group.member.added`, `group.member.removed`, `group.member.requested` (qualcuno chiede di entrare in un gruppo) |
| Nuclei familiari | `household.created`, `household.updated`, `household.destroyed` |
| Donazioni | `donation.created`, `donation.updated`, `donation.completed` (una donazione in sospeso viene incassata), `donation.refunded` |
| Donazioni ricorrenti | `subscription.created`, `subscription.cancelled` |
| Presenze | `attendance.recorded`, `attendance.checkout` |
| Sessioni | `session.created` |
| Moduli | `form.submission.created` |
| Eventi del calendario | `event.created`, `event.updated`, `event.destroyed` |
| Iscrizioni | `registration.created`, `registration.cancelled` |
| Liste salvate | `list.member.added`, `list.member.removed` |

Un webhook **Mailchimp** può usare solo gli eventi di persona, membro del gruppo e membro della lista. Per il contenuto di ciascun payload, vedi il [riferimento per sviluppatori dei webhook](/docs/developer/api/webhooks#event-catalog).

### Test, segreti e consegne

Apri un webhook esistente per vedere due pulsanti in più sotto gli eventi e un elenco **Consegne recenti** sotto il modulo:

- **Invia evento di prova** (il pulsante riporta **Invio…** mentre lavora) -- Invia un payload di esempio per il primo evento selezionato, usando l'indirizzo, il formato e la firma reali del webhook, e aggiunge il risultato a **Consegne recenti** così puoi vedere la risposta. Per un webhook **Mailchimp** il test verifica invece la tua chiave e il pubblico presso Mailchimp (così nessun iscritto finto viene scritto nel tuo pubblico) e non aggiunge una riga.
- **Rigenera segreto** (non mostrato per Mailchimp) -- Dopo aver confermato *Rigenerare il segreto di firma? Il segreto attuale smette di funzionare immediatamente.*, una nuova finestra **Segreto di firma** mostra il sostituto una sola volta. Aggiorna subito la tua integrazione.
- **Consegne recenti** -- Le ultime 50 consegne con **Evento**, **Stato**, **Tentativi**, **Risposta** (il codice di stato HTTP restituito dal tuo endpoint, oppure un trattino) e **Data**. Finché non è stato inviato nulla, riporta *Nessuna consegna ancora.* Fai clic su una riga per aprire **Dettaglio consegna**, che mostra il **Payload** esatto inviato da B1 e il **Corpo della risposta** ricevuto. Fai clic su **Rispedisci** su una riga per mettere in coda di nuovo lo stesso payload, ad esempio dopo aver corretto il tuo endpoint.

Stati delle consegne:

| Stato | Significato |
|---|---|
| **pending** (in attesa) | In coda; un processo in background la invia entro circa un minuto |
| **succeeded** (riuscita) | Il tuo endpoint ha risposto con uno stato 2xx |
| **failed** (fallita) | L'ultimo tentativo non ha ottenuto un 2xx (oppure è scaduto dopo 10 secondi); B1 riproverà con intervalli crescenti, da un minuto fino a qualche giorno |
| **exhausted** (esaurita) | Tutti i tentativi sono falliti, oppure il webhook è stato disattivato prima dell'invio; B1 ha smesso di riprovare questa consegna |

:::warning
Tre consegne esaurite di seguito portano automaticamente il webhook su **Disattivato**, così un endpoint non funzionante non continua a fallire all'infinito. Correggi l'endpoint, apri il webhook, riattiva **Attivo** e salva. Qualsiasi consegna riuscita azzera il conteggio dei fallimenti.
:::

### Modificare o eliminare un webhook

Apri il webhook, cambia il campo che ti serve (compreso il **Tipo di connettore** o gli eventi selezionati) e fai clic su **Salva**. Fai clic su **Elimina** nel modulo, oppure sull'icona di eliminazione nell'elenco, per rimuoverlo; le consegne si fermano subito. Eliminare un webhook creato da Zapier interrompe quello Zap finché non lo disattivi e riattivi.

## App collegate

La scheda **App collegate** elenca le app con cui hai effettuato l'accesso usando il tuo account B1, ad esempio [Claude](./claude.md) collegato tramite il suo connettore B1. Ogni riga mostra il nome dell'**Applicazione**, gli **Ambiti** che hai approvato al momento dell'accesso, la data in cui è stata **Autorizzata** e la data in cui il suo accesso **Scade**. Le connessioni scadute scompaiono dall'elenco da sole; finché non si collega un'app, la scheda dice *Nessuna app è stata ancora autorizzata.*

Per interrompere l'accesso di un'app, fai clic su **Revoca** e conferma *Revocare l'accesso per "nome"?*. L'app smette di funzionare alla sua richiesta successiva; per usarla di nuovo, effettua di nuovo l'accesso a B1 dall'app.

:::tip
Le App collegate elencano solo le app che hanno effettuato l'accesso con il tuo account. Un'app a cui hai dato una **chiave API** non compare qui: eliminane la chiave nella scheda **Chiavi API**.
:::

## Articoli correlati

- [Integrazioni](./index.md) -- Quale integrazione richiede una chiave, un webhook o nessuno dei due
- [Slack e Discord](./slack-discord.md) -- Notifiche in chat tramite un webhook con connettore Slack o Discord
- [Mailchimp](./services/mailchimp.md) -- Sincronizzazione del pubblico tramite il connettore Mailchimp
- [Zapier](./zapier.md) -- Una piattaforma di automazione che usa una chiave API e registra i webhook per te
- [Ruoli e permessi](../settings/roles-permissions.md) -- Concedere il permesso Modifica impostazioni chiesa
- [Chiavi API](/docs/developer/api/api-keys), [Webhook](/docs/developer/api/webhooks) e [App collegate e OAuth](/docs/developer/api/connected-apps) -- Riferimento per sviluppatori su payload, intestazioni, firme ed endpoint REST dietro queste schede

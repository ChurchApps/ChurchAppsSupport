---
title: "Zapier"
description: "Collega B1 Admin a Zapier per avviare automazioni su nuove persone, donazioni e membri dei gruppi, e scrivere i record di nuovo in B1 senza scrivere codice."
---

# Zapier

<div class="article-intro">

L'app ufficiale B1.church su Zapier permette a uno Zap di reagire agli eventi della tua chiesa (nuova persona, nuova donazione, nuovo membro di un gruppo, …) e di scrivere i record in B1. Nessun codice, nessuna infrastruttura: lo configuri nell'editor drag-and-drop di Zapier, incolli una chiave API e attivi lo Zap.

</div>

:::caution In attesa dell'approvazione di Zapier
L'app B1.church è costruita e funzionante, ma è ancora in attesa della revisione di Zapier prima di comparire pubblicamente nel catalogo app dell'editor degli Zap. Fino all'approvazione, può usarla solo chi ha un invito. Tutto quello che segue descrive come funzionerà una volta approvata.
:::

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Un account [Zapier](https://zapier.com) (il piano gratuito basta per qualche Zap)
- Un amministratore della chiesa con il permesso **Modifica impostazioni** in B1Admin (dovrai creare una chiave API)
- Un'idea di ciò che vuoi fare, ad esempio "quando una persona viene aggiunta in B1, aggiungila alla mia lista Mailchimp"

</div>

## Trigger, azioni e ricerche {#triggers-and-actions}

### Trigger

Esiste un trigger per ogni [evento webhook](../../developer/api/webhooks.md#event-catalog) di B1, 25 in tutto. Ogni trigger richiede l'ambito **`settings:write`**, perché attivare lo Zap registra un webhook per esso. L'ultima colonna è l'ambito extra che permette a Zapier di caricare record reali della tua chiesa quando provi il trigger. Senza quell'ambito, oppure dove la colonna dice *solo esempio*, il test usa un esempio integrato e il trigger funziona comunque.

| Trigger | Evento di B1 | Si attiva quando | Ambito per i dati di test reali |
|---|---|---|---|
| Nuova persona | `person.created` | Una persona viene aggiunta | `people:read` |
| Persona aggiornata | `person.updated` | Un record di persona viene modificato | `people:read` |
| Persona eliminata | `person.destroyed` | Una persona viene eliminata o anonimizzata | Solo esempio |
| Nuovo gruppo | `group.created` | Viene creato un gruppo | Non serve |
| Gruppo aggiornato | `group.updated` | Le impostazioni di un gruppo vengono modificate | Non serve |
| Gruppo eliminato | `group.destroyed` | Un gruppo viene eliminato | Solo esempio |
| Nuovo membro del gruppo | `group.member.added` | Una persona viene aggiunta a un gruppo | `groups:read` |
| Membro del gruppo rimosso | `group.member.removed` | Una persona viene rimossa da un gruppo | Solo esempio |
| Nuova richiesta di adesione al gruppo | `group.member.requested` | Una persona chiede di entrare in un gruppo che richiede approvazione | Solo esempio |
| Nuovo nucleo familiare | `household.created` | Viene creato un nucleo familiare | `people:read` |
| Nucleo familiare aggiornato | `household.updated` | Un nucleo familiare viene modificato | `people:read` |
| Nucleo familiare eliminato | `household.destroyed` | Un nucleo familiare viene eliminato | Solo esempio |
| Nuova donazione | `donation.created` | Un'offerta viene registrata, manualmente o con le donazioni online | `donations:read` |
| Donazione aggiornata | `donation.updated` | Una donazione esistente viene modificata | `donations:read` |
| Nuova registrazione di presenza | `attendance.recorded` | La presenza di una persona viene registrata, con il check-in oppure segnandola come presente | Solo esempio |
| Nuovo check-out dalle presenze | `attendance.checkout` | Una persona viene registrata in uscita da un culto o da una classe | Solo esempio |
| Nuova sessione di presenze | `session.created` | Viene creata una sessione di presenze (un incontro di gruppo o di culto in una data) | Solo esempio |
| Nuova risposta a un modulo | `form.submission.created` | Un modulo viene inviato | `forms:write` |
| Nuovo evento | `event.created` | Viene creato un evento del calendario | Solo esempio |
| Evento aggiornato | `event.updated` | Un evento del calendario viene modificato | Solo esempio |
| Evento eliminato | `event.destroyed` | Un evento del calendario viene eliminato | Solo esempio |
| Nuova registrazione | `registration.created` | Qualcuno si iscrive a un evento | Solo esempio |
| Registrazione annullata | `registration.cancelled` | Un'iscrizione a un evento viene annullata | Solo esempio |
| Nuovo membro della lista | `list.member.added` | L'aggiornamento notturno aggiunge una persona a una lista salvata | Solo esempio |
| Membro della lista rimosso | `list.member.removed` | L'aggiornamento notturno rimuove una persona da una lista salvata | Solo esempio |

Due di questi si comportano diversamente da quanto suggerisce il nome:

- **Nuova donazione** si attiva una sola volta, quando l'offerta viene registrata per la prima volta. Non si attiva di nuovo quando un'offerta in sospeso (ad esempio un bonifico ancora in fase di accredito) si completa in seguito.
- **Nuovo membro della lista** e **Membro della lista rimosso** si attivano solo per una [lista salvata](../people/lists.md#nightly-refresh) con **Aggiorna ogni notte** selezionato, e si attivano durante quell'aggiornamento notturno, non nel momento in cui una persona inizia o smette di corrispondere.

### Azioni

| Azione | Cosa fa | Ambito |
|---|---|---|
| Crea persona | Aggiunge una nuova persona a partire da nome, cognome e, facoltativamente, email e cellulare | `people:write` |
| Aggiorna persona | Modifica nome, cognome, email, cellulare o stato di appartenenza di una persona. I campi lasciati vuoti mantengono il valore attuale | `people:write` |
| Aggiungi donazione | Registra una donazione, con un fondo facoltativo. Lascia vuoto **Persona** per un'offerta anonima | `donations:write` |
| Aggiungi membro al gruppo | Aggiunge una persona a un gruppo | `groups:write` |
| Rimuovi membro dal gruppo | Rimuove una persona da un gruppo. Fa fallire lo Zap se la persona non è nel gruppo | `groups:write` |
| Trova persona | Cerca una persona per ID, email o nome. Fa fallire lo Zap se nessuno corrisponde | `people:read` |

L'app non ha un'azione per aggiungere una persona a una lista salvata, creare un nucleo familiare o registrare una presenza.

### Ricerche

| Ricerca | Cosa fa | Ambito |
|---|---|---|
| Trova persona | Trova una persona per ID, email o nome | `people:read` |
| Trova gruppo | Trova un gruppo per il suo nome esatto, senza distinguere maiuscole e minuscole | Non serve |
| Trova o crea persona | Esegue Trova persona e, se nessuno corrisponde, crea la persona | `people:write` |

**Trova persona** usa il primo tra ID, email e nome che compili. Un'email deve corrispondere all'intero indirizzo (a parte le maiuscole), mentre un nome può corrispondere a una parte di un nome; quando più persone corrispondono a un nome, si usa la prima per cognome. Esiste sia come ricerca sia come azione. La ricerca non restituisce nulla se nessuno corrisponde, mentre l'azione ferma lo Zap con un errore. Usa **Trova o crea persona** quando una persona che non è ancora in B1 deve essere aggiunta.

Puoi combinarli liberamente con una qualsiasi delle oltre 7.000 app supportate da Zapier.

## Configurazione {#setup}

### 1. Crea una chiave API B1 {#1-create-a-b1-api-key}

1. In B1Admin vai su **Impostazioni → Sviluppatori → Chiavi API**.
2. Clicca su **Nuova chiave API**, dalle un nome come "Zapier", e seleziona gli ambiti di cui lo Zap ha bisogno.
3. **Importante:** includi sempre l'ambito **`settings:write`**. Zapier verifica la chiave con l'elenco dei webhook di B1 quando la colleghi, e i trigger di B1 registrano un webhook per tuo conto quando lo Zap viene attivato: entrambe le operazioni richiedono `settings:write`. Una chiave senza di esso fallisce il test di connessione, anche se i tuoi Zap usano solo azioni di B1.
4. Concedi anche gli ambiti che i trigger, le azioni e le ricerche richiedono. Le tabelle sopra li elencano. Ad esempio, l'azione "Aggiungi donazione" richiede `donations:write` e "Crea persona" richiede `people:write`.
5. Salva. La chiave `cak_…` completa viene mostrata **una sola volta**: copiala.

### 2. Collega Zapier a B1 {#2-connect-zapier-to-b1}

1. In Zapier, crea un nuovo Zap.
2. Quando scegli per la prima volta un trigger o un'azione di B1, Zapier ti chiede di **Accedere a B1.church**.
3. Incolla la chiave API del passaggio 1 in **API Key** (lascia vuoto **API URL**) e clicca su **Sì, continua**. Zapier la verifica con la tua chiesa.

La connessione viene salvata in Zapier e riutilizzata da ogni Zap del tuo account.

### 3. Costruisci lo Zap {#3-build-the-zap}

Scegli un trigger, poi aggiungi uno o più passaggi di azione. Di seguito alcuni esempi.

## Ricette comuni {#common-recipes}

### Aggiungi le nuove persone di B1 a Mailchimp {#add-new-b1-people-to-mailchimp}

- **Trigger**: B1: Nuova persona
- **Azione**: Mailchimp: Aggiungi/Aggiorna iscritto. Collega `name__first`, `name__last`, `contactInfo__email` di B1 ai campi Nome / Cognome / Email di Mailchimp.

### Pubblica le donazioni in un canale Slack con una scheda più ricca del connettore integrato {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Trigger**: B1: Nuova donazione
- **Azione**: Slack: Invia messaggio nel canale. Componi qualsiasi layout (pulsanti, allegati, ecc.) che il [connettore Slack integrato](./slack-discord.md) non permette.

### Aggiungi i nuovi membri dei gruppi a un Gruppo Google {#add-new-group-members-to-a-google-group}

- **Trigger**: B1: Nuovo membro del gruppo
- **Azione**: Filtro di Zapier: continua solo se il `groupId` del trigger è il gruppo di B1 che ti interessa
- **Azione**: B1: Trova persona (usa il `personId` del trigger per recuperare l'email)
- **Azione**: Gruppi Google: Aggiungi membro

### Inoltra le risposte ai moduli a un gestionale di progetti {#forward-form-submissions-to-a-project-tracker}

- **Trigger**: B1: Nuova risposta a un modulo
- **Azione**: Notion / Linear / Asana / Trello: Crea pagina / problema / compito

## Come funzionano i trigger {#how-triggers-work-under-the-hood}

I trigger sono **REST hook**, non polling: Zapier non interroga B1 ogni 15 minuti. Quando attivi lo Zap, Zapier chiede a B1 di registrare un webhook che punta a un URL privato di Zapier; quando l'evento si verifica, B1 invia il messaggio a Zapier e il tuo Zap parte **in pochi secondi**. Se disattivi lo Zap, Zapier chiede a B1 di eliminare il webhook: nessuna iscrizione orfana.

Questo significa che il trigger si attiva solo per gli eventi che si verificano **dopo** l'attivazione dello Zap. Non c'è recupero retroattivo: attivare uno Zap non riproduce le donazioni di ieri.

## Limiti e note {#limits--notes}

- **Più Zap con lo stesso trigger** registrano ciascuno il proprio webhook di B1: non ci sono conflitti, ma è utile saperlo se controlli **Impostazioni → Sviluppatori → Webhook** e ti chiedi perché compaiano tre righe identiche `Zapier — donation.created`.
- **Dati di test nella configurazione dello Zap.** Quando costruisci uno Zap, Zapier chiede dei dati di esempio per mappare i campi. Per persone, gruppi, membri dei gruppi, nuclei familiari, donazioni e risposte ai moduli recupera i record recenti della tua chiesa, purché la chiave abbia l'ambito di lettura indicato nella tabella dei trigger. Per ogni altro trigger, e quando la chiave non ha quell'ambito, usa un esempio integrato.
- **Gli errori delle azioni compaiono come errori dello Zap** nella cronologia delle attività di Zapier. Causa comune: una chiave API senza l'ambito giusto (ad esempio, l'azione "Aggiungi donazione" richiede `donations:write`). Crea di nuovo la chiave con gli ambiti corretti e ricollegala in Zapier.
- **Quote delle chiamate API in uscita**: ogni chiamata API di B1 da un'azione conta sulla quota di attività di Zapier, non su nulla lato B1.

## Risoluzione dei problemi {#troubleshooting}

- **"Autenticazione non riuscita"** durante la connessione: la chiave API è errata, eliminata oppure non ha `settings:write`. Crea in B1Admin una nuova chiave con `settings:write` più gli ambiti delle risorse usate dallo Zap (gli ambiti non si possono modificare su una chiave esistente), poi aggiorna la connessione.
- **Il trigger non si attiva mai**: verifica che il webhook sia stato effettivamente registrato. In B1Admin, **Impostazioni → Sviluppatori → Webhook** dovrebbe ora mostrare una riga chiamata "Zapier — &lt;evento&gt;". Se non c'è, probabilmente la chiave API non aveva `settings:write` quando hai attivato lo Zap. Correggi la chiave, disattiva lo Zap e riattivalo.
- **Il trigger si attiva due volte**: Zapier a volte reinvia un evento se la conferma è andata persa. Se ti serve una deduplicazione rigorosa, usa un passaggio "Filtro di Zapier" su un ID univoco (ad esempio, l'`id` della persona).

## Vedi anche {#see-also}

- [Slack e Discord](./slack-discord.md): notifiche in chat più semplici, senza Zapier
- [Webhook (riferimento per sviluppatori)](/docs/developer/api/webhooks)

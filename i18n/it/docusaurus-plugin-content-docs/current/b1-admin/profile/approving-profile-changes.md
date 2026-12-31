---
title: "Approvare le modifiche ai profili"
description: "Verifica e approva le richieste di modifica del profilo dei membri in B1 Admin, e configura il Gruppo di approvazione dell'anagrafe che le riceve."
---

# Approvare le modifiche ai profili

<div class="article-intro">

Quando la tua chiesa richiede l'approvazione dell'amministratore per gli aggiornamenti dei profili, i membri inviano le modifiche tramite l'app B1 e queste richieste compaiono come compiti in B1 Admin. Questa guida spiega come verificarle e approvarle.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Devi essere membro del gruppo designato come **Gruppo di approvazione dell'anagrafe** in **Mobile &rarr; Portale membri**
- Se non è stato configurato alcun gruppo di approvazione, le modifiche ai profili vengono applicate subito, senza revisione, e i genitori non possono inviare modifiche per i figli dall'app

</div>

## Dove trovare le richieste in attesa {#where-to-find-pending-requests}

Quando un membro invia una modifica al profilo, questa compare come compito assegnato al tuo gruppo di approvazione. Puoi trovarla in due posti:

**Dalla Dashboard (la tua pagina iniziale):**
1. Accedi a B1 Admin: la Dashboard si carica automaticamente.
2. Nella sezione **I miei compiti**, clicca su **Tutti i compiti**. (I miei compiti elenca solo i compiti aperti assegnati personalmente a te.)
3. Clicca sulla scheda **Assegnati ai miei gruppi**. Eventuali richieste di modifica del profilo in attesa saranno elencate lì.

**Da Servizio &rarr; Il mio lavoro:**
1. Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin) ed espandi **Servizio**.
2. Clicca su **Il mio lavoro**.
3. Clicca sulla scheda **Assegnati ai miei gruppi** sotto Compiti.

## Notifica all'arrivo di una richiesta {#request-notification}

Quando un membro invia una modifica del profilo, ogni membro del Gruppo di approvazione dell'elenco (eccetto chi l'ha inviata) riceve subito una notifica B1 e un'email, a meno che le sue [preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) non disattivino quell'email. Entrambe dicono "Una richiesta di modifica del profilo è in attesa di revisione." e il link **Visualizza dettagli** nell'email apre l'attività in B1 Admin.

Ogni revisore riceve una notifica ogni volta che il membro salva, anche se il salvataggio contiene più modifiche. Se il membro ha già una richiesta aperta di modifica del proprio profilo in attesa di revisione, non parte alcuna nuova notifica; la nuova richiesta compare comunque nell'elenco delle attività.

## Verificare e approvare una richiesta {#reviewing-and-approving-a-request}

1. Clicca sul compito di modifica del profilo per aprirlo. Il titolo è *Modifiche al profilo di* seguito dal nome della persona.
2. Sotto **Modifiche richieste** vedrai ogni campo che il membro vuole aggiornare, insieme al nuovo valore inviato. Se la richiesta è stata inviata da una persona diversa da quella a cui si riferisce la modifica, una riga sopra l'elenco riporta **Inviata da** *richiedente* **per** *persona* (ad esempio, "Inviata da Jane Smith per Emma Smith").
3. Verifica le modifiche.
4. Clicca su **Applica** per approvare e salvare le modifiche nel suo profilo.

Una richiesta per aggiungere un familiare mostra il titolo, il nome, il ruolo nel nucleo e il cellulare della nuova persona su un'unica riga (ad esempio, *Sig. Mario Rossi · Figlio · 555-0100*), insieme all'email e alla foto fornite dal membro, se presenti. Applicandola, la persona viene creata nel nucleo familiare del membro con questi dati, comprese email e foto.

Una richiesta può includere il nome della persona, la foto, la data di nascita, la data dell'anniversario, l'email, l'indirizzo e il telefono di casa, cellulare o lavoro. Alcuni tipi di modifica appaiono diversi nell'elenco:

- **Nuova foto** mostra l'immagine caricata. Applicandola, la foto della persona viene sostituita.
- **Rimuovi foto** compare quando il membro ha toccato **Rimuovi foto** nell'app. Applicandola, la foto viene eliminata e la sua scheda mostra l'immagine predefinita.
- **Anniversario** mostra la nuova data dell'anniversario. Applicandola, la data viene salvata nella scheda della persona.
- **I campi personalizzati della tua chiesa** compaiono con il loro nome quando la chiesa [consente ai membri di modificarli](../settings/custom-fields.md#showing-a-field-to-members). Un elenco di scelte è separato da virgole, e un campo sì/no mostra *Sì* o *No*. Per applicare queste modifiche devi avere il permesso di modificare le persone. Se un campo personalizzato non può essere salvato, un messaggio ne spiega il motivo, nessuna parte della richiesta viene applicata e l'attività resta aperta.

Il compito si chiude automaticamente una volta applicate le modifiche.

## Richieste di un genitore per un figlio {#requests-for-a-child}

Un genitore può chiedere modifiche al profilo del figlio dall'app B1 (vedi [Modificare il profilo di un figlio](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Queste richieste arrivano sempre al tuo Gruppo di approvazione dell'anagrafe per la revisione; non vengono mai salvate direttamente. Il titolo del compito è *Modifiche al profilo di* il nome del figlio *(inviata da* il nome del genitore*)*, e il riquadro **Modifiche richieste** mostra **Inviata da** *genitore* **per** *figlio*. Applicando la richiesta si aggiorna la scheda del figlio.

B1 accetta queste richieste solo quando:

- chi la invia è il **Capofamiglia** o il **Coniuge** del suo nucleo familiare (e non risulta avere meno di 18 anni),
- la persona da modificare fa parte dello stesso nucleo familiare con il ruolo **Figlio** (e non risulta avere 18 anni o più), e
- la tua chiesa ha un Gruppo di approvazione dell'anagrafe configurato.

I genitori possono in questo modo cambiare foto, nome e recapiti di un figlio, ma non possono aggiungere familiari dal profilo di un figlio. Per permettere a un genitore di modificare il profilo di un figlio, assicurati che i ruoli nel nucleo familiare siano impostati correttamente nel [riquadro del nucleo familiare](../people/adding-people.md#managing-households).

## Configurare il gruppo di approvazione {#setting-up-the-approval-group}

Se la tua chiesa vuole che le modifiche ai profili richiedano un'approvazione, è necessario prima configurare un Gruppo di approvazione dell'anagrafe.

1. Apri il menu Jump ed espandi **Mobile**.
2. Clicca su **Portale membri** (la pagina "Impostazioni del portale").
3. Sotto **Gruppo di approvazione dell'anagrafe**, seleziona il gruppo i cui membri devono verificare le richieste di modifica dei profili.
4. Clicca su **Salva**.

Ogni membro di quel gruppo vedrà le richieste di modifica dei profili in arrivo sotto **Assegnati ai miei gruppi** nella propria Dashboard, e riceve una notifica quando ne arriva una (vedi [Notifica all'arrivo di una richiesta](#request-notification)).

Lo stesso Gruppo di approvazione dell'anagrafe verifica anche le **richieste di eliminazione dell'account**: vedi [Verificare le richieste di eliminazione dell'account](./account-deletion.md).

:::tip
Assicurati che gli approvatori siano effettivamente membri del gruppo configurato: solo i membri del gruppo vedranno le richieste.
:::

## Articoli correlati {#related-articles}

- [Gestire il tuo profilo](./managing-profile.md) — modifica le impostazioni del tuo account
- [Verificare le richieste di eliminazione dell'account](./account-deletion.md) — lo stesso flusso di verifica da parte del gruppo di approvazione per l'eliminazione dell'account
- [Modificare il tuo profilo](../../b1-church/getting-started/editing-your-profile.md) — cosa vedono i membri quando inviano una modifica al profilo

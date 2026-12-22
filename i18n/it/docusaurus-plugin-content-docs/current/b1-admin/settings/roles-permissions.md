---
title: "Ruoli e permessi"
description: "Configura i ruoli in B1 Admin per controllare cosa il personale e i volontari possono vedere e modificare, dalle donazioni e presenze alle persone e ai gruppi."
---

# Ruoli e permessi

<div class="article-intro">

I ruoli ti permettono di controllare cosa possono fare i diversi utenti all'interno del tuo account ChurchApps. Puoi creare ruoli personalizzati per il personale, i volontari e gli altri membri del team, ciascuno con il proprio livello di accesso, per proteggere i tuoi dati.

</div>

## Video tutorial

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'accesso da Amministratore di dominio oppure un ruolo con il permesso di gestire i ruoli
- Prepara un elenco dei membri del team e delle aree a cui devono accedere
- Esamina le categorie di permessi disponibili qui sotto per pianificare i tuoi ruoli

</div>

## Accedere ai ruoli

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra) ed espandi **Impostazioni**.
2. Clicca su **Ruoli**.
3. La pagina Ruoli mostra tutti i ruoli attualmente definiti per la tua chiesa. La colonna **Membri** indica quanti utenti ci sono in ciascun ruolo, e la riga **(Tutti)** indica **Tutti gli utenti**.

Le pagine dei ruoli richiedono il permesso **Visualizza ruoli e utenti**; per cambiare qualsiasi cosa serve **Modifica ruoli e utenti** (entrambi nella sezione **Persone e gruppi**). Chi ha **Visualizza ruoli e utenti** ma non **Modifica impostazioni della chiesa** vede comunque **Impostazioni** nel menu Jump, ma si apre direttamente su questa pagina Ruoli. Il pulsante **Aggiungi ruolo** e la riga **(Tutti)** compaiono solo a chi può modificare i ruoli, e il link **Modifica** nella riga di un ruolo richiede anche il permesso di visualizzare le persone.

## Creare un ruolo

Clicca su **Aggiungi ruolo** in cima alla pagina Ruoli. Il menu offre:

- **Aggiungi ruolo personalizzato** -- Apre un modulo **Modifica ruolo** sopra l'elenco. Inserisci un **Nome ruolo** e clicca su **Salva**. Il nuovo ruolo inizia senza permessi.
- **Aggiungi ruolo "Contabilità"**, **Aggiungi ruolo "Personale della chiesa"**, **Aggiungi ruolo "Amministratore contenuti"** e **Aggiungi ruolo "Amministratore lezioni"** -- Ruoli già pronti con un insieme sensato di permessi selezionati. B1 chiede conferma, poi crea il ruolo. Puoi modificarne i permessi in seguito come per qualsiasi altro ruolo.

## Rinominare o eliminare un ruolo

Passa sopra la riga di un ruolo e clicca su **Modifica**. Nel modulo **Modifica ruolo**, cambia il **Nome ruolo** e clicca su **Salva**, oppure clicca su **Elimina** e conferma per rimuovere il ruolo. Il ruolo **Amministratori di dominio** non può essere eliminato.

## Capire la pagina di un ruolo

Clicca sul nome di un ruolo per aprire la sua pagina. Ha due pannelli:

- **Membri** (a sinistra) -- Le persone nel ruolo, con nome ed email.
- **Modifica permessi** (a destra) -- I permessi che puoi assegnare al ruolo.

La riga **(Tutti)** apre una pagina per i permessi che si applicano a ogni utente della tua chiesa; non ha un elenco di membri.

## Aggiungere utenti a un ruolo {#adding-users-to-a-role}

1. Apri il ruolo e clicca su **Aggiungi** nel pannello **Membri**. Si apre un modulo **Aggiungi a** per quel ruolo.
2. Scrivi un nome o un'email nella casella di ricerca e clicca sul pulsante di ricerca.
3. Clicca sul pulsante di aggiunta accanto alla persona. Viene aggiunta subito al ruolo, e B1 offre di inviarle un'email di invito per accedere.
4. Se la persona non è ancora nella tua chiesa, clicca su **Crea nuovo utente** sotto i risultati della ricerca, inserisci **Nome**, **Cognome** ed **Email**, e clicca su **Salva**.

Per cambiare il nome o l'email di un membro, clicca sull'icona di modifica nella sua riga.

## Rimuovere utenti da un ruolo

1. Apri il ruolo che contiene l'utente da rimuovere.
2. Trova la persona nell'elenco **Membri**.
3. Clicca sull'icona di eliminazione nella sua riga e conferma.

La tua chiesa deve sempre avere almeno un Amministratore di dominio, quindi l'ultimo membro di **Amministratori di dominio** non può essere rimosso. B1 mostra "È richiesto almeno un Amministratore di dominio. Aggiungine un altro prima di rimuovere questo." L'unico Amministratore di dominio non può nemmeno lasciare la chiesa o eliminare il proprio account finché qualcun altro non viene aggiunto ad **Amministratori di dominio**.

## Configurare i permessi {#configuring-permissions}

Ogni ruolo può ricevere accesso ad aree specifiche di B1 Admin. Nel pannello **Modifica permessi**, i permessi sono raggruppati in sezioni che puoi espandere, come **Presenze**, **Contenuti**, **Donazioni**, **Moduli e piani**, **Lezioni**, **Messaggistica**, **Persone e gruppi** e **Attività**. Scrivi nella casella **Filtra permessi** per mostrare solo i permessi corrispondenti.

Seleziona o deseleziona un permesso per concederlo o rimuoverlo dal ruolo. Ogni modifica viene salvata subito; non c'è un pulsante Salva. Nota che **Modifica impostazioni della chiesa**, che apre la pagina Impostazioni, si trova nella sezione **Contenuti**. Ogni intestazione di sezione mostra quanti dei suoi permessi ha il ruolo, ad esempio **2 su 5**, e il conteggio si aggiorna mentre selezioni e deselezioni le caselle.

### Permessi per le donazioni

La sezione **Donazioni** ha questi permessi:

- **Visualizza riepiloghi donazioni** -- vedere la sezione Donazioni, incluse le pagine Riepilogo, Lotti, Fondi, Campagne e Dichiarazioni di donazione.
- **Visualizza donazioni** -- vedere le singole donazioni, come le offerte all'interno di un lotto, e la pagina [Donazioni non riuscite](../donations/failed-gifts.md).
- **Modifica donazioni** -- controllo completo: aggiungere, modificare ed eliminare donazioni e lotti, [chiudere e riaprire i lotti](../donations/batches.md#closing-and-reopening-a-batch), riprovare le donazioni non riuscite ed eseguire [Importa donazioni mancanti](../donations/stripe-import.md).
- **Inserisci donazioni** -- aggiungere lotti, aprirli e inserire, modificare o eliminare donazioni, ma solo nei lotti ancora aperti. Chi ha solo questo permesso non vede i lotti chiusi, non può eliminare lotti, chiuderli o riaprirli, stampare o esportare l'elenco dei lotti, né modificare le offerte arrivate tramite le donazioni online.
- **Modifica impostazioni** -- gestire le impostazioni delle donazioni.

Chi ha **Inserisci donazioni** ma non **Visualizza riepiloghi donazioni** vede solo la pagina **Lotti** nella sezione **Donazioni**, con i lotti aperti. **Inserisci donazioni** da solo basta a un team di conteggio per aprire un lotto e vedere le offerte che ha inserito; non attivare **Visualizza donazioni** così non vedono i lotti chiusi né la cronologia delle offerte di nessuno. Vedi [Chi può modificare un lotto](../donations/batches.md#who-can-change-a-batch) per i dettagli, e [Chi può vedere cosa](../donations/index.md#who-can-see-what) per ogni pagina delle Donazioni.

### Permessi per i contenuti

La sezione **Contenuti** riguarda il sito web, i sermoni, i calendari e le iscrizioni:

- **Modifica contenuti** -- modificare le pagine del sito, blocchi e aspetto, calendari ed eventi, la navigazione del portale membri e le notifiche push. La maggior parte dei Calendari e delle pagine del Sito richiede questo permesso.
- **Modifica servizi** -- gestire gli orari delle dirette e le impostazioni dello streaming nella sezione Sermoni. È un permesso diverso da **Modifica servizi** nella sezione **Presenze**, che controlla la configurazione delle presenze (campus, servizi e orari dei servizi); controlla l'intestazione della sezione quando lo assegni.
- **Visualizza iscrizioni** e **Modifica iscrizioni** -- leggere l'elenco dei partecipanti a un evento, oppure anche registrare pagamenti, rimborsi e annullamenti. Vedi [Gestire le iscrizioni](../calendars/managing-registrations.md).
- **Risolvi conflitti del calendario e approvazioni** -- approvare o respingere le richieste per sale, risorse ed eventi nella pagina [Approvazioni](../calendars/approvals.md).
- **Modifica impostazioni della chiesa** -- apre la pagina Impostazioni, incluse sedi, [pacchetti di personalizzazione](./customizations.md) (campi personalizzati) e [Lotti](./batches.md).

### Dove sono spiegati i permessi di ogni area

Diverse sezioni di questo sito elencano esattamente quali pulsanti sbloccano i permessi:

- [La pagina del gruppo -- Chi può fare cosa](../groups/group-page.md#who-can-do-what)
- [Accesso e permessi dei moduli](../forms/form-access.md)
- [Presenze -- Chi vede cosa](../attendance/index.md#who-sees-what)
- [Donazioni -- Chi può vedere cosa](../donations/index.md#who-can-see-what)
- [Ministeri, team e tipi di piano](../serving/ministries-and-teams.md) per il Servizio, e i livelli visualizza/modifica/amministra nei [Flussi di lavoro](../serving/workflows.md)

### Solo nomi delle persone {#people-names-only}

La sezione **Persone e gruppi** include **Visualizza solo i nomi delle persone**. Usalo per i volontari che devono cercare le persone per nome — ad esempio per selezionare qualcuno in una casella di ricerca — senza accedere all'elenco completo. Con questo permesso da solo, una persona:

- Può cercare le persone per nome e vedere l'elenco delle persone aggiunte di recente, ma vede solo il nome di ciascuna persona, la foto e lo stato di membro
- Non può cercare per email, vedere i recapiti o aprire l'elenco **Persone**

Abbina **Visualizza solo i nomi delle persone** a **Visualizza presenze** o **Modifica presenze** per i volontari che registrano le presenze in classe. Il menu **Persone** di questi utenti apre allora **Gruppi**, dove possono aprire l'elenco **Tutti i gruppi** e vedere i nomi dei membri e le sessioni di ogni classe. Con **Modifica presenze** possono anche [registrare le presenze](../attendance/recording-attendance.md) e aggiungere visitatori cercando i loro nomi. I nomi non sono link alle schede delle persone, e i gruppi riservati restano nascosti a meno che il volontario non ne sia membro.

B1 Admin nasconde link e pulsanti che richiedono permessi che un ruolo non ha. Ad esempio, l'elenco **Tutti i gruppi** è disponibile solo a chi può modificare i gruppi, visualizzare i membri dei gruppi o visualizzare le persone, oppure a chi ha **Visualizza solo i nomi delle persone** insieme a **Visualizza presenze** o **Modifica presenze** (gli altri vengono rimandati alla Dashboard); la configurazione delle presenze compare solo con **Modifica servizi**; il pulsante **Email** di un gruppo compare solo a chi ha **Modifica membri del gruppo** (il permesso necessario per inviare email di gruppo); stampare l'elenco di un gruppo richiede **Visualizza membri del gruppo** oppure essere il leader di quel gruppo; ed eliminare un evento del calendario richiede **Modifica contenuti** (oppure ritirare una tua richiesta in attesa).

### Account dei chioschi di check-in {#check-in-kiosk-accounts}

L'account che accede a un chiosco [B1 Checkin](../../b1-checkin/getting-started/logging-in.md) deve avere il permesso **Check-in** nella sezione **Presenze** (oppure **Modifica presenze**). Con il solo **Check-in**, il chiosco può cercare le famiglie per nome o telefono, registrarle e farle uscire, e mostrare chi può ritirare un bambino, senza accedere all'elenco delle Persone.

Il check-in non viene più concesso tramite la riga **(Tutti)**. Far parte di un ruolo con altri permessi non permette a qualcuno di usare il chiosco; aggiungi **Check-in** a un ruolo come "Volontari del check-in" e inserisci lì gli account dei chioschi.

Il personale che supervisiona il check-in da [Live Check-in](../attendance/live-check-in.md) ha bisogno di **Visualizza persone** più **Visualizza presenze** o **Modifica presenze**; avvisare i genitori, spostare le sale, correggere i tipi di check-in e il broadcast di emergenza richiedono **Modifica presenze**. Registrare e gestire le postazioni di check-in dalla scheda **Postazioni** richiede **Modifica impostazioni chiesa**.

:::warning
Gli **Amministratori di dominio** hanno accesso completo a tutte le aree del tuo account ChurchApps. I loro permessi non possono essere modificati né limitati. Usa questo ruolo solo per i tuoi amministratori più fidati.
:::

:::tip
Crea ruoli specifici come "Tesoriere" con il solo accesso a **Donazioni**, "Team di conteggio" con solo **Inserisci donazioni**, o "Volontario del check-in" con solo accesso a **Presenze**. Questo segue il principio del privilegio minimo e mantiene i tuoi dati sicuri. Vedi [Sicurezza dei dati](./data-security.md) per saperne di più su come ChurchApps protegge le tue informazioni.
:::

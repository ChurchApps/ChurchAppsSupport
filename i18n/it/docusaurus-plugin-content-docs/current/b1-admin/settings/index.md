---
title: "Impostazioni"
description: "Orientati nelle Impostazioni di B1 Admin: informazioni sulla chiesa, identità visiva, campus, campi personalizzati, ruoli utente e navigazione dell'app B1.church."
---

# Impostazioni

<div class="article-intro">

La sezione Impostazioni è dove configuri l'account, l'identità visiva e le opzioni amministrative della tua chiesa in B1 Admin. Da qui puoi gestire tutto, dal nome della chiesa e dal sottodominio alle autorizzazioni degli utenti e alla configurazione dell'app mobile.

</div>

## Cosa trovi qui {#what-you-will-find-here}

L'area Impostazioni è organizzata nelle seguenti sottosezioni:

1. **Impostazioni** -- Configura le informazioni di base della chiesa, il sottodominio, la regione (formato di data e telefono), le donazioni, il fornitore di SMS, l'archiviazione dei file e altro ancora. Vedi [Impostazioni della chiesa](./church-settings.md) per i dettagli. Per usare un nome di dominio tuo (ad esempio yourchurch.org), vedi [Dominio personalizzato](./custom-domain.md).
2. **Campus** -- Aggiungi e gestisci più sedi fisiche della chiesa. Una volta creati, i campus compaiono nelle schede delle persone, nella configurazione delle presenze e nella dashboard dei Dati demografici. Si raggiungono come sezione della pagina principale Impostazioni, non come voce di navigazione separata. Vedi [Campus](./campuses.md) per i dettagli.
3. **Personalizzazioni** -- Aggiungi campi personalizzati a persone, gruppi, fondi, donazioni e altri record con un pacchetto JSON di personalizzazione, e scegli dove compare ciascun campo. Contiene anche l'elenco **Titoli** e la **Modalità sicura**. Ha sostituito la vecchia sezione **Campi personalizzati**, e i suoi campi sono stati spostati in un pacchetto per te. Vedi [Personalizzazioni](./customizations.md) e, per i campi delle persone, [Campi personalizzati](./custom-fields.md).
4. **Ruoli** -- Controlla cosa può vedere e modificare ogni membro dello staff e ogni volontario. Vedi [Ruoli e autorizzazioni](./roles-permissions.md).
5. **Modelli di email** -- Salva contenuti di email riutilizzabili da inviare manualmente o da un flusso di lavoro. Vedi [Modelli di email](./email-templates.md) per i dettagli.
6. **Registro di controllo** e **Lotti** -- Consulta le modifiche apportate nel tuo account ([Registro di controllo](../reports/audit-log.md)), e controlla o annulla entro 30 giorni le importazioni e le azioni in blocco sulle persone ([Lotti](./batches.md)).
7. **Amministrazione server** -- Strumenti di amministrazione avanzati, visibili solo agli amministratori dei server ChurchApps.

:::info
La configurazione di **App mobile** e i **Moduli** hanno ora le proprie voci di navigazione di primo livello -- **Mobile** e **Moduli** (che si trovano sotto **Persone**) -- invece di stare dentro Impostazioni. Vedi [Impostazioni dell'app mobile](./mobile-app.md) e [Creare moduli](/docs/b1-admin/forms/creating-forms) per i dettagli.
:::

## La pagina principale Impostazioni {#the-main-settings-page}

Quando apri per la prima volta la pagina Impostazioni, il pannello a sinistra mostra il **nome della chiesa**, il **sottodominio** e l'indirizzo, insieme a un collegamento **Importa/Esporta** che apre lo strumento di importazione ed esportazione per trasferire i dati tra sistemi.

Più sotto, un elenco **Configurazione** rimanda a ciascuna sezione delle impostazioni: **Informazioni sulla chiesa**, **Generali**, **Regione**, **Donazioni**, **Messaggi di testo**, **Archiviazione file**, **Fornitori di contenuti** (i tuoi [fornitori di contenuti personalizzati](../serving/scheduling-lessons.md#adding-a-custom-provider)), **Domini**, **Passaggio di classe**, **Check-in**, **Iscrizione dei volontari**, **Privacy delle donazioni**, **Campus**, **Personalizzazioni** e **Sviluppatore**. Ogni voce mostra un breve riepilogo della sua impostazione attuale, e le sezioni che devono ancora essere configurate (come Donazioni, Messaggi di testo o Domini) sono contrassegnate da un piccolo pallino. **Donazioni** compare solo per le persone che possono modificare le impostazioni delle donazioni. Su telefono l'elenco è nascosto: scorri la pagina per raggiungere ciascuna sezione. Tutte le sezioni sono su un'unica pagina -- fai clic su un nome nell'elenco per scorrere fino a esso, oppure scorri semplicemente in basso. Ogni sezione mostra le sue impostazioni attuali; fai clic su **Modifica** in una sezione per cambiarle.

La sezione **Sviluppatore** ha tre schede: **Chiavi API**, **Webhook** e **App collegate**. Vedi [Chiavi API, Webhook e App collegate](../integrations/developer-settings.md) per la guida per amministratori, e [Chiavi API](../../developer/api/api-keys.md), [Webhook](../../developer/api/webhooks.md) e [App collegate](../../developer/api/connected-apps.md) nella documentazione per sviluppatori.

**Modelli di email**, **Registro di controllo** e **Lotti** sono pagine separate -- aprile dal [menu di salto](../introduction.md#getting-around-with-the-jump-menu) sotto **Impostazioni**. Chi ha un ruolo con **Visualizza ruoli e utenti** ma non **Modifica impostazioni della chiesa** vede comunque **Impostazioni** nel menu di salto, ma per lui si apre direttamente su **Ruoli**, e le altre pagine delle Impostazioni non compaiono nell'elenco.

Inizia dalla sezione **Informazioni sulla chiesa** per modificare il nome della chiesa, l'indirizzo e i recapiti -- vedi [Impostazioni della chiesa](./church-settings.md). Per gestire i ruoli utente, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) e scegli **Impostazioni > Ruoli** -- vedi [Ruoli e autorizzazioni](./roles-permissions.md).

:::tip
Inizia configurando il nome della chiesa e l'identità visiva in **Informazioni sulla chiesa**, poi imposta i [Ruoli](./roles-permissions.md) per invitare i membri del team con il livello di accesso giusto.
:::

:::info
Per sapere come vengono protetti i tuoi dati, vedi [Sicurezza dei dati](./data-security.md).
:::

## Passaggi successivi {#next-steps}

- [Impostazioni della chiesa](./church-settings.md) -- Configura le informazioni della chiesa e l'identità visiva
- [Messaggi di testo WhatsApp](./whatsapp.md) -- Invia i messaggi di testo della tua chiesa tramite WhatsApp
- [Campus](./campuses.md) -- Aggiungi le sedi per le chiese con più sedi
- [Personalizzazioni](./customizations.md) -- Aggiungi campi, schede, pulsanti e colonne alle schermate di B1 Admin con un pacchetto JSON
- [Ruoli e autorizzazioni](./roles-permissions.md) -- Configura i ruoli utente e il controllo degli accessi
- [Modelli di email](./email-templates.md) -- Modelli riutilizzabili per email e SMS
- [Lotti](./batches.md) -- Controlla e annulla importazioni e azioni in blocco sulle persone
- [Registro di controllo](../reports/audit-log.md) -- Chi ha modificato cosa, e quando
- [Impostazioni dell'app mobile](./mobile-app.md) -- Personalizza le schede di navigazione e i colori del tema della PWA di B1.church
- [Notifiche push](./mobile-app.md#push-notifications) -- Invia o programma notifiche push agli utenti dell'app
- [Sicurezza dei dati](./data-security.md) -- Scopri come vengono protetti i tuoi dati

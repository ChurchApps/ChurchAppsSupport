---
title: "Connessione ai provider"
description: "Collegare FreePlay a un content provider sulla TV con un codice QR, un codice una tantum o senza alcun accesso, poi regolarne le Impostazioni provider o scollegarlo."
---

# Connessione ai provider

<div class="article-intro">

Prima di sfogliare i contenuti di un provider, devi collegarti a esso sulla TV. I provider pubblici si collegano con una sola pressione. I provider che contengono i tuoi file o un programma a pagamento ti chiedono di accedere dal telefono o dal computer, così non devi mai digitare una password con il telecomando.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installa e avvia FreePlay: vedi [Per iniziare](../getting-started/index.md)
- Tieni a portata di mano il telecomando della TV per la navigazione
- Per i provider che richiedono un accesso, tieni a portata di mano il telefono e conosci il login del tuo account

</div>

:::tip Stai configurando B1 Admin e FreePlay insieme?
La nostra **<a href="/guides/freeplay-b1admin" target="_blank">guida passo passo</a>** spiega come collegare B1 Admin, programmare una lezione e connettere FreePlay, tutto in un unico posto. Aprila in una nuova scheda per seguirla.
:::

## Sfogliare i provider disponibili

1. Apri **Impostazioni** in fondo alla barra laterale, poi seleziona **Provider** per aprire la schermata **Provider di contenuti**
2. Vedrai una griglia di schede dei provider, ciascuna con il logo e il nome del provider
3. I provider collegati mostrano un badge verde **Collegato** sotto il loro nome
4. I provider non ancora disponibili mostrano l'etichetta **Prossimamente**

Il modo di collegarsi dipende dal provider:

| Provider | Come si collega |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Nessun accesso. Si collega appena selezioni la scheda |
| **SignPresenter**, **B1.Church** | Scansiona un codice QR o visita un indirizzo web, poi inserisci un codice breve mostrato sulla TV |
| **Dropbox**, **OneDrive**, **GO! Curriculum** | Scansiona un codice QR e accedi al tuo account dal telefono. Nessun codice da digitare |

## Collegamento senza autenticazione

Lessons.church, Bible Project e Jesus Film Project non richiedono un accesso. Seleziona la scheda e FreePlay si collega subito, aggiunge il provider all'elenco **Browse** nella barra laterale e apre il suo browser dei contenuti.

## Autenticazione con dispositivo (codice QR) {#device-flow-authentication-qr-code}

SignPresenter e B1.Church usano un flusso con dispositivo, simile a quello che si usa per accedere alle app di streaming sulla TV:

1. Seleziona la scheda del provider nella schermata **Provider di contenuti**
2. FreePlay mostra una schermata **Collegati a** con il nome del provider, un codice QR e un indirizzo web, con l'istruzione **Scansiona il codice QR con il telefono, oppure visita** l'indirizzo **e inserisci il codice qui sotto**
3. Scansiona il codice QR con il telefono, oppure visita l'indirizzo su un altro dispositivo
4. Inserisci il codice mostrato sotto **Inserisci questo codice:** sulla TV
5. Completa l'accesso sul telefono o sul computer
6. FreePlay rileva l'approvazione e mostra **Collegato!**, poi **Caricamento dei tuoi contenuti...**
7. Il browser dei contenuti si apre automaticamente

:::info
Un indicatore pulsante **In attesa di conferma** e la riga **Controlla il telefono per confermare** mostrano che FreePlay sta verificando la tua approvazione. **Codice scaduto tra N minuti** indica quanto tempo ti resta. Se scade, vedi **Codice di autenticazione scaduto. Riprova.** Seleziona **Genera nuovo codice** per averne uno nuovo, oppure **Annulla** per tornare indietro.
:::

Quando colleghi **B1.Church**, l'approvazione in B1 Admin può anche assegnare a questa TV un tipo di piano. In quel caso FreePlay apre la schermata di download del piano invece del browser, e nella barra laterale compare **Piano di oggi**. Vedi [Riprodurre il piano di oggi](../plan-mode/playing-todays-plan.md).

## Accesso con il telefono (solo codice QR) {#phone-sign-in-qr-code-only}

**Dropbox**, **OneDrive** e **GO! Curriculum** usano un accesso con codice QR senza alcun codice da digitare:

1. Seleziona la scheda del provider nella schermata **Provider di contenuti**
2. FreePlay mostra una schermata **Collegati a** con il nome del provider e un codice QR: **Scansiona il codice QR con il telefono per autorizzare l'accesso. La TV si collegherà automaticamente dopo la tua approvazione.**
3. Scansiona il codice QR con il telefono e accedi al tuo account presso quel provider (il tuo account Dropbox, il tuo account Microsoft per OneDrive, oppure il tuo account gocurriculum.com per GO! Curriculum)
4. Approva l'accesso. La TV mostra **Connessione in corso...**, poi **Collegato!**, e apre il browser dei contenuti

**Codice scaduto tra N minuti** mostra quanto tempo hai per completare l'accesso. Se l'accesso viene rifiutato o scade, la schermata spiega cosa è successo (ad esempio **Sessione di autorizzazione scaduta. Riprova.**) e offre **Riprova**. Seleziona **Annulla** per tornare alla schermata **Provider di contenuti**.

:::tip
GO! Curriculum mostra solo le fasce d'età e i video inclusi nel tuo abbonamento Go. Accedi con l'account che detiene l'abbonamento della tua chiesa.
:::

## Impostazioni del provider {#provider-settings}

Selezionando una scheda di provider con il badge **Collegato** si apre la sua schermata **Impostazioni provider**, intestata con il logo e il nome del provider. Ogni riga è un interruttore che attivi con **Seleziona**:

- **Browse Library** -- *Mostra la libreria di contenuti di questo provider nel menu.* Disattivalo per nascondere il provider dall'elenco **Browse** nella barra laterale senza scollegarlo. È utile per un provider che usi solo per gli annunci. Riattivalo per sfogliare di nuovo
- **Auto-Download Today's Lesson** -- *Usa questo provider come fonte della lezione di oggi e scarica in anticipo i file.* Mostrato solo per **B1.Church**. Vedi [Riprodurre il piano di oggi](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Use for Announcements** -- *Scegli una cartella di questo provider da far scorrere in loop dal menu Annunci.* Una volta scelta una cartella, la riga mostra **Loop di "nome cartella" — N diapositive scaricate**. Vedi [Annunci](./announcements.md)
- **Check for Announcement Updates** -- Mostrato una volta scelta una cartella degli annunci. *Scarica le nuove diapositive e rimuove quelle eliminate. Viene eseguito anche ogni volta che l'app si avvia.* Durante l'esecuzione la riga mostra **Controllo…**, poi **Aggiornato — N diapositive** oppure **Impossibile aggiornare**
- **Update Provider Config** -- Solo per un [fornitore personalizzato](#adding-a-custom-provider). Mostra l'indirizzo del file; selezionalo per scaricare l'ultima versione del file. La riga mostra **Controllo aggiornamenti configurazione…**, poi **Configurazione del fornitore aggiornata** oppure **Impossibile aggiornare la configurazione del fornitore. Controlla la connessione e l'URL.**
- **Disconnect** -- Rimuove il collegamento. Vedi sotto
- **Remove Custom Provider** -- Solo per un fornitore personalizzato. Lo rimuove subito da questa TV e torna alla schermata **Fornitori di contenuti**

Premi **Indietro** per tornare alla schermata **Provider di contenuti**.

## Aggiungere un fornitore personalizzato {#adding-a-custom-provider}

Una chiesa o un ministero può pubblicare una propria libreria multimediale come file di configurazione del fornitore: un file `.json` ospitato a un indirizzo `https://`. La [guida ai fornitori personalizzati](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) descrive il formato.

1. Nella schermata **Fornitori di contenuti**, seleziona la scheda **Aggiungi fornitore** (*Da URL .json*) in fondo all'elenco
2. Inserisci l'indirizzo del file in **URL JSON della configurazione del fornitore** e seleziona **Aggiungi fornitore**
3. FreePlay carica e verifica il file. Se non ci riesce, mostra il motivo (ad esempio *Impossibile caricare la configurazione del fornitore da quell'URL.*) così puoi correggere l'indirizzo e riprovare
4. Un fornitore che non richiede l'accesso si collega subito e apre i suoi contenuti. Altrimenti FreePlay passa alla schermata di accesso del fornitore, come per un fornitore integrato

FreePlay salva il file sulla TV, quindi il fornitore continua a funzionare offline. I fornitori personalizzati mostrano l'etichetta **Personalizzato** sulla loro scheda. La schermata **Aggiungi fornitore** li elenca anche sotto **Fornitori personalizzati aggiunti**, ciascuno con un pulsante **Rimuovi** che chiede conferma prima di rimuoverlo da questa TV.

:::tip
I fornitori personalizzati aggiunti in FreePlay valgono solo per quella TV. Per renderne uno disponibile a tutti i piani di servizio dei ministeri in B1 Admin, aggiungi lo stesso file nelle impostazioni di B1 Admin. Vedi [Aggiungere un fornitore personalizzato](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Scollegare un provider

Per scollegarti da un provider a cui sei già collegato:

1. Vai alla schermata **Provider di contenuti** (**Impostazioni** > **Provider**)
2. Seleziona la scheda del provider che mostra il badge **Collegato**
3. Nella schermata **Impostazioni provider**, seleziona **Scollega**

FreePlay si scollega subito, senza un passaggio di conferma, e torna alla schermata **Provider di contenuti**. Il provider esce dall'elenco **Browse** nella barra laterale. Se usavi una delle sue cartelle per gli annunci, anche quelle diapositive vengono rimosse, e se B1.Church era la fonte del **Piano di oggi**, anche quello si interrompe.

:::warning
Lo scollegamento elimina dal dispositivo l'accesso salvato. Se in seguito vorrai ricollegarti, dovrai accedere di nuovo. I contenuti scaricati dal provider restano in **Impostazioni > Download** finché non li elimini.
:::

:::info
I provider che colleghi sulla TV valgono solo per quella TV. Se i tuoi schermi seguono un calendario, collega i provider una volta sola in FreePlay Admin: ogni schermo potrà riprodurre da essi. Vedi [Collegare i provider e creare le playlist](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Articoli correlati

- **[Sfogliare e scaricare i contenuti](./browsing-content.md)**: naviga tra le cartelle e riproduci i contenuti dopo il collegamento
- **[Annunci](./announcements.md)**: fai scorrere in loop una cartella di diapositive da un provider collegato
- **[Panoramica dei provider di contenuti](./index.md)**: vedi tutti i provider disponibili

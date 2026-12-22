---
title: "Connettersi ai provider"
description: "Collega FreePlay a un provider di contenuti sulla TV con un codice QR, un codice una tantum oppure senza alcun accesso, poi regola le sue Impostazioni provider o disconnettilo."
---

# Connettersi ai provider

<div class="article-intro">

Prima di poter sfogliare i contenuti di un provider, devi collegarlo sulla TV. I provider pubblici si collegano con una sola pressione. I provider che contengono i tuoi file o un programma a pagamento ti chiedono di accedere dal telefono o dal computer, così non devi mai digitare una password con il telecomando.

</div>

## Video di formazione

<YouTube id="tvGF47kPBks" title="Collegare i provider di contenuti sulla TV" next="Sfogliare, scaricare e riprodurre contenuti" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Installa e avvia FreePlay -- vedi [Per iniziare](../getting-started/index.md)
- Tieni il telecomando della TV pronto per la navigazione
- Per i provider che richiedono un accesso, tieni a portata di mano il telefono e conosci le credenziali dell'account

</div>

:::tip Stai configurando B1 Admin e FreePlay insieme?
La nostra **<a href="/guides/freeplay-b1admin" target="_blank">guida passo passo</a>** ti accompagna nel collegamento di B1 Admin, nella pianificazione di una lezione e nel collegamento di FreePlay, tutto in un unico posto. Aprila in una nuova scheda per seguire i passaggi.
:::

## Sfogliare i provider disponibili

1. Apri **Impostazioni** in fondo alla barra laterale, poi seleziona **Provider** per aprire la schermata **Provider**
2. Vedrai una griglia di schede dei provider, ognuna con il logo e il nome del provider
3. I provider collegati mostrano un badge verde **Collegato** sotto il loro nome
4. I provider non ancora disponibili mostrano un'etichetta **Prossimamente**

Il modo di collegarsi dipende dal provider:

| Provider | Come si collega |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Nessun accesso. Si collega non appena selezioni la scheda |
| **SignPresenter**, **B1.Church** | Scansiona un codice QR o visita un indirizzo web, poi inserisci il codice breve mostrato sulla TV |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | Scansiona un codice QR e accedi al tuo account sul telefono. Nessun codice da digitare |

## Collegarsi senza autenticazione

Lessons.church, Bible Project e Jesus Film Project non richiedono un accesso. Seleziona la scheda e FreePlay si collega immediatamente, aggiunge il provider all'elenco **Sfoglia** nella barra laterale e apre il suo browser dei contenuti.

## Autenticazione con dispositivo (codice QR) {#device-flow-authentication-qr-code}

SignPresenter e B1.Church usano un flusso con dispositivo, simile a come accedi alle app di streaming su una TV:

1. Seleziona la scheda del provider nella schermata **Provider**
2. FreePlay mostra una schermata **Collega a** con il nome del provider, un codice QR e un indirizzo web, con l'istruzione **Scansiona il codice QR con il telefono, oppure visita** l'indirizzo **e inserisci il codice qui sotto**
3. Scansiona il codice QR con il telefono, oppure visita l'indirizzo da qualsiasi dispositivo
4. Inserisci il codice mostrato sotto **Inserisci questo codice:** sulla TV
5. Completa l'accesso sul telefono o sul computer
6. FreePlay rileva l'approvazione e mostra **Collegato!**, poi **Caricamento dei tuoi contenuti...**
7. Il browser dei contenuti si apre automaticamente

:::info
Un indicatore pulsante **In attesa di conferma** e la riga **Controlla il telefono per confermare** indicano che FreePlay sta verificando la tua approvazione. **Il codice scade tra N minuti** mostra il conto alla rovescia del tempo a disposizione. Se scade, vedi **Codice di autenticazione scaduto. Riprova.** Seleziona **Genera nuovo codice** per averne uno nuovo, oppure **Annulla** per tornare indietro.
:::

Quando colleghi **B1.Church**, l'approvazione in B1 Admin può anche assegnare un tipo di piano a questa TV. In quel caso FreePlay apre la schermata di download del piano invece del browser, e **Piano di oggi** compare nella barra laterale. Vedi [Riprodurre il piano di oggi](../plan-mode/playing-todays-plan.md).

## Accesso con il telefono (solo codice QR) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** e **GO! Curriculum** usano un accesso tramite codice QR senza alcun codice da digitare:

1. Seleziona la scheda del provider nella schermata **Provider**
2. FreePlay mostra una schermata **Collega a** con il nome del provider e un codice QR: **Scansiona il codice QR con il telefono per autorizzare l'accesso. La TV si collegherà automaticamente quando approverai.**
3. Scansiona il codice QR con il telefono e accedi al tuo account con quel provider (il tuo account Dropbox, il tuo account Google per Google Drive, il tuo account Microsoft per OneDrive, oppure il tuo account gocurriculum.com per GO! Curriculum)
4. Approva l'accesso. La TV mostra **Connessione in corso...**, poi **Collegato!**, e apre il browser dei contenuti

**Il codice scade tra N minuti** mostra quanto tempo hai per completare l'accesso. Se l'accesso viene rifiutato o scade, la schermata spiega cos'è successo (per esempio **Sessione di autorizzazione scaduta. Riprova.**) e offre **Riprova**. Seleziona **Annulla** per tornare alla schermata **Provider**.

:::tip
GO! Curriculum mostra solo le fasce d'età e i video inclusi nel tuo abbonamento Go. Accedi con l'account che possiede l'abbonamento della tua chiesa.
:::

## Impostazioni provider {#provider-settings}

Selezionando una scheda provider che mostra il badge **Collegato** si apre la sua schermata **Impostazioni provider**, intestata con il logo e il nome del provider. Ogni riga è un interruttore che attivi con **Seleziona**:

- **Browse Library** -- *Mostra la libreria di contenuti di questo provider nel menu.* Disattivalo per nascondere il provider dall'elenco **Sfoglia** nella barra laterale senza disconnetterlo. È utile per un provider che usi solo per gli annunci. Riattivalo per sfogliarlo di nuovo
- **Scarica automaticamente la lezione di oggi** -- *Usa questo provider come fonte della lezione di oggi e prescarica i file.* Mostrato solo per **B1.Church**. Vedi [Riprodurre il piano di oggi](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Usa per gli annunci** -- *Scegli una cartella da questo provider da riprodurre in loop dal menu Annunci.* Una volta scelta una cartella, la riga mostra **Loop "nome cartella" — N diapositive scaricate**. Vedi [Annunci](./announcements.md)
- **Controlla gli aggiornamenti degli annunci** -- Mostrato una volta scelta una cartella di annunci. *Scarica le nuove diapositive e rimuove quelle eliminate. Viene eseguito anche a ogni avvio dell'app.* Mentre è in corso, la riga mostra **Controllo…**, poi **Aggiornato — N diapositive** oppure **Impossibile aggiornare**
- **Aggiorna configurazione provider** -- Solo per un [provider personalizzato](#adding-a-custom-provider). Mostra l'indirizzo del file; selezionalo per scaricare l'ultima versione del file. La riga mostra **Controllo degli aggiornamenti della configurazione…**, poi **Configurazione provider aggiornata** oppure **Impossibile aggiornare la configurazione del provider. Controlla la connessione e l'URL.**
- **Disconnetti** -- Rimuove il collegamento. Vedi sotto
- **Rimuovi provider personalizzato** -- Solo per un provider personalizzato. Lo rimuove subito da questa TV e torna alla schermata **Provider**

Premi **Indietro** per tornare alla schermata **Provider**.

## Aggiungere un provider personalizzato {#adding-a-custom-provider}

Una chiesa o un ministero può pubblicare la propria libreria multimediale come file di configurazione del provider: un file `.json` ospitato a un indirizzo `https://`. La [guida ai provider personalizzati](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) descrive il formato.

1. Nella schermata **Provider**, seleziona la scheda **Aggiungi provider** (*Da URL .json*) alla fine dell'elenco
2. Inserisci l'indirizzo del file in **URL JSON della configurazione del provider** e seleziona **Aggiungi provider**
3. FreePlay carica e controlla il file. Se non ci riesce, mostra il motivo (per esempio *Impossibile caricare la configurazione del provider da quell'URL.*) così puoi correggere l'indirizzo e riprovare
4. Un provider che non richiede accesso si collega subito e apre i suoi contenuti. Altrimenti FreePlay ti porta alla schermata di accesso del provider, come per un provider predefinito

FreePlay salva il file sulla TV, così il provider continua a funzionare offline. I provider personalizzati mostrano un'etichetta **Personalizzato** sulla loro scheda. La schermata **Aggiungi provider** li elenca anche sotto **Provider personalizzati aggiunti**, ognuno con un pulsante **Rimuovi** che chiede conferma prima di rimuovere il provider da questa TV.

:::tip
I provider personalizzati aggiunti in FreePlay valgono solo per quella TV. Per renderne uno disponibile ai piani di servizio di tutti i ministeri in B1 Admin, aggiungi lo stesso file nelle impostazioni di B1 Admin. Vedi [Aggiungere un provider personalizzato](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Disconnettere un provider

Per disconnetterti da un provider che hai già collegato:

1. Vai alla schermata **Provider** (**Impostazioni** > **Provider**)
2. Seleziona la scheda del provider che mostra il badge **Collegato**
3. Nella schermata **Impostazioni provider**, seleziona **Disconnetti**

FreePlay chiede **Disconnetti** seguito dal nome del provider, spiegando che la TV smette di mostrare i suoi contenuti, inclusi gli annunci provenienti da esso, finché non ti ricolleghi. Seleziona **Disconnetti** per confermare, oppure **Annulla** per mantenerlo. FreePlay torna poi alla schermata **Provider**. Il provider scompare dall'elenco **Sfoglia** nella barra laterale. Se stavi usando una delle sue cartelle per gli annunci, anche quelle diapositive vengono rimosse, e se B1.Church era la fonte di **Piano di oggi**, anche quello si interrompe.

:::warning
Disconnettere rimuove dal dispositivo l'accesso salvato. Dovrai accedere di nuovo se in seguito vorrai ricollegarlo. I contenuti scaricati dal provider restano in **Impostazioni > Download** finché non li elimini.
:::

:::info
I provider che colleghi sulla TV valgono solo per quella TV. Se le tue schermate seguono un calendario, collega i provider una sola volta in FreePlay Admin: ogni schermata potrà riprodurre da essi. Vedi [Collegare i provider e creare playlist](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Articoli correlati

- **[Sfogliare e scaricare contenuti](./browsing-content.md)** - Naviga tra le cartelle e riproduci i contenuti dopo il collegamento
- **[Annunci](./announcements.md)** - Riproduci in loop una cartella di diapositive da un provider collegato
- **[Panoramica dei provider di contenuti](./index.md)** - Vedi tutti i provider disponibili

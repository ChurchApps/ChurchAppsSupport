---
title: "Claude"
description: "Collega B1 Admin a Claude per fare domande su presenze, donazioni e gruppi in linguaggio naturale, con un'opzione di accesso e un'opzione con chiave a permessi limitati."
---

# Claude

<div class="article-intro">

Chiedi a Claude della tua chiesa in linguaggio naturale e risponderà con i dati di B1 -- inclusi le tue lezioni FreePlay e le aule. Domande come *"quante prime visite ci sono state domenica?"* o *"chi si è unito a un piccolo gruppo questo mese?"* -- oppure chiedigli di fare cose, come *"aggiungi una nuova pagina al nostro sito chiamata Eventi."* La configurazione richiede meno di 3 minuti e non servono competenze tecniche né software da installare.

</div>

<div class="prereqs">
<h4>Cosa ti serve</h4>

- **Un account Claude.** Il **piano gratuito funziona** -- un buon modo per provarlo. Gli account gratuiti hanno però un limite giornaliero di messaggi, e cercare informazioni in B1 consuma messaggi rapidamente, quindi se lo usi regolarmente consigliamo **Claude Pro** (circa 20 $/mese).
- **Il tuo accesso a B1** -- lo stesso che usi per B1 Admin.

</div>

:::tip Consigliato -- prova gratuita
Claude è il modo più semplice per collegare B1 all'IA, e funziona con il **piano gratuito** di Claude -- un modo perfetto per la tua chiesa di provarlo prima di pagare qualsiasi cosa.
:::

Ci sono due modi per collegarsi. **L'Opzione 1 è la più semplice** -- nessuna chiave e nulla da installare.

## Opzione 1 -- Accedi con B1 (più semplice)

Funziona sul sito di Claude, nell'app desktop di Claude e nell'app di Claude per il telefono -- configuralo una volta e funziona su tutti.

### Passo 1 -- Apri le impostazioni dei connettori di Claude

1. Vai su [claude.ai](https://claude.ai) e accedi (o crea un account gratuito).
2. Fai clic sul tuo nome nell'angolo in basso a sinistra, poi su **Personalizza** → **Connettori**. Se non lo vedi, fai clic su **Plugin** nel menu a sinistra.

### Passo 2 -- Aggiungi B1

1. Fai clic su **Aggiungi**, poi su **Aggiungi connettore personalizzato**.
2. **Nome:** scrivi `B1`.
3. **URL:** incolla `https://api.churchapps.org/mcp`
4. Lascia invariate le altre opzioni e fai clic su **Aggiungi**.

### Passo 3 -- Accedi a B1

1. Fai clic su **Connetti**. Si apre una pagina di accesso di B1.
2. Accedi con il tuo account B1. Se appartieni a più di una chiesa, controlla che la pagina indichi la chiesa giusta ("Vuoi accedere ai seguenti dati da *la tua chiesa*…").
3. B1 elenca ciò che Claude chiede (**Tutti i tuoi permessi in questa chiesa**), indica che l'app si è registrata da sola in B1, e conferma che tornerai su **claude.ai**. Fai clic su **Consenti**.
   Se sei un amministratore server di ChurchApps, vedi anche una casella **Concedi accesso completo di amministratore server**. Lasciala deselezionata, a meno che tu non voglia che Claude esegua azioni a livello di intero server, comprese modifiche che riguardano altre chiese. Quando è selezionata, l'accesso di Claude viene rinnovato ogni 15 minuti e si interrompe appena non sei più amministratore server.

Torni in Claude e B1 risulta collegato.

### Passo 4 -- Fai una domanda

Inizia una **nuova chat** e prova:

- *"Quante persone ci sono nella nostra chiesa?"*
- *"Elenca i nostri gruppi attivi."*
- *"Riassumi le donazioni di questo mese per fondo."*
- *"Chi si è unito alla chiesa negli ultimi 30 giorni?"*

La prima volta, Claude chiede il permesso di usare B1 -- fai clic su **Consenti**.

## Opzione 2 -- Estensione desktop con una chiave B1

Usala se preferisci dare a Claude una chiave con permessi limitati (ad esempio solo lettura). Funziona nell'app desktop di Claude per Mac o Windows, e ti serve il permesso di gestire le impostazioni della chiesa in B1 per creare una chiave.

### Passo 1 -- Ottieni l'app di Claude

Scarica l'app di Claude da [claude.com/download](https://claude.com/download), installala, aprila e accedi.

### Passo 2 -- Crea la tua chiave B1

La chiave è ciò che permette a Claude di entrare nel B1 *della tua* chiesa -- pensala come una password dedicata solo a Claude.

1. Accedi a [B1 Admin](https://admin.b1.church) e vai su [Impostazioni → Sviluppatore](https://admin.b1.church/settings/developer).
2. Nella scheda **Chiavi API**, fai clic su **Nuova chiave API**.
3. **Nome:** scrivi `Claude`.
4. **Ambiti:** spunta ciò che Claude può fare. La maggior parte delle aree ha una casella **read** (solo lettura) e una casella **write** (apportare modifiche); i moduli hanno solo **forms:write**. Non sei sicuro? Spunta solo le caselle **read** per cominciare -- potrai creare una nuova chiave con più permessi in seguito.
5. Fai clic su **Salva**, poi su **Copia** la chiave. Viene mostrata una sola volta, quindi passa subito al Passo 3.

### Passo 3 -- Aggiungi B1 a Claude

1. [Scarica l'estensione B1](https://github.com/mbyrdLCS/b1-claude-connect/releases/latest/download/b1-churchapps.mcpb).
2. **Fai doppio clic** sul file scaricato (`b1-churchapps.mcpb`). Claude si apre e mostra **B1 (ChurchApps)**.
3. Fai clic su **Installa**.
4. Quando chiede la tua **chiave API B1**, incolla la chiave del Passo 2 e salva.
5. **Chiudi completamente Claude** (Mac: **Cmd+Q** · Windows: fai clic destro sull'icona di Claude nella barra delle applicazioni → **Esci**) e riaprilo.

Se il doppio clic non apre Claude, vai su **Impostazioni → Estensioni → Impostazioni avanzate → Installa estensione…** in Claude e scegli il file scaricato. Poi inizia una nuova chat e fai una domanda.

:::tip Hai già installato l'estensione?
Non c'è nulla da fare -- FreePlay funziona tramite la stessa connessione. L'unica eccezione è la versione 1.1.0, che chiedeva un'email e una password B1: scarica e installa di nuovo l'estensione per aggiornarla. La tua chiave resta valida.
:::

## È sicuro?

- Claude può vedere solo i dati **della tua chiesa**.
- **Con accesso (Opzione 1):** Claude non può mai fare più di quanto possa fare il tuo accesso personale a B1. La pagina di accesso di B1 mostra ciò che Claude chiede prima che tu faccia clic su **Consenti**.
- **Con una chiave (Opzione 2):** Claude può fare solo ciò che la chiave consente in B1 -- una chiave con solo le caselle **read** spuntate può consultare ma mai modificare nulla. FreePlay funziona allo stesso modo, con la stessa chiave.
- **Per disattivarlo:** in B1 Admin vai su **Impostazioni → Sviluppatore** e revoca l'app in **App collegate** (Opzione 1), oppure elimina la chiave in **Chiavi API** (Opzione 2). L'accesso si interrompe subito. Puoi anche fare clic su **Disconnetti** nel connettore B1 in Claude.

## Quanto costa?

Il collegamento B1 è gratuito -- fa parte di ChurchApps. Claude stesso ha un piano gratuito; Claude Pro (circa 20 $/mese) offre molto più utilizzo. Vedi [claude.com/pricing](https://claude.com/pricing).

## Dettagli tecnici

Il resto di questa pagina è per utenti tecnici e assistenti IA: ambiti, altri modi di collegarsi e come funziona.

### Ambiti

Claude comunica con B1 tramite il **server Model Context Protocol (MCP)** integrato nell'API di B1 (`https://api.churchapps.org/mcp`). Ogni chiamata passa attraverso le stesse regole di autenticazione, permessi e isolamento per chiesa di una richiesta da B1 Admin. Claude è limitato ai **permessi e agli ambiti** della chiave API, e non può raggiungere i webhook dei fornitori di pagamento, gli endpoint di amministrazione dei client OAuth, né gli endpoint di accesso e password.

Insiemi di ambiti iniziali comuni:

- **Assistente in sola lettura:** `people:read`, `groups:read`, `attendance:read`, `donations:read`, `content:read`
- **Lettura + aggiunta di note / attività:** aggiungi `people:write`
- **Assistente operativo completo:** aggiungi gli ambiti `:write` corrispondenti che desideri

Una chiave `donations:read` permette a Claude di riassumere le donazioni ma non di registrare un'offerta. Una chiave `people:write` può aggiungere una persona ma non può vedere le donazioni. Vedi [Chiavi API](/docs/developer/api/api-keys) per ciò che ogni ambito consente.

### Altri modi di collegarsi

#### Claude Code (CLI)

In un terminale:

```bash
claude mcp add --scope user --transport http b1 https://api.churchapps.org/mcp \
  --header "Authorization: Bearer cak_<prefix>.<secret>"
```

Fatto. In qualsiasi sessione di Claude Code, digita `/mcp` per verificare che il server `b1` sia collegato, poi fai a Claude qualsiasi domanda sulla tua chiesa.

#### Claude Desktop -- configurazione manuale (avanzata)

Se preferisci non usare l'estensione, modifica il file di configurazione di Claude Desktop:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Aggiungi una voce di server `b1` che collega B1 tramite `mcp-remote` (richiede [Node.js](https://nodejs.org)):

```json
{
  "mcpServers": {
    "b1": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.churchapps.org/mcp",
        "--header", "Authorization:Bearer cak_<prefix>.<secret>"
      ]
    }
  }
}
```

Riavvia Claude Desktop. Il menu dei connettori nella casella della chat mostrerà `b1` con i suoi strumenti.

#### Claude.ai (web) -- Connettore personalizzato

Vedi **Opzione 1** sopra. Il connettore usa OAuth 2.1: Claude individua il server di autorizzazione di B1 da `https://api.churchapps.org/.well-known/oauth-protected-resource`, si registra con Dynamic Client Registration e accede con PKCE. Nei piani Team ed Enterprise, un proprietario potrebbe dover prima aggiungere il connettore per l'organizzazione. Claude non richiede ambiti specifici, quindi la pagina di consenso offre tutti i permessi dell'utente connesso in quella chiesa. L'accesso a livello di server (**Server.Admin**) non viene mai incluso, a meno che un amministratore server non selezioni **Concedi accesso completo di amministratore server** nella pagina di consenso -- vedi [Delega dell'amministrazione del server](/docs/developer/api/connected-apps#server-admin-delegation). Revocalo in **Impostazioni → Sviluppatore → App collegate** in B1 Admin.

### Come funziona

L'API di B1 espone un singolo endpoint MCP su `/mcp`. Claude si connette, si autentica con la tua chiave `cak_…` e ottiene l'accesso a quattro strumenti:

| Strumento | Cosa fa |
|---|---|
| `list_endpoints` | Elenca gli endpoint REST che Claude può chiamare, filtrabili per percorso. Usato per la scoperta. |
| `describe_endpoint` | Restituisce un breve riepilogo e un esempio di richiesta/risposta per un endpoint specifico. |
| `api_call` | Invoca effettivamente un endpoint REST come utente autenticato. |
| `describe_page_builder` | Una guida alla creazione e modifica delle pagine del sito della chiesa, che Claude legge prima di lavorare sui contenuti del sito. |

È la stessa superficie `/membership/people`, `/giving/donations`, `/attendance/visits` ecc. che usa B1Admin -- si applica ogni regola di autorizzazione allo stesso modo. Gli endpoint di FreePlay (lessons.church) sono elencati sotto `/lessons/*`; le chiamate di Claude verso di essi vengono inoltrate a FreePlay come lo stesso utente, con gli stessi permessi.

### Sicurezza e limiti

- **Isolamento per chiesa.** La chiave API corrisponde a una sola chiesa. Claude non ha modo di vedere i dati di altre chiese.
- **Limitato dai permessi.** Se rimuovi un permesso alla persona che ha creato la chiave in B1Admin, Claude lo perde alla chiamata successiva -- immediatamente.
- **Revocabile.** Elimina la chiave in **Impostazioni → Sviluppatore → Chiavi API** e l'accesso di Claude termina subito.
- **Lista di blocco.** Gli endpoint dei webhook dei fornitori di pagamento, gli endpoint di amministrazione dei client OAuth e gli endpoint di accesso, registrazione, password e autenticazione a due fattori non sono richiamabili tramite MCP.
- **Limite di dimensione della risposta.** Una singola risposta di uno strumento è limitata a 64 KB così che liste lunghe non saturino il contesto di Claude -- in quel caso Claude restringerà la richiesta con dei filtri.
- **Registro delle attività.** Le modifiche passano attraverso lo stesso registro di controllo delle azioni di B1Admin; puoi consultarlo in **Impostazioni → Registro di controllo**.

### Risoluzione dei problemi

**Claude chiede un'email e una password B1 per usare FreePlay:** hai la versione 1.1.0 dell'estensione desktop. Scaricala e installala di nuovo per aggiornarla -- le versioni più recenti usano solo la tua chiave.

**Claude segnala "Unauthorized" o 401:** il token di autenticazione manca, è malformato, oppure la chiave è stata revocata. Se hai usato l'estensione, apri **Impostazioni → Estensioni → B1 (ChurchApps)** in Claude e incolla di nuovo la chiave. Altrimenti ricontrolla l'intestazione `Authorization: Bearer cak_…` (fai attenzione allo spazio e alla parola `Bearer` così com'è).

**Una chiamata allo strumento restituisce 403:** la chiave API non ha l'ambito per quell'endpoint. Aggiungi l'ambito in **Impostazioni → Sviluppatore → Chiavi API** (dovrai creare una nuova chiave -- gli ambiti non si possono modificare sul posto) e incolla la nuova chiave nelle impostazioni dell'estensione o nella configurazione di Claude.

**Claude non trova un endpoint:** chiedigli di chiamare `list_endpoints` con un filtro, ad esempio *"usa list_endpoints con il filtro 'donations' per trovare il percorso giusto"*. L'inventario delle rotte è generato dall'API in tempo reale, quindi tutto ciò che puoi raggiungere con `curl` è presente.

**Sviluppo locale:** sostituisci `https://api.churchapps.org/mcp` con `http://localhost:8084/mcp` -- stessa autenticazione, stessi strumenti.

## Correlati

- [Chiavi API](/docs/developer/api/api-keys) — riferimento completo degli ambiti
- [Server MCP (riferimento per sviluppatori)](/docs/developer/api/mcp) — dettagli del protocollo e schemi degli strumenti
- [ChatGPT](./chatgpt.md) — la stessa idea, per i modelli di OpenAI

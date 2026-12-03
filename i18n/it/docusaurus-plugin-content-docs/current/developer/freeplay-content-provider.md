---
title: "Content provider per FreePlay"
description: "Cosa serve a un content provider per collegare una libreria di lezioni a FreePlay: logo, modalità di accesso, endpoint di catalogo e playlist, formati multimediali."
---

# Content provider per FreePlay

<div class="article-intro">

FreePlay è il player multimediale di ChurchApps per trasmettere in streaming lezioni e altri contenuti video su smartphone, tablet e TV. Se hai una libreria di contenuti didattici e vuoi renderla disponibile in FreePlay, questa guida riporta tutto ciò che devi fornire.

</div>

## Branding

Prima di poter iniziare l'integrazione, abbiamo bisogno di:

- **Logo** -- Un'immagine del logo in formato **16:9** (usata per le schede dei provider nell'interfaccia di FreePlay)
- **Nome del brand** -- Il nome preferito con cui mostrare la tua organizzazione in FreePlay

## Endpoint API

FreePlay comunica con il tuo servizio tramite un piccolo insieme di endpoint REST. Scriviamo un adattatore personalizzato per ogni provider, quindi la struttura esatta degli URL è flessibile, ma le informazioni qui sotto sono quelle di cui abbiamo bisogno.

### Autenticazione

Scegli il modello più adatto ai tuoi contenuti:

| Modello | Quando usarlo | Cosa ci serve |
|-------|-------------|--------------|
| **Nessuno** | Contenuti pubblici, nessun accesso richiesto | Niente -- chiamiamo direttamente i tuoi endpoint di catalogo |
| **OAuth (PKCE)** | Accesso da web e mobile | URL di autorizzazione, endpoint per lo scambio dei token, client ID, ambiti |
| **Device Flow** | Consigliato per le app TV (l'utente inserisce un codice breve sul telefono) | Endpoint di autorizzazione del dispositivo, endpoint per il polling dei token, client ID |

:::tip
Se i tuoi contenuti richiedono l'autenticazione, l'endpoint di autenticazione restituisce un **token utente** che FreePlay passa agli endpoint di navigazione e delle lezioni per autorizzare l'accesso.
:::

### Navigazione / Catalogo

Un endpoint (o un insieme di endpoint) che restituisce un **albero di cartelle** con tutte le lezioni disponibili.

- Può trattarsi di una **singola chiamata** che restituisce l'intero albero, oppure di **più chiamate**, ciascuna delle quali restituisce un solo livello mentre l'utente naviga più in profondità.
- Ogni elemento dell'albero dovrebbe includere:

| Campo | Obbligatorio | Descrizione |
|-------|-------------|-------------|
| `id` | Sì | Un identificatore univoco della cartella |
| `name` | Sì | Nome visualizzato della cartella |
| `thumbnail` | Consigliato | URL di una miniatura **16:9** |

### Playlist della lezione

Un endpoint che restituisce la **playlist dei file multimediali** di una singola lezione.

Ogni elemento della playlist dovrebbe includere:

| Campo | Obbligatorio | Descrizione |
|-------|-------------|-------------|
| `title` | Sì | Titolo visualizzato del file multimediale |
| `mediaType` | Sì | `video` o `image` |
| `url` | Sì | Link di download diretto al file (vedi [Formati multimediali](#media-formats) più sotto) |
| `thumbnail` | Consigliato | Un'immagine di anteprima per l'elemento |
| `duration` | Consigliato | Durata in secondi (per i video) |

## Formati multimediali {#media-formats}

FreePlay scarica i file direttamente, quindi ogni elemento multimediale deve avere un **link diretto** (niente player incorporati né reindirizzamenti di pagina).

| Tipo | Formati accettati |
|------|-----------------|
| Video | **MP4** (obbligatorio per la riproduzione su dispositivi Apple e Android) |
| Immagine | JPG, PNG o GIF |

## Note

- Un **API REST che restituisce JSON** è lo schema di integrazione tipico, ma poiché scriviamo un adattatore personalizzato per ogni provider possiamo lavorare con quasi qualsiasi formato di API.
- Se sei interessato a diventare un content provider di FreePlay, scrivici su [Slack](https://join.slack.com/t/livechurchsolutions/shared_invite/zt-i88etpo5-ZZhYsQwQLVclW12DKtVflg) oppure apri una issue su [GitHub](https://github.com/ChurchApps/ChurchAppsSupport/issues).

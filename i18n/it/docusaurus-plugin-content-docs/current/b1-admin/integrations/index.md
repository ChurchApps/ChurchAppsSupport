---
title: "Integrazioni"
description: "Collega B1 Admin a Slack, Discord, Zapier, Mailchimp e assistenti AI come Claude e ChatGPT, con i passaggi di configurazione e gli ambiti delle chiavi API necessari per ciascuno."
---

# Integrazioni

<div class="article-intro">

B1 si integra con gli strumenti che il tuo team già usa. Collega Slack o Discord per le notifiche allo staff, automatizza i flussi di lavoro in Zapier, oppure chiedi a un assistente AI come Claude informazioni sui dati della tua chiesa, senza pagare una piattaforma di integrazione separata e senza che ChurchApps ospiti nulla di aggiuntivo. Ogni integrazione funziona sull'infrastruttura del fornitore terzo e comunica con la tua chiesa tramite i webhook o l'API REST di B1.

</div>

## Video di formazione {#training-video}

<YouTube id="wT3C-lFCxMc" title="Collegare le integrazioni in B1" next="Cos'è B1.church?" nextUrl="/docs/b1-admin/introduction" />

## Cosa è disponibile {#whats-available}

| Integrazione | Cosa fa | Direzione | Impegno di configurazione |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Pubblica notifiche leggibili (nuove persone, donazioni, iscrizioni, …) in un canale Slack | B1 → Slack | 2 minuti |
| **[Discord](./slack-discord.md)** | Lo stesso, in un canale Discord | B1 → Discord | 2 minuti |
| **[Zapier](./zapier.md)** | Usa gli eventi di B1 come trigger e le azioni di B1 in una qualsiasi delle oltre 7.000 app di Zapier | Entrambe | 5–10 min per Zap |
| **[Claude](./claude.md)** | Fai domande ai dati della tua chiesa a Claude di Anthropic, con i limiti dei tuoi permessi: si può provare gratuitamente, consigliato | Entrambe | Meno di 3 minuti |
| **[ChatGPT](./chatgpt.md)** | Stessa idea con ChatGPT di OpenAI (richiede un abbonamento ChatGPT a pagamento) | Entrambe | 10 minuti |
| **[Mailchimp](./services/mailchimp.md)** | Mantieni un pubblico Mailchimp sincronizzato con le tue persone, i gruppi e le liste salvate: integrato in B1 | B1 → Mailchimp | 5 minuti |
| **[Incorpora nel tuo sito web](../website/embedding.md)** | Mostra il modulo di donazione di B1, un modulo o un calendario all'interno di un sito web ospitato altrove | B1 → il tuo sito web | 5 minuti |
| **[Servizi collegati](./services/index.md)** | Ricette selezionate per Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message | Varia | 5–10 min ciascuna |

## Come scegliere {#how-to-pick}

- **Ti basta una notifica in chat?** Usa **Slack** o **Discord**: nessun account di terze parti, nessuno Zap da mantenere. Si configura interamente dentro B1Admin.
- **Vuoi automatizzare qualcosa tra più app** (ad esempio, "quando qualcuno dona, aggiungilo alla mia lista Mailchimp e pubblica in #donazioni su Slack")? Usa **Zapier**.
- **Ti serve un'estrazione dati una tantum?** Usa le esportazioni CSV integrate di B1. Il pulsante **Esporta** nella pagina Persone scarica la tua rubrica o qualsiasi ricerca, e **Importa/Esporta** nelle Impostazioni scarica tutti i dati della tua chiesa. Vedi [Esportare dati](../people/exporting-data.md). Per un report che deve aggiornarsi in automatico, fai chiamare da uno script la [REST API](../../developer/api/index.md) con una [chiave API](../../developer/api/api-keys.md).
- **Vuoi fare domande in linguaggio semplice** ("quanti visitatori alla prima volta sono venuti domenica scorsa?", "riassumi le donazioni di questo mese")? Inizia con **[Claude](./claude.md)**: si può provare gratuitamente e si configura in meno di 3 minuti. **[ChatGPT](./chatgpt.md)** funziona altrettanto bene con un abbonamento a pagamento. Claude si collega con l'accesso tramite il tuo account B1; ChatGPT usa una chiave API di B1.
- **Stai costruendo un'integrazione personalizzata?** Nessuna delle precedenti: parla direttamente con la [REST API](/docs/developer/api) usando una [chiave API](/docs/developer/api/api-keys), oppure collega un server che controlli ai [webhook](/docs/developer/api/webhooks).

## Cosa hanno in comune {#what-they-have-in-common}

Tutto si configura in B1Admin in **Impostazioni → Sviluppatori**, che ha tre schede: **Chiavi API**, **Webhook** e **App collegate**. [Impostazioni sviluppatori](./developer-settings.md) descrive ogni campo di quelle schede, compreso l'elenco degli eventi dei webhook, il registro delle consegne e gli ambiti delle chiavi API.

- **Slack, Discord e Mailchimp** sono webhook che crei tu stesso nella scheda **Webhook** (scegliendo il **Tipo di connettore** corrispondente). Non richiedono una chiave API.
- **Claude** (con accesso tramite il tuo account B1) compare nella scheda **App collegate**, dove puoi revocarlo.
- **Zapier, ChatGPT e Claude con una chiave** si autenticano con una **chiave API B1**, creata nella scheda **Chiavi API**. La chiave:

  - È legata alla persona che l'ha creata ed eredita i permessi di quella persona
  - Può essere limitata con **ambiti**. Ad esempio, uno script che legge soltanto la tua rubrica ha bisogno di `people:read`, non di `settings:write`
  - Può essere eliminata in qualsiasi momento, interrompendo subito l'accesso dell'integrazione senza influire su nient'altro

Anche Zapier registra un [webhook](/docs/developer/api/webhooks) per tuo conto quando uno Zap viene attivato, e lo rimuove quando disattivi lo Zap: non devi gestire tu l'URL del webhook.

:::tip
Perché Zapier registri automaticamente i webhook, la chiave API deve avere l'ambito **`settings:write`** (oltre agli ambiti delle risorse coinvolte dall'integrazione). Zapier controlla inoltre la chiave rispetto all'elenco dei webhook di B1 quando la colleghi, quindi una chiave senza `settings:write` non supera il test di connessione, anche se i tuoi Zap usano solo azioni di B1.
:::

## Costi {#cost}

ChurchApps è gratuito e open source. Slack/Discord, l'[`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk) e il connettore ufficiale di Zapier sono anch'essi gratuiti da parte nostra. I terzi possono addebitare costi per le proprie piattaforme (Zapier ha un piano gratuito generoso; Slack e Discord sono gratuiti per questo uso).

## Costruire la propria integrazione {#building-your-own}

Se nessuna delle opzioni precedenti fa per te, ogni parte di B1 è accessibile:

- **[REST API](/docs/developer/api)**: chiama B1 da qualsiasi linguaggio con un'intestazione `Authorization: Bearer cak_…`
- **[Webhook](/docs/developer/api/webhooks)**: collega un endpoint HTTPS pubblico a uno o più tipi di evento e ricevi payload JSON firmati
- **[OAuth + App collegate](/docs/developer/api/connected-apps)**: se stai costruendo un prodotto SaaS usato da molte chiese

## Prossimi passi {#next-steps}

- [Impostazioni sviluppatori](./developer-settings.md): le schede Chiavi API, Webhook e App collegate, campo per campo
- [Slack e Discord](./slack-discord.md): pubblica notifiche in chat
- [Zapier](./zapier.md): collegati a oltre 7.000 app
- [Claude](./claude.md): chiedi a Claude di Anthropic dei dati della tua chiesa
- [ChatGPT](./chatgpt.md): chiedi a ChatGPT di OpenAI dei dati della tua chiesa
- [Servizi collegati](./services/index.md): ricette per singoli servizi (Mailchimp, Donorbox, Clearstream, …)

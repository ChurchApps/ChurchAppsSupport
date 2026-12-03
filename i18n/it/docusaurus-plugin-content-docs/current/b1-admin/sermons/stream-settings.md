---
title: "Impostazioni trasmissione"
description: "Scegli le Schede dei contenuti mostrate accanto alla tua diretta in B1 Admin: le schede integrate Chat e Preghiera e le schede URL esterno, con icone, ordinamento ed eliminazione."
---

# Impostazioni trasmissione

<div class="article-intro">

La pagina Impostazioni trasmissione controlla le **Schede dei contenuti** che compaiono accanto al video sulla pagina della diretta della tua chiesa. Usala per attivare le schede integrate **Chat** e **Preghiera** e per aggiungere schede **URL esterno** che portano gli spettatori a un bollettino, alle note della predica, a una pagina delle donazioni o a qualsiasi altro collegamento. Le schede compaiono agli spettatori nell'ordine che imposti qui.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica servizi** nella sezione **Contenuti** del tuo ruolo. Vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md) se non hai accesso.
- Tieni pronti gli indirizzi web di tutti i collegamenti che vuoi mostrare accanto alla diretta.

</div>

## Aprire le impostazioni trasmissione

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Prediche** e fai clic su **Impostazioni**. Puoi anche andare direttamente a **/sermons/settings**.
2. La pagina si intitola **Impostazioni trasmissione** ("Scegli le schede mostrate accanto alla tua diretta") e contiene un unico riquadro, **Schede dei contenuti**, con l'elenco delle schede nell'ordine in cui gli spettatori le vedono. Ogni riga mostra l'icona della scheda e il **Testo scheda**; il nome di una scheda URL esterno è un link che apre il suo indirizzo in una nuova scheda del browser, così puoi verificarlo.
3. Passa sopra una riga per mostrare i pulsanti **Sposta su**, **Sposta giù** e **Modifica**.

Se non hai ancora aggiunto schede, l'elenco è vuoto e la pagina della diretta mostra solo il video e gli orari dei servizi.

## Tipi di scheda

Ogni scheda ha un **Tipo di collegamento**:

- **URL esterno** -- Apre un indirizzo web che inserisci. La finestra spiega "L'URL esterno si aprirà in una nuova scheda", così gli spettatori mantengono aperta la diretta mentre guardano il collegamento. È il valore predefinito per una nuova scheda.
- **Chat** -- La chat dal vivo integrata. La chat si apre e si chiude attorno a ciascun servizio secondo le impostazioni **Abilita chat - Minuti prima** e **Abilita chat - Minuti dopo** del servizio in [Orari trasmissioni in diretta](./live-streaming.md#configuring-chat-and-video-settings). Gli host con l'autorizzazione **Chat degli host** ricevono anche una scheda privata **Chat degli host**; vedi [Aggiungere conduttori della diretta](./live-streaming.md#adding-streaming-hosts).
- **Preghiera** -- La funzione integrata per le richieste di preghiera.

Le schede Chat e Preghiera non richiedono un URL; un eventuale indirizzo digitato per una di esse viene cancellato al salvataggio.

## Aggiungere una scheda

1. Nel riquadro **Schede dei contenuti**, fai clic su **Aggiungi**. Si apre la finestra **Crea nuova scheda** ("Configura le impostazioni della scheda della barra laterale della diretta").
2. In **Visualizzazione scheda**, digita l'etichetta che vedranno gli spettatori in **Testo scheda** (ad esempio "Bollettino" o "Chat"). Fai clic sulla casella **Icona** per aprire il selettore delle icone e scegline una; una nuova scheda parte con l'icona di collegamento.
3. In **Configurazione del collegamento**, scegli il **Tipo di collegamento**: **URL esterno**, **Chat** oppure **Preghiera**.
4. Per una scheda **URL esterno**, inserisci l'indirizzo completo (come `https://example.com`) nella casella **URL esterno** che compare.
5. Fai clic su **Salva scheda**. Il pulsante mostra **Salvataggio...** mentre la scheda viene memorizzata, poi la finestra si chiude e la nuova scheda compare in fondo all'elenco.

Se lasci vuoto il **Testo scheda**, la finestra mostra "Inserisci un testo valido"; una scheda URL esterno senza indirizzo mostra "Inserisci un URL valido". Fai clic su **Annulla** (oppure sul pulsante di chiusura nell'angolo) per uscire senza salvare.

:::tip
Dai a ogni scheda un'etichetta breve e chiara. Su schermi stretti la barra laterale della diretta ha poco spazio, quindi una o due parole ("Note", "Dona", "Chat") funzionano meglio.
:::

## Modificare una scheda

1. Passa sopra la scheda e fai clic su **Modifica** (la matita). Si apre la finestra **Modifica scheda** con le impostazioni attuali della scheda.
2. Cambia il **Testo scheda**, l'**Icona**, il **Tipo di collegamento** o l'**URL esterno** secondo necessità.
3. Fai clic su **Salva scheda**.

## Riordinare le schede

Le schede vengono mostrate agli spettatori nell'ordine in cui compaiono nell'elenco. Passa sopra una scheda e fai clic su **Sposta su** o **Sposta giù** per cambiarne la posizione. Il nuovo ordine viene salvato subito; non c'è un pulsante Salva separato. La prima scheda non ha la freccia **Sposta su** e l'ultima non ha la freccia **Sposta giù**.

## Eliminare una scheda

1. Passa sopra la scheda e fai clic su **Modifica**.
2. Fai clic su **Elimina** in basso a sinistra della finestra. La finestra **Elimina scheda** chiede "Sei sicuro di voler eliminare questa scheda? Questa azione non può essere annullata."
3. Fai clic su **Elimina** per confermare (il pulsante mostra **Eliminazione...** mentre lavora), oppure su **Annulla** per mantenere la scheda.

:::info
Eliminare una scheda Chat o Preghiera la rimuove solo dalla barra laterale; non elimina la cronologia della chat né modifica le impostazioni della chat di alcun servizio. Puoi aggiungere di nuovo la scheda in qualsiasi momento.
:::

## Verificare il risultato

Apri **Orari trasmissioni in diretta** e fai clic su **Visualizza la tua diretta** per aprire la tua pagina pubblica della diretta (`https://yourchurch.b1.church/stream`) in una nuova scheda del browser. Le tue schede compaiono accanto al lettore nell'ordine che hai impostato. La schermata **Diretta** dell'app per i membri elenca le stesse schede sotto il lettore. Vedi [Trasmissione in diretta (membri)](../../b1-church/content/live-streaming.md) per ciò che vedono gli spettatori.

## Articoli correlati

- [Trasmissione in diretta](./live-streaming.md) -- Programma i servizi e imposta gli orari di chat e di avvio anticipato
- [Gestire le prediche](./managing-sermons.md) -- Aggiungi le predicazioni e gli URL di diretta permanenti che riproducono i tuoi servizi
- [Aspetto](../website/appearance.md) -- I colori e il logo usati dalla tua pagina della diretta
- [Ruoli e autorizzazioni](../settings/roles-permissions.md) -- Concedi **Modifica servizi** e **Chat degli host**

---
title: "Incorporare B1 nel proprio sito web"
description: "Mostra il tuo modulo di donazione, un modulo autonomo o un calendario all'interno di un sito web ospitato altrove, elencando quel sito e incollando un codice di incorporamento."
---

# Incorporare B1 nel proprio sito web

<div class="article-intro">

Se la tua chiesa tiene il sito principale altrove rispetto a B1, puoi comunque inserire al suo interno tre pagine di B1: il modulo delle donazioni, qualsiasi modulo autonomo e qualsiasi calendario. I visitatori possono donare, compilare il modulo o consultare i tuoi eventi senza lasciare il tuo sito. Indichi a B1 quale sito è il tuo, copi un breve frammento di codice e lo incolli in una pagina.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Il tuo sito deve caricarsi tramite `https`, e ti serve un modo per incollarvi HTML. La maggior parte dei creatori di siti web ha un blocco HTML, codice o incorporamento per questo.
- Ti serve il permesso **Modifica contenuti** per aprire la schermata Pagine del sito e le pagine dei calendari, e il permesso **Modifica impostazioni della chiesa** per salvare l'elenco dei siti. Vedi [Ruoli e permessi](../settings/roles-permissions.md).
- Configura le [donazioni online](../donations/online-giving-setup.md) prima di incorporare il modulo delle donazioni.

</div>

## Quando usarlo {#when-to-use-it}

Usa un incorporamento quando il sito della tua chiesa è costruito con un altro strumento e vuoi che donazioni, un modulo di iscrizione o il calendario eventi compaiano nella pagina come parte del contenuto.

- Se il tuo sito è un sito B1, non ti serve questa pagina. Aggiungi invece l'elemento **Donazione**, **Modulo** o **Calendario** nell'[editor delle pagine](./page-editor.md).
- Un semplice link o un codice QR funziona comunque su qualsiasi sito. Vedi [Condividere il tuo link per le donazioni](../donations/online-giving-setup.md#sharing-your-giving-link) e [Condividere un modulo con un codice QR](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Passo 1: elenca il tuo sito {#step-1-list-your-website}

B1 permette di mostrare le tue pagine in un riquadro solo ai siti che hai elencato. Finché il tuo sito non è nell'elenco, l'incorporamento resta vuoto. Questo impedisce ad altri siti di inserire il tuo modulo delle donazioni nelle loro pagine.

1. In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Sito web** e fai clic su **Pagine**.
2. Nel pannello a destra, sotto gli interruttori **Mostra accesso** e **Disattiva sito pubblico**, trova **Incorpora nel tuo sito web**.
3. In **Siti web autorizzati a incorporare le tue pagine**, scrivi l'indirizzo del tuo sito, ad esempio `tuachiesa.org`. Inserisci ogni sito su una riga separata.
4. Fai clic su **Salva**. La nota *Salvato. Gli incorporamenti possono impiegare un minuto ad applicare la modifica.* lo conferma.

Cosa puoi inserire:

- **Solo il dominio.** Se incolli un indirizzo completo come `https://www.tuachiesa.org/dona`, B1 conserva solo `tuachiesa.org`.
- **I sottodomini sono inclusi.** Elencare `tuachiesa.org` copre anche `www.tuachiesa.org` e qualsiasi altro indirizzo che termina con `.tuachiesa.org`.
- **Fino a 10 siti web.** Le voci in più vengono elencate sotto *Solo 10 siti web possono essere elencati. Non salvato:*.
- **Solo indirizzi di siti web.** Qualsiasi altra cosa, come un indirizzo IP o un nome senza punti, viene elencata sotto *Non è un indirizzo di sito web, quindi non salvato:*.

Per disattivare l'incorporamento, svuota la casella e fai clic su **Salva**.

:::info
L'elenco appartiene all'intera chiesa, non a un solo sito. Se hai [più di un sito web B1](./managing-pages.md#multiple-websites), mantieni comunque un unico elenco, e il codice di incorporamento punta sempre all'indirizzo B1 principale della chiesa.
:::

## Passo 2: copia il codice di incorporamento {#step-2-copy-the-embed-code}

Ogni incorporamento ha un proprio codice. Aprilo dal punto che corrisponde a ciò che vuoi mostrare:

| Da incorporare | Dove trovare il codice |
|---|---|
| Il tuo modulo delle donazioni | Nella schermata **Sito web > Pagine**, fai clic su **Codice di incorporamento del modulo donazioni** accanto all'intestazione **Incorpora nel tuo sito web** |
| Un modulo | Apri il modulo da **Moduli** e fai clic su **Codice di incorporamento** nel lato sinistro della sua pagina. Lo hanno solo i moduli autonomi non archiviati |
| Un calendario | Apri il calendario da **Calendari** e fai clic su **Codice di incorporamento**, accanto a **Importa .ics** e **Stampa** |

La finestra **Codice di incorporamento** mostra il codice di quel singolo elemento. Fai clic su **Copia** (il pulsante diventa **Copiato**), poi su **Chiudi**.

Se non hai ancora elencato un sito web, la finestra avvisa *Il tuo sito web non è ancora nell'elenco dei siti autorizzati, quindi questo incorporamento resterà vuoto lì.* Fai clic su **Aggiungi il tuo sito web** per saltare alla casella del Passo 1.

## Passo 3: incollalo nel tuo sito web {#step-3-paste-it-into-your-website}

Nell'editor del tuo sito, aggiungi un blocco HTML o di incorporamento nel punto in cui devono comparire il modulo delle donazioni, il modulo o il calendario, incolla il codice e pubblica la pagina.

Il codice ha due parti: un `<iframe>` che mostra la pagina di B1, e un breve `<script>` che ridimensiona il riquadro per adattarlo al contenuto. Incolla entrambe, senza modifiche.

- Se il creatore del tuo sito rimuove gli script, l'incorporamento funziona comunque. Il riquadro mantiene l'altezza iniziale (900 pixel per le donazioni, 800 per un modulo, 720 per un calendario) e ha una barra di scorrimento quando il contenuto è più alto.
- Puoi inserire più incorporamenti nella stessa pagina.

### Preimpostare il modulo delle donazioni {#presetting-the-giving-form}

Il modulo delle donazioni accetta le stesse opzioni di un [link per le donazioni](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Aggiungile alla fine dell'indirizzo nell'`src` del codice:

`https://tuosottodominio.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` sceglie il fondo, `amount` compila l'importo, e `recurring=1` apre il modulo su un'offerta ricorrente. Usane una qualsiasi o tutte e tre.

## Cosa mostra ogni incorporamento {#what-each-embed-shows}

Ogni incorporamento usa i colori e i caratteri della tua chiesa su uno sfondo bianco, senza il resto del tuo sito B1 intorno: niente intestazione, piè di pagina, banner o analitiche. Le pagine incorporate non vengono indicizzate dai motori di ricerca.

I visitatori sono sempre trattati come ospiti. Un incorporamento non fa mai accedere nessuno e non mostra mai le informazioni di un membro, nemmeno per chi è connesso al tuo sito B1 nello stesso browser. Un link che porta fuori dall'incorporamento si apre in una nuova scheda, così il tuo sito resta visibile.

- **Modulo delle donazioni** -- Il modulo di donazione per gli ospiti, lo stesso che vede un visitatore non connesso su `/donate`. I metodi di pagamento salvati e la cronologia delle donazioni restano sul tuo sito B1.
- **Modulo** -- Il nome del modulo, la foto di intestazione, la descrizione e le domande, seguiti dal messaggio di ringraziamento una volta inviato. Restano validi le [date di disponibilità](../forms/form-access.md). Incorpora moduli **Pubblici**: un modulo **Limitato** mostra un link di accesso al posto delle domande, e quel link apre il tuo sito B1 in una nuova scheda.
- **Calendario** -- Il calendario e i suoi eventi. Cliccando su un evento se ne aprono i dettagli in una finestra all'interno del riquadro.

## Se il tuo sito pubblico è disattivato {#if-your-public-website-is-disabled}

Le chiese che attivano [Disattiva sito pubblico](./managing-pages.md#what-disabling-the-public-website-does) possono comunque incorporare. Quando almeno un sito web è nel tuo elenco, gli incorporamenti del modulo delle donazioni, del modulo e del calendario vengono serviti ai visitatori non connessi. Fino ad allora vengono inviati alla schermata di accesso come ogni altra pagina nascosta, e l'incorporamento resta vuoto.

## Risoluzione dei problemi {#troubleshooting}

- **Il riquadro è vuoto.** Il tuo sito non è nell'elenco, oppure l'hai aggiunto meno di un minuto fa. Controlla l'ortografia in **Siti web autorizzati a incorporare le tue pagine** rispetto all'indirizzo nella barra del browser, attendi un minuto e ricarica. Verifica anche che la tua pagina si carichi tramite `https`.
- **Il riquadro è vuoto solo nell'editor del tuo sito.** Alcuni editor mostrano l'HTML incollato dentro un riquadro proprio, servito da un dominio diverso da quello del tuo sito. Se l'incorporamento funziona nella pagina pubblicata ma non nell'editor, o non funziona affatto, prova ad aggiungere all'elenco anche il dominio da cui l'editor serve quel riquadro.
- **Il riquadro non si ridimensiona, oppure ha una sua barra di scorrimento.** Il creatore del tuo sito ha rimosso lo script, quindi il riquadro resta alla sua altezza iniziale. Usa un blocco che consente gli script, oppure cambia il numero di `height` nel codice in base alla tua pagina.
- **Il riquadro è vuoto e il tuo sito pubblico è disattivato.** Elenca almeno un sito web. Vedi [Se il tuo sito pubblico è disattivato](#if-your-public-website-is-disabled).
- **Un modulo mostra un link di accesso.** Il modulo è **Limitato**. Cambia **Accesso al modulo** in **Pubblico** nelle impostazioni del modulo per permettere ai visitatori di compilarlo dall'incorporamento.
- **Su un modulo non c'è il link Codice di incorporamento.** Ce l'hanno solo i moduli autonomi, e non i moduli archiviati.

## Articoli correlati {#related-articles}

- [Gestire le pagine](./managing-pages.md) -- La schermata Pagine del sito, incluso l'interruttore **Disattiva sito pubblico**
- [Configurazione delle donazioni online](../donations/online-giving-setup.md) -- Link per le donazioni, fondi preimpostati e donazioni ricorrenti
- [Creare moduli](../forms/creating-forms.md) -- Costruire moduli autonomi e condividerli
- [Calendario curato](../calendars/curated-calendar.md) -- Altri modi per condividere un calendario

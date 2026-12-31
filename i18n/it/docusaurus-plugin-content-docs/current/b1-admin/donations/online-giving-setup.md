---
title: "Configurazione delle donazioni online"
description: "Collega Stripe, Kingdom Funding, Paystack o PawaPay a B1 Admin così i membri possono donare online tramite il tuo sito B1.church e le offerte si sincronizzano con i tuoi registri."
---

# Configurazione delle donazioni online

<div class="article-intro">

B1 Admin si integra con **Stripe**, **Kingdom Funding**, **Paystack** (per le chiese in Africa) e **PawaPay** (denaro mobile in Africa) così i tuoi membri possono donare online tramite il tuo sito B1.church. Una volta configurato, le donazioni online compaiono automaticamente nei tuoi registri delle donazioni insieme alle offerte inserite manualmente, mantenendo tutto in un unico sistema.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura i tuoi [fondi per le donazioni](funds.md) così i donatori possono destinare le loro offerte
- Crea un account Stripe su [stripe.com](https://stripe.com) e attivalo (disattiva la modalità di test)
- Tieni pronte le credenziali di accesso a B1 Admin

</div>

## Configurare Stripe

1. Crea un account su [stripe.com](https://stripe.com) se non ne hai già uno. Assicurati di **attivare il tuo account** e di disattivare la modalità di test.
2. In Stripe, vai su **Developers > API Keys** (Sviluppatori > Chiavi API).
3. Copia la tua **Publishable Key** (chiave pubblicabile).
4. Accedi a [B1 Admin](https://admin.b1.church/).
5. Vai su **Impostazioni** e apri la sezione **Donazioni** (Giving).
6. Clicca su **Modifica** nella sezione **Donazioni**.
7. Imposta il **Provider** su **Stripe**.
8. Incolla la tua Publishable Key nel campo **Public Key**.
9. Torna su Stripe e mostra la tua **Secret Key** (puoi visualizzarla una sola volta, quindi salvane una copia di backup).
10. Incolla la Secret Key nel campo **Secret Key** e clicca su **Salva**.

:::warning
La tua Secret Key di Stripe viene mostrata una sola volta. Copiala in un luogo sicuro prima di lasciare la dashboard di Stripe. Se la perdi, dovrai generarne una nuova.
:::

:::info
Chiunque possa modificare le impostazioni della tua chiesa riceve un'email quando le offerte online vengono attivate o cambia il loro account. Vedi [Email quando cambiano le impostazioni delle offerte](giving-settings.md#change-alerts).
:::

## Scegliere la valuta {#choosing-your-currency}

Dopo aver selezionato Stripe come provider, accanto alle tue chiavi API compare un menu a tendina **Valuta**. Scegli la valuta che corrisponde alla valuta di regolamento del tuo account Stripe, così le donazioni vengono addebitate correttamente.

Se non hai ancora salvato una valuta, il menu parte dalla valuta del paese della tua chiesa indicato in fase di registrazione invece che dai dollari USA. Verifica che corrisponda al tuo account Stripe prima di salvare.

Se la tua chiesa non accetta donazioni online, lascia **Provider** su **Nessuno** e scegli comunque una **Valuta** -- l'elenco comprende allora tutte le valute, con la nota "La valuta in cui la chiesa registra le donazioni." Le offerte inserite a mano nei lotti vengono registrate in quella valuta, e i totali delle donazioni vengono mostrati in essa.

Le valute supportate includono USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL e PHP. Puoi verificare o modificare la valuta predefinita del tuo account nella tua [Dashboard di Stripe](https://dashboard.stripe.com/settings/currencies).

:::info
La valuta selezionata qui viene usata per le donazioni una tantum, gli abbonamenti ricorrenti, il calcolo delle commissioni e i report delle donazioni. Se cambi valuta più avanti, solo le nuove donazioni e i nuovi abbonamenti useranno la nuova valuta -- le offerte ricorrenti esistenti continuano nella valuta con cui sono state create.
:::

:::warning
Assicurati che il tuo account Stripe sia configurato per accettare la valuta che scegli. Se il tuo account Stripe non supporta la valuta selezionata, le donazioni falliranno al checkout.
:::

## Apple Pay e Google Pay

Le chiese che usano Stripe ricevono automaticamente i pulsanti Apple Pay e Google Pay nella pagina pubblica delle donazioni. I pulsanti compaiono sopra i campi della carta per le donazioni una tantum, una volta che il donatore ha scelto un fondo e un importo, e solo quando il browser o il dispositivo del donatore ha un wallet configurato. Le donazioni ricorrenti usano ancora i campi della carta o del conto bancario.

Google Pay non richiede alcuna configurazione. Apple Pay richiede che il dominio della tua pagina delle donazioni sia registrato presso Stripe; B1 lo registra la prima volta che la pagina delle donazioni viene caricata sul tuo dominio. Se il pulsante Apple Pay non compare su un iPhone, controlla **Settings > Payment method domains** (Impostazioni > Domini per i metodi di pagamento) nella tua Dashboard di Stripe e conferma che il tuo dominio `yoursubdomain.b1.church` (o personalizzato) sia elencato e verificato.

## Donazioni anonime

I donatori nella pagina pubblica delle donazioni possono spuntare **Dona in forma anonima**. Un'offerta anonima viene registrata senza alcun donatore associato, va comunque al fondo scelto dal donatore e compare come **Anonimo** nei tuoi lotti e nei report. L'email del donatore è comunque richiesta così la ricevuta può essere inviata, ma non viene creato alcun profilo persona. Le donazioni anonime sono solo una tantum e non compaiono in nessun estratto conto delle donazioni.

## Donazioni ricorrenti non riuscite {#failed-recurring-gifts}

Quando un'offerta ricorrente su Stripe o Kingdom Funding non riesce (ad esempio per una carta scaduta o rifiutata), l'addebito non riuscito compare in **Donazioni > Donazioni non riuscite** con il donatore, l'importo, la data e il motivo fornito dal gateway. Clicca su **Riprova** per ritentare l'addebito una volta che il donatore ha aggiornato il suo metodo di pagamento.

B1 invia anche un'email al donatore quando l'addebito fallisce, e di nuovo tre e sette giorni dopo se non è ancora andato a buon fine, con un link per aggiornare il metodo di pagamento in B1.church. Vedi [Donazioni non riuscite](failed-gifts.md) per la pagina, le email e il pannello **Eventi non riusciti** nella pagina Lotti.

:::info
Se la tua chiesa ha configurato Stripe prima che questa funzione esistesse, apri **Impostazioni** > **Donazioni**, clicca su modifica e clicca una volta su **Salva**. Questo aggiorna il webhook di Stripe così gli addebiti non riusciti vengono comunicati a B1. Su Kingdom Funding, verifica che il webhook nel pannello di controllo di Kingdom Funding invii anche le transazioni non riuscite, non solo quelle riuscite.
:::

## Contestazioni di carte perse (Stripe)

Se un donatore contesta una donazione con carta presso la sua banca e Stripe comunica che la chiesa ha **perso** la contestazione, B1 contrassegna la donazione come **Rimborsata**, come per un rimborso. La donazione esce quindi dagli estratti conto, dai totali e dai report. Le contestazioni vinte dalla chiesa, o che si chiudono in altro modo, lasciano la donazione com'era.

:::info
Se la tua chiesa ha configurato Stripe prima di novembre 2026, apri **Impostazioni** > **Donazioni**, clicca su modifica e clicca una volta su **Salva**. Questo aggiorna il webhook di Stripe così B1 viene informato quando una contestazione si chiude.
:::

## Metodi di pagamento usati da una donazione ricorrente

Una carta o un conto bancario salvato non può essere eliminato mentre una delle donazioni ricorrenti attive del donatore viene addebitata su di esso. Tentando, compare il messaggio: "Questo metodo di pagamento è usato da una donazione ricorrente. Sposta la donazione su un altro metodo di pagamento, poi elimina questo." Questo vale sia per il personale che gestisce i metodi di pagamento di un donatore sia per i membri. Modifica prima la donazione ricorrente per usare un altro metodo, oppure annullala, e poi elimina il vecchio metodo.

Questo controllo funziona per Stripe, Kingdom Funding e Paystack. Per PayPal, B1 non può verificare quale metodo usa una donazione ricorrente, quindi l'eliminazione procede come prima.

## Aggiungere una pagina delle donazioni al tuo sito B1.church

1. Vai su [b1.church](https://b1.church/) ed effettua l'accesso.
2. Clicca sull'icona **Impostazioni**.
3. Clicca su **Aggiungi scheda**.
4. Scegli **Donazione** come tipo.
5. Inserisci un nome per la scheda (ad es. "Dona") e clicca su **Salva**.
6. Facoltativamente, cambia l'icona della scheda -- digita "Don" nella ricerca icone per un'icona legata alle donazioni.

La tua pagina delle donazioni è ora attiva. I membri possono visitarla all'indirizzo `yoursubdomain.b1.church/donate`.

## Condividere il tuo link per le donazioni {#sharing-your-giving-link}

Per trovare il tuo URL per le donazioni, vai su **B1 Admin** e clicca sull'icona **Impostazioni** per vedere il tuo sottodominio. Il link alle donazioni segue questo formato:

`https://yoursubdomain.b1.church/donate`

Condividi questo link sul tuo sito web, nelle email o nel bollettino così i membri sanno dove donare online. Per inserire il modulo delle donazioni direttamente su un sito web ospitato al di fuori di B1, vedi [Incorporare B1 nel tuo sito web](../website/embedding.md).

Puoi anche cliccare su **Link alla pagina delle donazioni** in cima a **Donazioni > Fondi** per copiare questo link oppure scaricarlo come codice QR (**Scarica PNG**).

### Link con un fondo e un importo preimpostati {#links-with-a-preset-fund-and-amount}

Per indirizzare subito i donatori a un fondo specifico, vai su **Donazioni > Fondi** e clicca su **Link per donare** nel fondo. Facoltativamente inserisci un importo, poi copia il link. La finestra mostra anche un codice QR per lo stesso link; clicca su **Scarica PNG** per salvarlo per un bollettino, una diapositiva o un poster. Quando un donatore apre il link o scansiona il codice, il fondo e l'importo sono già selezionati nella pagina delle donazioni. Il link ha questa forma:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

Gli stessi parametri funzionano nell'elemento **Link per donare** del costruttore di siti web.

### Link che partono da una donazione ricorrente {#links-that-start-on-a-recurring-gift}

Sia la finestra **Link per donare** sia **Link alla pagina delle donazioni** hanno una casella **Inizia come donazione ricorrente**. Spuntala e il link (e il suo codice QR) riceve `recurring=1`, ad esempio:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

Il modulo delle donazioni si apre allora con **Ricorrente** selezionato invece che una tantum. I donatori vedono comunque entrambe le opzioni e possono passare a un'offerta una tantum prima di donare. Usalo per un pulsante "Dona ogni mese" o per un codice QR su una scheda di impegno.

:::info
I membri già connessi vengono reindirizzati da `/donate` alla loro pagina personale **Donazioni**. Il fondo, l'importo e la scelta ricorrente del link vengono mantenuti, e il modulo delle donazioni si apre pronto da compilare.
:::

Se un fondo ha una **Descrizione** (impostata nella pagina [Fondi](funds.md#fund-descriptions-on-the-giving-form)), essa viene mostrata sotto il fondo quando un donatore apre il link di quel fondo.

## Notifiche di donazione

Stripe invia una notifica via email ogni volta che viene ricevuta una donazione. Per cambiare l'indirizzo email della notifica, vai alla dashboard di Stripe, clicca sul tuo profilo in alto a destra, scegli **Profile** (Profilo) e aggiorna il tuo indirizzo email.

## Email ai donatori {#donor-emails}

B1 invia le proprie email al donatore, dal nome della tua chiesa e con il tuo **Logo per sfondo chiaro** in alto, così non hai bisogno di un processo separato per le ricevute delle donazioni online:

- **Grazie per la tua donazione** -- inviata all'indirizzo email associato all'offerta non appena un'offerta una tantum va a buon fine o una donazione ricorrente viene attivata. Elenca ogni **Fondo** e **Importo**; quando il donatore ha coperto la commissione di elaborazione, aggiunge una riga **Commissione di transazione** e il **Totale**. Per una donazione ricorrente mostra anche l'**Intervallo** e la data di inizio, e contiene il link "Modifica il tuo abbonamento qui!" alla pagina Donazioni del donatore su B1.church. Anche i donatori anonimi la ricevono, perché inseriscono comunque un'email.
- **La tua donazione ricorrente richiede attenzione** e **La tua donazione ricorrente è stata annullata** -- inviate quando un addebito ricorrente fallisce e se Stripe alla fine annulla la pianificazione. Vedi [Donazioni non riuscite](failed-gifts.md#what-the-donor-receives).

Le offerte che registri a mano in un lotto non inviano alcuna email; per quelle stampa una [ricevuta](recording-donations.md#printing-a-receipt-for-one-gift) se il donatore la desidera. Per ringraziare i donatori con parole tue, usa un [flusso di lavoro](../serving/workflows.md#triggers) **Donazione · Creata** con un modello di email.

## Opzioni per la commissione di elaborazione

I donatori vedono sempre nel modulo delle donazioni una casella che offre di coprire la commissione di elaborazione, così la chiesa riceve l'intero importo: "Aggiungo generosamente ... per coprire le commissioni di transazione così potete trattenere il 100% della mia donazione." Per rendere la copertura della commissione *obbligatoria* invece che facoltativa, vai su **Impostazioni > Donazioni**, clicca su modifica e attiva l'interruttore **Commissione di transazione** accanto alle tue chiavi (il testo di aiuto dice "Obbliga automaticamente gli utenti a coprire le commissioni di transazione"). Il modulo mostrerà allora "Si applicano commissioni di transazione di ..." e la commissione viene sempre aggiunta al totale.

Le tariffe usate per calcolare la commissione si trovano in **Commissioni ed estratti conto**: **Tariffa fissa [ Carta di credito ]** e **Commissione di transazione [ Carta di credito ]** per le carte, per le donazioni via bonifico bancario (ACH) Stripe in dollari USA **Tariffa fissa [ ACH ]** (una percentuale) e **Limite massimo [ ACH ]**, e per le offerte bancarie Kingdom Funding **Tariffa fissa [ Kingdom Funding ACH ]** e **Commissione di transazione [ Kingdom Funding ACH ]** (lasciate vuote, le offerte bancarie usano le tariffe delle carte). Partono dalle tariffe standard del tuo provider; modificale se le tue tariffe negoziate sono diverse, poi clicca su **Salva**. Ogni campo è descritto nel [Riferimento delle impostazioni donazioni](giving-settings.md#processing-fee-rates).

:::tip
Dopo la configurazione, fai una piccola donazione di prova per verificare che tutto funzioni prima di annunciare le donazioni online alla tua comunità.
:::

## Configurare Kingdom Funding

Kingdom Funding è un processore di pagamenti cristiano che supporta carte di credito/debito e bonifici bancari ACH. Se la tua chiesa è iscritta a Kingdom Funding, puoi collegarlo come gateway per le donazioni.

:::info
L'integrazione con Kingdom Funding è attualmente in beta. Contatta il tuo referente B1 per attivarla per la tua chiesa.
:::

1. Registrati o accedi su [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply).
2. Ottieni la tua **Tokenization Key** e la tua **Source Key** dalla dashboard di Kingdom Funding.
3. In B1 Admin, vai su **Impostazioni**, apri la sezione **Donazioni** e clicca su modifica.
4. Imposta il **Provider** su **Kingdom Funding**.
5. Incolla le chiavi nei campi **Tokenization Key** e **Source Key**.
6. Inserisci la **Webhook Key** (il segreto di firma del webhook dal pannello di controllo di Kingdom Funding), e copia l'URL del webhook mostrato sotto il provider nelle tue impostazioni di Kingdom Funding così Kingdom Funding può avvisare B1 delle transazioni completate. Attiva sia gli eventi di transazione riuscita sia quelli di transazione non riuscita, così le donazioni ricorrenti rifiutate compaiono in [Donazioni non riuscite](failed-gifts.md).
7. Clicca su **Salva**.

Una volta collegato, i membri vedranno un interruttore carta/conto nella pagina delle donazioni e potranno donare con carta di credito o bonifico ACH. Le offerte bancarie possono avere una commissione di elaborazione diversa da quella delle carte; vedi [Commissioni bancarie (ACH) di Kingdom Funding](giving-settings.md#kingdom-funding-ach-fees). Se un'offerta compare in Kingdom Funding ma non in B1, usa [Importa donazioni mancanti](stripe-import.md) per portarla dentro.

## Pulsanti PayPal e Venmo

PayPal non è più offerto nell'elenco **Provider** per le nuove configurazioni. Le chiese già collegate a **PayPal** ricevono i pulsanti **PayPal** e **Venmo** sopra i campi della carta nella pagina delle donazioni per le offerte una tantum. I donatori che cliccano su uno completano il pagamento in una finestra PayPal, e l'offerta viene registrata come qualsiasi altra donazione online. Venmo compare solo per i donatori negli Stati Uniti su dispositivi considerati idonei da PayPal. Le donazioni ricorrenti usano ancora i campi della carta.

## Configurare Paystack (Africa)

Stripe non apre account per le chiese in Ghana, Nigeria, Kenya, Sudafrica o Costa d'Avorio. [Paystack](https://paystack.com) sì, e accetta carte locali, **denaro mobile** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), bonifici bancari e USSD -- i donatori pagano nella tua valuta locale (GHS, NGN, KES, ZAR, XOF).

1. Registrati su [paystack.com](https://paystack.com) con il certificato di registrazione dell'attività della tua chiesa e un conto bancario locale, e completa la revisione di attivazione (go-live) di Paystack.
2. Nella Dashboard di Paystack apri **Settings → API Keys & Webhooks** (Impostazioni → Chiavi API e Webhook) e copia la **Public Key** e la **Secret Key** (usa le chiavi live, non quelle di test).
3. In B1 Admin, vai su **Impostazioni**, apri la sezione **Donazioni** e clicca su modifica.
4. Imposta il **Provider** su **Paystack**, incolla la Public Key e la Secret Key, e scegli la tua **Valuta**.
5. Copia l'**URL del webhook** mostrato sotto il provider, torna alla Dashboard di Paystack (**Settings → API Keys & Webhooks**) e incollalo nel campo **Webhook URL**. È così che vengono registrate le donazioni ricorrenti e i pagamenti con denaro mobile.
6. Salva.

I donatori completano il pagamento in una finestra sicura di Paystack e possono scegliere lì carta, denaro mobile o bonifico bancario. Note:

- **Le donazioni ricorrenti** richiedono una carta; il denaro mobile non può essere addebitato di nuovo automaticamente, quindi Paystack permette solo donazioni una tantum con denaro mobile.
- Le donazioni ricorrenti Paystack possono essere annullate da B1 ma non messe in pausa o modificate -- annulla e crea una nuova donazione per cambiare l'importo.
- Le tariffe di **Commissione di elaborazione** riflettono le tariffe Paystack per le carte locali nella tua valuta; modificale se le tue tariffe negoziate sono diverse.

## Configurare PawaPay (denaro mobile) {#pawapay}

[PawaPay](https://pawapay.io) accetta **denaro mobile** in circa 20 paesi africani attraverso un unico account, inclusi M-Pesa, MTN MoMo, Airtel Money, Orange Money e Wave. I donatori inseriscono il numero di telefono nella tua pagina delle offerte e approvano il pagamento con il PIN del denaro mobile. Non serve una carta o un conto bancario. Quali reti puoi usare dipende da ciò che PawaPay ha attivato per il tuo account.

1. Crea un account su [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Inizi dalla loro dashboard di test (il sandbox); la dashboard live si apre dopo che PawaPay ha approvato la tua chiesa.
2. In B1 Admin, vai su **Impostazioni**, apri la sezione **Donazioni** e fai clic su **Modifica**. Imposta il **Fornitore** su **PawaPay** e copia l'**URL del webhook** mostrato sotto.
3. Nella dashboard di PawaPay, apri **System Configuration → Callback URLs** e incolla quell'indirizzo sia per **deposits** sia per **refunds**. PawaPay lo chiede prima di consentirti di creare un token.
4. Sempre in **System Configuration**, apri **API Tokens**, genera un token e copialo. PawaPay lo mostra una sola volta.
5. Torna in B1 Admin, incollalo in **API Token**, imposta **Modalità** in base alla dashboard da cui proviene (**Test (sandbox)** o **Live**), e scegli la tua **Valuta**.
6. Inserisci le tue tariffe PawaPay in **Commissioni e rendiconti** se vuoi che i donatori possano coprire la commissione.
7. Salva. B1 verifica il token con PawaPay e ti avvisa se non viene accettato, oppure se il tuo account non può ricevere la valuta scelta.

Note:

- **Andare in produzione** richiede un nuovo token dalla dashboard live, con anche gli URL di callback impostati lì. Cambia **Modalità** in **Live** e incolla il nuovo token.
- **Le donazioni ricorrenti non sono disponibili**, perché ogni pagamento con denaro mobile deve essere approvato sul telefono del donatore.
- **Una valuta alla volta.** I donatori vedono le reti che accettano la valuta che hai scelto.
- Alcune reti accettano solo importi interi, e ciascuna ha il proprio importo minimo e massimo. Il modulo delle offerte lo indica al donatore.
- Lascia disattivata in PawaPay l'opzione **only accept signed requests**. B1 non firma le proprie richieste e rifiuterà di salvare se è attiva.
- I **rimborsi** avviati in B1 possono richiedere del tempo. Se PawaPay sta ancora restituendo il denaro, la donazione passa a **Rimborsata** quando PawaPay lo conferma.

## Passaggi successivi

- Cerca qualsiasi campo in **Impostazioni > Donazioni** nel [Riferimento delle impostazioni donazioni](giving-settings.md)
- Usa [Importa donazioni mancanti](stripe-import.md) per portare in B1 Admin le transazioni di Stripe o Kingdom Funding se non si sincronizzano automaticamente
- Controlla i tuoi [Report delle donazioni](donation-reports.md) per verificare che le donazioni online compaiano correttamente
- Genera gli [Estratti conto delle donazioni](giving-statements.md) che includono sia le donazioni online sia quelle offline

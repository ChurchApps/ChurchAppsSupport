---
title: "Impostazioni dell'app mobile"
description: "Configura le schede di navigazione, le icone della schermata Home, il messaggio di accesso, le istruzioni per le richieste di evento, i colori dell'app, le notifiche push e la privacy dell'elenco membri per l'app dei membri B1.church in B1 Admin."
---

# Impostazioni dell'app mobile

<div class="article-intro">

La pagina Impostazioni dell'app mobile ti permette di configurare le schede di navigazione che compaiono nell'**esperienza mobile B1.church (PWA)** per i membri della tua chiesa. Puoi decidere quali schede sono visibili, dove portano e come vengono visualizzate.

</div>

## Video di formazione

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Le schede configurate qui compaiono nell'app B1, che i membri possono [installare come Progressive Web App (PWA)](../../b1-church/getting-started/installing-pwa.md). Condividi con i membri la pagina di installazione della tua chiesa — `https://yourchurchname.b1.church/mobile/install` — che li guida nell'installazione dell'app sul loro dispositivo, senza bisogno di scaricarla da App Store o Google Play. Il riquadro **Link di installazione** in cima alla pagina Portale membri ti fornisce questo link e un codice QR (vedi [Condividere il link di installazione](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Prima di iniziare</h4>

- **Navigazione** e **Notifiche push** richiedono il permesso **Modifica contenuti**; **Tema dell'app**, **Portale membri** e **B1 CheckIn** richiedono **Modifica impostazioni chiesa**; **Etichette** richiede **Modifica presenze**. Vedi [Ruoli e permessi](./roles-permissions.md) se non hai accesso.
- Configura prima le tue [Impostazioni chiesa](./church-settings.md), incluso il nome della chiesa e il tuo brand

</div>

## Accedere alle impostazioni di navigazione

1. In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra) ed espandi **Mobile**.
2. Clicca su **Navigazione** (`/mobile/navigation`). Ti serve il permesso **Modifica contenuti** per vederla. Aprendo `/mobile` si arriva qui se hai quel permesso, altrimenti si arriva su **Tema dell'app**.
3. L'elenco **Schede dell'app** mostra le schede attuali in ordine. Ogni riga mostra l'icona o la foto della scheda, il nome, un badge con la visibilità e dove porta: l'indirizzo per una scheda **URL esterno**, il tipo per le altre schede oppure **Cartella · 3 schede** (il numero di schede che contiene) per una cartella. Le schede dentro una cartella sono rientrate sotto di essa. La nota sopra l'elenco ricorda che le prime tre schede compaiono nella barra delle schede del telefono e le altre sono sotto **Altro**.

Il menu Mobile contiene anche **Tema dell'app**, **Portale membri**, **B1 CheckIn**, **Etichette** e **Notifiche push**. Tema dell'app e Portale membri sono trattati più avanti; vedi [Notifiche push](#push-notifications) per programmare le notifiche. **B1 CheckIn** contiene le impostazioni del chiosco: registrazione degli ospiti tramite QR, l'[annuncio di check-in](../attendance/check-in.md#check-in-announcement) che le famiglie vedono prima di scegliere chi registrare, e il tema del chiosco. Vedi [Check-In](../attendance/check-in.md).

## Aggiungere una nuova scheda {#adding-a-new-tab}

1. Clicca sul pulsante **Aggiungi scheda** in cima alla pagina.
2. Compila i dettagli della scheda:
   - **Nome scheda** -- L'etichetta che appare sulla scheda (ad esempio "Predicazioni" o "Dona").
   - **Icona** -- Clicca sul pulsante dell'icona alla fine della casella **Nome scheda** (etichettato **Cambia**) per aprire il selettore icone e scegliere un'icona. Una nuova scheda parte con un'icona a forma di link; scegline un'altra se preferisci.
   - **Immagine** -- Clicca su **Seleziona immagine** (o **Cambia immagine**) per assegnare alla scheda una foto. La foto viene ritagliata in 16:9 quando la scegli e salvata fino a 1280 × 720 pixel, quindi parti da un'immagine di almeno quella dimensione e tieni testi e loghi lontani dai bordi. Le schede con una foto compaiono come riquadri fotografici nella schermata Home dell'app -- vedi [Riquadri della schermata Home](#home-screen-tiles). Per rimuovere la foto, clicca su **Rimuovi immagine** e salva; la scheda apparirà poi come scheda normale, non come riquadro Home.
   - **Tipo di scheda** -- **Bibbia**, **Diretta**, **Versetto del giorno**, **Predicazioni**, **Check-in**, **Donazione**, **Elenco membri**, **I miei gruppi**, **Opportunità di volontariato**, **Piani di servizio**, **Canzoni**, **Iscrizioni**, **Richieste**, **URL esterno**, **Pagina interna** o **Cartella**. **Canzoni** apre un elenco ricercabile di tutti i brani della tua libreria (da **Servizio > Canzoni**); toccando un brano si vedono testo e accordi, file e audio, la stessa vista che si apre da un piano (vedi [Libreria canzoni](/docs/b1-church/plans/songs) per ciò che vedono i membri). **Iscrizioni** apre le iscrizioni agli eventi del membro; **Richieste** apre Le mie richieste, dove un membro può richiedere un evento e vedere lo stato delle richieste passate. Imposta la Visibilità su Utenti connessi o Membri e personale per queste schede, perché richiedono un membro connesso. Per **Canzoni**, scegli Membri del team di servizio o Gruppi specifici (come il tuo team di lode) per limitare chi vede la libreria canzoni.
   - **URL** -- Mostrato per le schede **URL esterno**: l'indirizzo web che la scheda apre.
   - **Pagina** -- Mostrato per le schede **Pagina interna**: scegli una delle pagine del tuo sito web.
   - **Etichetta di navigazione breve (facoltativa)** -- Un nome più corto per la barra delle schede del telefono e per l'intestazione del computer, fino a 24 caratteri, per un **Nome scheda** lungo che verrebbe tagliato (ad esempio "Gruppi" per "I miei piccoli gruppi"). La casella mostra un'anteprima alla larghezza di una scheda del telefono. La pagina **Altro** dell'app e i lettori di schermo usano ancora il **Nome scheda** completo. Compare per i tipi di scheda integrati e le cartelle, ma non per le schede **URL esterno**, **Pagina interna** o **Versetto del giorno**, né per le schede dentro una cartella.
   - **Scheda padre** -- Inserisci la scheda in una scheda **Cartella**, oppure lasciala su **Nessuna (primo livello)**. Vedi [Dove compaiono queste schede](#where-these-tabs-appear).
   - **Visibilità** -- Chi può vedere questa scheda: **Tutti (inclusi gli anonimi)**, **Utenti connessi**, **Membri e personale**, **Solo personale**, **Membri del team di servizio** o **Gruppi specifici...** (poi seleziona i gruppi sotto **Seleziona gruppi:**). Per una scheda **Elenco membri**, questo controlla solo chi vede la scheda stessa; chi può aprire l'elenco si imposta con **Mostra nell'elenco** nella pagina Portale membri (vedi [Impostazioni elenco membri e messaggi](#member-directory--messaging-settings)).
3. Clicca su **Salva scheda** per aggiungerla alla tua app (il pulsante mostra **Salvataggio...** mentre lavora), oppure su **Annulla** per scartarla. Una scheda che sposti dentro o fuori da una cartella finisce in fondo al nuovo elenco.

## Modificare una scheda esistente

1. Clicca sull'icona di modifica (matita) su una scheda nell'elenco **Schede dell'app**.
2. Aggiorna il nome della scheda, l'icona, l'immagine, il tipo o le impostazioni di visibilità.
3. Clicca su **Salva scheda** per applicare le modifiche. Per rimuovere la scheda, clicca su **Elimina scheda** in fondo al modulo e conferma. Eliminare una cartella, o cambiare il **Tipo di scheda** di una cartella in un altro tipo, sposta le sue schede al primo livello.

## Riordinare le schede

Puoi cambiare l'ordine in cui le schede compaiono nell'app mobile. Usa le frecce **Sposta su** e **Sposta giù** su ciascuna scheda per riorganizzarle. Le schede dentro una cartella si spostano all'interno di quella cartella. L'ordine mostrato in questa pagina corrisponde a quello che vedranno i membri nell'app.

:::info
Alcune schede possono comparire automaticamente quando si verificano certe condizioni -- ad esempio, una scheda Diretta può comparire quando una trasmissione è attiva. Le schede aggiunte manualmente ti danno pieno controllo su ciò che i membri vedono in ogni momento.
:::

:::tip
Mantieni il numero di schede gestibile. Da tre a cinque schede funzionano bene per la maggior parte delle chiese. Troppe schede possono rendere confusa la navigazione per i membri.
:::

## Tema dell'app {#app-theme}

**Mobile > Tema dell'app** (`/mobile/theme`) imposta i colori usati dall'app B1, dal portale membri e dal chiosco di check-in. Ti serve il permesso **Modifica impostazioni chiesa**.

1. Espandi **Modalità chiara** o **Modalità scura**.
2. Per ogni colore -- **Sfondo**, **Superficie**, **Primario**, **Contrasto primario** (testo sui pulsanti e intestazioni con colore primario), **Secondario** e **Colore del testo** -- clicca sul campione per scegliere un colore, oppure digitalo nella casella **Hex**. L'**Anteprima** qui sotto mostra un'intestazione, una scheda con testo secondario, un pulsante accanto a uno **Disabilitato** e una **Scheda selezionata** come appare nella barra delle schede dell'app. Se un colore è difficile da leggere sul proprio sfondo (con un rapporto di contrasto inferiore a 4,5 a 1), una nota sopra l'anteprima lo indica, ad esempio *Modifica il Colore del testo o il suo sfondo per raggiungere un rapporto di contrasto del testo di 4,5 a 1.* L'app stessa sostituisce automaticamente un colore leggibile (bianco, nero, oppure una tonalità più scura o più chiara) dove un colore salvato sarebbe troppo difficile da leggere sul proprio sfondo.
3. Clicca su **Salva**.

Clicca su **Ripristina valori predefiniti** per riportare i colori standard nel modulo, poi clicca su **Salva** per mantenerli. Anche il tema **Personalizzato** di B1 Admin usa il colore **Primario** della modalità chiara -- vedi [Gestire il tuo profilo](../profile/managing-profile.md). Il chiosco B1 Checkin usa sempre i colori della **Modalità chiara** -- vedi [Display del chiosco](../../b1-checkin/getting-started/kiosk-display.md#colors).

Per personalizzare l'app dei membri oltre a questi colori, espandi **CSS dell'app**, scrivi il tuo CSS e fai clic su **Salva**. Si applica solo all'interno dell'app dei membri, non al tuo sito web né al chiosco di check-in. Il **CSS personalizzato** del tuo sito (in **Sito web > Aspetto**) non si applica nell'app, quindi gli stili dell'app vanno qui. Inizia ogni regola con `.mobileAppRoot` (ad esempio `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Svuota la casella e fai clic su **Salva** per rimuoverlo. **Ripristina predefiniti** non lo cancella.

Per eseguire i tuoi script nell'app dei membri, espandi **JavaScript dell'app**. Finché non modifichi questa casella e salvi, mostra l'**HTML personalizzato** del tuo sito (in **Sito web > Aspetto**), e l'app continua a eseguirlo come ha sempre fatto. Una volta modificata la casella e cliccato **Salva**, l'app esegue solo ciò che c'è in questa casella e non esegue più l'HTML personalizzato del sito, quindi le due cose possono differire. Usa lo stesso formato dell'HTML personalizzato, con il codice dentro i tag `<script>`. Viene eseguito solo nell'app dei membri, non sul tuo sito web. Salvando la casella vuota, nell'app non viene eseguito nessuno script. Gli script che modificano le schermate dell'app dipendono da come sono costruite tali schermate, che può cambiare man mano che l'app migliora, quindi scrivili in modo che non facciano nulla quando un elemento manca.

## Condividere il link di installazione {#sharing-the-install-link}

La pagina **Portale membri** (`/mobile/b1-mobile`) si apre con un riquadro **Link di installazione** che contiene il link alla pagina di installazione dell'app della tua chiesa. I membri lo aprono sul telefono per ottenere l'app.

1. Nel menu Jump, espandi **Mobile** e clicca su **Portale membri**.
2. Nel riquadro **Link di installazione** in alto, clicca sul link per aprire tu stesso la pagina di installazione, oppure clicca su **Copia** per copiarlo (il pulsante mostra brevemente **Copiato**) e incollarlo in un'email, un messaggio o un post sui social.
3. Clicca su **Codice QR** per mostrare un codice QR del link. Clicca su **Scarica PNG** per salvarlo come immagine, oppure sull'icona di copia sotto il codice per copiare il link. Clicca su **Chiudi** quando hai finito.

Chiunque scansioni il codice arriva alla pagina di installazione dell'app della tua chiesa.

:::tip
Metti il codice QR nel bollettino o su una diapositiva prima o dopo il culto, così le persone possono installare l'app sul momento.
:::

## Impostazioni elenco membri e messaggi {#member-directory--messaging-settings}

La voce **Portale membri** nella stessa sezione Mobile (`/mobile/b1-mobile`, intitolata **Impostazioni portale**) contiene le impostazioni che regolano l'elenco membri e i messaggi privati nell'esperienza B1.church. Ti serve il permesso **Modifica impostazioni chiesa**. Modifica una qualsiasi delle impostazioni sotto e clicca su **Salva** in fondo alla pagina:

- **Gruppo di approvazione elenco** -- Il gruppo che esamina gli aggiornamenti dell'elenco membri e le [richieste di eliminazione account](../profile/account-deletion.md) prima che abbiano effetto.
- **Mostra nell'elenco** -- Chi può aprire l'elenco membri e chi vi è incluso: **Solo amministratori**, **Membri e superiori** (predefinito), **Frequentatori abituali e superiori** oppure **Visitatori e superiori**. Le persone il cui stato di appartenenza è inferiore al livello scelto non vedono l'elenco e non vi sono incluse. **Solo amministratori** chiude l'elenco a tutti tranne al personale con il permesso Persone > Visualizza (il solo stato di appartenenza Personale non basta), che può sempre aprire l'elenco e vedere tutti, indipendentemente da questa impostazione. Gli ospiti non vi sono mai inclusi, perché chi si registra online parte come ospite.
- **Directory si apre su** -- Se la directory elenca per prima le **Persone** (impostazione predefinita) o i **Nuclei familiari**. I membri possono passare dall'una all'altra.
- **Preferenza di visibilità** -- Imposta il valore predefinito per tutta la chiesa, per i membri che non hanno ancora scelto la propria impostazione. **Indirizzo**, **Numero di telefono** ed **Email** hanno ciascuno un proprio menu a tendina (ognuno parte da **Membri**), con gli stessi cinque livelli disponibili ovunque si configuri la visibilità:
  - **Tutti** -- visibile a chiunque, inclusi i visitatori anonimi
  - **Membri** -- visibile solo alle persone con un record di Membro o Personale
  - **Solo gruppi** -- visibile solo alle persone che condividono un gruppo con questa persona, più il personale
  - **I miei leader di gruppo e personale** -- visibile solo ai leader di un gruppo di cui questa persona fa parte, più il personale
  - **Solo personale** -- visibile solo al personale (chiunque abbia lo stato di appartenenza Personale o il permesso Persone > Visualizza) e alla persona stessa

  "Personale" in questi livelli indica chiunque abbia lo stato di appartenenza Personale o il permesso Persone > Visualizza. Le modifiche ai gruppi hanno effetto subito: chi entra in un gruppo, o diventa leader di un gruppo, può vedere i dettagli **Solo gruppi** o **I miei leader di gruppo e personale** dei membri di quel gruppo senza uscire e rientrare.

  I membri possono sostituire questi valori predefiniti per il proprio record dalla scheda **Privacy** del loro profilo nella PWA B1.church -- vedi [Modificare il tuo profilo](/docs/b1-church/getting-started/me-page).
- **Età minima per i messaggi privati** -- Un controllo di tutela dei minori. B1 non aprirà una **nuova** conversazione privata quando una delle due persone è sotto questa età, in base alla data di nascita (se non è presente una data di nascita si usa il ruolo familiare come riserva). Le persone sotto l'età restano pienamente visibili nell'elenco -- viene bloccata solo la messaggistica diretta, in **entrambe le direzioni**, per tutti, personale compreso. Le conversazioni di gruppo e la messaggistica con i genitori di un minore funzionano ancora. Le opzioni sono Disattivato, 13, 16 o 18; il valore predefinito è **18**. Le conversazioni esistenti non sono interessate. Per bloccare i messaggi privati a una sola persona di qualsiasi età, seleziona **Disattiva i messaggi privati** nel modulo [Dati personali](../people/adding-people.md#editing-details) della persona; funziona anche quando questa impostazione è Disattivato.

:::tip
Poiché il controllo sull'età minima si basa sulle date di nascita, assicurati che siano compilate per i bambini della tua comunità. Questa impostazione appartiene alla stessa famiglia di controlli di tutela dei minori dei [controlli di sicurezza del check-in](../attendance/checkin-safety.md).
:::

### Messaggio di accesso nella schermata Home {#home-screen-sign-in-prompt}

I visitatori che aprono la [schermata Home](/docs/b1-church/getting-started/navigating#home) dell'app senza accedere vedono un breve messaggio -- per impostazione predefinita, *"Accedi per vedere i tuoi gruppi, le donazioni e altro."* -- accanto a un pulsante **Accedi**. Le impostazioni **Messaggio di accesso nella schermata Home** nella stessa pagina Portale membri (`/mobile/b1-mobile`) ti permettono di cambiarlo:

- **Mostra il messaggio di accesso nella schermata Home dell'app** -- Disattivalo per nascondere sia il messaggio sia il pulsante **Accedi** dalla schermata Home. I visitatori possono comunque accedere dal menu dell'app.
- **Testo del messaggio di accesso** -- Sostituisci il testo predefinito con un tuo messaggio (fino a 150 caratteri). Lascialo vuoto per usare quello predefinito. Questa casella è disabilitata mentre il messaggio è disattivato.

Clicca su **Salva** per applicare. Un messaggio **Salvato** conferma la modifica. Il salvataggio aggiorna le impostazioni memorizzate nella cache dall'app, quindi la modifica compare la volta successiva che si carica la schermata Home.

### Istruzioni per le richieste di evento {#event-request-instructions}

I membri che aprono **Richiedi un evento** nell'app (vedi [Richiedere eventi e sale](../../b1-church/events/requesting-events.md)) vedono una breve nota in cima alla pagina. Per impostazione predefinita dice *"Il personale approverà ogni sala e ogni elemento."* L'impostazione **Pagina richiesta eventi** nella pagina Portale membri (`/mobile/b1-mobile`) ti permette di sostituirla:

- **Istruzioni per la richiesta di evento** -- Il tuo testo, fino a 1.000 caratteri, mostrato al posto di quello predefinito. Usalo per le linee guida di prenotazione, il preavviso richiesto o i termini che i membri accettano richiedendo un evento. Lascialo vuoto per mantenere la frase predefinita.

Clicca su **Salva** per applicare. Le richieste stesse vengono esaminate in [Approvazioni del calendario](../calendars/approvals.md).

### Riquadri della schermata Home {#home-screen-tiles}

Le schede che hanno una foto (vedi **Immagine** in [Aggiungere una nuova scheda](#adding-a-new-tab)) compaiono nella [schermata Home](/docs/b1-church/getting-started/navigating#home) dell'app come riquadri fotografici, in una sezione intitolata con il nome della tua chiesa. Questo include anche una scheda Versetto del giorno, se le assegni una foto. Le schede con foto compaiono comunque anche nella barra delle schede.

Sui telefoni, i layout a griglia e le schede con foto dentro una cartella mostrano l'intera foto 16:9, esattamente come l'anteprima in B1 Admin. I layout a scorrimento usano riquadri leggermente più stretti, quindi una piccola parte viene tagliata a sinistra e a destra. Le schede mostrate in un elenco hanno una piccola miniatura quadrata tratta dal centro della foto.

L'impostazione **Riquadri della schermata Home** nella stessa pagina Portale membri (`/mobile/b1-mobile`) controlla come sono disposti questi riquadri. Scegli un **Layout**:

- **Griglia** -- Due riquadri per riga (predefinito). Quando il numero di riquadri è dispari, il primo riquadro occupa tutta la larghezza.
- **Riga scorrevole** -- Una riga di riquadri che i membri scorrono lateralmente.
- **Scorrimento (automatico)** -- La stessa riga scorrevole, ma si muove anche da sola, avanzando di un riquadro circa ogni quattro secondi e ripartendo dal primo riquadro dopo l'ultimo. Si ferma quando un membro tocca, passa sopra o entra con il tab nella riga, e riprende dopo pochi secondi. Sui dispositivi con la riduzione del movimento attiva, la riga resta ferma e funziona come **Riga scorrevole**.
- **Elenco** -- Un elenco con una piccola miniatura della foto accanto al nome di ciascuna scheda.
- **Griglia ed elenco** -- Le prime tre schede con foto in una griglia, con il primo riquadro che occupa tutta la larghezza, e le successive tre elencate sotto con una piccola miniatura accanto a ciascun nome. Quando sono più di tre, l'intestazione della sezione mostra un link **Tutte** che apre la pagina **Altro** dell'app, che elenca tutte le schede.
- **Scorrimento (automatico) ed elenco** -- Ogni scheda con foto nella riga che avanza da sola descritta sopra, con le prime tre elencate anche sotto, e lo stesso link **Tutte** quando sono più di tre.

In entrambi i layout a scorrimento, quando ci sono più riquadri di quanti ne entrino nello schermo, sotto i riquadri appare una fila di puntini, uno per riquadro, con il puntino del riquadro attuale pieno. I membri possono toccare un puntino per passare a quel riquadro.

Clicca su **Salva** per applicare.

### Sezioni della schermata Home {#home-screen-sections}

I membri connessi vedono sempre la propria cronologia di presenze e i moduli inviati nella [pagina Me](/docs/b1-church/getting-started/me-page). Gli interruttori **Sezioni della schermata Home** nella stessa pagina Portale membri (`/mobile/b1-mobile`) possono mostrarle anche nella schermata Home:

- **Mostra le mie presenze nella Home** -- Aggiunge una sezione **Le mie presenze** con quante volte il membro è stato presente negli ultimi 90 giorni, le sue due visite più recenti e un link **Cronologia** alla sua lista completa di presenze.
- **Mostra i miei moduli nella Home** -- Aggiunge una sezione **I miei moduli** con le due compilazioni di modulo più recenti del membro e un link **Tutti i moduli**.

Entrambe sono disattivate per impostazione predefinita. Una sezione compare solo per i membri che hanno effettuato l'accesso e hanno almeno un elemento da mostrare.

- **Mostra le notizie nella Home** -- Aggiunge una sezione **Notizie** subito sotto il saluto, che mostra i cinque ultimi [articoli del blog](../website/blog.md) pubblicati come schede con foto in una riga che scorre da sola. Toccando una scheda si apre l'articolo completo nell'app, e un link **Tutte le notizie** elenca gli articoli recenti (vedi [Notizie](/docs/b1-church/content/news) per la vista del membro). Una volta attivata, **Solo queste categorie** ti permette di selezionare una o più categorie del blog (ad esempio *Annunci* ed *Eventi*) così che compaiano solo gli articoli di quelle categorie; scegli **Tutti gli articoli** per togliere le selezioni e mostrarli tutti. Le notizie vengono mostrate a chiunque apra l'app, connesso o no, perché gli articoli del blog sono pubblici sul tuo sito web. È disattivata per impostazione predefinita e compare solo quando hai almeno un articolo pubblicato.

### Versetto del giorno {#verse-of-the-day}

Attiva **Mostra il Versetto del giorno su un'immagine nella Home** per mettere un'immagine dietro il versetto nella [schermata Home](/docs/b1-church/getting-started/navigating#home) dell'app, con il versetto in bianco sopra. L'immagine cambia ogni giorno in base al versetto. È disattivata per impostazione predefinita, che mostra il versetto come testo semplice, e riguarda solo le app che hanno una scheda Versetto del giorno. Se l'immagine non si carica, i membri vedono il testo semplice.

Attiva **Aggiungi il nome della chiesa alle immagini condivise del Versetto del giorno** per mostrare il nome della tua chiesa lungo il bordo inferiore dell'immagine del [Versetto del giorno](/docs/b1-church/content/verse-of-the-day) ogni volta che qualcuno la condivide o la scarica dall'app o dal tuo sito web. È disattivato per impostazione predefinita.

Clicca su **Salva** per applicare.

## Notifiche push {#push-notifications}

**Mobile > Notifiche push** (`/mobile/notifications`) invia o programma una notifica push alle persone che hanno installato l'app B1 con le notifiche attive. Ti serve **Modifica contenuti** per inviare a tutti, o **Modifica membri gruppo** per inviare a un gruppo.

1. Clicca su **Invia notifica**.
2. Scegli il **Pubblico**: **Tutti con l'app**, oppure uno dei tuoi gruppi. B1 mostra quante persone raggiungerà la notifica e quante hanno le notifiche disattivate; tu sei escluso dalla notifica che invii.
3. Inserisci un **Titolo** (fino a 80 caratteri) e un **Messaggio** (fino a 240 caratteri), e facoltativamente un **URL del link o del volantino da aprire** (un indirizzo `https` oppure un percorso interno all'app come `/groups`) e un **URL dell'immagine** (un indirizzo `https`), gli stessi campi di una [notifica di gruppo](../groups/group-members.md#sending-push-notifications-to-group-members). Un'anteprima sotto i campi mostra come si leggerà la notifica.
4. Sotto **Quando**, lascia **Invia ora**, oppure scegli **Programma per dopo** e seleziona un orario futuro in **Invia alle**.
5. Clicca su **Invia notifica** (o **Programma notifica**).

La pagina elenca le notifiche **Programmate** (con **Modifica**, **Invia ora** e **Annulla** su ciascuna; quando ne modifichi una puoi cambiarne testo, link e orario ma non il **Pubblico**, e il pulsante mostra **Salva modifiche**) e quelle **Recenti** con il loro stato, ad esempio *Inviata: 12 su 15*, *Annullata* oppure *Mancata (l'orario di invio è passato)*. Clicca su **Rimuovi** per togliere dall'elenco una notifica conclusa, oppure su **Cancella tutto** per rimuovere tutte quelle inviate, non riuscite e annullate. Gli orari sono mostrati nel [fuso orario](./church-settings.md#time-zone) della chiesa, o in quello del tuo computer se la chiesa non ne ha impostato uno. I destinatari di una notifica programmata vengono ricalcolati di nuovo al momento dell'invio.

Una notifica inviata più di 30 minuti dopo l'orario previsto, quando B1 tenta di inviarla, viene contrassegnata come *Mancata* e non inviata; una che fallisce tre volte mostra *Non riuscita* con l'errore. Rimuovere una notifica dall'elenco non la ritira da chi l'ha già ricevuta. Quando una notifica push non ha un link, toccandola si apre l'elenco delle notifiche dell'app per una notifica a tutta la chiesa, oppure la pagina del gruppo per una notifica di gruppo. I membri che hanno disattivato **Annunci della chiesa** nelle loro [preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) non ricevono queste notifiche, che siano destinate a tutti o a un gruppo.

## Dove compaiono queste schede {#where-these-tabs-appear}

Le schede che configuri qui vengono mostrate nella **PWA B1.church** che i membri installano da qualsiasi pagina di `https://yourchurchname.b1.church`. Le modifiche fatte in questa pagina si vedono la volta successiva che un membro apre l'app.

Su un telefono, la barra delle schede in basso mostra **Home**, fino a tre delle tue schede e **Altro**; su un computer, l'intestazione mostra fino a cinque schede, quante ne entrano nella finestra. Una scheda con un'**Etichetta di navigazione breve** la usa in entrambi i punti. Le schermate integrate (come Predicazioni, Donazioni o Gruppi) ricevono prima i loro spazi, e le schede **Pagina interna** riempiono gli spazi rimasti liberi. Le schede **URL esterno** e **Versetto del giorno** non ricevono mai uno spazio. Ogni scheda, incluse quelle che non entrano, è elencata nella pagina **Altro** dell'app.

Le schede inserite in una scheda **Cartella** fanno eccezione: compaiono solo nella schermata della cartella, che i membri aprono toccando la cartella. Questa schermata mostra ogni scheda che ha un'immagine come banner fotografico a tutta larghezza, con le schede senza immagine elencate sotto. Una cartella che non contiene schede visibili a un membro è nascosta a quel membro. Vedi [Schede cartella](../../b1-church/getting-started/navigating.md#folder-tabs). Vedi [Navigare in B1App](../../b1-church/getting-started/navigating.md) per ciò che vedono i membri.

## Passaggi successivi

- [Impostazioni chiesa](./church-settings.md) -- Configura le informazioni e il brand della tua chiesa
- [Ruoli e permessi](./roles-permissions.md) -- Gestisci l'accesso per il tuo team
- [Check-In](../attendance/check-in.md) -- La pagina **B1 CheckIn**: registrazione degli ospiti tramite QR, l'annuncio di check-in e il tema del chiosco
- [Etichette di check-in](../attendance/labels.md) -- Progetta i cartellini e i tagliandi di ritiro che stampa il chiosco
- [Richiedere eventi e sale](../../b1-church/events/requesting-events.md) -- Cosa vedono i membri nella pagina Richiedi un evento

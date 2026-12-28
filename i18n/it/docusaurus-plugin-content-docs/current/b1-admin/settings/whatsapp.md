---
title: "Messaggi di testo WhatsApp"
description: "Invia i messaggi di testo di B1 tramite WhatsApp: collega il numero della tua chiesa, fai approvare i modelli di messaggio da Meta e scopri in cosa l'invio differisce dagli SMS."
---

# Messaggi di testo WhatsApp

<div class="article-intro">

Se i tuoi membri usano WhatsApp invece degli SMS, puoi scegliere WhatsApp come fornitore di messaggi di testo della tua chiesa. I messaggi di testo singoli e di gruppo, i promemoria, le richieste di servizio, i messaggi dei flussi di lavoro e quelli di check-in partono quindi dal numero WhatsApp della tua chiesa. La configurazione avviene in parte in B1 Admin e in parte sul sito di Meta, la società che possiede WhatsApp.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Un numero di telefono per la chiesa che possa ricevere un SMS o una chiamata vocale e che **non sia in uso su WhatsApp**. Un numero già presente su WhatsApp va prima eliminato lì, e non può essere usato nell'app WhatsApp o WhatsApp Business mentre è collegato a B1.
- Un account Facebook per la persona che esegue la configurazione
- Una carta di pagamento per i costi dei messaggi di Meta
- L'indirizzo web dell'informativa sulla privacy della tua chiesa, che Meta chiede quando pubblichi la tua app
- Un utente di B1 Admin che possa modificare le impostazioni della chiesa e inviare messaggi
- Il consenso delle persone a cui invierai messaggi (vedi [Ottenere il consenso](#getting-permission))

</div>

## Come WhatsApp differisce dagli SMS {#how-whatsapp-differs-from-sms}

- **Meta approva prima il testo.** B1 invia ogni messaggio WhatsApp con un **modello**, cioè un testo che Meta ha esaminato. Un modello può avere spazi vuoti da compilare ogni volta. B1 ti offre due modelli generali da inviare, così puoi iniziare senza scriverne uno tuo.
- **Meta addebita direttamente alla tua chiesa.** Il prezzo dipende dal tipo di messaggio e dal paese del destinatario. I messaggi di marketing, che includono gli annunci generali, di solito costano più dei messaggi di utilità come i promemoria. Vedi [i prezzi di Meta](https://business.whatsapp.com/products/platform-pricing).
- **I nuovi account hanno un limite giornaliero.** Puoi avviare messaggi con fino a 250 persone diverse in 24 ore. Verificare la tua organizzazione con Meta è un modo per portare il limite a 2.000.
- **La consegna non è garantita.** Meta può limitare il numero di messaggi di marketing che una persona riceve, e non li consegna ai numeri degli Stati Uniti.
- **I messaggi sono più brevi.** Un messaggio che scrivi tu può avere fino a 900 caratteri, e i suoi a capo vengono rimossi.

## Configura il tuo account Meta {#set-up-your-meta-account}

Tieni aperta una nota privata mentre lavori. Raccoglierai tre valori per B1: un **access token**, un **WhatsApp Business Account ID** e un **phone number ID**.

:::info
Meta cambia spesso le sue schermate, quindi un pulsante può avere un nome leggermente diverso da quello mostrato qui. La [guida introduttiva](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) di Meta contiene i passaggi più aggiornati.
:::

### 1. Crea un'app Meta {#create-a-meta-app}

1. Vai alla [Meta App Dashboard](https://developers.facebook.com/apps/), accedi e fai clic su **Create App**.
2. Inserisci un nome, ad esempio quello della tua chiesa, e un'email di contatto.
3. Scegli **Connect with customers through WhatsApp** e fai clic su **Next**.
4. Scegli il portfolio aziendale della tua chiesa, oppure creane uno se non ne hai ancora uno.
5. Completa le schermate rimanenti e fai clic su **Create app**.
6. Fai clic su **Start using the API**. In **API Setup**, seleziona il tuo account oppure fai clic su **Create a WhatsApp Business account**.
7. Copia l'ID dell'account. È il tuo **WhatsApp Business Account ID**. In alcune schermate Meta lo chiama **Messaging account ID**.

### 2. Aggiungi il tuo numero di telefono {#add-your-phone-number}

1. In **API Setup**, aggiungi il numero di telefono della chiesa. Meta ti fornisce anche un numero di prova, ma non usarlo in B1.
2. Inserisci il nome della chiesa come nome visualizzato. È il nome che le persone vedono in WhatsApp.
3. Inserisci il codice che Meta invia al numero via SMS o chiamata vocale.
4. Seleziona il tuo numero nell'elenco **From** e copia il suo **Phone number ID**. È un ID lungo, non il numero di telefono stesso.
5. In [WhatsApp Manager](https://business.facebook.com/wa/manage/home/), aggiungi un metodo di pagamento all'account.

### 3. Crea un access token permanente {#create-a-permanent-access-token}

Il token che **API Setup** offre serve per i test e presto smette di funzionare. Creane invece uno permanente:

1. Apri [Meta Business Settings](https://business.facebook.com/settings/) e fai clic su **System users**.
2. Fai clic su **Add**, inserisci un nome come *B1* e scegli il ruolo **Admin**.
3. Seleziona il nuovo utente di sistema e fai clic su **Assign assets**.
4. Seleziona la tua app e attiva **Manage app**. Poi seleziona il tuo account WhatsApp e attiva il controllo completo. Se Meta elenca separatamente un account WhatsApp e un account Messaging, fallo per entrambi.
5. Fai clic su **Assign assets**. La modifica può impiegare qualche minuto per comparire.
6. Fai clic su **Generate token**, seleziona la tua app e scegli l'opzione per un token che non scade mai.
7. Seleziona i permessi **whatsapp_business_messaging** e **whatsapp_business_management**.
8. Fai clic su **Generate token** e copia il token.

:::warning
Chiunque abbia questo token può inviare messaggi che la tua chiesa paga. Non inviarlo per email né condividerlo in una chat.
:::

## Collega WhatsApp in B1 Admin {#connect-whatsapp-in-b1-admin}

1. Nella pagina **Impostazioni**, fai clic su **Messaggi di testo** nell'elenco a sinistra, poi fai clic su **Modifica** nella sezione **Messaggi di testo**.
2. Imposta **Fornitore** su **WhatsApp**.
3. Inserisci il tuo **Access Token**, il **WhatsApp Business Account ID** e il **Phone Number ID**.
4. Fai clic su **Salva**.

Il salvataggio sostituisce il fornitore di messaggi di testo precedente. Se torni a quel fornitore in seguito, devi inserire di nuovo le sue chiavi.

### Registra il tuo numero {#register-the-number}

Meta non invia messaggi dal tuo numero finché non è registrato. Aggiungi e verifica prima il numero con Meta, come descritto in [Aggiungi il tuo numero di telefono](#add-your-phone-number).

1. Dopo aver salvato i dati di WhatsApp, apri di nuovo la sezione **Messaggi di testo** con **Modifica**. Trova **Numero WhatsApp**, che mostra il tuo numero, il suo nome visualizzato e se è **Connesso** o **Non connesso**.
2. Se è **Non connesso**, inserisci un **PIN a 6 cifre**. Se il numero ha già un PIN di verifica in due passaggi, inserisci quello. Altrimenti scegline uno nuovo, che diventa il PIN del numero.
3. Fai clic su **Register number**. Quando funziona, vedi *The number is registered with Meta.*

B1 non salva il PIN, quindi conservalo insieme alle altre password della chiesa.

Se Meta approva in seguito un nuovo nome visualizzato per il numero, fai clic su **Register again** perché il nuovo nome abbia effetto. Non ti serve in nessun altro momento.

:::warning
Meta blocca un numero per 72 ore dopo 10 tentativi di registrazione. Se ottieni un errore, leggilo prima di riprovare.
:::

### Collega le risposte e i risultati di consegna {#connect-replies}

Questo permette a B1 di registrare le risposte STOP e di segnare i messaggi che non è stato possibile consegnare. La tua chiesa ne ha bisogno prima di inviare messaggi ai membri.

1. In B1 Admin, torna alla sezione **Messaggi di testo**. Se è chiusa, fai clic su **Modifica**. Copia i due campi di sola lettura: **Inbound (STOP) webhook URL** e **Webhook verify token**.
2. Nella [Meta App Dashboard](https://developers.facebook.com/apps/), apri la tua app. Vai su **Use cases**, fai clic su **Customize** accanto al caso d'uso WhatsApp e apri **Configuration**.
3. Incolla l'URL in entrata in **Callback URL** e il verify token in **Verify token**, poi fai clic su **Verify and save**.
4. Nell'elenco dei campi del webhook, iscriviti a **messages**.
5. Fai clic su **Publish** nel menu dell'app e completa ciò che Meta chiede, come un'icona dell'app e l'indirizzo della tua informativa sulla privacy. Finché l'app non è pubblicata, Meta può inviare a B1 solo eventi di prova, e le vere risposte STOP andrebbero perse.

Ti serve anche inviare almeno un modello generale da B1 Admin, come descritto di seguito. Questo passaggio dice a Meta di inviare le risposte del tuo account alla tua app.

## Fai approvare i tuoi modelli {#get-your-templates-approved}

Una volta salvato WhatsApp, nella sezione **Messaggi di testo** compare un'area **Message templates**. Contiene due modelli generali:

| Modello | Usato per | Categoria Meta |
|---|---|---|
| **Reminder** | Promemoria di eventi, servizi e attività, richieste ai volontari e messaggi di check-in | Utility |
| **General announcement** | Qualsiasi cosa scriva il tuo staff, inclusi i messaggi di gruppo e dei flussi di lavoro | Marketing |

1. Scegli una **Lingua**: English, Français, Português o Kiswahili.
2. Sotto ogni modello, fai clic su **Submit to Meta**. Il nome della tua chiesa viene aggiunto al testo per te.
3. Riapri la sezione più tardi per controllare lo stato: **In review**, **Approved** o **Rejected**. La revisione può richiedere fino a 24 ore.

Ad esempio, il promemoria in inglese dice:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Invia ogni modello generale in una sola lingua, quella che la maggior parte dei tuoi membri legge. B1 non sceglie una lingua per ogni persona. La parola da rispondere è STOP in ogni lingua.

Se è approvato solo **General announcement**, i promemoria partono con esso. Il contrario non vale: finché **General announcement** non è approvato, lo staff può inviare solo i modelli che la chiesa ha scritto.

:::info
Meta decide la categoria finale e può rifiutare un modello o cambiarne la categoria in seguito. Se ne rifiuta uno, il motivo compare sotto il modello.
:::

### Scrivere i propri modelli {#writing-your-own-templates}

Per i messaggi che invii spesso, come un benvenuto ai visitatori, scrivi un modello in [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Un testo specifico è più chiaro per Meta di un annuncio generale, e mantiene i suoi a capo.

- Segna ogni spazio vuoto con doppie parentesi graffe, come `{{first_name}}` o `{{1}}`, e usa ogni spazio una sola volta.
- Metti del testo prima del primo spazio vuoto e dopo l'ultimo. Meta non accetta un modello che inizia o finisce con uno spazio vuoto.
- Tieni gli spazi vuoti nel corpo del messaggio. B1 non può usare modelli con un'immagine, un video o un documento in alto, né con spazi vuoti nell'intestazione o nei pulsanti.

I modelli approvati compaiono sotto **Your own templates** nella sezione **Messaggi di testo** e nella finestra di invio dei messaggi.

## Invia un messaggio di prova {#send-a-test-message}

Provalo con il tuo numero prima di inviare messaggi ai membri:

1. Apri il tuo record in B1 Admin e controlla che il tuo numero di cellulare sia corretto.
2. Fai clic su **Invia messaggio di testo**, scrivi un messaggio breve e fai clic su **Invia**.
3. Quando il messaggio arriva in WhatsApp, rispondi **STOP**. Dopo un momento, B1 dovrebbe mostrare che hai annullato l'iscrizione ai messaggi di testo.
4. Rispondi **START** per ricevere di nuovo i messaggi.

Se il messaggio arriva ma STOP non ha effetto, ripassa [Collega le risposte e i risultati di consegna](#connect-replies).

## Invio dei messaggi {#sending-messages}

Il pulsante **Messaggio** funziona negli stessi punti che con [altri fornitori di messaggi di testo](./church-settings.md#texting). Nella finestra di invio:

- **Per usare uno dei tuoi modelli**, sceglilo sotto **WhatsApp template** e compila ogni **Blank**. Il messaggio finale viene mostrato sotto gli spazi vuoti. Fai clic su un'etichetta come **First Name** per inserire un campo di unione in uno spazio vuoto.
- **Per scrivere un messaggio tu stesso**, lascia selezionato **Write your own message**. Viene inviato all'interno del modello **General announcement**, su una riga, con fino a 900 caratteri.

[I messaggi dei flussi di lavoro](../serving/workflows.md#sending-a-text) non hanno un elenco di modelli. Se il testo finito corrisponde parola per parola a uno dei tuoi modelli approvati, a parte gli spazi vuoti, B1 usa quel modello. Altrimenti usa **General announcement**. I promemoria e i messaggi di check-in funzionano allo stesso modo ma usano **Reminder**.

Le risposte diverse da STOP e START non compaiono in B1.

:::warning
Non fare affidamento solo su WhatsApp per raggiungere i genitori in caso di emergenza. Un messaggio può essere ritardato o non essere consegnato affatto, quindi abbi sempre un secondo modo per raggiungerli.
:::

### Numeri di telefono {#phone-numbers}

È meglio salvare i numeri con il prefisso internazionale, come +234 803 123 4567. Se un numero non ha il prefisso, B1 usa il paese del numero WhatsApp della tua chiesa. Per una chiesa con un numero nigeriano, 0803 123 4567 diventa +234 803 123 4567.

## Ottenere il consenso {#getting-permission}

Meta richiede che le persone acconsentano prima che tu le contatti. La persona deve darti il proprio numero di cellulare e confermare che vuole ricevere messaggi dalla tua chiesa, e il nome della tua chiesa deve essere chiaro quando acconsente. Un modulo cartaceo o un modulo sul tuo sito web va bene. Tieni una registrazione di chi ha acconsentito, e rispetta le leggi sulla privacy del tuo paese.

I membri attivano i promemoria da soli con **WhatsApp messages** nelle loro [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md).

Chiunque può rispondere **STOP** per annullare l'iscrizione. L'eccezione è una persona che nasconde il proprio numero di telefono dietro un nome utente WhatsApp. B1 non può sapere chi ha inviato quello STOP, quindi se qualcuno ti dice che riceve ancora messaggi, rimuovi il numero di cellulare dal suo record in B1 Admin.

## Risoluzione dei problemi {#troubleshooting}

- **"Your templates could not be loaded"** -- L'access token o il WhatsApp Business Account ID è sbagliato, oppure al token manca il permesso **whatsapp_business_management**. Verifica di non aver inserito il Phone Number ID nella casella sbagliata.
- **Meta non riesce a verificare l'URL di callback** -- Copia di nuovo l'**Inbound (STOP) webhook URL** e il **Webhook verify token** da B1 Admin. Devono corrispondere esattamente.
- **"The template was submitted, but Meta did not connect replies"** -- Il tuo modello va bene, ma le risposte STOP non raggiungono B1. Controlla che l'utente di sistema abbia il controllo completo sia dell'app sia dell'account WhatsApp. Poi invia di nuovo un modello generale, se necessario in un'altra lingua.
- **"Meta has not approved any of your WhatsApp templates yet"** -- Invia i modelli generali, oppure attendi che Meta finisca la revisione.
- **"No approved WhatsApp template fits this message"** -- **General announcement** non è ancora approvato, e il messaggio non corrisponde a nessuno dei tuoi modelli.
- **"Your number could not be loaded"** -- Controlla l'access token e il **Phone Number ID**.
- **La registrazione fallisce con l'errore 133005** -- Il PIN è sbagliato. Se lo hai dimenticato, apri le impostazioni del numero in WhatsApp Manager e cambialo in **Two-step verification**.
- **La registrazione fallisce con l'errore 133016** -- Ci sono stati troppi tentativi. Attendi 72 ore, poi riprova.
- **Ogni messaggio fallisce** -- Controlla che il numero risulti [**Connesso**](#register-the-number), che l'account abbia un metodo di pagamento e che il **Phone Number ID** in B1 sia quello del tuo numero e non del numero di prova di Meta.
- **Alcuni messaggi falliscono** -- La persona potrebbe non usare WhatsApp su quel numero, potresti aver raggiunto il limite giornaliero, o Meta potrebbe aver trattenuto un messaggio di marketing.

## Articoli correlati {#related-articles}

- [Impostazioni della chiesa: Messaggi di testo](./church-settings.md#texting) -- Altri fornitori di messaggi di testo
- [Inviare messaggi ai membri del gruppo](../groups/group-members.md#texting-group-members) -- Scrivi a un intero gruppo
- [Promemoria eventi](../calendars/event-reminders.md) -- Ricorda alle persone gli eventi in programma
- [Preferenze di notifica](../../b1-church/getting-started/notification-preferences.md) -- Cosa possono controllare i membri

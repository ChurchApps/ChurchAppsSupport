---
title: "Sicurezza dei dati"
description: "Scopri come ChurchApps protegge i dati della chiesa in B1 Admin, cosa viene conservato, quali servizi esterni li ricevono, per quanto tempo vengono conservate le copie e quali strumenti GDPR esistono per i dati."
---

# Sicurezza dei dati

<div class="article-intro">

Non esiste un sistema perfettamente sicuro, ma ChurchApps prende la sicurezza dei dati molto sul serio. Questa pagina spiega le misure adottate per proteggere tutti i dati inseriti in B1.church Admin e negli altri prodotti ChurchApps.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Leggi questa pagina per capire come vengono protetti i dati della tua chiesa
- Configura [Ruoli e autorizzazioni](./roles-permissions.md) per controllare chi può accedere alle informazioni sensibili
- Familiarizza con l'[informativa sulla privacy](https://churchapps.org/privacy)

</div>

## Limitare i dati sensibili conservati {#limiting-sensitive-data-stored}

Non conserviamo mai il numero completo della carta o del conto bancario usati per le offerte. Con Stripe, i dati della carta passano direttamente dal browser o dal telefono di chi dona a Stripe e non arrivano mai ai nostri server. Per un metodo di pagamento salvato possiamo conservare una breve descrizione, come il tipo di carta e le ultime quattro cifre.

Non conserviamo mai neppure le password. Ogni password passa attraverso un hash unidirezionale, quindi nessuno può leggerla dal database, nemmeno noi.

## Cosa viene conservato {#what-is-stored}

Ciò che B1 contiene dipende da ciò che la tua chiesa inserisce. Gran parte è privata e alcuni dati sono sensibili:

- **Persone:** nomi, recapiti, date di nascita, genere, stato civile, foto, nuclei familiari e qualsiasi campo personalizzato, nota e documento aggiunto dalla chiesa
- **Bambini:** gli stessi dati delle altre persone, più le registrazioni di check-in e chi può ritirarli
- **Dati sanitari:** note sul cartellino del nome, che spesso riportano le allergie di un bambino, e qualsiasi informazione sulla salute che la chiesa inserisce in un modulo, una nota o un campo personalizzato
- **Offerte:** chi ha donato, quando, quanto e a quale fondo
- **Presenze, gruppi e servizio**
- **Messaggi:** email, SMS, conversazioni di gruppo e messaggi privati inviati tramite B1
- **Accessi:** email di accesso, orari di accesso e indirizzi internet

Essere iscritti negli archivi di una chiesa può anche rivelare la religione di una persona, che la legge del Regno Unito e dell'UE considera un dato sensibile.

:::warning
Se qualcuno entrasse negli archivi di una chiesa, qualsiasi informazione sopra potrebbe essere esposta. Non lo sarebbero i numeri completi di carte e conti bancari né le password leggibili, perché non li conserviamo. Inserisci solo ciò di cui la tua chiesa ha bisogno e usa [Ruoli e permessi](./roles-permissions.md) per limitare chi può vederlo.
:::

## Applicare le buone pratiche standard {#using-standard-best-practices}

I dati sono cifrati durante il transito verso e dai nostri server con HTTPS, e cifrati dove sono conservati su Amazon Web Services (AWS). Ai database non si può accedere direttamente da internet.

Puoi attivare la [verifica in due passaggi](../profile/managing-profile.md#two-factor-sign-in) per il tuo account, e gli amministratori di dominio possono controllare le modifiche nel [Registro di audit](../reports/audit-log.md).

## Backup {#backups}

Il file di ogni chiesa viene copiato su uno spazio di archiviazione AWS separato, di solito entro 15 minuti da una modifica. Conserviamo anche copie più vecchie, di solito fino a due settimane, nel caso un problema non venga notato subito. Le copie fatte prima della manutenzione dei server vengono conservate fino a 30 giorni. I backup sono cifrati e non sono pubblici.

Quando elimini o rendi anonima una persona, la modifica in B1 è immediata, ma le copie più vecchie conservano ancora quella persona finché non vengono sostituite o rimosse, il che può richiedere fino a 30 giorni.

## Separazione dei dati {#data-segregation}

I dati di ogni chiesa sono conservati in un proprio file di database. Persone, gruppi, donazioni, presenze, messaggi, attività e contenuti del sito web sono conservati in un file che appartiene esclusivamente alla tua chiesa, e il file non accetta record provenienti da un'altra chiesa. All'interno del file di una chiesa, ogni parte di B1 (Anagrafica, Donazioni, Presenze, Messaggistica, Operatività e Contenuti) mantiene il proprio insieme di tabelle.

Un database condiviso separato contiene ciò che serve prima di scegliere una chiesa, come gli account di accesso con password con hash, l'elenco delle chiese e le chiese a cui appartiene ciascun account.

:::info
Poiché ogni chiesa ha un proprio file, i suoi record sono tenuti separati da quelli di ogni altra chiesa. I tuoi ruoli e permessi controllano chi, all'interno della tua chiesa, può vedere ciascun tipo di dato.
:::

## Accesso limitato {#limited-access}

Solo gli amministratori dei server che ne hanno bisogno possono accedere ai server di produzione. Attualmente sono due persone, che sono anche membri del consiglio. Sviluppatori, volontari e altri membri del consiglio non ricevono accesso. Anche i processi automatici raggiungono i server per rilasciare gli aggiornamenti e occuparsi dei database.

## Informativa sulla privacy {#privacy-policy}

I tuoi dati sono tuoi, e non li vendiamo mai. Ne condividiamo alcuni con i servizi che ci aiutano a far funzionare B1, elencati in [Sub-responsabili](#sub-processors). Puoi leggere l'informativa completa sulla privacy [qui](https://churchapps.org/privacy).

## Conformità al GDPR {#gdpr-compliance}

ChurchApps supporta la conformità al GDPR per le chiese con membri nel Regno Unito o nell'Unione Europea. Ecco come affrontiamo i requisiti principali:

### Diritti dell'interessato {#data-subject-rights}

ChurchApps fornisce strumenti per aiutare le chiese a rispondere alle richieste degli interessati:

- **Diritto di accesso (Articolo 15)** — I membri possono chiedere una copia dei propri dati personali contattando la chiesa. I **Domain Admins** possono esportare i dati di qualsiasi persona con **Esporta dati** nella scheda della persona, oppure dalla sezione **Gestione dati** del modulo di modifica della persona, in B1.church Admin.
- **Diritto alla cancellazione (Articolo 17)** — I membri possono chiedere da soli l'eliminazione del proprio account dalla pagina del Profilo (vedi [Gestire le richieste di eliminazione dell'account](../profile/account-deletion.md)), oppure contattando direttamente la chiesa. I **Domain Admins** possono anche anonimizzare i dati di una persona in tutti i moduli dalla sezione **Gestione dati** nella pagina di dettaglio della persona. L'anonimizzazione sostituisce le informazioni personali con valori generici, conservando però i dati aggregati (totali delle donazioni, conteggi delle presenze) necessari per la rendicontazione finanziaria della chiesa.
- **Diritto di limitazione (Articolo 18)** — I membri possono chiedere la limitazione del trattamento contattando la chiesa, anche revocando il consenso alle comunicazioni.
- **Diritto alla portabilità dei dati (Articolo 20)** — I **Domain Admins** possono esportare i dati personali in un formato JSON strutturato e leggibile da una macchina, per conto dei membri che lo richiedono.

### Usare gli strumenti di gestione dei dati {#using-the-data-management-tools}

Solo i **Domain Admins** possono usare questi strumenti. Per accedere agli strumenti GDPR per una singola persona:

1. Vai su **Persone** in B1 Admin e apri la scheda della persona.
2. Fai clic su **Modifica** per entrare in modalità di modifica.
3. Scorri fino alla sezione **Gestione dati** (chiusa per impostazione predefinita) e fai clic per espanderla.
4. Usa **Esporta dati** per scaricare un file JSON con i dati conservati per quella persona. I messaggi privati non sono inclusi. (Lo stesso collegamento **Esporta dati** è anche tra le azioni sotto il nome della persona, senza bisogno di aprire il modulo di modifica.)
5. Usa **Anonimizza** per sostituire le informazioni personali con valori generici. Ti verrà chiesto di digitare `ANONYMIZE` per confermare — questa azione non può essere annullata.

:::warning
L'anonimizzazione è permanente. I totali delle donazioni e i conteggi delle presenze vengono conservati a fini di rendicontazione finanziaria, ma tutti gli identificativi personali (nome, email, indirizzo e così via) vengono rimossi e non possono essere recuperati.
:::

### Trattamento dei dati {#data-processing}

ChurchApps agisce come **responsabile del trattamento** per conto della tua chiesa (il **titolare del trattamento**). Per i nostri registri delle chiese e dei responsabili che si registrano, ChurchApps è il titolare del trattamento. Il nostro [Accordo sul trattamento dei dati](https://churchapps.org/terms) descrive le responsabilità di ciascuna parte, incluso l'utilizzo di sub-responsabili, le procedure di notifica delle violazioni e il trattamento dei dati alla cessazione del servizio.

### Trasferimenti internazionali di dati {#international-data-transfers}

I dati di ChurchApps sono ospitati su Amazon Web Services (AWS) negli Stati Uniti. I trasferimenti verso AWS dal Regno Unito/UE sono coperti dalle sue Clausole contrattuali standard (SCC) previste dal [Data Processing Addendum di AWS](https://aws.amazon.com/compliance/data-processing-addendum/). Il DPA di AWS è automaticamente incorporato nei Termini di servizio AWS per tutti i clienti. Gli altri servizi elencati di seguito hanno i propri termini.

Per i dettagli su come sono stati valutati i rischi del trasferimento, vedi la [Valutazione del rischio di trasferimento](./transfer-risk-assessment.md).

### Sub-responsabili {#sub-processors}

Questi servizi ricevono alcuni dati affinché B1 possa funzionare sui server di churchapps.org:

| Servizio | A cosa serve | Cosa può ricevere |
|---|---|---|
| **Amazon Web Services (AWS)** | Gestisce i nostri server, conserva i dati, invia email | Tutti i dati in B1 |
| **Vercel** | Gestisce i siti di b1.church e l'app per i membri | Pagine visitate, indirizzo internet e dettagli del browser. Quando qualcuno ha effettuato l'accesso, il suo browser invia anche nome, email e token di accesso |
| **Sentry** | Ci segnala quando qualcosa non funziona | Dettagli degli errori, che possono includere ciò che stava venendo salvato in quel momento, indirizzi delle pagine, indirizzo internet e dispositivo. Registra anche i passaggi a schermo di alcune visite, con il testo nascosto e le immagini oscurate |
| **Google Analytics** | Conta come viene usato B1 | Pagine visitate, dispositivo, posizione approssimativa e il sito di quale chiesa |
| **HubSpot** e **Mautic** | Il nostro contatto con le chiese che si registrano | Il nome e l'indirizzo della chiesa, e il nome e l'email della persona che l'ha registrata. Mautic riceve anche l'indirizzo email usato per l'accesso, per contare gli accessi dei responsabili delle chiese |
| **OpenRouter**, **Vercel**, **OpenAI** e le aziende di IA a cui si collegano | Chat di aiuto, ricerca di persone con IA e strumenti IA per siti web e predicazioni | Quello che scrivi nello strumento, che può includere un nome, il testo e le immagini di un sito web e le didascalie delle prediche. La ricerca di persone con IA non invia l'elenco dei membri |
| **Expo**, **Apple**, **Google** e i produttori di browser | Consegnano le notifiche a telefoni e browser | Il testo della notifica e l'indirizzo del dispositivo per le notifiche |
| **Google** | Verifica che non si tratti di un robot quando qualcuno fa un'offerta, si registra o invia un modulo senza accedere, e fornisce le mappe sui siti delle chiese | Indirizzo internet, dettagli del browser e l'indirizzo visualizzato |
| **OpenStreetMap** | Trova una chiesa sulla mappa | L'indirizzo della chiesa |

Questi servizi ricevono dati solo se la tua chiesa o la persona che accede sceglie di usarli:

| Servizio | Cosa può ricevere |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** o **ePayMints** | Nome, recapiti, offerta e dettagli del pagamento di chi dona |
| Accesso con **Google** o **Microsoft** | Che la persona sta accedendo a B1. Ci inviano nome, email e foto della persona |
| **Servizi di SMS e WhatsApp**, come Twilio o Clearstream | Numeri di telefono e testo dei messaggi |
| **Google Drive**, **Dropbox**, **OneDrive** e altri fornitori di archiviazione e contenuti di file | I file che la tua chiesa collega o vi conserva |
| **App che colleghi tu stesso** con una chiave API, un webhook o un assistente IA | Tutto ciò che permetti all'app di leggere |

Se gestisci B1 sul tuo server, i servizi che configuri prendono il posto di questi.

:::info
Per tutti i dettagli su come trattiamo i dati personali, consulta la nostra [Informativa sulla privacy](https://churchapps.org/privacy) e i [Termini di servizio](https://churchapps.org/terms). Per domande sulla conformità al GDPR, scrivi a support@churchapps.org.
:::

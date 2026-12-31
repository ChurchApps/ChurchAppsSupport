---
title: "Valutazione dei Rischi di Trasferimento"
description: "Registro di conformità di ChurchApps per i trasferimenti di dati di chiesa da UK/SEE verso gli USA in B1 Admin: garanzie, sub-responsabili e controlli di accesso."
---

# Valutazione dei Rischi di Trasferimento

<div class="article-intro">

Questo documento registra la valutazione dei rischi di ChurchApps associati ai trasferimenti internazionali di dati personali dal Regno Unito/SEE agli Stati Uniti, come richiesto da UK GDPR e EU GDPR. Questo è un record di conformità interno mantenuto da ChurchApps come data processor.

</div>

**Ultimo esame:** Dicembre 2026

## 1. Dettagli del Trasferimento

| Elemento | Dettagli |
|---|---|
| **Data Exporter** | Chiese che utilizzano ChurchApps (Data Controllers) situate nel Regno Unito/SEE |
| **Data Importer** | ChurchApps (Data Processor), operante dagli Stati Uniti |
| **Categorie di Data Subjects** | Membri della chiesa, partecipanti, visitatori, donatori, volontari, bambini (gestiti da genitori/amministratori) |
| **Categorie di Dati Personali** | Nomi, indirizzi email, numeri di telefono, indirizzi postali, date di nascita, genere, stato matrimoniale, foto di profilo, record di donazione, record di presenza, iscrizioni ai gruppi, assegnazioni di volontari, cronologia dei messaggi, record di accesso e qualsiasi campo personalizzato, nota, modulo e documento aggiunto da una chiesa |
| **Dati Sensibili** | L'appartenenza e la frequenza alla chiesa possono rivelare la fede religiosa (GDPR, articolo 9). Le chiese possono inserire anche dati sanitari, più spesso le allergie dei bambini nelle note sul cartellino del nome. Sono archiviati anche i record delle offerte e i messaggi privati. I numeri completi di carte e conti bancari non vengono mai archiviati. |
| **Scopo del Trasferimento** | Fornitura di servizi di software di gestione della chiesa (gestione dei membri, donazioni, tracciamento della presenza, comunicazioni, pianificazione del volontariato, registrazione agli eventi) |
| **Paese di Destinazione** | Stati Uniti |
| **Meccanismo di Trasferimento** | Clausole Contrattuali Standard dell'UE (SCC) e Addendum Internazionale di Trasferimento di Dati del Regno Unito (IDTA), incorporate tramite l'Addendum di Elaborazione Dati di AWS. Gli altri sub-responsabili si basano sui propri accordi, elencati sotto |

## 2. Sub-Processor

| Sub-Processor | Ruolo | Posizione | Meccanismo di Trasferimento |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Hosting dell'infrastruttura, archiviazione dati, distribuzione di contenuti (regione us-east-2) | Stati Uniti | AWS DPA con SCC (automaticamente incluso nei Termini di Servizio di AWS) |
| **Vercel** | Hosting per i siti di b1.church e l'app per i membri, e strumenti IA per siti web | Stati Uniti | In fase di conferma |
| **Sentry** | Segnalazioni di errori e registrazioni di alcune visite, con il testo nascosto | Stati Uniti | In fase di conferma |
| **Google** (Analytics, reCAPTCHA, Maps, notifiche push) | Conteggi di utilizzo, verifiche anti-robot, mappe, notifiche | Stati Uniti | In fase di conferma |
| **HubSpot** | Record di contatto per le chiese che si registrano | Stati Uniti | In fase di conferma |
| **Mautic** | Record di contatto per le chiese che si registrano, e conteggi degli accessi per i responsabili delle chiese | In fase di conferma | In fase di conferma |
| **OpenRouter** e **OpenAI**, con le aziende di IA a cui si collega OpenRouter | Chat di aiuto, ricerca di persone con IA, strumenti IA per siti web e prediche | Stati Uniti | In fase di conferma |
| **Expo** e **Apple** | Notifiche push | Stati Uniti | In fase di conferma |
| **OpenStreetMap** | Trova l'indirizzo di una chiesa sulla mappa (nessun dato dei membri) | Regno Unito e UE | Non necessario per i dati dei membri |
| **Stripe**, se la chiesa lo usa | Elaborazione dei pagamenti per le offerte | Stati Uniti | Stripe DPA con SCC |

Le chiese possono anche collegare altri servizi di pagamento, SMS e archiviazione di file, secondo il proprio accordo con quel servizio. Vedi [Sicurezza dei dati](./data-security.md#sub-processors) per l'elenco e ciò che riceve ciascuno.

Con Stripe, i dati della carta vengono inviati direttamente dal browser o dal telefono di chi dona a Stripe. ChurchApps non conserva mai i numeri completi di carte o conti bancari.

## 3. Valutazione dei Rischi

### 3.1 Crittografia

- **In transito:** Tutti i dati vengono crittografati utilizzando TLS/HTTPS per tutte le comunicazioni tra gli utenti e i server di ChurchApps.
- **A riposo:** I dati archiviati su AWS vengono crittografati a riposo utilizzando la crittografia gestita da AWS.

### 3.2 Controlli di Accesso

- L'accesso al server di produzione è limitato a due individui che sono membri del consiglio di amministrazione di ChurchApps.
- Gli sviluppatori, i volontari e gli altri membri del consiglio di amministrazione non hanno accesso ai server di produzione o ai database.
- I server del database sono dietro un firewall e non sono direttamente accessibili da Internet.
- I processi automatici raggiungono anche i server per rilasciare aggiornamenti e mantenere i database.
- Ogni chiesa può accedere solo ai propri dati tramite controlli di accesso a livello di applicazione.

### 3.3 Segregazione dei Dati

I dati di ogni chiesa sono conservati in un proprio file di database, separato da quello di ogni altra chiesa. Un database condiviso contiene gli account di accesso (con password con hash), l'elenco delle chiese e le chiese a cui appartiene ciascun account. Il file di una chiesa contiene insieme i record di anagrafica, donazioni, presenze, messaggistica, attività e contenuti di quella chiesa.

### 3.4 Minimizzazione dei Dati

- I numeri completi di carte e conti bancari non sono archiviati.
- Le password vengono archiviate utilizzando hash unidirezionale e non possono essere recuperate.
- Le chiese controllano quali dati raccolgono dai loro membri.

### 3.5 Diritti dei Data Subject

ChurchApps fornisce strumenti tecnici che consentono alle chiese di adempiere alle richieste dei data subject:

- **Accesso e Portabilità:** Esportazione completa dei dati in formato JSON leggibile da macchina.
- **Cancellazione:** Anonimizzazione in tutti i moduli, sostituendo i dati personali con valori generici e preservando i record aggregati richiesti per la rendicontazione finanziaria. Le copie di backup possono ancora contenere la persona fino a 30 giorni.
- **Restrizione:** Lo stato di iscrizione inattivo esclude gli individui dalla ricerca, dalla directory, dai rapporti e dalla messaggistica mantenendo il loro record.
- **Rettifica:** I membri e gli amministratori possono modificare le informazioni personali attraverso l'applicazione.

### 3.6 Notifica di Violazione

ChurchApps si impegna a notificare alle chiese interessate entro 72 ore da quando è diventata consapevole di una violazione di dati personali, come documentato nei [Termini di Servizio](https://churchapps.org/terms) (Sezione 11.6).

### 3.7 Rischio di Accesso del Governo degli Stati Uniti

Il rischio principale associato ai dati ospitati negli Stati Uniti è il potenziale accesso da parte delle autorità governative statunitensi secondo FISA Section 702 o Executive Order 12333. Questo rischio è valutato come **basso** per le seguenti ragioni:

- ChurchApps elabora i registri delle chiese, che hanno poco valore di intelligence, anche se possono rivelare la fede religiosa.
- I data subject sono membri della chiesa e partecipanti — non categorie tipicamente mirate dai programmi di sorveglianza.
- L'accordo DPA di AWS include impegni riguardanti le richieste di accesso del governo e la segnalazione della trasparenza.
- Il Framework sulla Privacy dei Dati UE-USA (stabilito nel 2023) fornisce ulteriori salvaguardie per i trasferimenti di dati verso organizzazioni statunitensi certificate.

## 4. Conclusione Complessiva del Rischio

I registri sono sensibili. Possono rivelare la fede religiosa e includono dati dei bambini, alcuni dati sanitari, le offerte e i messaggi privati. Una violazione potrebbe causare danni reali, quindi le salvaguardie contano più del basso valore di intelligence dei dati. Sono:

- Clausole Contrattuali Standard per la conservazione dei registri delle chiese su AWS
- Crittografia in transito e a riposo
- Accesso ai server di produzione limitato a due persone autorizzate
- Un file di database separato per ogni chiesa
- Nessuna conservazione di numeri completi di carte o conti bancari né di password leggibili
- Strumenti tecnici per esercitare i diritti dei data subject

Con queste salvaguardie, il rischio residuo di conservare i registri delle chiese negli Stati Uniti è valutato come **da basso a medio**. Gli accordi contrassegnati come "In fase di conferma" nella sezione 2 non fanno ancora parte di questa conclusione.

## 5. Programma di Esame

Questa valutazione sarà esaminata annualmente o quando ci sarà un cambiamento significativo all'elaborazione dei dati, ai sub-processor o al quadro legale che disciplina i trasferimenti internazionali di dati.

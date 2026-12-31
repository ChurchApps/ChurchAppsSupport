---
title: "Esportare dati"
description: "Esporta le persone in CSV, gli elenchi dei membri dei gruppi o un backup completo del database B1 da B1 Admin, e scopri cosa contiene il file di backup B1."
---

# Esportare dati

<div class="article-intro">

B1 Admin ti permette di esportare i dati della tua chiesa per usarli nei fogli di calcolo, condividerli con il tuo team o conservarne una copia di backup. Che tu abbia bisogno di un elenco rapido di nomi ed email o di un'esportazione completa del database, ci sono opzioni per ogni esigenza.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve un account B1 Admin attivo con il permesso di visualizzare i dati che vuoi esportare. Vedi [Ruoli e permessi](roles-permissions.md) se non sei sicuro del tuo livello di accesso.
- Per un'esportazione completa del database, ti serve l'accesso all'area **Impostazioni**.

</div>

## Esportare dalla pagina Persone {#exporting-from-the-people-page}

Il modo più rapido per esportare l'anagrafica è direttamente dalla pagina **Persone**:

1. Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin), espandi **Persone** e clicca su **Persone**.
2. Usa la barra di ricerca o i filtri per restringere i risultati che vuoi esportare (oppure lascia tutto senza filtri per esportare tutti). Vedi [Cercare persone](searching-people.md) per suggerimenti sul filtraggio.
3. Clicca sul pulsante **Esporta** nell'intestazione della pagina Persone.
4. Sul tuo computer viene scaricato un file CSV chiamato `people.csv` con le persone presenti nei risultati attuali, inclusi nome, dati di contatto, indirizzo, classe e scuola e altri campi standard. Se non hai effettuato una ricerca, l'esportazione include l'intera anagrafica, anche se la pagina mostra solo la prima parte.

Se le colonne **Has Login**, **Login Email** o **Login Created** [columns](searching-people.md#customizing-columns) sono selezionate nella pagina Persone, il file le include anch'esse.

Il file ha anche una colonna per ciascun [campo personalizzato](../settings/custom-fields.md) della tua chiesa, posizionata dopo le colonne standard e intestata con il nome del campo:

- I testi e i numeri compaiono come sono stati inseriti, le date in formato breve, i campi Sì/No come *Sì* o *No*, e i campi a scelta multipla con l'etichetta dell'opzione.
- La cella è vuota per chi non ha un valore, e un campo che nessuno ha compilato ottiene comunque la sua colonna.
- Un campo personalizzato con lo stesso nome di una colonna standard riceve " (personalizzato)" nell'intestazione. Ad esempio, un campo personalizzato chiamato *Classe* viene esportato come *Classe (personalizzato)*.
- Un valore che inizia con `=` o `@`, oppure con `+` o `-` quando non è un numero, riceve un apice singolo (`'`) davanti, così Excel e Google Sheets lo mostrano come testo invece di eseguirlo come formula. I numeri di telefono come *+1 555 0100* non vengono modificati. Gli altri pulsanti **Esporta** di B1 Admin fanno lo stesso.
- Se B1 non riesce a caricare i valori di un campo, quella colonna viene omessa e compare il messaggio *Alcuni campi personalizzati non sono stati caricati e sono stati omessi dall'esportazione.*

:::tip
L'esportazione include tutte le persone dei risultati attuali. Esegui prima una ricerca, carica una [Lista salvata](./lists.md) oppure usa la ricerca **Avanzata** per esportare solo le persone che ti servono.
:::

## Esportazione completa dalle Impostazioni {#full-data-export-from-settings}

Per un'esportazione completa di tutti i dati di B1 (non solo delle persone), usa lo strumento di esportazione nelle Impostazioni:

1. Nel menu Jump, scegli **Impostazioni > Impostazioni**.
2. Clicca sul link **Importa/Esporta** sotto il nome della tua chiesa, in cima al menu delle impostazioni a sinistra.
3. Nella sezione **Scegli un'origine dati**, fai clic sulla scheda **Database B1**. Scegli **Hosted B1** o il tuo server, accedi se richiesto, e fai clic su **Carica i dati di questa chiesa**.
4. Controlla l'anteprima dei dati e clicca su **Continua verso la destinazione**.
5. In **Dati da includere**, lascia spuntate tutte le caselle per un backup completo.
6. In **Invia a**, fai clic su **Backup B1**, poi fai clic su **Avvia esportazione**.
7. Segui l'avanzamento dell'esportazione finché ogni passaggio è completato.
8. Il backup viene scaricato automaticamente come un unico file con la data nel nome, ad esempio `B1Backup-2026-12-24.sqlite`. Cercalo nella cartella dei download.

:::warning
Il file di backup non è cifrato. Contiene recapiti, registrazioni delle donazioni e note riservate che puoi leggere. Conservalo con la stessa cura dei tuoi registri delle donazioni.
:::

### Cosa contiene il backup {#b1-backup-contents}

- persone (con le foto) e nuclei familiari, inclusi i contatti per il ritiro dei bambini
- note sulle persone
- sedi, culti e orari dei culti
- gruppi e membri dei gruppi
- immagini per gruppi, contatti di ritiro e moduli
- fondi e donazioni, incluse le offerte ripartite su più fondi
- campagne e impegni di donazione
- donazioni ricorrenti, solo come registro
- presenze
- moduli, domande, invii e risposte
- campi personalizzati e relativi valori
- liste di persone salvate

Non contiene accessi, ruoli, metodi di pagamento salvati, impostazioni della chiesa e dei pagamenti, messaggi, piani e turni di servizio, compiti, calendari, pagine del sito web, file caricati, gruppi e moduli archiviati, né liste private create da altre persone.

**Il backup contiene solo ciò che hai il permesso di vedere.** Se il tuo ruolo non copre qualcosa, B1 Transfer lo elenca sotto **Escluso** prima dell'esportazione, e di nuovo quando il file viene aperto. Per un backup completo, fallo fare a qualcuno con pieno accesso. Una foto o un'immagine che non può essere scaricata viene saltata e annotata nel file.

### Ripristinare un backup {#restoring-a-backup}

Scegli **Backup B1** come origine e **Database B1** come destinazione (vedi [Importare dati](./importing-data.md)). Nuclei familiari, contatti per il ritiro e liste salvate vengono ricostruiti insieme alle persone. I filtri delle liste salvate vengono ricollegati ai gruppi, ai fondi, alle sedi e ai campi personalizzati ripristinati. Alcune cose tornano in modo diverso:

- **Le donazioni ricorrenti non vengono mai importate.** Le pianificazioni esistenti continuano a girare presso il fornitore di pagamento. I donatori che passano a un nuovo account o fornitore della chiesa devono reimpostare la loro donazione.
- **Le note vengono ripristinate con il nome della persona che esegue l'importazione**, con l'autore originale e la data originale sulla prima riga.

:::info
Le esportazioni fatte prima del 23 dicembre 2026 erano file zip di CSV. Puoi ancora ripristinarle scegliendo **Zip di importazione B1** come origine.
:::

### Ottenere fogli di calcolo invece {#getting-spreadsheets-instead}

Il backup è un file di database, quindi Excel e Google Sheets non possono aprirlo. Per file che puoi aprire in un foglio di calcolo, scegli **Zip di esportazione Breeze** (persone, tag e donazioni), **Esportazione Tithe.ly** (persone, gruppi e donazioni), oppure **Esportazione CCB / Pushpay** (persone e donazioni) in **Invia a**. Se ti servono solo le persone, [esporta dalla pagina Persone](#exporting-from-the-people-page).

## Esportare il record di una persona {#exporting-one-persons-record}

Il profilo di una persona ha due azioni di esportazione nella riga di link sotto il suo nucleo familiare, accanto a **Workflow** e **Unisci**. Svolgono compiti diversi:

### Esporta (dettagli e risposte ai moduli in CSV)

**Esporta** crea un foglio di calcolo con i dettagli di una persona più le risposte che ha dato nei tuoi [moduli per le persone](../forms/creating-forms.md). Compare per lo staff che può modificare o amministrare i moduli.

1. Apri il record della persona e fai clic su **Esporta** sotto il suo nucleo familiare.
2. La finestra **Esporta** elenca ogni modulo Persone che la persona ha inviato. Sotto **Moduli**, deseleziona quelli che vuoi escludere, oppure usa **Tutti i moduli** per attivarli o disattivarli tutti. La tabella a destra mostra in anteprima ogni **Modulo**, **Domanda** e **Risposta** che verrà incluso; digita in **Cerca** per trovare una domanda o una risposta, e i riquadri sopra la tabella contano le *risposte corrispondenti* e i *moduli selezionati*.
3. Fai clic su **Esporta**. Se hai deselezionato tutti i moduli, il pulsante dice **Esporta senza moduli** e il file contiene solo i dettagli personali.

Il download prende il nome dalla persona (ad esempio `Jane_Smith_details.csv`). Inizia con una sezione **Persona** -- nome visualizzato, nome, secondo nome, cognome e soprannome, email, note per il cartellino, numero donatore, stato di appartenenza, genere, stato civile, data di nascita, anniversario, indirizzo, telefono di casa, lavoro e cellulare (con interni), e se la persona è nascosta nella rubrica dei membri -- seguita da una sezione per ogni modulo, con una riga per ogni domanda e la sua risposta. Le domande di intestazione e di pagamento sono omesse. Le risposte Sì/No riportano *Sì* o *No*, e le date sono scritte in formato breve.

### Esporta dati (ciò che B1 conserva, in JSON) {#export-data-what-b1-holds-as-json}

**Esporta dati** scarica un unico file JSON con i dati conservati in B1 per la persona: il suo record, il nucleo familiare, le appartenenze ai gruppi, le presenze, le offerte, le note, i documenti e gli invii dei moduli. È pensato per le richieste di accesso ai dati degli interessati secondo il GDPR e per consegnare a un membro una copia completa dei suoi dati. I messaggi privati vengono esclusi, perché solo le persone in una conversazione possono leggerli. Compare solo per i **Domain Admins**, e lo stesso pulsante **Esporta dati** è anche nella sezione **Gestione dati** del modulo di modifica della persona. Il file si chiama `person-data-<id>.json`. Vedi [Usare gli strumenti di gestione dei dati](../settings/data-security.md#using-the-data-management-tools).

:::tip
Usa **Esporta** quando un responsabile di ministero ha bisogno delle risposte di iscrizione o di accoglienza di una persona in un foglio di calcolo. Usa **Esporta dati** quando è la persona stessa a chiedere i suoi dati.
:::

## Esportare i dati dei gruppi {#exporting-group-data}

Puoi esportare anche gli elenchi dei membri dei singoli gruppi. Dalla pagina **Gruppi**, apri un gruppo e clicca sull'**icona di download** per esportare l'elenco dei membri di quel gruppo. Vedi [Membri del gruppo](../groups/group-members.md) per maggiori dettagli.

:::info
I file CSV esportati funzionano con tutte le principali applicazioni per fogli di calcolo, tra cui Microsoft Excel, Google Sheets e Apple Numbers.
:::

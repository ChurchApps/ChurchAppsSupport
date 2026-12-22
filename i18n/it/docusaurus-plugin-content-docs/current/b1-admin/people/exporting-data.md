---
title: "Esportare dati"
description: "Esporta le persone in CSV, gli elenchi dei membri dei gruppi o un backup completo del database B1 da B1 Admin, e scopri cosa contiene lo zip di esportazione B1."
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

Il file ha anche una colonna per ciascun [campo personalizzato](../settings/custom-fields.md) della tua chiesa, posizionata dopo le colonne standard e intestata con il nome del campo:

- I testi e i numeri compaiono come sono stati inseriti, le date in formato breve, i campi Sì/No come *Sì* o *No*, e i campi a scelta multipla con l'etichetta dell'opzione.
- La cella è vuota per chi non ha un valore, e un campo che nessuno ha compilato ottiene comunque la sua colonna.
- Un campo personalizzato con lo stesso nome di una colonna standard riceve " (personalizzato)" nell'intestazione. Ad esempio, un campo personalizzato chiamato *Classe* viene esportato come *Classe (personalizzato)*.
- Se B1 non riesce a caricare i valori di un campo, quella colonna viene omessa e compare il messaggio *Alcuni campi personalizzati non sono stati caricati e sono stati omessi dall'esportazione.*

:::tip
L'esportazione include tutte le persone dei risultati attuali. Esegui prima una ricerca, carica una [Lista salvata](./lists.md) oppure usa la ricerca **Avanzata** per esportare solo le persone che ti servono.
:::

## Esportazione completa dalle Impostazioni {#full-data-export-from-settings}

Per un'esportazione completa di tutti i dati di B1 (non solo delle persone), usa lo strumento di esportazione nelle Impostazioni:

1. Nel menu Jump, scegli **Impostazioni > Impostazioni**.
2. Clicca sul link **Importa/Esporta** sotto il nome della tua chiesa, in cima al menu delle impostazioni a sinistra.
3. Nel campo **Scegli un'origine dati**, fai clic sulla scheda **Database B1**.
4. Controlla l'anteprima dei dati e clicca su **Continua verso la destinazione**.
5. In **Invia a**, fai clic su **Zip di esportazione B1**, poi fai clic su **Avvia esportazione**.
6. Segui l'avanzamento dell'esportazione finché tutti gli elementi mostrano un segno di spunta verde.
7. Il file di esportazione viene scaricato automaticamente. Cerca il file `B1Export` nella cartella dei download.
8. Decomprimi il file per accedere ai singoli file CSV (come `people.csv`) che puoi aprire con Excel, Google Sheets o Numbers.

:::info
Lo Zip di esportazione B1 è un backup completo dei dati della tua chiesa. Contiene:

- persone (con le foto) e nuclei familiari, inclusi i contatti per il ritiro dei bambini
- sedi, culti e orari dei culti
- gruppi e membri dei gruppi
- fondi e donazioni, incluse le offerte ripartite su più fondi
- presenze
- moduli, domande, invii e risposte
- campi personalizzati e relativi valori
- liste di persone salvate

Se la foto di una persona non può essere scaricata o letta durante l'esportazione, quella foto viene saltata e l'esportazione prosegue senza di essa. Se un'altra parte dei tuoi dati non può essere letta, B1 Transfer mostra un errore invece di creare un backup incompleto.

Per ripristinarlo, scegli **Zip di importazione B1** come origine e **Database B1** come destinazione (vedi [Importare dati](./importing-data.md)). Nuclei familiari, contatti per il ritiro e liste salvate vengono ricostruiti insieme alle persone. I filtri delle liste salvate vengono ricollegati ai gruppi, ai fondi, alle sedi e ai campi personalizzati ripristinati.
:::

## Esportare il record di una persona {#exporting-one-persons-record}

Il profilo di una persona ha due azioni di esportazione nella riga di link sotto il suo nucleo familiare, accanto a **Workflow** e **Unisci**. Svolgono compiti diversi:

### Esporta (dettagli e risposte ai moduli in CSV)

**Esporta** crea un foglio di calcolo con i dettagli di una persona più le risposte che ha dato nei tuoi [moduli per le persone](../forms/creating-forms.md). Compare per lo staff che può modificare o amministrare i moduli.

1. Apri il record della persona e fai clic su **Esporta** sotto il suo nucleo familiare.
2. La finestra **Esporta** elenca ogni modulo Persone che la persona ha inviato. Sotto **Moduli**, deseleziona quelli che vuoi escludere, oppure usa **Tutti i moduli** per attivarli o disattivarli tutti. La tabella a destra mostra in anteprima ogni **Modulo**, **Domanda** e **Risposta** che verrà incluso; digita in **Cerca** per trovare una domanda o una risposta, e i riquadri sopra la tabella contano le *risposte corrispondenti* e i *moduli selezionati*.
3. Fai clic su **Esporta**. Se hai deselezionato tutti i moduli, il pulsante dice **Esporta senza moduli** e il file contiene solo i dettagli personali.

Il download prende il nome dalla persona (ad esempio `Jane_Smith_details.csv`). Inizia con una sezione **Persona** -- nome visualizzato, nome, secondo nome, cognome e soprannome, email, note per il cartellino, numero donatore, stato di appartenenza, genere, stato civile, data di nascita, anniversario, indirizzo, telefono di casa, lavoro e cellulare (con interni), e se la persona è nascosta nella rubrica dei membri -- seguita da una sezione per ogni modulo, con una riga per ogni domanda e la sua risposta. Le domande di intestazione e di pagamento sono omesse. Le risposte Sì/No riportano *Sì* o *No*, e le date sono scritte in formato breve.

### Esporta dati (tutto ciò che B1 conserva, in JSON)

**Esporta dati** scarica un unico file JSON con tutti i dati conservati in B1 per la persona: il suo record, il nucleo familiare, le appartenenze ai gruppi, le presenze, le donazioni, le note, i documenti e gli invii dei moduli. È pensato per le richieste di accesso ai dati degli interessati secondo il GDPR e per consegnare a un membro una copia completa dei suoi dati. Compare per lo staff che può modificare le persone, e lo stesso pulsante **Esporta dati** è anche nella sezione **Gestione dati** del modulo di modifica della persona. Il file si chiama `person-data-<id>.json`. Vedi [Usare gli strumenti di gestione dei dati](../settings/data-security.md#using-the-data-management-tools).

:::tip
Usa **Esporta** quando un responsabile di ministero ha bisogno delle risposte di iscrizione o di accoglienza di una persona in un foglio di calcolo. Usa **Esporta dati** quando è la persona stessa a chiedere i suoi dati.
:::

## Esportare i dati dei gruppi {#exporting-group-data}

Puoi esportare anche gli elenchi dei membri dei singoli gruppi. Dalla pagina **Gruppi**, apri un gruppo e clicca sull'**icona di download** per esportare l'elenco dei membri di quel gruppo. Vedi [Membri del gruppo](../groups/group-members.md) per maggiori dettagli.

:::info
I file CSV esportati funzionano con tutte le principali applicazioni per fogli di calcolo, tra cui Microsoft Excel, Google Sheets e Apple Numbers.
:::

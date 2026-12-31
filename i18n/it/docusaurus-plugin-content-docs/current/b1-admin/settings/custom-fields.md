---
title: "Campi personalizzati"
description: "Tieni traccia di dettagli extra delle persone in B1 Admin, come le date di scadenza del controllo dei precedenti o le taglie delle magliette, con campi personalizzati definiti in un pacchetto di personalizzazione, poi cerca e filtra in base a essi."
---

# Campi personalizzati

<div class="article-intro">

I **Campi personalizzati** ti permettono di tenere traccia di informazioni proprie su ogni scheda persona -- cose per cui B1 non ha un campo predefinito, come la data di scadenza del controllo dei precedenti, la taglia della maglietta o lo stato del corso di battesimo. Definisci i campi persona in un [pacchetto di personalizzazione](./customizations.md), compili un valore nel profilo di ogni persona e cerchi o crei elenchi in base ad essi. Questo sostituisce il vecchio espediente di creare un modulo per le persone solo per memorizzare un singolo dato personalizzato.

</div>

## Video di formazione

<YouTube id="yUfDEbp2HQ4" title="Campi personalizzati, modifica in blocco ed esportazione in B1" next="Creare gruppi e aggiungere membri in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info I campi personalizzati sono stati spostati in Personalizzazioni
B1 Admin non ha più una sezione separata **Campi personalizzati** nelle Impostazioni, quindi il video mostra una schermata più vecchia. I campi persona ora si definiscono nella sezione **Personalizzazioni**, allo stesso modo dei campi di gruppi, fondi, donazioni e altri record. I campi creati dalla tua chiesa nella vecchia schermata sono stati trasferiti automaticamente, insieme ai loro valori, in un pacchetto chiamato **Campi persona personalizzati**. I vecchi link a **/settings/custom-fields** aprono la sezione Personalizzazioni.
:::

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica impostazioni della chiesa** per aprire la pagina Impostazioni, pubblicare i pacchetti di personalizzazione e salvare l'elenco dei Titoli. Compilare i valori di una persona richiede il permesso di modifica **Persone**, e chi ha il permesso di visualizzazione Persone può vedere i valori. Vedi [Ruoli e permessi](./roles-permissions.md).
- Decidi cosa vuoi tracciare e quale tipo si adatta meglio (testo, un numero, una data, un sì/no o un elenco di scelte) prima di iniziare.

</div>

## Aprire le Personalizzazioni

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), scegli **Impostazioni > Impostazioni** e fai clic su **Personalizzazioni** nell'elenco a sinistra per scorrere fino a quella sezione. Elenca i pacchetti di personalizzazione della tua chiesa, con la versione di ciascun pacchetto, un interruttore **Attivato** e i pulsanti per modificare, visualizzare la cronologia, scaricare o eliminare. Sotto l'elenco ci sono la scheda **Titoli**, la scheda **Stati di membro** e l'interruttore **Modalità provvisoria**.

## Titoli

La scheda **Titoli** nella sezione Personalizzazioni elenca i titoli offerti nella casella **Titolo** quando qualcuno aggiunge o modifica una persona, sia in B1 Admin sia nell'app B1 (l'editor del profilo e il modulo di registrazione degli ospiti). L'elenco parte con Sig., Sig.ra, Sig.na, Dott.ssa, Dott., Prof., Rev. e Pastore.

1. Digita un titolo in **Nuovo titolo** (fino a 10 caratteri), come *Diacono* o *Anziano*, e fai clic su **Aggiungi titolo**.
2. Per togliere un titolo dall'elenco, fai clic sulla **×** della sua etichetta.
3. Fai clic su **Salva**. Un messaggio *Titoli salvati.* conferma la modifica. Se aggiungi un titolo già presente nell'elenco, compare *Questo titolo è già nell'elenco.*

:::tip
La casella Titolo accetta comunque la digitazione libera, quindi lo staff e i membri possono inserire un titolo che non è nell'elenco. Rimuovere un titolo dall'elenco non modifica le persone che già lo hanno.
:::

## Stati di membro

Ogni persona ha uno **Stato di membro**. B1 ne include sette: Visitatore, Ospite, Frequentatore abituale, Membro, Staff, Inattivo e Deceduto. Questi stati predefiniti decidono chi appare nella directory dei membri, chi può aprire le pagine riservate ai membri e allo staff, e i dettagli di contatto di chi può vedere altri membri. La scheda **Stati di membro** nella sezione Personalizzazioni ti permette di aggiungere i tuoi stati e di nascondere quelli predefiniti che la tua chiesa non usa.

**Aggiungere un proprio stato**

1. Digita un nome in **Nuovo stato** (fino a 30 caratteri), come *Volontario del mercatino* o *Diacono*.
2. Scegli a cosa **Si comporta come**: Ospite, Visitatore, Frequentatore abituale, Membro, Staff o Inattivo. Il nuovo stato segue ogni regola dello stato che scegli. Per esempio, uno stato che si comporta come Membro compare nella directory dei membri e può aprire le pagine riservate ai membri; uno che si comporta come Ospite non compare mai nella directory.
3. Fai clic su **Aggiungi stato**, poi su **Salva**. Un messaggio *Stati di membro salvati.* conferma la modifica.

I tuoi stati appaiono poi nella casella **Stato di membro** del modulo di modifica della persona, nella modifica in blocco, nella Ricerca avanzata, nelle condizioni di elenchi e automazioni, e come etichetta di stato nella persona e nell'elenco Persone (con il colore dello stato a cui si comporta).

**Rinominare o rimuovere il proprio stato**

- Cambia il nome nella sua riga e fai clic su **Salva**. Tutte le persone con quello stato vengono spostate sul nuovo nome.
- Cambia **Si comporta come** e fai clic su **Salva** per cambiarne il trattamento. Le persone connesse ricevono le nuove regole alla successiva connessione.
- Fai clic sull'icona del cestino per rimuovere uno stato. Uno stato che le persone hanno ancora compare come *In uso* con un conteggio e non può essere rimosso; rinominalo, oppure usa la [modifica in blocco](../people/bulk-editing.md) per assegnare a quelle persone un altro stato prima.

**Nascondere gli stati predefiniti**

Disattiva l'interruttore accanto a uno stato predefinito per nasconderlo. Uno stato nascosto viene escluso quando si sceglie lo stato di una persona (modulo di modifica e modifica in blocco), ma:

- Le persone che lo hanno già lo mantengono, e il loro modulo di modifica continua a mostrarlo, quindi salvare una persona non cambia mai il suo stato.
- La Ricerca avanzata e le condizioni di elenchi e automazioni lo offrono ancora, così puoi trovare quelle persone.
- Continua a funzionare ovunque altrove (directory, pagine riservate ai membri, dettagli di contatto).

Ospite e Visitatore non possono essere nascosti, perché B1 li assegna automaticamente alle nuove persone. Gli stati predefiniti non possono essere rinominati o rimossi.

## Aggiungere o modificare un campo

I campi persona risiedono nel JSON di un pacchetto sotto `objects.person.fields`. Ogni campo ha una `key` permanente, un'`label` (il nome che lo staff vede) e un `type`:

| Tipo | Cosa contiene | Tipo nei vecchi Campi personalizzati |
|---|---|---|
| `text` | Testo breve libero | Casella di testo |
| `number` | Un numero intero | Numero intero |
| `decimal` | Un numero che può includere decimali | Decimale |
| `date` | Una data del calendario | Data |
| `boolean` | Una risposta sì o no | Sì/No |
| `select` | Un elenco di scelta (indica le opzioni in `choices`) | Scelta multipla |

Dichiarare un campo lo crea soltanto. Il pacchetto deve anche collocare il campo dove viene mostrato (per esempio nei dettagli accanto ai contatti della persona) e dove viene modificato (il modulo **Modifica** della persona). [Personalizzazioni](./customizations.md) spiega come, con esempi completi da copiare.

Per aggiungere un campo a quelli trasferiti dalla vecchia schermata:

1. Nella sezione Personalizzazioni, fai clic sul pulsante **Modifica JSON** (matita) del pacchetto **Campi persona personalizzati**. Se la tua chiesa non ha mai avuto campi personalizzati, fai clic su **Aggiungi pacchetto** invece e parti da un pacchetto iniziale o da uno degli esempi.
2. Aggiungi il campo a `objects.person.fields`, poi aggiungilo allo slot `identity.details` di `person.overview` e allo slot `custom.sections` di `person.edit`, nello stesso modo in cui sono elencati i campi esistenti.
3. Correggi gli eventuali errori mostrati dall'editor (ognuno indica il punto esatto nel JSON), poi fai clic su **Pubblica**. Un messaggio conferma la nuova versione.

Per rinominare un campo, cambia la sua `label`, non la sua `key`: i valori sono memorizzati per chiave, quindi una nuova chiave parte vuota.

:::tip
Non devi scrivere il JSON da solo. Usa **Scarica .json** sul pacchetto, dai il file e la pagina [Personalizzazioni](./customizations.md) a un assistente IA e descrivi il campo che ti serve. Incolla la sua risposta nell'editor, che la controlla prima di pubblicare qualsiasi cosa.
:::

## Mostrare un campo ai membri {#showing-a-field-to-members}

I campi personalizzati sono solo per il personale, a meno che tu non li apra ai membri. Per mostrare un campo persona sul profilo di ciascun membro nell'app B1, aggiungi `memberApp` al campo nel pacchetto:

- `"memberApp": "view"` -- i membri possono vedere il proprio valore.
- `"memberApp": "edit"` -- i membri possono anche modificarlo.

```json
{ "key": "shirt_size", "label": "T-shirt size", "type": "select", "choices": ["S", "M", "L", "XL"], "memberApp": "edit" }
```

Pubblica il pacchetto e il campo compare sotto **Informazioni aggiuntive** nel [profilo](../../b1-church/getting-started/editing-your-profile.md#additional-info) del membro. Se la tua chiesa ha un [Gruppo di approvazione della rubrica](../profile/approving-profile-changes.md), le modifiche dei membri vanno prima a quel gruppo. Altrimenti vengono salvate subito.

:::warning
Un membro vede sempre il proprio valore in un campo contrassegnato in questo modo, anche se hai limitato quali membri dello staff possono visualizzarlo. Non contrassegnare campi che contengono note private dello staff.
:::

## Rimuovere un campo

Elimina il campo dal pacchetto (insieme ai punti in cui viene mostrato) e pubblica. Il campo viene archiviato: scompare da profili, moduli e ricerca, ma i valori memorizzati vengono conservati. Eliminare un intero pacchetto funziona allo stesso modo: i campi definiti solo da quel pacchetto vengono archiviati, e i loro valori vengono conservati. Ogni pacchetto mantiene la propria cronologia delle versioni, quindi **Cronologia / Ripristino** riporta una versione precedente.

## Compilare i valori di una persona

Ogni campo viene mostrato dove il suo pacchetto lo colloca. I campi trasferiti dalla vecchia schermata Campi personalizzati si trovano insieme ai dettagli predefiniti nella scheda di ogni persona.

1. Apri la scheda di una persona in **Persone**.
2. Fai clic sul pulsante **Modifica** a sinistra del profilo, sotto i dati di contatto della persona.
3. Scorri fino in fondo al modulo di modifica e compila un valore per ogni campo. Ogni campo mostra il controllo corrispondente al suo tipo: un selettore di data per i campi data, una scelta sì/no per i campi sì/no, un elenco di scelta per i campi a elenco, e così via.
4. Fai clic su **Salva**. I valori dei tuoi campi personalizzati vengono salvati insieme al resto dei dati della persona.

Tornando al profilo, ogni campo con un valore compare sotto i dati di contatto della persona. I campi lasciati vuoti sono nascosti.

:::tip
Il caso d'uso classico è la sicurezza dei volontari: crea un campo **data** chiamato *Controllo dei precedenti scade il*, registra la data di ciascun volontario, poi crea un [Elenco salvato](../people/lists.md) che segnala chiunque abbia una data già passata.
:::

## Cercare e creare elenchi con i campi personalizzati

I campi personalizzati sono completamente ricercabili:

1. Nella pagina **Persone**, apri la [Ricerca avanzata](../people/searching-people.md).
2. Espandi la categoria **Campi personalizzati**.
3. Seleziona il campo per cui vuoi filtrare, scegli un operatore e inserisci un valore. Gli operatori offerti corrispondono al tipo del campo:
   - **Casella di testo** — contiene, è uguale a, inizia con, finisce con.
   - **Numero intero / Decimale** — è uguale a, maggiore di, maggiore o uguale a, minore di, minore o uguale a.
   - **Data** — è uguale a, successiva a (maggiore di), precedente a (minore di).
   - **Sì/No** — è uguale a Sì o No.
   - **Scelta multipla** — è uguale a o contiene una delle scelte.

Puoi salvare qualsiasi ricerca su campi personalizzati come [Elenco](../people/lists.md). Gli elenchi sono query dinamiche, quindi un elenco costruito su *Controllo dei precedenti scade il è prima di oggi* ricontrolla ogni persona ogni volta che lo apri — senza alcuna manutenzione manuale.

## Mostrare un campo personalizzato come colonna

Per vedere i valori di un campo per tutti insieme, aggiungilo come colonna nella pagina **Persone**. Imposta **Visualizza come** su **Tabella**, fai clic sull'icona **Seleziona colonne** nell'intestazione della pagina, passa alla scheda **Personalizzati** e seleziona il campo. Il valore di ogni persona compare in una propria colonna accanto a quelle predefinite. Vedi [Mostrare i campi personalizzati come colonne](../people/searching-people.md#showing-custom-fields-as-columns).

## Esportare i campi personalizzati

Il pulsante **Esporta** nella pagina **Persone** include i tuoi campi personalizzati. Il file `people.csv` ottiene una colonna per ogni campo, posizionata dopo le colonne standard e intestata con il nome del campo. Le date sono scritte in formato breve, le risposte Sì/No come *Sì* o *No*, e le risposte a Scelta multipla come l'etichetta dell'opzione. Vedi [Esportare dalla pagina Persone](../people/exporting-data.md#exporting-from-the-people-page).

## Impostare un campo personalizzato da un flusso di lavoro

Un passaggio di un [flusso di lavoro](../serving/workflows.md) può compilare un campo personalizzato per te. Aggiungi un'azione **Imposta campo** al passaggio, scegli il campo in **Campi personalizzati** e seleziona il valore. Il campo del valore corrisponde al tipo del campo, quindi un campo Sì/No offre **Sì** e **No**, e un campo a Scelta multipla offre le sue opzioni. Vedi [Impostare un campo](../serving/workflows.md#setting-a-field).

Se elimini un campo personalizzato usato da un'azione **Imposta campo**, quell'azione smette di impostare qualsiasi cosa. L'editor del passaggio lo segnala con *Questo campo personalizzato non esiste più, quindi non verrà impostato nulla. Scegli un altro campo.*

## Cosa succede durante l'unione

Quando [unisci due schede persona](../people/adding-people.md), i valori dei campi personalizzati vengono trasferiti automaticamente. La persona che conservi mantiene i propri valori; per ogni campo in cui solo la persona rimossa aveva un valore, quel valore viene copiato così che nulla vada perso.

## Articoli correlati

- [Cercare persone](../people/searching-people.md) — ricerca avanzata, inclusa la categoria Campi personalizzati, e mostrare i campi personalizzati come colonne
- [Elenchi salvati](../people/lists.md) — salva una ricerca su campi personalizzati ed eseguila di nuovo in tempo reale
- [Personalizzazioni](./customizations.md) — scrivi il pacchetto che definisce e colloca i tuoi campi
- [Ruoli e permessi](./roles-permissions.md) — chi può definire i campi e modificare i valori
- [Creare moduli](../forms/creating-forms.md) — per la raccolta di dati su più domande, dove un modulo completo si adatta meglio di singoli campi

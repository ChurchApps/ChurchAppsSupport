---
title: "Campi personalizzati"
description: "Registra dettagli aggiuntivi sulle persone in B1 Admin, come la scadenza del controllo dei precedenti o la taglia della maglietta, con campi personalizzati definiti in un pacchetto di personalizzazione, poi cerca e filtra per essi."
---

# Campi personalizzati

<div class="article-intro">

I **Campi personalizzati** ti permettono di registrare informazioni proprie su ogni scheda persona — cose per cui B1 non ha un campo integrato, come la data di scadenza del controllo dei precedenti, la taglia della maglietta o lo stato del corso di battesimo. Definisci i campi delle persone in un [pacchetto di personalizzazione](./customizations.md), compila un valore nel profilo di ogni persona e cerca o crea elenchi in base ad essi. Questo sostituisce la vecchia soluzione alternativa di creare un modulo per le persone solo per conservare un singolo dato personalizzato.

</div>

## Video di formazione {#training-video}

<YouTube id="yUfDEbp2HQ4" title="Campi personalizzati, modifica in blocco ed esportazione in B1" next="Creare gruppi e aggiungere membri in B1" nextUrl="/docs/b1-admin/groups/creating-groups" />

:::info Campi personalizzati spostati in Personalizzazioni
B1 Admin non ha più una sezione separata **Campi personalizzati** nelle Impostazioni, quindi il video mostra una schermata più vecchia. I campi delle persone ora si definiscono nella sezione **Personalizzazioni**, allo stesso modo dei campi di gruppi, fondi, donazioni e altri record. I campi che la tua chiesa aveva creato nella vecchia schermata sono stati trasferiti per te, con i loro valori, in un pacchetto chiamato **Campi personalizzati delle persone**. I vecchi link a **/settings/custom-fields** aprono la sezione Personalizzazioni.
:::

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Modifica impostazioni chiesa** per aprire la pagina Impostazioni, pubblicare i pacchetti di personalizzazione e salvare l'elenco dei Titoli. Compilare i valori di una persona richiede l'autorizzazione di modifica **Persone**, e chi ha l'autorizzazione di visualizzazione Persone può vedere i valori. Vedi [Ruoli e autorizzazioni](./roles-permissions.md).
- Prima di iniziare, decidi cosa vuoi registrare e quale tipo si adatta meglio (testo, numero, data, sì/no o elenco di scelta).

</div>

## Aprire le personalizzazioni {#opening-customizations}

In B1 Admin, apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), scegli **Impostazioni > Impostazioni** e fai clic su **Personalizzazioni** nell'elenco a sinistra per scorrere fino a quella sezione. Elenca i pacchetti di personalizzazione della tua chiesa, con la versione di ciascuno, un interruttore **Abilitato** e i pulsanti per modificarlo, vederne la cronologia, scaricarlo o eliminarlo. Sotto l'elenco si trovano la scheda **Titoli** e l'interruttore **Modalità sicura**.

## Titoli {#titles}

La scheda **Titoli** nella sezione Personalizzazioni elenca i titoli offerti nella casella **Titolo** quando si aggiunge o si modifica una persona, in B1 Admin e nell'app B1 (l'editor del profilo e il modulo di registrazione degli ospiti). L'elenco parte con Mr, Mrs, Miss, Ms, Dr, Prof, Rev e Pastor.

1. Digita un titolo in **Nuovo titolo** (fino a 10 caratteri), ad esempio *Diacono* o *Anziano*, e fai clic su **Aggiungi titolo**.
2. Per togliere un titolo dall'elenco, fai clic sulla **×** della sua etichetta.
3. Fai clic su **Salva**. Un messaggio *Titoli salvati.* conferma la modifica. Se aggiungi un titolo già presente nell'elenco, compare *Questo titolo è già nell'elenco.*

:::tip
La casella Titolo accetta ancora la digitazione libera, quindi lo staff e i membri possono inserire un titolo che non è nell'elenco. Rimuovere un titolo dall'elenco non modifica le persone che già lo hanno.
:::

## Aggiungere o modificare un campo {#adding-or-changing-a-field}

I campi delle persone si trovano nel JSON di un pacchetto, sotto `objects.person.fields`. Ogni campo ha una `key` permanente, una `label` (il nome che vede lo staff) e un `type`:

| Tipo | Cosa contiene | Vecchio tipo in Campi personalizzati |
|---|---|---|
| `text` | Testo breve a formato libero | Casella di testo |
| `number` | Un numero intero | Numero intero |
| `decimal` | Un numero che può includere decimali | Decimale |
| `date` | Una data del calendario | Data |
| `boolean` | Una risposta sì o no | Sì/No |
| `select` | Un elenco di scelta (le opzioni vanno in `choices`) | Scelta multipla |

Dichiarare un campo serve solo a crearlo. Il pacchetto deve anche collocarlo dove viene mostrato (ad esempio i dettagli accanto ai recapiti della persona) e dove viene modificato (il modulo **Modifica** della persona). [Personalizzazioni](./customizations.md) spiega come, con esempi completi da copiare.

Per aggiungere un campo a quelli trasferiti dalla vecchia schermata:

1. Nella sezione Personalizzazioni, fai clic sul pulsante **Modifica JSON** (matita) del pacchetto **Campi personalizzati delle persone**. Se la tua chiesa non ha mai avuto campi personalizzati, fai clic su **Aggiungi pacchetto** e parti da un pacchetto di partenza o da uno degli esempi.
2. Aggiungi il campo a `objects.person.fields`, poi aggiungilo allo slot `identity.details` di `person.overview` e allo slot `custom.sections` di `person.edit`, nello stesso modo in cui sono elencati lì i campi esistenti.
3. Correggi gli errori che mostra l'editor (ciascuno indica il punto esatto del JSON), poi fai clic su **Pubblica**. Un messaggio conferma la nuova versione.

Per rinominare un campo, cambia la sua `label`, non la sua `key`: i valori vengono memorizzati per chiave, quindi una nuova chiave parte vuota.

:::tip
Non devi scrivere tu il JSON. Usa **Scarica .json** sul pacchetto, dai il file e la pagina [Personalizzazioni](./customizations.md) a un assistente AI e descrivi il campo che vuoi. Incolla la sua risposta nell'editor, che la verifica prima che venga pubblicato qualcosa.
:::

## Rimuovere un campo {#removing-a-field}

Elimina il campo dal pacchetto (insieme ai punti in cui viene mostrato) e pubblica. Il campo viene archiviato: scompare da profili, moduli e ricerca, ma i suoi valori memorizzati vengono conservati. Eliminare un intero pacchetto funziona allo stesso modo: i campi definiti solo da quel pacchetto vengono archiviati e i loro valori conservati. Ogni pacchetto conserva la cronologia delle versioni, quindi **Cronologia / Ripristino** riporta una versione precedente.

## Compilare i valori di una persona {#filling-in-values-on-a-person}

Ogni campo compare dove il suo pacchetto lo colloca. I campi trasferiti dalla vecchia schermata Campi personalizzati stanno insieme ai dati integrati nella scheda di ogni persona.

1. Apri la scheda di una persona in **Persone**.
2. Fai clic sul pulsante **Modifica** a sinistra del profilo, sotto i recapiti della persona.
3. Scorri fino in fondo al modulo di modifica e inserisci un valore per ciascun campo. Ogni campo mostra il controllo corrispondente al suo tipo — un selettore di date per i campi data, una scelta sì/no per i campi sì/no, un elenco di scelta per i campi a scelta multipla, e così via.
4. Fai clic su **Salva**. I valori dei tuoi campi personalizzati vengono salvati insieme al resto dei dati della persona.

Tornando al profilo, ogni campo che ha un valore compare sotto i recapiti della persona. I campi lasciati vuoti restano nascosti.

:::tip
Il caso d'uso classico è la sicurezza dei volontari: crea un campo **data** chiamato *Controllo precedenti in scadenza*, registra la data di ciascun volontario, poi crea una [Lista salvata](../people/lists.md) che segnali chiunque abbia una data già superata.
:::

## Cercare e creare elenchi sui campi personalizzati {#searching-and-building-lists-on-custom-fields}

I campi personalizzati sono completamente ricercabili:

1. Nella pagina **Persone**, apri la [Ricerca avanzata](../people/searching-people.md).
2. Espandi la categoria **Campi personalizzati**.
3. Seleziona il campo su cui vuoi filtrare, scegli un operatore e inserisci un valore. Gli operatori proposti corrispondono al tipo del campo:
   - **Casella di testo** — contiene, è uguale a, inizia con, finisce con.
   - **Numero intero / Decimale** — è uguale a, maggiore di, maggiore o uguale a, minore di, minore o uguale a.
   - **Data** — è uguale a, successiva a (maggiore di), precedente a (minore di).
   - **Sì/No** — è uguale a Sì o No.
   - **Scelta multipla** — è uguale a una delle scelte o la contiene.

Puoi salvare qualsiasi ricerca su un campo personalizzato come [Elenco](../people/lists.md). Gli elenchi sono query in tempo reale, quindi un elenco creato su *Controllo precedenti in scadenza è prima di oggi* ricontrolla ogni persona ogni volta che lo apri — senza alcuna manutenzione manuale.

## Mostrare un campo personalizzato come colonna {#showing-a-custom-field-as-a-column}

Per vedere i valori di un campo per tutti insieme, aggiungilo come colonna nella pagina **Persone**. Imposta **Visualizza come** su **Tabella**, fai clic sull'icona **Seleziona colonne** nell'intestazione della pagina, passa alla scheda **Personalizzati** e seleziona il campo. Il valore di ogni persona compare nella propria colonna accanto a quelle integrate. Vedi [Mostrare i campi personalizzati come colonne](../people/searching-people.md#showing-custom-fields-as-columns).

## Esportare i campi personalizzati {#exporting-custom-fields}

Il pulsante **Esporta** nella pagina **Persone** include i tuoi campi personalizzati. Il file `people.csv` riceve una colonna per ogni campo, collocata dopo le colonne standard e intestata con il nome del campo. Le date vengono scritte in formato breve, le risposte Sì/No come *Sì* o *No*, e le risposte a scelta multipla con l'etichetta dell'opzione. Vedi [Esportare dalla pagina Persone](../people/exporting-data.md#exporting-from-the-people-page).

## Impostare un campo personalizzato da un flusso di lavoro {#setting-a-custom-field-from-a-workflow}

Un passaggio di un [flusso di lavoro](../serving/workflows.md) può compilare un campo personalizzato al posto tuo. Aggiungi al passaggio un'azione **Imposta campo**, scegli il campo in **Campi personalizzati** e seleziona il valore. La casella del valore corrisponde al tipo di campo: un campo Sì/No offre **Sì** e **No**, e un campo a scelta multipla offre le sue opzioni. Vedi [Impostare un campo](../serving/workflows.md#setting-a-field).

Se elimini un campo personalizzato usato da un'azione **Imposta campo**, quell'azione smette di impostare qualsiasi valore. L'editor del passaggio lo segnala con *Questo campo personalizzato non esiste più, quindi non verrà impostato nulla. Scegli un altro campo.*

## Cosa succede durante l'unione {#what-happens-on-merge}

Quando [unisci due schede persona](../people/adding-people.md), i valori dei campi personalizzati vengono riportati automaticamente. La persona che conservi mantiene i propri valori; per ogni campo in cui aveva un valore solo la persona eliminata, quel valore viene copiato, così nulla va perso.

## Articoli correlati {#related-articles}

- [Cercare persone](../people/searching-people.md) — ricerca avanzata, inclusa la categoria Campi personalizzati, e visualizzazione dei campi personalizzati come colonne
- [Elenchi salvati](../people/lists.md) — salva una ricerca su un campo personalizzato e rieseguila in tempo reale
- [Personalizzazioni](./customizations.md) — scrivi il pacchetto che definisce e colloca i tuoi campi
- [Ruoli e autorizzazioni](./roles-permissions.md) — chi può definire i campi e modificare i valori
- [Creare moduli](../forms/creating-forms.md) — per la raccolta di dati con più domande, quando un intero modulo è più adatto di singoli campi

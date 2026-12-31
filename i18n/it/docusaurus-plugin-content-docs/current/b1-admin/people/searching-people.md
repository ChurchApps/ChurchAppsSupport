---
title: "Cercare persone"
description: "Cerca nell'elenco delle persone di B1 Admin per nome, ordina e scegli le colonne nella vista tabella, crea filtri con la Ricerca avanzata ed esporta i risultati in CSV."
---

# Cercare persone

<div class="article-intro">

La pagina **Persone** mostra l'elenco della tua chiesa come una lista ricercabile di nuclei familiari, oppure come una tabella ordinabile di singole persone. Puoi trovare rapidamente chiunque nella tua comunità, personalizzare le informazioni visualizzate ed esportare i risultati. Una ricerca efficiente è essenziale per le attività quotidiane di amministrazione della chiesa, come il follow-up con i visitatori, la preparazione di elenchi di contatti e la gestione delle schede dei membri.

</div>

## Video tutorial

<YouTube id="-hl-gpqbYLk" title="Searching People and Building Lists in B1" next="Custom Fields, Bulk Editing, and Exporting in B1" nextUrl="/docs/b1-admin/settings/custom-fields" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve un account B1 Admin attivo con il permesso di visualizzare le persone. Vedi [Ruoli e permessi](roles-permissions.md) se non sei sicuro del tuo livello di accesso.
- L'elenco della tua chiesa dovrebbe contenere delle persone. Se non hai ancora aggiunto nessuno, vedi [Aggiungere persone](adding-people.md) o [Importare dati](importing-data.md).

</div>

## Nuclei familiari e viste tabella

La pagina Persone elenca la tua comunità per **nucleo familiare**, in ordine alfabetico. Ogni riga mostra le foto del nucleo, il suo nome (ad esempio "La famiglia Rossi") e i nomi di tutti i suoi membri. Clicca su un nucleo per aprire la scheda del capofamiglia, oppure clicca sul nome di un membro per aprire la scheda di quella persona. Un conteggio sopra l'elenco mostra quanti nuclei e quante persone sono visualizzati.

Usa il selettore **Visualizza come** sopra l'elenco per passare da **Nuclei familiari** a **Tabella**. La vista **Tabella** elenca una persona per riga ed è dove puoi ordinare e scegliere le colonne (vedi sotto). B1 ricorda la tua scelta su questo dispositivo.

Nella vista **Tabella**, lo stato di membro di ogni persona compare sotto il suo nome, e ciascuno dei sette stati ha un proprio colore, lo stesso usato nella scheda della persona. Chi ha il ruolo nel nucleo impostato su **Figlio** mostra anche un'etichetta **Figlio** accanto allo stato. Per indicare che qualcuno è un figlio, imposta il suo ruolo nel [pannello del nucleo](./adding-people.md#managing-households) sulla sua scheda.

Per impostazione predefinita la pagina carica la prima parte del tuo elenco. Se hai più persone, clicca su **Mostra tutti i membri** sotto l'elenco per caricarle tutte.

### Persone inattive e decedute

Le persone con stato di membro **Inattivo** o **Deceduto** non compaiono per impostazione predefinita nella pagina Persone, così l'elenco mostra le persone con cui stai lavorando oggi. Per vederle, attiva **Includi inattivi e deceduti** accanto al selettore **Visualizza come**. B1 ricorda questa impostazione su questo dispositivo.

Quando una ricerca esclude persone inattive o decedute che corrispondono, sopra i risultati compare una riga che lo indica, ad esempio **3 persone inattive o decedute corrispondono anche**. Clicca su **Mostra** per includerle. Una ricerca o un elenco salvato che filtra per lo stato di membro stesso, come un elenco **Inattivi**, mostra sempre gli stati che richiede.

## Ricerca rapida

La casella **Trova un nucleo o una persona** in cima alla pagina Persone ti permette di trovare i membri in tempo reale:

1. Clicca sulla **casella di ricerca** in cima alla pagina Persone.
2. Inizia a digitare un nome.
3. I risultati si filtrano automaticamente mentre digiti (c'è un breve ritardo di circa mezzo secondo, così la ricerca non parte a ogni tasto premuto).
4. L'elenco sotto si aggiorna mostrando solo i risultati corrispondenti.

Clicca su **Cancella** (sotto la casella di ricerca) per reimpostare la ricerca e mostrare di nuovo l'intero elenco.

:::tip
Non serve premere Invio. La ricerca parte automaticamente quando smetti di digitare.
:::

## Ordinare i risultati

Nella vista **Tabella**, le persone sono elencate per cognome, poi per nome. Puoi ordinare l'elenco in modo diverso cliccando su qualsiasi intestazione di colonna:

1. Clicca su un'**intestazione di colonna** (ad esempio **Nome** o **Email**) per ordinare per quella colonna.
2. Clicca di nuovo sulla stessa intestazione per invertire l'ordine.

Il primo clic ordina la colonna in modo crescente (dalla A alla Z, dal più giovane al più anziano, data più vecchia prima), e la freccia accanto all'intestazione indica la direzione. Le persone senza un valore in quella colonna vengono sempre elencate per ultime. Questo rende semplice trovare le persone in ordine alfabetico, per età o per qualsiasi altra colonna visibile. B1 ricorda l'ordinamento su questo dispositivo, quindi la tabella resta ordinata allo stesso modo dopo aver ricaricato la pagina o essere tornato più tardi.

## Personalizzare le colonne {#customizing-columns}

Non tutte le informazioni devono essere visibili contemporaneamente. Puoi scegliere quali colonne compaiono nella tabella:

1. Clicca sull'icona **Seleziona colonne** nell'intestazione della pagina Persone. (Le colonne si applicano alla vista **Tabella**, quindi selezionare una colonna passa anche la pagina alla vista **Tabella**.)
2. Seleziona o deseleziona le colonne per mostrarle o nasconderle. La scheda **Standard** offre:
   - **Foto** e **Nome visualizzato** (mostrati per impostazione predefinita)
   - **Cognome**, **Nome** e **Secondo nome**
   - **Indirizzo**, **Città**, **Stato/Provincia** e **CAP**
   - **Email principale** e **Telefono principale** (il cellulare, oppure il telefono di casa o del lavoro quando non c'è il cellulare)
   - **Data di nascita**, **Compleanno (senza anno)** ed **Età**
   - **Genere**, **Classe**, **Scuola**, **Stato di membro**, **Numero donatore**, **Campus**, **Stato civile** e **Anniversario**
   - **Note per il cartellino**
   - **Data di aggiunta** — quando è stata creata la scheda della persona
   - **Has Login**, **Login Email** e **Login Created** -- se la persona ha un account B1, l'email con cui accede e la data in cui ha creato l'account, che può essere precedente al giorno in cui è entrata nella tua chiesa (disponibile solo se puoi visualizzare le persone)
   - **Opzione eliminazione** — aggiunge un'icona di eliminazione a ogni riga (disponibile solo se puoi modificare le persone)
   Il **Numero donatore** è deselezionato per impostazione predefinita. Attivalo se la tua chiesa numera i suoi donatori, e clicca sulla sua intestazione per ordinare per quella colonna.
3. La tabella si aggiorna subito in base alle tue selezioni. Clicca su **Fatto** (oppure **Chiudi**) per chiudere la finestra **Seleziona colonne**. B1 ricorda le tue colonne su questo dispositivo.

### Mostrare i campi personalizzati come colonne {#showing-custom-fields-as-columns}

Il selettore colonne ha due schede: **Standard** contiene le colonne integrate elencate sopra, e **Personalizzate** contiene i [Campi personalizzati](../settings/custom-fields.md) della tua chiesa insieme alle domande di tutti i moduli per le persone. Seleziona un campo personalizzato nella scheda **Personalizzate** per aggiungerlo come colonna, e il valore di ciascuna persona per quel campo compare nella tabella. I valori vengono mostrati allo stesso modo che nella scheda della persona: i campi Sì/No mostrano *Sì* o *No*, i campi a scelta multipla mostrano l'etichetta dell'opzione, e le date vengono mostrate in formato breve. Le persone senza un valore per il campo mostrano una cella vuota.

## Esportare i risultati di ricerca

Puoi scaricare i risultati della ricerca corrente come file CSV in qualsiasi momento:

1. Applica la ricerca o i filtri che desideri.
2. Clicca sul pulsante **Esporta** nell'intestazione della pagina Persone.
3. Un file CSV viene scaricato sul tuo computer, pronto da aprire in Excel, Fogli Google o qualsiasi altro foglio di calcolo.

Per maggiori dettagli sull'esportazione, vedi [Esportare dati](./exporting-data.md).

:::tip
Per interrogazioni più avanzate, come trovare tutti quelli che non sono venuti negli ultimi tre mesi, prova la funzione [Ricerca AI](./ai-search.md), che ti permette di cercare usando domande in linguaggio naturale.
:::

## Ricerca avanzata {#advanced-search}

La Ricerca avanzata ti permette di creare filtri precisi combinando più condizioni. Aprila cliccando su **Avanzata** sotto la casella di ricerca nella pagina Persone, poi espandi una categoria e seleziona i campi su cui vuoi filtrare (puoi cliccare sul nome del campo oppure sulla sua casella), scegliendo un operatore e un valore per ciascuno. Le categorie includono **Nomi**, **Dati demografici** (con **Classe** e **Scuola**), **Recapiti**, **Appartenenza e gruppi** (stato di membro, campus, data di aggiunta, presenza di un account B1, appartenenza a un gruppo e categoria di gruppo), **Attività** (donazioni e presenze) e **Campi personalizzati**.

Non c'è un pulsante di ricerca: i risultati si aggiornano automaticamente circa mezzo secondo dopo che modifichi un filtro, e le persone devono corrispondere a tutti i filtri selezionati. I filtri attivi compaiono come chip sopra le categorie — clicca sulla **x** di un chip per rimuovere quel filtro, oppure su **Cancella tutto** per rimuoverli tutti. Clicca di nuovo su **Avanzata** per nascondere il pannello.

**Stato di membro** ti permette di sceglierne più d'uno alla volta. Scegli **è uno qualsiasi di** per trovare le persone con uno qualsiasi degli stati selezionati (ad esempio Membri e Frequentatori abituali insieme), oppure **non è nessuno di** per trovare tutti tranne quegli stati (ad esempio tutti quelli che non sono Visitatori). **Classe** funziona allo stesso modo, con **è uno qualsiasi di** / **non è nessuno di** e un elenco di classi; **Scuola** è un filtro di testo.

**Categoria di gruppo** (in **Appartenenza e gruppi**, subito dopo **Membro di gruppo**) trova tutti quelli che fanno parte di un gruppo di una categoria. Scegli una categoria, come Gruppi familiari, con **è membro di**, oppure usa **non è membro di** per trovare le persone che non appartengono a nessuno di quei gruppi. Compare solo se puoi vedere i membri dei gruppi e i gruppi della tua chiesa hanno delle categorie. I team di ministero non sono elencati come categorie.

**Mese di nascita** e **Mese dell'anniversario** includono l'opzione **Questo mese**. Un [elenco salvato](./lists.md) che la usa segue sempre il calendario, quindi un elenco "Compleanni di questo mese" mostra i compleanni di dicembre a dicembre senza bisogno di modificarlo.

Per trovare le persone nuove, apri **Appartenenza e gruppi** e seleziona **Data di aggiunta**. Parte da **negli ultimi N giorni** con 30 già inserito, così puoi trovare tutti quelli aggiunti nell'ultimo mese con un solo clic; cambia il numero di giorni, oppure passa a *uguale a / dopo / prima di* per scegliere una data. **Data di nascita** e **Anniversario** offrono anch'essi **negli ultimi N giorni**. La Data di aggiunta viene registrata solo per le persone create dalla fine di ottobre 2026; le persone aggiunte in precedenza non hanno una data, quindi questo filtro non le trova.

**Has Login** (sotto **Appartenenza e gruppi**) trova le persone che hanno un account B1 (**Sì**) oppure che non ce l'hanno ancora (**No**). Salva la ricerca **No** come [Lista](./lists.md) per tenere traccia di chi deve ancora ricevere un invito. Appare solo se puoi visualizzare le persone.

### Trovare le persone che non hanno donato

In **Attività**, seleziona **Donazioni dei membri** e clicca su **Configura**. Nella casella **Tipo**, scegli:

- **ha donato (in generale)** oppure **ha donato a** (scegli un **Fondo**) per trovare i donatori, oppure
- **non ha donato (in generale)** oppure **non ha donato a** (scegli un **Fondo**) per trovare le persone senza donazioni nell'intervallo.

Imposta le date **Da** e **A** e clicca su **Salva**. Il chip del filtro riporta *Non ha donato: ...* per le scelte "non ha". Puoi salvarlo come [Elenco](./lists.md) attivo, ad esempio "Frequentatori abituali che non hanno donato quest'anno". **Donazioni dei membri** compare solo per il personale che può visualizzare le donazioni.

La categoria **Campi personalizzati** elenca i [Campi personalizzati](../settings/custom-fields.md) della tua chiesa — i campi persona che la tua chiesa definisce in un [pacchetto di personalizzazione](../settings/customizations.md) per tracciare le proprie informazioni (come una data di scadenza della verifica dei precedenti penali). Gli operatori proposti corrispondono al tipo di ciascun campo: i campi di testo supportano *contiene / è uguale a / inizia con / finisce con*, i campi numerici supportano gli operatori di confronto, i campi data supportano *è uguale a / dopo / prima di*, e i campi Sì/No e a scelta multipla ti permettono di scegliere un valore. Qualsiasi campo su cui puoi filtrare qui può essere salvato come [Elenco](./lists.md) attivo.

## Possibili duplicati {#possible-duplicates}

Il personale che può modificare le persone vede un pulsante **Possibili duplicati** nella riga degli elenchi salvati, accanto a **Tutti**. Cliccalo per vedere le coppie di record che potrebbero essere la stessa persona. B1 elenca due persone come possibili duplicati quando hanno lo stesso nome e la stessa email o lo stesso telefono, oppure lo stesso nome, cognome e data di nascita. (Un telefono o un'email di casa condivisi non bastano da soli, quindi coniugi e figli non vengono elencati.)

Ogni coppia mostra il nome, l'email, il telefono, la data di nascita di entrambe le persone e la data in cui sono state **aggiunte**, più ciò su cui corrispondono (ad esempio *Stessa email, telefono*). Clicca su un nome per aprire la scheda di quella persona.

1. Clicca su **Unisci** accanto a una coppia.
2. La finestra di unione si apre con il record aggiunto per primo impostato come quello da conservare (se uno della coppia è il tuo record, viene invece conservato il tuo).
3. Risolvi i campi in cui i due record differiscono, poi clicca su **Conferma**.

L'unione sposta tutto dall'altro record su quello che conservi. L'elenco si ricarica al termine dell'unione. Se non vengono trovate coppie, la pagina dice "Nessun possibile duplicato trovato". Clicca su **Tutti** per tornare al tuo elenco.

:::tip
Dopo una grande [importazione](./importing-data.md), controlla i **Possibili duplicati** per individuare le persone entrate due volte. Per evitare nuovi duplicati mentre vengono aggiunti, vedi [Avvisi di duplicato](./adding-people.md#duplicate-warnings).
:::

## Salvare le ricerche come elenchi

Dopo una ricerca che restituisce almeno una persona, nell'intestazione della pagina Persone compare il pulsante **Salva come elenco** (per il personale che può modificare le persone). Cliccalo per memorizzare la tua query corrente con un nome e una categoria facoltativa, così potrai riaprirla all'istante nelle sessioni future. Vedi [Elenchi salvati](./lists.md) per tutti i dettagli.

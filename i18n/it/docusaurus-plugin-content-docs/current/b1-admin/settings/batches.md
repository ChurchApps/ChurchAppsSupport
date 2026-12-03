---
title: "Lotti"
description: "Rivedi le importazioni in blocco e le azioni in blocco sulle persone eseguite in B1 Admin, vedi quali record ha toccato ciascuna e annulla un lotto entro 30 giorni."
---

# Lotti

<div class="article-intro">

Ogni modifica in blocco in B1 Admin viene registrata come **lotto**: un'importazione dallo strumento B1 Transfer, un aggiornamento o un'eliminazione in blocco di persone, oppure l'aggiunta e la rimozione di molti membri di un gruppo in una volta. La pagina **Lotti** li elenca, mostra esattamente quali record ha toccato ciascuno e ti permette di annullare un lotto andato storto, riportando i record interessati com'erano prima.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve il permesso **Modifica impostazioni della chiesa** (nella sezione **Contenuti** dei permessi di un ruolo). Apre il menu **Impostazioni**, incluso **Lotti**. Vedi [Ruoli e autorizzazioni](./roles-permissions.md).
- Non si tratta dei lotti di donazioni. I lotti di offerte e depositi si trovano in **Donazioni > Lotti**; vedi [Lotti di donazioni](../donations/batches.md).

</div>

## Aprire la pagina Lotti

1. Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin) ed espandi **Impostazioni**.
2. Fai clic su **Lotti**. Puoi anche andarci direttamente all'indirizzo **/settings/batches**, oppure scrivere "lotti" o "modifiche in blocco" nella ricerca del menu Jump.

La pagina si intitola **Lotti** con il sottotitolo *Rivedi e annulla importazioni e azioni in blocco*. Elenca i 500 lotti più recenti, dal più recente. Finché non è stata eseguita un'azione o un'importazione in blocco, mostra **Nessun lotto trovato**.

## Cosa crea un lotto

| Dove | Cosa hai fatto | Etichetta del lotto | Origine |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Hai importato persone, gruppi, donazioni, presenze o moduli nel tuo **Database B1** | *Importazione da `<origine>` `<data>`* (ad esempio, *Importazione da Breeze 24/11/2026*) | `import` |
| [Azioni in blocco sulle persone](../people/bulk-editing.md) | **Imposta stato di membership**, **Imposta stato civile**, **Imposta genere**, **Imposta esclusione dall'anagrafe** oppure **Imposta sede** | *Aggiornamento in blocco di N persone* | `bulk-update` |
| [Azioni in blocco sulle persone](../people/bulk-editing.md) | **Elimina** le persone selezionate | *Eliminazione in blocco di N persone* | `bulk-delete` |
| [Azioni in blocco sulle persone](../people/bulk-editing.md) | **Aggiungi al gruppo** | *Aggiunta di N membri del gruppo* | `bulk-add` |
| [Azioni in blocco sulle persone](../people/bulk-editing.md) | **Rimuovi dal gruppo** | *Rimozione di N membri del gruppo* | `bulk-remove` |

**Imposta campo personalizzato** e **Aggiungi a flusso di lavoro** in blocco non creano un lotto, e nemmeno le modifiche che fai a un singolo record alla volta. Queste compaiono nel [Registro di controllo](../reports/audit-log.md) come normali voci.

:::info
Un'importazione viene registrata come lotto solo se lo strumento di trasferimento riesce a raggiungere B1 all'inizio dell'importazione. Se non ci riesce, l'importazione viene comunque eseguita, ma non compare qui e non può essere annullata da questa pagina.
:::

## Leggere l'elenco

Ogni riga mostra:

- **Etichetta** -- cosa ha fatto il lotto, come elencato sopra.
- **Origine** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add` oppure `bulk-remove`.
- **Stato** -- **aperto** mentre l'azione è in corso, **completato** quando è terminata, **annullato** dopo un annullamento riuscito, **parziale** quando un annullamento ha ripristinato alcuni record ma ne ha saltati o non ne ha ripristinati altri, oppure **non riuscito**.
- **Elementi** -- quanti record ha toccato il lotto.
- **Creato** -- la data e l'ora in cui è stato eseguito.
- **Creatore** -- l'ID dell'account utente che lo ha eseguito.
- **Azioni** -- **Visualizza risultati**, e **Annulla** per i lotti con stato **completato**.

## Vedere cosa ha modificato un lotto

Fai clic su **Visualizza risultati** in una riga. La finestra **Risultati del lotto** elenca ogni voce di registro scritta dal lotto, una riga per record, con **Data**, **Azione** (come *Persona salvata* o *Membro del gruppo eliminato*), **Tipo di entità** e **ID entità**. Se il lotto non ha scritto nulla, la finestra mostra **Nessun record in questo lotto**. Fai clic su **Chiudi** quando hai finito.

Per vedere i valori precedenti e quelli nuovi di uno di questi record, apri il [Registro di controllo](../reports/audit-log.md) ed espandi la voce corrispondente.

## Annullare un lotto

L'annullamento riporta ogni record toccato dal lotto com'era subito prima dell'esecuzione: i record creati dal lotto vengono eliminati, quelli modificati recuperano i valori precedenti, e quelli eliminati vengono ripristinati.

1. Sulla riga del lotto, fai clic su **Annulla**. È offerto solo per i lotti con stato **completato**, e solo entro **30 giorni** dall'esecuzione del lotto.
2. Leggi l'avviso: *I record modificati dopo la creazione di questo lotto verranno saltati. Non è possibile tornare indietro.* La finestra chiede poi *Annullare il lotto "`<etichetta>`"? Questo riporterà i record interessati allo stato che avevano prima del lotto.*
3. Fai clic su **Annulla**. Il pulsante mostra **Annullamento in corso...** mentre lavora; lascia la finestra aperta finché non termina.

Al termine, la finestra riporta cosa è successo:

- **Ripristinati N record.** -- mostrato in verde quando tutto è stato riportato indietro, oppure in ambra quando qualcosa è stato saltato o non è riuscito.
- **Saltati (N)** -- record che qualcuno ha modificato dopo l'esecuzione del lotto. B1 li lascia stare, così l'annullamento non sovrascrive la modifica più recente. Ciascuno è elencato per tipo di entità e ID, così puoi verificarlo a mano.
- **Non riusciti (N)** -- record che B1 non è riuscito a ripristinare, con il motivo. Le cause più comuni sono una voce di registro i cui dettagli erano troppo grandi per essere conservati (mostra *snapshot troncato*; il Registro di controllo le segna come *I dettagli sono stati troncati e questa voce non può essere annullata*) oppure un tipo di record che non può essere riportato indietro.

Fai clic su **Chiudi**. Lo stato del lotto diventa **annullato** quando tutto è stato ripristinato, oppure **parziale** quando qualcosa è stato saltato o non è riuscito. Ogni record ripristinato riceve inoltre una propria voce *annullato* nel Registro di controllo, così anche l'annullamento è tracciabile.

:::warning
L'annullamento è a sua volta definitivo: non esiste un "ripeti". Usa prima **Visualizza risultati** per confermare che il lotto sia quello giusto, e ricorda che un record che qualcuno ha toccato dopo il lotto viene saltato invece che ripristinato.
:::

:::tip
Dopo una grande importazione andata male (persone duplicate, stato di membership sbagliato, una colonna associata male), annulla qui il lotto di importazione, correggi il file di origine ed esegui di nuovo l'importazione, invece di eliminare le persone a mano. Per le persone entrate due volte da importazioni separate, usa invece [Possibili duplicati](../people/searching-people.md#possible-duplicates).
:::

## Articoli correlati

- [Registro di controllo](../reports/audit-log.md) -- la cronologia completa delle modifiche da cui provengono le voci di ogni lotto
- [Modifica in blocco delle persone](../people/bulk-editing.md) -- le azioni che creano lotti di aggiornamento, eliminazione, aggiunta e rimozione in blocco
- [Importare dati](../people/importing-data.md) -- le importazioni B1 Transfer che creano lotti di importazione
- [Lotti di donazioni](../donations/batches.md) -- i lotti di offerte nelle Donazioni, che sono un'altra cosa

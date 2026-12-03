---
title: "Donazioni"
description: "Registra, organizza e rendiconta le donazioni della chiesa in B1 Admin, dai lotti, fondi e campagne fino alle ricevute di fine anno e ai regali online."
---

# Donazioni

<div class="article-intro">

La sezione Donazioni di B1 Admin ti offre tutto ciò che serve per gestire le donazioni della tua chiesa. Dalla registrazione delle offerte settimanali alla generazione delle ricevute fiscali di fine anno, tutti gli strumenti per le donazioni sono organizzati in un unico posto, così puoi tenere sotto controllo le finanze della tua chiesa.

</div>

## Sotto-sezioni {#sub-sections}

Nella sezione Donazioni troverai le seguenti pagine:

### Riepilogo {#summary}

La pagina **Riepilogo** ti offre una panoramica visiva di tutta l'attività di donazione. Mostra grafici e report filtrati, così puoi vedere rapidamente gli andamenti delle donazioni nella tua chiesa. Vedi [Report sulle donazioni](donation-reports.md) per maggiori dettagli sull'uso degli strumenti di riepilogo e report.

### Lotti {#batches}

**[Lotti](batches.md)** ti permettono di raggruppare le donazioni -- ad esempio tutti gli assegni e il contante raccolti durante l'offerta di una domenica. Ogni lotto tiene traccia del numero di donazioni e dell'importo totale per una riconciliazione semplice. Una volta contato un lotto, chi ha **Modifica donazioni** può chiuderlo così i volontari addetti al conteggio non possono più modificarlo. I volontari con il solo permesso **Inserisci donazioni** vedono i lotti aperti, li aprono e inseriscono offerte al loro interno, senza vedere i lotti chiusi né il resto della sezione Donazioni.

### Fondi {#funds}

**[Fondi](funds.md)** classificano le tue donazioni in base allo scopo. Esempi comuni sono il Fondo generale, il Fondo edificio e le Missioni. Puoi contrassegnare ciascun fondo come fiscalmente deducibile oppure no.

### Campagne {#campaigns}

Le **[Campagne](campaigns.md)** monitorano una raccolta fondi verso un obiettivo, con gli impegni dei membri accanto alle offerte effettive al fondo della campagna.

### Ricevute di donazione {#giving-statements}

La pagina **[Ricevute di donazione](giving-statements.md)** genera le ricevute di donazione di fine anno per i tuoi donatori. Puoi scaricare i file CSV individuali oppure stampare tutte le ricevute in una sola volta.

### Donazioni fallite {#failed-gifts}

**[Donazioni fallite](failed-gifts.md)** elenca le donazioni online ricorrenti che il gateway di pagamento non è riuscito a riscuotere, con il donatore, l'importo, la data e il messaggio del gateway, e un pulsante **Riprova**. B1 ricorda al donatore via email finché la donazione non viene pagata.

### Importazione Stripe {#stripe-import}

Se accetti donazioni online tramite Stripe, lo strumento **[Importazione Stripe](stripe-import.md)** ti permette di importare quelle transazioni in B1 Admin, così tutto resta in un unico sistema.

## Donazioni nella scheda di una persona {#giving-on-a-persons-record}

Fuori dalla sezione Donazioni, ogni scheda persona in **Persone** ha una scheda **Donazioni** con le donazioni di quest'anno e una vista completa delle offerte: ogni donazione registrata, una **Ricevuta** stampabile per qualsiasi anno, un'esportazione **CSV**, e strumenti per donare a nome del donatore e gestire le sue donazioni ricorrenti e i metodi di pagamento salvati. Vedi [Donazioni nella scheda di una persona](person-giving.md).

## Donazioni online {#online-giving}

B1 Admin si integra con **Stripe**, **Kingdom Funding** e **Paystack** per accettare donazioni online. Una volta configurato, i membri possono donare dal tuo sito B1.church e quelle donazioni compaiono automaticamente nei tuoi registri. Vedi [Configurazione delle donazioni online](online-giving-setup.md) per iniziare, e il [Riferimento delle impostazioni donazioni](giving-settings.md) per sapere cosa fa ogni campo sotto **Impostazioni > Donazioni**.

## Chi può vedere cosa {#who-can-see-what}

L'accesso alla sezione Donazioni è controllato dai permessi **Donazioni** in [Ruoli e permessi](../settings/roles-permissions.md):

| Pagina o azione | Permesso richiesto |
|----------------|-------------------|
| Dashboard **Riepilogo**, elenco **Fondi**, **Campagne**, **Ricevute di donazione** | **Visualizza riepilogo donazioni** |
| Vista **Donatori inattivi**, le donazioni nella pagina Ricevute di donazione | **Visualizza donazioni** |
| Elenco **Lotti** | **Visualizza riepilogo donazioni**; **Inserisci donazioni** da solo vede solo i lotti aperti, senza i pulsanti **Stampa** o **Esporta** |
| Apertura di un lotto e vista delle sue offerte | **Visualizza donazioni**, oppure **Inserisci donazioni** mentre il lotto è aperto |
| Pagina di dettaglio di un fondo, **Link di donazione** di un fondo, stampa di una ricevuta, **Stampa** di tutti i lotti | **Visualizza donazioni** |
| Creare lotti e inserire donazioni nei lotti aperti | **Inserisci donazioni** (oppure **Modifica donazioni**) |
| Chiudere o riaprire un lotto, eliminare un lotto, modificare fondi e campagne, aggiungere impegni, rimborsare, **Registra una donazione**, donare a nome di un donatore | **Modifica donazioni** |
| Pagina **Donazioni fallite** | **Visualizza donazioni**; **Riprova** richiede **Modifica donazioni** |
| **Importazione Stripe** | **Modifica donazioni**, e il fornitore della chiesa deve essere Stripe |
| Donazioni nella scheda di una persona | **Visualizza donazioni**; **Registra una donazione** richiede **Modifica donazioni** |
| **Impostazioni > Donazioni** e **Privacy donazioni** | **Modifica impostazioni** |

Chi ha **Inserisci donazioni** ma non **Visualizza riepilogo donazioni** vede solo **Lotti** nella sezione **Donazioni** del menu, e solo i lotti ancora aperti.

:::tip
Se sei nuovo alle donazioni in B1 Admin, inizia [configurando i tuoi fondi](funds.md), poi [crea il tuo primo lotto](batches.md) e [registra le donazioni](recording-donations.md) al suo interno.
:::

## Prossimi passi {#next-steps}

- [Registrare le donazioni](recording-donations.md) -- inserisci le donazioni in un lotto
- [Donazioni nella scheda di una persona](person-giving.md) -- storico, ricevuta, donazioni ricorrenti e metodi di pagamento di un donatore
- [Lotti di donazioni](batches.md) -- organizza le donazioni in gruppi
- [Gestire i fondi](funds.md) -- configura e gestisci le categorie di donazione
- [Campagne e impegni](campaigns.md) -- monitora un obiettivo di raccolta fondi e gli impegni dei membri
- [Ricevute di donazione](giving-statements.md) -- genera le ricevute fiscali per i donatori
- [Configurazione delle donazioni online](online-giving-setup.md) -- collega Stripe, Kingdom Funding o Paystack
- [Riferimento delle impostazioni donazioni](giving-settings.md) -- ogni campo sotto Impostazioni > Donazioni
- [Donazioni ricorrenti non riuscite](failed-gifts.md) -- riprova gli addebiti ricorrenti rifiutati e ricontatta i donatori
- [Multi-valuta](multi-currency.md) -- donazioni e totali in più di una valuta
- [Importazione Stripe](stripe-import.md) -- importa le transazioni online
- [Report sulle donazioni](donation-reports.md) -- visualizza e filtra i riepiloghi delle donazioni

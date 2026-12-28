---
title: "Donazioni"
description: "Registra, organizza e genera report sulle offerte della chiesa in B1 Admin, dai lotti, fondi e campagne alle dichiarazioni annuali e alle donazioni online."
---

# Donazioni

<div class="article-intro">

La sezione Donazioni di B1 Admin offre tutto ciò che ti serve per gestire le offerte della tua chiesa. Dalla registrazione delle offerte settimanali alla generazione delle dichiarazioni fiscali annuali, tutti gli strumenti per le donazioni sono organizzati in un unico posto, così puoi tenere sotto controllo le finanze della chiesa.

</div>

## Sottosezioni

Nella sezione Donazioni troverai le seguenti pagine:

### Riepilogo

La pagina **Riepilogo** ti offre una panoramica visiva di tutte le attività di donazione. Mostra grafici e report filtrati, così puoi vedere rapidamente le tendenze delle donazioni nella tua chiesa. Vedi [Report sulle donazioni](donation-reports.md) per maggiori dettagli sull'uso del riepilogo e degli strumenti di report.

### Lotti

I **[Lotti](batches.md)** ti permettono di raggruppare le donazioni, ad esempio tutti gli assegni e il contante raccolti durante l'offertorio di una domenica. Ogni lotto tiene traccia del numero di donazioni e dell'importo totale, per una riconciliazione semplice. Una volta conteggiato un lotto, chi ha il permesso **Modifica donazioni** può chiuderlo, così i volontari addetti al conteggio non possono più modificarlo. I volontari con il solo permesso **Inserisci donazioni** vedono i lotti aperti, li aprono e vi inseriscono le offerte, senza vedere i lotti chiusi né il resto della sezione Donazioni.

### Fondi

I **[Fondi](funds.md)** classificano le donazioni in base allo scopo. Esempi comuni sono Fondo generale, Fondo per l'edificio e Missioni. Puoi contrassegnare ciascun fondo come detraibile o non detraibile dalle tasse.

### Campagne

Le **[Campagne](campaigns.md)** tengono traccia di una raccolta fondi verso un obiettivo, con le promesse di contributo dei membri affiancate alle offerte effettive versate al fondo della campagna.

### Dichiarazioni di donazione

La pagina **[Dichiarazioni di donazione](giving-statements.md)** genera le dichiarazioni annuali per i tuoi donatori. Puoi scaricare i singoli file CSV oppure stampare tutte le dichiarazioni in una volta.

### Donazioni non riuscite

Le **[Donazioni non riuscite](failed-gifts.md)** elenca le donazioni online ricorrenti che il gateway di pagamento non è riuscito a riscuotere, con il donatore, l'importo, la data e il messaggio del gateway, e un pulsante **Riprova**. B1 ricorda al donatore via email finché la donazione resta non pagata.

### Importa donazioni mancanti

Se accetti donazioni online tramite Stripe o Kingdom Funding, lo strumento **[Importa donazioni mancanti](stripe-import.md)** ti permette di recuperare le donazioni che il gateway ha ricevuto ma B1 Admin non ha mai registrato, così tutto è in un unico sistema.

## Donazioni nella scheda di una persona

Al di fuori della sezione Donazioni, ogni scheda persona in **Persone** ha una scheda **Donazioni** con le offerte di quest'anno e una vista completa delle donazioni dietro di essa: ogni dono registrato, una **Dichiarazione** stampabile per qualsiasi anno, un'esportazione **CSV** e strumenti per donare per conto del donatore e gestire le sue donazioni ricorrenti e i metodi di pagamento salvati. Vedi [Donazioni nella scheda di una persona](person-giving.md).

## Donazioni online

B1 Admin si integra con **Stripe**, **Kingdom Funding**, **Paystack** e **PawaPay** (denaro mobile) per accettare donazioni online. Una volta configurato, i membri possono donare tramite il tuo sito B1.church e quelle donazioni compaiono automaticamente nei tuoi registri. Vedi [Configurazione delle donazioni online](online-giving-setup.md) per iniziare, e il [Riferimento delle impostazioni di donazione](giving-settings.md) per sapere cosa contiene ogni campo sotto **Impostazioni > Donazioni**.

## Chi può vedere cosa {#who-can-see-what}

L'accesso alla sezione Donazioni è controllato dai permessi **Donazioni** in [Ruoli e permessi](../settings/roles-permissions.md):

| Pagina o azione | Permesso richiesto |
|----------------|-------------------|
| Dashboard **Riepilogo**, elenco **Fondi**, **Campagne**, **Dichiarazioni di donazione** | **Visualizza riepiloghi donazioni** |
| Vista **Donatori inattivi**, le offerte nella pagina Dichiarazioni di donazione | **Visualizza donazioni** |
| Elenco **Lotti** | **Visualizza riepiloghi donazioni**; **Inserisci donazioni** da solo vede solo i lotti aperti, senza **Stampa** o **Esporta** |
| Aprire un lotto e vederne le offerte | **Visualizza donazioni**, oppure **Inserisci donazioni** mentre il lotto è aperto |
| La pagina di dettaglio di un fondo, il **Link per le donazioni** di un fondo, stampare una ricevuta, **Stampa** tutti i lotti | **Visualizza donazioni** |
| Aggiungere lotti e inserire offerte nei lotti aperti | **Inserisci donazioni** (oppure **Modifica donazioni**) |
| Chiudere o riaprire un lotto, eliminare un lotto, modificare fondi e campagne, aggiungere promesse, rimborsare, **Registra un'offerta**, donare per conto di un donatore | **Modifica donazioni** |
| Pagina **Donazioni non riuscite** | **Visualizza donazioni**; **Riprova** richiede **Modifica donazioni** |
| **Importa donazioni mancanti** | **Modifica donazioni**, e il fornitore della chiesa deve essere Stripe o Kingdom Funding |
| Donazioni nella scheda di una persona | **Visualizza donazioni**; **Registra un'offerta** richiede **Modifica donazioni** |
| **Impostazioni > Donazioni** e **Privacy delle donazioni** | **Modifica impostazioni** |

Chi ha **Inserisci donazioni** ma non **Visualizza riepiloghi donazioni** vede solo **Lotti** nella sezione **Donazioni** del menu, e solo i lotti ancora aperti.

:::tip
Se non conosci ancora le donazioni in B1 Admin, inizia [configurando i fondi](funds.md), poi [crea il tuo primo lotto](batches.md) e [registra le donazioni](recording-donations.md) al suo interno.
:::

## Passi successivi

- [Registrare le donazioni](recording-donations.md) -- inserisci le donazioni in un lotto
- [Donazioni nella scheda di una persona](person-giving.md) -- lo storico, la dichiarazione, le donazioni ricorrenti e i metodi di pagamento di un singolo donatore
- [Lotti di donazioni](batches.md) -- organizza le donazioni in gruppi
- [Gestire i fondi](funds.md) -- imposta e gestisci le categorie di donazione
- [Campagne e promesse](campaigns.md) -- tieni traccia di un obiettivo di raccolta fondi e delle promesse dei membri
- [Dichiarazioni di donazione](giving-statements.md) -- genera le dichiarazioni fiscali per i donatori
- [Configurazione delle donazioni online](online-giving-setup.md) -- collega Stripe, Kingdom Funding, Paystack o PawaPay
- [Riferimento delle impostazioni di donazione](giving-settings.md) -- ogni campo sotto Impostazioni > Donazioni
- [Donazioni non riuscite](failed-gifts.md) -- riprova gli addebiti ricorrenti rifiutati e fai follow-up con i donatori
- [Supporto multi-valuta](multi-currency.md) -- donazioni e totali in più di una valuta
- [Importa donazioni mancanti](stripe-import.md) -- importa le transazioni online
- [Report sulle donazioni](donation-reports.md) -- visualizza e filtra i riepiloghi delle donazioni

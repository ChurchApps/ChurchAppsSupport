---
title: "Guida: configurare le donazioni online"
description: "Configura le donazioni online in B1 Admin creando fondi di donazione, collegando Stripe e aggiungendo una pagina Dona al tuo sito B1.church per i membri."
---

# Configurare le donazioni online

<div class="article-intro">

Segui tutti i passaggi necessari per accettare donazioni online nella tua chiesa -- dalla creazione dei fondi di donazione, al collegamento di Stripe per l'elaborazione dei pagamenti, fino alla condivisione della pagina delle offerte con la tua comunità. Alla fine, i membri potranno donare online tramite il tuo sito web e l'app mobile.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Un account B1 Admin con accesso amministratore -- vedi [Ruoli e permessi](../people/roles-permissions.md)
- Un account Stripe (creane uno gratuitamente su [stripe.com](https://stripe.com) se necessario)

</div>

## Passo 1: crea i fondi di donazione

I fondi sono le categorie a cui i donatori possono destinare le offerte. Ti serve almeno un fondo prima di poter accettare donazioni.

Segui la guida [Fondi](../donations/funds.md) per configurare le categorie di offerta:

1. Nel [menu Vai a](../introduction.md#getting-around-with-the-jump-menu), scegli **Donazioni > Fondi** e fai clic su **Aggiungi fondo**
2. Crea i fondi più comuni (ad esempio "Fondo generale", "Fondo edificio", "Missioni")
3. Spunta **Deducibile fiscalmente** sui fondi le cui offerte devono comparire nei rendiconti annuali, e lascia spuntato **Visibile ai donatori** sui fondi che i donatori devono poter scegliere online
4. Facoltativamente aggiungi una **Descrizione** a ogni fondo. I donatori la vedono sotto il fondo nel modulo di offerta

:::tip
Puoi aggiungere altri fondi in qualsiasi momento. Inizia con le categorie di offerta più comuni.
:::

## Passo 2: collega Stripe

Stripe gestisce tutta l'elaborazione dei pagamenti. Collegherai il tuo account Stripe a B1 Admin così che le donazioni arrivino sul tuo conto bancario.

Segui la guida [Configurazione delle donazioni online](../donations/online-giving-setup.md) per collegare Stripe:

1. Accedi alla dashboard di Stripe e vai su **Developers > API Keys** per trovare la tua Chiave pubblicabile e la tua Chiave segreta
2. In B1 Admin, vai su **Impostazioni**, fai clic su **Modifica** nella sezione **Donazioni**, e imposta **Fornitore** su **Stripe**
3. Incolla la Chiave pubblicabile in **Chiave pubblica** e la Chiave segreta in **Chiave segreta**, verifica la **Valuta**, e fai clic su **Salva**

B1 supporta anche **Kingdom Funding**, **Paystack** (per le chiese in Africa) e **PawaPay** (denaro mobile in Africa) come fornitori di donazioni — vedi [Configurazione delle donazioni online](../donations/online-giving-setup.md).

:::warning
Stripe mostra la tua Chiave segreta una sola volta. Copiala e salvala prima di lasciare la dashboard di Stripe. Se la perdi, dovrai generarne una nuova.
:::

## Passo 3: aggiungi una pagina delle offerte al tuo sito

Rendi le offerte accessibili aggiungendo una pagina per le donazioni al tuo sito B1.

Segui le guide [Configurazione delle donazioni online](../donations/online-giving-setup.md) e [Gestire le pagine](../website/managing-pages.md) per:

1. Aggiungere una scheda **Donazione** al tuo sito B1.church (oppure un elemento **Donazione** a una pagina nel costruttore di siti web)
2. Il tuo URL per le offerte sarà: `https://tuosottodominio.b1.church/donate`
3. I membri possono donare senza accedere (pagina pubblica) oppure accedere per usare i metodi di pagamento salvati e vedere lo storico delle donazioni
4. Per indirizzare i donatori direttamente a un solo fondo, fai clic su **Link per le offerte** su quel fondo in **Donazioni > Fondi** per copiare un link (o scaricare un codice QR) con il fondo e l'importo già impostati. Per un link alla pagina delle offerte stessa, fai clic su **Link alla pagina delle offerte** in cima alla pagina Fondi
5. Spunta **Inizia come offerta ricorrente** in una delle due finestre per far aprire il modulo su **Ricorrente**, ad esempio per un appello "dona ogni mese" (vedi [Link che iniziano con un'offerta ricorrente](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift))

## Passo 4: fai una donazione di prova

Prima di annunciarlo alla comunità, verifica che tutto funzioni.

1. Fai una piccola donazione di prova per verificare che il flusso funzioni dall'inizio alla fine
2. Controlla che la donazione compaia in B1 Admin in **Donazioni > Lotti**

:::tip
Per verificare senza addebiti reali, puoi salvare prima le chiavi di test di Stripe, e poi sostituirle con le chiavi reali in **Impostazioni > Offerte** prima di annunciarlo alla comunità.
:::

## Passo 5: annuncia alla comunità

Fai sapere ai membri che possono donare online.

1. Condividi l'URL delle offerte tramite il tuo sito web, le newsletter via email, i bollettini e i social media
2. I membri possono anche donare tramite l'[app B1](../../b1-church/giving/index.md) -- la funzione di donazione è integrata

:::info
I membri che accedono possono salvare i metodi di pagamento, impostare donazioni ricorrenti e vedere lo storico delle offerte. Anche le offerte anonime funzionano -- non serve l'accesso.
:::

## Passo 6: gestione continua

Mantieni aggiornati i registri delle donazioni e genera report durante tutto l'anno.

1. Le offerte online vengono registrate automaticamente. Usa [Importa offerte mancanti](../donations/stripe-import.md) per recuperare eventuali transazioni di Stripe o Kingdom Funding che non sono state sincronizzate -- fai clic su **Anteprima** per vedere cosa manca, poi su **Importa mancanti**
2. [Visualizza i report sulle donazioni](../donations/donation-reports.md) in **Donazioni > Riepilogo** per seguire l'andamento delle offerte e i totali per fondo
3. Controlla **Donazioni > Offerte non riuscite** per le offerte ricorrenti il cui addebito è stato rifiutato, e fai clic su **Riprova** quando il donatore aggiorna il suo metodo di pagamento
4. [Genera i rendiconti annuali delle offerte](../donations/giving-statements.md) per la documentazione fiscale dei tuoi donatori

:::tip
Esegui un'anteprima di Importa offerte mancanti prima di chiudere ogni mese, così i tuoi registri corrispondono al tuo gateway di pagamento. Vedi la [Guida ai report di fine anno](./year-end-reports.md) per il processo completo di fine anno.
:::

## Hai finito!

La tua chiesa accetta ora donazioni online. I membri possono donare tramite il tuo sito web, l'app B1 o qualsiasi dispositivo con un browser web. Tutte le donazioni vengono registrate automaticamente in B1 Admin.

## Articoli correlati

- [Fondi](../donations/funds.md) — crea e gestisci le categorie di donazione
- [Riferimento impostazioni offerte](../donations/giving-settings.md) — ogni fornitore, commissione e campo dei rendiconti, incluso l'interruttore **Commissione di transazione** che richiede ai donatori di coprire le commissioni
- [Donazioni non riuscite](../donations/failed-gifts.md) — cosa succede quando un addebito ricorrente con carta viene rifiutato
- [Lotti](../donations/batches.md) — organizza le donazioni in gruppi
- [Registrare le donazioni](../donations/recording-donations.md) — inserisci manualmente contanti e assegni
- [Importa offerte mancanti](../donations/stripe-import.md) — importa le transazioni online in B1 Admin
- [Report sulle donazioni](../donations/donation-reports.md) — visualizza l'andamento e i totali delle offerte
- [Rendiconti delle offerte](../donations/giving-statements.md) — genera i rendiconti fiscali annuali
- [Fare donazioni](../../b1-church/giving/making-donations.md) — l'esperienza di donazione dei membri su B1.church e nell'app B1

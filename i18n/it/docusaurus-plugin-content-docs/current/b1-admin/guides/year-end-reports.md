---
title: "Guida: generare i report delle donazioni di fine anno"
description: "In B1 Admin, completa i registri delle donazioni dell'anno, verifica le impostazioni fiscali dei fondi e genera gli estratti conto delle donazioni deducibili per ogni donatore."
---

# Generare i report delle donazioni di fine anno

<div class="article-intro">

Ti guida nel processo di fine anno: completare i registri delle donazioni, verificare le impostazioni dei fondi e generare gli estratti conto delle donazioni deducibili per ogni donatore. Di solito si svolge all'inizio di gennaio per l'anno solare precedente. Se l'anno fiscale della tua chiesa inizia in un altro mese, imposta **Anno dell'estratto conto inizia a** (Passo 4) ed esegui questo processo dopo la chiusura di quell'anno.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Un account B1 Admin con accesso alle finanze
- Donazioni registrate durante l'anno (online tramite Stripe e/o inserite manualmente)
- Accesso al tuo account Stripe se accetti donazioni online

</div>

## Passo 1: importare le ultime transazioni online

Assicurati che tutte le donazioni online della fine dell'anno siano nel tuo sistema.

Segui la guida [Importa donazioni mancanti](../donations/stripe-import.md) per:

1. Nel [menu Jump](../introduction.md#getting-around-with-the-jump-menu), scegli **Donazioni > Importa donazioni mancanti** (compare solo quando il tuo provider di donazioni è Stripe o Kingdom Funding)
2. Imposta **Data di inizio** e **Data di fine** per coprire la fine dell'anno (ad es. dal 1° al 31 dicembre)
3. Clicca prima su **Anteprima** per verificare, poi su **Importa mancanti** per completare

:::warning
Esegui questa importazione prima di generare gli estratti conto. Le transazioni che non hai importato non compariranno negli estratti conto dei donatori.
:::

## Passo 2: verificare i report delle donazioni

Controlla che i tuoi registri siano accurati prima di generare gli estratti conto.

Segui la guida [Report delle donazioni](../donations/donation-reports.md) per:

1. Nel menu Jump, scegli **Donazioni > Riepilogo**, imposta **Data di inizio** e **Data di fine** in **Filtra report** sull'intero anno, e clicca su **Esegui report**
2. Controlla i totali per fondo e confrontali con gli estratti conto bancari per individuare eventuali discrepanze. Clicca su **Opzioni di download** e scegli **Riepilogo** per un CSV
3. Apri i singoli lotti in **Donazioni > Lotti** per verificare i dettagli per donatore, se necessario

## Passo 3: verificare lo stato fiscale dei fondi

Assicurati che l'impostazione di deducibilità fiscale di ogni fondo sia corretta, così gli estratti conto sono accurati.

Segui la guida [Fondi](../donations/funds.md) per:

1. Nel menu Jump, scegli **Donazioni > Fondi** e controlla lo **Stato fiscale** di ogni fondo
2. Clicca su **Modifica** su un fondo per cambiare la sua impostazione **Deducibile fiscalmente**

:::info
Solo le donazioni a fondi contrassegnati come deducibili fiscalmente compaiono negli estratti conto delle donazioni. Se un fondo dovrebbe essere deducibile ma non è contrassegnato così, aggiornalo prima di generare gli estratti conto.
:::

## Passo 4: generare gli estratti conto delle donazioni

Crea gli estratti conto ufficiali delle donazioni per i tuoi donatori.

Segui la guida [Estratti conto delle donazioni](../donations/giving-statements.md) per:

1. Nel menu Jump, scegli **Donazioni > Estratti conto delle donazioni**
2. Clicca su **Formato dell'estratto conto** e controlla le [impostazioni dell'estratto conto](../donations/giving-statements.md#statement-settings) prima di stampare: **Codice fiscale** e **Indirizzo dell'organizzazione** (stampati sull'estratto Standard quando compilati), **Avviso fiscale** (il tuo testo al posto della frase standard "nessun bene o servizio"), e **Anno dell'estratto conto inizia a** (gennaio, a meno che l'anno fiscale della tua chiesa non inizi in un altro mese). Le chiese in Canada, Australia o Nuova Zelanda possono anche passare il **Formato dell'estratto** al layout ufficiale di ricevuta del loro paese
3. Torna alla pagina Estratti conto delle donazioni, seleziona l'**Anno** e controlla le statistiche di riepilogo
4. Scegli il metodo di download:
   - **Scarica ZIP** -- singoli file CSV, uno per donatore
   - **Stampa tutto** -- vista stampabile con ogni estratto su una nuova pagina, con il logo della tua chiesa in alto (se ne hai caricato uno)

:::tip
Genera gli estratti conto all'inizio di gennaio, mentre i registri sono ancora freschi. Così hai tempo di correggere eventuali problemi prima di spedirli.
:::

## Passo 5: consegnare ai donatori

Fai arrivare gli estratti conto nelle mani dei tuoi donatori.

1. Stampa e spedisci gli estratti conto, oppure invia via email i singoli CSV ai donatori
2. I membri possono anche visualizzare la propria cronologia delle donazioni e stampare gli estratti conto su [B1.church o nell'app B1](../../b1-church/giving/donation-history.md)

## Hai finito!

I tuoi report delle donazioni di fine anno sono completi. I donatori hanno i loro estratti conto deducibili fiscalmente, e i registri finanziari sono chiusi per l'anno.

## Articoli correlati

- [Importa donazioni mancanti](../donations/stripe-import.md) — importare le transazioni online
- [Report delle donazioni](../donations/donation-reports.md) — visualizzare andamenti e totali delle donazioni
- [Fondi](../donations/funds.md) — gestire i fondi e le impostazioni di deducibilità fiscale
- [Estratti conto delle donazioni](../donations/giving-statements.md) — generare gli estratti di fine anno, e vedere [cosa c'è in un estratto](../donations/giving-statements.md#whats-on-a-statement)
- [Registrare le donazioni](../donations/recording-donations.md) — inserire manualmente donazioni in contanti/assegno
- [Cronologia delle donazioni (Web)](../../b1-church/giving/donation-history.md) — vista self-service per i membri
- [Guida alla configurazione delle donazioni online](./online-giving.md) — configurazione iniziale di Stripe e delle donazioni

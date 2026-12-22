---
title: "Rapporto di coinvolgimento"
description: "Usi il rapporto Coinvolgimento di B1 Admin per confrontare le presenze con il periodo precedente, vedere i primi visitatori che sono tornati, individuare chi ha smesso di frequentare e monitorare la partecipazione di gruppi e volontari."
---

# Rapporto di coinvolgimento

<div class="article-intro">

Il rapporto Coinvolgimento confronta un intervallo di date con lo stesso numero di giorni immediatamente precedenti. Mostra chi ha partecipato, chi ha visitato per la prima volta ed è tornato, chi ha partecipato nel periodo precedente ma non in questo, come è cambiata la partecipazione ai gruppi e (per chi può modificare i piani) quante persone hanno prestato servizio in ogni ministero. Ogni elenco può essere aperto per vedere le persone dietro il numero ed esportato in un foglio di calcolo.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Servono sia il permesso **Visualizza presenze** sia **Visualizza persone** ([permessi](../settings/roles-permissions.md)). Senza uno dei due, la scheda **Coinvolgimento** non appare.
- Il conteggio **Volontari** e la tabella **Volontari per ministero** richiedono anche **Modifica piani**.
- Il rapporto si basa su check-in e presenze registrate, quindi verifichi che le presenze siano [registrate in modo coerente](../attendance/tracking-attendance.md).

</div>

## Generare il rapporto {#running-the-report}

1. Apra il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) e scelga **Persone > Presenze**.
2. Clicchi su **Tutti gli anni**, poi scelga la scheda **Coinvolgimento** (dopo **Presenze di gruppo**).
3. Il rapporto si apre sugli ultimi 28 giorni, fino a oggi. Per cambiare il periodo, imposti **Da** e **A** e clicchi su **Esegui rapporto**. Il periodo può durare da 1 a 366 giorni; al di fuori di questo intervallo, **Esegui rapporto** è disabilitato e il rapporto mostra "Scelga un periodo compreso tra 1 e 366 giorni."

L'intestazione mostra il periodo, seguito da "Confrontato con lo stesso numero di giorni a partire da" la data di inizio del periodo di confronto. Ad esempio, un periodo di 28 giorni viene confrontato con i 28 giorni immediatamente precedenti. Ogni persona è conteggiata una volta per data, anche se ha partecipato a più culti quel giorno.

## Schede di riepilogo {#summary-cards}

In alto, una riga di schede mostra i conteggi del periodo. Clicchi su una scheda per elencare le persone che conta.

| Scheda | Chi conta |
|---|---|
| **Presenti** | Tutti quelli che hanno partecipato almeno una volta nel periodo. La scheda mostra anche quanti hanno partecipato nel periodo precedente. |
| **Prima visita registrata** | Persone la cui prima presenza agli atti cade nel periodo ("Nessuna visita precedente agli atti"). |
| **Tornati** | Visitatori alla prima volta che hanno partecipato in più date nel periodo, con la percentuale dei primi visitatori che sono tornati. |
| **Assenti in questo periodo** | Persone che hanno partecipato nel periodo precedente ma non in questo. |
| **Volontari** | Persone con un incarico di servizio accettato in un piano datato nel periodo, in un ministero non riservato. Mostrato solo a chi può **Modifica piani**. |

Sotto le schede, una riga riporta i nuclei familiari: quante famiglie hanno avuto una prima visita registrata nel periodo e quante di loro sono venute in un'altra data. Membri diversi di una stessa famiglia possono essere venuti in visite diverse.

Le persone che sono state rimosse dalla sua anagrafica sono escluse da ogni conteggio.

## Presenze settimanali {#weekly-attendance}

Il grafico **Presenze settimanali** mostra il numero di persone uniche in ciascun periodo di sette giorni, conteggiati dalla data **Da** (non dalla domenica). L'ultimo periodo può essere più corto di sette giorni. Clicchi su **Esporta settimane** per scaricare la data di inizio e il conteggio di ogni settimana.

## Elenco persone {#people-list}

Sotto il grafico, l'elenco della scheda selezionata mostra il nome di ogni persona, i **Giorni di presenza** nel periodo, i **Giorni precedenti** nel periodo di confronto e l'**Ultima visita nel periodo o nel confronto**. I nomi sono in ordine alfabetico e collegati alla scheda della persona.

- Digiti in **Trova una persona** per restringere l'elenco per nome.
- L'elenco mostra 25 persone alla volta; clicchi su **Mostra altri** per le successive 25.
- Clicchi su **Esporta persone** per scaricare in formato CSV l'elenco che sta visualizzando, incluso l'eventuale filtro per nome.

## Volontari per ministero {#ministry-volunteers}

Chi può **Modifica piani** vede anche la tabella **Volontari per ministero**. Per ogni ministero elenca **Volontari** (persone con un incarico accettato nel periodo), **Precedenti** (lo stesso conteggio per il periodo di confronto) e la **Variazione**, con gli aumenti maggiori per primi. Ogni persona è conteggiata una volta per ministero. I ministeri riservati sono esclusi. Clicchi su **Esporta ministeri** per scaricare la tabella.

## Partecipazione ai gruppi {#group-participation}

La tabella **Partecipazione ai gruppi** elenca ogni gruppo che ha avuto sessioni di presenze in uno dei due periodi:

- **Persone** -- persone uniche che hanno partecipato a una sessione nel periodo.
- **Precedenti** -- lo stesso conteggio per il periodo di confronto.
- **Variazione** -- la differenza, con gli aumenti maggiori per primi.
- **Sessione di punta** -- il maggior numero di persone in una singola sessione nel periodo.
- **Capienza** -- la capienza del gruppo, se ne è impostata una. Quando la sessione di punta ha raggiunto l'80% della capienza o più, viene contrassegnata **Vicino o oltre il limite**.

I nomi dei gruppi collegano al gruppo. I gruppi riservati sono esclusi. Clicchi su **Esporta gruppi** per scaricare la tabella.

:::tip
Usi **Assenti in questo periodo** per creare un elenco di persone da ricontattare, quelle che hanno smesso di frequentare, e **Tornati** per vedere se gli ospiti alla prima visita stanno tornando.
:::

## Articoli correlati {#related-articles}

- [Rapporti sulle presenze](./attendance-reports.md) -- Andamento presenze, Presenze di gruppo e Presenze di gruppo per giorno
- [Registrazione delle presenze](../attendance/tracking-attendance.md) -- come vengono raccolti i dati sulle presenze
- [Ruoli e permessi](../settings/roles-permissions.md) -- come concedere i permessi necessari al rapporto

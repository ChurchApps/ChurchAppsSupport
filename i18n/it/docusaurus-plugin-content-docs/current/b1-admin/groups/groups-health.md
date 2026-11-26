---
title: "Salute dei gruppi"
description: "Controlla la salute dei gruppi in B1 Admin con una tabella di 90 giorni su membri, adesioni, uscite, turnover e presenze medie, per individuare i gruppi che richiedono un follow-up."
---

# Salute dei gruppi

<div class="article-intro">

La dashboard Salute dei gruppi ti offre una visione d'insieme di come vanno tutti i tuoi gruppi -- andamento dei membri, medie delle presenze e crescita o calo negli ultimi 90 giorni -- il tutto in un'unica tabella ordinabile.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti servono almeno alcuni gruppi con membri per vedere dati significativi. Vedi [Creare gruppi](./creating-groups.md).
- Ti serve **Visualizza membri del gruppo** per aprire Salute gruppi. La colonna **Presenze medie** e il grafico **Andamento presenze** di un gruppo richiedono anche **Visualizza riepilogo presenze**; senza di esso mostrano un trattino. Vedi [Ruoli e permessi](../people/roles-permissions.md).
- I dati sulle presenze provengono dalle sessioni registrate. Vedi la sezione [Presenze](../attendance/index.md).

</div>

## Aprire la Salute dei gruppi {#opening-groups-health}

In B1 Admin, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Persone**, fai clic su **Gruppi**, poi fai clic sul pulsante **Salute gruppi** nell'intestazione della pagina. La dashboard carica una tabella con una riga per ogni gruppo.

## Colonne {#columns}

| Colonna | Cosa mostra |
|--------|--------------|
| **Nome** | Il nome del gruppo, collegato alla pagina di dettaglio del gruppo |
| **Categoria** | La categoria del gruppo |
| **Membri** | Numero attuale di membri attivi |
| **Iscritti (90 g)** | Membri entrati negli ultimi 90 giorni |
| **Usciti (90 g)** | Membri usciti negli ultimi 90 giorni |
| **Turnover (90 g)** | I membri usciti negli ultimi 90 giorni in percentuale sulla dimensione del gruppo 90 giorni fa (membri di oggi, meno chi è entrato, più chi è uscito), con una cifra decimale. Un gruppo di 20 persone che ne ha persa 2 mostra 10%. |
| **Presenze medie** | Il numero medio di persone registrate come presenti per sessione negli ultimi 13 settimane, con una cifra decimale, oppure "-" se il gruppo non ha avuto sessioni in quel periodo (o non hai **Visualizza riepilogo presenze**) |
| **Età media** | Età media dei membri con una data di nascita registrata, arrotondata all'anno intero, oppure "-" se nessuno ne ha una |
| **Donne** / **Uomini** | Quanti membri sono donne e quanti uomini |

Vengono elencati solo i gruppi regolari; i team di servizio e i ministeri sono esclusi. La tabella parte ordinata per nome. Fai clic su un'intestazione di colonna per ordinare la tabella in base a quella colonna. Fai di nuovo clic per invertire la direzione dell'ordinamento. Fai clic su **Gruppi** in cima alla pagina per tornare all'elenco dei Gruppi.

## La salute di un singolo gruppo {#one-groups-health}

La pagina di ogni gruppo ha una sezione **Salute** con un riepilogo di una riga (membri, iscritti e usciti negli ultimi 90 giorni). Fai clic su **Vedi salute** per aprire la vista salute del gruppo: i numeri di **Membri**, **Iscritti (90 g)**, **Usciti (90 g)** e **Turnover (90 g)**, un grafico a colonne **Variazioni di appartenenza (12 mesi)** con le persone **Iscritte** e **Uscite** di ogni mese, un grafico a linee **Andamento presenze** con le presenze settimanali per i gruppi che tracciano le presenze, e i grafici **Età** e **Genere** dei suoi membri. I grafici senza dati mostrano "Nessun dato". La sezione e la vista compaiono per chi ha **Visualizza membri del gruppo**; vedi [La pagina del gruppo](./group-page.md#health).

## Usare i dati sulla salute {#using-health-data}

- **Turnover alto + poche adesioni** — un gruppo che si sta riducendo e non sostituisce i membri persi. Vale la pena parlarne con il leader del gruppo.
- **Adesioni alte + presenze basse** — le persone si iscrivono ma non si presentano. Considera un follow-up per il coinvolgimento.
- **Presenze medie alte** — un gruppo sano e attivo. Un possibile modello per altri gruppi.

:::tip
Cliccando sul nome di un gruppo si va direttamente alla sua pagina di dettaglio, dove puoi esaminare i singoli membri, le registrazioni di presenza e gli eventi del calendario.
:::

## Articoli correlati {#related-articles}

- [Creare gruppi](./creating-groups.md) — configura i gruppi
- [Membri del gruppo](./group-members.md) — gestisci l'appartenenza ai gruppi
- [Monitorare le presenze](../attendance/tracking-attendance.md) — registra le sessioni di presenze che alimentano questa dashboard

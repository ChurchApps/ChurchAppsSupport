---
title: "Presenze"
description: "Consulta in B1 Admin presenze settimanali, sale e ospiti, poi configura sedi, orari dei culti, conteggi e check-in kiosk dalla pagina Presenze."
---

# Presenze

<div class="article-intro">

La sezione Presenze in B1 Admin ti offre una visione completa di chi partecipa ai servizi della tua chiesa e di come crescono i tuoi gruppi nel tempo. Dalla configurazione dei campus e degli orari dei culti alla revisione degli andamenti fino alla configurazione del check-in self-service, tutto ciò che ti serve per monitorare e comprendere le presenze si gestisce da questa pagina.

</div>

## Panoramica della pagina {#page-overview}

Per aprire la pagina, apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Persone** e fai clic su **Presenze**. La pagina si apre con un riepilogo di **questa settimana** (da domenica a sabato).

La colonna di sinistra mostra le date della settimana e il numero totale di persone **presenti nella sala** -- il totale dei conteggi se ne sono stati inseriti per questa settimana, altrimenti il numero di persone registrate. Sotto il totale vedi quante persone sono state registrate, contate e quante sono ospiti, oltre a una suddivisione per culto se ne hai più di uno. Se questa settimana nessuno si è ancora registrato, la pagina lo indica e mostra l'ultima data in cui sono state registrate presenze (ad esempio, "Ultima registrazione 25 gen 2026: 10").

L'area principale della pagina mostra:

- **Sale** -- ogni gruppo a cui le persone si sono registrate questa settimana, con il numero di registrati (e una barra di capienza per i gruppi con una capienza di check-in). Fai clic su un gruppo per aprirlo, oppure fai clic su **Oggi** accanto ad esso per vedere chi si trova in quella sala oggi.
- **Ospiti** -- persone registrate come ospiti questa settimana. Fai clic su un nome per aprire la sua scheda.
- **Ultime 13 settimane** -- un piccolo grafico a barre dei check-in settimanali, con quante di quelle settimane hanno avuto check-in. Il suo collegamento **Tutti gli anni** apre i report.
- **Conteggi di questa settimana** -- conteggi inseriti per i culti di questa settimana.

### Chi si trova in una sala oggi {#seeing-who-is-in-a-room-today}

Fai clic su **Oggi** accanto a una sala nell'elenco **Sale** per aprire una finestra con il nome della sala (ad esempio, "Sala bambini 1 oggi"). Elenca tutte le persone registrate alle sessioni di quella sala con data di oggi, dalla prima registrazione in poi, con un riepilogo come "12 registrati, 3 non ancora ritirati" in alto.

Ogni riga mostra il nome della persona e i [dettagli del check-in](recording-attendance.md#check-in-details): **Registrato**, e, quando disponibili, **Registrato da**, **Check-out** e **Ritirato da**. Se la sala si riunisce a più orari di culto oggi, viene aggiunta una colonna **Orario culto**. Fai clic su un nome per aprire la scheda della persona (se puoi visualizzare le persone). Se oggi nessuno si è registrato in quella sala, la finestra indica "Oggi nessuno si è registrato in questa sala."

:::tip
Usalo durante un culto per rispondere a colpo d'occhio alla domanda "chi è ancora in sala nursery?": chiunque non abbia un orario di **Check-out** non è ancora stato ritirato.
:::

## Azioni {#actions}

La colonna di sinistra contiene anche le azioni della pagina. Ognuna si apre nell'area principale; fai clic sul collegamento **Presenze** per tornare al riepilogo settimanale.

### Live Check-in {#live-check-in}

Fai clic su **Live Check-in** per supervisionare il check-in durante un servizio in corso: conteggi delle sale, capienza e personale dei volontari aggiornati ogni 15 secondi, avviso di un genitore, spostamento di un bambino in un'altra sala, ritiri di oggi, un elenco di evacuazione che puoi bloccare e stampare, e il broadcast di emergenza. Chi ha **Modifica impostazioni chiesa** ottiene anche una scheda **Postazioni** per gestire i tablet di check-in registrati. Vedi [Live Check-in](live-check-in.md).

### Configurazione {#setup}

Fai clic su **Configurazione** per impostare gli elementi di base del monitoraggio delle presenze (compare solo per le persone con il permesso presenze **Modifica culti**). Qui definisci i tuoi campus, aggiungi culti e orari dei culti a ciascun campus (incluso un programma di check-in facoltativo per ogni orario del culto) e vedi quali [gruppi](../groups/creating-groups.md) sono assegnati a quegli orari. In alto compaiono i conteggi di campus, orari dei culti, gruppi con e senza programma e gruppi totali. Ti basta farlo una volta, anche se puoi aggiornarlo ogni volta che cambia il tuo calendario. Consulta [Configurazione Presenze](setup.md) per una guida completa.

### Tutti gli anni (Report) {#all-years-reports}

Fai clic su **Tutti gli anni** per aprire i report sulle presenze. Le schede in alto passano tra **Andamento presenze** (andamenti generali della chiesa nel tempo), **Andamento conteggi** (totali dei conteggi per settimana) e **Presenze per gruppo** (presenze suddivise per singolo gruppo). Usa i filtri per restringere i risultati per intervallo di date, campus o orario del culto. Consulta [Monitorare le presenze](tracking-attendance.md) per i dettagli sull'uso dei report e dei filtri.

### Inserisci conteggio {#enter-headcount}

Fai clic su **Inserisci conteggio** per registrare un semplice totale per un culto, un orario del culto o un gruppo invece di un elenco nominativo. Consulta [Conteggio presenze e andamento](headcount-entry.md) per i dettagli.

### Kiosk {#kiosk}

Fai clic su **Kiosk** per aprire le impostazioni del **Tema kiosk**, dove imposti l'immagine di sfondo e lo schermo di inattività del kiosk di check-in. Un collegamento **Check-in kiosk, QR ed etichette** ti porta alle [impostazioni complete di B1 CheckIn](check-in.md), che riguardano anche la registrazione ospiti tramite QR e l'[editor delle etichette](labels.md). I colori del kiosk provengono da **Mobile > Tema app**.

## Chi vede cosa {#who-sees-what}

La pagina Presenze mostra ogni parte solo alle persone il cui ruolo lo consente:

| Parte della pagina | Permesso richiesto |
|------------------|-------------------|
| Totale di questa settimana, **Sale**, **Ospiti**, **Conteggi di questa settimana** e gli elenchi delle sale **Oggi** | **Visualizza presenze** |
| Il grafico **Ultime 13 settimane** e i report **Tutti gli anni** | **Visualizza riepilogo presenze** per il grafico; **Visualizza presenze** per **Tutti gli anni** |
| **Live Check-in** | **Visualizza persone** più **Visualizza presenze** o **Modifica presenze**. Avvisi, spostamento di sala, correzione dei tipi e broadcast di emergenza richiedono **Modifica presenze**; la scheda **Postazioni** richiede **Modifica impostazioni chiesa** |
| **Inserisci conteggio** | **Modifica presenze** |
| **Configurazione** | **Modifica culti** |
| **Kiosk** | **Modifica presenze** o **Modifica impostazioni chiesa** |

Senza **Visualizza presenze**, la pagina mostra solo il titolo e le azioni che ti sono consentite. La registrazione delle presenze avviene nella pagina di ciascun gruppo e richiede **Modifica presenze** -- vedi [Registrare le presenze](recording-attendance.md). I nomi dei permessi sono quelli che compaiono nel pannello **Modifica permessi**; vedi [Configurare i permessi](../settings/roles-permissions.md#configuring-permissions).

## Prossimi passi {#next-steps}

- [Configurazione Presenze](setup.md) -- configura campus, orari dei culti e gruppi
- [Registrare le presenze](recording-attendance.md) -- inserisci manualmente le presenze per una sessione di gruppo e stampa i fogli di appello delle classi
- [Monitorare le presenze](tracking-attendance.md) -- consulta gli andamenti e filtra i report
- [Conteggio presenze e andamento](headcount-entry.md) -- registra e rappresenta graficamente i totali senza un elenco nominativo
- [Check-In](check-in.md) -- configura il check-in self-service per i culti
- [Live Check-in](live-check-in.md) -- supervisione delle sale, dei ritiri e delle postazioni durante un servizio
- [Sicurezza del check-in](checkin-safety.md) -- capienza delle sale, rapporti con i volontari, persone autorizzate al ritiro e chiamate
- [Editor delle etichette di check-in](labels.md) -- progetta i cartellini con il nome e i tagliandi di ritiro stampati al check-in

:::tip
Se stai configurando le presenze per la prima volta, inizia dalla guida [Configurazione Presenze](setup.md) per definire campus e orari dei culti. Una volta fatto, puoi iniziare a [registrare le presenze](recording-attendance.md) manualmente oppure configurare il [check-in self-service](check-in.md).
:::

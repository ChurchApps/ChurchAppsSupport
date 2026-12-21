---
title: "Scansionare un codice di check-in dal telefono"
sidebar_label: "Scansione dei codici"
description: "Stampa i cartellini per una famiglia che ha già fatto il check-in dal telefono scansionando il codice QR dall'app B1 Church, a un chiosco di B1 Checkin."
---

# Scansionare un codice di check-in dal telefono

<div class="article-intro">

Le famiglie che fanno il check-in dal telefono tramite il [self check-in di B1 Church](../../b1-church/checkin/self-checkin.md) hanno comunque bisogno dei cartellini con il nome e del tagliando per il ritiro. Invece di cercarsi di nuovo al chiosco, tengono il codice QR del telefono davanti alla fotocamera del tablet e il chiosco stampa le etichette per quel check-in.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- La famiglia ha completato il [self check-in](../../b1-church/checkin/self-checkin.md) nell'app B1 Church per il culto di oggi e ha aperta la schermata **Sei registrato!** con il suo codice QR
- Il chiosco ha una [stampante selezionata](../getting-started/printer-setup.md) -- la scansione stampa solo le etichette
- Il tablet ha concesso all'app l'accesso alla fotocamera (lo chiede la prima volta)

</div>

## Cosa legge il chiosco {#what-the-kiosk-scans}

Il codice QR sulla schermata di conferma del telefono contiene il **codice di sicurezza di 4 caratteri** della famiglia -- lo stesso codice stampato sui cartellini e sul tagliando per il ritiro. Il chiosco cerca quel codice tra i check-in attivi di oggi e stampa le etichette per tutti quelli che copre, esattamente come avrebbe fatto dopo un check-in al chiosco: un cartellino per ogni persona in un gruppo con **Stampa cartellino** e un tagliando per il ritiro quando qualcuno è in un gruppo con **Ritiro dai genitori**. Il codice stampato sulle etichette corrisponde a quello sul telefono, quindi il ritiro funziona allo stesso modo.

Al lettore di ricerca vengono letti solo i codici QR. Il codice a barre stampato sull'etichetta può invece essere scansionato al [check-out](./checking-out.md).

## Scansionare un codice {#scanning-a-code}

1. Nella [schermata di ricerca](./looking-up-members.md), tocca **Scansiona codice** (l'icona QR sotto il tastierino).
2. Si apre la schermata **Scansiona codice** con la vista della fotocamera e il suggerimento **Tieni il codice QR del telefono davanti alla fotocamera**. Di default viene usata la fotocamera **anteriore**, così un tablet montato a parete è rivolto verso la persona (puoi cambiare il default in **Fotocamera scanner** in [Impostazioni amministratore](../getting-started/admin-settings.md#the-admin-settings-options)); tocca il pulsante **inverti fotocamera** nell'angolo della vista per passare alla fotocamera posteriore.
3. Tieni il telefono fermo a qualche centimetro dalla fotocamera. Il tablet vibra quando legge il codice.
4. Il chiosco mostra **Stampa delle tue etichette...** con le foto e i nomi di battesimo delle persone trovate, poi invia le etichette alla stampante.
5. Quando la stampa è terminata compare il messaggio **Etichette inviate alla stampante** e il chiosco torna alla schermata di ricerca, pronto per la famiglia successiva.

Tocca in qualsiasi momento la **freccia indietro** in alto nella schermata di scansione per tornare al tastierino senza scansionare.

:::info
La scansione non registra mai una presenza -- quella è avvenuta quando la famiglia ha fatto il check-in dal telefono. Inoltre non può cambiare le stanze. Per spostare un bambino in un altro gruppo, cerca la famiglia per [telefono o nome](./looking-up-members.md) e registrala di nuovo; il chiosco avvisa che è già **Già registrato** e ti permette di **Registra di nuovo** con i nuovi gruppi.
:::

## Messaggi che potresti vedere {#messages-you-may-see}

| Messaggio | Significato |
|---|---|
| **Nessun check-in attivo corrisponde a quel codice. Prima fai il check-in dal telefono.** | Il codice non è tra i check-in attivi di oggi. La famiglia potrebbe non aver completato il self check-in, potrebbe aver fatto il check-in per un'altra chiesa, oppure potrebbe essere già stata fatta uscire. Scansiona di nuovo, oppure cerca la famiglia per telefono o nome e registrala al chiosco. |
| **Impossibile cercare quel codice. Riprova.** | La richiesta di ricerca non è riuscita, di solito perché il tablet ha perso la connessione. Controlla il Wi-Fi e scansiona di nuovo. |
| **Sei registrato! Su questa postazione non è configurata alcuna stampante.** | Il codice è stato trovato, ma su questo tablet è selezionato **Nessuna stampante**. Non viene stampato nulla. Seleziona una stampante nelle [impostazioni della stampante](../getting-started/printer-setup.md) oppure manda la famiglia a un chiosco con una stampante. |
| **Sei registrato! Nessuna etichetta necessaria.** | Il codice è stato trovato, ma in nessuno dei gruppi della famiglia è attivo **Stampa cartellino** o **Ritiro dai genitori**, quindi non c'è nulla da stampare. |
| **L'accesso alla fotocamera è necessario per scansionare i codici di check-in.** | L'app non ha il permesso per la fotocamera. Tocca **Consenti fotocamera**, oppure concedilo nelle impostazioni di sistema del tablet. |

Dopo un messaggio di errore la fotocamera resta attiva, così la famiglia può semplicemente riprovare. Lo stesso codice viene ignorato per alcuni secondi dopo la lettura, quindi tenere il telefono davanti alla fotocamera non fa stampare due volte le etichette.

## Partire dallo scanner {#starting-on-the-scanner}

Se nella postazione la maggior parte delle famiglie fa il check-in dal telefono, apri [Impostazioni amministratore](../getting-started/admin-settings.md) e attiva **Avvia dallo scanner**. La schermata di ricerca si apre direttamente sulla fotocamera e, dopo la stampa delle etichette di ogni famiglia, il chiosco resta sullo scanner invece di tornare al tastierino.

Una famiglia senza check-in dal telefono può comunque usare il tastierino: tocca la **freccia indietro** nella schermata di scansione per arrivare alla ricerca per telefono e nome. La volta successiva che si carica la schermata di ricerca (dopo che il check-in di quella famiglia è terminato), lo scanner si riapre.

L'impostazione viene memorizzata solo su quel tablet, quindi puoi avere una postazione con lo scanner in primo piano accanto a un normale chiosco self-service.

## Articoli correlati {#related-articles}

- [Self Check-In](../../b1-church/checkin/self-checkin.md) -- come le famiglie fanno il check-in dall'app B1 Church
- [Cercare i membri](./looking-up-members.md) -- il tastierino e la ricerca per nome
- [Completare il check-in](./completing-checkin.md#label-printing) -- quali etichette vengono stampate e perché
- [Check-out e sicurezza dei bambini](./checking-out.md) -- la scansione dell'etichetta stampata al ritiro
- [Configurazione della stampante](../getting-started/printer-setup.md)

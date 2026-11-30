---
title: "La pagina del gruppo"
description: "Orientati nella pagina di un gruppo in B1 Admin: dettagli e indicatori di stato, le azioni Modifica, Email, SMS, Notifica, Condividi e Duplica, e le sezioni Membri, Sessioni, Calendario, Moduli collegati, Note del leader e Salute."
---

# La pagina del gruppo

<div class="article-intro">

Ogni gruppo in B1 Admin ha una propria pagina. A sinistra si vede chi è il gruppo e cosa ha attivato; a destra si riassumono i suoi membri, le sessioni di presenza, il calendario, i moduli collegati, le note del leader e la salute del gruppo, ciascuno con un link alla vista completa. Questa pagina spiega cosa trovi dove, quali pulsanti compaiono per quali permessi e in cosa differiscono i team di servizio e i gruppi riservati.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve almeno un gruppo. Vedi [Creare gruppi](./creating-groups.md).
- Per aprire l'elenco completo dei gruppi ti serve **Modifica gruppi**, **Visualizza membri del gruppo** o **Visualizza persone** (oppure **Visualizza solo i nomi delle persone** insieme a **Visualizza presenze** o **Modifica presenze**). I leader di gruppo senza questi permessi aprono i propri gruppi da **I miei gruppi** nella [Dashboard](../dashboard.md#my-tasks-and-my-groups). Vedi [Assegnare ruoli](../people/roles-permissions.md).

</div>

## Aprire un gruppo

Apri il [menu Jump](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin), espandi **Persone**, fai clic su **Gruppi** e poi sul nome del gruppo. I gruppi si aprono anche da **I miei gruppi** nella Dashboard, dalla sezione **Gruppi** del profilo di una persona, dall'elenco **Sale** della pagina [Presenze](../attendance/index.md) e dalla tabella [Salute dei gruppi](./groups-health.md). Ogni gruppo ha un indirizzo web nella forma **/groups/** seguito dal suo ID, quindi puoi salvarlo tra i preferiti.

## I dettagli del gruppo

La colonna di sinistra descrive l'identità del gruppo:

- La **foto** del gruppo (o un'icona generica se non ne è impostata una), il **nome** del gruppo e la sua **categoria**. Un team di servizio mostra qui **Team** al posto di una categoria.
- L'**Orario di incontro** in caratteri grandi e il **Luogo di incontro** sotto, quando sono compilati.
- La **descrizione** del gruppo, mostrata come testo semplice.
- Una riga di indicatori di stato, ciascuno con un segno di spunta verde quando l'impostazione è attiva e una croce grigia quando è disattivata: **Registra presenze**, **Stampa cartellino**, **Ritiro dei genitori**, **Discussioni** e **Annunci**. Gli stati disattivati restano visibili, così capisci a colpo d'occhio che un flusso di chat o un'opzione di check-in è stato spento.
- Le **etichette** del gruppo, seguite dagli **orari di culto** a cui è assegnato.

Tutti questi dati provengono dalle impostazioni del gruppo. Vedi [Configurare le impostazioni del gruppo](./creating-groups.md#configuring-group-settings) per il significato di ciascuna e come modificarla.

## Azioni

Sotto i dettagli si trovano le azioni del gruppo. B1 Admin mostra solo quelle consentite dai tuoi permessi:

| Azione | Cosa fa | Chi la vede |
|--------|--------------|-------------|
| **Modifica** | Apre il modulo **Dettagli del gruppo**, dove puoi anche **Archiviare** o **Eliminare** il gruppo. Vedi [Configurare le impostazioni del gruppo](./creating-groups.md#configuring-group-settings). | **Modifica gruppi** |
| **Email** | Invia un'email a ogni membro che ha un indirizzo email. Vedi [Inviare email ai membri del gruppo](./group-members.md#emailing-group-members). | **Modifica membri del gruppo** |
| **SMS** | Invia un SMS a ogni membro con un numero di cellulare che non ha rinunciato. Vedi [Inviare SMS ai membri del gruppo](./group-members.md#texting-group-members). | **Invia SMS**, e solo quando è collegato un [fornitore di SMS](../settings/church-settings.md#texting) |
| **Notifica** | Invia una notifica push ai membri che usano l'app B1.church. Vedi [Inviare notifiche push ai membri del gruppo](./group-members.md#sending-push-notifications-to-group-members). | **Modifica membri del gruppo** |
| **Condividi** | Mostra un link e un codice QR per la pagina del gruppo sul tuo sito B1.church. Vedi [Condividere il link di un gruppo](./creating-groups.md#sharing-a-group-link). | Tutti, per i gruppi normali che non sono riservati o archiviati |
| **Duplica** | Copia le impostazioni del gruppo in un nuovo gruppo. Vedi [Duplicare un gruppo](./creating-groups.md#duplicating-a-group). | **Modifica gruppi** |

Mentre modifichi il gruppo, i pulsanti delle azioni sono nascosti finché non salvi o annulli.

## Sezioni

La parte destra della pagina contiene un breve riepilogo per ogni area. Ogni riepilogo termina con un link, come **Tutti i membri**, che apre la vista completa nello stesso punto; fai clic sul link **Torna a** con il nome del gruppo in alto per tornare ai riepiloghi. (La barra degli indirizzi cambia quando passi da una vista all'altra, quindi puoi salvare o condividere un link diretto all'elenco dei membri o alle sessioni di un gruppo.)

### Membri

Mostra fino a sei nomi di membri come chip, con **Leader** dopo il nome di ciascun leader, poi il conteggio di membri e leader e, quando ci sono persone in attesa di entrare, quante richieste sono in sospeso (ad esempio "2 in attesa"). I nomi sono link alla scheda persona, se puoi visualizzare le persone. Fai clic su **Tutti i membri** per aprire l'elenco dei membri, dove aggiungi e rimuovi membri, nomini i leader, approvi le richieste di adesione, scrivi ai membri, stampi ed esporti. Vedi [Membri del gruppo](./group-members.md) e [Richieste di adesione ai gruppi](./group-join-requests.md).

Ti servono **Visualizza membri del gruppo**, **Visualizza presenze** o **Modifica presenze** per vedere i nomi; altrimenti compare solo il link **Tutti i membri**.

### Sessioni {#sessions}

Per i gruppi che tengono traccia delle presenze, mostra la data dell'ultima sessione ("Ultima 3 mar 2026") e quante sessioni ha il gruppo. Fai clic su **Tutte le sessioni** per aprire l'elenco delle sessioni e registrare le presenze. Vedi [Registrare le presenze](../attendance/recording-attendance.md).

Se **Registra presenze** è disattivato, la sezione dice "Attiva il monitoraggio delle presenze per registrare le sessioni e i check-in di questo gruppo." Chi ha **Modifica gruppi** può fare clic su **Attiva presenze** proprio lì per attivarlo senza aprire le impostazioni del gruppo. Vedi [Attivare il monitoraggio delle presenze dalla pagina del gruppo](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Calendario

Mostra il titolo e la data del prossimo evento del gruppo (etichettato **Prossimo**), oppure del più recente (**Ultimo**) quando non c'è nulla in programma. Fai clic su **Tutti gli eventi** per vedere gli eventi del gruppo e aggiungere in una volta un intero ciclo di incontri. Vedi [Calendario del gruppo](./group-calendar.md).

### Moduli collegati {#linked-forms}

Compare solo quando almeno un modulo Autonomo è [collegato al gruppo](../forms/creating-forms.md#linking-a-form-to-a-group), e solo per i leader del gruppo e per chi ha **Amministratore moduli**. Ogni modulo mostra **Aperto** o **Chiuso**. Gli amministratori dei moduli possono fare clic su un modulo per aprirlo, oppure su **Tutti i moduli** per andare alla pagina Moduli. Vedi [Moduli collegati](./group-members.md#linked-forms).

### Note del leader

Compare solo se sei un leader di questo gruppo. Mostra la nota più recente e quante ce ne sono; fai clic su **Tutte le note** per leggere e scrivere note che possono vedere solo i leader del gruppo. Vedi [Note del leader](./group-members.md#leader-notes).

### Salute {#health}

Mostra "12 membri · 3 entrati · 1 uscito negli ultimi 90 giorni". Fai clic su **Vedi salute** per i grafici di appartenenza, presenze, età e genere del gruppo. Vedi [La salute di un gruppo](./groups-health.md#one-groups-health). Questa sezione richiede **Visualizza membri del gruppo**.

## Team di servizio e ministeri

I team di servizio e i ministeri dell'area [Servizio](../serving/index.md) sono salvati come gruppi e si aprono nella stessa pagina, ma saltano i riepiloghi:

- Un **team** si apre direttamente sull'elenco dei membri, seguito da una scheda **Date di indisponibilità** dove il personale con **Modifica piani** registra le date in cui i volontari non possono servire. Vedi [Date di indisponibilità](../serving/plans.md#block-out-dates). La colonna dell'identità mostra **Team** al posto di una categoria, e solo il **Luogo di incontro** (niente orario di incontro, descrizione o indicatori di stato). Modificando un team si trovano solo **Nome del gruppo** e **Luogo di incontro**.
- Un **ministero** si apre direttamente sull'elenco dei membri.

I team e i ministeri non hanno le sezioni Sessioni, Calendario o Salute, e non compaiono nella pagina principale dei Gruppi; gestiscili da **Servizio**.

## Gruppi riservati

Un gruppo contrassegnato come **Gruppo riservato** non compare nell'elenco dei Gruppi, e la sua pagina reindirizza alla Dashboard per chiunque non ne sia membro, a meno che non abbia **Visualizza membri del gruppo**, **Modifica gruppi** o **Visualizza persone**. I membri del gruppo possono sempre aprirlo. Vedi [Configurare le impostazioni del gruppo](./creating-groups.md#configuring-group-settings).

## Chi può fare cosa {#who-can-do-what}

| Per fare questo | Ti serve |
|------------|----------------|
| Aprire l'elenco dei Gruppi e le pagine dei gruppi | **Modifica gruppi**, **Visualizza membri del gruppo** o **Visualizza persone**; oppure **Visualizza solo i nomi delle persone** con **Visualizza presenze** o **Modifica presenze**; oppure essere membro (per i tuoi gruppi) |
| Aggiungere un gruppo, modificarlo, duplicarlo, archiviarlo, ripristinarlo o eliminarlo, mostrare i gruppi archiviati, esportare l'elenco dei gruppi, attivare **Attiva presenze** | **Modifica gruppi** |
| Vedere i nomi dei membri, la salute del gruppo, il conteggio delle richieste in sospeso di un gruppo e stampare gli elenchi | **Visualizza membri del gruppo** (i nomi dei membri compaiono anche a chi può registrare le presenze; i leader possono stampare l'elenco del proprio gruppo) |
| Aggiungere e rimuovere membri, nominare o rimuovere leader, approvare o rifiutare richieste di adesione, inviare email o notifiche al gruppo, inviare un messaggio in-app ai membri, vedere il pulsante **richieste in sospeso** nella pagina dei Gruppi | **Modifica membri del gruppo** |
| Inviare SMS al gruppo | **Invia SMS** più un fornitore di SMS collegato |
| Aprire il profilo di un membro dal gruppo | **Visualizza persone** |
| Aggiungere sessioni e salvare le presenze | **Modifica presenze** |
| Vedere chi ha partecipato a ogni sessione e i conteggi delle presenze | **Visualizza presenze**, oppure guidare il gruppo |
| Aggiungere eventi per il gruppo in B1 Admin | **Modifica contenuti**, oppure guidare il gruppo |
| Eliminare un evento del gruppo in B1 Admin | **Modifica contenuti** |
| Leggere e scrivere note del leader, vedere i moduli collegati | Guidare il gruppo (i moduli collegati sono visibili anche ad **Amministratore moduli**) |

I nomi dei permessi sono quelli che compaiono nel pannello **Modifica permessi**. Vedi [Configurare i permessi](../settings/roles-permissions.md#configuring-permissions).

## Articoli correlati

- [Creare gruppi](./creating-groups.md) -- crea un gruppo e le sue impostazioni
- [Membri del gruppo](./group-members.md) -- aggiungi membri e leader e comunica con il gruppo
- [Calendario del gruppo](./group-calendar.md) -- programma gli incontri del gruppo
- [Registrare le presenze](../attendance/recording-attendance.md) -- sessioni e presenze dalla pagina del gruppo
- [Salute dei gruppi](./groups-health.md) -- andamento di appartenenza e presenze

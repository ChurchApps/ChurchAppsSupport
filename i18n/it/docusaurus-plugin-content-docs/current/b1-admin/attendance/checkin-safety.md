---
title: "Sicurezza del Check-In"
description: "Configura in B1 Admin i controlli di sicurezza per i minori: capienza delle sale, rapporto volontari, elenchi di ritiro autorizzati, SMS ai genitori e comunicazioni di emergenza per il check-in."
---

# Sicurezza del Check-In

<div class="article-intro">

B1 include una serie di controlli di sicurezza per i bambini per il check-in: limiti di capacità della stanza e rapporti volontari per bambino, indicazioni su età e grado al chiosco, tipi di check-in che distinguono membri, ospiti e volontari, e un elenco di persone autorizzate al ritiro per nucleo familiare che viene verificato al check-out. Questa pagina copre come configurare ogni funzione di sicurezza in B1 Admin.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configurate la vostra [struttura di presenze](setup.md) e i vostri [chioschi di check-in](check-in.md)
- Le stanze sono [gruppi](../groups/creating-groups.md) collegati agli orari dei servizi — le impostazioni di sicurezza di seguito si trovano sul gruppo
- Page-a-parent e emergency broadcast richiedono un provider di messaggistica connesso ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md), o Mutual Ministry)

</div>

## Capacità della stanza e chiusura di una stanza {#room-capacity-and-closing-a-room}

Ogni stanza di check-in (gruppo) può applicare i propri limiti. Aprite il gruppo, fate clic su **Modifica** per modificare le sue impostazioni, e trovate la sezione **Capacità del Check-In**:

- **Capacità** -- Il numero massimo di persone che possono essere registrate in questa stanza contemporaneamente. Quando la stanza è piena, il check-in è bloccato e il chiosco identifica la stanza piena. Il selettore delle stanze del chiosco indica anche se ogni stanza è **Aperta** o **Piena**, aggiornato ogni 30 secondi.
- **Capacità ospiti** -- Un limite opzionale separato su quanti ospiti la stanza può contenere.
- **Chiusa per Check-In** -- Impostate su **Sì** per interrompere immediatamente tutti i check-in in questa stanza (ad esempio, quando una lezione viene cancellata o una stanza non è disponibile). I check-out continuano a funzionare.

## Rapporti dei volontari {#volunteer-ratios}

La stessa sezione **Capacità del Check-In** sul gruppo include regole di staffing:

- **Bambini per volontario** -- Il numero massimo di bambini che ogni volontario registrato può coprire (ad es. 5 significa un volontario ogni cinque bambini).
- **Volontari minimi** -- Il numero minimo di volontari che devono essere registrati prima che i bambini possano registrarsi nella stanza.

I volontari contano verso queste regole quando si registrano con il tipo **Volontario** al chiosco (vedere [Tipi di Check-In](#check-in-types) di seguito).

### Scelta tra Avvertimento e Blocco {#choosing-warn-vs-block}

Come vengono applicate rigorosamente le proporzioni è un'impostazione a livello di chiesa:

1. In B1 Admin, andate a **Impostazioni** e aprite la sezione **Check-In**.
2. Impostate **Applicazione del rapporto volontari**:
   - **Avvertimento (consenti con conferma)** -- Il chiosco mostra un avvertimento quando una stanza è in eccesso rispetto alla proporzione o al di sotto del numero minimo di volontari, e un membro dello staff può confermare per procedere comunque. Questo è il valore predefinito.
   - **Blocco (impedisci check-in)** -- Il check-in nella stanza viene rifiutato fino a quando non saranno registrati abbastanza volontari.

:::info
La capacità e la chiusura per check-in sono sempre limiti vincolanti -- la scelta avvertimento/blocco si applica solo ai rapporti dei volontari.
:::

## Tipi di Check-In {#check-in-types}

Ogni check-in registra se la persona è un **Membro**, un **Ospite** o un **Volontario**. Il tipo viene scelto con i chip nella schermata del nucleo familiare del chiosco (Membro è il valore predefinito); in una [postazione Check-in assistito](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations) il volontario che gestisce il chiosco lo sceglie. Se un tipo è stato scelto per errore, lo staff può correggerlo durante il servizio da [Live Check-in](live-check-in.md#correcting-a-check-in-type). I tipi alimentano le regole di sicurezza -- i volontari forniscono copertura della proporzione, e gli ospiti contano contro la Capacità ospiti della stanza.

## Indicazioni su età e grado della stanza {#age-and-grade-room-guidance}

Potete dare a ogni stanza limiti di età o grado in modo che il chiosco guidi le famiglie nelle stanze appropriate:

- Nelle impostazioni del gruppo, utilizzate la sezione **Età e grado** per impostare l'età minima/massima (anni e mesi) e/o il grado per la stanza.
- Al chiosco, le stanze per le quali un bambino si qualifica sono evidenziate e le stanze per le quali non si qualificano sono attenuate. Una stanza attenuata può comunque essere scelta con una conferma dello staff -- la guida non blocca mai. Il chiosco contrassegna ogni stanza come **Idonea**, **Fuori fascia d'età** o **Chiusa**; vedere [Indicazioni su età e grado](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

I gradi si rinnovano nella vostra data di **promozione di grado della chiesa**:

1. In B1 Admin, andate a **Impostazioni** e aprite la sezione **Promozione di grado**.
2. Impostate il mese e il giorno in cui la vostra chiesa promuove gli studenti (ad esempio, 1 agosto). Le età e i gradi al chiosco vengono calcolati alla data di promozione più recente.

## Persone autorizzate al ritiro e non autorizzate {#trusted-and-not-authorized-pickup-people}

Ogni nucleo familiare può avere un elenco di persone che sono -- o non sono -- autorizzate a ritirare i suoi bambini.

1. Aprite la pagina di una persona in **Persone** e trovate la scheda **Ritiro**.
2. Fate clic su **Aggiungi**. Cercate una persona esistente, o aggiungete qualcuno non nel sistema inserendo il suo **Nome**, **Relazione**, e una foto.
3. Impostate lo **Stato**:
   - **Autorizzata** -- Al check-out, questa persona appare come una scheda di ritiro toccabile con la sua foto, rendendo il ritiro verificato veloce.
   - **Non autorizzata** -- Se qualcuno tenta il ritiro con questo nome, il chiosco blocca il check-out con un avvertimento. Un membro dello staff può autorizzare comunque il ritiro, e l'eccezione viene registrata nel record di presenze. L'elenco viene ricontrollato quando il check-out viene confermato, quindi una modifica fatta qui ha effetto subito, anche se il chiosco ha già aperto la famiglia.

Fate clic sul chip di stato di una persona sulla scheda per passare tra Autorizzata e Non autorizzata.

Quando una persona autorizzata al ritiro è stata aggiunta dalla ricerca di persone (quindi è collegata a una scheda persona), il suo numero di telefono compare sotto il nome nella scheda **Ritiro**: il cellulare, oppure il telefono di casa o di lavoro se non c'è un cellulare. Fate clic per chiamare. Le persone aggiunte solo con il nome non mostrano alcun telefono.

:::tip
Aggiungete foto alle persone autorizzate al ritiro ogni volta che è possibile -- la schermata di check-out mostra la foto in modo che i volontari possano verificare visivamente la persona davanti a loro.
:::

## Page-a-Parent e Emergency Broadcast {#page-a-parent-and-emergency-broadcast}

Entrambe le funzioni inviano messaggi di testo attraverso il provider di messaggistica connesso della vostra chiesa -- non c'è alcun servizio SMS integrato, quindi uno dei provider supportati deve essere configurato prima. Se il vostro è [WhatsApp](../settings/whatsapp.md), prevedete un secondo modo per raggiungere i genitori, perché la consegna non è garantita.

- **Avvisa genitore** -- Da [Live Check-in](live-check-in.md#paging-a-parent) in B1 Admin, lo staff fa clic su **Avvisa genitore** nella riga di un bambino registrato per inviare un SMS agli adulti del suo nucleo familiare (ad esempio, "Per favore venite in nursery").
- **Broadcast di emergenza** -- Da [Live Check-in](live-check-in.md#emergency-broadcast), lo staff può inviare un SMS a tutti gli adulti di ogni nucleo familiare registrato per il servizio selezionato in una volta sola. L'invio richiede di digitare **SEND** per confermare.

Entrambe richiedono il permesso **Modifica presenze**. Le persone che hanno rinunciato agli SMS, o che non hanno un numero di cellulare in archivio, vengono saltate automaticamente -- B1 Admin segnala quanti messaggi sono stati inviati, quanti non sono riusciti e quanti sono stati saltati.

:::info
Gli avvisi e il broadcast di emergenza non sono più nel chiosco B1 Checkin. Lo staff li invia da Live Check-in su un telefono, un tablet o un computer con accesso a B1 Admin.
:::

## Revisione dei check-out

In una postazione Check-in assistito o Check-out, lo staff trova la famiglia tramite il codice di sicurezza, oppure tramite cognome o numero di telefono quando manca l'etichetta del ritiro, e può far uscire alcuni bambini mentre altri restano. Ogni check-out registra l'orario e chi ha ritirato il bambino. Il personale può consultare questi dati in B1 Admin:

- **Durante il servizio** -- [Live Check-in](live-check-in.md) mostra l'elenco di ogni sala, e la sua scheda **Storico ritiri** elenca chi è stato ritirato, da chi e quando, per qualsiasi data.
- **Oggi, per stanza** -- Nella pagina Presenze, fate clic su **Oggi** accanto a una stanza per vedere chi è ancora presente e chi è stato ritirato. Vedere [Vedere chi è in una stanza oggi](index.md#seeing-who-is-in-a-room-today).
- **Per sessione o persona** -- L'elenco presenze della sessione e la cronologia presenze di ogni persona mostrano **Registrato da**, **Check-out** e **Ritirato da**. Vedere [Dettagli del check-in](recording-attendance.md#check-in-details).

## Articoli correlati

- [Check-In](check-in.md) — configurazione del chiosco e hardware
- [Live Check-in](live-check-in.md) — supervisione delle sale, avvisi ai genitori e broadcast di emergenza durante un servizio
- [Check-out e sicurezza dei bambini](../../b1-checkin/check-in/checking-out.md) — i flussi di check-out e di verifica del ritiro del chiosco
- [Creazione di gruppi](../groups/creating-groups.md) — dove si trovano le impostazioni della stanza
- [Configurazione delle presenze](setup.md) — servizi, orari dei servizi, e assegnazioni della stanza
- [Età minima per messaggi privati](../settings/mobile-app.md#member-directory--messaging-settings) — blocca le nuove conversazioni di messaggi privati con i bambini mantenendoli nella directory

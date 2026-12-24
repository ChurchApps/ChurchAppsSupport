---
title: "Schermo del kiosk, schermata di inattività e lingua"
sidebar_label: "Schermo e lingua"
description: "Come B1 Checkin mostra il logo della tua chiesa, i colori, l'immagine di sfondo e lo screensaver di inattività, e in quali lingue visualizza il kiosk."
---

# Schermo del kiosk, schermata di inattività e lingua

<div class="article-intro">

B1 Church Checkin riprende automaticamente l'identità visiva della tua chiesa: il logo nell'intestazione, i colori dell'app, un'immagine di sfondo facoltativa e uno screensaver di inattività che si attiva quando nessuno usa il tablet. Si configurano una volta in B1 Admin e valgono per ogni kiosk. La lingua del kiosk segue l'impostazione della lingua del tablet.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Accedi](./logging-in.md) al kiosk e seleziona la tua chiesa
- L'identità visiva è impostata da un amministratore della chiesa in B1 Admin -- vedi [Personalizzare l'aspetto del kiosk](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logo della chiesa {#church-logo}

Una volta selezionata una chiesa, l'intestazione di ogni schermata mostra il **logo chiaro** della chiesa dalle sue impostazioni in B1 Admin. Se non è stato caricato alcun logo, viene mostrato invece il logo di B1 Church Checkin. Lo stesso logo compare nella [schermata di inattività](#idle-screen) e nell'elenco delle chiese quando [selezioni una chiesa](./logging-in.md#selecting-your-church).

Il logo è anche la porta nascosta alle [Impostazioni amministratore](./admin-settings.md): toccalo sette volte rapidamente.

## Colori {#colors}

Il kiosk usa i colori della **modalità chiara** del tema dell'app della tua chiesa, impostato in B1 Admin alla voce **Mobile > Tema app** (vedi [Tema dell'app](../../b1-admin/settings/mobile-app.md#app-theme)):

- Il colore **primario** riempie l'intestazione e i pulsanti principali, come **Check In** e **Cerca**.
- Il colore **secondario** è usato per gli accenti.
- Il colore di **contrasto** primario è usato per il testo su quei pulsanti.

Se la chiesa non ha impostato un tema dell'app, il kiosk usa il blu predefinito.

## Immagine di sfondo {#background-image}

Se un amministratore ha caricato un'**Immagine di sfondo** del kiosk, appare dietro ogni schermata del kiosk, attenuata da una leggera sovrapposizione così che testo e pulsanti restino leggibili. Rimuovi l'immagine in B1 Admin per tornare allo sfondo semplice.

## Schermata di inattività {#idle-screen}

La schermata di inattività è uno screensaver che si attiva nella [schermata di ricerca](../check-in/looking-up-members.md) quando il kiosk resta senza essere toccato.

- Funziona solo quando un amministratore ha attivato **Abilita schermata di inattività** e ha aggiunto almeno una diapositiva con un'immagine. Senza diapositive non succede nulla, per quanto a lungo il kiosk resti inattivo.
- Dopo il **Timeout (secondi)** configurato senza tocchi sulla schermata di ricerca (120 secondi se non ne è impostato uno), le diapositive compaiono a tutto schermo con una dissolvenza e un lento zoom. Ogni diapositiva resta visibile per la sua **Durata (s)** (10 secondi se non ne è impostata una), nell'ordine impostato in B1 Admin, e la sequenza si ripete.
- Il logo della chiesa e un invito pulsante **Tocca per fare il check-in** compaiono in basso.
- Tocca in un punto qualsiasi per chiudere le diapositive e tornare alla schermata di ricerca.

La schermata di inattività non compare nelle altre schermate. Invece, il chiosco protegge una famiglia che si allontana a metà del check-in con un timeout di privacy. Vedi [Cancellare un check-in non terminato](#clearing-an-unfinished-check-in) più sotto. Il [modulo di registrazione ospiti](../check-in/looking-up-members.md#registering-as-a-guest) fa eccezione: si chiude da solo dopo 2 minuti senza digitare né toccare.

:::tip
Usa la schermata di inattività per le immagini della serie di predicazioni, gli eventi imminenti o una diapositiva "Benvenuto -- tocca per fare il check-in". Le immagini vengono mostrate a tutto schermo, quindi le immagini in orizzontale nel rapporto d'aspetto del tablet rendono meglio.
:::

## Cancellare un check-in non terminato {#clearing-an-unfinished-check-in}

Sulle schermate di ricerca, nucleo familiare, selezione aula, aggiunta ospite, scanner, check-in completato e check-out, il chiosco controlla due minuti senza tocchi. Per gli ultimi 15 secondi mostra **Ancora qui?** -- *Cancellazione dei dati della famiglia tra 15 secondi.* -- e toccare ovunque (**Tocca per continuare**) mantiene la schermata com'è. Se nessuno tocca, il chiosco cancella i dati della famiglia e torna alla schermata iniziale della sua [modalità postazione](./admin-settings.md#self-service-and-manned-stations): la schermata di ricerca, o il tastierino di check-out su una postazione Check-out. Quando il timer scade, non viene fatto alcun check-in né check-out.

Questo timeout è integrato e funziona indipendentemente dal fatto che la schermata di inattività sia attiva o meno.

## Quando le modifiche all'aspetto hanno effetto {#when-appearance-changes-take-effect}

Il kiosk scarica le impostazioni di logo, colori, sfondo e schermata di inattività all'avvio e di nuovo ogni volta che si apre la [schermata dei servizi](../check-in/selecting-service.md). Dopo aver modificato le impostazioni in B1 Admin, apri le [Impostazioni amministratore](./admin-settings.md) sul kiosk e tocca **Cambia servizio** (oppure riavvia l'app) per applicare la modifica. L'ultimo tema scaricato è memorizzato nella cache del tablet, quindi il kiosk continua ad apparire corretto anche se si avvia senza connessione.

## Lingua {#language}

Il kiosk mostra le sue schermate nella **lingua del tablet**. Non c'è un'impostazione della lingua dentro l'app; cambiala nelle impostazioni di sistema del tablet e riapri l'app.

Le lingue supportate sono cinese, ceco, olandese, inglese, filippino (tagalog), francese, tedesco, hindi, italiano, coreano, norvegese, portoghese, russo, spagnolo, swazi e svedese. Un tablet impostato su qualsiasi altra lingua mostra l'inglese.

Alcune cose da sapere:

- I nomi, i nomi dei gruppi, i nomi dei servizi e i testi degli annunci provengono dai dati di B1 Admin e sono mostrati così come sono stati inseriti, qualunque sia la lingua del kiosk.
- Gli orari come **Chiuso · apre dom 9:30** sono formattati secondo la lingua del kiosk.
- Sulle etichette stampate, il testo **Tipo di check-in** (Membro, Ospite, Volontario) e le età inferiori a due anni (ad esempio "18 mesi") sono stampati nella lingua del kiosk. Le condizioni nell'[editor delle etichette](../../b1-admin/attendance/labels.md), come "Tipo di check-in è uguale a Ospite", continuano a corrispondere in qualsiasi lingua del kiosk.

## Orientamento {#orientation}

L'app funziona in orientamento **verticale** sia sui tablet iPad sia su quelli Android. Monta o appoggia il tablet in verticale.

## Articoli correlati {#related-articles}

- [Personalizzare l'aspetto del kiosk](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- il lato B1 Admin di queste impostazioni
- [Impostazioni amministratore e PIN del kiosk](./admin-settings.md) -- impostazioni per singolo tablet
- [Cercare i membri](../check-in/looking-up-members.md) -- la schermata su cui funziona la schermata di inattività

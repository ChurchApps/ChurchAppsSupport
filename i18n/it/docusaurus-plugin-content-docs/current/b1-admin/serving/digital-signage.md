---
title: "Digital signage"
description: "Invia i contenuti delle lezioni a un TV della hall o del corridoio in B1 Admin con un URL di feed per la digital signage che mostra sempre il piano corrente, oppure usa le TV FreePlay."
---

# Digital signage

<div class="article-intro">

Invia i contenuti delle tue lezioni a un TV della hall o del corridoio tramite un feed di digital signage. Ogni tipo di piano ha un URL di feed che riproduce sempre i contenuti del piano corrente, quindi non c'è nulla da aggiornare settimana dopo settimana. Se le tue TV usano FreePlay, puoi invece programmare il tipo di piano su di esse in FreePlay Admin.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Configura un [tipo di piano](./plans.md) con [Lessons.church](../../b1-church/content/lessons.md) o altri contenuti di lezione programmati
- Avere un account [SignPresenter](https://www.signpresenter.com) e un dispositivo configurato per visualizzarlo, oppure una TV con [FreePlay](../../freeplay/index.md)

</div>

## Ottenere l'URL del feed

1. Vai su **Servizio**, seleziona il ministero che contiene il tuo tipo di piano e fai clic sul tipo di piano per aprirlo.
2. Fai clic su **Digital signage** (l'icona della TV) in cima alla pagina del tipo di piano.
3. Nella finestra **Feed di digital signage**, fai clic sul pulsante di copia accanto a **URL del feed**.

:::info
L'URL del feed è legato al tipo di piano, non a un singolo piano. Segue automaticamente il piano programmato come corrente per quel tipo di piano, quindi devi configurarlo una sola volta.
:::

## Collegarsi a SignPresenter

Il feed è pensato per funzionare con [SignPresenter](https://www.signpresenter.com), un'app di digital signage di terze parti. Incolla l'URL copiato in SignPresenter come feed esterno per visualizzare i contenuti della tua lezione corrente su uno schermo collegato.

Per la configurazione passo passo all'interno di SignPresenter, vedi [la guida di SignPresenter per Lessons.church](https://support.signpresenter.com/topics/lessons-dot-church.html). Anche la finestra rimanda a queste istruzioni.

## Usare invece le TV FreePlay

Se i tuoi schermi usano [FreePlay](../../freeplay/index.md), non ti serve l'URL del feed. La finestra **Feed di digital signage** rimanda a **admin.freeplay.church/calendar**, dove puoi programmare questo tipo di piano sulle tue TV FreePlay:

1. Fai clic sul link **admin.freeplay.church/calendar** nella finestra. FreePlay Admin usa lo stesso accesso di B1 Admin.
2. Scegli il calendario che seguono le tue TV e fai clic su **Aggiungi evento**.
3. Sotto **Riproduci**, scegli il tuo tipo di piano da **Piani di servizio**. È contrassegnato **(piano corrente)**.
4. Imposta i giorni e gli orari, poi fai clic su **Salva**.

Le TV riproducono ogni settimana il piano corrente di quel tipo di piano, agli orari che imposti. Funziona anche con le lezioni GO! Curriculum, inclusi i piani che hai personalizzato. FreePlay accede con l'account GO! Curriculum collegato al ministero in **Fornitori di contenuti** (vedi [Programmare le lezioni](./scheduling-lessons.md)), oppure con la connessione GO! Curriculum della chiesa se il ministero non ne ha una. Vedi [Programmare il calendario](../../freeplay/scheduled-mode/scheduling-the-calendar.md) per tutte le opzioni, e [Abbinare uno schermo](../../freeplay/scheduled-mode/pairing-a-screen.md) per aggiungere una TV.

:::note
L'URL del feed non include i contenuti multimediali di GO! Curriculum, perché quei contenuti richiedono l'accesso GO! Curriculum della tua chiesa. Per mostrare una lezione GO! Curriculum su una TV della hall o dell'aula, usa FreePlay.
:::

## Passi successivi

- Gestisci i piani che alimentano questo display di digital signage nella pagina [Piani](./plans.md)
- Programma i contenuti con [Lessons.church](./scheduling-lessons.md)
- Imposta le TV FreePlay su un calendario con la [Modalità programmata](../../freeplay/scheduled-mode/index.md)

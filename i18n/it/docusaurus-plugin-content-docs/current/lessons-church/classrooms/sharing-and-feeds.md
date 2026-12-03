---
title: "Pagine delle classi, feed e gruppi B1"
sidebar_label: "Condivisione e feed"
description: "Condividi le lezioni recenti o future di una classe di Lessons.church con genitori e insegnanti, collegala ai gruppi B1 e ottieni l'URL del feed per la segnaletica digitale."
---

# Pagine delle classi, feed e gruppi B1

<div class="article-intro">

Ogni classe nel portale di Lessons.church ha una pagina pubblica, un feed di playlist e due link facoltativi ai gruppi B1. Insieme, questi strumenti permettono ai genitori di vedere cosa hanno studiato i figli, agli insegnanti di vedere cosa li attende, e a una TV o a un lettore di segnaletica di mostrare la lezione programmata. Questa guida descrive ciascuno di essi e dove trovare i link.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- [Configura almeno una classe](./setting-up-classrooms.md) nel portale
- [Programma una lezione](./scheduling-lessons.md) per quella classe, così le pagine e i feed hanno qualcosa da mostrare

</div>

## Aprire il riquadro di iscrizione {#opening-the-subscribe-box}

1. Accedi e vai su **Programmi** (la pagina **Gestione classi** del portale).
2. Nel riquadro **Classi**, fai clic sull'icona **Iscriviti al feed** (RSS) accanto a una classe.
3. Si apre il riquadro **Iscriviti** sopra il programma, con tre sezioni: **Mostra nella tua classe**, **Usa con la segnaletica digitale** e **Condividi la lezione attuale**. Fai clic su **Fatto** per chiuderlo.

Ogni link nel riquadro è specifico per la classe su cui hai fatto clic.

## Mostrare nella tua classe {#display-in-your-classroom}

Il modo più semplice per riprodurre le lezioni programmate su una TV di classe è l'app gratuita [FreePlay](https://freeplay.church). Collegala alla tua chiesa e riprodurrà ciò che è presente nel programma della classe. Per la configurazione vedi la [documentazione di FreePlay](/docs/freeplay/). I leader seguono la lezione sul telefono tramite l'app B1, descritta in [Insegnare dall'app B1](../presenting/b1-teacher-view.md).

## Usare con la segnaletica digitale {#use-with-digital-signage}

Se usi già un software di segnaletica digitale, la classe ha un feed di playlist a cui puoi puntarlo:

1. Nel riquadro **Iscriviti**, sotto **Usa con la segnaletica digitale**, fai clic destro su **questo url** e copia il link. Ha la forma `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Aggiungilo al tuo software di segnaletica. Il riquadro rimanda alle istruzioni di SignPresenter per collegare un feed di Lessons.church; gli altri lettori che accettano un URL di playlist JSON funzionano allo stesso modo.

Il feed restituisce sempre i contenuti multimediali della lezione attualmente programmata per quella classe, quindi lo configuri una volta e segue il tuo programma.

## Condividi la lezione attuale {#share-your-current-lesson}

Ogni classe ha una pagina pubblica all'indirizzo `https://lessons.church/classroom/CLASSROOM_ID`. Nessuno deve accedere per aprirla.

- **Per genitori e studenti** -- Collega **questa pagina** (il primo link sotto **Condividi la lezione attuale**). Ha come titolo il nome della classe seguito da **Lezione** ed elenca le lezioni più recenti, fino a quattro, dalla più recente. Ogni voce mostra la data, l'immagine della lezione, il nome, il titolo e la descrizione; quando il curriculum include contenuti da portare a casa per i genitori, mostra anche **In sintesi**, **Versetto**, **Domanda** e l'eventuale nota facoltativa. Cliccando su una voce si apre la lezione completa.
- **Per gli insegnanti** -- Condividi il secondo link, che aggiunge `?upcoming=1` all'indirizzo. Quella versione elenca le prossime quattro lezioni programmate, la più vicina per prima, così gli insegnanti possono prepararsi in anticipo.

:::tip
La pagina mostra in cima il logo della tua chiesa, se ne è stato caricato uno in B1 Admin. Segui il link **qui** nel riquadro Iscriviti (apre le impostazioni di B1 Admin) per caricarne uno.
:::

## Collegare una classe ai gruppi B1 {#linking-a-classroom-to-b1-groups}

Il modulo di modifica della classe ha due campi facoltativi per i gruppi che collegano la classe all'app B1:

1. Nel riquadro **Classi**, fai clic sull'icona **Modifica classe** (matita).
2. Scegli un **Team di volontari (facoltativo)**. L'elenco mostra i team della tua chiesa da B1. I membri di quel team hanno accesso alle prossime lezioni della classe nell'app B1.
3. Scegli un **Gruppo genitori/studenti (facoltativo)**. L'elenco mostra i gruppi standard della tua chiesa. I membri di quel gruppo hanno accesso alle lezioni recenti nell'app B1.
4. Fai clic su **Salva**.

Lascia uno dei due campi su **Nessuno** se non lo usi. Vedi [Insegnare dall'app B1](../presenting/b1-teacher-view.md) per ciò che vedono i membri del team.

:::info
Le chiese che programmano le lezioni tramite i piani di servizio di B1 Admin vedono invece i contenuti da portare a casa per i genitori nella pagina del gruppo in B1. La pagina della classe descritta qui è per le chiese che programmano nel portale di Lessons.church.
:::

## Articoli correlati {#related-articles}

- [Configurare le classi](./setting-up-classrooms.md) -- Creare e modificare le classi
- [Programmare le lezioni](./scheduling-lessons.md) -- Inserire le lezioni nel calendario della classe
- [Insegnare dall'app B1](../presenting/b1-teacher-view.md) -- Come i volontari aprono le lezioni sul telefono
- [Gestire le lezioni](../admin/managing-lessons.md) -- Dove gli amministratori dei contenuti inseriscono i campi da portare a casa per i genitori

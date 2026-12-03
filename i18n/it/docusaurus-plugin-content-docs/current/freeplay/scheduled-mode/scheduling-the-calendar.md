---
title: "Programmare il calendario"
description: "Imposta nel Calendario di FreePlay Admin una programmazione settimanale o una tantum per riprodurre playlist, piani di servizio o cartelle del provider sui gruppi di schermi, con i loop predefiniti come riserva."
---

# Programmare il calendario

<div class="article-intro">

La pagina **Calendario** di FreePlay Admin controlla cosa riproduce ogni gruppo di schermi e quando. Aggiungi una programmazione per una playlist, un piano di servizio o una cartella del provider, e impostala per ripetersi ogni settimana oppure per essere riprodotta una sola volta. Quando non c'è nulla in programma, viene riprodotto il loop predefinito del gruppo.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Crea almeno un gruppo di schermi. Vedi [Gestire schermi e gruppi](./managing-screens.md#screen-groups)
- [Crea una playlist](./building-playlists.md), oppure avere un tipo di piano configurato in B1 Admin

</div>

## Leggere il calendario {#reading-the-calendar}

1. Vai su **Calendario**.
2. Scegli un gruppo di schermi dalle schede in alto. Ogni scheda mostra quante programmazioni ha il gruppo.
3. La vista settimanale va da lunedì a domenica, dalle 6:00 alle 22:00, in righe da mezz'ora. Una linea rossa indica l'ora attuale, e la colonna di oggi è evidenziata.
4. Usa le frecce per passare alla settimana precedente o successiva, oppure clicca su **Oggi** per tornare alla settimana corrente.

:::info
La griglia mostra solo le ore tra le 6:00 e le 22:00. Una programmazione che si svolge interamente al di fuori di questo intervallo viene comunque riprodotta sugli schermi, ma non la vedrai nella griglia. Aprila dagli orari del modulo **Aggiungi programmazione**, oppure tieni le programmazioni entro le ore visibili.
:::

Il sottotitolo della pagina mostra il fuso orario usato dal calendario. Le programmazioni seguono il fuso orario della tua chiesa, che imposti in B1 Admin in [Informazioni sulla chiesa](../../b1-admin/settings/church-settings.md#time-zone). Se la chiesa non ha un fuso orario impostato, FreePlay usa il fuso orario del tuo campus. Il calendario e le TV usano lo stesso fuso orario: un blocco inserito alle 9:00 nel calendario viene riprodotto alle 9:00 sullo schermo, anche se il tuo computer è impostato su un fuso orario diverso.

Le programmazioni sono colorate in base al tipo. Una legenda spiega i colori:

- **Loop predefinito** - Sfondo a tratteggio, mostrato dietro a tutto quando il gruppo ha un loop predefinito
- **Playlist**
- **Piano di servizio**
- **Cartella del provider**

Ogni blocco mostra il suo nome; i blocchi più alti mostrano anche gli orari, se si ripete (**settimanalmente** o **una volta**) e cosa succede quando termina in anticipo.

## Impostare il loop predefinito {#setting-the-default-loop}

Il loop predefinito viene riprodotto sugli schermi del gruppo ogni volta che non c'è nulla in programma.

1. Nella pagina **Calendario**, clicca su **Loop predefinito…** nell'intestazione. Se un loop predefinito è già impostato, il pulsante mostra **Loop predefinito:** seguito dal nome della playlist.
2. Scegli una **Playlist**, oppure scegli **Nessuno — lo schermo si spegne**.
3. Clicca su **Salva**.

## Aggiungere una programmazione {#adding-a-schedule}

Ci sono tre modi per iniziare una nuova programmazione:

- Clicca su uno spazio vuoto del calendario. Il modulo si apre con quel giorno e quella mezz'ora come **Inizio**, e una **Fine** un'ora dopo.
- Clicca su **Aggiungi programmazione** nell'intestazione. Il modulo si apre per oggi, dalle 9:00 alle 10:00.
- Scegli **Aggiungi programmazione** dalla barra dei comandi (**Ctrl+K** o **⌘K**).

Il modulo parte con la prima playlist selezionata, il giorno della settimana della data cliccata attivo sotto **Ripeti**, e **Ripeti fino all'ora di fine** impostato.

Poi compila il modulo:

1. **Riproduci** - Scegli cosa riprodurre:
   - **Playlist** - Qualsiasi playlist che hai creato
   - **Piani di servizio** - Un tipo di piano di B1 Admin, contrassegnato con **(piano attuale)**. Lo schermo riproduce ogni settimana il piano attualmente attivo per quel tipo di piano, incluse le lezioni di GO! Curriculum (anche quelle personalizzate), che usano l'accesso Go collegato al ministero del tipo di piano
   - **Cartella del provider…** - Apre **Scegli una cartella del provider**. Sfoglia fino a una cartella e clicca su **Usa questa cartella**. Per sceglierne una diversa più tardi, clicca su **Cambia**
2. **Ripeti** - Seleziona i giorni della settimana in cui questa programmazione viene riprodotta. Per una singola data, attiva invece **Una volta** e scegli la **Data**.
3. **Inizio** e **Fine** - Gli orari in cui la programmazione inizia e si ferma, a intervalli di 5 minuti. Se l'ora di fine è precedente a quella di inizio, la programmazione prosegue oltre la mezzanotte fino al giorno dopo.
4. **Se termina in anticipo** - Cosa fare quando il contenuto finisce prima dell'ora di fine:
   - **Ripeti fino all'ora di fine** - Ricomincia dall'inizio. Adatto ai loop di segnaletica, annunci e conti alla rovescia
   - **Ritmo dell'insegnante** - Le diapositive attendono il telecomando dell'insegnante. La lezione resta visibile oltre l'ora di fine fino all'ultima diapositiva
   - **Riproduci una volta, poi torna al loop predefinito**
5. Per le programmazioni ricorrenti, imposta **Inizia** alla prima data. Sotto **Termina**, scegli **Mai**, oppure scegli **Alla data** e inserisci una **Data di fine**.
6. Clicca su **Salva**.

:::info
**Ritmo dell'insegnante** ha sostituito la vecchia opzione "mantieni l'ultima diapositiva". Le programmazioni salvate con quell'opzione ora vengono riprodotte come ritmo dell'insegnante.
:::

Se manca qualcosa, il modulo ti dice cosa correggere, ad esempio **Scegli almeno un giorno, oppure passa a Una volta.** oppure **L'ora di fine deve essere successiva all'ora di inizio.**

## Modificare o eliminare una programmazione {#editing-or-deleting-a-schedule}

1. Clicca sul blocco della programmazione nel calendario. Si apre il modulo **Modifica programmazione**.
2. Modifica un qualsiasi campo e clicca su **Salva**, oppure clicca su **Elimina** per rimuovere la programmazione. Eliminare una programmazione settimanale rimuove tutte le settimane.

## Programmazioni sovrapposte {#overlapping-schedules}

Se due programmazioni si sovrappongono, il modulo mostra un avviso: **Si sovrappone a un'altra programmazione. Vince quella che inizia più tardi.** Mentre la programmazione più tardiva è in corso, gli schermi la riproducono. Quando termina, tornano alla programmazione precedente se è ancora in corso.

## Come gli schermi recepiscono le modifiche {#how-screens-pick-up-changes}

Gli schermi abbinati scaricano tutto ciò che è programmato per i successivi 7 giorni e controllano da soli se ci sono modifiche circa ogni 10 minuti mentre riproducono, e ogni volta che FreePlay si avvia. Non devi toccare la TV dopo aver modificato il calendario. Per vedere quando uno schermo ha tutto ciò di cui ha bisogno, controlla **Pronto fino a** nella [pagina Schermi](./managing-screens.md).

## Articoli correlati {#related-articles}

- **[Creare playlist](./building-playlists.md)** - Crea le playlist che programmi
- **[Riproduzione pianificata sulla TV](./scheduled-playback.md)** - Come funzionano sulla TV le lezioni a ritmo dell'insegnante e il telecomando
- **[Gestire schermi e gruppi](./managing-screens.md)** - Aggiungi gruppi e controlla i download di ciascuno schermo
- **[Mantenere solo una parte di ogni lezione](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Riduci ogni lezione programmata di un tipo di piano alle parti che la tua sala riproduce

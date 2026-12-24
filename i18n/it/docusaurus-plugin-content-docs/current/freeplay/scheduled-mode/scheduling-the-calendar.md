---
title: "Programmare il calendario"
description: "Aggiungi calendari in FreePlay Admin, collega gli schermi e programma eventi settimanali o singoli che riproducono playlist, piani di servizio o cartelle dei fornitori, con un loop predefinito tra un evento e l'altro."
---

# Programmare il calendario

<div class="article-intro">

La pagina **Calendari** di FreePlay Admin controlla cosa riproducono i tuoi schermi e quando. Ogni calendario è una programmazione settimanale, di solito per un unico luogo come la Hall o l'Ala dei bambini, e ogni schermo collegato riproduce ciò che è in programma. Aggiungi un evento per una playlist, un piano di servizio o una cartella di un fornitore, e impostalo per ripetersi ogni settimana o per essere riprodotto una sola volta. Tra un evento e l'altro viene riprodotto il loop predefinito del calendario.

</div>

## Video tutorial

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Accedi a FreePlay Admin su [admin.freeplay.church](https://admin.freeplay.church)
- [Crea una playlist](./building-playlists.md), oppure configura un tipo di piano in B1 Admin

</div>

## Aggiungere un calendario

1. Vai su **Calendari**.
2. Se non hai ancora un calendario, clicca su **Aggiungi calendario**. Altrimenti clicca sulla scheda **Aggiungi calendario** alla fine delle schede dei calendari.
3. Inserisci un **Nome**, di solito un luogo, come "Hall" o "Ala bambini".
4. Scegli una playlist per il **Loop predefinito**, oppure lascia **Nessuno — gli schermi si spengono**. Il loop predefinito viene riprodotto ogni volta che non c'è nulla in programma.
5. Clicca su **Aggiungi calendario**.

Puoi anche aggiungere un calendario mentre associ o modifichi uno schermo, scegliendo **＋ Nuovo calendario…** nel campo **Calendario**, oppure scegliendo **Aggiungi calendario** dalla palette dei comandi (**Ctrl+K** oppure **⌘K**).

:::info
I calendari si chiamavano un tempo **gruppi di schermi** e venivano gestiti da una vista **Gruppi** nella pagina **Schermi**. Ogni gruppo è ora un calendario nella pagina **Calendari**, con gli stessi schermi, programmazione e loop predefinito. I vecchi link al calendario o alla vista dei gruppi aprono la pagina **Calendari**.
:::

## Leggere un calendario

1. Vai su **Calendari**.
2. Scegli un calendario dalle schede in alto.
3. Sotto le schede, un riepilogo mostra:
   - **Schermi in questo calendario** - Ogni schermo collegato. Clicca su uno per aprirlo. Se non ce ne sono, clicca su **Collega uno schermo** per aprire il modulo di collegamento con questo calendario già selezionato
   - **Tra un evento e l'altro** - **Riproduce** seguito dal nome del loop predefinito, oppure **Gli schermi si spengono**. Clicca su **Cambia** o **Imposta un loop predefinito** per sceglierne uno
   - **Sincronizza schermi** - Mostrato quando ci sono schermi nel calendario. Vedi [Come gli schermi recepiscono le modifiche](#how-screens-pick-up-changes)
   - **Impostazioni** - Rinomina il calendario, cambia il suo loop predefinito oppure eliminalo
4. La vista settimanale va da lunedì a domenica in righe da mezz'ora, dalle 6:00 alle 22:00. Se un evento inizia prima o finisce dopo, la griglia si allarga per mostrarlo. Una linea rossa indica l'ora attuale, e la colonna di oggi è evidenziata.
5. Usa le frecce per passare alla settimana precedente o successiva, oppure clicca su **Oggi** per tornare alla settimana corrente.

Il sottotitolo della pagina mostra il fuso orario usato dal calendario. Gli eventi seguono il fuso orario della tua chiesa, che imposti in B1 Admin in [Informazioni sulla chiesa](../../b1-admin/settings/church-settings.md#time-zone). Se la tua chiesa non ha un fuso orario impostato, FreePlay usa il fuso orario del tuo campus. Il calendario e i tuoi TV usano lo stesso fuso orario, quindi un blocco programmato alle 9:00 nel calendario viene riprodotto alle 9:00 sullo schermo, anche se il tuo computer è impostato su un altro fuso orario.

Gli eventi sono colorati in base al tipo. Una legenda spiega i colori:

- **Loop predefinito** - Sfondo a tratteggio, mostrato dietro tutto quando il calendario ha un loop predefinito
- **Playlist**
- **Piano di servizio**
- **Cartella del fornitore**

Ogni blocco mostra il suo nome, e i blocchi più alti mostrano anche gli orari, se si ripete (**settimanale** oppure **una volta**) e cosa succede quando finisce in anticipo. Le cartelle dei fornitori mostrano il nome della cartella.

## Aggiungere un evento

Ci sono tre modi per iniziare un nuovo evento:

- Clicca su uno spazio vuoto del calendario. Il modulo si apre con quel giorno e quella mezz'ora come **Inizio**, e una **Fine** un'ora dopo.
- Clicca su **Aggiungi evento** nell'intestazione. Il modulo si apre per oggi, dalle 9:00 alle 10:00.
- Scegli **Aggiungi evento al calendario** dalla palette dei comandi (**Ctrl+K** oppure **⌘K**).

Il titolo del modulo indica il calendario, ad esempio **Aggiungi evento · Hall**. Inizia con la prima playlist selezionata, il giorno della settimana cliccato attivo e **Ripeti fino all'ora di fine**.

Poi compila il modulo:

1. **Riproduci** - Scegli cosa riprodurre:
   - **Playlist** - Qualsiasi playlist che hai creato
   - **Piani di servizio** - Un tipo di piano di B1 Admin, contrassegnato come **(piano attuale)**. Lo schermo riproduce il piano della settimana per quel tipo di piano, incluse le lezioni GO! Curriculum (anche quelle personalizzate), che usano l'accesso Go collegato al ministero del tipo di piano
   - **Cartella del fornitore…** - Apre **Scegli una cartella del fornitore**. Naviga fino a una cartella e clicca su **Usa questa cartella**. Per sceglierne un'altra in seguito, clicca su **Cambia**
2. **Si ripete ogni settimana il** - Seleziona i giorni della settimana in cui l'evento viene riprodotto. Per una data singola, attiva invece **Una sola volta** (l'intestazione cambia in **Si verifica una volta**) e scegli la **Data**.
3. **Inizio** e **Fine** - Gli orari di inizio e fine, a passi di 5 minuti. Se l'ora di fine è precedente a quella di inizio, l'evento va oltre la mezzanotte fino al giorno successivo, e il modulo mostra **Va oltre la mezzanotte fino al giorno successivo.**
4. **Modalità di riproduzione** - Come avanzano le diapositive e cosa fare quando il contenuto finisce:
   - **Ripeti fino all'ora di fine** - Ricomincia dall'inizio. Ideale per loop di segnaletica, annunci e conto alla rovescia
   - **Ritmo dell'insegnante** - Le diapositive attendono il telecomando dell'insegnante. La lezione resta visibile oltre l'ora di fine finché non termina l'ultima diapositiva
   - **Riproduci una volta, poi torna al loop predefinito**
5. Per gli eventi ripetuti, imposta **Inizia** alla prima data. Sotto **Termina**, scegli **Mai**, oppure **In una data** e inserisci una **Data di fine**.
6. Clicca su **Salva**.

:::info
**Ritmo dell'insegnante** ha sostituito la vecchia opzione "mantieni l'ultima diapositiva". Gli eventi salvati con quell'opzione ora vengono riprodotti come ritmo dell'insegnante.
:::

Se manca qualcosa, il modulo ti dice cosa correggere, ad esempio **Seleziona almeno un giorno, oppure attiva Una sola volta.** oppure **L'ora di fine non può essere uguale a quella di inizio.**

## Modificare o eliminare un evento

1. Clicca sul blocco dell'evento nel calendario. Si apre il modulo **Modifica evento**.
2. Cambia qualsiasi campo e clicca su **Salva**, oppure clicca su **Elimina** per rimuovere l'evento.
3. Per un evento che si ripete, FreePlay Admin chiede se eliminarlo, oppure se cambiare cosa viene riprodotto, i suoi orari o come viene riprodotto, per **Solo questa settimana** o **Ogni settimana**. Le modifiche ai suoi giorni o alle sue date si applicano sempre a tutto l'evento.

## Eventi sovrapposti

Se due eventi si sovrappongono, il modulo mostra un avviso: **Si sovrappone a un altro evento. Vince quello che inizia più tardi.** Mentre l'evento successivo è in corso, gli schermi lo riproducono. Quando finisce, tornano all'evento precedente se è ancora in corso.

## Rinominare o eliminare un calendario

1. Seleziona la scheda del calendario e clicca su **Impostazioni**. Si apre la finestra **Impostazioni calendario**.
2. Cambia il **Nome** o il **Loop predefinito** e clicca su **Salva**.
3. Per rimuovere il calendario, clicca su **Elimina** e conferma.

:::warning
Eliminare un calendario elimina anche i suoi eventi. Gli schermi collegati si spengono finché non li sposti in un altro calendario. La conferma indica quanti schermi lo seguono.
:::

Per spostare uno schermo in un altro calendario, modifica lo schermo. Vedi [Modificare uno schermo](./managing-screens.md#editing-a-screen).

## Come gli schermi recepiscono le modifiche {#how-screens-pick-up-changes}

Gli schermi collegati scaricano tutto ciò che è programmato per i successivi 7 giorni. Controllano in FreePlay Admin eventuali modifiche al calendario, alle playlist e ai piani circa ogni 5 minuti. Il contenuto dei fornitori esterni collegati viene aggiornato ogni volta che FreePlay si avvia o si risveglia, ogni 15 minuti mentre riproduce una cartella di un fornitore programmata (come una cartella di segnaletica di Dropbox o Google Drive), e ogni 4 ore quando è inattivo oppure riproduce playlist o piani.

Per recuperare prima i nuovi contenuti dei fornitori, clicca su **Sincronizza schermi** nel calendario. Ogni schermo collegato controlla la presenza di nuovi contenuti entro 5 minuti. Per sincronizzare un singolo schermo, clicca su **Sincronizza ora** nella sua pagina. Non devi toccare il TV dopo aver modificato il calendario. Per vedere quando uno schermo ha tutto ciò che gli serve, controlla **Pronto fino a** nella [pagina Schermi](./managing-screens.md).

## Articoli correlati

- **[Creare playlist](./building-playlists.md)** - Crea le playlist da programmare
- **[Collegare uno schermo](./pairing-a-screen.md)** - Collega un TV a un calendario
- **[Riproduzione programmata sul TV](./scheduled-playback.md)** - Come funzionano sul TV le lezioni a ritmo dell'insegnante e il telecomando
- **[Gestire gli schermi](./managing-screens.md)** - Sposta uno schermo in un altro calendario e controlla i suoi download
- **[Mantenere solo una parte di ogni lezione](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** - Taglia ogni lezione programmata di un tipo di piano alle parti che riproduce la tua sala

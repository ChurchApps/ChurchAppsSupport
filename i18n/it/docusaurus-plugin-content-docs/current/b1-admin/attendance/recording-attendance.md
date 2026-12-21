---
title: "Registrare le presenze"
description: "Registra le presenze di ogni incontro di gruppo in B1 Admin: crea una sessione, segna i presenti, salva le note e stampa l'elenco o esporta in foglio di calcolo."
---

# Registrare le presenze

<div class="article-intro">

Una volta configurate le sedi, gli orari dei culti e i gruppi, puoi registrare manualmente le presenze dopo ogni incontro. B1 Admin organizza le presenze per **sessioni** -- una sessione per gruppo per ogni data di incontro. Crei la sessione, segni chi era presente e i dati confluiscono direttamente nei report sulle presenze.

</div>

## Video di formazione

<YouTube id="gS8h2rhyMys" title="Registrare e monitorare le presenze in B1" next="Creare piani e pianificare i volontari in B1" nextUrl="/docs/b1-admin/serving/plans" />

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Le tue sedi, gli orari dei culti e i gruppi devono essere configurati. Vedi [Configurazione presenze](setup.md) se non l'hai ancora fatto.
- I gruppi che vuoi monitorare devono avere attivo **Monitora presenze**. Vedi [Configurazione presenze](setup.md) per i dettagli.
- Ti serve il permesso **Modifica presenze** per aggiungere sessioni e salvare le presenze in B1 Admin. Il permesso **Visualizza presenze** ti consente di aprire le sessioni e vedere chi era presente senza modificare nulla. I volontari che hanno solo **Visualizza solo i nomi delle persone** per le persone possono comunque registrare le presenze in questo modo -- aprono le classi da **Gruppi** e vedono i membri solo per nome. Vedi [Solo nomi delle persone](../settings/roles-permissions.md#people-names-only).

</div>

:::info
I leader di gruppo possono vedere le sessioni e le presenze del proprio gruppo in B1 Admin senza alcun permesso sulle presenze. Per registrare le presenze e scrivere le note dell'incontro direttamente, i leader usano la pagina del gruppo su B1.church. Vedi [Dettagli del gruppo](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).
:::

## Attivare il monitoraggio delle presenze dalla pagina del gruppo {#turning-on-attendance-tracking-from-the-group-page}

Le sessioni sono disponibili solo per i gruppi con **Monitora presenze** attivo. Quando è disattivato, la sezione **Sessioni** della [pagina del gruppo](../groups/group-page.md#sessions) indica "Attiva il monitoraggio delle presenze per registrare le sessioni e i check-in di questo gruppo", e facendo clic su **Tutte le sessioni** compare **Il monitoraggio delle presenze non è attivato**. Chi ha il permesso **Modifica gruppi** può fare clic su **Attiva presenze** in uno dei due punti per attivarlo subito, senza aprire le impostazioni del gruppo; l'elenco delle sessioni compare appena il salvataggio è completato. Per disattivarlo di nuovo, imposta **Monitora presenze** su **No** nelle impostazioni del gruppo. Vedi [Configurare le impostazioni del gruppo](../groups/creating-groups.md#configuring-group-settings).

## Creare una sessione

Una sessione rappresenta un'occorrenza dell'incontro di un gruppo -- ad esempio la tua classe dalla K alla 3ª elementare in una specifica domenica.

1. Apri **B1 Admin**, apri il [menu di navigazione rapida](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra), espandi **Persone** e clicca su **Gruppi**.
2. Seleziona il gruppo per cui vuoi registrare le presenze.
3. Nella sezione **Sessioni** della pagina del gruppo, clicca su **Tutte le sessioni**.
4. Clicca su **Nuovo** per creare una nuova sessione.
5. Se il gruppo è assegnato a un orario di culto, scegli l'**Orario del culto**. Se si tratta di un gruppo non pianificato, questo campo non comparirà.
6. Seleziona la **Data della sessione** -- può essere oggi, una data passata o una data futura.
7. Clicca su **Salva**.

### Aggiungere le sessioni per ogni classe di un orario di culto {#adding-sessions-for-every-class-in-a-service-time}

Se altri gruppi si incontrano nello stesso orario di culto (ad esempio tutte le classi dei bambini alla domenica alle 9:00), puoi creare le loro sessioni in un solo passaggio invece di visitare ogni gruppo.

1. Segui i passaggi sopra e scegli un **Orario del culto**.
2. Seleziona **Aggiungi anche per gli altri _N_ gruppi in _orario del culto_**. La casella indica quanti altri gruppi sono assegnati a quell'orario di culto. Compare solo quando si aggiunge una nuova sessione e almeno un altro gruppo si incontra in quell'orario.
3. Clicca su **Salva**.

Viene creata una sessione per il gruppo corrente e per ciascuno degli altri gruppi nella stessa data e allo stesso orario di culto. I gruppi che hanno già una sessione per quella data e quell'orario vengono saltati, quindi non otterrai dei duplicati.

:::tip
Puoi creare sessioni per date passate per recuperare le presenze che non hai ancora registrato, oppure crearle in anticipo così sono pronte quando il tuo gruppo si incontra.
:::

## Sfogliare le sessioni {#browsing-sessions}

L'elenco **Sessioni** a sinistra della vista mostra le sessioni del gruppo, dalla più recente, con il conteggio delle sessioni elencate:

- I **pulsanti per anno** sopra l'elenco lo filtrano per un anno. All'apertura dell'elenco è selezionato l'anno più recente; quando il gruppo ha sessioni in più anni, fai clic su **Tutti gli anni** per vederle tutte.
- Ogni riga mostra la **data** della sessione e il giorno della settimana, il suo orario di culto quando ne ha uno e, a destra, il numero di persone registrate come presenti. Le sessioni con data futura mostrano **prossima** invece di un conteggio, e la sessione selezionata è contrassegnata come **Attiva**. I conteggi compaiono per le persone che possono visualizzare le presenze e per i leader del gruppo.
- Gli elenchi lunghi sono suddivisi in pagine da 25; usa i numeri di pagina in fondo all'elenco.
- Quando apri la vista, viene selezionata per te la sessione più recente che non è futura. Fai clic su un'altra riga per aprire l'elenco delle presenze di quella sessione a destra.

Il pulsante **Nuovo** in fondo all'elenco (visibile con il permesso **Modifica presenze**) aggiunge una sessione, come descritto sopra. Se il gruppo non ha ancora sessioni, l'elenco ti ricorda di assegnare il gruppo a un orario di culto in **Persone > Presenze > Configurazione**; l'operazione è facoltativa, ma ti permette di scegliere un **Orario del culto** per ogni sessione.

## Modificare o eliminare una sessione {#editing-or-deleting-a-session}

1. Nell'elenco **Sessioni**, fai clic sull'icona **Modifica** (matita) sulla riga della sessione. Il modulo **Modifica sessione** si apre sopra l'elenco delle presenze.
2. Cambia l'**Orario del culto** (per i gruppi assegnati a uno), la **Data della sessione** o le **Note**, e fai clic su **Salva**. L'elenco delle sessioni e l'elenco delle presenze si aggiornano di conseguenza.
3. Per rimuovere invece la sessione, fai clic su **Elimina** in fondo al modulo e conferma. La sessione scompare dal gruppo e le sue presenze non vengono più conteggiate nei report, quindi [esportala](#exporting-attendance-to-a-spreadsheet) prima se ti serve una copia.

Modificare ed eliminare le sessioni richiede il permesso **Modifica presenze**.

## Note della sessione {#session-notes}

Ogni sessione può avere delle note -- un riepilogo di quanto è stato trattato, annunci o richieste di preghiera.

1. Quando aggiungi una sessione, oppure dopo aver cliccato sull'icona **Modifica** (matita) accanto a una sessione nell'elenco, scrivi nella casella **Note (cosa è stato trattato, annunci, richieste di preghiera)** sotto la data. La barra degli strumenti ti permette di aggiungere testo in grassetto, elenchi e link.
2. Clicca su **Salva**.

Le note compaiono in cima all'elenco delle presenze della sessione. Sono anche le note dell'incontro che i membri del gruppo leggono nella sezione **Incontri** della pagina del gruppo su B1.church, dove anche i leader del gruppo possono scriverle e modificarle. Vedi [Dettagli del gruppo](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).

## Segnare le presenze

Seleziona una sessione per vedere il suo elenco di presenze, intestato **Presenze per** con il nome del gruppo e, sotto, la data della sessione e l'orario del culto. Accanto all'intestazione compare il numero di persone già registrate come presenti, insieme al conteggio dei **volontari** registrati al check-in, quando ce ne sono. Ogni membro del gruppo è elencato con una casella di controllo, ordinato per cognome, e chiunque sia già registrato come presente è spuntato. Una colonna **Tipo** mostra un'etichetta **Volontario** o **Ospite** per i check-in al kiosk e un'etichetta **Ospite** per chiunque non sia membro del gruppo.

1. Spunta la casella accanto a ogni persona presente. Usa **Seleziona tutti** o **Deseleziona tutti** per cambiare tutti in una volta.
2. Il conteggio sopra l'elenco (ad esempio "12 di 15 presenti") si aggiorna man mano che spunti le caselle.
3. Clicca su **Salva presenze**. Nulla viene registrato finché non salvi, e un messaggio conferma quando il salvataggio è completato. Se provi a chiudere o ricaricare la scheda del browser mentre un salvataggio è ancora in corso, il browser ti avvisa prima, così le modifiche non vanno perse.

Deselezionare una persona che era già registrata come presente e poi salvare la rimuove dalla sessione. Il pulsante **Salva presenze** resta disattivato finché non modifichi almeno una casella, e le caselle sono in sola lettura per chi non ha il permesso **Modifica presenze**.

### Aggiungere visitatori

Per registrare una persona che non è membro del gruppo, cercala nel riquadro **Aggiungi persona** sotto l'elenco delle presenze. Se non è ancora nel tuo database, puoi crearla dalla ricerca. In entrambi i casi viene aggiunta all'elenco già spuntata. Clicca su **Salva presenze** per registrarla.

## Dettagli del check-in {#check-in-details}

Quando le persone si registrano a un [kiosk B1 Checkin](check-in.md) o tramite [self check-in](../../b1-church/checkin/self-checkin.md), l'elenco delle presenze della sessione mostra colonne aggiuntive accanto a ogni nome:

| Colonna | Cosa mostra |
|--------|---------------|
| **Registrato alle** | L'orario in cui la persona si è registrata. Sempre visibile. |
| **Registrato da** | L'adulto che ha registrato la famiglia. Al kiosk è l'adulto il cui nome o numero di telefono è stato cercato; per il self check-in è il membro che aveva effettuato l'accesso. Vuoto quando nessun adulto chiaro ha effettuato la ricerca (ad esempio quando è stato cercato il nome di un bambino). |
| **Check-out alle** | L'orario in cui il bambino è stato sottoposto al check-out a una postazione Check-in assistito o Check-out. |
| **Ritirato da** | Il nome scelto nella schermata di check-out del kiosk. Un ritiro non autorizzato sbloccato da un membro dello staff compare come "OVERRIDE:" seguito dal nome e, tra parentesi, dall'ID della postazione o dell'account dello staff che lo ha registrato. |

**Registrato da**, **Check-out alle** e **Ritirato da** compaiono solo quando almeno una persona della sessione ha un valore. Le persone segnate come presenti a mano mostrano un trattino.

Le stesse colonne compaiono nella cronologia completa delle presenze di una persona: apri il suo profilo, trova il riepilogo **Presenze** e fai clic su **Tutti gli anni**. Vedi [Aggiungere persone](../people/adding-people.md) per il resto del profilo.

:::tip
Per vedere tutti quelli che sono in una stanza oggi, con l'indicazione di chi non è ancora stato ritirato, fai clic su **Oggi** accanto alla stanza nella [pagina Presenze](index.md#seeing-who-is-in-a-room-today).
:::

## Verificare quali gruppi devono ancora registrare le presenze

Quando più classi si incontrano nello stesso orario di culto, puoi vedere a colpo d'occhio quali devono ancora inserire le presenze per quella data.

1. Apri una sessione che ha un orario di culto.
2. Clicca su **Chi deve ancora registrare le presenze** in cima all'elenco delle presenze.
3. Una finestra elenca ogni gruppo assegnato a quell'orario di culto, con un riepilogo come "5 di 8 gruppi inseriti" in alto.

I gruppi senza nessuno segnato come presente per quella data mostrano un'etichetta **Non inserito** e sono elencati per primi. I gruppi che hanno presenze mostrano **Inserito** con il numero di persone segnate come presenti (ad esempio "Inserito (12)"). Clicca sul nome di un gruppo per aprire le sue sessioni con la sessione della stessa data già selezionata, così puoi registrarne subito le presenze. Se il gruppo non ha ancora una sessione per quella data, si apre il suo elenco di sessioni così puoi aggiungerla.

:::tip
Abbina questa funzione a **Stampa tutte le classi** e [all'aggiunta di sessioni per ogni classe di un orario di culto](#adding-sessions-for-every-class-in-a-service-time): crea le sessioni, consegna i fogli di appello, poi usa **Chi deve ancora registrare le presenze** per vedere quali fogli non sono ancora stati inseriti.
:::

## Stampare un foglio di appello {#printing-a-roll-sheet}

Un foglio di appello è un elenco stampabile della classe che gli insegnanti possono segnare a mano e restituirti per inserire i dati in seguito. Ogni foglio mostra il logo della tua chiesa (il **Logo per sfondo chiaro** di [Sito web > Aspetto](../website/appearance.md), se ne hai caricato uno) con il nome della chiesa sotto, la classe, una grande riga **Data** sotto il nome della classe e l'orario del culto. I membri sono elencati in due colonne (si legge prima la colonna di sinistra, poi quella di destra) così stanno più nomi in una pagina, e ogni membro ha le caselle **Presente** e **Assente**. Ci sono righe vuote per i visitatori e un'area **Insegnante / Note**.

- **Da una sessione** -- Clicca sull'icona **Stampa foglio di appello** (stampante) in cima all'elenco delle presenze della sessione. Il foglio riporta la data della sessione e mostra l'orario di culto della sessione. L'icona compare per le persone con il permesso **Visualizza membri del gruppo** e per i leader del gruppo.
- **Tutte le classi di un culto** -- Se la sessione ha un orario di culto, clicca su **Stampa tutte le classi** per stampare un foglio per ogni classe assegnata a quell'orario. Ogni classe viene stampata nella propria pagina. Questa operazione richiede il permesso **Visualizza membri del gruppo**.
- **Dall'elenco dei membri** -- Nella pagina del gruppo, clicca su **Tutti i membri**, poi clicca sull'icona **Stampa foglio di appello** sopra l'elenco dei membri e scegli **Foglio presenze** per stampare un foglio senza data. Lo stesso menu contiene un layout **Elenco contatti** con il telefono, l'email e l'indirizzo di ciascun membro -- vedi [Stampare l'elenco dei membri](../groups/group-members.md#printing-the-member-list).

Il foglio si apre in una nuova scheda e la finestra di stampa del browser compare automaticamente.

## Esportare le presenze in un foglio di calcolo {#exporting-attendance-to-a-spreadsheet}

Puoi scaricare un registro della sessione come file CSV da usare in Excel, Numbers o Fogli Google.

1. Apri la sessione che vuoi esportare.
2. Clicca sul pulsante **Esporta** in cima all'elenco delle presenze. Compare quando nella sessione è registrata almeno una persona, per chi ha il permesso **Visualizza presenze**.
3. Apri il file scaricato (con il nome del gruppo, ad esempio `Kids Room 1_visits.csv`) nella tua applicazione di fogli di calcolo.

Il file contiene una riga per membro del gruppo con il nome e se era presente o assente, più la data della sessione e le note della sessione. Per le persone che si sono registrate al kiosk o dal telefono, contiene anche i dettagli del check-in: **checkinTime**, **checkedInBy**, **checkoutTime**, **pickedUpBy** e **checkinType** (member, guest o volunteer).

## Visualizzare le presenze registrate

Dopo aver registrato le sessioni, i dati compaiono nei tuoi report sulle presenze.

- **Scheda Andamento presenze** (sotto **Tutti gli anni** nella pagina Presenze) -- mostra le tendenze generali della chiesa nel tempo. Vedi [Monitorare le presenze](tracking-attendance.md).
- **Scheda Presenze per gruppo** -- mostra le presenze suddivise per singolo gruppo. Vedi [Report sulle presenze](../reports/attendance-reports.md#group-attendance).

:::tip
Se una sessione che hai appena creato non compare subito nei report, assicurati che la data della sessione rientri nell'intervallo di date selezionato nei filtri del report.
:::

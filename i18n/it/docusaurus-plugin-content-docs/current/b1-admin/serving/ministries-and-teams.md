---
title: "Ministeri, team e tipi di piano"
description: "Configura l'area Serving in B1 Admin: crea ministeri, aggiungi team di servizio e responsabili, crea e modifica i tipi di piano e collega i fornitori di contenuti prima di creare il tuo primo piano."
---

# Ministeri, team e tipi di piano

<div class="article-intro">

Tutto ciò che riguarda Serving si basa su tre elementi. Un **ministero** è un reparto come Lode o Bambini; possiede i propri tipi di piano, team e fornitori di contenuti. Un **team di servizio** è un gruppo di volontari all'interno di un ministero da cui possono essere coperte le posizioni. Un **tipo di piano** è un tipo di culto ricorrente all'interno di un ministero, come "Domenica alle 9" o "Elementari", e contiene i piani veri e propri. Configuralo una volta e ogni settimana il piano si costruisce su di esso.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Aggiungi i tuoi volontari alla [rubrica persone](../people/adding-people.md)
- Per creare ministeri e team ti serve l'autorizzazione **Modifica gruppi** (vedi [Ruoli e autorizzazioni](../settings/roles-permissions.md)); ministeri e team sono gruppi dietro le quinte
- Per creare tipi di piano ti serve l'autorizzazione **Modifica piani** oppure essere responsabile del ministero

</div>

## La pagina Serving

Apri il [menu di salto](../introduction.md#getting-around-with-the-jump-menu) (la barra di ricerca in alto a sinistra di B1 Admin), espandi **Serving** e fai clic su **Piani**. La pagina è organizzata per ministero:

- I tuoi ministeri compaiono come schede in alto. Fai clic su una scheda per lavorare in quel ministero; il suo nome diventa il titolo della pagina.
- Se sei un amministratore, l'interruttore **Miei** / **Tutti** decide quali schede vedi. **Miei** mostra i ministeri a cui appartieni più qualsiasi ministero senza ancora membri; **Tutti** mostra ogni ministero. Se scegli un ministero di cui non fai parte e torni a **Miei**, la pagina ti avvisa: *"I tuoi ministeri sono nascosti perché non ne fai parte. Scegli "Tutti" sopra per vederli."*
- Quando la tua chiesa ha più di sei ministeri, compare una casella **Trova un ministero** per filtrare le schede per nome.
- Il ministero selezionato mostra tre riquadri: **Tipi di piano** e **Team di servizio** affiancati, e **Fornitori di contenuti** sotto. Il riquadro **Fornitori di contenuti** è mostrato solo alle persone con l'autorizzazione **Modifica piani**.

Lo staff che non è amministratore vede solo i ministeri a cui appartiene. I responsabili di un ministero possono creare tipi di piano e piani e gestire il team di servizio per esso senza l'autorizzazione Modifica piani. Gli altri membri possono visualizzarne i piani ma non modificarli.

## Creare un ministero

1. Nella pagina Serving, fai clic su **Aggiungi ministero** in alto a destra. Il modulo **Nuovo ministero** si apre sotto le schede.
2. Inserisci un **Nome** (ad esempio "Lode" o "Ministero dei bambini").
3. Fai clic su **Aggiungi**.

Vieni aggiunto automaticamente come membro del nuovo ministero, quindi compare subito in **Miei**. Il pulsante **Aggiungi ministero** è visibile solo a chi ha l'autorizzazione **Modifica gruppi**.

### Modificare un ministero e i suoi responsabili

Fai clic su **Modifica ministero** in cima alla pagina Serving per aprire la pagina del gruppo del ministero. Un ministero è un gruppo con l'etichetta *ministero*, quindi lo gestisci come qualsiasi altro gruppo:

- Aggiungi o rimuovi sotto **Membri** lo staff e i volontari che ne fanno parte (vedi [Membri del gruppo](../groups/group-members.md)). I membri di un ministero possono visualizzarne i piani in B1 Admin, e i suoi responsabili possono modificarli. Le persone non possono unirsi a un ministero da sole su B1.church, qualunque sia l'impostazione **Enrollment**.
- Fai clic sulla stella (**Rendi responsabile**) accanto a un membro per contrassegnarlo come responsabile. I responsabili del ministero sono coloro a cui B1 invia una notifica quando un volontario accetta o rifiuta un incarico, quando una lezione programmata non può essere ridotta come previsto e quando vengono inviati gli [avvisi di copertura dei responsabili](./plans.md#leader-gap-alerts). Un passaggio di chiamata [Conferma incarico di servizio](./workflows.md#serving-assignment-confirmations) senza un assegnatario predefinito ricade anch'esso sul responsabile del ministero.
- Usa il pulsante **Modifica** del gruppo per rinominare il ministero o eliminarlo.

## Creare i team di servizio {#creating-serving-teams}

I team di servizio sono i bacini di volontari da cui attingono le posizioni. Un team appartiene a un solo ministero.

1. Seleziona la scheda del ministero nella pagina Serving.
2. Nel riquadro **Team di servizio**, fai clic su **Crea team di servizio** (oppure **Nuovo team di servizio** quando il ministero ha almeno un team). Si apre il modulo **Nuovo team**.
3. Inserisci un **Nome** (ad esempio "Voci", "Audio e media" o "Accoglienza") e fai clic su **Aggiungi**.

Il riquadro elenca ogni team con il numero di **Membri**. Fai clic sul nome di un team per aprirlo. La pagina di un team mostra due cose:

- **Membri** -- cerca persone e aggiungile, rimuovile o contrassegnale come responsabili con la stella (**Rendi responsabile**). Vedi [Membri del gruppo](../groups/group-members.md).
- **Date di indisponibilità** -- le date in cui i membri hanno detto di non poter servire, con **Aggiungi blocco** per registrare una data per conto di un volontario. Vedi [Date di indisponibilità](./plans.md#block-out-dates).

Quando aggiungi una posizione a un piano, scegli uno di questi team come suo **Gruppo volontari**. Solo i membri di quel team vengono proposti nella finestra **Assegna posizione** e considerati da **Assegnazione automatica**, quindi conviene mantenere i team piccoli e specifici (uno per i cantori, uno per l'audio e così via) invece di un unico grande team "Lode".

:::tip
Un team può essere usato dalle posizioni di qualsiasi tipo di piano del suo ministero, quindi ti basta un solo team "Audio e media" anche se gestisci un piano delle 9 e uno delle 11.
:::

## Creare un tipo di piano

Un tipo di piano raggruppa i piani di un unico culto ricorrente. Promemoria, avvisi per i responsabili, modelli, gruppi associati, il feed della segnaletica e la riduzione delle lezioni si impostano tutti per tipo di piano.

1. Seleziona la scheda del ministero nella pagina Serving.
2. Nel riquadro **Tipi di piano**, fai clic su **Crea tipo di piano** (oppure **Aggiungi tipo di piano** quando ne esiste già uno). Si apre la finestra **Aggiungi tipo di piano**.
3. Inserisci il **Nome del tipo di piano** -- il nome del culto, come "Culto della domenica mattina", "Giovani del mercoledì" o "Elementari".
4. Fai clic su **Salva**.

Il tipo di piano ora compare nel riquadro con due link: **Panoramica** apre la griglia della [Panoramica dei piani](./plans-overview.md) per quel tipo, e **Modifica** riapre la finestra. Fai clic sul nome del tipo di piano per aprire la sua pagina.

### La pagina del tipo di piano

La pagina del tipo di piano elenca i suoi piani ed è dove inizia la maggior parte del lavoro settimanale. In alto:

- **Piani** torna alla pagina Serving.
- **Panoramica** apre la [Panoramica dei piani](./plans-overview.md) per questo tipo di piano.
- **Gruppi associati** porta alla sezione in cui scegli quali gruppi vedono questi piani nell'app per i membri (vedi [Associare gruppi a un tipo di piano](./plans.md#associating-groups-with-a-plan-type)).
- **Segnaletica digitale** apre la finestra del feed per i televisori della hall (vedi [Segnaletica digitale](./digital-signage.md)).
- **Nuovo piano** avvia un piano (vedi [Creare un piano](./plans.md#creating-a-plan)).

Sopra l'elenco dei piani, **Pianifica lezione** apre il menu delle lezioni (**Pianifica lezione**, **Pianificazione in blocco**, **Applica piano annuale**; vedi [Pianificare le lezioni](./scheduling-lessons.md)) e **Modelli** apre i [modelli di piano](./plan-templates.md) del ministero. Passa tra i piani **Prossimi** e **Passati** con i pulsanti sopra la tabella. Ogni riga mostra il **Nome** del piano, la **Data del servizio** e se ha un **Ordine del culto**, con un link **Modifica** che apre le impostazioni del piano.

### Modificare o eliminare un tipo di piano

1. Nel riquadro **Tipi di piano**, fai clic su **Modifica** accanto al tipo di piano. Si apre la finestra **Modifica tipo di piano**.
2. Cambia il **Nome del tipo di piano** se necessario.
3. Se per questo tipo di piano è stata salvata una [riduzione della lezione](./scheduling-lessons.md#keeping-only-part-of-every-lesson), sotto il nome compare una riga come *"Riduzione lezione: 4 parti mantenute, salvata il 5 ott (1 ott 2026)"* con un link **Cancella** che la rimuove.
4. Espandi **Promemoria** per impostare i [promemoria per i volontari](./plans.md#volunteer-reminders) e gli [avvisi di copertura dei responsabili](./plans.md#leader-gap-alerts) per i piani di questo tipo, e fai clic su **Salva promemoria** all'interno di quella sezione.
5. Fai clic su **Salva** per conservare le modifiche, oppure su **Elimina** per rimuovere il tipo di piano dopo la conferma.

:::warning
Eliminare un tipo di piano non elimina i suoi piani uno per uno, ma quei piani non compaiono più in nessun punto di Serving, e qualsiasi feed di segnaletica o pianificazione FreePlay collegato al tipo di piano smette di trovare un piano attuale. Sposta o elimina prima i piani che ti servono ancora.
:::

## Collegare i fornitori di contenuti

La scheda **Fornitori di contenuti** in fondo alla pagina Serving del ministero collega le fonti di curriculum e di file -- Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive e OneDrive -- così lezioni e file possono essere pianificati nei piani di questo ministero. Fai clic su **Collega nuovo fornitore** per collegarne uno. Il collegamento è per ministero, quindi un ministero Giovani e un ministero Bambini collegano ciascuno i propri account. Vedi [Pianificare le lezioni](./scheduling-lessons.md#link-your-lessonschurch-account) per la procedura passo passo e per ciò che fanno i pulsanti **Aggiorna** e **Scollega**.

## Chi può fare cosa

| Operazione | Richiede |
|---|---|
| Aggiungere un ministero, aggiungere un team, rinominare o eliminare l'uno o l'altro, cambiare membri e responsabili | Autorizzazione **Modifica gruppi** |
| Aggiungere, modificare o eliminare un tipo di piano; creare e modificare piani, posizioni, incarichi, orari e ordine del culto | Autorizzazione **Modifica piani**, oppure essere responsabile del ministero del piano |
| Registrare date di indisponibilità per un volontario nella pagina del team | Autorizzazione **Modifica piani** |
| Usare gli strumenti di modifica della Panoramica dei piani (assegnare dalla griglia, Pianificazione automatica, inviare email o SMS ai volontari) | Autorizzazione **Modifica piani** (i responsabili del ministero e i membri senza di essa vedono la griglia in sola lettura) |
| Collegare o scollegare un fornitore di contenuti | Autorizzazione **Modifica piani** |

## Articoli correlati

- [Piani di servizio](./plans.md) -- crea piani e assegna i tuoi team alle posizioni
- [Panoramica dei piani](./plans-overview.md) -- vedi la copertura di un tipo di piano su molte settimane
- [Pianificare le lezioni](./scheduling-lessons.md) -- collega i fornitori e pianifica il curriculum in un tipo di piano
- [Membri del gruppo](../groups/group-members.md) -- aggiungi persone a ministeri e team
- [Ruoli e autorizzazioni](../settings/roles-permissions.md) -- concedi Modifica gruppi e Modifica piani

---
title: "Donazioni sulla scheda di una persona"
description: "Consulta la cronologia completa delle donazioni di un donatore in B1 Admin, stampa e esporta il suo estratto conto, e gestisci le sue donazioni ricorrenti e i metodi di pagamento salvati dalla sua scheda persona."
---

# Donazioni sulla scheda di una persona

<div class="article-intro">

Ogni scheda persona in B1 Admin ha una sezione dedicata alle donazioni. Mostra quanto la persona (e il suo nucleo familiare) ha donato quest'anno, si apre su un registro completo di ogni donazione registrata, e permette al personale di stampare un estratto conto, esportare la cronologia, donare per conto del donatore e occuparsi delle sue donazioni ricorrenti e dei metodi di pagamento salvati -- senza uscire dalla scheda.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Ti serve l'autorizzazione **Visualizza donazioni** per vedere le donazioni su una scheda persona. **Registra un dono** richiede anche **Modifica donazioni** (vedi [Chi può vedere cosa](index.md#who-can-see-what))
- Le donazioni online devono essere [configurate](online-giving-setup.md) perché gli strumenti **Dona**, **Ricorrenti** e **Metodi di pagamento** funzionino; la cronologia, l'estratto conto e il CSV funzionano anche per le donazioni in contanti e con assegno

</div>

## La scheda Donazioni

Apri una persona in **Persone**. Tra le schede della sua pagina c'è **Donazioni**. Mostra:

- Il totale di quest'anno, seguito da "nel 2026 · 12 donazioni". Se la persona vive in un nucleo familiare con altre persone, il totale comprende ogni membro del nucleo e la riga aggiunge "intero nucleo familiare".
- Una breve tabella delle donazioni più recenti di quest'anno (fino a cinque) con **Data**, **Fondo** e **Importo**. Quando più membri del nucleo hanno donato, una colonna **Donato da** indica chi ha donato. Sotto la tabella, "mostrate le ultime 5" ti dice quando ce ne sono di più.
- Link a **Registra un dono** (se hai **Modifica donazioni**; vedi [Registrare un dono dalla scheda di una persona](recording-donations.md#logging-a-gift-from-a-persons-record)), **Tutti gli anni** e **Estratto conto 2026**, che apre l'estratto conto di quest'anno nella vista di stampa.

Se nessuno del nucleo familiare ha donato quest'anno, la scheda dice "Nessuna donazione registrata nel 2026." (oppure "Nessuna donazione del nucleo familiare registrata nel 2026.") e, quando ci sono donazioni più vecchie, "Ultima donazione 3 mar 2025." così puoi distinguere un donatore che ha smesso da chi non ha mai donato.

:::info
Se la tua chiesa ha attivato la [Riservatezza delle donazioni](../settings/church-settings.md#giving-privacy), la scheda dice "Le donazioni sono nascoste sulle schede persona." e mostra un link **Mostra donazioni** al posto degli importi. Fai clic per caricare le donazioni di questa persona; si nascondono di nuovo quando apri un'altra scheda.
:::

## La vista delle donazioni {#the-giving-view}

Clicca su **Tutti gli anni** per aprire la vista completa delle donazioni della persona. Un link **Indietro** in cima ti riporta alla scheda, e **Registra un dono** è accanto ad esso per chi ha **Modifica donazioni**.

Il **registro** delle donazioni mostra:

- Un totale in evidenza per l'anno selezionato e una riga di riepilogo come "14 donazioni nel 2026 · 8.450,00 € dal 2019" -- la seconda cifra è tutto ciò che è registrato per questa persona.
- Pulsanti **Anno** per ogni anno in cui la persona ha donato, più l'anno in corso e **Tutti gli anni**. La vista si apre sull'anno in corso, oppure sull'anno più recente con donazioni se quest'anno non ce ne sono. Se l'anno del tuo estratto conto non inizia a gennaio, i pulsanti usano anni di estratto conto come **2025–2026** (vedi [Mese di inizio dell'anno dell'estratto conto](giving-statements.md#statement-year-start-month)).
- Le donazioni di quell'anno, una riga per ogni fondo a cui è andata la donazione, con **Lotto** (un link **Vedi lotto** che apre il lotto in cui la donazione è stata registrata), **Data**, **Metodo** (con il numero dell'assegno o le cifre della carta), **Fondo**, **Note** e **Importo**. Le donazioni ai fondi non deducibili sono incluse qui, anche se sono escluse dagli estratti conto.

Accanto al totale ci sono le azioni:

- **Estratto conto** -- stampa l'estratto conto delle donazioni per l'anno selezionato (nascosto su **Tutti gli anni**). L'estratto si apre in una vista di stampa con i pulsanti **Stampa** e **Chiudi** e torna alla scheda dopo la stampa. Ha lo stesso layout di [Estratti conto delle donazioni](giving-statements.md#whats-on-a-statement).
- **CSV** -- scarica le donazioni mostrate come `2026_donations.csv` (oppure `all_donations.csv`) con le colonne amount, donationDate, fundName, method, methodDetails e notes.
- **Dona** -- dona per conto del donatore (mostrato solo quando è collegato un fornitore di donazioni).
- **Ricorrenti** -- le donazioni programmate del donatore.
- **Metodi di pagamento** -- le carte e i conti bancari salvati del donatore.

Ciascuna delle ultime tre si apre al posto del registro, con un link **Donazioni** per tornare indietro.

## Donare per conto del donatore

Usa **Dona** quando un donatore telefona per una donazione con carta o ti chiede di addebitare una carta che ha già registrato.

1. Clicca su **Dona**. Scegli **Fai una donazione** per un'offerta una tantum oppure **Fai una donazione ricorrente** per una pianificazione.
2. Scegli un metodo di pagamento salvato, oppure scegli di inserire una nuova carta. Con la casella **Salva questa carta per le prossime donazioni** spuntata, la nuova carta viene conservata sulla scheda del donatore per la volta successiva.
3. Per una donazione ricorrente, imposta la **Data di inizio** e la **Frequenza** (**Settimanale**, **Ogni due settimane**, **Mensile**, **Trimestrale** o **Annuale**).
4. Sotto **Fondo**, inserisci l'importo per ogni fondo, usando **Aggiungi altro** per dividere la donazione. Qui vengono proposti solo i fondi contrassegnati **Visibile ai donatori**, come nella pagina delle donazioni.
5. Se il donatore vuole coprire la commissione di elaborazione, spunta la casella che dice "Aggiungo generosamente ... per coprire le commissioni della transazione così posso dare il 100% della mia donazione." (Se la tua chiesa impone le commissioni, il modulo mostra invece "Le commissioni di transazione di ... vengono applicate."; vedi [Impostazioni delle donazioni](giving-settings.md#transaction-fee-switch).) **Importo totale della donazione** si aggiorna man mano.
6. Aggiungi eventuali **Note**, poi clicca su **Anteprima donazione**. L'anteprima elenca il donatore, il **Tipo di donazione**, la **Data della donazione** o **Inizio il**, i **Fondi**, il **Metodo di donazione**, l'eventuale **Commissione di transazione** e il **Totale**. Clicca su **Dona** per addebitare la carta.

La donazione viene addebitata tramite il tuo fornitore e registrata sotto il donatore come qualsiasi altra donazione online, e l'indirizzo email del donatore riceve l'email automatica di ringraziamento (vedi [Email per i donatori](online-giving-setup.md#donor-emails)).

:::warning
Donare per conto di un'altra persona richiede **Modifica donazioni**. Senza questa autorizzazione, B1 registra la donazione sulla *tua* scheda persona, non su quella del donatore, anche se hai aperto il modulo dalla sua pagina. L'importo deve essere di almeno 0,50 nella tua valuta.
:::

## Gestire le donazioni ricorrenti di un donatore

Clicca su **Ricorrenti** per aprire **Donazioni ricorrenti**. Ogni donazione programmata mostra la **Data di inizio**, l'**Importo** (ogni fondo e il **Totale**), l'**Intervallo** ("Ogni 1 mese", "Ogni 2 settimane" e così via) e il **Metodo di pagamento** (carta o banca con le ultime quattro cifre; "Metodo di pagamento non trovato." se il metodo con cui viene addebitata è stato rimosso).

Le icone su ogni riga dipendono dal fornitore:

- **Modifica** (matita) -- mostrata per Stripe quando il donatore ha almeno un metodo di pagamento salvato. Il modulo **Modifica donazione ricorrente** ti permette di cambiare il **Metodo** (quale carta o conto bancario addebitare) e la **Frequenza**. Clicca su **Salva**, oppure su **Elimina** per annullare da qui la donazione. L'importo e i fondi non possono essere modificati; per cambiarli, annulla la donazione e configurane una nuova con **Dona**.
- **Pausa** / **Riprendi** -- solo Stripe. La pausa interrompe gli addebiti finché non riprendi; una donazione in pausa è contrassegnata **In pausa**. Entrambe chiedono conferma.
- **Annulla** (cestino) -- disponibile per ogni fornitore. Conferma "Sei sicuro di voler annullare questa donazione ricorrente?" e la pianificazione viene annullata presso il fornitore e rimossa dall'elenco.

Modificare, mettere in pausa o annullare la donazione ricorrente di un'altra persona richiede **Modifica donazioni**. Le pianificazioni di Kingdom Funding e Paystack possono essere annullate ma non modificate o messe in pausa. Una pianificazione Stripe che Stripe stesso annulla dopo ripetuti addebiti falliti scompare anche da questo elenco; vedi [Donazioni ricorrenti non riuscite](failed-gifts.md).

## Gestire i metodi di pagamento di un donatore {#managing-a-donors-payment-methods}

Clicca su **Metodi di pagamento** per aprire **Metodi di pagamento**, un elenco delle carte e dei conti bancari salvati del donatore con le ultime quattro cifre ("Nessun metodo di pagamento salvato." quando non ce ne sono). L'elenco compare solo quando il tuo fornitore può memorizzare i metodi di pagamento (Stripe, Kingdom Funding o Paystack); con PayPal la vista è vuota.

- Clicca sul pulsante **+** e scegli **Aggiungi carta** o **Aggiungi conto bancario** (i conti bancari sono offerti per Stripe e Kingdom Funding). Inserisci i dati nel modulo che si apre e salva.
- Un conto bancario aggiunto senza verifica immediata mostra un link **Verifica conto** finché non vengono inseriti gli importi dei micro-depositi del donatore.
- Clicca su **Modifica** (matita) su un metodo per aggiornarlo (Stripe) oppure per **Elimina** il metodo. L'eliminazione chiede conferma.

I comandi di aggiunta e modifica compaiono per le persone con l'autorizzazione **Modifica impostazioni** (e per chi guarda la propria scheda); salvare o eliminare un metodo per conto di un'altra persona richiede anche **Modifica donazioni**.

:::info
Una carta o un conto bancario a cui è addebitata una delle donazioni ricorrenti attive del donatore non può essere eliminato. Compare il messaggio "Questo metodo di pagamento è usato da una donazione ricorrente. Sposta la donazione su un altro metodo di pagamento, poi elimina questo." Cambia prima il **Metodo** della donazione ricorrente, oppure annullala. Per PayPal, B1 non può verificarlo e l'eliminazione procede.
:::

## Articoli correlati

- [Registrare le donazioni](recording-donations.md) -- registra donazioni in contanti, con assegno e in natura, incluso **Registra un dono** dalla scheda persona
- [Estratti conto delle donazioni](giving-statements.md) -- estratti conto di fine anno per ogni donatore e cosa contiene un estratto conto
- [Donazioni ricorrenti non riuscite](failed-gifts.md) -- addebiti ricorrenti che il gateway non è riuscito a incassare
- [Configurazione delle donazioni online](online-giving-setup.md) -- collega un fornitore perché i membri possano donare online
- [Cronologia delle donazioni in B1.church](../../b1-church/giving/donation-history.md) -- ciò che il donatore vede nella propria pagina Donazioni

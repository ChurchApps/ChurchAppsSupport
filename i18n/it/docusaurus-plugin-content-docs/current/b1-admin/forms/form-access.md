---
title: "Accesso e permessi dei moduli"
description: "Scopri chi può creare, gestire, compilare e leggere ogni modulo in B1 Admin: permessi dei moduli a livello di chiesa, membri per modulo, accesso Pubblico e Limitato, date di disponibilità e responsabili dei gruppi collegati."
---

# Accesso e permessi dei moduli

<div class="article-intro">

L'accesso ai moduli funziona su due livelli. I permessi a livello di chiesa assegnati a un ruolo decidono chi può aprire la pagina Moduli e gestire i moduli in generale, mentre ogni modulo Autonomo può avere anche i propri **Membri del modulo** con accesso **Amministratore** o **Solo visualizzazione** al solo quel modulo. Inoltre, l'impostazione **Accesso al modulo** e le date di disponibilità di un modulo controllano chi può compilarlo. Questa pagina riunisce queste regole, così puoi dare a ogni persona esattamente l'accesso di cui ha bisogno.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- I permessi vengono assegnati ai ruoli in **Impostazioni > Ruoli**. Vedi [Configurare i permessi](../settings/roles-permissions.md#configuring-permissions).
- L'accesso per modulo si imposta nella scheda **Membri del modulo** di un modulo Autonomo. Vedi [Gestire i membri del modulo](./creating-forms.md#managing-form-members).

</div>

## Permessi a livello di chiesa {#church-wide-permissions}

Due permessi nella sezione **Moduli e piani** di un ruolo controllano i moduli per tutta la chiesa:

- **Amministratore moduli** -- Controllo completo di ogni modulo, sia Persone sia Autonomi: crearli, modificare le impostazioni, costruire le domande, gestire i membri del modulo, leggere ed esportare le risposte, duplicare, archiviare, ripristinare ed eliminare. Gli amministratori dei moduli vedono anche tutti i moduli archiviati e la sezione **Moduli collegati** nella [pagina di un gruppo](../groups/group-page.md#linked-forms).
- **Modifica moduli** -- Controllo completo dei moduli **Persone** (quelli compilati dalla scheda di una persona), e la possibilità di aggiungere nuovi moduli. Per i moduli Autonomi, chi ha solo **Modifica moduli** vede e gestisce soltanto i moduli a cui è stato aggiunto come [membro del modulo](#per-form-members); gli altri moduli Autonomi non compaiono nel suo elenco.

Per aprire la pagina Moduli serve almeno uno di questi due permessi. Chi non ne ha nessuno vede un messaggio di permesso al posto dell'elenco, anche se è membro di un modulo.

:::tip
Quando aggiungi un membro del personale o un volontario come membro di un modulo, assegnate anche al suo ruolo **Modifica moduli** così può raggiungere la pagina Moduli e trovare il modulo. Senza, può aprire il modulo solo tramite il suo link diretto.
:::

## Membri per modulo {#per-form-members}

I moduli Autonomi hanno una scheda **Membri del modulo** in cui dai a singole persone l'accesso a quel solo modulo. Ogni membro ha uno di due ruoli:

- **Amministratore** -- Può fare tutto ciò che può fare un Amministratore moduli su questo modulo: modificarne le impostazioni (**Modifica modulo**), aggiungere e riordinare le domande, gestire i suoi membri, leggere, esportare e stampare le risposte, e duplicarlo o archiviarlo.
- **Solo visualizzazione** -- Può leggere, esportare e stampare le risposte del modulo nella scheda **Risposte al modulo**, e nient'altro. I nuovi membri iniziano come **Solo visualizzazione**.

Ogni membro ha anche un interruttore **Notifica email**. Quando è attivo, quella persona riceve un'email ogni volta che il modulo viene inviato, utile per una scheda visitatori o un modulo per richieste di preghiera.

I moduli Persone non hanno una scheda **Membri del modulo**; l'accesso a questi moduli deriva solo dai permessi a livello di chiesa sopra indicati.

## Cosa vede ciascuna persona {#what-each-person-sees}

La pagina di un modulo mostra fino a tre schede, a seconda di come hai ottenuto l'accesso:

| Scheda o azione | Amministratore moduli | Modifica moduli (moduli Persone) | Membro del modulo: Amministratore | Membro del modulo: Solo visualizzazione |
|---------------|------------|---------------------------|--------------------|------------------------|
| Scheda **Domande** | Sì | Sì | Sì | No |
| Scheda **Membri del modulo** (solo Autonomi) | Sì | -- | Sì | No |
| Scheda **Risposte al modulo** | Sì | No (leggi le risposte di una persona dalla sua scheda) | Sì | Sì |
| Impostazioni **Modifica modulo**, **Modifica**, **Duplica**, **Archivia**, **Ripristina** | Sì | Sì | Sì | No |
| **Stampa** un modulo vuoto e mostra il **Codice QR** | Sì | Sì | Sì | Sì |

Quando è disponibile una sola scheda, la barra delle schede è nascosta e quella scheda si mostra da sola. Vedi [La pagina Moduli](./index.md#the-forms-page) per le azioni dell'elenco e [Gestire le risposte](./managing-submissions.md) per la scheda delle risposte.

:::info
Chi ha **Modifica moduli** ma non **Amministratore moduli** non ottiene la scheda **Risposte al modulo** sui moduli Persone. Legge le risposte di ogni persona dalla sezione **Moduli** della scheda di quella persona. Vedi [Lavorare con i moduli](../people/adding-people.md#working-with-forms).
:::

## Responsabili di un gruppo collegato {#leaders-of-a-linked-group}

Quando un modulo Autonomo è [collegato a un gruppo](./creating-forms.md#linking-a-form-to-a-group), i responsabili del gruppo possono leggere e stampare le sue risposte nella pagina del gruppo in B1.church, senza essere membri del modulo né avere alcun permesso sui moduli. In B1 Admin vedono il modulo nella sezione **Moduli collegati** del gruppo, ma non possono aprirlo né modificarlo a meno che non abbiano anche uno dei permessi sopra indicati. I responsabili non possono mai modificare un modulo collegato; per permettere a un responsabile di gestire il modulo stesso, aggiungilo come membro del modulo con ruolo **Amministratore**.

## Chi può compilare un modulo {#who-can-fill-in-a-form}

Chi può inviare un modulo è una questione separata da chi lo gestisce:

- I **moduli Persone** vengono compilati dalla scheda di una persona in B1 Admin, dal personale. Non hanno un link pubblico.
- I **moduli Autonomi** hanno un URL pubblico. La loro impostazione **Accesso al modulo** decide chi può aprirlo:
  - **Pubblico** -- Chiunque abbia il link, con o senza accesso. Chi paga su un modulo pubblico senza aver effettuato l'accesso deve superare il controllo **Non sono un robot**.
  - **Limitato** -- La persona deve prima accedere al sito B1.church della tua chiesa. I membri registrati della tua chiesa possono inviare; possono farlo anche tutti quelli che possono gestire il modulo.
- **Imposta periodo di disponibilità del modulo** -- Con **Sì** e una **Data di inizio disponibilità** e una **Data di fine disponibilità**, il modulo accetta invii solo tra quelle date (la data di fine è inclusa per intero). Al di fuori di esse è chiuso: la pagina pubblica non accetta invii e la pagina del gruppo mostra il modulo come **Chiuso**. Chi può gestire il modulo può comunque inviarlo mentre è chiuso, ad esempio per inserire un'iscrizione cartacea in ritardo. I moduli archiviati scompaiono dalle pagine dei gruppi.
- I moduli incorporati nel tuo sito web con l'elemento **Modulo** seguono le stesse regole di accesso e disponibilità dell'URL pubblico.

Vedi [Configurare le proprietà del modulo](./creating-forms.md#configuring-form-properties) per sapere dove si trovano queste impostazioni.

## Articoli correlati

- [Creare moduli](./creating-forms.md) -- crea moduli, collegali ai gruppi e gestisci i membri del modulo
- [Gestire le risposte](./managing-submissions.md) -- leggi, esporta e riassegna le risposte
- [Ruoli e permessi](../settings/roles-permissions.md) -- assegna **Amministratore moduli** e **Modifica moduli** ai ruoli

---
title: "Gestione dei piani annuali"
description: "Creare un piano annuale di lezioni settimanali in Lessons.church, ancorarlo a Pasqua o Natale e pubblicarlo per l'uso in B1 Admin."
---

# Gestione dei piani annuali

<div class="article-intro">

Un piano annuale è un elenco ordinato di lezioni — settimana 1, settimana 2, settimana 3 — che le chiese applicano in B1 Admin. Puoi pubblicare un piano per qualsiasi percorso di studio presente nella libreria. I campi facoltativi del calendario indicano a B1 Admin a quale mese appartiene la settimana 1 e quali settimane devono cadere a Pasqua o a Natale.

</div>

<div class="prereqs">
<h4>Prima di iniziare</h4>

- Disporre delle autorizzazioni di amministratore per Lessons.church
- Avere almeno un [programma](./managing-programs.md) con lezioni pubblicate

</div>

## Creare un piano

1. Apri **Admin** e fai clic su **Piani annuali** nel menu secondario. L'elenco **Piani** mostra ogni piano come **Pubblicato** o **Bozza**.
2. Fai clic su **Aggiungi**. Il modulo **Nuovo piano** si apre accanto all'elenco.
3. Inserisci un **Nome** (ad esempio "Elementari 2026–27" o "High Voltage Anno 1") e uno **Slug** facoltativo.
4. Facoltativamente imposta una **Preferenza sede predefinita** — nomi di sedi separati da virgole; la prima che corrisponde alle sedi di una lezione viene preselezionata quando aggiungi le settimane.
5. Facoltativamente imposta **L'anno inizia a** (ad esempio gennaio), in modo che le chiese applichino il piano a un vero anno di calendario. Lascia su **Non ancorato al calendario** per un piano che inizia in qualsiasi data.
6. Seleziona **Pubblica (visibile alle chiese in B1 Admin)** quando vuoi che le chiese vedano il piano. Lascia la casella deselezionata per una bozza.
7. Sotto **Aggiungi una settimana da qualsiasi percorso di studio**, scegli una **Fonte** (Lessons.church oppure uno dei tuoi fornitori esterni), poi il **Programma**, lo **Studio**, la **Lezione** e la **Sede**, e fai clic su **Aggiungi**. Un singolo piano può combinare più programmi e fornitori. Ogni settimana compare nella tabella con il suo numero, la lezione e la sede; usa le frecce per riordinare e il cestino per rimuovere.
8. Per gli studi stagionali, imposta l'**Ancoraggio** di una settimana su **Pasqua** o **Natale**. Ancora l'ultima settimana dello studio, in modo che la serie termini nelle domeniche che precedono quella festività.
9. Fai clic su **Salva**.

Per modificare un piano in seguito, fai clic sul suo nome nell'elenco **Piani**; per rimuoverlo, fai clic sull'icona **Elimina** e conferma.

Le chiese applicano un piano pubblicato da **B1 Admin → Servizio → Piani → Pianifica lezione → Applica piano annuale**. I piani ancorati al calendario richiedono un anno di destinazione e un intervallo di date; gli altri piani utilizzano ancora una data della prima lezione e il numero di settimane. Successivamente, le chiese possono modificare le singole settimane da lì; FreePlay riproduce ciò che è presente nel piano.

## Articoli correlati

- [Pianificare le lezioni](../../b1-admin/serving/scheduling-lessons.md) -- Come le chiese applicano un piano annuale in B1 Admin

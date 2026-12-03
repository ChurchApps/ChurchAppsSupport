---
title: "Verzeichnis drucken"
description: "Drucken Sie aus B1 Admin ein nach Haushalten gegliedertes Mitgliederverzeichnis, wählen Sie die aufzunehmenden Felder und sehen Sie, wie jede Familienkarte auf Briefpapier im Letter-Format aussieht."
---

# Verzeichnis drucken

<div class="article-intro">

Die Funktion Verzeichnis drucken erstellt ein formatiertes, druckbares Mitgliederverzeichnis für Ihre Gemeinde. Es gliedert die Mitglieder nach Haushalten, enthält Kontaktdaten und Fotos und ist so gestaltet, dass es auf Standard-Briefpapier professionell aussieht.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, Personen einzusehen.
- Für die besten Ergebnisse sollten die Personen in Ihrem Verzeichnis Fotos und ausgefüllte Kontaktdaten haben.

</div>

## Das Verzeichnis zum Drucken öffnen {#opening-the-print-directory}

1. Wechseln Sie in B1 Admin zu **Personen**.
2. Klicken Sie im Seitenkopf der Seite Personen auf **Verzeichnis drucken**.
3. Das Verzeichnis öffnet sich in einem neuen Browser-Tab und lädt Ihre Verzeichnisdaten mit einer Werkzeugleiste am oberen Rand.
4. Aktivieren Sie unter **Einschließen** die Felder, die Sie auf jeder Haushaltskarte möchten (siehe [Auswahl der aufzunehmenden Angaben](#choosing-what-to-include)).
5. Klicken Sie auf **Drucken**, um den Druckdialog Ihres Browsers zu öffnen.

Die Werkzeugleiste erscheint nur auf dem Bildschirm; sie wird nicht mitgedruckt. Nachdem der Druckdialog geschlossen wurde, wechselt der Tab zur Seite Personen. Klicken Sie auf **Schließen**, um ohne Drucken zur Seite Personen zurückzukehren.

:::tip
Das Verzeichnis öffnet sich in einem eigenen Tab, sodass Sie es drucken können, ohne die Seite Personen zu verlassen.
:::

## Auswahl der aufzunehmenden Angaben {#choosing-what-to-include}

Die Werkzeugleiste enthält ein Kontrollkästchen für jeden Teil einer Haushaltskarte: **Fotos**, **Adresse**, **Telefon**, **E-Mail**, **Geburtstage** und **Hochzeitstage**. Beim ersten Öffnen sind alle aktiviert. Deaktivieren Sie alles, was Sie weglassen möchten; die Vorschau aktualisiert sich sofort, und das Feld fehlt auf jeder Haushaltskarte.

B1 merkt sich Ihre Auswahl in diesem Browser, sodass das nächste Verzeichnis, das Sie drucken, dieselben Felder verwendet.

## Was enthalten ist {#what-gets-included}

Das gedruckte Verzeichnis enthält alle **aktiven Mitglieder** Ihrer Gemeinde. Genauer gesagt:

- Personen mit dem Mitgliedschaftsstatus **Inaktiv**, **Besucher** oder **Verstorben** werden automatisch ausgeschlossen.
- Personen, die sich aus dem Verzeichnis **abgemeldet** haben (**Mich aus dem Mitgliederverzeichnis ausblenden** in ihrem Datensatz), werden ausgeschlossen. Wer SMS mit STOP abbestellt, wird dadurch nicht aus dem Verzeichnis entfernt.
- Alle übrigen werden nach **Haushalt** gruppiert.

### Nur Ihre Suchergebnisse drucken {#printing-only-your-search-results}

Nachdem Sie auf der Seite Personen eine Suche ausgeführt haben -- eine Schnellsuche, eine [erweiterte Suche](./searching-people.md#advanced-search), eine [gespeicherte Liste](./lists.md) oder eine [KI-Suche](./ai-search.md) -- wechselt die Schaltfläche **Verzeichnis drucken** zu **Ergebnisse drucken**. Ein Klick darauf druckt ein Verzeichnis nur mit den Personen aus Ihren Ergebnissen statt der ganzen Gemeinde, im selben Layout.

Beim Drucken von Suchergebnissen gilt der oben genannte Filter nach Mitgliedschaftsstatus nicht: Alle gesuchten Personen sind enthalten, auch Besucher oder Inaktive. Personen, die sich aus dem Verzeichnis abgemeldet haben, bleiben weiterhin ausgeschlossen. Um wieder das vollständige Verzeichnis zu drucken, löschen Sie zuerst Ihre Suche.

## Aufbau des Verzeichnisses {#directory-layout}

Das gedruckte Verzeichnis besteht aus zwei Teilen:

### Titelseite {#cover-page}

Die erste Seite enthält:
- Das Logo Ihrer Gemeinde, sofern eines hinterlegt ist
- Den Namen Ihrer Gemeinde
- Den Titel „Mitgliederverzeichnis“
- Das aktuelle Jahr
- Die Stadt und das Bundesland Ihrer Gemeinde
- Das Druckdatum und die Anzahl der enthaltenen Haushalte

### Mitgliedereinträge {#member-listings}

Die übrigen Seiten listen die Haushalte alphabetisch nach Nachnamen auf. Jede Haushaltskarte zeigt:

- **Haushaltsname** -- Eine einzelne Person zeigt ihren eigenen Namen. Zwei Erwachsene ohne Kinder erscheinen als Paar, zum Beispiel „John & Jane Doe“. Größere Haushalte und alle Haushalte mit einem Kind (auch ein Elternteil mit einem Kind) erscheinen als „Familie Schmidt“. Hat der Haushalt in B1 einen gespeicherten Namen, wird dieser als Nachname verwendet.
- **Fotos** -- runde Vorschaubilder für jedes Haushaltsmitglied, mit dem Vornamen darunter. Ein Mitglied, dessen Nachname vom Nachnamen des Haushalts abweicht, zeigt seinen vollständigen Namen (zum Beispiel „Emma Jones“ im Haushalt Schmidt).
- **Namen** -- Ist **Fotos** deaktiviert, listet eine Zeile unter dem Haushaltsnamen die Mitglieder mit ihrem Vornamen auf (und mit dem Nachnamen, wenn dieser abweicht), sofern der Haushaltsname nicht bereits alle nennt.
- **Adresse** -- Straße, Hausnummer, Ort, Bundesland und Postleitzahl
- **Telefon** -- Die Festnetz-, Mobil- und Geschäftsnummern jedes Mitglieds, eine pro Zeile, mit dem Vornamen davor (zum Beispiel „Jane: (555) 123-4567“). Eine Nummer, die mehrere Mitglieder teilen, etwa eine Festnetznummer, wird einmal ohne Namen gedruckt. Ein Haushalt mit nur einer Person druckt die Nummern ohne Namen.
- **E-Mail** -- Die E-Mail-Adresse jedes Mitglieds, gleich aufgelistet wie die Telefonnummern
- **Geburtstage** -- Vorname und Geburtstag (Monat und Tag) jedes Mitglieds
- **Hochzeitstag** -- falls erfasst

Mitglieder werden in derselben Reihenfolge aufgelistet wie im Haushalt des Personendatensatzes: Haupt, Partner/in, Kinder, dann alle anderen, wobei ältere Mitglieder zuerst stehen.

Die Haushalte sind in **alphabetische Abschnitte** (A, B, C, ...) gegliedert, mit einer dekorativen Abschnittsüberschrift vor jeder Buchstabengruppe. In jeder Zeile stehen zwei Haushaltskarten nebeneinander.

## Druckeinstellungen {#print-settings}

Das Verzeichnis ist für **Papier im Format Letter** (8,5" × 11") mit Rändern von 0,5 Zoll formatiert. Wenn der Druckdialog des Browsers erscheint:

- Lassen Sie das Papierformat auf **Letter** eingestellt
- Aktivieren Sie **Hintergrundgrafiken** (manchmal „Hintergründe drucken“ genannt) in den Druckeinstellungen Ihres Browsers, wenn die Abschnittsüberschriften mit ihrer farbigen Gestaltung gedruckt werden sollen
- Hochformat wird empfohlen

:::info
Das Verzeichnis berücksichtigt Seitenumbrüche. Jede Zeile mit zwei Haushaltskarten bleibt auf einer Seite zusammen, und Abschnittsüberschriften werden nicht von den Haushalten getrennt, die auf sie folgen.
:::

## Verwandte Artikel {#related-articles}

- [Personen suchen](./searching-people.md) -- das Verzeichnis vor dem Drucken filtern
- [Daten exportieren](./exporting-data.md) -- Verzeichnisdaten stattdessen als Tabelle exportieren
- [Personen hinzufügen](./adding-people.md) -- Mitgliederdatensätze hinzufügen oder aktualisieren

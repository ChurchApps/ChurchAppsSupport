---
title: "Barrierefreiheitsprüfung"
description: "Führen Sie die Barrierefreiheitsprüfung des Seiteneditors in B1 Admin aus, um fehlende Alternativtexte, geringen Farbkontrast, Überschriftenreihenfolge und leere Linktexte zu finden, bevor Sie veröffentlichen."
---

# Barrierefreiheitsprüfung

<div class="article-intro">

Der Seiteneditor enthält eine eingebaute Barrierefreiheitsprüfung, die Ihre Seite auf die häufigsten Probleme untersucht, die Besucher mit Screenreader oder eingeschränktem Sehvermögen von der Nutzung abhalten. Sie arbeitet mit den Inhalten im Editor, weist auf den Abschnitt hin, der Aufmerksamkeit braucht, und sagt Ihnen, was Sie ändern sollten.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Öffnen Sie eine Seite oder einen Block im [Seiteneditor](./page-editor.md)
- Sie benötigen die Berechtigung **Inhalte bearbeiten** (content.edit)

</div>

## Die Prüfung ausführen

1. Klicken Sie in der Werkzeugleiste des Editors auf das Symbol **Barrierefreiheit prüfen** (die Figur mit ausgestreckten Armen, rechts neben **Inhalt hinzufügen**). Hat die Seite Probleme, trägt das Symbol ein orangefarbenes Abzeichen mit der Anzahl, und der Hinweistext lautet *N Probleme zur Barrierefreiheit zu prüfen*.
2. Das Panel **Barrierefreiheit** öffnet sich rechts mit dem Untertitel **Beheben Sie diese Punkte vor der Veröffentlichung Ihrer Seite**. Die obere Leiste zeigt die Summen als *N Fehler* und *N Warnungen*.
3. Probleme sind unter **Gesamte Seite** (Probleme, die die Seite als Ganzes betreffen, etwa eine fehlende H1) und danach unter **Abschnitt 1**, **Abschnitt 2** und so weiter in Seitenreihenfolge gruppiert. Jedes Problem zeigt ein Regel-Etikett – **Fehlender Alternativtext**, **Geringer Kontrast**, **Überschriftenreihenfolge** oder **Leerer Linktext** – und einen Satz, der genau erklärt, was zu beheben ist.
4. Klicken Sie neben einer Abschnittsüberschrift auf das Symbol **Auf der Seite zeigen** (Fadenkreuz), um den Editor zu diesem Abschnitt zu scrollen und ihn hervorzuheben.
5. Beheben Sie das Problem in den Einstellungen des Abschnitts oder Elements und klicken Sie auf **Speichern**. Das Panel prüft die Seite während Ihrer Arbeit erneut; ist nichts mehr offen, zeigt es **Keine Probleme zur Barrierefreiheit gefunden** mit dem Hinweis *Bilder haben Alternativtexte, Farben erreichen die Mindestkontraste, und die Überschriften sind in der richtigen Reihenfolge.*

Klicken Sie im Kopf des Panels auf das **X**, um es zu schließen. Das Abzeichen am Symbol der Werkzeugleiste zeigt beim Bearbeiten weiterhin die aktuelle Anzahl.

## Was geprüft wird

### Fehlender Alternativtext (Fehler)

Der Alternativtext ist das, was ein Screenreader anstelle eines Bildes vorliest. Die Prüfung meldet:

- Ein Element **Bild**, **Text mit Foto** oder **Karte**, das ein Foto hat, aber ein leeres **Fotoetikett**. Meldung: *Dem Bild fehlt der Alternativtext. Fügen Sie eine Beschreibung hinzu, damit Screenreader sie wiedergeben können.*
- Ein Foto einer **Galerie** ohne **Alternativtext**. Meldung: *Dem Galeriebild 2 fehlt der Alternativtext.* (mit der Position des Fotos in der Galerie)

Zur Behebung öffnen Sie das Element und beschreiben das Bild in einem kurzen Satz – was es zeigt und warum es da ist. Fotos von Zeugnissen gelten als dekorativ und werden nicht geprüft.

### Geringer Kontrast (Warnung)

Text braucht genügend Kontrast zu seinem Hintergrund, damit er lesbar ist. Für jeden Abschnitt, dessen **Hintergrund** eine bestimmte Farbe ist (ein Hex-Wert wie `#336699`, nicht ein Farbfeld der Palette), vergleicht die Prüfung die **Textfarbe** und die **Überschriftenfarbe** des Abschnitts mit ihr. Alles unter einem Verhältnis von 4,5:1 wird gemeldet, zum Beispiel *Text #EEEEEE auf Hintergrund #FFFFFF hat ein Kontrastverhältnis von 1,17:1, unter dem Mindestwert von 4,5:1.*

Zur Behebung öffnen Sie die **Farben** des Abschnitts und wählen eine Kombination aus dem Reiter **Vorschläge** (diese Paarungen sind auf Kontrast ausgewählt) oder eine dunklere oder hellere eigene Farbe. Abschnitte mit Farbfeldern der Palette oder einem Bild als Hintergrund werden nicht geprüft; achten Sie bei diesen selbst auf Lesbarkeit – eine dunkle **Überlagerungsfarbe** mit höherer **Hintergrunddeckkraft** hilft, dass Text auf Fotos gut lesbar bleibt.

### Überschriftenreihenfolge (Warnung)

Überschriften geben Screenreader-Nutzern eine Gliederung der Seite. Die Prüfung liest die Überschriften innerhalb von **Text**, **Text mit Foto** und **Karte** sowie in den Beschreibungen von **Aufklappbar** in Seitenreihenfolge und meldet:

- *Diese Seite hat keine H1-Überschrift. Fügen Sie eine oberste Überschrift als Seitentitel hinzu.* (unter **Gesamte Seite** aufgeführt)
- *Diese Seite hat mehr als eine H1-Überschrift. Verwenden Sie eine einzige H1 als Seitentitel.*
- *Die Überschriftenebene springt von H2 auf H4. Erhöhen Sie die Überschriftenebenen jeweils um eine Stufe.*

Zur Behebung öffnen Sie das Textelement und ändern den Überschriftenstil in der Werkzeugleiste für Formatierten Text: eine **Überschrift 1** für den Seitentitel, **Überschrift 2** für jeden Hauptteil, **Überschrift 3** darunter und so weiter. Seiten ganz ohne Überschriften werden nicht gemeldet.

### Leerer Linktext (Warnung)

Ein Link, der nichts zum Vorlesen hat, wird nur als „Link“ angekündigt. Die Prüfung meldet:

- Einen Link im formatierten Text ohne Text, Titel oder Alternativtext eines Bildes darin. Meldung: *Ein Link hat keinen lesbaren Text. Fügen Sie Text hinzu, damit sein Zweck klar ist.*
- Einen **Schaltflächen-Link** mit einer **URL**, aber ohne **Text**. Meldung: *Diese Schaltfläche verlinkt auf /visit, hat aber keine Textbeschriftung.* (mit der URL der Schaltfläche)
- Eine **Karte** mit einer **Link-URL**, aber ohne **Titel** und ohne Text. Meldung: *Diese Karte verlinkt auf /groups, hat aber keinen Titel und keinen Text.* (mit der URL der Karte)

Zur Behebung geben Sie der Schaltfläche oder Karte eine Beschriftung, die sagt, wohin sie führt („Besuch planen“ statt „Hier klicken“), oder entfernen Sie den überflüssigen Link aus dem Text.

:::info
Die Prüfung erfasst nur Ihre Seiteninhalte. Ihre Navigationsleiste, die Fußzeile und die Elemente, die Gemeindedaten einbinden (Predigten, Gruppen, Kalender), sind bereits barrierefrei aufgebaut. Für Blöcke öffnen Sie den Block im Editor und führen die Prüfung dort aus.
:::

## Verwandte Artikel

- [Den Seiteneditor verwenden](./page-editor.md) – wo die Prüfung liegt und wie Sie Abschnitte und Elemente bearbeiten
- [Elementreferenz](./element-reference.md) – wo die Felder für Alternativtext, Titel und Links jedes Elements liegen
- [Erscheinungsbild](./appearance.md) – eine websiteweite Palette mit lesbaren Kombinationen wählen

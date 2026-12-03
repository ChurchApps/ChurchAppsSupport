---
title: "Website-Vorlagen und KI-Seiten"
description: "Erstellen Sie schnell eine B1-Gemeindewebsite: legen Sie eine Reihe von Seiten aus einer Website-Vorlage an oder beschreiben Sie eine Seite, und die KI entwirft ihre Abschnitte zur Bearbeitung."
---

# Website-Vorlagen und KI-Seiten

<div class="article-intro">

Sie müssen nicht jede Seite mit einem leeren Abschnitt beginnen. Eine **Website-Vorlage** erstellt in einem Schritt eine komplette Startwebsite – mehrere Seiten mit fertigen Abschnitten und passenden Navigationslinks. Der Seitentyp **KI** entwirft eine einzelne Seite aus einer kurzen Beschreibung dessen, was Sie wünschen, und nutzt dafür, was B1 bereits über Ihre Gemeinde weiß. Beides ergibt normale Seiten, die Sie anschließend im [Seiteneditor](./page-editor.md) fertigstellen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Inhalte bearbeiten** (content.edit)
- Tragen Sie Name und Adresse Ihrer Gemeinde unter [Kircheneinstellungen](../settings/church-settings.md) ein – Vorlagen und die KI verwenden diese Angaben in den erstellten Seiten
- Hat Ihre Gemeinde mehr als eine Website, wählen Sie zuerst im Website-Umschalter die richtige aus; Seiten werden auf der ausgewählten Website angelegt

</div>

## Mit einer Website-Vorlage beginnen {#site-templates}

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Website** auf und klicken Sie auf **Seiten**.
2. Klicken Sie neben **Seite hinzufügen** auf **Aus einer Vorlage starten**. Der Dialog **Aus einer Vorlage starten** listet jede Vorlage mit einer kleinen Vorschau ihrer Startseite in den Farben der Vorlage, einer einzeiligen Beschreibung und der Anzahl der Seiten, die sie anlegt.
3. Klicken Sie auf eine Vorlage, um ihre Detailansicht zu öffnen. Sie zeigt eine Vorschau jeder Seite, die sie erstellt. Hat Ihre Website bereits eine Seite am selben Pfad (zum Beispiel ein vorhandenes `/about`), ist diese mit **Ist bereits vorhanden** markiert, und der Hinweis *Vorhandene Seiten bleiben unverändert.* erscheint. Unter den Vorschauen steht *Diese Links werden Ihrem Navigationsmenü hinzugefügt.*, gefolgt von den Navigationslinks, die für Ihre Website neu sind.
4. Klicken Sie auf **Website erstellen**. Der Dialog meldet während der Arbeit **Startseite wird erstellt...**, **Über uns wird erstellt...** und so weiter; mit **Zurück** wählen Sie eine andere Vorlage, mit **Abbrechen** verlassen Sie den Dialog, ohne etwas anzulegen.
5. Nach Abschluss öffnet sich die zuerst erstellte Seite in ihrer Vorschau. Klicken Sie auf **Inhalt bearbeiten**, um den Platzhaltertext und die Bilder zu ersetzen.

### Was jede Vorlage erstellt

Jede Vorlage baut ihre Seiten aus derselben Bibliothek von [Abschnittsvorlagen](./page-editor.md#adding-a-section) auf (Hauptbild, Willkommen, Gottesdienstzeiten, So finden Sie uns, Das Team, und so weiter), jedoch anders angeordnet und mit einem anderen Farbschema. Navigationslinks mit der Angabe „nur Link“ verweisen auf die eingebauten Seiten von B1 und legen keine eigene Seite an.

| Vorlage | Beschreibung | Erstellte Seiten | Navigationslinks |
|---|---|---|---|
| **Klassisch** | Traditionelle Serifenschrift und eine tiefe Marineblau-Palette. | Startseite, Über uns, Besuch planen | Startseite, Über uns, Besuch, Predigten (nur Link), Geben (nur Link) |
| **Schlicht** | Klare, übersichtliche Seiten, die schnell laden. | Startseite, Über uns | Startseite, Über uns, Geben (nur Link) |
| **Modern** | Abgerundete Karten und eine leuchtende Indigo-Palette. | Startseite, Über uns, Verbinden | Startseite, Über uns, Verbinden, Predigten (nur Link), Geben (nur Link) |
| **Auf Gäste ausgerichtet** | Um die Planung eines ersten Besuchs herum gebaut. | Startseite, Besuch planen, Über uns | Startseite, Besuch, Über uns, Predigten (nur Link), Geben (nur Link) |
| **Gemeinschaft** | Warm und grün, mit Gruppen im Mittelpunkt. | Startseite, Verbinden, Über uns, Besuch planen | Startseite, Verbinden, Über uns, Besuch, Geben (nur Link) |
| **Medien zuerst** | Kräftig und dunkel, um Predigten und Streaming herum gebaut. | Startseite, Über uns | Startseite, Über uns, Predigten, Live, Geben (alle drei nur Link) |
| **Tradition** | Warme Neutraltöne und klassische Schrift für eine etablierte Gemeinde. | Startseite, Über uns | Startseite, Über uns, Predigten (nur Link), Geben (nur Link) |

Die Seiten werden unter `/`, `/about`, `/visit` und `/connect` angelegt. Die Einträge „nur Link“ verweisen auf `/sermons`, `/donate` und `/stream`, die B1 aus Ihrer [Predigtbibliothek](../sermons/managing-sermons.md), den [Online-Spenden](../donations/online-giving-setup.md) und dem [Livestream](../sermons/live-streaming.md) erzeugt.

:::info
Eine Vorlage übernimmt Farben und Schriften nur für eine Website, für die nie eine Farbpalette gespeichert wurde. Sobald Sie unter [Erscheinungsbild](./appearance.md) Ihre eigene Palette gespeichert haben, lässt das Anwenden einer Vorlage Ihre Farben und Schriften unverändert. Vorlagen überschreiben nie vorhandene Seiten, und ein Navigationslink wird übersprungen, wenn Sie bereits einen mit demselben Pfad oder demselben Text haben.
:::

:::tip
Vorlagen sind ein Ausgangspunkt, keine Festlegung. Nach dem Anwenden können Sie Abschnitte hinzufügen, entfernen und neu anordnen, [einen Abschnitt auf ein anderes Layout umstellen](./page-editor.md#switching-a-sections-layout) und jede Farbe und Schrift ändern.
:::

## Eine Seite mit KI erzeugen {#ai}

Der Seitentyp **KI** schreibt einen ersten Entwurf einer Seite – ihre Abschnitte, Überschriften, Texte und Fotos – aus einer Beschreibung, die Sie eingeben.

1. Klicken Sie auf der Ansicht **Seiten** auf **Seite hinzufügen**.
2. Klicken Sie unter **Seitentyp** auf **KI**.
3. Geben Sie den **Seitentitel** ein. Der Pfad der Seite wird wie bei jeder anderen Seite aus dem Titel gebildet.
4. Beschreiben Sie im Beschreibungsfeld die gewünschte Seite. Der Hinweis lautet: *Beschreiben Sie die gewünschte Seite. Echte Details (Termine, Uhrzeiten, Namen, für wen sie ist) verbessern das Ergebnis. Was Sie weglassen, wird durch eine vernünftige Schätzung ergänzt, die Sie bearbeiten können.* Die Beschreibung muss mindestens 10 Zeichen lang sein. Der Dialog bietet drei Beispiele:
   - *Erstelle eine einladende Startseite mit unserem Gemeindenamen, Leitbild, Gottesdienstzeiten und einer Spendenschaltfläche*
   - *Erstelle eine Dienstseite, die unsere Jugendgruppe, das Lobpreisteam und die Gemeindearbeit mit Fotos zeigt*
   - *Erstelle eine Kontaktseite mit einer Karte zu unserem Standort, Telefonnummer, E-Mail-Formular und Links zu sozialen Netzwerken*
5. Klicken Sie auf **Speichern**. Ein Fortschrittsbalken durchläuft **Kirchenangaben werden gesammelt...**, **Seitenstruktur wird geplant...**, **5 Abschnitte werden erzeugt...** (mit der Anzahl der geplanten Abschnitte), **Seitenabschnitte und Elemente werden erstellt...** und **Neue Seite wird geöffnet...**, während die Seite geplant und geschrieben wird.
6. Die neue Seite öffnet sich in ihrer Vorschau. Klicken Sie auf **Inhalt bearbeiten**, um jeden Abschnitt zu prüfen, Vermutungen der KI zu korrigieren und Standardfotos durch eigene zu ersetzen.

### Was die KI verwendet

Zusätzlich zu Ihrer Beschreibung erhält der Generator den Namen und die Adresse Ihrer Kirche, die Farbpalette Ihrer Website, Ihre Gottesdienstzeiten und Gruppen, sofern Sie sie eingerichtet haben, und ob Fotos gesucht werden sollen. Er plant zuerst den Seitenaufbau, schreibt dann jeden Abschnitt und füllt Lücken, die er nicht kennen kann (den Namen eines Pastors, ein Datum), mit einem plausiblen Platzhalter, den Sie prüfen und bearbeiten sollten.

Hat Ihre Website beim Erzeugen noch keine Seiten, wählt die KI außerdem eine Startpalette und ein Schriftpaar für die Website und speichert sie unter [Erscheinungsbild](./appearance.md). Eine Website mit vorhandenen Seiten behält ihr bisheriges Aussehen.

### Wenn die Erzeugung fehlschlägt

Der Dialog zeigt das Problem über dem Beschreibungsfeld an – etwa *Bitte geben Sie eine ausführliche Beschreibung ein (mindestens 10 Zeichen).*, *Gliederung der Seite konnte nicht erzeugt werden* oder *Alle Abschnitte konnten nicht erzeugt werden. Bitte versuchen Sie es erneut.* Bei einem Fehlschlag wird nichts angelegt; passen Sie die Beschreibung an und klicken Sie erneut auf **Speichern**.

:::warning
Lesen Sie eine von der KI entworfene Seite sorgfältig, bevor Sie sie veröffentlichen. Sie ist so geschrieben, dass sie fertig klingt; daher kann eine geschätzte Angabe (eine Uhrzeit, ein Name, eine Telefonnummer) richtig wirken, obwohl sie falsch ist. Fügen Sie unter **Seiteneinstellungen** eine [Metabeschreibung](./managing-pages.md#page-settings) hinzu, sobald der Inhalt endgültig ist.
:::

## Verwandte Artikel

- [Seiten verwalten](./managing-pages.md) -- Seiteneinstellungen, Navigation und die übrigen Seitentypen
- [Den Seiteneditor verwenden](./page-editor.md) -- Die Seiten fertigstellen, die eine Vorlage oder die KI erstellt hat
- [Erscheinungsbild](./appearance.md) -- Die Farben und Schriften ändern, die eine Vorlage festgelegt hat
- [Elementreferenz](./element-reference.md) -- Einstellungen für jedes Element, das die erzeugten Abschnitte enthalten

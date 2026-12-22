---
title: "Den Seiteneditor verwenden"
description: "Erstellen Sie Website-Seiten im Seiteneditor von B1 Admin: Fügen Sie Abschnitte und Elemente hinzu, gestalten Sie sie, zeigen Sie eine Vorschau auf dem Telefon an, veröffentlichen Sie Entwürfe und nutzen Sie Rückgängig und den Bearbeitungsverlauf."
---

# Den Seiteneditor verwenden

<div class="article-intro">

Der Seiteneditor von B1 ist ein visueller Baukasten zum Ziehen und Ablegen, mit dem Sie die Seiten Ihrer Gemeindewebsite gestalten, ohne Code zu schreiben. Sie können Abschnitte und Inhaltsblöcke hinzufügen, Stile anpassen, Ihre Arbeit in der Vorschau ansehen und Änderungen rückgängig machen – alles direkt im Browser.

</div>

## Schulungsvideo {#training-video}

<YouTube id="m2B_JxmfFm4" title="Seiten und Navigation in B1 bearbeiten" next="Verbinden einer eigenen Domain in B1" nextUrl="/docs/b1-admin/settings/custom-domain" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Schließen Sie die [Ersteinrichtung](./initial-setup.md) ab, damit Ihre Website konfiguriert ist
- Legen Sie mindestens eine Seite unter [Seiten verwalten](./managing-pages.md) an
- Sie benötigen die Berechtigung **Inhalte bearbeiten** (content.edit), um auf den Editor zuzugreifen

</div>

## Den Editor öffnen {#opening-the-editor}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Website** auf und klicken Sie auf **Seiten**.
2. Suchen Sie in der Tabelle Seiten die Seite, die Sie bearbeiten möchten, und klicken Sie auf **Inhalt bearbeiten**.

Der Editor öffnet sich im Vollbildmodus mit einer Live-Vorschau Ihrer Seite. Die Werkzeugleiste oben enthält von links nach rechts:

- **Beenden** – verlässt den Editor und öffnet die [Vorschauseite](./managing-pages.md#the-page-preview-screen) der Seite (oder die Liste der Blöcke, wenn Sie einen Block bearbeiten).
- Die Bezeichnung **Seite** oder **Block** mit ihrem Namen und bei Seiten ein Statusabzeichen: **Mit dem Speichern live**, **Veröffentlicht** oder **Nicht veröffentlichte Änderungen** (siehe [Speichern und Veröffentlichen](#saving-and-publishing)).
- **Rückgängig** und **Wiederholen**, dann der Speicherstatus: **Wird gespeichert …**, **Alle Änderungen gespeichert** mit der Angabe, wie lange her, oder **Speichern fehlgeschlagen**.
- **Veröffentlichen** (nur bei Seiten), die Vorschau-Schaltflächen **Desktop** und **Mobil** sowie **Inhalt hinzufügen**.
- Das Symbol **Barrierefreiheit prüfen**, das eine Anzahl zeigt, wenn die Seite Probleme hat (siehe [Barrierefreiheitsprüfung](./accessibility-checker.md)).
- Das Menü **Mehr** (⋮) mit **Verlauf anzeigen**, **Nicht veröffentlichte Änderungen verwerfen** und **Veröffentlichung deaktivieren** (beide nur bei einer veröffentlichten Seite), **Website-Fußzeile bearbeiten** (öffnet Ihren [Fußzeilen-Block](./blocks.md#your-site-footer-is-a-block)) und **Hilfe**.

Klicken Sie auf **Inhalt hinzufügen**, um den Bereich **Elemente hinzufügen** links zu öffnen; klicken Sie auf einen Abschnitt oder ein Element, um rechts dessen Einstellungen zu öffnen.

**Hilfe** öffnet **Grundlagen des Seiteneditors**, eine kurze Karte mit Tipps zum Hinzufügen, Bearbeiten und Anordnen von Inhalten, zum Rückgängigmachen und Verlauf sowie zu den Tastenkombinationen, außerdem einen Link **Vollständige Dokumentation** zu dieser Website.

Sie können auch auf einem Telefon oder einem anderen schmalen Bildschirm (etwa 900 Pixel breit oder weniger) bearbeiten. Dort zeigt die Seite immer ihr Telefon-Layout (der Umschalter **Desktop**/**Mobile** für die Vorschau ist ausgeblendet), die Werkzeugleiste umbricht sich auf mehrere Zeilen, und die Werkzeugleiste jedes Abschnitts bleibt sichtbar, statt nur beim Darüberfahren zu erscheinen. Das Panel **Add Elements** und das Einstellungspanel füllen jeweils den Bildschirm, solange sie geöffnet sind; ein Klick auf ein Element in **Add Elements** schließt das Panel, damit Sie die Seite wieder sehen, und **Esc** schließt es ebenfalls.

:::info
Der Editor wird immer im Hellmodus angezeigt, unabhängig von der Designeinstellung Ihres B1 Admin, und verwendet die Überschriften- und Fließtextschriften, die Sie unter [Erscheinungsbild](./appearance.md) gewählt haben. So entspricht die Vorschau genau dem, wie Ihre Seite für Besucher aussehen wird.
:::

## Seitenaufbau: Abschnitte und Elemente {#page-structure-sections-and-elements}

Jede Seite besteht aus zwei Ebenen:

- **Abschnitte** -- Die obersten Container, die Ihre Seite in horizontale Bänder gliedern (zum Beispiel einen Titelbereich, einen Inhaltsblock oder eine Fußzeilenleiste). Jede Seite braucht mindestens einen Abschnitt, bevor Sie Inhalte hinzufügen können.
- **Elemente** -- Die einzelnen Inhaltsteile innerhalb eines Abschnitts, etwa Texte, Bilder, Schaltflächen, Karten, Formulare und Kalender.

### Einen Abschnitt hinzufügen {#adding-a-section}

1. Auf einer leeren Seite klicken Sie im Kasten **Diese Seite ist leer** auf **Ersten Abschnitt hinzufügen**. Andernfalls klicken Sie auf **Inhalt hinzufügen** und ziehen **Abschnitt** auf die Seite, oder Sie fahren zwischen zwei Abschnitte und klicken auf die Schaltfläche **+** (**Abschnitt hinzufügen**), die auf der Linie zwischen ihnen erscheint.
2. Wählen Sie im Dialogfeld **Abschnittslayout auswählen**, wie Sie beginnen möchten:
   - **Aus einer Vorlage** -- Klicken Sie auf eine Vorlagenkarte, um sie als vollständig gestalteten, vorausgefüllten Abschnitt einzufügen. Mit den Chips oben (**Alle**, **Titelbereich**, **Über uns**, **Angebote**, **Personen**, **Medien**, **Spenden**, **Aufruf zum Handeln**) filtern Sie nach Kategorie. Die Vorlagen sind:
     - **Titelbereich** -- **Zentrierter Titelbereich**, **Geteilter Titelbereich**, **Verlaufs-Titelbereich**
     - **Über uns** -- **Willkommen**, **Über uns**, **Unsere Geschichte**, **Zeugnis**
     - **Angebote** -- **Gottesdienstzeiten**, **So finden Sie uns**
     - **Personen** -- **Das Team kennenlernen**, **Dienstbereiche**, **Gruppen durchsuchen**, **Gruppenliste**, **FAQ**
     - **Medien** -- **Neueste Predigten**, **Online ansehen**
     - **Spenden** -- **Spendenbanner**, **Möglichkeiten zu geben**
     - **Aufruf zum Handeln** -- **Aufruf zum Handeln**, **Verbinden**, **Fotogalerie**, **Bibelvers-Banner**
   - **Leerer Abschnitt** -- Ein leerer Abschnitt, den Sie von Grund auf aufbauen. Um ihn in Spalten zu teilen, fügen Sie darin ein Element **Zeile** hinzu.
3. Der neue Abschnitt erscheint in der Vorschau. Klicken Sie darauf, um ihn auszuwählen und Hintergrund, Farben und weitere Stileinstellungen zu konfigurieren.

Fahren Sie mit der Maus über einen Abschnitt, erscheint seine Werkzeugleiste oben rechts: Griff zum Ziehen (**Zum Neuordnen ziehen**), **Abschnittseinstellungen**, **Abschnitt nach oben verschieben**, **Abschnitt nach unten verschieben**, **Abschnitt duplizieren**, **Anderes Layout ausprobieren** und **Abschnitt löschen**. Ein Doppelklick auf einen leeren Bereich eines Abschnitts öffnet ebenfalls seine Einstellungen.

### Das Layout eines Abschnitts wechseln {#switching-a-sections-layout}

Haben Sie einen Abschnitt bereits ausgearbeitet, möchten aber eine andere Struktur? Klicken Sie in der Werkzeugleiste des Abschnitts auf **Anderes Layout ausprobieren**. Das Dialogfeld **Abschnittslayout wechseln** zeigt dieselbe Vorlagengalerie; wählen Sie eine aus, und Ihre vorhandenen Überschriften, Texte, Schaltflächen und Fotos werden in die neue Anordnung übernommen. Wie das Dialogfeld warnt, *geht zusätzlicher Inhalt, der nicht in das neue Layout passt, verloren. Mit Rückgängig stellen Sie ihn wieder her.* Die Schaltfläche wird nur für Abschnitte angeboten, die Inhalt zu übertragen haben, und nicht für Abschnitte eines [wiederverwendbaren Blocks](./blocks.md).

### Elemente zu einem Abschnitt hinzufügen {#adding-elements-to-a-section}

1. Klicken Sie auf **Inhalt hinzufügen**, um den Bereich **Elemente hinzufügen** zu öffnen. Nutzen Sie **Elemente suchen** oder die Reiter (**Alle**, **Häufig**, **Medien**, **Gemeinde**, **Erweitert** und **Blöcke**, sobald Sie [wiederverwendbare Blöcke](./blocks.md) haben), um ein Element zu finden.
2. Ziehen Sie das Element in einen Abschnitt in der Vorschau (dort erscheint ein Ziel **Hier ablegen, um Element hinzuzufügen**), oder wählen Sie auf der Seite ein Element aus und klicken Sie dann auf eine Karte, um das neue Element direkt danach einzufügen. Wenn Sie mit dem Mauszeiger über eine Karte fahren, lesen Sie deren einzeilige Beschreibung. Die Elemente sind (alle Einstellungen jedes Elements finden Sie in der [Elementreferenz](./element-reference.md)):
   - **Zeile** -- Teilt einen Abschnitt in nebeneinanderliegende Spalten
   - **Box** -- Gruppiert Elemente in einem gestalteten Container
   - **Karussell** -- Wechselt durch eine Reihe von Folien in voller Breite
   - **Leerraum** -- Fügt vertikalen Leerraum ein
   - **Text** -- Überschriften, Absätze und Rich-Text
   - **Bild** -- Ein Foto hochladen oder darauf verlinken
   - **Schaltflächen-Link** -- Eine anklickbare Schaltfläche für einen Aufruf zum Handeln
   - **Karte** -- Ein Bild mit Titel und Beschreibung
   - **Formular** -- Bettet ein [Formular](../forms/creating-forms.md) direkt auf der Seite ein. Hat das Formular ein [Kopfbild](../forms/creating-forms.md#adding-a-header-photo), erscheint es oberhalb der Fragen
   - **Kalender** -- Zeigt einen Veranstaltungskalender an
   - **Aufklappbar** -- Frage-und-Antwort-Blöcke im Akkordeon-Stil
   - **Video** -- Bettet ein Video über seine URL ein
   - **Gruppenübersicht** -- Ein filterbares Verzeichnis aller Gruppen der Gemeinde mit optionaler Suche, Kategoriefilter und Bezeichnungsfilter. Sein **Layout** kann **Raster** (Standard) oder **Scrollend (automatisch)** sein – siehe [Scrollende Layouts](#scrolling-layouts)
   - **Gruppenliste** -- Kacheln für Ihre öffentlichen Gruppen, optional nur die Gruppen mit einer bestimmten Bezeichnung. Sein **Layout** kann **Raster** (Standard; bis zu drei Kacheln pro Zeile) oder **Scrollend (automatisch)** sein – siehe [Scrollende Layouts](#scrolling-layouts)
   - **Symbol-Merkmal** -- Ein Symbol mit Titel und kurzer Beschreibung für Merkmale oder Schwerpunkte des Dienstes
   - **Galerie** -- Ein Raster oder Masonry-Layout mit mehreren Fotos
   - **Zeugnis** -- Ein oder mehrere Zitate mit Name, Rolle und Foto des Verfassers
   - **Social-Media-Symbole** -- Verlinkte Symbole für die Social-Media-Profile Ihrer Gemeinde: Facebook, Instagram, WhatsApp, YouTube, X, TikTok, Vimeo und Podcast. Tragen Sie für jedes Symbol, das Sie anzeigen möchten, einen Link ein; für **WhatsApp** verwenden Sie einen Link `https://wa.me/` mit Ihrer Nummer oder einen Einladungslink zu einer Gruppe
   - **Countdown** -- Ein Timer, der auf ein Datum oder eine wöchentliche Gottesdienstzeit herunterzählt
   - **Kennzahlen** -- Eine Reihe großer Zahlen mit Beschriftungen (Mitglieder, Jahre, Standorte)
   - **Kampagnenfortschritt** -- Ein Live-Fortschrittsbalken für eine Spendenkampagne, der die bisher gesammelte Summe zu einem Fondsziel zeigt
   - **Mitarbeitenden-Raster** -- Fotokarten für die Mitglieder einer Gruppe; die Gruppe muss die Option **öffentliche Mitgliederliste** aktiviert haben
   - **Gottesdienstzeiten** -- Der Gottesdienstplan Ihrer Standorte, automatisch aus der Einrichtung der Anwesenheit übernommen
   - **Predigten** -- Ihre Predigtbibliothek als vollständige Übersicht oder als Raster, Liste oder hervorgehobenes neuestes Layout
   - **Standort** -- Eine eingebettete Karte, die auf die Adresse Ihrer Gemeinde zentriert ist
   - **Tabelle** -- Ein einfaches Raster aus Zeilen und Spalten für tabellarische Inhalte
   - **Text mit Foto** -- Text und ein Bild nebeneinander
   - **Logo** -- Das Logo Ihrer Gemeinde, übernommen aus [Erscheinungsbild](./appearance.md)
   - **Stream** -- Der Player Ihres Livestreams, direkt auf der Seite eingebettet
   - **Podcast** -- Eine Liste von Folgen aus einer externen Podcast-RSS-Feed-URL, die Sie angeben, mit Einstellungen, wie viele Folgen angezeigt werden und ob Datum und Beschreibungen erscheinen. Jede Folge auf der Live-Website hat einen Audioplayer, einen Link **Herunterladen**, der die Audiodatei der Folge unter dem Titel der Folge speichert, und eine Schaltfläche **Teilen**, die die Seite der Folge sendet (oder ihre Audiodatei, wenn der Feed keinen Seitenlink hat) und den Link kopiert, wenn das Gerät nicht teilen kann. Dies dient dazu, einen beliebigen Podcast-Feed auf Ihrer Website hervorzuheben; um Ihre eigenen Predigten als Podcast zu veröffentlichen, siehe stattdessen [Predigten verwalten](../sermons/managing-sermons.md#your-podcast-feed)
   - **Spenden** -- Ein vollständiges Spendenformular, auf der Seite eingebettet
   - **Spenden-Link** -- Eine Schaltfläche, die Ihre Spendenseite öffnet
   - **HTML** -- Ihr eigenes rohes HTML für fortgeschrittene Anwendungsfälle, etwa die Einbettung eines Widgets eines Drittanbieters (siehe [Das HTML-Element verwenden](#using-the-html-element))
   - **Eingebettete Seite** -- Bettet eine andere Webseite über ihre URL in einem Rahmen ein
3. Konfigurieren Sie das Element über den Einstellungsbereich, der erscheint.

### Das HTML-Element verwenden {#using-the-html-element}

Das Element **HTML** hat zwei Felder:

- **HTML-Inhalt** -- Das Markup, das auf der Seite angezeigt wird. Alle `<script>`-Tags, die Sie hier einfügen, werden auf Ihrer Live-Website ausgeführt.
- **JavaScript (ohne script-Tag)** -- Skriptcode, der beim Laden der Seite ausgeführt wird. Sie können hier auch einen Einbettungscode eines Anbieters mit seinen `<script>`-Tags einfügen; er wird auf der Live-Website ausgeführt.

Fügen Sie in das JavaScript-Feld nur eine Web-Adresse (etwa einen Bildlink) ein, wird das Feld rot und zeigt die Warnung *„Dies ist eine Web-Adresse, kein JavaScript.“* Eine nackte Adresse in diesem Feld bewirkt nichts. Um ein Bild anzuzeigen, verwenden Sie ein Element **Bild** oder fügen Sie `<img src="...">` in **HTML-Inhalt** ein.

### Das Kalender-Element verwenden {#using-the-calendar-element}

Das Element **Kalender** zeigt Veranstaltungen aus einem Ihrer Kalender:

1. Wählen Sie unter **Auswahl** entweder **Gruppenkalender** (die Veranstaltungen einer Gruppe – die Liste zeigt Gruppen, denen Sie angehören) oder **Kuratierter Kalender** (ein Kalender, den Sie unter **Kalender** erstellt haben; siehe [Kuratierter Kalender](../calendars/curated-calendar.md)).
2. Wählen Sie unter **Kalender auswählen** die Gruppe oder den Kalender.
3. Wählen Sie unter **Anzeige**, wie er dargestellt werden soll:
   - **Monatskalender** -- Ein Monatsraster, durch das Besucher blättern können. Jede Veranstaltung ist in der Farbe der Gruppe eingefärbt, zu der sie gehört, sodass die Veranstaltungen einer Gruppe in jedem Kalender dieselbe Farbe haben. B1 wählt die Farben automatisch; Sie müssen nichts einrichten.
   - **Anstehende Veranstaltungen** -- Ein Raster aus Kacheln für die nächsten anstehenden Veranstaltungen (standardmäßig 12; Sie ändern die Anzahl mit der Einstellung **Anzahl der Veranstaltungen**); eine wiederkehrende Veranstaltung wird einmal an ihrem nächsten Termin gezeigt. Jede Kachel zeigt das Foto der Veranstaltung (oder ihren Titel auf der dunklen Farbe Ihres Designs, wenn kein Foto vorhanden ist), ein Datumsabzeichen, Tag und Uhrzeit sowie die erste Zeile der Beschreibung. Eine Schaltfläche **Abonnieren** über den Kacheln ermöglicht es Besuchern, den ICS-Link des Kalenders zu kopieren oder ihn herunterzuladen. Für diese Anzeige erscheint eine Einstellung **Layout**: **Raster** (Standard) oder **Scrollend (automatisch)**, bei der die Kacheln in einer einzigen Reihe liegen, die sich von selbst weiterbewegt (siehe [Scrollende Layouts](#scrolling-layouts)). Bei einem **Kuratierten Kalender** aktivieren Sie die Einstellung **Gruppen-Kennzeichen**, um den Namen der Gruppe jeder Veranstaltung oben rechts auf ihrer Kachel in der Kalenderfarbe dieser Gruppe anzuzeigen. Veranstaltungen archivierter oder vertraulicher Gruppen erhalten kein Kennzeichen.
4. Um nur bestimmte Veranstaltungen anzuzeigen, geben Sie unter **Nur Veranstaltungen mit Schlagwort** ein Schlagwort ein – zum Beispiel `youth`. Erscheinen werden nur Veranstaltungen, deren **Schlagwörter** dieses Wort enthalten. Lassen Sie das Feld leer, um alle Veranstaltungen anzuzeigen. Schlagwörter legen Sie bei jeder Veranstaltung fest; siehe [Veranstaltungen hinzufügen und bearbeiten](../calendars/creating-calendars.md#adding-and-editing-events).

Bei beiden Anzeigen öffnet ein Klick auf eine Veranstaltung ihre eigene Seite auf Ihrer Website. Die Veranstaltungsseite zeigt das Foto der Veranstaltung, Titel, Datum und Uhrzeit sowie die Beschreibung, außerdem einen Kasten mit **Wann** (einschließlich des Wiederholungsmusters bei wiederkehrenden Veranstaltungen) und **Wo** (die für sie gebuchten Räume). Ist die Anmeldung aktiviert, erscheint außerdem die Schaltfläche **Für diese Veranstaltung anmelden**, und ein Link **Zu meinem Kalender hinzufügen** lädt die Veranstaltung als Kalenderdatei herunter. Die Seite ist so eingerichtet, dass Suchmaschinen Datum und Einzelheiten der Veranstaltung in ihren Ergebnissen anzeigen können. Veranstaltungsseiten aus kuratierten Kalendern, die auf Ihren Seiten angezeigt werden (für Veranstaltungen der nächsten sechs Monate), werden außerdem in der Sitemap Ihrer Website aufgeführt, damit Suchmaschinen sie finden.

### Scrollende Layouts {#scrolling-layouts}

Das Layout **Scrollend (automatisch)** bei der **Gruppenübersicht**, der **Gruppenliste** und der Anzeige **Anstehende Veranstaltungen** des Kalender-Elements ordnet die Kacheln in einer Reihe statt in einem Raster an. Auf dem Telefon füllt jede Kachel die Reihe; auf dem Computer passen zwei Kacheln nebeneinander. Gibt es mehr Kacheln, als hineinpassen, dann:

- bewegt sich die Reihe etwa alle vier Sekunden um eine Kachel weiter und beginnt nach der letzten Kachel wieder bei der ersten.
- hält sie an, sobald ein Besucher mit der Maus darüberfährt, sie berührt oder per Tabulator hineinspringt, und setzt ein paar Sekunden später fort.
- zeigt sie darunter eine Reihe Punkte, einen pro Kachel, wobei der Punkt der aktuellen Kachel gefüllt ist. Besucher können auf einen Punkt klicken, um direkt zu dieser Kachel zu springen.

Auf Geräten mit reduzierter Bewegung bleibt die Reihe stehen, und Besucher wischen oder scrollen sie selbst. Passen alle Kacheln hinein, bewegt sich die Reihe nicht, und es erscheinen keine Punkte.

### Elemente auswählen und anordnen {#selecting-and-arranging-elements}

Klicken Sie auf ein Element, um es auszuwählen. Ein dünner Rahmen markiert die Auswahl, eine kleine Werkzeugleiste darüber zeigt **Duplizieren**, **Nach oben**, **Nach unten** und **Löschen**, und die Einstellungen des Elements öffnen sich im Bereich rechts. Die Kopfzeile des Bereichs zeigt einen Pfad, wo das Element liegt – etwa **Abschnitt > Zeile > Spalte > Bild** –, und Sie können auf jeden Teil klicken, um zu diesem Abschnitt, dieser Zeile oder Spalte zu springen (der Bereich nennt eine ausgewählte Spalte einen **Layoutcontainer**). Drücken Sie **Esc**, um die Auswahl aufzuheben.

Solange ein Element ausgewählt ist, können Sie außerdem die kleinen Griffe an seinen Kanten ziehen, um seinen Abstand direkt auf der Seite zu ändern: Die blauen Griffe legen den Außenabstand fest (Raum außerhalb des Elements), die orangefarbenen den Innenabstand (Raum innerhalb des Elements). Ein Hinweis zeigt den Wert, während Sie ziehen.

Zum Neuordnen ziehen Sie Abschnitte oder Elemente am Griffsymbol (sechs Punkte). Sie können Elemente innerhalb eines Abschnitts verschieben oder zwischen Abschnitten bewegen; während Sie ziehen, erscheinen oben und unten auf einer langen Seite die Ziele **Nach oben scrollen** und **Nach unten scrollen**, damit Sie den Rest der Seite erreichen. Das Löschen eines Elements oder Abschnitts fragt zur Bestätigung nach (**Element löschen?** / **Abschnitt löschen?**); beides lässt sich direkt danach mit **Rückgängig** zurücknehmen.

### Tastenkürzel {#keyboard-shortcuts}

- **Strg+Z** / **Cmd+Z** -- Rückgängig; **Strg+Umschalt+Z** (oder **Strg+Y**) / **Cmd+Umschalt+Z** -- Wiederholen
- **Entf** oder **Rücktaste** -- das ausgewählte Element löschen (nach Bestätigung)
- **Strg+D** / **Cmd+D** -- das ausgewählte Element duplizieren
- **Alt+Pfeil nach oben** / **Alt+Pfeil nach unten** -- das ausgewählte Element nach oben oder unten verschieben
- **Esc** -- Auswahl aufheben und den Einstellungsbereich schließen

Die Tastenkürzel werden ignoriert, solange Sie in einem Textfeld schreiben, sodass sie das Bearbeiten von Inhalten nicht stören.

## Ihre Seite gestalten {#styling-your-page}

### Abschnittsstile {#section-styles}

Klicken Sie auf einen Abschnitt (oder seine Schaltfläche **Abschnittseinstellungen**), um den Bereich **Abschnitt bearbeiten** zu öffnen. Sie können Folgendes festlegen:

- **ID** -- ein optionaler Ankername für den Abschnitt, etwa `team`. Besucher können dann direkt über einen Link wie `/about#team` dorthin springen, und ein Navigationslink kann ebenso darauf verweisen.
- **CSS-Klasse** -- optionale, durch Leerzeichen getrennte Klassennamen für den Abschnitt, die Sie unter **Eigenes CSS** im Bereich [Erscheinungsbild](./appearance.md#custom-css-and-javascript) gestalten können.
- **Aktuelle Farben** -- Eine Probe zeigt die aktuellen Hintergrund- und Textfarben des Abschnitts. Auf dem Reiter **Vorgeschlagen** klicken Sie auf eine der Kombinationen aus Ihrer [Palette](./appearance.md#color-palette); es werden nur Paarungen mit ausreichendem Kontrast angeboten, und eine passende Linkfarbe wird für Sie gewählt. Auf dem Reiter **Benutzerdefiniert** legen Sie den **Hintergrundtyp** fest – **Farbe** (ein Farbwähler, eine Reihe Grautöne, Ihre Palettenfarben oder ein eingegebener Wert in **Hintergrund**), **Bild** (**Foto auswählen** aus Ihrer Galerie) oder **Youtube-Video** (geben Sie die **Youtube-ID** ein) – und wählen **Überschriftenfarbe**, **Textfarbe** und **Linkfarbe** aus Ihren Palettenfarben. Bei einem Bildhintergrund klicken Sie auf das Bild, um dessen **Fokuspunkt** festzulegen (den Teil, der beim Zuschneiden sichtbar bleibt), und verwenden **Hintergrunddeckkraft** (0 bis 1) und **Überlagerungsfarbe**, um das Bild zu tönen, damit der Text lesbar bleibt.
- **Sichtbarkeit** -- **Auf dem Computer ausblenden** oder **Auf dem Telefon ausblenden**.
- **Stile** -- abschnittsspezifische Überschreibungen für Rahmen, Farbe, Schrift, Höhe, Zeilenhöhe, Außenabstand, Innenabstand und Breite für **Alle**, **Nur Computer** oder **Nur Telefon** (siehe [Stile für einen einzelnen Abschnitt oder ein einzelnes Element](#styles-for-one-section-or-element)).
- **Animationen** -- eine **Animation beim Erscheinen** und eine **Geschwindigkeit beim Erscheinen** für den Moment, in dem der Abschnitt beim Scrollen ins Bild kommt (dieselben Auswahlmöglichkeiten wie bei Elementen; siehe die [Gruppe Animation](./element-reference.md#animation-group)).
- **Formtrenner** -- ein **oberer Trenner** und ein **unterer Trenner**. Wählen Sie eine **Form** (**Keine**, **Welle**, **Wellen**, **Schräge**, **Bogen**, **Dreieck** oder **Spitzen**), dann deren **Farbe**, einen **Stil** aus **Gefüllte Form** (der Standard, ein durchgehendes Band) oder **Linien** (die Kante der Form als dünne Linien, mit einer **Akzentlinienfarbe** für die letzte Linie), dann deren **Höhe** in Pixeln (Standard 60) und **Horizontal spiegeln**, um sie zu spiegeln.

Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen, oder auf **Abbrechen**, um sie zu verwerfen. Im Kopf des Bereichs finden Sie außerdem **Duplizieren** (erstellt eine Kopie des Abschnitts unter ihm) und **Umwandeln in**, das den Abschnitt nach einem Namen als neuen [wiederverwendbaren Block](./blocks.md) kopiert. **Löschen** entfernt den Abschnitt und alles, was darin ist.

Ein Abschnitt, der ein eingefügter [Abschnittsblock](./blocks.md) ist, zeigt nur eine Liste **Block**, mit der Sie wählen, welcher Block angezeigt wird; den Inhalt des Blocks bearbeiten Sie unter **Website > Blöcke**.

### Elementeinstellungen {#element-settings}

Klicken Sie auf ein beliebiges Element, um dessen Bereich **Element bearbeiten** zu öffnen. Die meisten Elemente haben drei Gruppen – **Inhalt** (die eigenen Felder des Elements), **Stil** (Abstände, Größe, Rahmen, Farbe und Schrift überschreiben) und **Animation** – sowie eine Gruppe **Erweitert** mit einem Feld **CSS-Klasse** und oben die Schalter **Auf dem Computer ausblenden** und **Auf dem Telefon ausblenden**. Klicken Sie auf **Speichern**, um Ihre Änderungen zu behalten. Die Felder **Inhalt** jedes Elements sind in der [Elementreferenz](./element-reference.md) aufgeführt.

### Stile für einen einzelnen Abschnitt oder ein einzelnes Element {#styles-for-one-section-or-element}

Für eine feinere Steuerung öffnen Sie den Bereich **Stile** in den Einstellungen eines Abschnitts oder die Gruppe **Stil** in den Einstellungen eines Elements und klicken Sie unter **Alle**, **Nur Computer** oder **Nur Telefon** auf **Stil hinzufügen**. Wählen Sie eine **Eigenschaft** (etwa **Innenabstand oben**, **Schriftgröße**, **Hintergrundfarbe** oder **Textschatten**), geben Sie einen Wert ein und klicken Sie auf **Aktualisieren**; klicken Sie auf einen vorhandenen Stil, um ihn zu ändern, oder auf **Löschen**. Jeder Stil wirkt nur auf diesen Abschnitt oder dieses Element und beeinflusst daher nicht den Rest der Seite. Die vollständige Liste der Eigenschaften finden Sie in der [Elementreferenz](./element-reference.md#style-group).

:::tip
Wenn Sie Stile für Ihre gesamte Website festlegen müssen – etwa eine eigene Schrift oder eine globale Farbe –, verwenden Sie die Einstellungen unter [Erscheinungsbild](./appearance.md) statt eigenem CSS auf einzelnen Seiten.
:::

## Die Seite in der Vorschau ansehen {#previewing-your-page}

Verwenden Sie die Vorschau-Steuerung in der Werkzeugleiste, um zu prüfen, wie Ihre Seite bei verschiedenen Bildschirmgrößen aussieht:

- **Desktop** -- Ansicht in voller Browserbreite
- **Mobil** -- Schmale Ansicht in Telefongröße

Auf dem Telefon werden die Spalten einer Zeile untereinander in voller Breite gestapelt, sofern Sie in den Einstellungen der Zeile nicht eine **Breite auf dem Telefon** festlegen. Listen von Predigten und Podcast-Folgen zeigen auf dem Telefon den Text jeder Folge außerdem unter ihrem Vorschaubild.

Um die Live-Seite genau so zu sehen, wie Besucher sie sehen, gehen Sie zurück zur Liste der Seiten und klicken Sie auf den Pfad der Seite. Sie öffnet sich in einem neuen Browser-Tab.

## Barrierefreiheit prüfen {#checking-accessibility}

Klicken Sie in der Werkzeugleiste auf das Symbol **Barrierefreiheit prüfen** (es zeigt eine Anzahl, wenn Probleme gefunden werden), um den Bereich **Barrierefreiheit** zu öffnen. Er listet fehlenden Alternativtext, geringen Farbkontrast, Überschriften in falscher Reihenfolge und Links ohne Text auf, nach Abschnitt gruppiert, mit einer Schaltfläche **Auf der Seite anzeigen** für jeden Eintrag. Siehe [Barrierefreiheitsprüfung](./accessibility-checker.md) für jede Regel und wie Sie sie beheben.

## Änderungen rückgängig machen {#undoing-changes}

Der Editor erfasst Ihren Bearbeitungsverlauf automatisch. Verwenden Sie die Schaltflächen der Werkzeugleiste oder Tastenkürzel, um sich darin zu bewegen:

- **Rückgängig** (Strg+Z / Cmd+Z) -- Macht Ihre letzte Aktion rückgängig
- **Wiederholen** (Strg+Umschalt+Z oder Strg+Y / Cmd+Umschalt+Z) -- Wendet eine rückgängig gemachte Aktion erneut an

Sie können auch zu einem früheren Zeitpunkt springen. Öffnen Sie in der Werkzeugleiste das Menü **Mehr** (⋮) und klicken Sie auf **Verlauf anzeigen**. Das Dialogfeld **Bearbeitungsverlauf** listet jede Änderung mit ihrer Uhrzeit auf und markiert Ihren aktuellen Stand als **(aktuell)**. Klicken Sie auf einen Eintrag (oder auf seine Schaltfläche **Zu diesem Stand zurückkehren**), um die Seite in den Zustand zu diesem Zeitpunkt zurückzuversetzen.

:::info
Änderungen, die nach dem wiederhergestellten Zeitpunkt vorgenommen wurden, bleiben im Verlauf erhalten, sodass Sie mit **Wiederholen** oder einem späteren Eintrag wieder vorwärtsgehen können. Sobald Sie eine neue Änderung vornehmen, werden diese späteren Einträge durch sie ersetzt.
:::

## Speichern und Veröffentlichen {#saving-and-publishing}

Beim Verschieben, Duplizieren und Löschen von Abschnitten und Elementen, beim Ziehen der Abstandsgriffe und beim Hinzufügen von Inhalten wird sofort gespeichert; Änderungen in einem Einstellungsbereich werden gespeichert, wenn Sie auf dessen Schaltfläche **Speichern** klicken. Die Statusanzeige in der Werkzeugleiste zeigt **Wird gespeichert …**, während gespeichert wird, **Alle Änderungen gespeichert** (mit der Angabe, wie lange her), wenn alles abgelegt ist, oder **Speichern fehlgeschlagen**, wenn ein Speichern fehlschlug – prüfen Sie in diesem Fall Ihre Verbindung und versuchen Sie die Änderung erneut.

### Entwurfs- und Veröffentlichungsstatus {#draft-and-published-state}

Seiten können einen Veröffentlichungsstatus haben, der bestimmt, wann Besucher Ihre Änderungen sehen. Die Werkzeugleiste zeigt einen Statusmarker mit dem aktuellen Zustand:

- **Mit dem Speichern live** -- Die Seite nutzt keinen Veröffentlichungsprozess. Jede gespeicherte Änderung geht sofort live. Das ist der Standard für neue Seiten.
- **Nicht veröffentlichte Änderungen** -- Die Seite wurde schon einmal veröffentlicht, Sie haben seitdem aber Änderungen vorgenommen. Besucher sehen weiterhin die zuletzt veröffentlichte Version.
- **Veröffentlicht** -- Die Seite ist live, und Ihr gespeicherter Inhalt entspricht dem, was Besucher sehen.

Um Ihre Änderungen zu veröffentlichen, klicken Sie in der Werkzeugleiste auf **Veröffentlichen**. Die Seite geht sofort live.

Um zur letzten veröffentlichten Version zurückzukehren, ohne das zu beeinflussen, was Besucher sehen, öffnen Sie das Überlaufmenü (⋮) und klicken Sie auf **Nicht veröffentlichte Änderungen verwerfen**.

Um den Veröffentlichungsprozess nicht mehr zu verwenden, öffnen Sie das Überlaufmenü und klicken Sie auf **Veröffentlichung deaktivieren**. Bearbeitungen gehen dann wieder sofort live.

:::tip
Nutzen Sie den Entwurfs- und Veröffentlichungsprozess, wenn Sie eine Seite vorbereiten möchten – etwa für eine bevorstehende Veranstaltung – und sie erst im richtigen Moment live schalten wollen. Gestalten und prüfen Sie die Seite, und klicken Sie dann auf Veröffentlichen, wenn Sie bereit sind.
:::

## Verwandte Artikel {#related-articles}

- [Elementreferenz](./element-reference.md) -- Jedes Element und seine Einstellungen
- [Barrierefreiheitsprüfung](./accessibility-checker.md) -- Was der Editor prüft und wie Sie jedes Problem beheben
- [Wiederverwendbare Blöcke](./blocks.md) -- Inhalte einmal erstellen und auf vielen Seiten platzieren
- [Seiten verwalten](./managing-pages.md) -- Seiten erstellen, URLs festlegen und die Navigation der Website verwalten
- [Erscheinungsbild](./appearance.md) -- Websiteweite Farben, Schriften und Markenauftritt festlegen
- [Dateien](./files.md) -- Bilder und Dokumente für den Editor hochladen
- [Formulare erstellen](../forms/creating-forms.md) -- Formulare erstellen, die Sie auf Seiten einbetten können

---
title: "Elementreferenz"
description: "Jedes Element im Seiteneditor von B1 Admin mit allen seinen Einstellungen: Layout, Text, Medien, Gemeindedaten, Spenden, Formulare, Kalender und erweiterte Einbettungen."
---

# Elementreferenz

<div class="article-intro">

Elemente sind die Bausteine, die Sie in einen Abschnitt im [Seiteneditor](./page-editor.md) ziehen. Diese Seite listet jedes Element im Bereich **Elemente hinzufügen** und jede Einstellung in seiner Gruppe **Inhalt** auf, damit Sie wissen, was jedes Feld bewirkt, bevor Sie es ausfüllen. Die Gruppen **Stil** und **Animation** sind bei den meisten Elementen gleich und werden am Ende einmal beschrieben.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Inhalt bearbeiten** (content.edit), um den Editor zu öffnen
- Lesen Sie zuerst [Den Seiteneditor verwenden](./page-editor.md), um zu erfahren, wie Sie Elemente hinzufügen, auswählen, verschieben und gestalten
- Laden Sie die Fotos und Dokumente, die Sie verwenden möchten, unter [Dateien](./files.md) hoch; die Schaltflächen **Foto auswählen** unten öffnen dieselbe Galerie. Ihr Tab **Stock Photos** erlaubt außerdem, kostenlose Pexels-Fotos zu suchen, und unter **Website templates · AI-generated images** die zwölf KI-generierten Bilder, die die [Website-Vorlagen](./site-templates.md) verwenden (auch die Eingabe eines Suchbegriffs grenzt sie ein). Wählen Sie ein gesuchtes Foto oder ein Vorlagenfoto aus, öffnet sich das Zuschneidewerkzeug, damit Sie den Ausschnitt zuerst festlegen können.

</div>

## So funktionieren die Elementeinstellungen {#how-element-settings-work}

Klicken Sie auf ein Element, um es auszuwählen: Darüber erscheint eine schwebende Werkzeugleiste, und seine Einstellungen öffnen sich im Bereich rechts (ein Doppelklick öffnet die Einstellungen ebenfalls). Der Bereich enthält:

- **Sichtbarkeit:** Schalter oben – **Auf dem Computer ausblenden** und **Auf dem Telefon ausblenden** – die das Element nur für die jeweilige Bildschirmgröße verbergen.
- **Inhalt** – die eigenen Felder des Elements, die unten für jedes Element aufgeführt sind.
- **Stil** – elementspezifische Überschreibungen für Abstände, Größe, Rahmen, Farbe und Schrift (siehe [Gruppe Stil](#style-group)).
- **Animation** – ein Effekt, der abläuft, wenn das Element beim Scrollen ins Bild kommt (siehe [Gruppe Animation](#animation-group)).
- **Erweitert** – ein Feld **CSS-Klasse** (siehe [Gruppe Erweitert](#advanced-group)).

Klicken Sie unten im Bereich auf **Speichern**, um Ihre Änderungen zu behalten, oder auf **Abbrechen**, um sie zu verwerfen. **Löschen** entfernt das Element; der Link **Duplizieren** in der Kopfzeile des Bereichs erstellt direkt danach eine Kopie. Wenn Sie ein anderes Element anklicken, während der Bereich ungespeicherte Änderungen hat, fragt der Editor **Änderungen verwerfen?** – wählen Sie **Weiter bearbeiten** oder **Verwerfen**.

Felder, die als „Rich Text“ gekennzeichnet sind, öffnen eine Formatierungsleiste für Überschriften, fette und kursive Schrift, Listen, Links und Ausrichtung. Alles, was Sie dort eingeben, wird als HTML gespeichert.

:::info
Der Bereich **Elemente hinzufügen** ordnet die Elemente in Reiter: **Gemeinsam** (Layout- und Inhaltselemente), **Medien**, **Gemeinde** (Elemente, die Daten aus dem Rest von B1 abrufen) und **Erweitert**. **Alle** zeigt alles an, und ein Reiter **Blöcke** erscheint, sobald Sie mindestens einen [wiederverwendbaren Block](./blocks.md) haben. Die folgenden Überschriften richten sich nach diesen Reitern.
:::

## Gemeinsam: Layout-Elemente {#common-layout-elements}

### Zeile {#row}

Teilt einen Abschnitt in nebeneinanderliegende Spalten. Legen Sie in jede Spalte weitere Elemente.

- **Allgemeine Optionen** – **Hälften** (zwei gleich breite Spalten), **Drittel**, **Viertel**, **Fünftel** (fünf gleich breite Spalten) oder **Benutzerdefiniert**.
- **Benutzerdefiniert** – eine Tabelle mit einer Zeile pro Spalte. Die **Breite** jeder Spalte wird in Zwölfteln der Seite angegeben (**1 - 1/12** bis **12 - ganze Breite**). Klicken Sie auf **Spalte hinzufügen** oder **Entfernen**, um die Anzahl der Spalten zu ändern. Die Breiten müssen zusammen 12 ergeben; die Tabelle zeigt **Gesamt: 12/12** grün an, wenn dies zutrifft, und die Zeile kann erst gespeichert werden, wenn es so ist.
- **Alle Spalten gleich breit machen** – wird bei **Benutzerdefiniert** angezeigt. Aktivieren Sie das Kästchen, damit auf dem Computer alle Spalten gleich breit gezeichnet werden, unabhängig von den gewählten Breiten. Das ist praktisch bei fünf oder sieben Spalten, die sich mit Zwölfteln nicht gleichmäßig aufteilen lassen.
- **Vorschau** – ein farbiger Balken, der die resultierenden Spaltenbreiten zeigt.
- **Mobile Größen anzeigen** – öffnet die Tabelle **Mobiles Layout anpassen** mit einer **Mobilen Breite** für jede Spalte (standardmäßig **12 - ganze Breite**, sodass die Spalten auf Telefonen untereinander stehen). Die mobilen Breiten müssen nicht 12 ergeben; zwei Spalten mit je 6 stehen zum Beispiel auf einem Telefon nebeneinander.
- **Mobile Reihenfolge anzeigen** – öffnet die Tabelle **Mobile Reihenfolge anpassen**, in der Sie jeder Spalte eine **Mobile Reihenfolge**-Position geben. So erscheint etwa eine Fotospalte auf Telefonen oberhalb ihres Textes, obwohl sie am Computer rechts steht.

Wenn Sie die Anzahl der Spalten ändern, werden Spalten auf der Seite hinzugefügt oder entfernt; der Inhalt einer entfernten Spalte wird gelöscht.

### Box {#box}

Ein gestalteter Container, der andere Elemente gruppiert. Legen Sie Elemente in die Box.

- **Abgerundete Ecken** – rundet die Ecken der Box ab.
- **Durchscheinend** – macht den Hintergrund der Box teilweise transparent, sodass der Abschnitt dahinter durchscheint.
- In der Gruppe **Stil** hat eine Box dieselbe Auswahl **Aktuelle Farben** wie ein Abschnitt: einen Reiter **Vorgeschlagen** mit Farbpaaren aus der Palette und einen Reiter **Benutzerdefiniert** mit **Hintergrundtyp** (**Farbe**, **Bild** oder **Youtube-Video**), **Überschriftenfarbe**, **Textfarbe** und **Linkfarbe**. Bei einem Bildhintergrund können Sie außerdem auf das Bild klicken, um den **Fokuspunkt** festzulegen, sowie eine **Hintergrunddeckkraft** und eine **Überlagerungsfarbe** einstellen. Was jede dieser Optionen bewirkt, steht unter [Abschnittsstile](./page-editor.md#section-styles).

### Karussell {#carousel}

Wechselt durch eine Reihe von Folien in voller Breite. Jede Folie ist ein Container: Verwenden Sie die Punkte unter dem Karussell im Editor, um zu einer Folie zu wechseln, und legen Sie dann Elemente hinein.

- **Höhe (px)** – die Höhe des Karussells (Standard 250).
- **Folien** – wie viele Folien es geben soll. Eine höhere Zahl fügt leere Folien hinzu; eine niedrigere löscht die letzten Folien samt Inhalt.
- **Animation** – **Überblenden** oder **Schieben** zwischen den Folien.
- **Automatisch abspielen** – wechselt automatisch weiter. Ist sie aktiv, legen Sie das **Folienintervall (Sekunden)** fest (Standard 4).

### Leerraum {#white-space}

Ein leerer Abstandshalter.

- **Höhe (px)** – wie groß der Abstand ist (Standard 25).

## Gemeinsam: Inhaltselemente {#common-content-elements}

### Text {#text}

Ein Block mit formatiertem Text.

- **Textausrichtung** – **Links**, **Zentriert** oder **Rechts**.
- Der Rich-Text-Editor für den Inhalt selbst. Verwenden Sie hier die Überschriftenformate für Ihre Seitenüberschriften; die [Barrierefreiheitsprüfung](./accessibility-checker.md) prüft diese Überschriften bei der Kontrolle der Überschriftenreihenfolge.

### Text mit Foto {#text-with-photo}

Text neben (oder über bzw. unter) einem Bild.

- **Foto auswählen** – wählen Sie ein Bild aus Ihrer Galerie oder laden Sie eines hoch.
- **Fotobeschriftung** – der Alternativtext des Bildes, den Screenreader vorlesen und der angezeigt wird, falls das Bild nicht geladen werden kann. Die Barrierefreiheitsprüfung verlangt ihn, sobald ein Foto gesetzt ist.
- **Fotoposition** – **Links**, **Rechts**, **Oben** oder **Unten** vom Text.
- **Textausrichtung** – **Links**, **Zentriert** oder **Rechts**.
- Der Rich-Text-Editor für den Text.

### Karte {#card}

Eine betitelte Karte mit Bild, Text und optionalem Link.

- **Foto auswählen** und **Fotobeschriftung** – das Bild der Karte und sein Alternativtext.
- **Link-URL (optional)** – wohin Foto und Titel verlinken. Die Barrierefreiheitsprüfung warnt, wenn eine Karte einen Link, aber keinen Titel oder Text hat.
- **Titelausrichtung** – Ausrichtung des Titels (standardmäßig zentriert).
- **Titel** – die Überschrift der Karte.
- **Textausrichtung** und der Rich-Text-Editor für den Kartentext.

### Ausklappbar {#expandable}

Eine Frage, die sich öffnet und ihre Antwort zeigt, für Inhalte im Stil einer FAQ. Fügen Sie für jede Frage ein eigenes Ausklappbar hinzu.

- **Überschriftentyp** – **Überschrift** zeigt den Titel als kleine Überschrift mit einem Pfeil; **Link** zeigt ihn als zentrierten Link.
- **Titel** – die Frage oder Bezeichnung, die Besucher anklicken.
- Der Rich-Text-Editor für die Antwort.
- **Symbolfarbe** – die Farbe des Aufklapppfeils.

### Symbol-Merkmal {#icon-feature}

Ein Symbol mit einer kurzen Überschrift und Beschreibung, um Dienste oder Angebote hervorzuheben.

- **Symbol wählen** – öffnet die Symbolauswahl.
- **Titel** – die Überschrift.
- Der Rich-Text-Editor für die Beschreibung.
- **Symbolfarbe**.
- **Symbolgröße** – **Klein**, **Mittel** oder **Groß**.
- **Textausrichtung**.

### Erfahrungsbericht {#testimonial}

Ein oder mehrere Zitate mit Angabe der Person.

- **Anzeigemodus** – **Alle anzeigen** listet jedes Zitat auf; **Rotieren** zeigt jeweils eines und blendet alle paar Sekunden zum nächsten über (für Besucher, die in ihrem Gerät die Reduzierung von Bewegungen aktiviert haben, bleibt es stehen).
- **Zitate** – klicken Sie für jedes Zitat auf **Zitat hinzufügen** und füllen Sie **Foto auswählen** (optional), **Zitat**, **Autor** und **Rolle** aus (zum Beispiel „Mitglied seit 2015“). Mit dem Papierkorb-Symbol entfernen Sie ein Zitat.

### Social-Media-Symbole {#social-icons}

Verlinkte Symbole für die Social-Media-Profile Ihrer Gemeinde. Angezeigt werden nur die Netzwerke, die Sie ausgefüllt haben.

- **Facebook**, **Instagram**, **WhatsApp**, **YouTube**, **X**, **TikTok**, **Vimeo**, **Podcast** – jeweils ein Link. Verwenden Sie bei **WhatsApp** einen `https://wa.me/`-Link mit Ihrer Nummer oder einen Einladungslink zu einer Gruppe.
- **Symbolstil** – **Gefüllt** (farbiger Kreis mit weißem Symbol) oder **Umrandet** (Kreis mit Rahmen).
- **Größe** – **Klein**, **Mittel** oder **Groß**.
- **Ausrichtung** – **Links**, **Zentriert** oder **Rechts**.
- **Farbe** – die Farbe des Kreises (gefüllt) bzw. von Symbol und Rahmen (umrandet).

### Countdown {#countdown}

Ein Timer, der auf ein Datum oder bis zu Ihrem nächsten wöchentlichen Gottesdienst herunterzählt.

- **Modus** – **Wöchentlicher Gottesdienst** zählt bis zum nächsten Vorkommen eines **Wochentags** und einer **Uhrzeit** (Standard Sonntag 10:00) in der Ortszeit des Besuchers und beginnt etwa eine Stunde nach Beginn des Gottesdienstes für die folgende Woche von vorne. **Bestimmtes Datum** zählt bis zu einem **Zieldatum** und einer Uhrzeit.
- **Titel** – eine optionale Überschrift über dem Timer.
- **Text nach Ablauf** – wird angezeigt, wenn der Zeitpunkt erreicht ist (Standard „Beginnt jetzt!“).
- **Tage anzeigen** und **Stunden anzeigen** – abwählen, um diese Kacheln auszublenden und nur in den kleineren Einheiten zu zählen.

### Statistiken {#stats}

Eine Reihe großer Zahlen mit Beschriftungen.

- **Spalten** – 2, 3 oder 4 pro Zeile.
- **Statistiken** – klicken Sie für jede Zahl auf **Statistik hinzufügen** und füllen Sie **Präfix** (zum Beispiel `$`), **Wert**, **Suffix** (zum Beispiel `+` oder `%`) und **Beschriftung** (zum Beispiel „Mitglieder“) aus.

### Tabelle {#table}

Zeilen und Spalten mit einfachen Daten.

- **Zeilen** und **Spalten** – die Rastergröße. Geben Sie eine Zahl ein und drücken Sie Enter oder klicken Sie woanders, um die Größe zu ändern; neue Zellen beginnen leer, entfernte Zellen werden gelöscht.
- **Erste Zeile ist Kopfzeile** – **Ja** formatiert die erste Zeile als Spaltenüberschriften.
- **Textformatierung** – **Ja** erlaubt es, Zellen zu formatieren (fett, Links, Listen). Klicken Sie auf eine Zelle, um ihren Editor zu öffnen, und auf **Fertig**, um ihn zu schließen. **Nein** ergibt einfache Textfelder.
- **Größe** – **Mittel** oder **Klein** als Zeilenhöhe.
- Das Raster der Zellen unter den Einstellungen ist der Ort, an dem Sie den Inhalt eingeben.

### Schaltflächenlink {#button-link}

Eine Schaltfläche, die zu einer Handlung auffordert.

- **Text** – die Beschriftung der Schaltfläche. Die Barrierefreiheitsprüfung warnt, wenn die Schaltfläche eine URL, aber keinen Text hat.
- **URL** – wohin sie führt (ein Seitenpfad wie `/besuch` oder eine vollständige Adresse).
- **Variante** – **Gefüllt** (massiv), **Umrandet** oder **Nur Text** (ohne Hintergrund und Rahmen).
- **Farbe** – **Primär**, **Sekundär**, **Fehler**, **Warnung**, **Information** oder **Erfolg**, entnommen aus den semantischen Farben Ihrer [Palette](./appearance.md#color-palette).
- **Form** – **Designstandard**, **Eckig**, **Abgerundet** oder **Pille**.
- **Ausrichtung** – **Standard**, **Links**, **Mitte** oder **Rechts** innerhalb der Spalte.
- **Symbol wählen** – fügt neben der Beschriftung ein Symbol aus der Symbolauswahl hinzu; **Kein Symbol** entfernt es.
- **In neuem Tab öffnen**.
- **Volle Breite** – dehnt die Schaltfläche über ihre Spalte aus.
- **Zweite Schaltfläche (optional)** – ein **Text** und eine **URL** für eine zweite Schaltfläche, die neben der ersten angezeigt wird, mit derselben Farbe und Form. Sobald Sie eines der beiden Felder ausfüllen, können Sie außerdem deren eigene **Variante** (standardmäßig **Umrandet**), **Symbol wählen** und **In neuem Tab öffnen** festlegen. Lassen Sie beide Felder leer für eine einzelne Schaltfläche.

## Medien {#media}

### Bild {#image}

Ein einzelnes Bild, optional verlinkt.

- **Foto auswählen** – wählen Sie aus Ihrer Galerie oder laden Sie hoch.
- **Fotobeschriftung** – der Alternativtext. Von der Barrierefreiheitsprüfung verlangt.
- **Link-URL (optional)** – macht das Bild zu einem Link.
- **Link in neuem Tab öffnen**.
- **Bild nicht skalieren** – zeigt das Bild in seiner natürlichen Größe, statt es an die Spalte anzupassen.
- **Lightbox aktivieren** – ein Klick auf das Bild öffnet es im Vollbild. Dies wird automatisch ausgeschaltet, solange eine **Link-URL** gesetzt ist.
- **Bildausrichtung** – **Links**, **Zentriert** oder **Rechts**.

### Video {#video}

Ein eingebetteter Videoplayer.

- **Typ** – **YouTube** oder **Vimeo**.
- **ID** – nur die Video-ID, nicht die gesamte Adresse. Bei YouTube ist es der Teil nach `watch?v=` (zum Beispiel `dQw4w9WgXcQ`); bei Vimeo die Zahl nach `vimeo.com/`.

### Galerie {#gallery}

Ein Raster aus Fotos.

- **Layout** – **Raster** (Fotos behalten ihre Form), **Masonry** (ein versetztes Spaltenlayout), **Quadratisch** (jedes Foto quadratisch zugeschnitten) oder **Breit** (jedes Foto auf ein breites Rechteck zugeschnitten).
- **Spalten** – 2, 3 oder 4.
- **Abstand** – **Klein**, **Mittel** oder **Groß**.
- **Fotos** – klicken Sie auf **Foto hinzufügen**, dann auf **Bild auswählen** (oder fügen Sie eine **Bild-URL** ein), und füllen Sie **Alt-Text** sowie optional eine **Bildunterschrift** aus. Die Barrierefreiheitsprüfung markiert Galeriefotos ohne Alt-Text. Mit dem Papierkorb-Symbol entfernen Sie ein Foto.

### Standort {#location}

Eine Karte, die auf eine Adresse zentriert ist.

- **Adresse** – der Ort, der geocodiert und zentriert wird (zum Beispiel `Rathaus, New York, NY`).
- **Beschriftung** – eine Markierungsbeschriftung wie der Name Ihrer Gemeinde; die Markierung wird nur angezeigt, wenn dies gesetzt ist.
- **Zoomstufe** – ein Schieberegler von 8 (Stadt) bis 20 (Gebäude); der Schieberegler beginnt bei 15.

## Gemeinde {#church}

### Logo {#logo}

Das Logo Ihrer Gemeinde aus [Erscheinungsbild](./appearance.md#logo-and-branding). Hier gibt es nichts hochzuladen.

- **Link-URL (optional)** – wohin das Logo verlinkt, etwa `/`.

### Predigten {#sermons}

Ihre Predigtbibliothek.

- **Layout** – **Durchsuchen (Playlists)** ist der vollständige interaktive Browser (Playlist, dann Predigt, dann Video). **Raster** und **Liste** zeigen eine flache Auswahl an Predigten, und **Neueste hervorgehoben** zeigt eine große Karte für Ihre neueste Predigt.
- Für **Raster**, **Liste** und **Neueste hervorgehoben**: **Playlist** beschränkt die Predigten auf eine [Playlist](../sermons/playlists.md) (standardmäßig **Alle Playlists**); **Anzahl der Predigten** (nur Raster und Liste, Standard 6); **Titel anzeigen** und **Daten anzeigen**.

### Podcast {#podcast}

Folgen aus einem Podcast-Feed, jede mit einem Audioplayer, einem Link **Herunterladen** und einer Schaltfläche **Teilen**, die die Seite der Folge sendet (oder ihre Audiodatei, wenn der Feed keinen Seitenlink hat).

- **RSS-Feed-URL des Podcasts** – die Feed-Adresse aus Apple Podcasts, Spotify for Creators, Buzzsprout oder Ähnlichem. Nichts wird angezeigt, bis dies gesetzt ist.
- **Anzuzeigende Folgen** – Standard 10.
- **Daten anzeigen** und **Beschreibungen anzeigen**.

Dieses Element dient dazu, einen beliebigen Podcast auf Ihrer Website hervorzuheben. Um Ihre eigenen Predigten als Podcast zu veröffentlichen, siehe [Predigten verwalten](../sermons/managing-sermons.md#your-podcast-feed).

### Stream {#stream}

Der Player für Ihren [Livestream](../sermons/live-streaming.md).

- **Modus** – **Nur Video**, oder **Video und Interaktion**, um den Chat neben dem Video einzublenden.
- **Inhalt außerhalb der Liveübertragung** – was angezeigt wird, wenn Sie nicht live sind: **Zeit des nächsten Gottesdienstes** (ein Countdown bis zum nächsten Gottesdienst), **Ausblenden** (nichts) oder **Block** (ein [wiederverwendbarer Block](./blocks.md), den Sie aus der erscheinenden Liste **Block** auswählen).

### Spende {#donation}

Ein vollständiges Spendenformular auf der Seite. Setzt voraus, dass [Online-Giving](../donations/online-giving-setup.md) eingerichtet ist.

- **Gabenoptionen** – **Einmalige Gaben erlauben** und **Wiederkehrende Gaben erlauben**. Wählen Sie eine ab, um nur die andere anzubieten.
- **Fondsoptionen** – **Fondsauswahl für Spendende anzeigen**; **Auf bestimmte Fonds beschränken** (wählen Sie die [Fonds](../donations/funds.md) aus, aus denen Spendende wählen dürfen; leer lassen, um alle zu erlauben); **Standardfonds** (beim Laden der Seite vorausgewählt). Blenden Sie die Fondsauswahl aus und legen Sie einen Standardfonds fest, um jede Gabe von dieser Seite in einen einzigen Fonds zu leiten.

### Spendenlink {#donate-link}

Schaltflächen, die Ihre Giving-Seite mit einem bereits gewählten Betrag und Fonds öffnen.

- **URL** – die Seite, die Ihr Element **Spende** enthält, meist `/spenden`.
- **Text** – die Überschrift über den Schaltflächen (Standard „JETZT SPENDEN“).
- **Fonds** – der Fonds, an den jede Schaltfläche gibt.
- **Spendenbeträge** – geben Sie einen **Betrag** ein und klicken Sie für jeden vorgeschlagenen Betrag auf **Hinzufügen**, bis zu fünf. Klicken Sie auf das x an einem Chip, um ihn zu entfernen.

### Formular {#form}

Bettet eines Ihrer [Formulare](../forms/creating-forms.md) ein.

- **Auswählen** – das anzuzeigende Formular. Es erscheinen nur eigenständige Formulare (Formulare, die Personen oder Gruppen zugeordnet sind, werden ausgelassen). Haben Sie noch keine, verlinkt der Bereich auf **Neues Formular erstellen**. Hat das Formular ein [Kopffoto](../forms/creating-forms.md#adding-a-header-photo), wird es über den Fragen angezeigt.

### Kalender {#calendar}

Veranstaltungen aus einem Gruppenkalender oder einem kuratierten Kalender. Die vollständige Anleitung finden Sie unter [Das Kalenderelement verwenden](./page-editor.md#using-the-calendar-element).

- **Auswählen** – **Gruppenkalender** oder **Kuratierter Kalender**, dann **Kalender auswählen**.
- **Anzeige** – **Monatskalender** oder **Anstehende Veranstaltungen**.
- Für **Anstehende Veranstaltungen**: **Layout** (**Raster** oder **Scrollend (automatisch)**), **Anzahl der Veranstaltungen** (Standard 12) und bei einem kuratierten Kalender **Gruppen-Kennzeichen** (**Ausgeblendet** oder **Gruppe bei jeder Veranstaltung anzeigen**).
- **Nur Veranstaltungen mit diesem Schlagwort** – zeigt nur Veranstaltungen, die dieses Schlagwort tragen; leer lassen, um jede Veranstaltung anzuzeigen.

### Gruppenliste {#group-list}

Kacheln für Ihre öffentlichen Gruppen.

- **Kennzeichnung** – zeigt nur Gruppen mit dieser Kennzeichnung (zum Beispiel `Kleingruppen`); leer lassen für alle öffentlichen Gruppen.
- **Layout** – **Raster** oder **Scrollend (automatisch)** (siehe [Scrollende Layouts](./page-editor.md#scrolling-layouts)).

### Gruppenübersicht {#groups-browser}

Ein durchsuchbares, filterbares Verzeichnis Ihrer Gruppen.

- **Überschrift (optional)** – wird über der Filterzeile angezeigt, zum Beispiel „Eine Gruppe finden“.
- **Vorfilter Kategorie (optional)** – beschränkt das Verzeichnis auf eine Kategorie; dadurch wird auch das Kategorie-Auswahlfeld ausgeblendet.
- **Vorfilter Kennzeichnung (optional)** – beschränkt es auf Gruppen mit einer Kennzeichnung (standardmäßig **Beliebige Kennzeichnung**).
- **Suchfeld anzeigen** und **Kategorie-Auswahlfeld anzeigen** – **Ja** oder **Nein**.
- **Layout** – **Raster** oder **Scrollend (automatisch)**.

### Kampagnenfortschritt {#campaign-progress}

Ein Live-Fortschrittsbalken für ein Spendenziel.

- **Fonds** – der Fonds, dessen Gaben auf das Ziel angerechnet werden.
- **Zielbetrag** – das Ziel. Der Prozentsatz wird nur angezeigt, wenn ein Ziel gesetzt ist.
- **Titel** – optionale Überschrift.
- **Startdatum** und **Enddatum** – zählen nur Gaben innerhalb dieses Zeitraums; leer lassen, um alles zu zählen.
- **Beträge anzeigen** – abwählen, um nur den Prozentsatz zu zeigen, ohne die gesammelten und Zielbeträge.
- **Spenden-URL** – fügt unter dem Balken eine Schaltfläche **Geben** hinzu, die diese Adresse öffnet.

### Mitarbeitenden-Raster {#staff-grid}

Fotokarten für die Mitglieder einer Gruppe.

- **Gruppe** – die anzuzeigende Gruppe. Ihre Einstellung **Mitgliederliste auf der Website anzeigen** muss auf **Ja** stehen (siehe [Gruppeneinstellungen konfigurieren](../groups/creating-groups.md#configuring-group-settings)); andernfalls wird nichts angezeigt.
- **Spalten** – 2, 3 oder 4.
- **Rollen anzeigen** – zeigt bei jeder leitenden Person deren Rollen-Chip.

### Gottesdienstzeiten {#service-times}

Der Gottesdienstplan Ihrer Standorte, aus Ihrer Anwesenheitseinrichtung.

- **Titel** – die Überschrift (Standard „Gottesdienstzeiten“).
- **Standort anzeigen** – abwählen, um Standortnamen auszublenden, etwa bei einer Gemeinde mit nur einem Standort.

## Erweitert {#advanced}

### HTML {#html}

Ihr eigenes Markup für Widgets und Einbettungen von Drittanbietern.

- **HTML-Inhalt** – das darzustellende Markup. Alle `<script>`-Tags hier laufen auf der Live-Website.
- **JavaScript (ohne Script-Tag)** – Skriptcode, der beim Laden der Seite ausgeführt wird. Die Warnung, die erscheint, wenn Sie hier eine nackte Webadresse einfügen, finden Sie unter [Das HTML-Element verwenden](./page-editor.md#using-the-html-element).

### Eingebettete Seite {#embedded-page}

Eine andere Webseite, die in einem Rahmen angezeigt wird.

- **Quelle** – die vollständige Adresse der Seite.
- **Höhe (px)** – die Höhe des Rahmens (Standard 1000).

## Blöcke {#blocks}

Ein Element **Block** ist ein [wiederverwendbarer Block](./blocks.md), der auf einer Seite platziert wird. Seine einzige Einstellung ist **Block**, also der anzuzeigende Block. Bearbeiten Sie den Block selbst unter **Website > Blöcke**, um zu ändern, was überall dort erscheint, wo er verwendet wird.

## Gruppe Stil {#style-group}

Mit der Gruppe **Stil** können Sie das Aussehen eines einzelnen Elements überschreiben, ohne den Rest der Website anzufassen. Stile sind unter drei Plattformen aufgeführt – **Alle**, **Nur Computer** und **Nur Telefon** –, und Sie klicken unter der gewünschten Plattform auf **Stil hinzufügen**. Jeder Stil besteht aus einer **Eigenschaft** und einem Wert; klicken Sie auf einen vorhandenen Stil, um ihn zu ändern, und verwenden Sie im Stilformular **Löschen**, um ihn zu entfernen.

Welche Eigenschaften angeboten werden, hängt vom Element ab. Die vollständige Liste:

| Eigenschaft | Wert |
|---|---|
| **Rahmenfarbe**, **Hintergrundfarbe**, **Farbe** | eine Farbe aus der Auswahl |
| **Eckenradius**, **Rahmenbreite** | Pixel |
| **Rahmenstil** | keiner, durchgezogen, gepunktet, gestrichelt, doppelt, Rille, Kante, eingesenkt, erhaben |
| **Schriftart** | ein Schriftname, etwa `Roboto` |
| **Schriftgröße**, **Zeilenhöhe** | Pixel |
| **Schriftstil** | normal oder kursiv |
| **Höhe**, **Breite**, **Mindestbreite**, **Mindesthöhe**, **Maximalbreite**, **Maximalhöhe** | Pixel |
| **Außenabstand**, **Außenabstand oben**, **Außenabstand rechts**, **Außenabstand unten**, **Außenabstand links** | Pixel Abstand außerhalb des Elements |
| **Innenabstand**, **Innenabstand oben**, **Innenabstand rechts**, **Innenabstand unten**, **Innenabstand links** | Pixel Abstand innerhalb des Elements |
| **Textschatten** | **Versatz X - px**, **Versatz Y - px**, **Weichzeichnungsradius - px** und eine Farbe (setzen Sie die Weichzeichnung auf 0, um den Schatten zu entfernen) |

Textelemente (Text, Symbol-Merkmal, Social-Media-Symbole) bieten nur Schrift, Farbe, Abstand und Textschatten; Layout- und Medienelemente bieten zusätzlich Größen- und Rahmenoptionen. **Spendenlink** bietet nur Rahmenstile.

:::tip
Sie können Außen- und Innenabstände eines Elements auch direkt auf der Seite ziehen. Wählen Sie das Element aus und ziehen Sie die blauen (Außenabstand) oder orangefarbenen (Innenabstand) Griffe an seinen Kanten; der Wert rastet an den Abstandsstufen ein (xs, sm, md, lg, xl, xxl), und ein Hinweis zeigt die Stufe und ihre Pixel. Für websiteweite Änderungen verwenden Sie [Erscheinungsbild](./appearance.md) statt jedes Element einzeln zu gestalten.
:::

## Gruppe Animation {#animation-group}

- **Animation beim Erscheinen** – **Keine**, **Nach links gleiten**, **Nach rechts gleiten**, **Nach oben gleiten**, **Nach unten gleiten**, **Einblenden**, **Wachsen**, **Schrumpfen**, **Pulsieren**, **Farbe verstärken** oder **Fokus**. Der Effekt läuft ab, wenn das Element beim Scrollen ins Bild kommt.
- **Geschwindigkeit beim Erscheinen** – **Langsam**, **Normal** oder **Schnell**.

Klicken Sie im Animationsformular auf **Aktualisieren**, um sie anzuwenden, und dann auf **Speichern** für das Element.

## Gruppe Erweitert {#advanced-group}

Jedes Element hat eine Gruppe **Erweitert** mit einem Feld, **CSS-Klasse**: durch Leerzeichen getrennte Klassennamen, die dem Element auf Ihrer Website hinzugefügt werden. Schreiben Sie die passenden Regeln unter **Eigenes CSS** im Bereich [Erscheinungsbild](./appearance.md#custom-css-and-javascript), um dieses Element oder mehrere Elemente mit derselben Klasse so zu gestalten, wie es die Gruppe **Stil** nicht erlaubt. Abschnitte haben dasselbe Feld **CSS-Klasse** (siehe [Abschnittsstile](./page-editor.md#section-styles)).

## Verwandte Artikel {#related-articles}

- [Den Seiteneditor verwenden](./page-editor.md) – Abschnitte und Elemente hinzufügen, verschieben und gestalten
- [Wiederverwendbare Blöcke](./blocks.md) – Inhalte einmal erstellen und auf vielen Seiten platzieren
- [Barrierefreiheitsprüfung](./accessibility-checker.md) – was der Editor vor der Veröffentlichung prüft
- [Dateien](./files.md) – die Fotos und Dokumente hochladen, die Ihre Elemente verwenden

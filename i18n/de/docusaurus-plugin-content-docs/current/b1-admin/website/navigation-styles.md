---
title: "Navigationsstile"
description: "Passen Sie in B1 Admin die Farben der festen und transparenten Navigationsleisten Ihrer Website an, einschließlich der Zustände für Links, Hover und aktive Seite."
---

# Navigationsstile

<div class="article-intro">

Passen Sie die Farben der Navigationsleiste Ihrer Gemeindewebsite an Ihr Erscheinungsbild an. Sie können Farben sowohl für feste Hintergründe als auch für transparente Überlagerungen festlegen und so vollständig steuern, wie die Navigation auf verschiedenen Seiten aussieht.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung, Website-Inhalte zu bearbeiten. Details finden Sie unter [Rollen und Berechtigungen](../settings/roles-permissions.md).
- Halten Sie Ihre Markenfarben bereit, einschließlich der Hexadezimal-Farbcodes (z. B. #03A9F4).
- Verstehen Sie den Unterschied zwischen festem und transparentem Navigationsstil auf Ihrer Website.

</div>

## Die Navigationsmodi verstehen {#understanding-navigation-modes}

Die Navigation Ihrer Website kann je nach Seite in zwei verschiedenen Stilen erscheinen:

- **Feste Navigation** -- Navigationsleiste mit Hintergrundfarbe, typischerweise auf Inhaltsseiten verwendet
- **Transparente Navigation** -- Navigation, die über dem Seiteninhalt liegt, typischerweise auf Seiten mit Titelbildern oder Vollbild-Hintergründen verwendet

Sie können die Farben für beide Modi unabhängig voneinander anpassen.

## Auf die Navigationsstile zugreifen {#accessing-navigation-styles}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links) und klappen Sie **Website** auf
2. Klicken Sie auf **Erscheinungsbild**
3. Klicken Sie in der Liste **Stileinstellungen** auf **Navigation**

Der Editor **Navigationsgestaltung** hat zwei Karten: **Kopfzeile (fest)** und **Kopfzeile über dem Hauptbereich (transparent)**. Hat Ihre Gemeinde mehr als eine Website, gehören diese Farben zu der Website, die im Website-Umschalter oben auf der Seite Erscheinungsbild ausgewählt ist.

## Die feste Navigation konfigurieren {#configuring-solid-navigation}

Die feste Navigation erscheint mit einer Hintergrundfarbe hinter der Navigationsleiste. Diese Einstellungen befinden sich auf der Karte **Kopfzeile (fest)**. Jede Farbe ist optional: Solange ihr Schalter **Überschreiben** ausgeschaltet ist, behält die Navigation die normalen Farben Ihrer Website. Eine Farbe, die Sie hier einschalten, hat Vorrang vor dem Menü-Styling, das eine [Website-Sammlung](./site-templates.md#website-collections) in Ihr Custom CSS einfügt, einschließlich Menüsymbol, Logotext und Anmeldelink. Sie können Folgendes anpassen:

### Hintergrundfarbe {#background-color}

1. Schalten Sie den Schalter **Überschreiben** für **Hintergrundfarbe** ein
2. Klicken Sie auf den Farbwähler
3. Wählen Sie Ihre gewünschte Hintergrundfarbe (der Wähler startet bei Weiß, #FFFFFF)

### Linkfarbe {#link-color}

1. Schalten Sie den Schalter **Überschreiben** für **Linkfarbe** ein
2. Wählen Sie die Farbe für den Text der Navigationslinks
3. Dies betrifft Links im Normalzustand (der Wähler startet bei Dunkelgrau, #555555)

### Linkfarbe beim Darüberfahren {#link-hover-color}

1. Schalten Sie den Schalter **Überschreiben** für **Linkfarbe beim Darüberfahren** ein
2. Wählen Sie die Farbe, in die Links wechseln, wenn Nutzer mit der Maus darüberfahren
3. Dies gibt visuelles Feedback für anklickbare Links (der Wähler startet bei Hellblau, #03A9F4)

### Aktive Farbe {#active-color}

1. Schalten Sie den Schalter **Überschreiben** für **Farbe des aktiven Links** ein
2. Wählen Sie die Farbe für den Link der aktuell aufgerufenen Seite
3. So erkennen Nutzer, auf welcher Seite sie sich befinden (der Wähler startet bei Hellblau, #03A9F4)

## Die transparente Navigation konfigurieren {#configuring-transparent-navigation}

Die transparente Navigation liegt ohne Hintergrund über dem Seiteninhalt. Diese Einstellungen befinden sich auf der Karte **Kopfzeile über dem Hauptbereich (transparent)**. Solange ein Schalter **Überschreiben** ausgeschaltet ist, passt sich diese Farbe automatisch der Textfarbe des Hauptbereichs an. Sie können Folgendes anpassen:

### Linkfarbe {#link-color-1}

1. Schalten Sie den Schalter **Überschreiben** für **Linkfarbe** ein
2. Wählen Sie eine Farbe, die sich gut vom Hintergrund Ihrer Seite abhebt
3. Oft funktionieren Weiß oder helle Farben am besten über dunklen Hintergründen

### Linkfarbe beim Darüberfahren {#link-hover-color-1}

1. Schalten Sie den Schalter **Überschreiben** für **Linkfarbe beim Darüberfahren** ein
2. Wählen Sie die Farbe für den Zustand beim Darüberfahren
3. Achten Sie darauf, dass sie vor dem Hintergrund Ihrer Seite gut sichtbar ist

### Aktive Farbe {#active-color-1}

1. Schalten Sie den Schalter **Überschreiben** für **Farbe des aktiven Links** ein
2. Wählen Sie die Farbe der Anzeige für die aktive Seite
3. Sie sollte auffallen und trotzdem zu Ihrem Design passen

:::info
Die transparente Navigation hat keine Einstellung für eine Hintergrundfarbe, da sie direkt über dem Seiteninhalt liegt.
:::

## Ihre Änderungen speichern {#saving-your-changes}

1. Klicken Sie nach dem Festlegen Ihrer Farben auf **Navigation speichern**
2. Ihre Änderungen werden sofort auf Ihre Live-Website angewendet
3. Besuchen Sie Ihre Website, um die Navigation in beiden Modi zu sehen

## Auf die Standardwerte zurücksetzen {#resetting-to-defaults}

Wenn Sie zu den Standardfarben zurückkehren möchten:

1. Schalten Sie die Schalter **Überschreiben** für alle eigenen Farben aus
2. Klicken Sie auf **Navigation speichern**
3. Die Navigation kehrt zu den normalen Farben Ihrer Website zurück (und über einem Titelbild zur Textfarbe des Titelbilds)

Oder klicken Sie auf **Abbrechen**, um alle Änderungen zu verwerfen, ohne zu speichern.

## Bewährte Vorgehensweisen {#best-practices}

### Farbkontrast {#color-contrast}

- **Lesbarkeit** -- Achten Sie darauf, dass die Linkfarben genügend Kontrast zum Hintergrund haben
- **WCAG-Konformität** -- Streben Sie für Barrierefreiheit ein Kontrastverhältnis von mindestens 4,5:1 an
- **Beide Modi testen** -- Zeigen Sie Ihre Website mit fester und mit transparenter Navigation in der Vorschau an

### Markenkonsistenz {#brand-consistency}

- **Markenfarben verwenden** -- Passen Sie sie an Ihr Logo und das Design Ihrer Website an
- **Palette begrenzen** -- Bleiben Sie bei 2 bis 3 Farben für ein stimmiges Erscheinungsbild
- **Ihre Bilder berücksichtigen** -- Testen Sie bei transparenter Navigation, wie sie vor typischen Seitenhintergründen wirkt

### Zustände beim Darüberfahren und aktive Zustände {#hover-and-active-states}

- **Klares Feedback** -- Machen Sie Zustände beim Darüberfahren deutlich anders als normale Links
- **Aktive Seiten unterscheiden** -- Verwenden Sie eine eigene Farbe, damit Nutzer wissen, wo sie sind
- **Sanfte Übergänge** -- Das System animiert Farbwechsel automatisch

## Fehlerbehebung {#troubleshooting}

### Die Farben sehen nicht richtig aus {#colors-dont-look-right}

- **Cache leeren** -- Der Browser-Cache kann alte Farben anzeigen
- **Hex-Codes prüfen** -- Stellen Sie sicher, dass Sie gültige Hexadezimal-Farbcodes eingegeben haben
- **Auf verschiedenen Hintergründen testen** -- Farben können je nach Seite anders wirken

### Die Navigation ist nicht sichtbar {#navigation-not-visible}

- **Transparenter Modus** -- Verwenden Sie transparente Navigation über hellen Bildern, kann dunkler Text schlecht zu erkennen sein
- **Lösung** -- Passen Sie Ihre Linkfarben an oder verwenden Sie dunklere Seitenhintergründe
- **Alternative** -- Fügen Sie dem Navigationsbereich einen dezenten Schatten oder eine Hintergrundüberlagerung hinzu

## Technische Details {#technical-details}

Navigationsstile werden als JSON gespeichert und über CSS-Variablen angewendet:

- Änderungen wirken sofort, ohne dass die Website neu erstellt werden muss
- Farben wirken auf alle Navigationselemente
- Überschreibungen sind optional; nicht gesetzte Farben verwenden die Designvorgaben

## Verwandte Artikel {#related-articles}

- [Erscheinungsbild](./appearance.md) -- Das gesamte Aussehen und Design Ihrer Website anpassen
- [Seiten verwalten](./managing-pages.md) -- Die Seiten Ihrer Website erstellen und ordnen
- [Seiteneditor](./page-editor.md) -- Seitenlayouts und Inhalte gestalten

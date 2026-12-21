---
title: "Seiten verwalten"
description: "Erstellen, bearbeiten und ordnen Sie Seiten und Navigation in der Ansicht Website-Seiten von B1 Admin, einschließlich Seiteneinstellungen, Weiterleitungen und Site-Vorlagen."
---

# Seiten verwalten

<div class="article-intro">

Die Ansicht Website-Seiten ist Ihre zentrale Stelle, um alle Seiten Ihrer Gemeindewebsite zu erstellen, zu bearbeiten und zu ordnen. Sie verwalten Seiteninhalte und Navigation Ihrer Website von diesem einen Bildschirm aus.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Schließen Sie die [Ersteinrichtung](./initial-setup.md) ab, um Domain und grundlegende Website-Einstellungen zu konfigurieren
- Halten Sie Ihre Inhalte und Bilder bereit. Laden Sie Medien zuerst über den Dateiverwalter [Dateien](./files.md) hoch.
- Ein Computer oder Tablet ist am einfachsten, aber die Ansicht Website-Seiten und der [Seiteneditor](./page-editor.md) funktionieren auch auf einem Telefon. Auf einem schmalen Bildschirm stapelt die Seitenliste die Details jeder Seite und ihre Links **Edit Content** und **Page Settings** untereinander.

</div>

:::info
Hat Ihre Gemeinde mehr als eine Website (zum Beispiel eigene Websites pro Standort), wechseln Sie über den Website-Umschalter oben in der Ansicht Website-Seiten zwischen ihnen. Jede Website hat eigene Seiten, eigene Navigation und eigene [Erscheinungsbild](./appearance.md)-Einstellungen. Siehe unten [Mehrere Websites](#multiple-websites).
:::

## Seitentypen verstehen {#understanding-page-types}

Die Tabelle **Seiten** listet jede Seite Ihrer Website nach **Pfad** und **Titel** auf. Es gibt zwei Arten von Seiten:

- **Generiert** -- Seiten, die das System automatisch anhand der Daten Ihrer Gemeinde erstellt hat (zum Beispiel eine Seite Gruppen, eine Seite Predigten oder eine eigene Seite für jede Predigt in Ihrer Bibliothek). Diese Seiten tragen die Kennzeichnung **Generiert** und aktualisieren sich selbst, wenn sich Ihre Daten ändern.
- **Eigene** -- Seiten, die Sie selbst mit eigenen Inhalten und eigenem Layout erstellt haben.

Sie können jede automatisch erzeugte Seite in eine eigene Seite umwandeln, wenn Sie ihren Inhalt und ihr Design vollständig kontrollieren möchten. Klicken Sie neben der generierten Seite auf **Umwandeln** und dann auf **Bestätigen**. Das Dialogfeld **Neue Seite** öffnet sich; geben Sie der Seite einen Titel und klicken Sie auf **Speichern**. Ihre neue eigene Seite übernimmt den Pfad der generierten Seite, und Sie können sie anschließend im [Seiteneditor](./page-editor.md) gestalten.

## Seiten hinzufügen und bearbeiten {#adding-and-editing-pages}

1. Klicken Sie oben rechts in der Ansicht Website-Seiten auf die Schaltfläche **Seite hinzufügen**.
2. Wählen Sie einen **Seitentyp** und geben Sie einen **Seitentitel** ein, dann klicken Sie auf **Speichern**. **Leer** startet eine leere Seite; **Predigten**, **Über uns**, **Spenden** und **Standort** füllen einen passenden Vorschlagstitel für diesen Seitentyp ein (zum Beispiel „Über die Erste Kirche“), den Sie ändern können; **KI** erstellt einen ersten Entwurf der Seite aus einer kurzen Beschreibung, die Sie eingeben (siehe [Eine Seite mit KI erstellen](./site-templates.md#ai)). Der Pfad der Seite wird aus ihrem Titel gebildet (zum Beispiel wird „Unser Team“ zu `/our-team`), und Sie können ihn später unter **Seiteneinstellungen** ändern. Gibt es bereits eine Seite mit diesem Pfad, zeigt das Dialogfeld *Eine Seite mit dieser URL existiert bereits* – wählen Sie dann einen anderen Titel oder benennen Sie zuerst die andere Seite um.
3. Klicken Sie neben einer beliebigen Seite auf **Inhalt bearbeiten**, um den [Seiteneditor](./page-editor.md) zu öffnen, wo Sie Abschnitte, Texte, Bilder und andere Elemente hinzufügen können.
4. Klicken Sie neben einer Seite auf **Seiteneinstellungen**, um Seitentitel, URL-Pfad und weitere Metadaten zu ändern.
5. Klicken Sie in der Spalte **Pfad** auf den Pfad einer Seite, um die Live-Seite in einem neuen Tab zu öffnen und genau zu sehen, wie sie für Besucher aussieht.

Die Seitenzahl über der Tabelle (zum Beispiel *12 Seiten*) zählt die Zeilen, die Sie sehen; eingeklappte generierte Seiten (etwa die einzelnen Predigtseiten unter **Predigten**) werden erst gezählt, wenn Sie sie mit dem Pfeil neben ihrer übergeordneten Seite aufklappen.

:::tip
Setzen Sie für Ihre Startseite den URL-Pfad auf nur `/`. Verwenden Sie für alle anderen Seiten einen aussagekräftigen Pfad wie `/about` oder `/contact`.
:::

### Seiteneinstellungen {#page-settings}

Öffnen Sie **Seiteneinstellungen** bei einer beliebigen Seite, um Folgendes festzulegen:

- **Seitentitel** -- Der Name der Seite.
- **Layout** -- **Kopfzeile und Fußzeile** (die Navigationsleiste und die Fußzeile Ihrer Website um die Seite herum, der Standard) oder **Schlichter zentrierter Inhalt** (nur der Seiteninhalt, in einer zentrierten Karte auf hellgrauem Hintergrund, ohne Navigationsleiste oder Fußzeile – praktisch für eine einfache Anmeldeseite oder Landingpage).
- **URL-Pfad** -- Die Adresse der Seite auf Ihrer Website. Klicken Sie auf den Stift, um sie zu ändern, und dann auf **Prüfen**, um sicherzustellen, dass der Pfad gültig ist und noch nicht verwendet wird.
- **Sichtbarkeit** -- Legen Sie fest, wer die Seite sehen kann: **Alle**, **Angemeldete Benutzer**, **Mitglieder und Mitarbeitende**, **Nur Mitarbeitende**, **Teammitglieder** oder **Bestimmte Gruppen** (dann die Gruppen anhaken). So schützen Sie eine nicht öffentliche Seite (etwa eine Arbeitshilfe für Mitarbeitende) ohne separates Passwort. Nicht angemeldete Besucher sehen „Diese Seite ist für Gemeindemitglieder“ mit einer Schaltfläche **Anmelden**; angemeldete Personen, mit denen die Seite nicht geteilt wird, sehen „Sie haben keinen Zugriff auf diese Seite.“ Geschützte Seiten werden aus Ihrer Sitemap ausgelassen.
- **Meta-Beschreibung** -- Eine kurze Zusammenfassung, die in Suchmaschinenergebnissen und in Linkvorschauen in sozialen Medien erscheint. Zielen Sie auf etwa 155 Zeichen, oder klicken Sie auf **Mit KI erstellen**, um eine aus dem Inhalt der Seite entwerfen zu lassen.

Das Dialogfeld hat außerdem einen Link **Duplizieren** in seiner Kopfzeile, der eine Kopie der Seite samt ihrem gesamten Inhalt erstellt (Sie werden um Bestätigung gebeten), und eine Schaltfläche **Löschen**, die die Seite und ihren Navigationslink dauerhaft entfernt.

### Die Vorschau der Seite {#the-page-preview-screen}

Wenn Sie im Seiteneditor auf **Beenden** klicken oder direkt nachdem eine Seite aus einer [Site-Vorlage oder mit KI](./site-templates.md) erstellt wurde, landen Sie auf der Vorschauseite der Seite unter **/site/pages/preview/...**. Sie zeigt den Seitentitel und den Pfad, ein Statusabzeichen (**Veröffentlicht**, wenn die Seite den Veröffentlichungsablauf nutzt, andernfalls **Beim Speichern live**) und einen Rahmen mit der Live-Seite, so wie Besucher sie gerade sehen. Ist die Seite veröffentlicht, erinnert der Hinweis *Dies ist die veröffentlichte Version der Seite. Nicht veröffentlichte Änderungen im Editor werden nicht angezeigt.* daran, dass Entwurfsänderungen nicht im Rahmen zu sehen sind. Von hier aus klicken Sie auf **Inhalt bearbeiten**, um zurück in den Editor zu gelangen, auf **Seiteneinstellungen**, um das Einstellungsdialogfeld zu öffnen, oder auf **Seiten**, um zur Liste zurückzukehren. Eine Seite auf einer zusätzlichen Website wird auf der eigenen Subdomain dieser Website angezeigt.

:::tip
Um eine alte Adresse auf eine Seite umzuleiten (zum Beispiel nachdem Sie `/about-us` in `/about` umbenannt haben), fügen Sie unter **Weiterleitungen und Analyse** im Bereich [Erscheinungsbild](./appearance.md#redirects--analytics) eine Weiterleitung hinzu.
:::

## Navigation verwalten {#managing-navigation}

Der Bereich **Hauptnavigation** auf der rechten Seite der Ansicht Website-Seiten zeigt Ihre Navigationslinks. Diese Links bestimmen das Menü, das Besucher auf Ihrer Website sehen.

1. Klicken Sie auf **Hinzufügen**, um das Dialogfeld **Link hinzufügen** zu öffnen. Geben Sie die **URL** ein – wählen Sie einen Ihrer Seitenpfade aus der Liste oder geben Sie einen beliebigen Pfad oder eine vollständige Webadresse ein – sowie den **Linktext**, den Besucher sehen. Wählen Sie eine **Übergeordnete Seite**, um den Link in das Dropdown-Menü eines anderen Links einzuordnen, oder belassen Sie **(keine)** für einen Link auf oberster Ebene. Klicken Sie auf **Speichern**.
2. Um Links neu anzuordnen, ziehen Sie sie per Drag-and-Drop in die gewünschte Reihenfolge. Sie können Links auch unter einem übergeordneten Eintrag verschachteln, um Dropdown-Menüs zu erstellen. Ziehen Sie einen Link aus der Liste heraus, wird er aus der Navigation entfernt.
3. Klicken Sie auf einen Link, um dessen **Linkeinstellungen** zu öffnen, wo Sie **URL**, **Linktext** oder **Übergeordnete Seite** ändern können. Ein Link kann nicht zum Kind seiner selbst oder eines seiner eigenen Kinder gemacht werden; diese erscheinen daher nicht in der Liste **Übergeordnete Seite**.
4. Um einen Link aus der Navigation zu entfernen, öffnen Sie seine **Linkeinstellungen** und klicken Sie auf **Löschen**.

:::info
Das Entfernen eines Navigationslinks löscht die Seite selbst nicht. Die Seite existiert weiterhin und ist direkt über ihre URL erreichbar – sie wird lediglich nicht mehr im Menü angezeigt.
:::

## Websiteweite Schalter {#site-wide-switches}

Unterhalb der Links im Bereich **Hauptnavigation** befinden sich zwei Schalter, die für Ihre gesamte Gemeindewebsite gelten:

- **Anmeldung anzeigen** -- Zeigt eine Schaltfläche **Anmelden** in der Navigationsleiste Ihrer Website an.
- **Öffentliche Website deaktivieren** -- Schaltet Ihre öffentliche Website ab. Nutzen Sie dies, wenn Ihre Gemeinde B1 nur für das Mitgliederportal, Spenden und Anmeldungen verwendet und ihre Hauptwebsite anderswo betreibt.

Unterhalb der Schalter können Sie unter **Auf Ihrer Website einbetten** ermöglichen, dass eine Website, die Sie anderswo betreiben, Ihr Gabenformular, Formulare und Kalender anzeigt (siehe [Ihre eigene Website mit B1 einbetten](./embedding.md)).

### Was das Deaktivieren der öffentlichen Website bewirkt {#what-disabling-the-public-website-does}

Ist **Öffentliche Website deaktivieren** aktiviert:

- Jede öffentliche Seite, auch die Startseite und Ihre eigenen Seiten, leitet nicht angemeldete Besucher zur Anmeldeseite weiter. Nach der Anmeldung kehren sie zu der Seite zurück, die sie aufrufen wollten.
- Angemeldete Mitglieder sehen die vollständige Website wie gewohnt, einschließlich Ihrer Navigation und der eingebauten **generierten** Seiten (etwa Gruppen und Predigten). Generierte Seiten erscheinen nicht mehr in der Tabelle Seiten.
- Suchmaschinen werden angewiesen, die Website nicht zu indexieren. Die Sitemap ist leer, und die `robots.txt` blockiert jedes Crawling.

Diese Links funktionieren weiterhin, sodass Mitglieder und Gäste sie erreichen können:

- Anmeldung und Abmeldung
- Das Mitgliederportal (alles unter `/mobile`)
- Links zur [Veranstaltungsanmeldung](../guides/event-registration.md) und zur Gästeanmeldung
- Die Einbettungen für Gabenformular, Formular und Kalender auf Ihrer eigenen Website, sobald Sie diese Website eingetragen haben (siehe [Ihre eigene Website mit B1 einbetten](./embedding.md#if-your-public-website-is-disabled))

Solange die öffentliche Website deaktiviert ist, erscheint unter dem Schalter eine Warnung. Schalten Sie den Schalter wieder aus, um Ihre Seiten zurückzubringen. Während die Website deaktiviert ist, wird nichts gelöscht.

:::info
Diese Einstellung gilt für Ihre gesamte Gemeinde. Haben Sie mehr als eine Website, schaltet sie alle ab – nicht nur die, die im Website-Umschalter ausgewählt ist.
:::

## Tipps zur Organisation Ihrer Website {#tips-for-organizing-your-site}

- Halten Sie Ihre oberste Navigationsebene bei fünf oder sechs Einträgen, damit Besucher schnell finden, was sie suchen.
- Verwenden Sie verschachtelte Links für zusammengehörige Unterseiten (etwa ein Dropdown „Über uns“ mit „Unser Team“, „Glaubensgrundsätze“ und „Geschichte“).
- Prüfen Sie Ihre Navigation auf einem Telefon, damit sie auf kleineren Bildschirmen gut funktioniert.
- Geben Sie Seiten klare, aussagekräftige Namen, die Besuchern verdeutlichen, was sie dort finden.

:::tip
Sie können Ihren Seiten [Formulare](../forms/creating-forms.md) hinzufügen, um Anmeldungen, Gebetsanliegen oder andere Informationen von Besuchern zu sammeln.
:::

## Mit einer Site-Vorlage beginnen {#starting-from-a-site-template}

Wenn Sie Ihre Website von Grund auf aufbauen, können Sie sie mit einer **Site-Vorlage** starten, statt Seiten einzeln anzulegen. Eine Site-Vorlage erstellt eine Reihe vorgefertigter Seiten – Startseite, Über uns, Besuch, Kontakt – mit Platzhalterinhalt und bereits verknüpften Navigationslinks.

1. Klicken Sie auf der Seite Seiten auf die Schaltfläche **Mit einer Vorlage starten** (neben der Schaltfläche **Seite hinzufügen**).
2. Klicken Sie auf eine Vorlage (eine der sechs Website-Sammlungen – **Harbor**, **Hearth**, **Grove**, **Signal**, **Commons** oder **Chapel** – oder **Klassisch**, **Schlicht**, **Modern**, **Besucherorientiert**, **Gemeinschaft**, **Medien zuerst** oder **Erbe**), um ihre Seiten auf dem Computer oder Telefon in der Vorschau zu sehen und die Navigationslinks, die sie hinzufügt, zu sehen.
3. Klicken Sie auf **Website erstellen**. Seiten, die noch nicht existieren, werden angelegt und Ihrer Navigation hinzugefügt; Seiten, die Sie bereits haben, werden mit **Existiert bereits** markiert und unverändert gelassen. Die erste neue Seite öffnet sich danach, damit Sie sie durchsehen können.

Welche Inhalte jede Vorlage erstellt und wie Vorlagen Ihre Farben und Schriften behandeln, steht unter [Site-Vorlagen und KI-Seiten](./site-templates.md).

Öffnen Sie nach dem Anwenden einer Vorlage jede Seite im [Seiteneditor](./page-editor.md), um den Platzhaltertext und die Bilder durch die echten Inhalte Ihrer Gemeinde zu ersetzen.

## Mehrere Websites {#multiple-websites}

Eine Gemeinde kann über dasselbe Konto mehr als eine Website betreiben – zum Beispiel eine pro Standort oder eine eigene Website für eine Schule.

1. Öffnen Sie in der Ansicht Seiten den Website-Umschalter (zunächst steht dort **Hauptwebsite**) und wählen Sie **Websites verwalten…**. Diese Option erscheint nur für Personen mit der Berechtigung **Gemeindeeinstellungen bearbeiten**; alle mit Zugriff auf Inhalte können weiterhin zwischen bestehenden Websites wechseln.
2. Geben Sie im Dialogfeld **Websites** einen **Namen** und eine **Subdomain** ein (nur Kleinbuchstaben und Ziffern – sie wird zu `{subdomain}.b1.church`) und klicken Sie auf **Website hinzufügen**.
3. Wählen Sie die neue Website im Website-Umschalter aus, um ihre Seiten, Navigation, Blöcke und ihr Erscheinungsbild zu gestalten. Derselbe Umschalter erscheint auf den Bildschirmen **Blöcke** und **Erscheinungsbild**, und der Editor merkt sich, welche Website Sie gewählt haben.

Um eine Website zu entfernen, öffnen Sie **Websites verwalten…** und klicken Sie neben ihr auf das Papierkorb-Symbol und bestätigen Sie. Ihre Seiten, Navigation und ihr Erscheinungsbild werden dauerhaft gelöscht, und eigene Domains, die sie hatte, wandern auf die Hauptwebsite.

Jede Website hat eigene Seiten, Navigationslinks, Blöcke, eine Fußzeile und [Erscheinungsbild](./appearance.md)-Stile. Diese gelten für alle Ihre Websites gemeinsam: der [Blog](./blog.md), hochgeladene [Dateien](./files.md), Logos, die Schalter **Anmeldung anzeigen** und **Öffentliche Website deaktivieren**, Website-Widgets, Weiterleitungen und Analysen. Um eine eigene Domain auf eine zusätzliche Website zu richten, siehe [Eigene Domain](../settings/custom-domain.md).

## Bildvergrößerung {#image-lightbox}

Klickt ein Besucher auf Ihrer Website auf ein Bild, öffnet es sich in einer Vollbild-Überlagerung. So können sich Besucher Fotos in größerer Darstellung ansehen, ohne die Seite zu verlassen. Es ist keine Konfiguration nötig – die Vergrößerung ist für Bilder in Ihrem Seiteninhalt automatisch aktiviert.

## Nächste Schritte {#next-steps}

- [Ersteinrichtung](./initial-setup.md) -- Anleitung für die Ersteinrichtung
- [Site-Vorlagen und KI-Seiten](./site-templates.md) -- Eine Starter-Website erstellen oder mit KI eine Seite entwerfen lassen
- [Den Seiteneditor verwenden](./page-editor.md) -- Erfahren Sie, wie Sie Seiteninhalte gestalten
- [Erscheinungsbild](./appearance.md) -- Das visuelle Design Ihrer Website anpassen
- [Dateien](./files.md) -- Medien für Ihre Seiten hochladen und verwalten

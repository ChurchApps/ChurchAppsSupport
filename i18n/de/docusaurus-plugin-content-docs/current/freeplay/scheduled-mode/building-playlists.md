---
title: "Anbieter verbinden und Playlists erstellen"
description: "Richten Sie verbundene Inhaltsanbieter im FreePlay-Admin ein und erstellen, ordnen und testen Sie dann Playlists für zeitgesteuerte Fernsehbildschirme."
---

# Anbieter verbinden und Playlists erstellen

<div class="article-intro">

Eine Playlist ist eine Schleife aus Bildern und Videos, die Sie in den Kalender legen. Im FreePlay-Admin verbinden Sie Ihre Inhaltsanbieter einmal für die ganze Gemeinde. Dann erstellen Sie Playlists, indem Sie Dateien von diesen Anbietern auswählen.

</div>

## Schulungsvideo

<YouTube id="YPWR51ZOubc" title="Connecting Providers and Building Playlists in FreePlay" next="Pairing and Managing Screens in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/pairing-a-screen" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Melden Sie sich im FreePlay-Admin unter [admin.freeplay.church](https://admin.freeplay.church) an
- Halten Sie die Anmeldedaten für alle Anbieterkonten bereit, die Sie verknüpfen möchten, etwa Dropbox oder OneDrive

</div>

## Anbieter verbinden {#connecting-providers}

Die Seite **Anbieter** listet Ihre Inhaltsquellen in Abschnitten auf:

- **Verbunden** - Anbieter, die Sie jetzt nutzen können. Öffentliche Anbieter, die keine Anmeldung benötigen, etwa Lessons.church und Bible Project, werden hier immer als **Öffentlich · keine Anmeldung nötig** aufgeführt. Verknüpfte Konten zeigen **Konto verknüpft** und, wann die Verknüpfung abläuft.
- **Verfügbar** - Cloud-Anbieter, die eine Anmeldung erfordern, bevor Sie sie nutzen können.
- **Lokales Netzwerk** - Anbieter, die nur im LAN funktionieren, etwa **FreeShow** (**Im Netzwerk Ihrer Gemeinde · jeder Fernseher findet ihn selbst**). Diese erfordern keine Anmeldung über das FreePlay-Admin.
- **Benutzerdefiniert** - Die eigenen benutzerdefinierten Anbieter-Dateien (`.json`) Ihrer Gemeinde.

So verbinden Sie einen Anbieter:

1. Gehen Sie zu **Anbieter**.
2. Suchen Sie den Anbieter unter **Verfügbar** und klicken Sie auf **Verbinden**.
3. Melden Sie sich bei Ihrem Konto dieses Anbieters an:
   - **Dropbox**, **Google Drive**, **OneDrive** und **GO! Curriculum** öffnen ein Anmeldefenster (Popup). Die Zeile weist darauf hin, zum Beispiel **Mit Google anmelden · öffnet ein Popup**. Wenn nichts erscheint, erlauben Sie Popups für admin.freeplay.church. Wenn Sie das Popup schließen, wird die Anmeldung abgebrochen.
   - **SignPresenter** und **B1.Church** zeigen einen Link und einen Code. Besuchen Sie den Link, geben Sie den Code ein (daneben gibt es eine Kopierschaltfläche) und bestätigen Sie den Zugriff. Der Dialog zeigt **Warten auf Ihre Autorisierung...** und aktualisiert sich selbst, wenn Sie fertig sind.
4. Wenn Sie **Konto erfolgreich verknüpft!** sehen, wechselt der Anbieter zu **Verbunden**.

Verbundene Anbieter haben bis zu drei Aktionen:

- **Durchsuchen** - Die Ordner des Anbieters in einem Dialog durchsehen, dieselbe Ansicht, die Sie beim Hinzufügen von Playlist-Elementen sehen
- **Aktualisieren** - Die Anmeldung beim Anbieter erneuern und mit einer Statusmeldung bestätigen. Nur bei verknüpften Konten angezeigt
- **Verknüpfung aufheben** - Trennt das Konto nach Bestätigung. Playlists, die seine Dateien verwenden, bleiben unverändert, aber Bildschirme können diese Dateien nicht mehr abrufen, bis Sie das Konto erneut verbinden

Wenn ein Anbieter **Sign-in expired · reconnect so screens can keep updating** anzeigt, klicken Sie auf **Reconnect** und melden Sie sich erneut an. Bildschirme spielen in der Zwischenzeit weiter ab, was sie bereits heruntergeladen haben.

Öffentliche Anbieter haben nur **Durchsuchen**, da es nichts gibt, womit man sich anmelden müsste.

:::info
Anbieterverbindungen im FreePlay-Admin gehören zur ganzen Gemeinde, nicht zu einer einzelnen Person oder einem einzelnen Fernseher. Geplante Bildschirme erhalten ihre Dateien über diese Verbindungen, daher müssen Sie sich nicht an jedem Fernseher bei jedem Anbieter anmelden.
:::

### Benutzerdefinierte Anbieter {#custom-providers}

Wenn Ihre Gemeinde eine eigene Medienbibliothek als Anbieter-Datei veröffentlicht (eine `.json`-Datei unter einer `https://`-Adresse), fügen Sie sie im Abschnitt **Benutzerdefiniert** am unteren Ende der Seite **Anbieter** hinzu. Sie benötigen die Berechtigung **Gemeindeeinstellungen bearbeiten**, um einen hinzuzufügen, zu aktualisieren oder zu entfernen.

1. Klicken Sie auf **Benutzerdefinierten Anbieter hinzufügen**.
2. Fügen Sie die Adresse der Datei in **Anbieter-JSON-URL** ein und klicken Sie auf **Anbieter hinzufügen**. Das FreePlay-Admin lädt und prüft die Datei zuerst und sagt Ihnen, wenn das nicht geht. Der Link **Anleitung zur Erstellung** öffnet den [Leitfaden für benutzerdefinierte Anbieter](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Der Anbieter erscheint in den Anbieterlisten mit einer Markierung **Benutzerdefiniert**. Verbinden Sie ihn wie jeden anderen Anbieter. Einer ohne Anmeldung ist sofort zum Durchsuchen bereit.

Jeder benutzerdefinierte Anbieter im Abschnitt **Benutzerdefiniert** zeigt seinen Namen und seine Adresse. **Aktualisieren** übernimmt Änderungen, nachdem Sie die Datei bearbeitet haben, und **Entfernen** nimmt ihn nach Bestätigung heraus. Bildschirme, die für einen seiner Ordner geplant sind, laden diese nicht mehr. **Diese URL ist nicht erreichbar · die zuletzt gespeicherte Kopie wird verwendet** bedeutet, dass die Datei beim letzten Versuch des FreePlay-Admins nicht geladen werden konnte.

Die Liste wird mit B1 Admin geteilt: Ein hier hinzugefügter benutzerdefinierter Anbieter erscheint auch in den Einstellungen der Inhaltsanbieter in B1 Admin, und einer, der dort hinzugefügt wurde, erscheint hier. Siehe [Einen benutzerdefinierten Anbieter hinzufügen](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Die Seite Playlists

Die Seite **Playlists** listet jede Playlist in einer Tabelle mit ihrem **Namen**, der Anzahl der **Elemente**, der gesamten **Dauer**, **Verwendet von** (**Standardschleife · Lobby** für einen Kalender, **2 Kalenderereignisse** oder **Nicht im Kalender**) und dem Zeitpunkt der letzten **Aktualisierung**. Verwenden Sie **Playlists durchsuchen**, um die Liste zu filtern. Jede Zeile hat diese Aktionen:

- **Präsentieren** - Die Playlist im Vollbild in Ihrem Browser abspielen. Nur angezeigt, wenn die Playlist Elemente hat
- **Bearbeiten** - Den Playlist-Editor öffnen. Ein Klick auf den Namen hat dieselbe Wirkung
- **Duplizieren** - Eine Kopie mit dem Namen „(Kopie)“ erstellen und öffnen

## Eine Playlist erstellen

1. Gehen Sie zu **Playlists** und klicken Sie auf **Playlist hinzufügen**.
2. Geben Sie einen **Namen** ein, zum Beispiel „Willkommensschleife“.
3. Klicken Sie auf **Playlist hinzufügen**. Der Playlist-Editor öffnet sich.

## Elemente hinzufügen

Der Playlist-Editor zeigt die **Elemente** Ihrer Playlist links und **Vom Anbieter hinzufügen** rechts.

1. Wählen Sie rechts einen Anbieter-Reiter. Nur verbundene Anbieter werden aufgeführt. Um eine weitere Quelle hinzuzufügen, klicken Sie auf **Weiteren verbinden**, was die Seite **Anbieter** öffnet.
2. Klicken Sie auf Ordner, um hineinzugehen. Verwenden Sie den Pfad oben, um wieder nach oben zu gelangen. Ein leerer Ordner zeigt **Nichts in diesem Ordner.**
3. Klicken Sie auf eine Datei, um sie am Ende der Playlist hinzuzufügen. Jede Dateikarte zeigt **Bild**, **Video** oder **Audio**, mit der Länge, wenn der Anbieter sie angibt. Dateien, die bereits in der Playlist sind, sind mit einem Häkchen markiert.
4. Um alles im aktuellen Ordner auf einmal hinzuzufügen, klicken Sie auf **Alle hinzufügen**. Die Schaltfläche zeigt, wie viele Dateien noch nicht in der Playlist sind, zum Beispiel **Alle hinzufügen (6)**.
5. Klicken Sie oben im Editor auf **Speichern**. Die Zusammenfassung dort lautet **Elemente · 8 · 2:30**.

:::warning
Änderungen werden erst gespeichert, wenn Sie auf **Speichern** klicken. Solange Sie ungespeicherte Änderungen haben, lautet die Zusammenfassung **Ungespeicherte Änderungen**. Klicken Sie auf **Änderungen verwerfen**, um die Playlist in den zuletzt gespeicherten Zustand zurückzusetzen.
:::

## Elemente anordnen

In der Liste **Elemente** links:

- **Neu anordnen** - Ziehen Sie ein Element an seinem Griff links
- **Bildzeit** - Bilder werden standardmäßig 10 Sekunden angezeigt. Ändern Sie die Anzahl der Sekunden neben einem Bild (1 Sekunde ist das Minimum)
- **Videos** - Videos zeigen **Bis zum Ende abspielen** (oder **Schleife** bei sich wiederholenden Hintergrundvideos) mit der Länge danach, wenn der Anbieter sie angibt
- **Entfernen** - Nimmt ein Element aus der Playlist

Jedes Element zeigt seine Miniaturansicht, seinen Titel und seine Herkunft, zum Beispiel **Dropbox · Lobby / welcome.jpg**. Die Zusammenfassung oben zeigt die Anzahl der Elemente und die Gesamtlänge der Playlist; dabei wird die gemeldete Länge jedes Videos berücksichtigt, wo eine angegeben ist.

## Umbenennen, Duplizieren und Löschen

Das Feld links im Editor zeigt einen Stapel der ersten drei Miniaturansichten, die Anzahl der Elemente und die Gesamtlänge sowie, wo die Playlist verwendet wird: eine Markierung **Standardschleife · Lobby** für jeden Kalender, der sie wiederholt, und **Verwendet von 2 Kalenderereignissen** oder **Noch nicht im Kalender**, außerdem wann sie zuletzt gespeichert wurde. Es enthält außerdem diese Aktionen:

- **Präsentieren** - Die Playlist in Ihrem Browser abspielen. Ausgeschaltet, solange die Playlist leer ist
- **Umbenennen** - Den Namen der Playlist ändern. Der neue Name wird sofort gespeichert
- **Duplizieren** - Eine Kopie erstellen, um sie separat zu bearbeiten
- **Löschen** - Die Playlist nach Bestätigung entfernen. Ist sie die Standardschleife eines Kalenders, warnt der Bestätigungsdialog, dass diese Bildschirme zwischen den Ereignissen dunkel bleiben; Kalenderereignisse, die sie abspielen, zeigen stattdessen die Standardschleife

## Eine Playlist im Browser präsentieren

Klicken Sie auf **Präsentieren**, um die Playlist im Vollbild in Ihrem Browser abzuspielen. Das ist praktisch, um eine Playlist vorab anzusehen, oder um sie von einem Laptop aus abzuspielen, der mit einem Projektor verbunden ist. Die Playlist wird wiederholt. Bewegen Sie die Maus, um die Steuerleiste einzublenden. Dort steht zum Beispiel **Willkommensschleife · 2 von 8 — Welcome.jpg** mit **Weiter:**, einem Fortschrittsbalken und klickbaren Schaltflächen für Zurück, Abspielen/Pause, Weiter, Vollbild und Beenden. Sie blendet sich nach einigen Sekunden wieder aus. Sie können außerdem diese Tasten verwenden:

| Taste | Aktion |
|---|---|
| **Leertaste** | Pausieren oder fortsetzen |
| **←** / **→** | Vorheriges oder nächstes Element |
| **F** | Vollbild ein- oder ausschalten |
| **Esc** | Beenden |

## Verwandte Artikel

- **[Kalender planen](./scheduling-the-calendar.md)** - Setzen Sie Ihre Playlist in einen Kalender
- **[Bildschirme verwalten](./managing-screens.md)** - Prüfen Sie, ob Ihre Bildschirme Ihre Playlists heruntergeladen haben
- **[Inhaltsanbieter](../content-providers/index.md)** - Anbieter, die Sie direkt auf dem Fernseher verbinden können

---
title: "Anbieter verbinden und Playlists erstellen"
description: "Verbundene Inhaltsanbieter in FreePlay Admin einrichten, dann Playlists für geplante TV-Bildschirme erstellen, anordnen und in der Vorschau prüfen."
---

# Anbieter verbinden und Playlists erstellen

<div class="article-intro">

Eine Playlist ist eine Schleife aus Bildern und Videos, die Sie im Kalender einplanen. In FreePlay Admin verbinden Sie Ihre Inhaltsanbieter einmalig für die gesamte Kirche. Danach erstellen Sie Playlists, indem Sie Dateien aus diesen Anbietern auswählen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Melden Sie sich bei FreePlay Admin unter [admin.freeplay.church](https://admin.freeplay.church) an
- Halten Sie die Zugangsdaten für jedes Anbieterkonto bereit, das Sie verknüpfen möchten, etwa Dropbox oder OneDrive

</div>

## Anbieter verbinden {#connecting-providers}

Die Seite **Anbieter** listet Ihre Inhaltsquellen in zwei Abschnitten auf:

- **Verbunden** – Anbieter, die Sie sofort nutzen können. Öffentliche Anbieter, die keine Anmeldung benötigen, etwa Lessons.church und Bible Project, werden hier immer als **Öffentlich · keine Anmeldung nötig** angezeigt. Verknüpfte Konten zeigen **Konto verknüpft** und an, wann die Verknüpfung abläuft.
- **Verfügbar** – Anbieter, bei denen Sie sich erst anmelden müssen, bevor Sie sie nutzen können.

So verbinden Sie einen Anbieter:

1. Gehen Sie zu **Anbieter**.
2. Suchen Sie den Anbieter unter **Verfügbar** und klicken Sie auf **Verbinden**.
3. Melden Sie sich mit Ihrem Konto bei diesem Anbieter an:
   - **Dropbox**, **Google Drive**, **OneDrive** und **GO! Curriculum** öffnen ein Anmeldefenster. Die Zeile sagt das, zum Beispiel **Mit Google anmelden · öffnet ein Pop-up**. Erscheint nichts, erlauben Sie Pop-ups für admin.freeplay.church. Wenn Sie das Pop-up schließen, wird die Anmeldung abgebrochen.
   - **SignPresenter** und **B1.Church** zeigen einen Link und einen Code. Rufen Sie den Link auf, geben Sie den Code ein (daneben gibt es eine Kopierschaltfläche) und bestätigen Sie den Zugriff. Der Dialog zeigt **Warten auf Ihre Autorisierung ...** und aktualisiert sich danach automatisch.
4. Sobald Sie **Konto erfolgreich verknüpft!** sehen, wechselt der Anbieter nach **Verbunden**.

Verbundene Anbieter bieten bis zu drei Aktionen:

- **Durchsuchen** – Die Ordner des Anbieters in einem Dialog durchsehen, dieselbe Ansicht, die Sie beim Hinzufügen von Playlist-Elementen erhalten
- **Aktualisieren** – Die Anmeldung beim Anbieter erneuern. Nur bei verknüpften Konten sichtbar
- **Trennen** – Das Konto sofort trennen, ohne Bestätigung. Playlists, die seine Dateien verwenden, bleiben unverändert, aber Bildschirme können diese Dateien erst wieder abrufen, wenn Sie das Konto erneut verbinden

Öffentliche Anbieter haben nur **Durchsuchen**, da es nichts gibt, bei dem man sich anmelden müsste.

:::info
Anbieterverbindungen in FreePlay Admin gehören zur gesamten Kirche, nicht zu einer einzelnen Person oder einem einzelnen Fernseher. Die geplanten Bildschirme beziehen ihre Dateien über diese Verbindungen, sodass Sie sich nicht an jedem Fernseher einzeln bei jedem Anbieter anmelden müssen.
:::

**FreeShow** wird als **Im Netzwerk der Kirche · jeder Fernseher findet es selbst** angezeigt. In FreePlay Admin gibt es dafür nichts zu verbinden.

### Eigene Anbieter {#custom-providers}

Wenn Ihre Kirche ihre eigene Medienbibliothek als Anbieterdatei veröffentlicht (eine `.json`-Datei unter einer `https://`-Adresse), fügen Sie sie im Bereich **Eigene** ganz unten auf der Seite **Anbieter** hinzu. Zum Hinzufügen, Neuladen oder Entfernen eines eigenen Anbieters benötigen Sie die Berechtigung **Kircheneinstellungen bearbeiten**.

1. Klicken Sie auf **Eigenen Anbieter hinzufügen**.
2. Fügen Sie die Adresse der Datei in **JSON-URL des Anbieters** ein und klicken Sie auf **Anbieter hinzufügen**. FreePlay Admin lädt und prüft die Datei zuerst und teilt Ihnen mit, wenn sie nicht geladen werden kann. Der Link **Anleitung zum Erstellen** öffnet den [Leitfaden für eigene Anbieter](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md).
3. Der Anbieter erscheint in den Anbieterlisten mit der Kennzeichnung **Eigener**. Verbinden Sie ihn wie jeden anderen Anbieter. Einer, der keine Anmeldung braucht, ist sofort zum Durchsuchen bereit.

Jeder eigene Anbieter im Bereich **Eigene** zeigt seinen Namen und seine Adresse. **Neu laden** übernimmt Änderungen, nachdem Sie die Datei bearbeitet haben, und **Entfernen** nimmt den Anbieter nach Bestätigung heraus. Bildschirme, die einem seiner Ordner zugeordnet sind, laden dessen Dateien danach nicht mehr. **Die URL ist nicht erreichbar · die zuletzt gespeicherte Kopie wird verwendet** bedeutet, dass die Datei beim letzten Versuch von FreePlay Admin nicht geladen werden konnte.

Die Liste wird mit B1 Admin geteilt: Ein hier hinzugefügter eigener Anbieter erscheint auch in den Einstellungen für Inhaltsanbieter von B1 Admin, und einer, der dort hinzugefügt wurde, erscheint hier. Siehe [Eigenen Anbieter hinzufügen](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).

## Die Seite „Playlists“

Die Seite **Playlists** listet jede Playlist in einer Tabelle mit ihrem **Namen**, der Anzahl der **Elemente**, der Gesamt**dauer**, **Verwendet von** (**Standardschleife · Lobby** für eine Gruppe, **2 Zeitpläne** oder **Nicht eingeplant**) und dem Zeitpunkt der letzten **Aktualisierung** auf. Mit **Playlists durchsuchen** filtern Sie die Liste. Jede Zeile enthält diese Aktionen:

- **Präsentieren** – Die Playlist im Browser im Vollbild abspielen. Nur sichtbar, wenn die Playlist Elemente hat
- **Bearbeiten** – Den Playlist-Editor öffnen. Ein Klick auf den Namen hat dieselbe Wirkung
- **Duplizieren** – Eine Kopie mit dem Namen „(Kopie)“ erstellen und öffnen

## Eine Playlist erstellen

1. Gehen Sie zu **Playlists** und klicken Sie auf **Playlist hinzufügen**.
2. Geben Sie einen **Namen** ein, zum Beispiel „Willkommensschleife“.
3. Klicken Sie auf **Playlist hinzufügen**. Der Playlist-Editor öffnet sich.

## Elemente hinzufügen

Der Playlist-Editor zeigt die **Elemente** Ihrer Playlist links und **Vom Anbieter hinzufügen** rechts.

1. Wählen Sie rechts einen Anbieter-Reiter. Es werden nur verbundene Anbieter aufgeführt. Um eine weitere Quelle hinzuzufügen, klicken Sie auf **Weiteren verbinden**, wodurch die Seite **Anbieter** geöffnet wird.
2. Klicken Sie auf Ordner, um sie zu öffnen. Mit dem Pfad oben (Brotkrümelnavigation) gelangen Sie wieder nach oben. Ein Ordner ohne Inhalt zeigt **Nichts in diesem Ordner.**
3. Klicken Sie auf eine Datei, um sie am Ende der Playlist anzuhängen. Jede Dateikarte zeigt **Bild**, **Video** oder **Audio**, mit der Länge, sofern der Anbieter sie angibt. Dateien, die bereits in der Playlist sind, sind mit einem Häkchen markiert.
4. Um alles im aktuellen Ordner auf einmal hinzuzufügen, klicken Sie auf **Alle hinzufügen**. Die Schaltfläche zeigt an, wie viele Dateien noch nicht in der Playlist sind, zum Beispiel **Alle hinzufügen (6)**.
5. Klicken Sie oben im Editor auf **Speichern**. Die Zusammenfassung dort lautet **Elemente · 8 · 2:30**.

:::warning
Änderungen werden erst gespeichert, wenn Sie auf **Speichern** klicken. Klicken Sie auf **Abbrechen**, um ohne Speichern zu verlassen.
:::

## Elemente anordnen

In der Liste **Elemente** auf der linken Seite:

- **Neu anordnen** – Ziehen Sie ein Element am Griff auf der linken Seite
- **Bilddauer** – Bilder werden standardmäßig 10 Sekunden angezeigt. Ändern Sie die Anzahl der Sekunden neben einem Bild (1 Sekunde ist das Minimum)
- **Videos** – Videos zeigen **Bis zum Ende abspielen** und laufen in voller Länge, mit der Länge danach, sofern der Anbieter sie angibt
- **Entfernen** – Ein Element aus der Playlist nehmen

Jedes Element zeigt sein Vorschaubild, seinen Titel und seine Herkunft, zum Beispiel **Dropbox · Lobby / welcome.jpg**. Die Zusammenfassung oben zeigt die Anzahl der Elemente und die Gesamtlänge der Playlist, wobei die angegebene Länge jedes Videos mitgezählt wird, sofern vorhanden.

## Umbenennen, Duplizieren und Löschen

Der Bereich auf der linken Seite des Editors zeigt einen Stapel der ersten drei Vorschaubilder, die Anzahl der Elemente und die Gesamtlänge sowie, wo die Playlist verwendet wird: eine Markierung **Standardschleife · Lobby** für jede Gruppe, die sie wiederholt, und **Verwendet von 2 Zeitplänen** oder **Noch nicht eingeplant**, außerdem wann sie zuletzt gespeichert wurde. Dort stehen außerdem diese Aktionen zur Verfügung:

- **Präsentieren** – Die Playlist im Browser abspielen. Ausgeschaltet, solange die Playlist leer ist
- **Umbenennen** – Den Namen der Playlist ändern. Der neue Name wird sofort gespeichert
- **Duplizieren** – Eine Kopie erstellen, die separat bearbeitet werden kann
- **Löschen** – Die Playlist nach Bestätigung entfernen. Zeitpläne, die sie abspielen, greifen dann auf die Standardschleife der Gruppe zurück

## Eine Playlist im Browser präsentieren

Klicken Sie auf **Präsentieren**, um die Playlist im Browser im Vollbild abzuspielen. Das ist praktisch, um eine Playlist zu prüfen oder sie von einem Laptop aus abzuspielen, der mit einem Projektor verbunden ist. Die Playlist wird wiederholt. Bewegen Sie die Maus, um die Steuerleiste einzublenden, die zum Beispiel **Welcome-Schleife · 2 von 8 — Welcome.jpg** mit **Weiter:** und einem Fortschrittsbalken anzeigt; sie blendet sich nach einigen Sekunden wieder aus. Verwenden Sie diese Tasten:

| Taste | Aktion |
|---|---|
| **Leertaste** | Pausieren oder fortsetzen |
| **←** / **→** | Vorheriges oder nächstes Element |
| **F** | Vollbild ein- oder ausschalten |
| **Esc** | Beenden |

## Verwandte Artikel

- **[Den Kalender planen](./scheduling-the-calendar.md)** – Ihre Playlist im Kalender einer Bildschirmgruppe einplanen
- **[Bildschirme und Gruppen verwalten](./managing-screens.md)** – Eine Playlist als Standardschleife einer Gruppe festlegen
- **[Inhaltsanbieter](../content-providers/index.md)** – Anbieter, die Sie direkt am Fernseher verbinden können

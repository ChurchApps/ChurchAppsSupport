---
title: "Werkzeuge für das Open Lesson Format"
description: "Verwenden Sie die OLF- und OLL-Editoren von Lessons.church, um Venue-Feeds im Open Lesson Format und Katalogen der Open Lesson List zu schreiben, hochzuladen, vorzuschauen, zu drucken und herunterzuladen."
---

# Werkzeuge für das Open Lesson Format

<div class="article-intro">

Lessons.church enthält zwei Werkzeuge für den Browser, mit denen Sie mit dem Open Lesson Format arbeiten können, ohne JSON von Hand zu schreiben. Der **Editor für das Open Lesson Format** bearbeitet einen einzelnen Venue-Feed (die Abschnitte und Aktionen einer Lektion), und der **Editor für die Open Lesson List** bearbeitet einen Katalog eines Anbieters mit Programmen, Studien, Lektionen und Venue-Verknüpfungen. Gemeinden gelangen außerdem zum OLF-Editor, wenn sie bei einem Zeitplan auf **Vorschau / Drucken** oder bei einer Lektion auf **Nach OLF exportieren** klicken.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Lesen Sie die Spezifikation des [Open Lesson Format](./open-lesson-format.md), damit Ihnen die Feldnamen vertraut sind
- Melden Sie sich bei Lessons.church an; die Werkzeuge befinden sich unter `lessons.church/tools/olf` und `lessons.church/tools/oll`

</div>

## Editor für das Open Lesson Format {#open-lesson-format-builder}

Öffnen Sie `https://lessons.church/tools/olf`. Die Seite hat drei Felder.

### Venue-Details {#venue-details}

Geben Sie die Kopfzeilenfelder des Feeds ein: **Programmname**, **Studienname**, **Lektionsname**, **Lektionsbild** (eine URL), **Lektionsbeschreibung** (Markdown) und **Venue-Name**.

### Abschnitte {#sections}

1. Klicken Sie auf **+ Abschnitt**, geben Sie einen **Namen** ein und klicken Sie auf **Speichern**.
2. Klicken Sie in der Zeile des Abschnitts auf **+ Aktion**. Im Formular der Aktion:
   - Wählen Sie den **Aktionstyp**: **Sagen**, **Tun**, **Abspielen** oder **Notiz**.
   - Optional können Sie eine **Rolle (optional)** eingeben, etwa „Leitung“. Der Feed vermerkt die Rolle bei der ersten Aktion, bei der sie sich ändert.
   - Bei Sagen, Tun und Notiz schreiben Sie den Inhalt im Markdown-Editor. Bei Abspielen geben Sie einen **Anzeigenamen** ein und fügen Dateien hinzu.
   - Bei Abspielen-Aktionen klicken Sie auf **Datei hinzufügen** und füllen **Name**, **URL** (der direkte Dateilink) sowie unter **Videodetails** die optionalen Felder **Vorschaubild**, **Stream-URL** (ein Vimeo- oder YouTube-Link zum Abspielen im Browser), **Video in Schleife** und **Sekunden** (die Dauer, ausgeblendet bei Schleife) aus. Speichern Sie die Datei und wiederholen Sie den Vorgang für eine Diashow.
3. Klicken Sie bei der Aktion auf **Speichern**. Sie erscheint unter dem Abschnitt mit Typ, Vorschau des Inhalts und Anzahl der Dateien.
4. Verwenden Sie die Pfeile nach oben und unten, um Abschnitte und Aktionen neu anzuordnen. Klicken Sie auf den Namen eines Abschnitts oder einer Aktion, um ihn zu bearbeiten oder zu löschen.

### OLF-Datei {#olf-file}

- **Hochladen** -- Laden Sie einen vorhandenen `.json`-Feed von Ihrem Computer in den Editor.
- **Herunterladen** -- Speichern Sie den aktuellen Feed als `olf.json`.
- **Druckvorschau** -- Öffnen Sie denselben Druckdialog, den Gemeinden verwenden, mit den Formaten **Lessons.church**, **Farbcodiert** und **Skript**.
- **Medien abspielen** -- Führen Sie die Dateien aller Abspielen-Aktionen im Presenter-Modus aus, um zu prüfen, ob die URLs funktionieren.

Das JSON des aktuellen Feeds wird unter den Schaltflächen angezeigt und aktualisiert sich, während Sie bearbeiten.

### Einen Feed über eine URL laden {#loading-a-feed-by-url}

Hängen Sie `?feedUrl=` gefolgt von einer kodierten Feed-URL an, um einen gehosteten Feed direkt zu öffnen, zum Beispiel `https://lessons.church/tools/olf?feedUrl=https%3A%2F%2Fapi.lessons.church%2Fvenues%2Fpublic%2Ffeed%2FVENUE_ID`. Das ist es, was der Eintrag **Nach OLF exportieren** im Menü **Teilen** einer Lektion und die Schaltfläche **Vorschau / Drucken** bei einem Zeitplan bewirken. Das Bearbeiten des geladenen Feeds ändert die Quelle nicht; laden Sie ihn herunter, um Ihre Änderungen zu behalten.

## Editor für die Open Lesson List {#open-lesson-list-builder}

Öffnen Sie `https://lessons.church/tools/oll`, um den Katalog zu erstellen, den ein externer Anbieter unter seiner API-URL veröffentlicht.

1. Klicken Sie auf **+ Programm** und geben Sie **ID**, **Name**, **Bild** und **Beschreibung** (Markdown) ein. IDs müssen innerhalb Ihres Katalogs eindeutig und dauerhaft gleich bleiben, da die Zeitpläne der Gemeinden sie speichern.
2. Klicken Sie in der Zeile des Programms auf **+ Studie** und füllen Sie dieselben vier Felder aus.
3. Klicken Sie in der Zeile der Studie auf **+ Lektion**. Neben **ID**, **Name**, **Bild** und **Beschreibung** hat eine Lektion die Felder **Take-Home für Eltern**: **Kernaussage**, **Vers**, **Frage** und **Optionale Notiz** (Markdown). Lassen Sie sie leer, wenn Sie nichts für Eltern haben.
4. Klicken Sie in der Zeile der Lektion auf **+ Venue** und geben Sie die **ID**, den **Namen** und die **API-URL** des Venues ein, also die Adresse, die den OLF-Feed dieses Venues liefert.
5. Ordnen Sie jede Ebene mit den Pfeilen neu an; klicken Sie auf einen Namen, um ihn zu bearbeiten oder zu löschen.
6. Klicken Sie unter **OLL-Datei** auf **Herunterladen**, um `lessons.json` zu speichern, oder auf **Hochladen**, um einen gespeicherten Katalog weiter zu bearbeiten. `?feedUrl=` funktioniert hier ebenfalls.

Stellen Sie die heruntergeladene Datei unter einer öffentlichen URL bereit und geben Sie diese URL den Gemeinden als **API-URL** des Anbieters weiter (siehe [Drittanbieter](./third-party-providers.md)).

:::warning
Beide Werkzeuge arbeiten vollständig in Ihrem Browser. Nichts wird bei Lessons.church gespeichert; beim Neuladen der Seite gehen nicht gespeicherte Änderungen verloren, laden Sie daher häufig herunter.
:::

## Verwandte Artikel {#related-articles}

- [Open Lesson Format](./open-lesson-format.md) -- Spezifikation Feld für Feld
- [Drittanbieter](./third-party-providers.md) -- wie eine Gemeinde Ihren Katalog hinzufügt
- [Leitfäden für Freiwillige](../presenting/volunteer-guides.md) -- die Druckformate in der Druckvorschau

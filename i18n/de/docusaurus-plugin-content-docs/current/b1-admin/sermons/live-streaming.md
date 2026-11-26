---
title: "Livestream-Zeiten und Einrichtung in B1 Admin"
sidebar_label: "Livestreaming"
description: "Planen Sie wöchentliche oder einmalige Livestream-Gottesdienste, legen Sie Chat- und Video-Startzeiten fest, wählen Sie, was abgespielt wird, verbinden Sie einen YouTube-Kanal und beheben Sie Probleme mit Einbettungen in B1 Admin."
---

# Livestreaming

<div class="article-intro">

Auf der Seite Livestream-Zeiten konfigurieren Sie den Streaming-Zeitplan Ihrer Gemeinde und das Erlebnis der Zuschauer rund um jeden Gottesdienst. Richten Sie wiederkehrende wöchentliche Gottesdienste oder einmalige Veranstaltungen ein, legen Sie fest, wann der Chat öffnet und schließt, starten Sie das Video früh für einen Countdown und wählen Sie, welche Predigt oder Live-URL abgespielt wird. Die Reiter neben dem Stream werden auf der separaten Seite [Stream-Einstellungen](./stream-settings.md) festgelegt.

</div>

## Schulungsvideo {#training-video}

<YouTube id="tpEY-sEYW6A" title="Einrichten von Livestreaming in B1" next="Anpassen der Mitglieder-App in B1" nextUrl="/docs/b1-admin/settings/mobile-app" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Abschnitt **Inhalt** Ihrer Rolle. Falls Sie keinen Zugriff haben, lesen Sie [Rollen und Berechtigungen](../settings/roles-permissions.md).
- Halten Sie Ihre YouTube-Kanal-ID bereit, wenn Sie automatisches Livestreaming nutzen möchten
- Fügen Sie mindestens eine [Predigt](./managing-sermons.md) oder eine dauerhafte Live-URL hinzu, die als Streamquelle dient

</div>

Das Livestreaming wird über zwei Seiten im Bereich **Predigten** des Sprungmenüs verwaltet: **Livestream-Zeiten** (**/sermons/times**) für Ihren Zeitplan und **Einstellungen** (**/sermons/settings**) für die Reiter auf Ihrer Streaming-Seite.

## Gottesdienste verwalten {#managing-services}

### Gottesdienste ansehen {#viewing-your-services}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Predigten** auf und klicken Sie auf **Livestream-Zeiten**.
2. Ihre Gottesdienste stehen in einer Tabelle mit den Spalten **Gottesdienst** (der Name, mit dem Abzeichen **Wöchentlich** bei wiederkehrenden Gottesdiensten), **Zeit**, **Anbieter** und **Dauer**. Die Spalten Anbieter und Dauer dienen nur zur Information: Jeder Gottesdienst zeigt **YouTube Live** und **60 Min.**, und keines von beiden lässt sich im Formular ändern. Was tatsächlich abgespielt wird, legt das Auswahlfeld **Predigt** fest, das unten beschrieben ist.
3. Fahren Sie mit der Maus über eine Zeile und klicken Sie auf das Bearbeiten-Symbol, um einen Gottesdienst zu ändern. Haben Sie noch keinen, zeigt die Seite: „Noch keine Gottesdienste. Fügen Sie einen hinzu, um Ihren Livestream zu planen.“

### Einen Gottesdienst hinzufügen {#adding-a-service}

1. Klicken Sie oben auf der Seite auf die Schaltfläche **Gottesdienst hinzufügen**. Das Formular **Neuen Gottesdienst hinzufügen** ersetzt die Tabelle.
2. Geben Sie unter **Grundinformationen** einen **Gottesdienstnamen** ein (zum Beispiel „Sonntagmorgen“). Neue Gottesdienste heißen zunächst „Sonntagmorgen“. Der Name ist erforderlich.
3. Legen Sie die **Gottesdienstzeit** fest – wählen Sie Datum und Uhrzeit, zu denen Ihr Gottesdienst beginnt. Neue Gottesdienste beginnen standardmäßig um 9:00 Uhr am kommenden Sonntag, in der Zeitzone Ihres Computers. Die Zeit ist erforderlich.
4. Stellen Sie **Wiederholt sich wöchentlich** auf **Ja** (**Wöchentlich**) für regelmäßige wöchentliche Gottesdienste oder auf **Nein** (**Einmalig**) für eine einmalige Veranstaltung.

### Chat- und Videoeinstellungen konfigurieren {#configuring-chat-and-video-settings}

5. Stellen Sie unter **Chat-Einstellungen** **Chat aktivieren – Minuten vorher** und **Chat aktivieren – Minuten nachher** ein – wie viele Minuten vor und nach dem Gottesdienst der Chat aktiviert sein soll (bei einem neuen Gottesdienst jeweils 10). So können Besucher schon vor Beginn des Gottesdienstes chatten und danach weitermachen. Die Zeit neben jedem Feld zeigt, wann der Chat öffnet und schließt.
6. Stellen Sie unter **Videoeinstellungen** **Video früher starten** („Optional: Für Countdown-Videos oder Inhalte vor dem Gottesdienst“) ein – wie viele Minuten früher der Videostream beginnt (bei einem neuen Gottesdienst 10). Die Zeit daneben zeigt, wann das Video startet. Der Chat öffnet diese Minuten *vor* dem frühen Videostart, daher zählt die Zeit neben der Chat-Einstellung „Minuten vorher“ beide Werte. Bei einem Gottesdienst um 10:00 Uhr mit 15 Minuten Chat vorher und 5 Minuten frühem Start öffnet der Chat zum Beispiel um 9:40 Uhr.
7. Wählen Sie im Auswahlfeld **Predigt** aus, was abgespielt werden soll:
   - **Neueste Predigt** (**Automatisch**) -- Spielt automatisch die Predigt in Ihrer Bibliothek mit dem neuesten **Veröffentlichungsdatum** ab, sodass ein wöchentlicher Gottesdienst immer die neueste Botschaft zeigt, ohne dass Sie den Gottesdienst bearbeiten müssen.
   - Ihre [dauerhaften Live-URLs](#setting-up-your-youtube-live-stream), die als Nächstes aufgelistet werden -- jede spielt den aktuellen Livestream Ihres Kanals von YouTube anhand Ihrer Kanal-ID ab. Eine neue heißt **Aktueller Live-Gottesdienst**, sofern Sie sie nicht umbenennen.
   - Darunter, durch eine Trennlinie getrennt, alle bestimmten Predigten, die Sie bereits gespeichert haben.
8. Klicken Sie auf **Speichern**, um Ihren Gottesdienst zu planen, oder auf **Abbrechen**, um das Formular zu schließen. Fehlt der Name oder die Zeit, listet ein Kasten „Bitte korrigieren Sie die folgenden Fehler:“ auf, was zu korrigieren ist.

Um einen Gottesdienst zu entfernen, bearbeiten Sie ihn, klicken Sie auf **Löschen** und bestätigen Sie „Sind Sie sicher, dass Sie diesen Gottesdienst löschen möchten?“.

:::info
Ein wiederkehrender Gottesdienst rückt nach jedem vergangenen Gottesdienst um eine Woche vor und bleibt zur gleichen Ortszeit, wenn die Sommerzeit beginnt oder endet. Ein einmaliger Gottesdienst wird etwa sechs Stunden nach seinem Beginn automatisch aus der Liste entfernt, sodass Sie nach einer Sonderveranstaltung nichts aufräumen müssen. Sie können so viele Gottesdienste hinzufügen, wie Sie benötigen; Besucher sehen beim Aufrufen Ihrer Streaming-Seite die nächste geplante Gottesdienstzeit.
:::

:::tip
Wird die bestimmte Predigt, auf die ein Gottesdienst verweist, später gelöscht, spielt der Gottesdienst stattdessen die neueste Predigt ab, statt nichts zu zeigen.
:::

## Einstellungen der Streaming-Seite {#streaming-page-settings}

Die Reiter neben Ihrem Livestream – die integrierten Reiter **Chat** und **Gebet** sowie Ihre eigenen Links mit **Externer URL** – werden auf der Seite **Einstellungen** unter **Predigten** verwaltet. Siehe [Stream-Einstellungen](./stream-settings.md) zum Hinzufügen, Neuordnen und Löschen von Reitern.

### Vorschau Ihres Streams {#previewing-your-stream}

Klicken Sie auf der Seite **Livestream-Zeiten** oben auf **Ihren Stream ansehen**, um Ihre öffentliche Streaming-Seite (`https://yourchurch.b1.church/stream`) in einem neuen Browser-Tab zu öffnen und genau zu sehen, wie sie für Besucher aussieht – einschließlich Logo, Gottesdienstzeiten und konfigurierter Reiter. Die Sicht der Zuschauer beschreibt [Livestreaming (Mitglieder)](../../b1-church/content/live-streaming.md).

## Ihren YouTube-Livestream einrichten {#setting-up-your-youtube-live-stream}

Um Ihren YouTube-Kanal für automatisches Livestreaming zu verbinden:

1. Gehen Sie zu **Predigten** und klicken Sie auf **Predigt hinzufügen**, dann wählen Sie **Dauerhafte Live-URL hinzufügen**. Das Formular **Dauerhafte Live-URL bearbeiten** öffnet sich.
2. Der **Videoanbieter** ist standardmäßig auf **Aktueller YouTube-Livestream** eingestellt. Geben Sie Ihre **YouTube-Kanal-ID** ein (nicht die URL Ihres Kanals; für Hilfe klicken Sie auf **Kanal-ID abrufen**).
3. Der Titel lautet zunächst **Aktueller Live-Gottesdienst**. Ändern Sie ihn bei Bedarf, fügen Sie eine Beschreibung hinzu und klicken Sie dann auf **Speichern**. Dauerhafte Live-URLs haben keine Wiedergabeliste und kein Veröffentlichungsdatum und fehlen daher in Ihrem Podcast-Feed, da sie auf einen Live-Player statt auf eine Mediendatei verweisen.
4. Erstellen Sie unter **Livestream-Zeiten** einen Gottesdienst und wählen Sie im Auswahlfeld **Predigt** Ihre dauerhafte Live-URL aus.

:::tip
Um Ihre YouTube-Kanal-ID zu finden, gehen Sie zu YouTube Studio, öffnen Sie **Einstellungen > Kanal > Erweiterte Einstellungen** und kopieren Sie den Wert **Kanal-ID** (er beginnt mit `UC`).
:::

## Farben und Logo anpassen {#customizing-colors-and-logo}

Ihre Livestream-Seite verwendet die Einstellungen [Erscheinungsbild](../website/appearance.md) Ihrer Website:

- Die **helle Akzentfarbe** mit dunklem Text wird für die Kopfzeile verwendet.
- Die **dunkle Akzentfarbe** mit hellem Text wird für die Seitenleiste verwendet.
- Ihr **Logo für helle Hintergründe** erscheint auf der Streaming-Seite. Verwenden Sie ein Bild mit transparentem Hintergrund und einem Seitenverhältnis von 4:1.

Um dies zu ändern, gehen Sie zu **Website** und dann zu **Erscheinungsbild** und aktualisieren Sie Ihre [Farbpalette](../website/appearance.md#color-palette) und die Einstellungen für das [Logo](../website/appearance.md#logo-and-branding).

## Streaming-Hosts hinzufügen {#adding-streaming-hosts}

Um Teammitgliedern neben dem öffentlichen Chat Zugriff auf den Chat nur für Hosts zu geben:

1. Wählen Sie im Sprungmenü **Einstellungen > Rollen**.
2. Klicken Sie auf **Rolle hinzufügen** und wählen Sie **Eigene Rolle hinzufügen**.
3. Nennen Sie die Rolle „Streaming-Host“ und klicken Sie auf **Speichern**.
4. Klicken Sie auf die neue Rolle, suchen Sie dann in deren Mitgliederliste nach Personen und fügen Sie sie hinzu (siehe [Benutzer einer Rolle hinzufügen](../settings/roles-permissions.md#adding-users-to-a-role)).
5. Scrollen Sie zu **Berechtigungen bearbeiten**, klappen Sie den Abschnitt **Inhalt** auf und aktivieren Sie **Host-Chat**.

Wenn sich Hosts auf der Livestream-Seite anmelden, erscheint neben dem öffentlichen Chat ein privater Reiter **Host-Chat** für Gespräche, die nur Mitarbeitende betreffen, während der Übertragung. Die vorgefertigte Rolle **Inhaltsadministration** enthält bereits **Host-Chat** zusammen mit **Gottesdienste bearbeiten** und **Inhalte bearbeiten**.

:::info
Weitere Details zum Erstellen von Rollen und zur Verwaltung von Berechtigungen finden Sie unter [Rollen und Berechtigungen](../settings/roles-permissions.md).
:::

## Fehlerbehebung {#troubleshooting}

Wenn Ihr automatischer YouTube-Livestream bei Verwendung der Option „Aktueller YouTube-Livestream“ mit Ihrer Kanal-ID nicht richtig angezeigt wird, probieren Sie Folgendes:

**Symptome:**
- Die Livestream-Einbettung zeigt „Video nicht verfügbar“
- Die Seite lädt, aber es erscheint kein Video
- Direkte YouTube-Einbettungen funktionieren, der automatische Kanal-Livestream aber nicht

**Lösung:**
Prüfen Sie Ihren YouTube-Kanal auf alte oder geplante Livestreams und löschen Sie sie:

1. Gehen Sie zu Ihrem YouTube Studio.
2. Wechseln Sie zu **Inhalte** und dann zu **Live**.
3. Suchen Sie nach alten geplanten Livestreams oder anstehenden geplanten Streams.
4. Löschen Sie diese alten oder geplanten Livestream-Einträge.
5. Testen Sie Ihre Livestream-Seite erneut.

:::warning
Die automatische Einbettung des Kanal-Livestreams von YouTube kann blockiert werden, wenn in Ihrem Kanal mehrere geplante oder vergangene Livestream-Einträge vorhanden sind. Wenn Sie diese entfernen, kann YouTube Ihren aktuellen Livestream richtig erkennen.
:::

**Weitere Voraussetzungen:**
- Ihr Livestream muss auf **Öffentlich** eingestellt sein (nicht „Nicht gelistet“ oder „Privat“).
- Das Einbetten muss in Ihren YouTube-Streameinstellungen erlaubt sein.
- Achten Sie darauf, den Anbieter **Aktueller YouTube-Livestream** (mit Kanal-ID) zu verwenden, nicht den Anbieter **YouTube** (mit Video-ID).

## Verwandte Artikel {#related-articles}

- [Stream-Einstellungen](./stream-settings.md) -- Wählen Sie die Reiter neben Ihrem Stream
- [Predigten verwalten](./managing-sermons.md) -- Predigten zu Ihrer Bibliothek hinzufügen
- [Wiedergabelisten](./playlists.md) -- Predigten zu Reihen ordnen
- [Livestreaming (Mitglieder)](../../b1-church/content/live-streaming.md) -- Was Zuschauer sehen

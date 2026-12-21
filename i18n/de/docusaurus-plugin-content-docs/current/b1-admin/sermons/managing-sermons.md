---
title: "Predigten verwalten"
description: "Verwalten Sie Ihre Predigtbibliothek in B1 Admin: Predigten von YouTube, Vimeo oder Facebook hinzufügen, Details abrufen, Veröffentlichungstermine planen, Podcast-Audio anhängen und Predigten gesammelt verschieben oder löschen."
---

# Predigten verwalten

<div class="article-intro">

Die Seite Predigten zeigt Ihre gesamte Predigtbibliothek. Hier können Sie neue Predigten hinzufügen, bestehende Einträge bearbeiten, Ihre Inhalte nach Playlist ordnen und die Adresse Ihres Podcast-Feeds kopieren. Jede Predigt kann auf ein Video verweisen, das auf YouTube, Vimeo oder Facebook gehostet ist (oder auf eine benutzerdefinierte Einbettungs-URL), und eine Audiodatei für Ihren Podcast enthalten.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Bereich **Inhalte** Ihrer Rolle. Siehe [Rollen & Berechtigungen](../settings/roles-permissions.md), falls Sie keinen Zugriff haben.
- Legen Sie mindestens eine [Playlist](./playlists.md) an, um Ihre Predigten zu ordnen
- Halten Sie die Video-IDs oder URLs von YouTube, Vimeo oder Facebook bereit

</div>

## Ihre Predigtbibliothek ansehen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links), klappen Sie **Predigten** auf und klicken Sie auf **Predigten**. Die Seite ist auch unter **/sermons** erreichbar.
2. Die Seite Predigten zeigt Ihre Predigteinträge in einer Tabelle mit der **Playlist** jeder Predigt (oder **Keine Playlist**), dem Titel (**Predigt**) und dem **Veröffentlichungsdatum**, neueste zuerst, mit einer Anzahl wie „11 von 11 Predigten“. Geben Sie in das Feld **Predigten nach Titel oder Playlist suchen...** ein, um die Liste zu filtern. Die Anzahl zeigt, wie viele Predigten zutreffen. „Keine Predigten gefunden“ erscheint, wenn keine zutrifft. Ihre Playlists werden in einem Bereich **Playlists** neben der Tabelle aufgeführt (auf einem Telefon darüber), darunter der Bereich **Podcast-Feed**. Klicken Sie auf den Namen einer Playlist, um nur deren Predigten zu zeigen. Die Playlist wird hervorgehoben, neben der Anzahl erscheint ein Chip mit ihrem Namen, und das Suchfeld durchsucht dann nur diese Playlist. Klicken Sie erneut auf die Playlist oder auf das **×** im Chip, um alle Predigten zu zeigen. Eine Änderung des Filters hebt alle markierten Predigten wieder auf.
3. Bewegen Sie die Maus über eine Predigtzeile und klicken Sie auf **Bearbeiten**, um die Details anzusehen oder zu ändern.

Wenn Ihre Bibliothek leer ist, zeigt die Tabelle „Noch keine Predigten“ mit einer Schaltfläche **Erste Predigt hinzufügen**, die dasselbe Formular öffnet wie **Predigt hinzufügen**.

## Eine Predigt hinzufügen

1. Klicken Sie oben rechts auf die Schaltfläche **Predigt hinzufügen** und wählen Sie im Menü **Predigt hinzufügen**. Es öffnet sich ein Formular **Predigt bearbeiten** über der Liste, mit dem Titel **Neue Predigt**, **YouTube** als Anbieter und einer bereits eingetragenen Dauer von 90 Minuten.
2. Wählen Sie eine **Playlist**, der Sie die Predigt zuordnen möchten (oder lassen Sie **Keine** stehen).
3. Wählen Sie Ihren **Videoanbieter** -- **YouTube**, **Vimeo**, **Facebook** oder **Benutzerdefinierte Einbettungs-URL**. Wir empfehlen YouTube, da es am besten mit dem B1-System zusammenarbeitet.
4. Geben Sie die **YouTube-ID**, **Vimeo-ID**, **Predigt-ID** (Facebook) oder **Predigt-Einbettungs-URL** des Videos ein. Bei YouTube, Vimeo und Facebook können Sie den ganzen Videolink einfügen, und B1 übernimmt nur die ID:
   - YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/live/...`, `youtube.com/shorts/...`, `youtube.com/embed/...`, Links von `m.youtube.com` für Mobilgeräte und Links aus YouTube Studio der Form `studio.youtube.com/video/.../edit` funktionieren alle, auch Teilen-Links mit zusätzlichem Text wie `?si=...` am Ende. Die ID ist die Zeichenfolge nach `v=` (oder nach `/live/` oder `/shorts/`).
   - Vimeo: `vimeo.com/123456789` oder `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **Benutzerdefinierte Einbettungs-URL** nimmt die vollständige Adresse eines einbettbaren Players und verwendet sie unverändert.
5. Bei YouTube und Vimeo klicken Sie neben dem ID-Feld auf **Abrufen**, um die Predigtdetails automatisch zu importieren: Titel, Beschreibung, Veröffentlichungsdatum, Dauer und Vorschaubild. Können die Details nicht geladen werden, erscheint „Die Details dieses Videos konnten nicht abgerufen werden. Prüfen Sie die ID oder tragen Sie die Angaben selbst ein.“. Bei Facebook und benutzerdefinierten URLs gibt es keine Schaltfläche Abrufen. Tragen Sie die Details selbst ein.
6. Nehmen Sie alle gewünschten Änderungen vor (siehe [Predigtdetails](#sermon-details)) und klicken Sie auf **Speichern**. Das Formular schließt sich, und die Predigt erscheint in der Liste.

:::tip
Sie können auch eine dauerhafte Live-Stream-URL hinzufügen, indem Sie im Menü **Predigt hinzufügen** die Option **Dauerhafte Live-URL hinzufügen** wählen. Dies erstellt eine dauerhafte Verbindung zum Live-Stream Ihres YouTube-Kanals über Ihre Kanal-ID. Siehe [Einrichten Ihres YouTube-Live-Streams](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Eine Predigt bearbeiten

1. Klicken Sie in Ihrer Bibliothek bei einer beliebigen Predigtzeile auf **Bearbeiten**, um die Details über der Liste zu öffnen. Dauerhafte Live-URLs öffnen stattdessen ein Formular **Dauerhafte Live-URL bearbeiten**, das keine Playlist und kein Veröffentlichungsdatum hat.
2. Aktualisieren Sie bei Bedarf Titel, Datum, Beschreibung, Vorschaubild, Dauer, Medienlinks oder Audiodatei.
3. Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen, oder auf **Abbrechen**, um das Formular zu schließen.

Um eine Predigt zu entfernen, öffnen Sie sie, klicken Sie auf **Löschen** und bestätigen Sie „Sind Sie sicher, dass Sie diese Predigt löschen möchten?“.

### Eine Predigt einer weiteren Playlist hinzufügen

Um dieselbe Predigt in einer zweiten Playlist aufzuführen (zum Beispiel eine Predigt, die sowohl zu einer Reihe als auch zu einer Sammlung „Die besten“ gehört), öffnen Sie die Predigt, klicken Sie auf **Zu einer weiteren Playlist hinzufügen**, wählen Sie die Playlist im erscheinenden Menü (die aktuelle Playlist der Predigt wird nicht angeboten) und klicken Sie auf **Hinzufügen**. Dadurch wird eine Kopie der Predigt in dieser Playlist gespeichert. Spätere Änderungen an einer Kopie wirken sich daher nicht auf die andere aus.

## Mehrere Predigten gleichzeitig löschen {#deleting-several-sermons-at-once}

Um Ihre Bibliothek in einem Durchgang aufzuräumen, zum Beispiel nachdem ein Massenimport Videos gebracht hat, die Sie nicht möchten, wählen Sie die Predigten aus und löschen Sie sie gemeinsam:

1. Setzen Sie ein Häkchen in das Kästchen am Anfang jeder Predigtzeile, die Sie entfernen möchten. Um jede Predigt der Liste auszuwählen, setzen Sie das Häkchen im Kopfbereich der Tabelle. Haben Sie zuvor im Suchfeld gesucht, wählt dies nur die Predigten aus, die die Suche anzeigt.
2. Klicken Sie oberhalb der Tabelle auf **Ausgewählte löschen**. Die Schaltfläche zeigt, wie viele Predigten ausgewählt sind, zum Beispiel **Ausgewählte löschen (3)**.
3. Im Fenster **Ausgewählte Predigten löschen** prüfen Sie die Anzahl und klicken auf **Löschen**, um zu bestätigen, oder auf **Abbrechen**, um sie zu behalten.

Eine Auswahl kann Predigten aus verschiedenen Playlists und Predigten **ohne Playlist** mischen. Eine Änderung des Suchtextes hebt die Auswahl auf. Während Sie eine Predigt oder Playlist zum Bearbeiten geöffnet haben, sind die Kästchen deaktiviert.

Wenn sich einige Predigten nicht löschen lassen, erscheint „Einige Predigten konnten nicht gelöscht werden. Bitte versuchen Sie es erneut.“. Diese Predigten bleiben ausgewählt, sodass Sie auf **Ausgewählte löschen** erneut klicken können.

:::warning
Das Löschen von Predigten kann nicht rückgängig gemacht werden. Dauerhafte Live-URLs haben kein Kästchen und können nicht gesammelt gelöscht werden. Öffnen Sie eine solche URL mit **Bearbeiten**, um sie zu entfernen.
:::

## Mehrere Predigten gleichzeitig in eine Playlist verschieben {#moving-several-sermons-to-a-playlist}

Um Ihre Bibliothek in einem Durchgang neu zu ordnen, zum Beispiel nach einem Massenimport oder wenn Sie eine lange Reihe in zwei Teile teilen, wählen Sie die Predigten aus und verschieben Sie sie gemeinsam:

1. Setzen Sie ein Häkchen in das Kästchen am Anfang jeder Predigtzeile, die Sie verschieben möchten, oder setzen Sie das Häkchen im Kopfbereich der Tabelle, um jede Predigt der Liste auszuwählen. Um mit den Predigten einer Playlist zu arbeiten, geben Sie zuerst den Namen der Playlist in das Suchfeld ein. Die Liste zeigt dann nur die Predigten dieser Playlist.
2. Klicken Sie oberhalb der Tabelle auf **In Playlist verschieben**. Die Schaltfläche zeigt, wie viele Predigten ausgewählt sind, zum Beispiel **In Playlist verschieben (3)**.
3. Wählen Sie im Menü eine Playlist aus. Um die Predigten aus ihrer Playlist zu nehmen, wählen Sie **Keine Playlist**.

Eine Meldung wie „3 Predigten in „Ostergottesdienste“ verschoben.“ bestätigt das Verschieben, die Spalte **Playlist** wird aktualisiert, und die Auswahl wird aufgehoben. Schlägt das Verschieben fehl, erscheint „Einige Predigten konnten nicht verschoben werden. Bitte versuchen Sie es erneut.“, und die Predigten bleiben ausgewählt, damit Sie es erneut versuchen können. Dauerhafte Live-URLs haben kein Kästchen und können auf diese Weise nicht verschoben werden.

## Predigtdetails {#sermon-details}

Jeder Predigteintrag kann Folgendes enthalten:

- **Playlist** -- Die Reihe, zu der die Predigt gehört, oder **Keine**. Eine Predigt behält ihren Platz in der Bibliothek, auch wenn Sie später ihre Playlist löschen. Sie zeigt dann **Keine Playlist**.
- **Videoanbieter** und Video-ID -- Wo das Predigtvideo gehostet wird: YouTube, Vimeo, Facebook oder eine benutzerdefinierte Einbettungs-URL.
- **Veröffentlichungsdatum** -- Steuert, wann die Predigt sichtbar ist. Eine Predigt, deren Veröffentlichungsdatum heute oder früher liegt (oder die kein Datum hat), erscheint sofort auf Ihrer Website, in der Mitglieder-App und im Podcast-Feed. Eine Predigt mit einem künftigen Veröffentlichungsdatum ist überall außer in B1 Admin verborgen, bis dieses Datum erreicht ist. So planen Sie eine Predigt im Voraus. Predigten ohne Datum zeigen in der Liste **Nicht geplant** und werden nach unten sortiert.
- **Gesamtdauer der Predigt** -- Die Länge der Predigt, angegeben in **Minuten** und **Sekunden**. **Abrufen** trägt sie bei YouTube- und Vimeo-Videos ein. Predigten aus einem YouTube-Massenimport haben keine Dauer, bis Sie eine festlegen. Die Mitglieder-App zeigt die Dauer neben der Predigt an, und Podcast-Apps verwenden sie als Länge der Folge.
- **Vorschaubild** -- Ein Vorschaubild, das in Ihrer Predigtbibliothek, auf Ihrer Website und in der App angezeigt wird. Klicken Sie auf das Bild, um es zuzuschneiden oder zu ersetzen. Der Editor behält das Format 16:9 bei und speichert ein Bild mit 640 x 360 Pixeln. Eine Predigt ohne Vorschaubild verwendet das Vorschaubild ihrer Playlist.
- **Titel** -- Der Name der Predigt, wie er Besuchern angezeigt wird.
- **Beschreibung** -- Eine Zusammenfassung des Inhalts der Predigt.
- **Audio File URL (for podcast)** – Ein direkter Link zu **einer** MP3- oder M4A-Datei für diese Predigt. Hier gehört keine Adresse eines Podcast-Feeds hin; ein hier eingefügter Feed wird nicht abgespielt. Um eine ganze Podcast-Reihe zu übernehmen, verwenden Sie den [Massenimport](./bulk-import.md#importing-podcast-episodes). Fügen Sie entweder eine URL ein oder laden Sie eine MP3- oder M4A-Datei (bis 25 MB) hoch. Bei einer neuen Predigt wählen Sie die Datei aus und klicken auf **Speichern**: B1 speichert die Predigt zuerst, lädt dann die Datei hoch und füllt das Feld aus. Bei einer bereits gespeicherten Predigt wählen Sie die Datei aus, klicken auf **Upload Audio**, um das Feld auszufüllen, und dann auf **Speichern**. Predigten, bei denen dieses Feld (oder ein direkter Link zu einer Videodatei) gesetzt ist, werden in Ihren [Podcast-Feed](./podcast-feed.md) aufgenommen. Mitglieder sehen dann in der App **Anhören** und **Audio herunterladen**.

## Auf die neueste Predigt verlinken {#linking-to-the-latest-sermon}

Ihre Gemeindewebsite hat einen Link, der immer Ihre neueste Predigt öffnet: `/sermons/latest` (zum Beispiel `https://ihregemeinde.b1.church/sermons/latest`). Er führt zur öffentlichen Predigt mit dem neuesten **Veröffentlichungsdatum**. Sie können ihn einmal in ein Navigationsmenü, einen Newsletter oder eine E-Mail-Signatur eintragen und müssen ihn nie aktualisieren. Gibt es keine Predigten, öffnet sich die Seite Predigten. Was Besucher sehen, erfahren Sie unter [Predigten](../../b1-church/content/sermons.md#browsing-sermons-on-the-website).

## Ihr Podcast-Feed {#your-podcast-feed}

Sobald mindestens einer Predigt eine Audio- oder Videodatei angehängt ist, erstellt B1 Admin automatisch einen RSS-Podcast-Feed für Ihre Gemeinde. Sie müssen nichts einschalten. Sie finden ihn im Bereich **Podcast-Feed** neben der Predigtliste (unter dem Bereich **Playlists**). Klicken Sie auf das Kopiersymbol, um die Feed-URL zu kopieren, und reichen Sie diese URL bei Apple Podcasts, Spotify oder einem anderen Podcast-Verzeichnis ein. Was der Feed enthält, woher Titel und Artwork stammen und wie Sie ihn einreichen, erfahren Sie unter [Podcast-Feed](./podcast-feed.md).

:::info
Predigten, die nur auf einen eingebetteten Player verweisen (etwa eine YouTube- oder Vimeo-Video-ID), erscheinen nicht im Podcast-Feed. Podcast-Apps benötigen eine direkte, herunterladbare Mediendatei. Fügen Sie eine **Audiodatei-URL** hinzu, um eine Predigt aufzunehmen.
:::

## Eine Predigt für den Live-Stream planen

Nachdem Sie eine Predigt hinzugefügt haben, können Sie sie zu einer Gottesdienstzeit auf Ihrer Live-Stream-Seite abspielen lassen:

1. Wählen Sie im Sprungmenü **Predigten > Live-Stream-Zeiten**.
2. Fügen Sie einen Gottesdienst hinzu oder bearbeiten Sie einen, und wählen Sie unter **Video-Einstellungen** im Menü **Predigt** Ihre Predigt aus. Belassen Sie es bei **Neueste Predigt**, damit immer die Predigt mit dem neuesten **Veröffentlichungsdatum** abgespielt wird.
3. Die Predigt wird zur geplanten Gottesdienstzeit abgespielt (oder früher, wenn **Video frühzeitig starten** gesetzt ist). Siehe [Live-Stream](./live-streaming.md).

:::info
Um mehrere Predigten auf einmal statt einzeln hinzuzufügen, verwenden Sie das Werkzeug [Massenimport](./bulk-import.md). Es übernimmt Videos direkt aus Ihrem YouTube- oder Vimeo-Kanal oder Folgen aus einem Podcast-Feed.
:::

## Verwandte Artikel

- [Playlists](./playlists.md) -- Predigten in Reihen ordnen
- [Podcast-Feed](./podcast-feed.md) -- Ihre Predigten als Podcast veröffentlichen
- [Live-Stream](./live-streaming.md) -- Ihren Streaming-Zeitplan einrichten
- [Massenimport](./bulk-import.md) -- Mehrere Predigten auf einmal importieren
- [Predigten (für Mitglieder)](../../b1-church/content/sermons.md) -- Wie Mitglieder Predigten ansehen und anhören

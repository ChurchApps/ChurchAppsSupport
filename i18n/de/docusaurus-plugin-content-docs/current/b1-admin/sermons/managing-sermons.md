---
title: "Predigten verwalten"
description: "Verwalten Sie Ihre Predigtbibliothek in B1 Admin: Predigten von YouTube, Vimeo oder Facebook hinzufügen, Details abrufen, Veröffentlichungsdaten planen, Podcast-Audio anhängen und Predigten gesammelt verschieben oder löschen."
---

# Predigten verwalten

<div class="article-intro">

Die Seite Predigten zeigt Ihre gesamte Predigtbibliothek. Hier können Sie neue Predigten hinzufügen, bestehende Einträge bearbeiten, Ihre Inhalte nach Wiedergabelisten ordnen und die Adresse Ihres Podcast-Feeds kopieren. Jede Predigt kann auf ein Video verlinken, das auf YouTube, Vimeo oder Facebook (oder über eine eigene Einbettungs-URL) gehostet wird, und eine Audiodatei für Ihren Podcast enthalten.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Abschnitt **Inhalt** Ihrer Rolle. Falls Sie keinen Zugriff haben, lesen Sie [Rollen und Berechtigungen](../settings/roles-permissions.md).
- Legen Sie mindestens eine [Wiedergabeliste](./playlists.md) an, um Ihre Predigten zu ordnen
- Halten Sie die Video-IDs oder URLs von YouTube, Vimeo oder Facebook bereit

</div>

## Ihre Predigtbibliothek anzeigen {#viewing-your-sermon-library}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Predigten** auf und klicken Sie auf **Predigten**. Die Seite ist außerdem unter **/sermons** erreichbar.
2. Die Seite Predigten zeigt Ihre Predigteinträge in einer Tabelle mit der **Wiedergabeliste** (oder **Keine Wiedergabeliste**), dem Titel (**Predigt**) und dem **Veröffentlichungsdatum** jeder Predigt, die neueste zuerst, mit einer Anzahl wie „11 von 11 Predigten“. Geben Sie in das Feld **Predigten nach Titel oder Wiedergabeliste suchen...** ein, um die Liste zu filtern; die Anzahl zeigt, wie viele passen, und „Keine Predigten gefunden“ erscheint, wenn keine passt. Ihre Wiedergabelisten werden in einem Feld **Wiedergabelisten** neben der Tabelle angezeigt (auf dem Telefon darüber), darunter das Feld **Podcast-Feed**. Klicken Sie auf den Namen einer Wiedergabeliste, um nur deren Predigten anzuzeigen: Die Wiedergabeliste wird hervorgehoben, neben der Anzahl erscheint ein Chip mit ihrem Namen, und die Suche durchsucht dann nur diese Wiedergabeliste. Klicken Sie die Wiedergabeliste erneut an oder auf das **×** im Chip, um alle Predigten anzuzeigen. Beim Ändern des Filters werden alle Predigten abgewählt, die Sie markiert hatten.
3. Fahren Sie mit der Maus über eine Predigtzeile und klicken Sie auf **Bearbeiten**, um die Details anzuzeigen oder zu ändern.

Ist Ihre Bibliothek leer, zeigt die Tabelle „Noch keine Predigten“ mit einer Schaltfläche **Erste Predigt hinzufügen**, die dasselbe Formular öffnet wie **Predigt hinzufügen**.

## Eine Predigt hinzufügen {#adding-a-sermon}

1. Klicken Sie oben rechts auf die Schaltfläche **Predigt hinzufügen** und wählen Sie im Dropdown-Menü **Predigt hinzufügen**. Oberhalb der Liste öffnet sich ein Formular **Predigt bearbeiten** mit dem Titel **Neue Predigt**, **YouTube** als Anbieter und einer bereits eingetragenen Dauer von 90 Minuten.
2. Wählen Sie eine **Wiedergabeliste**, der Sie die Predigt zuordnen möchten (oder belassen Sie die Auswahl bei **Keine**).
3. Wählen Sie Ihren **Videoanbieter** -- **YouTube**, **Vimeo**, **Facebook** oder **Eigene Einbettungs-URL**. Wir empfehlen YouTube, da es am besten mit dem B1-System funktioniert.
4. Geben Sie die **YouTube-ID**, **Vimeo-ID**, **Predigt-ID** (Facebook) oder **Predigt-Einbettungs-URL** des Videos ein. Bei YouTube, Vimeo und Facebook können Sie den gesamten Videolink einfügen; B1 übernimmt nur die ID:
   - YouTube: `youtube.com/watch?v=...`, `youtu.be/...`, `youtube.com/embed/...` und Links aus YouTube Studio `studio.youtube.com/video/.../edit` funktionieren alle. Die ID ist die Zeichenfolge nach `v=`.
   - Vimeo: `vimeo.com/123456789` oder `player.vimeo.com/video/123456789`.
   - Facebook: `facebook.com/video.php?v=123456789`.
   - **Eigene Einbettungs-URL** übernimmt die vollständige Adresse eines einbettbaren Players unverändert.
5. Klicken Sie bei YouTube und Vimeo neben dem ID-Feld auf **Abrufen**, um die Predigtdetails automatisch zu importieren: Titel, Beschreibung, Veröffentlichungsdatum, Dauer und Vorschaubild. Können die Details nicht geladen werden, erscheint „Die Details dieses Videos konnten nicht abgerufen werden. Prüfen Sie die ID oder tragen Sie die Angaben selbst ein.“. Bei Facebook und eigenen URLs gibt es keine Schaltfläche **Abrufen**; tragen Sie die Details selbst ein.
6. Nehmen Sie gewünschte Änderungen vor (siehe [Predigtdetails](#sermon-details)) und klicken Sie auf **Speichern**. Das Formular schließt sich, und die Predigt erscheint in der Liste.

:::tip
Sie können auch eine dauerhafte Live-Stream-URL hinzufügen, indem Sie im Dropdown-Menü **Predigt hinzufügen** die Option **Dauerhafte Live-URL hinzufügen** wählen. Dadurch entsteht eine dauerhafte Verbindung zum Livestream Ihres YouTube-Kanals über Ihre Kanal-ID. Siehe [Einrichten Ihres YouTube-Livestreams](./live-streaming.md#setting-up-your-youtube-live-stream).
:::

## Eine Predigt bearbeiten {#editing-a-sermon}

1. Klicken Sie in Ihrer Bibliothek bei einer beliebigen Predigtzeile auf **Bearbeiten**, um deren Details oberhalb der Liste zu öffnen. Dauerhafte Live-URLs öffnen stattdessen ein Formular **Dauerhafte Live-URL bearbeiten**, das keine Wiedergabeliste und kein Veröffentlichungsdatum hat.
2. Aktualisieren Sie bei Bedarf Titel, Datum, Beschreibung, Vorschaubild, Dauer, Medienlinks oder Audiodatei.
3. Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen, oder auf **Abbrechen**, um das Formular zu schließen.

Um eine Predigt zu entfernen, öffnen Sie sie, klicken Sie auf **Löschen** und bestätigen Sie „Möchten Sie diese Predigt wirklich löschen?“.

### Eine Predigt einer weiteren Wiedergabeliste hinzufügen {#adding-a-sermon-to-another-playlist}

Um dieselbe Predigt in einer zweiten Wiedergabeliste aufzuführen (zum Beispiel eine Predigt, die sowohl zu einer Reihe als auch zu einer Sammlung „Die besten“ gehört), öffnen Sie die Predigt, klicken Sie auf **Zu einer weiteren Wiedergabeliste hinzufügen**, wählen Sie die Wiedergabeliste aus dem Dropdown-Menü (die aktuelle Wiedergabeliste der Predigt wird nicht angeboten) und klicken Sie auf **Hinzufügen**. Dadurch wird eine Kopie der Predigt in dieser Wiedergabeliste gespeichert, sodass spätere Änderungen an einer Kopie die andere nicht verändern.

## Mehrere Predigten auf einmal löschen {#deleting-several-sermons-at-once}

Um Ihre Bibliothek in einem Durchgang aufzuräumen -- zum Beispiel nach einem Massenimport, mit dem unerwünschte Videos hereingekommen sind -- wählen Sie die Predigten aus und löschen Sie sie gemeinsam:

1. Aktivieren Sie das Kästchen am Anfang jeder Predigtzeile, die Sie entfernen möchten. Um jede Predigt der Liste auszuwählen, aktivieren Sie das Kästchen in der Kopfzeile. Haben Sie zuvor etwas in das Suchfeld eingegeben, werden nur die Predigten ausgewählt, die die Suche anzeigt.
2. Klicken Sie oberhalb der Tabelle auf **Auswahl löschen**. Die Schaltfläche zeigt an, wie viele Predigten ausgewählt sind, zum Beispiel **Auswahl löschen (3)**.
3. Prüfen Sie im Fenster **Ausgewählte Predigten löschen** die Anzahl und klicken Sie zur Bestätigung auf **Löschen** oder auf **Abbrechen**, um sie zu behalten.

Eine Auswahl darf Predigten aus verschiedenen Wiedergabelisten und Predigten ohne Wiedergabeliste enthalten. Wenn Sie den Suchtext ändern, wird die Auswahl aufgehoben. Solange Sie eine Predigt oder Wiedergabeliste zum Bearbeiten geöffnet haben, sind die Kontrollkästchen deaktiviert.

Können einige Predigten nicht gelöscht werden, erscheint „Einige Predigten konnten nicht gelöscht werden. Bitte versuchen Sie es erneut.“, und diese Predigten bleiben ausgewählt, sodass Sie **Auswahl löschen** erneut anklicken können.

:::warning
Das Löschen von Predigten kann nicht rückgängig gemacht werden. Dauerhafte Live-URLs haben kein Kontrollkästchen und können nicht gesammelt gelöscht werden; öffnen Sie eine solche URL mit **Bearbeiten**, um sie zu entfernen.
:::

## Mehrere Predigten gemeinsam in eine Wiedergabeliste verschieben {#moving-several-sermons-to-a-playlist}

Um Ihre Bibliothek in einem Durchgang neu zu ordnen -- zum Beispiel nach einem Massenimport oder wenn Sie eine lange Reihe in zwei Teile teilen -- wählen Sie die Predigten aus und verschieben Sie sie gemeinsam:

1. Aktivieren Sie das Kästchen am Anfang jeder Predigtzeile, die Sie verschieben möchten, oder das Kästchen in der Kopfzeile, um jede Predigt der Liste auszuwählen. Um mit den Predigten einer Wiedergabeliste zu arbeiten, geben Sie zuerst den Namen der Wiedergabeliste in das Suchfeld ein; die Liste zeigt dann nur die Predigten dieser Wiedergabeliste.
2. Klicken Sie oberhalb der Tabelle auf **In Wiedergabeliste verschieben**. Die Schaltfläche zeigt an, wie viele Predigten ausgewählt sind, zum Beispiel **In Wiedergabeliste verschieben (3)**.
3. Wählen Sie eine Wiedergabeliste aus dem Menü. Um die Predigten aus ihrer Wiedergabeliste zu nehmen, wählen Sie **Keine Wiedergabeliste**.

Eine Meldung wie „3 Predigten nach Ostergottesdienste verschoben“ bestätigt das Verschieben, die Spalte **Wiedergabeliste** wird aktualisiert, und die Auswahl wird aufgehoben. Schlägt das Verschieben fehl, erscheint „Einige Predigten konnten nicht verschoben werden. Bitte versuchen Sie es erneut.“, und die Predigten bleiben ausgewählt, sodass Sie es erneut versuchen können. Dauerhafte Live-URLs haben kein Kontrollkästchen und können auf diesem Weg nicht verschoben werden.

## Predigtdetails {#sermon-details}

Jeder Predigteintrag kann Folgendes enthalten:

- **Wiedergabeliste** -- Die Reihe, zu der die Predigt gehört, oder **Keine**. Eine Predigt bleibt in der Bibliothek erhalten, wenn Sie später ihre Wiedergabeliste löschen; sie zeigt dann **Keine Wiedergabeliste**.
- **Videoanbieter** und Video-ID -- Wo das Predigtvideo gehostet wird: YouTube, Vimeo, Facebook oder eine eigene Einbettungs-URL.
- **Veröffentlichungsdatum** -- Steuert, wann die Predigt sichtbar ist. Eine Predigt, deren Veröffentlichungsdatum heute oder früher liegt (oder die kein Datum hat), erscheint sofort auf Ihrer Webseite, in der Mitglieder-App und im Podcast-Feed; eine Predigt mit zukünftigem Veröffentlichungsdatum ist überall außer in B1 Admin verborgen, bis dieses Datum erreicht ist. So planen Sie eine Predigt im Voraus. Predigten ohne Datum zeigen in der Liste **Nicht geplant** und stehen unten.
- **Gesamtdauer der Predigt** -- Die Länge der Predigt, eingegeben als **Minuten** und **Sekunden**. **Abrufen** füllt sie bei YouTube- und Vimeo-Videos aus; Predigten aus einem YouTube-Massenimport haben keine Dauer, bis Sie eine festlegen. Die Mitglieder-App zeigt die Dauer neben der Predigt, und Podcast-Apps verwenden sie als Episodenlänge.
- **Vorschaubild** -- Ein Vorschaubild, das in Ihrer Predigtbibliothek, auf Ihrer Webseite und in der App angezeigt wird. Klicken Sie auf das Bild, um es zuzuschneiden oder zu ersetzen; der Editor behält das Format 16:9 bei und speichert ein Bild mit 640x360. Eine Predigt ohne Vorschaubild verwendet stattdessen das Vorschaubild ihrer Wiedergabeliste.
- **Titel** -- Der Predigtname, der Besuchern angezeigt wird.
- **Beschreibung** -- Eine Zusammenfassung des Predigtinhalts.
- **Audiodatei-URL (für Podcast)** -- Ein direkter Link zu **einer** MP3- oder M4A-Datei für diese Predigt. Hier gehört keine Feed-Adresse eines Podcasts hin; ein dort eingefügter Feed wird nicht abgespielt. Um einen ganzen Podcast zu übernehmen, verwenden Sie den [Massenimport](./bulk-import.md#importing-podcast-episodes). Fügen Sie entweder eine URL ein oder klicken Sie, sobald die Predigt gespeichert ist, auf **Audio hochladen**, um eine MP3- oder M4A-Datei (bis zu 25 MB) hochzuladen und das Feld automatisch auszufüllen, und klicken Sie dann auf **Speichern**. Predigten, bei denen dieses Feld (oder ein direkter Link zu einer Videodatei) gesetzt ist, werden in Ihren [Podcast-Feed](./podcast-feed.md) aufgenommen, und Mitglieder sehen in der App **Anhören** und **Audio herunterladen** bei ihnen.

## Link zur neuesten Predigt {#linking-to-the-latest-sermon}

Ihre Gemeinde-Webseite hat einen Link, der immer Ihre neueste Predigt öffnet: `/sermons/latest` (zum Beispiel `https://yourchurch.b1.church/sermons/latest`). Er führt zur öffentlichen Predigt mit dem neuesten **Veröffentlichungsdatum**, sodass Sie ihn einmal in ein Navigationsmenü, einen Gemeindebrief oder eine E-Mail-Signatur einfügen können und ihn nie aktualisieren müssen. Gibt es keine Predigten, öffnet sich die Seite Predigten. Was Besucher sehen, erfahren Sie unter [Predigten](../../b1-church/content/sermons.md#browsing-sermons-on-the-website).

## Ihr Podcast-Feed {#your-podcast-feed}

Sobald mindestens eine Predigt eine Audio- oder Videodatei angehängt hat, erstellt B1 Admin automatisch einen RSS-Podcast-Feed für Ihre Gemeinde – Sie müssen nichts aktivieren. Sie finden ihn im Feld **Podcast-Feed** neben der Predigtliste (unterhalb des Felds **Wiedergabelisten**): Klicken Sie auf das Kopiersymbol, um die Feed-URL zu kopieren, und reichen Sie diese URL dann bei Apple Podcasts, Spotify oder einem anderen Podcast-Verzeichnis ein. Was der Feed enthält, woher Titel und Bild stammen und wie Sie ihn einreichen, erfahren Sie unter [Podcast-Feed](./podcast-feed.md).

:::info
Predigten, die nur auf einen eingebetteten Player verlinken (etwa über eine YouTube- oder Vimeo-Video-ID), erscheinen nicht im Podcast-Feed – Podcast-Apps benötigen eine direkte, herunterladbare Mediendatei. Fügen Sie eine **Audiodatei-URL** hinzu, um eine Predigt aufzunehmen.
:::

## Eine Predigt für den Livestream planen {#scheduling-a-sermon-for-live-stream}

Nachdem Sie eine Predigt hinzugefügt haben, können Sie sie auf Ihrer Livestream-Seite zu einer Gottesdienstzeit abspielen lassen:

1. Wählen Sie im Sprungmenü **Predigten > Livestream-Zeiten**.
2. Fügen Sie einen Gottesdienst hinzu oder bearbeiten Sie ihn und wählen Sie unter **Videoeinstellungen** im Dropdown-Menü **Predigt** Ihre Predigt aus. Belassen Sie die Auswahl auf **Neueste Predigt**, damit immer die Predigt mit dem neuesten **Veröffentlichungsdatum** abgespielt wird.
3. Die Predigt wird zur geplanten Gottesdienstzeit abgespielt (oder früher, falls **Video früher starten** eingestellt ist). Siehe [Livestreaming](./live-streaming.md).

:::info
Um mehrere Predigten auf einmal statt einzeln hinzuzufügen, verwenden Sie das Werkzeug [Massenimport](./bulk-import.md), um Videos direkt aus Ihrem YouTube- oder Vimeo-Kanal oder Episoden aus einem Podcast-Feed zu übernehmen.
:::

## Verwandte Artikel

- [Wiedergabelisten](./playlists.md) -- Predigten zu Reihen ordnen
- [Podcast-Feed](./podcast-feed.md) -- Ihre Predigten als Podcast veröffentlichen
- [Livestreaming](./live-streaming.md) -- Ihren Streaming-Zeitplan konfigurieren
- [Massenimport](./bulk-import.md) -- Mehrere Predigten auf einmal importieren
- [Predigten (Mitglieder)](../../b1-church/content/sermons.md) -- Wie Mitglieder Predigten ansehen und anhören

---
title: "Massenimport"
description: "Importieren Sie Predigtvideos gesammelt aus einem YouTube-Kanal oder einem Vimeo-Kanal oder Podcast-Episoden aus einem RSS-Feed in B1 Admin und sortieren Sie sie anschließend in eine Wiedergabeliste."
---

# Massenimport

<div class="article-intro">

Auf der Seite Massenimport füllen Sie Ihre Predigtbibliothek schnell, indem Sie Videos aus einem YouTube- oder Vimeo-Kanal oder Episoden aus einem Podcast-RSS-Feed importieren. Das ist der schnellste Weg, bestehende Predigtinhalte zu übernehmen, statt jede Predigt einzeln hinzuzufügen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Abschnitt **Inhalt** Ihrer Rolle. Falls Sie keinen Zugriff haben, lesen Sie [Rollen und Berechtigungen](../settings/roles-permissions.md).
- Legen Sie mindestens eine [Wiedergabeliste](./playlists.md) an, in die Sie Ihre Predigten importieren; ohne sie läuft der Import nicht
- Halten Sie Ihre YouTube-Kanal-ID, den Namen Ihres Vimeo-Kanals oder die Feed-Adresse Ihres Podcasts bereit

</div>

## Die Quelle auswählen {#choosing-your-source}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Predigten** auf und klicken Sie auf **Predigten**. Klicken Sie auf **Predigt hinzufügen** und wählen Sie im Menü **Massenimport**. Die Seite öffnet sich unter **/sermons/bulk**.
2. Unter **Importquelle wählen** stehen Ihnen drei Optionen zur Verfügung:
   - **YouTube** -- „Videos aus Ihrem YouTube-Kanal oder Ihren Wiedergabelisten importieren“
   - **Vimeo** -- „Videos aus Ihrem Vimeo-Konto oder Ihren Showcases importieren“
   - **Podcast-RSS-Feed** -- Episoden aus einem Podcast-Feed als Audio-Predigten importieren
3. Klicken Sie auf die Option der Plattform, auf der Ihre Predigten gehostet werden (oder klicken Sie unter deren Beschreibung auf **Von YouTube importieren**, **Von Vimeo importieren** bzw. **Von Podcast-Feed importieren**). Mit **Zurück** oben auf der Seite kehren Sie zur Auswahl der Quelle zurück.

:::tip
Wenn Ihre Videos auf mehr als einer Plattform liegen, können Sie jederzeit zurückgehen und die Quelle wechseln.
:::

## Vor dem Import {#before-you-import}

Bevor Sie Videos importieren, brauchen Sie mindestens eine Wiedergabeliste, in die Sie sie einordnen. Falls Sie noch keine Wiedergabeliste angelegt haben:

1. Gehen Sie zurück zur Seite **Predigten** und suchen Sie das Feld **Wiedergabelisten**.
2. Klicken Sie auf **Erste Wiedergabeliste erstellen** und tragen Sie Titel, Beschreibung, Veröffentlichungsdatum und Vorschaubild ein.
3. Klicken Sie auf **Speichern** und kehren Sie dann zum Massenimport zurück, indem Sie auf **Predigt hinzufügen** klicken und **Massenimport** wählen.

Ausführliche Anleitungen zum Anlegen und Verwalten von Wiedergabelisten finden Sie unter [Wiedergabelisten](./playlists.md).

## Aus YouTube importieren

1. Wählen Sie **YouTube** und geben Sie Ihre **YouTube-Kanal-ID** ein – die ID, die mit `UC` beginnt, etwa `UCfiDl90gAfZMkgbeCqX1WiA`. Das ist nicht der Name, das Handle oder die URL Ihres Kanals. Öffnen Sie in YouTube Studio **Einstellungen > Kanal > Erweiterte Einstellungen** und kopieren Sie die **Kanal-ID**.
2. Klicken Sie auf **Abrufen** (während des Abrufs steht dort **Wird abgerufen ...**). B1 liest die Videos des Kanals, die neuesten zuerst, bis zu den 250 neuesten. Können die Videos nicht geladen werden oder enthält der Kanal keine, erscheint „Videos konnten nicht geladen werden. Prüfen Sie die Kanal-ID und versuchen Sie es erneut.“ oder „Für diesen Kanal wurden keine Videos gefunden.“
3. Eine Tabelle listet die Videos mit einem Kontrollkästchen **Importieren** und dem **Titel** jedes Videos auf. Aktivieren Sie das Kontrollkästchen neben jedem Video, das Sie importieren möchten.
4. Wählen Sie im Auswahlfeld **In Wiedergabeliste importieren** eine Wiedergabeliste aus.
5. Klicken Sie auf **Importieren**. Wenn der Vorgang beendet ist, kehren Sie zur Auswahl der Quelle zurück, und die Predigten erscheinen in Ihrer Bibliothek.

Jedes importierte Video wird zu einer Predigt mit Titel, Beschreibung, Veröffentlichungsdatum und Vorschaubild und ist über seine Video-ID mit YouTube verknüpft. Sonderzeichen in Titeln und Beschreibungen, etwa `&`, Apostrophe und Anführungszeichen, werden so übernommen, wie sie geschrieben sind, und nicht als Codes wie `&amp;`.

:::note
Der YouTube-Import übernimmt nicht die Länge der einzelnen Videos. Diese Predigten haben daher keine **Gesamtdauer der Predigt**, bis Sie sie öffnen und eine festlegen. Nutzen Sie **Abrufen** im Formular **Predigt bearbeiten** der Predigt, um sie auszufüllen, oder tragen Sie die Dauer selbst ein.
:::

## Aus Vimeo importieren

1. Wählen Sie **Vimeo** und geben Sie Ihre **Vimeo-Kanal-ID** ein. Der Import liest einen Vimeo-*Kanal*: Geben Sie den letzten Teil der Adresse des Kanals ein, also für `vimeo.com/channels/staffpicks` tippen Sie `staffpicks`. Videos, die nur in Ihrem Konto oder einem Showcase liegen und nicht in einem Kanal, werden nicht gefunden; fügen Sie sie zuerst auf Vimeo einem Kanal hinzu.
2. Klicken Sie auf **Abrufen**. B1 liest jede Seite des Kanals, die neuesten zuerst. Kann der Kanal nicht geladen werden oder hat er keine Videos, erscheint eine entsprechende Meldung.
3. Markieren Sie die gewünschten Videos unter **Importieren**, wählen Sie eine Wiedergabeliste unter **In Wiedergabeliste importieren** und klicken Sie auf **Importieren**.

Jedes importierte Video wird zu einer Predigt mit Titel, Beschreibung, Veröffentlichungsdatum, Vorschaubild und Dauer und ist über seine Video-ID mit Vimeo verknüpft.

## Was nach einem Video-Import zu erwarten ist

Klicken Sie auf **Importieren**, ohne eine Wiedergabeliste zu wählen, erscheint „Bitte wählen Sie eine Wiedergabeliste aus“; ohne angehakte Videos erscheint „Markieren Sie mindestens ein Video zum Import.“. Mit **Abbrechen** verlassen Sie die Seite, ohne zu importieren.

Die Importe von YouTube und Vimeo prüfen nicht, ob ein Video bereits in Ihrer Bibliothek steht. Wenn Sie denselben Import zweimal ausführen, wird von jedem markierten Video eine zweite Kopie angelegt. Markieren Sie daher bei einem wiederholten Lauf nur die neuen Videos, oder entfernen Sie überzählige Kopien danach mit [Ausgewählte löschen](./managing-sermons.md#deleting-several-sermons-at-once).

:::info
Der Massenimport eignet sich ideal für den Einstieg, wenn Sie von einer anderen Plattform umziehen. Für das Hinzufügen einzelner Predigten im weiteren Verlauf nutzen Sie stattdessen die Seite [Predigten verwalten](./managing-sermons.md).
:::

## Podcast-Episoden importieren {#importing-podcast-episodes}

Wenn Ihre Predigten als Podcast veröffentlicht werden (Spotify for Podcasters / Anchor, Buzzsprout, Podbean und so weiter), können Sie die Episoden als Audio-Predigten übernehmen.

1. Wählen Sie **Podcast-RSS-Feed** und fügen Sie die Adresse Ihres Feeds in das Feld **Podcast-Feed-URL** ein. So finden Sie die Adresse:
   - **Spotify for Podcasters (Anchor)** -- **Einstellungen** > **Verfügbarkeit** > **RSS-Verteilung**. Die Adresse sieht etwa so aus: `https://anchor.fm/s/…/podcast/rss`.
   - **Buzzsprout** -- der Link **RSS Feed** auf dem Dashboard Ihres Podcasts.
   - Die meisten anderen Anbieter zeigen die RSS-Feed-Adresse in den Einstellungen des Podcasts oder auf der Seite für die Verteilung an.
2. Klicken Sie auf **Abrufen**. Der Name und das Bild des Podcasts erscheinen über einer Tabelle seiner Episoden (**Importieren**, **Titel**, **Veröffentlichungsdatum**), bis zu den 200 neuesten. Kann der Feed nicht geladen werden, ist er kein RSS-Podcast-Feed oder ist er größer als 5 MB, erscheint „Der Feed konnte nicht geladen werden. Prüfen Sie die Adresse und versuchen Sie es erneut.“; enthält ein Feed Episoden ohne Mediendateien, erscheint „In diesem Feed wurden keine Episoden gefunden.“
3. Neue Episoden sind für Sie bereits angehakt. Episoden, deren Audiodatei bereits in einer Predigt Ihrer Bibliothek steckt, sind mit **Bereits importiert** markiert und lassen sich nicht anhaken, sodass nichts doppelt hinzugefügt wird.
4. Entfernen Sie den Haken bei Episoden, die Sie nicht möchten, wählen Sie unter **In Wiedergabeliste importieren** eine Wiedergabeliste aus und klicken Sie auf **Importieren**. Ohne Wiedergabeliste sehen Sie „Bitte wählen Sie eine Wiedergabeliste aus“; ist nichts angehakt, erscheint „Markieren Sie mindestens eine Episode zum Import.“.

Jede Episode wird zu einer Audio-Predigt: Titel, Beschreibung, Veröffentlichungsdatum, Cover (das Bild der Episode selbst oder das der Sendung) und Länge werden übernommen, und die Mediendatei der Episode wird zur **Audio-Datei-URL** der Predigt. Die Predigt hat keinen Videoanbieter. Mitglieder sehen bei diesen Predigten in der B1-App **Anhören** und **Audio herunterladen**, und sie sind in Ihrem eigenen [Podcast-Feed](./podcast-feed.md) enthalten.

Der Import ist eine einmalige Kopie und keine Live-Verbindung zum Feed. Wenn Sie neue Episoden veröffentlichen, starten Sie den Import einfach erneut mit derselben Feed-Adresse; nur die neuen Episoden werden geprüft.

:::note
Der Importer übernimmt die angehängte Mediendatei jeder Episode als Audio der Predigt und wandelt sie nicht um. Sind die Episoden Ihres Podcasts Videodateien, fügen Sie diese besser über YouTube, Vimeo oder [Predigten verwalten](./managing-sermons.md) hinzu, damit sie im Videoplayer abgespielt werden.
:::

:::tip
Möchten Sie eine Liste auf Ihrer Website oder in Ihrer App, die Ihren Podcast ohne erneuten Import immer widerspiegelt? Fügen Sie auf einer Seite im [Seiteneditor der Website](../website/page-editor.md) das Element **Podcast** hinzu und binden Sie diese Seite anschließend als Reiter **Seite** in Ihrer [mobilen App](../settings/mobile-app.md) ein.
:::

## Verwandte Artikel {#related-articles}

- [Predigten verwalten](./managing-sermons.md) -- Details importierter Predigten bearbeiten
- [Wiedergabelisten](./playlists.md) -- Predigtreihen anlegen und verwalten
- [Podcast-Feed](./podcast-feed.md) -- Ihre Predigten als Podcast veröffentlichen
- [Livestreaming](./live-streaming.md) -- Livestreaming für Ihre Gottesdienste einrichten

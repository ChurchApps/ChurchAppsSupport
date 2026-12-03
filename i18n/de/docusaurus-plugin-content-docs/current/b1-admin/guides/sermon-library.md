---
title: "Anleitung: Ihre Predigtbibliothek & Livestream aufbauen"
description: "Importieren Sie Ihre YouTube- oder Vimeo-Predigten, ordnen Sie sie in Playlists und richten Sie wiederkehrende Livestreams mit Chat in B1 Admin für Ihre Gemeinde-Website ein."
---

# Ihre Predigtbibliothek & Livestream aufbauen

<div class="article-intro">

Machen Sie Ihr Predigtarchiv online verfügbar und richten Sie Livestreaming ein – vom Import Ihrer bestehenden YouTube- oder Vimeo-Bibliothek bis zur Planung wiederkehrender Live-Gottesdienste mit interaktivem Chat. Am Ende kann Ihre Gemeinde vergangene Predigten auf Ihrer Website und in Ihrer mobilen App ansehen und an Live-Gottesdiensten teilnehmen.

</div>

## Schulungsvideo {#training-video}

<YouTube id="b3B3A25g2Sk" title="Ihre Predigtbibliothek in B1 aufbauen" next="Livestreaming in B1 einrichten" nextUrl="/docs/b1-admin/sermons/live-streaming" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- B1-Admin-Konto mit Berechtigung zur Inhaltsverwaltung
- YouTube- oder Vimeo-Kanal mit Predigtvideos und dessen Kanal-ID (für den Import Ihres Archivs)
- YouTube-Kanal-ID (für Livestreaming – finden Sie sie in Ihren YouTube-Studio-Einstellungen)

</div>

## Schritt 1: Predigt-Playlists erstellen {#step-1-create-sermon-playlists}

Playlists ordnen Ihre Predigten in Serien und Sammlungen, damit sie leicht zu finden sind.

Folgen Sie der Anleitung [Playlists](../sermons/playlists.md), um:

1. Im [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) **Predigten > Predigten** zu wählen und das Feld **Playlists** zu finden
2. Auf **Playlist hinzufügen** (oder **Erste Playlist erstellen**) zu klicken, um Serien/Sammlungen wie „Sonntagspredigten 2024“, „Ehe-Serie“, „Weihnachtsgottesdienste“ anzulegen
3. Einen **Playlist-Titel**, eine **Beschreibung** und ein **Veröffentlichungsdatum** einzugeben, auf **Vorschaubild hinzufügen** zu klicken, um ein Bild hinzuzufügen, und auf **Speichern** zu klicken

:::tip
Erstellen Sie Playlists, bevor Sie Predigten hinzufügen. So fällt es Ihnen leichter, Predigten beim Hinzufügen der richtigen Serie zuzuordnen.
:::

## Schritt 2: Ihre bestehenden Predigten importieren {#step-2-import-your-existing-sermons}

Wenn Sie bereits Predigtvideos auf YouTube oder Vimeo haben, können Sie alle auf einmal übernehmen.

Folgen Sie der Anleitung [Massenimport](../sermons/bulk-import.md), um:

1. auf **Predigt hinzufügen** zu klicken, **Massenimport** zu wählen und dann YouTube oder Vimeo auszuwählen
2. Ihre **YouTube-Kanal-ID** oder **Vimeo-Kanal-ID** einzugeben und auf **Abrufen** zu klicken, um die Videos des Kanals aufzulisten
3. die gewünschten Videos anzukreuzen, unter **In Playlist importieren** eine Playlist zu wählen und auf **Importieren** zu klicken

## Schritt 3: Einzelne Predigten hinzufügen {#step-3-add-individual-sermons}

Für einmalige Ergänzungen oder Predigten, die nicht Teil eines Massenimports sind, fügen Sie sie einzeln hinzu.

Folgen Sie der Anleitung [Predigten verwalten](../sermons/managing-sermons.md), um:

1. auf **Predigt hinzufügen** zu klicken und **Predigt hinzufügen** zu wählen
2. eine **Playlist** und den **Videoanbieter** (YouTube, Vimeo, Facebook oder Benutzerdefinierte Einbettungs-URL) auszuwählen und dann den Videolink oder die ID einzufügen
3. Bei YouTube und Vimeo auf **Abrufen** zu klicken, um Titel, Beschreibung, Vorschaubild, Dauer und Veröffentlichungsdatum aus dem Video zu übernehmen, und dann auf **Speichern** zu klicken

Wenn ein Import Videos mitbringt, die Sie nicht möchten, markieren Sie sie in der Predigtliste und klicken Sie auf **Ausgewählte löschen**, um sie gemeinsam zu entfernen. Siehe [Mehrere Predigten auf einmal löschen](../sermons/managing-sermons.md#deleting-several-sermons-at-once).

## Schritt 4: Livestreaming einrichten {#step-4-set-up-live-streaming}

Verbinden Sie Ihren YouTube-Kanal, damit Ihre B1-Website Ihren Livestream automatisch übernimmt.

Folgen Sie der Anleitung [Livestreaming](../sermons/live-streaming.md), um:

1. auf der Seite **Predigten** auf **Predigt hinzufügen** zu klicken, **Dauerhafte Live-URL hinzufügen** zu wählen, Ihre **YouTube-Kanal-ID** einzugeben und auf **Speichern** zu klicken
2. im Sprungmenü **Predigten > Live-Stream-Zeiten** zu wählen, auf **Gottesdienst hinzufügen** zu klicken, die **Gottesdienstzeit** festzulegen (z. B. sonntags um 10:00 Uhr) mit aktiviertem **Wöchentlich wiederholen** und im Dropdown **Predigt** Ihre dauerhafte Live-URL auszuwählen
3. die Registerkarten der Streaming-Seite (Chat, Gebet und externe Links) auf der Seite **Predigten > Einstellungen** anzupassen

:::info
Sobald Sie auf YouTube live gehen, übernimmt die B1-Streaming-Seite den Stream automatisch. Am Sonntagmorgen sind keine weiteren Schritte nötig.
:::

## Schritt 5: Auf Ihrer Website anzeigen {#step-5-display-on-your-website}

Machen Sie Ihre Predigtbibliothek und den Livestream für Besucher leicht zugänglich.

Folgen Sie der Anleitung [Seiteneditor](../website/page-editor.md), um:

1. ein Element **Predigten** zu einer Seite Ihrer B1-Website hinzuzufügen, damit Besucher Ihre Bibliothek durchsuchen können
2. ein Element **Stream** für das Live-Erlebnis hinzuzufügen

:::tip
Fügen Sie in der Navigation Ihrer Website einen Link „Neueste Predigt“ hinzu, der auf `/sermons/latest` zeigt. Er öffnet immer Ihre neueste Predigt, sodass Sie ihn nie aktualisieren müssen. Siehe [Link zur neuesten Predigt](../sermons/managing-sermons.md#linking-to-the-latest-sermon).
:::

## Schritt 6: Mobiler Zugriff {#step-6-mobile-access}

Mitglieder können von jedem Gerät aus auf Predigten und Live-Gottesdienste zugreifen.

1. Mitglieder können Predigten auf [B1.church und in der B1-App](../../b1-church/content/sermons.md) ansehen
2. Livestreaming mit Chat funktioniert auf Smartphones und Computern gleichermaßen

:::info
Die Live-Chat-Funktion ermöglicht es Ihrer Online-Gemeinde, in Echtzeit mitzuwirken – fast so, als wäre sie im Raum.
:::

## Geschafft! {#youre-done}

Ihre Predigtbibliothek ist online und Ihr Livestream ist eingerichtet. Mitglieder können jederzeit vergangene Predigten nachholen und von überall an Live-Gottesdiensten teilnehmen. Fügen Sie jede neue Predigt mit **Predigt hinzufügen** (oder einem weiteren **Massenimport**) hinzu, nachdem sie auf YouTube oder Vimeo veröffentlicht wurde.

## Verwandte Artikel {#related-articles}

- [Playlists](../sermons/playlists.md) — Predigten in Serien ordnen
- [Massenimport](../sermons/bulk-import.md) — Import von YouTube oder Vimeo
- [Predigten verwalten](../sermons/managing-sermons.md) — einzelne Predigten hinzufügen und bearbeiten
- [Livestreaming](../sermons/live-streaming.md) — Live-Gottesdienste konfigurieren
- [Stream-Einstellungen](../sermons/stream-settings.md) — Chat, Inhalts-Reiter und die Streamseite
- [Podcast-Feed](../sermons/podcast-feed.md) — der automatische RSS-Feed für Podcast-Apps
- [Predigten (Mitglieder)](../../b1-church/content/sermons.md) — Predigt-Erlebnis für Mitglieder
- [Livestreaming (Mitglieder)](../../b1-church/content/live-streaming.md) — Livestream-Erlebnis für Mitglieder

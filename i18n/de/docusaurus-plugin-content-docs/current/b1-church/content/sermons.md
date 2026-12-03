---
title: "Predigten auf deiner B1.church-Website durchsuchen"
sidebar_label: "Predigten"
description: "Durchsuche und sieh dir aufgezeichnete Predigten aus der Predigtbibliothek deiner Gemeinde auf der B1.church-Website an, gruppiert nach Serien oder Playlists. Keine Anmeldung nötig."
---

# Predigten

<div class="article-intro">

Auf der Seite Predigten kannst du aufgezeichnete Predigten deiner Gemeinde durchsuchen und ansehen. Die Predigtbibliothek deiner Gemeinde wird mit dem Erscheinungsbild und Layout angezeigt, die deine Gemeinde eingerichtet hat, sodass Aussehen und Gefühl zum Branding deiner Gemeinde passen.

</div>

<div class="prereqs">
<h4>Bevor du beginnst</h4>

- Zum Ansehen von Predigten ist keine Anmeldung erforderlich. Die Seite Predigten ist öffentlich zugänglich.
- Deine Gemeinde muss Predigtinhalte über ihr Administratorportal hinzugefügt haben.

</div>

## Predigten auf der Website durchsuchen {#browsing-sermons-on-the-website}

1. Rufe die Seite **Predigten** über die Navigation der Website deiner Gemeinde auf.
2. Die Seite öffnet sich bei **Playlists**: eine Karte für jede Predigtserie deiner Gemeinde, mit Bild und Titel.
3. Klicke auf eine Playlist, um die darin enthaltenen Predigten zu sehen, jede mit Bild und Titel.
4. Klicke auf eine Predigt, um sie direkt auf der Seite abzuspielen (eine Predigt ohne Videolink öffnet ihre Details ohne Player).

Die Schaltflächen über der Liste (**Playlists**, dann der Name der Playlist, dann der Titel der Predigt) führen dich jeweils einen Schritt zurück. Deine Gemeinde kann für ihre Predigtseite andere Layouts wählen – ein Raster oder eine Liste der Predigten oder die neueste Predigt oben hervorgehoben – mit einer Schaltfläche **Zurück**, nachdem du eine abgespielt hast. Predigten können als Video auf Plattformen wie YouTube, Vimeo oder Facebook gehostet sein.

Jede Predigt hat außerdem eine eigene Seite unter `/sermons/`, gefolgt von der ID der Predigt. Du kannst sie teilen oder als Lesezeichen speichern. Sie zeigt das Video (bzw. einen Audioplayer bei einer reinen Audio-Predigt), den Namen der Serie, den Titel, das Datum und die Beschreibung. Unterhalb des Players sendet **Teilen** die Adresse der Seite ("Link in die Zwischenablage kopiert", falls dein Gerät nicht teilen kann), und eine Predigt mit einer **Audiodatei-URL** zeigt außerdem **Audio herunterladen**, das die Audiodatei mit einem Klick unter dem Titel der Predigt speichert, auch wenn das Audio bei deinem Podcast-Dienst liegt statt in B1 hochgeladen zu sein.

Um immer die neueste Predigt zu erreichen, verwende `/sermons/latest` auf der Website deiner Gemeinde (zum Beispiel `https://yourchurch.b1.church/sermons/latest`). Es öffnet die Seite der Predigt mit dem neuesten Veröffentlichungsdatum, sodass derselbe Link jede Woche aktuell bleibt. Hat deine Gemeinde noch keine Predigten, öffnet sich stattdessen die Seite Predigten.

Eine Predigt ohne eigenes Bild zeigt stattdessen das Bild ihrer Serie (Playlist), und zwar auf ihrer Seite, in Link-Vorschauen beim Teilen der Seite und im Mitgliederportal.

:::info Podcast-Feed
Die Predigten deiner Gemeinde werden außerdem als Podcast-Feed (RSS) veröffentlicht. Podcast-Apps und Feed-Reader können ihn von jeder Predigtseite aus finden. Mitarbeitende richten ihn unter [Podcast-Feed](../../b1-admin/sermons/podcast-feed.md) ein.
:::

## Predigten im Mitgliederportal {#sermons-in-the-member-portal}

Der Bildschirm **Predigten** im Mitgliederportal (`/mobile/sermons`) ist als eine Seite mit mehreren Abschnitten aufgebaut:

- **Neueste ansehen** oben öffnet die neueste Predigt. Während deine Gemeinde live ist, wird daraus **Live ansehen**, und es öffnet den [Live-Stream](./live-streaming.md).
- **Neueste** -- die neueste Predigt mit Bild, Serie, Datum und Länge.
- **Live** -- wird angezeigt, wenn ein Stream läuft oder innerhalb der nächsten 24 Stunden beginnt, mit der nächsten Gottesdienstzeit. Tippe darauf, um den Stream zu öffnen.
- **Live**-Zeilen zeigen die Beschreibung der Gottesdienst-Predigt mit einem roten Abzeichen **Live**, während sie läuft, sonst "Nächster Gottesdienst ·" und die Zeit.
- **Kürzlich** -- die nächsten drei Predigten. Tippe auf **Alle Predigten**, um jede Predigt zu sehen, nach Jahr zu filtern (über die Jahres-Schaltflächen, sichtbar bei mehr als einem Jahr; **Alle** hebt den Filter auf) oder Titel und Beschreibungen aller Jahre zu durchsuchen ("Keine Predigten entsprechen deiner Suche.", wenn nichts passt).
- **Serien** -- die drei neuesten Serien deiner Gemeinde mit der Anzahl der Predigten in jeder Serie. Tippe auf **Alle Serien** für die vollständige Liste oder auf eine Serie, um sie zu öffnen: Die Seite der Serie zeigt, wie viele Predigten sie hat, und listet ihre Predigten mit der neuesten zuerst auf, sodass die neueste oben steht. **Von vorn abspielen** öffnet die erste (älteste) Predigt der Serie, damit du eine Lehrreihe weiterhin der Reihe nach verfolgen kannst.

Tippe auf eine Predigt, um sie zu öffnen. Der Serienname unter dem Titel ist ein Link zur Serie. Tippe auf das Bild oder **Predigt ansehen**, um sie abzuspielen, auf **Teilen**, um den eigenen Link des Videos zu senden (bzw. die Adresse der Seite bei einer reinen Audio-Predigt – "Link in die Zwischenablage kopiert", falls dein Gerät nicht teilen kann), oder auf **Link öffnen**, um das Video auf seiner eigenen Seite zu öffnen (deaktiviert, wenn kein Videolink vorhanden ist). Eine Predigt mit einer **Audiodatei-URL** zeigt außerdem **Anhören**, was das Audio direkt in der App abspielt, und **Audio herunterladen**, was die Folge auf dein Telefon speichert; reine Audio-Predigten sind in den Predigtlisten mit **Audio** gekennzeichnet. Wenn deine Gemeinde ihre Predigten als Podcast veröffentlicht, kann ein Administrator die Folgen über den [Massenimport](../../b1-admin/sermons/bulk-import.md#importing-podcast-episodes) als Audio-Predigten übernehmen, sodass der Podcast direkt im Reiter Predigten abgespielt wird. Das Abspielen des Videos stoppt das Audio und umgekehrt. Darunter stehen ein Abschnitt **Info** mit der Beschreibung und eine Liste **In dieser Serie** mit bis zu drei weiteren Predigten der Serie und einem Link **Alle in der Serie**.

:::tip
Wenn du eine Live-Übertragung statt einer aufgezeichneten Predigt suchst, sieh stattdessen auf der Seite [Live-Streaming](./live-streaming.md) nach.
:::

## Verfügbarkeit {#availability}

Die Seite Predigten ist verfügbar, wenn deine Gemeinde über ihr Administratorportal Predigtinhalte hinzugefügt hat. Wenn du in der Navigation deiner Gemeinde keinen Link **Predigten** siehst, ist diese Funktion möglicherweise noch nicht eingerichtet. Wende dich für weitere Informationen an deinen Gemeindeadministrator.

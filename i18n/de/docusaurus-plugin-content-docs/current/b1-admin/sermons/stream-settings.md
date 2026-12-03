---
title: "Stream-Einstellungen"
description: "Wählen Sie die Inhaltsreiter, die neben Ihrem Livestream in B1 Admin erscheinen: die integrierten Reiter Chat und Gebet sowie Reiter mit externer URL, mit Symbolen, Reihenfolge und Löschen."
---

# Stream-Einstellungen

<div class="article-intro">

Auf der Seite Stream-Einstellungen legen Sie die **Inhaltsreiter** fest, die neben dem Video auf der Livestream-Seite Ihrer Gemeinde erscheinen. Damit schalten Sie die integrierten Reiter **Chat** und **Gebet** ein und fügen Reiter mit **Externer URL** hinzu, die Zuschauer zu einem Gemeindebrief, Predigtnotizen, einer Gebeseite oder einem anderen Link führen. Die Reiter erscheinen für Zuschauer in der Reihenfolge, die Sie hier festlegen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Gottesdienste bearbeiten** im Abschnitt **Inhalt** Ihrer Rolle. Falls Sie keinen Zugriff haben, lesen Sie [Rollen und Berechtigungen](../settings/roles-permissions.md).
- Halten Sie die Webadressen für alle Links bereit, die neben dem Stream angezeigt werden sollen.

</div>

## Die Stream-Einstellungen öffnen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Predigten** auf und klicken Sie auf **Einstellungen**. Sie können auch direkt **/sermons/settings** aufrufen.
2. Die Seite trägt den Titel **Stream-Einstellungen** („Wählen Sie die Reiter, die neben Ihrem Livestream angezeigt werden“) und enthält einen Kasten **Inhaltsreiter**, der Ihre Reiter in der Reihenfolge auflistet, in der Zuschauer sie sehen. Jede Zeile zeigt das Symbol und den **Reitertext**; der Name eines Reiters mit externer URL ist ein Link, der seine Adresse in einem neuen Browser-Tab öffnet, damit Sie sie prüfen können.
3. Fahren Sie mit der Maus über eine Zeile, um die Schaltflächen **Nach oben verschieben**, **Nach unten verschieben** und **Bearbeiten** einzublenden.

Haben Sie noch keine Reiter hinzugefügt, ist die Liste leer, und die Streaming-Seite zeigt nur das Video und die Gottesdienstzeiten.

## Reitertypen

Jeder Reiter hat einen **Linktyp**:

- **Externe URL** -- Öffnet eine Webadresse, die Sie eingeben. Der Dialog erklärt „External URL will open in a new tab“, sodass Zuschauer den Stream geöffnet lassen, während sie den Link ansehen. Dies ist die Standardeinstellung für einen neuen Reiter.
- **Chat** -- Der integrierte Live-Chat. Der Chat öffnet und schließt sich rund um jeden Gottesdienst gemäß den Einstellungen **Chat aktivieren – Minuten vorher** und **Chat aktivieren – Minuten nachher** des Gottesdienstes unter [Livestream-Zeiten](./live-streaming.md#configuring-chat-and-video-settings). Hosts mit der Berechtigung **Host-Chat** erhalten außerdem einen privaten Reiter **Host-Chat**; siehe [Streaming-Hosts hinzufügen](./live-streaming.md#adding-streaming-hosts).
- **Gebet** -- Die integrierte Funktion für Gebetsanliegen.

Chat- und Gebetsreiter brauchen keine URL; eine Adresse, die Sie dafür eingeben, wird beim Speichern gelöscht.

## Einen Reiter hinzufügen

1. Klicken Sie im Kasten **Inhaltsreiter** auf **Hinzufügen**. Der Dialog **Neuen Reiter erstellen** öffnet sich („Seitenleistenreiter für den Stream konfigurieren“).
2. Geben Sie unter **Reiteranzeige** im Feld **Reitertext** die Bezeichnung ein, die Zuschauer sehen (zum Beispiel „Gemeindebrief“ oder „Chat“). Klicken Sie auf das Feld **Symbol**, um die Symbolauswahl zu öffnen, und wählen Sie ein Symbol; ein neuer Reiter beginnt mit dem Link-Symbol.
3. Wählen Sie unter **Linkkonfiguration** den **Linktyp**: **Externe URL**, **Chat** oder **Gebet**.
4. Bei einem Reiter mit **Externer URL** geben Sie die vollständige Adresse (etwa `https://example.com`) in das Feld **Externe URL** ein, das dann erscheint.
5. Klicken Sie auf **Reiter speichern**. Die Schaltfläche zeigt **Wird gespeichert ...**, während der Reiter gespeichert wird; danach schließt sich der Dialog, und der neue Reiter erscheint am Ende der Liste.

Lassen Sie **Reitertext** leer, zeigt der Dialog „Bitte geben Sie einen gültigen Text ein“; ein Reiter mit externer URL ohne Adresse zeigt „Geben Sie eine gültige URL ein“. Klicken Sie auf **Abbrechen** (oder auf das Schließen-Symbol in der Ecke), um ohne Speichern zu gehen.

:::tip
Geben Sie jedem Reiter eine kurze, klare Bezeichnung. Auf schmalen Bildschirmen hat die Seitenleiste des Streams wenig Platz, daher funktionieren ein oder zwei Wörter („Notizen“, „Geben“, „Chat“) am besten.
:::

## Einen Reiter bearbeiten

1. Fahren Sie mit der Maus über den Reiter und klicken Sie auf **Bearbeiten** (den Stift). Der Dialog **Reiter bearbeiten** öffnet sich mit den aktuellen Einstellungen des Reiters.
2. Ändern Sie bei Bedarf **Reitertext**, **Symbol**, **Linktyp** oder **Externe URL**.
3. Klicken Sie auf **Reiter speichern**.

## Reiter neu anordnen

Zuschauer sehen die Reiter in der Reihenfolge der Liste. Fahren Sie mit der Maus über einen Reiter und klicken Sie auf **Nach oben verschieben** oder **Nach unten verschieben**, um seine Position zu ändern. Die neue Reihenfolge wird sofort gespeichert; es gibt keine eigene Schaltfläche Speichern. Der erste Reiter hat keinen Pfeil **Nach oben verschieben**, und der letzte Reiter hat keinen Pfeil **Nach unten verschieben**.

## Einen Reiter löschen

1. Fahren Sie mit der Maus über den Reiter und klicken Sie auf **Bearbeiten**.
2. Klicken Sie unten links im Dialog auf **Löschen**. Das Fenster **Reiter löschen** fragt „Are you sure you want to delete this tab? This action cannot be undone.“
3. Klicken Sie zur Bestätigung auf **Löschen** (die Schaltfläche zeigt **Wird gelöscht ...**, während der Vorgang läuft), oder auf **Abbrechen**, um den Reiter zu behalten.

:::info
Das Löschen eines Reiters Chat oder Gebet entfernt ihn nur aus der Seitenleiste; es löscht keinen Chatverlauf und ändert keine Chat-Einstellungen eines Gottesdienstes. Sie können den Reiter jederzeit erneut hinzufügen.
:::

## Das Ergebnis prüfen

Öffnen Sie **Livestream-Zeiten** und klicken Sie auf **Ihren Stream ansehen**, um Ihre öffentliche Streaming-Seite (`https://yourchurch.b1.church/stream`) in einem neuen Browser-Tab zu öffnen. Ihre Reiter erscheinen neben dem Player in der von Ihnen festgelegten Reihenfolge. Der Bildschirm **Stream** der Mitglieder-App listet dieselben Reiter unter dem Player auf. Was Zuschauer sehen, beschreibt [Livestreaming (Mitglieder)](../../b1-church/content/live-streaming.md).

## Verwandte Artikel

- [Livestreaming](./live-streaming.md) -- Gottesdienste planen sowie Chat- und Frühstartzeiten festlegen
- [Predigten verwalten](./managing-sermons.md) -- Die Predigten und dauerhaften Live-URLs hinzufügen, die Ihre Gottesdienste abspielen
- [Erscheinungsbild](../website/appearance.md) -- Die Farben und das Logo, die Ihre Streaming-Seite verwendet
- [Rollen und Berechtigungen](../settings/roles-permissions.md) -- **Gottesdienste bearbeiten** und **Host-Chat** vergeben

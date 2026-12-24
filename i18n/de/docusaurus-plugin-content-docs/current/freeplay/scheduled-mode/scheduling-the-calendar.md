---
title: "Den Kalender planen"
description: "Fügen Sie in FreePlay Admin Kalender hinzu, koppeln Sie Bildschirme mit ihnen und planen Sie wöchentliche oder einmalige Ereignisse, die Playlists, Gottesdienstpläne oder Anbieterordner abspielen, mit einer Standardschleife zwischen den Ereignissen."
---

# Den Kalender planen

<div class="article-intro">

Die Seite **Calendars** in FreePlay Admin legt fest, was Ihre Bildschirme wann abspielen. Jeder Kalender ist ein wöchentlicher Zeitplan, meist für einen Ort wie die Lobby oder den Kinderbereich, und jeder Bildschirm, der mit ihm gekoppelt ist, spielt, was darin eingeplant ist. Fügen Sie ein Ereignis für eine Playlist, einen Gottesdienstplan oder einen Anbieterordner hinzu und legen Sie fest, ob es sich wöchentlich wiederholt oder nur einmal abgespielt wird. Zwischen den Ereignissen läuft die Standardschleife des Kalenders.

</div>

## Schulungsvideo

<YouTube id="DwXM9T9q3OU" title="Scheduling the Calendar in FreePlay" next="Setting Up FreePlay on Your TV" nextUrl="/docs/freeplay/getting-started" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Melden Sie sich bei FreePlay Admin unter [admin.freeplay.church](https://admin.freeplay.church) an
- [Erstellen Sie eine Playlist](./building-playlists.md) oder richten Sie in B1 Admin einen Planungstyp ein

</div>

## Einen Kalender hinzufügen

1. Gehen Sie zu **Calendars**.
2. Falls Sie noch keinen Kalender haben, klicken Sie auf **Add calendar**. Andernfalls klicken Sie auf den Reiter **Add calendar** am Ende der Kalenderreiter.
3. Geben Sie einen **Name** ein, meist einen Ort wie „Lobby“ oder „Kids Wing“.
4. Wählen Sie eine **Default loop**-Playlist oder belassen Sie es bei **None — screens go dark**. Die Standardschleife läuft immer dann, wenn nichts geplant ist.
5. Klicken Sie auf **Add calendar**.

Sie können einen Kalender auch hinzufügen, während Sie einen Bildschirm koppeln oder bearbeiten, indem Sie im Feld **Calendar** **＋ New calendar…** wählen, oder indem Sie **Add calendar** in der Befehlspalette (**Strg+K** oder **⌘K**) auswählen.

:::info
Kalender hießen früher **screen groups** und wurden in einer Ansicht **Groups** auf der Seite **Screens** verwaltet. Jede Gruppe ist jetzt ein Kalender auf der Seite **Calendars** mit denselben Bildschirmen, demselben Zeitplan und derselben Standardschleife. Alte Links zum Kalender oder zur Gruppenansicht öffnen die Seite **Calendars**.
:::

## Einen Kalender lesen

1. Gehen Sie zu **Calendars**.
2. Wählen Sie einen Kalender aus den Reitern oben.
3. Unter den Reitern zeigt eine Zusammenfassung:
   - **Screens on this calendar** – Jeder Bildschirm, der damit gekoppelt ist. Klicken Sie auf einen, um ihn zu öffnen. Gibt es keinen, klicken Sie auf **Pair a screen**, um das Kopplungsformular mit diesem bereits gewählten Kalender zu öffnen
   - **Between events** – **Plays** gefolgt vom Namen der Standardschleife oder **Screens go dark**. Klicken Sie auf **Change** oder **Set a default loop**, um eine auszuwählen
   - **Sync screens** – wird angezeigt, wenn Bildschirme am Kalender hängen. Siehe [Wie Bildschirme Änderungen übernehmen](#how-screens-pick-up-changes)
   - **Settings** – Kalender umbenennen, seine Standardschleife ändern oder ihn löschen
4. Die Wochenansicht läuft von Montag bis Sonntag in halbstündigen Zeilen, von 6 bis 22 Uhr. Beginnt ein Ereignis früher oder endet es später, wächst das Raster, um es anzuzeigen. Eine rote Linie markiert die aktuelle Uhrzeit, und die heutige Spalte ist hervorgehoben.
5. Mit den Pfeilen wechseln Sie zur vorherigen oder nächsten Woche, oder Sie klicken auf **Today**, um zur aktuellen Woche zurückzukehren.

Der Untertitel der Seite zeigt die für den Kalender verwendete Zeitzone. Ereignisse folgen der Zeitzone Ihrer Gemeinde, die Sie in B1 Admin unter [Church Information](../../b1-admin/settings/church-settings.md#time-zone) festlegen. Hat Ihre Gemeinde keine Zeitzone eingestellt, verwendet FreePlay die Zeitzone Ihres Campus. Kalender und Fernseher nutzen dieselbe Zeitzone, sodass ein Block, der um 9:00 Uhr im Kalender liegt, auf dem Bildschirm um 9:00 Uhr abgespielt wird, selbst wenn Ihr Computer auf eine andere Zeitzone eingestellt ist.

Ereignisse sind nach Typ farblich gekennzeichnet. Eine Legende erklärt die Farben:

- **Default loop** – Schraffierter Hintergrund, der hinter allem angezeigt wird, wenn der Kalender eine Standardschleife hat
- **Playlist**
- **Service plan**
- **Provider folder**

Jeder Block zeigt seinen Namen; höhere Blöcke zeigen außerdem die Uhrzeiten, ob sie sich wiederholen (**weekly** oder **once**) und was passiert, wenn der Inhalt früher endet. Anbieterordner zeigen den Namen des Ordners.

## Ein Ereignis hinzufügen

Es gibt drei Möglichkeiten, ein neues Ereignis zu beginnen:

- Klicken Sie auf eine freie Stelle im Kalender. Das Formular öffnet sich mit diesem Tag und dieser halben Stunde als **Start** und einem **End** eine Stunde später.
- Klicken Sie im Kopfbereich auf **Add event**. Das Formular öffnet sich für heute, von 9:00 bis 10:00 Uhr.
- Wählen Sie **Add calendar event** in der Befehlspalette (**Strg+K** oder **⌘K**).

Der Titel des Formulars nennt den Kalender, zum Beispiel **Add event · Lobby**. Zu Beginn ist die erste Playlist ausgewählt, der Wochentag des angeklickten Tags aktiviert und **Loop until the end time** eingestellt.

Füllen Sie dann das Formular aus:

1. **Play** – Wählen Sie, was abgespielt wird:
   - **Playlists** – Jede Playlist, die Sie erstellt haben
   - **Service plans** – Ein Planungstyp aus B1 Admin, markiert mit **(current plan)**. Der Bildschirm spielt den Plan dieser Woche für den Planungstyp ab, einschließlich GO! Curriculum-Lektionen (auch angepasster), die den Go-Login des Dienstbereichs des Planungstyps verwenden
   - **Provider folder…** – Öffnet **Choose a provider folder**. Blättern Sie zu einem Ordner und klicken Sie auf **Use this folder**. Um später einen anderen Ordner zu wählen, klicken Sie auf **Change**
2. **Repeats every week on** – Wählen Sie die Wochentage, an denen dieses Ereignis abgespielt wird. Für ein einzelnes Datum aktivieren Sie stattdessen **One time only** (die Überschrift ändert sich zu **Happens once**) und wählen das **Date**.
3. **Start** und **End** – Die Zeiten, zu denen das Ereignis beginnt und endet, in 5-Minuten-Schritten. Liegt die Endzeit vor der Startzeit, läuft das Ereignis über Mitternacht in den nächsten Tag, und das Formular zeigt **Runs past midnight into the next day.** an.
4. **How it plays** – Wie Folien weiterschalten und was geschieht, wenn der Inhalt endet:
   - **Loop until the end time** – Beginnt von vorne. Gut für Beschilderungsschleifen, Ankündigungen und Countdowns
   - **Teacher paced** – Folien warten auf die Fernbedienung des Lehrers. Die Lektion bleibt über die Endzeit hinaus bestehen, bis die letzte Folie durch ist
   - **Play once, then go back to the default loop**
5. Bei sich wiederholenden Ereignissen legen Sie **Starts** auf das erste Datum fest. Unter **Ends** wählen Sie **Never** oder **On date** und geben ein **End date** ein.
6. Klicken Sie auf **Save**.

:::info
**Teacher paced** hat die ältere Option „hold the last slide“ ersetzt. Ereignisse, die mit dieser Option gespeichert wurden, werden jetzt als Teacher paced abgespielt.
:::

Fehlt etwas, teilt Ihnen das Formular mit, was zu korrigieren ist, zum Beispiel **Pick at least one day, or turn on One time only.** oder **End time can't be the same as start time.**

## Ein Ereignis bearbeiten oder löschen

1. Klicken Sie auf den Block des Ereignisses im Kalender. Das Formular **Edit event** öffnet sich.
2. Ändern Sie ein beliebiges Feld und klicken Sie auf **Save**, oder klicken Sie auf **Delete**, um das Ereignis zu entfernen.
3. Bei einem sich wiederholenden Ereignis fragt FreePlay Admin, ob Sie es löschen oder ändern möchten, was abgespielt wird, seine Zeiten oder wie es abgespielt wird, und zwar für **This week only** oder **Every week**. Änderungen an seinen Tagen oder Daten gelten immer für das gesamte Ereignis.

## Überlappende Ereignisse

Überlappen sich zwei Ereignisse, zeigt das Formular eine Warnung: **Overlaps another event. The one that starts later wins.** Während das spätere Ereignis läuft, spielen die Bildschirme es ab. Ist es vorbei und läuft das frühere Ereignis noch, kehren die Bildschirme dorthin zurück.

## Einen Kalender umbenennen oder löschen

1. Wählen Sie den Reiter des Kalenders und klicken Sie auf **Settings**. Der Dialog **Calendar settings** öffnet sich.
2. Ändern Sie den **Name** oder die **Default loop** und klicken Sie auf **Save**.
3. Um den Kalender zu entfernen, klicken Sie auf **Delete** und bestätigen Sie.

:::warning
Beim Löschen eines Kalenders werden auch seine Ereignisse gelöscht. Bildschirme, die daran gekoppelt sind, bleiben dunkel, bis Sie sie in einen anderen Kalender verschieben. Die Bestätigung nennt, wie viele Bildschirme ihm folgen.
:::

Um einen Bildschirm in einen anderen Kalender zu verschieben, bearbeiten Sie den Bildschirm. Siehe [Einen Bildschirm bearbeiten](./managing-screens.md#editing-a-screen).

## Wie Bildschirme Änderungen übernehmen {#how-screens-pick-up-changes}

Gekoppelte Bildschirme laden alles herunter, was für die nächsten 7 Tage geplant ist. Sie prüfen etwa alle 5 Minuten in FreePlay Admin auf Änderungen an Kalendern, Playlists und Plänen. Inhalte verbundener Drittanbieter werden aktualisiert, wenn FreePlay startet oder aufwacht, alle 15 Minuten, während ein geplanter Anbieterordner abgespielt wird (etwa ein Dropbox- oder Google-Drive-Ordner für Beschilderung), und alle 4 Stunden, wenn es untätig ist oder Playlists oder Pläne abspielt.

Um neue Inhalte von Anbietern früher abzurufen, klicken Sie im Kalender auf **Sync screens**. Jeder Bildschirm daran prüft innerhalb von 5 Minuten auf neue Inhalte. Um einen einzelnen Bildschirm zu synchronisieren, klicken Sie auf seiner Seite auf **Sync now**. Nach der Bearbeitung des Kalenders müssen Sie den Fernseher nicht anfassen. Um zu sehen, wann ein Bildschirm alles Nötige hat, prüfen Sie **Ready through** auf der [Seite Screens](./managing-screens.md).

## Verwandte Artikel

- **[Playlists erstellen](./building-playlists.md)** – Erstellen Sie die Playlists, die Sie planen
- **[Einen Bildschirm koppeln](./pairing-a-screen.md)** – Koppeln Sie einen Fernseher mit einem Kalender
- **[Geplante Wiedergabe auf dem Fernseher](./scheduled-playback.md)** – Wie lehrergesteuerte Lektionen und die Fernbedienung auf dem Fernseher funktionieren
- **[Bildschirme verwalten](./managing-screens.md)** – Einen Bildschirm in einen anderen Kalender verschieben und seine Downloads prüfen
- **[Nur einen Teil jeder Lektion behalten](/docs/b1-admin/serving/scheduling-lessons#keeping-only-part-of-every-lesson)** – Jede geplante Lektion eines Planungstyps auf die Teile kürzen, die Ihr Raum abspielt

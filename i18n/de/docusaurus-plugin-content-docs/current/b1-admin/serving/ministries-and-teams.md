---
title: "Dienstbereiche, Teams und Planarten"
description: "Richten Sie den Bereich Dienst in B1 Admin ein: Dienstbereiche anlegen, Dienstteams und Leitende hinzufügen, Planarten erstellen und bearbeiten sowie Inhaltsanbieter verknüpfen, bevor Sie Ihren ersten Plan erstellen."
---

# Dienstbereiche, Teams und Planarten

<div class="article-intro">

Alles im Bereich Dienst baut auf drei Bausteinen auf. Ein **Dienstbereich** ist eine Abteilung wie Lobpreis oder Kinder; er besitzt seine Planarten, Teams und Inhaltsanbieter. Ein **Dienstteam** ist eine Gruppe von Ehrenamtlichen innerhalb eines Dienstbereichs, aus der Positionen besetzt werden können. Eine **Planart** ist eine wiederkehrende Form eines Gottesdienstes innerhalb eines Dienstbereichs, etwa „Sonntag 9 Uhr“ oder „Grundschule“, und enthält die Pläne selbst. Richten Sie diese einmal ein, und jeder wöchentliche Plan baut darauf auf.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Fügen Sie Ihre Ehrenamtlichen dem [Personenverzeichnis](../people/adding-people.md) hinzu
- Um Dienstbereiche und Teams anzulegen, benötigen Sie die Berechtigung **Gruppen bearbeiten** (siehe [Rollen und Berechtigungen](../settings/roles-permissions.md)); Dienstbereiche und Teams sind im Hintergrund Gruppen
- Um Planarten anzulegen, benötigen Sie entweder die Berechtigung **Pläne bearbeiten** oder die Leitung des Dienstbereichs übernehmen

</div>

## Die Seite Dienst

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin), klappen Sie **Dienst** auf und klicken Sie auf **Pläne**. Die Seite ist nach Dienstbereichen gegliedert:

- Ihre Dienstbereiche erscheinen als Reiter oben. Klicken Sie auf einen Reiter, um in diesem Dienstbereich zu arbeiten; sein Name wird zum Seitentitel.
- Sind Sie Administrator, bestimmt der Umschalter **Meine** / **Alle**, welche Reiter Sie sehen. **Meine** zeigt die Dienstbereiche, denen Sie angehören, sowie jeden Dienstbereich ohne Mitglieder; **Alle** zeigt jeden Dienstbereich. Wählen Sie einen Dienstbereich, dem Sie nicht angehören, und wechseln Sie zurück zu **Meine**, zeigt die Seite: *„Ihre Dienstbereiche sind ausgeblendet, weil Sie kein Mitglied sind. Wählen Sie oben „Alle“, um sie zu sehen.“*
- Hat Ihre Gemeinde mehr als sechs Dienstbereiche, erscheint ein Feld **Dienstbereich suchen**, mit dem Sie die Reiter nach Namen filtern können.
- Der gewählte Dienstbereich zeigt drei Karten: **Planarten** und **Dienstteams** nebeneinander sowie **Inhaltsanbieter** darunter. Die Karte **Inhaltsanbieter** wird nur Personen mit der Berechtigung **Pläne bearbeiten** angezeigt.

Mitarbeitende, die keine Administratoren sind, sehen nur die Dienstbereiche, denen sie angehören. Leitende eines Dienstbereichs können dafür Planarten und Pläne anlegen und das Dienstteam verwalten, ohne die Berechtigung **Pläne bearbeiten** zu haben. Andere Mitglieder können die Pläne ansehen, aber nicht ändern.

## Einen Dienstbereich anlegen

1. Klicken Sie auf der Seite Dienst oben rechts auf **Dienstbereich hinzufügen**. Das Formular **Neuer Dienstbereich** öffnet sich unter den Reitern.
2. Geben Sie einen **Namen** ein (zum Beispiel „Lobpreis“ oder „Kinderdienst“).
3. Klicken Sie auf **Hinzufügen**.

Sie werden dem neuen Dienstbereich automatisch als Mitglied hinzugefügt, sodass er sofort unter **Meine** erscheint. Die Schaltfläche **Dienstbereich hinzufügen** wird nur Personen mit der Berechtigung **Gruppen bearbeiten** angezeigt.

### Einen Dienstbereich und seine Leitenden bearbeiten

Klicken Sie oben auf der Seite Dienst auf **Dienstbereich bearbeiten**, um die Gruppenseite des Dienstbereichs zu öffnen. Ein Dienstbereich ist eine Gruppe mit dem Schlagwort *Dienstbereich*, daher verwalten Sie ihn wie jede andere Gruppe:

- Fügen Sie unter **Mitglieder** die Mitarbeitenden und Ehrenamtlichen hinzu oder entfernen Sie sie (siehe [Gruppenmitglieder](../groups/group-members.md)). Mitglieder eines Dienstbereichs können dessen Pläne in B1 Admin ansehen, und seine Leitenden können sie bearbeiten. Personen können sich auf B1.church nicht selbst einem Dienstbereich anschließen, unabhängig von der Einstellung **Enrollment**.
- Klicken Sie neben einem Mitglied auf den Stern (**Zu Leitung machen**), um es als Leitung zu kennzeichnen. Die Leitenden eines Dienstbereichs werden von B1 benachrichtigt, wenn ein Ehrenamtlicher eine Zuweisung annimmt oder ablehnt, wenn eine geplante Lektion nicht wie erwartet gekürzt werden konnte, und wenn [Warnungen zu fehlender Besetzung](./plans.md#leader-gap-alerts) versendet werden. Ein Schritt [Bestätigung der Dienstzuweisung](./workflows.md#serving-assignment-confirmations) ohne voreingestellte zugewiesene Person greift ebenfalls auf die Leitung des Dienstbereichs zurück.
- Verwenden Sie die Schaltfläche **Bearbeiten** der Gruppe, um den Dienstbereich umzubenennen oder zu löschen.

## Dienstteams anlegen {#creating-serving-teams}

Dienstteams sind die Pools von Ehrenamtlichen, aus denen Positionen besetzt werden. Ein Team gehört zu einem Dienstbereich.

1. Wählen Sie auf der Seite Dienst den Reiter des Dienstbereichs.
2. Klicken Sie in der Karte **Dienstteams** auf **Dienstteam erstellen** (oder auf **Neues Dienstteam**, sobald der Dienstbereich mindestens ein Team hat). Das Formular **Neues Team** öffnet sich.
3. Geben Sie einen **Namen** ein (zum Beispiel „Gesang“, „Ton & Medien“ oder „Begrüßung“) und klicken Sie auf **Hinzufügen**.

Die Karte listet jedes Team mit der Anzahl seiner **Mitglieder** auf. Klicken Sie auf den Namen eines Teams, um es zu öffnen. Die Seite eines Teams zeigt zwei Dinge:

- **Mitglieder** -- Suchen Sie nach Personen und fügen Sie sie hinzu, entfernen Sie sie oder kennzeichnen Sie sie mit dem Stern (**Zu Leitung machen**) als Leitende. Siehe [Gruppenmitglieder](../groups/group-members.md).
- **Sperrtermine** -- die Termine, an denen Mitglieder angegeben haben, dass sie nicht dienen können, mit **Sperrtermin hinzufügen**, damit Mitarbeitende einen Termin im Namen einer ehrenamtlich tätigen Person erfassen können. Siehe [Sperrtermine](./plans.md#block-out-dates).

Wenn Sie einem Plan eine Position hinzufügen, wählen Sie eines dieser Teams als deren **Ehrenamtsgruppe**. Nur die Mitglieder dieses Teams werden im Dialog **Position besetzen** angeboten und von **Automatisch zuweisen** verwendet. Halten Sie die Teams daher klein und genau (eines für Sängerinnen und Sänger, eines für Ton und so weiter), statt ein großes Team „Lobpreis“.

:::tip
Ein Team kann von Positionen in jeder Planart seines Dienstbereichs genutzt werden. Sie brauchen also nur ein Team „Ton & Medien“, selbst wenn Sie eine Planart für 9 Uhr und eine für 11 Uhr betreiben.
:::

## Eine Planart anlegen

Eine Planart fasst die Pläne eines wiederkehrenden Gottesdienstes zusammen. Erinnerungen, Warnungen für Leitende, Vorlagen, zugeordnete Gruppen, der Feed für digitale Beschilderung und das Kürzen von Lektionen werden alle je Planart festgelegt.

1. Wählen Sie auf der Seite Dienst den Reiter des Dienstbereichs.
2. Klicken Sie in der Karte **Planarten** auf **Planart erstellen** (oder auf **Planart hinzufügen**, sobald eine vorhanden ist). Der Dialog **Planart hinzufügen** öffnet sich.
3. Geben Sie den **Namen der Planart** ein – den Namen des Gottesdienstes, etwa „Sonntagmorgen“, „Mittwochsjugend“ oder „Grundschule“.
4. Klicken Sie auf **Speichern**.

Die Planart erscheint nun in der Karte mit zwei Links: **Übersicht** öffnet das Raster der [Übersicht der Pläne](./plans-overview.md) dafür, und **Bearbeiten** öffnet den Dialog erneut. Klicken Sie auf den Namen der Planart, um ihre Seite zu öffnen.

### Die Seite der Planart

Die Seite einer Planart listet ihre Pläne auf und ist der Ausgangspunkt für den größten Teil der wöchentlichen Arbeit. Oben stehen:

- **Pläne** kehrt zur Seite Dienst zurück.
- **Übersicht** öffnet die [Übersicht der Pläne](./plans-overview.md) für diese Planart.
- **Zugeordnete Gruppen** springt zu dem Abschnitt, in dem Sie festlegen, welche Gruppen diese Pläne in der Mitglieder-App sehen (siehe [Gruppen einer Planart zuordnen](./plans.md#associating-groups-with-a-plan-type)).
- **Digitale Beschilderung** öffnet den Feed-Dialog für Bildschirme im Foyer (siehe [Digitale Beschilderung](./digital-signage.md)).
- **Neuer Plan** startet einen Plan (siehe [Einen Plan erstellen](./plans.md#creating-a-plan)).

Oberhalb der Planliste öffnet **Lektion planen** das Menü für Lektionen (**Lektion planen**, **Massenplanung**, **Jahresplan anwenden**; siehe [Lektionen planen](./scheduling-lessons.md)), und **Vorlagen** öffnet die [Planvorlagen](./plan-templates.md) des Dienstbereichs. Wechseln Sie mit den Schaltflächen über der Tabelle zwischen den Plänen **Kommend** und **Vergangen**. Jede Zeile zeigt den **Namen** des Plans, das **Datum des Gottesdienstes** und ob er eine **Gottesdienstreihenfolge** hat, mit einem Link **Bearbeiten**, der die Einstellungen des Plans öffnet.

### Eine Planart bearbeiten oder löschen

1. Klicken Sie in der Karte **Planarten** neben der Planart auf **Bearbeiten**. Der Dialog **Planart bearbeiten** öffnet sich.
2. Ändern Sie bei Bedarf den **Namen der Planart**.
3. Wurde für diese Planart eine [Kürzung der Lektion](./scheduling-lessons.md#keeping-only-part-of-every-lesson) gespeichert, erscheint unter dem Namen eine Zeile wie *„Lektion gekürzt: 4 Teile behalten, gespeichert am 5. Okt. (1. Okt. 2026)“* mit einem Link **Leeren**, der sie entfernt.
4. Klappen Sie **Erinnerungen** auf, um [Erinnerungen für Ehrenamtliche](./plans.md#volunteer-reminders) und [Warnungen zu fehlender Besetzung für Leitende](./plans.md#leader-gap-alerts) für Pläne dieser Planart einzurichten, und klicken Sie in diesem Abschnitt auf **Erinnerungen speichern**.
5. Klicken Sie auf **Speichern**, um Ihre Änderungen zu behalten, oder auf **Löschen**, um die Planart nach Bestätigung zu entfernen.

:::warning
Das Löschen einer Planart löscht ihre Pläne nicht einzeln, doch diese Pläne werden danach nirgends mehr im Bereich Dienst aufgeführt, und jeder Feed für die Beschilderung oder jeder Zeitplan von FreePlay, der auf die Planart zeigt, findet keinen aktuellen Plan mehr. Verschieben oder löschen Sie zuerst die Pläne, die Sie noch brauchen.
:::

## Inhaltsanbieter verknüpfen

Die Karte **Inhaltsanbieter** unten auf der Seite Dienst des Dienstbereichs verbindet Lehrplan- und Dateiquellen – Lessons.church, GO! Curriculum, SignPresenter, The Bible Project, Jesus Film Project, Dropbox, Google Drive und OneDrive –, damit Lektionen und Dateien in die Pläne dieses Dienstbereichs eingeplant werden können. Klicken Sie auf **Neuen Anbieter verknüpfen**, um einen zu verbinden. Die Verknüpfung erfolgt je Dienstbereich, sodass ein Jugend- und ein Kinderdienst jeweils eigene Konten verknüpfen. Die Schritte und die Wirkung der Schaltflächen **Aktualisieren** und **Trennen** finden Sie unter [Lektionen planen](./scheduling-lessons.md#link-your-lessonschurch-account).

## Wer was tun kann

| Aufgabe | Benötigt |
|---|---|
| Dienstbereich, Team anlegen, eines von beiden umbenennen oder löschen, Mitglieder und Leitende ändern | Berechtigung **Gruppen bearbeiten** |
| Planart anlegen, bearbeiten oder löschen; Pläne, Positionen, Zuweisungen, Zeiten und die Reihenfolge des Gottesdienstes anlegen und bearbeiten | Berechtigung **Pläne bearbeiten** oder die Leitung des Dienstbereichs des Plans übernehmen |
| Sperrtermine einer ehrenamtlich tätigen Person auf der Teamseite erfassen | Berechtigung **Pläne bearbeiten** |
| Die Bearbeitungswerkzeuge der Übersicht nutzen (aus dem Raster zuweisen, Automatisch planen, Ehrenamtliche per E-Mail oder SMS kontaktieren) | Berechtigung **Pläne bearbeiten** (Leitende des Dienstbereichs und Mitglieder ohne sie sehen das Raster nur lesend) |
| Einen Inhaltsanbieter verknüpfen oder die Verknüpfung trennen | Berechtigung **Pläne bearbeiten** |

## Verwandte Artikel

- [Dienstpläne](./plans.md) -- Pläne erstellen und Ihre Teams den Positionen zuweisen
- [Übersicht der Pläne](./plans-overview.md) -- Die Besetzung einer Planart über viele Wochen sehen
- [Lektionen planen](./scheduling-lessons.md) -- Anbieter verknüpfen und Lehrpläne in eine Planart einplanen
- [Gruppenmitglieder](../groups/group-members.md) -- Personen zu Dienstbereichen und Teams hinzufügen
- [Rollen und Berechtigungen](../settings/roles-permissions.md) -- **Gruppen bearbeiten** und **Pläne bearbeiten** vergeben

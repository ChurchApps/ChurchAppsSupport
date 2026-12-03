---
title: "Die Gruppenseite"
description: "Finden Sie sich auf der Seite einer Gruppe in B1 Admin zurecht: Details und Statusmerkmale, die Aktionen Bearbeiten, E-Mail, Text, Benachrichtigen, Teilen und Duplizieren sowie die Abschnitte Mitglieder, Sitzungen, Kalender, verknüpfte Formulare, Leitungsnotizen und Gesundheit."
---

# Die Gruppenseite

<div class="article-intro">

Jede Gruppe in B1 Admin hat eine eigene Seite. Auf der linken Seite sehen Sie, worum es in der Gruppe geht und was sie aktiviert hat; auf der rechten Seite fassen Mitglieder, Anwesenheitssitzungen, Kalender, verknüpfte Formulare, Leitungsnotizen und Gesundheit zusammen, jeweils mit einem Link zur vollständigen Ansicht. Diese Seite erklärt, was Sie wo finden, welche Schaltflächen zu welchen Berechtigungen gehören und worin sich Dienst-Teams und vertrauliche Gruppen unterscheiden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen mindestens eine Gruppe. Siehe [Gruppen erstellen](./creating-groups.md).
- Um die vollständige Gruppenliste zu öffnen, benötigen Sie **Gruppen bearbeiten**, **Gruppenmitglieder anzeigen** oder **Personen anzeigen** (oder **Nur Namen von Personen anzeigen** zusammen mit **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten**). Gruppenleitende ohne diese Berechtigungen öffnen ihre Gruppen über **Meine Gruppen** auf dem [Dashboard](../dashboard.md#my-tasks-and-my-groups). Siehe [Rollen & Berechtigungen](../people/roles-permissions.md).

</div>

## Eine Gruppe öffnen

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin), klappen Sie **Personen** auf, klicken Sie auf **Gruppen** und dann auf den Namen der Gruppe. Gruppen lassen sich auch über **Meine Gruppen** auf dem Dashboard, über den Abschnitt **Gruppen** im Profil einer Person, über die Liste **Räume** auf der Seite [Anwesenheit](../attendance/index.md) oder über die Tabelle [Gesundheit der Gruppen](./groups-health.md) öffnen. Jede Gruppe hat eine Webadresse der Form **/groups/** gefolgt von ihrer ID, sodass Sie eine Gruppe als Lesezeichen speichern können.

## Die Details der Gruppe

Die linke Spalte zeigt die Identität der Gruppe:

- Das Foto der Gruppe (oder ein allgemeines Gruppensymbol, falls keines gesetzt ist), den **Namen** der Gruppe und ihre **Kategorie**. Ein Dienst-Team zeigt hier statt einer Kategorie **Team** an.
- Die **Treffzeit** in großer Schrift und darunter den **Treffpunkt**, sofern ausgefüllt.
- Die **Beschreibung** der Gruppe als reiner Text.
- Eine Reihe von Statusmerkmalen, jeweils mit einem grünen Häkchen, wenn die Einstellung aktiv ist, und einem grauen Kreuz, wenn sie aus ist: **Anwesenheit erfassen**, **Namensschild drucken**, **Abholung durch Eltern**, **Diskussionen** und **Ankündigungen**. Ausgeschaltete Zustände bleiben sichtbar, sodass Sie auf einen Blick erkennen, dass ein Chat-Feed oder eine Check-in-Option abgeschaltet wurde.
- Die **Bezeichnungen** der Gruppe, gefolgt von den **Gottesdienstzeiten**, denen sie zugewiesen ist.

Alles davon stammt aus den Einstellungen der Gruppe. Was jede Einstellung bedeutet und wie Sie sie ändern, finden Sie unter [Gruppeneinstellungen konfigurieren](./creating-groups.md#configuring-group-settings).

## Aktionen

Unter den Details stehen die Aktionen der Gruppe. B1 Admin zeigt nur die, die Ihre Berechtigungen erlauben:

| Aktion | Was sie tut | Wer sie sieht |
|--------|--------------|-------------|
| **Bearbeiten** | Öffnet das Formular **Gruppendetails**, in dem Sie die Gruppe auch **archivieren** oder **löschen** können. Siehe [Gruppeneinstellungen konfigurieren](./creating-groups.md#configuring-group-settings). | **Gruppen bearbeiten** |
| **E-Mail** | Sendet eine E-Mail an jedes Mitglied mit einer E-Mail-Adresse. Siehe [Gruppenmitglieder per E-Mail kontaktieren](./group-members.md#emailing-group-members). | **Gruppenmitglieder bearbeiten** |
| **Text** | Sendet eine Textnachricht an jedes Mitglied mit Mobilnummer, das sich nicht abgemeldet hat. Siehe [Gruppenmitglieder per Textnachricht kontaktieren](./group-members.md#texting-group-members). | **Textnachrichten senden**, und nur, wenn ein [Anbieter für Textnachrichten](../settings/church-settings.md#texting) verbunden ist |
| **Benachrichtigen** | Sendet eine Push-Benachrichtigung an Mitglieder, die die B1.church-App nutzen. Siehe [Push-Benachrichtigungen an Gruppenmitglieder senden](./group-members.md#sending-push-notifications-to-group-members). | **Gruppenmitglieder bearbeiten** |
| **Teilen** | Zeigt einen Link und einen QR-Code für die Seite der Gruppe auf Ihrer B1.church-Website. Siehe [Einen Gruppenlink teilen](./creating-groups.md#sharing-a-group-link). | Alle, bei regulären Gruppen, die nicht vertraulich oder archiviert sind |
| **Duplizieren** | Kopiert die Einstellungen der Gruppe in eine neue Gruppe. Siehe [Eine Gruppe duplizieren](./creating-groups.md#duplicating-a-group). | **Gruppen bearbeiten** |

Während Sie die Gruppe bearbeiten, sind die Aktionsschaltflächen ausgeblendet, bis Sie speichern oder abbrechen.

## Abschnitte

Die rechte Seite der Seite hat für jeden Bereich eine kurze Zusammenfassung. Jede Zusammenfassung endet mit einem Link wie **Alle Mitglieder**, der die vollständige Ansicht an gleicher Stelle öffnet; klicken Sie auf den Link **Zurück zu** mit dem Namen der Gruppe oben, um zu den Zusammenfassungen zurückzukehren. (Die Adressleiste ändert sich beim Wechseln zwischen den Ansichten, sodass Sie einen Link direkt zur Mitgliederliste oder zu den Sitzungen einer Gruppe als Lesezeichen speichern oder teilen können.)

### Mitglieder

Zeigt bis zu sechs Mitgliedernamen als Chips, hinter dem Namen jeder leitenden Person **Leitung**, danach eine Anzahl der Mitglieder und Leitenden sowie, wenn Personen auf den Beitritt warten, wie viele Anfragen ausstehen (zum Beispiel „2 ausstehend“). Die Namen sind Links zu Personendatensätzen, wenn Sie Personen einsehen dürfen. Klicken Sie auf **Alle Mitglieder**, um die Mitgliederliste zu öffnen; dort fügen Sie Mitglieder hinzu und entfernen sie, bestimmen Leitende, genehmigen Beitrittsanfragen, schreiben Mitgliedern, drucken und exportieren. Siehe [Gruppenmitglieder](./group-members.md) und [Beitrittsanfragen zu Gruppen](./group-join-requests.md).

Um die Namen zu sehen, benötigen Sie **Gruppenmitglieder anzeigen**, **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten**; andernfalls erscheint nur der Link **Alle Mitglieder**.

### Sitzungen {#sessions}

Bei Gruppen, die Anwesenheit erfassen, zeigt der Abschnitt das Datum der letzten Sitzung („Zuletzt 3. März 2026“) und wie viele Sitzungen die Gruppe hat. Klicken Sie auf **Alle Sitzungen**, um die Sitzungsliste zu öffnen und die Anwesenheit zu erfassen. Siehe [Anwesenheit erfassen](../attendance/recording-attendance.md).

Ist **Anwesenheit erfassen** ausgeschaltet, steht in diesem Abschnitt „Aktivieren Sie die Anwesenheitserfassung, um Sitzungen und Check-ins für diese Gruppe zu erfassen.“ Personen mit **Gruppen bearbeiten** können hier direkt auf **Anwesenheit aktivieren** klicken, um sie einzuschalten, ohne die Einstellungen der Gruppe zu öffnen. Siehe [Anwesenheitserfassung von der Gruppenseite aus einschalten](../attendance/recording-attendance.md#turning-on-attendance-tracking-from-the-group-page).

### Kalender

Zeigt Titel und Datum des nächsten Termins der Gruppe (mit **Nächster**) oder, wenn nichts geplant ist, des letzten (**Letzter**). Klicken Sie auf **Alle Termine**, um die Termine der Gruppe zu sehen und gleich eine ganze Reihe von Treffen anzulegen. Siehe [Gruppenkalender](./group-calendar.md).

### Verknüpfte Formulare {#linked-forms}

Erscheint nur, wenn mindestens ein eigenständiges Formular [mit der Gruppe verknüpft](../forms/creating-forms.md#linking-a-form-to-a-group) ist, und nur für die Leitenden der Gruppe und für Personen mit **Formularverwaltung**. Jedes Formular zeigt **Geöffnet** oder **Geschlossen**. Formularverwalter können ein Formular durch Klicken öffnen oder über **Alle Formulare** zur Seite Formulare wechseln. Siehe [Verknüpfte Formulare](./group-members.md#linked-forms).

### Leitungsnotizen

Erscheint nur, wenn Sie Leitung dieser Gruppe sind. Zeigt die neueste Notiz und wie viele es gibt; klicken Sie auf **Alle Notizen**, um Notizen zu lesen und zu schreiben, die nur die Leitenden der Gruppe sehen. Siehe [Leitungsnotizen](./group-members.md#leader-notes).

### Gesundheit {#health}

Zeigt „12 Mitglieder · 3 beigetreten · 1 ausgetreten in 90 Tagen“. Klicken Sie auf **Gesundheit ansehen** für die Diagramme zu Mitgliedschaft, Anwesenheit, Alter und Geschlecht der Gruppe. Siehe [Gesundheit einer Gruppe](./groups-health.md#one-groups-health). Dieser Abschnitt benötigt **Gruppenmitglieder anzeigen**.

## Dienst-Teams und Dienstbereiche

Dienst-Teams und Dienstbereiche aus dem Bereich [Dienste](../serving/index.md) werden als Gruppen gespeichert und öffnen sich auf derselben Seite, überspringen aber die Zusammenfassungen:

- Ein **Team** öffnet sich direkt mit seiner Mitgliederliste, gefolgt von einer Karte **Sperrtermine**, in der Mitarbeitende mit **Pläne bearbeiten** die Termine festhalten, an denen Ehrenamtliche nicht dienen können. Siehe [Sperrtermine](../serving/plans.md#block-out-dates). Die Identitätsspalte zeigt **Team** statt einer Kategorie und nur den **Treffpunkt** (keine Treffzeit, Beschreibung oder Statusmerkmale). Beim Bearbeiten eines Teams werden nur **Gruppenname** und **Treffpunkt** angeboten.
- Ein **Dienstbereich** öffnet sich direkt mit seiner Mitgliederliste.

Teams und Dienstbereiche haben keine Abschnitte Sitzungen, Kalender oder Gesundheit und erscheinen nicht auf der Hauptseite Gruppen; verwalten Sie sie über **Dienste**.

## Vertrauliche Gruppen

Eine als **Vertrauliche Gruppe** markierte Gruppe fehlt in der Gruppenliste, und ihre Seite leitet jede Person, die kein Mitglied ist, zum Dashboard weiter, es sei denn, sie hat **Gruppenmitglieder anzeigen**, **Gruppen bearbeiten** oder **Personen anzeigen**. Mitglieder der Gruppe können sie immer öffnen. Siehe [Gruppeneinstellungen konfigurieren](./creating-groups.md#configuring-group-settings).

## Wer was tun darf {#who-can-do-what}

| Um dies zu tun | Benötigen Sie |
|------------|----------|
| Die Gruppenliste und Gruppenseiten öffnen | **Gruppen bearbeiten**, **Gruppenmitglieder anzeigen** oder **Personen anzeigen**; oder **Nur Namen von Personen anzeigen** zusammen mit **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten**; oder Mitglied sein (bei Ihren eigenen Gruppen) |
| Eine Gruppe hinzufügen, bearbeiten, duplizieren, archivieren, wiederherstellen oder löschen, archivierte Gruppen anzeigen, die Gruppenliste exportieren, **Anwesenheitserfassung aktivieren** einschalten | **Gruppen bearbeiten** |
| Namen von Mitgliedern, die Gesundheit der Gruppe, die Zahl ausstehender Anfragen einer Gruppe und Teilnehmerlisten drucken | **Gruppenmitglieder anzeigen** (Namen von Mitgliedern sehen auch Personen, die Anwesenheit erfassen können; Leitende können die Teilnehmerliste ihrer eigenen Gruppe drucken) |
| Mitglieder hinzufügen und entfernen, Leitende ernennen oder entfernen, Beitrittsanfragen genehmigen oder ablehnen, die Gruppe per E-Mail oder Benachrichtigung erreichen, Mitgliedern eine Nachricht in der App senden, die Schaltfläche **ausstehende Anfragen** auf der Seite Gruppen sehen | **Gruppenmitglieder bearbeiten** |
| Die Gruppe per Text erreichen | **Textnachrichten senden** plus ein verbundener Anbieter für Textnachrichten |
| Das Profil eines Mitglieds aus der Gruppe öffnen | **Personen anzeigen** |
| Sitzungen hinzufügen und Anwesenheit speichern | **Anwesenheit bearbeiten** |
| Sehen, wer an jeder Sitzung teilgenommen hat, und die Anwesenheitszahlen | **Anwesenheit anzeigen** oder die Gruppe leiten |
| Termine für die Gruppe in B1 Admin anlegen | **Inhalte bearbeiten** oder die Gruppe leiten |
| Einen Gruppentermin in B1 Admin löschen | **Inhalte bearbeiten** |
| Leitungsnotizen lesen und schreiben, verknüpfte Formulare sehen | Die Gruppe leiten (verknüpfte Formulare sehen auch **Formularverwaltung**) |

Die Namen der Berechtigungen entsprechen denen im Bereich **Berechtigungen bearbeiten**. Siehe [Berechtigungen konfigurieren](../settings/roles-permissions.md#configuring-permissions).

## Verwandte Artikel

- [Gruppen erstellen](./creating-groups.md) -- eine Gruppe und ihre Einstellungen einrichten
- [Gruppenmitglieder](./group-members.md) -- Mitglieder und Leitende hinzufügen und mit der Gruppe kommunizieren
- [Gruppenkalender](./group-calendar.md) -- die Treffen der Gruppe planen
- [Anwesenheit erfassen](../attendance/recording-attendance.md) -- Sitzungen und Anwesenheit von der Gruppenseite aus
- [Gesundheit der Gruppen](./groups-health.md) -- Trends zu Mitgliedschaft und Anwesenheit

---
title: "Anwesenheit erfassen"
description: "Erfassen Sie in B1 Admin die Anwesenheit für jedes Gruppentreffen: Sitzung anlegen, Teilnehmende markieren, Notizen speichern und Anwesenheitslisten drucken oder als Tabelle exportieren."
---

# Anwesenheit erfassen

<div class="article-intro">

Sobald Ihre Standorte, Gottesdienstzeiten und Gruppen eingerichtet sind, können Sie die Anwesenheit nach jeder Zusammenkunft manuell erfassen. B1 Admin organisiert die Anwesenheit nach **Sitzungen** – eine Sitzung pro Gruppe und Versammlungstermin. Sie legen die Sitzung an, markieren, wer anwesend war, und die Daten fließen direkt in Ihre Anwesenheitsberichte ein.

</div>

## Schulungsvideo

<YouTube id="gS8h2rhyMys" title="Anwesenheit in B1 erfassen und auswerten" next="Gottesdienste planen und Ehrenamtliche einteilen in B1" nextUrl="/docs/b1-admin/serving/plans" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Ihre Standorte, Gottesdienstzeiten und Gruppen müssen konfiguriert sein. Siehe [Anwesenheits-Einrichtung](setup.md), falls Sie das noch nicht getan haben.
- Die Gruppen, deren Anwesenheit Sie erfassen möchten, müssen **Anwesenheit erfassen** aktiviert haben. Details finden Sie unter [Anwesenheits-Einrichtung](setup.md).
- Zum Hinzufügen von Sitzungen und Speichern der Anwesenheit in B1 Admin benötigen Sie die Berechtigung **Anwesenheit bearbeiten**. Mit **Anwesenheit anzeigen** können Sie Sitzungen öffnen und sehen, wer anwesend war, ohne etwas zu ändern. Ehrenamtliche, die für Personen nur **Nur Namen von Personen anzeigen** haben, können die Anwesenheit trotzdem auf diesem Weg erfassen – sie öffnen Kurse unter **Gruppen** und sehen Mitglieder nur mit Namen. Siehe [Nur Namen von Personen](../settings/roles-permissions.md#people-names-only).

</div>

:::info
Gruppenleitende sehen die Sitzungen und die Anwesenheit ihrer eigenen Gruppe in B1 Admin ohne eine Anwesenheitsberechtigung. Um Anwesenheit zu erfassen und Treffen-Notizen selbst zu schreiben, nutzen Gruppenleitende die Seite der Gruppe auf B1.church. Siehe [Gruppendetails](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).
:::

## Anwesenheitserfassung auf der Gruppenseite aktivieren {#turning-on-attendance-tracking-from-the-group-page}

Sitzungen sind nur für Gruppen verfügbar, bei denen **Anwesenheit erfassen** aktiviert ist. Ist sie deaktiviert, steht im Abschnitt **Sitzungen** der [Gruppenseite](../groups/group-page.md#sessions) „Aktivieren Sie die Anwesenheitserfassung, um Sitzungen und Check-ins für diese Gruppe zu erfassen“, und ein Klick auf **Alle Sitzungen** zeigt **Anwesenheitserfassung ist nicht aktiviert**. Personen mit der Berechtigung **Gruppen bearbeiten** können an beiden Stellen auf **Anwesenheit aktivieren** klicken, um sie sofort einzuschalten, ohne die Einstellungen der Gruppe zu öffnen; die Sitzungsliste erscheint, sobald gespeichert wurde. Zum Ausschalten setzen Sie **Anwesenheit erfassen** in den Einstellungen der Gruppe wieder auf **Nein**. Siehe [Gruppeneinstellungen konfigurieren](../groups/creating-groups.md#configuring-group-settings).

## Eine Sitzung anlegen

Eine Sitzung steht für ein einzelnes Treffen einer Gruppe – zum Beispiel Ihre Klasse für die Klassenstufen K bis 3 an einem bestimmten Sonntag.

1. Öffnen Sie **B1 Admin**, öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links), klappen Sie **Personen** auf und klicken Sie auf **Gruppen**.
2. Wählen Sie die Gruppe aus, für die Sie die Anwesenheit erfassen möchten.
3. Klicken Sie im Abschnitt **Sitzungen** auf der Seite der Gruppe auf **Alle Sitzungen**.
4. Klicken Sie auf **Neu**, um eine neue Sitzung anzulegen.
5. Wenn der Gruppe eine Gottesdienstzeit zugewiesen ist, wählen Sie die **Gottesdienstzeit** aus. Handelt es sich um eine ungeplante Gruppe, erscheint dieses Feld nicht.
6. Wählen Sie das **Sitzungsdatum** – das kann heute, ein vergangenes oder ein zukünftiges Datum sein.
7. Klicken Sie auf **Speichern**.

### Sitzungen für jede Klasse einer Gottesdienstzeit anlegen {#adding-sessions-for-every-class-in-a-service-time}

Wenn andere Gruppen zur selben Gottesdienstzeit zusammenkommen (zum Beispiel alle Kinderklassen am Sonntag um 9:00 Uhr), können Sie deren Sitzungen in einem Schritt anlegen, statt jede Gruppe einzeln aufzurufen.

1. Gehen Sie wie oben beschrieben vor und wählen Sie eine **Gottesdienstzeit**.
2. Aktivieren Sie **Auch für die anderen _N_ Gruppen in _Gottesdienstzeit_ anlegen**. Das Kontrollkästchen zeigt an, wie viele andere Gruppen dieser Gottesdienstzeit zugewiesen sind. Es erscheint nur beim Anlegen einer neuen Sitzung und wenn mindestens eine weitere Gruppe zu dieser Zeit zusammenkommt.
3. Klicken Sie auf **Speichern**.

Es wird eine Sitzung für die aktuelle Gruppe und für jede der anderen Gruppen am selben Datum und zur selben Gottesdienstzeit angelegt. Gruppen, die für dieses Datum und diese Gottesdienstzeit bereits eine Sitzung haben, werden übersprungen, sodass keine Doppelungen entstehen.

:::tip
Sie können Sitzungen für vergangene Daten anlegen, um noch nicht erfasste Anwesenheiten nachzutragen, oder sie im Voraus anlegen, damit sie bereit sind, wenn sich Ihre Gruppe trifft.
:::

## Sitzungen durchsuchen {#browsing-sessions}

Die Liste **Sitzungen** links in der Ansicht zeigt die Sitzungen der Gruppe, die neueste zuerst, mit der Anzahl der aufgeführten Sitzungen:

- **Jahresschaltflächen** über der Liste filtern sie auf ein Jahr. Beim Öffnen der Liste ist das neueste Jahr ausgewählt; wenn die Gruppe Sitzungen in mehreren Jahren hat, klicken Sie auf **Alle Jahre**, um alle zu sehen.
- Jede Zeile zeigt das **Datum** und den Wochentag der Sitzung, ihre Gottesdienstzeit, falls vorhanden, und rechts die Anzahl der als anwesend erfassten Personen. Sitzungen mit einem zukünftigen Datum zeigen **demnächst** statt einer Anzahl, und die ausgewählte Sitzung ist mit **Aktiv** markiert. Die Anzahlen erscheinen für Personen, die die Anwesenheit einsehen können, und für die Gruppenleitenden.
- Lange Listen sind auf Seiten zu je 25 aufgeteilt; nutzen Sie die Seitenzahlen unten in der Liste.
- Wenn Sie die Ansicht öffnen, wird die neueste Sitzung ausgewählt, die nicht in der Zukunft liegt. Klicken Sie auf eine andere Zeile, um deren Anwesenheitsliste rechts zu öffnen.

Die Schaltfläche **Neu** unten in der Liste (sichtbar mit **Anwesenheit bearbeiten**) legt eine Sitzung an, wie oben beschrieben. Hat die Gruppe noch keine Sitzungen, erinnert die Liste daran, die Gruppe unter **Personen > Anwesenheit > Einrichtung** einer Gottesdienstzeit zuzuweisen. Das ist optional, erlaubt aber, für jede Sitzung eine **Gottesdienstzeit** auszuwählen.

## Sitzung bearbeiten oder löschen {#editing-or-deleting-a-session}

1. Klicken Sie in der Liste **Sitzungen** auf das Symbol **Bearbeiten** (Stift) in der Zeile der Sitzung. Das Formular **Sitzung bearbeiten** öffnet sich über der Anwesenheitsliste.
2. Ändern Sie die **Gottesdienstzeit** (für Gruppen, denen eine zugewiesen ist), das **Sitzungsdatum** oder die **Notizen** und klicken Sie auf **Speichern**. Die Sitzungsliste und die Anwesenheitsliste werden entsprechend aktualisiert.
3. Um die Sitzung stattdessen zu entfernen, klicken Sie unten im Formular auf **Löschen** und bestätigen Sie. Die Sitzung verschwindet aus der Gruppe, und ihre Anwesenheit zählt nicht mehr in den Berichten. Exportieren Sie sie daher vorher, falls Sie einen Nachweis brauchen ([siehe Export](#exporting-attendance-to-a-spreadsheet)).

Das Bearbeiten und Löschen von Sitzungen erfordert **Anwesenheit bearbeiten**.

## Sitzungsnotizen {#session-notes}

Jede Sitzung kann Notizen enthalten – eine Zusammenfassung dessen, was behandelt wurde, Ankündigungen oder Gebetsanliegen.

1. Wenn Sie eine Sitzung anlegen oder nach dem Klick auf das Symbol **Bearbeiten** (Stift) neben einer Sitzung in der Liste, geben Sie im Feld **Notizen (was behandelt wurde, Ankündigungen, Gebetsanliegen)** unter dem Datum Text ein. Die Werkzeugleiste ermöglicht fett formatierten Text, Listen und Links.
2. Klicken Sie auf **Speichern**.

Die Notizen erscheinen oben in der Anwesenheitsliste der Sitzung. Sie sind außerdem die Treffen-Notizen, die die Mitglieder der Gruppe im Abschnitt **Treffen** auf der Seite der Gruppe auf B1.church lesen; dort können auch Gruppenleitende sie schreiben und bearbeiten. Siehe [Gruppendetails](../../b1-church/groups/group-details.md#meeting-notes-and-attendance).

## Anwesenheit markieren

Wählen Sie eine Sitzung aus, um deren Anwesenheitsliste zu sehen. Die Liste trägt die Überschrift **Anwesenheit für** mit dem Namen der Gruppe, darunter das Datum der Sitzung und die Gottesdienstzeit. Die Anzahl der bereits als anwesend erfassten Personen erscheint neben der Überschrift, zusammen mit der Anzahl der eingecheckten **Ehrenamtlichen**, falls welche da sind. Jedes Gruppenmitglied wird mit einem Kontrollkästchen aufgeführt, nach Nachnamen sortiert, und wer bereits als anwesend erfasst ist, ist angehakt. Eine Spalte **Art** zeigt einen Chip **Ehrenamtlich** oder **Gast** für Check-ins am Kiosk und einen Chip **Gast** für alle, die kein Gruppenmitglied sind.

1. Aktivieren Sie das Kontrollkästchen neben jeder Person, die anwesend war. Mit **Alle auswählen** oder **Keine auswählen** ändern Sie alle Einträge auf einmal.
2. Die Anzahl über der Liste (zum Beispiel „12 von 15 anwesend“) aktualisiert sich, während Sie Kästchen anklicken.
3. Klicken Sie auf **Anwesenheit speichern**. Erst beim Speichern wird etwas erfasst, und eine Meldung bestätigt, wenn das Speichern abgeschlossen ist. Wenn Sie den Browser-Tab schließen oder neu laden, während noch gespeichert wird, warnt Ihr Browser Sie vorher, damit die Änderungen nicht verloren gehen.

Wenn Sie jemanden, der bereits als anwesend erfasst war, abwählen und speichern, wird diese Person aus der Sitzung entfernt. **Anwesenheit speichern** bleibt deaktiviert, bis Sie mindestens ein Kästchen ändern, und die Kontrollkästchen sind für Personen ohne **Anwesenheit bearbeiten** schreibgeschützt.

### Gäste hinzufügen

Um eine Person zu erfassen, die nicht Mitglied der Gruppe ist, suchen Sie sie im Feld **Person hinzufügen** unter der Anwesenheitsliste. Ist sie noch nicht in Ihrer Datenbank, können Sie sie direkt aus der Suche anlegen. In beiden Fällen wird sie bereits angehakt in die Liste aufgenommen. Klicken Sie auf **Anwesenheit speichern**, um sie zu erfassen.

## Check-in-Details {#check-in-details}

Wenn sich Personen an einem [Check-in-Kiosk von B1 Checkin](check-in.md) oder über den [Selbst-Check-in](../../b1-church/checkin/self-checkin.md) einchecken, zeigt die Anwesenheitsliste der Sitzung neben jedem Namen zusätzliche Spalten:

| Spalte | Was angezeigt wird |
|--------|---------------|
| **Eingecheckt** | Die Uhrzeit, zu der die Person eingecheckt wurde. Immer sichtbar. |
| **Eingecheckt von** | Der Erwachsene, der die Familie eingecheckt hat. Am Kiosk ist das der Erwachsene, dessen Name oder Telefonnummer gesucht wurde; beim Selbst-Check-in das Mitglied, das angemeldet war. Leer, wenn keine eindeutig erwachsene Person die Suche durchgeführt hat (etwa wenn nach dem Namen eines Kindes gesucht wurde). |
| **Checked Out** | Die Uhrzeit, zu der das Kind an einer Station im Modus Assisted Check-in oder Checkout ausgecheckt wurde. |
| **Picked Up By** | Der Name, der auf dem Check-out-Bildschirm des Kiosks gewählt wurde. Eine Überschreibung durch Mitarbeitende bei einer nicht autorisierten Abholung wird als „OVERRIDE:“ gefolgt vom Namen und in eckigen Klammern der ID der Station oder des Mitarbeiterkontos angezeigt, die sie erfasst haben. |

**Eingecheckt von**, **Ausgecheckt** und **Abgeholt von** erscheinen erst, wenn mindestens eine Person in der Sitzung einen Wert hat. Von Hand als anwesend markierte Personen zeigen einen Strich.

Dieselben Spalten erscheinen im vollständigen Anwesenheitsverlauf einer Person: Öffnen Sie ihr Profil, suchen Sie die Zusammenfassung **Anwesenheit** und klicken Sie auf **Alle Jahre**. Den Rest des Profils finden Sie unter [Personen hinzufügen](../people/adding-people.md).

:::tip
Um alle Personen eines Raums von heute zu sehen, einschließlich derer, die noch nicht abgeholt wurden, klicken Sie auf der [Seite Anwesenheit](index.md#seeing-who-is-in-a-room-today) neben dem Raum auf **Heute**.
:::

## Prüfen, welche Gruppen noch eine Anwesenheit benötigen

Wenn mehrere Klassen zur selben Gottesdienstzeit zusammenkommen, sehen Sie auf einen Blick, bei welchen für dieses Datum die Anwesenheit noch fehlt.

1. Öffnen Sie eine Sitzung, die eine Gottesdienstzeit hat.
2. Klicken Sie oben in der Anwesenheitsliste auf **Wer braucht noch eine Anwesenheit**.
3. Ein Dialog listet jede Gruppe auf, die dieser Gottesdienstzeit zugewiesen ist, mit einer Zusammenfassung wie „5 von 8 Gruppen erfasst“ oben.

Gruppen, bei denen für dieses Datum niemand als anwesend markiert ist, zeigen einen Chip **Nicht erfasst** und werden zuerst aufgeführt. Gruppen mit erfasster Anwesenheit zeigen **Erfasst** mit der Anzahl der als anwesend markierten Personen (zum Beispiel „Erfasst (12)“). Klicken Sie auf den Namen einer Gruppe, um deren Sitzungen mit der Sitzung für dasselbe Datum bereits ausgewählt zu öffnen, und erfassen Sie deren Anwesenheit direkt. Hat die Gruppe für dieses Datum noch keine Sitzung, öffnet sich ihre Sitzungsliste, damit Sie eine anlegen können.

:::tip
Kombinieren Sie dies mit **Alle Klassen drucken** und [dem Anlegen von Sitzungen für jede Klasse einer Gottesdienstzeit](#adding-sessions-for-every-class-in-a-service-time): Legen Sie die Sitzungen an, verteilen Sie die Anwesenheitslisten und verwenden Sie dann **Wer braucht noch eine Anwesenheit**, um zu sehen, welche Listen noch nicht eingetragen wurden.
:::

## Eine Anwesenheitsliste drucken {#printing-a-roll-sheet}

Eine Anwesenheitsliste ist eine druckbare Klassenliste, die Lehrkräfte von Hand markieren und Ihnen zurückgeben können, damit Sie sie später erfassen. Jede Liste zeigt das Logo Ihrer Kirche (das **Logo für helle Hintergründe** aus [Website > Erscheinungsbild](../website/appearance.md), falls Sie eines hochgeladen haben) mit dem Kirchennamen darunter, die Klasse, eine große Zeile **Datum** unter dem Klassennamen und die Gottesdienstzeit. Die Mitglieder stehen in zwei Spalten (erst die linke Spalte von oben nach unten, dann die rechte), damit mehr Namen auf eine Seite passen, und jedes Mitglied hat die Kästchen **Anwesend** und **Abwesend**. Es gibt leere Zeilen für Besucher und einen Bereich **Lehrkraft / Notizen**.

- **Aus einer Sitzung** – Klicken Sie oben in der Anwesenheitsliste der Sitzung auf das Symbol **Anwesenheitsliste drucken** (Drucker). Die Liste trägt das Datum der Sitzung und zeigt die Gottesdienstzeit dieser Sitzung. Das Symbol erscheint für Personen mit **Gruppenmitglieder anzeigen** und für die Gruppenleitenden.
- **Alle Klassen eines Gottesdienstes** – Hat die Sitzung eine Gottesdienstzeit, klicken Sie auf **Alle Klassen drucken**, um eine Liste pro Klasse dieser Gottesdienstzeit zu drucken. Jede Klasse wird auf einer eigenen Seite gedruckt. Dafür benötigen Sie **Gruppenmitglieder anzeigen**.
- **Aus der Mitgliederliste** – Klicken Sie auf der Seite der Gruppe auf **Alle Mitglieder** und dann auf das Symbol **Anwesenheitsliste drucken** oberhalb der Mitgliederliste. Wählen Sie **Anwesenheitsliste**, um eine undatierte Liste zu drucken. Im selben Menü gibt es das Layout **Kontaktliste** mit Telefon, E-Mail und Adresse jedes Mitglieds – siehe [Mitgliederliste drucken](../groups/group-members.md#printing-the-member-list).

Die Liste öffnet sich in einem neuen Tab, und der Druckdialog Ihres Browsers erscheint automatisch.

## Anwesenheit in eine Tabelle exportieren {#exporting-attendance-to-a-spreadsheet}

Sie können einen Datensatz der Sitzung als CSV-Datei herunterladen, um sie in Excel, Numbers oder Google Tabellen zu verwenden.

1. Öffnen Sie die Sitzung, die Sie exportieren möchten.
2. Klicken Sie oben in der Anwesenheitsliste auf die Schaltfläche **Exportieren**. Sie erscheint, sobald mindestens eine Person in der Sitzung erfasst ist, für Personen mit **Anwesenheit anzeigen**.
3. Öffnen Sie die heruntergeladene Datei (benannt nach der Gruppe, zum Beispiel `Kids Room 1_visits.csv`) in Ihrem Tabellenkalkulationsprogramm.

Die Datei enthält eine Zeile pro Gruppenmitglied mit dem Namen und der Angabe, ob die Person anwesend oder abwesend war, sowie das Sitzungsdatum und die Notizen der Sitzung. Für Personen, die sich am Kiosk oder mit ihrem Telefon eingecheckt haben, enthält sie außerdem die Check-in-Details: **checkinTime**, **checkedInBy**, **checkoutTime**, **pickedUpBy** und **checkinType** (member, guest oder volunteer).

## Erfasste Anwesenheit einsehen

Nach dem Erfassen von Sitzungen erscheinen die Daten in Ihren Anwesenheitsberichten.

- **Registerkarte Anwesenheitstrend** (unter **Alle Jahre** auf der Seite Anwesenheit) – zeigt gemeindeweite Trends im Zeitverlauf. Siehe [Anwesenheit auswerten](tracking-attendance.md).
- **Registerkarte Gruppenanwesenheit** – zeigt die Anwesenheit aufgeschlüsselt nach einzelnen Gruppen. Siehe [Anwesenheitsberichte](../reports/attendance-reports.md#group-attendance).

:::tip
Wenn eine soeben angelegte Sitzung nicht sofort in den Berichten erscheint, prüfen Sie, ob das Sitzungsdatum innerhalb des in den Berichtsfiltern gewählten Datumsbereichs liegt.
:::

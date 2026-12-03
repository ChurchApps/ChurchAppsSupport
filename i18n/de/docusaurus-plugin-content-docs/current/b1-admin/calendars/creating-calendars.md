---
title: "Kalender erstellen"
description: "Erstellen Sie in B1 Admin einen Kalender, verbinden Sie Gruppen oder importieren Sie .ics-Dateien und verwalten Sie seine Ereignisse, Anmeldungen und Notizen an einem Ort."
---

# Kalender erstellen

<div class="article-intro">

Mit einem Kalender in B1 Admin erstellen Sie eine kuratierte Ansicht von Ereignissen, indem Sie eine oder mehrere Gruppen verbinden. Ereignisse werden von den Gruppenleitern innerhalb ihrer Gruppen verwaltet, und Ihr Kalender zeigt diese Ereignisse an einem Ort. Administratoren mit Bearbeitungsrechten können Ereignisse für jede Gruppe hinzufügen oder bearbeiten. Gruppenleiter ohne Administratorrechte können nur Ereignisse für Gruppen verwalten, die sie leiten.

</div>

## Schulungsvideo {#training-video}

<YouTube id="UM-Wpzfrr-A" title="Kalender, Ereignisse und Raumbuchungen in B1 erstellen" next="Veranstaltungsanmeldung und kostenpflichtige Ereignisse in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie die [Gruppen](../groups/creating-groups.md) ein, deren Ereignisse Sie in Ihren Kalender aufnehmen möchten
- Sie benötigen die Berechtigung **Inhalte bearbeiten**

</div>

## Einen neuen Kalender erstellen {#creating-a-new-calendar}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Kalender** auf und klicken Sie auf **Kalender**.
2. Klicken Sie oben auf der Seite auf **Kalender hinzufügen**. Das Formular für den neuen Kalender öffnet sich unterhalb der Kalenderliste.
3. Geben Sie einen **Kalendernamen** ein (zum Beispiel „Jugendveranstaltungen“ oder „Haupt-Gemeindekalender“).
4. Klicken Sie auf **Erstellen**, um Ihren neuen Kalender zu speichern.

Um einen Kalender später umzubenennen oder zu löschen, fahren Sie auf der Seite Kalender mit der Maus über seine Zeile und klicken Sie auf **Bearbeiten** (oder auf der Detailseite des Kalenders auf **Bearbeiten**).

## Die Detailseite des Kalenders {#the-calendar-detail-page}

Nachdem Sie einen Kalender erstellt haben, klicken Sie auf seinen Namen (oder fahren Sie mit der Maus über seine Zeile und klicken Sie auf **Ereignisse verwalten**), um die Detailseite zu öffnen. Diese Seite hat zwei Hauptbereiche:

- **Linke Spalte** – Der Name des Kalenders mit seinen Aktionen (**Neues Ereignis**, **Bearbeiten**, **.ics importieren**, **Drucken** und **Einbettungscode**), ein Link zu ausstehenden Genehmigungen und die Liste **Gruppen im Kalender**, die zeigt, welche Gruppen in diesem Kalender enthalten sind. Klicken Sie neben einer Gruppe auf **Entfernen**, um sie aus dem Kalender zu nehmen.
- **Hauptbereich** – Die Ansicht **Kalenderereignisse** mit Ereignissen aus verbundenen Gruppen, darüber die Schaltflächen **Abonnieren** und **Gruppe hinzufügen**. Mit **Heute**, **Zurück**, **Weiter** und den Ansichten **Monat**, **Woche**, **Tag** und **Agenda** navigieren Sie durch den Kalender. Jedes Ereignis wird in der Farbe seiner Gruppe dargestellt. Farben werden automatisch vergeben, und eine Gruppe behält in jedem Kalender dieselbe Farbe.

Klicken Sie auf **Drucken**, um einen Monat druckbar anzuzeigen. Der Ausdruck beginnt mit dem hellen Hintergrundlogo Ihrer Kirche (aus [Erscheinungsbild](../website/appearance.md), falls Sie eines festgelegt haben), dem Namen der Kirche und dem Namen des Kalenders. Ereignisnamen werden auf mehrere Zeilen umgebrochen, statt abgeschnitten zu werden, und die Gruppenfarben bleiben erhalten.

## Gruppen verbinden {#connecting-groups}

Gruppen, die Ereignisse im Kalender haben, erscheinen automatisch in der Liste **Gruppen im Kalender** auf der linken Seite der Detailseite.

1. Klicken Sie über dem Kalender auf **Gruppe hinzufügen**, um eine Gruppe mit Ihrem Kalender zu verknüpfen.
2. Wählen Sie die Gruppe unter **Gruppe auswählen**. Die Liste enthält jede reguläre Gruppe Ihrer Kirche (die Gruppen, die auf der Seite [Gruppen](../groups/creating-groups.md) angelegt wurden), nicht nur die Gruppen, denen Sie angehören. Dienstteams werden nicht aufgelistet.
3. Wählen Sie **Alle Ereignisse der Gruppe hinzufügen** oder **Bestimmte Ereignisse hinzufügen** und klicken Sie im kleinen Kalender, der erscheint, auf jedes gewünschte Ereignis („Zum Hinzufügen klicken“; ein ausgewähltes Ereignis wird grün, und ein erneuter Klick hebt die Auswahl auf). Hier werden nur die **öffentlichen** Ereignisse der Gruppe angeboten. Hat die Gruppe keine öffentlichen Ereignisse, sagt der Dialog „Keine Ereignisse gefunden“.
4. Klicken Sie auf **Speichern**.

Jedes Ereignis erscheint nur einmal im Kalender. Wenn Sie eine ganze Gruppe hinzufügen, werden Ereignisse dieser Gruppe, die Sie bereits einzeln hinzugefügt hatten, in den Gruppeneintrag übernommen. Bestimmte Ereignisse aus einer Gruppe, die bereits im Kalender ist, hinzuzufügen, bewirkt nichts Neues. Nur Gruppen, die als Ganzes hinzugefügt wurden, werden unter **Gruppen im Kalender** aufgelistet.

### .ics-Datei importieren {#importing-an-ics-file}

Verwenden Sie **.ics importieren**, um Ereignisse aus Google Kalender, Outlook, Apple Kalender, Planning Center oder einem anderen Programm zu übernehmen, das eine `.ics`-Datei exportieren kann.

1. Exportieren Sie den Kalender aus dem anderen Programm als `.ics`-Datei.
2. Klicken Sie auf der Detailseite des Kalenders auf **.ics importieren**. Der Dialog **.ics-Kalender importieren** öffnet sich.
3. Wählen Sie die **Gruppe**, zu der die importierten Ereignisse gehören sollen. Es werden nur reguläre Gruppen aufgelistet.
4. Klicken Sie auf **.ics-Datei auswählen** und wählen Sie die Datei, oder fügen Sie den Text der Datei unter **Oder .ics-Inhalt hier einfügen** ein.
5. Klicken Sie auf **Importieren**. Eine Meldung wie „42 Ereignisse importiert.“ bestätigt das Ergebnis. **Importieren** ist danach für diese Datei deaktiviert, damit Sie sie nicht zweimal importieren; wählen Sie eine andere Datei oder Gruppe, um erneut zu importieren.
6. Klicken Sie auf **Schließen**.

Jedes Ereignis behält aus der Datei Titel, Beschreibung, Ort, Beginn und Ende, die Ganztägig-Markierung und die Wiederholungsregel. Ereignisse ohne Titel heißen „(ohne Titel)“, und aus einer Datei werden bis zu 500 Ereignisse importiert. Importierte Ereignisse werden als **Öffentlich** in der gewählten Gruppe angelegt, und die Gruppe wird diesem Kalender hinzugefügt (als Gruppeneintrag als Ganzes), damit die Ereignisse sofort erscheinen. Enthält die Datei keine Ereignisse, sehen Sie „Keine Ereignisse in der Datei gefunden.“; kann sie nicht gelesen werden, „Import fehlgeschlagen. Prüfen Sie den Dateiinhalt.“

:::info
Beim Importieren entstehen echte Ereignisse in der Gruppe, genau so, als hätte eine Leitung sie eingetippt. Um einen Kalender einzubinden, der sich laufend ändert, verweisen Sie Personen stattdessen auf einen [Abonnementlink](./curated-calendar.md#sharing-your-calendar) und importieren Sie nur einmal.
:::

### Ein Ereignis aus dem Kalender entfernen {#removing-an-event-from-the-calendar}

Klicken Sie im Kalender auf ein Ereignis und dann auf **Aus Kalender entfernen**. Dadurch wird das Ereignis nur aus diesem Kalender genommen – das Ereignis selbst bleibt in seiner Gruppe. Wenn das Ereignis im Kalender ist, weil die ganze Gruppe hinzugefügt wurde, entfernt diese Aktion alle Ereignisse dieser Gruppe aus dem Kalender (die Ereignisse bleiben jedoch in der Gruppe). Um ein Ereignis endgültig zu löschen, entfernen Sie es im [Gruppenkalender](../groups/group-calendar.md).

:::tip
Gruppen mit Ihrem Kalender zu verbinden ist eine wirkungsvolle Methode, Ereignisse automatisch zu bündeln. Wenn ein Gruppenleiter ein Ereignis zu seiner [Gruppe](../groups/creating-groups.md) hinzufügt, kann es ohne zusätzlichen Aufwand für Sie in den gemeindeweiten Kalender einfließen.
:::

:::info
Wenn Sie einen einzigen Kalender erstellen möchten, der Ereignisse aus vielen Gruppen Ihrer Kirche zusammenführt, lesen Sie [Kuratierter Kalender](./curated-calendar.md) für einen schlankeren Ansatz.
:::

## Ereignisse hinzufügen und bearbeiten {#adding-and-editing-events}

Klicken Sie auf der Detailseite des Kalenders auf **Neues Ereignis**, um ein Ereignis hinzuzufügen, oder klicken Sie im Kalender auf ein Ereignis und dann auf **Bearbeiten**, um es zu ändern. Das Formular **Neues Ereignis** / **Ereignis bearbeiten** enthält folgende Felder:

- **Gruppe** – Die Gruppe, zu der das Ereignis gehört. Reguläre Gruppen werden aufgelistet; Dienstteams nicht. Wenn Ihre Kirche [Ereignisvorlagen](./rooms-resources.md#event-templates) hat, erscheint außerdem ein Feld **Vorlage**: Wählen Sie eine aus, um **Titel**, **Beschreibung**, **Räume** und **Ressourcen** auszufüllen und **Ende** aus der Dauer der Vorlage festzulegen (setzen Sie zuerst **Beginn**; die Dauer wird bei einem Ganztagsereignis ignoriert). Wählen Sie **(keine Vorlage)**, um das Formular unverändert zu lassen.
- **Titel**
- **Ereignisfoto** – Klicken Sie auf **Foto hinzufügen** (oder auf das leere Fotofeld), um ein Bild auszuwählen oder hochzuladen, das im Format 16:9 zugeschnitten wird. Mit **Foto ändern** ersetzen Sie es, mit **Foto entfernen** nehmen Sie es heraus. Das Foto wird oben auf der Seite des Ereignisses auf Ihrer Website angezeigt und als seine Kachel, wenn ein Element Kalender **Kommende Ereignisse** anzeigt (siehe [Ereignisse auf Ihrer Website anzeigen](#showing-events-on-your-website)).
- **Beschreibung** – Wird auf der Seite des Ereignisses auf Ihrer Website angezeigt. Fettschrift, Listen und Links werden unterstützt.
- **Ort** – Optional. Wo das Ereignis stattfindet, wenn es nicht in einem Ihrer gebuchten Räume stattfindet, zum Beispiel „Stadtpark, Pavillon 3“. Er wird im Ereignisdialog im Kalender angezeigt, unter **Wo** auf der Seite des Ereignisses auf Ihrer Website sowie in Kalenderfeeds und der Kalenderdatei des Ereignisses.
- **Beginn** und **Ende**, **Wiederholen** und **Sichtbarkeit** (**Öffentlich** oder **Privat**).
- **Ganztägig** – Aktivieren Sie dies für ein Ereignis ohne feste Uhrzeit. **Beginn** und **Ende** werden zu Datumsauswahlen, und das Ereignis läuft vom Anfang seines ersten Datums bis zum Ende seines letzten.
- **Schlagwörter** – durch Kommas getrennte Bezeichnungen, etwa `youth, students`. Ein Element Kalender auf Ihrer Website lässt sich so einstellen, dass nur Ereignisse mit einem bestimmten Schlagwort angezeigt werden. Dies ist dasselbe Feld **Schlagwörter**, das auch in den Anmeldeeinstellungen des Ereignisses erscheint.
- **Wer Notizen sehen kann** und **Wer Notizen verfassen kann** – legt fest, wer die Notizen des Ereignisses lesen und ergänzen kann (siehe [Notizen zu Ereignissen](#event-notes)). Wählen Sie **Nur Mitarbeitende** (Standard), **Gruppenleitende** (Leitende der Gruppe des Ereignisses) oder **Gruppenmitglieder** (alle Personen in der Gruppe des Ereignisses, einschließlich ihrer Leitenden).
- **Räume** und **Ressourcen** – Reservieren Sie Raum und Ausstattung für das Ereignis. Jede Liste zeigt nur aktive Räume bzw. Ressourcen, gruppiert unter ihren Kategorieüberschriften; ein Raum zeigt Sitzplätze und Beschreibung unter seinem Namen (zum Beispiel *120 Sitzplätze · Projektor und Klavier*). Wählen Sie so viele aus, wie Sie brauchen. Bei einer Ressource, von der Ihre Kirche mehr als eine besitzt, erscheint unter der Liste ein Feld **Menge** mit einem Hinweis wie *3 verfügbar*; geben Sie ein, wie viele das Ereignis braucht (nie mehr, als Sie besitzen). Sobald ein Raum oder eine Ressource ausgewählt ist, können Sie außerdem **Aufbau (Min. vorher)** und **Abbau (Min. nachher)** angeben oder **Eigenes Reservierungsfenster** aktivieren – siehe [Einen Raum oder eine Ressource buchen](./availability.md#booking-a-room-or-resource). Ein Warnhinweis listet Konflikte mit anderen Buchungen oder Sperrzeiten, bevor Sie speichern. Zum Einrichten von Räumen und Ressourcen siehe [Räume, Ressourcen & Terminplanung](./rooms-resources.md).
- **Erinnerungen** – Klappen Sie diesen Abschnitt auf, um vor dem Ereignis Erinnerungen zu versenden. Siehe [Ereigniserinnerungen](./event-reminders.md).

**Gruppe**, **Titel**, **Beginn** und **Ende** sind für ein neues Ereignis Pflichtfelder, und das Ende muss nach dem Beginn liegen. Klicken Sie auf **Speichern**. Um ein Ereignis zu löschen, öffnen Sie es im Editor und klicken Sie auf **Löschen** (beim Löschen eines wiederkehrenden Ereignisses wird zur Bestätigung gefragt, dass die gesamte Serie entfernt wird).

Ein Ereignis, das ein Mitglied über **Ereignis anfragen** in der B1-App angefordert hat, hat keine Gruppe. Wenn Sie es bearbeiten (zum Beispiel über [Genehmigungen](./approvals.md)), zeigt **Gruppe** **(keine Gruppe)**, und Sie können ohne Auswahl speichern oder eine Gruppe wählen, falls es zu einer gehört.

### Wiederkehrende Ereignisse {#repeating-events}

Aktivieren Sie **Wiederholen**, damit das Ereignis wiederkehrt. Legen Sie zuerst **Beginn** fest, denn die Wiederholungsoptionen richten sich danach. Die Felder für die Wiederholung erscheinen unterhalb von **Schlagwörter**:

- **Intervall** und **Häufigkeit** – Wie oft es sich wiederholt: alle *n* **Tage**, **Wochen** oder **Monate**. Zum Beispiel bedeutet 2 und **Woche** alle zwei Wochen.
- Wöchentlich – Schaltflächen für die Wochentage (**S M D M D F S**). Der Wochentag des Beginndatums ist vorausgewählt; klicken Sie auf weitere, um sie hinzuzufügen.
- Monatlich – Das Feld **Am** bietet **Monatlich am Tag** *N* (am selben Datum jeden Monat) oder **Monatlich am** *zweiten Dienstag* (am selben Wochentag jeden Monat, aus dem Beginndatum berechnet).
- **Endet** – **Nie**, **Am** einem **Enddatum** oder **Nach** einer Anzahl **Vorkommen**.

Der Kalender zeigt jedes Datum der Serie, und Raum- sowie Ressourcenbuchungen werden an jedem Datum auf Konflikte geprüft. Um später ein einzelnes Datum zu ändern oder zu entfernen, siehe [Ein Datum eines wiederkehrenden Ereignisses ändern](#changing-one-date-of-a-recurring-event).

### Ein Ereignis duplizieren {#duplicating-an-event}

Um ein ähnliches Ereignis anzulegen, ohne alles neu einzugeben, klicken Sie im Kalender auf das Ereignis und dann auf **Duplizieren**. Ein Formular **Neues Ereignis** öffnet sich, vorausgefüllt aus dem Original:

- Der Titel erhält „(Kopie)“ am Ende.
- Beginn und Ende werden auf das Datum verschoben, auf das Sie geklickt haben. Bei einem wiederkehrenden Ereignis ist das das Vorkommen, auf das Sie geklickt haben, und nicht das erste Datum der Serie.
- Beschreibung, Foto, Ort, Gruppe, **Ganztägig**, Sichtbarkeit, Schlagwörter und Einstellungen für Notizen werden übernommen.
- Dieselben Räume und Ressourcen werden ausgewählt, mit ihren Mengen und etwaigen Aufbau- und Abbauminuten oder eigenem Reservierungsfenster.

Die Kopie wiederholt sich nicht und hat keine Erinnerungen oder Anmeldeeinstellungen. Ändern Sie, was Sie brauchen, und klicken Sie auf **Speichern**. Ihre Raum- und Ressourcenbuchungen sind neue Anfragen, daher gehen alle, die eine Genehmigung brauchen, wie jede andere Buchung an [Genehmigungen](./approvals.md). Nichts wird gespeichert, wenn Sie das Formular ohne Speichern schließen.

### Ein Datum eines wiederkehrenden Ereignisses ändern {#changing-one-date-of-a-recurring-event}

Wenn Sie im Kalender auf ein Datum eines sich wiederholenden Ereignisses und dann auf **Bearbeiten** klicken, fragt B1 beim Speichern oder Löschen, welche Termine geändert werden sollen:

- **Nur dieses Datum** – Nur das Datum, das Sie angeklickt haben. Beim Speichern wird dieses Datum zu einem eigenen einmaligen Ereignis mit Ihren Änderungen, und die übrige Serie bleibt unverändert. Beim Löschen wird nur dieses Datum entfernt, und die Räume und Ressourcen, die die Serie für dieses Datum buchte, werden freigegeben, damit andere Ereignisse sie buchen können und der Kalender [Verfügbarkeit](./availability.md) sie nicht mehr als belegt anzeigt.
- **Dieses und alle folgenden Daten** – Die Serie endet am Tag vor dem angeklickten Datum. Beim Speichern beginnt mit Ihren Änderungen eine neue Serie ab diesem Datum; beim Löschen werden die restlichen Termine entfernt.
- **Alle Daten** – Die gesamte Serie, wie bisher.

Das Formular zeigt das erste Datum der Serie, aber **Nur dieses Datum** und **Dieses und alle folgenden Daten** übertragen Ihre Zeitänderungen auf das angeklickte Datum. Ein abgetrenntes Datum behält die Räume und Ressourcen der Serie, erhält eigene Buchungen und übernimmt keine Erinnerungen der Serie. Wenn Sie ein wiederkehrendes Ereignis öffnen, ohne ein Datum zu wählen (zum Beispiel über **Genehmigungen**), bittet B1 stattdessen um eine Bestätigung, weil das Speichern jeden Termin der Serie aktualisiert.

### Notizen zu Ereignissen {#event-notes}

Jedes Ereignis hat einen eigenen Notizverlauf für Planung und Nachbereitung. Klicken Sie auf der Detailseite des Kalenders auf ein Ereignis; der Dialog zeigt die Details des Ereignisses (einschließlich seines **Ortes**, falls vorhanden), seine Erinnerungen und darunter seine **Notizen**, mit den Schaltflächen **Bearbeiten**, **Duplizieren**, **Teilen**, **Anmeldungen verwalten** und **Aus Kalender entfernen**. Geben Sie eine Notiz ein und veröffentlichen Sie sie, um sie dem Verlauf hinzuzufügen.

Mitarbeitende mit der Berechtigung, Inhalte zu bearbeiten oder Kalender zu verwalten, können Notizen zu Ereignissen immer lesen und verfassen. Die Einstellungen **Wer Notizen sehen kann** und **Wer Notizen verfassen kann** des Ereignisses bestimmen, ob auch die Leitenden oder Mitglieder der Gruppe des Ereignisses dies dürfen.

### Ereignisse auf Ihrer Website anzeigen {#showing-events-on-your-website}

Um einen Kalender auf Ihrer Website anzuzeigen, fügen Sie einer Seite ein Element **Kalender** hinzu und wählen Sie diesen Kalender. Das Element kann einen Monatskalender oder ein Raster mit Kacheln kommender Ereignisse anzeigen und lässt sich auf Ereignisse mit einem bestimmten Schlagwort beschränken. Besucher, die auf ein Ereignis klicken, öffnen dessen eigene Seite. Siehe [Das Element Kalender verwenden](../website/page-editor.md#using-the-calendar-element).

## Anmeldung zu Ereignissen aktivieren {#enabling-event-registration}

Sie können für jedes Kalenderereignis eine Anmeldung aktivieren, damit sich Mitglieder über die B1-Website oder die mobile App anmelden können.

1. Klicken Sie im Kalender auf ein bestehendes Ereignis (legen Sie es zuerst an, falls nötig) und klicken Sie auf **Anmeldungen verwalten**. Die Anmeldeseite des Ereignisses öffnet sich. (Die Schaltfläche **Anmeldung aktivieren** auf der Seite **Anmeldungen** führt Sie zu Ihren Kalendern, um ein Ereignis auszuwählen.)
2. Klicken Sie auf **Einstellungen bearbeiten** und aktivieren Sie dann in der Karte **Anmeldeeinstellungen** die Option **Anmeldung aktivieren**.
3. Konfigurieren Sie die Anmeldeeinstellungen:
   - **Kapazität** (optional) – Legen Sie eine maximale Anzahl an Anmeldungen fest. Leer lassen für unbegrenzt.
   - **Anmeldung öffnet** – Datum und Uhrzeit, ab denen die Anmeldung verfügbar ist.
   - **Anmeldung schließt** – Datum und Uhrzeit, zu denen die Anmeldung endet.
   - **Schlagwörter** – durch Kommas getrennte Bezeichnungen (z. B. „Jugend, Freizeit, VBS“), die helfen, anmeldbare Ereignisse zu kategorisieren.
   - **Anmeldefragen** – Sie können optional ein [Formular](../forms/creating-forms.md) anhängen, damit Angemeldete bei der Anmeldung zusätzliche Fragen beantworten (Ernährungseinschränkungen, T-Shirt-Größe, Notfallkontakt usw.). Wählen Sie **Keine**, um keine Fragen zu stellen.
   - **Warteliste aktivieren** – Wenn das Ereignis voll ist, können zusätzliche Anmeldungen auf eine Warteliste gesetzt werden, statt abgewiesen zu werden. Siehe [Kostenpflichtige Anmeldungen](./paid-registrations.md#waitlist).
   - **Mitglieder können ihre eigene Anmeldung stornieren** – Standardmäßig aktiviert. Schalten Sie es aus, wenn sich Mitglieder zum Stornieren an die Kirche wenden sollen.
   - **Zahlung später erlauben (Bar oder Scheck)** – Mitglieder können sich für ein kostenpflichtiges Ereignis jetzt anmelden und persönlich zahlen. Siehe [Zahlungs- und Stornierungsoptionen](./paid-registrations.md#payment-and-cancellation-options).
   - **Bestätigungsnachricht** – Optionaler Klartext, der der Bestätigungs-E-Mail der Anmeldung hinzugefügt wird, etwa Wegbeschreibung oder was mitzubringen ist.
4. Klicken Sie auf **Einstellungen speichern**.

:::tip
Richten Sie dasselbe Ereignis erneut ein? Klicken Sie oben in der Einstellungskarte auf **Einrichtung von anderem Ereignis kopieren**, um Kapazität, Warteliste, Schlagwörter, Fragen, Teilnehmerarten, Auswahlmöglichkeiten und Rabattcodes aus einem früheren Ereignis zu kopieren. Siehe [Einrichtung von einem anderen Ereignis kopieren](./paid-registrations.md#copying-setup-from-another-event).
:::

Bei kostenpflichtigen Ereignissen können Sie auf derselben Einstellungsseite kostenpflichtige **Teilnehmerarten**, optionale **Auswahlmöglichkeiten** (Zusatzleistungen) und **Rabattcodes** festlegen. Die Zahlung wird über den Zahlungsanbieter Ihrer Kirche abgewickelt. Die vollständige Anleitung finden Sie unter [Kostenpflichtige Anmeldungen](./paid-registrations.md).

Sobald die Anmeldung aktiviert ist, sehen Mitglieder eine Schaltfläche **Für dieses Ereignis anmelden**, wenn sie das Ereignis auf [B1.church oder in der B1-App](../../b1-church/events/registering.md) ansehen. Wenn Sie ein Formular angehängt haben, sehen Angemeldete während der Anmeldung einen Schritt **Fragen**, und ihre Antworten werden mit ihrer Anmeldung gespeichert.

:::info
Anmeldefragen funktionieren nur mit Formularen, die **nicht** als Eingeschränkt markiert sind. Ein eingeschränktes Formular wird bei der Anmeldung automatisch übersprungen, statt angezeigt zu werden. Verwenden Sie daher für Fragen an ein Ereignis ein nicht eingeschränktes Formular.
:::

### Den Link zu einem Ereignis teilen {#sharing-an-event-link}

Um Personen einzuladen, die nicht in der Datenbank Ihrer Gemeinde stehen, teilen Sie die eigene Seite des Ereignisses. Klicken Sie im Kalender auf das Ereignis und dann auf **Teilen**, oder klicken Sie auf der Anmeldeseite des Ereignisses auf **Teilen**. Ein Dialog zeigt den Link des Ereignisses und einen QR-Code: Klicken Sie auf das Kopiersymbol, um den Link zu kopieren, oder auf **PNG herunterladen**, um den QR-Code für einen Flyer oder eine Folie zu speichern. Wer den Link hat, kann das Ereignis sehen, es zu seinem Kalender hinzufügen und sich – wenn die Anmeldung aktiviert ist – mit nur Namen und E-Mail-Adresse als Gast anmelden.

Ein Ereignis mit der Sichtbarkeit **Privat** bleibt aus dem Kalender Ihrer Website ausgeblendet, kann aber geteilt werden, sobald die Anmeldung aktiviert ist. Ein privates Ereignis ohne Anmeldung hat keine öffentliche Seite und daher keine Schaltfläche **Teilen**.

In der B1-App haben Ereignisse im Kalender einer Gruppe einen Link **Teilen**, der das Teilen-Menü des Telefons mit demselben Link öffnet.

### Anmeldungen verwalten {#managing-registrations}

Wählen Sie im Sprungmenü **Kalender > Anmeldungen**, um jedes Ereignis mit aktivierter Anmeldung und seine Auslastung zu sehen, und klicken Sie dann auf ein Ereignis, um seine Teilnehmerliste zu bearbeiten: Teilnehmende hinzufügen, nach Status oder Art filtern, Antworten ansehen, eine CSV exportieren sowie Anmeldungen stornieren, wiederherstellen, nachrücken lassen oder löschen. Für die Liste ist die Berechtigung **Anmeldungen anzeigen** nötig, zum Ändern **Anmeldungen bearbeiten**. Die vollständige Anleitung finden Sie unter [Anmeldungen verwalten](./managing-registrations.md) und für Zahlungen und Rückerstattungen unter [Kostenpflichtige Anmeldungen](./paid-registrations.md).

:::tip
Nutzen Sie den Fortschrittsbalken der Kapazität auf der Seite Anmeldungen, um zu verfolgen, wie schnell sich Ereignisse füllen. Der Balken wird rot, wenn ein Ereignis die Kapazität erreicht oder überschreitet.
:::

## Nächste Schritte {#next-steps}

- [Kuratierter Kalender](./curated-calendar.md) – Einen Kalender erstellen, der aus mehreren Gruppen schöpft
- [Anmeldungen verwalten](./managing-registrations.md) – Teilnehmerliste bearbeiten: hinzufügen, filtern, exportieren, stornieren, wiederherstellen und nachrücken lassen
- [Kostenpflichtige Anmeldungen](./paid-registrations.md) – Teilnehmerarten, Zusatzauswahl, Rabattcodes, Zahlungen und Wartelisten
- [Ereigniserinnerungen](./event-reminders.md) – Gruppenmitglieder oder Angemeldete vor dem Ereignis erinnern
- [Anleitung zur Veranstaltungsanmeldung](../guides/event-registration.md) – Schritt-für-Schritt-Anleitung zur Einrichtung der Veranstaltungsanmeldung
- [Übersicht Kalender](./index.md) – Zurück zur Übersicht der Kalender

---
title: "Kalender erstellen"
description: "Erstellen Sie in B1 Admin einen Kalender, verbinden Sie Gruppen oder importieren Sie .ics-Dateien und verwalten Sie Veranstaltungen, Anmeldungen und Notizen an einem Ort."
---

# Kalender erstellen

<div class="article-intro">

Wenn Sie in B1 Admin einen Kalender erstellen, können Sie eine übersichtliche Ansicht von Veranstaltungen zusammenstellen, indem Sie eine oder mehrere Gruppen verbinden. Veranstaltungen werden von den Gruppenleitenden innerhalb ihrer Gruppen verwaltet, und Ihr Kalender zeigt diese Veranstaltungen an einem Ort. Administratoren mit Bearbeitungsrechten können Veranstaltungen für jede Gruppe hinzufügen oder bearbeiten. Gruppenleitende ohne Administratorrechte können nur Veranstaltungen für Gruppen verwalten, die sie leiten.

</div>

## Schulungsvideo

<YouTube id="kJRCaFK2deU" title="Creating Calendars, Events, and Room Bookings in B1" next="Event Registration and Paid Events in B1" nextUrl="/docs/b1-admin/calendars/paid-registrations" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie die [Gruppen](../groups/creating-groups.md) ein, deren Veranstaltungen Sie in Ihren Kalender aufnehmen möchten
- Sie benötigen die Berechtigung **Inhalte bearbeiten**

</div>

## Einen neuen Kalender erstellen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links), klappen Sie **Kalender** auf und klicken Sie auf **Kalender**.
2. Klicken Sie oben auf der Seite auf **Kalender hinzufügen**. Das Formular für den neuen Kalender öffnet sich unterhalb der Kalenderliste.
3. Geben Sie einen **Kalendernamen** ein (zum Beispiel „Veranstaltungen der Jugendarbeit“ oder „Hauptkalender der Gemeinde“).
4. Klicken Sie auf **Erstellen**, um Ihren neuen Kalender zu speichern.

Um einen Kalender später umzubenennen oder zu löschen, bewegen Sie die Maus über seine Zeile auf der Seite Kalender und klicken Sie auf **Bearbeiten** (oder klicken Sie auf der Detailseite des Kalenders auf **Bearbeiten**).

## Die Detailseite des Kalenders {#the-calendar-detail-page}

Nachdem Sie einen Kalender erstellt haben, klicken Sie auf seinen Namen (oder bewegen Sie die Maus über seine Zeile und klicken Sie auf **Veranstaltungen verwalten**), um die Detailseite zu öffnen. Diese Seite hat zwei Hauptbereiche:

- **Linke Spalte** -- Der Name des Kalenders mit seinen Aktionen (**Neue Veranstaltung**, **Bearbeiten**, **.ics importieren**, **Drucken** und **Einbettungscode**), ein Link zu ausstehenden Genehmigungen und die Liste **Gruppen im Kalender**, die zeigt, welche Gruppen in diesen Kalender aufgenommen sind. Klicken Sie neben einer Gruppe auf **Entfernen**, um sie aus dem Kalender zu nehmen.
- **Hauptbereich** -- Die Ansicht **Kalenderveranstaltungen** mit Veranstaltungen aus verbundenen Gruppen. Darüber stehen die Schaltflächen **Abonnieren** und **Gruppe hinzufügen**. Mit **Heute**, **Zurück**, **Weiter** und den Ansichten **Monat**, **Woche**, **Tag** und **Agenda** navigieren Sie. Jede Veranstaltung wird in der Farbe ihrer Gruppe dargestellt. Die Farben werden automatisch vergeben, und eine Gruppe behält in jedem Kalender dieselbe Farbe.

Klicken Sie auf **Drucken**, um einen Monat zum Ausdrucken zu erhalten. Der Ausdruck beginnt mit dem Logo Ihrer Gemeinde für helle Hintergründe (aus [Erscheinungsbild](../website/appearance.md), falls Sie eines festgelegt haben), dem Namen der Gemeinde und dem Namen des Kalenders. Veranstaltungsnamen werden auf mehrere Zeilen umbrochen, statt abgeschnitten zu werden, und die Gruppenfarben bleiben erhalten.

## Gruppen verbinden

Gruppen mit Veranstaltungen im Kalender erscheinen automatisch in der Liste **Gruppen im Kalender** auf der linken Seite der Detailseite.

1. Klicken Sie oberhalb des Kalenders auf **Gruppe hinzufügen**, um dem Kalender eine Gruppe zuzuordnen.
2. Wählen Sie die Gruppe unter **Gruppe auswählen**. Die Liste enthält alle regulären Gruppen Ihrer Gemeinde (die auf der Seite [Gruppen](../groups/creating-groups.md) angelegt wurden), nicht nur die Gruppen, denen Sie angehören. Dienstteams werden nicht aufgeführt.
3. Wählen Sie **Alle Veranstaltungen der Gruppe hinzufügen** oder **Bestimmte Veranstaltungen hinzufügen** und klicken Sie dann auf jede gewünschte Veranstaltung im kleinen Kalender, der erscheint („Zum Hinzufügen klicken“). Eine ausgewählte Veranstaltung wird grün, und ein erneuter Klick hebt die Auswahl wieder auf. Hier werden nur die **öffentlichen** Veranstaltungen der Gruppe angeboten. Hat die Gruppe keine öffentlichen Veranstaltungen, zeigt das Dialogfeld „Keine Veranstaltungen gefunden“.
4. Klicken Sie auf **Speichern**.

Jede Veranstaltung erscheint nur einmal im Kalender. Wenn Sie eine ganze Gruppe hinzufügen, werden bereits einzeln hinzugefügte Veranstaltungen dieser Gruppe in den Gruppeneintrag übernommen. Bestimmte Veranstaltungen einer Gruppe auszuwählen, die bereits im Kalender ist, fügt nichts Neues hinzu. Unter **Gruppen im Kalender** werden nur Gruppen aufgeführt, die als Ganzes hinzugefügt wurden.

### Eine .ics-Datei importieren

Verwenden Sie **.ics importieren**, um Veranstaltungen aus Google Kalender, Outlook, Apple Kalender, Planning Center oder einem anderen Programm zu übernehmen, das eine `.ics`-Datei exportieren kann.

1. Exportieren Sie den Kalender aus dem anderen Programm als `.ics`-Datei.
2. Klicken Sie auf der Detailseite des Kalenders auf **.ics importieren**. Das Dialogfeld **Kalender aus .ics importieren** öffnet sich.
3. Wählen Sie die **Gruppe**, zu der die importierten Veranstaltungen gehören sollen. Es werden nur reguläre Gruppen aufgeführt.
4. Klicken Sie auf **.ics-Datei auswählen** und wählen Sie die Datei aus, oder fügen Sie den Inhalt der Datei in **Oder .ics-Inhalt hier einfügen** ein.
5. Klicken Sie auf **Importieren**. Eine Meldung wie „42 Veranstaltungen importiert.“ bestätigt das Ergebnis. Danach ist **Importieren** für diese Datei deaktiviert, damit Sie sie nicht doppelt importieren. Wählen Sie eine andere Datei oder Gruppe, um erneut zu importieren.
6. Klicken Sie auf **Schließen**.

Jede Veranstaltung behält aus der Datei ihren Titel, ihre Beschreibung, ihren Ort, Beginn und Ende, die Ganztägig-Markierung und die Wiederholungsregel. Veranstaltungen ohne Titel heißen „(ohne Titel)“, und aus einer Datei werden bis zu 500 Veranstaltungen importiert. Importierte Veranstaltungen werden in der gewählten Gruppe als **Öffentlich** angelegt. Die Gruppe wird diesem Kalender als Ganzes hinzugefügt, damit die Veranstaltungen sofort erscheinen. Enthält die Datei keine Veranstaltungen, sehen Sie „Keine Veranstaltungen in der Datei gefunden.“. Kann die Datei nicht gelesen werden, erscheint „Import fehlgeschlagen. Bitte prüfen Sie den Inhalt der Datei.“.

:::info
Ein Import erstellt echte Veranstaltungen in der Gruppe, genau so, als hätte eine Leitung sie selbst eingegeben. Wenn Sie einen Kalender übernehmen möchten, der sich laufend ändert, verweisen Sie die Personen stattdessen auf einen [Abonnement-Link](./curated-calendar.md#sharing-your-calendar) und importieren Sie nur einmal.
:::

### Eine Veranstaltung aus dem Kalender entfernen

Klicken Sie im Kalender auf eine Veranstaltung und dann auf **Aus Kalender entfernen**. Dadurch wird die Veranstaltung nur aus diesem Kalender genommen. Die Veranstaltung selbst bleibt in ihrer Gruppe. Ist die Veranstaltung im Kalender, weil die ganze Gruppe hinzugefügt wurde, entfernt dies alle Veranstaltungen dieser Gruppe aus diesem Kalender (sie bleiben aber in der Gruppe). Um eine Veranstaltung endgültig zu löschen, entfernen Sie sie im [Kalender der Gruppe](../groups/group-calendar.md).

:::tip
Gruppen mit Ihrem Kalender zu verbinden ist eine wirkungsvolle Methode, Veranstaltungen automatisch zusammenzuführen. Wenn eine Gruppenleitung eine Veranstaltung zu ihrer [Gruppe](../groups/creating-groups.md) hinzufügt, kann sie ohne zusätzlichen Aufwand in Ihren gemeindeweiten Kalender übernommen werden.
:::

:::info
Wenn Sie einen einzigen Kalender erstellen möchten, der Veranstaltungen aus vielen Gruppen der Gemeinde bündelt, finden Sie unter [Kuratierter Kalender](./curated-calendar.md) einen schlankeren Weg.
:::

## Veranstaltungen hinzufügen und bearbeiten {#adding-and-editing-events}

Klicken Sie auf der Detailseite des Kalenders auf **Neue Veranstaltung**, um eine Veranstaltung hinzuzufügen, oder klicken Sie im Kalender auf eine Veranstaltung und dann auf **Bearbeiten**, um sie zu ändern. Das Formular **Neue Veranstaltung** / **Veranstaltung bearbeiten** hat folgende Felder:

- **Gruppe** -- Die Gruppe, zu der die Veranstaltung gehört. Reguläre Gruppen werden aufgeführt, Dienstteams nicht. Hat Ihre Gemeinde [Veranstaltungsvorlagen](./rooms-resources.md#event-templates), erscheint außerdem ein Feld **Vorlage**. Wählen Sie eine Vorlage, um **Titel**, **Beschreibung**, **Räume** und **Ressourcen** auszufüllen und **Ende** aus der Dauer der Vorlage zu berechnen (legen Sie zuerst **Beginn** fest; die Dauer wird bei einer ganztägigen Veranstaltung ignoriert). Wählen Sie **(keine Vorlage)**, um das Formular unverändert zu lassen.
- **Titel**
- **Veranstaltungsfoto** -- Klicken Sie auf **Foto hinzufügen** (oder auf das leere Fotofeld), um ein Bild auszuwählen oder hochzuladen. Es wird auf ein breites Format im Verhältnis 16:9 zugeschnitten. Klicken Sie auf **Foto ändern**, um es zu ersetzen, oder auf **Foto entfernen**, um es zu löschen. Das Foto wird oben auf der Seite der Veranstaltung auf Ihrer Website angezeigt und als Kachel, wenn ein Kalender-Element **Kommende Veranstaltungen** anzeigt (siehe [Veranstaltungen auf Ihrer Website anzeigen](#showing-events-on-your-website)).
- **Beschreibung** -- Wird auf der Seite der Veranstaltung auf Ihrer Website angezeigt. Fetter Text, Listen und Links werden unterstützt.
- **Ort** -- Optional. Wo die Veranstaltung stattfindet, wenn es nicht einer Ihrer gebuchten Räume ist, zum Beispiel „Stadtpark, Unterstand 3“. Er wird im Dialogfeld der Veranstaltung im Kalender unter **Wo** angezeigt, auf der Seite der Veranstaltung auf Ihrer Website sowie in Kalenderfeeds und der Kalenderdatei der Veranstaltung.
- **Beginn** und **Ende**, **Wiederholung** und **Sichtbarkeit** (**Öffentlich** oder **Privat**).
- **Ganztägig** -- Aktivieren Sie dies für eine Veranstaltung ohne feste Uhrzeit. **Beginn** und **Ende** werden zu Datumsauswahlen, und die Veranstaltung läuft vom Anfang ihres ersten Tages bis zum Ende ihres letzten Tages.
- **Schlagwörter** -- Durch Kommas getrennte Bezeichnungen, zum Beispiel `Jugend, Schüler`. Ein Kalender-Element auf Ihrer Website kann so eingestellt werden, dass nur Veranstaltungen mit einem bestimmten Schlagwort angezeigt werden. Es ist dasselbe Feld **Schlagwörter**, das auch in den Anmeldeeinstellungen der Veranstaltung erscheint.
- **Wer kann Notizen sehen** und **Wer kann Notizen schreiben** -- Wer die Notizen der Veranstaltung lesen und ergänzen darf (siehe [Notizen zu Veranstaltungen](#event-notes)). Wählen Sie **Nur Mitarbeitende** (Standard), **Gruppenleitende** (Leitende der Gruppe der Veranstaltung) oder **Gruppenmitglieder** (alle in der Gruppe der Veranstaltung, einschließlich der Leitenden).
- **Räume** und **Ressourcen** -- Reservieren Sie Raum und Ausstattung für die Veranstaltung. Jede Liste zeigt nur aktive Räume oder Ressourcen, gruppiert unter ihren Kategorien. Ein Raum zeigt seine Plätze und Beschreibung unter seinem Namen (zum Beispiel *120 Plätze · Projektor und Klavier*). Wählen Sie so viele aus, wie Sie benötigen. Bei einer Ressource, von der Ihre Gemeinde mehr als ein Exemplar besitzt, erscheint unter der Liste ein Feld **Anzahl** mit einem Hinweis wie *3 verfügbar*. Geben Sie ein, wie viele die Veranstaltung braucht (nie mehr, als Sie besitzen). Sobald ein Raum oder eine Ressource ausgewählt ist, können Sie außerdem **Aufbau (Min. vorher)** und **Abbau (Min. nachher)** angeben oder **Benutzerdefiniertes Reservierungsfenster** einschalten -- siehe [Einen Raum oder eine Ressource buchen](./availability.md#booking-a-room-or-resource). Eine Warnung listet vor dem Speichern alle Konflikte mit anderen Buchungen oder Sperrzeiten auf. Siehe [Räume, Ressourcen & Planung](./rooms-resources.md), um Räume und Ressourcen einzurichten.
- **Erinnerungen** -- Klappen Sie diesen Abschnitt auf, um vor der Veranstaltung Erinnerungen zu senden. Siehe [Erinnerungen für Veranstaltungen](./event-reminders.md).

**Gruppe**, **Titel**, **Beginn** und **Ende** sind für eine neue Veranstaltung erforderlich, und das Ende muss nach dem Beginn liegen. Klicken Sie auf **Speichern**. Um eine Veranstaltung zu löschen, öffnen Sie sie im Editor und klicken Sie auf **Löschen** (beim Löschen einer wiederkehrenden Veranstaltung werden Sie gebeten zu bestätigen, dass die gesamte Reihe entfernt wird).

Eine Veranstaltung, die ein Mitglied über **Veranstaltung anfragen** in der B1-App angefragt hat, hat keine Gruppe. Wenn Sie sie bearbeiten (zum Beispiel über [Genehmigungen](./approvals.md)), zeigt **Gruppe** **(keine Gruppe)**. Sie können ohne Auswahl speichern oder eine Gruppe wählen, falls sie zu einer gehört.

### Wiederkehrende Veranstaltungen {#repeating-events}

Setzen Sie ein Häkchen bei **Wiederholt sich**, damit die Veranstaltung sich wiederholt. Legen Sie zuerst **Beginn** fest, denn die Wiederholungsoptionen richten sich danach. Die Felder für die Wiederholung erscheinen unter **Schlagwörtern**:

- **Intervall** und **Häufigkeit** -- Wie oft sie sich wiederholt: alle *n* **Tage**, **Wochen** oder **Monate**. Zum Beispiel bedeutet 2 und **Woche** alle zwei Wochen.
- Wöchentlich -- Schaltflächen für die Wochentage (**S M D M D F S**). Der Wochentag des Beginndatums ist bereits ausgewählt. Klicken Sie auf weitere, um sie hinzuzufügen.
- Monatlich -- Das Feld **Am** bietet **Monatlich am Tag** *N* (dasselbe Datum jeden Monat) oder **Monatlich am** *zweiten Dienstag* (derselbe Wochentag jeden Monat, berechnet aus dem Beginndatum).
- **Endet** -- **Nie**, **Am** einem **Enddatum** oder **Nach** einer Anzahl von **Vorkommen**.

Der Kalender zeigt jeden Termin der Reihe an, und Raum- und Ressourcenbuchungen werden an jedem Termin auf Konflikte geprüft. Um später einen einzelnen Termin zu ändern oder zu entfernen, siehe [Einen Termin einer wiederkehrenden Veranstaltung ändern](#changing-one-date-of-a-recurring-event).

### Eine Veranstaltung duplizieren {#duplicating-an-event}

Um eine ähnliche Veranstaltung zu erstellen, ohne alles neu einzutippen, klicken Sie im Kalender auf die Veranstaltung und dann auf **Duplizieren**. Es öffnet sich ein Formular **Neue Veranstaltung**, das mit den Angaben des Originals ausgefüllt ist:

- Der Titel erhält am Ende den Zusatz „(Kopie)“.
- Beginn und Ende werden auf das Datum verschoben, das Sie angeklickt haben. Bei einer wiederkehrenden Veranstaltung ist das der Termin, den Sie angeklickt haben, und nicht das erste Datum der Reihe.
- Beschreibung, Foto, Ort, Gruppe, **Ganztägig**, Sichtbarkeit, Schlagwörter und Einstellungen für Notizen werden übernommen.
- Dieselben Räume und Ressourcen werden ausgewählt, mit ihren Anzahlen sowie allen Minuten für Aufbau und Abbau oder dem benutzerdefinierten Reservierungsfenster.

Die Kopie wiederholt sich nicht und hat keine Erinnerungen oder Anmeldeeinstellungen. Ändern Sie, was Sie brauchen, und klicken Sie auf **Speichern**. Ihre Raum- und Ressourcenbuchungen sind neue Anfragen. Diejenigen, die eine Genehmigung brauchen, landen wie jede andere Buchung unter [Genehmigungen](./approvals.md). Wird das Formular ohne Speichern geschlossen, wird nichts gespeichert.

### Einen Termin einer wiederkehrenden Veranstaltung ändern {#changing-one-date-of-a-recurring-event}

Wenn Sie im Kalender einen Termin einer wiederkehrenden Veranstaltung anklicken und dann auf **Bearbeiten**, fragt das Speichern oder Löschen, welche Termine geändert werden sollen:

- **Nur dieser Termin** -- Nur der Termin, den Sie angeklickt haben. Beim Speichern wird dieser Termin zu einer eigenständigen einmaligen Veranstaltung mit Ihren Änderungen, und der Rest der Reihe bleibt unverändert. Beim Löschen wird nur dieser Termin entfernt, und die Räume und Ressourcen, die die Reihe für diesen Termin gebucht hat, werden freigegeben. Andere Veranstaltungen können sie dann buchen, und der Kalender [Verfügbarkeit](./availability.md) zeigt sie nicht mehr als belegt.
- **Dieser und alle folgenden Termine** -- Die Reihe endet am Tag vor dem Termin, den Sie angeklickt haben. Beim Speichern beginnen Ihre Änderungen eine neue Reihe ab diesem Termin. Beim Löschen werden die verbleibenden Termine entfernt.
- **Alle Termine** -- Die gesamte Reihe wie bisher.

Das Formular zeigt das erste Datum der Reihe, aber **Nur dieser Termin** und **Dieser und alle folgenden Termine** übertragen Ihre Zeitänderungen auf den Termin, den Sie angeklickt haben. Ein abgetrennter Termin behält die Räume und Ressourcen der Reihe, erhält eigene Buchungen und übernimmt keine Erinnerungen der Reihe. Wenn Sie eine wiederkehrende Veranstaltung öffnen, ohne einen Termin auszuwählen (zum Beispiel aus **Genehmigungen**), fragt B1 stattdessen nach einer Bestätigung, da das Speichern jeden Termin der Reihe aktualisiert.

### Notizen zu Veranstaltungen {#event-notes}

Jede Veranstaltung hat ihren eigenen Notizverlauf für Planung und Nachverfolgung. Klicken Sie auf der Detailseite des Kalenders auf eine Veranstaltung. Das Dialogfeld zeigt die Details der Veranstaltung (einschließlich ihres **Orts**, falls vorhanden), ihre Erinnerungen und unten ihre **Notizen**, dazu die Schaltflächen **Bearbeiten**, **Duplizieren**, **Teilen**, **Anmeldungen verwalten** und **Aus Kalender entfernen**. Geben Sie eine Notiz ein und veröffentlichen Sie sie, um sie dem Verlauf hinzuzufügen.

Mitarbeitende mit der Berechtigung, Inhalte zu bearbeiten oder Kalender zu verwalten, können Notizen zu Veranstaltungen immer lesen und schreiben. Die Einstellungen **Wer kann Notizen sehen** und **Wer kann Notizen schreiben** der Veranstaltung legen fest, ob auch die Leitenden oder die Mitglieder der Gruppe der Veranstaltung dies können.

### Veranstaltungen auf Ihrer Website anzeigen {#showing-events-on-your-website}

Um einen Kalender auf Ihrer Website zu zeigen, fügen Sie einer Seite ein Element **Kalender** hinzu und wählen Sie diesen Kalender. Das Element kann einen Monatskalender oder ein Raster mit Kacheln kommender Veranstaltungen anzeigen und sich auf Veranstaltungen mit einem bestimmten Schlagwort beschränken. Besucher, die auf eine Veranstaltung klicken, öffnen deren eigene Seite. Siehe [Das Kalender-Element verwenden](../website/page-editor.md#using-the-calendar-element).

## Anmeldung zu Veranstaltungen aktivieren {#enabling-event-registration}

Sie können für jede Veranstaltung im Kalender eine Anmeldung aktivieren, damit sich Mitglieder über die Website oder die mobile App der B1 anmelden können.

1. Klicken Sie im Kalender auf eine bestehende Veranstaltung (erstellen Sie sie zuerst, falls nötig) und klicken Sie auf **Anmeldungen verwalten**. Die Anmeldeseite der Veranstaltung öffnet sich. (Die Schaltfläche **Anmeldung aktivieren** auf der Seite **Anmeldungen** führt Sie zu Ihren Kalendern, damit Sie eine Veranstaltung auswählen können.)
2. Klicken Sie auf **Einstellungen bearbeiten** und schalten Sie in der Karte **Anmeldeeinstellungen** **Anmeldung aktivieren** ein.
3. Konfigurieren Sie die Anmeldeeinstellungen:
   - **Kapazität** (optional) -- Legen Sie die maximale Anzahl an Personen fest. Jede Person auf einer Anmeldung zählt mit, sodass eine Familie mit vier Personen vier Plätze belegt. Leer lassen für unbegrenzt.
   - **Anmeldung öffnet** -- Datum und Uhrzeit, ab denen die Anmeldung möglich ist.
   - **Anmeldung schließt** -- Datum und Uhrzeit, zu denen die Anmeldung endet.
   - **Schlagwörter** -- Durch Kommas getrennte Bezeichnungen (z. B. „Jugend, Freizeit, Kinderbibelwoche“), um anmeldbare Veranstaltungen zu kategorisieren.
   - **Fragen zur Anmeldung** -- Optional können Sie ein [Formular](../forms/creating-forms.md) anhängen, damit Teilnehmende bei der Anmeldung zusätzliche Fragen beantworten (Ernährungseinschränkungen, T-Shirt-Größe, Notfallkontakt usw.). Wählen Sie **Keine**, um keine Fragen zu stellen.
   - **Warteliste aktivieren** -- Ist die Veranstaltung voll, können weitere Interessierte auf eine Warteliste gesetzt werden, statt abgewiesen zu werden. Siehe [Bezahlte Anmeldungen](./paid-registrations.md#waitlist).
   - **Mitglieder können ihre eigene Anmeldung stornieren** -- Standardmäßig eingeschaltet. Schalten Sie es aus, wenn Mitglieder die Gemeinde kontaktieren sollen, um zu stornieren.
   - **Zahlung später erlauben (Bar oder Scheck)** -- Mitglieder können sich für eine kostenpflichtige Veranstaltung jetzt anmelden und persönlich bezahlen. Siehe [Zahlungs- und Stornierungsoptionen](./paid-registrations.md#payment-and-cancellation-options).
   - **Bestätigungsnachricht** -- Optionaler Klartext, der der Bestätigungs-E-Mail der Anmeldung hinzugefügt wird, zum Beispiel eine Wegbeschreibung oder was mitzubringen ist.
4. Klicken Sie auf **Einstellungen speichern**.

:::tip
Richten Sie dieselbe Veranstaltung erneut ein? Klicken Sie oben in der Einstellungskarte auf **Einrichtung von anderer Veranstaltung kopieren**, um Kapazität, Warteliste, Schlagwörter, Fragen, Teilnehmerarten, Auswahlmöglichkeiten und Rabattcodes aus einer früheren Veranstaltung zu übernehmen. Siehe [Einrichtung aus einer anderen Veranstaltung kopieren](./paid-registrations.md#copying-setup-from-another-event).
:::

Bei kostenpflichtigen Veranstaltungen können Sie auf derselben Einstellungsseite preisierte **Teilnehmerarten**, optionale **Auswahlmöglichkeiten** (Zusatzleistungen) und **Rabattcodes** festlegen. Die Zahlung wird über den Zahlungsdienst Ihrer Gemeinde abgewickelt. Die vollständige Anleitung finden Sie unter [Bezahlte Anmeldungen](./paid-registrations.md).

Sobald die Anmeldung aktiviert ist, sehen Mitglieder eine Schaltfläche **Für diese Veranstaltung anmelden**, wenn sie die Veranstaltung auf [B1.church oder in der B1 App](../../b1-church/events/registering.md) ansehen. Haben Sie ein Formular angehängt, sehen Anmeldende während der Anmeldung einen Schritt **Fragen**, und ihre Antworten werden mit ihrer Anmeldung gespeichert.

:::info
Fragen zur Anmeldung funktionieren nur mit Formularen, die **nicht** als eingeschränkt markiert sind. Ein eingeschränktes Formular wird bei der Anmeldung automatisch übersprungen statt angezeigt. Verwenden Sie deshalb ein nicht eingeschränktes Formular, wenn Sie einer Veranstaltung Fragen zuordnen.
:::

### Den Link einer Veranstaltung teilen {#sharing-an-event-link}

Um Personen einzuladen, die nicht in Ihrer Gemeindedatenbank sind, teilen Sie die eigene Seite der Veranstaltung. Klicken Sie im Kalender auf die Veranstaltung und dann auf **Teilen** oder klicken Sie auf der Anmeldeseite der Veranstaltung auf **Teilen**. Ein Dialogfeld zeigt den Link der Veranstaltung und einen QR-Code. Klicken Sie auf das Kopiersymbol, um den Link zu kopieren, oder auf **PNG herunterladen**, um den QR-Code für einen Flyer oder eine Folie zu speichern. Jeder mit dem Link kann die Veranstaltung sehen, sie zu seinem Kalender hinzufügen und sich bei eingeschalteter Anmeldung mit nur einem Namen und einer E-Mail-Adresse als Gast anmelden.

Eine **private** Veranstaltung bleibt aus dem Kalender Ihrer Website heraus, kann aber geteilt werden, sobald die Anmeldung aktiviert ist. Eine private Veranstaltung ohne Anmeldung hat keine öffentliche Seite und daher keine Schaltfläche **Teilen**.

In der B1 App haben Veranstaltungen im Kalender einer Gruppe einen Link **Teilen**, der das Teilen-Menü des Telefons mit demselben Link öffnet.

### Anmeldungen verwalten

Wählen Sie im Sprungmenü **Kalender > Anmeldungen**, um jede Veranstaltung mit aktivierter Anmeldung und ihren Füllstand zu sehen. Klicken Sie dann auf eine Veranstaltung, um ihre Teilnehmerliste zu bearbeiten: Teilnehmende hinzufügen, nach Status oder Art filtern, Antworten ansehen, eine CSV-Datei exportieren und Anmeldungen stornieren, wiederherstellen, nachrücken lassen oder löschen. Für die Teilnehmerliste benötigen Sie die Berechtigung **Anmeldungen ansehen**, zum Ändern die Berechtigung **Anmeldungen bearbeiten**. Die vollständige Anleitung finden Sie unter [Anmeldungen verwalten](./managing-registrations.md), Zahlungen und Rückerstattungen unter [Bezahlte Anmeldungen](./paid-registrations.md).

:::tip
Nutzen Sie den Fortschrittsbalken der Kapazität auf der Seite Anmeldungen, um zu verfolgen, wie schnell sich Veranstaltungen füllen. Der Balken wird rot, wenn eine Veranstaltung die Kapazität erreicht oder überschreitet.
:::

## Nächste Schritte

- [Kuratierter Kalender](./curated-calendar.md) -- Einen Kalender erstellen, der Veranstaltungen aus mehreren Gruppen bezieht
- [Anmeldungen verwalten](./managing-registrations.md) -- Die Teilnehmerliste bearbeiten: Teilnehmende hinzufügen, filtern, exportieren, stornieren, wiederherstellen und nachrücken lassen
- [Bezahlte Anmeldungen](./paid-registrations.md) -- Teilnehmerarten, Zusatzauswahl, Rabattcodes, Zahlungen und Wartelisten
- [Erinnerungen für Veranstaltungen](./event-reminders.md) -- Gruppenmitglieder oder Angemeldete vor der Veranstaltung erinnern
- [Anleitung zur Veranstaltungsanmeldung](../guides/event-registration.md) -- Schritt-für-Schritt-Anleitung zum Einrichten der Veranstaltungsanmeldung
- [Übersicht Kalender](./index.md) -- Zurück zur Übersicht der Kalender

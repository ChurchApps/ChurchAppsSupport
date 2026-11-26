---
title: "Zapier"
description: "Verbinden Sie B1 Admin mit Zapier, um Automatisierungen bei neuen Personen, Spenden und Gruppenmitgliedern zu starten und Datensätze ohne Programmierung zurück nach B1 zu schreiben."
---

# Zapier

<div class="article-intro">

Die offizielle B1.church-App in Zapier lässt einen Zap auf Ereignisse in Ihrer Gemeinde reagieren (neue Person, neue Spende, neues Gruppenmitglied, …) und Datensätze zurück nach B1 schreiben. Keine Programmierung, keine eigene Infrastruktur: Sie richten es im Drag-and-drop-Editor von Zapier ein, fügen einen API-Schlüssel ein und schalten den Zap ein.

</div>

:::caution Wartet auf die Freigabe durch Zapier
Die B1.church-App ist fertiggestellt und funktioniert, wartet aber noch auf die Prüfung durch Zapier, bevor sie öffentlich im App-Verzeichnis des Zap-Editors erscheint. Bis sie freigegeben ist, können nur eingeladene Konten sie nutzen. Alles Folgende beschreibt, wie sie nach der Freigabe funktionieren wird.
:::

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Ein [Zapier](https://zapier.com)-Konto (der kostenlose Tarif reicht für einige wenige Zaps)
- Eine Gemeindeadministration mit der Berechtigung **Einstellungen bearbeiten** in B1Admin (dort erstellen Sie einen API-Schlüssel)
- Eine Vorstellung davon, was Sie erreichen möchten – z. B. „Wenn in B1 eine Person angelegt wird, füge sie meiner Mailchimp-Liste hinzu“

</div>

## Auslöser, Aktionen und Suchen {#triggers-and-actions}

### Auslöser

Es gibt einen Auslöser für jedes B1-[Webhook-Ereignis](../../developer/api/webhooks.md#event-catalog), insgesamt 25. Jeder Auslöser benötigt den Bereich **`settings:write`**, weil das Einschalten des Zaps einen Webhook dafür registriert. Die letzte Spalte nennt den zusätzlichen Bereich, mit dem Zapier beim Testen des Auslösers echte Datensätze aus Ihrer Gemeinde laden kann. Ohne diesen Bereich oder dort, wo die Spalte *nur Beispiel* angibt, verwendet der Test ein eingebautes Beispiel, und der Auslöser funktioniert trotzdem.

| Auslöser | B1-Ereignis | Wird ausgelöst, wenn | Bereich für echte Testdatensätze |
|---|---|---|---|
| Neue Person | `person.created` | Eine Person hinzugefügt wird | `people:read` |
| Aktualisierte Person | `person.updated` | Ein Personendatensatz geändert wird | `people:read` |
| Gelöschte Person | `person.destroyed` | Eine Person gelöscht oder anonymisiert wird | Nur Beispiel |
| Neue Gruppe | `group.created` | Eine Gruppe angelegt wird | Nicht nötig |
| Aktualisierte Gruppe | `group.updated` | Die Einstellungen einer Gruppe geändert werden | Nicht nötig |
| Gelöschte Gruppe | `group.destroyed` | Eine Gruppe gelöscht wird | Nur Beispiel |
| Neues Gruppenmitglied | `group.member.added` | Eine Person einer Gruppe hinzugefügt wird | `groups:read` |
| Entferntes Gruppenmitglied | `group.member.removed` | Eine Person aus einer Gruppe entfernt wird | Nur Beispiel |
| Neue Beitrittsanfrage für eine Gruppe | `group.member.requested` | Eine Person um Aufnahme in eine Gruppe bittet, die eine Genehmigung erfordert | Nur Beispiel |
| Neuer Haushalt | `household.created` | Ein Haushalt angelegt wird | `people:read` |
| Aktualisierter Haushalt | `household.updated` | Ein Haushalt bearbeitet wird | `people:read` |
| Gelöschter Haushalt | `household.destroyed` | Ein Haushalt gelöscht wird | Nur Beispiel |
| Neue Spende | `donation.created` | Eine Gabe erfasst wird, durch manuelle Eingabe oder Online-Spende | `donations:read` |
| Aktualisierte Spende | `donation.updated` | Eine bestehende Spende bearbeitet wird | `donations:read` |
| Neuer Anwesenheitseintrag | `attendance.recorded` | Die Anwesenheit einer Person erfasst wird, durch Check-in oder durch Markieren als anwesend | Nur Beispiel |
| Neuer Anwesenheits-Checkout | `attendance.checkout` | Eine Person aus einem Gottesdienst oder einer Klasse ausgecheckt wird | Nur Beispiel |
| Neue Anwesenheitssitzung | `session.created` | Eine Anwesenheitssitzung (ein Gruppen- oder Gottesdiensttreffen an einem Datum) angelegt wird | Nur Beispiel |
| Neue Formular-Einsendung | `form.submission.created` | Ein Formular eingereicht wird | `forms:write` |
| Neue Veranstaltung | `event.created` | Ein Kalendertermin angelegt wird | Nur Beispiel |
| Aktualisierte Veranstaltung | `event.updated` | Ein Kalendertermin geändert wird | Nur Beispiel |
| Gelöschte Veranstaltung | `event.destroyed` | Ein Kalendertermin gelöscht wird | Nur Beispiel |
| Neue Anmeldung | `registration.created` | Sich jemand für eine Veranstaltung anmeldet | Nur Beispiel |
| Abgebrochene Anmeldung | `registration.cancelled` | Eine Veranstaltungsanmeldung storniert wird | Nur Beispiel |
| Neues Listenmitglied | `list.member.added` | Die nächtliche Aktualisierung eine Person zu einer gespeicherten Liste hinzufügt | Nur Beispiel |
| Entferntes Listenmitglied | `list.member.removed` | Die nächtliche Aktualisierung eine Person aus einer gespeicherten Liste entfernt | Nur Beispiel |

Zwei davon verhalten sich anders, als ihre Namen vermuten lassen:

- **Neue Spende** wird einmal ausgelöst, wenn die Gabe erstmals erfasst wird. Er wird nicht erneut ausgelöst, wenn eine ausstehende Gabe (etwa eine Banküberweisung, die noch verbucht wird) später abgeschlossen wird.
- **Neues Listenmitglied** und **Entferntes Listenmitglied** werden nur für eine [gespeicherte Liste](../people/lists.md#nightly-refresh) ausgelöst, bei der **Nächtlich aktualisieren** aktiviert ist, und zwar während dieser nächtlichen Aktualisierung und nicht in dem Moment, in dem eine Person zutreffend wird oder nicht mehr zutrifft.

### Aktionen

| Aktion | Was sie tut | Bereich |
|---|---|---|
| Person erstellen | Fügt eine neue Person aus Vorname, Nachname sowie optional E-Mail-Adresse und Mobilnummer hinzu | `people:write` |
| Person aktualisieren | Ändert Vorname, Nachname, E-Mail-Adresse, Mobilnummer oder Mitgliedsstatus einer Person. Felder, die Sie leer lassen, behalten ihren aktuellen Wert | `people:write` |
| Spende hinzufügen | Erfasst eine Spende, optional mit einem Fonds. Lassen Sie **Person** leer für eine anonyme Gabe | `donations:write` |
| Gruppenmitglied hinzufügen | Fügt eine Person einer Gruppe hinzu | `groups:write` |
| Gruppenmitglied entfernen | Entfernt eine Person aus einer Gruppe. Der Zap schlägt fehl, wenn sie nicht in der Gruppe ist | `groups:write` |
| Person suchen | Sucht eine Person anhand von ID, E-Mail-Adresse oder Name. Der Zap schlägt fehl, wenn niemand passt | `people:read` |

Die App hat keine Aktion, um eine Person zu einer gespeicherten Liste hinzuzufügen, einen Haushalt anzulegen oder Anwesenheit zu erfassen.

### Suchen

| Suche | Was sie tut | Bereich |
|---|---|---|
| Person suchen | Findet eine Person anhand von ID, E-Mail-Adresse oder Name | `people:read` |
| Gruppe suchen | Findet eine Gruppe anhand ihres genauen Namens, ohne Beachtung von Groß- und Kleinschreibung | Nicht nötig |
| Person suchen oder erstellen | Führt Person suchen aus und legt die Person an, wenn niemand passt | `people:write` |

**Person suchen** verwendet das erste der Felder ID, E-Mail-Adresse und Name, das Sie ausfüllen. Eine E-Mail-Adresse muss vollständig übereinstimmen (Groß- und Kleinschreibung ausgenommen), während ein Name auf einen Teil eines Namens passen kann; wenn mehrere Personen zu einem Namen passen, wird die erste nach Nachname verwendet. Es gibt sie sowohl als Suche als auch als Aktion. Die Suche liefert nichts zurück, wenn niemand passt, und die Aktion stoppt den Zap mit einem Fehler. Verwenden Sie **Person suchen oder erstellen**, wenn eine Person, die noch nicht in B1 ist, hinzugefügt werden soll.

Sie können diese frei mit jeder der über 7.000 unterstützten Apps von Zapier kombinieren.

## Einrichtung {#setup}

### 1. Einen B1-API-Schlüssel erstellen {#1-create-a-b1-api-key}

1. Gehen Sie in B1Admin zu **Einstellungen → Entwickler → API-Schlüssel**.
2. Klicken Sie auf **Neuer API-Schlüssel**, geben Sie ihm einen Namen wie „Zapier“ und wählen Sie die Berechtigungen, die der Zap benötigt.
3. **Wichtig:** Nehmen Sie immer die Berechtigung **`settings:write`** auf. Zapier prüft den Schlüssel beim Verbinden gegen die Webhook-Liste von B1, und B1-Auslöser registrieren beim Einschalten des Zaps in Ihrem Namen einen Webhook – beides benötigt `settings:write`. Ein Schlüssel ohne diese Berechtigung besteht den Verbindungstest nicht, selbst wenn Ihre Zaps nur B1-Aktionen verwenden.
4. Vergeben Sie außerdem die Berechtigungen, die Ihre Auslöser, Aktionen und Suchen benötigen. Die Tabellen oben nennen sie. Zum Beispiel benötigt „Spende hinzufügen“ `donations:write` und „Person erstellen“ `people:write`.
5. Speichern Sie. Der vollständige Schlüssel `cak_…` wird **einmal** angezeigt – kopieren Sie ihn.

### 2. Zapier mit B1 verbinden {#2-connect-zapier-to-b1}

1. Erstellen Sie in Zapier einen neuen Zap.
2. Wenn Sie zum ersten Mal einen B1-Auslöser oder eine B1-Aktion wählen, fordert Zapier Sie auf, sich bei **B1.church anzumelden**.
3. Fügen Sie den API-Schlüssel aus Schritt 1 in **API Key** ein (lassen Sie **API URL** leer) und klicken Sie auf **Ja, weiter**. Zapier prüft den Schlüssel gegen Ihre Gemeinde.

Die Verbindung wird in Zapier gespeichert und von jedem Zap in Ihrem Konto wiederverwendet.

### 3. Den Zap erstellen {#3-build-the-zap}

Wählen Sie einen Auslöser und fügen Sie dann einen oder mehrere Aktionsschritte hinzu. Beispiele folgen unten.

## Häufige Rezepte {#common-recipes}

### Neue B1-Personen zu Mailchimp hinzufügen {#add-new-b1-people-to-mailchimp}

- **Auslöser** – B1: Neue Person
- **Aktion** – Mailchimp: Abonnent hinzufügen/aktualisieren. Ordnen Sie `name__first`, `name__last` und `contactInfo__email` aus B1 den Feldern Vorname / Nachname / E-Mail in Mailchimp zu.

### Spenden mit einer umfangreicheren Karte in einen Slack-Kanal senden, als der eingebaute Connector es kann {#post-donations-to-a-slack-channel-with-a-richer-card-than-the-built-in-connector}

- **Auslöser** – B1: Neue Spende
- **Aktion** – Slack: Kanalnachricht senden. Gestalten Sie ein beliebiges Layout – Schaltflächen, Anhänge usw. –, das der eingebaute [Slack-Connector](./slack-discord.md) nicht bietet.

### Neue Gruppenmitglieder zu einer Google-Gruppe hinzufügen {#add-new-group-members-to-a-google-group}

- **Auslöser** – B1: Neues Gruppenmitglied
- **Aktion** – Filter von Zapier: nur fortfahren, wenn die `groupId` des Auslösers die gewünschte B1-Gruppe ist
- **Aktion** – B1: Person suchen (verwenden Sie die `personId` des Auslösers, um die E-Mail-Adresse abzurufen)
- **Aktion** – Google-Gruppen: Mitglied hinzufügen

### Formular-Einsendungen an einen Projekt-Tracker weiterleiten {#forward-form-submissions-to-a-project-tracker}

- **Auslöser** – B1: Neue Formular-Einsendung
- **Aktion** – Notion / Linear / Asana / Trello: Seite / Ticket / Aufgabe erstellen

## So funktionieren Auslöser im Hintergrund {#how-triggers-work-under-the-hood}

Auslöser sind **REST-Hooks**, kein Abfragen – Zapier fragt B1 nicht alle 15 Minuten ab. Wenn Sie den Zap einschalten, bittet Zapier B1, einen Webhook auf eine private Zapier-URL zu registrieren. Tritt das Ereignis ein, sendet B1 den Umschlag an Zapier, und Ihr Zap startet **innerhalb von Sekunden**. Schalten Sie den Zap aus, bittet Zapier B1, den Webhook zu löschen – es bleiben keine verwaisten Abonnements zurück.

Das bedeutet: Der Auslöser startet nur bei Ereignissen, die **nach** dem Einschalten des Zaps eintreten. Es gibt keine nachträgliche Verarbeitung – das Einschalten eines Zaps spielt die Spenden von gestern nicht noch einmal ab.

## Einschränkungen und Hinweise {#limits--notes}

- **Mehrere Zaps mit demselben Auslöser** registrieren jeweils einen eigenen Webhook in B1. Es gibt keinen Konflikt, aber es lohnt sich zu wissen, dass unter **Einstellungen → Entwickler → Webhooks** drei identische Zeilen `Zapier — donation.created` erscheinen können.
- **Testdaten bei der Einrichtung des Zaps.** Beim Erstellen eines Zaps fragt Zapier nach Beispieldaten für die Zuordnung der Felder. Bei Personen, Gruppen, Gruppenmitgliedern, Haushalten, Spenden und Formular-Einsendungen lädt er die jüngsten Datensätze aus Ihrer Gemeinde, sofern der Schlüssel den in der Auslösertabelle genannten Lesebereich besitzt. Für alle anderen Auslöser und wenn dem Schlüssel dieser Bereich fehlt, wird ein eingebautes Beispiel verwendet.
- **Fehler bei Aktionen erscheinen als Zap-Fehler** im Aufgabenverlauf von Zapier. Häufige Ursache: ein API-Schlüssel ohne die passende Berechtigung (z. B. benötigt die Aktion „Spende hinzufügen“ `donations:write`). Erstellen Sie den Schlüssel mit den richtigen Berechtigungen neu und verbinden Sie ihn in Zapier erneut.
- **Kontingente für ausgehende API-Aufrufe** – jeder API-Aufruf von B1 aus einer Aktion zählt auf Ihr Aufgabenkontingent bei Zapier, nicht auf der Seite von B1.

## Fehlerbehebung {#troubleshooting}

- **„Authentication failed“ beim Verbinden** – der API-Schlüssel ist falsch, gelöscht oder hat keine Berechtigung `settings:write`. Erstellen Sie in B1Admin einen neuen Schlüssel mit `settings:write` und den Ressourcen-Berechtigungen, die der Zap berührt (Berechtigungen lassen sich an einem vorhandenen Schlüssel nicht ändern), und aktualisieren Sie dann die Verbindung.
- **Der Auslöser startet nie** – prüfen Sie, ob der Webhook tatsächlich registriert wurde: In B1Admin sollte unter **Einstellungen → Entwickler → Webhooks** nun eine Zeile „Zapier — &lt;Ereignis&gt;“ erscheinen. Fehlt sie, hatte dem API-Schlüssel beim Einschalten des Zaps wahrscheinlich `settings:write` gefehlt. Korrigieren Sie den Schlüssel, schalten Sie den Zap aus und wieder ein.
- **Der Auslöser startet zweimal** – Zapier sendet gelegentlich erneut, wenn seine Bestätigung verloren ging. Verwenden Sie bei Bedarf für eine strikte Deduplizierung einen Schritt „Filter von Zapier“ auf eine eindeutige ID (z. B. die `id` der Person).

## Siehe auch {#see-also}

- [Slack & Discord](./slack-discord.md) – einfachere Chat-Benachrichtigungen ohne Zapier
- [Webhooks (Entwickler-Referenz)](/docs/developer/api/webhooks)

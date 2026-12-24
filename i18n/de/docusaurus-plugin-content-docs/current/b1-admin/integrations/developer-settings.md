---
title: "API-Schlüssel, Webhooks & verbundene Apps"
sidebar_label: "Entwickler-Einstellungen"
description: "Nutzen Sie den Bereich Entwickler in den B1-Admin-Einstellungen, um eingeschränkte API-Schlüssel zu erstellen, Webhooks mit Slack-, Discord-, Mailchimp- oder JSON-Connectoren einzurichten, Zustellungen zu prüfen und verbundene Apps zu widerrufen."
---

# API-Schlüssel, Webhooks & verbundene Apps

<div class="article-intro">

Jede Integration in diesem Bereich wird an einer Stelle in B1 Admin eingeschaltet: dem Bereich **Entwickler** unter **Einstellungen**. Seine drei Reiter lassen Sie **API-Schlüssel** für Werkzeuge erstellen, die B1 aufrufen, **Webhooks** anlegen, die B1-Ereignisse an andere Werkzeuge senden, und die **verbundenen Apps** prüfen, denen Zugriff auf Ihre Gemeinde gewährt wurde. Diese Seite führt Feld für Feld durch jeden Reiter; die technischen Details zu Nutzlast und Signatur finden Sie in der [Entwicklerreferenz](/docs/developer/api).

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Kircheneinstellungen bearbeiten** (die Berechtigung **Einstellungen** > **Bearbeiten** in [Rollen & Berechtigungen](../settings/roles-permissions.md)). Jeder Reiter im Bereich Entwickler und jede Aktion darin prüft diese Berechtigung.
- Wissen Sie, welche Integration Sie einrichten: Die Seiten unter [Integrationen](./index.md) sagen Ihnen, ob sie einen API-Schlüssel, einen Webhook oder keines von beidem brauchen.

</div>

## Den Bereich Entwickler öffnen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Einstellungen** auf und klicken Sie auf **Einstellungen**.
2. Klicken Sie in der Liste **Konfiguration** auf **Entwickler**. Der Bereich öffnet sich mit drei Reitern: **API-Schlüssel**, **Webhooks** und **Verbundene Apps**.

Sie können auch direkt dorthin gelangen: **/settings/developer** öffnet den Bereich auf dem Reiter **API-Schlüssel**, und **/settings/webhooks** öffnet ihn auf dem Reiter **Webhooks**. Beide Adressen leiten zur Seite Einstellungen weiter, in der der Bereich Entwickler ausgewählt ist.

## API-Schlüssel

Ein API-Schlüssel erlaubt einem anderen Programm, in B1 in Ihrem Auftrag zu handeln. Verwenden Sie einen für [Zapier](./zapier.md), [ChatGPT](./chatgpt.md), [Claude mit einem Schlüssel](./claude.md) oder Ihre eigenen Skripte.

Der Reiter **API-Schlüssel** listet jeden Schlüssel mit seinem **Namen**, dem **Schlüssel** (das Präfix `cak_` gefolgt von den ersten Zeichen und einer Auslassung; der vollständige Schlüssel wird nie wieder angezeigt), den **Berechtigungen** (ein Chip pro Berechtigung), **Zuletzt verwendet** und **Läuft ab** auf. Ein Strich bedeutet, dass der Schlüssel nie verwendet wurde oder nie abläuft. Solange Sie noch keine Schlüssel haben, lautet die Karte *Noch keine API-Schlüssel.*

### Einen Schlüssel erstellen

1. Klicken Sie auf **Neuer API-Schlüssel**.
2. Füllen Sie das Formular aus:
   - **Name** – eine Bezeichnung, die zeigt, wofür der Schlüssel dient, etwa *Zapier-Integration*. Pflichtfeld.
   - **Läuft ab** – ein optionales Datum, nach dem der Schlüssel nicht mehr funktioniert. *Leer lassen für einen Schlüssel, der nie abläuft.*
   - **Berechtigungen** – Markieren Sie mindestens eine. Die Berechtigungen sind nach Ressource gruppiert (**Personen**, **Gruppen**, **Spenden**, **Anwesenheit**, **Formulare**, **Inhalte**, **Nachrichten**, **Rollen**, **Einstellungen**, **Workflows**). Eine Berechtigung `write` schließt die passende `read` ein. Siehe [Berechtigungen auswählen](#choosing-scopes).
3. Klicken Sie auf **Speichern**. Fehlt der Name oder ist keine Berechtigung markiert, sehen Sie *Name ist erforderlich* oder *Wählen Sie mindestens eine Berechtigung aus*.
4. Ein Dialog **API-Schlüssel** zeigt den vollständigen Schlüssel mit dem Hinweis *Kopieren Sie Ihren API-Schlüssel jetzt – er wird nicht wieder angezeigt.* Klicken Sie auf **Kopieren** (die Schaltfläche wechselt zu **Kopiert**), fügen Sie den Schlüssel in das Werkzeug ein, das Sie anbinden, und klicken Sie dann auf **Schließen**.

:::warning
B1 speichert nur einen Hash des Schlüssels; nach dem Schließen des Dialogs lässt er sich nicht mehr anzeigen. Geht er verloren, löschen Sie den Schlüssel und erstellen einen neuen.
:::

Ein Schlüssel ist an die Person gebunden, die ihn erstellt hat. Er kann nie mehr, als deren Rolle erlaubt, und die Berechtigungen schränken ihn weiter ein. Verliert der Ersteller eine Berechtigung, verliert jeder von ihm erstellte Schlüssel sie ebenfalls.

### Berechtigungen auswählen {#choosing-scopes}

| Berechtigung | Erlaubt dem Schlüssel ... |
|---|---|
| `people:read` / `people:write` | Personen und Haushalte ansehen / hinzufügen und bearbeiten |
| `groups:read` / `groups:write` | Gruppen und Gruppenmitglieder ansehen / bearbeiten |
| `donations:read` / `donations:write` | Spenden ansehen / erfassen |
| `attendance:read` / `attendance:write` | Anwesenheit, Sitzungen und Check-ins ansehen / erfassen |
| `forms:write` | Formulare und ihre Einsendungen verwalten (es gibt keine eigene Leseberechtigung) |
| `content:read` / `content:write` | Website-Inhalte, Anmeldungen und Streaming-Einstellungen ansehen / bearbeiten |
| `messaging:read` / `messaging:write` | Nachrichten lesen / zusätzlich Textnachrichten senden |
| `roles:read` / `roles:write` | Rollen ansehen / bearbeiten |
| `settings:read` / `settings:write` | Gemeindeeinstellungen ansehen / bearbeiten. **Erforderlich** für Zapier, das Webhooks für Sie anlegt |
| `workflows:read` / `workflows:write` | [Workflows](../serving/workflows.md) ansehen / ausführen und bearbeiten |

Geben Sie jedem Schlüssel nur die Berechtigungen, die seine Integration braucht. Ein Skript, das nur Ihr Verzeichnis liest, braucht `people:read`, nicht `settings:write`; ein Zap, der bei neuen Personen auslöst, braucht `settings:write` plus `people:read`.

### Einen Schlüssel löschen

Klicken Sie am Ende der Zeile des Schlüssels auf das Löschsymbol und bestätigen Sie *API-Schlüssel „Name“ löschen? Jede Integration, die ihn verwendet, hört dann auf zu funktionieren.* Der Zugriff endet sofort; sonst ändert sich nichts in B1. Für Schlüssel gibt es kein Bearbeitungsformular – um Berechtigungen oder das Ablaufdatum zu ändern, erstellen Sie einen neuen Schlüssel und löschen den alten.

## Webhooks

Ein Webhook sendet eine Nachricht aus B1 hinaus, wenn etwas Bestimmtes geschieht, das Sie gewählt haben: Eine Person wird angelegt, eine Spende eingeht, ein Formular wird abgesendet und so weiter. B1 stellt sie an eine von Ihnen angegebene URL zu oder, mit einem Connector, direkt in Slack, Discord oder Mailchimp.

Der Reiter **Webhooks** listet jeden Webhook mit seinem **Namen**, seiner **URL**, der Anzahl der **Ereignisse** und dem **Status** (**Aktiv** oder **Deaktiviert**) auf. Klicken Sie auf eine Zeile oder auf das Bearbeitungssymbol, um ihn zu öffnen; das Löschsymbol entfernt ihn nach Bestätigung von *Webhook „Name“ löschen?*. Ist noch keiner eingerichtet, lautet die Karte *Noch keine Webhooks – legen Sie einen Webhook an, um externe Werkzeuge zu benachrichtigen, wenn sich Personen, Gruppen oder Haushalte ändern.*

### Einen Webhook erstellen

1. Klicken Sie auf **Neuer Webhook**.
2. Geben Sie einen **Namen** ein, zum Beispiel *Zapier – neue Mitglieder*. Pflichtfeld.
3. Wählen Sie einen **Connector-Typ**. Er bestimmt, was B1 sendet und welche Felder danach erscheinen:
   - **Standard (rohes JSON)** – Eine signierte JSON-Nachricht an eine beliebige HTTPS-Adresse. Verwenden Sie dies für Ihren eigenen Server oder ein Automatisierungswerkzeug, das eingehende Webhooks akzeptiert. Geben Sie die **Payload-URL** ein.
   - **Slack** – Lesbare Chat-Nachrichten, die in einen Slack-Kanal gepostet werden. Fügen Sie die eingehende Webhook-URL des Kanals in **Payload-URL** ein. Siehe [Slack & Discord](./slack-discord.md).
   - **Discord** – Dasselbe für die eingehende Webhook-URL eines Discord-Kanals.
   - **Mailchimp** – Keine URL. Geben Sie Ihren **Mailchimp-API-Schlüssel** ein (*Zu finden in Mailchimp unter Konto > Extras > API-Schlüssel. Wird verschlüsselt gespeichert.*) und Ihre **Zielgruppen-ID** (*Zu finden in Mailchimp unter Zielgruppe > Einstellungen > Name und Standards der Zielgruppe*). Die Wahl von Mailchimp wählt außerdem die Ereignisse für Personen, Gruppenmitglieder und Listenmitglieder vor, die es synchronisieren kann, und blendet die übrigen aus. Siehe [Mailchimp](./services/mailchimp.md).
4. Lassen Sie **Aktiv** eingeschaltet. Schalten Sie es aus, um die Einrichtung des Webhooks zu behalten, aber das Senden zu stoppen.
5. Markieren Sie unter **Ereignisse** jedes Ereignis, das der Webhook erhalten soll (mindestens eines). Siehe [Ereignisse, die Sie abonnieren können](#webhook-events).
6. Klicken Sie auf **Speichern**. B1 prüft das Formular (*Name ist erforderlich*, *URL ist erforderlich*, *API-Schlüssel ist erforderlich*, *Zielgruppen-ID ist erforderlich*, *Wählen Sie mindestens ein Ereignis aus*) und lehnt bei einer **Payload-URL** Adressen ab, die kein `https` verwenden, auf `localhost` oder ein privates Netz zeigen oder sich nicht auflösen lassen. Bei Mailchimp prüft B1 Schlüssel und Zielgruppe vor dem Speichern bei Mailchimp.
7. Bei einem Webhook **Standard**, **Slack** oder **Discord** erscheint einmalig ein Dialog **Signiergeheimnis**: *Kopieren Sie Ihr Signiergeheimnis jetzt – es wird nicht wieder angezeigt. Verwenden Sie es, um den Header X-B1-Signature bei jeder Zustellung zu prüfen.* Klicken Sie auf **Kopieren**, speichern Sie das Geheimnis bei Ihrer Integration und klicken Sie dann auf **Schließen**. Slack, Discord und die meisten Automatisierungswerkzeuge ignorieren die Signatur; das Geheimnis brauchen Sie nur, wenn Ihr eigener Code die Zustellungen prüft (siehe [Signaturen prüfen](/docs/developer/api/webhooks#verifying-signatures)). Mailchimp-Webhooks haben kein Geheimnis.

:::info
Zapier legt hier eigene Webhooks an, wenn Sie einen Zap einschalten (benannt etwa *Zapier – person.created*), und entfernt sie, wenn Sie ihn ausschalten. Sie müssen diese nicht von Hand anlegen; sie erscheinen aber in dieser Liste, und Sie können ihre Zustellungen wie jede andere prüfen.
:::

### Ereignisse, die Sie abonnieren können {#webhook-events}

Die Ereignisse sind nach dem Datensatz gruppiert, den sie beschreiben:

| Gruppe | Ereignisse |
|---|---|
| Personen | `person.created`, `person.updated`, `person.destroyed` |
| Gruppen | `group.created`, `group.updated`, `group.destroyed` |
| Gruppenmitglieder | `group.member.added`, `group.member.removed`, `group.member.requested` (jemand bittet um Aufnahme in eine Gruppe) |
| Haushalte | `household.created`, `household.updated`, `household.destroyed` |
| Spenden | `donation.created`, `donation.updated`, `donation.completed` (eine ausstehende Gabe wird verbucht), `donation.refunded` |
| Wiederkehrende Gaben | `subscription.created`, `subscription.cancelled` |
| Anwesenheit | `attendance.recorded`, `attendance.checkout` |
| Sitzungen | `session.created` |
| Formulare | `form.submission.created` |
| Kalenderereignisse | `event.created`, `event.updated`, `event.destroyed` |
| Anmeldungen | `registration.created`, `registration.cancelled` |
| Gespeicherte Listen | `list.member.added`, `list.member.removed` |

Ein **Mailchimp**-Webhook kann nur die Ereignisse für Personen, Gruppenmitglieder und Listenmitglieder verwenden. Was jede Nutzlast enthält, lesen Sie im [Ereigniskatalog der Webhook-Entwicklerreferenz](/docs/developer/api/webhooks#event-catalog).

### Testen, Geheimnisse und Zustellungen

Öffnen Sie einen vorhandenen Webhook, um unter den Ereignissen zwei zusätzliche Schaltflächen und unter dem Formular die Liste **Letzte Zustellungen** zu sehen:

- **Testereignis senden** (die Schaltfläche zeigt **Wird gesendet …**, während sie arbeitet) – Sendet eine Beispiel-Nutzlast für das erste markierte Ereignis über die echte Adresse, das echte Format und die echte Signatur des Webhooks und trägt das Ergebnis in **Letzte Zustellungen** ein, damit Sie die Antwort sehen. Bei einem **Mailchimp**-Webhook prüft der Test stattdessen Schlüssel und Zielgruppe bei Mailchimp (damit kein erfundener Abonnent in Ihre Zielgruppe geschrieben wird) und fügt keine Zeile hinzu.
- **Geheimnis neu erzeugen** (bei Mailchimp nicht angezeigt) – Nachdem Sie *Das Signiergeheimnis neu erzeugen? Das aktuelle Geheimnis funktioniert sofort nicht mehr.* bestätigt haben, zeigt ein neuer Dialog **Signiergeheimnis** den Ersatz einmalig. Aktualisieren Sie Ihre Integration sofort.
- **Letzte Zustellungen** – Die letzten 50 Zustellungen mit ihrem **Ereignis**, **Status**, **Versuchen**, der **Antwort** (der HTTP-Statuscode, den Ihr Endpunkt zurückgab, oder ein Strich) und dem **Datum**. Solange nichts gesendet wurde, lautet die Anzeige *Noch keine Zustellungen.* Klicken Sie auf eine Zeile, um **Zustellungsdetails** zu öffnen. Dort sehen Sie die genaue **Nutzlast**, die B1 gesendet hat, und den **Antworttext**, den es zurückerhielt. Klicken Sie auf **Erneut zustellen** in einer Zeile, um dieselbe Nutzlast erneut einzureihen, etwa nachdem Sie Ihren Endpunkt repariert haben.

Zustellungsstatus:

| Status | Bedeutung |
|---|---|
| **ausstehend** | Eingereiht; ein Hintergrundprozess sendet sie innerhalb von etwa einer Minute |
| **erfolgreich** | Ihr Endpunkt hat mit einem 2xx-Status geantwortet |
| **fehlgeschlagen** | Der letzte Versuch erhielt keinen 2xx-Status (oder lief nach 10 Sekunden ab); B1 wiederholt mit wachsenden Abständen, von einer Minute bis zu einigen Tagen |
| **aufgegeben** | Alle Wiederholungen sind fehlgeschlagen, oder der Webhook wurde deaktiviert, bevor die Zustellung hinausging; B1 hat diese Zustellung aufgegeben |

:::warning
Drei aufgegebene Zustellungen hintereinander schalten den Webhook automatisch auf **Deaktiviert**, damit ein defekter Endpunkt nicht für immer scheitert. Beheben Sie den Endpunkt, öffnen Sie den Webhook, schalten Sie **Aktiv** wieder ein und speichern Sie. Jede erfolgreiche Zustellung setzt den Fehlerzähler zurück.
:::

### Einen Webhook bearbeiten oder löschen

Öffnen Sie den Webhook, ändern Sie ein beliebiges Feld (auch den **Connector-Typ** oder die markierten Ereignisse) und klicken Sie auf **Speichern**. Klicken Sie im Formular auf **Löschen** oder in der Liste auf das Löschsymbol, um ihn zu entfernen; Zustellungen hören sofort auf. Das Löschen eines Webhooks, den Zapier angelegt hat, unterbricht den Zap, bis Sie ihn aus- und wieder einschalten.

## Verbundene Apps

Der Reiter **Verbundene Apps** listet Apps auf, bei denen Sie sich mit Ihrem B1-Konto angemeldet haben, etwa [Claude](./claude.md), verbunden über den B1-Connector. Jede Zeile zeigt den Namen der **Anwendung**, die **Berechtigungen**, die Sie bei der Anmeldung bestätigt haben, den Zeitpunkt der **Autorisierung** und wann ihr Zugriff **abläuft**. Abgelaufene Verbindungen verschwinden von selbst aus der Liste; solange keine App verbunden ist, lautet der Reiter *Noch keine Apps autorisiert.*

Um eine App abzuschneiden, klicken Sie auf **Widerrufen** und bestätigen Sie *Zugriff für „Name“ widerrufen?*. Die App funktioniert bei ihrer nächsten Anfrage nicht mehr; um sie erneut zu nutzen, melden Sie sich einfach wieder aus der App bei B1 an.

:::tip
Verbundene Apps listet nur Apps, die sich mit Ihrem Konto angemeldet haben. Eine App, der Sie einen **API-Schlüssel** gegeben haben, steht hier nicht; löschen Sie ihren Schlüssel stattdessen im Reiter **API-Schlüssel**.
:::

## Verwandte Artikel

- [Integrationen](./index.md) – welche Integration einen Schlüssel, einen Webhook oder keines von beidem braucht
- [Slack & Discord](./slack-discord.md) – Chat-Benachrichtigungen über einen Slack- oder Discord-Connector-Webhook
- [Mailchimp](./services/mailchimp.md) – Synchronisation der Zielgruppe über den Mailchimp-Connector
- [Zapier](./zapier.md) – eine Automatisierungsplattform, die einen API-Schlüssel nutzt und Webhooks für Sie anlegt
- [Rollen & Berechtigungen](../settings/roles-permissions.md) – die Berechtigung Kircheneinstellungen bearbeiten vergeben
- [API-Schlüssel](/docs/developer/api/api-keys), [Webhooks](/docs/developer/api/webhooks) und [Verbundene Apps & OAuth](/docs/developer/api/connected-apps) – Entwicklerreferenz zu Nutzlasten, Headern, Signaturen und den REST-Endpunkten hinter diesen Reitern

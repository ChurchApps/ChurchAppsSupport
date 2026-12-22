---
title: "Claude"
description: "Verbinden Sie B1 Admin mit Claude, damit Sie in einfacher Sprache nach Anwesenheit, Spenden und Gruppen fragen können. Es gibt eine Anmeldung oder einen Schlüssel mit eingeschränkten Berechtigungen."
---

# Claude

<div class="article-intro">

Fragen Sie Claude in einfacher Sprache nach Ihrer Gemeinde. Die Antworten stammen aus Ihren B1-Daten, einschließlich Ihrer FreePlay-Lektionen und Klassenräume. Fragen wie *„Wie viele Gäste waren am Sonntag zum ersten Mal da?“* oder *„Wer ist diesen Monat einer Kleingruppe beigetreten?“* sind ebenso möglich wie Aufträge wie *„Füge unserer Website eine neue Seite namens Veranstaltungen hinzu.“*. Die Einrichtung dauert weniger als 3 Minuten, und Sie benötigen keine technischen Kenntnisse und keine Software zur Installation.

</div>

<div class="prereqs">
<h4>Was Sie benötigen</h4>

- **Ein Claude-Konto.** Der **kostenlose Tarif funktioniert** und eignet sich gut zum Ausprobieren. Kostenlose Konten haben allerdings ein tägliches Nachrichtenlimit. Da die Abfrage von Daten in B1 schnell Nachrichten verbraucht, empfehlen wir bei regelmäßiger Nutzung **Claude Pro** (etwa 20 $ im Monat).
- **Ihre B1-Anmeldung** -- dieselbe, die Sie für B1 Admin verwenden.

</div>

:::tip Empfohlen -- zum Testen kostenlos
Claude ist der einfachste Weg, B1 mit KI zu verbinden, und funktioniert im **kostenlosen Tarif** von Claude. So kann Ihre Gemeinde es ausprobieren, bevor sie für etwas bezahlt.
:::

Es gibt zwei Wege zur Verbindung. **Option 1 ist die einfachste** -- kein Schlüssel und nichts zu installieren.

## Option 1 -- Mit B1 anmelden (am einfachsten)

Funktioniert auf der Claude-Website, in der Claude-Desktop-App und in der Claude-App für das Telefon. Einmal eingerichtet, ist es auf allen diesen Geräten verfügbar.

### Schritt 1 -- Die Konnektoreinstellungen von Claude öffnen

1. Gehen Sie zu [claude.ai](https://claude.ai) und melden Sie sich an (oder erstellen Sie ein kostenloses Konto).
2. Klicken Sie unten links auf Ihren Namen und dann auf **Anpassen** → **Konnektoren**. Wenn Sie es nicht sehen, klicken Sie stattdessen im linken Menü auf **Plugins**.

### Schritt 2 -- B1 hinzufügen

1. Klicken Sie auf **Hinzufügen** und dann auf **Benutzerdefinierten Konnektor hinzufügen**.
2. **Name:** Geben Sie `B1` ein.
3. **URL:** Fügen Sie `https://api.churchapps.org/mcp` ein.
4. Lassen Sie die übrigen Optionen unverändert und klicken Sie auf **Hinzufügen**.

### Schritt 3 -- Bei B1 anmelden

1. Klicken Sie auf **Verbinden**. Es öffnet sich eine Anmeldeseite von B1.
2. Melden Sie sich mit Ihrem B1-Konto an. Gehören Sie zu mehr als einer Gemeinde, prüfen Sie, ob die Seite die richtige Gemeinde nennt („Möchten Sie auf die folgenden Daten von *Ihrer Gemeinde* zugreifen…“).
3. B1 listet auf, was Claude verlangt (**Alle Ihre Berechtigungen in dieser Kirche**), weist darauf hin, dass sich die App bei B1 registriert hat, und bestätigt, dass Sie zurück zu **claude.ai** geleitet werden. Klicken Sie auf **Zulassen**.
   Wenn Sie ein ChurchApps-Server-Admin sind, sehen Sie außerdem ein Kästchen **Grant full server admin access**. Lassen Sie es deaktiviert, es sei denn, Claude soll serverweite Aktionen ausführen, einschließlich Änderungen, die andere Kirchen betreffen. Ist es aktiviert, wird Claudes Zugriff alle 15 Minuten erneuert und endet, sobald Sie kein Server-Admin mehr sind.

Sie sind zurück in Claude, und B1 wird als verbunden angezeigt.

### Schritt 4 -- Etwas fragen

Starten Sie einen **neuen Chat** und probieren Sie zum Beispiel:

- *„Wie viele Menschen gehören zu unserer Gemeinde?“*
- *„Liste unsere aktiven Gruppen auf.“*
- *„Fasse die Spenden dieses Monats nach Fonds zusammen.“*
- *„Wer ist in den letzten 30 Tagen der Gemeinde beigetreten?“*

Beim ersten Mal fragt Claude um Erlaubnis, B1 zu verwenden. Klicken Sie auf **Zulassen**.

## Option 2 -- Desktop-Erweiterung mit einem B1-Schlüssel

Nutzen Sie diese Option, wenn Sie Claude lieber einen Schlüssel mit eingeschränkten Berechtigungen geben möchten (zum Beispiel nur Leserechte). Sie funktioniert in der Claude-Desktop-App für Mac oder Windows. Zum Erstellen eines Schlüssels benötigen Sie die Berechtigung, Gemeindeeinstellungen in B1 zu verwalten.

### Schritt 1 -- Die Claude-App holen

Laden Sie die Claude-App über [claude.com/download](https://claude.com/download) herunter, installieren, öffnen und anmelden Sie sich.

### Schritt 2 -- Ihren B1-Schlüssel erstellen

Der Schlüssel ist das, was Claude Zugang zu *Ihrer* B1-Gemeinde gibt. Stellen Sie ihn sich wie ein Passwort nur für Claude vor.

1. Melden Sie sich bei [B1 Admin](https://admin.b1.church) an und gehen Sie zu [Einstellungen → Entwickler](https://admin.b1.church/settings/developer).
2. Klicken Sie auf dem Reiter **API-Schlüssel** auf **Neuer API-Schlüssel**.
3. **Name:** Geben Sie `Claude` ein.
4. **Bereiche:** Markieren Sie, was Claude tun darf. Die meisten Bereiche haben ein Kästchen **lesen** (nur ansehen) und ein Kästchen **schreiben** (Änderungen vornehmen). Formulare haben nur **forms:write**. Unsicher? Markieren Sie zum Start nur die Kästchen **lesen**. Später können Sie einen neuen Schlüssel mit mehr Rechten erstellen.
5. Klicken Sie auf **Speichern** und dann auf **Kopieren**, um den Schlüssel zu kopieren. Er wird nur einmal angezeigt. Gehen Sie daher direkt zu Schritt 3.

### Schritt 3 -- B1 zu Claude hinzufügen

1. [Laden Sie die B1-Erweiterung herunter](https://github.com/mbyrdLCS/b1-claude-connect/releases/latest/download/b1-churchapps.mcpb).
2. **Doppelklicken** Sie auf die heruntergeladene Datei (`b1-churchapps.mcpb`). Claude öffnet sich und zeigt **B1 (ChurchApps)**.
3. Klicken Sie auf **Installieren**.
4. Wenn nach Ihrem **B1-API-Schlüssel** gefragt wird, fügen Sie den Schlüssel aus Schritt 2 ein und speichern Sie.
5. **Beenden Sie Claude vollständig** (Mac: **Cmd+Q** · Windows: Rechtsklick auf das Claude-Symbol in der Taskleiste → **Beenden**) und öffnen Sie es erneut.

Öffnet ein Doppelklick Claude nicht, gehen Sie in Claude zu **Einstellungen → Erweiterungen → Erweiterte Einstellungen → Erweiterung installieren…** und wählen Sie die heruntergeladene Datei. Starten Sie danach einen neuen Chat und fragen Sie etwas.

:::tip Die Erweiterung ist bereits installiert?
Sie müssen nichts tun. FreePlay funktioniert über dieselbe Verbindung. Eine Ausnahme ist Version 1.1.0, die nach einer B1-E-Mail-Adresse und einem Passwort fragte. Installieren Sie die Erweiterung in diesem Fall erneut, um sie zu aktualisieren. Ihr Schlüssel bleibt erhalten.
:::

## Ist das sicher?

- Claude kann nur die Daten **Ihrer Gemeinde** sehen.
- **Mit Anmeldung (Option 1):** Claude kann nie mehr tun, als Ihre eigene B1-Anmeldung kann. Die B1-Anmeldeseite zeigt, was Claude verlangt, bevor Sie auf **Zulassen** klicken.
- **Mit Schlüssel (Option 2):** Claude kann nur tun, was der Schlüssel in B1 erlaubt. Ein Schlüssel, bei dem nur die Kästchen **lesen** markiert sind, kann nur ansehen und nichts ändern. FreePlay funktioniert auf dieselbe Weise, mit demselben Schlüssel.
- **So schalten Sie es ab:** Gehen Sie in B1 Admin zu **Einstellungen → Entwickler** und widerrufen Sie die App unter **Verbundene Apps** (Option 1) oder löschen Sie den Schlüssel unter **API-Schlüssel** (Option 2). Der Zugriff endet sofort. Sie können auch in Claude auf **Trennen** beim B1-Konnektor klicken.

## Was kostet es?

Die Verbindung zu B1 ist kostenlos. Sie ist Teil von ChurchApps. Claude selbst hat einen kostenlosen Tarif. Claude Pro (etwa 20 $ im Monat) bietet deutlich mehr Nutzung. Siehe [claude.com/pricing](https://claude.com/pricing).

## Technische Details

Der Rest dieser Seite richtet sich an technisch versierte Nutzer und KI-Assistenten: Bereiche, andere Verbindungswege und die Funktionsweise.

### Bereiche

Claude spricht mit B1 über den **Model Context Protocol (MCP)-Server**, der in die B1-API eingebaut ist (`https://api.churchapps.org/mcp`). Jeder Aufruf läuft über dieselben Regeln für Authentifizierung, Berechtigungen und Gemeindezuordnung wie eine Anfrage aus B1 Admin. Claude ist auf die **Berechtigungen und Bereiche** des API-Schlüssels beschränkt. Claude kann keine Webhooks von Zahlungsanbietern, keine Verwaltungs-Endpunkte für OAuth-Clients und keine Endpunkte für Anmeldung oder Passwort erreichen.

Gängige Grundausstattungen von Bereichen:

- **Nur-Lese-Assistent:** `people:read`, `groups:read`, `attendance:read`, `donations:read`, `content:read`
- **Lesen + Notizen/Aufgaben hinzufügen:** zusätzlich `people:write`
- **Vollständiger Betriebsassistent:** zusätzlich die passenden `:write`-Bereiche, die Sie möchten

Ein Schlüssel mit `donations:read` erlaubt Claude, Spenden zusammenzufassen, aber keine Spende zu erfassen. Ein Schlüssel mit `people:write` kann eine Person hinzufügen, aber keine Spenden sehen. Was jeder Bereich erlaubt, erfahren Sie unter [API-Schlüssel](/docs/developer/api/api-keys).

### Andere Wege zur Verbindung

#### Claude Code (CLI)

Im Terminal:

```bash
claude mcp add --scope user --transport http b1 https://api.churchapps.org/mcp \
  --header "Authorization: Bearer cak_<prefix>.<secret>"
```

Das war's. Geben Sie in einer beliebigen Claude-Code-Sitzung `/mcp` ein, um zu prüfen, ob der Server `b1` verbunden ist. Stellen Sie dann Claude eine beliebige Frage zu Ihrer Gemeinde.

#### Claude Desktop -- manuelle Konfiguration (fortgeschritten)

Wenn Sie die Erweiterung lieber nicht verwenden möchten, bearbeiten Sie die Konfigurationsdatei von Claude Desktop:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Fügen Sie einen Eintrag `b1` für den Server hinzu, der über `mcp-remote` mit B1 verbindet (erfordert [Node.js](https://nodejs.org)):

```json
{
  "mcpServers": {
    "b1": {
      "command": "npx",
      "args": [
        "-y", "mcp-remote",
        "https://api.churchapps.org/mcp",
        "--header", "Authorization:Bearer cak_<prefix>.<secret>"
      ]
    }
  }
}
```

Starten Sie Claude Desktop neu. Das Konnektor-Menü im Chat-Eingabefeld zeigt `b1` mit seinen Werkzeugen.

#### Claude.ai (Web) -- benutzerdefinierter Konnektor

Siehe **Option 1** oben. Der Konnektor verwendet OAuth 2.1: Claude ermittelt den Autorisierungsserver von B1 über `https://api.churchapps.org/.well-known/oauth-protected-resource`, registriert sich selbst über Dynamic Client Registration und meldet sich mit PKCE an. Bei den Tarifen Team und Enterprise muss ein Inhaber den Konnektor unter Umständen zuerst für die Organisation hinzufügen. Claude fordert keine bestimmten Bereiche an, daher bietet die Zustimmungsseite alle Berechtigungen des angemeldeten Benutzers in dieser Kirche an. Serverweiter Zugriff (**Server.Admin**) ist nie enthalten, außer ein Server-Admin aktiviert auf der Zustimmungsseite **Grant full server admin access** – siehe [Server-Admin-Delegierung](/docs/developer/api/connected-apps#server-admin-delegation). Widerrufen können Sie ihn in B1 Admin unter **Einstellungen → Entwickler → Verbundene Apps**.

### Funktionsweise

Die B1-API stellt einen einzigen MCP-Endpunkt unter `/mcp` bereit. Claude verbindet sich damit, authentifiziert sich mit Ihrem Schlüssel `cak_…` und erhält Zugriff auf vier Werkzeuge:

| Werkzeug | Was es tut |
|---|---|
| `list_endpoints` | Listet die REST-Endpunkte auf, die Claude aufrufen kann, filterbar nach Pfad. Dient der Erkundung. |
| `describe_endpoint` | Liefert eine kurze Beschreibung und ein Beispiel für Anfrage und Antwort eines bestimmten Endpunkts. |
| `api_call` | Ruft einen REST-Endpunkt tatsächlich im Namen des authentifizierten Benutzers auf. |
| `describe_page_builder` | Eine Anleitung zum Erstellen und Bearbeiten der Seiten Ihrer Gemeindewebsite. Claude liest sie, bevor es an Inhalten der Website arbeitet. |

Das ist dieselbe Oberfläche wie `/membership/people`, `/giving/donations`, `/attendance/visits` usw., die auch Ihr B1 Admin verwendet. Jede Berechtigungsregel gilt auf gleiche Weise. FreePlay-Endpunkte (lessons.church) sind unter `/lessons/*` aufgeführt. Claudes Aufrufe dieser Endpunkte werden als derselbe Benutzer mit denselben Berechtigungen an FreePlay weitergeleitet.

### Sicherheit und Grenzen

- **Trennung pro Gemeinde.** Der API-Schlüssel gehört zu genau einer Gemeinde. Claude kann keine Daten anderer Gemeinden sehen.
- **Auf Berechtigungen beschränkt.** Entziehen Sie der Person, die den Schlüssel erstellt hat, in B1 Admin eine Berechtigung, verliert Claude sie beim nächsten Aufruf sofort.
- **Widerrufbar.** Löschen Sie den Schlüssel unter **Einstellungen → Entwickler → API-Schlüssel**, und der Zugriff von Claude endet sofort.
- **Sperrliste.** Webhook-Endpunkte von Zahlungsanbietern, Verwaltungs-Endpunkte für OAuth-Clients sowie Endpunkte für Anmeldung, Registrierung, Passwort und Zwei-Faktor-Authentifizierung sind über MCP nicht aufrufbar.
- **Größenbegrenzung der Antwort.** Eine einzelne Werkzeugantwort ist auf 64 KB begrenzt, damit lange Listen den Kontext von Claude nicht sprengen. Tritt dies auf, verengt Claude die Abfrage mit Filtern.
- **Prüfprotokoll.** Änderungen laufen über dasselbe Prüfprotokoll wie die Aktionen in B1 Admin. Sie können sie unter **Einstellungen → Prüfprotokoll** einsehen.

### Fehlerbehebung

**Claude fragt nach einer B1-E-Mail-Adresse und einem Passwort für FreePlay:** Sie verwenden Version 1.1.0 der Desktop-Erweiterung. Installieren Sie sie erneut, um sie zu aktualisieren. Neuere Versionen verwenden nur Ihren Schlüssel.

**Claude meldet „Unauthorized“ oder 401:** Das Bearer-Token fehlt, ist fehlerhaft oder der Schlüssel wurde widerrufen. Haben Sie die Erweiterung genutzt, öffnen Sie in Claude **Einstellungen → Erweiterungen → B1 (ChurchApps)** und fügen Sie den Schlüssel erneut ein. Andernfalls prüfen Sie den Header `Authorization: Bearer cak_…` erneut (auf das Leerzeichen und das wörtliche `Bearer` achten).

**Ein Werkzeugaufruf liefert 403:** Der API-Schlüssel hat nicht den Bereich für diesen Endpunkt. Fügen Sie den Bereich unter **Einstellungen → Entwickler → API-Schlüssel** hinzu. Dafür müssen Sie einen neuen Schlüssel erstellen, da sich Bereiche nicht nachträglich ändern lassen. Fügen Sie den neuen Schlüssel in die Einstellungen der Erweiterung oder in die Konfiguration von Claude ein.

**Claude findet einen Endpunkt nicht:** Bitten Sie Claude, `list_endpoints` mit einem Filter aufzurufen, zum Beispiel *„Verwende list_endpoints mit dem Filter 'donations', um den richtigen Pfad zu finden.“*. Die Liste der Routen wird aus der laufenden API erzeugt. Alles, was Sie mit `curl` erreichen, ist dort enthalten.

**Lokale Entwicklung:** Ersetzen Sie `https://api.churchapps.org/mcp` durch `http://localhost:8084/mcp`. Die Anmeldung und die Werkzeuge sind dieselben.

## Verwandt

- [API-Schlüssel](/docs/developer/api/api-keys) -- vollständige Referenz der Bereiche
- [MCP-Server (Entwicklerreferenz)](/docs/developer/api/mcp) -- Protokolldetails und Werkzeugschemata
- [ChatGPT](./chatgpt.md) -- dieselbe Idee für die Modelle von OpenAI

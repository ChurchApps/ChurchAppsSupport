---
title: "Integrationen"
description: "Verbinden Sie B1 Admin mit Slack, Discord, Zapier, Mailchimp sowie KI-Assistenten wie Claude und ChatGPT, mit Einrichtungsschritten und den API-Schlüssel-Berechtigungen, die jede Integration benötigt."
---

# Integrationen

<div class="article-intro">

B1 lässt sich mit den Werkzeugen verbinden, die Ihr Team bereits nutzt. Verbinden Sie Slack oder Discord für Benachrichtigungen an Mitarbeitende, automatisieren Sie Abläufe in Zapier oder lassen Sie einen KI-Assistenten wie Claude Fragen zu den Daten Ihrer Gemeinde beantworten – ohne eine eigene Integrationsplattform zu bezahlen und ohne dass ChurchApps zusätzliche Dienste hostet. Jede Integration läuft auf der Infrastruktur des jeweiligen Drittanbieters und spricht über die Webhooks oder die REST-API von B1 mit Ihrer Gemeinde.

</div>

## Schulungsvideo {#training-video}

<YouTube id="wT3C-lFCxMc" title="Integrationen in B1 verbinden" next="Was ist B1.church?" nextUrl="/docs/b1-admin/introduction" />

## Was verfügbar ist {#whats-available}

| Integration | Was sie tut | Richtung | Aufwand für die Einrichtung |
|---|---|---|---|
| **[Slack](./slack-discord.md)** | Sendet lesbare Benachrichtigungen (neue Personen, Spenden, Anmeldungen, …) an einen Slack-Kanal | B1 → Slack | 2 Minuten |
| **[Discord](./slack-discord.md)** | Dasselbe, in einen Discord-Kanal | B1 → Discord | 2 Minuten |
| **[Zapier](./zapier.md)** | Nutzt B1-Ereignisse als Auslöser und B1-Aktionen in jeder der über 7.000 Apps von Zapier | Beides | 5–10 Min. pro Zap |
| **[Claude](./claude.md)** | Stellen Sie Anthropics Claude Fragen zu den Daten Ihrer Gemeinde, beschränkt auf Ihre Berechtigungen – zum Ausprobieren kostenlos, empfohlen | Beides | Unter 3 Minuten |
| **[ChatGPT](./chatgpt.md)** | Dieselbe Idee mit ChatGPT von OpenAI (benötigt ein kostenpflichtiges ChatGPT-Abo) | Beides | 10 Minuten |
| **[Mailchimp](./services/mailchimp.md)** | Hält eine Mailchimp-Zielgruppe mit Ihren Personen, Gruppen und gespeicherten Listen synchron – in B1 integriert | B1 → Mailchimp | 5 Minuten |
| **[Website einbetten](../website/embedding.md)** | Zeigt Ihr B1-Spendenformular, ein Formular oder einen Kalender in einer Website, die Sie anderswo hosten | B1 → Ihre Website | 5 Minuten |
| **[Verbundene Dienste](./services/index.md)** | Ausgewählte Anleitungen für Donorbox, Subsplash, VOMO, Clearstream, Text In Church, Mobile Message | Unterschiedlich | je 5–10 Min. |

## So wählen Sie aus {#how-to-pick}

- **Sie möchten nur eine Benachrichtigung im Chat?** Verwenden Sie **Slack** oder **Discord** – kein Konto eines Drittanbieters, kein Zap, der gepflegt werden muss. Die Einrichtung erfolgt vollständig in B1Admin.
- **Sie möchten etwas über mehrere Apps hinweg automatisieren** (z. B. „Wenn jemand spendet, ihn zu meiner Mailchimp-Liste hinzufügen und in Slack #spenden posten“)? Verwenden Sie **Zapier**.
- **Sie benötigen einen einmaligen Datenexport?** Verwenden Sie die eingebauten CSV-Exporte von B1. Die Schaltfläche **Exportieren** auf der Seite Personen lädt Ihr Verzeichnis oder eine beliebige Suche herunter, und **Import/Export** in den Einstellungen lädt alle Daten Ihrer Gemeinde herunter. Siehe [Exportieren von Daten](../people/exporting-data.md). Für einen Bericht, der sich nach einem Zeitplan aktualisieren muss, lassen Sie ein Skript die [REST-API](../../developer/api/index.md) mit einem [API-Schlüssel](../../developer/api/api-keys.md) aufrufen.
- **Sie möchten in einfacher Sprache Fragen stellen** („Wie viele Erstbesucher gab es letzten Sonntag?“, „Fasse die Spenden dieses Monats zusammen“)? Beginnen Sie mit **[Claude](./claude.md)** – es ist zum Ausprobieren kostenlos und in weniger als 3 Minuten eingerichtet. **[ChatGPT](./chatgpt.md)** funktioniert mit einem kostenpflichtigen Abo ebenfalls. Claude verbindet sich, indem Sie sich mit Ihrem B1-Konto anmelden; ChatGPT verwendet einen B1-API-Schlüssel.
- **Sie bauen eine eigene Integration?** Nichts davon passt – sprechen Sie die [REST-API](/docs/developer/api) direkt mit einem [API-Schlüssel](/docs/developer/api/api-keys) an oder abonnieren Sie einen Server, den Sie kontrollieren, für [Webhooks](/docs/developer/api/webhooks).

## Was sie gemeinsam haben {#what-they-have-in-common}

Alles wird in B1Admin unter **Einstellungen → Entwickler** eingerichtet. Dort gibt es drei Reiter: **API-Schlüssel**, **Webhooks** und **Verbundene Apps**. [Entwicklereinstellungen](./developer-settings.md) erklärt jedes Feld auf diesen Reitern, einschließlich der Liste der Webhook-Ereignisse, des Übermittlungsprotokolls und der Berechtigungen der API-Schlüssel.

- **Slack, Discord und Mailchimp** sind Webhooks, die Sie selbst auf dem Reiter **Webhooks** anlegen (wählen Sie den passenden **Connector-Typ**). Sie benötigen keinen API-Schlüssel.
- **Claude** (Anmeldung mit Ihrem B1-Konto) erscheint auf dem Reiter **Verbundene Apps**, wo Sie es widerrufen können.
- **Zapier, ChatGPT und Claude mit Schlüssel** authentifizieren sich mit einem **B1-API-Schlüssel**, der auf dem Reiter **API-Schlüssel** erstellt wird. Der Schlüssel:

  - Ist an die Person gebunden, die ihn erstellt hat, und übernimmt deren Berechtigungen
  - Kann mit **Berechtigungen** (Scopes) eingeschränkt werden. Ein Skript, das nur Ihr Verzeichnis liest, benötigt zum Beispiel nur `people:read`, nicht `settings:write`
  - Kann jederzeit gelöscht werden; der Zugriff der Integration endet sofort, ohne dass andere Funktionen beeinträchtigt werden

Zapier registriert außerdem im Namen Ihrer Gemeinde einen [Webhook](/docs/developer/api/webhooks), sobald ein Zap eingeschaltet wird, und entfernt ihn, wenn Sie den Zap ausschalten. Sie verwalten die Webhook-URL also nicht selbst.

:::tip
Damit Zapier Webhooks automatisch registrieren kann, benötigt der API-Schlüssel die Berechtigung **`settings:write`** (zusammen mit den Ressourcen-Berechtigungen für alles, was die Integration berührt). Zapier prüft den Schlüssel außerdem beim Verbinden gegen die Webhook-Liste von B1; ein Schlüssel ohne `settings:write` lässt den Verbindungstest scheitern, selbst wenn Ihre Zaps nur B1-Aktionen verwenden.
:::

## Kosten {#cost}

ChurchApps ist kostenlos und Open Source. Slack/Discord, das [`@churchapps/integration-sdk`](https://www.npmjs.com/package/@churchapps/integration-sdk) sowie der offizielle Zapier-Connector sind von unserer Seite ebenfalls kostenlos. Die Drittanbieter können für ihre eigenen Plattformen Gebühren erheben (Zapier bietet einen großzügigen kostenlosen Tarif; Slack und Discord sind für diesen Zweck kostenlos).

## Eigene Lösungen entwickeln {#building-your-own}

Passt keine der oben genannten Optionen, ist jede Schnittstelle von B1 offen:

- **[REST-API](/docs/developer/api)** – rufen Sie B1 aus jeder Sprache mit einem Header `Authorization: Bearer cak_…` auf
- **[Webhooks](/docs/developer/api/webhooks)** – abonnieren Sie einen öffentlichen HTTPS-Endpunkt für einen oder mehrere Ereignistypen und erhalten Sie signierte JSON-Nutzdaten
- **[OAuth + Verbundene Apps](/docs/developer/api/connected-apps)** – wenn Sie ein SaaS-Produkt entwickeln, das von vielen Gemeinden genutzt wird

## Nächste Schritte {#next-steps}

- [Entwicklereinstellungen](./developer-settings.md) – die Reiter API-Schlüssel, Webhooks und Verbundene Apps, Feld für Feld
- [Slack & Discord](./slack-discord.md) – Chat-Benachrichtigungen senden
- [Zapier](./zapier.md) – Verbindung zu über 7.000 Apps
- [Claude](./claude.md) – Anthropics Claude nach den Daten Ihrer Gemeinde fragen
- [ChatGPT](./chatgpt.md) – OpenAIs ChatGPT nach den Daten Ihrer Gemeinde fragen
- [Verbundene Dienste](./services/index.md) – Anleitungen je Dienst (Mailchimp, Donorbox, Clearstream, …)

---
title: "Anleitung: Jahresendberichte zu Spenden erstellen"
description: "Schließen Sie in B1 Admin die Spendenaufzeichnungen des Jahres ab, prüfen Sie die steuerlichen Einstellungen der Fonds und erstellen Sie steuerlich absetzbare Zuwendungsbestätigungen für jeden Spender."
---

# Jahresendberichte zu Spenden erstellen

<div class="article-intro">

Diese Anleitung führt Sie durch den Jahresabschluss: die Spendenaufzeichnungen abschließen, die Fonds-Einstellungen prüfen und steuerlich absetzbare Zuwendungsbestätigungen für jeden Spender erstellen. Das geschieht in der Regel Anfang Januar für das vergangene Kalenderjahr. Beginnt das Steuerjahr Ihrer Gemeinde in einem anderen Monat, legen Sie **Statement Year Starts In** (Schritt 4) fest und führen Sie diesen Ablauf nach dem Abschluss dieses Jahres durch.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- B1-Admin-Konto mit Zugriff auf die Finanzen
- Über das Jahr hinweg erfasste Spenden (online über Stripe und/oder manuell eingegeben)
- Zugriff auf Ihr Stripe-Konto, falls Sie Online-Spenden annehmen

</div>

## Schritt 1: Letzte Online-Transaktionen importieren

Stellen Sie sicher, dass alle Online-Spenden vom Jahresende in Ihrem System vorhanden sind.

Folgen Sie der Anleitung [Fehlende Gaben importieren](../donations/stripe-import.md), um:

1. Im [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) **Donations > Import Missing Gifts** zu wählen (der Punkt erscheint nur, wenn Ihr Spenden-Anbieter Stripe oder Kingdom Funding ist)
2. **Start Date** und **End Date** so zu setzen, dass das Jahresende abgedeckt ist (z. B. 1. bis 31. Dezember)
3. Zuerst auf **Preview** zu klicken, um zu prüfen, und dann auf **Import Missing**, um abzuschließen

:::warning
Führen Sie diesen Import aus, bevor Sie Zuwendungsbestätigungen erstellen. Transaktionen, die Sie nicht importiert haben, erscheinen nicht auf den Spenderbestätigungen.
:::

## Schritt 2: Spendenberichte prüfen

Stellen Sie vor dem Erstellen der Bestätigungen sicher, dass Ihre Aufzeichnungen korrekt sind.

Folgen Sie der Anleitung [Spendenberichte](../donations/donation-reports.md), um:

1. Im Sprungmenü **Donations > Summary** zu wählen, unter **Filter Report** das **Start Date** und das **End Date** auf das ganze Jahr zu setzen und auf **Run Report** zu klicken
2. Die Summen nach Fonds zu prüfen und mit Ihren Kontoauszügen zu vergleichen, um Abweichungen zu finden. Klicken Sie auf **Download Options** und wählen Sie **Summary** für eine CSV-Datei
3. Bei Bedarf einzelne Stapel unter **Donations > Batches** öffnen, um die Details je Spender zu prüfen

## Schritt 3: Steuerstatus der Fonds prüfen

Stellen Sie sicher, dass die Einstellung der steuerlichen Absetzbarkeit jedes Fonds stimmt, damit die Bestätigungen korrekt sind.

Folgen Sie der Anleitung [Fonds](../donations/funds.md), um:

1. Im Sprungmenü **Donations > Funds** zu wählen und bei jedem Fonds den **Tax Status** zu prüfen
2. Bei einem Fonds auf **Edit** zu klicken, um die Einstellung **Tax Deductible** zu ändern

:::info
Nur Spenden an Fonds, die als steuerlich absetzbar markiert sind, erscheinen auf den Zuwendungsbestätigungen. Sollte ein Fonds absetzbar sein, ist aber nicht so markiert, aktualisieren Sie ihn, bevor Sie die Bestätigungen erstellen.
:::

## Schritt 4: Zuwendungsbestätigungen erstellen

Erstellen Sie die offiziellen Zuwendungsbestätigungen für Ihre Spender.

Folgen Sie der Anleitung [Zuwendungsbestätigungen](../donations/giving-statements.md), um:

1. Im Sprungmenü **Donations > Giving Statements** zu wählen
2. Auf **Statement format** zu klicken und vor dem Drucken die [Einstellungen der Bestätigung](../donations/giving-statements.md#statement-settings) zu prüfen: **Tax ID** und **Organization Address** (auf der Standardbestätigung gedruckt, sofern ausgefüllt), **Tax Disclaimer** (Ihr eigener Wortlaut anstelle des Standardsatzes „keine Waren oder Dienstleistungen“) und **Statement Year Starts In** (Januar, sofern Ihr Steuerjahr nicht in einem anderen Monat beginnt). Gemeinden in Kanada, Australien oder Neuseeland können **Statement Format** außerdem auf das offizielle Belegformat ihres Landes umstellen
3. Zurück auf der Seite Giving Statements das **Year** wählen und die Übersichtszahlen prüfen
4. Ihre Download-Methode wählen:
   - **Download ZIP** — einzelne CSV-Dateien, eine pro Spender
   - **Print All** — druckbare Ansicht mit jeder Bestätigung auf einer neuen Seite und dem Logo Ihrer Gemeinde oben (sofern hochgeladen)

:::tip
Erstellen Sie die Bestätigungen früh im Januar, solange die Unterlagen frisch sind. So bleibt Zeit, Probleme vor dem Versand zu beheben.
:::

## Schritt 5: An die Spender verteilen

Bringen Sie die Bestätigungen zu Ihren Spendern.

1. Bestätigungen drucken und versenden oder einzelne CSV-Dateien per E-Mail an Spender schicken
2. Mitglieder können ihre eigene Spendenhistorie außerdem einsehen und Bestätigungen auf [B1.church oder in der B1-App](../../b1-church/giving/donation-history.md) ausdrucken

## Fertig!

Ihre Jahresendberichte zu Spenden sind abgeschlossen. Die Spender haben ihre steuerlich absetzbaren Bestätigungen, und Ihre Finanzunterlagen für das Jahr sind abgeschlossen.

## Verwandte Artikel

- [Fehlende Gaben importieren](../donations/stripe-import.md) — Online-Transaktionen importieren
- [Spendenberichte](../donations/donation-reports.md) — Spendentrends und Summen einsehen
- [Fonds](../donations/funds.md) — Fonds und Einstellungen zur steuerlichen Absetzbarkeit verwalten
- [Zuwendungsbestätigungen](../donations/giving-statements.md) — Jahresbestätigungen erstellen und [was auf einer Bestätigung steht](../donations/giving-statements.md#whats-on-a-statement) nachlesen
- [Spenden erfassen](../donations/recording-donations.md) — Bar- und Scheckspenden manuell eingeben
- [Spendenhistorie (Web)](../../b1-church/giving/donation-history.md) — Selbstbedienungsansicht für Mitglieder
- [Anleitung: Online-Spenden einrichten](./online-giving.md) — erste Einrichtung von Stripe und Spenden

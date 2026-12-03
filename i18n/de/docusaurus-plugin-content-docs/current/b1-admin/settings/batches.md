---
title: "Stapel"
description: "Prüfen Sie die Massenimporte und Massenaktionen für Personen in B1 Admin, sehen Sie, welche Datensätze jeder betroffen hat, und machen Sie einen Stapel innerhalb von 30 Tagen rückgängig."
---

# Stapel

<div class="article-intro">

Jede Massenänderung in B1 Admin wird als **Stapel** erfasst: ein Import aus dem Werkzeug B1 Transfer, eine Massenaktualisierung oder das Massenlöschen von Personen oder das gleichzeitige Hinzufügen und Entfernen vieler Gruppenmitglieder. Die Seite **Stapel** listet sie auf, zeigt genau, welche Datensätze jeder berührt hat, und ermöglicht es Ihnen, einen fehlgeschlagenen Stapel rückgängig zu machen, sodass die betroffenen Datensätze wieder ihren früheren Stand haben.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Kircheneinstellungen bearbeiten** (im Bereich **Inhalte** der Berechtigungen einer Rolle). Sie öffnet das Menü **Einstellungen**, einschließlich **Stapel**. Siehe [Rollen & Berechtigungen](./roles-permissions.md).
- Dies sind keine Spendenstapel. Kollekten- und Einzahlungsstapel finden Sie unter **Spenden > Stapel**; siehe [Spendenstapel](../donations/batches.md).

</div>

## Die Seite Stapel öffnen

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin) und klappen Sie **Einstellungen** auf.
2. Klicken Sie auf **Stapel**. Sie können auch direkt zu **/settings/batches** gehen oder im Sprungmenü „Stapelaufträge“ oder „Massenbearbeitungen“ eingeben.

Die Seite trägt den Titel **Stapel** mit dem Untertitel *Massenimporte und Aktionen prüfen und rückgängig machen*. Sie listet die 500 neuesten Stapel, der neueste zuerst. Solange keine Massenaktion oder kein Import gelaufen ist, steht dort **Keine Stapel gefunden**.

## Was einen Stapel erzeugt

| Wo | Was Sie getan haben | Bezeichnung des Stapels | Quelle |
|---|---|---|---|
| [B1 Transfer](../people/importing-data.md) | Personen, Gruppen, Spenden, Anwesenheit oder Formulare in Ihre **B1-Datenbank** importiert | *Import aus `<Quelle>` `<Datum>`* (zum Beispiel *Import aus Breeze 24.11.2026*) | `import` |
| [Massenaktionen für Personen](../people/bulk-editing.md) | **Mitgliedschaftsstatus festlegen**, **Familienstand festlegen**, **Geschlecht festlegen**, **Verzeichnis-Abmeldung festlegen** oder **Campus festlegen** | *Massenaktualisierung von N Personen* | `bulk-update` |
| [Massenaktionen für Personen](../people/bulk-editing.md) | **Löschen** ausgewählter Personen | *Massenlöschung von N Personen* | `bulk-delete` |
| [Massenaktionen für Personen](../people/bulk-editing.md) | **Zur Gruppe hinzufügen** | *N Gruppenmitglieder hinzugefügt* | `bulk-add` |
| [Massenaktionen für Personen](../people/bulk-editing.md) | **Aus Gruppe entfernen** | *N Gruppenmitglieder entfernt* | `bulk-remove` |

**Eigenes Feld festlegen** und **Zum Workflow hinzufügen** als Massenaktionen erzeugen keinen Stapel, ebenso wenig Änderungen, die Sie einzeln an einem Datensatz vornehmen. Diese erscheinen im [Änderungsprotokoll](../reports/audit-log.md) als gewöhnliche Einträge.

:::info
Ein Import wird nur dann als Stapel erfasst, wenn das Transferwerkzeug zu Beginn des Imports B1 erreichen kann. Ist das nicht der Fall, läuft der Import trotzdem, erscheint hier aber nicht und kann von dieser Seite aus nicht rückgängig gemacht werden.
:::

## Die Liste lesen

Jede Zeile zeigt:

- **Bezeichnung** -- was der Stapel getan hat, wie oben aufgeführt.
- **Quelle** -- `import`, `bulk-update`, `bulk-delete`, `bulk-add` oder `bulk-remove`.
- **Status** -- **offen**, solange die Aktion noch läuft, **abgeschlossen**, sobald sie fertig ist, **rückgängig gemacht** nach einer erfolgreichen Rückgängigmachung, **teilweise**, wenn eine Rückgängigmachung einige Datensätze wiederhergestellt, andere aber übersprungen oder nicht wiederhergestellt hat, oder **fehlgeschlagen**.
- **Elemente** -- wie viele Datensätze der Stapel betroffen hat.
- **Erstellt** -- Datum und Uhrzeit, zu der er ausgeführt wurde.
- **Ersteller** -- die ID des Benutzerkontos, das ihn ausgeführt hat.
- **Aktionen** -- **Ergebnisse anzeigen** und **Rückgängig machen** für Stapel mit dem Status **abgeschlossen**.

## Anzeigen, was ein Stapel geändert hat

Klicken Sie in einer Zeile auf **Ergebnisse anzeigen**. Der Dialog **Stapelergebnisse** listet jeden Protokolleintrag auf, den der Stapel geschrieben hat, eine Zeile pro Datensatz, mit **Datum**, **Aktion** (etwa *Person gespeichert* oder *Gruppenmitglied gelöscht*), **Entitätstyp** und **Entitäts-ID**. Hat der Stapel nichts geschrieben, steht dort **Keine Datensätze in diesem Stapel**. Klicken Sie auf **Schließen**, wenn Sie fertig sind.

Um die alten und neuen Werte für einen dieser Datensätze zu sehen, öffnen Sie das [Änderungsprotokoll](../reports/audit-log.md) und klappen Sie den passenden Eintrag auf.

## Einen Stapel rückgängig machen

Rückgängigmachen setzt jeden Datensatz, den der Stapel berührt hat, in den Zustand direkt vor dem Lauf des Stapels zurück: Vom Stapel angelegte Datensätze werden gelöscht, geänderte Datensätze erhalten ihre früheren Werte zurück, und gelöschte Datensätze werden wiederhergestellt.

1. Klicken Sie in der Zeile des Stapels auf **Rückgängig machen**. Dies wird nur für Stapel mit dem Status **abgeschlossen** angeboten, und nur innerhalb von **30 Tagen** nach dem Lauf des Stapels.
2. Lesen Sie die Warnung: *Datensätze, die seit der Erstellung dieses Stapels geändert wurden, werden übersprungen. Dies kann nicht rückgängig gemacht werden.* Der Dialog fragt dann: *Stapel „`<Bezeichnung>`“ rückgängig machen? Dadurch werden betroffene Datensätze in ihren Zustand vor dem Stapel zurückversetzt.*
3. Klicken Sie auf **Rückgängig machen**. Die Schaltfläche zeigt **Wird rückgängig gemacht...**, während es läuft; lassen Sie den Dialog offen, bis es fertig ist.

Wenn es fertig ist, meldet der Dialog das Ergebnis:

- **N Datensatz/Datensätze wiederhergestellt.** -- grün, wenn alles zurückgesetzt wurde, gelb, wenn etwas übersprungen wurde oder fehlgeschlagen ist.
- **Übersprungen (N)** -- Datensätze, die jemand nach dem Lauf des Stapels bearbeitet hat. B1 lässt diese unangetastet, damit die Rückgängigmachung die neuere Änderung nicht überschreibt. Jeder wird nach Entitätstyp und ID aufgeführt, damit Sie ihn von Hand prüfen können.
- **Fehlgeschlagen (N)** -- Datensätze, die B1 nicht wiederherstellen konnte, mit dem Grund. Die üblichen Ursachen sind ein Protokolleintrag, dessen Details zu groß zum Aufbewahren waren (er zeigt *gekürzter Snapshot*; das Änderungsprotokoll kennzeichnet diese mit *Details wurden gekürzt, dieser Eintrag kann nicht rückgängig gemacht werden*), oder ein Datensatztyp, der nicht zurückgerollt werden kann.

Klicken Sie auf **Schließen**. Der Status des Stapels wechselt zu **rückgängig gemacht**, wenn alles wiederhergestellt wurde, oder zu **teilweise**, wenn etwas übersprungen wurde oder fehlgeschlagen ist. Jeder wiederhergestellte Datensatz erhält außerdem einen eigenen Eintrag *rückgängig gemacht* im Änderungsprotokoll, sodass die Rückgängigmachung selbst nachvollziehbar bleibt.

:::warning
Die Rückgängigmachung ist selbst endgültig: Es gibt kein „Wiederholen“. Prüfen Sie zuerst mit **Ergebnisse anzeigen**, ob es der richtige Stapel ist, und denken Sie daran, dass ein Datensatz, den jemand seit dem Stapel berührt hat, übersprungen und nicht wiederhergestellt wird.
:::

:::tip
Nach einem großen Import, der falsch ausgefallen ist (doppelte Personen, der falsche Mitgliedschaftsstatus, eine falsch zugeordnete Spalte), machen Sie hier den Importstapel rückgängig, korrigieren Sie die Quelldatei und importieren Sie erneut, statt die Personen von Hand zu löschen. Bei Personen, die aus getrennten Importen doppelt hereingekommen sind, nutzen Sie stattdessen [Mögliche Dubletten](../people/searching-people.md#possible-duplicates).
:::

## Verwandte Artikel

- [Änderungsprotokoll](../reports/audit-log.md) -- die vollständige Änderungshistorie, aus der jeder Stapeleintrag stammt
- [Massenbearbeitung von Personen](../people/bulk-editing.md) -- die Aktionen, die Stapel für Massenaktualisierung, Massenlöschung, Massen-Hinzufügen und Massen-Entfernen erzeugen
- [Daten importieren](../people/importing-data.md) -- die Importe mit B1 Transfer, die Importstapel erzeugen
- [Spendenstapel](../donations/batches.md) -- Kollektenstapel unter Spenden, eine andere Sache

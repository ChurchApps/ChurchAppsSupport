---
title: "Gottesdienst auswählen"
description: "Im Gottesdienst-Auswahlbildschirm von B1 Checkin den Gottesdienst wählen, den Sie besuchen; das legt Zeiten und Gruppen für den restlichen Check-in fest."
---

# Gottesdienst auswählen

<div class="article-intro">

Der erste Schritt jedes Check-ins ist die Auswahl des Gottesdienstes, den Sie besuchen. Der Gottesdienstbildschirm erscheint direkt nach dem Laden der App und legt fest, welche Gottesdienstzeiten und Gruppen für den restlichen Check-in-Ablauf verfügbar sind.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Melden Sie sich an](../getting-started/logging-in.md) bei der App B1 Church Checkin an und wählen Sie Ihre Gemeinde aus.
- Stellen Sie sicher, dass Ihr Gemeindeadministrator [Gottesdienste und Gottesdienstzeiten konfiguriert](../../b1-admin/attendance/setup.md) hat, in B1 Admin.

</div>

## So funktioniert es

1. Nach der Anmeldung (oder nach der automatischen Anmeldung bei späteren Besuchen) zeigt die App den **Gottesdienstbildschirm**.
2. Sie sehen eine Liste aller Gottesdienste, die für Ihre Gemeinde eingerichtet wurden. Jeder Gottesdienst erscheint als Zeile mit dem Namen des Gottesdienstes (zum Beispiel „Sonntagmorgen“ oder „Mittwochabend“) und darunter dem **Standort**, zu dem der Gottesdienst gehört.
3. Tippen Sie auf den Gottesdienst, den Sie besuchen. Die Zeile zeigt einen Ladeindikator, während der Gottesdienst geladen wird.

Die App lädt die Gottesdienstzeiten und Gruppen, die diesem Gottesdienst zugeordnet sind, und bringt Sie dann zum [Suchbildschirm für Gemeindemitglieder](./looking-up-members.md) bzw. an einer Auscheck-Station zum [Auscheck-Tastenfeld](./checking-out.md).

An einer Station mit assistiertem Check-in zeigt ein Gottesdienst, dessen [Warteliste](../getting-started/troubleshooting.md#keeping-a-waiting-list-during-an-outage) noch Einträge hat, unter seinem Namen **Warteliste fortsetzen** und die Anzahl an.

## Wenn der Check-in nicht geöffnet ist

Hat Ihr Administrator einer Gottesdienstzeit einen [Check-in-Zeitplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) zugewiesen, lässt die App Familien diese Gottesdienstzeit nur auswählen, während ihr Check-in-Fenster geöffnet ist. Gottesdienstzeiten, deren Fenster gerade geschlossen ist, werden weiterhin auf dem [Haushaltsbildschirm](./household-review.md) angezeigt. Sie sind jedoch als **Geschlossen** markiert (zum Beispiel **Geschlossen · öffnet So 9:30 Uhr**) und bieten keine Gruppenschaltfläche an.

Sind alle Gottesdienstzeiten des von Ihnen angetippten Gottesdienstes geschlossen, teilt Ihnen die App mit, wann der Check-in öffnet – zum Beispiel **„Der Check-in für diesen Gottesdienst öffnet So 9:30 Uhr.“**. (Kann kein Öffnungszeitpunkt angezeigt werden, lautet die Meldung **„Der Check-in für diesen Gottesdienst ist derzeit nicht geöffnet.“**) Tippen Sie auf **Zurück**, um zur Gottesdienstliste zurückzukehren und einen anderen Gottesdienst zu wählen, oder warten Sie, bis das Fenster öffnet, und versuchen Sie es erneut. Eine [Auscheck-Station](../getting-started/admin-settings.md#self-service-and-manned-stations) ignoriert den Zeitplan, da sie nur Personen auscheckt.

:::info
Check-in-Fenster richten sich nach der Zeitzone des Standorts des Gottesdienstes. Ist für diesen Standort keine Zeitzone hinterlegt, wird stattdessen die Zeitzone Ihrer Gemeinde verwendet. Öffnet eine Gottesdienstzeit zur falschen Stunde, bitten Sie Ihren Administrator, die Zeitzone in den Standort- oder Gemeindeeinstellungen zu prüfen. Auf dem Haushaltsbildschirm verwendet der Kiosk außerdem die Uhr des Tablets, um Gottesdienstzeiten zu öffnen und zu schließen. Achten Sie daher darauf, dass das Tablet die richtige Uhrzeit und Zeitzone hat.
:::

:::info
Gottesdienste werden von Ihrem Gemeindeadministrator in B1 Admin im Bereich Anwesenheit eingerichtet. Wenn Sie den erwarteten Gottesdienst nicht sehen, bitten Sie Ihren Administrator zu prüfen, ob er in der [Einrichtung der Anwesenheit](../../b1-admin/attendance/setup.md) angelegt wurde.
:::

## Wenn die Liste leer ist oder nicht geladen werden kann

- **Noch keine Gottesdienste eingerichtet** -- In B1 Admin existieren keine Gottesdienste. Legen Sie sie gemäß der [Anleitung zur Einrichtung der Anwesenheit](../../b1-admin/attendance/setup.md) an und tippen Sie dann auf **Erneut versuchen**.
- **Gottesdienste konnten nicht geladen werden.** -- Das Tablet konnte den Server nicht erreichen. Prüfen Sie die WLAN-Verbindung und tippen Sie auf **Erneut versuchen**. Siehe [Fehlerbehebung und Verhalten ohne Verbindung](../getting-started/troubleshooting.md).

## Den Gottesdienst später ändern

Der Kiosk bleibt bei dem gewählten Gottesdienst, bis jemand ihn ändert. Um zu wechseln – zum Beispiel vom Morgengottesdienst zu einer Abendveranstaltung –, öffnen Sie die [Admin-Einstellungen](../getting-started/admin-settings.md) (siebenmal auf das Logo in der Kopfzeile tippen, dazu die PIN, falls eine festgelegt ist) und tippen Sie auf **Gottesdienst ändern**.

## Was im Hintergrund geschieht

Wenn Sie einen Gottesdienst auswählen, ruft die App alles ab, was der restliche Ablauf benötigt:

- Die **Gottesdienstzeiten** dieses Gottesdienstes (ein einzelner Gottesdienst kann zum Beispiel einen Zeitblock um 9:00 Uhr und einen um 11:00 Uhr haben), einschließlich ihrer Check-in-Fenster.
- Die **Gruppen**, die zu jeder Gottesdienstzeit verfügbar sind (zum Beispiel Krippe, Vorschule, Grundschule), mit ihren Alters- und Klassenstufenbereichen, ihrer Kapazität und ihrem Status „geschlossen“.
- Die **Verknüpfungen von Gruppen und Gottesdienstzeiten**, die festlegen, welche Gruppen zu welchen Zeiten verfügbar sind.
- Die **Check-in-Ankündigung** und das **Datum der Klassenstufenbeförderung** Ihrer Gemeinde.
- Die **Etikettenvorlagen** Ihrer Gemeinde aus dem [Etikettengestalter](../../b1-admin/attendance/labels.md). Die neueste Fassung wird außerdem auf dem Tablet gespeichert, damit Etiketten auch dann mit Ihrem Design gedruckt werden, wenn der Download später fehlschlägt.

Diese Daten werden im Arbeitsspeicher gehalten, damit der restliche Check-in-Ablauf schnell und reaktionsschnell bleibt. Sie werden bei jeder Auswahl eines Gottesdienstes neu geladen; nachdem Sie Gruppen oder Etiketten in B1 Admin geändert haben, verwenden Sie am Kiosk **Gottesdienst ändern**, um die Änderungen zu übernehmen.

:::tip
Ist für Ihre Gemeinde nur ein Gottesdienst eingerichtet, müssen Sie ihn trotzdem antippen, um fortzufahren. Die App wählt einen einzelnen Gottesdienst nicht automatisch aus.
:::

## Nächster Schritt

Nach der Auswahl eines Gottesdienstes suchen Sie Ihre Familie [anhand der Telefonnummer oder des Namens](./looking-up-members.md).

## Verwandte Artikel

- [Anwesenheitseinrichtung](../../b1-admin/attendance/setup.md) -- Gottesdienste, Gottesdienstzeiten und Check-in-Zeitpläne anlegen
- [Admin-Einstellungen und Kiosk-PIN](../getting-started/admin-settings.md) -- den Gottesdienst auf einem laufenden Kiosk ändern
- [Haushaltsmitglieder suchen](./looking-up-members.md)

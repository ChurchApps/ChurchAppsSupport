---
title: "Check-in abschließen"
description: "Schließen Sie den Kiosk-Check-in einer Familie in B1 Checkin ab. Die Seite behandelt Raumlimits, Etikettendruck, Abholsicherheitscodes und die nächsten Schritte der App."
---

# Check-in abschließen

<div class="article-intro">

Sobald Sie Ihren Haushalt überprüft und gegebenenfalls Gruppenzuweisungen vorgenommen haben, können Sie den Check-in abschließen. Dies ist der letzte Schritt im Kiosk-Ablauf: Die App übermittelt die Anwesenheit, druckt Etiketten und setzt sich für die nächste Familie zurück.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Haushalt überprüfen](./household-review.md) auf dem Bildschirm zur Haushaltsprüfung
- [Gruppen zuweisen](./group-assignment.md) für Familienmitglieder, die sich in einer bestimmte Klasse oder ein Programm einchecken sollen
- Optional [Gäste hinzufügen](./adding-guests.md), die Ihre Familie begleiten

</div>

## So checken Sie ein

1. Tippen Sie auf dem **Bildschirm zur Haushaltsprüfung** unten auf die Schaltfläche **Check In**. Die Schaltfläche zeigt, wie viele Personen ausgewählt sind, zum Beispiel **Check In -- 3**.
2. Die App übermittelt die Anwesenheitsdaten an den Server und zeigt **Confirming check-in…**, bis der Server sie bestätigt. Danach zeigt sie den Schritt **Fertig** mit einem grünen Häkchen, **Alles erledigt!**, **Wir wünschen Ihnen einen schönen Gottesdienst.** sowie den Fotos und Vornamen aller Eingecheckten.

Mehr ist nicht nötig. Die Anwesenheit Ihrer Familie wurde erfasst.

Wenn eine der ausgewählten Personen heute bereits für diesen Gottesdienst eingecheckt wurde, erscheint zunächst ein Fenster **Bereits eingecheckt**, das die betreffenden Personen nennt. Tippen Sie auf **Erneut einchecken**, um ihre neuen Gruppenauswahlen zu speichern, oder auf **Abbrechen**, um zum Haushaltsbildschirm zurückzukehren. Erneutes Einchecken aktualisiert den bereits vorhandenen Check-in, statt einen zweiten anzulegen.

Ein Kind, das bereits abgeholt wurde, kommt ohne ausgewählten Raum zurück. Wenn es zurückkehrt, wählen Sie einen Raum, um es erneut einzuchecken. Der frühere Check-in und die Abholung bleiben erfasst.

## Volle Räume und Betreuungsschlüssel {#full-rooms-and-volunteer-ratios}

Wenn Ihre Gemeinde für ihre Räume [Sicherheitsgrenzen](../../b1-admin/attendance/checkin-safety.md) festgelegt hat, prüft der Server diese, bevor er speichert:

- Ist ein ausgewählter Raum **voll oder geschlossen**, wird der Check-in nicht durchgeführt. Die App nennt den Raum, damit Sie einen anderen auswählen können.
- Hat der Gottesdienst einen [Check-in-Zeitplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) und ist dessen Check-in-Zeitfenster gerade nicht geöffnet, wird der Check-in in die Räume dieses Gottesdienstes ebenfalls abgelehnt. Der Bildschirm **Noch kein Check-in möglich** listet den Raum mit dem Grund „Check-in ist gerade nicht geöffnet“ auf. Tippen Sie auf **Räume ändern**, um einen anderen Gottesdienst oder eine andere Gruppe auszuwählen. (Bereits abgeschlossene Gottesdienste werden auf dem [Haushaltsbildschirm](./household-review.md) als **Geschlossen** angezeigt und können nicht ausgewählt werden. Diese Meldung erscheint daher meist nur, wenn ein Zeitfenster während eines Check-ins schließt.)
- Ein Haushalt, der für einen früheren Gottesdienst eingecheckt war, kann später zurückkehren und einen geöffneten Gottesdienst hinzufügen, auch wenn das frühere Zeitfenster bereits geschlossen ist. Die bestehenden Check-ins bleiben erhalten und führen nicht dazu, dass der neue Check-in abgelehnt wird. Dasselbe gilt für einen Raum, den Mitarbeitende nach dem Check-in des Haushalts geschlossen haben: Personen, die heute bereits in diesem Raum sind, bleiben eingecheckt, und nur neue Check-ins in diesen Raum werden abgelehnt.
- Wenn eine Familie eingecheckt wird, füllt die App die Räume vor, die sie beim letzten Mal genutzt hat. Ein Raum, den Mitarbeitende inzwischen für den Check-in geschlossen haben, oder ein Gottesdienst, dessen Check-in-Zeitfenster gerade nicht geöffnet ist, wird aus diesen vorausgefüllten Auswahlen ausgelassen. Wählen Sie für diese Person bei Bedarf einen anderen Raum.
- Ist in einem Kinderraum zu wenig Betreuungspersonal für den vorgegebenen Schlüssel vorhanden, hängt das davon ab, wie Ihre Gemeinde die [Einhaltung des Betreuungsschlüssels](../../b1-admin/attendance/checkin-safety.md#choosing-warn-vs-block) konfiguriert hat. Bei **Warnen** zeigt ein Fenster **Warnung zum Betreuungsschlüssel** an, welcher Raum unter seinem Schlüssel liegt; tippen Sie auf **Trotzdem einchecken**, um fortzufahren, oder auf **Räume ändern**, um zurückzugehen. Bei **Blockieren** wird der Raum auf dem Bildschirm **Noch kein Check-in möglich** mit dem Hinweis „benötigt eine weitere Betreuungsperson“ aufgeführt.

Solange ein Check-in abgelehnt wird, wird nichts gespeichert. Sie können die Räume also ändern und es erneut versuchen, ohne Doppeleinträge zu erzeugen.

## Etikettendruck {#label-printing}

Wenn ein Netzwerkdrucker eingerichtet ist, druckt die App nach dem Check-in automatisch Etiketten, sobald der Server den Check-in bestätigt hat. Der Erfolgsbildschirm zeigt **Namensschilder werden gedruckt...**, während es läuft, und **Namensschilder gedruckt**, sobald die Etiketten an den Drucker gesendet wurden.

- **Namensetiketten** werden für jede Person gedruckt, die einer Gruppe zugewiesen ist, für die die Einstellung **Namensschild drucken** aktiviert ist. Namensetiketten enthalten den Namen der Person, ihre Gruppenzuweisung sowie Allergie- und Hinweisangaben, sofern vorhanden.
- **Abholzettel** werden gedruckt, sobald eine eingecheckte Person einer Gruppe angehört, für die die Einstellung **Abholung durch Eltern** aktiviert ist. Personen, die als **Volunteer** eingecheckt wurden, werden übersprungen. Eine Betreuungsperson, die in einem Raum mit Abholung durch Eltern eingesetzt ist, erhält daher keinen Abholzettel. Der Abholzettel listet die Kinder, ihre Gruppenzuweisungen und einen eindeutigen **vierstelligen Sicherheitscode** auf.

:::info
Derselbe Sicherheitscode erscheint sowohl auf dem Namensetikett des Kindes als auch auf dem Abholzettel der Eltern. Bei der Abholung gleichen Ehrenamtliche die Codes ab, um zu überprüfen, dass die richtige erwachsene Person das jeweilige Kind abholt.
:::

Der Sicherheitscode wird bei jedem Check-in neu erzeugt und besteht nur aus Konsonanten und Ziffern. Vokale werden ausgelassen, damit keine unpassenden Wörter entstehen.

Gestalten Sie Ihre Namensschilder selbst im [Etiketten-Designer](../../b1-admin/attendance/labels.md), können sie außerdem das **Alter**, die **Klassenstufe** und das **Geburtsdatum** des Kindes, dessen **Check-in-Typ** (Mitglied, Gast oder Ehrenamtlicher) sowie Name und Telefonnummer des Erwachsenen drucken, der es eingecheckt hat.

:::warning
Wenn keine Etiketten gedruckt werden, öffnen Sie die Administratoreinstellungen, indem Sie siebenmal auf das **Gemeindelogo** tippen. Tippen Sie anschließend auf **Drucker ändern**, um die Druckerverbindung zu prüfen. Schritte zur Fehlerbehebung finden Sie unter [Druckereinrichtung](../getting-started/printer-setup.md).
:::

## Anwesenheitsmeilensteine

Der Server zählt, wie viele Wochen in Folge jede Person den Gottesdienst besucht hat. Erreicht jemand ein Vielfaches von fünf – 5, 10, 15 Wochen und so weiter –, feiert der Erfolgsbildschirm mit Konfetti und einem Banner **Wochen in Folge!** und bleibt etwas länger stehen, damit die Familie es sieht. Es muss nichts eingerichtet werden; es geschieht automatisch.

## Wenn etwas schiefgeht {#if-something-goes-wrong}

**Der Check-in kann nicht bestätigt werden.** Verliert das Kiosk die Verbindung oder antwortet der Server nicht, zeigt es **Check-in unconfirmed** – *Keep children with you. Ask staff to verify attendance before trying again.* –, und es werden keine Etiketten gedruckt. Tippen Sie auf **Back to lookup** (das Kiosk kehrt auch von selbst dorthin zurück). Der Check-in wurde möglicherweise gespeichert oder auch nicht, daher suchen Sie die Familie erneut: Wer gespeichert wurde, sieht auf dem Haushaltsbildschirm **Already checked in**. Checken Sie nur die Personen ein, die fehlen. Siehe [Fehlerbehebung und Offline-Verhalten](../getting-started/troubleshooting.md).

**Die Etiketten werden nicht gedruckt.** Wurde der Check-in gespeichert, die Etiketten können aber nicht an den Drucker gesendet werden, erscheint das Fenster **Labels need attention**: *Check the printer before retrying. Some labels may have printed. Retrying sends the entire set again.* Tippen Sie nach der Behebung des Druckerproblems auf **Retry printing** oder auf **Continue without printing**, um ohne Etiketten abzuschließen – der Check-in bleibt in jedem Fall erfasst. Befolgen Sie das Verfahren Ihrer Kirche für fehlende oder doppelte Etiketten; ein Helfer kann sie später an einer Station im Modus Assisted Check-in oder Checkout [neu drucken](./checking-out.md#reprinting-labels). Läuft das Kiosk in einem Webbrowser, der nicht drucken kann, weist das Fenster darauf hin, dass zum Drucken eine native Station nötig ist.

## Was nach dem Check-in passiert

- Ist ein Drucker eingerichtet, druckt die App alle Etiketten und kehrt danach automatisch zum **Suchbildschirm** zurück, bereit für die nächste Familie.
- Ist kein Drucker eingerichtet, kehrt die App ebenfalls automatisch zum **Suchbildschirm** zurück.

In beiden Fällen bleibt der Erfolgsbildschirm mindestens 6 Sekunden ab seinem Erscheinen sichtbar (8 Sekunden, wenn er den Meilenstein der Anwesenheit einer Person feiert), damit Familien sehen, dass der Check-in funktioniert hat. Dauert das Drucken länger, kehrt die App etwa eineinhalb Sekunden nach Abschluss des Druckvorgangs zurück.

Eine Fortschrittsleiste **Kehrt zum Start zurück...** unten zeigt, wann der Kiosk zurückgesetzt wird. Sie müssen nichts tippen, um zum Suchbildschirm zurückzukehren. Die App übernimmt den Übergang automatisch. Sobald der Bildschirm einen Moment angezeigt wurde, können Sie darauf tippen, um sofort zurückzukehren. Ein Tippen in den ersten eineinhalb Sekunden wird ignoriert, sodass ein schnelles Doppeltippen auf **Check-in** den Bildschirm nicht überspringt.

:::tip
Die App wird nach jedem Check-in vollständig zurückgesetzt. Es besteht daher keine Gefahr, dass eine Familie die Informationen einer anderen Familie sieht.
:::

## Was gespeichert wird

Wenn Sie auf **Check-in** tippen, sendet die App für jedes Haushaltsmitglied mit einer Gruppenzuweisung folgende Daten an den Server:

- Die **Person**, die eingecheckt wird
- Den **Gottesdienst**, den sie besucht
- Die **Gottesdienstzeit** und die **Gruppe**, denen sie zugewiesen ist
- Ihren **Check-in-Typ** (Mitglied, Gast oder Ehrenamtlicher) aus dem Haushaltsbildschirm
- **Wer die Familie eingecheckt hat** – die Person, deren Name oder Telefonnummer gesucht wurde, sofern diese Person eindeutig ein Erwachsener ist (nicht im Haushalt als Kind markiert und laut Geburtsdatum 18 oder älter oder, wenn kein Geburtsdatum hinterlegt ist, das Haupt- oder Partnermitglied des Haushalts). Wurde nach dem Namen eines Kindes gesucht, wird niemand erfasst.

Auch die Check-in-Zeit wird erfasst. Mitarbeitende sehen diese Details zusammen mit der Auscheckzeit und der Person, die das Kind abgeholt hat, auf der Anwesenheitsliste der Sitzung in B1 Admin. Siehe [Check-in-Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

Diese Daten erscheinen in B1 Admin im Bereich Anwesenheit, wo die Verwaltung Ihrer Gemeinde Anwesenheitsdaten einsehen und pflegen kann. Einzelheiten finden Sie im [Verwaltungshandbuch für den Check-in](../../b1-admin/attendance/check-in.md).

## Verwandte Artikel

- [Haushalt überprüfen](./household-review.md)
- [Auschecken & Kindersicherheit](./checking-out.md) – den Sicherheitscode bei der Abholung verwenden
- [Einen Check-in-Code vom Telefon scannen](./scanning-codes.md) – Etiketten für einen Check-in per Telefon drucken
- [Check-in-Sicherheit](../../b1-admin/attendance/checkin-safety.md) – Kapazitäten, Betreuungsschlüssel und Check-in-Typen in B1 Admin
- [Etiketten-Designer](../../b1-admin/attendance/labels.md)

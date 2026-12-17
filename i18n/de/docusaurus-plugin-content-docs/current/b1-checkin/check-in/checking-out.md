---
title: "Auschecken & Kindersicherheit"
description: "Kinder an einer besetzten B1-Checkin-Station abmelden: mit Sicherheitscodes, geprüften Abholpersonen, Elternausruf, Etikettenneudruck und Notfallmeldungen."
---

# Auschecken & Kindersicherheit

<div class="article-intro">

Auschecken schließt die Schleife beim Kinder-Check-In: Ein Elternteil zeigt den Sicherheitscode von seinem Abhol-Label vor (oder das Personal sucht die Familie über Name oder Telefonnummer), das Kiosk überprüft, wer abholt, und die Kinder werden ausgecheckt. Besetzte Stationen erhalten auch Sicherheits-Tools -- Überprüfung vertrauenswürdiger Abholpersonen, Textnachrichten zum Auffinden von Eltern, Sicherheits-Label-Nachdrucke und einen Notfall-Rundfunk.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Auschecken ist auf Stationen verfügbar, die in den Kiosk-Admin-Einstellungen auf **manned**-Modus eingestellt sind
- Kinder müssen heute [eingecheckt](./completing-checkin.md) worden sein. Ein gedrucktes Abhol-Label mit dem Sicherheitscode ist der übliche Weg, aber das Personal kann die Familie auch über Name oder Telefonnummer finden
- Paging und Notfall-Rundfunk erfordern, dass Ihre Kirche einen Textnachrichten-Provider in B1 Admin verbunden hat

</div>

## Einen Auschecken starten

1. Auf einer bemannten Station tippen Sie auf **Check Out** auf dem Lookup-Bildschirm.
2. Geben Sie den 4-stelligen **Sicherheitscode** vom Abhol-Label der Familie ein. Sie können ihn eingeben, den On-Screen-Zahlenblock verwenden oder den Barcode des Labels mit einem USB- oder Bluetooth-Scanner scannen -- der Code wird automatisch gesendet, sobald alle 4 Ziffern eingegeben sind.
   - Kein Scanner? Tippen Sie auf **Scan** unterhalb des Code-Feldes, um stattdessen die Tablet-Kamera zu verwenden. Halten Sie den QR-Code oder Barcode des Abhol-Labels im Fenster **Scan pickup code** vor die Kamera, dann wird der Code für Sie eingegeben. Standardmäßig wird die Rückkamera verwendet; tippen Sie auf die Wechseltaste, um die Kamera zu wechseln, oder auf **Cancel**, um zur Eingabe zurückzukehren.
3. Das Kiosk zeigt die unter diesem Code eingecheckten Kinder an.

### Eine Familie ohne Code finden

Hat ein Elternteil das Abhol-Label verloren oder ohne Ausdruck eingecheckt, kann das Personal stattdessen die Familie suchen:

1. Tippen Sie auf dem Bildschirm **Check Out** auf **Search by name**.
2. Geben Sie mindestens 2 Buchstaben des Nachnamens der Familie ein und tippen Sie auf **Search**. Möchten Sie stattdessen eine Telefonnummer verwenden, tippen Sie auf **Use phone number** und geben Sie mindestens 4 Ziffern ein.
3. Tippen Sie in den Ergebnissen auf eine Person. Das Kiosk findet alle Mitglieder des Haushalts dieser Person, die heute eingecheckt und noch nicht ausgecheckt sind.

Ist niemand im Haushalt eingecheckt, zeigt das Kiosk **No one in this household is checked in right now.** Tippen Sie auf **New search**, um es erneut zu versuchen, oder auf **Enter code instead**, um zurück zum Code-Zahlenblock zu gehen.

Wird ein Code falsch eingegeben, zeigt der Kiosk **No active check-ins match that code. Please try again.** und leert das Feld; ein Verbindungsproblem zeigt **Couldn't look up that code. Please try again.** Dieselbe Meldung sehen Sie, egal ob nach Code oder Name, wenn der Kiosk die Abholliste des Haushalts oder eines der Kinder nicht laden kann. Dort wird abgebrochen, damit niemand übersehen wird, der als **Not Authorized** markiert ist. Versuchen Sie es erneut, und falls es weiterhin passiert, suchen Sie die Familie in B1 Admin nach und folgen Sie dem Kinderschutzverfahren Ihrer Gemeinde. Der Code-Zahlenblock bietet nur die Zeichen an, die ein Code enthalten kann (Ziffern 2-9 und Konsonanten), sodass ein Code nie einen Vokal, eine 0 oder eine 1 enthalten kann.

:::warning
Die Suche nach einer Familie über den Namen umgeht den Abgleich des Sicherheitscodes. Befolgen Sie daher das Verfahren Ihrer Gemeinde zur Kindersicherheit, etwa die Prüfung eines Ausweises oder den Abgleich der Person mit der Liste vertrauenswürdiger Abholpersonen des Haushalts, bevor Sie Kinder auf diesem Weg auschecken.
:::

## Auswahl der auszuchecken Kinder

Unter **Checking out** erscheint jedes Kind mit einem Kontrollkästchen, und zu Beginn sind alle Kinder markiert. Entfernen Sie die Markierung bei jedem Kind, das bleibt, etwa wenn ein Elternteil ein Kleinkind abholt, während ein älteres Geschwisterkind für einen späteren Gottesdienst bleibt. Nur die markierten Kinder werden ausgecheckt; die übrigen bleiben eingecheckt und können später mit demselben Code ausgecheckt werden.

Entfernen Sie die Markierung bei allen, zeigt das Kiosk „Select at least one child to check out.“, und die Abholschaltflächen sind deaktiviert, bis Sie mindestens ein Kind markieren.

## Überprüfung, wer abholt

Der Auschecken-Bildschirm fragt, wer die Kinder abholt:

- **Vertrauenswürdige Abholpersonen** für den Haushalt erscheinen als antippbare Karten mit Foto und Beziehung -- tippen Sie auf die Person, die vor Ihnen steht.
- **Haushalts-Erwachsene** erscheinen auch in einem Foto-Raster.
- **Other** ermöglicht es Ihnen, einen Namen (mindestens 2 Zeichen) für jemanden einzugeben, der nicht auf der Liste steht, und dann auf **Check Out** zu tippen.

Stimmt ein eingegebener Name mit jemandem überein, der für diesen Haushalt als **Not Authorized** gekennzeichnet ist – der Abgleich ist nachsichtig bei Groß- und Kleinschreibung, Wortreihenfolge und kleinen Tippfehlern –, blockiert das Kiosk das Auschecken mit der Warnung **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* Ein Mitarbeiter kann **Override** wählen, um trotzdem fortzufahren; die Anwesenheitsaufzeichnung zeigt die abholende Person dann als „OVERRIDE: “ gefolgt vom eingegebenen Namen, sodass die Ausnahme später sichtbar bleibt.

Tippen Sie auf eine abholende Person (oder geben Sie unter **Other** einen Namen ein und tippen Sie auf **Check Out**), werden die ausgewählten Kinder ausgecheckt. Die Auscheckzeit und der Name der abholenden Person werden bei der Anwesenheitsaufzeichnung jedes Kindes gespeichert; Mitarbeitende sehen sie in B1 Admin als **Ausgecheckt** und **Abgeholt von**. Siehe [Check-in-Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Vertrauenswürdige und nicht autorisierte Abholpersonen werden vom Kirchenpersonal auf der Seite jeder Person in B1 Admin verwaltet -- siehe [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Eltern anpiepsen

Benötigen Sie einen Elternteil während des Gottesdienstes -- ein Windelwechsel, ein weinendes Kind? Vom Auschecken-Bildschirm einer besetzten Station aus kann das Personal eine **Seite** senden: eine Textnachricht an die Eltern oder Erziehungsberechtigten des Kindes über den Textnachrichten-Provider der Kirche.

1. Geben Sie den Sicherheitscode des Kindes ein (oder suchen Sie die Familie über den Namen), damit dessen Check-in auf dem Bildschirm erscheint.
2. Tippen Sie auf **Page parent**.
3. Tippen Sie auf die voreingestellte Nachricht – **Please come to Nursery.** (mit dem Raum des Kindes zur Abholung) oder **Please come to check-in.**, wenn kein Raum zutrifft –, oder geben Sie eine **Custom message** ein und tippen Sie auf **Send custom message**.
4. Das Kiosk meldet **Sent to 2 phone(s). 0 skipped.** Eltern, die sich von Textnachrichten abgemeldet haben oder keine Handynummer hinterlegt haben, werden übersprungen. Tippen Sie auf **OK**, um zu schließen.

Hat die Kirche keinen Textnachrichten-Provider, zeigt das Kiosk **No SMS provider configured -- set one up in B1Admin Texting settings.**

## Etiketten nachdrucken {#reprinting-labels}

Wenn ein Namensschild oder Abhol-Label verloren oder beschädigt wird, kann das Personal auf einer bemannten Station die Etiketten der Familie vom Auschecken-Bildschirm aus **nachdrucken**: Geben Sie den Sicherheitscode ein (oder suchen Sie die Familie über den Namen) und tippen Sie dann auf **Reprint labels**. Der Nachdruck verwendet denselben Drucker, dieselben Etikettenvorlagen und denselben Sicherheitscode wie das ursprüngliche Check-in, und das Kiosk bestätigt mit **Labels sent to printer**. Druckt keine der Gruppen der Familie Etiketten, lautet die Meldung **No labels to print.**

Wenn Sie eine Familie nach Namen finden und die Kinder zu unterschiedlichen Zeiten eingecheckt wurden, behält jedes Etikett den Code aus seinem eigenen Check-in. **Reprint labels** ist deaktiviert, wenn einer der angezeigten Check-ins keinen 4-stelligen Sicherheitscode hat.

## Notfall-Rundfunk {#emergency-broadcast}

Im Notfall kann das Personal die Erziehungsberechtigten von **jedem eingecheckten Kind** des aktuellen Gottesdienstes auf einmal benachrichtigen:

1. Öffnen Sie die [Admin-Einstellungen](../getting-started/admin-settings.md) des Kiosks (7 schnelle Taps auf das Header-Logo, plus die PIN, falls gesetzt).
2. Tippen Sie auf **Emergency broadcast**. Diese Option funktioniert auf jeder Station, nicht nur auf besetzten.
3. Tippen Sie auf den **Gottesdienst**, an den gesendet werden soll. Der aktuelle Gottesdienst des Kiosks ist vorausgewählt; die Nachricht geht an die Erziehungsberechtigten aller, die heute für diesen Gottesdienst eingecheckt sind.
4. Geben Sie die **Message** ein (mindestens 2 Zeichen) und dann **EMERGENCY** in das Feld **Type EMERGENCY to confirm** -- die Schaltfläche **Send broadcast** bleibt deaktiviert, bis Sie es tun.
5. Das Kiosk meldet **Sent to 42 phone(s). 3 skipped.** – „übersprungen“ bedeutet, dass die Person sich von Textnachrichten abgemeldet hat oder keine Handynummer hinterlegt ist. Tippen Sie auf **OK**, um zu schließen.

:::warning
Der Rundfunk geht an jeden eingecheckten Haushalt für den ausgewählten Gottesdienst. Verwenden Sie ihn nur für echte Notfälle -- Evakuierungen, Sperrungen, extreme Wetterbedingungen.
:::

## Verwandte Artikel

- [Check-In abschließen](./completing-checkin.md) -- wo Sicherheitscodes und Abhol-Labels herkommen
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) -- Konfiguration von Kapazitäten, Verhältnissen, Abholpersonen und der Anforderung an den Textnachrichten-Provider
- [Printer Setup](../getting-started/printer-setup.md) -- Konfiguration des Label-Druckers
- [Admin-Einstellungen und Kiosk-PIN](../getting-started/admin-settings.md) -- Aktivieren des Modus für besetzte Stationen

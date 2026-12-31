---
title: "Auschecken & Kindersicherheit"
description: "Kinder an einer B1-Checkin-Station im Modus Assisted Check-in oder Checkout abmelden: mit Sicherheitscodes, geprüften Abholpersonen, Abholbestätigung und Etikettenneudruck."
---

# Auschecken & Kindersicherheit

<div class="article-intro">

Auschecken schließt die Schleife beim Kinder-Check-In: Ein Elternteil zeigt den Sicherheitscode von seinem Abhol-Label vor (oder das Personal sucht die Familie über Name oder Telefonnummer), das Kiosk überprüft, wer abholt, und die Kinder werden nach einer abschließenden Bestätigung ausgecheckt. Stationen zum Auschecken prüfen außerdem vertrauenswürdige Abholpersonen und drucken Sicherheitsetiketten neu. Das Anpiepsen von Eltern und der Notfall-Broadcast werden über [Live Check-in](../../b1-admin/attendance/live-check-in.md) in B1 Admin gesendet.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Auschecken ist an Stationen verfügbar, die in den Kiosk-[Admin-Einstellungen](../getting-started/admin-settings.md#self-service-and-manned-stations) auf den Modus **Assisted Check-in** oder **Checkout** eingestellt sind
- Kinder müssen heute [eingecheckt](./completing-checkin.md) worden sein oder, bei einer Veranstaltung, die über Mitternacht hinausgeht, innerhalb der letzten 12 Stunden. Ein gedrucktes Abhol-Label mit dem Sicherheitscode ist der übliche Weg, aber das Personal kann die Familie auch über Name oder Telefonnummer finden

</div>

## Einen Auschecken starten

1. An einer Station im Modus Assisted Check-in tippen Sie auf **Check Out** auf dem Lookup-Bildschirm. Eine Checkout-Station öffnet sich bereits auf dem **Check Out**-Tastenfeld.
2. Geben Sie den 4-stelligen **Sicherheitscode** vom Abhol-Label der Familie ein. Sie können ihn eingeben, den On-Screen-Zahlenblock verwenden oder den Barcode des Labels mit einem USB- oder Bluetooth-Scanner scannen -- der Code wird automatisch gesendet, sobald alle 4 Ziffern eingegeben sind.
   - Kein Scanner? Tippen Sie unterhalb des Code-Feldes auf **Scan**, um stattdessen die Kamera des Tablets zu verwenden. Halten Sie den QR-Code oder Barcode des Abhol-Labels im Fenster **Scan pickup code** vor die Kamera, dann wird der Code für Sie eingegeben. Verwendet wird die Kamera, die unter **Scanner camera** in den Admin-Einstellungen gewählt ist (standardmäßig die Frontkamera, sofern Sie sie nicht geändert haben); tippen Sie auf die Wechseltaste, um die Kamera zu wechseln, oder auf **Cancel**, um zur Eingabe zurückzukehren.
3. Das Kiosk zeigt die unter diesem Code eingecheckten Kinder an.

### Eine Familie ohne Code finden

Hat ein Elternteil das Abhol-Label verloren oder ohne Ausdruck eingecheckt, kann das Personal stattdessen die Familie suchen:

1. Tippen Sie auf dem Bildschirm **Check Out** auf **Search by name**.
2. Geben Sie mindestens 2 Buchstaben des Nachnamens der Familie ein und tippen Sie auf **Search**. Möchten Sie stattdessen eine Telefonnummer verwenden, tippen Sie auf **Use phone number** und geben Sie mindestens 4 Ziffern ein.
3. Tippen Sie in den Ergebnissen auf eine Person. Der Kiosk findet alle Mitglieder des Haushalts dieser Person, die eingecheckt und noch nicht ausgecheckt sind.

Ist niemand im Haushalt eingecheckt, zeigt das Kiosk **No one in this household is checked in right now.** Tippen Sie auf **New search**, um es erneut zu versuchen, oder auf **Enter code instead**, um zurück zum Code-Zahlenblock zu gehen.

Wird ein Code falsch eingegeben, zeigt der Kiosk **No active check-ins match that code. Please try again.** und leert das Feld; ein Verbindungsproblem zeigt **Couldn't look up that code. Please try again.** Dieselbe Meldung sehen Sie, egal ob nach Code oder Name, wenn der Kiosk die Abholliste des Haushalts oder eines der Kinder nicht laden kann. Dort wird abgebrochen, damit niemand übersehen wird, der als **Not Authorized** markiert ist. Versuchen Sie es erneut, und falls es weiterhin passiert, suchen Sie die Familie in B1 Admin nach und folgen Sie dem Kinderschutzverfahren Ihrer Gemeinde. Der Code-Zahlenblock bietet nur die Zeichen an, die ein Code enthalten kann (Ziffern 2-9 und Konsonanten), sodass ein Code nie einen Vokal, eine 0 oder eine 1 enthalten kann.

:::warning
Die Suche nach einer Familie über den Namen umgeht den Abgleich des Sicherheitscodes. Befolgen Sie daher das Verfahren Ihrer Gemeinde zur Kindersicherheit, etwa die Prüfung eines Ausweises oder den Abgleich der Person mit der Liste vertrauenswürdiger Abholpersonen des Haushalts, bevor Sie Kinder auf diesem Weg auschecken.
:::

## Auswahl der auszuchecken Kinder

Unter **Checking out** erscheint jedes Kind mit einem Kontrollkästchen, und zu Beginn sind alle Kinder markiert. Entfernen Sie die Markierung bei jedem Kind, das bleibt, etwa wenn ein Elternteil ein Kleinkind abholt, während ein älteres Geschwisterkind für einen späteren Gottesdienst bleibt. Nur die markierten Kinder werden ausgecheckt; die übrigen bleiben eingecheckt und können später mit demselben Code ausgecheckt werden.

Entfernen Sie die Markierung bei allen, zeigt das Kiosk „Select at least one child to check out.“, und die Abholschaltflächen sowie **Reprint labels** sind deaktiviert, bis Sie mindestens ein Kind markieren.

## Überprüfung, wer abholt {#verifying-who-is-picking-up}

Der Auschecken-Bildschirm fragt, wer die Kinder abholt:

- **Vertrauenswürdige Abholpersonen** für den Haushalt erscheinen als antippbare Karten mit Foto und Beziehung -- tippen Sie auf die Person, die vor Ihnen steht.
- **Haushalts-Erwachsene** erscheinen auch in einem Foto-Raster.
- Personen, die als **Not Authorized** gekennzeichnet sind, werden in keiner der beiden Listen angeboten.
- **Other** ermöglicht es Ihnen, einen Namen (mindestens 2 Zeichen) für jemanden einzugeben, der nicht auf der Liste steht, und dann auf **Check Out** zu tippen.

Stimmt ein eingegebener Name mit jemandem überein, der für diesen Haushalt als **Not Authorized** gekennzeichnet ist – der Abgleich ist nachsichtig bei Groß- und Kleinschreibung, Wortreihenfolge und kleinen Tippfehlern und funktioniert mit jedem Alphabet, solange beide Namen im selben geschrieben sind –, blockiert der Kiosk das Auschecken mit der Warnung **Not authorized for pickup**: *Rick Sanders is flagged as not authorized for pickup. Follow your child-safety procedure.* Eine Person aus dem Team kann **Override** wählen, um trotzdem fortzufahren. Dieselbe Warnung kann erscheinen, nachdem Sie auf **Auschecken bestätigen** getippt haben, weil B1 die aktuelle Abholliste des Haushalts an dieser Stelle erneut prüft. So wird erfasst, wenn Mitarbeitende jemanden erst als **Not Authorized** markiert haben, nachdem der Kiosk die Familie geladen hat. Die Anwesenheitsaufzeichnung zeigt die abholende Person dann als „OVERRIDE: “ gefolgt vom eingegebenen Namen und der ID der Station oder des Mitarbeiterkontos, über das sie erfasst wurde, sodass die Ausnahme später sichtbar bleibt. Eine gemeinsam genutzte Station kann nicht erkennen, welcher Helfer sie gerade bedient hat; folgen Sie daher dem Verfahren Ihrer Kirche, um festzuhalten, wer die Ausnahme genehmigt hat.

Wenn Sie eine abholende Person antippen (oder unter **Other** einen Namen eingeben und auf **Check Out** tippen), öffnet sich **Confirm pickup**. Dieses Fenster listet die ausgewählten Kinder und *Picking up — Name* auf (*Override • Picking up — Name* nach einer Überschreibung). Gleichen Sie die Namen mit der Person vor Ihnen ab und tippen Sie dann auf **Confirm checkout**, oder auf **Cancel**, um zurückzugehen. Das Kiosk zeigt **Checked out successfully** an und kehrt zu seinem Startbildschirm zurück: dem Suchbildschirm an einer Station im Modus Assisted Check-in oder dem Code-Tastenfeld an einer Checkout-Station. Die Auscheckzeit und der Name der abholenden Person werden bei der Anwesenheitsaufzeichnung jedes Kindes gespeichert; Mitarbeitende sehen sie in B1 Admin als **Ausgecheckt** und **Abgeholt von**. Siehe [Check-in-Details](../../b1-admin/attendance/recording-attendance.md#check-in-details).

:::info
Vertrauenswürdige und nicht autorisierte Abholpersonen werden vom Kirchenpersonal auf der Seite jeder Person in B1 Admin verwaltet -- siehe [Check-In Safety](../../b1-admin/attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people).
:::

## Eltern anpiepsen {#paging-a-parent}

Benötigen Sie einen Elternteil während des Gottesdienstes – für einen Windelwechsel, ein weinendes Kind? Das Anpiepsen ist am Kiosk nicht mehr verfügbar. Mitarbeiter mit **Edit Attendance** senden Seiten über [Live Check-in](../../b1-admin/attendance/live-check-in.md#paging-a-parent) in B1 Admin: Finden Sie das Kind in einem Raum oder unter **Recent families**, klicken Sie auf **Page parent**, geben Sie die Nachricht ein und klicken Sie auf **Send page**.

## Etiketten nachdrucken {#reprinting-labels}

Wenn ein Namensschild oder Abhol-Label verloren oder beschädigt wird, kann das Personal an einer Station im Modus Assisted Check-in oder Checkout die Etiketten der Familie vom Auschecken-Bildschirm aus **nachdrucken**: Geben Sie den Sicherheitscode ein (oder suchen Sie die Familie über den Namen), stellen Sie sicher, dass die Kinder, deren Etiketten Sie benötigen, markiert sind, und tippen Sie dann auf **Reprint labels**. Nur die Etiketten der markierten Kinder werden neu gedruckt. Der Nachdruck verwendet denselben Drucker, dieselben Etikettenvorlagen und denselben Sicherheitscode wie das ursprüngliche Check-in, und das Kiosk bestätigt mit **Labels sent to printer**. Der Nachdruck checkt niemanden aus.

Nachdem Mitarbeiter ein Kind in Live Check-in [in einen anderen Raum verschoben](../../b1-admin/attendance/live-check-in.md#moving-a-child-to-another-room) haben, drucken Sie die Etiketten des Kindes auf diesem Weg neu, damit das Namensschild den neuen Raum zeigt. Druckt keine der Gruppen der Familie Etiketten, lautet die Meldung **No labels to print.**

Wenn Sie eine Familie über den Namen finden und die Kinder zu unterschiedlichen Zeiten eingecheckt wurden, behält jedes Etikett den Code aus seinem eigenen Check-in. **Reprint labels** ist deaktiviert, wenn einer der ausgewählten Check-ins keinen 4-stelligen Sicherheitscode hat.

Können die Etiketten nicht gesendet werden, bieten Ihnen das Fenster **Labels need attention** die Optionen **Retry printing** oder **Continue without printing**.

## Notfall-Broadcast {#emergency-broadcast}

Der Notfall-Broadcast, der die Erwachsenen jedes für einen Gottesdienst eingecheckten Haushalts per Textnachricht erreicht, wurde von den Admin-Einstellungen des Kiosks zu [Live Check-in](../../b1-admin/attendance/live-check-in.md#emergency-broadcast) in B1 Admin verschoben. Lassen Sie B1 Admin am Check-in-Tisch auf einem Telefon oder Computer geöffnet, damit Mitarbeiter schnell darauf zugreifen können. Dieselbe Seite enthält eine [Evakuierungsliste](../../b1-admin/attendance/live-check-in.md#evacuation-roster), die Sie einfrieren und drucken können.

## Verwandte Artikel

- [Check-In abschließen](./completing-checkin.md) -- wo Sicherheitscodes und Abhol-Labels herkommen
- [Check-In Safety](../../b1-admin/attendance/checkin-safety.md) -- Konfiguration von Kapazitäten, Verhältnissen, Abholpersonen und der Anforderung an den Textnachrichten-Provider
- [Live Check-in](../../b1-admin/attendance/live-check-in.md) — Eltern anpiepsen, den Notfall-Broadcast und den Abholverlauf in B1 Admin
- [Printer Setup](../getting-started/printer-setup.md) -- Konfiguration des Label-Druckers
- [Admin-Einstellungen und Kiosk-PIN](../getting-started/admin-settings.md) — Auswahl des Stationsmodus Assisted Check-in oder Checkout

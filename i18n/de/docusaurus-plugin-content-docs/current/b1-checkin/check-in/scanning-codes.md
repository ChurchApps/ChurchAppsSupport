---
title: "Einen Check-in-Code vom Telefon scannen"
sidebar_label: "Codes scannen"
description: "Drucken Sie an einem B1-Checkin-Kiosk Namensschilder für eine Familie, die sich bereits per Telefon eingecheckt hat, indem Sie den QR-Code aus der B1-Church-App scannen."
---

# Einen Check-in-Code vom Telefon scannen

<div class="article-intro">

Familien, die sich über die [Selbst-Check-in der B1-Church-App](../../b1-church/checkin/self-checkin.md) per Telefon einchecken, brauchen trotzdem Namensschilder und einen Abholzettel. Statt sich am Kiosk erneut zu suchen, halten sie den QR-Code von ihrem Telefon vor die Kamera des Tablets, und der Kiosk druckt die Etiketten für diesen Check-in aus.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Die Familie hat den [Selbst-Check-in](../../b1-church/checkin/self-checkin.md) in der B1-Church-App für den heutigen Gottesdienst abgeschlossen und hat den Bildschirm **Sie sind eingecheckt!** mit seinem QR-Code geöffnet
- Am Kiosk ist ein [Drucker ausgewählt](../getting-started/printer-setup.md) – das Scannen druckt nur Etiketten
- Das Tablet hat der App den Kamerazugriff erlaubt (die App fragt beim ersten Mal danach)

</div>

## Was der Kiosk scannt {#what-the-kiosk-scans}

Der QR-Code auf dem Bestätigungsbildschirm des Telefons enthält den **4-stelligen Sicherheitscode** der Familie – denselben Code, der auf ihren Namensschildern und dem Abholzettel steht. Der Kiosk sucht diesen Code unter den heutigen aktiven Check-ins und druckt die Etiketten für alle Personen, die er umfasst, genau so, wie er es nach einem Check-in am Kiosk getan hätte: ein Namensschild für jede Person in einer Gruppe **Namensschild drucken** und einen Abholzettel, wenn jemand in einer Gruppe **Elternabholung** ist. Der Code auf den Etiketten entspricht dem Code auf dem Telefon, sodass die Abholung genauso funktioniert.

Am Suchscanner werden nur QR-Codes gelesen. Den Strichcode auf dem gedruckten Etikett können Sie stattdessen beim [Check-out](./checking-out.md) scannen.

## Einen Code scannen {#scanning-a-code}

1. Tippen Sie auf dem [Suchbildschirm](./looking-up-members.md) auf **Code scannen** (das QR-Symbol unter dem Tastenfeld).
2. Der Bildschirm **Code scannen** öffnet sich mit der Kameraansicht und dem Hinweis **Halten Sie den QR-Code von Ihrem Telefon vor die Kamera**. Standardmäßig wird die **Frontkamera** verwendet, damit ein wandmontiertes Tablet der Person zugewandt ist (den Standard ändern Sie unter **Scanner-Kamera** in den [Admin-Einstellungen](../getting-started/admin-settings.md#the-admin-settings-options)); tippen Sie auf die Schaltfläche **Kamera wechseln** in der Ecke der Kameraansicht, um zur Rückkamera zu wechseln.
3. Halten Sie das Telefon ruhig einige Zentimeter vor die Kamera. Das Tablet vibriert, sobald es den Code gelesen hat.
4. Der Kiosk zeigt **Ihre Etiketten werden gedruckt ...** mit den Fotos und Vornamen der gefundenen Personen und sendet die Etiketten dann an den Drucker.
5. Wenn der Druck abgeschlossen ist, erscheint die Meldung **Etiketten an Drucker gesendet**, und der Kiosk kehrt zum Suchbildschirm zurück, bereit für die nächste Familie.

Tippen Sie jederzeit auf den **Zurück-Pfeil** oben auf dem Scanbildschirm, um ohne Scannen zum Tastenfeld zurückzukehren.

:::info
Beim Scannen wird keine Anwesenheit erfasst – das geschah, als die Familie sich per Telefon eingecheckt hat. Die Räume lassen sich dadurch ebenfalls nicht ändern. Um ein Kind in eine andere Gruppe zu verschieben, suchen Sie die Familie [per Telefonnummer oder Name](./looking-up-members.md) und checken Sie sie erneut ein; der Kiosk warnt, dass sie bereits eingecheckt ist (**Bereits eingecheckt**), und lässt Sie mit den neuen Gruppen **Erneut einchecken**.
:::

## Meldungen, die Sie sehen können {#messages-you-may-see}

| Meldung | Bedeutung |
|---|---|
| **Zu diesem Code gibt es keinen aktiven Check-in. Checken Sie zuerst auf Ihrem Telefon ein.** | Der Code gehört nicht zu den heutigen aktiven Check-ins. Die Familie hat den Selbst-Check-in möglicherweise nicht abgeschlossen, sich bei einer anderen Gemeinde eingecheckt oder ist bereits ausgecheckt worden. Scannen Sie erneut oder suchen Sie die Familie per Telefonnummer oder Name und checken Sie sie am Kiosk ein. |
| **Dieser Code konnte nicht abgefragt werden. Bitte versuchen Sie es erneut.** | Die Abfrage ist fehlgeschlagen, meist weil das Tablet die Verbindung verloren hat. Prüfen Sie das WLAN und scannen Sie erneut. |
| **Sie sind eingecheckt! An diesem Gerät ist kein Drucker eingerichtet.** | Der Code wurde gefunden, aber an diesem Tablet ist **Kein Drucker** ausgewählt. Es wird nichts gedruckt. Wählen Sie einen Drucker in den [Druckereinstellungen](../getting-started/printer-setup.md) aus oder schicken Sie die Familie zu einem Kiosk mit Drucker. |
| **Sie sind eingecheckt! Keine Etiketten nötig.** | Der Code wurde gefunden, aber in keiner Gruppe der Familie ist **Namensschild drucken** oder **Elternabholung** aktiviert, daher gibt es nichts zu drucken. |
| **Kamerazugriff ist erforderlich, um Check-in-Codes zu scannen.** | Die App hat keine Kameraberechtigung. Tippen Sie auf **Kamera erlauben** oder erteilen Sie die Berechtigung in den Systemeinstellungen des Tablets. |

Nach einer Fehlermeldung bleibt die Kamera aktiv, damit die Familie es einfach erneut versuchen kann. Derselbe Code wird nach dem Lesen einige Sekunden lang ignoriert, sodass die Etiketten nicht doppelt gedruckt werden, wenn das Telefon vor der Kamera gehalten wird.

## Mit dem Scanner beginnen {#starting-on-the-scanner}

Wenn an einem Platz die meisten Familien per Telefon einchecken, öffnen Sie die [Admin-Einstellungen](../getting-started/admin-settings.md) und aktivieren **Mit Scanner beginnen**. Der Suchbildschirm öffnet sich dann direkt mit der Kamera, und nachdem die Etiketten einer Familie gedruckt wurden, bleibt der Kiosk am Scanner, statt zum Tastenfeld zurückzukehren.

Eine Familie ohne Check-in per Telefon kann weiterhin das Tastenfeld verwenden: Tippen Sie auf den **Zurück-Pfeil** im Scanbildschirm, um zur Suche per Telefon und Name zu gelangen. Beim nächsten Laden des Suchbildschirms (nachdem der Check-in dieser Familie abgeschlossen ist) öffnet sich der Scanner wieder.

Die Einstellung wird nur auf diesem Tablet gespeichert, sodass Sie einen scanner-orientierten Platz neben einem normalen Selbstbedienungskiosk haben können.

## Verwandte Artikel {#related-articles}

- [Selbst-Check-in](../../b1-church/checkin/self-checkin.md) – wie Familien sich über die B1-Church-App einchecken
- [Mitglieder suchen](./looking-up-members.md) – das Tastenfeld und die Namenssuche
- [Check-in abschließen](./completing-checkin.md#label-printing) – welche Etiketten gedruckt werden und warum
- [Check-out und Kindersicherheit](./checking-out.md) – das gedruckte Etikett bei der Abholung scannen
- [Druckereinrichtung](../getting-started/printer-setup.md)

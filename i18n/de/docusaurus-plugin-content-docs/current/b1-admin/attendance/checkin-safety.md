---
title: "Anmeldungssicherheit"
description: "Konfigurieren Sie Kindersicherheit in B1 Admin: Raumkapazität, Betreuungsschlüssel, Listen vertrauenswürdiger Abholpersonen, Eltern-Benachrichtigungen per SMS und Notfall-Broadcasts für den Check-in."
---

# Anmeldungssicherheit

<div class="article-intro">

B1 enthält eine Reihe von Kindsicherheitsmaßnahmen für die Anmeldung: Raumkapazitätsgrenzen und Verhältnisse von Freiwilligen zu Kindern, Alter und Klassenstufenanleitung am Kiosk, Anmeldungstypen, die Mitglieder, Gäste und Freiwillige unterscheiden, und eine vertrauenswürdige Abholerliste pro Haushalt, die beim Auschecken überprüft wird. Diese Seite beschreibt, wie Sie die einzelnen Sicherheitsfunktionen in B1 Admin konfigurieren.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie Ihre [Anwesenheitsstruktur](setup.md) und [Anmeldekioske](check-in.md) ein
- Räume sind [Gruppen](../groups/creating-groups.md), die mit Gottesdienstzeiten verknüpft sind – die Sicherheitseinstellungen unten befinden sich in der Gruppe
- Page-a-Parent und Notfall-Broadcast erfordern einen verbundenen SMS-Anbieter ([Text In Church](../integrations/services/text-in-church.md), [Clearstream](../integrations/services/clearstream.md) oder Mutual Ministry)

</div>

## Raumkapazität und Schließung eines Raums {#room-capacity-and-closing-a-room}

Jeder Anmeldungsraum (Gruppe) kann seine eigenen Limits durchsetzen. Öffnen Sie die Gruppe, klicken Sie auf **Bearbeiten**, um ihre Einstellungen zu bearbeiten, und finden Sie den Abschnitt **Anmeldungskapazität**:

- **Kapazität** – Die maximale Anzahl von Personen, die gleichzeitig in diesem Raum angemeldet sein können. Wenn der Raum voll ist, wird die Anmeldung darin blockiert und der Kiosk zeigt den vollen Raum an. Die Raumauswahl des Kiosks markiert außerdem jeden Raum als **Offen** oder **Voll**, aktualisiert alle 30 Sekunden.
- **Gastkapazität** – Eine optionale separate Obergrenze für die Anzahl der Gäste, die der Raum aufnehmen kann.
- **Für Anmeldung geschlossen** – Setzen Sie auf **Ja**, um alle Anmeldungen in diesem Raum sofort zu stoppen (z.B. wenn eine Klasse abgesagt ist oder ein Raum nicht verfügbar ist). Abmeldungen funktionieren weiterhin.

## Freiwilligenverhältnisse {#volunteer-ratios}

Der gleiche Abschnitt **Anmeldungskapazität** in der Gruppe enthält auch Personalregeln:

- **Kinder pro Freiwilligem** – Die maximale Anzahl von Kindern, die jeder angemeldete Freiwillige betreuen kann (z.B. 5 bedeutet einen Freiwilligen pro fünf Kinder).
- **Mindestanzahl der Freiwilligen** – Die kleinste Anzahl von Freiwilligen, die angemeldet sein müssen, bevor Kinder sich im Raum anmelden können.

Freiwillige zählen zu diesen Regeln, wenn sie am Kiosk mit dem Typ **Freiwilliger** angemeldet sind (siehe [Anmeldungstypen](#check-in-types) unten).

### Warnung vs. Blockierung wählen {#choosing-warn-vs-block}

Wie streng die Verhältnisse durchgesetzt werden, ist eine kirchenweite Einstellung:

1. Gehen Sie in B1 Admin zu **Einstellungen** und öffnen Sie den Abschnitt **Anmeldung**.
2. Stellen Sie die **Freiwilligenverhältnis-Durchsetzung** ein:
   - **Warnung (mit Bestätigung erlauben)** – Der Kiosk zeigt eine Warnung an, wenn ein Raum das Verhältnis überschreitet oder unter der Mindestanzahl von Freiwilligen liegt, und ein Mitarbeiter kann bestätigen, um trotzdem fortzufahren. Dies ist die Standardeinstellung.
   - **Blockieren (Anmeldung verhindern)** – Die Anmeldung zum Raum wird verweigert, bis genügend Freiwillige angemeldet sind.

:::info
Kapazität und Für Anmeldung geschlossen sind immer harte Grenzen – die Wahl zwischen Warnung und Blockierung gilt nur für Freiwilligenverhältnisse.
:::

## Anmeldungstypen {#check-in-types}

Jede Anmeldung erfasst, ob die Person ein **Mitglied**, ein **Gast** oder ein **Freiwilliger** ist. Der Typ wird am Kiosk über Chips auf dem Haushaltsbildschirm ausgewählt (Mitglied ist die Standardeinstellung); an einer [Station im Modus Assisted Check-in](../../b1-checkin/getting-started/admin-settings.md#self-service-and-manned-stations) wählt ihn der Freiwillige aus, der den Kiosk betreut. Wurde ein Typ falsch gewählt, können Mitarbeiter ihn während des Gottesdienstes in [Live Check-in](live-check-in.md#correcting-a-check-in-type) korrigieren. Typen werden in den Sicherheitsregeln verwendet – Freiwillige bieten Abdeckung der Verhältnisse, und Gäste zählen gegen die Gastkapazität des Raums.

## Alter und Klassenstufe Raumanleitung {#age-and-grade-room-guidance}

Sie können für jeden Raum Alters- oder Klassenstufengrenzen festlegen, damit der Kiosk Familien zu passenden Räumen führt:

- Verwenden Sie in den Gruppeneinstellungen den Abschnitt **Alter & Klassenstufe**, um das Mindestalter/Maximalalter (Jahre und Monate) und/oder die Klassenstufe für den Raum festzulegen.
- Am Kiosk werden Räume, für die ein Kind geeignet ist, hervorgehoben und Räume, für die es nicht geeignet ist, sind abgeblendet. Ein abgeblendeter Raum kann mit einer Bestätigung des Personals weiterhin gewählt werden – die Anleitung blockiert nie hart. Der Kiosk kennzeichnet jeden Raum als **Geeignet**, **Außerhalb der Altersspanne** oder **Geschlossen**; siehe [Alters- und Klassenstufenanleitung](../../b1-checkin/check-in/group-assignment.md#age-and-grade-guidance).

Klassenstufen werden am **Klassenstufenüberlegungs-Datum** Ihrer Kirche überarbeitet:

1. Gehen Sie in B1 Admin zu **Einstellungen** und öffnen Sie den Abschnitt **Klassenstufenüberleitung**.
2. Stellen Sie den Monat und Tag ein, an dem Ihre Kirche Schüler befördert (z.B. 1. August). Alter und Klassenstufen am Kiosk werden bis zum letzten Klassenstufenüberlegungs-Datum berechnet.

## Vertrauenswürdige und nicht autorisierte Abholpersonen {#trusted-and-not-authorized-pickup-people}

Jeder Haushalt kann eine Liste von Personen haben, denen es gestattet ist – oder nicht – seine Kinder abzuholen.

1. Öffnen Sie die Seite einer Person unter **Personen** und finden Sie die Karte **Abholung**.
2. Klicken Sie auf **Hinzufügen**. Suchen Sie nach einer bestehenden Person oder fügen Sie jemanden, der nicht im System ist, hinzu, indem Sie seinen **Namen**, **Beziehung** und ein Foto eingeben.
3. Legen Sie den **Status** fest:
   - **Vertrauenswürdig** – Beim Auschecken erscheint diese Person als anklickbare Abholkarte mit ihrem Foto, was verifizierte Abhol schnell macht.
   - **Nicht autorisiert** -- Wenn jemand versucht, unter diesem Namen abzuholen, blockiert der Kiosk das Auschecken mit einer Warnung. Ein Mitarbeiter kann die Sperre übergehen; dies wird im Anwesenheitseintrag festgehalten. Die Liste wird beim Bestätigen des Auscheckens erneut geprüft, daher wirkt eine Änderung, die Sie hier vornehmen, sofort, auch wenn der Kiosk die Familie bereits geöffnet hat.

Klicken Sie auf den Status-Chip einer Person auf der Karte, um zwischen Vertrauenswürdig und Nicht autorisiert umzuschalten.

Wurde eine Abholperson über die Personensuche hinzugefügt (ist sie also mit einem Personendatensatz verknüpft), wird ihre Telefonnummer unter dem Namen auf der Karte **Abholung** angezeigt: die Mobilnummer oder, falls keine Mobilnummer vorhanden ist, die Privat- oder Geschäftsnummer. Klicken Sie darauf, um anzurufen. Personen, die nur mit Namen hinzugefügt wurden, zeigen keine Telefonnummer.

:::tip
Fügen Sie nach Möglichkeit Fotos zu vertrauenswürdigen Abholpersonen hinzu – der Auschecken-Bildschirm zeigt das Foto, damit Freiwillige die Person vor ihnen visuell überprüfen können.
:::

## Page-a-Parent und Notfall-Broadcast {#page-a-parent-and-emergency-broadcast}

Beide Funktionen senden Textnachrichten über den verbundenen SMS-Anbieter Ihrer Kirche – es gibt keinen integrierten SMS-Service, daher muss zunächst einer der unterstützten Anbieter konfiguriert werden. Wenn Ihr Anbieter [WhatsApp](../settings/whatsapp.md) ist, sollten Sie einen zweiten Weg haben, um Eltern zu erreichen, da die Zustellung nicht garantiert ist.

- **Page a parent** – Über [Live Check-in](live-check-in.md#paging-a-parent) in B1 Admin klicken Mitarbeiter in der Zeile eines eingecheckten Kindes auf **Page parent**, um eine Textnachricht an die Erwachsenen aus dessen Haushalt zu senden (zum Beispiel „Bitte kommen Sie zur Krabbelstube“).
- **Notfall-Broadcast** – Über [Live Check-in](live-check-in.md#emergency-broadcast) können Mitarbeiter alle Erwachsenen aller eingecheckten Haushalte für den ausgewählten Gottesdienst auf einmal per Textnachricht erreichen. Zum Senden muss **SEND** eingetippt werden, um zu bestätigen.

Beide erfordern die Berechtigung **Edit Attendance**. Personen, die sich von Textnachrichten abgemeldet haben oder keine Mobilnummer gespeichert haben, werden automatisch übersprungen – B1 Admin meldet, wie viele Nachrichten gesendet, wie viele fehlgeschlagen und wie viele übersprungen wurden.

:::info
Das Anpiepsen von Eltern und der Notfall-Broadcast sind nicht mehr am B1-Checkin-Kiosk verfügbar. Mitarbeiter senden sie über Live Check-in auf einem Telefon, Tablet oder Computer, auf dem sie in B1 Admin angemeldet sind.
:::

## Abholungen überprüfen {#reviewing-check-outs}

An einem Kiosk-Stand im Modus Assisted Check-in oder Checkout finden Mitarbeiter die Familie über den Sicherheitscode oder, wenn das Abholetikett fehlt, über Nachnamen oder Telefonnummer und können einige Kinder auschecken, während andere bleiben. Jede Abmeldung hält den Zeitpunkt und die Person fest, die das Kind abgeholt hat. Mitarbeiter können dies in B1 Admin einsehen:

- **Während des Gottesdienstes** – [Live Check-in](live-check-in.md) zeigt die Teilnehmerliste jedes Raums, und dessen Tab **Pickup history** listet für ein beliebiges Datum auf, wer abgeholt wurde, von wem und wann.
- **Heute, nach Raum** -- Klicken Sie auf der Seite Anwesenheit neben einem Raum auf **Heute**, um zu sehen, wer noch dort ist und wer abgeholt wurde. Siehe [Wer ist heute in einem Raum?](index.md#seeing-who-is-in-a-room-today).
- **Nach Sitzung oder Person** -- Die Teilnehmerliste der Sitzung und der Anwesenheitsverlauf jeder Person zeigen **Eingecheckt von**, **Ausgecheckt** und **Abgeholt von**. Siehe [Check-in-Details](recording-attendance.md#check-in-details).

## Verwandte Artikel

- [Anmeldung](check-in.md) – Kiosk-Setup und Hardware
- [Live Check-in](live-check-in.md) — Räume beaufsichtigen, Eltern anpiepsen und den Notfall-Broadcast während eines Gottesdienstes
- [Auschecken & Kindsicherheit](../../b1-checkin/check-in/checking-out.md) — der Kiosk-Ablauf für das Auschecken und die Abholüberprüfung
- [Gruppen erstellen](../groups/creating-groups.md) – wo Raumeinstellungen gespeichert sind
- [Anwesenheitseinrichtung](setup.md) – Gottesdienste, Gottesdienstzeiten und Raumzuweisungen
- [Mindestalter für private Nachrichten](../settings/mobile-app.md#member-directory--messaging-settings) – blockiert neue private Nachrichtenkonversationen mit Kindern, während sie weiterhin im Verzeichnis angezeigt werden

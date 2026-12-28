---
title: "Ereigniserinnerungen"
description: "Richten Sie in B1 Admin Ereigniserinnerungen per Push, E-Mail und Textnachricht ein, wählen Sie Zeitpunkt, Empfänger und eine eigene Nachricht, damit Personen rechtzeitig benachrichtigt werden."
---

# Ereigniserinnerungen

<div class="article-intro">

Ereigniserinnerungen benachrichtigen automatisch die richtigen Personen, bevor ein Ereignis stattfindet – zum Beispiel: „Nicht verpassen! Der Workshop zum Thema Gesundheit beginnt morgen um 9:00 Uhr.“ Sie konfigurieren eine Erinnerung einmal am Ereignis, und B1 versendet sie zum geplanten Zeitpunkt per Push-Benachrichtigung, E-Mail und – falls Ihre Kirche den Textversand eingerichtet hat – Textnachrichten. Mitglieder können über ihre eigenen [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) steuern, welche Erinnerungen sie erhalten.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Legen Sie das Ereignis an, an das Sie erinnern möchten (siehe [Kalender erstellen](./creating-calendars.md))
- Um angemeldete Teilnehmende zu erreichen, [aktivieren Sie die Anmeldung](./creating-calendars.md) für das Ereignis
- Um eine ganze Gruppe zu erreichen, stellen Sie sicher, dass das Ereignis zu einer [Gruppe](../groups/creating-groups.md) mit Mitgliedern gehört

</div>

## Eine Erinnerung einrichten {#setting-up-a-reminder}

Sie konfigurieren Erinnerungen im Bereich **Erinnerungen** des Ereignisses. Klappen Sie ihn auf, um die Einstellungen zu sehen.

- Wenn Sie ein **neues Ereignis anlegen**, klappen Sie unten im Editor **Neues Ereignis** den Bereich **Erinnerungen** auf; die Erinnerung wird mit dem Speichern des Ereignisses gesichert.
- Bei einem **bestehenden Ereignis** verwenden Sie den Bereich **Erinnerungen** an einem dieser Orte und klicken Sie auf die Schaltfläche **Speichern** im Bereich: im Dialog, der sich öffnet, wenn Sie im Kalender auf das Ereignis klicken, im Editor **Ereignis bearbeiten** oder auf der Anmeldeseite des Ereignisses (**Kalender > Anmeldungen**, dann das Ereignis).

1. Aktivieren Sie **Erinnerungen aktivieren**.
2. Wählen Sie unter **Wann (bis zu 3)**, wann gesendet werden soll: **7 Tage vorher**, **3 Tage vorher**, **1 Tag vorher** und **Am Tag**. **1 Tag vorher** ist bereits ausgewählt. Sobald drei ausgewählt sind, sind die übrigen deaktiviert, und der Bereich zeigt „Maximal 3 Zeitpunkte ausgewählt“, bis Sie eine abwählen. **Speichern** ist deaktiviert, solange kein Zeitpunkt ausgewählt ist.
3. Legen Sie die **Uhrzeit** fest, zu der die Erinnerung versendet werden soll (Standard ist **9:00 Uhr**, in der [Zeitzone](../settings/church-settings.md#time-zone) Ihrer Kirche).
4. Wählen Sie unter **Wer** aus, wer erinnert werden soll (siehe unten [Wer erhält eine Erinnerung](#who-gets-reminded)).
5. Fügen Sie optional eine **Nachricht (optional)** hinzu. Lassen Sie das Feld leer, um den Standardtext zu verwenden, oder schreiben Sie Ihren eigenen – Sie können `{{eventTitle}}` verwenden; dieser Platzhalter wird durch den Namen des Ereignisses ersetzt.
6. Wählen Sie die **Kanäle**: **Push**-Benachrichtigung und **E-Mail** (beide standardmäßig aktiviert) sowie **Text**, falls Ihre Kirche einen [Anbieter für Textnachrichten](../settings/church-settings.md#texting) verbunden hat.
7. Klicken Sie auf **Speichern** (oder speichern Sie das neue Ereignis).

Um Erinnerungen für ein Ereignis zu beenden, deaktivieren Sie **Erinnerungen aktivieren** und speichern Sie.

Bei einem bereits gespeicherten Ereignis zeigt eine **Live-Vorschau** beim Ändern ungefähr an, wie viele Personen erinnert werden (*~24 Personen werden erinnert*), wie viele Teilnehmende nicht erreicht werden können (*2 nicht verknüpfte Teilnehmende*) und wann die nächsten Versandtermine liegen (*Nächste: 3. März, 9:00 Uhr, 9. März, 9:00 Uhr*) – so können Sie prüfen, ob die Erinnerung richtig aussieht, bevor Sie speichern. Ein brandneues Ereignis hat keine Vorschau, bis es gespeichert wurde.

### Erinnerung sofort senden {#send-now}

Neben **Speichern** bei einem gespeicherten Ereignis befindet sich die Schaltfläche **Jetzt senden**. Sie versendet die Erinnerung sofort an alle, die die Einstellung **Wer** umfasst, über die von Ihnen gewählten Kanäle – praktisch bei einer kurzfristigen Änderung oder einer Erinnerung, die Sie vergessen haben einzuplanen. **Jetzt senden** ist nur verfügbar, wenn die Erinnerung mit aktivierten **Erinnerungen aktivieren** gespeichert wurde; speichern Sie Ihre Änderungen zuerst, damit Nachricht und Empfänger aktuell sind. Danach zeigt eine Zeile das Ergebnis, zum Beispiel *An 24 Personen gesendet*, oder bei aktiviertem Kanal **Text** *An 24 Personen gesendet · 20 per Text, 4 übersprungen*, gefolgt von dem Grund, warum Textnachrichten übersprungen wurden. Das sofortige Senden ändert die geplanten Erinnerungen nicht, die weiterhin zu den festgelegten Zeiten versendet werden.

## Wer erhält eine Erinnerung {#who-gets-reminded}

Die Einstellung **Wer** legt fest, an wen die Erinnerung geht:

- **Nur Angemeldete** – Alle für das Ereignis angemeldeten Personen, die mit einem Personendatensatz verknüpft sind. Dies ist der Standard, wenn für das Ereignis die Anmeldung aktiviert ist, damit eine Erinnerung für ein kleines angemeldetes Ereignis nie versehentlich an eine ganze Gruppe geht.
- **Anmeldende Hauptpersonen / nur Angemeldete** – Eine Erinnerung pro Anmeldung (an die Person, die sich angemeldet hat), statt an jedes Familienmitglied auf der Anmeldung.
- **Gruppenmitglieder** – Alle Personen in der Gruppe des Ereignisses. Dies ist der Standard, wenn das Ereignis keine Anmeldung nutzt.
- **Automatisch** – Verwendet die Angemeldeten, wenn die Anmeldung aktiviert ist, andernfalls die Gruppe.

:::info
Gäste, die nur mit Namen eingetragen wurden (ohne verknüpften Personendatensatz), können keine Erinnerung erhalten, weil kein Konto, kein Gerät und keine E-Mail-Adresse zum Senden vorhanden ist. Die Vorschau zeigt Ihnen, wie viele Teilnehmende in diese Gruppe fallen, damit es keine Überraschungen gibt. Mitglieder, die sich von Mitteilungen abgemeldet haben, werden ebenfalls übersprungen.
:::

## Wann Erinnerungen versendet werden {#when-reminders-are-sent}

- Erinnerungen werden zur **von Ihnen gewählten Uhrzeit** in der Ortszeit Ihrer Kirche und zu jedem ausgewählten Zeitabstand ausgelöst.
- Wenn Sie das **Datum oder die Uhrzeit des Ereignisses ändern**, werden die ausstehenden Erinnerungen automatisch neu geplant – Sie müssen die Erinnerung nicht bearbeiten.
- Wenn Sie das **Ereignis löschen** (oder einen einzelnen Termin eines wiederkehrenden Ereignisses absagen), werden die ausstehenden Erinnerungen automatisch storniert.
- Wiederkehrende Ereignisse werden automatisch behandelt: Jeder kommende Termin erhält eine eigene Erinnerung.

:::tip
Sind **Push** und **E-Mail** aktiviert, wird jede Erinnerung gleichzeitig als Push-Benachrichtigung an die angemeldeten Geräte des Mitglieds und als E-Mail gesendet – die E-Mail wird nicht zurückgehalten, falls der Push fehlschlägt. Mitglieder wählen in ihren [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) für jede Benachrichtigungsart, welche Kanäle sie tatsächlich erreichen, sodass jemand, der E-Mails für Ereigniserinnerungen deaktiviert hat, nur den Push erhält.
:::

## Textnachrichten als Erinnerung {#text-reminders}

Der Kanal **Text** erscheint nur, wenn Ihre Kirche einen Anbieter für Textnachrichten verbunden hat. Textnachrichten werden über den Anbieter Ihrer Kirche versendet, und jede Nachricht kann Ihre Kirche Geld kosten. Sie werden zusätzlich zu einer etwaigen Push- oder E-Mail-Erinnerung verschickt und nur an Personen, die:

- in ihren [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) **Textnachrichten** aktiviert haben und
- in ihrem Profil eine Handynummer hinterlegt haben.

Mitarbeitende mit der Berechtigung, Textnachrichten zu versenden, können **Textnachrichten-Erinnerungen** für eine Person in deren [Datensatz](../people/adding-people.md#text-reminders) aktivieren, in der Zeile unter der Handynummer. Wenn Sie bei einer Erinnerung mit **Text** auf **Jetzt senden** klicken, zeigt B1 an, wie vielen Personen eine Textnachricht gesendet wurde und wie viele übersprungen wurden, zum Beispiel *An 2 Personen gesendet · 1 per Text, 1 übersprungen*.

Jede Nachricht beginnt mit dem Namen Ihrer Kirche, besteht aus einer einzigen Textnachricht und endet mit „Mit STOP antworten, um sich abzumelden.“ Wer mit STOP antwortet, erhält keine Textnachrichten mehr von Ihrer Kirche. Damit STOP-Antworten B1 erreichen, fügen Sie die **URL des Webhooks für eingehende STOP-Nachrichten** aus Ihren [Einstellungen für Textnachrichten](../settings/church-settings.md#texting) in den Webhook für eingehende Nachrichten Ihres Anbieters ein.

Wenn Ihre Kirche per [WhatsApp](../settings/whatsapp.md) textet, wird der Kanal in der B1-App als **WhatsApp** bezeichnet, und Erinnerungen werden mit Ihrer genehmigten **Reminder**-Vorlage versendet.

## Was Mitglieder steuern können {#what-members-can-control}

Erinnerungen berücksichtigen immer die [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) jedes Mitglieds. Ein Mitglied kann:

- **Ereigniserinnerungen** für Push, E-Mail oder Text ausschalten, während andere Benachrichtigungen aktiv bleiben.
- Textnachrichten-Erinnerungen über **Textnachrichten** ein- oder ausschalten.
- **Ruhezeiten** festlegen, damit nicht dringende Benachrichtigungen bis zu einer angemessenen Uhrzeit warten.

Die Entscheidung eines Mitglieds, sich von Ereigniserinnerungen abzumelden, können Sie nicht übergehen. So hält B1 die Anti-Spam-Regeln ein, und Mitglieder behalten die Kontrolle über ihr Postfach.

## Erinnerungen für Dienste {#serving-reminders}

Ehrenamtliche, die in einem Plan eingeplant sind, erhalten eine separate **Dienst-Erinnerung** mit den Plandetails und – solange sie noch nicht geantwortet haben – Schaltflächen **Annehmen / Ablehnen** direkt in der E-Mail. Diese Erinnerungen werden am Plantyp konfiguriert, nicht am Kalenderereignis, und können ebenfalls per Textnachricht versendet werden – siehe [Ehrenamt-Erinnerungen](../serving/plans.md#volunteer-reminders) und [Sonntags-Ehrenamt](../guides/sunday-volunteers.md), wie die Einteilung von Ehrenamtlichen und ihre Erinnerungen funktionieren.

## Nächste Schritte {#next-steps}

- [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) – Was Mitglieder steuern können
- [Anmeldungen verwalten](./managing-registrations.md) – Die Anmeldeseite, auf der Erinnerungen ebenfalls eingerichtet werden können
- [Anleitung zur Veranstaltungsanmeldung](../guides/event-registration.md) – Anmeldung einrichten, damit Erinnerungen Teilnehmende erreichen
- [Kalender erstellen](./creating-calendars.md) – Zurück zur Kalendereinrichtung

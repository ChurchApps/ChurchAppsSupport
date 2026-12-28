---
title: "Haushalt überprüfen"
description: "Überprüfen Sie Ihren Haushalt in B1 Checkin, nachdem Sie eine Person ausgewählt haben, und weisen Sie anschließend für jede Gottesdienstzeit Gruppen zu und markieren Sie Gäste oder Ehrenamtliche, bevor Sie einchecken."
---

# Haushalt überprüfen

<div class="article-intro">

Nachdem Sie eine Person aus den Suchergebnissen ausgewählt haben, lädt die App Ihren gesamten Haushalt und zeigt ihn auf dem Bildschirm zur Haushaltsprüfung an. Dies ist die zentrale Stelle des Check-in-Prozesses, an der Sie alle Familienmitglieder sehen und ihre Gruppenzuweisungen verwalten können, bevor Sie einchecken.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Wählen Sie einen Gottesdienst](./selecting-service.md) auf dem Bildschirm mit den Gottesdiensten aus
- [Suchen Sie ein Gemeindemitglied](./looking-up-members.md) und wählen Sie es aus den Suchergebnissen aus

</div>

## Check-in-Ankündigung {#check-in-announcement}

Hat Ihre Gemeinde eine Check-in-Ankündigung festgelegt, erscheint zuerst ein Fenster **Ankündigung**, bevor der Haushaltsbildschirm erscheint. Lesen Sie die Nachricht und tippen Sie auf **OK**, um fortzufahren. Jede Familie sieht sie einmal; sie erscheint nicht erneut, wenn Sie nach dem Hinzufügen eines Gastes oder dem Ändern von Räumen zu diesem Bildschirm zurückkehren. Die Nachricht legen die Mitarbeitenden der Gemeinde in B1 Admin fest; siehe [Check-in-Ankündigung](../../b1-admin/attendance/check-in.md#check-in-announcement).

## Haushaltsmitglieder anzeigen

Der Bildschirm trägt den Titel **Wer checkt ein?** mit einer Schrittanzeige **Suchen / Auswählen / Fertig** darüber; Sie befinden sich im Schritt **Auswählen**. Jedes Haushaltsmitglied erscheint als Karte. Personen mit dem Mitgliedsstatus **Verstorben** werden nicht aufgeführt; inaktive Mitglieder erscheinen weiterhin, da sie möglicherweise zurückkehren. Jede Karte enthält:

- Seinem **Foto** (oder einem Platzhaltersymbol, falls kein Foto hinterlegt ist)
- Seinem **Anzeigenamen**
- Einer **Zusammenfassung der aktuellen Gruppenzuweisungen** (als kleine Chips unter dem Namen, wenn die Karte eingeklappt ist)
- Einem Abzeichen **Bereits eingecheckt**, falls die Person heute bereits für diesen Gottesdienst eingecheckt wurde
- Einem gelben **Warnabzeichen** mit ihren **Notizen für Namensschild** (Allergien oder andere Hinweise), sofern welche hinterlegt sind
- Einem **Stiftsymbol** an [Stationen im Modus Assisted Check-in](../getting-started/admin-settings.md#self-service-and-manned-stations) für [das Bearbeiten des Profils der Person](#editing-a-profile-manned-stations)
- Einem Pfeil zum **Ausklappen/Einklappen** auf der rechten Seite

Eine Karte erhält einen farbigen Balken am linken Rand, sobald die Person mindestens eine Gruppe ausgewählt hat. Ist der Haushalt ohne Mitglieder geladen, zeigt der Bildschirm **Keine Haushaltsmitglieder gefunden**.

## Ein Mitglied ausklappen

Tippen Sie auf die Karte eines Mitglieds, um sie auszuklappen. Hat die Person Notizen für Namensschild, werden sie oben in der ausgeklappten Karte in einem gelben Hinweis wiederholt. Darunter sehen Sie für jede **Gottesdienstzeit** innerhalb des ausgewählten Gottesdienstes eine Zeile, die früheste zuerst. Gottesdienstzeiten werden nach ihrem geplanten Wochentag und ihrer Startzeit sortiert, sofern eine Startzeit festgelegt ist; andernfalls nach der Uhrzeit in ihrem Namen (sodass „9:00 AM“ vor „10:30 AM“ kommt). Gottesdienstzeiten ohne Uhrzeit im Namen erscheinen zuletzt, alphabetisch sortiert. Jede Zeile zeigt:

- Den **Namen der Gottesdienstzeit** (zum Beispiel „9:00 AM“ oder „11:00 AM“)
- Die **angebotenen Gruppen** für diese Gottesdienstzeit, unter dem Namen aufgelistet (zum Beispiel „Krabbelgruppe, Vorschule, Erwachsenen-Bibelkreis“), damit Sie vor Ihrer Auswahl sehen können, welche Kurse verfügbar sind
- Eine **Schaltfläche** mit der aktuell zugewiesenen Gruppe oder „Gruppe auswählen“, falls noch keine Gruppe zugewiesen wurde

Wenn eine Gottesdienstzeit einen [Check-in-Zeitplan](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule) hat und deren Zeitfenster gerade geschlossen ist, zeigt die Zeile anstelle einer Schaltfläche **Geschlossen** an, bei vorhandener nächster Öffnungszeit zusätzlich mit dieser, etwa **Geschlossen · öffnet So 9:30 AM**. Ist die Person für diese Gottesdienstzeit bereits eingecheckt, zeigt die Zeile stattdessen ihre Gruppe mit einem Häkchen an (zum Beispiel **Kids Room 1 · Eingecheckt**), damit Sie sehen, wo sie sich befindet, auch wenn das Zeitfenster bereits geschlossen ist.

Tippen Sie auf die Schaltfläche der Gruppe, um zum [Bildschirm zur Gruppenauswahl](./group-assignment.md) zu gelangen, wo Sie die Gruppe für diese Person und Gottesdienstzeit auswählen oder ändern können.

Die ausgeklappte Karte zeigt außerdem die Chips **Mitglied**, **Gast** und **Ehrenamtlich**. Tippen Sie auf einen davon, um festzulegen, wie diese Person eincheckt. Standardmäßig ist Mitglied ausgewählt, außer dass jemand, der beim letzten Mal als **Ehrenamtlich** eingecheckt war, mit **Ehrenamtlich** beginnt, sodass regelmäßige Ehrenamtliche es nicht jede Woche ändern müssen. Ein gerade hinzugefügter Gast beginnt mit **Gast**. Der Typ ist für Kinderräume wichtig: Ehrenamtliche zählen zum Betreuungsschlüssel von Ehrenamtlichen zu Kindern im Raum, und Gäste zählen auf eine eventuell von Ihrer Gemeinde festgelegte Gästekapazität.

Tippen Sie erneut auf die Karte des Mitglieds, um sie einzuklappen.

## Profil bearbeiten (Stationen im Modus Assisted Check-in) {#editing-a-profile-manned-stations}

An einer Station im [Modus Assisted Check-in](../getting-started/admin-settings.md#self-service-and-manned-stations) hat jede Mitgliedskarte ein **Stiftsymbol** (außer an einer [registrierten Station](../getting-started/admin-settings.md#registering-a-managed-station), die keine Profile bearbeiten kann). Ehrenamtliche können darauf tippen, um einen Datensatz direkt zu korrigieren, ohne B1 Admin zu öffnen:

1. Tippen Sie auf den **Stift** an der Karte des Mitglieds. Das Fenster **Profil bearbeiten** lädt die aktuellen Angaben der Person.
2. Ändern Sie einen der Werte **Vorname**, **Nachname**, **Geburtsdatum** (im Format `YYYY-MM-DD`), **Mobiltelefon**, **E-Mail** oder **Notizen für Namensschild**. Ein Geburtsdatum, das kein gültiger Tag ist oder in der Zukunft liegt, zeigt **Enter a real date as YYYY-MM-DD.** an und wird nicht gespeichert.
3. Tippen Sie auf **Speichern**. **Speichern** bleibt deaktiviert, bis beide Namen ausgefüllt sind. Tippen Sie auf **Abbrechen**, um ohne Speichern zu schließen.

Nur diese Felder werden geändert; alles andere im Datensatz der Person bleibt unberührt. Ein korrigiertes Geburtsdatum wirkt sich sofort auf die [Altershinweise](./group-assignment.md#age-and-grade-guidance) und das gedruckte Alter aus, und Notizen für Namensschild werden auf den Etiketten gedruckt. Kann der Datensatz nicht geladen oder gespeichert werden, zeigt das Fenster **Person konnte nicht geladen werden. Bitte versuchen Sie es erneut.** bzw. **Speichern nicht möglich. Bitte versuchen Sie es erneut.**

:::tip
Notizen für Namensschild sind der Ort für Allergien und medizinische Hinweise. Sie erscheinen als Warnabzeichen auf dem Haushaltsbildschirm und werden auf dem Namensschild des Kindes und dem Abholzettel gedruckt.
:::

:::tip
Sie müssen nicht jedes Familienmitglied einer Gruppe zuweisen. Erwachsene, die am Hauptgottesdienst teilnehmen, können ohne Gruppenzuweisung bleiben. Weisen Sie Gruppen nur Mitgliedern zu, die für eine bestimmte Klasse oder ein bestimmtes Programm eingecheckt werden müssen.
:::

## Navigation von diesem Bildschirm aus

Auf dem Bildschirm zur Haushaltsprüfung haben Sie drei Möglichkeiten:

- **Klappen Sie ein Mitglied aus** und tippen Sie auf eine Gottesdienstzeit-Schaltfläche, um [eine Gruppe zuzuweisen oder zu ändern](./group-assignment.md).
- **Tippen Sie auf Gast hinzufügen** unterhalb der Mitgliederliste, um [einen Gast](./adding-guests.md) zu Ihrem Haushalt hinzuzufügen.
- **Tippen Sie auf Einchecken** am unteren Bildschirmrand, um [den Check-in abzuschließen](./completing-checkin.md), und zwar für alle Personen im Haushalt. Die Schaltfläche zeigt, wie viele Personen ausgewählt sind, zum Beispiel **Einchecken -- 3**, und bleibt mit dem Hinweis **Wählen Sie für mindestens eine Person eine Gruppe** deaktiviert, bis jemand eine Gruppe hat.

Tippen Sie auf den **Zurück-Pfeil** neben dem Titel, um zum Suchbildschirm zurückzukehren und mit einer anderen Familie neu zu beginnen.

:::info
Gruppenzuweisungen aus einem früheren Check-in für denselben Gottesdienst werden automatisch vorausgefüllt. Wenn Ihre Kinder jede Woche dieselben Gruppen besuchen, müssen Sie möglicherweise nichts ändern. Prüfen Sie einfach und checken Sie ein.
:::

## Nächste Schritte

- [Gruppen zuweisen](./group-assignment.md) für Familienmitglieder, die sich für eine bestimmte Klasse oder ein bestimmtes Programm anmelden müssen.
- [Einen Gast hinzufügen](./adding-guests.md), wenn jemand mit Ihrer Familie zu Besuch ist.
- [Check-in abschließen](./completing-checkin.md), wenn alle Zuweisungen korrekt aussehen.

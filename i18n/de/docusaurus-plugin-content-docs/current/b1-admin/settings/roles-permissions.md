---
title: "Rollen und Berechtigungen"
description: "Richten Sie in B1 Admin Rollen ein, um festzulegen, was Mitarbeitende und ehrenamtlich Tätige sehen und ändern dürfen – von Spenden und Anwesenheit bis zu Personen und Gruppen."
---

# Rollen und Berechtigungen

<div class="article-intro">

Mit Rollen legen Sie fest, worauf verschiedene Benutzer in Ihrem ChurchApps-Konto zugreifen dürfen. Sie können eigene Rollen für Mitarbeitende, ehrenamtlich Tätige und andere Teammitglieder anlegen, jeweils mit eigener Zugriffsstufe, damit Ihre Daten geschützt bleiben.

</div>

## Schulungsvideo {#training-video}

<YouTube id="ZzCIkinVMnE" title="Rollen, Berechtigungen und das Einladen Ihres Teams in B1" next="Einrichten von Gottesdiensten und Anwesenheit in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen Zugriff als Domain-Administrator oder eine Rolle mit der Berechtigung, Rollen zu verwalten
- Halten Sie eine Liste Ihrer Teammitglieder und der Bereiche bereit, die sie benötigen
- Sehen Sie sich die unten aufgeführten Berechtigungskategorien an, um Ihre Rollen zu planen

</div>

## Auf Rollen zugreifen {#accessing-roles}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links) und klappen Sie **Einstellungen** auf.
2. Klicken Sie auf **Rollen**.
3. Die Seite Rollen zeigt alle derzeit für Ihre Gemeinde definierten Rollen. Die Spalte **Mitglieder** zeigt, wie viele Benutzer in jeder Rolle sind, und die Zeile **(Alle)** zeigt **Alle Benutzer**.

Die Seiten Rollen benötigen die Berechtigung **Rollen und Benutzer anzeigen**; Änderungen erfordern **Rollen und Benutzer bearbeiten** (beide im Abschnitt **Personen und Gruppen**). Wer **Rollen und Benutzer anzeigen** besitzt, aber nicht **Kircheneinstellungen bearbeiten**, sieht im Sprungmenü weiterhin **Einstellungen**, der Eintrag öffnet jedoch direkt diese Seite Rollen. Die Schaltfläche **Rolle hinzufügen** und die Zeile **(Alle)** erscheinen nur für Personen, die Rollen bearbeiten können. Der Link **Bearbeiten** in der Zeile einer Rolle erfordert außerdem die Berechtigung, Personen anzuzeigen.

## Eine Rolle erstellen {#creating-a-role}

Klicken Sie oben auf der Seite Rollen auf **Rolle hinzufügen**. Das Menü bietet:

- **Eigene Rolle hinzufügen** -- Öffnet ein Formular **Rolle bearbeiten** oberhalb der Liste. Geben Sie einen **Rollennamen** ein und klicken Sie auf **Speichern**. Die neue Rolle startet ohne Berechtigungen.
- **Rolle „Buchhaltung“ hinzufügen**, **Rolle „Gemeindemitarbeitende“ hinzufügen**, **Rolle „Inhaltsadministration“ hinzufügen** und **Rolle „Lektionsadministration“ hinzufügen** -- Vorgefertigte Rollen mit einer sinnvollen Auswahl an Berechtigungen. B1 bittet um Bestätigung und legt dann die Rolle an. Sie können ihre Berechtigungen danach wie bei jeder anderen Rolle ändern.

## Eine Rolle umbenennen oder löschen {#renaming-or-deleting-a-role}

Fahren Sie mit der Maus über die Zeile einer Rolle und klicken Sie auf **Bearbeiten**. Ändern Sie im Formular **Rolle bearbeiten** den **Rollennamen** und klicken Sie auf **Speichern**, oder klicken Sie auf **Löschen** und bestätigen Sie, um die Rolle zu entfernen. Die Rolle **Domain-Administratoren** kann nicht gelöscht werden.

## Die Seite einer Rolle verstehen {#understanding-a-roles-page}

Klicken Sie auf den Namen einer Rolle, um deren Seite zu öffnen. Sie hat zwei Bereiche:

- **Mitglieder** (links) -- Die Personen in der Rolle, mit Name und E-Mail-Adresse.
- **Berechtigungen bearbeiten** (rechts) -- Die Berechtigungen, die Sie der Rolle erteilen können.

Die Zeile **(Alle)** öffnet eine Seite für Berechtigungen, die für jeden Benutzer Ihrer Gemeinde gelten; sie hat keine Mitgliederliste.

## Benutzer einer Rolle hinzufügen {#adding-users-to-a-role}

1. Öffnen Sie die Rolle und klicken Sie im Bereich **Mitglieder** auf **Hinzufügen**. Es öffnet sich ein Formular **Hinzufügen zu** für diese Rolle.
2. Geben Sie einen Namen oder eine E-Mail-Adresse in das Suchfeld ein und klicken Sie auf die Suchschaltfläche.
3. Klicken Sie neben der Person auf die Schaltfläche zum Hinzufügen. Sie wird sofort der Rolle zugewiesen, und B1 bietet an, ihr eine Einladungs-E-Mail zu senden, damit sie sich anmelden kann.
4. Ist die Person noch nicht in Ihrer Gemeinde erfasst, klicken Sie unter den Suchergebnissen auf **Neuen Benutzer anlegen**, geben Sie **Vorname**, **Nachname** und **E-Mail** ein und klicken Sie auf **Speichern**.

Um den Namen oder die E-Mail-Adresse eines Mitglieds zu ändern, klicken Sie in dessen Zeile auf das Bearbeiten-Symbol.

## Benutzer aus einer Rolle entfernen {#removing-users-from-a-role}

1. Öffnen Sie die Rolle, die den Benutzer enthält, den Sie entfernen möchten.
2. Suchen Sie die Person in der Liste **Mitglieder**.
3. Klicken Sie in ihrer Zeile auf das Löschsymbol und bestätigen Sie.

Ihre Gemeinde muss immer mindestens einen Domain-Administrator haben, daher kann das letzte Mitglied der Rolle **Domain-Administratoren** nicht entfernt werden. B1 zeigt die Meldung „Mindestens ein Domain-Administrator ist erforderlich. Fügen Sie einen weiteren Domain-Administrator hinzu, bevor Sie diesen entfernen.“ an. Der einzige Domain-Administrator kann die Gemeinde außerdem nicht verlassen oder das eigene Konto nicht löschen, solange niemand anderes zu **Domain-Administratoren** hinzugefügt wurde.
## Berechtigungen konfigurieren {#configuring-permissions}

Jede Rolle kann Zugriff auf bestimmte Bereiche von B1 Admin erhalten. Im Bereich **Berechtigungen bearbeiten** sind die Berechtigungen in Abschnitte gruppiert, die Sie aufklappen können, etwa **Anwesenheit**, **Inhalt**, **Spenden**, **Formulare und Pläne**, **Lektionen**, **Nachrichten**, **Personen und Gruppen** und **Aufgaben**. Geben Sie in das Feld **Berechtigungen filtern** einen Begriff ein, um nur passende Berechtigungen anzuzeigen.

Aktivieren oder deaktivieren Sie eine Berechtigung, um sie der Rolle zu erteilen oder zu entziehen. Jede Änderung wird sofort gespeichert; es gibt keine Schaltfläche Speichern. Beachten Sie, dass **Kircheneinstellungen bearbeiten**, mit dem sich die Seite Einstellungen öffnet, im Abschnitt **Inhalt** liegt. Jede Abschnittsüberschrift zeigt, wie viele ihrer Berechtigungen die Rolle hat, etwa **2 von 5**, und diese Anzahl aktualisiert sich, während Sie Kästchen aktivieren und deaktivieren.

### Berechtigungen für Spenden {#donations-permissions}

Der Abschnitt **Spenden** enthält diese Berechtigungen:

- **Spendenübersichten anzeigen** -- Zugriff auf den Bereich Spenden, einschließlich der Seiten Übersicht, Stapel, Fonds, Kampagnen und Spendenbescheinigungen.
- **Spenden anzeigen** -- Einzelne Spenden sehen, etwa die Gaben innerhalb eines Stapels, sowie die Seite [Fehlgeschlagene Gaben](../donations/failed-gifts.md).
- **Spenden bearbeiten** -- Volle Kontrolle: Spenden und Stapel hinzufügen, bearbeiten und löschen, [Stapel schließen und wieder öffnen](../donations/batches.md#closing-and-reopening-a-batch), fehlgeschlagene Gaben erneut versuchen und den [Stripe-Import](../donations/stripe-import.md) ausführen.
- **Spenden erfassen** -- Stapel anlegen, öffnen sowie Spenden erfassen, bearbeiten oder löschen, aber nur in Stapeln, die noch geöffnet sind. Personen mit nur dieser Berechtigung sehen keine geschlossenen Stapel, können Stapel nicht löschen, nicht schließen oder wieder öffnen, die Stapelliste nicht drucken oder exportieren und keine Spenden ändern, die über Online-Spenden eingegangen sind.
- **Einstellungen bearbeiten** -- Spendeneinstellungen verwalten.

Wer **Spenden erfassen**, aber nicht **Spendenübersichten anzeigen** besitzt, sieht unter **Spenden** nur die Seite **Stapel** mit den offenen Stapeln. **Spenden erfassen** allein genügt, damit ein Zählteam einen Stapel öffnen und die selbst erfassten Gaben sehen kann; lassen Sie **Spenden anzeigen** ausgeschaltet, damit es keine geschlossenen Stapel und keine Spendenhistorie einzelner Personen sieht. Einzelheiten finden Sie unter [Wer einen Stapel ändern kann](../donations/batches.md#who-can-change-a-batch), und unter [Wer sieht was](../donations/index.md#who-can-see-what) finden Sie jede Seite der Spenden.

### Inhaltsberechtigungen

Der Abschnitt **Inhalte** umfasst die Website, Predigten, Kalender und Anmeldungen:

- **Inhalte bearbeiten** -- Website-Seiten, Blöcke und Erscheinungsbild, Kalender und Termine, die Navigation im Mitgliederportal und Push-Benachrichtigungen bearbeiten. Die meisten Kalender und Website-Seiten benötigen diese Berechtigung.
- **Gottesdienste bearbeiten** -- Livestream-Zeiten und Stream-Einstellungen unter Predigten verwalten. Dies ist eine andere Berechtigung als **Gottesdienste bearbeiten** im Abschnitt **Anwesenheit**, die die Einrichtung der Anwesenheit (Standorte, Gottesdienste und Gottesdienstzeiten) steuert. Achten Sie beim Erteilen auf die Überschrift des Abschnitts.
- **Anmeldungen anzeigen** und **Anmeldungen bearbeiten** -- die Teilnehmerliste einer Veranstaltung lesen oder zusätzlich Zahlungen, Rückerstattungen und Stornierungen erfassen. Siehe [Anmeldungen verwalten](../calendars/managing-registrations.md).
- **Kalenderkonflikte & Genehmigungen auflösen** -- Anfragen für Räume, Ressourcen und Veranstaltungen auf der Seite [Genehmigungen](../calendars/approvals.md) genehmigen oder ablehnen.
- **Kircheneinstellungen bearbeiten** -- öffnet die Seite Einstellungen, einschließlich Standorte, [Anpassungspakete](./customizations.md) (eigene Felder) und [Stapel](./batches.md).

### Wo die Berechtigungen der einzelnen Bereiche erläutert werden

Mehrere Abschnitte dieser Website listen genau auf, welche Schaltflächen jede Berechtigung freischaltet:

- [Die Gruppenseite -- Wer was tun kann](../groups/group-page.md#who-can-do-what)
- [Formularzugriff & Berechtigungen](../forms/form-access.md)
- [Anwesenheit -- Wer sieht was](../attendance/index.md#who-sees-what)
- [Spenden -- Wer sieht was](../donations/index.md#who-can-see-what)
- [Dienstbereiche, Teams und Planarten](../serving/ministries-and-teams.md) für den Dienst sowie die Stufen Anzeigen, Bearbeiten und Verwalten bei [Workflows](../serving/workflows.md)

### Nur Namen von Personen {#people-names-only}

Der Abschnitt **Personen und Gruppen** enthält **Nur Namen von Personen anzeigen**. Verwenden Sie diese Berechtigung für ehrenamtlich Tätige, die Personen über ihren Namen nachschlagen müssen – zum Beispiel, um jemanden in einem Suchfeld auszuwählen –, ohne Zugriff auf das vollständige Verzeichnis zu haben. Mit dieser Berechtigung allein kann eine Person:

- Nach Personen über den Namen suchen und die Liste der kürzlich hinzugefügten Personen sehen, dabei aber nur den Namen, das Foto und den Mitgliedsstatus jeder Person sehen
- Nicht nach E-Mail-Adressen suchen, keine Kontaktdaten sehen und das Verzeichnis **Personen** nicht öffnen

Kombinieren Sie **Nur Namen von Personen anzeigen** mit **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten** für ehrenamtlich Tätige, die die Anwesenheit im Unterricht erfassen. **Personen** in ihrem Menü öffnet dann **Gruppen**, wo sie die Liste **Alle Gruppen** öffnen und die Namen der Mitglieder und die Sitzungen jeder Klasse sehen können. Mit **Anwesenheit bearbeiten** können sie außerdem [Anwesenheit erfassen](../attendance/recording-attendance.md) und Besucher hinzufügen, indem sie deren Namen suchen. Namen sind keine Links zu Personendatensätzen, und vertrauliche Gruppen bleiben verborgen, sofern die ehrenamtlich tätige Person nicht Mitglied ist.

B1 Admin blendet Links und Schaltflächen aus, für die eine Rolle keine Berechtigung hat. Die Liste **Alle Gruppen** ist zum Beispiel nur für Personen verfügbar, die Gruppen bearbeiten, Gruppenmitglieder anzeigen oder Personen anzeigen können, oder die **Nur Namen von Personen anzeigen** zusammen mit **Anwesenheit anzeigen** oder **Anwesenheit bearbeiten** haben (alle anderen werden zurück zum Dashboard geleitet). Die Einrichtung der Anwesenheit erscheint nur mit **Gottesdienste bearbeiten**, die Schaltfläche **E-Mail** einer Gruppe nur für Personen mit **Gruppenmitglieder bearbeiten** (die Berechtigung für den Versand von Gruppen-E-Mails), das Drucken einer Gruppenliste erfordert **Gruppenmitglieder anzeigen** oder dass man diese Gruppe leitet, und das Löschen eines Kalendertermins erfordert **Inhalte bearbeiten** (oder das Zurückziehen einer eigenen ausstehenden Anfrage).

### Konten für Check-in-Terminals {#check-in-kiosk-accounts}

Das Konto, mit dem sich ein [B1 Checkin](../../b1-checkin/getting-started/logging-in.md)-Terminal anmeldet, benötigt die Berechtigung **Check-in** im Abschnitt **Anwesenheit** (oder **Anwesenheit bearbeiten**). Mit **Check-in** allein kann das Terminal Familien über Namen oder Telefonnummer suchen, sie ein- und auschecken und anzeigen, wer ein Kind abholen darf – ohne Zugriff auf das Personenverzeichnis.

Check-in wird nicht mehr über die Zeile **(Alle)** erteilt. Eine Mitgliedschaft in einer Rolle mit anderen Berechtigungen erlaubt es niemandem, das Terminal zu betreiben; fügen Sie **Check-in** einer Rolle wie „Check-in-Ehrenamtliche“ hinzu und nehmen Sie die Terminal-Konten in diese Rolle auf.

:::warning
**Domain-Administratoren** haben vollen Zugriff auf alle Bereiche Ihres ChurchApps-Kontos. Ihre Berechtigungen lassen sich weder ändern noch einschränken. Verwenden Sie diese Rolle nur für Ihre vertrauenswürdigsten Administratoren.
:::

:::tip
Legen Sie gezielte Rollen an, etwa „Schatzmeister“ mit nur Zugriff auf **Spenden**, „Zählteam“ mit nur **Spenden erfassen** oder „Check-in-Ehrenamtliche“ mit nur Zugriff auf **Anwesenheit**. So gilt das Prinzip der minimalen Berechtigung, und Ihre Daten bleiben geschützt. Mehr dazu, wie ChurchApps Ihre Informationen schützt, finden Sie unter [Datensicherheit](./data-security.md).
:::

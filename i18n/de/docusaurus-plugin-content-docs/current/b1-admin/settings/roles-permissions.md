---
title: "Rollen & Berechtigungen"
description: "Richten Sie in B1 Admin Rollen ein, um festzulegen, was Mitarbeitende und Ehrenamtliche sehen und ändern dürfen – von Spenden und Anwesenheit bis zu Personen und Gruppen."
---

# Rollen & Berechtigungen

<div class="article-intro">

Mit Rollen steuern Sie, worauf verschiedene Benutzer in Ihrem ChurchApps-Konto zugreifen können. Sie können eigene Rollen für Mitarbeitende, Ehrenamtliche und andere Teammitglieder anlegen, jeweils mit eigener Zugriffsebene, um Ihre Daten zu schützen.

</div>

## Schulungsvideo

<YouTube id="ZzCIkinVMnE" title="Roles, Permissions, and Inviting Your Team in B1" next="Setting Up Services and Attendance in B1" nextUrl="/docs/b1-admin/attendance/setup" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen Domain-Admin-Zugriff oder eine Rolle mit der Berechtigung, Rollen zu verwalten
- Halten Sie eine Liste der Teammitglieder und der Bereiche bereit, zu denen sie Zugriff brauchen
- Sehen Sie sich die unten aufgeführten verfügbaren Berechtigungskategorien an, um Ihre Rollen zu planen

</div>

## Auf Rollen zugreifen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links) und klappen Sie **Settings** auf.
2. Klicken Sie auf **Roles**.
3. Die Seite Roles zeigt alle derzeit für Ihre Gemeinde definierten Rollen. Die Spalte **Members** zeigt, wie viele Benutzer in jeder Rolle sind, und die Zeile **(Everyone)** zeigt **All users**.

Für die Seiten Roles benötigen Sie die Berechtigung **View Roles and Users**; zum Ändern von etwas brauchen Sie **Edit Roles and Users** (beide im Bereich **People and Groups**). Wer **View Roles and Users**, aber nicht **Edit Church Settings** hat, sieht **Settings** im Sprungmenü weiterhin, die Seite öffnet sich jedoch direkt auf dieser Seite Roles. Die Schaltfläche **Add role** und die Zeile **(Everyone)** erscheinen nur für Personen, die Rollen bearbeiten dürfen; der Link **Edit** in der Zeile einer Rolle erfordert außerdem die Berechtigung, Personen anzuzeigen.

## Eine Rolle anlegen

Klicken Sie oben auf der Seite Roles auf **Add role**. Das Menü bietet:

- **Add Custom Role** -- Öffnet ein Formular **Edit Role** oberhalb der Liste. Geben Sie einen **Role Name** ein und klicken Sie auf **Save**. Die neue Rolle beginnt ohne Berechtigungen.
- **Add "Accounting" Role**, **Add "Church Staff" Role**, **Add "Content Admin" Role** und **Add "Lessons Admin" Role** -- Fertige Rollen mit einer sinnvollen Auswahl an Berechtigungen. B1 bittet um Bestätigung und legt die Rolle dann an. Sie können ihre Berechtigungen anschließend wie bei jeder anderen Rolle ändern.

## Eine Rolle umbenennen oder löschen

Fahren Sie in der Zeile einer Rolle mit der Maus darüber und klicken Sie auf **Edit**. Ändern Sie im Formular **Edit Role** den **Role Name** und klicken Sie auf **Save**, oder klicken Sie auf **Delete** und bestätigen Sie, um die Rolle zu entfernen. Die Rolle **Domain Admins** kann nicht gelöscht werden.

## Die Seite einer Rolle verstehen

Klicken Sie auf den Namen einer Rolle, um deren Seite zu öffnen. Sie hat zwei Bereiche:

- **Members** (links) -- Die Personen in der Rolle mit Name und E-Mail-Adresse.
- **Edit Permissions** (rechts) -- Die Berechtigungen, die Sie der Rolle erteilen können.

Die Zeile **(Everyone)** öffnet eine Seite für Berechtigungen, die für jeden Benutzer Ihrer Gemeinde gelten; sie hat keine Mitgliederliste.

## Benutzer einer Rolle hinzufügen {#adding-users-to-a-role}

1. Öffnen Sie die Rolle und klicken Sie im Bereich **Members** auf **Add**. Es öffnet sich ein Formular **Add To** für diese Rolle.
2. Geben Sie einen Namen oder eine E-Mail-Adresse in das Suchfeld ein und klicken Sie auf die Suchschaltfläche.
3. Klicken Sie neben der Person auf die Hinzufügen-Schaltfläche. Sie wird sofort der Rolle hinzugefügt, und B1 bietet an, ihr eine Einladungs-E-Mail zu senden, damit sie sich anmelden kann.
4. Wenn die Person noch nicht in Ihrer Gemeinde ist, klicken Sie unter den Suchergebnissen auf **Create New User**, geben Sie **First Name**, **Last Name** und **Email** ein und klicken Sie auf **Save**.

Um den Namen oder die E-Mail-Adresse eines Mitglieds zu ändern, klicken Sie auf das Bearbeiten-Symbol in dessen Zeile.

## Benutzer aus einer Rolle entfernen

1. Öffnen Sie die Rolle, die den Benutzer enthält, den Sie entfernen möchten.
2. Suchen Sie die Person in der Liste **Members**.
3. Klicken Sie in deren Zeile auf das Löschsymbol und bestätigen Sie.

Ihre Gemeinde muss immer mindestens einen Domain-Admin haben, daher kann das letzte Mitglied von **Domain Admins** nicht entfernt werden. B1 zeigt „At least one Domain Admin is required. Add another Domain Admin before removing this one.“ an. Der einzige Domain-Admin kann die Gemeinde außerdem nicht verlassen oder das eigene Konto nicht löschen, bis jemand anderes zu **Domain Admins** hinzugefügt wurde.

## Berechtigungen konfigurieren {#configuring-permissions}

Jede Rolle kann Zugriff auf bestimmte Bereiche von B1 Admin erhalten. Im Panel **Edit Permissions** sind Berechtigungen in Abschnitte gruppiert, die Sie aufklappen können, etwa **Attendance**, **Content**, **Donations**, **Forms and Plans**, **Lessons**, **Messaging**, **People and Groups** und **Tasks**. Geben Sie im Feld **Filter permissions** ein, um nur die passenden Berechtigungen anzuzeigen.

Aktivieren oder deaktivieren Sie eine Berechtigung, um sie der Rolle zu erteilen oder zu entziehen. Jede Änderung wird sofort gespeichert; es gibt keine Schaltfläche Save. Beachten Sie, dass **Edit Church Settings**, das die Seite Settings öffnet, im Bereich **Content** liegt. Jede Abschnittsüberschrift zeigt an, wie viele ihrer Berechtigungen die Rolle hat, etwa **2 of 5**, und der Zähler aktualisiert sich, wenn Sie Kästchen aktivieren und deaktivieren.

### Berechtigungen für Spenden

Der Bereich **Donations** enthält diese Berechtigungen:

- **View Donation Summaries** -- Zeigt den Bereich Spenden, einschließlich der Seiten Summary, Batches, Funds, Campaigns und Giving Statements.
- **View Donations** -- Zeigt einzelne Spenden, etwa die Gaben innerhalb einer Batch, und die Seite [Failed Gifts](../donations/failed-gifts.md).
- **Edit Donations** -- Volle Kontrolle: Spenden und Batches hinzufügen, bearbeiten und löschen, [Batches schließen und wieder öffnen](../donations/batches.md#closing-and-reopening-a-batch), fehlgeschlagene Gaben erneut versuchen und [Import Missing Gifts](../donations/stripe-import.md) ausführen.
- **Enter Donations** -- Batches hinzufügen, öffnen und Spenden erfassen, bearbeiten oder löschen, aber nur in Batches, die noch offen sind. Personen mit nur dieser Berechtigung sehen keine geschlossenen Batches, können Batches weder löschen noch schließen oder wieder öffnen, die Liste der Batches weder drucken noch exportieren und keine Gaben ändern, die über Online-Spenden eingegangen sind.
- **Edit Settings** -- Spendeneinstellungen verwalten.

Wer **Enter Donations**, aber nicht **View Donation Summaries** hat, sieht unter **Donations** nur die Seite **Batches** mit den offenen Batches. **Enter Donations** allein genügt einem Zähl-Team, um eine Batch zu öffnen und die selbst erfassten Gaben zu sehen; lassen Sie **View Donations** deaktiviert, damit sie keine geschlossenen Batches oder die Spendenhistorie anderer sehen. Siehe [Wer kann eine Batch ändern](../donations/batches.md#who-can-change-a-batch) für Details und [Wer sieht was](../donations/index.md#who-can-see-what) für alle Seiten des Bereichs Donations.

### Berechtigungen für Inhalte

Der Bereich **Content** umfasst die Website, Predigten, Kalender und Anmeldungen:

- **Edit Content** -- Website-Seiten, Blöcke und Erscheinungsbild, Kalender und Veranstaltungen, die Navigation des Mitgliederportals und Push-Benachrichtigungen bearbeiten. Die meisten Kalender- und Website-Seiten benötigen diese Berechtigung.
- **Edit Services** -- Livestream-Zeiten und Stream-Einstellungen unter Sermons verwalten. Dies ist eine andere Berechtigung als **Edit Services** im Bereich **Attendance**, die die Anwesenheitseinrichtung steuert (Campus, Gottesdienste und Gottesdienstzeiten); achten Sie beim Erteilen auf die Abschnittsüberschrift.
- **View Registrations** und **Edit Registrations** -- Die Teilnehmerliste der Anmeldungen zu einer Veranstaltung lesen oder zusätzlich Zahlungen, Erstattungen und Stornierungen erfassen. Siehe [Anmeldungen verwalten](../calendars/managing-registrations.md).
- **Resolve Calendar Conflicts & Approvals** -- Anfragen für Räume, Ressourcen und Veranstaltungen auf der Seite [Approvals](../calendars/approvals.md) genehmigen oder ablehnen.
- **Edit Church Settings** -- Öffnet die Seite Settings, einschließlich Campus, [Anpassungspakete](./customizations.md) (benutzerdefinierte Felder) und [Batches](./batches.md).

### Wo die Berechtigungen der einzelnen Bereiche erklärt werden

Mehrere Abschnitte dieser Website listen genau auf, welche Schaltflächen jede Berechtigung freischaltet:

- [Die Gruppenseite – wer was tun kann](../groups/group-page.md#who-can-do-what)
- [Formularzugriff & Berechtigungen](../forms/form-access.md)
- [Anwesenheit – wer was sieht](../attendance/index.md#who-sees-what)
- [Spenden – wer was sehen kann](../donations/index.md#who-can-see-what)
- [Dienstbereiche, Teams und Planarten](../serving/ministries-and-teams.md) für Serving sowie die Stufen Ansehen/Bearbeiten/Verwalten bei [Workflows](../serving/workflows.md)

### Nur Namen von Personen {#people-names-only}

Der Bereich **People and Groups** enthält **View People Names Only**. Nutzen Sie diese Berechtigung für Ehrenamtliche, die Personen nur über den Namen nachschlagen müssen – etwa um jemanden in einem Suchfeld auszuwählen –, ohne Zugriff auf das vollständige Verzeichnis. Nur mit dieser Berechtigung kann eine Person:

- nach Personen über den Namen suchen und die Liste der kürzlich hinzugefügten Personen sehen, aber nur den Namen, das Foto und den Mitgliedschaftsstatus jeder Person sehen
- nicht nach E-Mail-Adressen suchen, keine Kontaktdaten sehen und das Verzeichnis **People** nicht öffnen

Kombinieren Sie **View People Names Only** mit **View Attendance** oder **Edit Attendance** für Ehrenamtliche, die die Anwesenheit im Unterricht erfassen. **People** öffnet in ihrem Menü dann **Groups**, wo sie die Liste **All groups** öffnen und die Namen der Teilnehmer und die Termine jeder Klasse sehen können. Mit **Edit Attendance** können sie zusätzlich [Anwesenheit erfassen](../attendance/recording-attendance.md) und Besucher durch Suche nach deren Namen hinzufügen. Namen sind keine Links zu Personendatensätzen, und vertrauliche Gruppen bleiben verborgen, sofern der Ehrenamtliche nicht Mitglied ist.

B1 Admin blendet Links und Schaltflächen aus, für die eine Rolle keine Berechtigung hat. Zum Beispiel ist die Liste **All groups** nur für Personen verfügbar, die Gruppen bearbeiten, Gruppenmitglieder oder Personen anzeigen können, oder die **View People Names Only** zusammen mit **View Attendance** oder **Edit Attendance** haben (andere werden zum Dashboard zurückgeschickt). Die Anwesenheitseinrichtung erscheint nur mit **Edit Services**, die Schaltfläche **Email** einer Gruppe erscheint nur für Personen mit **Edit Group Members** (die Berechtigung zum Senden von Gruppen-E-Mails), das Drucken einer Gruppenliste erfordert **View Group Members** oder dass Sie diese Gruppe leiten, und das Löschen eines Kalendereintrags erfordert **Edit Content** (oder das Zurückziehen Ihrer eigenen ausstehenden Anfrage).

### Konten für Check-in-Kioske {#check-in-kiosk-accounts}

Das Konto, mit dem sich ein [B1 Checkin](../../b1-checkin/getting-started/logging-in.md)-Kiosk anmeldet, benötigt die Berechtigung **Checkin** im Bereich **Attendance** (oder **Edit Attendance**). Mit nur **Checkin** kann der Kiosk Familien über Name oder Telefonnummer suchen, sie ein- und auschecken und anzeigen, wer ein Kind abholen darf – ohne Zugriff auf das Personenverzeichnis.

Checkin wird nicht mehr über die Zeile **(Everyone)** erteilt. Die Mitgliedschaft in einer Rolle mit anderen Berechtigungen erlaubt es niemandem, den Kiosk zu betreiben; fügen Sie **Checkin** einer Rolle wie „Check-In Volunteers“ hinzu und nehmen Sie die Kiosk-Konten in diese Rolle auf.

Mitarbeiter, die den Check-in über [Live Check-in](../attendance/live-check-in.md) beaufsichtigen, benötigen **View People** sowie **View Attendance** oder **Edit Attendance**; Eltern anpiepsen, Räume verschieben, Check-in-Typen korrigieren und den Notfall-Broadcast erfordern **Edit Attendance**. Das Registrieren und Verwalten von Check-in-Stationen auf dem Tab **Stations** erfordert **Edit Church Settings**.

:::warning
**Domain Admins** haben vollen Zugriff auf alle Bereiche Ihres ChurchApps-Kontos. Ihre Berechtigungen können nicht geändert oder eingeschränkt werden. Verwenden Sie diese Rolle nur für Ihre vertrauenswürdigsten Administratoren.
:::

:::tip
Richten Sie gezielte Rollen ein, etwa „Treasurer“ nur mit Zugriff auf **Donations**, „Counting Team“ nur mit **Enter Donations** oder „Check-In Volunteer“ nur mit Zugriff auf **Attendance**. So folgen Sie dem Prinzip der minimalen Berechtigung und schützen Ihre Daten. Wie ChurchApps Ihre Informationen schützt, lesen Sie unter [Datensicherheit](./data-security.md).
:::

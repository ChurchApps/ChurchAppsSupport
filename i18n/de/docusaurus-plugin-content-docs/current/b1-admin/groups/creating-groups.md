---
title: "Gruppen erstellen"
description: "Richten Sie in B1 Admin eine neue Gruppe ein – von der Wahl einer Kategorie und dem Namen bis zur Konfiguration von Beitrittsregeln, Bezeichnungen, Nachrichten und Anwesenheitseinstellungen."
---

# Gruppen erstellen

<div class="article-intro">

Eine Gruppe in B1 Admin anzulegen ist unkompliziert. Sie legen eine Kategorie fest, benennen Ihre Gruppe und konfigurieren dann ihre Einstellungen. Gruppen helfen Ihnen, Ihre Kirche in sinnvolle Einheiten wie Hauskreise, Ausschüsse und Kurse zu gliedern.

</div>

## Schulungsvideo {#training-video}

<YouTube id="uG93pXVreNo" title="Gruppen erstellen und Mitglieder hinzufügen in B1" next="Beitrittsanfragen und Gruppenkalender in B1" nextUrl="/docs/b1-admin/groups/group-join-requests" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, Gruppen zu verwalten. Siehe [Rollen & Berechtigungen](../people/roles-permissions.md), falls Sie Ihre Zugriffsstufe nicht kennen.
- Legen Sie fest, wie Ihre Gruppen kategorisiert werden sollen (zum Beispiel „Hauskreise“, „Dienste“, „Ausschüsse“). Kategorien halten zusammengehörige Gruppen übersichtlich.

</div>

## Eine neue Gruppe hinzufügen {#adding-a-new-group}

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin), klappen Sie **Personen** auf und klicken Sie auf **Gruppen**.
2. Klicken Sie im Seitenkopf auf **Gruppe hinzufügen**. Unterhalb der Liste öffnet sich das Formular **Neue Gruppe**. Geben Sie einen **Kategoriennamen** ein. Kategorien helfen Ihnen, zusammengehörige Gruppen zusammenzufassen (zum Beispiel „Hauskreise“, „Dienste“ oder „Ausschüsse“). Existiert eine Kategorie bereits, können Sie sie aus der Liste auswählen.
3. Geben Sie den **Namen** der Gruppe ein.
4. Klicken Sie auf **Hinzufügen** (oder auf **Abbrechen**, um das Formular zu schließen). Ihre neue Gruppe erscheint in der Liste, mit ihrer Kategorie unter dem Namen.

## Die Gruppeneinstellungen konfigurieren {#configuring-group-settings}

Sobald Ihre Gruppe angelegt ist, können Sie weitere Angaben ergänzen:

1. Klicken Sie in der Liste auf den **Gruppennamen**, um die Gruppe zu öffnen (eine Übersicht, was Sie dort finden, bietet [Die Gruppenseite](./group-page.md)).
2. Klicken Sie auf der linken Seite der Gruppenseite unterhalb der Angaben zur Gruppe auf die Schaltfläche **Bearbeiten**. Das Formular **Gruppendetails** öffnet sich. Die Schaltfläche erscheint nur für Personen mit der Berechtigung **Gruppen bearbeiten**.
3. Konfigurieren Sie folgende Optionen:
   - **Kategoriename** und **Gruppenname** – Ändern Sie die Kategorie der Gruppe oder benennen Sie sie um.
   - **Treffzeit** und **Treffpunkt** – Wann und wo sich die Gruppe in der Regel trifft (zum Beispiel „Mittwochs um 19 Uhr“ in „Raum 204“).
   - **Beschreibung** – Eine kurze Zusammenfassung, worum es in der Gruppe geht, im Formateditor verfasst. Sie ist für Mitglieder sichtbar.
   - **Foto** – Klicken Sie auf das Fotofeld oder auf **Foto hinzufügen**, um ein Bild für die Gruppe auszuwählen oder hochzuladen.
   - **Kurzname (Schlüsselname für URLs)** – Der kurze Schlüsselname, der in der Webadresse der Gruppe auf Ihrer Kirchenwebsite verwendet wird (zum Beispiel `junge-erwachsene`). Ist er leer, wird stattdessen die ID der Gruppe verwendet.
   - **Bezeichnungen** – Weisen Sie der Gruppe eine oder mehrere beschreibende Bezeichnungen zu (zum Beispiel „Vor Ort“, „Online“, „Neue Mitglieder willkommen“). Bezeichnungen sind frei definierbare Schlagwörter; markieren Sie alle zutreffenden oder klicken Sie auf **Neue Bezeichnung hinzufügen**, um eine anzulegen. Bezeichnungen können verwendet werden, um Gruppen im Website-Element Gruppenübersicht zu filtern, und ein Website-Element Gruppenliste kann nur die Gruppen mit einer bestimmten Bezeichnung anzeigen.
   - **Standort** – Der Standort, zu dem die Gruppe gehört, falls Ihre Kirche mehr als einen hat. Die Hauptseite Gruppen kann dann [nach Standort gefiltert](./index.md#overview) werden.
   - **Anmeldung** – Wählen Sie, wer dieser Gruppe beitreten kann:
     - **Offen (Mitglieder können sofort beitreten)** – Jede Person kann ohne Genehmigung beitreten
     - **Beitritt anfragen (Genehmigung durch die Leitung erforderlich)** – Personen müssen eine Beitrittsanfrage stellen, die genehmigt werden muss (siehe [Beitrittsanfragen](./group-join-requests.md))
     - **Geschlossen (nur durch Administration hinzufügen)** – Mitglieder müssen von Leitenden oder Administratoren manuell hinzugefügt werden
   - **Diskussionen** – Schaltet den Chat-Verlauf der Gruppe ein oder aus, in dem jedes Mitglied schreiben kann. Standardmäßig eingeschaltet (**Ja**).
   - **Ankündigungen** – Schaltet einen zweiten Chat-Verlauf ein, der nur der Leitung vorbehalten ist: Mitglieder können lesen und reagieren, aber nur Leitende können schreiben. Standardmäßig eingeschaltet (**Ja**).
   - **Mitgliederliste auf der Website anzeigen** – Auf **Ja** setzen, um die Mitglieder der Gruppe auf ihrer Seite auf Ihrer Kirchenwebsite aufzulisten.
   - **Vertrauliche Gruppe** – Blendet diese Gruppe und ihre Mitgliederliste auf öffentlichen Seiten, im Gruppenfinder und vor Nichtmitgliedern aus. Nutzen Sie dies für sensible Gruppen wie Suchtberatung oder seelsorgerliche Dienste; nur Mitglieder der Gruppe und hauptamtliche Mitarbeitende können sie sehen.
4. Für Kurse und Kinderräume enthält das Formular außerdem diese Abschnitte:
   - **Alter & Klassenstufe** – **Mindestalter** und **Höchstalter** (in Jahren und Monaten) sowie **Mindestklassenstufe** und **Höchstklassenstufe**. Sie dienen dazu, beim Check-in den passenden Raum vorzuschlagen. Lassen Sie sie leer (oder **Keine Begrenzung**) für keine Begrenzung. Siehe [Check-In-Sicherheit](../attendance/checkin-safety.md#age-and-grade-room-guidance).
   - **Check-in-Kapazität** – **Kapazität**, **Gastkapazität**, **Kinder pro Betreuer**, **Mindestanzahl Betreuer** und **Für Check-in geschlossen**. Siehe [Check-In-Sicherheit](../attendance/checkin-safety.md#room-capacity-and-closing-a-room).
   - **Anwesenheit** – **Anwesenheit erfassen** (auf **Ja** setzen, um [Anwesenheit](../attendance/tracking-attendance.md) für diese Gruppe zu erfassen; alternativ können Sie im Abschnitt **Sitzungen** der Gruppenseite auf **Anwesenheit aktivieren** klicken), **E-Mail-Erinnerungen zur Anwesenheit** (erinnert die Leitung der Gruppe, wenn einer der Kalendertermine der Gruppe gestern stattgefunden hat, aber keine Anwesenheit erfasst wurde), **Abholung durch Eltern** und **Namensschild drucken** (Check-in-Optionen für Kindergruppen).
   - **Gottesdienstzeiten (optional)** – Wählen Sie unter **Gottesdienstzeit hinzufügen** eine Gottesdienstzeit und klicken Sie auf das Pluszeichen, um die Gruppe damit zu verknüpfen. Klicken Sie neben einer Gottesdienstzeit auf das Entfernen-Symbol, um sie zu lösen. Details zu Gottesdienstzeiten finden Sie unter [Anwesenheitseinrichtung](../attendance/setup.md).
5. Klicken Sie auf **Speichern**, um Ihre Änderungen zu übernehmen, oder auf **Abbrechen**, um das Formular ohne Speichern zu schließen.

Auf der linken Seite der Gruppenseite sehen Sie die Kategorie, Treffzeit und Treffpunkt, Beschreibung, Bezeichnungen und Gottesdienstzeiten der Gruppe sowie Häkchen bei **Anwesenheit erfassen**, **Namensschild drucken**, **Abholung durch Eltern**, **Diskussionen** und **Ankündigungen**, damit Sie auf einen Blick sehen, was eingeschaltet ist.

:::tip
Eine klare Beschreibung und eine Treffzeit helfen Mitgliedern zu wissen, was sie erwartet, wenn sie einer Gruppe beitreten.
:::

:::info
Schalten Sie sowohl Diskussionen als auch Ankündigungen aus, verschwindet der Reiter Nachrichten für die Gruppe im Mitgliederbereich vollständig. Schalten Sie nur eine aus, wird ihr Reiter ausgeblendet, und Mitglieder werden zum verbliebenen Verlauf geleitet. Bestehende Nachrichten bleiben in beiden Fällen erhalten – die Schalter steuern nur das Verfassen neuer Beiträge.
:::

## Einen Gruppenlink teilen {#sharing-a-group-link}

Laden Sie Personen in eine Gruppe ein, indem Sie einen Link oder QR-Code teilen, der die Gruppenseite auf der B1.church-Website Ihrer Kirche öffnet. Von dort melden sich Personen an und treten bei oder bitten um Aufnahme, je nach der Einstellung **Anmeldung** der Gruppe.

1. Öffnen Sie die Gruppe.
2. Klicken Sie auf der linken Seite der Gruppenseite neben den anderen Aktionen wie **Duplizieren** auf **Teilen**.
3. Ein Fenster **Teilen** öffnet sich mit einem QR-Code und dem Link der Gruppe. Klicken Sie neben dem Link auf das Kopiersymbol, um ihn zu kopieren, oder auf **PNG herunterladen**, um den QR-Code als Bild zu speichern, das Sie auf einen Flyer drucken oder auf einer Folie zeigen können.
4. Klicken Sie auf **Schließen**, wenn Sie fertig sind.

Die Schaltfläche **Teilen** erscheint nur bei regulären Gruppen, die eine öffentliche Seite haben. Sie ist bei [vertraulichen](#configuring-group-settings) Gruppen, archivierten Gruppen und anderen Gruppenarten wie Dienstteams ausgeblendet.

Um alle Ihre Gruppen auf einmal zu teilen, klicken Sie stattdessen im Kopf der Hauptseite Gruppen auf **Teilen**. Dieser Link und QR-Code öffnen die öffentliche Gruppenseite Ihrer Kirche, auf der Personen die Gruppen durchsuchen und um Aufnahme in eine Gruppe bitten können.

:::tip
Mitglieder können denselben Link und QR-Code von der Gruppenseite auf B1.church teilen. Siehe [Gruppendetails](../../b1-church/groups/group-details.md#sharing-a-group).
:::

## Eine Gruppe duplizieren {#duplicating-a-group}

Beginnen Sie eine neue Runde eines wiederkehrenden Kurses oder Dienstes? Statt alle Einstellungen erneut einzugeben, duplizieren Sie eine bestehende Gruppe:

1. Öffnen Sie die Gruppe und klicken Sie auf **Duplizieren** (unterhalb der Schaltfläche **Bearbeiten** auf der linken Seite der Gruppenseite).
2. Bestätigen Sie das Duplizieren.

Die Kopie übernimmt die Einstellungen des Originals – Kategorie, Beschreibung, Foto, Treffzeit und Treffpunkt, Anmeldung, Bezeichnungen, Standort, Chat-Verläufe, Vertraulichkeit, **Mitgliederliste auf der Website anzeigen**, Alters- und Klassenstufenbegrenzungen, Check-in-Kapazität und Anwesenheitsoptionen –, aber **nicht** deren Mitglieder, Gottesdienstzeiten, Kurznamen, Kalendertermine oder Sitzungen. Die neue Gruppe öffnet sich sofort; sie trägt den Namen des Originals mit angehängtem „ (Kopie)“. Benennen Sie sie daher in den Gruppeneinstellungen um.

## Eine Gruppe archivieren {#archiving-a-group}

Wenn eine Gruppe nicht mehr aktiv ist, Sie ihren Verlauf aber behalten möchten, statt sie zu löschen:

1. Öffnen Sie die Gruppe und klicken Sie auf **Bearbeiten**, um ihre Einstellungen zu ändern.
2. Klicken Sie auf **Archivieren** und bestätigen Sie.

Archivierte Gruppen verschwinden aus der Hauptliste der Gruppen. Um eine davon wiederzufinden, klicken Sie oben auf der Seite Gruppen neben den Kategorieschaltflächen auf **Archivierte anzeigen**, und klicken Sie dann neben der Gruppe auf **Wiederherstellen** und bestätigen Sie, um sie zurückzuholen.

:::info
Das Archivieren einer Gruppe löscht nicht ihre Mitglieder, ihren Anwesenheitsverlauf oder ihre Kalendertermine – es blendet die Gruppe nur aus der Standardliste aus, bis Sie sie wiederherstellen.
:::

## Eine Gruppe löschen {#deleting-a-group}

Um eine Gruppe dauerhaft zu entfernen, öffnen Sie sie, klicken Sie auf **Bearbeiten**, klicken Sie unten im Formular **Gruppendetails** auf **Löschen** und bestätigen Sie. Das Löschen lässt sich nicht rückgängig machen. Falls Sie den Verlauf der Gruppe später noch brauchen könnten, [archivieren](#archiving-a-group) Sie sie stattdessen.

## Wie es weitergeht {#next-steps}

Nachdem Sie Ihre Gruppe angelegt und konfiguriert haben, können Sie:

- **Die Gruppenseite kennenlernen** – Ihre Angaben, Statusabzeichen, Aktionen sowie die Abschnitte Mitglieder, Sitzungen, Kalender und Zustand. Siehe [Die Gruppenseite](./group-page.md).
- **Mitglieder hinzufügen** – Suchen Sie nach Personen und fügen Sie sie der Gruppe hinzu. Nutzen Sie das Sternsymbol (**Zur Leitung machen**), um Gruppenleitende zu bestimmen. Siehe [Gruppenmitglieder](./group-members.md).
- **Einen Kalender einrichten** – Legen Sie Termine und wiederkehrende Treffen für die Gruppe an. Siehe [Gruppenkalender](./group-calendar.md).
- **Kommunizieren** – Senden Sie E-Mails, Textnachrichten oder Push-Benachrichtigungen an die Mitglieder der Gruppe von der Gruppenseite aus. Siehe [Gruppenmitglieder](./group-members.md#emailing-group-members).
- **Daten exportieren** – Klicken Sie oberhalb der Mitgliederliste der Gruppe auf **Exportieren**, um sie herunterzuladen. Die gesamte Liste aller Gruppen laden Sie über **Exportieren** im Kopf der Seite Gruppen herunter.

:::info
Jede Gruppe gehört zu einer Kategorie, und auf der Hauptseite der Gruppen können Sie die Liste nach Kategorie filtern. Sie können Kategorien jederzeit umordnen oder umbenennen, wenn Ihre Kirche wächst.
:::

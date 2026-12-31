---
title: "Profiländerungen genehmigen"
description: "Prüfen und genehmigen Sie Änderungsanfragen zu Mitgliederprofilen in B1 Admin und richten Sie die Verzeichnis-Genehmigungsgruppe ein, die sie erhält."
---

# Profiländerungen genehmigen

<div class="article-intro">

Wenn Ihre Gemeinde für Profilaktualisierungen die Genehmigung durch eine Administration verlangt, reichen Mitglieder ihre Änderungen über die B1-App ein, und diese Anfragen erscheinen in B1 Admin als Aufgaben. Diese Anleitung erklärt, wie Sie sie prüfen und genehmigen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie müssen Mitglied der Gruppe sein, die unter **Mobile &rarr; Mitgliederportal** als **Verzeichnis-Genehmigungsgruppe** festgelegt ist
- Ist keine Genehmigungsgruppe eingerichtet, werden Profiländerungen ohne Prüfung sofort übernommen, und Eltern können über die App keine Änderungen für ihre Kinder senden

</div>

## Wo Sie offene Anfragen finden {#where-to-find-pending-requests}

Reicht ein Mitglied eine Profiländerung ein, erscheint sie als Aufgabe, die Ihrer Genehmigungsgruppe zugewiesen ist. Sie finden sie an zwei Stellen:

**Vom Dashboard (Ihrer Startseite) aus:**
1. Melden Sie sich bei B1 Admin an -- das Dashboard wird automatisch geladen.
2. Klicken Sie im Abschnitt **Meine Aufgaben** auf **Alle Aufgaben**. (Meine Aufgaben zeigt nur offene Aufgaben, die Ihnen persönlich zugewiesen sind.)
3. Klicken Sie auf den Reiter **Meinen Gruppen zugewiesen**. Ausstehende Anfragen zu Profiländerungen werden dort aufgelistet.

**Über Dienst &rarr; Meine Arbeit:**
1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin) und klappen Sie **Dienst** auf.
2. Klicken Sie auf **Meine Arbeit**.
3. Klicken Sie unter Aufgaben auf den Reiter **Meinen Gruppen zugewiesen**.

## Benachrichtigung bei eingehender Anfrage {#request-notification}

Wenn ein Mitglied eine Profiländerung sendet, erhält jedes Mitglied der Verzeichnis-Genehmigungsgruppe (außer der Person, die sie gesendet hat), sofort eine B1-Benachrichtigung und eine E-Mail, es sei denn, seine [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) schalten diese E-Mail aus. Beide lauten: „A profile change request is waiting for your review.“ und der Link **View Details** in der E-Mail öffnet die Aufgabe in B1 Admin.

Prüfer erhalten bei jedem Speichern des Mitglieds eine Benachrichtigung, auch wenn das Speichern mehrere Änderungen enthält. Hat das Mitglied bereits eine offene Anfrage zu einer Profiländerung über sich selbst, die auf Prüfung wartet, geht keine neue Benachrichtigung hinaus; die neue Anfrage erscheint trotzdem in der Aufgabenliste.

## Eine Anfrage prüfen und genehmigen {#reviewing-and-approving-a-request}

1. Klicken Sie auf die Profiländerungs-Aufgabe, um sie zu öffnen. Sie trägt den Titel *Profiländerungen für* gefolgt vom Namen der Person.
2. Unter **Gewünschte Änderungen** sehen Sie jedes Feld, das das Mitglied aktualisieren möchte, zusammen mit dem neuen Wert, den es eingereicht hat. Hat jemand anderes als die Person, deren Daten geändert werden, die Anfrage gesendet, steht über der Liste eine Zeile **Eingereicht von** *Antragsteller* **für** *Person* (zum Beispiel „Eingereicht von Jane Smith für Emma Smith“).
3. Prüfen Sie die Änderungen.
4. Klicken Sie auf **Übernehmen**, um die Änderungen zu genehmigen und im Profil des Mitglieds zu speichern.

Eine Anfrage, ein Familienmitglied hinzuzufügen, zeigt Anrede, Name, Haushaltsrolle und Mobilnummer der neuen Person in einer Zeile (zum Beispiel *Herr John Smith · Kind · 555-0100*), zusammen mit der E-Mail-Adresse und dem Foto, die das Mitglied angegeben hat, falls vorhanden. Beim Übernehmen wird diese Person im Haushalt des Mitglieds mit diesen Angaben angelegt, einschließlich E-Mail und Foto.

Eine Anfrage kann den Namen, das Foto, das Geburtsdatum, das Hochzeitsdatum, die E-Mail-Adresse, die Adresse sowie das Festnetz-, Mobil- oder Geschäftstelefon der Person enthalten. Einige Arten von Änderungen sehen in der Liste anders aus:

- **Neues Foto** zeigt das hochgeladene Bild. Beim Übernehmen wird das Foto der Person ersetzt.
- **Foto entfernen** erscheint, wenn das Mitglied in der App auf **Foto entfernen** getippt hat. Beim Übernehmen wird ihr Foto entfernt, sodass ihr Datensatz das Standardbild zeigt.
- **Hochzeitstag** zeigt das neue Datum. Beim Übernehmen wird es im Datensatz der Person gespeichert.
- **Die benutzerdefinierten Felder Ihrer Gemeinde** erscheinen unter ihren eigenen Namen, wenn die Gemeinde [Mitgliedern erlaubt, sie zu ändern](../settings/custom-fields.md#showing-a-field-to-members). Eine Auswahlliste wird durch Kommas getrennt, und ein Ja/Nein-Feld zeigt *Ja* oder *Nein*. Um diese anzuwenden, benötigen Sie die Berechtigung, Personen zu bearbeiten. Wenn ein benutzerdefiniertes Feld nicht gespeichert werden kann, zeigt eine Meldung den Grund an, nichts in der Anfrage wird übernommen, und die Aufgabe bleibt offen.

Die Aufgabe wird automatisch geschlossen, sobald die Änderungen übernommen wurden.

## Anfragen eines Elternteils für ein Kind {#requests-for-a-child}

Ein Elternteil kann über die B1-App Änderungen am Profil seines Kindes beantragen (siehe [Profil eines Kindes bearbeiten](../../b1-church/getting-started/editing-your-profile.md#editing-a-childs-profile)). Diese Anfragen gehen immer zur Prüfung an Ihre Verzeichnis-Genehmigungsgruppe; sie werden nie direkt gespeichert. Der Aufgabentitel lautet *Profiländerungen für* den Namen des Kindes *(eingereicht von* dem Namen des Elternteils*)*, und das Feld **Gewünschte Änderungen** zeigt **Eingereicht von** *Elternteil* **für** *Kind*. Beim Übernehmen der Anfrage wird der Datensatz des Kindes aktualisiert.

B1 nimmt diese Anfragen nur an, wenn:

- die Person, die sie sendet, **Haushaltsvorstand** oder **Ehepartner** ihres Haushalts ist (und nicht als unter 18 bekannt ist),
- die Person, deren Daten geändert werden, im selben Haushalt mit der Rolle **Kind** ist (und nicht als 18 oder älter bekannt ist) und
- Ihre Kirche eine Verzeichnis-Genehmigungsgruppe eingerichtet hat.

Eltern können so das Foto, den Namen und die Kontaktdaten eines Kindes ändern, aber keine Familienmitglieder über das Profil eines Kindes hinzufügen. Damit ein Elternteil das Profil eines Kindes bearbeiten kann, stellen Sie sicher, dass die Haushaltsrollen im [Haushaltsbereich](../people/adding-people.md#managing-households) korrekt gesetzt sind.

## Die Genehmigungsgruppe einrichten {#setting-up-the-approval-group}

Soll eine Profiländerung eine Genehmigung erfordern, muss zuerst eine Verzeichnis-Genehmigungsgruppe festgelegt werden.

1. Öffnen Sie das Sprungmenü und klappen Sie **Mobile** auf.
2. Klicken Sie auf **Mitgliederportal** (die Seite „Portaleinstellungen“).
3. Wählen Sie unter **Verzeichnis-Genehmigungsgruppe** die Gruppe aus, deren Mitglieder Anfragen zu Profiländerungen prüfen sollen.
4. Klicken Sie auf **Speichern**.

Jedes Mitglied dieser Gruppe sieht eingehende Anfragen zu Profiländerungen unter **Meinen Gruppen zugewiesen** auf seinem Dashboard und wird benachrichtigt, sobald eine eingeht (siehe [Benachrichtigung bei eingehender Anfrage](#request-notification)).

Dieselbe Verzeichnis-Genehmigungsgruppe prüft auch **Anfragen zur Kontolöschung** -- siehe [Anfragen zur Kontolöschung prüfen](./account-deletion.md).

:::tip
Stellen Sie sicher, dass Ihre Genehmigenden tatsächlich Mitglieder der festgelegten Gruppe sind -- nur Gruppenmitglieder sehen die Anfragen.
:::

## Verwandte Artikel {#related-articles}

- [Ihr Profil verwalten](./managing-profile.md) -- Ihre eigenen Kontoeinstellungen bearbeiten
- [Anfragen zur Kontolöschung prüfen](./account-deletion.md) -- derselbe Prüfablauf der Genehmigungsgruppe für die Kontolöschung
- [Ihr Profil bearbeiten](../../b1-church/getting-started/editing-your-profile.md) -- was Mitglieder sehen, wenn sie eine Profiländerung einreichen

---
title: "Kalender-Genehmigungen"
description: "Prüfen Sie ausstehende Buchungsanfragen für Räume und Ressourcen in B1 Admin, kontrollieren Sie Konflikte, genehmigen oder lehnen Sie sie ab und sehen Sie frühere Entscheidungen unter Verlauf ein."
---

# Kalender-Genehmigungen

<div class="article-intro">

Auf der Seite Genehmigungen prüfen Administratoren ausstehende Buchungsanfragen für Räume und Ressourcen sowie Kalenderereignisse, die vor der Veröffentlichung eine Genehmigung benötigen, und entscheiden darüber.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Konfigurieren Sie Räume oder Ressourcen mit einer **Genehmigungsgruppe** unter [Räume & Ressourcen](./rooms-resources.md)
- Sie benötigen die Berechtigung **Inhalte bearbeiten** oder **Kalenderkonflikte & Genehmigungen klären** (beide im Bereich **Inhalte** von [Rollen & Berechtigungen](../settings/roles-permissions.md)). Ohne **Inhalte bearbeiten** wird das Menü **Kalender** nicht angezeigt – öffnen Sie die Genehmigungen dann über den Link zu ausstehenden Genehmigungen im **Dashboard** oder über die E-Mail zur Genehmigung.

</div>

## Genehmigungen öffnen {#opening-approvals}

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Kalender** auf und klicken Sie auf **Genehmigungen**. Hier sind ausstehende Buchungsanfragen und Ereignisse aufgeführt, die auf eine Prüfung warten. Verwenden Sie die Schaltflächen **Ausstehend** und **Verlauf** oben, um zwischen Anfragen zu wechseln, die noch eine Entscheidung brauchen, und solchen, die bereits entschieden wurden.

## Buchungsanfragen {#booking-requests}

Wenn jemand einen Raum oder eine Ressource bucht, die eine **Genehmigungsgruppe** hat, und die Person nicht Mitglied dieser Gruppe ist, erscheint die Anfrage im Bereich **Raum- & Ressourcenanfragen**. (Buchungen durch Mitglieder der Genehmigungsgruppe werden automatisch genehmigt.) Mitglieder der Genehmigungsgruppe erhalten außerdem eine Übersichts-E-Mail mit den neuen ausstehenden Anfragen ihrer Gruppe und einem Link zu dieser Seite. Übersichten werden etwa alle halbe Stunde verschickt, sodass eine E-Mail mehrere Anfragen umfassen kann. Jede Zeile zeigt:

- Den Namen und das Datum/die Uhrzeit des Ereignisses
- Den angefragten Raum oder die Ressource (mit der Menge bei Ressourcen mit mehreren Einheiten)
- **Angefragt von**, die Person, die sie beantragt hat, verknüpft mit ihrem Datensatz
- Ein Statusabzeichen, das zeigt, ob die Anfrage Konflikte hat

### Konflikthinweise {#conflict-indicators}

Wenn sich eine Anfrage mit einer anderen Buchung oder Sperrung für denselben Raum oder dieselbe Ressource überschneidet, zeigt ihr Status ein Abzeichen **Konflikte**; fahren Sie mit der Maus darüber, um die Details zu sehen. Anfragen ohne Überschneidungen zeigen **Keine Konflikte**. Prüfen Sie sich überschneidende Anfragen sorgfältig, bevor Sie eine davon genehmigen.

### Genehmigen oder ablehnen {#approving-or-rejecting}

Fahren Sie mit der Maus über eine Buchungsanfrage und klicken Sie auf **Genehmigen** oder **Ablehnen**. Die anfragende Person wird über die Entscheidung informiert (siehe [Ablehnung mit Begründung](#rejecting-with-a-reason)), und eine Meldung „Buchung genehmigt.“ bzw. „Buchung abgelehnt.“ bestätigt sie. Genehmigte Buchungen sind für dieses Ereignis für den Raum oder die Ressource gesperrt; abgelehnte Buchungen geben den Zeitraum für andere frei.

Jede Buchungsanfrage hat außerdem **Bearbeiten**, das das Ereignis öffnet, zu dem die Buchung gehört, und **Löschen**, das nach Bestätigung nur diese Raum- oder Ressourcenanfrage entfernt (das Ereignis selbst bleibt erhalten). Zum Löschen benötigen Sie die Berechtigung **Inhalte bearbeiten**. Beides ist auch unter **Verlauf** verfügbar.

Wenn Sie auf **Genehmigen** klicken, öffnet sich ein Dialog **Buchung genehmigen**, mit dem Sie das Ereignis im selben Schritt auch veröffentlichen können:

1. Aktivieren Sie **Im öffentlichen Kalender veröffentlichen**, um das Ereignis im Kalender seiner Gruppe öffentlich zu machen. Lassen Sie das Kästchen leer, um die Buchung zu genehmigen, ohne die Sichtbarkeit des Ereignisses zu ändern.
2. Sobald **Im öffentlichen Kalender veröffentlichen** aktiviert ist, können Sie optional unter **Auch zum Kalender hinzufügen** einen kuratierten Kalender wählen, um das Ereignis zusätzlich zu einem Ihrer [kuratierten Kalender](./curated-calendar.md) hinzuzufügen. Belassen Sie die Auswahl auf **Keine**, um dies zu überspringen. (Dieses Kästchen erscheint nur, wenn Sie die Berechtigung **Inhalte bearbeiten** haben; **Kalenderkonflikte & Genehmigungen klären** allein kann veröffentlichen, aber nicht zu einem kuratierten Kalender hinzufügen.)
3. Klicken Sie auf **Genehmigen**.

## Ablehnung mit Begründung {#rejecting-with-a-reason}

Ein Klick auf **Ablehnen** bei einer Buchungs- oder Ereignisanfrage öffnet den Dialog **Anfrage ablehnen**. Er fragt „Möchten Sie diese Anfrage wirklich ablehnen?“ und bietet ein Feld **Begründung (optional)** (bis zu 500 Zeichen).

1. Geben Sie eine Begründung ein, wenn die anfragende Person wissen soll, warum, zum Beispiel „Der Saal wird in dieser Woche neu verlegt; versuchen Sie es mit der Kapelle.“ Lassen Sie das Feld leer, um nur die Entscheidung zu senden.
2. Klicken Sie auf **Ablehnen**.

Die anfragende Person erhält eine Benachrichtigung in der B1-App. Ohne Begründung lautet sie zum Beispiel *Ihre Anfrage für Gemeindesaal für „Jugendübernachtung“ wurde abgelehnt.*; mit Begründung folgt der von Ihnen eingegebene Text nach der Entscheidung, getrennt durch einen Doppelpunkt. Genehmigungen senden dieselbe Benachrichtigung mit *genehmigt*. Die Benachrichtigung verlinkt auf die Seite **Meine Anfragen** der Person.

## Ausstehende Ereignisse {#pending-events}

Ereignisse, die Mitglieder beantragen (etwa über **Veranstaltung anfragen** in der B1-App), erscheinen im Bereich **Ereignisanfragen** mit Datum, **Beschreibung** und **Angefragt von**. Klicken Sie auf **Genehmigen**, um das Ereignis zu veröffentlichen: Seine **Sichtbarkeit** wird auf **Öffentlich** gesetzt, damit es im Kalender seiner Gruppe erscheint. Klicken Sie auf **Ablehnen**, um es abzulehnen; das Ereignis bleibt erhalten, wird aber auf **Privat** gesetzt, und die Person wird informiert, mit Ihrer Begründung, falls Sie eine angeben (siehe [Ablehnung mit Begründung](#rejecting-with-a-reason)). Klicken Sie auf **Bearbeiten**, um die Angaben der Anfrage vor Ihrer Entscheidung zu korrigieren, oder auf **Löschen**, um sie vollständig zu entfernen (nach Bestätigung).

Wenn ein Mitglied eine Anfrage einreicht, erhalten die Personen, die sie genehmigen können, eine Benachrichtigung in B1, zum Beispiel *Donald Clark hat ein Ereignis angefragt: „Jugendfreizeit“*. Sie führt auf diese Seite. Benachrichtigt werden Personen mit der Berechtigung **Inhalte bearbeiten** oder **Kalenderkonflikte & Genehmigungen klären** (oder Ihre Domain-Administratoren, falls niemand sonst diese Berechtigungen hat), nicht aber die Person, die angefragt hat.

Anfragen von Mitgliedern gehören zu keiner Gruppe, daher zeigt der Editor **(keine Gruppe)** unter **Gruppe**. Sie können Ihre Änderungen ohne Auswahl einer Gruppe speichern oder eine wählen, falls das Ereignis zu einem Dienst gehört. Mitglieder können für Ereignisse außerhalb des Kirchengebäudes außerdem einen optionalen **Ort** angeben, der im Feld **Ort** des Editors erscheint.

:::tip
Richten Sie unter [Räume & Ressourcen](./rooms-resources.md) für einen Raum eine Genehmigungsgruppe ein, damit dieser Raum eine Genehmigung erfordert. Gruppen mit Zugriff können den Raum dann beim Erstellen von Ereignissen anfragen, und diese Anfragen landen auf dieser Seite.
:::

## Mit der anfragenden Person sprechen {#discussing-a-request}

Um vor Ihrer Entscheidung eine Frage zu stellen oder Details zu besprechen, klicken Sie bei einer Ereignisanfrage (unter **Ausstehend** oder **Verlauf**) auf **Diskutieren**. Das Fenster **Anfrage besprechen** zeigt den Ereignistitel und die anfragende Person und enthält einen Nachrichtenverlauf zwischen Ihren Kalendermitarbeitenden und dieser Person. Schreiben Sie Ihre Nachricht und senden Sie sie. Das Mitglied sieht den Verlauf unter **Meine Anfragen** in der B1-App und wird benachrichtigt, wenn Sie antworten. Sobald eine Anfrage Nachrichten hat, zeigt ihr Link deren Anzahl, zum Beispiel **Diskutieren (3)**.

- Nur die anfragende Person sowie Mitarbeitende mit der Berechtigung **Inhalte bearbeiten** oder **Kalenderkonflikte & Genehmigungen klären** können den Verlauf lesen oder darin schreiben. Er ist von den internen Notizen des Ereignisses getrennt, sodass diese dem Mitglied nie angezeigt werden.
- Antwortet das Mitglied, werden die Mitarbeitenden, die im Verlauf geschrieben haben, sowie die Person, die die Anfrage genehmigt oder abgelehnt hat, benachrichtigt. Die Benachrichtigung öffnet diese Seite mit dem Verlauf dieser Anfrage bereits geöffnet.
- Ein Gespräch über eine Anfrage genehmigt oder lehnt sie nicht ab. Nutzen Sie **Genehmigen** und **Ablehnen**, wenn Sie so weit sind.

## Anfragetext selbst schreiben {#request-instructions}

Oben auf der Seite **Veranstaltung anfragen** in der B1-App steht standardmäßig „Mitarbeitende genehmigen jeden Raum und jeden Gegenstand.“ Sie können diese Zeile durch Ihre eigenen Buchungsrichtlinien, Vorlaufzeiten oder Bedingungen ersetzen.

1. Öffnen Sie im [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) den Bereich **Mobil** und klicken Sie auf **Mitgliederportal** (die Seite **Portaleinstellungen**). Sie benötigen die Berechtigung **Kircheneinstellungen bearbeiten**.
2. Geben Sie unter **Seite für Veranstaltungsanfragen** Ihren Text in **Hinweise zur Veranstaltungsanfrage** ein (bis zu 1.000 Zeichen). Zeilenumbrüche bleiben erhalten.
3. Klicken Sie unten auf der Seite auf **Speichern**.

Mitglieder sehen Ihren Text beim nächsten Öffnen oben auf der Seite. Leeren Sie das Feld und speichern Sie, um zur Standardzeile zurückzukehren. Siehe [Veranstaltungen & Räume anfragen](../../b1-church/events/requesting-events.md), was Mitglieder sehen.

## Die Person einer Anfrage ändern {#changing-who-a-request-is-for}

Wenn Sie eine Anfrage im Namen eines Mitglieds erfasst haben, zum Beispiel weil die Person im Büro angerufen hat, wird sie unter Ihrem Namen geführt. Klicken Sie auf das Tauschsymbol neben dem Namen unter **Angefragt von** (in beiden Bereichen, bei **Ausstehend** oder **Verlauf**), suchen Sie das Mitglied und klicken Sie auf **Dieser Person zuordnen**. Die gesamte Anfrage wird verschoben: die Ereignisanfrage und jede Raum- und Ressourcenbuchung darin. Das Mitglied erhält anschließend die Benachrichtigung über die Genehmigung oder Ablehnung, sieht die Anfrage unter **Meine Anfragen** in der B1-App, und sie erscheint im Bereich Anfragen in seinem Personendatensatz. Das Verschieben einer Anfrage ändert nicht, ob sie genehmigt ist.

## Verlauf {#history}

Genehmigte und abgelehnte Anfragen bleiben auf der Seite erhalten. Klicken Sie oben auf **Genehmigungen** auf **Verlauf**, um sie zu sehen; klicken Sie auf **Ausstehend**, um zu den offenen Anfragen zurückzukehren.

- **Raum- & Ressourcenanfragen** listet jede entschiedene Buchung mit Ereignis, Raum oder Ressource, **Angefragt von**, einem Abzeichen **Genehmigt** oder **Abgelehnt** und **Entschieden** auf. Dort steht, wer die Entscheidung getroffen hat und an welchem Datum. Die zuletzt entschiedenen Anfragen stehen oben.
- **Ereignisanfragen** listet jedes entschiedene Ereignis mit seiner Beschreibung, **Angefragt von**, einem Abzeichen **Genehmigt** oder **Abgelehnt** und **Entschieden** auf. Dort steht, wer die Entscheidung getroffen hat und an welchem Datum. Ältere Ereignisanfragen, die entschieden wurden, bevor B1 dies zu erfassen begann, zeigen stattdessen einen Strich.

Sie können Ihre Meinung aus dem Verlauf heraus ändern: Eine genehmigte Anfrage hat die Aktion **Ablehnen**, eine abgelehnte die Aktion **Genehmigen**. Wenn Sie eine genehmigte Ereignisanfrage ablehnen, wird sie wieder aus dem öffentlichen Kalender entfernt. Ereignisanfragen können hier außerdem bearbeitet oder gelöscht werden.

Klicken Sie auf einen Namen unter **Angefragt von**, um den Datensatz dieser Person zu öffnen.

## Verwandte Artikel {#related-articles}

- [Räume, Ressourcen & Terminplanung](./rooms-resources.md) — buchbare Räume und Ressourcen konfigurieren
- [Kalender erstellen](./creating-calendars.md) — Kalender und Ereignisse verwalten
- [Veranstaltungen & Räume anfragen](../../b1-church/events/requesting-events.md) — wie Mitglieder Anfragen einreichen

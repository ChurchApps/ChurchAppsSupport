---
title: "Workflows"
description: "Erstellen Sie Kanban-artige Boards im B1 Admin, um Personen mit automatisierten E-Mails, Textnachrichten und Auslösern, die Personen automatisch hinzufügen, durch Nachfassschritte zu führen."
---

# Workflows

<div class="article-intro">

Workflows führen Personen über eine Reihe von Schritten auf einem visuellen Board. Jede Person wird zu einer Karte, die von einem Schritt zum nächsten wandert – von der Nachbetreuung eines Gastes beim ersten Besuch über einen Mitgliedschaftsprozess bis zum Dankeschön für eine erstmalige Spende und allem anderen, wo Sie viele Personen durch dieselben Stufen verfolgen müssen. Ein Schritt kann einen Freiwilligen bitten, etwas zu tun (anrufen, ein Gespräch führen) **und** eigenständig automatisierte Aktionen ausführen – eine E-Mail oder Textnachricht senden, ein paar Tage warten, die Person einer Gruppe hinzufügen. Workflows übernehmen daher sowohl die persönliche Nachbetreuung als auch die Routinearbeit drumherum. Workflows erweitern [Aufgaben](./tasks.md) zu einem Kanban-Board mit Drag-and-drop, damit niemand durch das Raster fällt.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Stellen Sie sicher, dass die Personen, die Sie verfolgen möchten, im B1 Admin vorhanden sind
- Machen Sie sich mit der Funktionsweise von [Aufgaben](./tasks.md) vertraut, denn jede Karte auf einem Board ist eine Aufgabe
- Um die Aktion **E-Mail senden** zu nutzen, erstellen Sie zuerst die E-Mail-Vorlagen, die Sie versenden möchten (verwaltet unter **Einstellungen → E-Mail-Vorlagen**)
- Um die Aktion **SMS senden** zu nutzen, verbinden Sie zuerst einen [SMS-Anbieter](../settings/church-settings.md#texting)
- Sie benötigen die passende Berechtigung für Aufgaben. Anzeigen, Karten bearbeiten und Workflows verwalten sind getrennte Berechtigungsstufen (siehe [Rollen & Berechtigungen](../settings/roles-permissions.md))

</div>

## Workflows anzeigen {#viewing-workflows}

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links im B1 Admin), klappen Sie **Dienste** auf und klicken Sie auf **Workflows**. Ihre Workflows werden in einer Tabelle aufgeführt, die für jeden die **Kategorie** und den **Status** (**Aktiv** oder **Inaktiv**) zeigt. Verwenden Sie Kategorien, können Sie über Reiter oberhalb der Liste nach Kategorie filtern. Klicken Sie auf einen Workflow, um sein Board zu öffnen.

## Einen Workflow erstellen {#creating-a-workflow}

1. Klicken Sie auf der Seite Workflows auf **Workflow hinzufügen**.
2. Wählen Sie, wie Sie beginnen möchten:
   - **Leerer Workflow** -- Beginnen Sie bei null und erstellen Sie Ihre eigenen Schritte.
   - **Aus einer Vorlage** -- Beginnen Sie mit einer fertigen Schrittfolge, die Sie bearbeiten können. Eingebaute Vorlagen sind unter anderem:
     - **Nachbetreuung neuer Besucher** -- Willkommens-E-Mail senden → Persönlicher Anruf → Zum nächsten Schritt einladen → Verbunden
     - **Mitgliedschaftskurs** -- Interesse bekunden → Für den Kurs anmelden → Am Kurs teilnehmen → Mitgliedschaft abschließen
     - **Dank an Erstspender** -- Dankesnotiz senden → Wirkung der Gabe teilen → Betreut
     - **Bestätigung einer Dienstzuweisung** -- Anfrage senden und auf Antwort warten → Freiwilligen zu unbeantworteter Anfrage anrufen (siehe [Bestätigungen von Dienstzuweisungen](#serving-assignment-confirmations))

   Das Erstellen der Schritte einer Vorlage kann einen Moment dauern. Während der Arbeit lautet die Schaltfläche **Workflow hinzufügen** **Wird erstellt...** und lässt sich nicht erneut anklicken, sodass kein Duplikat entsteht. Schlägt etwas fehl, zeigt die Seite *„Der Workflow konnte nicht erstellt werden. Bitte versuchen Sie es erneut.“*
3. Geben Sie dem Workflow einen **Namen**.
4. Weisen Sie optional eine **Kategorie** zu, um verwandte Workflows zu gruppieren. Wählen Sie unten im Dropdown-Menü **+ Kategorie hinzufügen**, um sofort eine anzulegen (geben Sie den **Namen der neuen Kategorie** ein und klicken Sie auf das Häkchen), oder klicken Sie neben einer vorhandenen Kategorie im Dropdown auf den Stift, um sie umzubenennen. Workflows ohne Kategorie werden als **Nicht kategorisiert** aufgeführt.
   Bei einem leeren Workflow wählen Sie außerdem seinen **Zweck des Workflows**: **Nachbetreuung von Personen** (die übliche Art) oder **Bestätigung einer Dienstzuweisung**. Der Zweck lässt sich nach dem Erstellen des Workflows nicht mehr ändern.
5. Lassen Sie den Workflow auf **Aktiv**, damit Personen hinzugefügt werden können, oder setzen Sie ihn auf **Inaktiv**, um ihn aus den Listen „Zum Workflow hinzufügen“ auszublenden.
6. Klicken Sie auf **Speichern**.

:::tip
Verwenden Sie die Schaltfläche **Duplizieren** auf der Liste der Workflows, um einen bestehenden Workflow – einschließlich seiner Schritte, automatisierten Aktionen und Weiterleitungen – als Ausgangspunkt für einen neuen zu kopieren.
:::

## Das Board mit Schritten aufbauen {#building-the-board-with-steps}

Jedes Workflow-Board besteht aus **Schritten**, die von links nach rechts als Spalten angezeigt werden. Öffnen Sie einen Workflow und verwenden Sie **Schritt hinzufügen**, um jede Stufe Ihres Prozesses anzulegen.

Beim Hinzufügen oder Bearbeiten eines Schritts können Sie Folgendes einstellen:

- **Schrittname** -- die Spaltenüberschrift (zum Beispiel „Willkommensanruf“ oder „Warten auf Anmeldung“).
- **Anleitung** -- optionale Hinweise für die Person, die die Karte bearbeitet, etwa ein Telefonskript oder eine Checkliste. Sie erscheinen oben auf jeder Karte dieses Schritts (siehe [Mit dem Board arbeiten](#working-the-board)). Lassen Sie das Feld leer, wenn Sie keine benötigen. Beim Duplizieren eines Workflows wird die Anleitung jedes Schritts mitkopiert.
- **Fällig in (Tagen)** -- legt automatisch ein Fälligkeitsdatum fest, wenn eine Karte diesen Schritt erreicht. Karten, deren Fälligkeitsdatum überschritten ist, werden als **Überfällig** markiert.
- **Standardverantwortliche Person** -- die Person oder Gruppe, der neue Karten dieses Schritts automatisch zugewiesen werden. Ist die Standardperson eine einzelne Person, erhält sie eine Benachrichtigung, dass ihr eine Karte zugewiesen wurde.
- **Automatisierte Aktionen** -- Dinge, die das System selbstständig ausführt, wenn eine Karte eintrifft (siehe unten).
- **Weiterleitung** -- wohin die Karte wandert, wenn sie den Schritt verlässt (siehe [Weiterleitung](#routing-cards-with-outcomes-and-conditions)).

Ziehen Sie die Schrittspalten in die Reihenfolge, die Ihrem Prozess entspricht. Die Reihenfolge legt außerdem den Standardweg fest, den eine Karte nimmt, wenn keine andere Weiterleitung greift.

:::info
Speichern Sie einen neuen Schritt zuerst. Automatisierte Aktionen und Weiterleitungen gehören zum Schritt, daher werden diese Bereiche im Editor erst freigeschaltet, wenn der Schritt existiert.
:::

## Automatisierte Aktionen {#automated-actions}

Jeder Schritt kann eine Liste von **automatisierten Aktionen** enthalten, die von selbst ausgeführt werden, sobald eine Karte den Schritt **betritt** – noch bevor jemand sie anfasst. So fordert ein Schritt sowohl einen Freiwilligen auf *als auch* übernimmt die Routinearbeit rund um die Nachbetreuung.

Öffnen Sie im Schritt-Editor den Bereich **Automatisierte Aktionen**, klicken Sie auf **Aktion hinzufügen**, wählen Sie einen Typ und füllen Sie seine Einstellungen aus. Fügen Sie so viele hinzu, wie Sie benötigen; sie laufen **von oben nach unten in der Reihenfolge**. Klicken Sie auf **Speichern** beim Schritt, um den Schritt und alle seine Aktionen gemeinsam zu speichern. Eine Aktion mit dem Papierkorbsymbol zu entfernen, wirkt sofort.

| Aktion | Was sie tut |
|---|---|
| **Warten** | Hält die Karte für eine Anzahl von Tagen an, bevor es weitergeht (siehe unten). |
| **E-Mail senden** | Sendet der Person eine E-Mail-Vorlage Ihrer Wahl. Sie können die Betreffzeile überschreiben. |
| **SMS senden** | Sendet der Person eine Nachricht, die Sie schreiben, über den [SMS-Anbieter](../settings/church-settings.md#texting) Ihrer Gemeinde. |
| **Zur Gruppe hinzufügen** | Fügt die Person einer [Gruppe](../groups/index.md) Ihrer Wahl hinzu. |
| **Aus Gruppe entfernen** | Entfernt die Person aus einer Gruppe Ihrer Wahl. |
| **Anwesenheit erfassen** | Markiert die Person als anwesend bei der laufenden Gottesdienstzeit einer Gruppe (siehe unten). |
| **Zum Workflow hinzufügen** | Startet die Person in einem anderen Workflow – nützlich, um zwischen Prozessen zu übergeben. |
| **Notiz hinzufügen** | Erfasst eine Notiz im Verlauf der Karte. |
| **Feld setzen** | Aktualisiert ein Feld im Datensatz der Person: ein eingebautes Feld oder eines Ihrer [eigenen Felder](../settings/custom-fields.md) (siehe [Ein Feld setzen](#setting-a-field)). |
| **Webhook aufrufen** | Sendet die Details der Karte an eine Webadresse (URL), die Sie angeben, um andere Systeme anzubinden (siehe [Einen Webhook aufrufen](#calling-a-webhook)). |
| **Aufgabe erstellen** | Erstellt eine [Aufgabe](./tasks.md) mit dem von Ihnen eingegebenen **Aufgabentitel** und optionaler Beschreibung, zugewiesen an die Person Ihrer Wahl. Tragen Sie **Aufgabe fällig in Tagen** ein, um der Aufgabe ein Fälligkeitsdatum zu geben. |
| **Person benachrichtigen** | Sendet einem Mitarbeitenden oder Freiwilligen Ihrer Wahl eine E-Mail und eine B1-Benachrichtigung über die Karte (siehe unten). |

Die Tabelle folgt der Reihenfolge der Liste der Aktionstypen. Eine neue Aktion beginnt als **Warten**, bis Sie einen anderen Typ wählen. Workflows zur [Bestätigung einer Dienstzuweisung](#serving-assignment-confirmations) bieten eine leicht abweichende Liste mit **Dienstanfrage senden** anstelle von **E-Mail senden**, **SMS senden** und **Zum Workflow hinzufügen**.

Nachdem alle Aktionen eines Schritts abgeschlossen sind, **verweilt die Karte auf diesem Schritt**, damit eine Person sie bearbeiten kann – es sei denn, der Schritt hat eine automatische Weiterleitung, die sie weiterschiebt (siehe [Vollständig automatisierte Schritte](#fully-automated-steps)).

:::info
Automatisierte Aktionen laufen nur, wenn eine Karte auf dem normalen Weg eintrifft – wenn sie zum ersten Mal hinzugefügt wird, wenn ein Ergebnis oder eine automatische Weiterleitung sie bringt oder nachdem eine Wartezeit abgelaufen ist. Sie laufen **nicht** erneut, wenn Mitarbeitende eine Karte manuell auf den Schritt ziehen oder zurücksenden, sodass eine Person nicht dieselbe E-Mail zweimal erhält.
:::

### E-Mails senden {#sending-email}

Wählen Sie **E-Mail senden**, wählen Sie eine Ihrer E-Mail-Vorlagen und geben Sie optional eine eigene Betreffzeile ein. Betritt eine Karte den Schritt, erhält die Person diese E-Mail automatisch. (Hat die Person keine E-Mail-Adresse hinterlegt, überspringt der Schritt diese Aktion einfach.) [Platzhalter](../settings/email-templates.md#merge-fields) in der Vorlage, etwa `{{firstName}}` oder `{{donorNumber}}`, werden mit den eigenen Angaben der Person gefüllt. Hat ein Auslöser **Spende · Erstellt** den Workflow gestartet, werden die Platzhalter für Gaben `{{amount}}`, `{{giftDate}}`, `{{fund}}` und `{{receipt}}` aus dieser Gabe gefüllt – auch in Schritten, die nach einer Wartezeit laufen. Siehe [Platzhalter für Gaben](../settings/email-templates.md#gift-merge-fields).

Wenn die E-Mail versendet wird, hält der Verlauf der Karte **E-Mail gesendet** fest. Kann sie nicht versendet werden – etwa weil die E-Mail Ihrer Gemeinde noch nicht freigegeben ist oder das Tageslimit erreicht wurde –, wird kein Eintrag „E-Mail gesendet“ hinzugefügt.

:::info
E-Mails aus Workflows werden erst versendet, nachdem Ihre Gemeinde für den Versand von Gruppen-E-Mails freigegeben wurde, und sie zählen zum täglichen E-Mail-Limit Ihrer Gemeinde. Siehe [Gruppen-E-Mail für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church). Die Aktion **E-Mail senden** warnt Sie im Schritt-Editor, wenn diese E-Mails nicht versendet werden: *„Die E-Mail Ihrer Gemeinde wurde noch nicht freigegeben...“*, wenn die Freigabe noch aussteht, oder *„Die E-Mail Ihrer Gemeinde ist pausiert...“*, wenn kürzlich Nachrichten zurückgewiesen oder als Spam gemeldet wurden.
:::

### Anwesenheit erfassen {#recording-attendance}

Wählen Sie **Anwesenheit erfassen** und klicken Sie auf **Gruppe auswählen**, um die Gruppe zu wählen, deren Anwesenheit erfasst werden soll. Wenn die Aktion läuft, wird die Person als anwesend bei der laufenden Gottesdienstzeit dieser Gruppe markiert – genau wie bei einem Check-in. Das ist nützlich zusammen mit einem Auslöser, der Personen beim Eintreffen in den Workflow aufnimmt, sodass sie ohne separaten Check-in gezählt werden.

- Die Anwesenheit wird zum Zeitpunkt erfasst, zu dem die Karte **erstellt** wurde. Eine **Warten**-Aktion früher im Workflow schiebt sie daher nicht über den Gottesdienst hinaus.
- Nur Gottesdienstzeiten mit einem Tag und einer Startzeit zählen. Ist zu diesem Zeitpunkt keine Gottesdienstzeit der Gruppe im Gange, wird nichts erfasst und der Verlauf der Karte vermerkt **Kein Gottesdienst im Gange – Anwesenheit nicht erfasst**.
- Wird die Anwesenheit erfasst, zeigt der Verlauf der Karte **Anwesenheit erfasst** gefolgt vom Namen der Gruppe. Führt man die Aktion für denselben Gottesdienst erneut aus, wird die Person nicht doppelt gezählt.

### Eine Person benachrichtigen {#notifying-a-person}

Wählen Sie **Person benachrichtigen**, klicken Sie auf **Person auswählen** und geben Sie optional eine **Nachricht** ein. Betritt eine Karte den Schritt, erhält diese Person eine E-Mail und eine B1-Benachrichtigung mit dem Namen der Person auf der Karte, den Namen des Workflows und des Schritts, Ihrer Nachricht und einem Link, um die Karte zu öffnen. Nutzen Sie das, um einen Mitarbeitenden oder eine Leitung eines Dienstbereichs vorab zu informieren – zum Beispiel *„Den Pastor benachrichtigen, wenn jemand den Schritt Mitgliedschaftsgespräch erreicht.“* Der Verlauf der Karte vermerkt **Benachrichtigt** gefolgt vom Namen der Person.

### Eine SMS senden {#sending-a-text}

Wählen Sie **SMS senden** und geben Sie die **Textnachricht** ein (bis zu 1.600 Zeichen). Hat Ihre Gemeinde [SMS-Vorlagen](../settings/email-templates.md) gespeichert, erscheint oberhalb des Feldes eine Liste **Aus einer Vorlage starten**. Wählen Sie eine Vorlage aus, wird ihr Text in die Nachricht kopiert, und Sie können ihn weiterhin bearbeiten. Der Schritt behält seine eigene Kopie, sodass spätere Änderungen an der Vorlage den Schritt nicht verändern. Betritt eine Karte den Schritt, erhält die Person diese Nachricht auf ihr Mobiltelefon. Um die Nachricht zu personalisieren, klicken Sie unter dem Nachrichtenfeld auf einen Chip – **Vorname**, **Nachname**, **Anzeigename**, **Name der Gemeinde** oder **Spendernummer** –, um an Ihrer Cursorposition `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` bzw. `{{donorNumber}}` einzufügen. Jeder wird beim Versenden mit den Angaben der Person gefüllt. Die **Spendernummer** ist die Nummer im Datensatz der Person und bleibt leer, wenn sie keine hat. Die Chips **Betrag**, **Spendendatum**, **Fonds** und **Quittung** fügen die Platzhalter für Gaben ein, die nur gefüllt werden, wenn ein Auslöser **Spende · Erstellt** den Workflow gestartet hat. Zum Beispiel: `Danke {{firstName}} für deine Gabe von {{amount}} an {{fund}}!`

- Ist keine Mobilnummer der Person hinterlegt, wird keine Nachricht gesendet, und der Verlauf der Karte vermerkt **SMS übersprungen: keine Mobilnummer**.
- Hat sich die Person abgemeldet, wird keine Nachricht gesendet, und der Verlauf der Karte vermerkt **SMS übersprungen: abgemeldet**.
- Wird die Nachricht versendet, vermerkt der Verlauf der Karte **SMS gesendet**. Schlägt der Versand fehl – etwa weil kein SMS-Anbieter verbunden ist oder Ihrer Gemeinde die SMS-Guthaben ausgegangen sind –, wird der Fehler im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts laufen trotzdem.

:::warning
Textnachrichten werden über den eigenen [SMS-Anbieter](../settings/church-settings.md#texting) Ihrer Gemeinde versendet. Ist kein Anbieter verbunden, warnt der Aktionseditor *„Es ist kein SMS-Anbieter eingerichtet“*, und Textnachrichten werden nicht versendet.
:::

### Ein Feld setzen {#setting-a-field}

Wählen Sie **Feld setzen**, wählen Sie das **Feld** und geben Sie den **Wert** ein, der im Datensatz der Person auf der Karte gespeichert werden soll.

- **Eingebaute Felder** stehen zuerst, unter ihren gespeicherten Namen: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` und `zip`. Was Sie im **Wert** eingeben, wird unverändert gespeichert. Verwenden Sie daher die Schreibweise, die B1 nutzt (zum Beispiel *Mitglied* oder *Regelmäßiger Besucher*).
- **Eigene Felder** folgen nach den eingebauten und sind nach Namen aufgeführt. Hat Ihre Gemeinde eigene Felder, ist die Liste unter den Überschriften **Personenfelder** und **Eigene Felder** aufgeteilt. Das Eingabefeld **Wert** passt sich dem Typ des Feldes an: eine Liste der Optionen bei Mehrfachauswahl, **Ja** oder **Nein** bei Ja/Nein, eine Datumsauswahl bei Datum, ein Zahlenfeld bei Ganzzahl und Dezimalzahl und ein Textfeld bei Textfeld.

Wechseln Sie zu einem eigenen Feld oder davon weg, wird der Wert gelöscht, da der Wert eines eigenen Feldes nur zu seinem eigenen Typ passt. Wenn die Aktion läuft, vermerkt der Verlauf der Karte **Gesetzt** gefolgt vom Feld: dem Namen eines eigenen Feldes oder dem gespeicherten Namen eines eingebauten Feldes.

Wird ein eigenes Feld gelöscht, während eine Aktion es noch verwendet, zeigt der Schritt-Editor: *Dieses eigene Feld existiert nicht mehr, daher wird nichts gesetzt. Wählen Sie ein anderes Feld.* Bis Sie ein anderes Feld wählen, schlägt die Aktion bei jedem Lauf fehl. Der Fehler wird im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts laufen trotzdem.

### Einen Webhook aufrufen {#calling-a-webhook}

Wählen Sie **Webhook aufrufen** und fügen Sie die Adresse des anderen Systems in **Webhook-URL (https)** ein. Betritt eine Karte den Schritt, sendet B1 eine HTTP-`POST`-Anfrage an diese Adresse mit dem Header `Content-Type: application/json` und diesem JSON-Körper:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` und `stepId` kennzeichnen die Karte und den Schritt, in dem sie sich befindet. `personId` und `personName` sind die ID und der Name der Person, um die es auf der Karte geht. (Bei der seltenen Karte, die etwas anderes betrifft, etwa die Gruppe bei einem Auslöser **Gruppe · Erstellt**, enthalten sie die ID und den Namen dieses Datensatzes.) Diese fünf Felder sind alles, was B1 sendet.

:::warning
Diese Anfrage ist **nicht signiert**. Sie enthält keinen Signaturheader und kein gemeinsames Geheimnis, daher kann das empfangende System nicht nachweisen, dass der Aufruf von B1 stammt. Wenn Sie eine signierte Zustellung benötigen, die bei einem Fehler erneut versucht wird, legen Sie stattdessen unter **Einstellungen → Entwickler → Webhooks** einen Webhook an. Siehe [Entwicklereinstellungen](../integrations/developer-settings.md#webhooks). Diese Webhooks feuern, wenn sich Datensätze in B1 ändern (eine Person wird hinzugefügt, ein Formular wird abgeschickt usw.), nicht wenn eine Karte einen Schritt betritt.
:::

- Die Adresse muss mit `https` beginnen und aus dem öffentlichen Internet erreichbar sein. B1 ruft `localhost`, Hostnamen, die auf `.local` oder `.internal` enden, oder eine Adresse, die auf eine private, Loopback-, Link-Local- oder Cloud-Metadaten-IP auflöst, nicht auf. Eine Adresse, die diese Prüfung nicht besteht, wird übersprungen: Es wird nichts gesendet und nichts im Verlauf der Karte vermerkt.
- B1 sendet die Anfrage einmal und wartet bis zu 10 Sekunden auf ihren Abschluss. Weiterleitungen werden nicht verfolgt, und es gibt keine Wiederholungen.
- Ist die Anfrage abgeschlossen, vermerkt der Verlauf der Karte **Webhook gesendet**, unabhängig davon, mit welchem Statuscode das andere System geantwortet hat. Kann die Anfrage nicht abgeschlossen werden (etwa weil die Verbindung fehlschlägt oder abläuft), wird der Fehler im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts laufen trotzdem.

### Ein paar Tage warten (Tropfsequenzen) {#waiting-a-few-days-drip-sequences}

Die Aktion **Warten** hält eine Karte für die von Ihnen festgelegte Anzahl Tage an. Während sie wartet, zeigt die Karte **Zurückgestellt** an. B1 prüft alle 30 Minuten, ob Wartezeiten abgelaufen sind, sodass eine Karte innerhalb von etwa einer halben Stunde nach Ende der Wartezeit weiterläuft. Ist die Wartezeit vorbei:

1. Laufen alle **übrigen Aktionen desselben Schritts** – so können Sie eine Tropfsequenz wie **E-Mail senden → 3 Tage warten → Erinnerungs-E-Mail senden** aufbauen.
2. Hat der Schritt danach eine automatische Weiterleitung, wandert die Karte weiter; andernfalls verweilt sie auf dem Schritt, bis eine Person sie übernimmt.

:::tip
Eine **Warten**-Aktion ganz am Anfang eines Schritts ist eine einfache Möglichkeit, eine Karte zurückzuhalten, bevor sie einem Freiwilligen angezeigt wird – zum Beispiel *7 Tage warten, dann meldet sich ein Coach*.
:::

## Personen als Karten hinzufügen {#adding-people-as-cards}

Es gibt mehrere Wege, Personen auf ein Board zu bringen:

- **Vom Board aus** -- Klicken Sie unten in einer Schrittspalte auf **Karte hinzufügen** und wählen Sie eine Person. Die Personensuche beginnt, während Sie tippen. Findet sich niemand und dürfen Sie Personen bearbeiten, zeigt die Suche **Keine Datensätze gefunden** mit einem Link **Neue Person hinzufügen**, sodass Sie die Person anlegen und ihre Karte in einem Schritt hinzufügen können. Sie können auch eine Gruppe wählen, dann wird jedes Mitglied dieser Gruppe als Karte hinzugefügt.
- **Aus dem Datensatz einer Person** -- Verwenden Sie auf der Seite einer Person **Zum Workflow hinzufügen**, um sie auf einen Workflow zu setzen.
- **Aus der Personensuche** -- Wählen Sie mehrere Personen aus und verwenden Sie die Sammelaktion **Zum Workflow hinzufügen**, um sie alle auf einmal hinzuzufügen.
- **Automatisch mit einem Auslöser** -- Fügen Sie Personen hinzu, wenn etwas geschieht, etwa eine Formulareinsendung oder eine erste Gabe (siehe unten [Auslöser](#triggers)).

Wenn Sie jemanden von Hand hinzufügen oder mit einer Schrittaktion **Zum Workflow hinzufügen**, erhält diese Person nie eine zweite offene Karte im selben Workflow. Hat sie bereits eine offene Karte, wird sie übersprungen (bei einem Sammelhinzufügen erhalten nur Personen ohne Karte neue Karten). Ist ihre Karte geschlossen, können Sie sie erneut hinzufügen. Auslöser folgen stattdessen ihrer eigenen Einstellung **Nur einmal pro Person**.

## Mit dem Board arbeiten {#working-the-board}

Öffnen Sie einen Workflow, um sein Board zu sehen. Jede Karte zeigt den Namen der Person, wem sie zugewiesen ist, und ein Fälligkeits- oder Statusabzeichen (**Überfällig** oder **Zurückgestellt**). Eine Schrittspalte zeigt außerdem kleine Abzeichen für die automatisierten Aktionen, die sie ausführt, und Hinweise zu ihrer Weiterleitung – so erhalten Sie auf einen Blick eine Übersicht, wie Karten fließen. Innerhalb jeder Spalte steht die Karte, die den Schritt zuletzt betreten hat, ganz oben.

Sobald das Board Karten enthält, verändern zwei Menüs darüber, was Sie sehen:

- Das Sortiermenü -- **Neueste zuerst** (Standard), **Älteste zuerst**, **Vorname** oder **Nachname**. Die Sortierung gilt in jeder Spalte.
- Der Filter nach Verantwortlichen -- **Alle Karten** (Standard), **Meine Karten** (Karten, die Ihnen zugewiesen sind), **Nicht zugewiesen** oder eine einzelne Person bzw. Gruppe, die Karten auf diesem Board hat. Wenn Sie diesen Filter ändern, werden alle von Ihnen ausgewählten Karten abgewählt.

- **Eine Karte verschieben** -- Ziehen Sie eine Karte von einer Spalte in die nächste, wenn die Person vorankommt.
- **Eine Karte öffnen** -- Doppelklicken Sie auf eine Karte (oder klicken Sie darauf), um ihre Detailschublade zu öffnen. Dort können Sie den Schritt ändern, sie neu zuweisen, Notizen hinzufügen und sehen, was bereits passiert ist.

Hat der Schritt der Karte [Anleitungen](#building-the-board-with-steps), erscheinen sie in einem schattierten Kasten oben in der Schublade, sodass die Person mit der Karte sieht, was sie in diesem Schritt tun soll. Eine Karte, die ein [Auslöser](#triggers) hinzugefügt hat, zeigt außerdem **Hinzugefügt durch Auslöser:** gefolgt vom Namen des Auslösers.

In der Kartenschublade können Sie:

- Die Karte einer anderen Person oder Gruppe **zuweisen**. Die neue verantwortliche Person erhält eine Benachrichtigung, dass ihr eine Karte zugewiesen wurde, es sei denn, Sie weisen die Karte sich selbst zu.
- Die Karte für 1 Tag, 3 Tage oder 1 Woche **zurückstellen**, um ihr Fälligkeitsdatum vorübergehend auszublenden, oder **Datum auswählen…** wählen und einen Tag im Fenster **Zurückstellen bis** festlegen (morgen oder später) und dann auf **Zurückstellen** klicken. Die Karte erwacht zu Beginn dieses Tages.
- **Zurücksenden** an den vorherigen Schritt oder **Überspringen** zum nächsten Schritt.
- **Zuweisung anheften** -- behält dieselbe verantwortliche Person auf der Karte, selbst wenn sie zwischen Schritten wandert. Standardmäßig wird eine Karte beim Wechsel in einen neuen Schritt der Standardperson dieses Schritts neu zugewiesen; das Anheften behält die aktuelle Person während des gesamten Prozesses verantwortlich.
- Die Karte **abschließen**, um sie zu beenden, oder eine Schaltfläche **Ergebnis** wählen, falls für den Schritt Ergebnisse konfiguriert sind (siehe [Weiterleitung](#routing-cards-with-outcomes-and-conditions)).
- **Karte entfernen** -- nimmt eine Karte vom Board, ohne sie abzuschließen, etwa wenn jemand versehentlich hinzugefügt wurde. Nach Bestätigung wird die Karte geschlossen und von allen Listen entfernt. Es laufen keine Ergebnisse, Weiterleitungen oder Schrittaktionen, und ihr Verlauf bleibt mit einem Eintrag **Entfernt** erhalten. Bei einer Karte einer [Bestätigung einer Dienstzuweisung](#serving-assignment-confirmations) schließt das Entfernen die Anfrage auf dieselbe Weise.
- **Notizen hinzufügen** und die **Aktivität** der Karte prüfen -- ein Protokoll der automatisierten Aktionen, die gelaufen sind (gesendete E-Mails, Wartezeiten usw.), jeweils mit Datum und Uhrzeit.

Bei einer Karte zu einer Person zeigt die Schublade außerdem Mobilnummer und E-Mail-Adresse dieser Person als Links, über die Sie anrufen oder eine E-Mail schreiben können, sowie einen Link **Profil anzeigen**, wenn Sie Personen einsehen dürfen. Die Person, der eine Karte zugewiesen ist, sieht Telefon und E-Mail auch ohne Zugriff auf Personen. Dürfen Sie Gruppenmitglieder bearbeiten, öffnet ein Klick auf die E-Mail-Adresse das Fenster **E-Mail**, in dem Sie eine gespeicherte Vorlage laden und direkt aus B1 senden können (siehe [Eine Person per E-Mail kontaktieren](../people/adding-people.md#emailing-a-person)); andernfalls öffnet sich Ihre eigene E-Mail-App.

Notizen werden mit der Karte gespeichert. Jeder, der die Karte öffnen kann – einschließlich der Person oder Gruppe, der sie zugewiesen ist –, kann die Notizen lesen und eigene hinzufügen. Personen, die die Karte nicht öffnen können, sehen ihre Notizen nicht.

### Sammelaktionen {#bulk-actions}

Wählen Sie die Kontrollkästchen mehrerer Karten aus, um sie gemeinsam zu bearbeiten. Um alle Karten eines Schritts auf einmal auszuwählen, aktivieren Sie das Kontrollkästchen **Alle auswählen** in der Spaltenüberschrift dieses Schritts; aktivieren Sie es erneut, um die Auswahl aufzuheben. Eine Werkzeugleiste erscheint, mit der Sie für alle ausgewählten Karten gleichzeitig **Abschließen**, **Zurückstellen** (einschließlich **Datum auswählen…**), **Zuweisen** (neu zuweisen) oder **Verschieben nach…** einen anderen Schritt wählen können.

## Weiterleitung von Karten mit Ergebnissen und Bedingungen {#routing-cards-with-outcomes-and-conditions}

Die Weiterleitung legt fest, wohin eine Karte wandert, wenn sie einen Schritt verlässt. Öffnen Sie den Editor eines Schritts, um zwei Arten der Weiterleitung zu konfigurieren.

### Ergebnisschaltflächen {#outcome-buttons}

Ergebnisse sind Schaltflächen, die in der Kartenschublade erscheinen, wenn Sie eine Karte auf diesem Schritt abschließen. Statt einer einzigen Schaltfläche **Abschließen** können Sie Auswahlmöglichkeiten wie „Einer Gruppe beigetreten“ oder „Kein Interesse“ anbieten. Jedes Ergebnis kann:

- die Karte an **einen anderen Schritt** in diesem Workflow senden,
- die Karte vollständig an einen **anderen Workflow übergeben** oder
- die Karte **schließen**.

So verzweigt eine einzige Entscheidung die Person auf unterschiedliche Wege.

### Automatische Weiterleitung (bedingt) {#automatic-routing-conditional}

Automatische Weiterleitungen bewegen eine Karte weiter, **sobald sie einen Schritt betritt** (und nachdem dessen automatisierte Aktionen abgeschlossen sind), ohne dass jemand klicken muss, wenn die Person eine Reihe von Bedingungen erfüllt. Fügen Sie eine Weiterleitung hinzu, wählen Sie den Zielschritt und definieren Sie eine oder mehrere **Bedingungen** (zum Beispiel Standort, Alter oder Mitgliedschaftsstatus einer Person). Textfelder können exakt oder mit **enthält**, **beginnt mit** oder **endet mit** abgeglichen werden. Eine Weiterleitung ohne Bedingungen passt auf alle.

Datumsbedingungen (Heutiges Datum, Geburtsdatum oder Hochzeitstag) können das vollständige Datum oder nur einen Teil vergleichen – den Wochentag, den **Tag im Monat**, den **Monat** oder die vergangenen Jahre. Beim Geburtsdatum oder Hochzeitstag einer Person bietet **Tag im Monat** die relative Option **Heute**, sodass eine Bedingung wie *Geburtsdatum · Tag im Monat = Heute* Personen erfasst, deren Geburtstag auf den heutigen Tag im Monat fällt. **Monat** bietet **Vorheriger Monat**, **Aktueller Monat** und **Nächster Monat**. Relative Werte wie diese werden anhand der Zeitzone Ihrer Gemeinde berechnet, sodass sie zum Kalendertag Ihrer Gemeinde passen und nicht zu dem des Servers.

Die Gruppe **Spenden** der Bedingungen enthält **Ehemaliger regelmäßiger Spender**, die Personen findet, die früher regelmäßig gegeben und dann aufgehört haben. Legen Sie drei Zahlen fest: *Gegeben in mindestens* **3** *der letzten* **12** *Wochen, dann nichts in den letzten* **3** *Wochen* (das sind die Standardwerte). Die Wochen werden ab heute in der Zeitzone Ihrer Gemeinde zurückgezählt, und eine erstattete Gabe zählt nicht. Am nützlichsten ist die Bedingung bei einem [Zeitplan-Auslöser](#schedule-triggers) – zum Beispiel einer wöchentlichen Regel, die ehemalige Spender einem Board für die seelsorgerliche Nachbetreuung hinzufügt. Die Bedingung betrachtet nur Gabendaten, niemals Beträge, und Karten und Benachrichtigungen zeigen nie Beträge. Da sie offenlegt, wer aufgehört hat zu geben, sehen diese Option nur Personen, die Spenden einsehen dürfen, und nur sie können sie hinzufügen, ändern oder entfernen.

Kann eine Bedingung einer Weiterleitung aus irgendeinem Grund nicht geprüft werden, gilt die Weiterleitung als nicht passend. Die Karte bleibt auf dem Schritt (oder folgt einer anderen passenden Weiterleitung), statt festzuhängen.

:::info
Auf dem Board zeigt jede Schrittspalte kleine Hinweise zu ihrer Weiterleitung – etwa eine Ergebnisbezeichnung oder „wenn passend“, gefolgt von einem Pfeil zum Zielschritt oder Workflow.
:::

## Vollständig automatisierte Schritte {#fully-automated-steps}

Sie können einen Schritt vollständig selbstständig laufen lassen, ohne dass jemand daran arbeitet. Geben Sie dem Schritt seine **automatisierten Aktionen** und fügen Sie eine **automatische Weiterleitung** (ohne Bedingungen) hinzu, die auf den nächsten Schritt zeigt. Betritt eine Karte den Schritt, laufen die Aktionen, und dann schiebt die Weiterleitung sie sofort weiter – die Karte durchläuft den Schritt direkt.

:::tip
Kombinieren Sie das mit **Warten**: *Willkommens-E-Mail senden → 3 Tage warten → automatisch zum Schritt „Persönlicher Anruf“ weiterschieben.* E-Mail und Timing übernimmt das System, und ein Freiwilliger sieht die Karte erst, wenn der persönliche Kontakt ansteht.
:::

## Auslöser {#triggers}

Auslöser fügen Personen einem Workflow automatisch hinzu, wenn etwas geschieht, sodass Sie nie Karten von Hand hinzufügen müssen. Klicken Sie auf einem Workflow-Board auf den Reiter **Auslöser** und dann auf **Auslöser hinzufügen**. Geben Sie dem Auslöser einen **Namen** (er wird auf jeder Karte, die er erstellt, als **Hinzugefügt durch Auslöser:** angezeigt) und wählen Sie dann eine von zwei Arten mit dem Umschalter oben – **Wenn etwas geschieht** oder **Nach Zeitplan**. Die Art lässt sich nach dem Speichern des Auslösers nicht mehr ändern. Auslöser hinzuzufügen, zu bearbeiten, anzuhalten und zu löschen erfordert die Berechtigung zum Verwalten von Workflows (siehe [Wer darf was](#who-can-do-what)).

### Ereignisauslöser {#event-triggers}

Auslöser feuern, sobald sich ein Datensatz in B1 ändert. Wählen Sie unter **Wenn dies geschieht** das Ereignis:

| Ereignis | Die Karte betrifft | Felder, nach denen Sie abgleichen können |
|---|---|---|
| **Person · Erstellt** / **Person · Aktualisiert** | die Person | **Mitgliedschaftsstatus**, **Geschlecht**, **Familienstand** |
| **Spende · Erstellt** | den Spender | **Betrag**, **Methode**, **Erstspender** (Ja/Nein), **Mitgliedschaftsstatus des Spenders**, **Fonds** |
| **Wiederkehrende Gabe · Erstellt** | den Spender | **Betrag**, **Fonds**, **Häufigkeit** (**Wöchentlich**, **Alle 2 Wochen**, **Monatlich**, **Vierteljährlich**, **Jährlich**) |
| **Gruppe · Mitglied beigetreten** / **Gruppe · Mitglied ausgetreten** / **Gruppe · Beitritt angefragt** | das Mitglied | **Gruppe**, **Gruppenname** |
| **Gruppe · Erstellt** | die Gruppe | **Gruppenname**, **Kategorie** |
| **Formular · Abgeschickt** | die Person, um die es im Formular geht, andernfalls die angemeldete Person, die es abgeschickt hat. Eine Einsendung, die niemandem zugeordnet ist, erhält eine Karte, die nach dem Absender oder dem Formular benannt ist | **Formular**, **Mitgliedschaftsstatus des Absenders** |
| **Check-in · Erfasst** | die eingecheckte Person | **Gruppe**, **Mitgliedschaftsstatus** |
| **Veranstaltung · Anmeldung erstellt** / **Veranstaltung · Anmeldung storniert** | die anmeldende Person | **Veranstaltung**, **Mitgliedschaftsstatus der anmeldenden Person** |
| **Liste · Mitglied hinzugefügt** / **Liste · Mitglied entfernt** | die Person | **Liste**, **Listenname** |

Einige Beispiele: Fügen Sie jede Person, deren Status zu *Besucher* oder *Gast* wird (der Status, den sich selbst registrierende Personen erhalten), mit **Person · Aktualisiert** hinzu; fügen Sie eine erstmalige oder große Gabe mit **Spende · Erstellt** einem Dankes-Workflow hinzu; bedanken Sie sich bei einem Spender, der sich zu regelmäßigem Geben verpflichtet, mit **Wiederkehrende Gabe · Erstellt** (er feuert einmal, wenn die wiederkehrende Gabe erstmals eingerichtet wird, nicht bei späteren Änderungen); oder machen Sie ein Formular „Ich bin neu“ mit **Formular · Abgeschickt** zu einer Nachbetreuung.

Fügen Sie unter **Nur wenn** Bedingungen hinzu, damit nur passende Datensätze eine Karte starten. Jede Bedingungszeile besteht aus einem **Feld**, einem **Operator** und einem **Wert**: Textfelder bieten *ist*, *ist nicht*, *enthält*, *ist eines von* und *ist keines von*; Zahlen bieten *ist*, *ist nicht*, *größer als*, *kleiner als*, *mindestens* und *höchstens*; und Auswahlfelder wie Fonds, Gruppe oder Mitgliedschaftsstatus bieten *ist*, *ist nicht*, *ist eines von* und *ist keines von* mit einem Dropdown der Werte Ihrer Gemeinde. Wählen Sie **Alle Bedingungen erfüllen** oder **Eine Bedingung erfüllen**, um festzulegen, wie mehrere Zeilen zusammenwirken. Ohne Zeilen lautet der Auslöser *„Läuft für jedes passende Ereignis.“*

### Zeitplan-Auslöser {#schedule-triggers}

Laufen regelmäßig – wählen Sie unter **Wiederholt sich** **Täglich**, **Wöchentlich**, **Monatlich** oder **Jährlich** – anhand einer Reihe von Bedingungen. Verwenden Sie sie für zeitbezogene Ansprache wie *alle, deren Geburtstag heute ist* (Geburtsdatum · Tag im Monat = **Heute**, mit dem Monat **Aktueller Monat**) oder einen *monatlichen* Besuchscheck. Auch ohne **Nur einmal pro Person** fügt ein Zeitplan-Auslöser dieselbe Person nicht innerhalb einer Wiederholungsperiode erneut hinzu (einem Tag, einer Woche, einem Monat oder einem Jahr, je nachdem, wie oft er läuft).

Zeitplan-Bedingungen verwenden denselben Bedingungseditor wie die [automatische Weiterleitung](#automatic-routing-conditional), einschließlich der Datums-, Spenden- und persönlichen Attributbedingungen. Speichern Sie den Auslöser zuerst; der Bereich **Bedingungen** bietet dann **Bedingung hinzufügen**, und jede gespeicherte Bedingung erscheint als Chip, den Sie entfernen können. Ein Zeitplan-Auslöser ohne Bedingungen passt auf niemanden, fügen Sie daher immer mindestens eine hinzu.

Zeitplan-Auslöser laufen früh an jedem Tag in der [Zeitzone](../settings/church-settings.md#time-zone) Ihrer Gemeinde, innerhalb von etwa zwei Stunden nach Mitternacht. Eine tägliche Geburtstagsregel fügt Personen daher an ihrem Geburtstag im lokalen Kalender hinzu, nicht am Tag zuvor.

### Einstellungen für jeden Auslöser {#settings-for-every-trigger}

- Der **Startschritt**, auf dem die neue Karte landet (Standard ist **Erster Schritt**).
- **Nur einmal pro Person** -- damit dieselbe Person durch den Auslöser nicht zweimal zum Workflow hinzugefügt wird. Ist dies aktiviert (Standard), wird jede Person übersprungen, die bereits eine Karte in diesem Workflow hat.
  - **Nach Schließen ihrer Karte erneut hinzufügen** -- erscheint, wenn **Nur einmal pro Person** aktiviert ist. Aktivieren Sie es, damit der Auslöser jemanden erneut hinzufügen darf, sobald seine frühere Karte in diesem Workflow geschlossen ist. Eine Person hat im Workflow trotzdem nie gleichzeitig zwei offene Karten. Verwenden Sie dies für Dinge, die mehr als einmal vorkommen können, etwa einen wiederkehrenden Gast oder einen jährlichen Prozess.
- **Aktiv** -- schaltet den Auslöser ein oder aus, ohne ihn zu löschen.

:::tip
Kombinieren Sie einen Auslöser **Formular · Abgeschickt** mit der Vorlage **Nachbetreuung neuer Besucher**, um Ihr Formular „Connect Card“ oder „Ich bin neu“ in eine automatische Nachbetreuungs-Pipeline zu verwandeln.
:::

### Auslöser verwalten {#managing-triggers}

Der Reiter **Auslöser** listet jeden Auslöser mit seinem Ereignis (oder **Nach Zeitplan · Wöchentlich** usw.) und einer Zusammenfassung seiner Bedingungen auf, etwa *Alle Bedingungen erfüllen (2)*. Klicken Sie auf einen Auslöser, um ihn zu bearbeiten. Die Symbole in jeder Zeile erlauben Ihnen:

- **Jetzt ausführen** -- wendet den Auslöser auf die bereits passenden Personen an, statt auf das nächste Ereignis zu warten. Bei einem Zeitplan-Auslöser führt dies die Regel sofort aus. Bei **Person · Erstellt** oder **Person · Aktualisiert** prüft es alle in Ihrem Verzeichnis anhand der Bedingungen. Bei **Gruppe · Mitglied beigetreten** oder **Liste · Mitglied hinzugefügt** fügt es die aktuellen Mitglieder der Gruppe oder Liste hinzu, die in einer Bedingung **Gruppe** oder **Liste** genannt ist (der Auslöser muss eine solche haben). Andere Ereignistypen lassen sich nicht auf Abruf ausführen. Ist der Vorgang abgeschlossen, meldet eine Nachricht *„Auf 12 Personen angewendet; 3 übersprungen (bereits im Workflow).“* **Nur einmal pro Person** und die Regel der Wiederholungsperiode gelten weiterhin.
- **Automatisierung pausieren** -- stoppt den Auslöser, ohne ihn zu löschen. Das Pausieren hält außerdem alle seiner Läufe an, die noch warten, und die Zeile zeigt ein Abzeichen **Pausiert**. **Automatisierung fortsetzen** schaltet ihn wieder ein und lässt die zurückgehaltenen Läufe weiterlaufen.
- Das Papierkorbsymbol löscht den Auslöser. Karten, die er bereits erstellt hat, bleiben auf dem Board und tragen die Bezeichnung *(gelöschter Auslöser)*.

### Ausführungsverlauf {#execution-history}

Unter der Liste der Auslöser zeichnet **Ausführungsverlauf** jedes Mal auf, wenn ein Auslöser gefeuert hat, mit **Wann**, welcher **Auslöser**, die **Person**, um die es ging, ein **Status** und wie viele **Versuche** es brauchte. Klicken Sie auf **Aktualisieren**, um die Liste zu aktualisieren. Die Status sind:

- **Erfolgreich** -- die Karte wurde erstellt.
- **Ausstehend** -- der erste Versuch ist fehlgeschlagen, und B1 versucht es erneut; die Wiederholungen folgen etwa 5 Minuten, 30 Minuten, 2 Stunden, 12 Stunden und 24 Stunden später.
- **Fehlgeschlagen** -- sechs Versuche sind fehlgeschlagen. Fahren Sie mit der Maus über den Status, um den letzten Fehler zu sehen, und klicken Sie dann auf **Erneut versuchen**, sobald die Ursache behoben ist.
- **Pausiert** -- der Lauf ist angehalten, weil sein Auslöser pausiert wurde (oder Sie diesen Lauf pausiert haben). Verwenden Sie **Fortsetzen**, damit er weiterläuft, **Erneut versuchen**, um sofort einen Versuch zu starten, oder **Pausieren** bei einem ausstehenden Lauf, um ihn anzuhalten.

Ein wiederholter Lauf erstellt nie eine zweite Karte für dieselbe Person: Existiert die Karte bereits, wird der Lauf als erfolgreich markiert, und nichts wird hinzugefügt.

## Bestätigungen von Dienstzuweisungen {#serving-assignment-confirmations}

Eine besondere Art von Workflow kann [Dienstanfragen](./plans.md#assigning-team-members) nachverfolgen, bis jeder Freiwillige zusagt oder absagt. Statt Personen verfolgt jede Karte auf diesem Board **eine Zuweisung** – eine Person auf einer Position bei einem Plan. Zwei Rollen oder zwei Gottesdienste derselben Person erhalten getrennte Karten. Dies ist freiwillig: Für einen Plan ändert sich nichts, bis Sie in seinen Einstellungen einen Bestätigungs-Workflow auswählen.

### Einen solchen Workflow einrichten {#setting-one-up}

1. Klicken Sie auf der Seite Workflows auf **Workflow hinzufügen** und wählen Sie die Vorlage **Bestätigung einer Dienstzuweisung**. (Oder beginnen Sie mit einem **Leeren Workflow** und setzen Sie dessen **Zweck des Workflows** auf **Bestätigung einer Dienstzuweisung**.) Das Erstellen aus der Vorlage erfordert die Berechtigung, SMS zu senden, da sie einen SMS-Schritt enthält.
2. Prüfen Sie die Schritte. Die Vorlage beginnt mit:
   - **Anfrage senden und auf Antwort warten** -- sendet die Dienstanfrage per E-Mail und SMS, wartet 2 Tage, sendet eine Erinnerungs-E-Mail, wartet einen weiteren Tag und schiebt die Karte dann automatisch weiter.
   - **Freiwilligen zu unbeantworteter Anfrage anrufen** -- ein Schritt, bei dem eine Person den Freiwilligen anruft, fällig in 1 Tag. Legen Sie auf diesem Schritt eine **Standardverantwortliche Person** fest. Hat er keine, geht die Karte an die Leitung des Dienstbereichs oder, falls es keine gibt, an das Team des Dienstbereichs.
3. Passen Sie die Wartezeiten, Nachrichten und Schritte an Ihre Gemeinde an.
4. Öffnen Sie die [Einstellungen eines Plans](./plans.md#plan-settings) und wählen Sie diesen Workflow unter **Bestätigungs-Workflow**.

Diese Workflows verwenden die Aktion **Dienstanfrage senden** statt **E-Mail senden** und **SMS senden**. Wählen Sie **E-Mail** oder **Textnachricht** und schreiben Sie optional eine **Anfragenachricht**. Die Anfrage enthält immer die Rolle, den Plan, das Gottesdienstdatum und einen Link zur Antwort; in Ihrer Nachricht können Sie `{{planName}}`, `{{positionName}}` und `{{serviceDate}}` verwenden. Lassen Sie die Nachricht leer, um die Standardanfrage zu nutzen. Die Benachrichtigungseinstellungen der Freiwilligen, die SMS-Zustimmung, Ihr SMS-Anbieter und die E-Mail-Freigabe Ihrer Gemeinde gelten alle, und jeder übersprungene oder blockierte Versuch wird auf der Karte vermerkt. **E-Mail senden**, **SMS senden** und **Zum Workflow hinzufügen** sind auf diesen Boards nicht verfügbar.

Der Reiter **Auslöser** eines Bestätigungs-Workflows erklärt, wie Karten gestartet werden, statt Auslöser anzubieten, und diese Workflows erscheinen nicht in den Listen „Zum Workflow hinzufügen“ für Personen.

### Wie Karten gestartet und geschlossen werden {#how-cards-are-started-and-closed}

- Karten starten, wenn Sie Freiwillige in einem veröffentlichten Plan **benachrichtigen** (siehe [Freiwillige benachrichtigen](./plan-validation.md#notifying-volunteers)). Jede neue, unbeantwortete Zuweisung erhält eine Karte. Das Speichern, Veröffentlichen, Kopieren oder automatische Besetzen eines Plans kontaktiert von selbst niemanden, und vorläufig eingeplante Pläne senden nichts.
- Freiwillige erhalten weiterhin die übliche Benachrichtigung in der App. Nachfassen per E-Mail und SMS übernimmt der Workflow.
- Wenn der Freiwillige **zusagt oder absagt**, wird seine Karte automatisch geschlossen, zusammen mit allen damit verknüpften Nachfass-Aufgaben.
- Die Kartenschublade zeigt die Position, das Gottesdienstdatum und einen Link zum Plan. Statt **Abschließen** lautet die Schaltfläche **Nachfassen erledigt**. Ein Klick darauf vermerkt, dass nachgefasst wurde, aber die Karte bleibt offen und zugewiesen (angezeigt als **Warte auf Antwort**), bis der Freiwillige antwortet oder die Antwortfrist verstreicht.
- Die Antwortfrist ist das Ende des letzten Gottesdienstes, in dem das Team der Position dient. Hat der Plan keine passenden Zeiten, ist es das Ende des Gottesdiensttages. Hat bis dahin niemand geantwortet, wird die Karte mit **Antwortfrist abgelaufen** geschlossen, und eine Aufgabe **Unbeantwortete Dienstanfrage prüfen** geht an die aktuell verantwortliche Person der Karte oder an die Leitung des Dienstbereichs, damit jemand entscheiden kann, wie der Platz besetzt wird. Die Zuweisung bleibt **Unbestätigt**.
- Das Entfernen der Zuweisung, das Ändern ihrer Person, Position oder des Plandatums, das Zurücksetzen des Plans auf vorläufig eingeplant oder das Wechseln des Plans zu einem anderen Bestätigungs-Workflow schließt die Karte. Eine geschlossene Karte wird nie durch ein weiteres **Benachrichtigen** wieder geöffnet; fügen Sie eine neue Zuweisung hinzu, um eine frische Anfrage zu senden.

:::info
Bei Anfragen, die über einen Bestätigungs-Workflow gesendet wurden, gehen [Erinnerungen an Freiwillige](./plans.md#volunteer-reminders) nur an Freiwillige, die **zugesagt** haben, sodass Personen, die auf eine Antwort warten, nicht zusätzlich zu den Nachfassaktionen des Workflows Erinnerungen erhalten.
:::

## Meine Karten {#my-cards}

Freiwillige und Mitarbeitende müssen nicht durch jedes Board graben, um ihre Arbeit zu finden. Die Liste **Meine Karten** auf der Seite **Meine Arbeit** zeigt jede Karte, die der aktuellen Person zugewiesen ist, über alle Workflows hinweg. Um dorthin zu gelangen, klicken Sie oben auf der Seite Workflows auf **Meine Karten** oder öffnen Sie im Sprungmenü **Dienste > Meine Arbeit**. Ein Klick auf eine Karte öffnet ihre Detailansicht direkt auf der Seite Meine Arbeit, wo Sie die Karte bearbeiten oder entfernen können, ohne die Seite zu verlassen. Können Sie Workflows einsehen, enthält die Ansicht außerdem einen Link **Workflow-Board öffnen** zum Board, zu dem die Karte gehört.

## Berichte {#reports}

Öffnen Sie einen Workflow und klicken Sie auf **Berichte**, um Auswertungen für diesen Workflow zu sehen:

- **Überfällig** -- die Anzahl der Karten, deren Fälligkeitsdatum überschritten ist.
- **Karten pro Schritt** -- wie viele Karten derzeit auf jedem Schritt liegen, als Säulendiagramm dargestellt.
- **Abgeschlossen (30 Tage)** -- der Durchsatz der letzten 30 Tage, als Liniendiagramm dargestellt.

Nutzen Sie diese, um Engpässe zu erkennen – etwa einen Schritt, auf dem sich Karten stapeln und nie weiterkommen.

## Wer darf was {#who-can-do-what}

Der Zugriff auf Workflows kommt aus dem Abschnitt **Aufgaben** der Berechtigungen einer Rolle (siehe [Rollen & Berechtigungen](../settings/roles-permissions.md)), in drei Stufen:

| Sie möchten... | Benötigt |
|---|---|
| Die Ihnen (oder Ihren Gruppen) zugewiesenen Karten über **Meine Arbeit** bearbeiten, Notizen hinzufügen, sie abschließen | Nichts Zusätzliches – jedes angemeldete Teammitglied hat **Meine Arbeit** |
| Die Liste **Workflows** öffnen, Boards öffnen, Karten lesen, Auslöser und Berichte sehen | **Anzeigen** für Aufgaben und Workflows |
| Jede Karte ziehen und bearbeiten, Karten hinzufügen, Sammelaktionen nutzen, Aufgaben umbenennen oder löschen | **Bearbeiten** für Aufgaben und Workflows (Karten und Aufgaben) |
| Workflows und Schritte hinzufügen, bearbeiten, duplizieren oder löschen, Aktionen und Weiterleitung konfigurieren, Auslöser verwalten, Automatisierung ausführen oder pausieren | **Administration** (Verwaltung) für Aufgaben und Workflows |

Ohne die Stufe „Anzeigen“ zeigt die Seite Workflows *„Sie haben keinen Zugriff auf diesen Bereich.“*, und eine aus **Meine Arbeit** geöffnete Karte hat keinen Link **Workflow-Board öffnen** und keine Schrittliste. Das Erstellen eines Workflows zur **Bestätigung einer Dienstzuweisung** aus seiner Vorlage erfordert außerdem die Berechtigung, SMS zu senden, da die Vorlage einen SMS-Schritt enthält.

## Verwandte Artikel {#related-articles}

- [Aufgaben](./tasks.md) -- die einzelnen Aktionspunkte, auf denen Workflow-Karten aufbauen
- [Formulare](../forms/index.md) -- die Formulare erstellen, die Workflows auslösen können
- [Gruppen](../groups/index.md) -- die Gruppen, in die eine Aktion **Zur Gruppe hinzufügen** Personen einordnen kann
- [Dienstpläne](./plans.md) -- einen Bestätigungs-Workflow für die Dienstanfragen eines Plans wählen
- [Rollen & Berechtigungen](../settings/roles-permissions.md) -- steuern, wer Workflows anzeigen, bearbeiten und verwalten darf

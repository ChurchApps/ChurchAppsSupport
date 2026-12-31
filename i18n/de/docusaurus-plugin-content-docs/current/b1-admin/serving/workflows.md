---
title: "Workflows"
description: "Erstellen Sie Kanban-artige Boards in B1 Admin, um Personen mit automatisierten E-Mails, Textnachrichten und Auslösern, die Personen automatisch hinzufügen, durch Nachfolgeschritte zu begleiten."
---

# Workflows

<div class="article-intro">

Workflows bringen Personen auf einem visuellen Board durch eine Reihe von Schritten. Jede Person wird zu einer Karte, die von einem Schritt zum nächsten wandert -- von der Nachbereitung eines Erstbesuchs über einen Mitgliedschaftsprozess bis hin zu einem Dankeschön für erstmalige Spender und allem anderen, bei dem Sie viele Personen durch dieselben Phasen verfolgen müssen. Ein Schritt kann eine ehrenamtlich tätige Person bitten, etwas zu tun (anrufen, ein Gespräch führen), **und** selbst automatische Aktionen ausführen -- eine E-Mail oder Textnachricht senden, einige Tage warten, die Person einer Gruppe hinzufügen. So übernehmen Workflows sowohl die persönliche Nachbereitung als auch die Routinearbeit drumherum. Workflows erweitern [Aufgaben](./tasks.md) zu einem Kanban-Board mit Drag-and-Drop, damit niemand und nichts durch das Raster fällt.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Stellen Sie sicher, dass die Personen, die Sie verfolgen möchten, in B1 Admin vorhanden sind
- Machen Sie sich mit der Funktionsweise von [Aufgaben](./tasks.md) vertraut, da jede Karte auf einem Board eine Aufgabe ist
- Um die Aktion **E-Mail senden** zu verwenden, erstellen Sie zuerst die E-Mail-Vorlagen, die Sie senden möchten (verwaltet unter **Einstellungen → E-Mail-Vorlagen**)
- Um die Aktion **Textnachricht senden** zu verwenden, verbinden Sie zuerst einen [Anbieter für Textnachrichten](../settings/church-settings.md#texting)
- Sie benötigen die passende Berechtigung für Aufgaben. Anzeigen, Karten bearbeiten und Workflows verwalten sind getrennte Berechtigungsstufen (siehe [Rollen & Berechtigungen](../settings/roles-permissions.md))

</div>

## Workflows anzeigen

Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links in B1 Admin), erweitern Sie **Dienst** und klicken Sie auf **Workflows**. Ihre Workflows werden in einer Tabelle aufgelistet, die für jeden die **Kategorie** und den **Status** (**Aktiv** oder **Inaktiv**) anzeigt. Wenn Sie Kategorien verwenden, können Sie über die Reiter oberhalb der Liste nach Kategorie filtern. Klicken Sie auf einen beliebigen Workflow, um sein Board zu öffnen.

## Einen Workflow erstellen

1. Klicken Sie auf der Seite Workflows auf **Workflow hinzufügen**.
2. Wählen Sie, wie Sie beginnen möchten:
   - **Leerer Workflow** -- beginnen Sie von vorne und erstellen Sie Ihre eigenen Schritte.
   - **Aus einer Vorlage** -- beginnen Sie mit einer fertigen Schrittfolge, die Sie bearbeiten können. Zu den integrierten Vorlagen gehören:
     - **Nachbereitung neuer Besucher** -- Willkommens-E-Mail senden → Persönlicher Anruf → Zum nächsten Schritt einladen → Verbunden
     - **Mitgliedschaftskurs** -- Interesse bekunden → Für den Kurs anmelden → Kurs besuchen → Mitgliedschaft abschließen
     - **Dankeschön für Erstspender** -- Dankeskarte senden → Wirkung der Spende teilen → Betreut
     - **Bestätigung eines Dienstauftrags** -- Antwort anfordern und abwarten → Ehrenamtlichen anrufen wegen unbeantworteter Anfrage (siehe [Bestätigungen für Dienstaufträge](#serving-assignment-confirmations))

   Das Erstellen der Schritte einer Vorlage kann einen Moment dauern. Während dieser Zeit lautet die Schaltfläche **Workflow hinzufügen** **Wird erstellt...** und kann nicht erneut angeklickt werden, sodass kein Duplikat entsteht. Wenn etwas schiefgeht, zeigt die Seite die Meldung *„The workflow could not be created. Please try again."*
3. Geben Sie dem Workflow einen **Namen**.
4. Optional können Sie eine **Kategorie** zuweisen, um zusammengehörige Workflows zu gruppieren. Wählen Sie **+ Kategorie hinzufügen** am unteren Ende der Auswahlliste, um direkt eine neue anzulegen (geben Sie den **Namen der neuen Kategorie** ein und klicken Sie auf das Häkchen), oder klicken Sie auf den Stift neben einer vorhandenen Kategorie in der Auswahlliste, um sie umzubenennen. Workflows ohne Kategorie werden als **Nicht kategorisiert** aufgelistet.
   Für einen leeren Workflow wählen Sie außerdem seinen **Zweck des Workflows**: **Nachbereitung von Personen** (die übliche Variante) oder **Bestätigung eines Dienstauftrags**. Der Zweck kann nach dem Erstellen des Workflows nicht mehr geändert werden.
5. Lassen Sie den Workflow auf **Aktiv**, damit Personen hinzugefügt werden können, oder setzen Sie ihn auf **Inaktiv**, um ihn aus den Listen zum Hinzufügen zu einem Workflow auszublenden.
6. Klicken Sie auf **Speichern**.

:::tip
Verwenden Sie die Schaltfläche **Duplizieren** in der Workflow-Liste, um einen vorhandenen Workflow -- einschließlich seiner Schritte, automatischen Aktionen und Weiterleitungen -- als Ausgangspunkt für einen neuen zu kopieren.
:::

## Das Board mit Schritten aufbauen {#building-the-board-with-steps}

Jedes Workflow-Board besteht aus **Schritten**, die von links nach rechts als Spalten angezeigt werden. Öffnen Sie einen Workflow und verwenden Sie **Schritt hinzufügen**, um jede Phase Ihres Prozesses anzulegen.

Wenn Sie einen Schritt hinzufügen oder bearbeiten, können Sie Folgendes konfigurieren:

- **Schrittname** -- die Spaltenüberschrift (zum Beispiel „Willkommensanruf“ oder „Warten auf Anmeldung“).
- **Anweisungen** -- optionale Hinweise für die Person, die die Karte bearbeitet, etwa ein Telefonskript oder eine Checkliste. Sie erscheinen oben auf jeder Karte in diesem Schritt (siehe [Mit dem Board arbeiten](#working-the-board)). Lassen Sie das Feld leer, wenn Sie keine benötigen. Beim Duplizieren eines Workflows werden die Anweisungen jedes Schritts mitkopiert.
- **Fällig in (Tagen)** -- legt automatisch ein Fälligkeitsdatum fest, wenn eine Karte in diesen Schritt gelangt. Karten, deren Fälligkeitsdatum überschritten ist, werden als **Überfällig** markiert.
- **Standardverantwortliche Person** -- die Person oder Gruppe, der neue Karten in diesem Schritt automatisch zugewiesen werden. Ist die Standardverantwortliche eine Person, erhält sie eine Benachrichtigung und eine [E-Mail](#assignment-emails), dass ihr eine Karte zugewiesen wurde.
- **Automatische Aktionen** -- Dinge, die das System von selbst erledigt, sobald eine Karte ankommt (siehe unten).
- **Weiterleitung** -- wohin die Karte gelangt, wenn sie den Schritt verlässt (siehe [Weiterleitung](#routing-cards-with-outcomes-and-conditions)).

Ziehen Sie die Schrittspalten in die Reihenfolge, die Ihrem Prozess entspricht. Die Reihenfolge legt außerdem den Standardweg fest, den eine Karte nimmt, wenn keine andere Weiterleitung greift.

:::info
Speichern Sie einen neuen Schritt zuerst. Automatische Aktionen und Weiterleitungen gehören zum Schritt, daher werden diese Abschnitte im Editor erst freigeschaltet, wenn der Schritt existiert.
:::

## Automatische Aktionen

Jeder Schritt kann eine Liste von **automatischen Aktionen** enthalten, die von selbst ausgeführt werden, sobald eine Karte den Schritt **betritt** -- noch bevor sich jemand damit befasst. So kann ein Schritt sowohl eine ehrenamtlich tätige Person auffordern als auch die routinemäßige Arbeit rund um die Nachbereitung erledigen.

Öffnen Sie im Schritteditor den Bereich **Automatische Aktionen**, klicken Sie auf **Aktion hinzufügen**, wählen Sie einen Typ und füllen Sie dessen Einstellungen aus. Fügen Sie so viele hinzu, wie Sie benötigen; sie werden **von oben nach unten in der Reihenfolge** ausgeführt. Klicken Sie auf **Speichern** im Schritt, um den Schritt und alle seine Aktionen gemeinsam zu speichern. Eine Aktion über das Papierkorbsymbol zu entfernen, wird sofort wirksam.

| Aktion | Was sie tut |
|---|---|
| **Warten** | Hält die Karte für eine Anzahl von Tagen an, bevor es weitergeht (siehe unten). |
| **E-Mail senden** | Sendet der Person eine E-Mail-Vorlage Ihrer Wahl. Sie können die Betreffzeile überschreiben. |
| **Textnachricht senden** | Sendet der Person eine von Ihnen verfasste Nachricht über den [Anbieter für Textnachrichten](../settings/church-settings.md#texting) Ihrer Gemeinde. |
| **Zu Gruppe hinzufügen** | Fügt die Person einer [Gruppe](../groups/index.md) Ihrer Wahl hinzu. |
| **Aus Gruppe entfernen** | Entfernt die Person aus einer Gruppe Ihrer Wahl. |
| **Anwesenheit erfassen** | Markiert die Person als anwesend beim laufenden Gottesdienst einer Gruppe (siehe unten). |
| **Zu Workflow hinzufügen** | Startet die Person in einem anderen Workflow -- nützlich für die Übergabe zwischen Prozessen. |
| **Notiz hinzufügen** | Erfasst eine Notiz im Verlauf der Karte. |
| **Feld setzen** | Aktualisiert ein Feld im Datensatz der Person: ein integriertes Feld oder eines Ihrer [benutzerdefinierten Felder](../settings/custom-fields.md) der Gemeinde (siehe [Ein Feld setzen](#setting-a-field)). |
| **Webhook aufrufen** | Sendet die Details der Karte an eine von Ihnen angegebene Webadresse (URL), um sie mit anderen Systemen zu verbinden (siehe [Einen Webhook aufrufen](#calling-a-webhook)). |
| **Aufgabe erstellen** | Erstellt eine [Aufgabe](./tasks.md) mit dem von Ihnen eingegebenen **Aufgabentitel** und optionaler Beschreibung, zugewiesen an die Person Ihrer Wahl. Füllen Sie **Aufgabe fällig in Tagen** aus, um der Aufgabe ein Fälligkeitsdatum zu geben. |
| **Person benachrichtigen** | Sendet einer Mitarbeiterin, einem Mitarbeiter oder einer ehrenamtlichen Person Ihrer Wahl eine E-Mail und eine B1-Benachrichtigung zur Karte (siehe unten). |

Einige Aktionen erfordern außerdem die Berechtigung, dieselbe Aktion von Hand auszuführen. Die Liste der Aktionstypen lässt diejenigen aus, die Sie nicht hinzufügen können:

| Aktion | Benötigt außerdem |
|---|---|
| **E-Mail senden**, **Zu Gruppe hinzufügen**, **Aus Gruppe entfernen** | **Gruppenmitglieder bearbeiten** |
| **Textnachricht senden** | **Textnachrichten senden** |
| **Anwesenheit erfassen** | **Anwesenheit bearbeiten** oder **Checkin** |
| **Webhook aufrufen** | **Kircheneinstellungen bearbeiten** |
| **Feld setzen** | Die eigene Bearbeitungsberechtigung des Feldes, falls es eine gibt |

Sie können einen Schritt, der bereits eine dieser Aktionen enthält, weiterhin speichern, solange Sie diese Aktion nicht ändern. Um einen Workflow zu duplizieren, benötigen Sie die Berechtigung für jede Aktion darin.

Die Tabelle der Aktionen folgt der Reihenfolge der Liste der Aktionstypen. Eine neue Aktion beginnt als **Warten**, bis Sie einen anderen Typ wählen. Workflows für [Bestätigungen von Dienstaufträgen](#serving-assignment-confirmations) bieten eine etwas andere Liste an, mit **Dienstanfrage senden** anstelle von **E-Mail senden**, **Textnachricht senden** und **Zu Workflow hinzufügen**.

Nachdem alle Aktionen eines Schritts abgeschlossen sind, **bleibt die Karte auf diesem Schritt**, damit eine Person sie bearbeiten kann -- es sei denn, der Schritt hat eine automatische Weiterleitung, die die Karte weiterbewegt (siehe [Vollautomatische Schritte](#fully-automated-steps)).

:::info
Automatische Aktionen laufen nur, wenn eine Karte über den regulären Ablauf eintrifft -- wenn sie zum ersten Mal hinzugefügt wird, wenn ein Ergebnis oder eine automatische Weiterleitung sie hereinbringt oder nachdem eine Wartezeit abgelaufen ist. Sie werden **nicht** erneut ausgeführt, wenn eine Mitarbeiterin oder ein Mitarbeiter eine Karte manuell auf den Schritt zieht oder sie zurückschickt, sodass eine Person nicht dieselbe E-Mail doppelt erhält.
:::

### E-Mails senden {#sending-email}

Wählen Sie **E-Mail senden**, wählen Sie eine Ihrer E-Mail-Vorlagen und geben Sie optional eine eigene Betreffzeile ein. Sobald eine Karte den Schritt betritt, erhält die Person diese E-Mail automatisch. (Wenn für die Person keine E-Mail-Adresse hinterlegt ist, überspringt der Schritt diese Aktion einfach, sofern Sie nicht die [Ersatzoption für das Haushaltsoberhaupt](#head-of-household-fallback) aktivieren.) [Seriendruckfelder](../settings/email-templates.md#merge-fields) in der Vorlage, etwa `{{firstName}}` oder `{{donorNumber}}`, werden mit den eigenen Daten der Person ausgefüllt. Wenn ein Auslöser **Spende · Erstellt** den Workflow gestartet hat, werden die Spendenfelder `{{amount}}`, `{{giftDate}}`, `{{fund}}` und `{{receipt}}` aus dieser Spende ausgefüllt -- auch in Schritten, die nach einer Wartezeit laufen. Siehe [Seriendruckfelder für Spenden](../settings/email-templates.md#gift-merge-fields).

Wenn die E-Mail versendet wird, vermerkt der Verlauf der Karte **E-Mail gesendet**. Kann sie nicht gesendet werden -- etwa weil die E-Mail Ihrer Gemeinde noch nicht freigegeben ist oder das Tageslimit erreicht wurde -- wird kein Eintrag „E-Mail gesendet“ hinzugefügt.

:::info
Workflow-E-Mails werden erst versendet, nachdem Ihre Gemeinde für den Versand von Gruppen-E-Mails freigegeben wurde, und sie zählen auf das tägliche E-Mail-Limit Ihrer Gemeinde. Siehe [Gruppen-E-Mail für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church). Die Aktion **E-Mail senden** warnt Sie im Schritteditor, wenn diese E-Mails nicht versendet werden: *„Your church's email hasn't been approved yet...“*, wenn die Freigabe noch aussteht, oder *„Your church's email is paused...“*, wenn kürzlich Nachrichten unzustellbar waren oder als Spam gemeldet wurden.
:::

### Anwesenheit erfassen

Wählen Sie **Anwesenheit erfassen** und klicken Sie auf **Gruppe auswählen**, um die Gruppe zu bestimmen, deren Anwesenheit erfasst werden soll. Wenn die Aktion ausgeführt wird, wird die Person als anwesend beim laufenden Gottesdienst dieser Gruppe markiert -- genauso, als hätte sie sich eingecheckt. Das ist nützlich zusammen mit einem Auslöser, der Personen beim Eintreffen zum Workflow hinzufügt, sodass sie ohne separates Einchecken gezählt werden.

- Die Anwesenheit wird zum Zeitpunkt des **Erstellens** der Karte gemessen, daher verschiebt eine frühere **Wartezeit** im Workflow die Zählung nicht über den Gottesdienst hinaus.
- Nur Gottesdienstzeiten mit Wochentag und Beginnzeit zählen. Wenn zu diesem Zeitpunkt keine der Gottesdienstzeiten der Gruppe läuft, wird nichts erfasst und der Verlauf der Karte vermerkt **Kein Gottesdienst läuft gerade -- Anwesenheit nicht erfasst**.
- Wenn die Anwesenheit erfasst wurde, zeigt der Verlauf der Karte **Anwesenheit erfasst**, gefolgt vom Namen der Gruppe. Wird die Aktion für denselben Gottesdienst erneut ausgeführt, zählt die Person nicht doppelt.

### Eine Person benachrichtigen

Wählen Sie **Person benachrichtigen**, klicken Sie auf **Person auswählen** und geben Sie optional eine **Nachricht** ein. Sobald eine Karte den Schritt betritt, erhält diese Person eine E-Mail und eine B1-Benachrichtigung mit dem Namen der Person auf der Karte, den Namen von Workflow und Schritt, Ihrer Nachricht und einem Link zum Öffnen der Karte. Verwenden Sie dies, um einer Mitarbeiterin, einem Mitarbeiter oder einer Gemeindeleitung einen kurzen Hinweis zu geben -- zum Beispiel *„Benachrichtige den Pastor, wenn jemand den Schritt Mitgliedschaftsgespräch erreicht.“* Der Verlauf der Karte vermerkt **Benachrichtigt** gefolgt vom Namen der Person.

### Eine Textnachricht senden {#sending-a-text}

Wählen Sie **Textnachricht senden** und geben Sie die **Textnachricht** ein (bis zu 1.600 Zeichen). Wenn Ihre Gemeinde gespeicherte [Textvorlagen](../settings/email-templates.md) hat, erscheint oberhalb des Feldes eine Liste **Mit einer Vorlage beginnen**. Wenn Sie eine auswählen, wird ihr Text in die Nachricht kopiert, und Sie können ihn weiterhin bearbeiten. Der Schritt behält seine eigene Kopie, sodass spätere Änderungen an der Vorlage den Schritt nicht verändern. Sobald eine Karte den Schritt betritt, erhält die Person diese Nachricht auf ihr Mobiltelefon. Um die Nachricht zu personalisieren, klicken Sie auf einen Chip unterhalb des Nachrichtenfelds -- **Vorname**, **Nachname**, **Anzeigename**, **Name der Gemeinde** oder **Spendernummer** -- um `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{churchName}}` oder `{{donorNumber}}` an der Cursorposition einzufügen. Jedes davon wird beim Versand mit den Daten der Person ausgefüllt. Die **Spendernummer** ist die Nummer im Datensatz der Person und bleibt leer, falls sie keine hat. Die Chips **Betrag**, **Spendedatum**, **Fonds** und **Quittung** fügen die Spendenfelder ein, die nur ausgefüllt werden, wenn ein Auslöser **Spende · Erstellt** den Workflow gestartet hat. Zum Beispiel: `Danke {{firstName}} für deine Spende von {{amount}} an {{fund}}!`

- Wenn für die Person keine Mobilnummer hinterlegt ist, wird keine Nachricht gesendet und der Verlauf der Karte vermerkt **Textnachricht übersprungen: keine Mobilnummer**.
- Wenn die Person sich abgemeldet hat, wird keine Nachricht gesendet und der Verlauf der Karte vermerkt **Textnachricht übersprungen: abgemeldet**.
- Wenn die Nachricht versendet wird, vermerkt der Verlauf der Karte **Textnachricht gesendet**. Schlägt der Versand fehl -- etwa weil kein Anbieter für Textnachrichten verbunden ist oder Ihrer Gemeinde die Textguthaben ausgegangen sind -- wird der Fehler im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts werden trotzdem ausgeführt.

:::warning
Textnachrichten werden über den eigenen [Anbieter für Textnachrichten](../settings/church-settings.md#texting) Ihrer Gemeinde versendet. Ist kein Anbieter verbunden, warnt der Aktionseditor mit *„No texting provider is set up“*, und Nachrichten werden nicht versendet. Bei WhatsApp ist der Text auf etwa 900 Zeichen begrenzt und wird in einer Vorlage versendet, die Meta genehmigt hat. Siehe [WhatsApp-Nachrichten](../settings/whatsapp.md#sending-messages).
:::

### An das Haushaltsoberhaupt senden {#head-of-household-fallback}

Kinder und andere Familienmitglieder haben oft keine eigene E-Mail-Adresse oder Mobilnummer, daher würde eine Geburtstags- oder Jubiläumsgrußbotschaft sie nie erreichen. **E-Mail senden** und **Textnachricht senden** haben jeweils ein Kontrollkästchen **Wenn die Person keine E-Mail oder Mobilnummer hat, an das Haushaltsoberhaupt senden**. Es ist standardmäßig deaktiviert.

Ist es aktiviert und die Person auf der Karte hat **weder** eine E-Mail-Adresse **noch** eine Mobilnummer, wird die E-Mail oder Textnachricht stattdessen an die Person gesendet, die im Haushalt als **Oberhaupt** markiert ist. Seriendruckfelder wie `{{firstName}}` verwenden weiterhin den eigenen Namen des Familienmitglieds, sodass die Grußbotschaft als persönlich wirkt.

- Der Verlauf der Karte vermerkt **E-Mail an Haushaltsoberhaupt gesendet** oder **Textnachricht an Haushaltsoberhaupt gesendet**, gefolgt vom Namen des Oberhaupts.
- Hat die Person eine E-Mail-Adresse, aber keine Mobilnummer (oder umgekehrt), ändert sich nichts: Sie erhält, was sie empfangen kann, und die andere Aktion wird wie üblich übersprungen.
- Hat der Haushalt kein Oberhaupt oder hat das Oberhaupt keine E-Mail-Adresse (für E-Mail) bzw. keine Mobilnummer (für Textnachrichten), vermerkt der Verlauf der Karte **E-Mail übersprungen: keine E-Mail** oder **Textnachricht übersprungen: keine Mobilnummer**. Ein Oberhaupt, das sich von Textnachrichten abgemeldet hat, wird mit **Textnachricht übersprungen: abgemeldet** übersprungen.
- Die Karte des Oberhaupts selbst greift niemals auf eine andere Person zurück.

Die Einstellung gilt pro Aktion, sodass Sie sie für eine Geburtstagsgrußbotschaft aktivieren und für Nachrichten, die nur an die Person selbst gerichtet sind, etwa einen Dank für eine Spende, deaktiviert lassen können.

### Ein Feld setzen {#setting-a-field}

Wählen Sie **Feld setzen**, wählen Sie das **Feld** und geben Sie den **Wert** ein, der im Datensatz der Person auf der Karte gespeichert werden soll.

- **Integrierte Felder** werden zuerst aufgelistet, unter ihren gespeicherten Namen: `membershipStatus`, `maritalStatus`, `gender`, `city`, `state` und `zip`. Was Sie im **Wert** eingeben, wird unverändert gespeichert. Verwenden Sie daher die Schreibweise, die B1 verwendet (zum Beispiel *Member* oder *Regular Attendee*).
- **Benutzerdefinierte Felder** folgen nach den integrierten und sind nach Namen aufgelistet. Wenn Ihre Gemeinde benutzerdefinierte Felder hat, ist die Liste unter den Überschriften **Personenfelder** und **Benutzerdefinierte Felder** aufgeteilt. Das Eingabefeld **Wert** passt sich dem Typ des Feldes an: eine Liste der Optionen bei Mehrfachauswahl, **Ja** oder **Nein** bei Ja/Nein, eine Datumsauswahl bei Datum, ein Zahlenfeld bei Ganzzahl und Dezimalzahl und ein Textfeld bei Textfeld.

Ein Wechsel zu einem benutzerdefinierten Feld oder davon weg leert den Wert, da der Wert eines benutzerdefinierten Feldes nur zu seinem eigenen Typ passt. Wenn die Aktion ausgeführt wird, vermerkt der Verlauf der Karte **Gesetzt** gefolgt vom Feld: dem Namen eines benutzerdefinierten Feldes bzw. dem gespeicherten Namen eines integrierten Feldes.

Wird ein benutzerdefiniertes Feld gelöscht, während eine Aktion es noch verwendet, zeigt der Schritteditor an: *Dieses benutzerdefinierte Feld existiert nicht mehr, daher wird nichts gesetzt. Wählen Sie ein anderes Feld.* Bis Sie ein anderes Feld auswählen, schlägt die Aktion bei jeder Ausführung fehl. Der Fehler wird im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts werden trotzdem ausgeführt.

### Einen Webhook aufrufen {#calling-a-webhook}

Wählen Sie **Webhook aufrufen** und fügen Sie die Adresse des anderen Systems in **Webhook-URL (https)** ein. Sobald eine Karte den Schritt betritt, sendet B1 einen HTTP-`POST` an diese Adresse, mit dem Header `Content-Type: application/json` und diesem JSON-Körper:

```json
{
  "cardId": "a1b2c3d4e5f",
  "workflowId": "g6h7i8j9k0l",
  "stepId": "m1n2o3p4q5r",
  "personId": "Pq7Rs2Tu4Vw",
  "personName": "Jordan Rivera"
}
```

`cardId`, `workflowId` und `stepId` kennzeichnen die Karte und den Schritt, in dem sie sich befindet. `personId` und `personName` sind die ID und der Name der Person, um die es auf der Karte geht. (Bei der seltenen Karte, die sich auf etwas anderes bezieht, etwa auf die Gruppe bei einem Auslöser **Gruppe · Erstellt**, enthalten diese Felder die ID und den Namen dieses Datensatzes.) Diese fünf Felder sind alles, was B1 sendet.

:::warning
Diese Anfrage ist **nicht signiert**. Sie enthält keinen Signatur-Header und kein gemeinsames Geheimnis, daher kann das empfangende System nicht nachweisen, dass der Aufruf von B1 stammt. Wenn Sie eine signierte Zustellung benötigen, die bei Fehlschlag wiederholt wird, erstellen Sie stattdessen einen Webhook unter **Einstellungen → Entwickler → Webhooks**. Siehe [Entwickleroptionen](../integrations/developer-settings.md#webhooks). Diese Webhooks werden ausgelöst, wenn sich Datensätze in B1 ändern (eine Person wird hinzugefügt, ein Formular wird abgesendet usw.), nicht wenn eine Karte einen Schritt betritt.
:::

- Die Adresse muss mit `https` beginnen und über das öffentliche Internet erreichbar sein. B1 ruft `localhost`, Hostnamen, die mit `.local` oder `.internal` enden, sowie jede Adresse, die zu einer privaten, Loopback-, Link-Local- oder Cloud-Metadaten-IP aufgelöst wird, nicht auf. Eine Adresse, die diese Prüfung nicht besteht, wird übersprungen: Es wird nichts gesendet und nichts im Verlauf der Karte vermerkt.
- B1 sendet die Anfrage einmal und wartet bis zu 10 Sekunden auf deren Abschluss. Weiterleitungen werden nicht verfolgt, und es gibt keine Wiederholungen.
- Ist die Anfrage abgeschlossen, vermerkt der Verlauf der Karte **Webhook gesendet**, unabhängig davon, mit welchem Statuscode das andere System geantwortet hat. Kann die Anfrage nicht abgeschlossen werden (etwa weil die Verbindung fehlschlägt oder eine Zeitüberschreitung auftritt), wird der Fehler im Verlauf der Karte protokolliert, und die übrigen Aktionen des Schritts werden trotzdem ausgeführt.

### Einige Tage warten (Tropfsequenzen)

Die Aktion **Warten** hält eine Karte für die Anzahl von Tagen, die Sie festlegen. Während sie wartet, wird die Karte als **Zurückgestellt** angezeigt. B1 prüft alle 30 Minuten, ob Wartezeiten abgelaufen sind, daher nimmt eine Karte innerhalb von etwa einer halben Stunde nach Ende der Wartezeit ihren Lauf wieder auf. Wenn die Wartezeit vorbei ist:

1. Alle **verbleibenden Aktionen im selben Schritt** werden ausgeführt -- so können Sie eine Tropfsequenz wie **E-Mail senden → 3 Tage warten → Erinnerungs-E-Mail senden** aufbauen.
2. Danach bewegt sich die Karte weiter, falls der Schritt eine automatische Weiterleitung hat; andernfalls bleibt sie im Schritt, damit eine Person sie übernehmen kann.

:::tip
Eine **Wartezeit** ganz am Anfang eines Schritts ist eine einfache Möglichkeit, eine Karte „zurückzuhalten“, bevor sie einer ehrenamtlich tätigen Person angezeigt wird -- zum Beispiel *7 Tage warten, dann meldet sich ein Coach*.
:::

## Personen als Karten hinzufügen

Es gibt mehrere Möglichkeiten, Personen auf ein Board zu bringen:

- **Vom Board aus** -- Klicken Sie unten in einer Schrittspalte auf **Karte hinzufügen** und wählen Sie eine Person aus. Die Personensuche beginnt, sobald Sie tippen. Wenn niemand passt und Sie Personen bearbeiten dürfen, zeigt die Suche **Keine Datensätze gefunden** mit einem Link **Neue Person hinzufügen**, sodass Sie die Person anlegen und ihre Karte in einem Schritt hinzufügen können. Sie können außerdem eine Gruppe auswählen, und jedes Mitglied dieser Gruppe wird als Karte hinzugefügt.
- **Aus dem Datensatz einer Person** -- Verwenden Sie auf der Seite einer Person **Zu Workflow hinzufügen**, um sie auf einen Workflow zu setzen.
- **Aus der Personensuche** -- Wählen Sie mehrere Personen aus und verwenden Sie die Sammelaktion **Zu Workflow hinzufügen**, um sie alle auf einmal hinzuzufügen.
- **Automatisch mit einem Auslöser** -- Fügen Sie Personen hinzu, wenn etwas geschieht, etwa bei einer Formularübermittlung oder einer ersten Spende (siehe [Auslöser](#triggers) unten).

Eine Person von Hand oder mit einer Schrittaktion **Zu Workflow hinzufügen** hinzuzufügen, führt nie zu einer zweiten offenen Karte im selben Workflow. Hat die Person bereits eine offene Karte, wird sie übersprungen (bei einem Sammelhinzufügen erhalten nur Personen ohne Karte eine neue). Sobald ihre Karte abgeschlossen ist, können Sie sie erneut hinzufügen. Auslöser folgen stattdessen ihrer eigenen Einstellung **Nur einmal pro Person**.

## Mit dem Board arbeiten {#working-the-board}

Öffnen Sie einen Workflow, um sein Board zu sehen. Jede Karte zeigt den Namen der Person, die zugewiesene Person und einen Chip mit Fälligkeitsdatum oder Status (**Überfällig** oder **Zurückgestellt**). Eine Schrittspalte zeigt außerdem kleine Abzeichen für automatische Aktionen, die sie ausführt, und Anmerkungen zu ihrer Weiterleitung, sodass Sie auf einen Blick sehen, wie die Karten fließen. Innerhalb jeder Spalte steht die Karte, die zuletzt den Schritt betreten hat, ganz oben.

Sobald das Board Karten enthält, ändern zwei Menüs oberhalb davon, was Sie sehen:

- Das Sortiermenü -- **Neueste zuerst** (Standard), **Älteste zuerst**, **Vorname** oder **Nachname**. Die Sortierung gilt innerhalb jeder Spalte.
- Der Filter für Zuständigkeiten -- **Alle Karten** (Standard), **Meine Karten** (Karten, die Ihnen zugewiesen sind), **Nicht zugewiesen** oder eine Person bzw. Gruppe, die Karten auf diesem Board hat. Wenn Sie diesen Filter ändern, werden alle Karten abgewählt, die Sie ausgewählt hatten.

- **Karte verschieben** -- Ziehen Sie eine Karte von einer Spalte zur nächsten, während die Person voranschreitet.
- **Karte öffnen** -- Doppelklicken Sie auf eine Karte (oder klicken Sie darauf), um ihre Detailansicht zu öffnen. Dort können Sie den Schritt ändern, sie neu zuweisen, Notizen hinzufügen und den bisherigen Verlauf einsehen.

Wenn der Schritt der Karte [Anweisungen](#building-the-board-with-steps) hat, erscheinen sie in einem schattierten Kasten oben in der Ansicht, sodass die Person, die die Karte hat, sieht, was sie in diesem Schritt tun soll. Eine Karte, die ein [Auslöser](#triggers) hinzugefügt hat, zeigt außerdem **Hinzugefügt durch Auslöser:** gefolgt vom Namen des Auslösers.

In der Kartenansicht können Sie:

- Die Karte einer anderen Person oder Gruppe **zuweisen**. Ist die neue zuständige Person eine Einzelperson, erhält sie eine Benachrichtigung und eine [E-Mail](#assignment-emails), es sei denn, Sie weisen die Karte sich selbst zu.
- Die Karte für 1 Tag, 3 Tage oder 1 Woche **zurückstellen**, um ihr Fälligkeitsdatum vorübergehend auszublenden, oder **Datum auswählen…** wählen und einen Tag im Fenster **Zurückstellen bis** auswählen (morgen oder später) und dann auf **Zurückstellen** klicken. Die Karte wird am Beginn dieses Tages wieder aktiv.
- **Zurückschicken** in den vorherigen Schritt oder **Überspringen** in den nächsten Schritt.
- **Zuweisung festhalten** -- behält dieselbe verantwortliche Person auf der Karte, selbst wenn sie zwischen Schritten wandert. Standardmäßig wird eine Karte beim Wechsel in einen neuen Schritt der Standardverantwortlichen dieses Schritts zugewiesen; das Festhalten behält die aktuelle Person durchgehend verantwortlich.
- Die Karte **abschließen**, um sie zu beenden, oder eine Schaltfläche **Ergebnis** wählen, falls im Schritt Ergebnisse konfiguriert sind (siehe [Weiterleitung](#routing-cards-with-outcomes-and-conditions)).
- **Karte entfernen** -- nimmt eine Karte vom Board, ohne sie abzuschließen, etwa wenn jemand versehentlich hinzugefügt wurde. Nach Bestätigung wird die Karte geschlossen und von allen Listen entfernt. Keine Ergebnisse, Weiterleitungen oder Schrittaktionen werden ausgeführt, und ihr Verlauf bleibt mit einem Eintrag **Entfernt** erhalten. Bei einer [Bestätigungskarte für einen Dienstauftrag](#serving-assignment-confirmations) schließt das Entfernen die Anfrage auf dieselbe Weise.
- **Notizen hinzufügen** und die **Aktivität** der Karte einsehen -- ein Protokoll der automatischen Aktionen, die ausgeführt wurden (gesendete E-Mails, Wartezeiten usw.), jeweils mit Datum und Uhrzeit.

Bei einer Karte zu einer Person zeigt die Ansicht außerdem die Mobilnummer und E-Mail-Adresse dieser Person als Links, die Sie antippen können, um anzurufen oder eine E-Mail zu schreiben, sowie einen Link **Profil anzeigen**, wenn Sie die Berechtigung haben, Personen anzuzeigen. Die Person, der eine Karte zugewiesen ist, sieht Telefonnummer und E-Mail auch ohne Zugriff auf Personen. Wenn Sie Gruppenmitglieder bearbeiten dürfen, öffnet ein Klick auf die E-Mail-Adresse das Fenster **E-Mail**, in dem Sie eine gespeicherte Vorlage laden und direkt aus B1 senden können (siehe [Eine Person per E-Mail kontaktieren](../people/adding-people.md#emailing-a-person)); andernfalls öffnet sich Ihr eigenes E-Mail-Programm.

Notizen werden mit der Karte gespeichert. Jede Person, die die Karte öffnen kann -- einschließlich der Person oder Gruppe, der sie zugewiesen ist -- kann die Notizen lesen und eigene hinzufügen. Personen, die die Karte nicht öffnen können, sehen ihre Notizen nicht. Wenn jemand eine Notiz hinzufügt, werden die Person, der die Karte zugewiesen ist (oder alle in der zugewiesenen Gruppe), sowie alle benachrichtigt, die bereits eine Notiz zur Karte geschrieben haben. Die Person, die die Notiz geschrieben hat, wird nicht benachrichtigt.

### Zuweisungs-E-Mails {#assignment-emails}

Wenn eine Karte einer Person zugewiesen wird, sendet B1 ihr sofort eine E-Mail. Die E-Mail zeigt, um wen es bei der Karte geht, den Workflow und Schritt, das Erstellungs- und Fälligkeitsdatum sowie die zuständige Person. Die Schaltfläche **Open card** öffnet die Karte in der mobilen Web-App von B1. Siehe [Meine Aufgaben](../../b1-church/getting-started/my-tasks.md).

Personen, die E-Mails für **Tasks & Follow-Ups** in ihren [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) deaktiviert haben, erhalten diese E-Mail nicht. Karten, die einer Gruppe zugewiesen sind, lösen keine E-Mail aus.

### Sammelaktionen

Wählen Sie die Kontrollkästchen mehrerer Karten aus, um sie gemeinsam zu bearbeiten. Um alle Karten eines Schritts auf einmal auszuwählen, aktivieren Sie das Kontrollkästchen **Alle auswählen** in der Spaltenüberschrift dieses Schritts; aktivieren Sie es erneut, um die Auswahl aufzuheben. Eine Werkzeugleiste erscheint, mit der Sie für alle ausgewählten Karten gleichzeitig **Abschließen**, **Zurückstellen** (einschließlich **Datum auswählen…**), **Zuweisen** (neu zuweisen) oder **Verschieben nach…** einen anderen Schritt wählen können.

## Weiterleitung mit Ergebnissen und Bedingungen {#routing-cards-with-outcomes-and-conditions}

Die Weiterleitung steuert, wohin eine Karte geht, wenn sie einen Schritt verlässt. Öffnen Sie den Editor eines Schritts, um zwei Arten der Weiterleitung zu konfigurieren.

### Ergebnis-Schaltflächen

Ergebnisse sind Schaltflächen, die in der Kartenansicht erscheinen, wenn Sie eine Karte in diesem Schritt abschließen. Anstelle einer einzigen Schaltfläche **Abschließen** können Sie Auswahlmöglichkeiten wie „Einer Gruppe beigetreten“ oder „Kein Interesse“ anbieten. Jedes Ergebnis kann:

- die Karte an **einen anderen Schritt** in diesem Workflow senden,
- die Karte vollständig an einen anderen Workflow **übergeben**, oder
- die Karte **schließen**.

So kann eine Entscheidung die Person auf unterschiedliche Wege lenken.

### Automatische Weiterleitung (bedingt) {#automatic-routing-conditional}

Automatische Weiterleitungen bewegen eine Karte weiter, **sobald sie einen Schritt betritt** (und nachdem ihre automatischen Aktionen abgeschlossen sind), ohne dass jemand klicken muss, sofern die Person einen festgelegten Satz von Bedingungen erfüllt. Fügen Sie eine Weiterleitung hinzu, wählen Sie den Zielschritt und legen Sie eine oder mehrere **Bedingungen** fest (zum Beispiel den Standort, das Alter oder den Mitgliedschaftsstatus einer Person). Textfelder können exakt oder mit **enthält**, **beginnt mit** oder **endet mit** abgeglichen werden. Eine Weiterleitung ohne Bedingungen trifft auf alle zu.

Datumsbedingungen (Heutiges Datum, Geburtsdatum oder Hochzeitstag) können das vollständige Datum oder nur einen Teil davon vergleichen -- den Wochentag, den **Tag des Monats**, den **Monat** oder die verstrichenen Jahre. Für das Geburtsdatum oder den Hochzeitstag einer Person bietet **Tag des Monats** die relative Option **Heute** an, sodass eine Bedingung wie *Geburtsdatum · Tag des Monats = Heute* Personen trifft, deren Geburtstag auf den heutigen Tag im Monat fällt. **Monat** bietet **Vorheriger Monat**, **Aktueller Monat** und **Nächster Monat** an. Relative Werte wie diese werden anhand der Zeitzone Ihrer Gemeinde berechnet, sodass sie mit dem Kalendertag Ihrer Gemeinde übereinstimmen und nicht mit dem des Servers.

Die Gruppe **Spenden** der Bedingungen enthält **Ehemaliger regelmäßiger Geber**. Damit werden Personen gefunden, die früher regelmäßig gegeben und dann aufgehört haben. Legen Sie drei Zahlen fest: *Hat in mindestens* **3** *der letzten* **12** *Wochen gegeben, dann in den letzten* **3** *Wochen nichts* (das sind die Standardwerte). Die Wochen werden von heute in der Zeitzone Ihrer Gemeinde zurückgerechnet, und eine erstattete Spende zählt nicht. Am nützlichsten ist die Bedingung in einem [Zeitplan-Auslöser](#schedule-triggers) -- zum Beispiel eine wöchentliche Regel, die ehemalige Geber zu einem Board für seelsorgerliche Nachbetreuung hinzufügt. Die Bedingung betrachtet nur Spendendaten, niemals Beträge, und Karten und Benachrichtigungen zeigen nie Beträge an. Da sie offenlegt, wer nicht mehr gibt, sehen diese Option nur Personen, die Spenden einsehen dürfen, und nur sie können sie hinzufügen, ändern oder entfernen.

Kann die Bedingung einer Weiterleitung aus irgendeinem Grund nicht geprüft werden, gilt diese Weiterleitung als nicht zutreffend. Die Karte bleibt im Schritt (oder folgt einer anderen zutreffenden Weiterleitung), anstatt festzuhängen.

:::info
Auf dem Board zeigt jede Schrittspalte kleine Anmerkungen zu ihrer Weiterleitung an -- zum Beispiel eine Ergebnisbeschriftung oder „wenn zutreffend“, gefolgt von einem Pfeil zum Zielschritt oder Zielworkflow.
:::

## Vollautomatische Schritte {#fully-automated-steps}

Sie können einen Schritt vollständig von selbst ablaufen lassen, ohne dass jemand daran arbeitet. Geben Sie dem Schritt seine **automatischen Aktionen** und fügen Sie eine **automatische Weiterleitung** (ohne Bedingungen) hinzu, die auf den nächsten Schritt zeigt. Wenn eine Karte eintrifft, werden die Aktionen ausgeführt, und dann bringt die Weiterleitung sie sofort weiter -- die Karte durchläuft den Schritt direkt.

:::tip
Kombinieren Sie dies mit **Warten**: *Willkommens-E-Mail senden → 3 Tage warten → automatisch zum Schritt „Persönlicher Anruf“ weiterleiten.* Die E-Mail und das Timing werden für Sie erledigt, und eine ehrenamtlich tätige Person sieht die Karte erst, wenn es Zeit für den persönlichen Kontakt ist.
:::

## Auslöser {#triggers}

Auslöser fügen Personen automatisch einem Workflow hinzu, wenn etwas geschieht, sodass Sie nie Karten von Hand hinzufügen müssen. Klicken Sie auf einem Workflow-Board auf den Reiter **Auslöser** und dann auf **Auslöser hinzufügen**. Geben Sie dem Auslöser einen **Namen** (er erscheint auf jeder Karte, die er erstellt, als **Hinzugefügt durch Auslöser:**) und wählen Sie dann eine von zwei Arten mit dem Umschalter oben -- **Wenn etwas geschieht** oder **Nach Zeitplan**. Die Art lässt sich nach dem Speichern des Auslösers nicht mehr ändern. Das Hinzufügen, Bearbeiten, Pausieren und Löschen von Auslösern erfordert die Berechtigung zum Verwalten von Workflows (siehe [Wer darf was](#who-can-do-what)).

### Ereignis-Auslöser

Ein Ereignis-Auslöser wird ausgelöst, sobald sich ein Datensatz in B1 ändert. Wählen Sie unter **Wenn dies geschieht** das Ereignis:

| Ereignis | Karte betrifft | Felder, nach denen Sie filtern können |
|---|---|---|
| **Person · Erstellt** / **Person · Aktualisiert** | die Person | **Mitgliedschaftsstatus**, **Geschlecht**, **Familienstand** |
| **Spende · Erstellt** | den Spender | **Betrag**, **Methode**, **Erstspender** (Ja/Nein), **Mitgliedschaftsstatus des Spenders**, **Fonds** |
| **Wiederkehrende Spende · Erstellt** | den Spender | **Betrag**, **Fonds**, **Häufigkeit** (**Wöchentlich**, **Alle 2 Wochen**, **Monatlich**, **Vierteljährlich**, **Jährlich**) |
| **Gruppe · Mitglied beigetreten** / **Gruppe · Mitglied ausgetreten** / **Gruppe · Beitritt angefragt** | das Mitglied | **Gruppe**, **Gruppenname** |
| **Gruppe · Erstellt** | die Gruppe | **Gruppenname**, **Kategorie** |
| **Formular · Übermittelt** | die Person, auf die sich das Formular bezieht, andernfalls die angemeldete Person, die es übermittelt hat. Eine Übermittlung, die niemandem zugeordnet ist, erhält eine Karte, die nach dem Absender oder dem Formular benannt ist | **Formular**, **Mitgliedschaftsstatus des Absenders** |
| **Check-in · Erfasst** | die Person, die sich eingecheckt hat | **Gruppe**, **Mitgliedschaftsstatus** |
| **Veranstaltung · Anmeldung erstellt** / **Veranstaltung · Anmeldung storniert** | die angemeldete Person | **Veranstaltung**, **Mitgliedschaftsstatus der angemeldeten Person** |
| **Liste · Mitglied hinzugefügt** / **Liste · Mitglied entfernt** | die Person | **Liste**, **Listenname** |

Einige Beispiele: Personen, deren Status zu *Besucher* oder *Gast* wird (der Status, den Personen erhalten, die sich selbst registrieren), mit **Person · Aktualisiert** hinzufügen; Erst- oder große Spenden einem Dankeschön-Workflow mit **Spende · Erstellt** hinzufügen; einem Spender danken, der sich zu regelmäßigem Geben verpflichtet, mit **Wiederkehrende Spende · Erstellt** (er wird einmal ausgelöst, wenn die wiederkehrende Spende zum ersten Mal eingerichtet wird, nicht bei späteren Änderungen); oder ein Formular „Ich bin neu“ mit **Formular · Übermittelt** in eine Nachbereitung verwandeln.

Ein Auslöser **Donation · Created** startet für eine Gabe, die eine Person und eine abgeschlossene Zahlung hat:

- Eine **anonyme** Gabe startet nichts. Wenn Sie sie später bearbeiten und die Person auswählen, startet der Auslöser dann.
- Eine Online-Gabe, die noch ausstehend ist (eine Banküberweisung, die verrechnet werden muss), oder abgelehnt wurde, startet nichts. Der Auslöser startet, wenn die Zahlung abgeschlossen ist, auch bei einer abgelehnten Gabe, die erfolgreich wiederholt wurde.
- Bei einer Gabe, die auf mehrere Fonds aufgeteilt ist, trifft **Fund** *is* (oder *is one of*) zu, sobald ein Fonds der Gabe zutrifft; **Fund** *is not* (oder *is not one of*) trifft nur zu, wenn keiner ihrer Fonds zutrifft, und **Amount** vergleicht den Gesamtbetrag der Gabe, nicht den Anteil eines Fonds.

Fügen Sie unter **Nur wenn** Bedingungen hinzu, damit nur passende Datensätze eine Karte starten. Jede Bedingungszeile besteht aus einem **Feld**, einem **Operator** und einem **Wert**. Textfelder bieten *ist*, *ist nicht*, *enthält*, *ist eines von* und *ist nicht eines von* an; Zahlen bieten *ist*, *ist nicht*, *größer als*, *kleiner als*, *mindestens* und *höchstens*; und Auswahlfelder wie Fonds, Gruppe oder Mitgliedschaftsstatus bieten *ist*, *ist nicht*, *ist eines von* und *ist nicht eines von* mit einer Auswahlliste der Werte Ihrer Gemeinde. Wählen Sie **Alle Bedingungen erfüllen** oder **Eine Bedingung erfüllen**, um festzulegen, wie mehrere Zeilen kombiniert werden. Ohne Zeilen heißt es beim Auslöser *„Läuft für jedes passende Ereignis.“*

Das Hinzufügen eines Auslösers **Spende** oder **Wiederkehrende Gabe** oder das Verweisen eines Auslösers auf einen anderen Workflow erfordert ebenfalls die Berechtigung, Spenden anzusehen, da jede Karte zeigt, wer gegeben hat.

### Zeitplan-Auslöser {#schedule-triggers}

Sie laufen regelmäßig -- wählen Sie unter **Wiederholung** **Täglich**, **Wöchentlich**, **Monatlich** oder **Jährlich** -- anhand einer Reihe von Bedingungen. Verwenden Sie sie für zeitbasierte Ansprache wie *alle, deren Geburtstag heute ist* (Geburtsdatum · Tag des Monats = **Heute**, wobei der Monat mit **Aktueller Monat** übereinstimmt) oder einen *monatlichen* Check-in. Auch ohne **Nur einmal pro Person** fügt ein Zeitplan-Auslöser dieselbe Person innerhalb eines Wiederholungszeitraums nicht erneut hinzu (ein Tag, eine Woche, ein Monat oder ein Jahr, je nachdem, wie oft er läuft).

Zeitplan-Bedingungen verwenden denselben Bedingungseditor wie die [automatische Weiterleitung](#automatic-routing-conditional), einschließlich der Bedingungen zu Datum, Spenden und persönlichen Merkmalen. Speichern Sie den Auslöser zuerst; der Bereich **Bedingungen** bietet dann **Bedingung hinzufügen**, und jede gespeicherte Bedingung erscheint als Chip, den Sie entfernen können. Ein Zeitplan-Auslöser ohne Bedingungen trifft niemanden, fügen Sie daher immer mindestens eine hinzu.

Zeitplan-Auslöser laufen früh an jedem Tag in der [Zeitzone](../settings/church-settings.md#time-zone) Ihrer Gemeinde, innerhalb von etwa zwei Stunden nach Mitternacht. Eine tägliche Geburtstagsregel fügt Personen daher an ihrem Geburtstag im lokalen Kalender hinzu, nicht einen Tag früher.

### Einstellungen für jeden Auslöser

- Der **Startschritt**, auf dem die neue Karte landet (Standard ist **Erster Schritt**).
- **Nur einmal pro Person** -- damit dieselbe Person durch den Auslöser nicht zweimal zum Workflow hinzugefügt wird. Ist dies aktiviert, wird jede Person übersprungen, die bereits eine Karte in diesem Workflow hat. Standardmäßig ist es bei jedem neuen Auslöser aktiviert, außer bei **Donation · Created**; dort ist es deaktiviert, damit für jede Gabe ein Dankeschön verschickt wird. Aktivieren Sie es dort für einen einmaligen Workflow, etwa eine Willkommensnachricht für die erste Gabe.
  - **Nach Abschluss der Karte erneut hinzufügen** -- erscheint, wenn **Nur einmal pro Person** aktiviert ist. Aktivieren Sie es, damit der Auslöser eine Person erneut hinzufügen kann, sobald ihre frühere Karte in diesem Workflow geschlossen ist. Eine Person hat trotzdem nie zwei offene Karten im Workflow gleichzeitig. Verwenden Sie dies für Dinge, die mehr als einmal vorkommen können, etwa einen wiederkehrenden Gast oder einen jährlichen Prozess.
- **Aktiv** -- schaltet den Auslöser ein oder aus, ohne ihn zu löschen.

:::tip
Kombinieren Sie einen Auslöser **Formular · Übermittelt** mit der Vorlage **Nachbereitung neuer Besucher**, um Ihre Karte „Verbindung“ oder Ihr Formular „Ich bin neu“ in eine automatische Nachbereitungs-Pipeline zu verwandeln.
:::

### Auslöser verwalten

Die Registerkarte **Auslöser** listet jeden Auslöser mit seinem Ereignis (oder **Nach Zeitplan · Wöchentlich** und so weiter) und einer Zusammenfassung seiner Bedingungen auf, etwa *Alle Bedingungen erfüllen (2)*. Klicken Sie auf einen Auslöser, um ihn zu bearbeiten. Die Symbole in jeder Zeile ermöglichen Ihnen:

- **Jetzt ausführen** -- wendet den Auslöser auf die Personen an, die bereits passen, statt auf das nächste Ereignis zu warten. Bei einem Zeitplan-Auslöser führt dies die Regel sofort aus. Bei **Person · Erstellt** oder **Person · Aktualisiert** prüft er alle Personen in Ihrem Verzeichnis anhand der Bedingungen. Bei **Gruppe · Mitglied beigetreten** oder **Liste · Mitglied hinzugefügt** fügt er die aktuellen Mitglieder der Gruppe oder Liste hinzu, die in einer Bedingung **Gruppe** oder **Liste** genannt ist (der Auslöser muss eine solche haben). Andere Ereignistypen lassen sich nicht auf Abruf ausführen. Wenn er fertig ist, meldet eine Nachricht *„Angewendet auf 12 Personen; 3 übersprungen (bereits im Workflow).“* **Nur einmal pro Person** und die Regel für den Wiederholungszeitraum gelten weiterhin.
- **Automatisierung pausieren** -- stoppt den Auslöser, ohne ihn zu löschen. Das Pausieren hält außerdem alle seine Läufe an, die noch wartend sind, und die Zeile zeigt ein Abzeichen **Pausiert**. **Automatisierung fortsetzen** schaltet ihn wieder ein und lässt die zurückgehaltenen Läufe weiterlaufen.
- Das Papierkorbsymbol löscht den Auslöser. Karten, die er bereits erstellt hat, bleiben auf dem Board, mit der Kennzeichnung *(gelöschter Auslöser)*.

### Ausführungsverlauf

Unterhalb der Auslöser-Liste zeichnet **Ausführungsverlauf** jedes Mal auf, wenn ein Auslöser ausgelöst wurde, mit **Wann**, welcher **Auslöser**, die **Person**, auf die er sich bezog, einem **Status** und wie viele **Versuche** nötig waren. Klicken Sie auf **Aktualisieren**, um die Liste zu aktualisieren. Die Status sind:

- **Erfolgreich** -- die Karte wurde erstellt.
- **Ausstehend** -- der erste Versuch ist fehlgeschlagen und B1 versucht es erneut; die Wiederholungen folgen nach etwa 5 Minuten, 30 Minuten, 2 Stunden, 12 Stunden und 24 Stunden.
- **Fehlgeschlagen** -- sechs Versuche sind gescheitert. Bewegen Sie den Mauszeiger über den Status, um den letzten Fehler zu sehen, und klicken Sie dann auf **Wiederholen**, sobald die Ursache behoben ist.
- **Pausiert** -- der Lauf ist angehalten, weil sein Auslöser pausiert wurde (oder Sie diesen Lauf pausiert haben). Verwenden Sie **Fortsetzen**, damit er weiterläuft, **Wiederholen**, um ihn sofort zu versuchen, oder **Pausieren** bei einem ausstehenden Lauf, um ihn anzuhalten.

Ein wiederholter Lauf erstellt nie eine zweite Karte für dieselbe Person: Existiert die Karte bereits, wird der Lauf als erfolgreich markiert und es wird nichts hinzugefügt.

## Bestätigungen für Dienstaufträge {#serving-assignment-confirmations}

Eine besondere Art von Workflow kann [Dienstanfragen](./plans.md#assigning-team-members) nachverfolgen, bis jede ehrenamtlich tätige Person zusagt oder absagt. Statt Personen verfolgt jede Karte auf diesem Board **einen Auftrag** -- eine Person in einer Position an einem Plan. Zwei Rollen oder zwei Gottesdienste für dieselbe Person erhalten getrennte Karten. Dies ist eine Option, die man bewusst wählt: Für einen Plan ändert sich nichts, bis Sie in seinen Einstellungen einen Bestätigungs-Workflow auswählen.

### Einrichtung

1. Klicken Sie auf der Seite Workflows auf **Workflow hinzufügen** und wählen Sie die Vorlage **Bestätigung eines Dienstauftrags**. (Oder beginnen Sie mit einem **Leeren Workflow** und setzen Sie dessen **Zweck des Workflows** auf **Bestätigung eines Dienstauftrags**.) Das Erstellen aus der Vorlage erfordert die Berechtigung zum Senden von Textnachrichten, da sie einen Textschritt enthält.
2. Prüfen Sie die Schritte. Die Vorlage beginnt mit:
   - **Anfrage senden und Antwort abwarten** -- sendet die Dienstanfrage per E-Mail und Textnachricht, wartet 2 Tage, sendet eine Erinnerungs-E-Mail, wartet noch 1 Tag und bewegt die Karte dann automatisch weiter.
   - **Ehrenamtlichen wegen unbeantworteter Anfrage anrufen** -- ein Schritt, in dem eine Person die ehrenamtlich tätige Person anruft, fällig in 1 Tag. Legen Sie in diesem Schritt eine **Standardverantwortliche Person** fest. Hat er keine, geht die Karte an die Leitung des Dienstbereichs oder, falls es keine gibt, an das Dienstteam.
3. Passen Sie die Wartezeiten, Nachrichten und Schritte an Ihre Gemeinde an.
4. Öffnen Sie die [Einstellungen eines Plans](./plans.md#plan-settings) und wählen Sie unter **Bestätigungs-Workflow** diesen Workflow.

Diese Workflows verwenden die Aktion **Dienstanfrage senden** anstelle von **E-Mail senden** und **Textnachricht senden**. Wählen Sie **E-Mail** oder **Textnachricht** und schreiben Sie optional eine **Anfragenachricht**. Die Anfrage enthält immer die Rolle, den Plan, das Gottesdienstdatum und einen Link zur Antwort; in Ihrer Nachricht können Sie `{{planName}}`, `{{positionName}}` und `{{serviceDate}}` verwenden. Lassen Sie die Nachricht leer, um die Standardanfrage zu verwenden. Die Benachrichtigungseinstellungen der ehrenamtlich Tätigen, die Textnachricht-Zustimmung, Ihr Anbieter für Textnachrichten und die E-Mail-Freigabe Ihrer Gemeinde gelten alle, und jeder übersprungene oder blockierte Versuch wird auf der Karte vermerkt. **E-Mail senden**, **Textnachricht senden** und **Zu Workflow hinzufügen** sind auf diesen Boards nicht verfügbar.

Der Reiter **Auslöser** eines Bestätigungs-Workflows erklärt, wie Karten gestartet werden, statt Auslöser anzubieten, und diese Workflows erscheinen nicht in den Listen **Zu Workflow hinzufügen** für Personen.

### Wie Karten gestartet und geschlossen werden

- Karten starten, wenn Sie ehrenamtlich Tätige für einen veröffentlichten Plan **benachrichtigen** (siehe [Ehrenamtliche benachrichtigen](./plan-validation.md#notifying-volunteers)). Jeder neue, unbeantwortete Auftrag erhält genau eine Karte. Das Speichern, Veröffentlichen, Kopieren oder automatische Besetzen eines Plans kontaktiert von selbst niemanden, und Pläne im Bleistiftmodus senden nichts.
- Ehrenamtlich Tätige erhalten weiterhin die übliche Benachrichtigung in der App. Die Nachfassung per E-Mail und Textnachricht kommt aus dem Workflow.
- Wenn der Freiwillige ein Kind ist, erhalten auch seine Eltern die Anfrage, und der Verlauf der Karte zeigt jede an ein Elternteil gesendete Nachricht. Siehe [Wenn ein Freiwilliger ein Kind ist](./plans.md#child-volunteers).
- Wenn die ehrenamtlich tätige Person **zusagt oder absagt**, wird ihre Karte automatisch geschlossen, zusammen mit allen damit verknüpften Nachfass-Aufgaben.
- Die Kartenansicht zeigt Position, Gottesdienstdatum und einen Link zum Plan. Statt **Abschließen** lautet die Schaltfläche **Nachfassen erledigt**. Ein Klick darauf vermerkt, dass jemand nachgefasst hat, aber die Karte bleibt offen und zugewiesen (angezeigt als **Warten auf Antwort**), bis die ehrenamtlich tätige Person antwortet oder die Antwortfrist verstreicht.
- Die Antwortfrist ist das Ende der letzten Gottesdienstzeit, in der das Team der Position dient. Hat der Plan keine passenden Zeiten, ist es das Ende des Gottesdiensttages. Hat bis dahin niemand geantwortet, wird die Karte mit **Antwortfrist abgelaufen** geschlossen, und eine Aufgabe **Unbeantwortete Dienstanfrage prüfen** geht an die aktuelle verantwortliche Person der Karte oder an die Leitung des Dienstbereichs, damit jemand entscheiden kann, wie die Stelle besetzt wird. Der Auftrag bleibt **Unbestätigt**.
- Das Entfernen des Auftrags, das Ändern seiner Person, Position oder des Plandatums, das Zurücksetzen des Plans in den Bleistiftmodus oder das Umstellen des Plans auf einen anderen Bestätigungs-Workflow schließt die Karte. Eine geschlossene Karte wird durch ein weiteres **Benachrichtigen** nie wieder geöffnet; fügen Sie einen neuen Auftrag hinzu, um eine frische Anfrage zu senden.

:::info
Bei Anfragen, die über einen Bestätigungs-Workflow gesendet werden, gehen [Erinnerungen an ehrenamtlich Tätige](./plans.md#volunteer-reminders) nur an Personen, die **zugesagt** haben, damit Personen, die noch auf eine Antwort warten, nicht zusätzlich zu den Nachfassungen des Workflows Erinnerungen erhalten.
:::

## Meine Karten

Ehrenamtlich Tätige und Mitarbeitende müssen nicht jedes Board durchsuchen, um ihre Aufgaben zu finden. Die Liste **Meine Karten** auf der Seite **Meine Arbeit** zeigt jede Karte, die dem aktuellen Benutzer zugewiesen ist, über alle Workflows hinweg. Um dorthin zu gelangen, klicken Sie oben auf der Seite Workflows auf **Meine Karten** oder öffnen Sie im Sprungmenü **Dienst > Meine Arbeit**. Ein Klick auf eine Karte öffnet ihre Detailansicht direkt auf der Seite Meine Arbeit, wo Sie die Karte bearbeiten oder entfernen können, ohne die Seite zu verlassen. Wenn Sie Workflows anzeigen dürfen, enthält die Ansicht außerdem einen Link **Workflow-Board öffnen** zu dem Board, zu dem die Karte gehört.

## Berichte

Öffnen Sie einen Workflow und klicken Sie auf **Berichte**, um Auswertungen für diesen Workflow zu sehen:

- **Überfällig** -- die Anzahl der Karten, deren Fälligkeitsdatum überschritten ist.
- **Karten pro Schritt** -- wie viele Karten derzeit in jedem Schritt liegen, als Säulendiagramm dargestellt.
- **Abgeschlossen (30 Tage)** -- der Durchsatz der letzten 30 Tage, als Liniendiagramm dargestellt.

Nutzen Sie diese Werte, um Engpässe zu erkennen -- etwa einen Schritt, in dem sich Karten stapeln und nie weiterkommen.

## Wer darf was {#who-can-do-what}

Der Zugriff auf Workflows ergibt sich aus dem Bereich **Aufgaben** der Berechtigungen einer Rolle (siehe [Rollen & Berechtigungen](../settings/roles-permissions.md)), in drei Stufen:

| Sie möchten... | Benötigt |
|---|---|
| Die Karten bearbeiten, die Ihnen (oder Ihren Gruppen) zugewiesen sind, über **Meine Arbeit**, Notizen hinzufügen, sie abschließen | Nichts Zusätzliches -- jede angemeldete Mitarbeiterin und jeder angemeldete Mitarbeiter hat **Meine Arbeit** |
| Die Liste **Workflows** öffnen, Boards öffnen, Karten lesen, Auslöser und Berichte sehen | Berechtigung **Anzeigen** für Aufgaben und Workflows |
| Jede Karte ziehen und bearbeiten, Karten hinzufügen, Sammelaktionen verwenden, Aufgaben umbenennen oder löschen | Berechtigung **Bearbeiten** für Aufgaben und Workflows (Karten und Aufgaben) |
| Workflows und Schritte hinzufügen, bearbeiten, duplizieren oder löschen, Aktionen und Weiterleitung konfigurieren, Auslöser verwalten, Automatisierung ausführen oder pausieren | Berechtigung **Admin** (Verwalten) für Aufgaben und Workflows |

Ohne die Stufe Anzeigen zeigt die Seite Workflows *„Sie haben keinen Zugriff auf diesen Bereich.“* an, und eine über **Meine Arbeit** geöffnete Karte hat keinen Link **Workflow-Board öffnen** und keine Schrittliste. Das Erstellen eines Workflows **Bestätigung eines Dienstauftrags** aus seiner Vorlage erfordert außerdem die Berechtigung zum Senden von Textnachrichten, da die Vorlage einen Textschritt enthält.

## Verwandte Artikel

- [Aufgaben](./tasks.md) -- die einzelnen Aufgaben, auf denen Workflow-Karten aufbauen
- [Formulare](../forms/index.md) -- erstellen Sie die Formulare, die Workflows auslösen können
- [Gruppen](../groups/index.md) -- die Gruppen, in die eine Aktion **Zu Gruppe hinzufügen** Personen einordnen kann
- [Dienstpläne](./plans.md) -- wählen Sie einen Bestätigungs-Workflow für die Dienstanfragen eines Plans
- [Rollen & Berechtigungen](../settings/roles-permissions.md) -- steuern Sie, wer Workflows anzeigen, bearbeiten und verwalten darf

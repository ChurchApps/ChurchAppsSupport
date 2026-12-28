---
title: "E-Mail-Vorlagen"
description: "Richten Sie in B1 Admin E-Mail- und SMS-Vorlagen mit Platzhaltern, SMS-Optionen und Vorschauen für Massenkommunikation ein."
---

# E-Mail-Vorlagen

<div class="article-intro">

Mit E-Mail-Vorlagen speichern Sie wiederverwendbare E-Mail-Inhalte – eine Willkommensnachricht, eine Veranstaltungserinnerung, ein Dankeschön für eine Spende –, damit Sie (oder ein [Workflow](../serving/workflows.md)) sie mit einem Klick versenden können, statt sie jedes Mal neu zu schreiben. Dieselbe Liste enthält auch SMS-Vorlagen für die Fenster zum Senden von SMS an Gruppen und Personen sowie für die Workflow-Aktion **SMS senden**.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Kircheneinstellungen bearbeiten** (der Menüpunkt **E-Mail-Vorlagen** erscheint nur mit dieser Berechtigung). Personen mit der Berechtigung **Gruppenmitglieder bearbeiten** können die Seite auch direkt unter **/settings/email-templates** öffnen.

</div>

## E-Mail-Vorlagen öffnen {#accessing-email-templates}

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links) und klappen Sie **Einstellungen** auf.
2. Klicken Sie auf **E-Mail-Vorlagen**.
3. Sie sehen eine Liste vorhandener Vorlagen mit ihrem **Namen**, **Betreff**, ihrer **Kategorie** und dem Datum der **letzten Änderung**.

## Eine Vorlage erstellen {#creating-a-template}

1. Klicken Sie auf **Neue Vorlage**.
2. Geben Sie einen **Vorlagennamen** ein, unter dem sie in der Liste erscheint, und wählen Sie eine **Kategorie** (Allgemein, Veranstaltungen, Gruppen, Spenden, Willkommen oder SMS), um Ihre Vorlagen zu ordnen. Wählen Sie **SMS**, um stattdessen eine SMS-Vorlage zu erstellen (siehe unten [SMS-Vorlagen](#text-templates)).
3. Geben Sie die Betreffzeile ein.
4. Schreiben Sie den **Text** im Rich-Text-Editor. Das Textfeld ist 400 Pixel hoch.
5. Klicken Sie auf **Speichern**.

## Eigene HTML-Designs {#custom-html}

Um ein gestaltetes E-Mail-Design einzufügen (zum Beispiel eines, das mit einem anderen E-Mail-Werkzeug erstellt wurde, mit Tabellen, Bildern oder farbigen Abschnitten), klicken Sie auf die Schaltfläche **HTML Source** (das Code-Symbol am Ende der Editor-Werkzeugleiste), ersetzen Sie den Quelltext durch Ihr HTML und klicken Sie erneut auf die Schaltfläche (**Visual Editor**), um zurückzuwechseln. Die Quelltextansicht verwendet Ihre B1-Admin-Farben und ist daher auch im Dunkelmodus lesbar.

Verwendet das HTML etwas, das der visuelle Editor nicht bearbeiten kann, ohne einen Teil des Designs zu verlieren – Tabellen, Bilder, ein Stylesheet oder Hintergrundfarben und Abstände ganzer Abschnitte –, behält B1 es genau so, wie es geschrieben ist. Statt des bearbeitbaren Textes sehen Sie eine Vorschau des Designs mit dem Hinweis *This email uses custom HTML. Use HTML Source to edit it.*, und die Formatierungsschaltflächen sind ausgegraut. Nehmen Sie Änderungen in **HTML Source** vor. Seriendruckfelder funktionieren dort weiterhin: Klicken Sie in den Quelltext an die gewünschte Stelle und dann auf den Chip des Feldes.

Einfacheres HTML bleibt im visuellen Editor bearbeitbar, und Textfarben, Schriftgrößen und Schriftarten bleiben erhalten, wenn Sie eine gespeicherte Vorlage erneut öffnen. Das Dialogfeld Send Email für [das Versenden an eine Gruppe](../groups/group-members.md#emailing-group-members) behält eigene HTML-Designs ebenso bei.

## Platzhalter {#merge-fields}

Klicken Sie oberhalb des Betreffs oder des Textes auf einen Platzhalter-Chip, um ihn an der Cursorposition einzufügen. Klicken Sie dazu zuerst in den Text, an die gewünschte Stelle, und dann auf den Chip. Der Cursor bleibt an seiner Position, sodass Sie direkt hinter dem eingefügten Feld weiterschreiben können. Klicken Sie auf einen Chip für den Text, ohne vorher in den Text geklickt zu haben, wird das Feld am Ende des Textes eingefügt. Beim Versand der E-Mail wird jeder Platzhalter durch die tatsächlichen Angaben des Empfängers ersetzt:

- `{{firstName}}`, `{{lastName}}`, `{{displayName}}` -- Der Name des Empfängers
- `{{email}}` -- Die E-Mail-Adresse des Empfängers
- `{{donorNumber}}` -- Die **Spendernummer** im [Personendatensatz](../people/adding-people.md) des Empfängers, nützlich für Spendenbriefe und Dankesschreiben. Bei Personen ohne Nummer bleibt das Feld leer. **Vorschau** zeigt die Beispielnummer 1042.
- `{{churchName}}` -- Der Name Ihrer Gemeinde

:::info
`{{donorNumber}}` wird ausgefüllt, wenn eine Vorlage durch die Workflow-Aktion [E-Mail senden](../serving/workflows.md#sending-email) oder **SMS senden** versendet wird oder in einer SMS an eine einzelne Person aus ihrem Datensatz. In anderen E-Mails und SMS, etwa Nachrichten an eine ganze Gruppe, bleibt es leer.
:::

### Platzhalter für Spenden {#gift-merge-fields}

Diese Felder werden nur gefüllt, wenn die E-Mail von einem [Workflow](../serving/workflows.md#sending-email) versendet wird, der durch einen Auslöser **Spende · Erstellt** gestartet wurde. In jeder anderen E-Mail bleiben sie leer.

- `{{amount}}` -- Der Betrag der Spende, etwa 50,00 €
- `{{giftDate}}` -- Das Datum der Spende
- `{{fund}}` -- Der Fonds bzw. die Fonds, dem bzw. denen die Spende zugutekam
- `{{receipt}}` -- Eine Spendenübersicht: das Datum und die Zahlungsart, eine Zeile für jeden Fonds mit seinem Betrag sowie die Summe. Damit senden Sie dem Spender eine Zuwendungsbestätigung in derselben E-Mail wie Ihr Dankeschön. Das Feld wird nur für den Text angeboten, nicht für den Betreff.

## SMS-Vorlagen {#text-templates}

Eine Vorlage in der Kategorie **SMS** ist eine reine Textnachricht für SMS statt für E-Mail:

- Sie hat keinen Betreff. Der Rich-Text-Editor wird durch ein einfaches Feld **Textnachricht** ersetzt, das bis zu 1.600 Zeichen aufnimmt.
- Die Platzhalter-Chips über dem Feld fügen `{{firstName}}`, `{{lastName}}`, `{{displayName}}`, `{{donorNumber}}`, `{{churchName}}` oder die [Platzhalter für Spenden](#gift-merge-fields) an der Cursorposition ein. In einer SMS wird `{{receipt}}` zu einer einzigen Zeile, etwa *50,00 € für Allgemeiner Fonds am 8. Nov. 2026*.
- SMS-Vorlagen erscheinen in der Auswahl **Vorlage laden (optional)** des SMS-Fensters für eine [Gruppe](../groups/group-members.md#texting-group-members) oder eine einzelne Person. Wählen Sie eine aus, wird die Nachricht ausgefüllt, und Sie können sie vor dem Senden trotzdem bearbeiten.
- Sie erscheinen außerdem in der Liste **Aus einer Vorlage starten** der Workflow-Aktion [SMS senden](../serving/workflows.md#sending-a-text).
- Sie werden aus den Auswahllisten für E-Mail-Vorlagen ausgeschlossen, auch aus der Workflow-Aktion **E-Mail senden**.

Für SMS ist ein verbundener [SMS-Anbieter](./church-settings.md#texting) erforderlich. Ist Ihr Anbieter WhatsApp, gelten hier nicht die Vorlagen, die Meta genehmigt: Eine Textvorlage wird hier innerhalb Ihrer allgemeinen Ankündigung versendet, in einer Zeile und mit bis zu 900 Zeichen. Siehe [WhatsApp-Nachrichten](./whatsapp.md#sending-messages).

## Eine Vorschau der Vorlage anzeigen {#previewing-a-template}

Klicken Sie auf **Vorschau**, um zu sehen, wie Betreff und Text mit Beispieldaten für die Platzhalter aussehen, bevor Sie speichern oder versenden.

## Eine Vorlage verwenden {#using-a-template}

Gespeicherte Vorlagen können Sie auswählen, wenn Sie eine E-Mail an Personen oder eine Gruppe verfassen, und als Aktion in [Workflows](../serving/workflows.md) nutzen. Bevor Ihre Gemeinde sie versenden kann, muss das ChurchApps-Team sie einmal für Gruppen-E-Mails freigeben. Siehe [Gruppen-E-Mails für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church).

## Bearbeiten und Löschen {#editing-and-deleting}

Klicken Sie in der Zeile einer Vorlage auf **Bearbeiten**, um sie zu aktualisieren, oder auf **Löschen**, um sie dauerhaft zu entfernen. B1 bittet Sie vor dem Löschen um eine Bestätigung.

## Nächste Schritte {#next-steps}

- [Workflows](../serving/workflows.md) -- eine Vorlagen-E-Mail anhand von Regeln automatisch auslösen

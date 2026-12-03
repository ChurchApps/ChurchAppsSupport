---
title: "Formularzugriff & Berechtigungen"
description: "Verstehen Sie, wer jedes Formular in B1 Admin erstellen, verwalten, ausfüllen und lesen kann: gemeindeweite Formularberechtigungen, Formularmitglieder, Zugriff Öffentlich und Eingeschränkt, Verfügbarkeitszeiträume und Leitende verknüpfter Gruppen."
---

# Formularzugriff & Berechtigungen

<div class="article-intro">

Der Zugriff auf Formulare funktioniert auf zwei Ebenen. Gemeindeweite Berechtigungen einer Rolle entscheiden, wer die Seite Formulare öffnen und Formulare allgemein verwalten darf, während jedes eigenständige Formular außerdem eigene **Formularmitglieder** mit den Zugriffsstufen **Administrator** oder **Nur Anzeigen** für genau dieses Formular haben kann. Darüber hinaus bestimmen der **Formularzugriff** und die Verfügbarkeitszeiträume eines Formulars, wer es ausfüllen kann. Diese Seite fasst die Regeln zusammen, damit Sie jeder Person genau den Zugriff geben, den sie braucht.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Berechtigungen werden Rollen unter **Einstellungen > Rollen** zugewiesen. Siehe [Berechtigungen konfigurieren](../settings/roles-permissions.md#configuring-permissions).
- Der Zugriff pro Formular wird auf dem Reiter **Formularmitglieder** eines eigenständigen Formulars festgelegt. Siehe [Formularmitglieder verwalten](./creating-forms.md#managing-form-members).

</div>

## Gemeindeweite Berechtigungen

Zwei Berechtigungen im Abschnitt **Formulare und Pläne** einer Rolle steuern Formulare für die gesamte Gemeinde:

- **Formularadministration** -- Volle Kontrolle über jedes Formular, Personenformulare wie eigenständige gleichermaßen: erstellen, Einstellungen bearbeiten, Fragen aufbauen, Formularmitglieder verwalten, Einsendungen lesen und exportieren, duplizieren, archivieren, wiederherstellen und löschen. Formularadministratoren sehen außerdem alle archivierten Formulare und den Bereich **Verknüpfte Formulare** auf der [Seite einer Gruppe](../groups/group-page.md#linked-forms).
- **Formulare bearbeiten** -- Volle Kontrolle über **Personenformulare** (die aus dem Datensatz einer Person ausgefüllt werden) sowie die Möglichkeit, neue Formulare hinzuzufügen. Bei eigenständigen Formularen sehen Personen mit **Formulare bearbeiten** nur die Formulare, denen sie als [Formularmitglied](#per-form-members) hinzugefügt wurden; andere eigenständige Formulare erscheinen nicht in ihrer Liste.

Um die Seite Formulare überhaupt zu öffnen, braucht eine Person eine dieser beiden Berechtigungen. Wer keine hat, sieht statt der Liste eine Berechtigungsmeldung, selbst wenn er Mitglied eines Formulars ist.

:::tip
Wenn Sie einen Mitarbeiter oder Freiwilligen als Formularmitglied hinzufügen, geben Sie seiner Rolle außerdem **Formulare bearbeiten**, damit die Person die Seite Formulare erreicht und das Formular findet. Ohne diese Berechtigung kann sie das Formular nur über seinen direkten Link öffnen.
:::

## Formularmitglieder pro Formular {#per-form-members}

Eigenständige Formulare haben einen Reiter **Formularmitglieder**, auf dem Sie einzelnen Personen Zugriff auf genau dieses eine Formular geben. Jedes Mitglied hat eine von zwei Rollen:

- **Administrator** -- Kann alles, was eine Formularadministration für dieses Formular kann: seine Einstellungen bearbeiten (**Formular bearbeiten**), Fragen hinzufügen und umsortieren, seine Mitglieder verwalten, Einsendungen lesen, exportieren und drucken sowie es duplizieren oder archivieren.
- **Nur Anzeigen** -- Kann die Einsendungen des Formulars auf dem Reiter **Formulareinsendungen** lesen, exportieren und drucken, sonst nichts. Neue Mitglieder beginnen als **Nur Anzeigen**.

Jedes Mitglied hat außerdem einen Schalter **E-Mail-Benachrichtigung**. Ist er eingeschaltet, erhält die Person bei jeder Einsendung des Formulars eine E-Mail, praktisch für eine Besucherkarte oder ein Gebetsanliegen.

Personenformulare haben keinen Reiter **Formularmitglieder**; der Zugriff darauf ergibt sich ausschließlich aus den gemeindeweiten Berechtigungen oben.

## Was jede Person sieht {#what-each-person-sees}

Die Seite eines Formulars zeigt je nach Art Ihres Zugriffs bis zu drei Reiter:

| Reiter oder Aktion | Formularadministration | Formulare bearbeiten (Personenformulare) | Formularmitglied: Administrator | Formularmitglied: Nur Anzeigen |
|---------------|------------|---------------------------|--------------------|------------------------|
| Reiter **Fragen** | Ja | Ja | Ja | Nein |
| Reiter **Formularmitglieder** (nur eigenständig) | Ja | -- | Ja | Nein |
| Reiter **Formulareinsendungen** | Ja | Nein (Antworten einer Person stattdessen aus ihrem Datensatz lesen) | Ja | Ja |
| **Formular bearbeiten**-Einstellungen, **Bearbeiten**, **Duplizieren**, **Archivieren**, **Wiederherstellen** | Ja | Ja | Ja | Nein |
| Ein leeres Formular **drucken** und den **QR-Code** anzeigen | Ja | Ja | Ja | Ja |

Ist nur ein Reiter verfügbar, wird die Reiterleiste ausgeblendet, und dieser Reiter wird allein angezeigt. Die Aktionen in der Liste finden Sie unter [Die Seite Formulare](./index.md#the-forms-page), die Einsendungen unter [Einsendungen verwalten](./managing-submissions.md).

:::info
Wer **Formulare bearbeiten**, aber nicht **Formularadministration** hat, erhält bei Personenformularen keinen Reiter **Formulareinsendungen**. Die Antworten jeder Person liest er stattdessen im Abschnitt **Formulare** des jeweiligen Personendatensatzes. Siehe [Mit Formularen arbeiten](../people/adding-people.md#working-with-forms).
:::

## Leitende einer verknüpften Gruppe

Wird ein eigenständiges Formular [mit einer Gruppe verknüpft](./creating-forms.md#linking-a-form-to-a-group), können die Leitenden der Gruppe dessen Einsendungen auf der Seite der Gruppe in B1.church lesen und drucken, ohne Formularmitglieder zu sein oder eine Formularberechtigung zu haben. Im B1 Admin sehen sie das Formular im Bereich **Verknüpfte Formulare** der Gruppe, können es aber nicht öffnen oder ändern, sofern sie nicht außerdem eine der oben genannten Berechtigungen haben. Leitende können ein verknüpftes Formular nie bearbeiten; um einer Leitung die Verwaltung des Formulars selbst zu ermöglichen, fügen Sie sie als Formularmitglied mit der Rolle **Administrator** hinzu.

## Wer ein Formular ausfüllen kann {#who-can-fill-in-a-form}

Welche Personen ein Formular absenden können, ist eine andere Frage als die, wer es verwaltet:

- **Personenformulare** werden von Mitarbeitenden im B1 Admin aus dem Datensatz einer Person ausgefüllt. Sie haben keinen öffentlichen Link.
- **Eigenständige Formulare** haben eine öffentliche URL. Ihre Einstellung **Formularzugriff** bestimmt, wer sie öffnen kann:
  - **Öffentlich** -- Jeder mit dem Link, angemeldet oder nicht. Personen, die bei einem öffentlichen Formular ohne Anmeldung bezahlen, müssen die Prüfung **Ich bin kein Roboter** bestehen.
  - **Eingeschränkt** -- Die Person muss sich zuerst auf der B1.church-Website Ihrer Gemeinde anmelden. Angemeldete Mitglieder Ihrer Gemeinde können absenden; ebenso jeder, der das Formular verwalten darf.
- **Zeitraum der Formularverfügbarkeit festlegen** -- Mit **Ja** sowie einem **Startdatum der Verfügbarkeit** und einem **Enddatum der Verfügbarkeit** nimmt das Formular nur zwischen diesen Daten Einsendungen an (das Enddatum zählt vollständig). Außerhalb davon ist es geschlossen: Die öffentliche Seite nimmt keine Einsendungen an, und die Gruppenseite zeigt das Formular als **Geschlossen** an. Wer das Formular verwalten darf, kann es auch während es geschlossen ist absenden, etwa um eine verspätete Papieranmeldung zu erfassen. Archivierte Formulare verschwinden von den Gruppenseiten.
- Formulare, die auf Ihrer Website mit dem Element **Formular** eingebettet sind, folgen denselben Zugriffs- und Verfügbarkeitsregeln wie die öffentliche URL.

Wo diese Einstellungen zu finden sind, steht unter [Formulareigenschaften konfigurieren](./creating-forms.md#configuring-form-properties).

## Verwandte Artikel

- [Formulare erstellen](./creating-forms.md) -- Formulare aufbauen, mit Gruppen verknüpfen und Formularmitglieder verwalten
- [Einsendungen verwalten](./managing-submissions.md) -- Antworten lesen, exportieren und neu zuweisen
- [Rollen & Berechtigungen](../settings/roles-permissions.md) -- **Formularadministration** und **Formulare bearbeiten** an Rollen vergeben

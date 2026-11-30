---
title: "Kampagnen & Zusagen"
description: "Erstellen Sie in B1 Admin Spendenkampagnen, erfassen Sie Zusagen von Mitgliedern und verfolgen Sie den Fortschritt zu einem Ziel im Abgleich mit den tatsächlichen Spenden für jeden Fonds."
---

# Kampagnen & Zusagen

<div class="article-intro">

Mit Kampagnen führen Sie eine Spendenaktion auf ein bestimmtes Ziel hin durch – einen Baufonds, eine Missionsreise, ein Sonderprojekt – und verfolgen Zusagen von Mitgliedern zusammen mit den tatsächlichen Spenden, damit Sie Ihren Fortschritt in Echtzeit sehen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie Ihre [Spendenfonds](./funds.md) ein – jede Kampagne ist einem Fonds zugeordnet
- Sie benötigen die Berechtigung **Spendenübersichten anzeigen**, um Kampagnen zu sehen, und **Spenden bearbeiten**, um Kampagnen und Zusagen hinzuzufügen oder zu ändern

</div>

## Kampagnen öffnen {#opening-campaigns}

Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Spenden** auf und klicken Sie auf **Kampagnen**. Sie sehen eine Tabelle aller Kampagnen mit ihrem Fonds, den Daten, dem Zielbetrag, der insgesamt zugesagten Summe und dem bisher insgesamt gespendeten Betrag. Eine Zusammenfassungszeile über der Tabelle zeigt die Anzahl der Kampagnen sowie die zusammengefassten Zusagen und Spenden.

## Eine Kampagne erstellen {#creating-a-campaign}

1. Klicken Sie oben auf der Seite auf **Kampagne hinzufügen**.
2. Füllen Sie die Angaben zur Kampagne aus:
   - **Name** *(erforderlich)* – der Anzeigename für diese Kampagne (zum Beispiel „Baufonds 2026“).
   - **Fonds** *(erforderlich)* – der Spendenfonds, dem diese Kampagne zugeordnet ist.
   - **Zielbetrag** *(optional)* – der Zielbetrag für die Kampagne. Ohne Ziel zeigt die Kampagne keinen Fortschrittsbalken.
   - **Startdatum** *(erforderlich, beginnt heute)* und **Enddatum** *(optional)* – der Zeitraum der Spendenaktion. Ohne Enddatum wird die Kampagne als **Laufend** angezeigt.
   - **Beschreibung** – eine kurze Beschreibung der Kampagne.
   - **Fortschritt auf der Gebeseite anzeigen** – zeigt die Kampagne auf Ihrer B1.church-Gebeseite mit dem bisher gegebenen Betrag (und dem Ziel, falls vorhanden) sowie dem zugesagten Betrag.
   - **Spendenden Zusagen erlauben** – fügt der Kampagne auf der Gebeseite für angemeldete Mitglieder eine Schaltfläche **Zusage machen** hinzu. Ein Mitglied gibt einen **Zusagebetrag** ein und kann später zurückkommen, um **Zusage aktualisieren** zu wählen. Seine Zusage erscheint dann hier wie eine von Ihnen erfasste, und die Gebeseite zeigt ihm „Sie haben zugesagt ... · ... gegeben“ mit seinem Status.
3. Klicken Sie auf **Speichern**. Fehlt der Name, der Fonds oder das Startdatum, zeigt das Formular an, was ergänzt werden muss.

## Den Fortschritt verfolgen {#tracking-progress}

Jede Kampagnenzeile zeigt:

- **Ziel** – Ihr angestrebter Betrag
- **Zugesagt** – die Gesamtsumme, die Mitglieder zu geben zugesagt haben
- **Gegeben** – der Gesamtbetrag, der während des Zeitraums der Kampagne tatsächlich dem Fonds dieser Kampagne gespendet wurde: abgeschlossene Gaben (keine erstatteten, fehlgeschlagenen oder ausstehenden) mit einem Datum vom **Startdatum** bis einschließlich zum **Enddatum** oder, bei einer laufenden Kampagne, ab dem Startdatum. Gaben an den Fonds, die vor Beginn der Kampagne eingingen, werden nicht mitgezählt, sodass Sie eine neue Kampagne auf einem bestehenden Fonds durchführen können
- **Fortschritt** – ein Balken und ein Prozentwert (höchstens 100 %), der zeigt, wie weit Sie auf Ihr Ziel zugekommen sind

Klicken Sie auf den Namen einer Kampagne, um die Detailansicht zu öffnen. Sie zeigt den Prozentsatz des erreichten Ziels und listet die einzelnen Zusagen mit dem zugesagten und dem gegebenen Betrag jedes Spendenden sowie einem Status auf:

- **Nicht begonnen** – zugesagt, noch nichts gegeben
- **In Bearbeitung** – etwas gegeben, aber weniger als die Zusage
- **Erfüllt** – genau den zugesagten Betrag gegeben
- **Über Zusage hinaus** – mehr als die Zusage gegeben
- **Ohne Zusage** – hat während der Kampagne an den Fonds gegeben, ohne eine Zusage zu machen (eine anonyme Gabe wird als **Anonym** angezeigt)

Hat jemand mehrere Zusagen für dieselbe Kampagne, erscheint er einmal mit den addierten Zusagen. Spendende sind nach Nachname, dann nach Vorname sortiert; klicken Sie auf eine Spaltenüberschrift, um stattdessen nach dieser Spalte zu sortieren. Klicken Sie oben in der Detailansicht auf **Exportieren**, um die Liste der Zusagen als CSV mit den Spalten Spender, Zugesagt, Gegeben und Status herunterzuladen.

## Zusagen hinzufügen {#adding-pledges}

Zusagen sind Verpflichtungen von Mitgliedern, zu einer Kampagne zu geben. So erfassen Sie eine Zusage:

1. Öffnen Sie eine Kampagne.
2. Klicken Sie oben auf der Seite auf **Zusage hinzufügen**.
3. Suchen Sie die **Person**, die die Zusage macht, und fügen Sie sie hinzu.
4. Geben Sie den **Zusagebetrag** ein. Er muss größer als null sein.
5. Klicken Sie auf **Speichern**.

Zusagen erscheinen in der Detailansicht der Kampagne und tragen zur Summe **Zugesagt** in der Kampagnenliste bei. Um einen Zusagebetrag zu ändern, klicken Sie in ihrer Zeile auf **Bearbeiten**; um die Zusage zu entfernen, klicken Sie auf **Bearbeiten** und dann auf **Löschen**.

:::tip
Zusagen sind getrennt von tatsächlichen Spenden. Eine Zusage erfasst eine Verpflichtung; eine Spende erfasst die tatsächliche Gabe. Beides wird bei der Kampagne angezeigt, damit Sie sehen, wie gut Zusagen eingelöst werden.
:::

## Zusagen auf Spendenbescheinigungen

Die Kampagnenaktivität eines Spenders wird auf seiner [Spendenbescheinigung](giving-statements.md#whats-on-a-statement) ausgedruckt. Hat ein Spender eine Zusage gemacht oder während der Kampagne an deren Fonds gegeben, enthält die Bescheinigung eine Tabelle **Fortschritt der Zusagen**, die jede **Kampagne** mit dem **zugesagten** Betrag, dem **gegebenen** Betrag und dem **Status** aus der Liste oben auflistet. Sie erscheint bei **Alle drucken**, bei der einzelnen Bescheinigung aus einem Personendatensatz und bei den Bescheinigungen, die Mitglieder selbst drucken. Spender ohne Kampagnenaktivität sehen keine solche Tabelle.

## Eine Kampagne bearbeiten oder löschen {#editing-or-deleting-a-campaign}

Klicken Sie in einer beliebigen Kampagnenzeile auf **Bearbeiten** (oder oben in der Detailansicht der Kampagne auf **Kampagne bearbeiten**), um ihre Angaben zu aktualisieren. Im Bearbeitungsformular entfernen Sie mit **Löschen** die Kampagne und ihre Zusagen dauerhaft; danach kehren Sie zur Kampagnenliste zurück. Das Löschen einer Kampagne entfernt keine Spenden, die ihrem Fonds zugeordnet wurden.

## Verwandte Artikel {#related-articles}

- [Spenden erfassen](./recording-donations.md) — die tatsächlichen Gaben erfassen, mit denen Zusagen eingelöst werden
- [Fonds](./funds.md) — den Fonds einrichten, der einer Kampagne zugeordnet wird
- [Spendenberichte](./donation-reports.md) — Berichte zu Spenden nach Fonds
- [Spendenbescheinigungen](./giving-statements.md) — wo der Fortschritt der Zusagen für jeden Spender gedruckt wird

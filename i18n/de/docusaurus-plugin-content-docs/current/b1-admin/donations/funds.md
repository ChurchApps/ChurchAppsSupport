---
title: "Fonds verwalten"
description: "Erstellen und organisieren Sie Spendenfonds in B1 Admin, legen Sie den Status der Steuerabzugsfähigkeit und die Sichtbarkeit für Spendende fest und prüfen Sie Fondssummen und Gabenverlauf für Berichte."
---

# Fonds verwalten

<div class="article-intro">

Mit Fonds ordnen Sie Spenden nach ihrem Zweck, sodass Sie nachverfolgen können, wie viel Ihre Kirche für jeden Bereich des Dienstes erhält. Übliche Fonds sind der Allgemeine Fonds, der Baufonds, Mission und Jugendarbeit, Sie können aber so viele erstellen, wie Sie brauchen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen die Berechtigung **Spendenübersichten anzeigen**, um die Seite Fonds zu öffnen, **Spenden anzeigen**, um die Detailseite eines Fonds oder seinen **Gebe-Link** zu öffnen, und **Spenden bearbeiten**, um Fonds hinzuzufügen, zu bearbeiten oder zu löschen (siehe [Wer was sehen kann](index.md#who-can-see-what))
- Entscheiden Sie, welche Gebekategorien Ihre Kirche braucht und ob jede davon steuerlich absetzbar sein soll

</div>

## Die Seite Fonds {#the-funds-page}

Navigieren Sie zu **Spenden > Fonds**, um eine Liste aller Ihrer Fonds zu sehen. Jede Zeile zeigt den Namen des Fonds und seinen **Steuerstatus** (steuerlich absetzbar oder nicht absetzbar). Dieser bestimmt, ob Spenden an diesen Fonds in den Jahresbescheinigungen [Spendenbescheinigungen](giving-statements.md) erscheinen.

## Einen neuen Fonds erstellen {#creating-a-new-fund}

1. Klicken Sie oben auf der Seite auf **Fonds hinzufügen**.
2. Geben Sie einen Namen für den Fonds ein (z. B. „Baufonds“).
3. Geben Sie optional eine **Beschreibung** ein (bis zu 500 Zeichen; ein Zähler unter dem Feld zeigt, wie viele Sie verwendet haben), etwa wofür der Fonds bestimmt ist. Spendende sehen sie unter dem Fonds im Gabenformular.
4. Aktivieren Sie das Kästchen **Steuerlich absetzbar**, wenn Spenden an diesen Fonds in den Spendenbescheinigungen aufgeführt werden sollen. Der Hinweis unter dem Feld passt sich an: „Erfasst Spenden.“, wenn das Kästchen aktiviert ist, bzw. „Erfasst Transaktionen, die keine Spenden sind, etwa Camp-Anmeldungen, T-Shirts, Veranstaltungstickets usw.“, wenn nicht. Gaben an nicht absetzbare Fonds werden trotzdem in der Spendenhistorie der Person auf ihrem Personendatensatz aufgeführt, und eine Einmalquittung dafür lässt die Formulierung „keine Waren oder Dienstleistungen“ weg.
5. Lassen Sie **Für Spendende sichtbar** aktiviert, um den Fonds auf den öffentlichen Spendenformularen und den Formularen für Mitglieder anzuzeigen, oder deaktivieren Sie es, um den Fonds vor Spendenden zu verbergen, ihn aber weiterhin für manuell erfasste Spenden zu verwenden.
6. Klicken Sie auf **Speichern**.

Der neue Fonds erscheint sofort in Ihrer Liste und ist beim Erfassen von Spenden verfügbar.

## Fonds bearbeiten und löschen {#editing-and-deleting-funds}

- Um einen Fonds zu bearbeiten, klicken Sie in seiner Zeile auf **Bearbeiten**. Sie können den Namen oder die **Beschreibung** ändern, die Einstellung für steuerliche Absetzbarkeit umschalten oder **Für Spendende sichtbar** umschalten, um den Fonds in den Spendenformularen ein- oder auszublenden.
- Um einen Fonds zu löschen, öffnen Sie das Bearbeitungsformular, klicken Sie auf **Löschen** und bestätigen Sie.
- Um einen Link zu teilen, der Ihre Gebeseite mit diesem bereits ausgewählten Fonds öffnet, klicken Sie in seiner Zeile auf **Gebe-Link** (siehe [Links mit voreingestelltem Fonds und Betrag](online-giving-setup.md#links-with-a-preset-fund-and-amount)).
- Um einen Link zur Gebeseite selbst zu teilen, ohne dass ein Fonds ausgewählt ist, klicken Sie oben auf der Seite auf **Gebeseiten-Link**. Beide Dialoge zeigen einen QR-Code und die Option **Als wiederkehrende Gabe beginnen**.

## Fondsbeschreibungen im Gabenformular {#fund-descriptions-on-the-giving-form}

Wenn eine spendende Person im öffentlichen Gabenformular oder im Formular für Mitglieder einen Fonds auswählt, erscheint die **Beschreibung** des Fonds in kleinerer Schrift darunter. Sie wird auch angezeigt, wenn eine spendende Person den Gebe-Link eines Fonds öffnet. Verwenden Sie sie, um zu erklären, wofür der Fonds bestimmt ist, zum Beispiel „Finanziert die Stipendien für das Sommerlager der Jugend.“ Die Beschreibung ist reiner Text, Links und Formatierungen werden also so angezeigt, wie sie eingegeben wurden. Lassen Sie das Feld leer, erscheint nichts Zusätzliches.

:::warning
Das Löschen eines Fonds entfernt nicht die Spenden, die ihm zuvor zugeordnet wurden. Diese Spendendatensätze bleiben im System erhalten, der Fonds steht aber nicht mehr für neue Spenden zur Verfügung.
:::

:::info
Fonds, die für Spendende verborgen sind, zeigen in dieser Liste neben ihrem Namen ein Abzeichen **Verborgen**. Verborgene Fonds funktionieren weiterhin für Spenden, die manuell in B1 Admin erfasst werden – sie erscheinen nur nicht als Auswahlmöglichkeit auf den öffentlichen Spendenformularen oder den Formularen für Mitglieder. Ein verborgener Fonds nimmt online über seinen eigenen **Gebe-Link** weiterhin Gaben an, sodass Sie eine stille Spendenaktion durchführen können, indem Sie den Link oder QR-Code an einen kleineren Kreis weitergeben, ohne den Fonds für alle aufzulisten.
:::

## Fonddetails ansehen {#viewing-fund-details}

Klicken Sie auf einen **Fondsnamen**, um seine Detailseite zu öffnen (der Name ist nur für Personen mit der Berechtigung **Spenden anzeigen** ein Link). Diese Seite zeigt:

- **Zusammenfassung** – eine Zeile unter dem Seitentitel mit der Anzahl der Gaben, der Anzahl der Spendenden und dem Gesamtbetrag für den angezeigten Zeitraum. Wurden Gaben in mehr als einer Währung getätigt, wird der Gesamtbetrag in Ihre Kirchenwährung umgerechnet und als „Zu aktuellen Wechselkursen umgerechnet“ gekennzeichnet
- **Jahresschaltflächen** – die letzten zehn Jahre; die Seite öffnet sich im laufenden Jahr, und ein Klick auf ein Jahr zeigt den Zeitraum vom 1. Januar bis zum 31. Dezember dieses Kalenderjahres
- **Datumsfilter** – legen Sie ein **Startdatum** und ein **Enddatum** fest und klicken Sie auf **Filtern**, um die Ergebnisse auf einen bestimmten Zeitraum einzugrenzen
- **Spendenverlauf** – eine Liste der Spenden an diesen Fonds mit dem **Datum**, einem Link **Stapel anzeigen**, den **Spendenden** (verknüpft mit ihrem Personendatensatz, wenn Sie Personen anzeigen dürfen, oder **Anonym**) und dem **Betrag** in der Währung, in der die Gabe getätigt wurde. Klicken Sie oberhalb der Liste auf **Exportieren**, um sie als CSV herunterzuladen

Diese Ansicht hilft, wenn Sie zu einer bestimmten Spendeninitiative berichten oder den Fortschritt zu einem Spendenziel prüfen müssen.

## Sortieren und Exportieren {#sorting-and-exporting}

- Nutzen Sie die Spaltenüberschriften, um die Fonds nach Namen zu sortieren.
- Klicken Sie oben auf der Seite auf **Exportieren**, um Ihre Fondsliste als Tabelle (CSV) herunterzuladen.

:::tip
Richten Sie Ihre Fonds ein, bevor Sie mit dem [Erfassen von Spenden](recording-donations.md) beginnen. Wenn alle Fonds vorhanden sind, werden Spenden von Anfang an richtig zugeordnet.
:::

## Nächste Schritte {#next-steps}

Sobald Ihre Fonds eingerichtet sind, können Sie sie beim [Erfassen von Spenden](recording-donations.md) in einem Stapel zuordnen. Achten Sie darauf, die passenden Fonds als steuerlich absetzbar zu markieren, bevor Sie [Spendenbescheinigungen](giving-statements.md) erstellen.

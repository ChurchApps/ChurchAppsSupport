---
title: "Anleitung: Online-Spenden einrichten"
description: "Richten Sie Online-Spenden in B1 Admin ein, indem Sie Spendenfonds anlegen, Stripe verbinden und Ihrer B1.church-Website eine Spendenseite für Mitglieder hinzufügen."
---

# Online-Spenden einrichten

<div class="article-intro">

Diese Anleitung führt Sie durch alles, was nötig ist, um in Ihrer Gemeinde Online-Spenden anzunehmen: vom Anlegen der Spendenfonds über die Verbindung mit Stripe für die Zahlungsabwicklung bis zur Weitergabe der Spendenseite an Ihre Gemeinde. Am Ende können Mitglieder über Ihre Website und die mobile App online spenden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Ein B1-Admin-Konto mit Administratorrechten -- siehe [Rollen & Berechtigungen](../people/roles-permissions.md)
- Ein Stripe-Konto (erstellen Sie kostenlos eines unter [stripe.com](https://stripe.com), falls nötig)

</div>

## Schritt 1: Spendenfonds anlegen

Fonds sind die Kategorien, für die Spender geben können. Sie benötigen mindestens einen Fonds, bevor Sie Spenden annehmen können.

Folgen Sie der Anleitung zu [Fonds](../donations/funds.md), um Ihre Spendenkategorien einzurichten:

1. Wählen Sie im [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) **Spenden > Fonds** und klicken Sie auf **Fonds hinzufügen**.
2. Legen Sie Ihre gängigsten Fonds an (z. B. „Allgemeiner Fonds“, „Bau-Fonds“, „Mission“).
3. Aktivieren Sie **Steuerlich absetzbar** bei Fonds, deren Gaben in die jährlichen Spendenbescheinigungen gehören. Lassen Sie **Für Spender sichtbar** bei Fonds aktiviert, die Spender online auswählen können sollen.
4. Fügen Sie optional jedem Fonds eine **Beschreibung** hinzu. Spender sehen sie unter dem Fonds im Spendenformular.

:::tip
Sie können jederzeit weitere Fonds hinzufügen. Beginnen Sie mit Ihren gängigsten Spendenkategorien.
:::

## Schritt 2: Stripe verbinden

Stripe übernimmt die gesamte Zahlungsabwicklung. Sie verbinden Ihr Stripe-Konto mit B1 Admin, damit Spenden auf Ihr Bankkonto fließen.

Folgen Sie der Anleitung [Online-Spenden einrichten](../donations/online-giving-setup.md), um Stripe zu verbinden:

1. Melden Sie sich im Stripe-Dashboard an und gehen Sie zu **Entwickler > API-Schlüssel**, um Ihren veröffentlichbaren Schlüssel und Ihren geheimen Schlüssel zu finden.
2. Gehen Sie in B1 Admin zu **Einstellungen**, klicken Sie im Bereich **Spenden** auf **Bearbeiten** und stellen Sie **Anbieter** auf **Stripe**.
3. Fügen Sie den veröffentlichbaren Schlüssel in **Öffentlicher Schlüssel** und den geheimen Schlüssel in **Geheimer Schlüssel** ein, prüfen Sie die **Währung** und klicken Sie auf **Speichern**.

B1 unterstützt außerdem **Kingdom Funding**, **Paystack** (für Gemeinden in Afrika) und **PawaPay** (Mobile Money in Afrika) als Spendenanbieter. Siehe [Online-Spenden einrichten](../donations/online-giving-setup.md).

:::warning
Stripe zeigt Ihren geheimen Schlüssel nur einmal an. Kopieren und speichern Sie ihn, bevor Sie das Stripe-Dashboard verlassen. Wenn Sie ihn verlieren, müssen Sie einen neuen erzeugen.
:::

## Schritt 3: Eine Spendenseite zu Ihrer Website hinzufügen

Machen Sie das Spenden einfach, indem Sie Ihrer B1-Website eine Spendenseite hinzufügen.

Folgen Sie den Anleitungen [Online-Spenden einrichten](../donations/online-giving-setup.md) und [Seiten verwalten](../website/managing-pages.md), um:

1. Ihrer B1.church-Website einen Reiter **Spende** hinzuzufügen (oder ein Element **Spende** zu einer Seite im Website-Editor).
2. Ihre Spendenadresse lautet dann: `https://ihreunterdomain.b1.church/donate`.
3. Mitglieder können ohne Anmeldung spenden (öffentliche Seite) oder sich anmelden, um gespeicherte Zahlungsmethoden und ihren Spendenverlauf zu nutzen.
4. Um Spender direkt zu einem einzelnen Fonds zu führen, klicken Sie unter **Spenden > Fonds** bei diesem Fonds auf **Spendenlink**, um einen Link (oder einen QR-Code) mit vorausgefülltem Fonds und Betrag zu kopieren. Für einen Link zur Spendenseite selbst klicken Sie oben auf der Seite Fonds auf **Link zur Spendenseite**.
5. Aktivieren Sie **Als wiederkehrende Spende beginnen** in einem der beiden Dialoge, damit das Formular auf **Wiederkehrend** öffnet, zum Beispiel für einen Aufruf „Spenden Sie monatlich“ (siehe [Links, die bei einer wiederkehrenden Spende beginnen](../donations/online-giving-setup.md#links-that-start-on-a-recurring-gift)).

## Schritt 4: Eine Testspende machen

Bevor Sie Ihrer Gemeinde Bescheid geben, prüfen Sie, ob alles funktioniert.

1. Machen Sie eine kleine Testspende, um den gesamten Ablauf zu prüfen.
2. Prüfen Sie, ob die Spende in B1 Admin unter **Spenden > Stapel** erscheint.

:::tip
Um ohne echte Abbuchungen zu prüfen, können Sie zuerst Stripes Testschlüssel speichern und sie vor der Ankündigung an Ihre Gemeinde unter **Einstellungen > Spenden** durch Ihre Live-Schlüssel ersetzen.
:::

## Schritt 5: Ihrer Gemeinde Bescheid geben

Informieren Sie Ihre Gemeinde, damit alle wissen, dass sie online spenden können.

1. Teilen Sie die Spendenadresse über Ihre Website, E-Mail-Newsletter, Gemeindebriefe und soziale Medien.
2. Mitglieder können auch über die [B1 App](../../b1-church/giving/index.md) spenden. Die Spendenfunktion ist darin bereits enthalten.

:::info
Angemeldete Mitglieder können Zahlungsmethoden speichern, wiederkehrende Spenden einrichten und ihren Spendenverlauf ansehen. Anonyme Spenden sind ebenfalls möglich, ohne Anmeldung.
:::

## Schritt 6: Laufende Verwaltung

Halten Sie Ihre Spendenunterlagen aktuell und erstellen Sie das ganze Jahr über Berichte.

1. Online-Gaben werden automatisch erfasst. Verwenden Sie [Fehlende Gaben importieren](../donations/stripe-import.md), um Transaktionen von Stripe oder Kingdom Funding nachzuholen, die nicht synchronisiert wurden. Klicken Sie auf **Vorschau**, um zu sehen, was fehlt, und dann auf **Fehlende importieren**.
2. [Spendenberichte ansehen](../donations/donation-reports.md) unter **Spenden > Übersicht**, um Trends und Summen nach Fonds zu verfolgen.
3. Prüfen Sie unter **Spenden > Fehlgeschlagene Gaben** wiederkehrende Spenden, deren Karte abgelehnt wurde. Klicken Sie auf **Erneut versuchen**, sobald der Spender seine Zahlungsmethode aktualisiert hat.
4. [Jahresspendenbescheinigungen erstellen](../donations/giving-statements.md) für die Steuerunterlagen Ihrer Spender.

:::tip
Führen Sie vor dem Abschluss jedes Monats eine Vorschau von Fehlende Gaben importieren durch, damit Ihre Unterlagen mit Ihrem Zahlungsdienst übereinstimmen. Den vollständigen Ablauf zum Jahresende finden Sie in der [Anleitung zu den Jahresberichten](./year-end-reports.md).
:::

## Sie sind fertig!

Ihre Gemeinde nimmt nun Online-Spenden an. Mitglieder können über Ihre Website, die B1 App oder jedes Gerät mit Webbrowser spenden. Alle Spenden werden automatisch in B1 Admin erfasst.

## Verwandte Artikel

- [Fonds](../donations/funds.md) -- Spendenkategorien anlegen und verwalten
- [Referenz der Spendeneinstellungen](../donations/giving-settings.md) -- jeder Anbieter, jede Gebühr und jedes Feld der Bescheinigungen, einschließlich des Schalters **Transaktionsgebühr**, der Spender verpflichtet, die Gebühren zu übernehmen
- [Fehlgeschlagene Gaben](../donations/failed-gifts.md) — was geschieht, wenn eine wiederkehrende Kartenzahlung abgelehnt wird
- [Stapel](../donations/batches.md) -- Spenden in Gruppen ordnen
- [Spenden erfassen](../donations/recording-donations.md) -- Bar- und Scheckspenden manuell eintragen
- [Fehlende Gaben importieren](../donations/stripe-import.md) -- Online-Transaktionen in B1 Admin übernehmen
- [Spendenberichte](../donations/donation-reports.md) -- Spendentrends und Summen ansehen
- [Spendenbescheinigungen](../donations/giving-statements.md) -- jährliche Steuerbescheinigungen erstellen
- [Spenden geben](../../b1-church/giving/making-donations.md) -- das Spendenerlebnis der Mitglieder auf B1.church und in der B1 App

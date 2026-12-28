---
title: "Spenden"
description: "Erfassen, ordnen und auswerten Sie Gemeindespenden in B1 Admin – von Batches, Fonds und Kampagnen bis zu Jahresbescheinigungen und Online-Gaben."
---

# Spenden

<div class="article-intro">

Der Bereich Spenden in B1 Admin bietet alles, was Sie für die Verwaltung der Gaben Ihrer Gemeinde brauchen. Von der Erfassung der wöchentlichen Kollekte bis zur Erstellung von Jahresbescheinigungen für das Finanzamt sind alle Spendenwerkzeuge an einem Ort gebündelt, damit Sie die Finanzen Ihrer Gemeinde jederzeit im Blick behalten.

</div>

## Unterbereiche

Im Bereich Spenden finden Sie folgende Seiten:

### Summary

Die Seite **Summary** bietet einen visuellen Überblick über alle Spendenaktivitäten. Sie zeigt Diagramme und gefilterte Berichte, damit Sie Spendentrends in Ihrer Gemeinde schnell erkennen. Weitere Details zur Zusammenfassung und zu den Berichtswerkzeugen finden Sie unter [Spendenberichte](donation-reports.md).

### Batches

Mit **[Batches](batches.md)** fassen Sie Spenden zusammen – zum Beispiel alle Schecks und Bargeldbeträge einer Sonntagskollekte. Jede Batch erfasst ihre Anzahl an Spenden und ihren Gesamtbetrag für einen einfachen Abgleich. Sobald eine Batch gezählt ist, kann jemand mit der Berechtigung **Edit Donations** sie schließen, sodass die zählenden Ehrenamtlichen sie nicht mehr ändern können. Ehrenamtliche mit nur der Berechtigung **Enter Donations** sehen die offenen Batches, öffnen sie und erfassen Gaben darin, ohne geschlossene Batches oder den übrigen Bereich Spenden zu sehen.

### Funds

**[Fonds](funds.md)** ordnen Ihre Spenden nach ihrem Zweck. Übliche Beispiele sind General Fund, Building Fund und Missions. Sie können jeden Fonds als steuerlich absetzbar oder nicht absetzbar kennzeichnen.

### Campaigns

**[Kampagnen](campaigns.md)** verfolgen eine Spendenaktion auf ein Ziel hin, mit Zusagen der Mitglieder neben den tatsächlichen Gaben an den Fonds der Kampagne.

### Giving Statements

Auf der Seite **[Giving Statements](giving-statements.md)** erstellen Sie Jahresbescheinigungen für Ihre Spender. Sie können einzelne CSV-Dateien herunterladen oder alle Bescheinigungen auf einmal drucken.

### Failed Gifts

**[Failed Gifts](failed-gifts.md)** listet wiederkehrende Online-Gaben auf, die der Zahlungsdienst nicht einziehen konnte, mit Spender, Betrag, Datum und der Meldung des Zahlungsdienstes sowie einer Schaltfläche **Retry**. Solange eine Gabe unbezahlt ist, erinnert B1 den Spender per E-Mail.

### Import Missing Gifts

Wenn Sie Online-Spenden über Stripe oder Kingdom Funding annehmen, können Sie mit dem Werkzeug **[Import Missing Gifts](stripe-import.md)** Gaben nachträglich übernehmen, die der Zahlungsdienst empfangen, B1 Admin aber nie erfasst hat. So befindet sich alles in einem System.

## Gaben im Datensatz einer Person

Außerhalb des Bereichs Spenden hat jeder Personendatensatz unter **People** eine Karte **Donations** mit den Gaben dieses Jahres und einer vollständigen Ansicht dahinter: jede erfasste Gabe, eine druckbare **Statement** für jedes beliebige Jahr, einen **CSV**-Export sowie Werkzeuge, um im Namen des Spenders zu geben und dessen wiederkehrende Gaben und gespeicherte Zahlungsmethoden zu verwalten. Siehe [Gaben im Datensatz einer Person](person-giving.md).

## Online-Spenden

B1 Admin ist mit **Stripe**, **Kingdom Funding**, **Paystack** und **PawaPay** (Mobile Money) verbunden, um Online-Spenden anzunehmen. Nach der Einrichtung können Mitglieder über Ihre B1.church-Website geben, und diese Spenden erscheinen automatisch in Ihren Aufzeichnungen. Den Einstieg finden Sie unter [Online-Spenden einrichten](online-giving-setup.md), und was jedes Feld unter **Settings > Giving** bewirkt, steht in der [Referenz der Spendeneinstellungen](giving-settings.md).

## Wer was sehen kann {#who-can-see-what}

Der Zugriff auf den Bereich Spenden wird durch die Berechtigungen **Donations** in [Rollen & Berechtigungen](../settings/roles-permissions.md) gesteuert:

| Seite oder Aktion | Erforderliche Berechtigung |
|----------------|-------------------|
| Dashboard **Summary**, Liste **Funds**, **Campaigns**, **Giving Statements** | **View Donation Summaries** |
| Ansicht **Lapsed Givers**, die Gaben auf der Seite Giving Statements | **View Donations** |
| Liste **Batches** | **View Donation Summaries**; **Enter Donations** allein zeigt nur offene Batches, ohne **Print** oder **Export** |
| Eine Batch öffnen und ihre Gaben sehen | **View Donations** oder **Enter Donations**, solange die Batch offen ist |
| Detailseite eines Fonds, den **Giving Link** eines Fonds, einen Beleg drucken, **Print** für alle Batches | **View Donations** |
| Batches hinzufügen und Gaben in offene Batches erfassen | **Enter Donations** (oder **Edit Donations**) |
| Batches schließen oder wieder öffnen, Batches löschen, Fonds und Kampagnen bearbeiten, Zusagen hinzufügen, erstatten, **Log a gift**, im Namen eines Spenders geben | **Edit Donations** |
| Seite **Failed Gifts** | **View Donations**; **Retry** benötigt **Edit Donations** |
| **Import Missing Gifts** | **Edit Donations**, und der Anbieter der Gemeinde muss Stripe oder Kingdom Funding sein |
| Gaben im Datensatz einer Person | **View Donations**; **Log a gift** benötigt **Edit Donations** |
| **Settings > Giving** und **Giving privacy** | **Edit Settings** |

Wer **Enter Donations**, aber nicht **View Donation Summaries** hat, sieht im Menü unter **Donations** nur **Batches** und darin nur die noch offenen Batches.

:::tip
Wenn Sie neu bei den Spenden in B1 Admin sind, beginnen Sie damit, [Ihre Fonds einzurichten](funds.md), dann [erstellen Sie Ihre erste Batch](batches.md) und [erfassen Sie Spenden](recording-donations.md) darin.
:::

## Nächste Schritte

- [Spenden erfassen](recording-donations.md) – Gaben in eine Batch eintragen
- [Gaben im Datensatz einer Person](person-giving.md) – Spendenhistorie einer Person, Bescheinigung, wiederkehrende Gaben und Zahlungsmethoden
- [Spenden-Batches](batches.md) – Spenden in Gruppen ordnen
- [Fonds verwalten](funds.md) – Spendenkategorien einrichten und verwalten
- [Kampagnen & Zusagen](campaigns.md) – Ein Spendenziel und Zusagen der Mitglieder verfolgen
- [Giving Statements](giving-statements.md) – Steuerbescheinigungen für Spender erstellen
- [Online-Spenden einrichten](online-giving-setup.md) – Stripe, Kingdom Funding, Paystack oder PawaPay verbinden
- [Referenz der Spendeneinstellungen](giving-settings.md) – jedes Feld unter Settings > Giving
- [Fehlgeschlagene Gaben](failed-gifts.md) – abgelehnte wiederkehrende Abbuchungen erneut versuchen und Spender nachfassen
- [Unterstützung mehrerer Währungen](multi-currency.md) – Gaben und Summen in mehr als einer Währung
- [Fehlende Gaben importieren](stripe-import.md) – Online-Transaktionen importieren
- [Spendenberichte](donation-reports.md) – Spendenzusammenfassungen anzeigen und filtern

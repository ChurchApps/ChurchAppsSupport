---
title: "Spenden"
description: "Erfassen, organisieren und auswerten Sie die Gaben Ihrer Kirche in B1 Admin – von Stapeln, Fonds und Kampagnen bis zu Jahresbescheinigungen und Online-Gaben."
---

# Spenden

<div class="article-intro">

Der Bereich Spenden in B1 Admin bietet alles, was Sie für die Verwaltung der Gaben Ihrer Kirche brauchen. Vom Erfassen der wöchentlichen Kollekte bis zum Erstellen der Jahressteuerbescheinigungen sind alle Werkzeuge für Spenden an einem Ort organisiert, damit Sie die Finanzen Ihrer Kirche im Blick behalten.

</div>

## Unterbereiche {#sub-sections}

Im Bereich Spenden finden Sie folgende Seiten:

### Übersicht {#summary}

Die Seite **Übersicht** bietet Ihnen einen visuellen Überblick über alle Gabenaktivitäten. Sie zeigt Diagramme und gefilterte Berichte, damit Sie Spendentrends in Ihrer Kirche schnell erkennen. Weitere Details zur Übersicht und zu den Berichtswerkzeugen finden Sie unter [Spendenberichte](donation-reports.md).

### Stapel {#batches}

**[Stapel](batches.md)** fassen Spenden zusammen – zum Beispiel alle Schecks und Bargeldbeträge einer Sonntagskollekte. Jeder Stapel erfasst seine Anzahl an Spenden und seine Gesamtsumme für eine einfache Abstimmung. Sobald ein Stapel gezählt ist, kann eine Person mit **Spenden bearbeiten** ihn schließen, sodass Zählhelfende ihn nicht mehr ändern können. Ehrenamtliche mit nur der Berechtigung **Spenden erfassen** sehen die offenen Stapel, öffnen sie und tragen Gaben darin ein, ohne geschlossene Stapel oder den übrigen Bereich Spenden zu sehen.

### Fonds {#funds}

**[Fonds](funds.md)** ordnen Ihre Spenden nach ihrem Zweck. Übliche Beispiele sind der Allgemeine Fonds, der Baufonds und Mission. Sie können jeden Fonds als steuerlich absetzbar oder nicht absetzbar markieren.

### Kampagnen {#campaigns}

**[Kampagnen](campaigns.md)** verfolgen eine Spendenaktion auf ein Ziel hin, mit Zusagen der Mitglieder neben den tatsächlichen Gaben an den Fonds der Kampagne.

### Spendenbescheinigungen {#giving-statements}

Die Seite **[Spendenbescheinigungen](giving-statements.md)** erstellt Jahresbescheinigungen für Ihre Spendenden. Sie können einzelne CSV-Dateien herunterladen oder alle Bescheinigungen auf einmal drucken.

### Fehlgeschlagene Gaben {#failed-gifts}

**[Fehlgeschlagene Gaben](failed-gifts.md)** listet wiederkehrende Online-Gaben auf, die das Zahlungsgateway nicht einziehen konnte, mit dem Spendenden, dem Betrag, dem Datum und der Meldung des Gateways sowie einer Schaltfläche **Erneut versuchen**. B1 erinnert den Spendenden per E-Mail, solange die Gabe unbezahlt ist.

### Stripe-Import {#stripe-import}

Wenn Sie Online-Spenden über Stripe annehmen, können Sie mit dem Werkzeug **[Stripe-Import](stripe-import.md)** diese Transaktionen in B1 Admin übernehmen, sodass alles in einem System liegt.

## Spenden im Datensatz einer Person {#giving-on-a-persons-record}

Außerhalb des Bereichs Spenden hat jeder Personendatensatz unter **Personen** eine Karte **Spenden** mit den Gaben dieses Jahres und dahinter eine vollständige Gabenansicht: jede erfasste Gabe, eine druckbare **Bescheinigung** für ein beliebiges Jahr, einen **CSV**-Export sowie Werkzeuge, um im Namen der spendenden Person zu geben und deren wiederkehrende Gaben und gespeicherte Zahlungsmethoden zu verwalten. Siehe [Spenden im Datensatz einer Person](person-giving.md).

## Online-Gaben {#online-giving}

B1 Admin ist für die Annahme von Online-Spenden mit **Stripe**, **Kingdom Funding** und **Paystack** verbunden. Nach der Einrichtung können Mitglieder über Ihre B1.church-Seite geben, und diese Spenden erscheinen automatisch in Ihren Unterlagen. Den Einstieg finden Sie unter [Einrichtung der Online-Spenden](online-giving-setup.md), und das [Referenzhandbuch der Gabeneinstellungen](giving-settings.md) erklärt, was jedes Feld unter **Einstellungen > Gaben** bewirkt.

## Wer sieht was {#who-can-see-what}

Der Zugriff auf den Bereich Spenden wird über die Berechtigungen **Spenden** in [Rollen & Berechtigungen](../settings/roles-permissions.md) gesteuert:

| Seite oder Aktion | Benötigte Berechtigung |
|----------------|-------------------|
| Dashboard **Übersicht**, Liste **Fonds**, **Kampagnen**, **Spendenbescheinigungen** | **Spendenübersichten anzeigen** |
| Ansicht **Inaktive Spendende**, die Gaben auf der Seite Spendenbescheinigungen | **Spenden anzeigen** |
| Liste **Stapel** | **Spendenübersichten anzeigen**; **Spenden erfassen** allein sieht nur die offenen Stapel, ohne **Drucken** oder **Exportieren** |
| Einen Stapel öffnen und seine Gaben sehen | **Spenden anzeigen**, oder **Spenden erfassen** für einen offenen Stapel |
| Die Detailseite eines Fonds, den **Gabenlink** eines Fonds, eine Quittung drucken, **Alle Stapel drucken** | **Spenden anzeigen** |
| Stapel anlegen und Gaben in offene Stapel eintragen | **Spenden erfassen** (oder **Spenden bearbeiten**) |
| Stapel schließen oder wieder öffnen, Stapel löschen, Fonds und Kampagnen bearbeiten, Zusagen hinzufügen, erstatten, **Gabe erfassen**, im Namen einer spendenden Person geben | **Spenden bearbeiten** |
| Seite **Fehlgeschlagene Gaben** | **Spenden anzeigen**; **Erneut versuchen** benötigt **Spenden bearbeiten** |
| **Stripe-Import** | **Spenden bearbeiten**, und der Anbieter der Kirche muss Stripe sein |
| Gaben im Datensatz einer Person | **Spenden anzeigen**; **Gabe erfassen** benötigt **Spenden bearbeiten** |
| **Einstellungen > Gaben** und **Datenschutz bei Gaben** | **Einstellungen bearbeiten** |

Wer **Spenden erfassen**, aber nicht **Spendenübersichten anzeigen** hat, sieht im Menü unter **Spenden** nur **Stapel**, und darin nur die Stapel, die noch offen sind.

:::tip
Wenn Sie in B1 Admin neu bei Spenden sind, beginnen Sie mit der [Einrichtung Ihrer Fonds](funds.md), legen Sie dann Ihren [ersten Stapel an](batches.md) und [erfassen Sie Spenden](recording-donations.md) darin.
:::

## Nächste Schritte {#next-steps}

- [Spenden erfassen](recording-donations.md) – Spenden in einen Stapel eintragen
- [Spendenstapel](batches.md) – Spenden in Gruppen organisieren
- [Fonds verwalten](funds.md) – Gebekategorien einrichten und verwalten
- [Spenden im Datensatz einer Person](person-giving.md) – Spendenverlauf, Bescheinigung, wiederkehrende Gaben und Zahlungsmethoden einer Person
- [Kampagnen & Zusagen](campaigns.md) – ein Spendenziel und die Zusagen der Mitglieder verfolgen
- [Spendenbescheinigungen](giving-statements.md) – Steuerbescheinigungen für Spendende erstellen
- [Einrichtung der Online-Spenden](online-giving-setup.md) – Stripe, Kingdom Funding oder Paystack verbinden
- [Referenz der Gabeneinstellungen](giving-settings.md) – jedes Feld unter Einstellungen > Gaben
- [Fehlgeschlagene wiederkehrende Gaben](failed-gifts.md) – abgelehnte wiederkehrende Belastungen erneut versuchen und Spendende nachverfolgen
- [Mehrwährungsunterstützung](multi-currency.md) – Gaben und Summen in mehr als einer Währung
- [Stripe-Import](stripe-import.md) – Online-Transaktionen importieren
- [Spendenberichte](donation-reports.md) – Spendenübersichten ansehen und filtern

---
title: "Kioskanzeige, Ruhebildschirm und Sprache"
sidebar_label: "Anzeige & Sprache"
description: "Wie B1 Checkin das Logo, die Farben, das Hintergrundbild und den Ruhebildschirm Ihrer Gemeinde anzeigt und welche Sprachen der Kiosk darstellt."
---

# Kioskanzeige, Ruhebildschirm und Sprache

<div class="article-intro">

B1 Church Checkin übernimmt das Erscheinungsbild Ihrer Gemeinde automatisch: das Logo in der Kopfzeile, die Farben der App, ein optionales Hintergrundbild und einen Ruhebildschirm, der läuft, solange niemand das Tablet benutzt. Diese Einstellungen nehmen Sie einmal im B1 Admin vor, und sie gelten für jeden Kiosk. Die Sprache des Kiosks richtet sich nach der Spracheinstellung des Tablets.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Melden Sie sich](./logging-in.md) am Kiosk an und wählen Sie Ihre Gemeinde aus
- Das Erscheinungsbild legt ein Gemeindeadministrator im B1 Admin fest – siehe [Das Erscheinungsbild des Kiosks anpassen](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance)

</div>

## Logo der Gemeinde

Sobald eine Gemeinde ausgewählt ist, zeigt die Kopfzeile auf jedem Bildschirm das **helle Logo** aus den Gemeindeeinstellungen im B1 Admin. Wurde kein Logo hochgeladen, wird stattdessen das Logo von B1 Church Checkin gezeigt. Dasselbe Logo erscheint auf dem [Ruhebildschirm](#idle-screen) und in der Gemeindeliste, wenn Sie [eine Gemeinde auswählen](./logging-in.md#selecting-your-church).

Das Logo ist außerdem die verborgene Tür zu den [Administratoreinstellungen](./admin-settings.md): Tippen Sie siebenmal schnell darauf.

## Farben {#colors}

Der Kiosk verwendet die Farben des **Hellmodus** des App-Designs Ihrer Gemeinde, das Sie im B1 Admin unter **Mobil > App-Design** festlegen (siehe [App-Design](../../b1-admin/settings/mobile-app.md#app-theme)):

- Die **Primärfarbe** füllt die Kopfzeile und die wichtigsten Schaltflächen, etwa **Einchecken** und **Suchen**.
- Die **Sekundärfarbe** dient als Akzent.
- Die **Kontrastfarbe** der Primärfarbe dient für den Text auf diesen Schaltflächen.

Hat die Gemeinde kein App-Design festgelegt, verwendet der Kiosk sein Standardblau.

## Hintergrundbild

Hat ein Administrator ein **Hintergrundbild** für den Kiosk hochgeladen, erscheint es hinter jedem Kiosk-Bildschirm, abgeschwächt durch eine helle Überlagerung, damit Text und Schaltflächen lesbar bleiben. Entfernen Sie das Bild im B1 Admin, um zum schlichten Hintergrund zurückzukehren.

## Ruhebildschirm {#idle-screen}

Der Ruhebildschirm ist ein Bildschirmschoner, der auf dem [Suchbildschirm](../check-in/looking-up-members.md) läuft, wenn der Kiosk unberührt bleibt.

- Er läuft nur, wenn ein Administrator **Ruhebildschirm aktivieren** eingeschaltet und mindestens eine Folie mit einem Bild hinzugefügt hat. Ohne Folien passiert nichts, egal wie lange der Kiosk ungenutzt bleibt.
- Nach der eingestellten **Zeitüberschreitung (Sekunden)** ohne Berührung am Suchbildschirm (120 Sekunden, wenn keine eingestellt ist) blenden die Folien vollbildschirmfüllend ein und zoomen langsam. Jede Folie wird für ihre eigene **Dauer (s)** gezeigt (10 Sekunden, wenn keine eingestellt ist), in der im B1 Admin festgelegten Reihenfolge, und die Vorführung wiederholt sich.
- Das Logo der Gemeinde und ein pulsierender Hinweis **Zum Einchecken tippen** erscheinen unten.
- Tippen Sie irgendwo, um die Folien zu schließen und zum Suchbildschirm zurückzukehren.

Der Ruhebildschirm erscheint auf anderen Bildschirmen nicht. Stattdessen schützt der Kiosk eine Familie, die mitten im Check-in weggeht, mit einem Datenschutz-Timeout. Siehe unten [Einen unvollständigen Check-in verwerfen](#clearing-an-unfinished-check-in). Das [Formular zur Gastregistrierung](../check-in/looking-up-members.md#registering-as-a-guest) ist die Ausnahme: Es schließt sich selbst nach 2 Minuten ohne Eingabe oder Berührung.

:::tip
Nutzen Sie den Ruhebildschirm für Grafiken zu einer Predigtreihe, kommende Veranstaltungen oder eine Folie „Willkommen – tippen Sie zum Einchecken“. Bilder werden vollbildschirmfüllend gezeigt, daher wirken Querformatbilder im Seitenverhältnis des Tablets am besten.
:::

## Einen unvollständigen Check-in verwerfen {#clearing-an-unfinished-check-in}

Auf den Bildschirmen Suche, Familie, Raumauswahl, Gast hinzufügen, Scanner, Check-in abgeschlossen und Auscheck-Bildschirmen beobachtet der Kiosk zwei Minuten ohne Berührung. In den letzten 15 Sekunden zeigt er **Noch da?** -- *Familiendaten werden in 15 Sekunden gelöscht.* -- und ein Tippen irgendwo (**Zum Fortfahren tippen**) belässt den Bildschirm, wie er ist. Tippt niemand, löscht der Kiosk die Daten der Familie und kehrt zum Startbildschirm seines [Stationsmodus](./admin-settings.md#self-service-and-manned-stations) zurück: zum Suchbildschirm bzw. an einer Auscheck-Station zum Auscheck-Tastenfeld. Beim Ablauf des Timers wird nichts ein- oder ausgecheckt.

Dieser Timeout ist fest eingebaut und funktioniert unabhängig davon, ob der Ruhebildschirm aktiviert ist.

## Wann Änderungen am Erscheinungsbild wirksam werden {#when-appearance-changes-take-effect}

Der Kiosk lädt die Einstellungen für Logo, Farben, Hintergrund und Ruhebildschirm beim Start und jedes Mal erneut, wenn sich der [Gottesdienstbildschirm](../check-in/selecting-service.md) öffnet. Nach Änderungen im B1 Admin öffnen Sie auf dem Kiosk die [Administratoreinstellungen](./admin-settings.md) und tippen auf **Gottesdienst wechseln** (oder starten Sie die App neu), um die Änderung zu übernehmen. Das zuletzt geladene Design wird auf dem Tablet zwischengespeichert, sodass der Kiosk auch dann richtig aussieht, wenn er ohne Verbindung startet.

## Sprache

Der Kiosk zeigt seine Bildschirme in der **Sprache des Tablets** an. Es gibt keine Spracheinstellung in der App; ändern Sie sie in den Systemeinstellungen des Tablets und öffnen Sie die App erneut.

Unterstützte Sprachen sind Chinesisch, Tschechisch, Niederländisch, Englisch, Filipino (Tagalog), Französisch, Deutsch, Hindi, Italienisch, Koreanisch, Norwegisch, Portugiesisch, Russisch, Spanisch, Swazi und Schwedisch. Ein Tablet mit einer anderen Sprache zeigt Englisch.

Einige Dinge sollten Sie wissen:

- Namen, Gruppennamen, Gottesdienstnamen und Ankündigungstexte stammen aus Ihren Daten im B1 Admin und werden so angezeigt, wie sie eingegeben wurden, unabhängig von der Sprache des Kiosks.
- Zeiten wie **Geschlossen · öffnet So 9:30 Uhr** werden im Format der Kiosksprache dargestellt.
- Auf gedruckten Etiketten werden der Text **Check-in-Typ** (Mitglied, Gast, Freiwilliger) und Alter unter zwei Jahren (zum Beispiel „18 Mo.“) in der Kiosksprache gedruckt. Bedingungen im [Etikettengestalter](../../b1-admin/attendance/labels.md), etwa „Check-in-Typ ist gleich Gast“, greifen weiterhin bei jeder Kiosksprache.

## Ausrichtung

Die App läuft im **Hochformat** auf iPad- und Android-Tablets. Montieren oder stellen Sie das Tablet aufrecht auf.

## Verwandte Artikel

- [Das Erscheinungsbild des Kiosks anpassen](../../b1-admin/attendance/check-in.md#customizing-the-kiosk-appearance) -- die Seite dieser Einstellungen im B1 Admin
- [Administratoreinstellungen und Kiosk-PIN](./admin-settings.md) -- Einstellungen pro Tablet
- [Mitglieder suchen](../check-in/looking-up-members.md) -- der Bildschirm, auf dem der Ruhebildschirm läuft

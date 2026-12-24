---
title: "Content Commons"
description: "Wie von Nutzern eingereichte Lieder, Lektionen und Vorlagen über die gemeinsame Moderationswarteschlange in der Server-Administration von B1 Admin laufen, von der Einreichung bis zur Veröffentlichung."
---

# Content Commons — Gemeinsame Asset-Bibliothek und Moderation

Von Nutzern eingereichte Inhalte, die produktübergreifend geteilt werden (WorshipCommons-Lieder, Lessons.church-Lektionen, FreeShow-Vorlagen, B1-Website-Vorlagen), durchlaufen eine gemeinsame Moderationswarteschlange statt eines Prüfablaufs pro Produkt. Diese Seite behandelt den Lebenszyklus von Einreichung und Genehmigung, das gemeinsame Datenmodell für Assets und den Ort der Moderation.

## Das Asset-Rückgrat

Zwei Tabellen tragen jeden Commons-Eintrag, unabhängig vom Produkt:

- **`assets`** — die öffentliche Identitätszeile. `status`: `pending` | `published` | `unpublished` | `removed`. Typspezifische Daten (Liedangaben, Autoren) liegen in Satellitentabellen, die über `assetId` verbunden sind.
- **`assetFiles`** — jede Datei, die einem Asset angehängt ist (Audio, Bilder, Dokumente). Sie ersetzt die älteren Spalten `path` und die kommagetrennte `files` in den einzelnen Inhaltstabellen.
- **`submissions`** — die Moderationseinheit. Lebenszyklus: `draft → pending → approved | rejected | withdrawn`. Eine Einreichung kann ein völlig neues Asset oder eine Änderung an einem bestehenden veröffentlichten Asset sein, entweder durch den ursprünglichen Autor oder durch Dritte.

Die Genehmigung einer Einreichung führt einen produktspezifischen **Veröffentlichungs-Hook** aus (`Api/src/modules/commons/helpers/publishHooks/`, z. B. `song.ts`), der die Einreichung in die eigenen Datensätze des Produkts überführt.

## Einreichungsablauf

`CommonsSubmissionController` (`Api/src/modules/commons/`) ist die API für Endnutzer: Entwurf anlegen, Dateien vorab signieren und anhängen, zur Prüfung einreichen oder zurückziehen. Ihre eigentlichen Clients sind externe Produzenten-Seiten (die WorshipCommons-Seite, Lessons.church, FreeShow, die Vorlagengalerie für B1-Websites), nicht B1Admin.

## Nutzung durch Gemeinden

Abgesehen von der Moderation liest B1Admin auch direkt aus dem Commons-Kern. Die Suche „Add Song“ unter Serving → Songs erfasst jedes veröffentlichte WorshipCommons-Lied neben der bestehenden externen Liederdatenbank und zeigt bei jedem ein Vertrauensabzeichen (Sunday-ready-Lieder haben die unten beschriebene Hörprüfung bestanden) sowie ein Lizenzabzeichen. Wird ein Lied ausgewählt, kopiert B1Admin das Akkordblatt in das neue Arrangement und verknüpft das neue `SongDetail` über `songDetailLinks` mit seiner Quelle. Dies ist der einzige Weg, auf dem B1Admin einer einzelnen Gemeinde direkt Commons-Daten berührt, statt über die nur für Mitarbeitende bestimmten Server-Admin-Werkzeuge. Die gemeindeseitige Beschreibung steht im Abschnitt [Free Songs from WorshipCommons](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons) des Support-Dokuments.

## Moderationswarteschlange

Die Warteschlange liegt unter **B1Admin → Server Admin → Commons** (`B1Admin/src/serverAdmin/components/CommonsTab.tsx`) und ist durch die Berechtigung `Permissions.server.admin` geschützt, dieselbe, die auf dieser Seite auch Churches, Impersonate und Jobs schützt. Dies ist ein internes Werkzeug nur für ChurchApps-Mitarbeitende, das einzelne Gemeinden nie sehen.

Drei Unterreiter:

- **Queue** — jede ausstehende Einreichung über alle Produkte hinweg, filterbar nach Produkt und Asset-Typ. Jede Zeile zeigt ein Abzeichen (neues Asset, Änderung durch den Autor oder Änderung durch Dritte), die Genehmigungsbilanz des Einreichenden, eine Zusammenfassung der Unterschiede bei Feldern und Dateien sowie das Alter (ab 72 Stunden markiert). **Review** öffnet ein Panel mit feldgenauen Unterschieden, Dateivorschauen und einer eingebetteten, schreibgeschützten Produktvorschau. Approve und Reject unterstützen Tastenkürzel (j/k zum Navigieren, a/r zum Handeln).
- **Reports** — Urheberrechts- sowie Richtlinien- und Qualitätsmeldungen zu veröffentlichten Assets, aufgeteilt in zwei Warteschlangen plus erledigte Historie. Ein Mitarbeitender übernimmt eine Meldung und löst sie dann mit einer Entscheidung (bestätigt, abgewiesen oder Duplikat) und einer Maßnahme (keine, zurückziehen oder entfernen) auf.
- **Assets** — eine durchsuchbare Übersicht veröffentlichter Inhalte mit Aktionen je Asset: hervorheben, zurückziehen, erneut veröffentlichen oder entfernen (Grund: Urheberrecht oder Richtlinie). Bei Liedern ist hier die **Hörprüfung** der Weg, wie ein Lied „Sunday-ready“ wird: Mitarbeitende markieren es, sobald sie jede veröffentlichte Tonart durchgehört und bestätigt haben, dass Noten, Akkorde und Folien vollständig vorhanden sind.

Jeder Endpunkt unter `/commons/admin/*` (`CommonsAdminController.ts`) prüft die Server-Admin-Berechtigung unabhängig erneut.

:::info
Dieser Aufbau hat bewusst eine einzige Warteschlange: Die eigene `/admin`-Moderationsoberfläche von WorshipCommons wurde abgelöst, damit die Einreichungen aller Produkte über die Server-Admin-Werkzeuge von B1Admin laufen.
:::

## Geltungsbereich

Api (Commons-Modul), B1Admin (Server Admin) und die externen Produzenten-Seiten: WorshipCommons, Lessons.church, FreeShow und die Website-Builder-Vorlagen für B1.

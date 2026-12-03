---
title: "Gruppenraum-Seiten, Feeds und B1-Gruppen"
sidebar_label: "Teilen und Feeds"
description: "Teilen Sie die aktuellen oder kommenden Lektionen eines Lessons.church-Gruppenraums mit Eltern und Lehrkräften, verbinden Sie ihn mit B1-Gruppen und holen Sie sich die Feed-URL für digitale Beschilderung."
---

# Gruppenraum-Seiten, Feeds und B1-Gruppen

<div class="article-intro">

Jeder Gruppenraum im Lessons.church-Portal hat eine öffentliche Seite, einen Playlist-Feed und zwei optionale Links zu B1-Gruppen. Zusammen ermöglichen sie Eltern zu sehen, was ihre Kinder gelernt haben, Lehrkräften, die kommenden Lektionen zu sehen, und einem Fernseher oder einem Beschilderungs-Player, die geplante Lektion anzuzeigen. Diese Anleitung erklärt jede dieser Möglichkeiten und wo Sie die Links finden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Richten Sie mindestens einen Gruppenraum](./setting-up-classrooms.md) im Portal ein
- [Planen Sie eine Lektion](./scheduling-lessons.md) dafür, damit Seiten und Feeds etwas anzeigen können

</div>

## Das Feld Abonnieren öffnen

1. Melden Sie sich an und öffnen Sie **Zeitpläne** (die Seite **Gruppenraum-Verwaltung** des Portals).
2. Klicken Sie im Feld **Gruppenräume** neben einem Gruppenraum auf das Symbol **Feed abonnieren** (RSS).
3. Das Feld **Abonnieren** öffnet sich über dem Zeitplan mit drei Abschnitten: **Im Gruppenraum anzeigen**, **Mit digitaler Beschilderung verwenden** und **Ihre aktuelle Lektion teilen**. Klicken Sie auf **Fertig**, um es zu schließen.

Jeder Link im Feld gilt für den Gruppenraum, auf den Sie geklickt haben.

## Im Gruppenraum anzeigen

Der einfachste Weg, geplante Lektionen auf einem Fernseher im Gruppenraum abzuspielen, ist die kostenlose App [FreePlay](https://freeplay.church). Koppeln Sie sie mit Ihrer Gemeinde, und sie spielt ab, was im Zeitplan des Gruppenraums steht. Einrichtung: [FreePlay-Dokumentation](/docs/freeplay/). Leitende folgen der Lektion auf ihren Telefonen über die B1-App, beschrieben in [Unterricht über die B1-App](../presenting/b1-teacher-view.md).

## Mit digitaler Beschilderung verwenden

Wenn Sie bereits eine Software für digitale Beschilderung einsetzen, hat der Gruppenraum einen Playlist-Feed, auf den Sie sie richten können:

1. Klicken Sie im Feld **Abonnieren** unter **Mit digitaler Beschilderung verwenden** mit der rechten Maustaste auf **diese URL** und kopieren Sie den Link. Er hat die Form `https://api.lessons.church/classrooms/playlist/CLASSROOM_ID`.
2. Fügen Sie ihn in Ihre Beschilderungs-Software ein. Das Feld verlinkt auf die Anleitung von SignPresenter zum Verbinden eines Lessons.church-Feeds; andere Player, die eine JSON-Playlist-URL akzeptieren, funktionieren genauso.

Der Feed liefert immer die Medien der Lektion, die für diesen Gruppenraum gerade geplant ist. Sie richten ihn daher einmal ein, und er folgt Ihrem Zeitplan.

## Ihre aktuelle Lektion teilen

Jeder Gruppenraum hat eine öffentliche Seite unter `https://lessons.church/classroom/CLASSROOM_ID`. Zum Öffnen muss sich niemand anmelden.

- **Für Eltern und Schüler** -- Verlinken Sie auf **diese Seite** (der erste Link unter **Ihre aktuelle Lektion teilen**). Sie trägt den Namen des Gruppenraums gefolgt von **Lektion** als Titel und listet die jüngsten Lektionen auf, bis zu vier, die neueste zuerst. Jeder Eintrag zeigt das Datum, das Lektionsbild, Name, Titel und Beschreibung. Enthält der Lehrplan Material zum Mitnehmen für Eltern, zeigt er außerdem **Kernaussage**, **Vers**, **Frage** und einen optionalen Hinweis. Ein Klick auf einen Eintrag öffnet die vollständige Lektion.
- **Für Lehrkräfte** -- Teilen Sie den zweiten Link, der der Adresse `?upcoming=1` anhängt. Diese Version listet die nächsten vier geplanten Lektionen auf, die früheste zuerst, damit Lehrkräfte vorbereiten können.

:::tip
Die Seite zeigt oben das Logo Ihrer Gemeinde, sofern es im B1 Admin hochgeladen wurde. Folgen Sie dem Link **hier** im Feld Abonnieren (er öffnet die Einstellungen im B1 Admin), um eines hochzuladen.
:::

## Einen Gruppenraum mit B1-Gruppen verknüpfen

Das Bearbeitungsformular des Gruppenraums enthält zwei optionale Gruppenfelder, die den Gruppenraum mit der B1-App verbinden:

1. Klicken Sie im Feld **Gruppenräume** auf das Symbol **Gruppenraum bearbeiten** (Stift).
2. Wählen Sie ein **Dienstteam (optional)**. Die Liste zeigt die Teams Ihrer Gemeinde aus B1. Mitglieder dieses Teams erhalten Zugriff auf die kommenden Lektionen des Gruppenraums in der B1-App.
3. Wählen Sie eine **Eltern-/Schülergruppe (optional)**. Die Liste zeigt die Standardgruppen Ihrer Gemeinde. Mitglieder dieser Gruppe erhalten Zugriff auf die jüngsten Lektionen in der B1-App.
4. Klicken Sie auf **Speichern**.

Lassen Sie ein Feld auf **Keine**, wenn Sie es nicht nutzen. Was Teammitglieder sehen, steht unter [Unterricht über die B1-App](../presenting/b1-teacher-view.md).

:::info
Gemeinden, die Lektionen über die Dienstpläne im B1 Admin planen, sehen die Materialien zum Mitnehmen für Eltern stattdessen auf der Gruppenseite in B1. Die hier beschriebene Gruppenraum-Seite gilt für Gemeinden, die im Lessons.church-Portal planen.
:::

## Verwandte Artikel

- [Gruppenräume einrichten](./setting-up-classrooms.md) -- Gruppenräume anlegen und bearbeiten
- [Lektionen planen](./scheduling-lessons.md) -- Lektionen in den Kalender des Gruppenraums eintragen
- [Unterricht über die B1-App](../presenting/b1-teacher-view.md) -- Wie Helfende Lektionen auf ihren Telefonen öffnen
- [Lektionen verwalten](../admin/managing-lessons.md) -- Wo Inhaltsverantwortliche die Felder für Materialien zum Mitnehmen eintragen

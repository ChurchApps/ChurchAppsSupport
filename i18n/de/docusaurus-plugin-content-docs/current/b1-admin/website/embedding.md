---
title: "B1 auf Ihrer eigenen Website einbetten"
description: "Zeigen Sie Ihr B1-Spendenformular, ein eigenständiges Formular oder einen Kalender in einer anderen Website, indem Sie diese Website auflisten und einen Einbettungscode einfügen."
---

# B1 auf Ihrer eigenen Website einbetten

<div class="article-intro">

Wenn Ihre Gemeinde ihre Hauptwebsite an einem anderen Ort als B1 betreibt, können Sie dennoch drei B1-Seiten darin anzeigen: Ihr Spendenformular, jedes eigenständige Formular und jeden Kalender. Besucher geben, füllen das Formular aus oder sehen Ihre Veranstaltungen an, ohne Ihre Website zu verlassen. Sie teilen B1 mit, welche Website Ihre ist, kopieren einen kurzen Codeabschnitt und fügen ihn auf einer Seite ein.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Ihre Website muss über `https` geladen werden, und Sie brauchen eine Möglichkeit, HTML darin einzufügen. Die meisten Website-Baukästen haben dafür einen Block für HTML, Code oder Einbettungen.
- Sie benötigen die Berechtigung **Inhalte bearbeiten**, um die Seite Website-Seiten und die Kalenderseiten zu öffnen, sowie die Berechtigung **Kircheneinstellungen bearbeiten**, um die Liste der Websites zu speichern. Siehe [Rollen & Berechtigungen](../settings/roles-permissions.md).
- Richten Sie die [Online-Spenden](../donations/online-giving-setup.md) ein, bevor Sie das Spendenformular einbetten.

</div>

## Wann Sie es verwenden

Verwenden Sie eine Einbettung, wenn Ihre Gemeindewebsite mit einem anderen Werkzeug erstellt ist und Sie möchten, dass Spenden, ein Anmeldeformular oder Ihr Veranstaltungskalender als Teil der Seite erscheinen.

- Ist Ihre Website eine B1-Website, brauchen Sie diese Seite nicht. Fügen Sie stattdessen das Element **Spende**, **Formular** oder **Kalender** im [Seiteneditor](./page-editor.md) hinzu.
- Ein einfacher Link oder QR-Code funktioniert auf jeder Website. Siehe [Ihren Spendenlink teilen](../donations/online-giving-setup.md#sharing-your-giving-link) und [Ein Formular per QR-Code teilen](../forms/creating-forms.md#sharing-a-form-with-a-qr-code).

## Schritt 1: Ihre Website auflisten

B1 lässt nur die Websites, die Sie aufgelistet haben, Ihre Seiten in einem Rahmen anzeigen. Solange Ihre Website nicht auf der Liste steht, bleibt eine Einbettung dort leer. So verhindern Sie, dass andere Websites Ihr Spendenformular in ihre eigenen Seiten einbetten.

1. Öffnen Sie im B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Website** auf und klicken Sie auf **Seiten**.
2. Suchen Sie im Bereich auf der rechten Seite unterhalb der Schalter **Anmeldung anzeigen** und **Öffentliche Website deaktivieren** den Eintrag **Auf Ihrer Website einbetten**.
3. Geben Sie unter **Websites, auf denen Ihre Seiten eingebettet werden dürfen** die Adresse Ihrer Website ein, zum Beispiel `ihre-gemeinde.de`. Schreiben Sie jede Website in eine eigene Zeile.
4. Klicken Sie auf **Speichern**. Der Hinweis *Gespeichert. Einbettungen können eine Minute brauchen, um die Änderung zu übernehmen.* bestätigt es.

Was Sie eingeben können:

- **Nur die Domain.** Fügen Sie eine vollständige Adresse wie `https://www.ihre-gemeinde.de/geben` ein, behält B1 nur `ihre-gemeinde.de`.
- **Subdomains sind eingeschlossen.** Wenn Sie `ihre-gemeinde.de` auflisten, gilt dies auch für `www.ihre-gemeinde.de` und jede andere Adresse, die auf `.ihre-gemeinde.de` endet.
- **Bis zu 10 Websites.** Zusätzliche Einträge werden unter *Es können nur 10 Websites aufgelistet werden. Nicht gespeichert:* aufgeführt.
- **Nur Website-Adressen.** Alles andere, etwa eine IP-Adresse oder ein Name ohne Punkt, wird unter *Keine Website-Adresse, daher nicht gespeichert:* aufgeführt.

Um die Einbettung auszuschalten, leeren Sie das Feld und klicken Sie auf **Speichern**.

:::info
Die Liste gehört Ihrer gesamten Gemeinde, nicht einer einzelnen Seite. Wenn Sie [mehr als eine B1-Website](./managing-pages.md#multiple-websites) haben, führen Sie weiterhin eine einzige Liste, und der Einbettungscode verweist immer auf die Haupt-B1-Adresse Ihrer Gemeinde.
:::

## Schritt 2: Den Einbettungscode kopieren

Jede Einbettung hat ihren eigenen Code. Öffnen Sie ihn dort, wo das steht, was Sie anzeigen möchten:

| Zum Einbetten | Wo Sie den Code finden |
|---|---|
| Ihr Spendenformular | Klicken Sie auf der Seite **Website > Seiten** neben der Überschrift **Auf Ihrer Website einbetten** auf **Einbettungscode für das Spendenformular** |
| Ein Formular | Öffnen Sie das Formular unter **Formulare** und klicken Sie links auf seiner Seite auf **Einbettungscode**. Nur eigenständige Formulare, die nicht archiviert sind, haben ihn |
| Ein Kalender | Öffnen Sie den Kalender unter **Kalender** und klicken Sie auf **Einbettungscode**, neben **.ics importieren** und **Drucken** |

Der Dialog **Einbettungscode** zeigt den Code für genau dieses Element. Klicken Sie auf **Kopieren** (die Schaltfläche wechselt zu **Kopiert**) und dann auf **Schließen**.

Haben Sie noch keine Website aufgelistet, warnt der Dialog: *Ihre Website steht noch nicht auf der erlaubten Liste, daher bleibt diese Einbettung dort leer.* Klicken Sie auf **Ihre Website hinzufügen**, um direkt zum Feld aus Schritt 1 zu springen.

## Schritt 3: In Ihre Website einfügen

Fügen Sie im Editor Ihrer Website einen HTML- oder Einbettungsblock dort hinzu, wo das Spendenformular, das Formular oder der Kalender erscheinen soll, fügen Sie den Code ein und veröffentlichen Sie die Seite.

Der Code besteht aus zwei Teilen: einem `<iframe>`, der die B1-Seite anzeigt, und einem kurzen `<script>`, das den Rahmen an den Inhalt anpasst. Fügen Sie beides unverändert ein.

- Entfernt Ihr Website-Baukasten Skripte, funktioniert die Einbettung trotzdem. Der Rahmen behält seine Starthöhe (900 Pixel für Spenden, 800 für ein Formular, 720 für einen Kalender) und scrollt, wenn der Inhalt höher ist.
- Sie können mehrere Einbettungen auf derselben Seite platzieren.

### Das Spendenformular voreinstellen

Das Spendenformular akzeptiert dieselben Optionen wie ein [Spendenlink](../donations/online-giving-setup.md#links-with-a-preset-fund-and-amount). Fügen Sie sie am Ende der Adresse im `src` des Codes an:

`https://ihre-subdomain.b1.church/embed/donate?fundId=FUND_ID&amount=25&recurring=1`

`fundId` wählt den Fonds, `amount` füllt den Betrag aus, und `recurring=1` öffnet das Formular für eine wiederkehrende Gabe. Verwenden Sie eine davon oder alle drei.

## Was jede Einbettung anzeigt

Jede Einbettung verwendet die Farben und Schriften Ihrer Gemeinde auf weißem Hintergrund, ohne den Rest Ihrer B1-Website: keine Kopfzeile, Fußzeile, kein Banner und keine Statistik. Eingebettete Seiten werden von Suchmaschinen nicht indexiert.

Besucher gelten immer als Gäste. Eine Einbettung meldet nie jemanden an und zeigt nie die eigenen Angaben eines Mitglieds, auch nicht für eine Person, die im selben Browser bei Ihrer B1-Website angemeldet ist. Ein Link, der aus der Einbettung hinausführt, öffnet sich in einem neuen Tab, damit Ihre Website auf dem Bildschirm bleibt.

- **Spendenformular** -- Das Gästespendenformular, dasselbe, das ein nicht angemeldeter Besucher unter `/donate` sieht. Gespeicherte Zahlungsmethoden und der Spendenverlauf bleiben auf Ihrer B1-Website.
- **Formular** -- Name, Kopfbild, Beschreibung und Fragen des Formulars, nach dem Absenden gefolgt von der Dankesnachricht. [Verfügbarkeitszeiträume](../forms/form-access.md) gelten weiterhin. Betten Sie **öffentliche** Formulare ein: Ein **eingeschränktes** Formular zeigt statt seiner Fragen einen Anmeldelink, und dieser Link öffnet Ihre B1-Website in einem neuen Tab.
- **Kalender** -- Der Kalender und seine Veranstaltungen. Ein Klick auf eine Veranstaltung öffnet ihre Details in einem Dialog innerhalb des Rahmens.

## Wenn Ihre öffentliche Website deaktiviert ist {#if-your-public-website-is-disabled}

Gemeinden, die [Öffentliche Website deaktivieren](./managing-pages.md#what-disabling-the-public-website-does) eingeschaltet haben, können dennoch einbetten. Sobald mindestens eine Website auf Ihrer Liste steht, werden die Einbettungen für Spendenformular, Formular und Kalender Besuchern ausgeliefert, die nicht angemeldet sind. Bis dahin werden sie wie jede andere verborgene Seite zum Anmeldebildschirm geschickt, und die Einbettung bleibt leer.

## Fehlerbehebung

- **Der Rahmen ist leer.** Ihre Website steht nicht auf der Liste, oder Sie haben sie vor weniger als einer Minute hinzugefügt. Prüfen Sie die Schreibweise unter **Websites, auf denen Ihre Seiten eingebettet werden dürfen** mit der Adresse in der Adresszeile Ihres Browsers, warten Sie eine Minute und laden Sie neu. Prüfen Sie außerdem, ob Ihre Seite über `https` geladen wird.
- **Der Rahmen ist nur im Website-Baukasten leer.** Manche Baukästen zeigen eingefügtes HTML in einem eigenen Rahmen an, der von einer anderen Domain stammt als Ihre Website. Funktioniert die Einbettung auf der veröffentlichten Seite, aber nicht im Baukasten oder gar nicht, versuchen Sie, auch die Domain, von der der Baukasten diesen Rahmen ausliefert, in Ihre Liste aufzunehmen.
- **Der Rahmen passt sich nicht an oder hat eine eigene Bildlaufleiste.** Ihr Website-Baukasten hat das Skript entfernt, daher bleibt der Rahmen auf seiner Starthöhe. Verwenden Sie einen Block, der Skripte erlaubt, oder ändern Sie die Zahl `height` im Code passend zu Ihrer Seite.
- **Der Rahmen ist leer, und Ihre öffentliche Website ist deaktiviert.** Listen Sie mindestens eine Website auf. Siehe [Wenn Ihre öffentliche Website deaktiviert ist](#if-your-public-website-is-disabled).
- **Ein Formular zeigt einen Anmeldelink.** Das Formular ist **eingeschränkt**. Ändern Sie den **Formularzugriff** in den Einstellungen des Formulars auf **Öffentlich**, damit Besucher es über die Einbettung ausfüllen können.
- **Bei einem Formular fehlt der Link Einbettungscode.** Nur eigenständige Formulare haben ihn, und archivierte Formulare haben ihn nicht.

## Verwandte Artikel

- [Seiten verwalten](./managing-pages.md) -- Die Seite Website-Seiten, einschließlich des Schalters **Öffentliche Website deaktivieren**
- [Einrichtung der Online-Spenden](../donations/online-giving-setup.md) -- Spendenlinks, voreingestellte Fonds und wiederkehrende Gaben
- [Formulare erstellen](../forms/creating-forms.md) -- Eigenständige Formulare aufbauen und teilen
- [Kuratierter Kalender](../calendars/curated-calendar.md) -- Weitere Möglichkeiten, einen Kalender zu teilen

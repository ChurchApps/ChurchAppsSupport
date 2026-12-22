---
title: "Mit Anbietern verbinden"
description: "Verbinden Sie FreePlay mit einem Inhaltsanbieter auf dem Fernseher per QR-Code, einmaligem Code oder ganz ohne Anmeldung und passen Sie anschließend dessen Anbietereinstellungen an oder trennen Sie die Verbindung."
---

# Mit Anbietern verbinden

<div class="article-intro">

Bevor Sie Inhalte eines Anbieters durchsuchen können, müssen Sie sich auf dem Fernseher mit ihm verbinden. Öffentliche Anbieter verbinden sich mit einem einzigen Tastendruck. Anbieter, die Ihre eigenen Dateien oder einen kostenpflichtigen Lehrplan bereitstellen, bitten Sie, sich über Ihr Telefon oder Ihren Computer anzumelden, sodass Sie nie ein Passwort mit der Fernbedienung eingeben müssen.

</div>

## Schulungsvideo

<YouTube id="tvGF47kPBks" title="Connecting Content Providers on the TV" next="Browsing, Downloading, and Playing Content" nextUrl="/docs/freeplay/content-providers/browsing-content" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren und starten Sie FreePlay -- siehe [Erste Schritte](../getting-started/index.md)
- Halten Sie Ihre Fernbedienung zur Navigation bereit
- Halten Sie bei Anbietern, die eine Anmeldung erfordern, Ihr Telefon bereit und kennen Sie die Anmeldedaten des Kontos

</div>

:::tip Richten Sie B1 Admin und FreePlay gemeinsam ein?
Unser **<a href="/guides/freeplay-b1admin" target="_blank">Schritt-für-Schritt-Leitfaden</a>** führt Sie an einer Stelle durch die Verknüpfung von B1 Admin, die Planung einer Lektion und die Verbindung von FreePlay. Öffnen Sie ihn in einem neuen Tab, um mitzuarbeiten.
:::

## Verfügbare Anbieter durchsuchen

1. Öffnen Sie unten in der Seitenleiste **Einstellungen** und wählen Sie **Anbieter**, um den Bildschirm **Anbieter** zu öffnen
2. Sie sehen ein Raster mit Anbieterkarten, jeweils mit Logo und Name des Anbieters
3. Verbundene Anbieter zeigen unter ihrem Namen ein grünes Abzeichen **Verbunden**
4. Anbieter, die noch nicht verfügbar sind, zeigen die Beschriftung **Demnächst verfügbar**

Wie Sie sich verbinden, hängt vom Anbieter ab:

| Anbieter | So verbinden Sie sich |
|---|---|
| **Lessons.church**, **Bible Project**, **Jesus Film Project** | Keine Anmeldung. Die Verbindung wird hergestellt, sobald Sie die Karte auswählen |
| **SignPresenter**, **B1.Church** | QR-Code scannen oder eine Webadresse aufrufen und dann einen kurzen Code eingeben, der auf dem Fernseher angezeigt wird |
| **Dropbox**, **Google Drive**, **OneDrive**, **GO! Curriculum** | QR-Code scannen und auf Ihrem Telefon im Konto anmelden. Kein Code zum Eingeben |

## Verbindung ohne Authentifizierung

Lessons.church, Bible Project und Jesus Film Project benötigen keine Anmeldung. Wählen Sie die Karte aus, und FreePlay verbindet sich sofort, fügt den Anbieter der Liste **Durchsuchen** in der Seitenleiste hinzu und öffnet dessen Inhaltsbrowser.

## Geräteanmeldung (QR-Code) {#device-flow-authentication-qr-code}

SignPresenter und B1.Church verwenden eine Geräteanmeldung, ähnlich wie Sie sich bei Streaming-Apps am Fernseher anmelden:

1. Wählen Sie die Anbieterkarte auf dem Bildschirm **Anbieter** aus
2. FreePlay zeigt einen Bildschirm **Verbinden mit** mit dem Namen des Anbieters, einem QR-Code und einer Webadresse sowie dem Hinweis **Scannen Sie den QR-Code mit Ihrem Telefon oder besuchen Sie** die Adresse **und geben Sie den Code unten ein**
3. Scannen Sie den QR-Code mit Ihrem Telefon oder besuchen Sie die Adresse auf einem beliebigen Gerät
4. Geben Sie den Code ein, der auf dem Fernseher unter **Diesen Code eingeben:** angezeigt wird
5. Schließen Sie die Anmeldung auf Ihrem Telefon oder Computer ab
6. FreePlay erkennt die Freigabe und zeigt **Verbunden!**, dann **Ihre Inhalte werden geladen...**
7. Der Inhaltsbrowser öffnet sich automatisch

:::info
Ein pulsierendes Symbol **Warte auf Bestätigung** und die Zeile **Prüfen Sie Ihr Telefon, um zu bestätigen** zeigen an, dass FreePlay auf Ihre Freigabe wartet. **Code läuft in N Minuten ab** zählt herunter, wie viel Zeit Sie haben. Ist sie abgelaufen, sehen Sie **Anmeldecode abgelaufen. Bitte versuchen Sie es erneut.** Wählen Sie **Neuen Code erzeugen** für einen frischen Code oder **Abbrechen**, um zurückzugehen.
:::

Wenn Sie **B1.Church** verbinden, kann die Freigabe in B1 Admin diesem Fernseher außerdem einen Plantyp zuweisen. In diesem Fall öffnet FreePlay statt des Browsers den Download-Bildschirm für den Plan, und **Heutiger Plan** erscheint in der Seitenleiste. Siehe [Heutigen Plan abspielen](../plan-mode/playing-todays-plan.md).

## Anmeldung per Telefon (nur QR-Code) {#phone-sign-in-qr-code-only}

**Dropbox**, **Google Drive**, **OneDrive** und **GO! Curriculum** verwenden eine Anmeldung per QR-Code ohne Code zum Eingeben:

1. Wählen Sie die Anbieterkarte auf dem Bildschirm **Anbieter** aus
2. FreePlay zeigt einen Bildschirm **Verbinden mit** mit dem Namen des Anbieters und einem QR-Code: **Scannen Sie den QR-Code mit Ihrem Telefon, um den Zugriff zu autorisieren. Ihr Fernseher verbindet sich automatisch, sobald Sie zustimmen.**
3. Scannen Sie den QR-Code mit Ihrem Telefon und melden Sie sich mit Ihrem Konto bei diesem Anbieter an (Ihr Dropbox-Konto, Ihr Google-Konto für Google Drive, Ihr Microsoft-Konto für OneDrive oder Ihr gocurriculum.com-Konto für GO! Curriculum)
4. Stimmen Sie dem Zugriff zu. Der Fernseher zeigt **Verbindung wird hergestellt...** und dann **Verbunden!** und öffnet den Inhaltsbrowser

**Code läuft in N Minuten ab** zeigt, wie viel Zeit Sie haben, um die Anmeldung abzuschließen. Wird die Anmeldung abgelehnt oder läuft sie ab, erklärt der Bildschirm, was passiert ist (zum Beispiel **Autorisierungssitzung abgelaufen. Bitte versuchen Sie es erneut.**), und bietet **Erneut versuchen** an. Wählen Sie **Abbrechen**, um zum Bildschirm **Anbieter** zurückzukehren.

:::tip
GO! Curriculum zeigt nur die Altersgruppen und Videos, die Ihre Go-Mitgliedschaft umfasst. Melden Sie sich mit dem Konto an, das die Mitgliedschaft Ihrer Gemeinde hat.
:::

## Anbietereinstellungen {#provider-settings}

Wenn Sie eine Anbieterkarte mit dem Abzeichen **Verbunden** auswählen, öffnet sich der Bildschirm **Anbietereinstellungen**, der oben das Logo und den Namen des Anbieters zeigt. Jede Zeile ist ein Schalter, den Sie mit **Auswählen** umschalten:

- **Bibliothek durchsuchen** -- *Die Inhaltsbibliothek dieses Anbieters im Menü anzeigen.* Schalten Sie sie aus, um den Anbieter aus der Liste **Durchsuchen** in der Seitenleiste auszublenden, ohne die Verbindung zu trennen. Das ist praktisch für einen Anbieter, den Sie nur für Ankündigungen nutzen. Schalten Sie sie wieder ein, um erneut zu durchsuchen
- **Heutige Lektion automatisch herunterladen** -- *Diesen Anbieter als Quelle der heutigen Lektion verwenden und Dateien vorab herunterladen.* Wird nur für **B1.Church** angezeigt. Siehe [Heutigen Plan abspielen](../plan-mode/playing-todays-plan.md#connecting-b1church-as-a-provider)
- **Für Ankündigungen verwenden** -- *Einen Ordner dieses Anbieters auswählen, der im Menü Ankündigungen in einer Schleife abgespielt wird.* Sobald ein Ordner gewählt ist, lautet die Zeile **Läuft in Schleife: „Ordnername“ — N Folien heruntergeladen**. Siehe [Ankündigungen](./announcements.md)
- **Auf Aktualisierungen für Ankündigungen prüfen** -- Wird angezeigt, sobald ein Ankündigungsordner gewählt ist. *Neue Folien herunterladen und gelöschte entfernen. Läuft außerdem jedes Mal, wenn die App startet.* Während der Prüfung lautet die Zeile **Wird geprüft…**, danach **Aktuell — N Folien** oder **Aktualisierung fehlgeschlagen**
- **Anbieterkonfiguration aktualisieren** -- Nur für einen [benutzerdefinierten Anbieter](#adding-a-custom-provider). Zeigt die Adresse der Datei; wählen Sie sie aus, um die neueste Version der Datei herunterzuladen. Die Zeile zeigt **Konfiguration wird auf Aktualisierungen geprüft…**, danach **Anbieterkonfiguration aktualisiert** oder **Anbieterkonfiguration konnte nicht aktualisiert werden. Prüfen Sie Ihre Verbindung und die URL.**
- **Trennen** -- Entfernt die Verbindung. Siehe unten
- **Benutzerdefinierten Anbieter entfernen** -- Nur für einen benutzerdefinierten Anbieter. Entfernt ihn sofort von diesem Fernseher und kehrt zum Bildschirm **Anbieter** zurück

Drücken Sie **Zurück**, um zum Bildschirm **Anbieter** zurückzukehren.

## Einen benutzerdefinierten Anbieter hinzufügen {#adding-a-custom-provider}

Eine Kirche oder ein Dienst kann eine eigene Medienbibliothek als Anbieter-Konfigurationsdatei veröffentlichen: eine `.json`-Datei an einer `https://`-Adresse. Der [Leitfaden für benutzerdefinierte Anbieter](https://github.com/ChurchApps/Packages/blob/main/content-providers/CUSTOM_PROVIDERS.md) beschreibt das Format.

1. Wählen Sie auf dem Bildschirm **Anbieter** die Karte **Anbieter hinzufügen** (*Von .json-URL*) am Ende der Liste aus
2. Geben Sie die Adresse der Datei in **URL der Anbieter-Konfigurations-JSON** ein und wählen Sie **Anbieter hinzufügen**
3. FreePlay lädt die Datei und prüft sie. Kann es das nicht, zeigt es den Grund an (zum Beispiel *Die Anbieter-Konfiguration konnte von dieser URL nicht geladen werden.*), damit Sie die Adresse korrigieren und es erneut versuchen können
4. Ein Anbieter ohne Anmeldung verbindet sich sofort und öffnet seine Inhalte. Andernfalls geht FreePlay zum Anmeldebildschirm des Anbieters, genauso wie bei einem integrierten Anbieter

FreePlay speichert die Datei auf dem Fernseher, daher funktioniert der Anbieter auch offline. Benutzerdefinierte Anbieter zeigen auf ihrer Karte eine Markierung **Benutzerdefiniert**. Der Bildschirm **Anbieter hinzufügen** listet sie außerdem unter **Hinzugefügte benutzerdefinierte Anbieter** auf, jeweils mit einer Schaltfläche **Entfernen**, die vor dem Entfernen des Anbieters von diesem Fernseher um Bestätigung bittet.

:::tip
In FreePlay hinzugefügte benutzerdefinierte Anbieter gelten nur für diesen Fernseher. Damit einer für die Dienstpläne aller Gemeindegruppen in B1 Admin verfügbar ist, fügen Sie dieselbe Datei in den Einstellungen von B1 Admin hinzu. Siehe [Einen benutzerdefinierten Anbieter hinzufügen](../../b1-admin/serving/scheduling-lessons.md#adding-a-custom-provider).
:::

## Einen Anbieter trennen

So trennen Sie einen Anbieter, mit dem Sie bereits verbunden sind:

1. Öffnen Sie den Bildschirm **Anbieter** (**Einstellungen** > **Anbieter**)
2. Wählen Sie die Anbieterkarte mit dem Abzeichen **Verbunden** aus
3. Wählen Sie auf dem Bildschirm **Anbietereinstellungen** die Option **Trennen**

FreePlay fragt **Trennen** gefolgt vom Namen des Anbieters und erklärt, dass der Fernseher dessen Inhalte nicht mehr anzeigt, einschließlich Ankündigungen von diesem Anbieter, bis Sie erneut verbinden. Wählen Sie **Trennen**, um zu bestätigen, oder **Abbrechen**, um die Verbindung zu behalten. Danach kehrt FreePlay zum Bildschirm **Anbieter** zurück. Der Anbieter verschwindet aus der Liste **Durchsuchen** in der Seitenleiste. Wenn Sie einen seiner Ordner für Ankündigungen verwendet haben, werden diese Folien ebenfalls entfernt, und wenn B1.Church die Quelle von **Heutiger Plan** war, endet auch das.

:::warning
Beim Trennen wird die gespeicherte Anmeldung von Ihrem Gerät entfernt. Sie müssen sich erneut anmelden, wenn Sie die Verbindung später wiederherstellen möchten. Inhalte, die Sie vom Anbieter heruntergeladen haben, bleiben unter **Einstellungen > Downloads**, bis Sie sie löschen.
:::

:::info
Anbieter, die Sie auf dem Fernseher verbinden, gelten nur für diesen Fernseher. Wenn Ihre Bildschirme einem Kalender folgen, verbinden Sie Anbieter stattdessen einmal im FreePlay-Admin, und jeder Bildschirm kann von ihnen abspielen. Siehe [Anbieter verbinden und Playlists erstellen](../scheduled-mode/building-playlists.md#connecting-providers).
:::

## Verwandte Artikel

- **[Inhalte durchsuchen und herunterladen](./browsing-content.md)** - Ordner durchsuchen und Inhalte nach dem Verbinden abspielen
- **[Ankündigungen](./announcements.md)** - Einen Ordner mit Folien von einem verbundenen Anbieter in einer Schleife abspielen
- **[Übersicht der Inhaltsanbieter](./index.md)** - Alle verfügbaren Anbieter ansehen

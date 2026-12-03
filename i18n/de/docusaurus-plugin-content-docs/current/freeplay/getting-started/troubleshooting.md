---
title: "Fehlerbehebung bei FreePlay"
description: "Beheben Sie häufige Probleme der FreePlay-TV-App: ein Offline-Bildschirm, ein Video, das nicht abgespielt wird, ein abgelaufener Kopplungs- oder Anmeldecode, ein leerer Ordner oder ein Fernseher, der seinen Zeitplan verloren hat."
---

# Fehlerbehebung bei FreePlay

<div class="article-intro">

Die meisten Probleme mit FreePlay lassen sich auf die Internetverbindung, einen abgelaufenen Code oder eine Datei zurückführen, die nicht heruntergeladen wurde. Diese Seite listet die Meldungen auf, die Sie am Fernseher sehen können, erklärt, was jede bedeutet, und was Sie dagegen tun können.

</div>

## Der Fernseher meldet „Offline: Internetzugang ist derzeit nicht verfügbar“ {#the-tv-says-offline-internet-access-is-currently-unavailable}

Dieser Bildschirm erscheint im [Planmodus](../plan-mode/index.md), wenn FreePlay das Internet nicht erreichen kann, um den aktuellen Plan zu laden, oder wenn das Laden mehr als ein paar Sekunden dauert.

- Wurde der Plan früher heruntergeladen, zeigt der Bildschirm **Sie können weiterhin abspielen, was im Voraus heruntergeladen wurde.** Drücken Sie **Start**, um es vom Speicher abzuspielen.
- Ist nichts heruntergeladen, heißt es **Für die Offline-Wiedergabe ist noch nichts heruntergeladen. Bitte prüfen Sie Ihre Verbindung und versuchen Sie es erneut.** Verbinden Sie den Fernseher wieder mit dem WLAN, drücken Sie dann **Zurück**, um zum Bildschirm **Inhaltsanbieter** zurückzukehren, und öffnen Sie **Heutiger Plan** erneut.

:::tip
Laden Sie die Inhalte der Woche herunter, solange das Gebäude eine gute Verbindung hat. Alles, was Sie herunterladen, wird am Sonntag ohne Internet abgespielt. Siehe [Downloads und Speicher](./downloads-and-storage.md).
:::

## „Video konnte nicht geladen werden“ oder „Bild konnte nicht geladen werden“ {#video-failed-to-load-or-image-failed-to-load}

Während der Wiedergabe zeigt eine Datei, die sich nicht öffnen lässt, diese Meldung mit **Springe zum nächsten Element ...** für einige Sekunden, danach fährt FreePlay von selbst fort. Ein Video, das nicht innerhalb von 15 Sekunden startet, wird genauso behandelt.

- **Ein heruntergeladenes Bild, das fehlschlägt**, wird aus dem Speicher gelöscht, damit der nächste Download eine frische Kopie holt. Laden Sie die Lektion erneut von ihrem Anbieter herunter.
- **Ein gestreamtes Video, das fehlschlägt**, bedeutet meist eine langsame Verbindung. Laden Sie die Inhalte herunter, statt sie zu streamen.
- **Bei einem Fernseher, der mit einem Kalender gekoppelt ist**, nimmt FreePlay die fehlerhafte Datei aus der Rotation und lädt sie selbstständig erneut herunter.

## „Wiedergabe fehlgeschlagen – drücken Sie Zurück, um zurückzukehren“

Der Player ist auf einen Fehler gestoßen, von dem er sich nicht erholen konnte. Drücken Sie **Zurück**, um den Player zu verlassen, und öffnen Sie den Inhalt danach erneut. Schlägt dasselbe Element jedes Mal fehl, löschen Sie den Download unter **Einstellungen > Downloads** und laden Sie es erneut herunter.

## „Der Plan konnte nicht geladen werden“

Im Planmodus bedeutet das, dass der Fernseher gekoppelt ist, aber kein Plan zum Anzeigen vorliegt. Der Bildschirm ergänzt **Stellen Sie sicher, dass für diese Planart ein Plan geplant ist.** Erstellen oder planen Sie in B1 Admin einen Plan für diese Planart und drücken Sie dann **Erneut versuchen**.

## Ein Kopplungscode oder Anmeldecode ist abgelaufen

- **Codes zum Koppeln dieses Bildschirms** gelten 15 Minuten. FreePlay zeigt selbstständig einen neuen Code an, wenn der alte abläuft, und Sie können jederzeit **Neuen Code erzeugen** wählen. Geben Sie immer den Code ein, den der Fernseher gerade anzeigt. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).
- **Anmeldecodes der Anbieter** laufen ebenfalls ab. Der Bildschirm **Verbinden mit** zeigt **Code läuft in N Minuten ab**. Ist er abgelaufen, sehen Sie **Anmeldecode abgelaufen. Bitte versuchen Sie es erneut.** Wählen Sie **Neuen Code erzeugen** oder **Erneut versuchen**. Siehe [Verbindung zu Anbietern herstellen](../content-providers/connecting-providers.md).
- **Kopplungscode konnte nicht erzeugt werden** bedeutet, dass der Fernseher das Internet nicht erreichen konnte. Prüfen Sie die Verbindung und wählen Sie **Erneut versuchen**.

## „Ihre Verbindung zu (Anbieter) ist abgelaufen“ {#connection-expired}

Wenn der Fernseher einen Anbieter öffnet und dieser die Erneuerung der Anmeldung verweigert, zeigt FreePlay **Ihre Verbindung zu (Anbieter) ist abgelaufen** und **Koppeln Sie diesen Fernseher erneut, damit weiterhin seine Inhalte angezeigt werden.** Wählen Sie **Erneut koppeln**, um direkt zur Anmeldeseite dieses Anbieters zu gelangen und ihn erneut zu verbinden. Siehe [Verbindung zu Anbietern herstellen](../content-providers/connecting-providers.md).

## „Dieser Code passte zu keinem Fernseher“ in FreePlay Admin

Die vier Buchstaben, die Sie eingegeben haben, passen zu keinem Fernseher, der auf die Kopplung wartet. Prüfen Sie den Code auf dem Bildschirm und ob er abgelaufen ist. Hat der Fernseher bereits zu einem neuen Code gewechselt, verwenden Sie diesen.

## „Kein Inhalt verfügbar“ in einem Ordner

Der Ordner ist leer oder der Anbieter hat nichts geliefert. Der Bildschirm schlägt **Anderen Ordner versuchen** vor. Drücken Sie **Zurück**, um eine Ebene nach oben zu gehen, und wählen Sie einen anderen Ordner. Zeigt ein Anbieter, der eine Anmeldung braucht, überall leere Ordner, trennen Sie ihn und melden Sie sich unter **Einstellungen > Anbieter** erneut an.

:::info
**GO! Curriculum** listet nur die Altersgruppen und Videos auf, die Ihre Go-Mitgliedschaft umfasst. Eine Anmeldung ohne Mitgliedschaft sieht eine leere Bibliothek. Kleingruppenleitfäden sind nur Text und werden auf dem Fernseher weggelassen.
:::

## Eine Anbieterkarte zeigt „Demnächst verfügbar“

Dieser Anbieter ist in dieser Version von FreePlay noch nicht verfügbar. Wenn Sie ihn auswählen, erscheint nur die Meldung **Demnächst verfügbar**.

## Ein gekoppelter Fernseher zeigt „Zurzeit ist nichts geplant“

Der Fernseher ist mit einem Kalender gekoppelt, aber für diesen Moment ist nichts geplant, und die Gruppe der Bildschirme hat keine Standardschleife. Fügen Sie in FreePlay Admin einen Zeitplan hinzu oder legen Sie eine Standardschleife fest. Siehe [Den Kalender planen](../scheduled-mode/scheduling-the-calendar.md). Der Fernseher übernimmt die Änderung innerhalb von etwa 10 Minuten oder sofort, wenn Sie FreePlay neu starten.

## Ein gekoppelter Fernseher hängt bei „Lade X von Y Dateien herunter“

Der Fernseher hat den benötigten Inhalt noch nicht vollständig heruntergeladen. Stellen Sie sicher, dass er online ist und freien Speicher hat. Zeigt FreePlay Admin für den Bildschirm **N Dateien fehlen**, lesen Sie unter [Downloads und Speicher](./downloads-and-storage.md), ab welchem geringen Speicherstand Downloads gestoppt werden.

## Ein gekoppelter Fernseher zeigt wieder einen Kopplungscode

Jemand hat den Bildschirm in FreePlay Admin entkoppelt, oder seine Kopplung wurde entfernt. Koppeln Sie ihn auf der Seite **Bildschirme** erneut. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).

## FreePlay öffnete den falschen Bildschirm

- Ein Fernseher, der mit einem Kalender gekoppelt ist, öffnet immer den geplanten Player und kehrt dorthin zurück, wenn FreePlay wieder in den Vordergrund kommt. Um stattdessen Inhalte zu durchsuchen, drücken Sie im Player **Auswählen** und wählen Sie **Inhalte durchsuchen**. Siehe [Geplante Wiedergabe auf dem Fernseher](../scheduled-mode/scheduled-playback.md).
- Ein nicht gekoppelter Fernseher öffnet die Bibliothek des ersten verbundenen Anbieters oder den Bildschirm **Inhaltsanbieter**, wenn nichts verbunden ist.

## Die FreePlay-Version finden {#finding-your-freeplay-version}

Der Support fragt möglicherweise, welche Version von FreePlay ein Fernseher verwendet. Öffnen Sie **Einstellungen > Anbieter**. Die Version steht oben rechts auf dem Bildschirm **Inhaltsanbieter**, zum Beispiel **v1.5.1**. Im Planmodus zeigt der Download-Bildschirm des Plans sie ebenfalls an. Bei einem Fernseher, der mit einem Kalender gekoppelt ist, listet FreePlay Admin die **App-Version** im Abschnitt **Gerät** des Bildschirms.

## Verwandte Artikel

- **[Erste Schritte](./index.md)** - Installation und Fernbedienungen
- **[Downloads und Speicher](./downloads-and-storage.md)** - Verwalten, was auf dem Fernseher gespeichert ist
- **[Verbindung zu Anbietern herstellen](../content-providers/connecting-providers.md)** - Sich erneut bei einem Anbieter anmelden

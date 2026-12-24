---
title: "FreePlay Fehlerbehebung"
description: "Beheben Sie häufige Probleme der FreePlay-TV-App: einen Offline-Bildschirm, ein Video, das nicht abspielt, einen abgelaufenen Pairing- oder Anmeldecode, einen leeren Ordner oder einen Fernseher, der seinen Zeitplan verloren hat."
---

# FreePlay Fehlerbehebung

<div class="article-intro">

Die meisten FreePlay-Probleme haben mit der Internetverbindung, einem abgelaufenen Code oder einer Datei zu tun, die nicht heruntergeladen wurde. Diese Seite listet die Meldungen auf, die Sie auf dem Fernseher sehen können, erklärt, was jede bedeutet, und sagt, was zu tun ist.

</div>

## Der Fernseher meldet „Sie sind offline“ {#the-tv-says-youre-offline}

Dieser Bildschirm erscheint im [Planmodus](../plan-mode/index.md), wenn FreePlay das Internet nicht erreichen kann, um den aktuellen Plan zu laden, oder wenn das Laden länger als einige Sekunden dauert.

- Wenn der Plan zuvor heruntergeladen wurde, sagt der Bildschirm **Sie können weiterhin abspielen, was im Voraus heruntergeladen wurde.** Drücken Sie **Heruntergeladene Inhalte abspielen**, um ihn vom Speicher abzuspielen.
- Wenn nichts heruntergeladen wurde, heißt es **Für die Offline-Wiedergabe wurde noch nichts heruntergeladen. Bitte prüfen Sie Ihre Verbindung und versuchen Sie es erneut.** Verbinden Sie den Fernseher wieder mit dem WLAN, drücken Sie dann **Zurück**, um zur App zurückzukehren, und öffnen Sie **Heutiger Plan** erneut aus der Seitenleiste.

:::tip
Laden Sie die Inhalte der Woche herunter, solange das Gebäude eine gute Verbindung hat. Alles, was Sie herunterladen, spielt am Sonntag ohne Internet ab. Siehe [Downloads und Speicher](./downloads-and-storage.md).
:::

## „Can't connect to ...“ {#cant-connect}

Wenn Sie einen Anbieter öffnen und er nicht antwortet, zeigt der Fernseher **Can't connect to (provider)** und **Check this TV's internet connection. If other apps work, (provider) may be down. Try again in a few minutes.**

- Wählen Sie **Try Again**, sobald die Verbindung wieder da ist.
- Wählen Sie **Open Downloads**, um etwas abzuspielen, das bereits auf dem Fernseher gespeichert ist. Diese Schaltfläche erscheint nur, wenn der Fernseher Downloads hat.

Eine Lektion, die Sie bereits heruntergeladen haben, öffnet sich weiterhin aus dem Speicher des Fernsehers.

Auf einem [Fernseher, der mit einem Kalender gekoppelt ist](../scheduled-mode/scheduled-playback.md), lautet die Meldung **Can't connect to load what's scheduled right now. This TV will keep trying.** Sie müssen nichts drücken; er nimmt die Wiedergabe wieder auf, sobald die Verbindung zurückkehrt.

## „Couldn't check for a newer plan“ {#couldnt-check-for-a-newer-plan}

Der Fernseher konnte den Plan nicht erreichen und bietet daher den bereits gespeicherten an. Sie können ihn wie gewohnt abspielen. Es können ihm Änderungen fehlen, die seit der letzten Prüfung durch den Fernseher vorgenommen wurden.

## Einige Dateien wurden nicht heruntergeladen {#some-files-didnt-download}

Wenn Dateien nicht heruntergeladen werden können, nennt die Plan- oder Inhaltsseite die Anzahl. Wählen Sie **Retry Download**, um sie erneut zu versuchen, oder **Play Anyway**, um jetzt zu starten. Die fehlenden Dateien werden gestreamt und benötigen daher eine Verbindung.

## „Video konnte nicht geladen werden“ oder „Bild konnte nicht geladen werden“ {#video-failed-to-load-or-image-failed-to-load}

Während der Wiedergabe zeigt eine Datei, die sich nicht öffnen lässt, diese Meldung mit **Springe zum nächsten Element...** für einige Sekunden, danach geht FreePlay von selbst weiter. Ein Video, das nicht innerhalb von 15 Sekunden startet, wird genauso behandelt.

- **Ein heruntergeladenes Bild, das fehlschlägt,** wird aus dem Speicher gelöscht, damit der nächste Download eine frische Kopie holt. Laden Sie die Lektion erneut von ihrem Anbieter herunter.
- **Ein gestreamtes Video, das die Verbindung verliert,** zeigt **Reconnecting...** und setzt dort fort, wo es aufgehört hat. FreePlay versucht es eine oder zwei Minuten lang weiter, bevor es weitergeht.
- **Ein gestreamtes Video, das gar nicht erst startet,** deutet meist auf eine langsame Verbindung hin. Laden Sie die Inhalte herunter, statt sie zu streamen.
- **Auf einem Fernseher, der mit einem Kalender verbunden ist,** nimmt FreePlay die fehlerhafte Datei aus der Rotation und lädt sie selbst erneut herunter.

## „Wiedergabe fehlgeschlagen - Zum Zurückkehren Zurück drücken“

Der Player ist auf einen Fehler gestoßen, von dem er sich nicht erholen konnte. Drücken Sie **Zurück**, um den Player zu verlassen, und öffnen Sie die Inhalte dann erneut. Schlägt dasselbe Element immer wieder fehl, löschen Sie den Download unter **Einstellungen > Downloads** und laden Sie ihn erneut herunter.

## „Der Plan konnte nicht geladen werden“

Im Planmodus bedeutet das, dass der Fernseher gekoppelt ist, aber kein Plan zum Anzeigen vorliegt. Der Bildschirm ergänzt **Stellen Sie sicher, dass für diesen Plantyp ein Plan geplant ist.** Erstellen oder planen Sie einen Plan für diesen Plantyp in B1 Admin und drücken Sie dann **Erneut versuchen**.

## Ein Kopplungscode oder Anmeldecode ist abgelaufen

- **Codes zum Koppeln eines Bildschirms mit einem Kalender** gelten 15 Minuten. FreePlay zeigt von selbst einen neuen Code, wenn der alte abläuft, und Sie können jederzeit **Neuen Code erzeugen** wählen. Geben Sie immer den Code ein, den der Fernseher gerade anzeigt. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).
- **Anmeldecodes von Anbietern** laufen ebenfalls ab. Der Bildschirm **Verbinden mit** zeigt **Code läuft in N Minuten ab**. Ist er abgelaufen, sehen Sie **Anmeldecode abgelaufen. Bitte versuchen Sie es erneut.** Wählen Sie **Neuen Code erzeugen** oder **Erneut versuchen**. Siehe [Mit Anbietern verbinden](../content-providers/connecting-providers.md).
- **Kopplungscode konnte nicht erzeugt werden** bedeutet, dass der Fernseher das Internet nicht erreichen konnte. Prüfen Sie die Verbindung und wählen Sie **Erneut versuchen**.

## „Ihre ... Verbindung ist abgelaufen“ {#connection-expired}

Wenn der Fernseher einen Anbieter öffnet und dieser sich weigert, die Anmeldung zu erneuern, zeigt FreePlay **Ihre Verbindung zu (Anbieter) ist abgelaufen** und **Koppeln Sie diesen Fernseher erneut, um seine Inhalte weiter anzuzeigen.** Wählen Sie **Erneut koppeln**, um direkt zum Anmeldebildschirm dieses Anbieters zu gelangen und die Verbindung neu herzustellen. Siehe [Mit Anbietern verbinden](../content-providers/connecting-providers.md).

## „Dieser Code passt zu keinem Fernseher“ im FreePlay-Admin

Die vier Buchstaben, die Sie eingegeben haben, passen zu keinem Fernseher, der auf eine Kopplung wartet. Prüfen Sie den Code auf dem Bildschirm und stellen Sie sicher, dass er nicht abgelaufen ist. Wenn der Fernseher bereits zu einem neuen Code übergegangen ist, verwenden Sie diesen.

## „Keine Inhalte verfügbar“ in einem Ordner

Der Ordner ist leer, oder der Anbieter hat nichts zurückgegeben. Der Bildschirm sagt **Dieser Ordner ist leer. Drücken Sie Zurück, um einen anderen auszuwählen.** Drücken Sie **Zurück**, um eine Ebene nach oben zu gehen und einen anderen Ordner zu wählen. Zeigt ein Anbieter, der eine Anmeldung erfordert, überall leere Ordner, trennen Sie ihn und melden Sie sich unter **Einstellungen > Anbieter** erneut an.

:::info
**GO! Curriculum** listet nur die Altersgruppen und Videos auf, die Ihre Go-Mitgliedschaft umfasst. Eine Anmeldung ohne Mitgliedschaft sieht eine leere Bibliothek. Kleingruppen-Leitfäden sind nur Text und werden auf dem Fernseher weggelassen.
:::

## Eine Anbieterkarte zeigt „Demnächst verfügbar“

Dieser Anbieter ist in dieser Version von FreePlay noch nicht verfügbar. Ihn auszuwählen zeigt nur eine Meldung **Demnächst verfügbar**.

## Ein gekoppelter Fernseher zeigt „Momentan ist nichts geplant“

Der Fernseher ist mit einem Kalender gekoppelt, aber für diesen Moment ist nichts geplant, und der Kalender hat keine Standardschleife. Fügen Sie im FreePlay-Admin ein Ereignis hinzu oder legen Sie eine Standardschleife fest. Siehe [Den Kalender planen](../scheduled-mode/scheduling-the-calendar.md). Der Fernseher übernimmt die Änderung innerhalb von etwa 5 Minuten, oder sofort, wenn Sie FreePlay neu starten.

## Ein gekoppelter Fernseher hängt bei „Lade X von Y Dateien herunter“

Der Fernseher hat den benötigten Inhalt noch nicht vollständig heruntergeladen. Stellen Sie sicher, dass er online ist und freien Speicher hat. Zeigt das FreePlay-Admin für den Bildschirm **N Dateien fehlen**, lesen Sie unter [Downloads und Speicher](./downloads-and-storage.md) nach, wie wenig Speicherplatz Downloads stoppt.

## Ein gekoppelter Fernseher zeigt wieder einen Kopplungscode

Jemand hat den Bildschirm im FreePlay-Admin entkoppelt, oder seine Kopplung wurde entfernt. Koppeln Sie ihn erneut über die Seite **Bildschirme**. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).

## FreePlay öffnete den falschen Bildschirm

- Ein mit einem Kalender gekoppelter Fernseher öffnet sich immer im geplanten Player und kehrt dorthin zurück, wann immer FreePlay wieder in den Vordergrund kommt. Um stattdessen Inhalte zu durchsuchen, drücken Sie im Player **Auswählen** und wählen Sie **Inhalte durchsuchen**. Siehe [Geplante Wiedergabe auf dem Fernseher](../scheduled-mode/scheduled-playback.md)
- Ein nicht gekoppelter Fernseher öffnet die Bibliothek des ersten verbundenen Anbieters oder den Bildschirm **Anbieter**, wenn nichts verbunden ist

## Ihre FreePlay-Version ermitteln {#finding-your-freeplay-version}

Der Support fragt möglicherweise, welche Version von FreePlay auf einem Fernseher läuft. Öffnen Sie **Einstellungen > Anbieter**. Die Version wird oben rechts auf dem Bildschirm **Anbieter** angezeigt, zum Beispiel **v1.5.1**. Im Planmodus zeigt der Download-Bildschirm des Plans sie ebenfalls an. Für einen mit einem Kalender gekoppelten Fernseher listet das FreePlay-Admin **App-Version** im Bereich **Gerät** des Bildschirms.

## Wenn FreePlay sich selbst aktualisiert {#when-freeplay-updates-itself}

Die meisten Verbesserungen für FreePlay kommen von selbst an. Der Fernseher sucht täglich nach einem Update, lädt es im Hintergrund herunter und installiert es nur, wenn er im Leerlauf ist: Niemand hat ihn seit einigen Minuten benutzt, nichts wird abgespielt oder heruntergeladen, in den nächsten 30 Minuten ist nichts geplant, und heute ist nicht der Tag des Plans, mit dem er gekoppelt ist. FreePlay startet dann kurz neu und kehrt zu seinem gewohnten Bildschirm zurück. Ein Fernseher, der nie im Leerlauf ist, erhält das Update beim nächsten Start von FreePlay.

Größere Updates kommen über den App-Store Ihres Fernsehers. Lassen Sie daher die automatischen App-Updates dort eingeschaltet.

## Verwandte Artikel

- **[Erste Schritte](./index.md)** - Installation und Fernbedienungen
- **[Downloads und Speicher](./downloads-and-storage.md)** - Verwalten Sie, was auf dem Fernseher gespeichert ist
- **[Mit Anbietern verbinden](../content-providers/connecting-providers.md)** - Erneut bei einem Anbieter anmelden

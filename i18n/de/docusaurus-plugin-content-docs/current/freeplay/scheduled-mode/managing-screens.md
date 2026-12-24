---
title: "Bildschirme verwalten"
description: "Prüfen Sie, welche FreePlay-Fernseher online und für den Sonntag bereit sind, benennen Sie Bildschirme um, verschieben Sie sie in einen anderen Kalender oder synchronisieren Sie sie in FreePlay Admin."
---

# Bildschirme verwalten

<div class="article-intro">

Die Seite **Screens** in FreePlay Admin listet jeden Fernseher auf, der mit Ihrer Gemeinde gekoppelt ist, mit dem, was er gerade abspielt, und ob er für den Sonntag bereit ist. Jeder geplante Bildschirm folgt einem Kalender, und mehrere Bildschirme können sich einen Kalender teilen. Kalender legen Sie auf der [Seite Calendars](./scheduling-the-calendar.md) an und bearbeiten sie dort.

</div>

## Schulungsvideo

<YouTube id="tCi6kxTF4DY" title="Pairing and Managing Screens in FreePlay" next="Scheduling the Calendar in FreePlay" nextUrl="/docs/freeplay/scheduled-mode/scheduling-the-calendar" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Melden Sie sich bei FreePlay Admin unter [admin.freeplay.church](https://admin.freeplay.church) an
- [Koppeln Sie mindestens einen Bildschirm](./pairing-a-screen.md)

</div>

## Die Seite Screens

Oben zeigen drei Zahlen einen schnellen Gesundheitscheck:

- **Online now** – Bildschirme, die sich in den letzten 15 Minuten gemeldet haben
- **Ready for Sunday** – Wie viele geplante Bildschirme alles bis einschließlich des kommenden Sonntags heruntergeladen haben
- **Needs attention** - Bildschirme, die offline sind, fehlende Dateien haben oder älteren Inhalt abspielen, weil ein Anbieter nicht erreicht werden konnte. Bei Letzteren wird angezeigt, wie viele Termine **nicht aktualisiert werden konnten**

Der Untertitel unter dem Seitentitel fasst es zusammen, zum Beispiel **4 screens · 2 calendars · First Church**.

Darunter nutzen Sie **Search screens**, um einen Bildschirm nach Bezeichnung, Kalender oder dem, was er abspielt, zu finden. Die Filter-Chips beschränken die Liste auf **All**, **Scheduled**, **Manual**, **Needs attention** oder einen einzelnen Kalender. Mit dem Umschalter rechts wechseln Sie zwischen den Ansichten **Table** und **Grid**; FreePlay Admin merkt sich Ihre Wahl in diesem Browser.

Jeder Bildschirm zeigt seine:

- **Label** – Die Bezeichnung, die Sie ihm gegeben haben, mit darunter dem Gerätemodell und der FreePlay-Version. Ein ohne Bezeichnung gekoppelter Bildschirm zeigt **Unnamed screen**
- **Calendar** – Der Kalender, dem ein geplanter Bildschirm folgt. Manuelle Bildschirme zeigen **—**
- **Mode** – **Scheduled** oder **Manual**
- **Now playing** – Was gerade auf dem Bildschirm läuft. Manuelle Bildschirme zeigen **Manual · controlled with TV remote**
- **Ready through** – Das Datum, bis zu dem der Bildschirm heruntergeladen hat. Wurden Dateien nicht heruntergeladen, zeigt er stattdessen **N files missing**. Ein neuer Bildschirm zeigt **Waiting for first sync**, manuelle Bildschirme zeigen **—**
- **Last seen** – Wann sich der Bildschirm zuletzt gemeldet hat, zum Beispiel **3 min ago**. Ein Bildschirm, der seit 15 Minuten nicht gemeldet hat, zeigt **Offline · 3 hr ago**, und einer, der nie verbunden war, zeigt **Never seen**

Nutzen Sie **Present** (nur geplante Bildschirme), um den Kalender des Bildschirms in Ihrem Browser abzuspielen, oder **Edit**, um seine Einstellungen zu ändern. Klicken Sie auf die Bezeichnung, um die eigene Seite des Bildschirms zu öffnen.

## Die Samstags-E-Mail {#the-saturday-email}

FreePlay kann Ihnen am Samstag eine E-Mail senden, wenn ein Bildschirm in einem Kalender für den Sonntag nicht bereit ist. Sie ist ausgeschaltet, bis Sie sie einschalten:

1. Klicken Sie auf der Seite **Screens** auf **Saturday email**.
2. Schalten Sie **Send the email** ein.
3. Wählen Sie unter **Who gets it** die Personen aus. Es werden nur Personen angezeigt, die Bildschirme verwalten können.
4. Klicken Sie auf **Save**.

Es wird nichts gesendet, wenn alle Bildschirme bereit sind.

## Einen Bildschirm anzeigen

Klicken Sie auf die Bezeichnung eines Bildschirms, um seine Seite zu öffnen. Links finden Sie:

- Die Bezeichnung des Bildschirms, das Gerätemodell und die FreePlay-Version, mit Schildchen für seinen Kalender (zum Beispiel **Lobby calendar**, das diesen Kalender öffnet) und seinen Modus
- Eine Statuszeile: **Online · last seen 2 min ago**, **Offline · last seen 3 hr ago** oder **N files missing · last seen ...**
- **Present in browser** (nur geplante Bildschirme) – Spielt den Kalender dieses Bildschirms in Ihrem Browser im Vollbild ab, so wie er auf dem Fernseher aussieht. Siehe [Vorführung im Browser](./scheduled-playback.md#presenting-from-a-browser)
- **Sync now** (nur geplante Bildschirme) – Weist den Fernseher an, beim nächsten 5-Minuten-Check-in frische Inhalte von verbundenen Drittanbietern abzurufen (etwa neu hinzugefügte Dropbox- oder Google-Drive-Dateien)
- **Edit** – Bezeichnung, Kalender oder Modus ändern
- **More** > **Unpair** – Trennt den Fernseher. Er zeigt dann wieder einen Kopplungscode
- **Paired** – Das Datum, an dem der Fernseher gekoppelt wurde

Der Rest der Seite hat diese Abschnitte:

- **Now and next** (geplante Bildschirme) – Was jetzt läuft und bis wann, gefolgt von bis zu sechs kommenden Elementen aus den nächsten 7 Tagen. Ist nichts geplant, zeigt er die Standardschleife und wann der nächste Zeitplan beginnt, oder **Nothing (screen is dark)**. Klicken Sie auf **Open Lobby calendar** (benannt nach dem Kalender des Bildschirms), um dorthin zu springen
- **Manual mode** (manuelle Bildschirme) – Ein Hinweis, dass jemand den Inhalt mit der Fernbedienung auswählt und dass **Edit** den Bildschirm auf **Scheduled** umstellt
- **Downloads** (geplante Bildschirme) – **Ready through** mit einem Datum, wenn alles heruntergeladen ist, oder eine Tabelle der fehlenden Dateien. Ein Bildschirm, der sich noch nicht gemeldet hat, sagt **This screen hasn't reported its downloads yet**
- **Device** – **Device ID**, **Platform**, **Model**, **App version**, **IP address**, **Schedule sync** (wie oft sich der Fernseher meldet und seine aktuelle Manifest-Revision), **Storage** (belegt und frei), **Last seen** und **Mode**
- **Recent** – Die neuesten Aktivitäten, die der Bildschirm gemeldet hat, bis zu zehn Einträge

:::tip
Zeigt ein Bildschirm fehlende Dateien, stellen Sie sicher, dass er online ist und freien Speicher hat. Der Fernseher lädt fehlende Dateien beim nächsten Check-in selbst herunter.
:::

## Einen Bildschirm bearbeiten {#editing-a-screen}

1. Klicken Sie neben dem Bildschirm oder auf seiner Seite auf **Edit**.
2. Ändern Sie die **Label**, den **Calendar** oder den **Mode** (**Scheduled** oder **Manual**).
3. Klicken Sie auf **Save**.

Wählen Sie einen anderen Kalender, wird der Bildschirm in diesen verschoben. Wählen Sie **Manual**, wird das Feld **Calendar** deaktiviert, da ein manueller Bildschirm keinem Kalender folgt. Sie können hier auch mit **＋ New calendar…** und einem **New calendar name** einen Kalender anlegen.

## Verwandte Artikel

- **[Einen Bildschirm koppeln](./pairing-a-screen.md)** – Einen neuen Fernseher hinzufügen
- **[Den Kalender planen](./scheduling-the-calendar.md)** – Kalender hinzufügen, festlegen, was jeder abspielt, und seine Standardschleife
- **[Geplante Wiedergabe auf dem Fernseher](./scheduled-playback.md)** – Was das Datum „Ready through“ auf dem Fernseher selbst bedeutet

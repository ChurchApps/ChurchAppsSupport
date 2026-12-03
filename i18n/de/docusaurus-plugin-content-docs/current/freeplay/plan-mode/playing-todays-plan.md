---
title: "Den Plan von heute abspielen"
description: "Verwenden Sie den Bildschirm Today's Plan auf einem FreePlay-TV: den aktuellen Gottesdienstplan herunterladen, Start Plan drücken, wissen, wie er sich aktualisiert, und den Planmodus beenden, wenn Sie fertig sind."
---

# Den Plan von heute abspielen

<div class="article-intro">

Sobald ein TV einer Planart aus B1 Admin folgt, sitzt ein Eintrag **Today's Plan** oben in der Seitenleiste. Er öffnet den Download-Bildschirm des Plans, auf dem FreePlay die Medien des aktuellen Plans abruft und eine ehrenamtliche Person **Start Plan** drückt, wenn der Unterricht beginnt. Diese Seite behandelt diesen Bildschirm, wie der Plan aktuell bleibt und wie Sie das Folgen eines Plans beenden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Koppeln Sie den TV in B1 Admin mit einer Planart. Siehe [Ihr Gerät koppeln](./device-pairing.md)
- Stellen Sie sicher, dass in B1 Admin für diese Planart ein Plan geplant ist

</div>

## Der Bildschirm Today's Plan

Wählen Sie **Today's Plan** oben in der Seitenleiste. FreePlay lädt den aktuellen Plan der Planart des TVs und zeigt:

- Das Titelbild des Plans, sofern vorhanden
- Den **Titel** des Plans (oder **Service Plan**, falls er keinen hat) und sein **Datum**
- **Downloading Item X of Y**, während die Dateien des Plans auf dem TV gespeichert werden
- Die Schaltfläche **Start Plan**, sobald jede Datei heruntergeladen ist
- Die FreePlay-Versionsnummer in kleiner Schrift darunter

Die Seitenleiste ist bei geöffnetem Bildschirm ausgeblendet, damit der Plan den TV ausfüllt. Drücken Sie **Back**, um sie zu öffnen.

:::tip
FreePlay lädt den aktuellen Plan außerdem bei jedem Start der App im Hintergrund herunter, daher sind die Dateien meist schon bereit, bevor Sie **Today's Plan** öffnen.
:::

## Die Wiedergabe starten

1. Warten Sie, bis **Start Plan** erscheint.
2. Drücken Sie **Select** auf Ihrer Fernbedienung.
3. Der Player öffnet sich mit den Elementen des Plans in der richtigen Reihenfolge. Die Bedienung mit der Fernbedienung wird unter [Inhalte abspielen](../content-providers/playing-content.md) beschrieben. Drücken Sie **Up**, um zu einem beliebigen Element zu springen, und **Back**, um zum Download-Bildschirm des Plans zurückzukehren.

## Wie der Plan aktuell bleibt

- Während der Bildschirm **Today's Plan** geöffnet ist, prüft FreePlay den Plan stündlich erneut und lädt alles herunter, was sich geändert hat.
- Sobald B1 Admin für die Planart einen neuen aktuellen Plan hat, übernimmt ihn der TV jede Woche von selbst. Niemand muss den TV neu koppeln.
- Heruntergeladene Pläne sind außerdem unter **Settings > Downloads** aufgelistet, sodass Sie einen Plan erneut abspielen oder löschen können. Siehe [Downloads und Speicher](../getting-started/downloads-and-storage.md).

## Wenn der Plan nicht lädt

- **The plan could not be loaded** mit **Make sure a plan is scheduled for this plan type** bedeutet, dass B1 Admin für diese Planart keinen aktuellen Plan hat. Planen Sie einen, und wählen Sie dann **Try Again**.
- **Offline: Internet access is currently unavailable** bedeutet, dass der TV das Internet nicht erreichen kann. Wurde der Plan früher heruntergeladen, drücken Sie **Start**, um ihn trotzdem abzuspielen. Siehe [FreePlay-Fehlerbehebung](../getting-started/troubleshooting.md#the-tv-says-offline-internet-access-is-currently-unavailable).

## B1.Church als Anbieter verbinden {#connecting-b1church-as-a-provider}

Der Inhaltsanbieter B1.Church stellt denselben aktuellen Plan bereit, ohne den Ablauf mit dem Kopplungscode:

1. Öffnen Sie **Settings > Providers** und wählen Sie **B1.Church**.
2. Folgen Sie auf dem Bildschirm den Schritten unter **Connect to B1.Church** (scannen Sie den QR-Code oder besuchen Sie die angezeigte Adresse und geben Sie den Code ein). Siehe [Verbindung zu Anbietern](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Weist die Freigabe in B1 Admin diesem TV außerdem eine Planart zu, zeigt FreePlay **Connected!** und öffnet den Download-Bildschirm des Plans. **Today's Plan** erscheint von da an in der Seitenleiste.

Ist B1.Church verbunden, hat dessen Bildschirm **Provider Settings** einen Schalter **Auto-Download Today's Lesson** (*Diesen Anbieter als Quelle der heutigen Lektion verwenden und Dateien vorab herunterladen*). Wenn Sie ihn einschalten, wird B1.Church zur Quelle von **Today's Plan**, und der aktuelle Plan wird sofort heruntergeladen. Dieser Schalter erscheint nur bei B1.Church, weil dies der einzige Anbieter auf dem TV ist, der einen Plan liefern kann.

## Den Planmodus ausschalten

Für den Planmodus gibt es auf dem TV keine Schaltfläche zum Entkoppeln; die Zeile **Pair to a calendar** unter **Settings** zeigt weiterhin **Not paired**, während der TV einem Plan folgt. So beenden Sie das Folgen eines Plans:

- **In B1 Admin** entfernen Sie den Bildschirm unter **Profil > Geräte**. Der TV erhält dann keine Pläne mehr für diese Planart.
- **Auf dem TV** öffnen Sie, falls B1.Church als Anbieter verbunden ist, **Settings > Providers > B1.Church** und schalten **Auto-Download Today's Lesson** aus. FreePlay vergisst den aktuellen Plan, und **Today's Plan** verschwindet aus der Seitenleiste.
- **Koppeln Sie den TV stattdessen mit einem Kalender.** Ein TV, der mit einem Kalender gekoppelt ist, öffnet immer den geplanten Player. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).

## Verwandte Artikel

- **[Ihr Gerät koppeln](./device-pairing.md)** – Koppeln Sie den TV mit einer Planart über den vierstelligen Code
- **[Inhalte abspielen](../content-providers/playing-content.md)** – Fernbedienung während der Wiedergabe
- **[Den Kalender planen](../scheduled-mode/scheduling-the-calendar.md)** – Den aktuellen Plan zu einer festen Zeit abspielen, ohne dass jemand Start drückt

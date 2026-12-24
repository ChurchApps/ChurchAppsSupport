---
title: "Heutigen Plan abspielen"
description: "Verwenden Sie den Bildschirm „Heutiger Plan“ auf einem FreePlay-Fernseher: Laden Sie den aktuellen Dienstplan herunter, drücken Sie Plan starten, erfahren Sie, wie er aktualisiert wird, und schalten Sie den Planmodus aus, wenn Sie fertig sind."
---

# Heutigen Plan abspielen

<div class="article-intro">

Sobald ein Fernseher einem Plantyp aus B1 Admin folgt, sitzt oben in der Seitenleiste der Eintrag **Heutiger Plan**. Er öffnet den Download-Bildschirm des Plans, auf dem FreePlay die Medien des aktuellen Plans abruft, und eine ehrenamtlich tätige Person drückt **Plan starten**, wenn der Unterricht beginnt. Diese Seite behandelt diesen Bildschirm, wie der Plan aktuell bleibt und wie Sie aufhören, einem Plan zu folgen.

</div>

## Schulungsvideo

<YouTube id="bmcNuFINZNs" title="Playing Today's Plan with Plan Mode" next="Scheduled Playback on the TV" nextUrl="/docs/freeplay/scheduled-mode/scheduled-playback" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Koppeln Sie den Fernseher in B1 Admin mit einem Plantyp. Siehe [Ihr Gerät koppeln](./device-pairing.md)
- Stellen Sie sicher, dass in B1 Admin für diesen Plantyp ein Plan geplant ist

</div>

## Der Bildschirm „Heutiger Plan“

Wählen Sie **Heutiger Plan** oben in der Seitenleiste. FreePlay lädt den aktuellen Plan für den Plantyp des Fernsehers und zeigt Folgendes an:

- Das Titelbild des Plans, sofern vorhanden
- Den **Titel** des Plans (oder **Gottesdienstplan**, wenn er keinen hat) und sein **Gottesdienstdatum**
- **Element X von Y wird heruntergeladen**, während die Dateien des Plans auf dem Fernseher gespeichert werden
- Die Schaltfläche **Plan starten**, sobald alle Dateien heruntergeladen sind
- Die FreePlay-Versionsnummer klein darunter

Die Seitenleiste wird ausgeblendet, solange dieser Bildschirm geöffnet ist, damit der Plan den ganzen Fernseher füllt. Drücken Sie **Zurück**, um sie wieder zu öffnen.

:::tip
FreePlay lädt den aktuellen Plan auch im Hintergrund jedes Mal, wenn die App startet, daher sind die Dateien meist schon bereit, bevor Sie **Heutiger Plan** öffnen.
:::

## Wiedergabe starten

1. Warten Sie, bis **Plan starten** erscheint.
2. Drücken Sie **Auswählen** auf Ihrer Fernbedienung.
3. Der Player öffnet sich mit den Elementen des Plans in der richtigen Reihenfolge. Verwenden Sie die Fernbedienung wie in [Inhalte abspielen](../content-providers/playing-content.md) beschrieben. Drücken Sie **Nach oben**, um zu einem beliebigen Element zu springen, und **Zurück**, um zum Download-Bildschirm des Plans zurückzukehren.

## So bleibt der Plan aktuell

- Solange der Bildschirm **Heutiger Plan** geöffnet ist, prüft FreePlay den Plan jede Stunde erneut und lädt alles herunter, was sich geändert hat.
- Jede Woche, wenn B1 Admin einen neuen aktuellen Plan für den Plantyp hat, übernimmt der Fernseher ihn von selbst. Niemand muss den Fernseher erneut koppeln.
- Heruntergeladene Pläne sind außerdem unter **Einstellungen > Downloads** aufgelistet, sodass Sie einen Plan erneut abspielen oder löschen können. Siehe [Downloads und Speicher](../getting-started/downloads-and-storage.md).

## Wenn der Plan nicht lädt

- Wenn der Fernseher bereits einen gespeicherten Plan hat, bietet er diesen mit dem Hinweis **Couldn't check for a newer plan. This is the one saved on this TV.** an.
- **Der Plan konnte nicht geladen werden** mit **Stellen Sie sicher, dass für diesen Plantyp ein Plan geplant ist** bedeutet, dass B1 Admin für diesen Plantyp keinen aktuellen Plan hat. Planen Sie einen, und wählen Sie dann **Erneut versuchen**.
- **Sie sind offline** (**Internetzugang ist derzeit nicht verfügbar**) bedeutet, dass der Fernseher das Internet nicht erreichen kann. Wenn der Plan zuvor heruntergeladen wurde, drücken Sie **Heruntergeladene Inhalte abspielen**, um ihn trotzdem abzuspielen. Siehe [FreePlay Fehlerbehebung](../getting-started/troubleshooting.md#the-tv-says-youre-offline).

## B1.Church als Anbieter verbinden {#connecting-b1church-as-a-provider}

Der Inhaltsanbieter B1.Church bietet denselben aktuellen Plan an, ohne den Ablauf mit dem Kopplungscode:

1. Öffnen Sie **Einstellungen > Anbieter** und wählen Sie **B1.Church**.
2. Folgen Sie den Schritten **Mit B1.Church verbinden** auf dem Bildschirm (scannen Sie den QR-Code oder besuchen Sie die angezeigte Adresse und geben Sie den Code ein). Siehe [Mit Anbietern verbinden](../content-providers/connecting-providers.md#device-flow-authentication-qr-code).
3. Wenn die Freigabe in B1 Admin diesem Fernseher außerdem einen Plantyp zuweist, zeigt FreePlay **Verbunden!** und öffnet den Download-Bildschirm des Plans. **Heutiger Plan** erscheint von da an in der Seitenleiste.

Sobald B1.Church verbunden ist, hat sein Bildschirm **Anbietereinstellungen** einen Schalter **Heutige Lektion automatisch herunterladen** (*Diesen Anbieter als Quelle der heutigen Lektion verwenden und Dateien vorab herunterladen*). Wenn Sie ihn einschalten, wird B1.Church zur Quelle von **Heutiger Plan**, und der aktuelle Plan wird sofort heruntergeladen. Dieser Schalter wird nur für B1.Church angezeigt, weil er der einzige Anbieter auf dem Fernseher ist, der einen Plan liefern kann.

## Planmodus ausschalten

Für den Planmodus gibt es auf dem Fernseher keine Entkopplungstaste; die Zeile **Mit Kalender koppeln** in **Einstellungen** zeigt weiterhin **Nicht gekoppelt**, während der Fernseher einem Plan folgt. So beenden Sie das Folgen eines Plans:

- **In B1 Admin** entfernen Sie den Bildschirm unter **Profil > Geräte**. Der Fernseher erhält keine Pläne mehr für diesen Planttyp.
- **Auf dem Fernseher**: Wenn B1.Church als Anbieter verbunden ist, öffnen Sie **Einstellungen > Anbieter > B1.Church** und schalten Sie **Heutige Lektion automatisch herunterladen** aus. FreePlay vergisst den aktuellen Plan, und **Heutiger Plan** verschwindet aus der Seitenleiste.
- **Koppeln Sie den Fernseher stattdessen mit einem Kalender.** Ein mit einem Kalender gekoppelter Fernseher öffnet sich immer im geplanten Player. Siehe [Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md).

## Verwandte Artikel

- **[Ihr Gerät koppeln](./device-pairing.md)** - Koppeln Sie den Fernseher mit einem Planttyp über den vierstelligen Code
- **[Inhalte abspielen](../content-providers/playing-content.md)** - Fernbedienungen während der Wiedergabe
- **[Den Kalender planen](../scheduled-mode/scheduling-the-calendar.md)** - Spielen Sie den aktuellen Plan zu einer festen Zeit ab, ohne dass jemand auf Start drückt

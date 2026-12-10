---
title: "Ihr Gerät koppeln"
description: "Koppeln Sie einen FreePlay-Fernseher in B1 Admin mit einem Plantyp über einen vierstelligen Code, der auf dem Bildschirm angezeigt wird, und laden Sie anschließend die Medien des Plans für die Wiedergabe im Plan-Modus herunter."
---

# Ihr Gerät koppeln

<div class="article-intro">

Um den Plan-Modus zu nutzen, koppeln Sie Ihren Fernseher mit einem Plantyp in B1 Admin. FreePlay zeigt auf dem Fernseher einen kurzen Kopplungscode an. Sie geben diesen Code in B1 Admin ein und wählen den Plantyp, dem der Bildschirm folgen soll. Der Fernseher erhält dann jede Woche automatisch die Inhalte dieses Plans.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- FreePlay installieren und starten. Siehe [Erste Schritte](../getting-started/index.md)
- Sie benötigen Zugriff auf **B1 Admin** an einem Computer oder Telefon, um die Kopplung abzuschließen

</div>

## Den Kopplungscode erzeugen

1. Öffnen Sie auf dem Fernseher **Settings** am unteren Ende der Seitenleiste.
2. Wählen Sie **Pair to a calendar**.
3. FreePlay zeigt einen vierstelligen Kopplungscode in großen Buchstaben neben einem QR-Code.
4. Unter dem Code zeigt eine pulsierende Anzeige **Waiting for confirmation**, dass FreePlay auf die Fertigstellung der Kopplung wartet.

Derselbe Code funktioniert für den [Scheduled Mode](../scheduled-mode/index.md) im FreePlay Admin und für den Plan-Modus in B1 Admin. Der QR-Code und die Adresse **freeplay.church/pair** auf dem Bildschirm öffnen das FreePlay Admin. Für den Plan-Modus ignorieren Sie sie und geben den Code wie unten beschrieben in B1 Admin ein.

## Den Code in B1 Admin eingeben

1. Gehen Sie in B1 Admin zu **Profile** > **Devices** und klicken Sie auf **Add Screen**.
2. Geben Sie die vier Buchstaben vom Fernseher in das Feld **Pairing Code** ein.
3. Wählen Sie unter **Show Plans For** den Plantyp, dem dieser Bildschirm folgen soll, zum Beispiel „Sunday Service“.
4. Speichern Sie.

FreePlay prüft alle paar Sekunden, ob die Kopplung abgeschlossen ist. Sobald B1 Admin sie bestätigt, zeigt der Fernseher **Connected!** und wechselt zum Bildschirm für den Plan-Download.

## Plan-Inhalte herunterladen

Nach der Kopplung lädt FreePlay den aktuellen Plan für diesen Plantyp. Es zeigt:

- Den Namen des Plans und das Datum des Gottesdienstes
- Den Namen der Lektion, falls der Plan Lektionsinhalte enthält
- Eine Fortschrittsanzeige mit **Downloading item X of Y**

Sobald alle Mediendateien heruntergeladen sind, erscheint die Schaltfläche **Start Plan**. Drücken Sie auf der Fernbedienung **Select**, um die Wiedergabe zu starten.

:::tip
Der Plan wird jede Stunde automatisch aktualisiert, solange dieser Bildschirm geöffnet ist, und außerdem jedes Mal, wenn FreePlay startet. Wenn jemand den Plan im Laufe des Tages ändert, übernimmt FreePlay die Änderungen von selbst. Den Rest dieses Bildschirms beschreibt [Den heutigen Plan abspielen](./playing-todays-plan.md).
:::

Kann der Fernseher das Internet nicht erreichen, zeigt FreePlay stattdessen **You're offline** und **Internet access is currently unavailable**. Wurde der Plan früher heruntergeladen, erlaubt die Schaltfläche **Play Downloaded Content**, ihn trotzdem abzuspielen.

## Wenn die Kopplung fehlschlägt

Kann FreePlay keinen Kopplungscode erzeugen (zum Beispiel wegen eines Netzwerkproblems), sehen Sie eine Fehlermeldung mit der Schaltfläche **Try Again**. Vergewissern Sie sich, dass der Fernseher mit dem Internet verbunden ist, und versuchen Sie es erneut.

:::warning
Kopplungscodes verfallen nach 15 Minuten. Ist der alte Code abgelaufen, zeigt FreePlay von selbst einen neuen an; außerdem können Sie jederzeit **Generate New Code** wählen. Funktioniert der eingegebene Code nicht, verwenden Sie den Code, den der Fernseher gerade anzeigt.
:::

## Verwandte Artikel

- **[Überblick über den Plan-Modus](./index.md)** - Worin sich der Plan-Modus vom Scheduled Mode unterscheidet
- **[Den heutigen Plan abspielen](./playing-todays-plan.md)** - Den Plan starten, aktuell halten und den Plan-Modus ausschalten
- **[Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md)** - Denselben Fernseher stattdessen im FreePlay Admin mit einem Kalender koppeln
- **[Inhalte abspielen](../content-providers/playing-content.md)** - Player-Steuerung für die Plan-Wiedergabe

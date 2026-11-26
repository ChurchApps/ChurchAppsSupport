---
title: "Ihr Gerät koppeln"
description: "FreePlay-TV per vierstelligem Bildschirmcode mit einem Plan-Typ in B1 Admin koppeln und anschließend die Medien für den Plan-Modus herunterladen."
---

# Ihr Gerät koppeln

<div class="article-intro">

Um den Planmodus zu verwenden, koppeln Sie Ihren Fernseher mit einem Planungstyp in B1 Admin. FreePlay zeigt auf dem Fernseher einen kurzen Kopplungscode an. Sie geben diesen Code in B1 Admin ein und wählen den Planungstyp, dem gefolgt werden soll; der Fernseher erhält die Inhalte dieses Plans dann jede Woche automatisch.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Installieren und starten Sie FreePlay. Siehe [Erste Schritte](../getting-started/index.md)
- Sie benötigen Zugriff auf **B1 Admin** an einem Computer oder Telefon, um die Kopplung abzuschließen

</div>

## Den Kopplungscode erzeugen

1. Öffnen Sie auf dem Fernseher **Einstellungen** unten in der Seitenleiste.
2. Wählen Sie **Mit einem Kalender koppeln**.
3. FreePlay zeigt einen vierstelligen Kopplungscode in großen Buchstaben neben einem QR-Code an.
4. Unter dem Code zeigt eine pulsierende Anzeige **Warte auf Bestätigung**, dass FreePlay auf den Abschluss der Kopplung wartet.

Derselbe Code funktioniert für den [Geplanten Modus](../scheduled-mode/index.md) in FreePlay Admin und für den Planmodus in B1 Admin. Der QR-Code und die Adresse **freeplay.church/pair** auf dem Bildschirm öffnen FreePlay Admin. Für den Planmodus ignorieren Sie sie und geben den Code wie unten beschrieben in B1 Admin ein.

## Den Code in B1 Admin eingeben

1. Gehen Sie in B1 Admin zu **Profil** > **Geräte** und klicken Sie auf **Bildschirm hinzufügen**.
2. Geben Sie die vier Buchstaben vom Fernseher unter **Kopplungscode** ein.
3. Wählen Sie unter **Pläne anzeigen für** den Planungstyp, dem dieser Bildschirm folgen soll, zum Beispiel „Sonntagsgottesdienst“.
4. Speichern Sie.

FreePlay prüft alle paar Sekunden, ob die Kopplung abgeschlossen ist. Sobald B1 Admin sie bestätigt, zeigt der Fernseher **Verbunden!** an und wechselt zum Bildschirm für den Plan-Download.

## Plan-Inhalte herunterladen

Nach der Kopplung lädt FreePlay den aktuellen Plan für diesen Planungstyp. Es zeigt:

- Den Namen des Plans und das Gottesdienstdatum
- Den Namen der Lektion, falls der Plan Lektionsinhalte enthält
- Eine Fortschrittsanzeige mit **Lade Element X von Y herunter**

Wenn alle Mediendateien heruntergeladen sind, erscheint die Schaltfläche **Plan starten**. Drücken Sie auf der Fernbedienung auf **Auswählen**, um die Wiedergabe zu starten.

:::tip
Der Plan aktualisiert sich automatisch jede Stunde, solange dieser Bildschirm geöffnet ist, und erneut jedes Mal, wenn FreePlay startet. Wenn jemand den Plan im Laufe des Tages ändert, übernimmt FreePlay die Änderungen selbstständig. Siehe [Heutigen Plan abspielen](./playing-todays-plan.md) für den Rest dieses Bildschirms.
:::

Wenn der Fernseher das Internet nicht erreichen kann, zeigt FreePlay stattdessen **Offline: Internetzugang ist derzeit nicht verfügbar**. Wurde der Plan früher heruntergeladen, können Sie mit der Schaltfläche **Start** trotzdem abspielen.

## Wenn die Kopplung fehlschlägt

Wenn FreePlay keinen Kopplungscode erzeugen kann (zum Beispiel wegen eines Netzwerkproblems), sehen Sie eine Fehlermeldung mit einer Schaltfläche **Erneut versuchen**. Stellen Sie sicher, dass der Fernseher mit dem Internet verbunden ist, und versuchen Sie es erneut.

:::warning
Kopplungscodes laufen nach 15 Minuten ab. FreePlay zeigt automatisch einen neuen Code an, sobald der alte abläuft, und Sie können jederzeit **Neuen Code erzeugen** auswählen. Funktioniert der eingegebene Code nicht, verwenden Sie den Code, den der Fernseher jetzt anzeigt.
:::

## Verwandte Artikel

- **[Überblick über den Planmodus](./index.md)** - Wie sich der Planmodus vom Geplanten Modus unterscheidet
- **[Heutigen Plan abspielen](./playing-todays-plan.md)** - Den Plan starten, aktuell halten und den Planmodus ausschalten
- **[Einen Bildschirm koppeln](../scheduled-mode/pairing-a-screen.md)** - Denselben Fernseher stattdessen in FreePlay Admin mit einem Kalender koppeln
- **[Inhalte abspielen](../content-providers/playing-content.md)** - Player-Steuerung für die Plan-Wiedergabe

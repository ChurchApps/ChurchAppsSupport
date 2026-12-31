---
title: "Druckereinrichtung"
description: "Richten Sie einen Netzwerk-Etikettendrucker von Brother QL, Zebra oder einen anderen für B1-Checkin-Kioske ein: Drucker im WLAN finden oder seine IP-Adresse eingeben, einen Testdruck ausführen, das Diagnoseprotokoll lesen und die Auswahl speichern."
---

# Druckereinrichtung

<div class="article-intro">

B1 Church Checkin kann Namensschilder und Abholzettel für Eltern auf einem Netzwerk-Etikettendrucker drucken. Die Einrichtung des Druckers ist optional -- Sie können die App ohne Drucker nur zur Erfassung der Anwesenheit nutzen.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- [Melden Sie sich](./logging-in.md) in der App B1 Church Checkin an und wählen Sie Ihre Gemeinde aus
- Verbinden Sie einen kompatiblen Netzwerk-Etikettendrucker mit demselben WLAN-Netzwerk wie das Tablet

</div>

## Unterstützte Drucker und Etiketten {#supported-printers-and-labels}

Der Kiosk druckt über das lokale Netzwerk (WLAN) auf diese Drucker:

- **Brother-QL-Etikettendrucker** mit Netzwerkunterstützung, etwa QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W und QL-580N.
- **Zebra-Etikettendrucker** mit Netzwerkunterstützung.
- **Andere Netzwerk-Etikettendrucker**, die die Druckersprache ZPL oder TSPL verstehen, mit 203 oder 300 dpi. Die meisten anderen Marken verwenden eine der beiden.
- **Netzwerk-Bondrucker**, die ESC/POS verstehen und 80-mm-Rollen verwenden. Jedes Etikett wird als Streifen über die Rolle gedruckt.

Die Suche findet Brother-QL- und Zebra-Drucker. Fügen Sie andere Drucker hinzu, indem Sie [die IP-Adresse eingeben](#entering-a-printer-by-ip-address). Das Handbuch Ihres Druckers sagt, welche Sprache er versteht und welche Auflösung (dpi) er hat.

Drucker, die nur über USB oder nur über Bluetooth angeschlossen werden, werden nicht unterstützt; der Drucker muss eine IP-Adresse im selben Netzwerk wie das Tablet haben.

Die Standardvorlage für Etiketten von B1 Checkin ist für Etiketten im Format **1,1" x 3,5"** ausgelegt. Wenn Sie einen **Brother-QL-Drucker** verwenden, müssen Sie **Brother DK-1201**-Etiketten (1,1" x 3,5") verwenden. Brother-Drucker erkennen die Etikettengröße anhand der im Drucker eingelegten Rolle -- passt die Rolle nicht zur Vorlagengröße, druckt der Drucker nicht. Verwenden Sie keine andere Größe.

Legen Sie bei einem Zebra- oder anderen Etikettendrucker 1.1" x 3.5"-Etiketten ein und führen Sie vor dem ersten Druck die eigene Etikettenkalibrierung des Druckers aus, damit er weiß, wo jedes Etikett beginnt.

[Brother DK-1201 kompatible Etiketten -- 12 Rollen (Amazon)](https://www.amazon.com/dp/B0716XB6JG?tag=signpresenter-20)

Empfehlungen zur Hardware finden Sie unter [Check-In: Empfohlene Hardware](../../b1-admin/attendance/check-in.md#recommended-hardware).

## Auf die Druckereinstellungen zugreifen

Sie können den Bildschirm **Drucker auswählen** jederzeit über das Menü **Admin-Einstellungen** öffnen:

1. Tippen Sie **siebenmal** hintereinander schnell (innerhalb von zwei Sekunden) auf das **Gemeindelogo** in der Kopfzeile.
2. Ist eine Kiosk-PIN festgelegt, geben Sie die PIN ein, wenn Sie dazu aufgefordert werden.
3. Tippen Sie auf dem Bildschirm Admin-Einstellungen auf **Drucker wechseln**.

Sobald ein Gottesdienst ausgewählt ist, können Sie auch auf den kleinen **Druckerstatus** am rechten Rand der Kopfzeile tippen (PIN erforderlich, falls festgelegt), um direkt zu diesem Bildschirm zu gelangen.

:::info
Auf einem iPad fragt der erste Suchlauf nach der Berechtigung, Geräte im **lokalen Netzwerk** zu finden. Tippen Sie auf **Erlauben**; ohne diese Berechtigung kann der Suchlauf keine Drucker sehen.
:::

## Nach Druckern suchen

Wenn sich der Bildschirm der Druckereinstellungen öffnet, durchsucht die App automatisch Ihr lokales Netzwerk nach kompatiblen Druckern. Während der Suche sehen Sie eine Ladeanzeige mit der Meldung **Suche nach Druckern ...**.

Nach Abschluss der Suche sehen Sie eine Liste der gefundenen Drucker. Jede Zeile zeigt:

- Den Namen des **Druckermodells**, zum Beispiel *Brother QL-820NWB*
- Die **IP-Adresse** des Druckers in Ihrem Netzwerk

Am unteren Ende der Liste steht immer die Option **Kein Drucker**. Tippen Sie oben rechts auf **Erneut suchen**, um erneut zu suchen, etwa nachdem Sie einen Drucker eingeschaltet haben.

Wird nichts gefunden, erscheint oberhalb der Liste der Hinweis **Keine Drucker in diesem Netzwerk gefunden**, und die Zeile **IP-Adresse eingeben** erklärt, dass Sie stattdessen die Adresse des Druckers eingeben können.

:::warning
Tablet und Drucker müssen für die Suche im selben lokalen Netzwerk verbunden sein, damit der Drucker gefunden wird. Wird Ihr Drucker nicht angezeigt, prüfen Sie, ob beide Geräte im selben WLAN sind und der Drucker eingeschaltet ist, oder [geben Sie ihn über seine IP-Adresse ein](#entering-a-printer-by-ip-address).
:::

## Einen Drucker über die IP-Adresse eingeben {#entering-a-printer-by-ip-address}

Findet die Suche Ihren Drucker nicht (manche Netzwerke blockieren die Druckererkennung, und die Suche sucht nur nach Brother-QL- und Zebra-Modellen), können Sie ihn über seine IP-Adresse hinzufügen. Die Adresse finden Sie auf dem Ausdruck der Netzwerkeinstellungen des Druckers oder auf seinem Display.

1. Tippen Sie unter der Druckerliste auf **IP-Adresse eingeben**.
2. Geben Sie die **IP-Adresse** des Druckers ein, zum Beispiel `192.168.1.50`.
3. Tippen Sie unter **Druckermodell** auf Ihr Modell:
   - **Brother** QL-1110NWB, QL-1115NWB, QL-820NWB, QL-810W, QL-720NW, QL-710W oder QL-580N
   - **Zebra Printer**
   - Für einen anderen Etikettendrucker seine Sprache und Auflösung: **ZPL 203 dpi**, **ZPL 300 dpi**, **TSPL 203 dpi** oder **TSPL 300 dpi**
   - Für einen Bondrucker **ESC/POS 80 mm**
4. Tippen Sie auf **Diesen Drucker verwenden**. Die Schaltfläche bleibt deaktiviert, bis die Adresse eine gültige IP-Adresse ist.

Der Drucker wird zur Liste hinzugefügt und ausgewählt. Führen Sie einen [Testdruck](#test-printing) durch und tippen Sie dann auf **Speichern und neu starten**. Ein auf diesem Weg eingegebener Drucker bleibt beim nächsten Öffnen der Druckereinstellungen in der Liste, auch wenn die Suche ihn nicht findet.

Mit ZPL, TSPL oder ESC/POS gewählte Drucker müssen rohen Netzwerkdruck über Port 9100 annehmen, was der übliche Standard ist. Wenn das Testetikett die falsche Größe hat, probieren Sie die andere Auflösung. Druckt er Programmzeilen oder gar nichts, probieren Sie die andere Sprache.

:::info
Die Auswahl ZPL, TSPL und ESC/POS setzt eine aktuelle Installation von B1 Church Checkin voraus. Eine ältere Installation zeigt sie unter Umständen nicht an oder listet sie auf, druckt dann aber nicht. Aktualisieren Sie die App in beiden Fällen über den App Store.
:::

:::tip
Geben Sie dem Drucker in Ihrem Router eine feste (statische) IP-Adresse, damit sich die Adresse nicht ändert und der Kiosk weiterhin druckt.
:::

## Einen Drucker auswählen

1. Tippen Sie auf den Drucker, den Sie verwenden möchten. Die ausgewählte Zeile ist mit einem Häkchen hervorgehoben.
2. Um ohne physischen Drucker zu drucken (zum Testen oder im reinen Anwesenheitsmodus), wählen Sie **Kein Drucker**.

## Testdruck {#test-printing}

Prüfen Sie vor dem Speichern Ihrer Auswahl, ob die Verbindung funktioniert:

1. Wählen Sie einen Drucker aus der Liste.
2. Tippen Sie unten auf dem Bildschirm auf **Testdruck**.
3. Die App speichert die Auswahl und sendet ein Test-Etikett mit der Aufschrift **B1 Check-in · Test label**. Ist der Drucker richtig angeschlossen, druckt er innerhalb weniger Sekunden. Prüfen Sie, ob der Text auf dem Etikett ausgerichtet und lesbar ist.

Kann das Etikett nicht gesendet werden, erscheint ein Fenster **Etiketten benötigen Aufmerksamkeit**. Prüfen Sie den Drucker und tippen Sie dann auf **Drucken erneut versuchen**, oder tippen Sie auf **Ohne Drucken fortfahren**, um es zu schließen.

**Test Print** ist nicht verfügbar, solange **No Printer** ausgewählt ist.

:::tip
Führen Sie nach der Auswahl eines Druckers immer einen Testdruck durch, um die Verbindung vor dem nächsten Gottesdienst zu bestätigen.
:::

## Das Diagnoseprotokoll lesen

Tippen Sie unter der Druckerliste auf **Diagnose**, um das Druckerprotokoll aufzuklappen. Es listet in umgekehrter Reihenfolge, neueste zuerst, jeden Druckauftrag auf, den dieses Tablet ausgeführt hat -- Testdrucke, Check-ins von Familien, Drucke nach QR-Scan und Nachdrucke beim Check-out -- mit der Anzahl der erzeugten Etiketten und allen Status- oder Fehlermeldungen des Treibers. Tippen Sie auf **Teilen**, um das Protokoll per E-Mail oder Nachricht zu senden, wenn Sie mit dem Support arbeiten, oder auf **Leeren**, um es zu löschen.

## Auswahl speichern

Wenn Sie mit Ihrer Druckerauswahl zufrieden sind:

1. Tippen Sie unten auf dem Bildschirm auf **Speichern und neu starten**.
2. Die App speichert Ihre Druckerauswahl und startet neu, um die Einstellungen zu übernehmen. Sie meldet sich automatisch wieder an und kehrt zum Bildschirm der Gottesdienste zurück.

Ihre Druckerauswahl bleibt über Neustarts der App erhalten und übersteht das Abmelden. Sie müssen sie nur erneut einrichten, wenn Sie den Drucker wechseln möchten.

## Druckerstatus in der Kopfzeile {#the-printer-status-dot}

Sobald ein Gottesdienst ausgewählt ist, sitzt auf den Kiosk-Bildschirmen am rechten Rand der Kopfzeile ein kleiner Punkt mit einem kurzen Status:

| Status | Punkt | Bedeutung |
|---|---|---|
| **Letzter Druck OK** | Grün | Der letzte Etikettendruckauftrag wurde erfolgreich gedruckt. |
| **Erkannt** | Grün | Der Kiosk hat den ausgewählten Drucker im Netzwerk gefunden. Solange der Suchbildschirm (bzw. an einer Auscheck-Station das Auscheck-Tastenfeld) angezeigt wird, sucht der Kiosk etwa einmal pro Minute nach dem Drucker. Über IP-Adresse eingegebene Drucker werden auf diese Weise nicht geprüft. |
| **Nicht erkannt** | Gelb | Die letzte Netzwerkprüfung hat den Drucker unter seiner IP-Adresse nicht gefunden. |
| **Druckfehler** / **Scan fehlgeschlagen** | Rot | Der Drucker meldete einen Fehler oder die Netzwerkprüfung ist fehlgeschlagen. |
| **Konfiguriert** | Gelb | Ein Drucker ist ausgewählt, wurde aber noch nicht geprüft oder verwendet. Ein über IP-Adresse eingegebener Drucker zeigt diesen Status, bis sein erstes Etikett gedruckt wird. |
| **Kein Drucker** | Gelb | Auf diesem Tablet ist **Kein Drucker** ausgewählt. |
| **Web · kein Druck** | Gelb | Der Kiosk läuft in einem Webbrowser, der keine Etiketten drucken kann. |

Tippen Sie auf die Anzeige, um die Druckereinstellungen zu öffnen. Sie können den Drucker auch unter [Stationsdiagnose](./admin-settings.md#station-diagnostics) testen. Wenn keine Etiketten mehr gedruckt werden, beginnen Sie dort; siehe [Etiketten werden nicht gedruckt](./troubleshooting.md#labels-are-not-printing).

:::info
Wenn Sie den Kiosk an einen anderen Ort bringen oder Ihre Netzwerkeinrichtung ändern, öffnen Sie die Druckereinstellungen, um erneut nach Druckern zu suchen und Ihre Auswahl zu aktualisieren.
:::

## Nächste Schritte

Mit konfiguriertem Drucker können Sie mit dem Check-in beginnen. Den vollständigen Ablauf erklärt der [Check-in-Ablauf](../check-in/index.md), beginnend mit [Gottesdienst auswählen](../check-in/selecting-service.md). Um eigene Namensschilder und Abholzettel zu gestalten, siehe den [Etikettengestalter](../../b1-admin/attendance/labels.md).

## Verwandte Artikel

- [Check-in abschließen](../check-in/completing-checkin.md#label-printing) -- welche Etiketten gedruckt werden und was darauf steht
- [Fehlerbehebung und Offline-Verhalten](./troubleshooting.md)
- [Admin-Einstellungen und Kiosk-PIN](./admin-settings.md)

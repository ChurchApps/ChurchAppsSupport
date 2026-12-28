---
title: "Fehlerbehebung und Verhalten ohne Internet"
sidebar_label: "Fehlerbehebung"
description: "Beheben Sie häufige Probleme am B1-Checkin-Terminal: keine Gottesdienste, fehlgeschlagene Suchen, Etiketten, die nicht gedruckt werden, Kamerazugriff, verlorene PINs und was das Terminal ohne Internet kann und was nicht."
---

# Fehlerbehebung und Verhalten ohne Internet

<div class="article-intro">

Die meisten Probleme am Terminal lassen sich auf eine von drei Ursachen zurückführen: Das Tablet hat seine Internetverbindung verloren, der Drucker ist nicht erreichbar oder in B1 Admin ist noch etwas nicht eingerichtet. Diese Seite listet die Meldungen auf, die das Terminal anzeigt, erklärt, was jede bedeutet, und was Sie dagegen tun können.

</div>

## Das Terminal braucht eine Internetverbindung

B1 Church Checkin kommuniziert bei jedem Schritt mit den Servern von ChurchApps: beim Laden der Gottesdienste, bei der Suche nach Familien, beim Speichern von Check-ins und beim Erfassen von Abholungen. Check-ins werden **nicht** offline zwischengespeichert. Fällt das WLAN während des Gottesdienstes aus, können Familien erst wieder einchecken, wenn es zurück ist, und alles, was sie während des Ausfalls antippen, wird nicht erfasst. Eine Station mit assistiertem Check-in kann eine [Warteliste](#keeping-a-waiting-list-during-an-outage) führen, damit die Mitarbeitenden wissen, wen sie nach der Wiederverbindung einchecken müssen.

Der Kiosk zeigt **Alles erledigt!** und druckt Etiketten erst, nachdem der Server den Check-in bestätigt hat, sodass eine Familie nie mit Etiketten für einen nicht gespeicherten Check-in geht.

Das Terminal bewahrt auf dem Tablet Folgendes auf, damit es sich sauber erholen kann:

- Das **Anmeldetoken**, die ausgewählte Gemeinde, den Drucker, die PIN und die Einstellungen der Station, sodass es ohne Rückfragen neu startet.
- Die Einstellungen der Gemeinde für **Logo, Farben und Leerlaufbildschirm**, damit es beim Wiederverbinden weiterhin richtig aussieht.
- Die zuletzt geladenen **Etikettenvorlagen**, damit Etiketten mit Ihrem Entwurf gedruckt werden, falls der Download der Vorlage bei einem Start fehlschlägt.

Startet das Tablet ohne Verbindung, kann der Startbildschirm sich nicht anmelden und zeigt stattdessen den Anmeldebildschirm. Stellen Sie die Verbindung wieder her und öffnen Sie die App erneut, anstatt das Passwort erneut einzugeben; die gespeicherte Anmeldung ist weiterhin auf dem Tablet.

### Warteliste während eines Ausfalls führen {#keeping-a-waiting-list-during-an-outage}

Auf einer Station mit [assistiertem Check-in](./admin-settings.md#self-service-and-manned-stations) hat der Suchbildschirm eine Schaltfläche **Ankunftsliste**, die auch anzeigt, ob der Kiosk den Server erreichen kann. Kann der Kiosk den Server nicht erreichen, lautet die Schaltfläche **Offline**; sobald der Server wieder antwortet, lautet sie **Verbunden**. Warten Familien, zeigt sie die Anzahl an, zum Beispiel **Offline · 3 warten**.

1. Lassen Sie das angemeldete Tablet geöffnet und halten Sie Kinder bei ihren Erziehungsberechtigten.
2. Tippen Sie auf **Ankunftsliste**. Das Fenster **Warten auf Check-in** öffnet sich.
3. Geben Sie die **letzten vier Telefonziffern** jeder ankommenden Familie ein und tippen Sie auf **Zur Warteliste hinzufügen**. Die Liste zeigt die Uhrzeit jedes Eintrags und die Uhrzeit, zu der er abläuft.
4. Wenn der Kiosk **Verbunden** anzeigt, tippen Sie bei einem Eintrag auf **Suchen**. Der Kiosk führt eine Telefonsuche mit diesen Ziffern aus. Prüfen Sie, ob Sie den richtigen Haushalt haben und ob schon jemand eingecheckt ist, und checken Sie die Personen dann wie gewohnt ein.
5. Tippen Sie bei dem Eintrag auf **Entfernen**, sobald die Familie eingecheckt ist.

Die Warteliste dient nur als Erinnerung. Sie checkt niemanden ein, druckt keine Etiketten oder Abholcodes und erlaubt kein Auschecken. Sie speichert nur die letzten vier Telefonziffern, auf diesem Tablet, für höchstens zwei Stunden, und umfasst bis zu 50 Einträge. Mehrere Familien können dieselben letzten vier Ziffern haben, bestätigen Sie daher immer den Haushalt. Kann die Liste nicht gespeichert werden, zeigt das Fenster **Liste konnte nicht aktualisiert werden. Gerätespeicher prüfen oder eine Papierliste verwenden.**

Startet die Station neu, verbinden Sie sie erneut, melden Sie sich mit demselben Mitarbeiterkonto am selben Tablet an und wählen Sie die Gemeinde aus. Auf dem Gottesdienst-Bildschirm zeigt ein Gottesdienst mit Einträgen **Warteliste fortsetzen** mit der Anzahl; wählen Sie ihn und öffnen Sie die **Ankunftsliste** erneut. Abmelden löscht die Warteliste für alle Gottesdienste, schließen Sie sie daher vorher ab. Wechselt die Station zu Selbst-Check-in, wird die Liste ausgeblendet.

## Meldungen beim Start

Der Startbildschirm zeigt an, was er gerade tut: **Initialisierung ...**, **Suche nach Updates ...**, **Update wird heruntergeladen ...**, **Anmeldung ...** und **Gemeindedaten werden geladen ...**.

- Die App prüft bei jedem Start auf ein Update über die Luft (Over-the-Air) und installiert es, bevor sie weitermacht. Schlägt die Prüfung fehl (etwa wegen fehlender Verbindung), arbeitet sie mit der bereits installierten Version weiter.
- Startet das Tablet, bevor das WLAN bereit ist, zeigt es **Verbindung nicht möglich. Erneuter Versuch...** und versucht es alle 5 Sekunden erneut. Es behält seine Anmeldung und Stationseinrichtung, sodass Sie nichts tun müssen, außer zu warten.
- Ist die gespeicherte Anmeldung nicht mehr gültig, kehrt das Terminal zum [Anmeldebildschirm](./logging-in.md) zurück.

## Meldungen am Terminal und was zu tun ist

| Meldung | Wo | Ursache und Abhilfe |
|---|---|---|
| **Kein Zugriff auf den Check-in** | Auswahl der Gemeinde | Das Konto hat keine Gemeinde, in der es die Berechtigung **Checkin** oder **Anwesenheit bearbeiten** besitzt. Lassen Sie einen Administrator sie unter **Einstellungen > Rollen** hinzufügen – siehe [Konten für Check-in-Terminals](../../b1-admin/settings/roles-permissions.md#check-in-kiosk-accounts). Tippen Sie nach dem Hinzufügen auf **Abmelden** und melden Sie sich erneut an. |
| **Gottesdienste konnten nicht geladen werden.** | Bildschirm der Gottesdienste | Das Tablet konnte den Server nicht erreichen. Prüfen Sie das WLAN und tippen Sie auf **Erneut versuchen**. |
| **Noch keine Gottesdienste eingerichtet** | Bildschirm der Gottesdienste | In B1 Admin gibt es noch keine Gottesdienste. Siehe die [Anleitung zur Einrichtung der Anwesenheit](../../b1-admin/attendance/setup.md). |
| **Check-in für diesen Gottesdienst öffnet ...** / **Der Check-in ist für diesen Gottesdienst gerade nicht geöffnet.** | Bildschirm der Gottesdienste | Jede Gottesdienstzeit hat einen [Zeitplan für den Check-in](../../b1-admin/attendance/setup.md#setting-a-check-in-schedule), und alle Fenster sind geschlossen. Warten Sie, wählen Sie einen anderen Gottesdienst oder lassen Sie einen Administrator das Fenster erweitern. Achten Sie darauf, dass Uhr und Zeitzone des Tablets stimmen. |
| **Suche kann nicht abgeschlossen werden. Bitte versuchen Sie es erneut.** | Suche | Die Suchanfrage ist fehlgeschlagen. Prüfen Sie die Verbindung und tippen Sie auf **Erneut versuchen**. |
| **Keine Treffer gefunden** | Suche | Keine Person passt zu den eingegebenen Ziffern oder Buchstaben. Probieren Sie die andere Suchart oder erfassen Sie die Familie in B1 Admin. Erstbesucher können [Als Gast registrieren](../check-in/looking-up-members.md#registering-as-a-guest) verwenden, sofern dies aktiviert ist. |
| **Keine Haushaltsmitglieder gefunden** | Haushalt | Der Haushalt der Person wurde leer geladen. Prüfen Sie den Haushalt der Person in B1 Admin. |
| **Für diese Zeit sind keine Gruppen verfügbar** | Gruppe auswählen | Mit dieser Gottesdienstzeit sind keine Gruppen verknüpft. Siehe [Einrichtung der Anwesenheit](../../b1-admin/attendance/setup.md). |
| **Check-in noch nicht möglich** | Check-in abgeschlossen | Ein Raum ist voll, geschlossen, hat zu wenig Ehrenamtliche oder sein Fenster ist geschlossen. Tippen Sie auf **Räume wechseln** und wählen Sie einen anderen. Siehe [Volle Räume und Betreuungsschlüssel](../check-in/completing-checkin.md#full-rooms-and-volunteer-ratios). |
| **Check-in nicht bestätigt** | Check-in abgeschlossen | Der Kiosk konnte den Check-in nicht beim Server bestätigen, meist weil die Verbindung abgebrochen ist. Es werden keine Etiketten gedruckt. Lassen Sie die Kinder bei der Familie, tippen Sie auf **Zurück zur Suche**, suchen Sie die Familie erneut und prüfen Sie, ob jemand bereits **Bereits eingecheckt** anzeigt, bevor Sie sie erneut einchecken. Siehe [Wenn etwas schiefgeht](../check-in/completing-checkin.md#if-something-goes-wrong). |
| **Etiketten benötigen Aufmerksamkeit** | Nach Check-in, erneutem Drucken oder Testdruck | Der Check-in wurde gespeichert, die Etiketten konnten aber nicht an den Drucker gesendet werden. Prüfen Sie den Drucker und tippen Sie dann auf **Drucken erneut versuchen** (dadurch wird der gesamte Satz erneut gesendet, daher können manche Etiketten zweimal gedruckt werden) oder auf **Ohne Drucken fortfahren**. In einem Webbrowser steht dort, dass zum Drucken eine native Station nötig ist. |
| **Der Gast konnte nicht hinzugefügt werden. Bitte versuchen Sie es erneut.** | Gast hinzufügen | Der Personendatensatz konnte nicht gespeichert werden. Prüfen Sie die Verbindung und tippen Sie erneut auf **Gast hinzufügen**. |
| **Kein Code stimmt mit aktiven Check-ins überein.** | Scannen / Auschecken | Der Code wurde unter den heutigen aktiven Check-ins nicht gefunden. Siehe [Einen Check-in-Code per Telefon scannen](../check-in/scanning-codes.md). |
| **Registrierung fehlgeschlagen. Prüfen Sie die Verbindung und die Berechtigung „Einstellungen bearbeiten“.** | Station registrieren | Der Kiosk konnte sich nicht als verwaltete Station registrieren. Das angemeldete Konto benötigt **Kircheneinstellungen bearbeiten**. Siehe [Eine verwaltete Station registrieren](./admin-settings.md#registering-a-managed-station). |

## Etiketten werden nicht gedruckt {#labels-are-not-printing}

1. Sehen Sie sich den **Druckerstatus** am rechten Rand der Kopfzeile an, zum Beispiel **Letzter Druck OK**, **Nicht erkannt** oder **Druckfehler**. **Kein Drucker** bedeutet, dass auf diesem Tablet **Kein Drucker** ausgewählt ist. Siehe [Druckerstatus in der Kopfzeile](./printer-setup.md#the-printer-status-dot).
2. Öffnen Sie die [Druckereinstellungen](./printer-setup.md) (tippen Sie auf den Druckerstatus oder auf **Drucker wechseln** in den [Admin-Einstellungen](./admin-settings.md)) und tippen Sie auf **Testdruck** oder verwenden Sie **Testetikett drucken** in der [Stationsdiagnose](./admin-settings.md#station-diagnostics). Ein Testetikett sollte innerhalb weniger Sekunden gedruckt werden.
3. Schlägt der Test fehl:
   - Vergewissern Sie sich, dass der Drucker eingeschaltet ist und im **selben WLAN** wie das Tablet hängt. Das Terminal druckt über das Netzwerk, nicht über USB oder Bluetooth.
   - Tippen Sie auf **Erneut suchen**. Wird der Drucker nicht gefunden, [geben Sie ihn über seine IP-Adresse ein](./printer-setup.md#entering-a-printer-by-ip-address). Drucker, die bei jedem Einschalten vom Router eine neue Adresse erhalten, drucken erst wieder, wenn sie erneut ausgewählt werden. Geben Sie dem Drucker daher eine feste Adresse.
   - Brother-QL-Drucker drucken nur, wenn die eingelegte Rolle zur Etikettengröße passt, **DK-1201 (1,1" x 3,5")**. Eine falsche Rolle schlägt stillschweigend fehl.
   - Druckt ein ZPL-, TSPL- oder ESC/POS-Drucker Programmzeilen, nichts oder ein Etikett in falscher Größe, wählen Sie eine andere Sprache oder Auflösung. Siehe [Drucker über IP-Adresse eingeben](./printer-setup.md#entering-a-printer-by-ip-address).
   - Tippen Sie nach einer Änderung der Auswahl auf **Speichern und neu starten**.
4. Öffnen Sie unten in den Druckereinstellungen **Diagnose**, um das Druckprotokoll zu sehen. Es erfasst jeden Druckauftrag, wie viele Etiketten erzeugt wurden und jeden Fehler, den der Treiber des Druckers gemeldet hat. Tippen Sie auf **Teilen**, um das Protokoll an Ihren Support-Kontakt zu senden, oder auf **Leeren**, um neu zu beginnen.

Ist der Check-in abgeschlossen, aber keine Etiketten herausgekommen, und die Familie ist bereits gegangen, kann eine [Station mit assistiertem Check-in oder eine Auscheck-Station](../check-in/checking-out.md#reprinting-labels) ihre Etiketten über den Bildschirm zum Auschecken mit dem Sicherheitscode erneut drucken.

Hat ein Check-in **gar keine Etiketten** erzeugt, der Drucker aber funktioniert, sind bei den gewählten Gruppen wahrscheinlich **Namensschild drucken** oder **Abholung durch Eltern** nicht aktiviert. Ein Scan des Telefon-Check-ins zeigt dann **Sie sind eingecheckt! Keine Etiketten nötig.** Siehe [Etikettendruck](../check-in/completing-checkin.md#label-printing).

## Kameraprobleme

Der Scanner braucht Kamerazugriff. Beim ersten Öffnen fragt das Tablet nach der Berechtigung; tippen Sie auf **Zulassen**. Zeigt das Terminal **Für das Scannen von Check-in-Codes wird Kamerazugriff benötigt.**, tippen Sie auf **Kamera zulassen**. Fehlt diese Schaltfläche, wurde die Berechtigung dauerhaft verweigert: Öffnen Sie die Systemeinstellungen des Tablets, suchen Sie die App B1 Checkin und erlauben Sie dort die Kamera.

Zeigt die Kamera in die falsche Richtung, tippen Sie auf die Schaltfläche **Wechseln** in der Ecke der Kameraansicht. Sowohl der Scanner der Suche als auch der Scanner beim Auschecken starten mit der unter **Scanner-Kamera** in den [Admin-Einstellungen](./admin-settings.md#the-admin-settings-options) gewählten Kamera – standardmäßig **Vorne**, für ein Tablet, das zur Familie zeigt. Um die Kamera vor einem Gottesdienst zu prüfen, verwenden Sie **Kamera testen** in der [Stationsdiagnose](./admin-settings.md#station-diagnostics).

## Vergessene Kiosk-PIN

In der App gibt es kein Zurücksetzen der PIN. Löschen Sie die Daten der App oder deinstallieren und installieren Sie sie neu, dann [melden Sie sich an](./logging-in.md) und richten Sie die PIN erneut ein. Siehe [Das Terminal mit einer PIN schützen](./admin-settings.md#protecting-the-kiosk-with-a-pin).

## Eine registrierte Station hat sich selbst abgemeldet {#a-registered-station-signed-itself-out}

Eine [verwaltete Station](./admin-settings.md#registering-a-managed-station) kehrt zum Anmeldebildschirm zurück, wenn ihre Registrierung in B1 Admin unter **Live Check-in > Stationen** widerrufen wurde. Melden Sie sich mit einem Mitarbeiterkonto an und registrieren Sie das Tablet erneut, wenn es weiterlaufen soll. Hat sich ihr Modus von selbst geändert, hat ihn jemand auf dem Reiter **Stationen** geändert; die Station wechselt innerhalb von etwa 15 Sekunden.

## Das Terminal zeigt den falschen Gottesdienst, die falsche Gemeinde oder das falsche Erscheinungsbild

- **Falscher Gottesdienst** -- öffnen Sie die [Admin-Einstellungen](./admin-settings.md) und tippen Sie auf **Gottesdienst wechseln**.
- **Falsche Gemeinde** -- tippen Sie in den Admin-Einstellungen auf **Abmelden**, melden Sie sich an und wählen Sie die richtige Gemeinde.
- **Altes Logo oder alte Farben** -- tippen Sie auf **Gottesdienst wechseln** oder starten Sie die App neu, damit das Terminal das Design neu lädt. Siehe [Wann Änderungen am Erscheinungsbild wirksam werden](./kiosk-display.md#when-appearance-changes-take-effect).

## Hilfe erhalten

Schreiben Sie an [support@churchapps.org](mailto:support@churchapps.org) mit der **Versionsnummer** der App (unten auf dem Anmeldebildschirm und auf dem Bildschirm Admin-Einstellungen), dem Tablet-Modell, dem Druckermodell und einer Kopie des Protokolls **Diagnose**, falls das Problem den Druck betrifft.

## Verwandte Artikel

- [Druckereinrichtung](./printer-setup.md)
- [Admin-Einstellungen und Kiosk-PIN](./admin-settings.md)
- [Check-in abschließen](../check-in/completing-checkin.md)
- [Check-in-Sicherheit](../../b1-admin/attendance/checkin-safety.md)

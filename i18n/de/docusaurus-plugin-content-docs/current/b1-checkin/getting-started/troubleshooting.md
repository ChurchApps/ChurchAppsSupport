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

B1 Church Checkin spricht bei jedem Schritt mit den Servern von ChurchApps: beim Laden der Gottesdienste, bei der Suche nach Familien, beim Speichern von Check-ins und beim Senden von Textnachrichten an Eltern. Check-ins werden **nicht** offline zwischengespeichert. Fällt das WLAN während des Gottesdienstes aus, können Familien erst wieder einchecken, wenn es zurück ist, und alles, was sie während des Ausfalls antippen, wird nicht erfasst.

Das Terminal bewahrt auf dem Tablet Folgendes auf, damit es sich sauber erholen kann:

- Das **Anmeldetoken**, die ausgewählte Gemeinde, den Drucker, die PIN und die Einstellungen der Station, sodass es ohne Rückfragen neu startet.
- Die Einstellungen der Gemeinde für **Logo, Farben und Leerlaufbildschirm**, damit es beim Wiederverbinden weiterhin richtig aussieht.
- Die zuletzt geladenen **Etikettenvorlagen**, damit Etiketten mit Ihrem Entwurf gedruckt werden, falls der Download der Vorlage bei einem Start fehlschlägt.

Startet das Tablet ohne Verbindung, kann der Startbildschirm sich nicht anmelden und zeigt stattdessen den Anmeldebildschirm. Stellen Sie die Verbindung wieder her und öffnen Sie die App erneut, anstatt das Passwort erneut einzugeben; die gespeicherte Anmeldung ist weiterhin auf dem Tablet.

## Meldungen beim Start

Der Startbildschirm zeigt an, was er gerade tut: **Initialisierung ...**, **Suche nach Updates ...**, **Update wird heruntergeladen ...**, **Anmeldung ...** und **Gemeindedaten werden geladen ...**.

- Die App prüft bei jedem Start auf ein Update über die Luft (Over-the-Air) und installiert es, bevor sie weitermacht. Schlägt die Prüfung fehl (etwa wegen fehlender Verbindung), arbeitet sie mit der bereits installierten Version weiter.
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
| **Etwas ist nicht durchgegangen – bitte wenden Sie sich an eine ehrenamtlich tätige Person.** | Check-in abgeschlossen | Der Check-in oder der Etikettendruck ist fehlgeschlagen, meist weil die Verbindung abgebrochen ist. Das Terminal kehrt zum Suchbildschirm zurück; suchen Sie die Familie erneut und checken Sie sie noch einmal ein. Wer bereits gespeichert wurde, sieht **Bereits eingecheckt**. |
| **Der Gast konnte nicht hinzugefügt werden. Bitte versuchen Sie es erneut.** | Gast hinzufügen | Der Personendatensatz konnte nicht gespeichert werden. Prüfen Sie die Verbindung und tippen Sie erneut auf **Gast hinzufügen**. |
| **Kein Code stimmt mit aktiven Check-ins überein.** | Scannen / Auschecken | Der Code wurde unter den heutigen aktiven Check-ins nicht gefunden. Siehe [Einen Check-in-Code per Telefon scannen](../check-in/scanning-codes.md). |
| **Kein SMS-Anbieter konfiguriert** | Eltern rufen / Notfall-Rundnachricht | Die Gemeinde hat keinen Anbieter für Textnachrichten verbunden. Siehe [Eltern rufen und Notfall-Rundnachricht](../../b1-admin/attendance/checkin-safety.md#page-a-parent-and-emergency-broadcast). |

## Etiketten werden nicht gedruckt {#labels-are-not-printing}

1. Sehen Sie sich den **Statuspunkt des Druckers** am rechten Rand der Kopfzeile an. Grün bedeutet, dass der Drucker bereit meldet, rot, dass er einen Fehler meldet, und gelb, dass er noch nicht geantwortet hat. Fehlt der Punkt ganz, ist auf diesem Tablet **Kein Drucker** ausgewählt.
2. Öffnen Sie die [Druckereinstellungen](./printer-setup.md) (tippen Sie auf den Punkt oder auf **Drucker wechseln** in den [Admin-Einstellungen](./admin-settings.md)) und tippen Sie auf **Testdruck**. Ein Testetikett sollte innerhalb weniger Sekunden gedruckt werden.
3. Schlägt der Test fehl:
   - Vergewissern Sie sich, dass der Drucker eingeschaltet ist und im **selben WLAN** wie das Tablet hängt. Das Terminal druckt über das Netzwerk, nicht über USB oder Bluetooth.
   - Tippen Sie auf **Erneut suchen**. Wird der Drucker nicht gefunden, [geben Sie ihn über seine IP-Adresse ein](./printer-setup.md#entering-a-printer-by-ip-address). Drucker, die bei jedem Einschalten vom Router eine neue Adresse erhalten, drucken erst wieder, wenn sie erneut ausgewählt werden. Geben Sie dem Drucker daher eine feste Adresse.
   - Brother-QL-Drucker drucken nur, wenn die eingelegte Rolle zur Etikettengröße passt, **DK-1201 (1,1" x 3,5")**. Eine falsche Rolle schlägt stillschweigend fehl.
   - Tippen Sie nach einer Änderung der Auswahl auf **Speichern und neu starten**.
4. Öffnen Sie unten in den Druckereinstellungen **Diagnose**, um das Druckprotokoll zu sehen. Es erfasst jeden Druckauftrag, wie viele Etiketten erzeugt wurden und jeden Fehler, den der Treiber des Druckers gemeldet hat. Tippen Sie auf **Teilen**, um das Protokoll an Ihren Support-Kontakt zu senden, oder auf **Leeren**, um neu zu beginnen.

Ist der Check-in abgeschlossen, aber keine Etiketten herausgekommen, und die Familie ist bereits gegangen, kann eine [besetzte Station](../check-in/checking-out.md#reprinting-labels) ihre Etiketten über den Bildschirm zum Auschecken mit dem Sicherheitscode erneut drucken.

Hat ein Check-in **gar keine Etiketten** erzeugt, der Drucker aber funktioniert, sind bei den gewählten Gruppen wahrscheinlich **Namensschild drucken** oder **Abholung durch Eltern** nicht aktiviert. Ein Scan des Telefon-Check-ins zeigt dann **Sie sind eingecheckt! Keine Etiketten nötig.** Siehe [Etikettendruck](../check-in/completing-checkin.md#label-printing).

## Kameraprobleme

Der Scanner braucht Kamerazugriff. Beim ersten Öffnen fragt das Tablet nach der Berechtigung; tippen Sie auf **Zulassen**. Zeigt das Terminal **Für das Scannen von Check-in-Codes wird Kamerazugriff benötigt.**, tippen Sie auf **Kamera zulassen**. Fehlt diese Schaltfläche, wurde die Berechtigung dauerhaft verweigert: Öffnen Sie die Systemeinstellungen des Tablets, suchen Sie die App B1 Checkin und erlauben Sie dort die Kamera.

Zeigt die Kamera in die falsche Richtung, tippen Sie auf die Schaltfläche **Wechseln** in der Ecke der Kameraansicht. Der Scanner der Suche startet mit der **Frontkamera** (bei einem Tablet, das zur Familie zeigt); der Scanner beim Auschecken startet mit der **Rückkamera**.

## Vergessene Kiosk-PIN

In der App gibt es kein Zurücksetzen der PIN. Löschen Sie die Daten der App oder deinstallieren und installieren Sie sie neu, dann [melden Sie sich an](./logging-in.md) und richten Sie die PIN erneut ein. Siehe [Das Terminal mit einer PIN schützen](./admin-settings.md#protecting-the-kiosk-with-a-pin).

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

---
title: "Serververwaltung"
description: "Nur für Server.Admin-Benutzer: Zwei-Faktor-Anmeldung zurücksetzen, Konten übernehmen, Commons moderieren und Kirchen-E-Mails in B1 Admin freigeben."
---

# Serververwaltung

<div class="article-intro">

Die Funktionen zur Serververwaltung in ChurchApps stehen nur Benutzern mit der Berechtigung **Server.Admin** zur Verfügung. Diese Werkzeuge dienen dem Betrieb der Plattform, dem Support und der Fehlersuche über alle Gemeinden im System hinweg.

</div>

:::warning Zugriff eingeschränkt
Die auf dieser Seite beschriebenen Funktionen erfordern die Berechtigung **Server.Admin** und stehen regulären Gemeindeadministratoren nicht zur Verfügung. Sie sind ausschließlich für Plattformbetreiber und Supportmitarbeitende bestimmt.
:::

## Zugriff auf die Serververwaltung

Benutzer mit der Berechtigung Server.Admin können das Panel der Serververwaltung über B1 Admin aufrufen:

1. Melden Sie sich unter [admin.b1.church](https://admin.b1.church) an.
2. Öffnen Sie das [Sprungmenü](../b1-admin/introduction.md#getting-around-with-the-jump-menu), klappen Sie **Settings** (Einstellungen) auf und klicken Sie auf **Server Admin**. (Sie können auch direkt `admin.b1.church/admin` aufrufen.)
3. Das Panel der Serververwaltung listet seine Bereiche links in drei Gruppen auf: **Directory** (Verzeichnis: Churches, Users, Impersonate User), **Operations** (Betrieb: Today, Background Jobs, Commons, Scorecard) und **System** (Translation Lookups, Server Health, Database Migrations)

## Heute {#today}

Der Bereich **Today** zeigt, was jetzt eine Person braucht. Bisher ist eines der sechs Felder in Gebrauch: **Scheduled jobs**. Die anderen zeigen **Not watched yet**.

**Scheduled jobs** zeigt **All ran on time** oder die Anzahl der Aufgaben, die Aufmerksamkeit brauchen. Aufgaben, die angehalten wurden oder wiederholt fehlschlagen, sind unterhalb der Felder aufgeführt, jeweils mit Angabe, wo sie laufen (**AWS** oder **GitHub**), und ihrem letzten Erfolg. Wenn die Prüfung selbst fehlschlägt, zeigt das Feld **Couldn't check** bzw. **Couldn't check GitHub**, damit eine fehlgeschlagene Prüfung nie wie eine gute Nachricht aussieht. Die Seite aktualisiert sich alle 5 Minuten.

Die GitHub-Aufgaben werden nur auf dem Produktionsserver von ChurchApps geprüft, der außerdem den Support einmal per E-Mail benachrichtigt, wenn eine davon nicht mehr erfolgreich läuft. Die Daten stammen von [`GET /membership/serverHealth/today`](./api/endpoints/membership.md#server-health).

## Zwei-Faktor-Anmeldung zurücksetzen

Wenn ein Benutzer die [Zwei-Faktor-Anmeldung](../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktiviert hat und sowohl sein Telefon als auch seine Backup-Codes verloren hat, kann ein Server-Admin sie deaktivieren:

1. Öffnen Sie im Panel der Serververwaltung den Bereich **Users** und suchen Sie den Benutzer.
2. Benutzer mit aktivierter Zwei-Faktor-Anmeldung zeigen ein Abzeichen **Two-factor on** an. Klicken Sie daneben auf **Reset 2FA**.
3. Bestätigen Sie die Abfrage. Tun Sie dies erst, nachdem Sie geprüft haben, mit wem Sie sprechen.

Der Benutzer kann sich danach nur mit seinem Passwort anmelden und die Zwei-Faktor-Anmeldung in seinem Profil erneut einrichten. Zurücksetzungen werden im Audit-Log als `mfa_reset` protokolliert. Der Endpunkt lautet `POST /membership/users/mfa/reset/:userId` und erfordert Server.Admin.

## Identitätsübernahme (Impersonation)

Mit der Identitätsübernahme können Server-Admins sich für Support- und Fehlersuchzwecke als ein anderer Benutzer anmelden. Das ist hilfreich, wenn Probleme untersucht werden, die Benutzer gemeldet haben, oder wenn Gemeinden bei der Konfiguration ihres Systems unterstützt werden.

### So übernehmen Sie die Identität eines Benutzers

1. Öffnen Sie den Bereich **Impersonate User** im Panel der Serververwaltung.
2. Geben Sie den Namen oder die E-Mail-Adresse des Benutzers in das Suchfeld ein.
3. Klicken Sie auf **Search** oder drücken Sie die Eingabetaste.
4. Klicken Sie in den Suchergebnissen auf den Benutzer, dessen Identität Sie übernehmen möchten.
5. Bestätigen Sie die Übernahme im angezeigten Dialog.
6. Sie sind danach als dieser Benutzer angemeldet und werden zu dessen Konto weitergeleitet.

### Wichtige Hinweise

- Die Übernahme erzeugt eine neue Sitzung mit den Berechtigungen und dem Gemeindezugang des Zielbenutzers.
- Ihre ursprüngliche Administrator-Sitzung endet, sobald Sie die Identität eines anderen Benutzers übernehmen.
- Alle Aktionen, die während der Übernahme ausgeführt werden, werden im Prüfprotokoll erfasst.
- Um zu Ihrem Administratorkonto zurückzukehren, melden Sie sich ab und mit Ihren Zugangsdaten wieder an.
- Nutzen Sie die Übernahme nur, wenn sie für den Support nötig ist, und informieren Sie die Benutzer immer, wenn Sie auf ihre Konten zugreifen.

### API-Endpunkt

Die Funktion zur Identitätsübernahme basiert auf dem Endpunkt `/users/:userId/impersonate` der Membership-API. Technische Einzelheiten finden Sie unter [Membership-Endpunkte](/docs/developer/api/endpoints/membership#users).

### Sicherheitsaspekte

- Die Identitätsübernahme erfordert die Berechtigung Server.Admin — diese Berechtigung sollte sparsam und nur vertrauenswürdigen Plattformbetreibern erteilt werden.
- Alle Ereignisse der Identitätsübernahme werden mit der ID des Administrators und der ID des Zielbenutzers protokolliert.
- Gemeinden werden nicht benachrichtigt, wenn eine Identitätsübernahme stattfindet. Legen Sie daher klare Richtlinien fest, wann und wie diese Funktion eingesetzt werden darf.
- Erwägen Sie, Ereignisse der Identitätsübernahme in Ihrem Ticketsystem für den Support zu dokumentieren, um die Nachvollziehbarkeit sicherzustellen.

## Moderation von Commons

Commons ist die gemeinsame Moderationswarteschlange für nutzerseitig eingereichte Inhalte über mehrere Produkte hinweg. WorshipCommons-Lieder, Lessons.church-Lektionen, FreeShow-Vorlagen und Vorlagen des Website-Builders von B1 laufen alle über dieselbe Warteschlange, statt über getrennte Prüfwerkzeuge für jedes Produkt.

### Auf Commons zugreifen

1. Wählen Sie im Panel der Serververwaltung links in der Liste **Commons**.
2. Sie sehen drei Unter-Tabs: **Queue** (Warteschlange), **Reports** (Meldungen) und **Assets** (Inhalte).

Eine eingeschränkte Rolle **Musikbearbeitung** kann ebenfalls den Tab Queue sehen, ist aber daran gehindert, Einreichungen zu genehmigen, die die Rechte oder die Lizenzierung eines Liedes ändern.

### Warteschlange

Die Queue listet alle ausstehenden Einreichungen aller Produkte auf, filterbar nach Produkt und Inhaltstyp. Jede Zeile zeigt an, ob die Einreichung ein neuer Inhalt, eine Änderung durch den ursprünglichen Autor oder eine Änderung durch einen Dritten ist, außerdem die bisherige Genehmigungsbilanz der einreichenden Person und wie lange die Einreichung wartet (sie wird markiert, sobald sie 72 Stunden überschreitet).

Klicken Sie auf **Review**, um eine Seitenleiste mit Unterschieden auf Feldebene, Dateivorschauen und einer eingebetteten, schreibgeschützten Vorschau des Eintrags zu öffnen. Mit den Tastenkürzeln **a** / **r** genehmigen oder lehnen Sie ab; mit **j** / **k** wechseln Sie zur nächsten bzw. vorherigen Einreichung, ohne die Seitenleiste zu verlassen. Beim Ablehnen müssen Sie einen Grund (zum Beispiel Qualität, Dublette, Lizenzierung, CCLI, KI oder themenfremd) und eine Notiz angeben.

### Meldungen

Der Tab Reports bearbeitet Urheberrechts- und Richtlinien-/Qualitätsmeldungen zu bereits veröffentlichten Inhalten. Sie sind in die getrennten Warteschlangen Copyright und Policy & Other sowie in den Verlauf Resolved aufgeteilt. Übernehmen Sie eine Meldung, um mit der Bearbeitung zu beginnen, und schließen Sie sie dann mit einer Entscheidung (upheld, dismissed oder duplicate) und einer Maßnahme (none, unpublish oder remove) ab.

### Inhalte

Der Tab Assets ist eine durchsuchbare Übersicht veröffentlichter Inhalte mit Aktionen, um einen Inhalt **Feature** (auf der Startseite des Produkts hervorzuheben), ihn **Unpublish** / **Republish** (zurückzuziehen bzw. wieder zu veröffentlichen) oder ihn **Remove** (mit einem Grund zu Urheberrecht oder Richtlinie) zu entfernen.

Speziell für Lieder ist dies auch der Ort, an dem ein Lied **Sunday-ready** wird, das Abzeichen, das Gemeinden in der Liedsuche der B1 Admin sehen: Ein Prüfer öffnet den Inhalt und markiert jede veröffentlichte Tonart als **Listened**, sobald er sie durchgehört und bestätigt hat, dass Noten, Akkorde und Folien vollständig vorhanden sind. Ein Lied wird erst dann Sunday-ready, wenn jede Tonart abgehakt ist.

:::info
Die Moderation von Commons ist nur für Mitarbeitende bestimmt — einzelne Gemeinden sehen diese Warteschlange nie. Die einzige Stelle, an der die B1-Administration einer Gemeinde mit Commons-Daten in Berührung kommt, ist der Bereich „WorshipCommons — kostenlos“ in der [Liedsuche](/docs/b1-admin/serving/songs#free-songs-from-worshipcommons). Dort erscheinen nur veröffentlichte Lieder.
:::

### Autoren {#writers}

Der Reiter Writers verbindet das ChurchApps-Konto eines Songwriters mit seiner Autorenseite auf WorshipCommons. Suchen Sie nach dem Autor, klicken Sie dann auf **Link account** und wählen Sie das Konto, oder auf **Unlink**, um die Verbindung zu entfernen. Das verknüpfte Konto kann die Biografie, Links und Support-Links der Autorenseite bearbeiten. Verwenden Sie dies für Mitautoren: Wer noch keinen Autoreneintrag hat, kann über seinen vollständigen Namen in der Urheberangabe verknüpft werden.

Die zugrunde liegende Datenstruktur und den Lebenszyklus von Einreichungen finden Sie auf der Seite [Architektur von Content Commons](/docs/developer/architecture/commons).

## Genehmigung von E-Mails an Gruppen

Gemeinden können von Gemeinde verfasste E-Mails (E-Mails an Gruppen, Nachfass-E-Mails aus Formularen, E-Mails aus Workflows und Einladungen zu Konten) erst versenden, nachdem ein Server-Admin sie genehmigt hat. So wird verhindert, dass von Bots registrierte Gemeinden die gemeinsame Absenderadresse von ChurchApps für Spam missbrauchen.

1. Wählen Sie im Panel der Serververwaltung links in der Liste **Churches**.
2. Jede Gemeinde zeigt einen Chip **Group Email**: **Approved** (grün) oder **Not approved** (umrandet).
3. Klicken Sie auf den Chip und bestätigen Sie, um die Gemeinde zu genehmigen oder eine Genehmigung zu widerrufen.

Mitarbeitende einer Gemeinde beantragen die Genehmigung über die Schaltfläche **Request review** im Dialog Send Email der B1-Administration. Die Anfrage wird an die Support-Adresse gesendet und enthält den Namen der Gemeinde, ihre ID, das Registrierungsdatum, den Standort und die anfragende Person. Eine Gemeinde kann einmal pro Woche eine Anfrage stellen. Das tägliche Kontingent und die automatische Pausierung bei Bounces und Beschwerden finden Sie unter [Limits für von Gemeinden verfasste E-Mails](/docs/developer/architecture/notifications#church-authored-email-limits).

## Scorecard {#scorecard}

Der Bereich **Scorecard** hat die Nutzungstrends ersetzt. Er enthält für jeden der letzten 12 vollständigen Monate eine Zeile:

- **Angemeldet** -- Gemeinden, in denen sich jemand bei B1 Admin, B1, Lessons.church oder FreePlay angemeldet hat, mit einer Anzahl für jedes Produkt. FreePlay-TVs zählen ebenfalls.
- **FreeShow** -- eine Schätzung, da FreeShow keine Anmeldung hat: Computer, die es in diesem Monat geöffnet haben, aus Google Analytics, geteilt durch 3.
- **Aktive Gemeinden** -- angemeldete Gemeinden plus die FreeShow-Schätzung.
- **Länder** -- wo die angemeldeten Gemeinden liegen.
- **Neu und geblieben** -- von den Gemeinden, die sich in diesem Monat registriert haben, wie viele sich an mindestens 5 Tagen in ihren ersten 90 angemeldet haben. Die Spalte bleibt leer, bis alle ihre 90 Tage hinter sich haben.
- **Kosten pro Gemeinde** und **Vergleichswert pro Gemeinde** -- was es kostet, jede aktive Gemeinde zu betreuen, neben dem, was eine durchschnittliche Gemeinde für ähnliche Werkzeuge zahlen würde.

Zeigen Sie auf eine unterstrichene Zahl, um zu sehen, wie sie berechnet wurde. **Was die Zahlen bedeuten** unter der Tabelle erklärt jede Spalte. Die Spalten, die von FreeShow abhängen, bleiben leer, bis Google Analytics auf dem Server verbunden ist.

## Bericht über neue Gemeinden {#new-churches-report}

Um zu sehen, wie viele neue Gemeinden B1 weiterhin nutzen, öffnen Sie in B1 Admin `/admin/report/newChurches`. Dafür gibt es keinen Menüeintrag. Wählen Sie ein **Start Date** und eine **Application**; der Bericht zeigt dann für jeden Monat:

- wie viele Gemeinden sich angemeldet haben
- wie viele an einem anderen Tag zurückgekehrt sind
- wie viele an 5 oder mehr Tagen angemeldet waren
- wie viele in einem späteren Monat angemeldet waren

Der neueste Monat wirkt immer niedrig, weil diese Gemeinden noch wenig Zeit hatten, zurückzukehren.

## Datenbank-Migrationen {#database-migrations}

Der Tab **Database Migrations** hat nichts mehr zu verwalten. Die API speichert ihre Daten in SQLite-Dateien und aktualisiert sie selbst (siehe [Schemaänderungen](/docs/developer/api/database#schema-changes)). Der Tab zeigt nur den Hinweis „SQLite databases are upgraded automatically when the server opens them. No manual migration is required.“

`GET /membership/serverHealth/migrations` antwortet weiterhin mit `storage: "sqlite"` und einer leeren Liste `modules`. Die Routen, die Migrationen ausgeführt, erkannt oder erfasst haben, wurden entfernt.

## Serveradministrator-Zugriff an verbundene Apps delegieren {#oauth-delegation}

Über OAuth verbundene Apps (etwa der [Claude-Connector](/docs/b1-admin/integrations/claude)) erhalten Ihre Berechtigung **Server.Admin** standardmäßig nie. Wenn ein Serveradministrator eine selbst registrierte App verbindet, fügt die Einwilligungsseite von B1 Admin das Kontrollkästchen **Vollen Serveradministrator-Zugriff gewähren** hinzu. Wenn Sie es aktivieren, erhält die App alle Ihre Berechtigungen in der Gemeinde sowie serverweite Administratorrechte, einschließlich Änderungen, die andere Gemeinden betreffen. Ihre Zugriffstoken gelten höchstens 15 Minuten, und die Erneuerung schlägt fehl, sobald Sie **Server.Admin** verlieren. Aktivieren Sie dies nur für eine App, der Sie vertrauen. Die vollständigen Regeln finden Sie unter [Server-Admin-Delegation](/docs/developer/api/connected-apps#server-admin-delegation).

## Verwandte Seiten

- [Authentifizierung und Berechtigungen](/docs/developer/api/endpoints/authentication) — Berechtigungsmodell und JWT-Authentifizierung
- [Membership-Endpunkte](/docs/developer/api/endpoints/membership) — Verwaltungs-API für Benutzer und Gemeinden
- [Audit-Log](/docs/b1-admin/reports/audit-log) — Aktivitätsprotokolle einer Gemeinde einsehen
- [Architektur von Content Commons](/docs/developer/architecture/commons) — gemeinsames Inhaltsmodell und Lebenszyklus der Moderation

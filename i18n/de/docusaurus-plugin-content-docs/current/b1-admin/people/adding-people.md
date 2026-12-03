---
title: "Personen hinzufügen"
description: "Fügen Sie in B1 Admin eine Person zur Datenbank Ihrer Gemeinde hinzu, tragen Sie ihre Angaben ein und verknüpfen Sie Familienmitglieder zu Haushalten für Check-in und Berichte."
---

# Personen hinzufügen

<div class="article-intro">

Der Bereich Personen ist das Fundament von B1 Admin – er ist die Mitgliederdatenbank Ihrer Gemeinde. Alle anderen Funktionen (Gruppen, Anwesenheit, Spenden, Formulare) beziehen sich auf die Personendatensätze. Diese Anleitung führt Sie durch das Hinzufügen einer Person zu Ihrer Datenbank, das Bearbeiten ihrer Angaben und das Verknüpfen von Familienmitgliedern zu Haushalten.

</div>

## Schulungsvideo {#training-video}

<YouTube id="GtsczJ8JPio" title="Personen und Haushalte in B1 hinzufügen" next="Ihre Personendatenbank in B1 importieren" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, Personen zu verwalten. Siehe [Rollen & Berechtigungen](roles-permissions.md), wenn Sie sich bei Ihrer Zugriffsstufe nicht sicher sind.
- Wenn Sie mehr als eine Handvoll Personen hinzufügen möchten, sollten Sie stattdessen das Werkzeug [CSV-Import](importing-data.md) verwenden.

</div>

## Eine Person hinzufügen {#adding-a-person}

1. Öffnen Sie das Dashboard von B1.church Admin.
2. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (die Suchleiste oben links), klappen Sie **Personen** auf und klicken Sie auf **Personen**.
3. Klicken Sie im Seitenkopf auf die Schaltfläche **Person hinzufügen**. Die Seite scrollt zum Formular **Neue Person hinzufügen** unterhalb des Verzeichnisses.
4. Tragen Sie **Vorname** und **Nachname** der Person ein (beide sind erforderlich). Optional können Sie **Anrede**, **E-Mail** und **Mobiltelefon** ergänzen und dann auf **Hinzufügen** klicken (oder die **Eingabetaste** drücken).

B1 legt für die Person einen neuen Haushalt an, der nach dem Nachnamen benannt wird.

Die Profilseite der Person öffnet sich, sodass Sie weitere Angaben ergänzen können.

:::tip
Wenn Sie von einem anderen System zur Gemeindeverwaltung wechseln, können Sie mit der Funktion [Daten importieren](importing-data.md) Ihr gesamtes Verzeichnis aus einer CSV-Datei übernehmen – das ist viel schneller, als Personen einzeln hinzuzufügen.
:::

### Warnungen bei Dubletten {#duplicate-warnings}

Wenn Sie im Formular **Neue Person hinzufügen** eine E-Mail-Adresse eingeben, prüft B1 vor dem Speichern auf Dubletten. Stimmt die E-Mail-Adresse (oder, wenn Sie die Person über das vollständige Bearbeitungsformular anlegen, die Telefonnummer oder die Kombination aus Vorname, Nachname und Geburtsdatum) mit jemandem in Ihrer Datenbank überein, erscheint vor dem Speichern des neuen Datensatzes ein Dialog **Mögliche Dublette**. Er listet jede passende Person mit E-Mail-Adresse, Telefonnummer und Geburtsdatum auf, damit Sie vergleichen können.

- Klicken Sie neben einem Treffer auf **Vorhandene verwenden**, um stattdessen den Datensatz dieser Person zu verwenden und keinen neuen anzulegen.
- Klicken Sie auf **Trotzdem anlegen**, um die neue Person hinzuzufügen, obwohl eine mögliche Übereinstimmung gefunden wurde.

Dubletten werden nur geprüft, wenn Sie eine völlig neue Person anlegen – das Bearbeiten eines vorhandenen Datensatzes löst die Prüfung nie aus. Die Prüfung verhindert nur neue Dubletten; sie führt keine zwei bereits bestehenden Datensätze zusammen. Um bereits doppelt vorhandene Datensätze zu finden und zusammenzuführen, nutzen Sie auf der Seite Personen [Mögliche Dubletten](./searching-people.md#possible-duplicates).

## Angaben bearbeiten {#editing-details}

1. Klicken Sie auf der Profilseite der Person links unterhalb des Abschnitts **Haushalt** auf die Schaltfläche **Bearbeiten**.
2. Ergänzen Sie im Formular **Persönliche Angaben** weitere Informationen, etwa die **Anrede** (wählen Sie Herr, Frau, Fräulein, Ms, Dr., Prof., Pfr. oder Pastor aus der Liste oder geben Sie eine eigene Anrede ein, bis zu 10 Zeichen), zweiten Vornamen, Spitznamen, **Hinweise für das Namensschild** (werden auf Namensschildern beim Check-in gedruckt und als Warnmarkierung im Profil angezeigt), **Spendernummer**, Mitgliedschaftsstatus (**Besucher**, **Gast**, **Regelmäßiger Teilnehmer**, **Mitglied**, **Mitarbeitend**, **Inaktiv** oder **Verstorben**), Geschlecht, Familienstand, Geburtsdatum und Hochzeitstag, Standort, Adresse, Telefonnummern mit Durchwahl sowie (für Kinder und Jugendliche) Klassenstufe und Schule. Aktivieren Sie **Mich aus dem Mitgliederverzeichnis ausblenden**, um die Person aus dem [gedruckten Verzeichnis](./print-directory.md) und dem Mitgliederverzeichnis der App herauszuhalten. Aktivieren Sie **Private Nachrichten deaktivieren**, um zu verhindern, dass die Person in der B1-App neue Einzelnachrichten beginnt oder empfängt; sie kann weiterhin an Gruppenunterhaltungen teilnehmen, bestehende private Unterhaltungen bleiben unberührt, und nur Mitarbeitende können diese Einstellung ändern. Sie wirkt zusammen mit der gemeindeweiten Einstellung [Mindestalter für private Nachrichten](../settings/mobile-app.md). Alle [eigenen Felder](../settings/custom-fields.md) erscheinen dort, wo das Anpassungspaket Ihrer Gemeinde sie platziert (die vom alten Bereich Eigene Felder übernommenen Felder stehen unten im Formular).
3. Klicken Sie auf **Speichern**, um die persönlichen Angaben zu sichern, oder auf **Abbrechen**, um das Formular ohne Speichern zu schließen.

Wenn Sie die Adresse oder das Festnetz einer Person ändern, die mit anderen einen Haushalt teilt, fragt B1, ob der neue Wert für den gesamten Haushalt übernommen werden soll. Der Dialog heißt je nach Änderung **Adresse aktualisieren**, **Festnetznummer aktualisieren** oder **Adresse und Festnetznummer aktualisieren**; klicken Sie auf **Ja**, um ihn allen im Haushalt zu übernehmen, oder auf **Nein**, um nur diese Person zu ändern. Telefonnummern, die Sie nicht anfassen, bleiben genau so gespeichert, wie sie waren, sodass das Bearbeiten eines anderen Feldes sie nie umformatiert. Das Profil zeigt jede Nummer in einem einheitlichen Stil: US-Nummern als (555) 123-4567, andere Nummern mit Ländervorwahl gefolgt von einem Leerzeichen. Nutzt Ihre Gemeinde das Format **Lokal (wie eingegeben)** in den [Regionseinstellungen](../settings/church-settings.md#region-date-and-phone-format), werden Nummern genau so angezeigt, wie sie gespeichert sind.

Das Formular hat außerdem eine Schaltfläche **Löschen** (um die Person zu löschen) und einen Abschnitt **Datenverwaltung** zum Exportieren oder Anonymisieren der Daten der Person (siehe [Datensicherheit](../settings/data-security.md#using-the-data-management-tools)).

Die linke Seite des Profils zeigt Foto, Name, Alter, Geschlecht, Familienstand, Standort, Mitgliedschaftsstatus, Kontaktdaten, Werte aus [eigenen Feldern](../settings/custom-fields.md) und den Haushalt der Person. Markierungen unter dem Namen zeigen, ob die Person **Hat Anmeldung** (ein B1-Konto besitzt), **Im Verzeichnis ausgeblendet** ist, **Textnachrichten abbestellt** hat, **Private Nachrichten aus** sind oder Hinweise für das Namensschild hat. **Textnachrichten abbestellt** bedeutet, dass die Person auf eine Textnachricht Ihrer Gemeinde mit STOP geantwortet hat; das ist unabhängig davon, ob sie im Verzeichnis ausgeblendet ist, und nur die Person selbst kann es mit START wieder aufheben. Ist die letzte E-Mail an die aktuelle Adresse der Person zurückgewiesen worden, erscheint neben ihrer E-Mail ein kleines Warnsymbol; fahren Sie mit der Maus darüber, um „Die letzte E-Mail an diese Adresse wurde zurückgewiesen.“ zu lesen. (Nur Mitarbeitende, die Personen einsehen oder bearbeiten dürfen, sehen es.) Im Haushalt zeigen Mitglieder mit dem Mitgliedschaftsstatus **Inaktiv** oder **Verstorben** diesen Status unter ihrem Foto. Über dem Haushalt zeigt **Hinzugefügt** das Datum, an dem der Datensatz angelegt wurde (nur für Personen, die seit Ende Oktober 2026 hinzugefügt wurden). Klicken Sie auf das Foto, um es zu ändern. Unter dem Haushalt befinden sich die Schaltflächen **Bearbeiten**, **E-Mail** und **SMS** (siehe unten) sowie weitere Aktionen: **Workflow** (die Person einem [Workflow](../serving/workflows.md) hinzufügen), **Zusammenführen** (siehe [Doppelte Datensätze zusammenführen](#merging-duplicate-records)), **Exportieren** (eine CSV-Datei mit ihren Angaben und Formularantworten) und **Daten exportieren** (eine JSON-Kopie aller Daten, die B1 über sie speichert). Beide Exporte werden unter [Datensatz einer Person exportieren](./exporting-data.md#exporting-one-persons-record) beschrieben. Gehört die Person zu einem Haushalt, listet der Abschnitt **Abholung** die Personen auf, die beim [Check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people) Kinder abholen dürfen.

Der Rest des Profils zeigt für jede Art verwandter Informationen einen Zusammenfassungsabschnitt:

- **Anwesenheit** -- Zeigt, an welchen der letzten Wochen die Person teilgenommen hat, und ihre letzten Besuche. Klicken Sie auf **Alle Jahre** für den vollständigen Besuchsverlauf mit Standort, Gottesdienst, Gottesdienstzeit, Gruppe und einer Spalte **Eingecheckt** mit der Check-in-Zeit am Terminal (ein Strich bei Besuchen ohne Check-in am Terminal). Besuche über einen Kiosk oder Self-Check-in können außerdem **Eingecheckt von**, **Ausgecheckt** und **Abgeholt von** zeigen (siehe [Check-in-Details](../attendance/recording-attendance.md#check-in-details)). Klicken Sie auf **Drucken**, um den Verlauf zu drucken (der Ausdruck zeigt das Logo und den Namen Ihrer Gemeinde zentriert oben, über dem Namen der Person). Für gemeindeweite Trends statt des Verlaufs einer einzelnen Person siehe [Anwesenheit verfolgen](../attendance/tracking-attendance.md)
- **Spenden** -- Zeigt die Gaben dieses Jahres, einschließlich Gaben an nicht steuerlich absetzbare Fonds. Klicken Sie auf **Alle Jahre** für die vollständige [Spendenhistorie](../donations/person-giving.md) oder auf **Gabe erfassen**, um eine neue zu erfassen. Mitarbeitende können außerdem im Namen der Person geben und deren wiederkehrende Gaben und Zahlungsmethoden über diese Ansicht verwalten; siehe [Spenden im Personendatensatz](../donations/person-giving.md). Hat Ihre Gemeinde den [Spendenschutz](../settings/church-settings.md#giving-privacy) aktiviert, bleiben die Beträge verborgen, bis Sie auf **Spenden anzeigen** klicken
- **Gruppen** -- Listet die [Gruppenmitgliedschaften](../groups/group-members.md) der Person auf (jeder Name öffnet [die Seite der Gruppe](../groups/group-page.md)), mit **Beigetreten** und dem Beitrittsdatum jeder Gruppe, sofern es erfasst ist
- **Notizen** -- Zeigt aktuelle Notizen zur Person (Seelsorge, Nachfassen usw.). Klicken Sie auf **Alle Notizen**, um Notizen zu lesen und hinzuzufügen. Jede Notiz zeigt, wer sie verfasst hat, sowie Datum und Uhrzeit. Um eine Notiz zu formatieren, markieren Sie Text im Notizfeld und wählen Sie im kleinen Menü **Fett**, **Kursiv**, **Aufzählungsliste** oder **Nummerierte Liste** (oder drücken Sie **Strg+B** / **Strg+I**, auf dem Mac **Cmd**); die Notiz zeigt die Formatierung nach dem Speichern an. Beim Löschen einer Notiz wird zuerst eine Bestätigung verlangt, weil sie nicht rückgängig gemacht werden kann. Um aktuelle Notizen aller Personen gleichzeitig zu sehen, nutzen Sie die Seite [Notizen](./notes.md)
- **Zustellprobleme** -- Listet die neuesten fehlgeschlagenen E-Mails, Textnachrichten und App-Benachrichtigungen der Person auf, mit dem **Datum**, dem **Kanal** (**E-Mail**, **E-Mail zurückgewiesen**, **Als Spam markiert**, **Text** oder **App-Benachrichtigung**), der **Adresse**, an die die Nachricht ging, und dem **Fehler**. Der Inhalt der Nachricht wird nie angezeigt. Der Abschnitt erscheint nur Mitarbeitenden, die Personen bearbeiten dürfen, und nur wenn etwas fehlgeschlagen ist. Siehe [Zustellprobleme](#delivery-problems) unten
- **Dokumente** -- Private Dateien und Links im Datensatz der Person, etwa eine Taufurkunde. Siehe [Dokumente](#documents) unten
- **Formulare** -- Listet die Formulare der Person auf und ob jedes davon eingereicht wurde (siehe unten [Mit Formularen arbeiten](#working-with-forms))
- **Anfragen & Anmeldungen** -- Listet die Raum- und Ressourcenanfragen der Person für [Veranstaltungen](../calendars/approvals.md) (mit den angefragten Räumen bzw. Ressourcen und **Ausstehend**, **Genehmigt** oder **Abgelehnt**) sowie ihre [Veranstaltungsanmeldungen](../calendars/paid-registrations.md) (mit der Anzahl angemeldeter Personen und **Angemeldet**, **Ausstehend**, **Auf der Warteliste** oder **Storniert**), die neuesten zuerst. Es werden die fünf letzten angezeigt; klicken Sie auf **Alle Anfragen** für die vollständige Liste. Sie sehen Veranstaltungsanfragen, wenn Sie die Seite [Genehmigungen](../calendars/approvals.md) nutzen können, und Anmeldungen, wenn Sie Anmeldungen einsehen dürfen; ohne eines von beidem ist der Abschnitt ausgeblendet
- **Aufgaben** -- Die drei neuesten [Aufgaben](../serving/tasks.md) zur Person, offene und abgeschlossene, einschließlich [Workflow](../serving/workflows.md)-Karten. Jede Zeile zeigt das Datum, an dem sie eröffnet wurde, den Titel der Aufgabe (klicken Sie darauf, um die Aufgabe zu öffnen), wem sie zugewiesen ist, eine Kennzeichnung **Workflow** für Workflow-Karten sowie **Offen** oder **Geschlossen**. Gibt es mehr, erscheint „zeigt die neuesten 3“; klicken Sie auf **Alle Aufgaben**, um alle Aufgaben zur Person zu sehen. Der Abschnitt erscheint nur Mitarbeitenden mit der Berechtigung zum Ansehen von Aufgaben.

Wenn Sie eine dieser vollständigen Ansichten öffnen, klicken Sie oben auf den Link **Zurück zu** mit dem Namen der Person, um zum Profil zurückzukehren.

## Eine Person zu einem Workflow hinzufügen

Mitarbeitende, die Personen bearbeiten dürfen, sehen unter dem Haushalt im Profil einer Person einen Link **Workflow**. Klicken Sie darauf, um den Dialog **Zum Workflow hinzufügen** zu öffnen, wählen Sie einen Workflow aus der Liste **Workflows** (es werden nur aktive Workflows angeboten; der eingebaute Workflow zur Bestätigung von Diensten ist ausgenommen) und klicken Sie auf **Hinzufügen**. Auf dem Board dieses Workflows wird eine Karte für die Person erstellt, und der Dialog bestätigt es. Um viele Personen auf einmal hinzuzufügen, wählen Sie sie auf der Seite Personen aus und nutzen Sie stattdessen **Aktionen > Zum Workflow hinzufügen**; siehe [Massenbearbeitung](./bulk-editing.md#add-to-workflow). Workflows selbst richten Sie unter **Dienste** ein; siehe [Workflows](../serving/workflows.md).

## Doppelte Datensätze zusammenführen {#merging-duplicate-records}

Hat dieselbe Person zwei Datensätze, führen Sie sie vom Datensatz aus zusammen, den Sie behalten möchten. (Um Dubletten im gesamten Verzeichnis zu finden, nutzen Sie stattdessen [Mögliche Dubletten](./searching-people.md#possible-duplicates) auf der Seite Personen.)

1. Öffnen Sie den Datensatz, den Sie **behalten** möchten, und klicken Sie unter dem Haushalt auf **Zusammenführen** (Sie benötigen die Berechtigung, Personen zu bearbeiten). Ein Feld **Person zum Zusammenführen suchen** öffnet sich über dem Profil.
2. Geben Sie den Namen der anderen Person ein und suchen Sie, klicken Sie dann neben dem Datensatz, der entfernt werden soll, auf **zusammenführen**.
3. Der Dialog zum Zusammenführen fragt *`<diese Person>` mit `<andere Person>` zusammenführen?* Wo sich die beiden Datensätze unterscheiden – eine andere E-Mail-Adresse, Telefonnummer, Adresse, ein anderes Geburtsdatum, Foto, Haushalt und so weiter –, listet der Dialog das Feld unter *Bitte Feldkonflikte lösen:* mit beiden Werten auf. Wählen Sie für jedes den zu behaltenden Wert; Sie können erst fortfahren, wenn jeder Konflikt eine Auswahl hat.
4. Klicken Sie auf **Bestätigen**. Die Schaltfläche zeigt **Wird zusammengeführt...**, während es läuft; danach kehrt B1 zur Seite Personen zurück.

Alles aus dem entfernten Datensatz wird auf den behaltenen übertragen: Die Mitglieder des anderen Haushalts treten diesem Haushalt bei, Gruppenmitgliedschaften werden ergänzt (eine Gruppe, in der beide Datensätze waren, bleibt einmal erhalten), und Anwesenheit, Spenden, Formulareinsendungen, Notizen, Dokumente und Werte [eigener Felder](../settings/custom-fields.md) bleiben erhalten; der entfernte Datensatz wird gelöscht. Ihren eigenen Datensatz können Sie nicht zusammenführen. Klicken Sie im Feld auf **Schließen**, um ohne Zusammenführen abzubrechen.

## Eine Person per E-Mail kontaktieren {#emailing-a-person}

Hat die Person eine E-Mail-Adresse hinterlegt, erscheint neben **Bearbeiten** eine Schaltfläche **E-Mail**, unterhalb des Haushalts links im Profil.

1. Klicken Sie auf dem Profil der Person auf **E-Mail**.
2. Ein Dialog **E-Mail**, betitelt mit dem Namen der Person, öffnet sich und zeigt unter **Empfänger** die Adresse der Person.
3. Wählen Sie optional eine gespeicherte Vorlage unter **Vorlage laden (optional)**.
4. Geben Sie einen **Betreff** ein und verfassen Sie die Nachricht.
5. Klicken Sie auf **E-Mail senden**.

Um die Nachricht stattdessen in Ihrem eigenen E-Mail-Programm zu schreiben, klicken Sie auf **In meiner E-Mail-App öffnen**.

:::info
Der Versand aus B1 unterliegt denselben Genehmigungs- und Tageslimits wie die E-Mail an Gruppen. Hat Ihre Gemeinde noch keine Genehmigung erhalten, bittet der Dialog Sie, eine Prüfung anzufordern – bis dahin können Sie trotzdem auf **In meiner E-Mail-App öffnen** klicken. Siehe [E-Mail an Gruppen für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church). Benutzer ohne Berechtigung, Gruppenmitglieder zu bearbeiten, gelangen beim Klick auf **E-Mail** direkt in ihr E-Mail-Programm.
:::

## Eine Person per SMS kontaktieren {#texting-a-person}

Ist beim Anbieter für Textnachrichten Ihrer Gemeinde ein [Anbieter für Textnachrichten](../settings/church-settings.md#texting) verbunden, Sie berechtigt sind, SMS zu senden, und die Person eine Mobilnummer hat, erscheint neben **E-Mail** eine Schaltfläche **SMS**. Klicken Sie darauf, tippen Sie Ihre **Nachricht** ein und klicken Sie auf **Senden**. Der Dialog zeigt die Nummer, an die die SMS geht. Wie SMS funktionieren, erfahren Sie unter [Gruppenmitglieder per SMS kontaktieren](../groups/group-members.md#texting-group-members).

### SMS-Erinnerungen {#text-reminders}

Aufgaben-, Veranstaltungs- und Dienst-Erinnerungen werden nur per SMS an Personen verschickt, die Textnachrichten aktiviert haben. Mit demselben Anbieter für Textnachrichten, derselben Berechtigung und einer Mobilnummer zeigt der Datensatz der Person unter ihrer Mobilnummer **SMS-Erinnerungen** mit **Ein** oder **Aus**. Klicken Sie auf **Einschalten**, um Erinnerungen per SMS zu senden, oder auf **Ausschalten**, um sie zu beenden. Dies ist derselbe Schalter wie **Textnachrichten** in den eigenen [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) der Person, daher kann jeder der beiden ihn ändern. Wer auf die Texte Ihrer Gemeinde mit STOP geantwortet hat, erhält auch bei eingeschalteten **SMS-Erinnerungen** keine Erinnerungs-SMS.

## Zustellprobleme {#delivery-problems}

Schlägt eine E-Mail, eine Textnachricht oder eine App-Benachrichtigung an eine Person fehl, zeichnet B1 das auf. Mitarbeitende mit der Berechtigung, Personen zu bearbeiten, sehen auf dem Profil der Person einen Abschnitt **Zustellprobleme** mit den 25 neuesten Fehlern, der neueste zuerst. Auf dem Telefon ist jedes Problem untereinander angeordnet (Datum und Kanal, dann die Adresse, dann der Fehler), damit sich der vollständige Fehler gut lesen lässt. Nutzen Sie den Abschnitt, um eine falsch geschriebene E-Mail-Adresse, eine Nummer, die keine Textnachrichten empfangen kann, oder eine zurückgewiesene Adresse zu erkennen, und korrigieren Sie die Kontaktdaten dann mit **Bearbeiten**. App-Benachrichtigungen zeigen keine Adresse, da sie nur einen Gerätecode enthält.

Der Abschnitt ist ausgeblendet, wenn nichts fehlgeschlagen ist.

## Dokumente {#documents}

Der Abschnitt **Dokumente** im Profil einer Person enthält private Dateien und Links zu dieser Person, etwa eine Taufurkunde, einen Nachweis über einen Mitgliedskurs oder einen Link zu einer Hintergrundprüfung. Mitarbeitende mit der Berechtigung, Personen einzusehen, können die Liste sehen und Dateien herunterladen. Hochladen, Links hinzufügen und Löschen erfordern die Berechtigung, Personen zu bearbeiten.

**So laden Sie eine Datei hoch:**

1. Suchen Sie im Profil der Person den Abschnitt **Dokumente** und klicken Sie auf **Hochladen**.
2. Wählen Sie die Datei und klicken Sie auf **Hochladen**.

**So fügen Sie einen Link hinzu:**

1. Klicken Sie auf **Link hinzufügen**.
2. Geben Sie einen **Namen** und die **Webadresse** ein (sie muss mit `http://` oder `https://` beginnen).
3. Klicken Sie auf **Link hinzufügen**.

Jede Datei zeigt ihren **Namen**, ihre **Größe** und das Datum **Hinzugefügt** mit einer Aktion **Herunterladen**; Links zeigen **Öffnen**. Klicken Sie auf **Löschen**, um eine Datei oder einen Link zu entfernen (Sie werden um Bestätigung gebeten, und es kann nicht rückgängig gemacht werden). Eine Zeile unter der Liste zeigt, wie viel des Limits von 100 MB pro Person genutzt ist.

:::info
Dokumente von Personen sind privat. Sie werden immer im Speicher von ChurchApps abgelegt, auch wenn Ihre Gemeinde einen eigenen [Dateispeicher](../settings/church-settings.md) nutzt, und jeder Download verwendet einen Link, der nach wenigen Minuten abläuft. Die Dokumente und Links einer Person werden beim Export ihrer Daten unter **Datenverwaltung** mit exportiert.
:::

## Mit Formularen arbeiten {#working-with-forms}

Sie können eigene Formulare direkt auf dem Profil einer Person ausfüllen. Dies sind benutzerdefinierte Formulare, die Sie nach der Anleitung [Formulare erstellen](../forms/creating-forms.md) anlegen können.

1. Suchen Sie auf dem Profil der Person den Abschnitt **Formulare**. Er listet jedes Formular und ob es **Eingereicht** oder **Nicht eingereicht** ist.
2. Klicken Sie auf den Namen eines Formulars, um es zu öffnen (oder auf **Alle Formulare**, um die vollständige Liste zu sehen).
3. Klicken Sie auf das **Bearbeiten-Symbol** (Stift) beim Formular, füllen Sie die Angaben aus und klicken Sie auf **Speichern**.

Sobald ein Formular eingereicht ist, klicken Sie auf das **Druck-Symbol** daneben, um die ausgefüllten Antworten dieser Person zu drucken. Hat die Person genau eine Einsendung eines Formulars, zeigt das Formular über den Antworten **Eingereicht** mit dem Datum an.

Landete eine Einsendung bei der falschen Person, klicken Sie daneben auf das Symbol **Person ändern** (zwei Pfeile), um sie einer anderen Person zuzuordnen oder die Verknüpfung zu lösen. Siehe [Die Person einer Einsendung ändern](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Formulare, die mit dem Profil einer Person verknüpft sind, verwenden den Formulartyp **Personen**. Wenn Sie ein eigenständiges Formular brauchen (etwa für eine Veranstaltungsanmeldung), finden Sie die Option [Eigenständiges Formular](../forms/creating-forms.md) in der Anleitung zu Formularen.
:::

:::tip
Wenn Sie nur ein oder zwei zusätzliche Angaben zu Personen erfassen möchten – ein Datum, eine Zahl, eine Ja/Nein-Antwort –, verwenden Sie stattdessen [Eigene Felder](../settings/custom-fields.md) statt eines Formulars. Sie sind schneller auszufüllen und lassen sich direkt in der erweiterten Suche durchsuchen.
:::

## Haushalte verwalten {#managing-households}

Haushalte verknüpfen Familienmitglieder miteinander. Das ist besonders nützlich für den [Check-in](../attendance/check-in.md), bei dem ein Elternteil alle seine Kinder auf einmal einchecken kann.

1. Klicken Sie auf dem Profil einer Person links neben der Überschrift **Haushalt** auf **Bearbeiten**.
2. Der Haushalt-Editor öffnet sich. Wählen Sie die **Haushaltsrolle** der aktuellen Person (z. B. Haupt, Partner/in, Kind, Sonstige).
3. Klicken Sie auf das Symbol **Hinzufügen**, um ein weiteres Haushaltsmitglied hinzuzufügen.
4. Tippen Sie unter **Haushaltsmitglied hinzufügen** den Namen der Person in das Suchfeld und drücken Sie die **Eingabetaste** oder klicken Sie auf das Lupensymbol. (Bevor Sie tippen, wird eine kurze Liste **Zuletzt verwendete Personen** angezeigt – die Personen, die Sie zuletzt bei einer Personensuche gewählt haben, danach die neuesten Personen in B1.)
5. Sobald die Person in den Ergebnissen erscheint, klicken Sie auf ihren Namen oder das Hinzufügen-Symbol daneben. Die Suche bleibt mit denselben Ergebnissen geöffnet, sodass Sie aus einer Suche nach dem Nachnamen mehrere Familienmitglieder hinzufügen können. Personen, die bereits im Haushalt sind, werden aus den Ergebnissen ausgelassen.
6. Wählen Sie die Haushaltsrolle jedes neuen Mitglieds und klicken Sie auf **Speichern**, um die Haushaltszuordnung abzuschließen. Nichts wird gespeichert, bevor Sie auf **Speichern** klicken.

Ist die Person noch nicht in B1, klicken Sie stattdessen unter der Suche auf **Neue Person hinzufügen**. Neben Name, Anrede, E-Mail-Adresse und Mobiltelefon fragt der Dialog nach ihrer **Haushaltsrolle** (Haupt, Partner/in, Kind oder Sonstige). Die neue Person wird angelegt und mit dieser Rolle in den Haushalt aufgenommen; klicken Sie auf **Speichern**, um abzuschließen.

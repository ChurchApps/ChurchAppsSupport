---
title: "Personen hinzufügen"
description: "Fügen Sie eine Person in B1 Admin zu Ihrer Gemeindedatenbank hinzu, ergänzen Sie ihre Angaben und verknüpfen Sie Familienmitglieder zu Haushalten für Check-in und Auswertungen."
---

# Personen hinzufügen

<div class="article-intro">

Der Bereich Personen ist die Grundlage von B1 Admin – er ist die Mitgliederdatenbank Ihrer Gemeinde. Alle anderen Funktionen (Gruppen, Anwesenheit, Spenden, Formulare) beziehen sich auf Personendatensätze. Diese Anleitung zeigt Ihnen, wie Sie eine Person zu Ihrer Datenbank hinzufügen, ihre Angaben bearbeiten und Familienmitglieder zu Haushalten verknüpfen.

</div>

## Schulungsvideo

<YouTube id="GtsczJ8JPio" title="Adding People and Households in B1" next="Importing Your People Database in B1" nextUrl="/docs/b1-admin/people/importing-data" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein aktives B1-Admin-Konto mit der Berechtigung, Personen zu verwalten. Falls Sie sich über Ihre Zugriffsebene nicht sicher sind, lesen Sie [Rollen & Berechtigungen](roles-permissions.md).
- Wenn Sie mehr als eine Handvoll Personen hinzufügen möchten, sollten Sie stattdessen das Werkzeug [CSV-Import](importing-data.md) verwenden.

</div>

## Eine Person hinzufügen

1. Öffnen Sie das Dashboard von B1.church Admin.
2. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links), klappen Sie **People** auf und klicken Sie auf **People**.
3. Klicken Sie in der Seitenkopfzeile auf die Schaltfläche **Add Person**. Die Seite scrollt nach unten zum Formular **Add a New Person** unterhalb des Verzeichnisses.
4. Geben Sie den **First Name** und den **Last Name** der Person ein (beide sind erforderlich). Optional können Sie einen **Title**, eine **Email** und eine **Mobile Phone** hinzufügen und dann auf **Add** klicken (oder die **Enter**-Taste drücken).

B1 legt für die Person einen neuen Haushalt an, der nach dem Nachnamen benannt wird.

Die Profilseite der Person wird geöffnet, sodass Sie weitere Details ergänzen können.

:::tip
Wenn Sie von einem anderen Gemeindeverwaltungssystem migrieren, können Sie mit der Funktion [Import Data](importing-data.md) Ihr gesamtes Verzeichnis aus einer CSV-Datei übernehmen – das geht deutlich schneller, als Personen einzeln hinzuzufügen.
:::

### Warnungen bei Duplikaten {#duplicate-warnings}

Wenn Sie im Formular **Add a New Person** eine E-Mail-Adresse eingeben, prüft B1 vor dem Speichern auf Duplikate. Stimmt die E-Mail-Adresse (oder, wenn Sie die Person über das vollständige Bearbeitungsformular anlegen, die Telefonnummer oder die Kombination aus Vorname, Nachname und Geburtsdatum) mit einer bereits vorhandenen Person in Ihrer Datenbank überein, erscheint der Dialog **Possible Duplicate**, bevor der neue Datensatz gespeichert wird. Er listet jede passende Person mit E-Mail-Adresse, Telefonnummer und Geburtsdatum auf, damit Sie einen Vergleich anstellen können.

- Klicken Sie neben einem Treffer auf **Use Existing**, um stattdessen dessen Datensatz zu verwenden und keinen neuen anzulegen.
- Klicken Sie auf **Create Anyway**, um die neue Person trotz des möglichen Treffers hinzuzufügen.

Diese Prüfung findet nur statt, wenn Sie eine völlig neue Person anlegen – das Bearbeiten eines bestehenden Datensatzes löst sie nie aus. Sie verhindert nur neue Duplikate; sie führt keine bereits vorhandenen Datensätze zusammen. Um bereits doppelt vorhandene Datensätze zu finden und zusammenzuführen, verwenden Sie [Possible Duplicates](./searching-people.md#possible-duplicates) auf der Seite People.

## Details bearbeiten {#editing-details}

1. Klicken Sie auf der Profilseite der Person links unterhalb des Abschnitts **Household** auf die Schaltfläche **Edit**.
2. Ergänzen Sie im Formular **Personal Details** weitere Angaben wie einen **Title** (wählen Sie Mr, Mrs, Miss, Ms, Dr, Prof, Rev oder Pastor aus der Liste oder geben Sie einen eigenen Titel mit bis zu 10 Zeichen ein), zweiten Vornamen, Spitznamen, **Name Tag Notes** (werden auf Check-in-Namensschildern gedruckt und im Profil als Warnhinweis angezeigt), **Donor Number**, den Mitgliedschaftsstatus (**Visitor**, **Guest**, **Regular Attendee**, **Member**, **Staff**, **Inactive** oder **Deceased**), Geschlecht, Familienstand, Geburtsdatum und Hochzeitstag, Campus, Adresse, Telefonnummern mit Durchwahl und (für Kinder und Schüler) Klassenstufe und Schule. Aktivieren Sie **Hide me from the member directory**, um die Person aus dem [gedruckten Verzeichnis](./print-directory.md) und dem Mitgliederverzeichnis der App herauszuhalten. Aktivieren Sie **Disable private messages**, damit die Person in der B1-App keine neuen Einzelnachrichten mehr beginnen oder empfangen kann; sie kann weiterhin an Gruppenunterhaltungen teilnehmen, bestehende private Unterhaltungen bleiben unberührt, und nur Mitarbeitende können diese Einstellung ändern. Sie wirkt zusammen mit der gemeindeweiten Einstellung [Minimum Age for Private Messages](../settings/mobile-app.md). [Benutzerdefinierte Felder](../settings/custom-fields.md) erscheinen dort, wo das Anpassungspaket Ihrer Gemeinde sie platziert (die Felder, die aus der alten Seite Custom Fields übernommen wurden, stehen am Ende des Formulars).
3. Klicken Sie auf **Save**, um die persönlichen Angaben zu speichern, oder auf **Cancel**, um das Formular ohne Speichern zu schließen.

Wenn Sie die Adresse oder die Festnetznummer einer Person ändern, die einen Haushalt mit anderen teilt, fragt B1, ob der neue Wert für den gesamten Haushalt übernommen werden soll. Der Dialog heißt je nach Änderung **Update Address**, **Update Home Phone** oder **Update Address and Home Phone**; klicken Sie auf **Yes**, um den Wert auf alle Haushaltsmitglieder zu übertragen, oder auf **No**, um nur diese Person zu ändern. Telefonnummern, die Sie nicht berühren, bleiben exakt so gespeichert, wie sie waren; das Bearbeiten eines anderen Feldes formatiert sie also nie um. Im Profil wird jede Nummer einheitlich dargestellt: US-Nummern als (555) 123-4567, andere Nummern mit Ländervorwahl, gefolgt von einem Leerzeichen. Verwendet Ihre Gemeinde das Telefonformat **Local (as typed)** in den [Regionseinstellungen](../settings/church-settings.md#region-date-and-phone-format), werden die Nummern genau so angezeigt, wie sie gespeichert sind.

Das Formular enthält außerdem eine Schaltfläche **Delete** (um die Person zu löschen) und einen Bereich **Data Management**, der nur für **Domain Admins** sichtbar ist, zum Exportieren oder Anonymisieren der Daten der Person (siehe [Datensicherheit](../settings/data-security.md#using-the-data-management-tools)).

Die linke Seite des Profils zeigt das Foto der Person, Name, Alter, Geschlecht, Familienstand, Campus, Mitgliedschaftsstatus, Kontaktdaten, eventuelle Werte [benutzerdefinierter Felder](../settings/custom-fields.md) und ihren Haushalt. Unter dem Namen zeigen Schlagwörter an, ob die Person **Has login** (ein B1-Konto besitzt), **Hidden from directory** ist, **Opted out of texts** hat, **Private messages off** hat oder Notizen für Namensschilder hat. **Opted out of texts** bedeutet, dass die Person auf eine Textnachricht Ihrer Gemeinde mit STOP geantwortet hat; das ist unabhängig davon, ob sie im Verzeichnis ausgeblendet ist, und nur die Person selbst kann es mit START wieder aufheben. Wenn die letzte E-Mail an die aktuelle Adresse der Person unzustellbar war, erscheint neben der E-Mail-Adresse ein kleines Warnsymbol; wenn Sie darüberfahren, lesen Sie „The last email to this address bounced.“ (Das sehen nur Mitarbeitende, die Personen anzeigen oder bearbeiten dürfen.) Im Haushalt zeigen Mitglieder mit dem Mitgliedschaftsstatus **Inactive** oder **Deceased** diesen Status unter ihrem Foto an. Oberhalb des Haushalts zeigt **Added** das Datum, an dem der Datensatz angelegt wurde (nur für Personen, die seit Ende Oktober 2026 hinzugefügt wurden). Klicken Sie auf das Foto, um es zu ändern. Unterhalb des Haushalts befinden sich die Schaltflächen **Edit**, **Email** und **Text** (siehe unten) sowie einige weitere Aktionen: **Workflow** (Person zu einem [Workflow](../serving/workflows.md) hinzufügen), **Merge** (siehe [Doppelte Datensätze zusammenführen](#merging-duplicate-records)), **Export** (eine CSV-Datei mit ihren Angaben und Formularantworten) und **Export Data** (eine JSON-Kopie aller Daten, die B1 über sie speichert). Beide Exporte werden unter [Datensatz einer Person exportieren](./exporting-data.md#exporting-one-persons-record) beschrieben. Gehört die Person zu einem Haushalt, listet der Bereich **Pickup** die Personen auf, die Kinder beim [Check-in](../attendance/checkin-safety.md#trusted-and-not-authorized-pickup-people) abholen dürfen.

Der Rest des Profils zeigt für jede Art verwandter Informationen einen Übersichtsbereich:

- **Attendance** – Zeigt, an welchen der letzten Wochen die Person anwesend war, sowie ihre jüngsten Besuche. Klicken Sie auf **All years**, um ihre vollständige Besuchshistorie zu sehen, einschließlich Campus, Gottesdienst, Gottesdienstzeit, Gruppe und einer Spalte **Checked In** mit der Check-in-Zeit am Kiosk (bei Besuchen ohne Kiosk-Check-in wird ein Strich angezeigt). Besuche mit Kiosk- oder Selbst-Check-in können außerdem **Checked In By**, **Checked Out** und **Picked Up By** anzeigen (siehe [Check-in-Details](../attendance/recording-attendance.md#check-in-details)). Klicken Sie auf **Print**, um sie auszudrucken (der Ausdruck zeigt das Logo und den Namen Ihrer Gemeinde zentriert oben, über dem Namen der Person). Für gemeindeweite Trends statt der Historie einer einzelnen Person siehe [Anwesenheit auswerten](../attendance/tracking-attendance.md)
- **Donations** – Zeigt die Spenden dieses Jahres, einschließlich Zuwendungen an nicht steuerlich absetzbare Fonds. Klicken Sie auf **All years** für die vollständige [Spendenhistorie](../donations/person-giving.md) oder auf **Log a gift**, um eine neue Spende zu erfassen. Mitarbeitende können auch im Namen der Person spenden sowie deren wiederkehrende Spenden und Zahlungsmethoden aus dieser Ansicht verwalten; siehe [Spenden im Datensatz einer Person](../donations/person-giving.md). Hat Ihre Gemeinde den [Spendendatenschutz](../settings/church-settings.md#giving-privacy) aktiviert, bleiben die Beträge verborgen, bis Sie auf **Show giving** klicken.
- **Groups** – Listet die [Gruppenmitgliedschaften](../groups/group-members.md) der Person auf (jeder Name öffnet [die Seite der Gruppe](../groups/group-page.md)), mit **Joined** und dem Beitrittsdatum jeder Gruppe, sofern es hinterlegt ist
- **Notes** – Zeigt aktuelle Notizen zur Person (Seelsorge, Nachverfolgung usw.). Klicken Sie auf **All notes**, um Notizen zu lesen und hinzuzufügen. Jede Notiz zeigt, wer sie verfasst hat, sowie Datum und Uhrzeit. Um eine Notiz zu formatieren, markieren Sie Text im Notizfeld und wählen Sie im kleinen Popup **Bold**, **Italic**, **Bulleted list** oder **Numbered list** (oder drücken Sie **Strg+B** / **Strg+I**, auf dem Mac **Cmd**); nach dem Veröffentlichen zeigt die Notiz die Formatierung an. Beim Löschen einer Notiz werden Sie zur Bestätigung aufgefordert, da dies nicht rückgängig gemacht werden kann. Um die aktuellen Notizen aller Personen auf einmal zu sehen, nutzen Sie die Seite [Notes](./notes.md)
- **Delivery problems** – Listet die jüngsten fehlgeschlagenen E-Mails, Textnachrichten und App-Benachrichtigungen der Person auf, mit **Date**, **Channel** (**Email**, **Email bounced**, **Marked as spam**, **Text** oder **App notification**), der **Address**, an die die Nachricht ging, und dem **Error**. Der Inhalt der Nachricht wird nie angezeigt. Der Bereich erscheint nur Mitarbeitenden, die Personen bearbeiten dürfen, und nur, wenn etwas fehlgeschlagen ist. Siehe [Zustellprobleme](#delivery-problems) unten
- **Documents** – Private Dateien und Links, die im Datensatz der Person abgelegt sind, etwa eine Taufurkunde. Siehe [Dokumente](#documents) unten
- **Forms** – Listet die Formulare der Person und ob jedes eingereicht wurde (siehe [Mit Formularen arbeiten](#working-with-forms) unten)
- **Requests & registrations** – Listet die Raum- und Ressourcenanfragen der Person für Veranstaltungen (mit den angefragten Räumen oder Ressourcen und **Pending**, **Approved** oder **Rejected**; wenn Sie Messaging-Administrator sind, zeigt eine abgelehnte Anfrage zusätzlich den Grund, den die Mitarbeitenden bei der Ablehnung angegeben haben, zum Beispiel *Rejected: Fellowship Hall is being painted*) sowie ihre [Veranstaltungsanmeldungen](../calendars/paid-registrations.md) (mit der Anzahl der angemeldeten Personen und **Registered**, **Pending**, **Waitlisted** oder **Cancelled**), neueste zuerst. Es werden die fünf neuesten angezeigt; klicken Sie auf **All requests** für die vollständige Liste. Anfragen sehen Sie, wenn Sie die Seite [Approvals](../calendars/approvals.md) nutzen können, Anmeldungen, wenn Sie Anmeldungen einsehen dürfen; ohne eines von beidem ist der Bereich ausgeblendet
- **Tasks** – Die drei neuesten [Aufgaben](../serving/tasks.md) zur Person, offene und abgeschlossene, einschließlich [Workflow](../serving/workflows.md)-Karten. Jede Zeile zeigt das Datum, an dem sie geöffnet wurde, den Titel der Aufgabe (klicken Sie darauf, um die Aufgabe zu öffnen), die zuständige Person, bei Workflow-Karten ein Label **Workflow** sowie **Open** oder **Closed**. Gibt es mehr, erscheint „showing latest 3“; klicken Sie auf **All tasks**, um alle Aufgaben zur Person zu sehen. Der Bereich erscheint nur Mitarbeitenden mit der Berechtigung „Tasks view“

Wenn Sie eine dieser vollständigen Ansichten öffnen, klicken Sie oben auf den Link **Back to** mit dem Namen der Person, um zum Profil zurückzukehren.

## Eine Person zu einem Workflow hinzufügen

Mitarbeitende, die Personen bearbeiten dürfen, sehen unterhalb des Haushalts auf dem Profil einer Person einen Link **Workflow**. Klicken Sie darauf, um den Dialog **Add to Workflow** zu öffnen, wählen Sie in der Liste **Workflows** einen Workflow aus (es werden nur aktive Workflows angeboten; der eingebaute Workflow zur Bestätigung von Zuweisungen fehlt) und klicken Sie auf **Add**. Auf dem Board dieses Workflows wird eine Karte für die Person erstellt, und der Dialog bestätigt dies. Um viele Personen auf einmal hinzuzufügen, wählen Sie sie auf der Seite People aus und nutzen Sie stattdessen **Actions > Add to Workflow**; siehe [Massenbearbeitung](./bulk-editing.md#add-to-workflow). Workflows selbst richten Sie unter **Serving** ein; siehe [Workflows](../serving/workflows.md).

## Doppelte Datensätze zusammenführen {#merging-duplicate-records}

Hat dieselbe Person zwei Datensätze, führen Sie sie über den Datensatz zusammen, den Sie behalten möchten. (Um Duplikate im gesamten Verzeichnis zu finden, verwenden Sie stattdessen [Possible Duplicates](./searching-people.md#possible-duplicates) auf der Seite People.)

1. Öffnen Sie den Datensatz, den Sie **behalten** möchten, und klicken Sie unterhalb des Haushalts auf **Merge** (Sie benötigen die Berechtigung, Personen zu bearbeiten). Oberhalb des Profils öffnet sich das Feld **Find person to merge**.
2. Geben Sie den Namen der anderen Person ein und suchen Sie, dann klicken Sie neben dem zu entfernenden Datensatz auf **merge**.
3. Der Zusammenführungsdialog fragt *Merge `<this person>` with `<other person>`?* Stimmen die beiden Datensätze in einem Punkt nicht überein – eine andere E-Mail-Adresse, Telefonnummer, Adresse, ein anderes Geburtsdatum, Foto, Haushalt und so weiter –, listet der Dialog das Feld unter *Please resolve field conflicts:* mit beiden Werten auf. Wählen Sie für jedes den zu behaltenden Wert; Sie können erst fortfahren, wenn jeder Konflikt eine Auswahl hat.
4. Klicken Sie auf **Confirm**. Während der Vorgang läuft, zeigt die Schaltfläche **Merging...**; danach kehrt B1 zur Seite People zurück.

Alles aus dem entfernten Datensatz wird auf den behaltenen übertragen: Die Mitglieder des anderen Haushalts treten diesem Haushalt bei, Gruppenmitgliedschaften werden hinzugefügt (eine Gruppe, in der beide Datensätze waren, wird nur einmal behalten), Anwesenheit, Spenden, Formulareinreichungen, Notizen, Dokumente und Werte [benutzerdefinierter Felder](../settings/custom-fields.md) werden übernommen, und der entfernte Datensatz wird gelöscht. Ihren eigenen Datensatz können Sie auf diese Weise nicht entfernen. Klicken Sie auf **Close** im Panel, um ohne Zusammenführung abzubrechen.

## Eine Person per E-Mail kontaktieren {#emailing-a-person}

Ist für die Person eine E-Mail-Adresse hinterlegt, erscheint eine Schaltfläche **Email** neben **Edit**, unterhalb des Haushalts auf der linken Seite des Profils.

1. Klicken Sie im Profil der Person auf **Email**.
2. Es öffnet sich der Dialog **Email**, der nach der Person benannt ist und unter **Sending to** deren Adresse anzeigt.
3. Wählen Sie optional eine gespeicherte Vorlage unter **Load Template (optional)** aus.
4. Geben Sie einen **Subject** ein und verfassen Sie die Nachricht.
5. Klicken Sie auf **Send Email**.

Wenn Sie die Nachricht stattdessen in Ihrem eigenen E-Mail-Programm schreiben möchten, klicken Sie auf **Open in my email app**.

:::info
Der Versand aus B1 unterliegt denselben Freigaben und Tageslimits wie die Gruppen-E-Mail. Hat Ihre Gemeinde noch keine Freigabe erhalten, fordert der Dialog Sie auf, eine Prüfung anzufordern – bis dahin können Sie weiterhin auf **Open in my email app** klicken. Siehe [Gruppen-E-Mail für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church). Benutzer ohne Berechtigung, Gruppenmitglieder zu bearbeiten, gelangen beim Klick auf **Email** direkt in ihr E-Mail-Programm.
:::

## Eine Person per Text kontaktieren

Ist ein [Anbieter für Textnachrichten](../settings/church-settings.md#texting) mit Ihrer Gemeinde verbunden, Sie berechtigt sind, Textnachrichten zu senden, und die Person eine Mobilnummer hat, erscheint eine Schaltfläche **Text** neben **Email**. Klicken Sie darauf, geben Sie Ihre **Message** ein und klicken Sie auf **Send**. Der Dialog zeigt die Nummer, an die die Nachricht geht. Wie Textnachrichten funktionieren, lesen Sie unter [Gruppenmitglieder per Text kontaktieren](../groups/group-members.md#texting-group-members).

### Texterinnerungen {#text-reminders}

Aufgaben-, Veranstaltungs- und Dienst-Erinnerungen werden nur per Textnachricht an Personen gesendet, die Textnachrichten aktiviert haben. Mit demselben Textanbieter, derselben Berechtigung und derselben Mobilnummer zeigt der Datensatz der Person unter ihrer Mobilnummer **Text reminders** mit **On** oder **Off** an. Klicken Sie auf **Turn on**, um Erinnerungen per Textnachricht zu senden, oder auf **Turn off**, um sie zu beenden. Dies ist derselbe Schalter wie **Text messages** in den eigenen [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) der Person, daher kann jede der beiden Seiten ihn ändern. Wer auf Ihre Gemeindenachrichten mit STOP geantwortet hat, erhält trotz eingeschalteter **Text reminders** keine Erinnerungen per Textnachricht; sein Datensatz zeigt **Opted out of texts**, bis er mit START antwortet.

## Zustellprobleme {#delivery-problems}

Schlägt eine E-Mail, Textnachricht oder App-Benachrichtigung an eine Person fehl, protokolliert B1 dies. Mitarbeitende mit der Berechtigung, Personen zu bearbeiten, sehen im Profil der Person einen Bereich **Delivery problems** mit den 25 neuesten Fehlschlägen, neueste zuerst. Nutzen Sie ihn, um eine falsch geschriebene E-Mail-Adresse, eine Nummer, die keine Textnachrichten empfangen kann, oder eine unzustellbare Adresse zu erkennen, und korrigieren Sie dann die Kontaktdaten über **Edit**. App-Benachrichtigungen zeigen keine Adresse, da diese nur ein Gerätecode ist.

Der Bereich ist ausgeblendet, wenn nichts fehlgeschlagen ist.

## Dokumente {#documents}

Der Bereich **Documents** im Profil einer Person enthält private Dateien und Links für diese Person, etwa eine Taufurkunde, einen Nachweis über einen Mitgliedschaftskurs oder einen Link zu einer Hintergrundprüfung. Mitarbeitende mit der Berechtigung, Personen anzuzeigen, können die Liste sehen und Dateien herunterladen. Hochladen, Links hinzufügen und Löschen erfordern die Berechtigung, Personen zu bearbeiten.

**So laden Sie eine Datei hoch:**

1. Suchen Sie im Profil der Person den Bereich **Documents** und klicken Sie auf **Upload**.
2. Wählen Sie die Datei aus und klicken Sie auf **Upload**.

**So fügen Sie einen Link hinzu:**

1. Klicken Sie auf **Add link**.
2. Geben Sie einen **Name** und die **Web address** ein (sie muss mit `http://` oder `https://` beginnen).
3. Klicken Sie auf **Add link**.

Jede Datei zeigt ihren **Name**, ihre **Size** und das Datum **Added** mit der Aktion **Download**; Links zeigen **Open**. Klicken Sie auf **Delete**, um eine Datei oder einen Link zu entfernen (Sie werden zur Bestätigung aufgefordert, und dies kann nicht rückgängig gemacht werden). Eine Zeile unterhalb der Liste zeigt an, wie viel des Limits von 100 MB pro Person bereits genutzt ist.

:::info
Dokumente von Personen sind privat. Sie werden immer im Speicher von ChurchApps abgelegt, auch wenn Ihre Gemeinde einen eigenen Anbieter für [Dateispeicher](../settings/church-settings.md) nutzt, und jeder Download verwendet einen Link, der nach wenigen Minuten abläuft. Die Dokumente und Links einer Person werden mit exportiert, wenn Sie deren Daten über **Data Management** exportieren.
:::

## Mit Formularen arbeiten {#working-with-forms}

Sie können benutzerdefinierte Formulare direkt im Profil einer Person ausfüllen. Dabei handelt es sich um benutzerdefinierte Formulare, die Sie gemäß der Anleitung [Formulare erstellen](../forms/creating-forms.md) anlegen können.

1. Suchen Sie im Profil der Person den Bereich **Forms**. Er listet jedes Formular auf und zeigt an, ob es **Submitted** oder **Not submitted** ist.
2. Klicken Sie auf den Namen eines Formulars, um es zu öffnen (oder auf **All forms**, um die vollständige Liste zu sehen).
3. Klicken Sie beim Formular auf das **Bearbeiten-Symbol** (Stift), füllen Sie die Angaben aus und klicken Sie auf **Save**.

Sobald ein Formular eingereicht wurde, klicken Sie neben dem Formular auf das **Druck-Symbol**, um die ausgefüllten Antworten dieser Person zu drucken. Hat die Person eine einzige Einreichung eines Formulars, zeigt das Formular über den Antworten **Submitted** mit dem Datum an.

Wurde eine Einreichung der falschen Person zugeordnet, klicken Sie neben ihr auf das Symbol **Change person** (zwei Pfeile), um sie einer anderen Person zuzuordnen oder die Verknüpfung zu lösen. Siehe [Person einer Einreichung ändern](../forms/managing-submissions.md#changing-the-person-on-a-submission).

:::info
Formulare, die mit dem Profil einer Person verknüpft sind, verwenden den Formulartyp **People**. Wenn Sie ein eigenständiges Formular benötigen (etwa eine Veranstaltungsanmeldung), lesen Sie die Option [Stand Alone form](../forms/creating-forms.md) im Formularleitfaden.
:::

:::tip
Wenn Sie nur ein oder zwei zusätzliche Angaben zu Personen erfassen müssen – ein Datum, eine Zahl, eine Ja/Nein-Antwort –, verwenden Sie stattdessen [Custom Fields](../settings/custom-fields.md) statt eines Formulars. Sie sind schneller ausgefüllt und lassen sich direkt in der erweiterten Suche durchsuchen.
:::

## Haushalte verwalten {#managing-households}

Mit Haushalten verknüpfen Sie Familienmitglieder miteinander. Das ist besonders nützlich beim [Check-in](../attendance/check-in.md), wo ein Elternteil alle seine Kinder auf einmal einchecken kann.

1. Klicken Sie im Profil einer Person links neben der Überschrift **Household** auf **Edit**.
2. Der Haushaltseditor öffnet sich. Wählen Sie die **household role** der aktuellen Person aus (z. B. Head, Spouse, Child oder Other).
3. Klicken Sie auf das Symbol **Add**, um ein weiteres Haushaltsmitglied hinzuzufügen.
4. Geben Sie unter **Add Household Member** den Namen der Person in das Suchfeld ein und drücken Sie **Enter** oder klicken Sie auf das Suchsymbol. (Bevor Sie etwas eingeben, wird eine kurze Liste **Recent people** angezeigt – die Personen, die Sie bei einer Personensuche zuletzt ausgewählt haben, danach die neuesten Personen in B1.)
5. Wenn die Person in den Ergebnissen erscheint, klicken Sie auf ihren Namen oder auf das Hinzufügen-Symbol daneben. Die Suche bleibt mit denselben Ergebnissen geöffnet, sodass Sie mehrere Familienmitglieder aus einer Suche nach dem Nachnamen hinzufügen können. Bereits im Haushalt befindliche Personen werden in den Ergebnissen nicht angezeigt.
6. Wählen Sie für jedes neue Mitglied die Haushaltsrolle aus und klicken Sie auf **Save**, um die Haushaltseinrichtung abzuschließen. Gespeichert wird erst, wenn Sie auf **Save** klicken.

Ist die Person noch nicht in B1 erfasst, klicken Sie stattdessen unterhalb der Suche auf **Add New Person**. Neben Name, Titel, E-Mail-Adresse und Mobilnummer fragt der Dialog nach ihrer **Household Role** (Head, Spouse, Child oder Other). Die neue Person wird angelegt und mit dieser Rolle diesem Haushalt zugeordnet; klicken Sie auf **Save**, um den Vorgang abzuschließen.

:::info Was die Haushaltsrollen steuern
Eine Person mit der Rolle **Haushaltsvorstand** oder **Ehepartner** kann in der B1-App für Haushaltsmitglieder mit der Rolle **Kind** handeln: deren [Dienstanfragen](../../b1-church/plans/viewing-plans.md#your-childs-schedule) beantworten, deren Sperrtermine festlegen und deren Aufgaben einsehen. Sie erhalten außerdem die Dienstanfragen und Erinnerungen des Kindes. Dies endet, sobald das Geburtsdatum zeigt, dass das Kind 18 ist, und gilt nie für einen Haushaltsvorstand oder Ehepartner, dessen Geburtsdatum zeigt, dass er unter 18 ist. Prüfen Sie die Rollen, wenn ein Elternteil sein Kind nicht sehen kann oder jemand diesen Zugriff nicht haben sollte.
:::

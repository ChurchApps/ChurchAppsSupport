---
title: "Formulare erstellen"
description: "Erstellen Sie in B1 Admin eigene Formulare für Veranstaltungsanmeldungen, Umfragen und Besucherkarten und teilen Sie sie per Link, QR-Code oder als Ausdruck."
---

# Formulare erstellen

<div class="article-intro">

Erstellen Sie eigene Formulare, um Informationen von Ihrer Gemeinde einzusammeln. Sie können Formulare für Veranstaltungsanmeldungen, Umfragen, Besucherkarten, Mitgliedsanträge und mehr erstellen. Formulare können mit Personen in Ihrer Datenbank verknüpft werden oder als eigenständige Seiten mit einer eigenen öffentlichen URL dienen.

</div>

## Schulungsvideo

<YouTube id="ZoJgln8E_wU" title="Creating Forms and Managing Submissions in B1" next="Launching Your Church Website in B1" nextUrl="/docs/b1-admin/guides/launch-website" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Für Formulare vom Typ **People** (verknüpft mit Personendatensätzen) brauchen Sie zuerst [Personen in Ihrer Datenbank](../people/adding-people.md).
- Für Formulare, die **Zahlungen** erfassen, muss [Stripe für Online-Spenden eingerichtet](../donations/online-giving-setup.md) sein.

</div>

## Ein neues Formular erstellen

1. Öffnen Sie das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links in B1 Admin), klappen Sie **People** auf und klicken Sie auf **Forms**.
2. Klicken Sie auf **Add Form**.
3. Geben Sie einen **Namen** für Ihr Formular ein.
4. Wählen Sie den Formulartyp im Auswahlmenü **Associate With** (der Hilfetext lautet: „People forms are filled in from a person's record. Choose Stand Alone to get a shareable link.“):
   - **People** — Ordnet Einreichungen [Personendatensätzen](../people/adding-people.md) in Ihrer Datenbank zu. Formulare vom Typ People werden aus dem Datensatz einer Person ausgefüllt, daher erhalten sie keinen teilbaren Link.
   - **Stand Alone** — Erstellt ein unabhängiges Formular mit eigener öffentlicher URL, ideal für externe Anmeldungen. Nur Stand-Alone-Formulare bieten ein [Kopfbild](#adding-a-header-photo), einen [QR-Code](#sharing-a-form-with-a-qr-code), eine [verknüpfte Gruppe](#linking-a-form-to-a-group) und **Create a person record from submissions**.
5. Bei einem Stand-Alone-Formular können Sie die übrigen [Eigenschaften](#configuring-form-properties) jetzt oder später ausfüllen.
6. Klicken Sie auf **Save**, um das Formular zu erstellen.

Ihr neues Formular erscheint in der Liste. Klicken Sie darauf, um Fragen hinzuzufügen.

## Ein leeres Formular drucken {#printing-a-blank-form}

Sie brauchen eine Papierversion zum Verteilen — etwa eine Besucherkarte für den Willkommenstisch oder ein Formular, das jemand ohne Internetzugang von Hand ausfüllen kann? Klicken Sie in der Hauptliste der Formulare neben einem Formular auf **Print**, um eine Vorschau **Print Form** zu öffnen, und klicken Sie dann auf **Print**. Leere Felder werden mit einer Linie oder einem Kästchen für jede Frage gedruckt, damit die Menschen sie von Hand ausfüllen können: ein Feld für **Text Area**-Fragen, die Kästchen **Yes** und **No** bei **Yes/No**-Fragen, ein runder Markierungspunkt pro Auswahl bei **Multiple Choice** und ein Quadrat pro Auswahl bei **Checkbox**. Pflichtfragen sind mit einem Sternchen markiert. **Payment**-Fragen werden auf der Papierversion weggelassen, da sie nur online bezahlt werden können. Oben auf der Seite erscheint Ihr Gemeindelogo (das **Light Background Logo** aus [Website > Appearance](../website/appearance.md), sofern Sie eines hochgeladen haben) mit dem Namen Ihrer Gemeinde darunter, danach der Formularname. Weitere Druckoptionen gibt es nicht — Sie drucken entweder das ganze Formular oder nichts.

## Ein Formular mit einem QR-Code teilen {#sharing-a-form-with-a-qr-code}

Stand-Alone-Formulare haben in der Hauptliste der Formulare einen Link **QR Code** (archivierte Formulare nicht). Klicken Sie darauf, um einen QR-Code für die öffentliche URL des Formulars zu öffnen; der Link wird darunter angezeigt. Mit **Download PNG** speichern Sie den Code als Bild, das Sie auf Gemeindebriefen drucken oder auf Folien zeigen können. Wer ihn scannt, öffnet das Formular auf dem eigenen Telefon.

Um ein Stand-Alone-Formular in einer Website anzuzeigen, die Sie außerhalb von B1 hosten, öffnen Sie das Formular, klicken Sie auf **Embed code** und folgen Sie der Anleitung [B1 auf Ihrer eigenen Website einbetten](../website/embedding.md).

## Fragen hinzufügen {#adding-questions}

1. Öffnen Sie Ihr Formular und wechseln Sie zum Reiter **Questions**.
2. Klicken Sie auf **Add Question**.
3. Wählen Sie einen **Field Type**:
   - **Heading** — Ein Abschnittstitel, der ein langes Formular in Teile gliedert (siehe [Abschnittsüberschriften hinzufügen](#adding-section-headings))
   - **Textbox** — Für kurze Textantworten
   - **Whole Number** und **Decimal** — Für Zahlen
   - **Date** — Für Datumsauswahl
   - **Yes/No** — Für eine Ja-oder-Nein-Antwort
   - **Email** — Für E-Mail-Adressen
   - **Phone Number** — Für Telefonnummern
   - **Text Area** — Für längere Antworten
   - **Multiple Choice** — Zum Auswählen einer von mehreren Optionen
   - **Checkbox** — Zum Ankreuzen beliebig vieler Optionen
   - **Payment** — Zum Einziehen von Zahlungen
   - **File Upload** — Für ein Dokument oder Foto, etwa einen Führerschein (siehe [Dateien einsammeln](#collecting-files)). Erscheint erst, wenn Ihre Gemeinde einen eigenen Speicher verbunden hat.
4. Geben Sie einen **Title** und optional eine **Description** für die Frage ein. Die Beschreibung erscheint unter der Frage, wenn Menschen das Formular ausfüllen. Verwenden Sie sie für Hinweise wie „Bitte nennen Sie uns alle Allergien.“ Beschreibungen dürfen bis zu 255 Zeichen lang sein und unterstützen Markdown: `**fett**`, `*kursiv*`, Listen und Links wie `[unsere Richtlinie](https://example.com)`.
5. Füllen Sie die zusätzlichen Felder für den gewählten Typ aus:
   - Bei Text-, Zahlen-, Datums-, E-Mail- und Telefonfragen zeigt ein optionaler **Placeholder** Beispieltext im leeren Feld an.
   - Bei **Multiple Choice** und **Checkbox** fügen Sie unter **Choices** jede Option hinzu: Geben Sie einen **Value** (wird gespeichert) und einen **Text** (wird angezeigt) ein und klicken Sie dann auf die Schaltfläche zum Hinzufügen. Mit dem Entfernen-Symbol nehmen Sie eine Option wieder heraus. Optionen erscheinen in der aufgeführten Reihenfolge: Verwenden Sie die Pfeile nach oben und unten in einer Zeile, um sie zu verschieben, oder klicken Sie, sobald es zwei oder mehr gibt, oben in der Liste auf **Sort A–Z**, um sie alphabetisch nach ihrem Text zu sortieren (Zahlen werden numerisch sortiert, sodass 2 vor 10 kommt). Die neue Reihenfolge wird mit der Frage gespeichert.
   - Bei **Payment** wählen Sie den **Fund**, dem das Geld zufließt, und den **Amount**. Setzen Sie einen Haken bei **Let the respondent choose the amount**, damit der Betrag nur ein Vorschlag ist, den die ausfüllende Person ändern kann; gibt sie 0 ein, wird das Formular ohne Zahlung abgeschickt.
6. Setzen Sie einen Haken bei **Require an answer for this question**, wenn das Feld Pflicht ist. (Zahlungsfragen haben diese Option nicht.)
7. Klicken Sie auf **Save**.
8. Wiederholen Sie die Schritte, um weitere Fragen hinzuzufügen.

Der Reiter **Questions** listet jede Frage mit ihrem Typ und der Angabe auf, ob sie Pflicht ist. Klicken Sie auf den Titel einer Frage, um sie zu bearbeiten, oder klicken Sie im Formular der Frage auf **Delete** und bestätigen Sie, um sie zu entfernen. Mit den Pfeilen **Move up** und **Move down** in einer Zeile ändern Sie die Reihenfolge, in der die Fragen erscheinen.

Um eine Frage hinzuzufügen, die einer bestehenden ähnelt, klicken Sie in deren Zeile auf das Kopiersymbol (**Duplicate question**). Die Kopie mit demselben Typ, derselben Beschreibung und denselben Auswahlmöglichkeiten wird direkt unter das Original gesetzt, mit „(copy)“ hinter dem Titel, und öffnet sich zur Bearbeitung, damit Sie Änderungen vornehmen können.

:::warning
Der Feldtyp **Payment** setzt voraus, dass Stripe eingerichtet ist. Wenn Sie Online-Spenden noch nicht eingerichtet haben, lesen Sie [Online-Spenden einrichten](../donations/online-giving-setup.md), bevor Sie Zahlungsfelder hinzufügen. Personen, die auf einem Formular ohne Anmeldung bezahlen, müssen das Kästchen **I'm not a robot** ankreuzen, bevor die Karte akzeptiert wird.
:::

### Eine Frage nur bei Bedarf anzeigen {#conditional-questions}

Sie können ein Formular kurz halten, indem Sie eine Frage nur dann anzeigen, wenn jemand eine bestimmte Antwort gibt, zum Beispiel die Frage „Welche Allergien bestehen?“ nur dann, wenn auf „Hat Ihr Kind Allergien?“ **Ja** geantwortet wird.

1. Setzen Sie die entscheidende Frage zuerst. Nur Fragen, die weiter oben in der Liste stehen, können als Bedingung verwendet werden.
2. Klicken Sie auf den Titel der Frage, die Sie bis zum Bedarf ausblenden möchten (oder fügen Sie eine neue hinzu).
3. Wählen Sie unter **Condition** die frühere Frage. Fragen vom Typ **Heading**, **Payment** und **File Upload** können nicht ausgewählt werden.
4. Wählen Sie unter **Answer** die Antwort, bei der diese Frage erscheinen soll. Bei Fragen vom Typ **Yes/No**, **Multiple Choice** und **Checkbox** können Sie eine bestimmte Antwort wählen oder die Einstellung auf jede Antwort lassen. Bei anderen Typen, etwa einem Textfeld, erscheint die Frage, sobald irgendetwas eingegeben wurde.
5. Klicken Sie auf **Speichern**.

Bedingungen können aufeinander aufbauen: Eine Frage, die selbst bedingt ist, kann entscheiden, ob eine spätere Frage erscheint. Ist eine Frage ausgeblendet, werden alle Fragen, die von ihr abhängen, ebenfalls ausgeblendet.

### Dateien einsammeln {#collecting-files}

Eine **File Upload**-Frage erlaubt der ausfüllenden Person, eine einzelne Datei im Format **PDF**, **JPG** oder **PNG** mit bis zu 10 MB anzuhängen, etwa eine Kopie des Führerscheins oder eines Führungszeugnisses für eine ehrenamtliche Bewerbung. Das funktioniert nur, wenn Ihre Gemeinde ihren eigenen **Google Drive**, **Dropbox** oder **OneDrive** unter [Settings > File Storage](../settings/church-settings.md#file-storage) verbunden hat. Der Typ **File Upload** erscheint dann in der Liste **Field Type**, sobald der Speicher verbunden ist. Dateien werden privat in diesem Speicher abgelegt und niemals öffentlich geteilt. Besucher ohne Anmeldung können ebenfalls hochladen, nachdem sie dieselbe Prüfung **I'm not a robot** bestanden haben, die das Formular ohnehin verlangt. Nach einem Klick auf **Submit** zeigt die Schaltfläche einen Ladekreis und die Aufschrift **Submitting…**, und jede File-Upload-Frage zeigt einen Fortschrittsbalken mit dem Prozentsatz, der bereits hochgeladen wurde, bis ihre Datei fertig ist.

In der Tabelle der Einreichungen und bei einer einzelnen Einreichung wird die Antwort als Link mit dem Dateinamen angezeigt. Mitarbeitende, die das Formular verwalten, können darauf klicken, um die Datei zu öffnen: Bei Dropbox oder OneDrive geschieht dies über einen kurzlebigen Link; bei Google Drive öffnet sie sich in Drive, daher melden Sie sich mit dem Google-Konto an, das den Speicher verbunden hat (oder mit einem Konto, mit dem der Ordner **B1 Files** geteilt wurde). Der CSV-Export zeigt den Dateinamen an; Fragen vom Typ **File Upload** werden im [gedruckten Formular](#printing-a-blank-form) weggelassen. Dateien bleiben in Ihrem Speicher, bis die Einreichung gelöscht wird. Wenn Ihre Gemeinde den Speicher später trennt, sehen Personen beim Absenden eines Formulars mit einer File-Upload-Frage die Meldung „File uploads are not available for this form right now.“

### Abschnittsüberschriften hinzufügen {#adding-section-headings}

Wählen Sie den Feldtyp **Heading**, um ein langes Formular in Abschnitte zu gliedern, etwa „Kontaktinformationen“ oder „Medizinische Angaben“. Geben Sie den **Title** der Überschrift und optional eine **Description** mit Hinweisen für diesen Abschnitt ein. Überschriften haben keinen Platzhalter und können nicht als Pflicht markiert werden.

Im Formular erscheint eine Überschrift als Abschnittstitel mit der Beschreibung darunter; im [gedruckten Formular](#printing-a-blank-form) wird sie als Titel mit einer Linie darunter gedruckt. Überschriften erfassen keine Antwort, daher fehlen sie in der Tabelle der Einreichungen, in der Zusammenfassung und im CSV-Export.

## Formularmitglieder verwalten {#managing-form-members}

Stand-Alone-Formulare haben einen Reiter **Form Members**, mit dem Sie einzelnen Personen Zugriff nur auf dieses Formular geben.

1. Öffnen Sie Ihr Formular und wechseln Sie zum Reiter **Form Members**.
2. Suchen Sie unter **Add Person** eine Person und klicken Sie neben ihrem Namen auf das Hinzufügen-Symbol. Neue Mitglieder erhalten zunächst **View Only**.
3. Klicken Sie in der Spalte **Permission** auf die gewünschte Rolle:
   - **Admin** — Kann das Formular bearbeiten und alle Einreichungen einsehen.
   - **View Only** — Kann Einreichungen einsehen, das Formular aber nicht bearbeiten.
4. Aktivieren Sie **Email Notification** für alle, die bei jeder Einreichung des Formulars eine E-Mail erhalten sollen.

Um eine Person vom Formular zu entfernen, klicken Sie in ihrer Zeile auf **Remove** und bestätigen Sie. Wie sich Formularmitglieder zu den gemeindeweiten Berechtigungen **Form Admin** und **Edit Forms** verhalten und was jeweils sichtbar ist, erfahren Sie unter [Formularzugriff & Berechtigungen](./form-access.md).

## Ein Formular mit einer Gruppe verknüpfen {#linking-a-form-to-a-group}

Sie können jedes Stand-Alone-Formular mit einer Gruppe verknüpfen — zum Beispiel ein Gebetsanliegen-Formular für einen Hauskreis oder eine medizinische Einverständniserklärung für eine Jugendfahrt:

1. Öffnen Sie das Formular und klicken Sie auf **Edit Form** (oder auf **Edit** neben dem Formular in der Liste der Formulare).
2. Wählen Sie unter **Linked group** die Gruppe aus oder belassen Sie die Einstellung auf **None**.
3. Klicken Sie auf **Save**.

Sobald ein Formular verknüpft ist:

- **Gruppenmitglieder** sehen das Formular in einem Bereich **Forms** auf der Seite der Gruppe auf B1.church, solange das Formular geöffnet ist, mit einer Schaltfläche **Fill out**, die es öffnet (siehe [Gruppendetails](../../b1-church/groups/group-details.md#linked-forms)).
- **Gruppenleitende** sehen auch geschlossene Formulare und können die Antworten jeder Einreichung lesen und drucken (einzeln oder **Print all**). Leitende können Antworten nur einsehen — sie können das Formular nur bearbeiten, wenn sie außerdem [Formularmitglieder](#managing-form-members) sind.
- **In B1 Admin** zeigt die Seite der Gruppe einen Bereich **Linked forms**, der jedes verknüpfte Formular als **Open** oder **Closed** auflistet. Er erscheint für die Leitenden der Gruppe und für Personen, die Formulare verwalten dürfen. Siehe [Gruppenmitglieder](../groups/group-members.md#linked-forms).

Ein Formular ist geschlossen, wenn es außerhalb seines Verfügbarkeitszeitraums liegt. Archivierte Formulare werden auf der Gruppenseite nicht angezeigt.

### Einreichende automatisch zu einer Gruppe hinzufügen {#automatically-adding-submitters-to-a-group}

Die Verknüpfung eines Formulars mit einer Gruppe fügt von selbst niemanden hinzu. Um alle Einreichenden in die Teilnehmerliste der verknüpften Gruppe aufzunehmen, setzen Sie außerdem einen Haken bei **Create a person record from submissions** in den Einstellungen des Formulars und klicken Sie auf **Save**.

Bei jeder Einreichung wird die gefundene oder neu angelegte Person der Gruppe hinzugefügt (bestehende Gruppenmitglieder werden übersprungen). Das ist nützlich für Dinge wie ein Anmeldeformular für ein Lager, das automatisch die Teilnehmerliste der Lagergruppe aufbauen soll.

### Eine Nachfolge-E-Mail senden {#sending-a-follow-up-email}

Wenn Sie **Create a person record from submissions** aktiviert haben, können Sie außerdem jede Person, die das Formular einreicht, per E-Mail anschreiben. Füllen Sie **Follow-up Email Subject** und **Follow-up Email Body** in den Einstellungen des Formulars aus. In beiden können Sie die Platzhalter `{firstName}` und `{churchName}` verwenden. Die E-Mail wird nur gesendet, wenn beide Felder ausgefüllt sind.

Fügen Sie den Platzhalter `{answers}` in den Text ein, um eine Kopie der Einreichung beizulegen: eine Tabelle mit jeder Frage und der jeweiligen Antwort. Ja/Nein-Fragen zeigen **Yes** oder **No**, Antworten bei Multiple Choice und Checkbox zeigen den Text der Auswahl, wie ihn die Menschen gesehen haben, und Überschriften sowie leer gelassene Fragen werden übersprungen. `{answers}` funktioniert nur im Text; im Betreff wird er weggelassen.

:::info
Nachfolge-E-Mails werden nur versendet, nachdem Ihre Gemeinde für den Versand von Gruppen-E-Mails freigegeben wurde, und sie zählen auf das tägliche E-Mail-Limit Ihrer Gemeinde. Siehe [Gruppen-E-Mail für Ihre Gemeinde aktivieren](../groups/group-members.md#turning-on-group-email-for-your-church).
:::

## Ein Formular duplizieren {#duplicating-a-form}

Um ein Formular als Ausgangspunkt für ein neues zu verwenden, klicken Sie in der Liste der Formulare neben dem Formular auf **Duplicate** und bestätigen Sie. Es erscheint die Meldung **Form duplicated**, und B1 erstellt eine exakte Kopie des Formulars — einschließlich aller Fragen —, die Sie anschließend umbenennen und unabhängig bearbeiten können.

:::tip
Das Duplizieren ist praktisch bei wiederkehrenden Veranstaltungen, bei denen die Anmeldefragen von Jahr zu Jahr gleich bleiben. Duplizieren Sie das Formular des Vorjahres, aktualisieren Sie Name und Termine, und Sie sind startklar.
:::

## Formulareigenschaften konfigurieren {#configuring-form-properties}

Sie können Name und Einstellungen Ihres Formulars jederzeit ändern: Öffnen Sie das Formular und klicken Sie links auf der Seite auf **Edit Form**, oder klicken Sie in der Liste der Formulare auf **Edit** neben dem Formular. Auf der linken Seite der Formularseite stehen der Typ des Formulars (**People** oder **Stand Alone**) und bei Stand-Alone-Formularen, ob es **Public** oder **Restricted** ist, sowie seine eindeutige **public URL**, die Sie mit jedem teilen können.

Die Einstellungen **Edit Form** umfassen:

- **Form Name** -- Der Name, der in B1 Admin und oben auf dem Formular angezeigt wird.
- **Description** *(Stand Alone)* -- Text über den Fragen auf der öffentlichen Formularseite, der den Menschen erklärt, wofür das Formular gedacht ist, bevor sie es ausfüllen. Er unterstützt Markdown, daher können Sie `**fett**`, `*kursiv*`, Listen und Links verwenden. Die Formatierung erscheint auf der öffentlichen Formularseite, auf der Seite des Formulars in B1 Admin und auf dem gedruckten Formular. Einfacher Text mit Zeilenumbrüchen sieht wie bisher aus.
- **Header Photo** *(Stand Alone)* -- Siehe [Kopfbild hinzufügen](#adding-a-header-photo).
- **Form Access** *(Stand Alone)* -- **Public** erlaubt jedem mit dem Link, das Formular auszufüllen; **Restricted** verlangt, dass Personen sich auf der Website Ihrer Gemeinde anmelden, bevor sie es öffnen können. Siehe [Wer ein Formular ausfüllen darf](./form-access.md#who-can-fill-in-a-form).
- **Set Form Availability Timeframe** *(Stand Alone)* -- Wählen Sie **Yes** und legen Sie ein **Availability Start Date** und ein **Availability End Date** fest, damit nur in diesem Zeitraum Einreichungen angenommen werden (das Enddatum zählt ganz mit). Außerhalb dieses Zeitraums ist das Formular geschlossen, Personen, die das Formular verwalten, können es jedoch weiterhin einreichen.
- **Thank You Message** -- Was Personen nach dem Absenden sehen (siehe unten).
- **Display Mode** -- **Standard** zeigt alle Fragen auf einer Seite; **Conversational (one question at a time)** führt Schritt für Schritt von einer Frage zur nächsten.
- **Create a person record from submissions** *(Stand Alone)*, **Linked group** und die Felder der Nachfolge-E-Mail — siehe [Ein Formular mit einer Gruppe verknüpfen](#linking-a-form-to-a-group) und [Eine Nachfolge-E-Mail senden](#sending-a-follow-up-email).

Klicken Sie auf **Save**, um Ihre Änderungen zu behalten. Um ein Formular dauerhaft zu löschen, klicken Sie in den Einstellungen des Formulars auf **Delete** und bestätigen Sie; wenn Sie es behalten, aber aus der Liste ausblenden möchten, [archivieren](./index.md#what-you-can-do) Sie es stattdessen.

### Kopfbild hinzufügen {#adding-a-header-photo}

Stand-Alone-Formulare können oben auf dem Formular ein **Header Photo** anzeigen. Klicken Sie in den Details des Formulars auf das Fotofeld oder auf **Add Photo** und wählen Sie ein Bild aus oder laden Sie eines hoch (es wird auf das Seitenverhältnis 16:9 zugeschnitten). Klicken Sie auf **Save**. Das Foto erscheint unter dem Namen des Formulars, über der Beschreibung, auf der öffentlichen URL-Seite des Formulars und überall dort, wo das Formular mit dem Website-Element **Form** eingebettet ist. Mit **Change Photo** ersetzen Sie es, mit **Remove** entfernen Sie es.

Mit dem Feld **Thank You Message** legen Sie fest, was Personen nach dem Absenden des Formulars sehen, auch auf der öffentlichen URL-Seite des Formulars. Wenn Sie es leer lassen, sehen sie „Thank you for submitting the form!“. Was Mitglieder sehen, wenn sie ein öffentliches oder eingeschränktes Formular öffnen, und wo ihre früheren Einreichungen erscheinen, erfahren Sie unter [Formulare ausfüllen](../../b1-church/getting-started/filling-out-forms.md) und [Meine Formulare](../../b1-church/getting-started/my-forms.md).

:::tip
Stand-Alone-Formulare eignen sich hervorragend für Veranstaltungsanmeldungen. Teilen Sie die öffentliche URL per E-Mail oder in sozialen Medien oder betten Sie das Formular direkt auf Ihrer Gemeindewebsite ein.
:::

:::info
Um ein Formular auf Ihrer B1-Website einzubetten, öffnen Sie den Website-Editor, fügen Sie einen neuen Abschnitt hinzu und wählen Sie das Element **Form**. Anschließend wählen Sie das Formular aus, das angezeigt werden soll. Details zur Bearbeitung Ihrer Website finden Sie unter [Seiten verwalten](../website/managing-pages.md).
:::

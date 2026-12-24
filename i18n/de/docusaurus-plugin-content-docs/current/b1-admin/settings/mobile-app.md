---
title: "Einstellungen der Mobile-App"
description: "Konfigurieren Sie die Navigations-Tabs, die Kacheln auf dem Startbildschirm, die Anmeldeaufforderung, die Hinweise zu Veranstaltungsanfragen, die App-Farben, Push-Benachrichtigungen und die Datenschutzeinstellungen des Mitgliederverzeichnisses für die Mitglieder-App B1.church in B1 Admin."
---

# Einstellungen der Mobile-App

<div class="article-intro">

Auf der Seite Einstellungen der Mobile-App konfigurieren Sie die Navigations-Tabs, die in der **B1.church-Mobilerfahrung (PWA)** für Ihre Gemeindemitglieder angezeigt werden. Sie bestimmen, welche Tabs sichtbar sind, wohin sie verlinken und wie sie dargestellt werden.

</div>

## Schulungsvideo

<YouTube id="7x2CQG_pH6o" title="Customizing Your Church's Member App in B1" next="Connecting Integrations in B1" nextUrl="/docs/b1-admin/integrations" />

:::info
Die hier konfigurierten Tabs erscheinen in der B1-App, die Mitglieder als [Progressive Web App (PWA) installieren](../../b1-church/getting-started/installing-pwa.md) können. Teilen Sie die Installationsseite Ihrer Gemeinde — `https://yourchurchname.b1.church/mobile/install` — mit den Mitgliedern; sie führt sie Schritt für Schritt durch die Installation der App auf ihrem Gerät, ohne dass ein Download aus dem App Store oder von Google Play nötig ist. Das Feld **Install link** oben auf der Seite Member portal enthält diesen Link und einen QR-Code (siehe [Installationslink teilen](#sharing-the-install-link)).
:::

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- **Navigation** und **Push Notifications** benötigen die Berechtigung **Edit Content**; **App Theme**, **Member portal** und **B1 CheckIn** benötigen **Edit Church Settings**; **Labels** benötigt **Edit Attendance**. Falls Sie keinen Zugriff haben, lesen Sie [Rollen & Berechtigungen](./roles-permissions.md).
- Konfigurieren Sie zuerst Ihre [Gemeindeeinstellungen](./church-settings.md), einschließlich Gemeindename und Branding

</div>

## Navigationseinstellungen aufrufen

1. Öffnen Sie in B1 Admin das [Sprungmenü](../introduction.md#getting-around-with-the-jump-menu) (das Suchfeld oben links) und klappen Sie **Mobile** auf.
2. Klicken Sie auf **Navigation** (`/mobile/navigation`). Dafür benötigen Sie die Berechtigung **Edit Content**. Wenn Sie `/mobile` aufrufen, landen Sie mit dieser Berechtigung direkt hier, andernfalls auf **App Theme**.
3. Die Liste **App Tabs** zeigt Ihre aktuellen Tabs in der richtigen Reihenfolge. Jede Zeile zeigt das Symbol oder Foto des Tabs, seinen Namen, ein Abzeichen mit der Sichtbarkeit und das Ziel: die Adresse bei einem Tab vom Typ **External URL**, den Typ bei anderen Tabs oder **Folder · 3 tabs** (die Anzahl der enthaltenen Tabs) bei einem Ordner. Tabs innerhalb eines Ordners sind darunter eingerückt. Der Hinweis über der Liste erinnert daran, dass die ersten drei Tabs in der Tab-Leiste des Telefons erscheinen und alle übrigen unter **More**.

Das Mobile-Menü enthält außerdem **App Theme**, **Member portal**, **B1 CheckIn**, **Labels** und **Push Notifications**. App Theme und Member portal werden unten beschrieben; Hinweise zum Planen von Benachrichtigungen finden Sie unter [Push-Benachrichtigungen](#push-notifications). **B1 CheckIn** enthält die Kiosk-Einstellungen: QR-Gastregistrierung, die [Ankündigung zum Check-in](../attendance/check-in.md#check-in-announcement), die Familien sehen, bevor sie auswählen, wer eingecheckt werden soll, sowie das Kiosk-Design. Siehe [Check-In](../attendance/check-in.md).

## Einen neuen Tab hinzufügen {#adding-a-new-tab}

1. Klicken Sie oben auf der Seite auf die Schaltfläche **Add Tab**.
2. Füllen Sie die Tab-Details aus:
   - **Tab Name** -- Die Bezeichnung, die auf dem Tab angezeigt wird (zum Beispiel „Sermons“ oder „Give“).
   - **Icon** -- Klicken Sie auf die Symbolschaltfläche am Ende des Feldes **Tab Name** (beschriftet mit **Change**), um die Symbolauswahl zu öffnen und ein Symbol zu wählen. Ein neuer Tab erhält zunächst ein Link-Symbol; wählen Sie bei Bedarf ein anderes.
   - **Image** -- Klicken Sie auf **Select Image** (oder **Change Image**), um dem Tab ein Foto zuzuweisen. Das Foto wird beim Auswählen auf 16:9 zugeschnitten und mit höchstens 1280 × 720 Pixeln gespeichert. Beginnen Sie also mit einem Bild, das mindestens so groß ist, und halten Sie Wörter und Logos vom Rand fern. Tabs mit Foto erscheinen auf dem Startbildschirm der App als Fotokacheln – siehe [Kacheln auf dem Startbildschirm](#home-screen-tiles). Um das Foto wieder zu entfernen, klicken Sie auf **Remove Image** und speichern; der Tab erscheint dann als einfacher Tab und nicht als Kachel auf dem Startbildschirm.
   - **Tab Type** -- **Bible**, **Live Stream**, **Verse of the Day**, **Sermons**, **Check-in**, **Donation**, **Member Directory**, **My Groups**, **Volunteer Opportunities**, **Serving Plans**, **Songs**, **Registrations**, **Requests**, **External URL**, **Internal Page** oder **Folder**. **Songs** öffnet eine durchsuchbare Liste aller Lieder in Ihrer Bibliothek (aus **Serving > Songs**); Antippen eines Titels zeigt Text und Akkorde, Dateien und Audio — dieselbe Ansicht, die auch ein Plan öffnet (was Mitglieder sehen, steht unter [Liedbibliothek](/docs/b1-church/plans/songs)). **Registrations** öffnet die Veranstaltungsanmeldungen des Mitglieds; **Requests** öffnet „My Requests“, wo ein Mitglied eine Veranstaltung anfragen und den Status früherer Anfragen einsehen kann. Stellen Sie bei diesen Tabs die Sichtbarkeit auf **Logged-in Users** oder **Members & Staff**, da sie ein angemeldetes Mitglied voraussetzen. Bei **Songs** wählen Sie **Serving Team Members** oder **Specific Groups** (etwa Ihr Anbetungsteam), um einzuschränken, wer die Liedbibliothek sehen kann.
   - **URL** -- Wird bei Tabs vom Typ **External URL** angezeigt: die Webadresse, die der Tab öffnet.
   - **Page** -- Wird bei Tabs vom Typ **Internal Page** angezeigt: wählen Sie eine der Seiten Ihrer Website.
   - **Short navigation label (optional)** – Ein kürzerer Name für die untere Tab-Leiste am Telefon und die Kopfzeile am Computer, bis zu 24 Zeichen, für einen langen **Tab Name**, der sonst abgeschnitten würde (zum Beispiel „Groups“ für „My Small Groups“). Das Feld zeigt eine Vorschau in der Breite eines Telefon-Tabs. Die Seite **More** der App und Bildschirmleser verwenden weiterhin den vollen **Tab Name**. Das Feld erscheint für eingebaute Tab-Typen und Ordner, aber nicht für Tabs vom Typ **External URL**, **Internal Page** oder **Verse of the Day** und auch nicht für Tabs in einem Ordner.
   - **Parent tab** -- Ordnen Sie den Tab einem Tab vom Typ **Folder** zu, oder belassen Sie die Einstellung auf **None (top level)**. Siehe [Wo diese Tabs erscheinen](#where-these-tabs-appear).
   - **Visibility** -- Wer diesen Tab sehen kann: **Everyone (including anonymous)**, **Logged-in Users**, **Members & Staff**, **Staff Only**, **Serving Team Members** oder **Specific Groups...** (danach die Gruppen unter **Select Groups:** markieren). Bei einem Tab vom Typ **Member Directory** steuert dies nur, wer den Tab selbst sieht; wer das Verzeichnis öffnen darf, legt **Show in Directory** auf der Seite Member portal fest (siehe [Einstellungen für Mitgliederverzeichnis & Nachrichten](#member-directory--messaging-settings)).
3. Klicken Sie auf **Save Tab**, um den Tab zu Ihrer App hinzuzufügen (die Schaltfläche zeigt **Saving...**, während gespeichert wird), oder auf **Cancel**, um zu verwerfen. Ein Tab, den Sie in einen Ordner hinein- oder aus einem Ordner herausverschieben, wird ans Ende der neuen Liste gesetzt.

## Einen vorhandenen Tab bearbeiten

1. Klicken Sie in der Liste **App Tabs** auf das Bearbeiten-Symbol (Stift) eines Tabs.
2. Passen Sie Name, Symbol, Bild, Typ oder Sichtbarkeit des Tabs an.
3. Klicken Sie auf **Save Tab**, um die Änderungen zu übernehmen. Um den Tab zu entfernen, klicken Sie unten im Formular auf **Delete Tab** und bestätigen Sie. Wenn Sie einen Ordner löschen oder den **Tab Type** eines Ordners auf einen anderen Typ ändern, werden seine Tabs auf die oberste Ebene zurückverschoben.

## Tabs neu anordnen

Sie können die Reihenfolge ändern, in der die Tabs in der Mobile-App erscheinen. Verwenden Sie bei jedem Tab die Pfeile **Move Up** und **Move Down**, um sie umzuordnen. Tabs innerhalb eines Ordners werden nur innerhalb dieses Ordners verschoben. Die Reihenfolge auf dieser Seite entspricht der Reihenfolge, die Ihre Mitglieder in der App sehen.

:::info
Manche Tabs erscheinen automatisch, wenn bestimmte Bedingungen erfüllt sind — zum Beispiel kann ein Tab vom Typ Live Stream erscheinen, sobald ein Stream aktiv ist. Manuell hinzugefügte Tabs geben Ihnen dagegen die volle Kontrolle darüber, was Ihre Mitglieder jederzeit sehen.
:::

:::tip
Halten Sie die Anzahl der Tabs überschaubar. Drei bis fünf Tabs funktionieren für die meisten Gemeinden gut. Zu viele Tabs können die Navigation für Ihre Mitglieder unübersichtlich machen.
:::

## App Theme {#app-theme}

**Mobile > App Theme** (`/mobile/theme`) legt die Farben fest, die in der B1-App, im Mitgliederportal und am Check-in-Kiosk verwendet werden. Dafür benötigen Sie die Berechtigung **Edit Church Settings**.

1. Klappen Sie **Light Mode** oder **Dark Mode** auf.
2. Wählen Sie für jede Farbe – **Background**, **Surface**, **Primary**, **Primary Contrast** (Text auf Schaltflächen und Kopfzeilen in der Primärfarbe), **Secondary** und **Text Color** – ein Farbfeld an, um eine Farbe auszuwählen, oder geben Sie sie im Feld **Hex** ein. Die **Preview** darunter zeigt eine Kopfzeile, eine Karte mit sekundärem Text, eine Schaltfläche neben einer **Disabled**-Schaltfläche und einen **Selected tab**, so wie er in der Tab-Leiste der App aussieht. Ist eine Farbe vor ihrem Hintergrund schwer lesbar (Kontrastverhältnis unter 4,5 zu 1), nennt ein Hinweis über der Vorschau sie, zum Beispiel *Adjust Text Color or its background to reach a text contrast ratio of 4.5 to 1.* Die App selbst ersetzt außerdem überall dort, wo eine gespeicherte Farbe auf ihrem Hintergrund zu schwer lesbar wäre, durch eine lesbare Farbe (Weiß, Schwarz oder einen dunkleren oder helleren Ton).
3. Klicken Sie auf **Save**.

Mit **Reset to Defaults** setzen Sie die Standardfarben wieder ins Formular; klicken Sie anschließend auf **Save**, um sie zu übernehmen. Das eigene Design **Custom** von B1 Admin verwendet außerdem die Primärfarbe des Hellmodus — siehe [Ihr Profil verwalten](../profile/managing-profile.md). Der B1-Checkin-Kiosk verwendet immer die Farben des **Light Mode** — siehe [Kiosk-Anzeige](../../b1-checkin/getting-started/kiosk-display.md#colors).

Um die Mitglieder-App über diese Farben hinaus zu gestalten, klappen Sie **App CSS** auf, geben Ihr CSS ein und klicken auf **Save**. Es gilt nur innerhalb der Mitglieder-App, nicht auf Ihrer Website oder dem Check-in-Kiosk. Das **Custom CSS** Ihrer Website (unter **Website > Appearance**) gilt nicht in der App, daher gehören App-Stile hierher. Beginnen Sie jede Regel mit `.mobileAppRoot` (zum Beispiel `.mobileAppRoot h1 { font-family: Georgia, serif; }`). Leeren Sie das Feld und klicken Sie auf **Save**, um es zu entfernen. **Reset to Defaults** leert es nicht.

Um eigene Skripte in der Mitglieder-App auszuführen, klappen Sie **App JavaScript** auf. Bis Sie dieses Feld ändern und speichern, zeigt es Ihr Custom HTML der Website (unter **Website > Appearance**), und die App führt es weiterhin aus, wie bisher. Sobald Sie das Feld ändern und auf **Save** klicken, führt die App nur noch aus, was in diesem Feld steht, und nicht mehr das Custom HTML der Website; die beiden können daher voneinander abweichen. Verwenden Sie dasselbe Format wie bei Custom HTML, mit Code innerhalb von `<script>`-Tags. Die Skripte laufen nur in der Mitglieder-App, nicht auf Ihrer Website. Wenn Sie das Feld leer speichern, werden in der App keine Skripte ausgeführt. Skripte, die Bildschirme der App verändern, hängen davon ab, wie diese Bildschirme aufgebaut sind, was sich mit Verbesserungen der App ändern kann. Schreiben Sie sie daher so, dass sie nichts tun, wenn ein Element fehlt.

## Installationslink teilen {#sharing-the-install-link}

Die Seite **Member portal** (`/mobile/b1-mobile`) öffnet sich mit dem Feld **Install link**, das den Link zur Installationsseite Ihrer Gemeinde enthält. Mitglieder öffnen diesen Link auf ihrem Telefon, um die App zu erhalten.

1. Klappen Sie im Sprungmenü **Mobile** auf und klicken Sie auf **Member portal**.
2. Klicken Sie im Feld **Install link** oben auf den Link, um die Installationsseite selbst zu öffnen, oder auf **Copy**, um ihn zu kopieren (die Schaltfläche zeigt kurz **Copied**), und fügen Sie ihn dann in eine E-Mail, eine Textnachricht oder einen Social-Media-Beitrag ein.
3. Klicken Sie auf **QR Code**, um einen QR-Code für den Link anzuzeigen. Mit **Download PNG** speichern Sie ihn als Bild, mit dem Kopiersymbol unter dem Code kopieren Sie den Link. Klicken Sie auf **Close**, wenn Sie fertig sind.

Wer den Code scannt, landet auf der Installationsseite der App Ihrer Gemeinde.

:::tip
Legen Sie den QR-Code vor oder nach dem Gottesdienst in Ihren Gemeindebrief oder auf eine Folie, damit die Menschen die App direkt vor Ort installieren können.
:::

## Einstellungen für Mitgliederverzeichnis & Nachrichten {#member-directory--messaging-settings}

Der Punkt **Member portal** im selben Mobile-Bereich (`/mobile/b1-mobile`, Überschrift **Portal settings**) enthält die Einstellungen für das Mitgliederverzeichnis und private Nachrichten in der B1.church-Anwendung. Dafür benötigen Sie die Berechtigung **Edit Church Settings**. Ändern Sie eine der folgenden Einstellungen und klicken Sie unten auf der Seite auf **Save**:

- **Directory Approval Group** -- Die Gruppe, die Aktualisierungen des Mitgliederverzeichnisses und [Anträge auf Kontolöschung](../profile/account-deletion.md) prüft, bevor sie wirksam werden.
- **Show in Directory** -- Wer das Mitgliederverzeichnis öffnen kann und wer darin aufgeführt wird: **Admins Only**, **Members and Above** (Standard), **Regular Attendees and Above** oder **Visitors and Above**. Personen, deren Mitgliedsstatus unter der gewählten Stufe liegt, sehen das Verzeichnis nicht und werden darin nicht aufgeführt. **Admins Only** schließt das Verzeichnis für alle außer Mitarbeitende mit der Berechtigung People > View; (ein Mitgliedsstatus „Staff“ allein reicht nicht aus). Diese können das Verzeichnis unabhängig von dieser Einstellung immer öffnen und alle Einträge sehen. Gäste sind nie enthalten, da sich Personen, die sich online selbst registrieren, zunächst als Gäste anlegen.
- **Verzeichnis öffnet mit** -- Ob das Verzeichnis zuerst **People** (die Voreinstellung) oder **Households** auflistet. Mitglieder können zwischen beiden wechseln.
- **Visibility Preference** -- Legt den gemeindeweiten Standard für Mitglieder fest, die noch keine eigene Einstellung gewählt haben. **Address**, **Phone Number** und **Email** haben jeweils ein eigenes Auswahlmenü (jeweils mit der Voreinstellung **Members**) und bieten dieselben fünf Stufen, die überall dort gelten, wo die Sichtbarkeit festgelegt wird:
  - **Everyone** -- für alle sichtbar, auch für anonyme Besucher
  - **Members** -- nur für Personen mit einem Mitglieds- oder Mitarbeiterdatensatz sichtbar
  - **Groups Only** -- nur für Personen sichtbar, die mit dieser Person eine Gruppe teilen, sowie für Mitarbeitende
  - **My Group Leaders and Staff** -- nur für Leitende einer Gruppe, der diese Person angehört, sowie für Mitarbeitende sichtbar
  - **Staff Only** -- nur für Mitarbeitende sichtbar (alle, deren Mitgliedsstatus Staff ist oder die die Berechtigung People > View haben) sowie für die Person selbst

  „Mitarbeitende“ bedeutet in diesen Stufen alle, deren Mitgliedsstatus Staff ist oder die die Berechtigung People > View haben. Gruppenänderungen wirken sofort: Wer einer Gruppe beitritt oder zum Gruppenleitenden ernannt wird, kann die passenden Details der Mitglieder dieser Gruppe mit den Stufen **Groups Only** bzw. **My Group Leaders and Staff** sehen, ohne sich ab- und wieder anzumelden.

  Mitglieder können diese Standardwerte für ihren eigenen Datensatz über den Reiter **Privacy** ihres Profils in der B1.church-PWA überschreiben — siehe [Ihr Profil bearbeiten](/docs/b1-church/getting-started/me-page).
- **Minimum Age for Private Messages** -- Eine Kinderschutz-Funktion. B1 öffnet **keine neue** private Nachrichtenunterhaltung, wenn eine der beiden Personen jünger als dieses Alter ist. Maßgeblich ist das Geburtsdatum (ersatzweise wird die Rolle im Haushalt herangezogen, wenn kein Geburtsdatum hinterlegt ist). Personen unter diesem Alter bleiben im Verzeichnis vollständig sichtbar — blockiert wird nur die direkte Nachrichtenübermittlung, und zwar **in beide Richtungen**, für alle, auch für Mitarbeitende. Gruppenunterhaltungen und Nachrichten an die Eltern eines Kindes funktionieren weiterhin. Zur Auswahl stehen Off, 13, 16 oder 18; der Standard ist **18**. Bestehende Unterhaltungen bleiben unberührt. Um private Nachrichten für eine bestimmte Person unabhängig vom Alter zu sperren, aktivieren Sie stattdessen **Disable private messages** im Formular [Persönliche Daten](../people/adding-people.md#editing-details) dieser Person; das funktioniert auch dann, wenn diese Einstellung auf Off steht.

:::tip
Da die Altersprüfung auf Geburtsdaten beruht, achten Sie darauf, dass für Kinder in Ihrer Gemeinde Geburtsdaten hinterlegt sind. Diese Einstellung gehört zur gleichen Familie von Kinderschutzfunktionen wie die [Sicherheitseinstellungen für den Check-in](../attendance/checkin-safety.md).
:::

### Anmeldeaufforderung auf dem Startbildschirm {#home-screen-sign-in-prompt}

Besucher, die die App öffnen und sich nicht anmelden, sehen auf dem [Startbildschirm](/docs/b1-church/getting-started/navigating#home) einen kurzen Hinweis — standardmäßig *„Sign in to see your groups, giving, and more.“* — neben einer Schaltfläche **Sign In**. Mit den Einstellungen **Home screen sign-in prompt** auf derselben Seite Member portal (`/mobile/b1-mobile`) können Sie dies ändern:

- **Show sign-in prompt on the app home screen** -- Deaktivieren Sie diese Option, um sowohl den Hinweis als auch die Schaltfläche **Sign In** auf dem Startbildschirm auszublenden. Besucher können sich weiterhin über das App-Menü anmelden.
- **Sign-in prompt text** -- Ersetzen Sie den Standardtext durch Ihre eigene Nachricht (maximal 150 Zeichen). Lassen Sie das Feld leer, um den Standardtext zu verwenden. Dieses Feld ist deaktiviert, solange der Hinweis ausgeschaltet ist.

Klicken Sie auf **Save**, um die Änderungen zu übernehmen. Eine Meldung **Saved** bestätigt die Speicherung. Beim Speichern werden die zwischengespeicherten Einstellungen der App aktualisiert, sodass die Änderung beim nächsten Laden des Startbildschirms sichtbar ist.

### Hinweise zur Veranstaltungsanfrage {#event-request-instructions}

Mitglieder, die in der App **Request an Event** öffnen (siehe [Veranstaltungen & Räume anfragen](../../b1-church/events/requesting-events.md)), sehen oben auf der Seite einen kurzen Hinweis. Standardmäßig lautet er *„Staff will approve each room and item.“* Mit der Einstellung **Event request page** auf der Seite Member portal (`/mobile/b1-mobile`) können Sie ihn ersetzen:

- **Event request instructions** -- Ihr eigener Text mit maximal 1.000 Zeichen, der anstelle des Standardtextes angezeigt wird. Nutzen Sie ihn für Buchungsrichtlinien, die nötige Vorlaufzeit oder Bedingungen, denen Mitglieder mit ihrer Anfrage zustimmen. Lassen Sie das Feld leer, um den Standardsatz beizubehalten.

Klicken Sie auf **Save**, um die Änderungen zu übernehmen. Die Anfragen selbst werden unter [Kalenderfreigaben](../calendars/approvals.md) geprüft.

### Kacheln auf dem Startbildschirm {#home-screen-tiles}

Tabs mit einem Foto (siehe **Image** unter [Einen neuen Tab hinzufügen](#adding-a-new-tab)) erscheinen auf dem [Startbildschirm](/docs/b1-church/getting-started/navigating#home) der App als Fotokacheln in einem Bereich mit der Überschrift Ihres Gemeindenamens. Dazu gehört auch ein Tab „Verse of the Day“, sofern Sie ihm ein Foto zuweisen. Tabs mit Fotos erscheinen zusätzlich weiterhin in der Tab-Leiste.

Auf Telefonen zeigen die Rasterlayouts und die Fotoreiter innerhalb eines Ordners das ganze 16:9-Foto, genau wie die Vorschau im B1 Admin. Die scrollbaren Layouts verwenden etwas schmalere Kacheln, daher wird links und rechts ein wenig abgeschnitten. Reiter, die als Liste angezeigt werden, haben ein kleines quadratisches Vorschaubild aus der Mitte des Fotos.

Mit der Einstellung **Home screen tiles** auf derselben Seite Member portal (`/mobile/b1-mobile`) legen Sie fest, wie diese Kacheln angeordnet werden. Wählen Sie ein **Layout**:

- **Grid** -- Zwei Kacheln pro Zeile (Standard). Bei einer ungeraden Anzahl Kacheln nimmt die erste Kachel die volle Breite ein.
- **Scrolling row** -- Eine Reihe von Kacheln, die Mitglieder seitlich wischen.
- **Scrolling (automatic)** -- Dieselbe seitlich scrollbare Reihe, die sich aber auch selbst bewegt: etwa alle vier Sekunden rückt sie um eine Kachel weiter und beginnt nach der letzten Kachel wieder bei der ersten. Sie hält an, sobald ein Mitglied die Reihe berührt, darüberfährt oder per Tabulatortaste hineinspringt, und läuft einige Sekunden später wieder weiter. Auf Geräten mit reduzierter Bewegung bleibt die Reihe stehen und funktioniert wie **Scrolling row**.
- **List** -- Eine Liste mit einem kleinen Foto-Vorschaubild neben dem Namen jedes Tabs.
- **Grid and list** -- Die ersten drei Fototabs als Raster, wobei die erste Kachel die volle Breite einnimmt, und die nächsten drei darunter als Liste mit einem kleinen Vorschaubild neben jedem Namen. Bei mehr als drei zeigt die Überschrift des Bereichs einen Link **All**, der die Seite **More** der App öffnet; sie listet alle Tabs auf.
- **Scrolling (automatic) and list** -- Alle Fototabs in der oben beschriebenen, selbst weiterlaufenden Reihe, wobei die ersten drei zusätzlich darunter aufgelistet sind und bei mehr als drei derselbe Link **All** erscheint.

Bei beiden scrollenden Layouts erscheint unter den Kacheln, wenn mehr Kacheln vorhanden sind, als auf den Bildschirm passen, eine Reihe von Punkten — einer pro Kachel, wobei der Punkt der aktuellen Kachel gefüllt ist. Mitglieder können auf einen Punkt tippen, um zu dieser Kachel zu springen.

Klicken Sie auf **Save**, um die Änderungen zu übernehmen.

### Bereiche auf dem Startbildschirm {#home-screen-sections}

Angemeldete Mitglieder sehen ihre eigene Anwesenheitshistorie und eingereichte Formulare immer auf der [Me-Seite](/docs/b1-church/getting-started/me-page). Mit den Schaltern **Home screen sections** auf derselben Seite Member portal (`/mobile/b1-mobile`) können Sie diese Inhalte auch auf dem Startbildschirm anzeigen:

- **Show My Attendance on Home** -- Fügt einen Bereich **My Attendance** hinzu, der angibt, wie oft das Mitglied in den letzten 90 Tagen anwesend war, zeigt seine zwei letzten Besuche und enthält einen Link **History** zur vollständigen Anwesenheitsliste.
- **Show My Forms on Home** -- Fügt einen Bereich **My Forms** hinzu, der die zwei letzten Formulareinreichungen des Mitglieds und einen Link **All forms** enthält.

Beides ist standardmäßig ausgeschaltet. Ein Bereich erscheint nur für angemeldete Mitglieder, die mindestens einen anzuzeigenden Eintrag haben.

- **Show News on Home** – Fügt einen Bereich **News** direkt unter der Begrüßung hinzu. Er zeigt Ihre fünf neuesten veröffentlichten [Blogbeiträge](../website/blog.md) als Fotokarten in einer Reihe, die sich selbstständig weiterbewegt. Ein Tipp auf eine Karte öffnet den vollständigen Beitrag in der App; ein Link **All news** listet Ihre aktuellen Beiträge auf (die Ansicht für Mitglieder finden Sie unter [Neuigkeiten](/docs/b1-church/content/news)). Sobald die Option aktiv ist, können Sie mit **Only these categories** eine oder mehrere Blogkategorien ankreuzen (zum Beispiel *Announcements* und *Events*), sodass nur Beiträge in diesen Kategorien erscheinen; wählen Sie **All posts**, um alle Häkchen zu entfernen und alles anzuzeigen. Neuigkeiten sind für alle sichtbar, die die App öffnen, ob angemeldet oder nicht, da Blogbeiträge auf Ihrer Website öffentlich sind. Die Option ist standardmäßig ausgeschaltet und erscheint nur, wenn mindestens ein veröffentlichter Beitrag vorhanden ist.

### Verse of the Day {#verse-of-the-day}

Aktivieren Sie **Show the Verse of the Day over a picture on Home**, um hinter dem Vers auf dem [Startbildschirm](/docs/b1-church/getting-started/navigating#home) der App ein Bild anzuzeigen, wobei der Vers in Weiß darüber steht. Das Bild wechselt jeden Tag passend zum Vers. Die Option ist standardmäßig ausgeschaltet; dann wird der Vers als einfacher Text angezeigt. Sie wirkt sich nur aus, wenn Ihre App einen Tab **Verse of the Day** hat. Kann das Bild nicht geladen werden, sehen Mitglieder den einfachen Text.

Aktivieren Sie **Add church name to shared Verse of the Day images**, damit der Name Ihrer Gemeinde unten auf dem Bild [Verse of the Day](/docs/b1-church/content/verse-of-the-day) erscheint, wenn es jemand aus der App oder von Ihrer Website teilt oder herunterlädt. Die Option ist standardmäßig ausgeschaltet.

Klicken Sie auf **Save**, um die Änderungen zu übernehmen.

## Push-Benachrichtigungen {#push-notifications}

**Mobile > Push Notifications** (`/mobile/notifications`) sendet oder plant Push-Benachrichtigungen an Personen, die die B1-App mit aktivierten Benachrichtigungen installiert haben. Um an alle zu senden, benötigen Sie **Edit Content**; für den Versand an eine Gruppe **Edit Group Members**.

1. Klicken Sie auf **Send Notification**.
2. Wählen Sie die **Audience**: **Everyone with the app** oder eine Ihrer Gruppen. B1 zeigt an, wie viele Personen die Push-Nachricht erreichen wird und wie viele sie deaktiviert haben; Sie selbst sind von Ihren eigenen Push-Nachrichten ausgenommen.
3. Geben Sie einen **Title** (maximal 80 Zeichen) und eine **Message** (maximal 240 Zeichen) ein sowie optional einen **Open link or flyer URL** (eine `https`-Adresse oder einen Pfad innerhalb der App wie `/groups`) und eine **Image URL** (eine `https`-Adresse). Dies sind dieselben Felder wie bei einer [Gruppenbenachrichtigung](../groups/group-members.md#sending-push-notifications-to-group-members). Eine Vorschau unter den Feldern zeigt, wie die Benachrichtigung aussehen wird.
4. Unter **When** belassen Sie **Send now** oder wählen **Schedule for later** und einen **Send at**-Zeitpunkt in der Zukunft.
5. Klicken Sie auf **Send Notification** (bzw. **Schedule Notification**).

Die Seite listet **Scheduled**-Benachrichtigungen auf (jeweils mit **Edit**, **Send now** und **Cancel**; beim Bearbeiten können Sie Text, Links und Zeitpunkt ändern, aber nicht die **Audience**, und die Schaltfläche heißt dann **Save Changes**) sowie **Recent**-Benachrichtigungen mit ihrem Status, etwa *Sent: 12 of 15*, *Cancelled* oder *Missed (the send time passed)*. Klicken Sie auf **Remove**, um eine abgeschlossene Benachrichtigung von der Liste zu nehmen, oder auf **Clear all**, um alle gesendeten, fehlgeschlagenen und abgebrochenen Benachrichtigungen zu entfernen. Zeitangaben werden in der [Zeitzone](./church-settings.md#time-zone) Ihrer Gemeinde angezeigt, oder in der Ihres Computers, falls die Gemeinde keine festgelegt hat. Wer eine geplante Benachrichtigung erhält, wird beim Versand erneut ermittelt.

Wenn B1 versucht, eine Benachrichtigung zu senden, die mehr als 30 Minuten zu spät ist, wird sie als *Missed* markiert und nicht gesendet; eine Benachrichtigung, die dreimal fehlschlägt, zeigt *Failed* mit der Fehlermeldung. Wenn Sie eine Benachrichtigung aus der Liste entfernen, wird sie nicht bei Personen zurückgenommen, die sie bereits erhalten haben. Enthält eine Push-Nachricht keinen Link, öffnet ein Tipp darauf bei gemeindeweiten Nachrichten die Benachrichtigungsliste der App, bei Gruppennachrichten die Seite der Gruppe. Mitglieder, die **Church Announcements** in ihren [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) deaktiviert haben, erhalten diese Nachrichten nicht — unabhängig davon, ob sie an alle oder an eine Gruppe gehen.

## Wo diese Tabs erscheinen {#where-these-tabs-appear}

Die hier konfigurierten Tabs werden in der **B1.church-PWA** angezeigt, die Ihre Mitglieder von jeder Seite unter `https://yourchurchname.b1.church` installieren. Änderungen auf dieser Seite sind sichtbar, sobald ein Mitglied die App das nächste Mal öffnet.

Auf einem Telefon zeigt die untere Tab-Leiste **Home**, bis zu drei Ihrer Tabs und **More**; auf dem Computer zeigt die Kopfzeile bis zu fünf, so viele, wie in das Fenster passen. Ein Tab mit gesetztem **Short navigation label** verwendet diese Kurzbezeichnung an beiden Stellen. Eingebaute Bildschirme (etwa Sermons, Giving oder Groups) erhalten ihre Plätze zuerst, und Tabs vom Typ **Internal Page** füllen die übrig gebliebenen Plätze. Tabs vom Typ **External URL** und **Verse of the Day** erhalten nie einen Platz. Jeder Tab, auch solche ohne Platz, wird auf der Seite **More** der App aufgelistet.

Eine Ausnahme bilden Tabs innerhalb eines Tabs vom Typ **Folder**: Sie erscheinen nur auf dem eigenen Bildschirm des Ordners, den Mitglieder durch Antippen öffnen. Dieser Bildschirm zeigt jeden Tab mit Bild als breites Fotobanner und darunter die Tabs ohne Bild als Liste. Ein Ordner, der keine für ein Mitglied sichtbaren Tabs enthält, ist für dieses Mitglied ausgeblendet. Siehe [Ordner-Tabs](../../b1-church/getting-started/navigating.md#folder-tabs). Was Mitglieder sehen, erfahren Sie unter [Navigation in der B1App](../../b1-church/getting-started/navigating.md).

## Nächste Schritte

- [Gemeindeeinstellungen](./church-settings.md) -- Gemeindeinformationen und Branding konfigurieren
- [Rollen & Berechtigungen](./roles-permissions.md) -- Zugriff für Ihr Team verwalten
- [Check-In](../attendance/check-in.md) -- Die Seite **B1 CheckIn**: QR-Gastregistrierung, die Ankündigung zum Check-in und das Kiosk-Design
- [Check-in-Etiketten](../attendance/labels.md) -- Namensschilder und Abholzettel gestalten, die der Kiosk druckt
- [Veranstaltungen & Räume anfragen](../../b1-church/events/requesting-events.md) -- Was Mitglieder auf der Seite Request an Event sehen

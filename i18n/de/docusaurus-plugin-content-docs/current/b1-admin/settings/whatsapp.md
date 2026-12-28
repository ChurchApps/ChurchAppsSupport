---
title: "WhatsApp-Nachrichten"
description: "Senden Sie B1-Nachrichten über WhatsApp: Verbinden Sie die eigene Nummer Ihrer Gemeinde, lassen Sie Nachrichtenvorlagen von Meta genehmigen und erfahren Sie, wie sich das Senden von SMS unterscheidet."
---

# WhatsApp-Nachrichten

<div class="article-intro">

Wenn Ihre Mitglieder WhatsApp statt SMS nutzen, können Sie WhatsApp als Texting-Anbieter Ihrer Gemeinde wählen. Gruppen- und Einzelnachrichten, Erinnerungen, Dienstanfragen, Workflow-Texte und Check-in-Nachrichten werden dann über die eigene WhatsApp-Nummer Ihrer Gemeinde versendet. Die Einrichtung findet teils in B1 Admin, teils auf der Website von Meta statt, dem Unternehmen, dem WhatsApp gehört.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Eine Telefonnummer für die Gemeinde, die eine SMS oder einen Sprachanruf empfangen kann und **nicht bei WhatsApp verwendet wird**. Eine Nummer, die bereits bei WhatsApp registriert ist, muss dort zuerst gelöscht werden, und sie kann nicht in der WhatsApp- oder WhatsApp-Business-App genutzt werden, solange sie mit B1 verbunden ist.
- Ein Facebook-Konto für die Person, die die Einrichtung vornimmt
- Eine Zahlungskarte für die Nachrichtengebühren von Meta
- Die Webadresse der Datenschutzerklärung Ihrer Gemeinde, die Meta beim Veröffentlichen Ihrer App verlangt
- Ein B1-Admin-Benutzer, der Kircheneinstellungen bearbeiten und Nachrichten senden kann
- Die Zustimmung der Personen, denen Sie schreiben (siehe [Zustimmung einholen](#getting-permission))

</div>

## Worin sich WhatsApp von SMS unterscheidet {#how-whatsapp-differs-from-sms}

- **Meta genehmigt zuerst den Wortlaut.** B1 sendet jede WhatsApp-Nachricht mit einer **Vorlage**, also einem Wortlaut, den Meta geprüft hat. Eine Vorlage kann Platzhalter haben, die Sie jedes Mal ausfüllen. B1 stellt Ihnen zwei allgemeine Vorlagen zur Einreichung bereit, damit Sie ohne eigene Texte starten können.
- **Meta rechnet direkt mit Ihrer Gemeinde ab.** Der Preis hängt von der Art der Nachricht und vom Land des Empfängers ab. Werbenachrichten, zu denen allgemeine Ankündigungen gehören, kosten meist mehr als Dienstnachrichten wie Erinnerungen. Siehe [Preise von Meta](https://business.whatsapp.com/products/platform-pricing).
- **Neue Konten haben ein Tageslimit.** Sie können innerhalb von 24 Stunden Nachrichten an bis zu 250 verschiedene Personen beginnen. Die Verifizierung Ihrer Organisation bei Meta ist eine Möglichkeit, das Limit auf 2.000 anzuheben.
- **Die Zustellung ist nicht garantiert.** Meta kann begrenzen, wie viele Werbenachrichten eine Person erhält, und liefert sie nicht an US-Nummern.
- **Nachrichten sind kürzer.** Eine selbst geschriebene Nachricht darf bis zu 900 Zeichen haben, und ihre Zeilenumbrüche werden entfernt.

## Ihr Meta-Konto einrichten {#set-up-your-meta-account}

Halten Sie während der Arbeit eine private Notiz offen. Sie sammeln drei Werte für B1: ein **Access Token**, eine **WhatsApp Business Account ID** und eine **Phone Number ID**.

:::info
Meta ändert seine Bildschirme häufig, daher kann eine Schaltfläche einen etwas anderen Namen haben als hier gezeigt. Der eigene [Einstiegsleitfaden von Meta](https://developers.facebook.com/documentation/business-messaging/whatsapp/get-started) enthält die aktuellsten Schritte.
:::

### 1. Eine Meta-App erstellen {#create-a-meta-app}

1. Öffnen Sie das [Meta App Dashboard](https://developers.facebook.com/apps/), melden Sie sich an und klicken Sie auf **Create App**.
2. Geben Sie einen Namen ein, zum Beispiel den Namen Ihrer Gemeinde, und eine Kontakt-E-Mail-Adresse.
3. Wählen Sie **Connect with customers through WhatsApp** und klicken Sie auf **Next**.
4. Wählen Sie das Business-Portfolio Ihrer Gemeinde oder erstellen Sie eines, falls Sie noch keines haben.
5. Schließen Sie die übrigen Bildschirme ab und klicken Sie auf **Create app**.
6. Klicken Sie auf **Start using the API**. Wählen Sie unter **API Setup** Ihr Konto aus oder klicken Sie auf **Create a WhatsApp Business account**.
7. Kopieren Sie die ID des Kontos. Dies ist Ihre **WhatsApp Business Account ID**. Meta nennt sie auf manchen Bildschirmen jetzt **Messaging account ID**.

### 2. Ihre Telefonnummer hinzufügen {#add-your-phone-number}

1. Fügen Sie unter **API Setup** die Telefonnummer Ihrer Gemeinde hinzu. Meta stellt Ihnen außerdem eine Testnummer bereit, verwenden Sie diese aber nicht in B1.
2. Geben Sie den Namen Ihrer Gemeinde als Anzeigenamen ein. Das ist der Name, den Personen in WhatsApp sehen.
3. Geben Sie den Code ein, den Meta per SMS oder Sprachanruf an die Nummer sendet.
4. Wählen Sie Ihre Nummer in der Liste **From** aus und kopieren Sie ihre **Phone number ID**. Das ist eine lange ID, nicht die Telefonnummer selbst.
5. Fügen Sie im [WhatsApp Manager](https://business.facebook.com/wa/manage/home/) dem Konto eine Zahlungsmethode hinzu.

### 3. Ein dauerhaftes Access Token erstellen {#create-a-permanent-access-token}

Das Token, das **API Setup** anbietet, ist für Tests gedacht und hört bald auf zu funktionieren. Erstellen Sie stattdessen ein dauerhaftes:

1. Öffnen Sie die [Meta Business Settings](https://business.facebook.com/settings/) und klicken Sie auf **System users**.
2. Klicken Sie auf **Add**, geben Sie einen Namen wie *B1* ein und wählen Sie die Rolle **Admin**.
3. Wählen Sie den neuen Systembenutzer aus und klicken Sie auf **Assign assets**.
4. Wählen Sie Ihre App aus und schalten Sie **Manage app** ein. Wählen Sie dann Ihr WhatsApp-Konto aus und schalten Sie die volle Kontrolle ein. Wenn Meta ein WhatsApp-Konto und ein Messaging-Konto getrennt auflistet, tun Sie dies für beide.
5. Klicken Sie auf **Assign assets**. Es kann einige Minuten dauern, bis die Änderung erscheint.
6. Klicken Sie auf **Generate token**, wählen Sie Ihre App und die Option für ein Token, das nie abläuft.
7. Wählen Sie die Berechtigungen **whatsapp_business_messaging** und **whatsapp_business_management**.
8. Klicken Sie auf **Generate token** und kopieren Sie das Token.

:::warning
Wer dieses Token besitzt, kann Nachrichten senden, die Ihre Gemeinde bezahlt. Schicken Sie es nicht per E-Mail und teilen Sie es nicht in einem Chat.
:::

## WhatsApp in B1 Admin verbinden {#connect-whatsapp-in-b1-admin}

1. Klicken Sie auf der Seite **Settings** in der linken Liste auf **Texting** und dann im Abschnitt **Texting** auf **Edit**.
2. Stellen Sie **Provider** auf **WhatsApp** ein.
3. Geben Sie Ihr **Access Token**, Ihre **WhatsApp Business Account ID** und Ihre **Phone Number ID** ein.
4. Klicken Sie auf **Save**.

Beim Speichern wird Ihr bisheriger Texting-Anbieter ersetzt. Wenn Sie später zu diesem Anbieter zurückkehren, müssen Sie seine Schlüssel erneut eingeben.

### Ihre Nummer registrieren {#register-the-number}

Meta sendet keine Nachrichten von Ihrer Nummer, bevor sie registriert ist. Fügen Sie die Nummer zuerst bei Meta hinzu und verifizieren Sie sie, wie unter [Ihre Telefonnummer hinzufügen](#add-your-phone-number) beschrieben.

1. Öffnen Sie nach dem Speichern Ihrer WhatsApp-Daten den Abschnitt **Texting** erneut über **Edit**. Suchen Sie **WhatsApp number**; dort sehen Sie Ihre Nummer, ihren Anzeigenamen und ob sie **Connected** oder **Not connected** ist.
2. Ist sie **Not connected**, geben Sie eine **6-stellige PIN** ein. Hat die Nummer bereits eine PIN für die Zwei-Faktor-Verifizierung, geben Sie diese ein. Andernfalls wählen Sie eine neue, die dann zur PIN der Nummer wird.
3. Klicken Sie auf **Register number**. Wenn es funktioniert, sehen Sie *The number is registered with Meta.*

B1 speichert die PIN nicht. Bewahren Sie sie daher zusammen mit den übrigen Passwörtern Ihrer Gemeinde auf.

Wenn Meta später einen neuen Anzeigenamen für die Nummer genehmigt, klicken Sie auf **Register again**, damit der neue Name wirksam wird. Zu keinem anderen Zeitpunkt ist dies nötig.

:::warning
Meta sperrt eine Nummer für 72 Stunden, nachdem 10 Registrierungsversuche erfolgt sind. Lesen Sie bei einer Fehlermeldung zuerst, was dort steht, bevor Sie es erneut versuchen.
:::

### Antworten und Zustellergebnisse verbinden {#connect-replies}

Damit kann B1 STOP-Antworten erfassen und Nachrichten markieren, die nicht zugestellt werden konnten. Ihre Gemeinde braucht dies, bevor Sie Mitglieder anschreiben.

1. Gehen Sie in B1 Admin zurück zum Abschnitt **Texting**. Ist er geschlossen, klicken Sie auf **Edit**. Kopieren Sie die beiden nur lesbaren Felder: **Inbound (STOP) webhook URL** und **Webhook verify token**.
2. Öffnen Sie im [Meta App Dashboard](https://developers.facebook.com/apps/) Ihre App. Gehen Sie zu **Use cases**, klicken Sie neben dem Anwendungsfall WhatsApp auf **Customize** und öffnen Sie **Configuration**.
3. Fügen Sie die eingehende URL in **Callback URL** und das Verify-Token in **Verify token** ein und klicken Sie dann auf **Verify and save**.
4. Abonnieren Sie in der Liste der Webhook-Felder **messages**.
5. Klicken Sie im Menü der App auf **Publish** und erledigen Sie, was Meta verlangt, etwa ein App-Symbol und die Adresse Ihrer Datenschutzerklärung. Solange die App nicht veröffentlicht ist, sendet Meta an B1 möglicherweise nur Testereignisse, und echte STOP-Antworten gingen verloren.

Außerdem müssen Sie mindestens eine allgemeine Vorlage aus B1 Admin einreichen, wie im Folgenden beschrieben. Dieser Schritt teilt Meta mit, dass die Antworten Ihres Kontos an Ihre App gesendet werden sollen.

## Ihre Vorlagen genehmigen lassen {#get-your-templates-approved}

Sobald WhatsApp gespeichert ist, erscheint im Abschnitt **Texting** ein Bereich **Message templates**. Er enthält zwei allgemeine Vorlagen:

| Vorlage | Verwendet für | Kategorie bei Meta |
|---|---|---|
| **Reminder** | Erinnerungen an Veranstaltungen, Dienste und Aufgaben, Anfragen an Ehrenamtliche und Check-in-Nachrichten | Utility |
| **General announcement** | Alles, was Ihre Mitarbeitenden selbst schreiben, einschließlich Gruppentexten und Workflow-Texten | Marketing |

1. Wählen Sie eine **Language**: English, Français, Português oder Kiswahili.
2. Klicken Sie unter jeder Vorlage auf **Submit to Meta**. Der Name Ihrer Gemeinde wird dem Wortlaut für Sie hinzugefügt.
3. Öffnen Sie den Abschnitt später erneut, um den Status zu prüfen: **In review**, **Approved** oder **Rejected**. Die Prüfung kann bis zu 24 Stunden dauern.

Zum Beispiel lautet die englische Erinnerung:

> Reminder from Grace Church: *your message*
>
> Reply STOP to stop these messages.

Reichen Sie jede allgemeine Vorlage in einer Sprache ein, nämlich in der, die die meisten Ihrer Mitglieder lesen. B1 wählt nicht für jede Person eine Sprache. Das Wort für die Antwort ist in allen Sprachen STOP.

Ist nur **General announcement** genehmigt, werden Erinnerungen damit versendet. Umgekehrt gilt das nicht: Solange **General announcement** nicht genehmigt ist, können Mitarbeitende nur die Vorlagen versenden, die Ihre Gemeinde selbst verfasst hat.

:::info
Meta legt die endgültige Kategorie fest und kann eine Vorlage ablehnen oder ihre Kategorie später ändern. Lehnt Meta sie ab, erscheint der Grund unter der Vorlage.
:::

### Eigene Vorlagen schreiben {#writing-your-own-templates}

Für Nachrichten, die Sie oft senden, etwa eine Begrüßung für Gäste, schreiben Sie eine Vorlage im [WhatsApp Manager](https://business.facebook.com/wa/manage/message-templates/). Ein konkreter Wortlaut ist für Meta klarer als eine allgemeine Ankündigung, und er behält seine Zeilenumbrüche bei.

- Markieren Sie jeden Platzhalter mit doppelten geschweiften Klammern, etwa `{{first_name}}` oder `{{1}}`, und verwenden Sie jeden Platzhalter nur einmal.
- Setzen Sie Text vor den ersten und nach den letzten Platzhalter. Meta akzeptiert keine Vorlage, die mit einem Platzhalter beginnt oder endet.
- Halten Sie Platzhalter im Textkörper der Nachricht. B1 kann keine Vorlagen verwenden, die oben ein Bild, Video oder Dokument haben, oder die Platzhalter in der Kopfzeile oder den Schaltflächen enthalten.

Genehmigte Vorlagen erscheinen im Abschnitt **Texting** und im Textfenster unter **Your own templates**.

## Eine Testnachricht senden {#send-a-test-message}

Probieren Sie es mit Ihrer eigenen Nummer aus, bevor Sie Mitglieder anschreiben:

1. Öffnen Sie Ihren eigenen Datensatz in B1 Admin und prüfen Sie, ob Ihre Mobilnummer stimmt.
2. Klicken Sie auf **Send text message**, schreiben Sie eine kurze Nachricht und klicken Sie auf **Send**.
3. Wenn die Nachricht in WhatsApp ankommt, antworten Sie mit **STOP**. Nach einem Moment sollte B1 anzeigen, dass Sie sich von Texten abgemeldet haben.
4. Antworten Sie mit **START**, um wieder Nachrichten zu erhalten.

Kommt die Nachricht an, aber STOP hat keine Wirkung, gehen Sie [Antworten und Zustellergebnisse verbinden](#connect-replies) noch einmal durch.

## Nachrichten senden {#sending-messages}

Die Schaltfläche **Text** funktioniert an denselben Stellen wie bei [anderen Texting-Anbietern](./church-settings.md#texting). Im Textfenster gilt:

- **Um eine eigene Vorlage zu verwenden**, wählen Sie sie unter **WhatsApp template** aus und füllen Sie jeden **Blank** aus. Die fertige Nachricht wird unter den Platzhaltern angezeigt. Klicken Sie auf einen Chip wie **First Name**, um ein Feld für Personendaten in einen Platzhalter zu setzen.
- **Um selbst eine Nachricht zu schreiben**, lassen Sie **Write your own message** ausgewählt. Sie wird innerhalb der Vorlage **General announcement** versendet, in einer Zeile, mit bis zu 900 Zeichen.

[Workflow-Texte](../serving/workflows.md#sending-a-text) haben keine Vorlagenliste. Stimmt der fertige Text Wort für Wort mit einer Ihrer genehmigten Vorlagen überein, abgesehen von den Platzhaltern, verwendet B1 diese Vorlage. Andernfalls verwendet B1 **General announcement**. Erinnerungen und Check-in-Nachrichten funktionieren ebenso, verwenden aber **Reminder**.

Antworten außer STOP und START erscheinen nicht in B1.

:::warning
Verlassen Sie sich im Notfall nicht allein auf WhatsApp, um Eltern zu erreichen. Eine Nachricht kann sich verzögern oder gar nicht zugestellt werden. Halten Sie daher immer einen zweiten Weg bereit, um sie zu erreichen.
:::

### Telefonnummern {#phone-numbers}

Am besten speichern Sie Nummern mit der Ländervorwahl, etwa +234 803 123 4567. Hat eine Nummer keine Ländervorwahl, verwendet B1 das Land der WhatsApp-Nummer Ihrer Gemeinde. Bei einer Gemeinde mit nigerianischer Nummer wird aus 0803 123 4567 also +234 803 123 4567.

## Zustimmung einholen {#getting-permission}

Meta verlangt, dass Personen zustimmen, bevor Sie ihnen schreiben. Die Person muss Ihnen ihre Mobilnummer geben und bestätigen, dass sie Nachrichten Ihrer Gemeinde möchte; der Name Ihrer Gemeinde muss bei der Zustimmung klar erkennbar sein. Ein Papierformular oder ein Formular auf Ihrer Website ist ausreichend. Halten Sie fest, wer zugestimmt hat, und beachten Sie die Datenschutzgesetze Ihres Landes.

Mitglieder aktivieren Erinnerungen selbst über **WhatsApp messages** in ihren [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md).

Jede Person kann mit **STOP** antworten, um sich abzumelden. Eine Ausnahme bildet eine Person, die ihre Telefonnummer hinter einem WhatsApp-Benutzernamen verbirgt. B1 kann dann nicht erkennen, wer dieses STOP gesendet hat. Wenn Ihnen jemand mitteilt, dass er weiterhin Nachrichten erhält, entfernen Sie die Mobilnummer aus seinem Datensatz in B1 Admin.

## Fehlerbehebung {#troubleshooting}

- **„Your templates could not be loaded“** -- Das Access Token oder die WhatsApp Business Account ID ist falsch, oder dem Token fehlt die Berechtigung **whatsapp_business_management**. Prüfen Sie, ob Sie die Phone Number ID nicht im falschen Feld eingegeben haben.
- **Meta kann die Callback-URL nicht verifizieren** -- Kopieren Sie die **Inbound (STOP) webhook URL** und das **Webhook verify token** erneut aus B1 Admin. Beide müssen exakt übereinstimmen.
- **„The template was submitted, but Meta did not connect replies“** -- Ihre Vorlage ist in Ordnung, aber STOP-Antworten erreichen B1 nicht. Prüfen Sie, ob der Systembenutzer volle Kontrolle sowohl über die App als auch über das WhatsApp-Konto hat. Reichen Sie dann eine allgemeine Vorlage erneut ein, bei Bedarf in einer anderen Sprache.
- **„Meta has not approved any of your WhatsApp templates yet“** -- Reichen Sie die allgemeinen Vorlagen ein oder warten Sie, bis Meta die Prüfung abgeschlossen hat.
- **„No approved WhatsApp template fits this message“** -- **General announcement** ist noch nicht genehmigt, und die Nachricht entspricht keiner Ihrer eigenen Vorlagen.
- **„Your number could not be loaded“** -- Prüfen Sie das Access Token und die **Phone Number ID**.
- **Die Registrierung schlägt mit Fehler 133005 fehl** -- Die PIN ist falsch. Haben Sie sie vergessen, öffnen Sie die Einstellungen der Nummer im WhatsApp Manager und ändern Sie sie unter **Two-step verification**.
- **Die Registrierung schlägt mit Fehler 133016 fehl** -- Es gab zu viele Versuche. Warten Sie 72 Stunden und versuchen Sie es dann erneut.
- **Jede Nachricht schlägt fehl** -- Prüfen Sie, ob die Nummer als [**Connected**](#register-the-number) angezeigt wird, ob das Konto eine Zahlungsmethode hat und ob die **Phone Number ID** in B1 zu Ihrer eigenen Nummer gehört und nicht zur Testnummer von Meta.
- **Einige Nachrichten schlagen fehl** -- Die Person nutzt WhatsApp unter dieser Nummer möglicherweise nicht, Sie haben Ihr Tageslimit erreicht, oder Meta hat eine Werbenachricht zurückgehalten.

## Verwandte Artikel {#related-articles}

- [Kircheneinstellungen: Texting](./church-settings.md#texting) -- Andere Texting-Anbieter
- [Gruppenmitglieder per Text erreichen](../groups/group-members.md#texting-group-members) -- Eine ganze Gruppe anschreiben
- [Ereigniserinnerungen](../calendars/event-reminders.md) -- Menschen an bevorstehende Veranstaltungen erinnern
- [Benachrichtigungseinstellungen](../../b1-church/getting-started/notification-preferences.md) -- Was Mitglieder steuern können

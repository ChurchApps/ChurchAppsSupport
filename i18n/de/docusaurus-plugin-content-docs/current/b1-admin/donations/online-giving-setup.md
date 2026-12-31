---
title: "Einrichtung der Online-Spenden"
description: "Verbinden Sie Stripe, Kingdom Funding, Paystack oder PawaPay mit B1 Admin, damit Mitglieder über Ihre B1.church-Website online spenden können und die Gaben mit Ihren Datensätzen synchronisiert werden."
---

# Einrichtung der Online-Spenden

<div class="article-intro">

B1 Admin lässt sich mit **Stripe**, **Kingdom Funding**, **Paystack** (für Gemeinden in Afrika) und **PawaPay** (Mobile Money in Afrika) verbinden, damit Ihre Mitglieder über Ihre B1.church-Website online spenden können. Nach der Einrichtung erscheinen Online-Spenden automatisch in Ihren Spendenaufzeichnungen, zusammen mit manuell erfassten Gaben. So bleibt alles in einem System.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie Ihre [Spendenfonds](funds.md) ein, damit Spender ihre Gaben zweckgebunden angeben können
- Erstellen Sie ein Stripe-Konto unter [stripe.com](https://stripe.com) und aktivieren Sie es (nehmen Sie es aus dem Testmodus heraus)
- Halten Sie Ihre Anmeldedaten für B1 Admin bereit

</div>

## Stripe einrichten

1. Erstellen Sie ein Konto unter [stripe.com](https://stripe.com), falls Sie noch keines haben. Achten Sie darauf, Ihr Konto zu **aktivieren** und es aus dem Testmodus zu nehmen.
2. Gehen Sie in Stripe zu **Developers > API Keys**.
3. Kopieren Sie Ihren **Publishable Key**.
4. Melden Sie sich bei [B1 Admin](https://admin.b1.church/) an.
5. Gehen Sie zu **Settings** und öffnen Sie den Bereich **Giving**.
6. Klicken Sie im Bereich **Giving** auf **Edit**.
7. Setzen Sie den **Provider** auf **Stripe**.
8. Fügen Sie Ihren Publishable Key in das Feld **Public Key** ein.
9. Wechseln Sie zurück zu Stripe und zeigen Sie Ihren **Secret Key** an (Sie können ihn nur einmal einsehen, speichern Sie also eine Sicherungskopie).
10. Fügen Sie den Secret Key in das Feld **Secret Key** ein und klicken Sie auf **Save**.

:::warning
Ihr Stripe Secret Key wird nur einmal angezeigt. Kopieren Sie ihn an einen sicheren Ort, bevor Sie das Stripe-Dashboard verlassen. Wenn Sie ihn verlieren, müssen Sie einen neuen Schlüssel erzeugen.
:::

:::info
Jede Person, die die Einstellungen Ihrer Gemeinde bearbeiten darf, erhält eine E-Mail, wenn Online-Spenden eingerichtet werden oder sich das Konto ändert. Siehe [E-Mail bei Änderung der Spendeneinstellungen](giving-settings.md#change-alerts).
:::

## Die Währung wählen {#choosing-your-currency}

Nachdem Sie Stripe als Anbieter ausgewählt haben, erscheint neben Ihren API-Schlüsseln ein Auswahlmenü **Currency**. Wählen Sie die Währung, die der Abrechnungswährung Ihres Stripe-Kontos entspricht, damit Spenden korrekt belastet werden.

Wenn Sie noch keine Währung gespeichert haben, steht das Auswahlmenü auf der Währung des Landes Ihrer Gemeinde aus der Registrierung und nicht auf US-Dollar. Prüfen Sie vor dem Speichern, ob sie zu Ihrem Stripe-Konto passt.

Nimmt Ihre Gemeinde keine Online-Gaben an, belassen Sie **Provider** auf **None** und wählen Sie trotzdem eine **Currency** — die Liste enthält dann alle Währungen mit dem Hinweis „The currency your church records gifts in.“. Gaben, die Sie in Stapeln manuell erfassen, werden in dieser Währung verbucht, und die Spendensummen werden in dieser Währung angezeigt.

Unterstützte Währungen sind unter anderem USD, EUR, GBP, CAD, AUD, INR, JPY, SGD, HKD, SEK, NOK, DKK, CHF, MXN, BRL und PHP. Sie können die Standardwährung Ihres Kontos im [Stripe-Dashboard](https://dashboard.stripe.com/settings/currencies) prüfen oder ändern.

:::info
Die hier gewählte Währung gilt für einmalige Spenden, wiederkehrende Abonnements, Gebührenberechnungen und Spendenberichte. Wenn Sie die Währung später wechseln, verwenden nur neue Spenden und Abonnements die neue Währung — bestehende wiederkehrende Gaben laufen in der Währung weiter, in der sie angelegt wurden.
:::

:::warning
Stellen Sie sicher, dass Ihr Stripe-Konto die gewählte Währung akzeptiert. Unterstützt Ihr Stripe-Konto die gewählte Währung nicht, schlagen Spenden beim Bezahlen fehl.
:::

## Apple Pay und Google Pay

Gemeinden mit Stripe erhalten auf der öffentlichen Giving-Seite automatisch Schaltflächen für Apple Pay und Google Pay. Die Schaltflächen erscheinen für einmalige Gaben oberhalb der Kartenfelder, sobald der Spender einen Fonds und einen Betrag gewählt hat, und nur dann, wenn auf dem Browser oder Gerät des Spenders eine Wallet eingerichtet ist. Wiederkehrende Gaben verwenden weiterhin die Karten- oder Bankfelder.

Für Google Pay ist keine Einrichtung nötig. Apple Pay setzt voraus, dass die Domain Ihrer Giving-Seite bei Stripe registriert ist; B1 registriert sie beim ersten Laden der Giving-Seite auf Ihrer Domain. Wenn die Apple-Pay-Schaltfläche auf einem iPhone nicht erscheint, prüfen Sie im Stripe-Dashboard unter **Settings > Payment method domains**, ob Ihre Domain `yoursubdomain.b1.church` (oder Ihre eigene Domain) aufgelistet und verifiziert ist.

## Anonyme Gaben

Spender auf der öffentlichen Giving-Seite können **Give anonymously** ankreuzen. Eine anonyme Gabe wird ohne Spender verbucht, fließt trotzdem in den vom Spender gewählten Fonds und erscheint in Ihren Stapeln und Berichten als **Anonymous**. Die E-Mail-Adresse des Spenders ist weiterhin erforderlich, damit die Quittung versendet werden kann, aber es wird kein Personendatensatz angelegt. Anonyme Gaben sind nur einmalig möglich und erscheinen in keiner Zuwendungsbestätigung.

## Fehlgeschlagene wiederkehrende Gaben {#failed-recurring-gifts}

Schlägt eine wiederkehrende Gabe über Stripe oder Kingdom Funding fehl (zum Beispiel wegen einer abgelaufenen oder abgelehnten Karte), erscheint die fehlgeschlagene Belastung unter **Donations > Failed Gifts** mit dem Spender, dem Betrag, dem Datum und dem Grund, den der Zahlungsdienstleister angegeben hat. Klicken Sie auf **Retry**, um die Belastung erneut zu versuchen, sobald der Spender seine Zahlungsmethode aktualisiert hat.

B1 benachrichtigt den Spender außerdem per E-Mail, wenn die Belastung fehlschlägt, und erneut drei und sieben Tage später, falls sie immer noch nicht durchgegangen ist. Die E-Mail enthält einen Link, über den die Zahlungsmethode in B1.church aktualisiert werden kann. Die Seite, die E-Mails und das Panel **Failed events** auf der Seite Batches werden unter [Fehlgeschlagene Gaben](failed-gifts.md) beschrieben.

:::info
Wenn Ihre Gemeinde Stripe eingerichtet hat, bevor es diese Funktion gab, öffnen Sie **Settings** > **Giving**, klicken Sie auf Bearbeiten und einmal auf **Save**. Dadurch wird der Stripe-Webhook aktualisiert, sodass fehlgeschlagene Belastungen an B1 gemeldet werden. Bei Kingdom Funding prüfen Sie, ob der Webhook im Kontrollpanel von Kingdom Funding auch fehlgeschlagene Transaktionen sendet und nicht nur erfolgreiche.
:::

## Verlorene Kartenreklamationen (Stripe)

Reklamiert ein Spender eine Kartenspende bei seiner Bank und meldet Stripe, dass die Gemeinde die Reklamation **verloren** hat, markiert B1 die Gabe als **Refunded**, genau wie bei einer Rückerstattung. Sie fällt dann aus Zuwendungsbestätigungen, Summen und Berichten heraus. Reklamationen, die die Gemeinde gewinnt oder die anders enden, lassen die Gabe unverändert.

:::info
Wenn Ihre Gemeinde Stripe vor November 2026 eingerichtet hat, öffnen Sie **Settings** > **Giving**, klicken Sie auf Bearbeiten und einmal auf **Save**. Dadurch wird der Stripe-Webhook aktualisiert, sodass B1 erfährt, wenn eine Reklamation abgeschlossen ist.
:::

## Zahlungsmethoden, die für eine wiederkehrende Gabe verwendet werden

Eine gespeicherte Karte oder ein Bankkonto lässt sich nicht löschen, solange eine aktive wiederkehrende Gabe des Spenders darüber abgerechnet wird. Der Versuch zeigt: „This payment method is used by a recurring gift. Move the gift to another payment method, then delete this one.“ Das gilt für Mitarbeitende, die die Zahlungsmethoden eines Spenders verwalten, ebenso wie für Mitglieder. Bearbeiten Sie zuerst die wiederkehrende Gabe, sodass sie eine andere Methode verwendet, oder brechen Sie sie ab, und löschen Sie dann die alte Methode.

Diese Prüfung gilt für Stripe, Kingdom Funding und Paystack. Bei PayPal kann B1 nicht ermitteln, welche Methode eine wiederkehrende Gabe verwendet, daher wird das Löschen wie bisher ausgeführt.

## Eine Spendenseite zu Ihrer B1.church-Website hinzufügen

1. Gehen Sie zu [b1.church](https://b1.church/) und melden Sie sich an.
2. Klicken Sie auf das Symbol **Settings**.
3. Klicken Sie auf **Add Tab**.
4. Wählen Sie **Donation** als Typ.
5. Geben Sie einen Namen für den Tab ein (z. B. „Give“) und klicken Sie auf **Save**.
6. Ändern Sie optional das Symbol des Tabs — geben Sie „Giv“ in die Symbolsuche ein, um ein passendes Symbol für Spenden zu finden.

Ihre Spendenseite ist nun online. Mitglieder erreichen sie unter `yoursubdomain.b1.church/donate`.

## Ihren Spendenlink teilen {#sharing-your-giving-link}

Ihre Spenden-URL finden Sie in **B1 Admin**, wenn Sie auf das Symbol **Settings** klicken; dort sehen Sie Ihre Subdomain. Ihr Spendenlink folgt diesem Format:

`https://yoursubdomain.b1.church/donate`

Teilen Sie diesen Link auf Ihrer Website, in E-Mails oder im Gemeindebrief, damit Mitglieder wissen, wo sie online geben können. Um das Spendenformular selbst auf einer Website einzubinden, die Sie außerhalb von B1 hosten, lesen Sie [B1 auf Ihrer eigenen Website einbetten](../website/embedding.md).

Sie können auch oben auf **Donations > Funds** auf **Giving Page Link** klicken, um diesen Link zu kopieren oder als QR-Code herunterzuladen (**Download PNG**).

### Links mit voreingestelltem Fonds und Betrag {#links-with-a-preset-fund-and-amount}

Um Spender direkt zu einem bestimmten Fonds zu führen, gehen Sie zu **Donations > Funds** und klicken Sie beim Fonds auf **Giving Link**. Geben Sie optional einen Betrag ein und kopieren Sie dann den Link. Der Dialog zeigt außerdem einen QR-Code für denselben Link; klicken Sie auf **Download PNG**, um ihn für Gemeindebrief, Folie oder Plakat zu speichern. Wenn ein Spender den Link öffnet oder den Code scannt, sind Fonds und Betrag auf der Giving-Seite bereits ausgewählt. Der Link hat folgende Form:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25`

Dieselben Parameter funktionieren im Element **Donate Link** des Website-Baukastens.

### Links, die mit einer wiederkehrenden Gabe beginnen {#links-that-start-on-a-recurring-gift}

Die Dialoge **Giving Link** und **Giving Page Link** haben beide das Kontrollkästchen **Start as a recurring gift**. Wenn Sie es ankreuzen, erhält der Link (und sein QR-Code) den Zusatz `recurring=1`, zum Beispiel:

`https://yoursubdomain.b1.church/donate?fundId=FUND_ID&amount=25&recurring=1`

Das Spendenformular öffnet sich dann mit **Recurring** statt einmaliger Gabe. Spender sehen weiterhin beide Optionen und können vor dem Geben auf eine einmalige Gabe wechseln. Verwenden Sie dies für einen Button „Monatlich geben“ oder einen QR-Code auf einer Verpflichtungskarte.

:::info
Mitglieder, die bereits angemeldet sind, werden von `/donate` direkt auf ihre eigene Seite **Giving** geleitet. Fonds, Betrag und die Wahl „wiederkehrend“ aus dem Link werden übernommen, und das Spendenformular öffnet sich, bereit zum Ausfüllen.
:::

Hat ein Fonds eine **Description** (festgelegt auf der Seite [Funds](funds.md#fund-descriptions-on-the-giving-form)), wird sie unter dem Fonds angezeigt, wenn ein Spender den Link dieses Fonds öffnet.

## Spendenbenachrichtigungen

Stripe sendet bei jeder eingegangenen Spende eine E-Mail-Benachrichtigung. Um die E-Mail-Adresse für Benachrichtigungen zu ändern, gehen Sie zum Stripe-Dashboard, klicken Sie oben rechts auf Ihr Profil, wählen Sie **Profile** und aktualisieren Sie Ihre E-Mail-Adresse.

## E-Mails an Spender {#donor-emails}

B1 versendet eigene E-Mails an den Spender, im Namen Ihrer Gemeinde und mit Ihrem **Light Background Logo** oben. Sie brauchen daher für Online-Gaben kein separates Quittungsverfahren:

- **Thank You For Donating** -- wird an die E-Mail-Adresse der Gabe gesendet, sobald eine einmalige Gabe erfolgreich war oder eine wiederkehrende Gabe eingerichtet wurde. Sie listet jeden **Fund** und jeden **Amount** auf; hat der Spender die Bearbeitungsgebühr übernommen, enthält sie eine Zeile **Transaction Fee** und die **Total**. Bei einer wiederkehrenden Gabe zeigt sie außerdem das **Interval** und das Startdatum und einen Link „Modify your subscription here!“ zur Seite Giving des Spenders in B1.church. Anonyme Spender erhalten sie ebenfalls, da sie trotzdem eine E-Mail-Adresse angeben.
- **Your Recurring Donation Needs Attention** und **Your Recurring Donation Was Canceled** -- werden gesendet, wenn eine wiederkehrende Belastung fehlschlägt und wenn Stripe den Zeitplan schließlich abbricht. Siehe [Fehlgeschlagene Gaben](failed-gifts.md#what-the-donor-receives).

Gaben, die Sie von Hand in einem Stapel erfassen, lösen keine E-Mail aus; wenn der Spender eine Quittung möchte, drucken Sie eine [Quittung](recording-donations.md#printing-a-receipt-for-one-gift) dafür aus. Um Spender mit eigenen Worten zu danken, verwenden Sie einen [Workflow](../serving/workflows.md#triggers) vom Typ **Donation · Created** mit einer E-Mail-Vorlage.

## Optionen für die Bearbeitungsgebühr

Spender sehen auf dem Spendenformular immer ein Kontrollkästchen, mit dem sie die Bearbeitungsgebühr übernehmen können, damit Ihre Gemeinde den vollen Betrag erhält: „I'll generously add ... to cover the transaction fees so you can keep 100% of my donation.“ Um die Übernahme der Gebühr *verpflichtend* statt optional zu machen, gehen Sie zu **Settings > Giving**, klicken Sie auf Bearbeiten und aktivieren Sie den Schalter **Transaction Fee** neben Ihren Schlüsseln (der Hilfetext lautet „Automatically forces users to cover the transaction fees“). Das Formular zeigt dann „Transaction fees of ... are applied.“ und die Gebühr wird immer zur Summe addiert.

Die Sätze zur Berechnung der Gebühr finden Sie unter **Fees & statements**: **Flat Rate [ Credit Card ]** und **Transaction Fee [ Credit Card ]** für Karten, für Stripe-Bankeinzüge (ACH) in US-Dollar **Flat Rate [ ACH ]** (ein Prozentsatz) und **Hard limit [ ACH ]** sowie für Kingdom-Funding-Banküberweisungen **Flat Rate [ Kingdom Funding ACH ]** und **Transaction Fee [ Kingdom Funding ACH ]** (leer lassen, dann gelten für Banküberweisungen die Kartensätze). Sie beginnen mit den Standardsätzen Ihres Anbieters; ändern Sie sie, wenn Ihre verhandelten Sätze abweichen, und klicken Sie dann auf **Save**. Jedes Feld wird in der [Referenz der Giving-Einstellungen](giving-settings.md#processing-fee-rates) beschrieben.

:::tip
Machen Sie nach der Einrichtung eine kleine Testspende, um sicherzugehen, dass alles funktioniert, bevor Sie Online-Spenden Ihrer Gemeinde ankündigen.
:::

## Kingdom Funding einrichten

Kingdom Funding ist ein christlicher Zahlungsdienstleister, der Kredit- und Debitkarten sowie ACH-Banküberweisungen unterstützt. Wenn Ihre Gemeinde bei Kingdom Funding registriert ist, können Sie es als Spenden-Gateway verbinden.

:::info
Die Integration von Kingdom Funding befindet sich derzeit in der Beta-Phase. Wenden Sie sich an Ihren B1-Ansprechpartner, damit er sie für Ihre Gemeinde aktiviert.
:::

1. Registrieren Sie sich oder melden Sie sich unter [kingdomfundinginternational.com](https://kingdomfundinginternational.com/churches/apply) an.
2. Holen Sie sich Ihren **Tokenization Key** und Ihren **Source Key** aus dem Dashboard von Kingdom Funding.
3. Gehen Sie in B1 Admin zu **Settings**, öffnen Sie den Bereich **Giving** und klicken Sie auf Bearbeiten.
4. Setzen Sie den **Provider** auf **Kingdom Funding**.
5. Fügen Sie die Schlüssel in die Felder **Tokenization Key** und **Source Key** ein.
6. Geben Sie den **Webhook Key** ein (das Signaturgeheimnis des Webhooks aus dem Kontrollpanel von Kingdom Funding) und kopieren Sie die Webhook-URL, die unter dem Anbieter angezeigt wird, in Ihre Einstellungen bei Kingdom Funding, damit Kingdom Funding B1 über abgeschlossene Transaktionen informieren kann. Aktivieren Sie sowohl Ereignisse für erfolgreiche als auch für fehlgeschlagene Transaktionen, damit abgelehnte wiederkehrende Gaben unter [Failed Gifts](failed-gifts.md) erscheinen.
7. Klicken Sie auf **Save**.

Nach der Verbindung sehen Mitglieder auf der Spendenseite einen Schalter für Karte/Bank und können per Kreditkarte oder ACH-Überweisung geben. Banküberweisungen können eine andere Verarbeitungsgebühr haben als Kartenspenden; siehe [Gebühren für Kingdom Funding Bank (ACH)](giving-settings.md#kingdom-funding-ach-fees). Wenn eine Gabe bei Kingdom Funding, aber nicht in B1 erscheint, verwenden Sie [Fehlende Gaben importieren](stripe-import.md), um sie zu übernehmen.

## PayPal- und Venmo-Schaltflächen

PayPal wird für neue Einrichtungen nicht mehr in der Liste **Provider** angeboten. Gemeinden, die bereits mit **PayPal** verbunden sind, erhalten auf der Giving-Seite für einmalige Gaben die Schaltflächen **PayPal** und **Venmo** oberhalb der Kartenfelder. Spender, die eine davon anklicken, schließen die Zahlung in einem PayPal-Fenster ab, und die Gabe wird wie jede andere Online-Spende verbucht. Venmo erscheint nur für Spender in den Vereinigten Staaten auf Geräten, die PayPal als geeignet ansieht. Wiederkehrende Gaben verwenden weiterhin die Kartenfelder.

## Paystack (Afrika) einrichten

Stripe eröffnet für Gemeinden in Ghana, Nigeria, Kenia, Südafrika und der Elfenbeinküste keine Konten. [Paystack](https://paystack.com) tut dies, und es akzeptiert lokale Karten, **Mobile Money** (MTN MoMo, Vodafone Cash, AirtelTigo, M-PESA), Banküberweisungen und USSD — Spender zahlen in Ihrer Landeswährung (GHS, NGN, KES, ZAR, XOF).

1. Registrieren Sie sich unter [paystack.com](https://paystack.com) mit der Gewerbeanmeldung Ihrer Gemeinde und einem lokalen Bankkonto und schließen Sie die Aktivierungsprüfung (Go-live) von Paystack ab.
2. Öffnen Sie im Paystack-Dashboard **Settings → API Keys & Webhooks** und kopieren Sie den **Public Key** und den **Secret Key** (verwenden Sie die Live-Schlüssel, nicht die Testschlüssel).
3. Gehen Sie in B1 Admin zu **Settings**, öffnen Sie den Bereich **Giving** und klicken Sie auf Bearbeiten.
4. Setzen Sie den **Provider** auf **Paystack**, fügen Sie Public Key und Secret Key ein und wählen Sie Ihre **Currency**.
5. Kopieren Sie die **webhook URL**, die unter dem Anbieter angezeigt wird, gehen Sie zurück zum Paystack-Dashboard (**Settings → API Keys & Webhooks**) und fügen Sie sie in das Feld **Webhook URL** ein. So werden wiederkehrende Gaben und Mobile-Money-Zahlungen erfasst.
6. Speichern Sie.

Spender schließen ihre Zahlung in einem gesicherten Paystack-Fenster ab und können dort Karte, Mobile Money oder Banküberweisung wählen. Hinweise:

- **Wiederkehrende Gaben** benötigen eine Karte; Mobile Money kann nicht automatisch erneut belastet werden, daher erlaubt Paystack nur einmalige Mobile-Money-Gaben.
- Wiederkehrende Paystack-Gaben können in B1 abgebrochen, aber nicht pausiert oder bearbeitet werden — brechen Sie sie ab und legen Sie eine neue an, um den Betrag zu ändern.
- Die Standardwerte für die **Processing Fee** entsprechen den lokalen Kartensätzen von Paystack für Ihre Währung; bearbeiten Sie sie, wenn Ihre verhandelten Sätze abweichen.

## PawaPay einrichten (Mobile Money) {#pawapay}

[PawaPay](https://pawapay.io) akzeptiert **Mobile Money** in rund 20 afrikanischen Ländern über ein einziges Konto, darunter M-Pesa, MTN MoMo, Airtel Money, Orange Money und Wave. Spendende geben ihre Telefonnummer auf Ihrer Spendenseite ein und bestätigen die Gabe mit ihrer PIN für Mobile Money. Es wird keine Karte und kein Bankkonto benötigt. Welche Netzwerke Sie nutzen können, hängt davon ab, was PawaPay für Ihr Konto freigeschaltet hat.

1. Erstellen Sie ein Konto bei [PawaPay](https://dashboard.sandbox.pawapay.io/#/merchant-signup). Sie beginnen im Testdashboard (Sandbox); das Live-Dashboard wird geöffnet, nachdem PawaPay Ihre Kirche genehmigt hat.
2. Gehen Sie in B1 Admin zu **Settings**, öffnen Sie den Bereich **Giving** und klicken Sie auf **Bearbeiten**. Stellen Sie den **Provider** auf **PawaPay** ein und kopieren Sie die darunter angezeigte **Webhook-URL**.
3. Öffnen Sie im PawaPay-Dashboard **System Configuration → Callback URLs** und fügen Sie diese Adresse sowohl für **deposits** als auch für **refunds** ein. PawaPay verlangt dies, bevor Sie einen Token erstellen können.
4. Öffnen Sie weiterhin **System Configuration**, dann **API Tokens**, erzeugen Sie einen Token und kopieren Sie ihn. PawaPay zeigt ihn nur einmal an.
5. Fügen Sie ihn zurück in B1 Admin unter **API Token** ein, stellen Sie **Mode** passend zu dem Dashboard ein, aus dem er stammt (**Test (sandbox)** oder **Live**), und wählen Sie Ihre **Currency**.
6. Geben Sie Ihre PawaPay-Sätze unter **Fees & Statements** ein, wenn Spendende die Gebühr übernehmen können sollen.
7. Speichern Sie. B1 prüft den Token bei PawaPay und teilt Ihnen mit, wenn er nicht akzeptiert wird oder Ihr Konto die gewählte Währung nicht empfangen kann.

Hinweise:

- **Der Livebetrieb** erfordert einen neuen Token aus dem Live-Dashboard; die Callback-URLs müssen dort ebenfalls eingerichtet sein. Setzen Sie **Mode** auf **Live** und fügen Sie den neuen Token ein.
- **Wiederkehrende Gaben** sind nicht verfügbar, weil jede Zahlung über Mobile Money auf dem Telefon der spendenden Person bestätigt werden muss.
- **Jeweils nur eine Währung.** Spendende sehen die Netzwerke, die die von Ihnen gewählte Währung annehmen.
- Manche Netzwerke akzeptieren nur ganze Beträge, und jedes hat eigene kleinste und größte Zahlungsbeträge. Das Spendenformular informiert die spendende Person darüber.
- Lassen Sie **only accept signed requests** in PawaPay ausgeschaltet. B1 signiert seine Anfragen nicht und speichert nicht, wenn diese Option aktiv ist.
- **Erstattungen**, die in B1 gestartet werden, können eine Weile dauern. Sendet PawaPay das Geld noch zurück, wechselt die Gabe auf **Refunded**, sobald PawaPay dies bestätigt.

## Nächste Schritte

- Informationen zu jedem Feld unter **Settings > Giving** finden Sie in der [Referenz der Giving-Einstellungen](giving-settings.md)
- Verwenden Sie [Fehlende Gaben importieren](stripe-import.md), um Stripe- oder Kingdom-Funding-Transaktionen in B1 Admin zu übernehmen, wenn sie nicht automatisch synchronisiert werden
- Prüfen Sie Ihre [Spendenberichte](donation-reports.md), ob Online-Spenden korrekt erscheinen
- Erstellen Sie [Zuwendungsbestätigungen](giving-statements.md), die Online- und Offline-Spenden enthalten

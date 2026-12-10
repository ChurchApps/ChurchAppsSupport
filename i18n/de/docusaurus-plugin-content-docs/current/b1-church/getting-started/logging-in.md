---
title: "Anmelden bei B1.church und im Mitgliederbereich"
sidebar_label: "Anmelden"
description: "Melden Sie sich mit einem Passwort, einer Single-Sign-on-Anmeldung oder einem per E-Mail gesendeten Code im Mitgliederbereich von B1.church an. Verwenden Sie Codes zur Zwei-Faktor-Authentifizierung, setzen Sie ein vergessenes Passwort zurück und melden Sie sich ab."
---

# Anmelden

<div class="article-intro">

Wenn Sie sich bei B1.church anmelden, erhalten Sie Zugang zum Mitgliederbereich. Dort sehen Sie, was für Sie ansteht, verwalten Gruppen, geben online und nutzen alle Werkzeuge, die Ihre Gemeinde eingerichtet hat. Dieser Artikel erklärt, wie Sie sich anmelden (mit Passwort, Single Sign-on oder einem per E-Mail gesendeten Code), wie Sie Ihr Benutzermenü verwenden und wie Sie sich abmelden.

</div>

## Schulungsvideo

<YouTube id="Y5dVC9D6cLs" title="Logging In and Installing the B1.church App" next="Updating Your Profile and Notifications" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Sie benötigen ein ChurchApps-Konto. Um eines zu erstellen, siehe [Erste Schritte](./index.md).
- Sie benötigen die B1.church-Adresse Ihrer Gemeinde (zum Beispiel `https://ihrgemeindename.b1.church`).

</div>

## So melden Sie sich an

1. Rufen Sie die B1.church-Adresse Ihrer Gemeinde auf (zum Beispiel `https://ihrgemeindename.b1.church`).
2. Klicken Sie oben rechts im Kopfbereich auf die Schaltfläche **Anmelden**. Hat Ihre Gemeinde die Schaltfläche **Anmelden** für ihre Website nicht aktiviert, rufen Sie stattdessen `https://ihrgemeindename.b1.church/login` auf.
3. Geben Sie Ihre **E-Mail-Adresse** und Ihr **Passwort** ein oder klicken Sie auf **Mit Google fortfahren** oder **Mit Microsoft fortfahren**, sofern Single Sign-on angeboten wird. Möchten Sie kein Passwort verwenden, klicken Sie stattdessen auf **Mir einen Code per E-Mail senden** (siehe [Mit einem per E-Mail gesendeten Code anmelden](#signing-in-with-an-emailed-code)).
4. Klicken Sie auf **Anmelden**.

Haben Sie die [Zwei-Faktor-Anmeldung](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktiviert, fragt der nächste Bildschirm nach einem Code. Geben Sie den 6-stelligen Code aus Ihrer Authenticator-App oder einen Ihrer Backup-Codes ein und klicken Sie auf **Code prüfen**. Der Mitgliederbereich fragt den Code genauso ab, auf einem Bildschirm **Zwei-Faktor-Anmeldung** mit der Schaltfläche **Code prüfen** (und **Zurück zur Anmeldung**, falls Sie von vorn beginnen möchten).

Nach der Anmeldung kehren Sie zu der Seite zurück, auf der Sie vor dem Klick auf Anmelden waren. Haben Sie sich abgemeldet und direkt eine Seite des Mitgliederbereichs aufgerufen, werden Sie nach der Anmeldung automatisch zu dieser Seite zurückgeleitet.

## Anmelden im Mitgliederbereich

Der Mitgliederbereich (`/mobile`) hat eine eigene Anmeldeseite. Tippen Sie auf **Anmelden** auf der Startseite, auf der Seite **Mehr** oder auf einem anderen Bildschirm, der ein Konto erfordert. Geben Sie Ihre E-Mail-Adresse und Ihr Passwort ein (das Augensymbol zeigt oder verbirgt die Eingabe) und tippen Sie auf **Anmelden**. Außerdem können Sie hier auf **Mir einen Code per E-Mail senden** tippen, um sich ohne Passwort anzumelden, auf **Passwort vergessen?**, um Ihr Passwort zurückzusetzen, oder auf **Konto erstellen**, falls Sie noch keines haben. Google- und Microsoft-Anmeldung gibt es nur auf der Anmeldeseite der Website. Überall dort, wo ein 6-stelliger Code verlangt wird, wird er automatisch abgeschickt, sobald Sie alle sechs Ziffern eingegeben oder eingefügt haben.

Wenn Sie ein Passwort eingeben, einen Anmeldecode anfordern oder einen Code zum Zurücksetzen des Passworts für eine E-Mail-Adresse ohne Konto anfordern, zeigt der Mitgliederbereich „Wir konnten kein Konto mit dieser E-Mail-Adresse finden. Möchten Sie eines erstellen?“ mit einer Schaltfläche **Registrieren**. Sie öffnet die Registrierung mit Ihrer bereits eingetragenen E-Mail-Adresse. Bei der Registrierung prüft der Mitgliederbereich Ihre E-Mail-Adresse, sobald Sie das Feld verlassen. Ist Sie Ihrer Gemeinde bereits bekannt, wird Ihr Name ausgefüllt, und es heißt „Wir haben Ihren Datensatz bei“ Ihrer Gemeinde gefunden. „Schließen Sie die Registrierung ab, um Ihr Konto zu verknüpfen.“. Existiert bereits ein Konto für diese E-Mail-Adresse, heißt es: „Für diese E-Mail-Adresse existiert bereits ein Konto. Bitte melden Sie sich stattdessen an.“.

## Mit einem per E-Mail gesendeten Code anmelden {#signing-in-with-an-emailed-code}

Wenn Sie Ihr Passwort nicht mehr wissen oder es einfach nicht eingeben möchten, können Sie sich mit einem einmaligen Code anmelden, den Sie per E-Mail erhalten. Das funktioniert auf der Anmeldeseite der Website Ihrer Gemeinde, im Mitgliederbereich und auf der Anmeldeseite von B1 Admin.

1. Klicken Sie auf der Anmeldeseite auf **Mir einen Code per E-Mail senden**.
2. Geben Sie die E-Mail-Adresse Ihres ChurchApps-Kontos ein und klicken Sie auf **Code senden** (im Mitgliederbereich **Code senden**).
3. Prüfen Sie Ihre E-Mails auf einen **6-stelligen Code** und geben Sie ihn ein.
4. Klicken Sie auf **Anmelden** (im Mitgliederbereich **Code prüfen**). Sie sind angemeldet.

Ist der Code nicht angekommen, können Sie nach 30 Sekunden einen weiteren mit **Code erneut senden** anfordern. Um zu Ihrem Passwort zurückzukehren, klicken Sie auf **Mit Passwort anmelden** (im Mitgliederbereich **Zurück zur Anmeldung**). Haben Sie die [Zwei-Faktor-Anmeldung](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) eingeschaltet, geben Sie anschließend trotzdem den Code aus Ihrer Authenticator-App ein.

:::info
Der Code funktioniert nur einmal und läuft nach 10 Minuten ab. Nach fünf falschen Eingaben müssen Sie einen neuen Code anfordern. Ist der Code falsch oder abgelaufen, sehen Sie eine entsprechende Meldung. Per E-Mail gesendete Codes melden nur an bereits bestehende Konten an. Hat die eingegebene E-Mail-Adresse kein Konto, wird kein Code gesendet, und der Bildschirm zeigt „Kein Konto mit dieser E-Mail-Adresse gefunden. Bitte registrieren Sie sich, um fortzufahren.“ (im Mitgliederbereich erhalten Sie die oben beschriebene Aufforderung **Registrieren**). [Erstellen Sie zuerst ein Konto](./index.md) oder prüfen Sie die eingegebene Adresse. Kommt kein Code für eine Adresse an, zu der es ein Konto gibt, prüfen Sie Ihren Spam-Ordner.
:::

## Angemeldet bleiben

Sie bleiben auf demselben Browser oder in der installierten App angemeldet, bis Sie sich abmelden, auch wenn Sie eine Zeit lang nicht vorbeischauen. Ihre Sitzung bleibt bis zu etwa 30 Tage Inaktivität erhalten. Wenn Sie sich einmal anmelden, bleiben Sie auch beim Wechsel zwischen der Website Ihrer Gemeinde und dem Mitgliederbereich (`/mobile`) angemeldet. Sie müssen sich also nicht an jeder Stelle erneut anmelden.

## Auf den Mitgliederbereich zugreifen

Sobald Sie angemeldet sind, erreichen Sie den Mitgliederbereich, indem Sie oben rechts auf der Seite auf Ihren **Namen** klicken und im Menü **Mitgliederbereich** auswählen. Dort befinden sich alle persönlichen Werkzeuge Ihrer Gemeinde, darunter Ihr [Startbereich](./navigating.md), Ihre [Mein-Seite](./me-page.md), [Gruppen](../groups/index.md), [Spenden](../giving/index.md) und mehr.

## Ihr Benutzermenü

Nach der Anmeldung erscheint Ihr Name als Chip oben rechts auf der Seite. Klicken Sie darauf, um ein Menü mit folgenden Optionen zu öffnen:

- **Mitgliederbereich** -- Wechseln Sie zu Ihrem persönlichen Startbereich des Mitgliederbereichs.
- **Profil bearbeiten** -- Öffnet zwei weitere Auswahlmöglichkeiten: **Konto bearbeiten** (Ihre Anmelde-E-Mail, Ihr Passwort und Ihre Zwei-Faktor-Einstellungen, in B1 Admin) und **Gemeindeprofil bearbeiten** (Ihr Profil im [Verzeichnis](../community/member-directory.md) des Mitgliederbereichs).
- **Abmelden** -- Melden Sie sich von Ihrem Konto ab.

## Administratorzugang

Sind Sie Administrator Ihrer Gemeinde mit den passenden Berechtigungen, sehen Sie in Ihrem Benutzermenü außerdem die Option **Administrationsbereich**. Sie führt Sie zu B1 Admin, wo Sie Einstellungen, Personen, Gruppen und Inhalte Ihrer Gemeinde verwalten.

## Passwort vergessen

Wenn Sie sich nicht an Ihr Passwort erinnern:

1. Klicken Sie auf der Anmeldeseite auf **Passwort vergessen** (im Mitgliederbereich tippen Sie auf **Passwort vergessen?**).
2. Geben Sie die E-Mail-Adresse Ihres ChurchApps-Kontos ein und klicken Sie auf **Zurücksetzen** (im Mitgliederbereich **Code senden**).
3. Prüfen Sie Ihre E-Mails auf eine Nachricht mit einem **6-stelligen Bestätigungscode**. Der Code ist 15 Minuten gültig.
4. Geben Sie den Code ein und klicken Sie auf **Code prüfen**. Ist er nicht angekommen, können Sie nach 30 Sekunden auf **Code erneut senden** tippen.
5. Wählen Sie ein neues Passwort (mindestens 8 Zeichen), geben Sie es zur Bestätigung noch einmal ein und klicken Sie auf **Anmelden** (im Mitgliederbereich **Speichern und anmelden**). Sie sind mit Ihrem neuen Passwort angemeldet.

:::tip
Existiert für die E-Mail-Adresse kein Konto, wird kein Code gesendet, und der Bildschirm sagt dies stattdessen. Kommt der Code nicht innerhalb weniger Minuten an, prüfen Sie Ihren Spam-Ordner. Nach fünf falschen Versuchen wird der Code gesperrt. Fordern Sie in diesem Fall über die Seite Passwort vergessen einen neuen an.
:::

## Abmelden

Um sich abzumelden, klicken Sie oben rechts auf Ihren **Namen** und wählen Sie **Abmelden**. Sie werden abgemeldet und zurück zur öffentlichen Website geleitet.

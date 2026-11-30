---
title: "Anmelden bei B1.church und im Mitgliederportal"
sidebar_label: "Anmelden"
description: "Melde dich in deinem B1.church-Mitgliederportal mit einem Passwort, Single Sign-on oder einem per E-Mail gesendeten Code an, nutze Zwei-Faktor-Codes, setze ein vergessenes Passwort zurück und melde dich ab."
---

# Anmelden

<div class="article-intro">

Die Anmeldung bei B1.church verschafft dir Zugang zum Mitgliederportal, in dem du siehst, was für dich ansteht, Gruppen verwaltest, online spendest und alle Werkzeuge nutzt, die deine Gemeinde eingerichtet hat. Dieser Artikel erklärt, wie du dich anmeldest (mit Passwort, Single Sign-on oder einem per E-Mail gesendeten Code), durch dein Benutzermenü navigierst und dich abmeldest.

</div>

## Schulungsvideo {#training-video}

<YouTube id="Y5dVC9D6cLs" title="Anmelden und die B1.church-App installieren" next="Profil und Benachrichtigungen aktualisieren" nextUrl="/docs/b1-church/getting-started/editing-your-profile" />

<div class="prereqs">
<h4>Bevor du beginnst</h4>

- Du brauchst ein ChurchApps-Konto. Siehe [Erste Schritte](./index.md), um eines zu erstellen.
- Du brauchst die B1.church-Adresse deiner Gemeinde (zum Beispiel `https://yourchurchname.b1.church`).

</div>

## So meldest du dich an {#how-to-log-in}

1. Rufe die B1.church-Adresse deiner Gemeinde auf (zum Beispiel `https://yourchurchname.b1.church`).
2. Klicke oben rechts in der Kopfzeile auf die Schaltfläche **Anmelden**. Hat deine Gemeinde die Schaltfläche **Anmelden** für ihre Website nicht aktiviert, rufe stattdessen `https://yourchurchname.b1.church/login` auf.
3. Gib deine **E-Mail-Adresse** und dein **Passwort** ein oder klicke auf **Mit Google fortfahren** bzw. **Mit Microsoft fortfahren**, wenn Single Sign-on angeboten wird. Möchtest du kein Passwort verwenden, klicke stattdessen auf **Mir einen Code per E-Mail senden** (siehe [Mit einem per E-Mail gesendeten Code anmelden](#signing-in-with-an-emailed-code)).
4. Klicke auf **Anmelden**.

Wenn du die [Zwei-Faktor-Anmeldung](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktiviert hast, fragt der nächste Bildschirm nach einem Code. Gib den 6-stelligen Code aus deiner Authenticator-App oder einen deiner Backup-Codes ein und klicke auf **Code bestätigen**. Das Mitgliederportal fragt auf die gleiche Weise nach dem Code, auf einem Bildschirm **Zwei-Faktor-Anmeldung** mit einer Schaltfläche **Code bestätigen** (und **Zurück zur Anmeldung**, falls du neu beginnen möchtest).

Nach der Anmeldung kehrst du zu der Seite zurück, auf der du dich vor dem Klick auf Anmelden befandest. Wenn du abgemeldet direkt eine Seite des Mitgliederportals aufgerufen hast, wirst du nach der Anmeldung automatisch zu dieser Seite weitergeleitet.

## Im Mitgliederportal anmelden {#signing-in-from-the-member-portal}

Das Mitgliederportal (`/mobile`) hat einen eigenen Anmeldebildschirm. Tippe auf **Anmelden** auf der Startseite, der Seite **Mehr** oder auf einem anderen Bildschirm, der ein Konto erfordert, gib deine E-Mail-Adresse und dein Passwort ein (das Augensymbol zeigt oder verbirgt, was du eingetippt hast) und tippe auf **Anmelden**. Von dort aus kannst du außerdem auf **Mir einen Code per E-Mail senden** tippen, um dich ohne Passwort anzumelden, auf **Passwort vergessen?**, um dein Passwort zurückzusetzen, oder auf **Konto erstellen**, falls du noch keines hast. Google- und Microsoft-Anmeldung werden nur auf der Anmeldeseite der Website angeboten. Wo ein Bildschirm einen 6-stelligen Code verlangt, wird er automatisch abgeschickt, sobald du alle sechs Ziffern eingegeben oder eingefügt hast.

Versuchst du ein Passwort für eine E-Mail-Adresse ohne Konto, meldet das Portal: „Wir konnten kein Konto mit dieser E-Mail-Adresse finden. Möchtest du eines erstellen?“ mit einer Schaltfläche **Registrieren**, die die Registrierung mit deiner E-Mail-Adresse bereits ausgefüllt öffnet. Bei der Registrierung prüft das Portal deine E-Mail-Adresse, sobald du das Feld verlässt: Hat deine Gemeinde dich bereits erfasst, wird dein Name ausgefüllt und es heißt „Wir haben deinen Datensatz bei“ deiner Gemeinde gefunden – „Schließe die Registrierung ab, um dein Konto zu verknüpfen.“ Existiert bereits ein Konto, heißt es: „Für diese E-Mail-Adresse existiert bereits ein Konto. Bitte melde dich stattdessen an.“

## Mit einem per E-Mail gesendeten Code anmelden {#signing-in-with-an-emailed-code}

Wenn du dein Passwort nicht mehr weißt oder es einfach nicht eintippen möchtest, kannst du dich mit einem Einmalcode anmelden, der an deine E-Mail-Adresse gesendet wird. Das funktioniert auf der Anmeldeseite der Website deiner Gemeinde, im Mitgliederportal und auf der Anmeldeseite von B1 Admin.

1. Klicke auf dem Anmeldebildschirm auf **Mir einen Code per E-Mail senden**.
2. Gib die E-Mail-Adresse deines ChurchApps-Kontos ein und klicke auf **Code senden** (im Mitgliederportal **Code senden**).
3. Prüfe deine E-Mails auf einen **6-stelligen Code** und gib ihn ein.
4. Klicke auf **Anmelden** (im Mitgliederportal **Code bestätigen**). Du bist angemeldet.

Ist der Code nicht angekommen, kannst du nach 30 Sekunden einen neuen mit **Code erneut senden** anfordern. Um zu deinem Passwort zurückzukehren, klicke auf **Mit Passwort anmelden** (im Mitgliederportal **Zurück zur Anmeldung**). Hast du die [Zwei-Faktor-Anmeldung](../../b1-admin/profile/managing-profile.md#two-factor-sign-in) aktiviert, gibst du danach trotzdem den Code aus deiner Authenticator-App ein.

:::info
Der Code funktioniert nur einmal und läuft nach 10 Minuten ab. Nach fünf falschen Eingaben musst du einen neuen anfordern. Ist der Code falsch oder abgelaufen, siehst du eine entsprechende Meldung. Per E-Mail gesendete Codes melden nur an ein bestehendes Konto an; falls du noch keines hast, [erstelle zuerst ein Konto](./index.md). Aus Sicherheitsgründen zeigt der Bildschirm nie an, ob eine E-Mail-Adresse ein Konto hat. Kommt also kein Code an, prüfe deinen Spam-Ordner und die eingegebene Adresse.
:::

## Angemeldet bleiben {#staying-signed-in}

Du bleibst auf demselben Browser oder in derselben installierten App angemeldet, bis du dich abmeldest, auch wenn du längere Zeit nicht vorbeischaust -- deine Sitzung wird für bis zu etwa 30 Tage Inaktivität aufrechterhalten. Eine einmalige Anmeldung hält dich auch angemeldet, wenn du zwischen der Website deiner Gemeinde und dem Mitgliederportal (`/mobile`) wechselst, sodass du dich nicht an jeder Stelle erneut anmelden musst.

## Auf das Mitgliederportal zugreifen {#accessing-the-member-portal}

Sobald du angemeldet bist, erreichst du das Mitgliederportal, indem du oben rechts auf der Seite auf deinen **Namen** klickst und im Menü **Mitgliederportal** auswählst. Im Mitgliederportal befinden sich alle deine persönlichen Gemeindewerkzeuge, darunter dein [Startseiten-Dashboard](./navigating.md), deine [Ich-Seite](./me-page.md), [Gruppen](../groups/index.md), [Spenden](../giving/index.md) und mehr.

## Dein Benutzermenü {#your-user-menu}

Nach der Anmeldung erscheint dein Name als Chip oben rechts. Klicke darauf, um ein Menü mit den folgenden Optionen zu öffnen:

- **Mitgliederportal** -- Zu deinem persönlichen Dashboard im Mitgliederportal.
- **Profil bearbeiten** -- Öffnet zwei weitere Auswahlmöglichkeiten: **Konto bearbeiten** (deine Anmelde-E-Mail, dein Passwort und deine Zwei-Faktor-Einstellungen im B1 Admin) und **Gemeindeprofil bearbeiten** (dein Profil im [Verzeichnis](../community/member-directory.md) des Mitgliederportals).
- **Abmelden** -- Melde dich von deinem Konto ab.

## Administratorzugang {#admin-access}

Wenn du Gemeindeadministrator mit den entsprechenden Berechtigungen bist, siehst du im Benutzermenü außerdem die Option **Administratorportal**. Ein Klick darauf führt dich zum B1 Admin, wo du die Einstellungen, Personen, Gruppen und Inhalte deiner Gemeinde verwalten kannst.

## Passwort vergessen {#forgot-your-password}

Wenn du dein Passwort nicht mehr weißt:

1. Klicke auf der Anmeldeseite auf **Passwort vergessen** (im Mitgliederportal tippe auf **Passwort vergessen?**).
2. Gib die E-Mail-Adresse ein, die mit deinem ChurchApps-Konto verknüpft ist, und klicke auf **Zurücksetzen** (im Mitgliederportal **Code senden**).
3. Prüfe deine E-Mails auf eine Nachricht mit einem **6-stelligen Bestätigungscode**. Der Code ist 15 Minuten gültig.
4. Gib den Code ein und klicke auf **Code bestätigen**. Ist er nicht angekommen, kannst du nach 30 Sekunden auf **Code erneut senden** tippen.
5. Wähle ein neues Passwort (mindestens 8 Zeichen), gib es zur Bestätigung ein zweites Mal ein und klicke auf **Anmelden** (im Mitgliederportal **Speichern & anmelden**). Du bist nun mit deinem neuen Passwort angemeldet.

:::tip
Kommt der Code nicht innerhalb von ein paar Minuten an, prüfe deinen Spam-Ordner. Nach fünf falschen Eingaben wird der Code gesperrt -- fordere in diesem Fall über die Seite Passwort vergessen einen neuen an.
:::

## Abmelden {#logging-out}

Zum Abmelden klickst du oben rechts auf deinen **Namen** und wählst **Abmelden**. Du wirst abgemeldet und zur öffentlichen Website zurückgeleitet.

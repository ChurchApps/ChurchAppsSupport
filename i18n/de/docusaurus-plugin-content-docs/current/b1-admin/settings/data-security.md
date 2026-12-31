---
title: "Datensicherheit"
description: "Erfahren Sie, wie ChurchApps die Daten Ihrer Gemeinde in B1 Admin schützt, was gespeichert wird, welche externen Dienste sie erhalten, wie lange Kopien aufbewahrt werden und welche DSGVO-Werkzeuge es gibt."
---

# Datensicherheit

<div class="article-intro">

Ein vollkommen sicheres System gibt es nicht, doch ChurchApps nimmt Datensicherheit ernst. Diese Seite erläutert die Maßnahmen, mit denen alle Daten geschützt werden, die in B1.church Admin und anderen ChurchApps-Produkten eingegeben werden.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Lesen Sie diese Seite, um zu verstehen, wie die Daten Ihrer Gemeinde geschützt werden
- Richten Sie [Rollen und Berechtigungen](./roles-permissions.md) ein, um festzulegen, wer auf sensible Informationen zugreifen darf
- Machen Sie sich mit der [Datenschutzerklärung](https://churchapps.org/privacy) vertraut

</div>

## Begrenzung der gespeicherten sensiblen Daten {#limiting-sensitive-data-stored}

Wir speichern niemals die vollständigen Kreditkarten- oder Bankkontonummern, die für Spenden verwendet werden. Bei Stripe gehen Kartendaten direkt vom Browser oder Telefon der spendenden Person an Stripe und erreichen nie unsere Server. Für eine gespeicherte Zahlungsmethode können wir eine kurze Beschreibung behalten, etwa den Kartentyp und die letzten vier Ziffern.

Außerdem speichern wir niemals Passwörter. Jedes Passwort durchläuft einen Einweg-Hash, sodass niemand es aus der Datenbank auslesen kann, auch wir nicht.

## Was gespeichert wird {#what-is-stored}

Was B1 speichert, hängt davon ab, was Ihre Gemeinde eingibt. Vieles davon ist privat, und einiges davon ist sensibel:

- **Personen:** Namen, Kontaktdaten, Geburtsdaten, Geschlecht, Familienstand, Fotos, Haushalte sowie alle benutzerdefinierten Felder, Notizen und Dokumente, die Ihre Gemeinde hinzufügt
- **Kinder:** dieselben Angaben wie bei anderen Personen, außerdem Check-in-Aufzeichnungen und wer sie abholen darf
- **Gesundheitsangaben:** Notizen auf Namensschildern, die oft Allergien eines Kindes enthalten, sowie alle Angaben zur Gesundheit, die Ihre Gemeinde in einem Formular, einer Notiz oder einem benutzerdefinierten Feld erfasst
- **Spenden:** wer gespendet hat, wann, wie viel und für welchen Fonds
- **Anwesenheit, Gruppen und Dienst**
- **Nachrichten:** E-Mails, SMS, Gruppenunterhaltungen und private Nachrichten, die über B1 gesendet werden
- **Anmeldungen:** Anmelde-E-Mails, Anmeldezeiten und Internetadressen

Dass eine Person in den Unterlagen einer Gemeinde geführt wird, kann außerdem ihre Religionszugehörigkeit erkennen lassen, die nach britischem und EU-Recht als sensibel gilt.

:::warning
Wenn jemand in die Unterlagen einer Gemeinde eindringt, könnten alle oben genannten Angaben offengelegt werden. Vollständige Kreditkarten- und Bankkontonummern sowie lesbare Passwörter wären es nicht, da wir sie nicht speichern. Erfassen Sie nur, was Ihre Gemeinde braucht, und nutzen Sie [Rollen & Berechtigungen](./roles-permissions.md), um einzuschränken, wer sie einsehen kann.
:::

## Anwendung bewährter Standardverfahren {#using-standard-best-practices}

Daten werden auf dem Weg zu und von unseren Servern per HTTPS verschlüsselt und dort, wo sie gespeichert sind, bei Amazon Web Services (AWS) verschlüsselt. Die Datenbanken sind aus dem Internet nicht direkt erreichbar.

Für Ihr eigenes Konto können Sie die [Zwei-Faktor-Anmeldung](../profile/managing-profile.md#two-factor-sign-in) aktivieren, und Domain-Administratoren können Änderungen im [Prüfprotokoll](../reports/audit-log.md) einsehen.

## Sicherungen {#backups}

Die Datei jeder Gemeinde wird in einen separaten AWS-Speicher kopiert, in der Regel innerhalb von 15 Minuten nach einer Änderung. Außerdem behalten wir ältere Kopien, in der Regel bis zu zwei Wochen alt, falls ein Problem nicht sofort bemerkt wird. Kopien, die vor Serverwartungen erstellt wurden, werden bis zu 30 Tage aufbewahrt. Sicherungen sind verschlüsselt und nicht öffentlich zugänglich.

Wenn Sie eine Person löschen oder anonymisieren, wirkt die Änderung in B1 sofort, aber die älteren Kopien enthalten diese Person noch, bis sie ersetzt oder entfernt werden, was bis zu 30 Tage dauern kann.

## Trennung der Daten {#data-segregation}

Die Daten jeder Gemeinde werden in einer eigenen Datenbankdatei gespeichert. Ihre Personen, Gruppen, Spenden, Anwesenheiten, Nachrichten, Aufgaben und Website-Inhalte liegen in einer Datei, die nur Ihrer Gemeinde gehört; die Datei nimmt keine Datensätze einer anderen Gemeinde an. Innerhalb der Datei einer Gemeinde führt jeder Teil von B1 (Mitgliederverwaltung, Spenden, Anwesenheit, Nachrichten, Dienste und Inhalte) seine eigenen Tabellen.

Eine separate, gemeinsame Datenbank enthält, was vor der Auswahl einer Gemeinde benötigt wird, etwa Anmeldekonten mit gehashten Passwörtern, die Liste der Gemeinden und welche Gemeinden zu welchem Konto gehören.

:::info
Da jede Gemeinde eine eigene Datei hat, bleiben ihre Datensätze von denen jeder anderen Gemeinde getrennt. Ihre Rollen und Berechtigungen bestimmen, wer innerhalb Ihrer Gemeinde welche Art von Daten sehen darf.
:::

## Eingeschränkter Zugriff {#limited-access}

Nur die Serveradministratoren, die es benötigen, können sich an den Produktionsservern anmelden. Derzeit sind dies zwei Personen, die zugleich Mitglieder des Vorstands sind. Entwickler, Ehrenamtliche und andere Vorstandsmitglieder erhalten keinen Zugang. Automatisierte Aufgaben greifen ebenfalls auf die Server zu, um Updates auszuliefern und die Datenbanken zu pflegen.

## Datenschutzerklärung {#privacy-policy}

Ihre Daten gehören Ihnen, und wir verkaufen sie nie. Einen Teil davon teilen wir mit den Diensten, die uns beim Betrieb von B1 helfen; sie sind unter [Unterauftragsverarbeiter](#sub-processors) aufgelistet. Unsere vollständige Datenschutzerklärung können Sie [hier](https://churchapps.org/privacy) lesen.

## DSGVO-Konformität {#gdpr-compliance}

ChurchApps unterstützt die DSGVO-Konformität für Gemeinden mit Mitgliedern im Vereinigten Königreich oder in der Europäischen Union. So erfüllen wir die wichtigsten Anforderungen:

### Rechte der betroffenen Personen {#data-subject-rights}

ChurchApps stellt Werkzeuge bereit, mit denen Gemeinden auf Anfragen betroffener Personen reagieren können:

- **Recht auf Auskunft (Artikel 15)** — Mitglieder können eine Kopie ihrer personenbezogenen Daten anfordern, indem sie sich an ihre Gemeinde wenden. Domain Admins können die Daten jeder Person über **Daten exportieren** im Datensatz der Person oder im Bereich **Datenverwaltung** des Bearbeitungsformulars der Person in B1.church Admin exportieren.
- **Recht auf Löschung (Artikel 17)** — Mitglieder können die Löschung ihres Kontos selbst über ihre Profilseite beantragen (siehe [Anfragen zur Kontolöschung prüfen](../profile/account-deletion.md)) oder sich direkt an ihre Gemeinde wenden. Domain Admins können die Daten einer Person außerdem im Bereich **Datenverwaltung** auf der Detailseite der Person über alle Module hinweg anonymisieren. Bei der Anonymisierung werden persönliche Angaben durch allgemeine Werte ersetzt, während zusammengefasste Datensätze (Spendensummen, Anwesenheitszahlen) erhalten bleiben, die für die Finanzberichterstattung der Gemeinde nötig sind.
- **Recht auf Einschränkung der Verarbeitung (Artikel 18)** — Mitglieder können die Einschränkung der Verarbeitung beantragen, indem sie sich an ihre Gemeinde wenden, auch um sich von Mitteilungen abzumelden.
- **Recht auf Datenübertragbarkeit (Artikel 20)** — Domain Admins können personenbezogene Daten im Namen von Mitgliedern, die dies verlangen, in einem strukturierten, maschinenlesbaren JSON-Format exportieren.

### Verwendung der Werkzeuge zur Datenverwaltung {#using-the-data-management-tools}

Nur **Domain Admins** können diese Werkzeuge nutzen. So greifen Sie für eine einzelne Person auf die DSGVO-Werkzeuge zu:

1. Gehen Sie in B1 Admin zu **Personen** und öffnen Sie den Datensatz der Person.
2. Klicken Sie auf **Bearbeiten**, um in den Bearbeitungsmodus zu wechseln.
3. Scrollen Sie zum Abschnitt **Datenverwaltung** (standardmäßig eingeklappt) und klappen Sie ihn auf.
4. Verwenden Sie **Daten exportieren**, um eine JSON-Datei mit den für diese Person gespeicherten Daten herunterzuladen. Private Nachrichten sind nicht enthalten. (Derselbe Link **Daten exportieren** steht auch unter den Aktionen neben dem Namen der Person, ohne dass Sie das Bearbeitungsformular öffnen müssen.)
5. Verwenden Sie **Anonymisieren**, um persönliche Angaben durch allgemeine Werte zu ersetzen. Sie werden aufgefordert, zur Bestätigung `ANONYMIZE` einzugeben – diese Aktion kann nicht rückgängig gemacht werden.

:::warning
Die Anonymisierung ist endgültig. Spendensummen und Anwesenheitszahlen bleiben für die Finanzberichterstattung erhalten, aber alle persönlichen Kennzeichen (Name, E-Mail, Adresse usw.) werden entfernt und können nicht wiederhergestellt werden.
:::

### Datenverarbeitung {#data-processing}

ChurchApps handelt als **Auftragsverarbeiter** im Namen Ihrer Gemeinde (dem **Verantwortlichen**). Für unsere eigenen Unterlagen zu den Gemeinden und Leitenden, die sich anmelden, ist ChurchApps der Verantwortliche. Unsere [Vereinbarung zur Auftragsverarbeitung](https://churchapps.org/terms) legt die Pflichten jeder Partei fest, einschließlich der Nutzung von Unterauftragsverarbeitern, der Verfahren bei Meldungen von Datenpannen und des Umgangs mit Daten bei Beendigung.

### Internationale Datenübermittlungen {#international-data-transfers}

Die Daten von ChurchApps werden bei Amazon Web Services (AWS) in den Vereinigten Staaten gehostet. Übermittlungen an AWS aus dem Vereinigten Königreich bzw. der EU sind durch dessen Standardvertragsklauseln (SCCs) im Rahmen des [AWS-Auftragsverarbeitungszusatzes](https://aws.amazon.com/compliance/data-processing-addendum/) abgedeckt. Der AWS-Auftragsverarbeitungszusatz ist für alle Kunden automatisch Bestandteil der AWS-Dienstbedingungen. Die unten aufgeführten anderen Dienste haben eigene Bedingungen.

Einzelheiten dazu, wie Übermittlungsrisiken bewertet wurden, finden Sie in der [Übermittlungsrisikobewertung](./transfer-risk-assessment.md).

### Unterauftragsverarbeiter {#sub-processors}

Diese Dienste erhalten einige Daten, damit B1 auf den Servern von churchapps.org arbeiten kann:

| Dienst | Wofür er da ist | Was er erhalten kann |
|---|---|---|
| **Amazon Web Services (AWS)** | Betreibt unsere Server, speichert Daten und versendet E-Mails | Alle Daten in B1 |
| **Vercel** | Betreibt die b1.church-Websites und die Mitglieder-App | Besuchte Seiten, Internetadresse und Browserdetails. Wenn jemand angemeldet ist, sendet sein Browser außerdem Name, E-Mail-Adresse und Anmeldetoken |
| **Sentry** | Meldet uns, wenn etwas fehlschlägt | Fehlerdetails, die auch enthalten können, was in diesem Moment gespeichert wurde, Seitenadressen, Internetadresse und Gerät. Außerdem werden bei manchen Besuchen die Bildschirmschritte aufgezeichnet, wobei Text ausgeblendet und Bilder gesperrt werden |
| **Google Analytics** | Zählt, wie B1 genutzt wird | Besuchte Seiten, Gerät, ungefährer Standort und zu welcher Gemeindeseite sie gehören |
| **HubSpot** und **Mautic** | Unser Kontakt zu Gemeinden, die sich anmelden | Name und Adresse der Gemeinde sowie Name und E-Mail-Adresse der Person, die sie registriert hat. Mautic erhält außerdem die bei der Anmeldung verwendete E-Mail-Adresse, um Anmeldungen von Gemeindeleitenden zu zählen |
| **OpenRouter**, **Vercel**, **OpenAI** und die KI-Unternehmen, mit denen sie verbunden sind | Hilfe-Chat, KI-Personensuche sowie KI-Werkzeuge für Websites und Predigten | Was Sie in das Werkzeug eingeben, was einen Namen, Website-Text, Bilder und Predigtuntertitel umfassen kann. Die KI-Personensuche sendet Ihre Mitgliederliste nicht |
| **Expo**, **Apple**, **Google** und Browserhersteller | Liefern Benachrichtigungen an Telefone und Browser | Der Text der Benachrichtigung und die Adresse des Geräts für Benachrichtigungen |
| **Google** | Schützt vor Bots, wenn jemand ohne Anmeldung spendet, sich registriert oder ein Formular sendet, und liefert Karten auf Gemeindewebsites | Internetadresse, Browserdetails und die angezeigte Adresse |
| **OpenStreetMap** | Findet eine Gemeinde auf der Karte | Die Adresse der Gemeinde |

Diese Dienste erhalten nur dann Daten, wenn Ihre Gemeinde oder die sich anmeldende Person sich dafür entscheidet, sie zu nutzen:

| Dienst | Was er erhalten kann |
|---|---|
| **Stripe**, **PayPal**, **Square**, **Paystack**, **PawaPay**, **Kingdom Funding** oder **ePayMints** | Name, Kontaktdaten, Spende und Zahlungsdetails der spendenden Person |
| **Google**- oder **Microsoft**-Anmeldung | Dass sich die Person bei B1 anmeldet. Sie senden uns Name, E-Mail-Adresse und Foto der Person |
| **Dienste für SMS und WhatsApp**, etwa Twilio oder Clearstream | Telefonnummern und Nachrichtentext |
| **Google Drive**, **Dropbox**, **OneDrive** und andere Anbieter für Dateispeicher und Inhalte | Die Dateien, die Ihre Gemeinde dort verknüpft oder speichert |
| **Apps, die Sie selbst** mit einem API-Schlüssel, Webhook oder KI-Assistenten verbinden | Was Sie der App zu lesen erlauben |

Wenn Sie B1 auf Ihrem eigenen Server betreiben, treten die Dienste, die Sie einrichten, an die Stelle dieser.

:::info
Vollständige Angaben dazu, wie wir personenbezogene Daten verarbeiten, finden Sie in unserer [Datenschutzerklärung](https://churchapps.org/privacy) und unseren [Nutzungsbedingungen](https://churchapps.org/terms). Bei Fragen zur DSGVO-Konformität erreichen Sie uns unter support@churchapps.org.
:::

---
title: "Bewertung des Transferrisikos"
description: "ChurchApps-Compliance-Nachweis für Übermittlungen von Gemeindedaten aus UK/EWR in die USA: Schutzmaßnahmen, Unterauftragsverarbeiter, Zugriffskontrollen."
---

# Bewertung des Transferrisikos

<div class="article-intro">

Dieses Dokument enthält die Bewertung von ChurchApps zu Risiken, die mit internationalen Übertragungen personenbezogener Daten von Großbritannien/EWR in die Vereinigten Staaten verbunden sind, wie vom UK GDPR und EU GDPR erforderlich. Dies ist ein internes Compliance-Dokument, das von ChurchApps als Datenverarbeiter gepflegt wird.

</div>

**Zuletzt überprüft:** Dezember 2026

## 1. Übertragungsdetails

| Element | Details |
|---|---|
| **Datenexporteur** | Kirchengemeinden, die ChurchApps verwenden (Datenverantwortliche), in Großbritannien/EWR |
| **Datenimporteur** | ChurchApps (Datenverarbeiter), tätig in den Vereinigten Staaten |
| **Kategorien von Datensubjekten** | Kirchengemeinde-Mitglieder, Besucher, Gäste, Spender, Freiwillige, Kinder (verwaltet von Eltern/Administratoren) |
| **Kategorien personenbezogener Daten** | Namen, E-Mail-Adressen, Telefonnummern, Postanschriften, Geburtsdaten, Geschlecht, Familienstand, Profilfotos, Spendendaten, Anwesenheitsdaten, Gruppenmitgliedschaften, Freiwilligenaufgaben, Nachrichtenverlauf, Anmeldedaten sowie alle benutzerdefinierten Felder, Notizen, Formulare und Dokumente, die eine Gemeinde hinzufügt |
| **Sensible Daten** | Kirchenmitgliedschaft und Anwesenheit können religiöse Überzeugungen offenlegen (DSGVO Artikel 9). Gemeinden können außerdem Gesundheitsdaten erfassen, am häufigsten Allergien von Kindern in Notizen auf Namensschildern. Spendenunterlagen und private Nachrichten werden ebenfalls gespeichert. Vollständige Kreditkarten- und Bankkontonummern werden nie gespeichert. |
| **Zweck der Übertragung** | Bereitstellung von Kirchengemeinde-Verwaltungssoftware-Services (Mitgliederverwaltung, Spenden, Anwesenheitsverfolgung, Kommunikation, Freiwilligenplanung, Ereignisregistrierung) |
| **Zielland** | Vereinigte Staaten |
| **Übertragungsmechanismus** | EU Standardvertragsklauseln (SCCs) und UK Internationale Datentransfer-Zusatzbestimmung (IDTA), integriert über das AWS Datenschutzabkommen. Für andere Unterauftragsverarbeiter gelten deren eigene Vereinbarungen, unten aufgeführt |

## 2. Unterauftragsverarbeiter

| Unterauftragsverarbeiter | Rolle | Ort | Übertragungsmechanismus |
|---|---|---|---|
| **Amazon Web Services (AWS)** | Infrastruktur-Hosting, Datenspeicherung, Content Delivery (us-east-2 Region) | Vereinigte Staaten | AWS DPA mit SCCs (automatisch in AWS-Servicebedingungen enthalten) |
| **Vercel** | Hosting für die b1.church-Websites und die Mitglieder-App sowie KI-Werkzeuge für Websites | Vereinigte Staaten | Wird noch bestätigt |
| **Sentry** | Fehlerberichte und Aufzeichnungen einiger Besuche, mit ausgeblendetem Text | Vereinigte Staaten | Wird noch bestätigt |
| **Google** (Analytics, reCAPTCHA, Karten, Push-Benachrichtigungen) | Nutzungszahlen, Robot-Prüfungen, Karten, Benachrichtigungen | Vereinigte Staaten | Wird noch bestätigt |
| **HubSpot** | Kontaktdatensätze für Gemeinden, die sich anmelden | Vereinigte Staaten | Wird noch bestätigt |
| **Mautic** | Kontaktdatensätze für Gemeinden, die sich anmelden, und Anmeldezahlen für Gemeindeleitende | Wird noch bestätigt | Wird noch bestätigt |
| **OpenRouter** und **OpenAI** mit den KI-Unternehmen, mit denen OpenRouter verbunden ist | Hilfe-Chat, KI-Personensuche, KI-Werkzeuge für Websites und Predigten | Vereinigte Staaten | Wird noch bestätigt |
| **Expo** und **Apple** | Push-Benachrichtigungen | Vereinigte Staaten | Wird noch bestätigt |
| **OpenStreetMap** | Findet die Adresse einer Gemeinde auf der Karte (keine Mitgliederdaten) | Vereinigtes Königreich und EU | Für Mitgliederdaten nicht erforderlich |
| **Stripe**, falls die Gemeinde es nutzt | Zahlungsabwicklung für Spenden | Vereinigte Staaten | Stripe DPA mit SCCs |

Gemeinden können außerdem andere Zahlungs-, SMS- und Dateispeicherdienste unter ihrer eigenen Vereinbarung mit diesem Dienst anbinden. Die Liste und was jeder Dienst erhält, finden Sie unter [Datensicherheit](./data-security.md#sub-processors).

Bei Stripe werden Kartendaten direkt vom Browser oder Telefon der spendenden Person an Stripe gesendet. ChurchApps speichert niemals vollständige Kreditkarten- oder Bankkontonummern.

## 3. Risikobewertung

### 3.1 Verschlüsselung

- **In Transit:** Alle Daten werden mit TLS/HTTPS für alle Kommunikationen zwischen Benutzern und ChurchApps-Servern verschlüsselt.
- **Im Ruhezustand:** Auf AWS gespeicherte Daten werden mit AWS-verwalteter Verschlüsselung verschlüsselt.

### 3.2 Zugriffskontrollen

- Der Zugriff auf Produktionsserver ist auf zwei Personen begrenzt, die Mitglieder des ChurchApps-Vorstands sind.
- Entwickler, Freiwillige und andere Vorstandsmitglieder haben keinen Zugriff auf Produktionsserver oder Datenbanken.
- Datenbankserver befinden sich hinter einer Firewall und sind nicht direkt über das Internet zugänglich.
- Automatisierte Aufgaben greifen ebenfalls auf die Server zu, um Updates auszuliefern und die Datenbanken zu pflegen.
- Jede Kirchengemeinde kann nur über anwendungsseitige Zugriffskontrollen auf ihre eigenen Daten zugreifen.

### 3.3 Datentrennung

Die Daten jeder Gemeinde werden in einer eigenen Datenbankdatei gespeichert, getrennt von allen anderen Gemeinden. Eine gemeinsame Datenbank enthält Anmeldekonten (mit gehashten Passwörtern), die Liste der Gemeinden und welche Gemeinden zu welchem Konto gehören. Die Datei einer Gemeinde enthält die Datensätze dieser Gemeinde zu Mitgliedschaft, Spenden, Anwesenheit, Nachrichten, Aufgaben und Inhalten gemeinsam.

### 3.4 Datenminimierung

- Vollständige Kreditkarten- und Bankkontonummern werden nicht gespeichert.
- Passwörter werden mit unidirektionaler Hashing gespeichert und können nicht abgerufen werden.
- Kirchengemeinden kontrollieren, welche Daten sie von ihren Mitgliedern sammeln.

### 3.5 Datenschutzrechte der Betroffenen

ChurchApps bietet technische Werkzeuge, um Kirchengemeinden bei der Erfüllung von Anfragen von Betroffenen zu unterstützen:

- **Zugang & Übertragbarkeit:** Vollständiger Datenexport in maschinenlesbarem JSON-Format.
- **Löschung:** Anonymisierung über alle Module, Austausch personenbezogener Daten durch generische Werte, während Aggregatdatensätze erhalten bleiben, die für die Finanzberichterstattung erforderlich sind. Sicherungskopien können die Person noch bis zu 30 Tage enthalten.
- **Einschränkung:** Der Status "Inaktive Mitgliedschaft" schließt Personen von Suche, Verzeichnis, Berichten und Nachrichten aus, während ihr Datensatz beibehalten wird.
- **Berichtigung:** Mitglieder und Administratoren können personenbezogene Informationen über die Anwendung bearbeiten.

### 3.6 Sicherheitsverletzungs-Meldung

ChurchApps verpflichtet sich, betroffene Kirchengemeinden innerhalb von 72 Stunden nach Kenntnisnahme eines Sicherheitsverstoßes personenbezogener Daten zu benachrichtigen, wie in den [Servicebedingungen](https://churchapps.org/terms) dokumentiert (Abschnitt 11.6).

### 3.7 Risiko des US-Regierungszugriffs

Das primäre Risiko bei in den USA gehosteten Daten ist der mögliche Zugriff durch US-Regierungsbehörden unter FISA Abschnitt 702 oder Exekutivverordnung 12333. Dieses Risiko wird aus den folgenden Gründen als **niedrig** eingestuft:

- ChurchApps verarbeitet Kirchenunterlagen, die nur einen geringen nachrichtendienstlichen Wert haben, auch wenn sie religiöse Überzeugungen erkennen lassen können.
- Datensubjekte sind Kirchengemeinde-Mitglieder und Besucher -- keine Kategorien, die typischerweise von Überwachungsprogrammen angepeilt werden.
- Das AWS-DPA enthält Verpflichtungen zu Regierungszugriffsanfragen und Transparenzberichten.
- Das EU-US-Datenschutz-Framework (etabliert 2023) bietet zusätzliche Schutzmaßnahmen für Datentransfers zu zertifizierten US-Organisationen.

## 4. Gesamtrisiko-Schlussfolgerung

Die Unterlagen sind sensibel. Sie können religiöse Überzeugungen offenlegen, und sie enthalten Angaben zu Kindern, einige Gesundheitsangaben, Spenden und private Nachrichten. Eine Datenpanne könnte echten Schaden verursachen, daher sind die Schutzmaßnahmen wichtiger als der geringe nachrichtendienstliche Wert der Daten. Diese sind:

- Standardvertragsklauseln für die Speicherung der Kirchenunterlagen bei AWS
- Verschlüsselung in Transit und im Ruhezustand
- Anmeldung an den Produktionsservern nur für zwei berechtigte Personen
- Eine eigene Datenbankdatei für jede Gemeinde
- Keine Speicherung vollständiger Kreditkarten- oder Bankkontonummern und keine lesbaren Passwörter
- Technische Werkzeuge zur Ausübung der Betroffenenrechte

Mit diesen Schutzmaßnahmen wird das verbleibende Risiko der Speicherung von Kirchenunterlagen in den Vereinigten Staaten als **gering bis mittel** eingestuft. Die mit „Wird noch bestätigt“ markierten Vereinbarungen in Abschnitt 2 sind noch nicht Teil dieses Ergebnisses.

## 5. Überprüfungsplan

Diese Bewertung wird jährlich oder bei einer wesentlichen Änderung der Datenverarbeitung, Unterauftragsverarbeiter oder des gesetzlichen Rahmens für internationale Datentransfers überprüft.

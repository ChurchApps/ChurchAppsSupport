---
title: "Commons-Endpunkte"
description: "Alle Commons-API-Routen hinter WorshipCommons nachschlagen: Lieder und Assets durchsuchen, Beiträge zur Prüfung einreichen, Meldungen abgeben und die Warteschlange moderieren."
---

# Commons-Endpunkte

<div class="article-intro">

Das Commons-Modul ist das Backend für [WorshipCommons](https://worshipcommons.org), eine gemeinsame Bibliothek mit Liedern und anderen Anbetungs-Assets. Es stellt den öffentlichen Katalog bereit, die gespeicherte Bibliothek und Autorenseite jedes Benutzers, den Ablauf für Einreichung und Prüfung, Meldungen über veröffentlichte Inhalte und die Moderationswerkzeuge.

</div>

**Basispfad:** `/commons`

## Authentifizierung und Zugriff {#authentication-and-access}

Commons unterscheidet sich in drei Punkten von den anderen Modulen.

**Die Bibliothek ist nicht einer Gemeinde zugeordnet.** Alle sehen denselben Katalog. Datensätze gehören dem Benutzer, der sie veröffentlicht oder eingereicht hat (die Benutzer-`id` im Token), nicht dem `churchId` des Tokens; daher identifiziert jedes gültige ChurchApps-Token den Aufrufer. Commons-IDs sind 11-stellige Zeichenketten, keine UUIDs.

**Anonymer Zugriff wird pro Route entschieden.** In den Tabellen dieser Seite gilt:

- **Public** bedeutet, dass kein Token nötig ist. Wo eine Beschreibung sagt, dass ein Token optional ist, fügt das Senden eines Tokens Daten für diesen Aufrufer hinzu.
- **JWT** bedeutet, dass ein angemeldeter Benutzer erforderlich ist. Ein fehlendes oder ungültiges Token erhält ein `401`.

**Moderation ist keine Gemeinde-Berechtigung.** Die Spalte Berechtigung verwendet diese Werte:

| Berechtigung | Wer durchkommt |
|------------|------------|
| — | Jeder auf einer Public-Route, jeder angemeldete Benutzer auf einer JWT-Route |
| Asset publisher | Der primäre Veröffentlicher des Assets oder einer seiner Mit-Veröffentlicher. Alle anderen erhalten `404` |
| Submitter or reviewer | Der Benutzer, der die Einreichung erstellt hat, oder ein Prüfer. Alle anderen erhalten `404` |
| Reviewer | Ein Server-Admin oder ein Musikbearbeiter. Alle anderen erhalten `401` |
| Server.Admin | Nur ein Server-Admin. Ein Musikbearbeiter erhält `403` mit `{ errors: ["Server admin required"] }`, alle anderen `401` |

- **Server-Admin** ist die Berechtigung `Server.Admin` (siehe [Authentifizierung & Berechtigungen](./authentication.md#server-admin)), gehalten von den Personen, die den Server betreiben: ChurchApps-Mitarbeitende auf der gehosteten API. Es ist nicht die Admin-Rolle einer Gemeinde, und es gibt keine Commons-Berechtigung, die eine Gemeinde vergeben kann. Die Prüfung liest die Berechtigungsliste im JWT, daher muss das Token ein gemeindebezogenes Token mit `Server.Admin` sein, wie das Token, das B1Admin verwendet. Die WorshipCommons-Website meldet Benutzer auf Benutzerebene an, und dieses Token enthält keine Gemeindeberechtigungen. Damit wird ein Server-Admin wie ein gewöhnlicher Benutzer behandelt, mit zwei Ausnahmen, die stattdessen die Berechtigung in der Mitgliedschaft nachschlagen: `GET /commons/admin/status` meldet `admin: true`, und `POST /commons/songs/:id/abc` sowie `POST /commons/submissions/:id/submit` wenden für Lieder, die für Community-Änderungen gesperrt sind, die Prüferausnahme an.
- **Musikbearbeiter** ist ein Benutzer, dessen ID oder E-Mail in der Einstellung `COMMONS_MUSIC_EDITORS` des Servers aufgeführt ist. Musikbearbeiter können die Prüfwarteschlange bearbeiten und das Hör-Gate festlegen, aber eine Genehmigung, die Rechte ändert, braucht einen Server-Admin: die erste Veröffentlichung eines neuen Assets, eine Änderung an `license`, `licenseVersion`, `detail.recordingOwned`, `detail.proAnswer` oder `detail.masterLicense` oder ein hinzugefügtes Demo, Stems, Master- oder Begleitaufnahme.
- **Prüfer** ist einer der beiden.

Validierungsfehler kommen als `{ errors: ["message"] }` mit einfachen Zeichenketten zurück. Viele Antworten für „nicht gefunden“ und „nicht erlaubt“ sind ein leeres Objekt mit dem Statuscode.

## Lieder

Basispfad: `/commons/songs`

Liedförmige Ansichten über die Asset-Tabellen, verwendet von der WorshipCommons-Website und von der Liedsuche in B1Admin. `GET /library`, die beiden `/:id/library`-Routen, `POST /:id/abc` und `POST /` sind Adapter über den neueren [Assets](#assets)- und [Einreichungen](#submissions)-Routen, die für Clients erhalten bleiben, die vor diesen entstanden sind.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/?sundayReady=&confidence=&language=&q=` | Public | — | Veröffentlichte Lieder auflisten, beliebteste zuerst. `sundayReady=true` behält nur sonntagsbereite Lieder und überschreibt `confidence` (eine exakte Vertrauensstufe); `language` ist ein exakter Sprachname wie `English`; `q` ist eine Suche ohne Beachtung der Groß-/Kleinschreibung in Titel, erster Zeile oder Autor. Die Zeilen sind kompakt: leere Felder werden weggelassen, und Dateien erscheinen als Markierungen (`hasScore`, `hasSlides`, `hasChords`, `hasCover`, `hasMidi`, `hasDemo`, `hasStems`) und einem `packageDir` statt URLs |
| GET | `/lyric-index` | Public | — | Die Liedtexte aller veröffentlichten Lieder für die clientseitige Suche: `[{ id, lyrics }]`, ohne Akkorde, Anweisungen und Abschnittsbezeichnungen. Fünf Minuten zwischengespeichert |
| GET | `/similar?title=&writer=&firstLine=` | Public | — | Dublettenprüfung vor dem Einreichen: bis zu 5 veröffentlichte Lieder, deren Titel oder erste gesungene Zeile übereinstimmt, als `[{ id, title, writer }]`. Ein passender `writer` stuft einen Treffer nur höher ein. Gibt `[]` zurück, wenn `title` und `firstLine` beide leer sind |
| GET | `/mine` | JWT | — | Lieder, die der Aufrufer veröffentlicht (als Haupt- oder Mit-Veröffentlicher), in jedem Status, neueste zuerst, jeweils mit `status` und `fileUrls` |
| GET | `/library` | JWT | — | Die gespeicherten Lieder des Aufrufers (nur veröffentlicht), zuletzt gespeicherte zuerst. Liedförmige Ansicht von `GET /commons/assets/saved` |
| GET | `/:id` | Public | — | Ein veröffentlichtes Lied: seine Felder und ChordPro-Text, `fileUrls` (Dateirolle zu öffentlicher URL), Rechte (`rights`, `rightsMatrix`, `ccliReport`, `attribution`), `form`, `publishedKeys`, `contributors` und die Felder des Hör-Gates. 404, wenn das Lied fehlt oder nicht veröffentlicht ist |
| GET | `/:id/page` | Public | — | Alles, was die Liedseite braucht, in einem Aufruf: `{ song, history, family, similar }`. `song` ist die Nutzlast von `GET /:id`, `history` die Zeitleiste der genehmigten Einreichungen, `family` die übergeordneten, Geschwister- und untergeordneten Lieder, die über `parentSongId` verknüpft sind, und `similar` bis zu 6 Lieder in derselben Sprache, jeweils mit einem Satz `reason`. 404, wenn nicht veröffentlicht |
| GET | `/:id/chordpro` | Public | — | Ein veröffentlichtes Lied als ChordPro-Textdatei herunterladen (ein `.cho`-Anhang, nach dem Titel benannt). Zählt als Download, höchstens einer pro IP-Adresse am Tag. 404, wenn nicht veröffentlicht |
| GET | `/:id/lyrics` | Public | — | Den Liedtext ohne Akkorde als `.txt`-Anhang herunterladen. Zählt auf dieselbe Weise als Download. 404, wenn nicht veröffentlicht |
| POST | `/` | JWT | — | Einreichung eines Liedes in einem Aufruf (Adapter). Body: `{ title, chordPro, certified, writer, year, songKey, bpm, timeSignature, themes, language, scripture, license, proAnswer, recordingOwned, files }`, wobei `files` `demoAudio`, `sheetPdf` und `stemsZip` enthalten kann, jeweils als `{ name, contentType, base64 }`. `language` ist standardmäßig `English` und `license` standardmäßig `WC`. Erstellt einen Entwurf der Einreichung, speichert die Dateien und reicht sie zur Prüfung ein; schlägt das fehl, wird der Entwurf verworfen. Gibt `{ id, submissionId, title, status: "pending" }` zurück. 400, wenn `title`, `chordPro` oder `certified` fehlt oder die Validierung fehlschlägt; 409 und 429 wie bei `POST /commons/submissions/:id/submit` |
| POST | `/:id/library` | JWT | — | Ein veröffentlichtes Lied in der Bibliothek des Aufrufers speichern (Adapter für `PUT /commons/assets/:id/saved`). Gibt `{ inLibrary: true }` zurück. 404, wenn die ID kein veröffentlichtes Lied ist |
| POST | `/:id/abc` | JWT | — | Eine ABC-Transkription der Melodie eines veröffentlichten Liedes vorschlagen. Body: `{ abc }` (Text, erforderlich, höchstens 100.000 Zeichen; sonst 400). Erstellt eine Einreichung vom Typ `additionalFile` mit `tune.abc` und reicht sie ein; gibt `{ id, status: "pending" }` mit der Einreichungs-ID zurück. 403, wenn die Lizenz des Liedes alle Änderungen bei seinem Autor belässt und der Aufrufer weder einer seiner Veröffentlicher noch ein Prüfer ist; 404, wenn die ID kein veröffentlichtes Lied ist; 409 und 429 wie bei `POST /commons/submissions/:id/submit` |
| DELETE | `/:id/library` | JWT | — | Ein Lied aus der Bibliothek des Aufrufers entfernen. Gibt `{ inLibrary: false }` zurück. 404, wenn die ID kein veröffentlichtes Lied ist |

## Assets {#assets}

Basispfad: `/commons/assets`

Ein Asset ist der öffentliche Datensatz eines Bibliothekseintrags jeden Typs; ein Lied ist ein Asset mit zusätzlichen Liedfeldern. Der `status` eines Assets ist `pending` (nie veröffentlicht), `published`, `unpublished` oder `removed`.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/?assetType=&tags=&language=&license=&featured=&q=&sort=&page=&pageSize=` | Public | — | Veröffentlichte Assets durchsuchen. `tags` ist kommagetrennt, und jeder Tag muss passen; `q` gleicht den Namen oder die Beschreibung ab; `featured=true` behält hervorgehobene Assets; `sort` ist `downloads`, `saves` oder `featured` (Standard: zuletzt veröffentlichte zuerst); `pageSize` ist standardmäßig 50 (maximal 200). Gibt `{ assets, total, page, pageSize }` zurück. Jedes Asset enthält `publisherName`, `files` (jeweils mit einer `role`) und `fileUrls` (Dateirolle zu öffentlicher URL) |
| GET | `/saved` | JWT | — | Die gespeicherten Assets des Aufrufers (nur veröffentlicht), zuletzt gespeicherte zuerst, in derselben Form wie die Suchergebnisse |
| GET | `/mine` | JWT | — | Assets, die der Aufrufer veröffentlicht (als Haupt- oder Mit-Veröffentlicher), in jedem Status, neueste zuerst, jeweils mit `hasPendingSubmission` |
| GET | `/:id` | Public | — | Ein Asset mit `version` (Anzahl der genehmigten Einreichungen), `hasPendingSubmission` und bei einem Lied den Liedfeldern in `detail`. Ein Token ist optional: Mit einem Token ergänzt die Antwort `mySaved`, und die Veröffentlicher des Assets sowie Server.Admin können es auch lesen, während es `pending` oder `unpublished` ist (alle anderen erhalten 404). Ein `removed`-Asset gibt 410 mit `{ removedReason }` zurück |
| GET | `/:id/history` | Public | — | Die Zeitleiste der genehmigten Einreichungen des Assets, älteste zuerst: `[{ submissionId, submittedBy, submittedByName, submittedAt, approvedAt, note, filesChanged, fieldsChanged }]`. 404, wenn das Asset nicht existiert oder noch `pending` ist |
| GET | `/:id/editable` | JWT | — | Der Stand, von dem aus eine Bearbeitung begonnen wird, in der Form einer Einreichungs-`payload`: `{ name, description, tags, language, license, detail }`. 404 für ein `pending`- oder `removed`-Asset; ein `unpublished`-Asset wird nur seinen Veröffentlichern und Prüfern zurückgegeben |
| POST | `/:id/download` | Public | — | Einen Download zählen (höchstens einer pro IP-Adresse am Tag) und `{ url, downloadCount }` zurückgeben, wobei `url` die öffentliche URL der Datei `content` des Assets ist. Ein Asset ohne Datei `content` gibt nur `{ downloadCount }` zurück. 404, wenn nicht veröffentlicht |
| POST | `/:id/files/:name/download` | Public | — | Einen Download auf dieselbe Weise zählen und `{ url, downloadCount }` für eine aktive Datei zurückgeben. `:name` ist der gespeicherte Dateiname (Schrägstriche URL-kodieren) oder nur sein Basisname. 404, wenn das Asset nicht veröffentlicht ist oder keine solche Datei hat |
| POST | `/:id/unpublish` | JWT | Asset publisher | Das eigene Asset des Aufrufers ausblenden: `published` wird zu `unpublished`, Dateien und Verlauf bleiben erhalten. Gibt `{ status: "unpublished" }` zurück. 404, wenn das Asset fehlt oder der Aufrufer keiner seiner Veröffentlicher ist; 400, wenn es nicht `published` ist |
| POST | `/:id/republish` | JWT | Asset publisher | Das eigene Asset des Aufrufers wieder einstellen: `unpublished` wird zu `published`. Gibt `{ status: "published" }` zurück. 404 und 400 wie beim Ausblenden |
| PUT | `/:id/saved` | JWT | — | Ein veröffentlichtes Asset für den Aufrufer speichern oder die Speicherung aufheben. Body: `{ saved }` (Boolean). Gibt `{ saved }` zurück. 404, wenn nicht veröffentlicht |

## Autoren

Basispfad: `/commons/authors`

Ein Autor ist die öffentliche Seite eines Schreibers. Ein Benutzer kann die Seite bearbeiten, die mit seinem Konto verknüpft ist.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/mine` | JWT | — | Die mit dem Aufrufer verknüpfte Autorenseite: `{ id, name, bio, portraitUrl, links, supportLinks }`. Gibt `{}` zurück, wenn der Aufrufer keine hat |
| GET | `/by-name?name=` | Public | — | Die Autorenseite mit genau diesem Namen, in derselben Form wie `/mine`. Gibt `{}` zurück, wenn es keine gibt |
| GET | `/:id` | Public | — | Eine Autorenseite plus `songs`, die veröffentlichten Lieder des Autors als `[{ id, title, year, language, license }]`. 404, wenn der Autor nicht existiert |
| PUT | `/mine` | JWT | — | `bio` und `links` des Aufrufers ersetzen. Body: `{ bio, links, supportLinks }`; `bio` hat höchstens 2.000 Zeichen, und `links` sowie `supportLinks` sind Listen mit bis zu 5 Einträgen `{ label, url }` mit `http`- oder `https`-URLs. `supportLinks` weglassen, um die gespeicherten zu behalten. Gibt die gespeicherte Seite zurück. 400 bei einem Validierungsfehler; 404, wenn dem Aufrufer keine Autorenseite verknüpft ist |

## Einreichungen {#submissions}

Basispfad: `/commons/submissions`

Eine Einreichung ist ein Vorschlag zu einem Asset: ein neues Asset oder eine Änderung eines veröffentlichten, entweder durch seinen Veröffentlicher oder durch jemand anderen. Ihr `type` ist `new`, `translation`, `arrangement`, `correction`, `additionalFile`, `recording` oder `removal`, entnommen aus `payload.type` oder abgeleitet. Der Lebenszyklus, den der Code umsetzt:

1. **Entwurf.** `POST /` erstellt die Einreichung als `draft`. Bei einem neuen Asset wird außerdem das Asset als `pending` angelegt, mit dem Aufrufer als Veröffentlicher. `PUT /:id` bearbeitet den Entwurf.
2. **Dateien hochladen.** Jede Datei braucht den üblichen Namen für ihre Rolle im Asset-Typ, etwa `demoAudio.mp3` oder `tune.abc`. Rufen Sie `POST /:id/postUrl` mit dem Namen auf. Verwendet der Server S3-Speicher, ist die Antwort ein vorsigniertes Formular-Post: Senden Sie dessen `fields` und die Datei an seine `url` und erfassen Sie die Datei dann mit `POST /:id/files` (`name`, `sizeBytes`, `contentHash`). Speichert der Server Dateien auf der Festplatte, verweist die Antwort auf `POST /:id/upload/:name` mit `authRequired: true`: Senden Sie dasselbe Multipart-Formular dorthin mit dem Bearer-Token; die API speichert und erfasst die Datei in einem Schritt. Eine Datei von bis zu 1 MB kann beides überspringen und als `base64` direkt in `POST /:id/files` übergeben werden. Uploads bleiben bis zur Genehmigung privat.
3. **Einreichen.** `POST /:id/submit` validiert die Nutzlast und die Dateien gegen den Asset-Typ und setzt die Einreichung auf `pending`. Pro Asset kann nur eine Einreichung ausstehend sein, ein Benutzer kann gleichzeitig 5 ausstehende haben, und ein Benutzer kann insgesamt 20 Einreichungen senden, die ein neues Asset anlegen (`new`, `translation`, `arrangement`), sofern der Server für diesen Benutzer kein anderes Limit setzt.
4. **Prüfung.** Ein Prüfer genehmigt, bittet um Änderungen oder lehnt ab (siehe [Admin (Moderation)](#admin-moderation)). Genehmigen setzt `approved`, macht die vorgeschlagenen Felder und Dateien wirksam und veröffentlicht das Asset; eine genehmigte `removal` nimmt es stattdessen zurück, und eine Änderung an einem nicht veröffentlichten Asset lässt es unveröffentlicht. Änderungen anfordern setzt die Einreichung zurück auf `draft` mit der Notiz des Prüfers in `reviewNote`; die Dateien bleiben, und die Einreichung wird zur erneuten Bearbeitung und Einreichung zurückgegeben. Ablehnen setzt `rejected` und löscht die vorgeschlagenen Dateien, zusammen mit dem Asset, falls es nie veröffentlicht war.
5. **Zurückziehen.** `POST /:id/withdraw` setzt eine ausstehende Einreichung zurück auf `draft`, und `DELETE /:id` verwirft einen Entwurf. Der Status `withdrawn` wird nur vom System gesetzt, bei den offenen Einreichungen eines Assets, das entfernt wird.

Der Einreichende erhält eine E-Mail, wenn eine Einreichung eingegangen ist, genehmigt, zur Überarbeitung zurückgeschickt oder abgelehnt wird. Ein nächtlicher Job löscht Entwürfe, die vor mehr als 14 Tagen erstellt wurden.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/mine?status=` | JWT | — | Die Einreichungen des Aufrufers, neueste zuerst, optional gefiltert nach `status`. Jede Zeile ergänzt den `assetType`, `assetName` und `assetStatus` des Assets sowie `isNewAsset` und `isThirdParty` (der Aufrufer ist keiner der Veröffentlicher des Assets) |
| GET | `/licenses` | JWT | — | Lizenz-IDs, die dem Aufrufer zusätzlich zur Standardliste des Asset-Typs gewährt wurden, als Array von Zeichenketten (`[]`, wenn der Aufrufer keine Gewährungen hat) |
| GET | `/:id` | JWT | Submitter or reviewer | Eine Einreichung in jedem Status abrufen, mit `submittedByName`, dem `assetType`, `assetName` und `assetStatus` des Assets, `isNewAsset`, `isThirdParty`, `files` (die vorgeschlagenen Dateien, jeweils mit einer signierten `url`, die 2 Stunden gilt, außer bei einem vorgeschlagenen Entfernen) und `live` (das aktuelle Asset mit seinen `files`, `fileUrls` und bearbeitbarer `payload`). 404, wenn sie nicht existiert oder jemand anderem gehört |
| GET | `/:id/preview?token=` | Public | — | Dieselbe Nutzlast wie `GET /:id`, für die Produktvorschau, die in den Prüfbildschirm eingebettet ist und keine Sitzung sendet. Erfordert das signierte `token` aus der `previewUrl`, die `GET /commons/admin/submissions/:id` zurückgibt (gültig 2 Stunden); 404 ohne gültiges Token |
| POST | `/` | JWT | — | Einen Entwurf anlegen. Body: `{ assetType, payload, note }` für ein neues Asset oder `{ assetId, payload, note }`, um eine Änderung an einem bestehenden vorzuschlagen. `payload` ist `{ name, description, tags, language, license, type, detail }`, wobei `detail` die eigenen Felder des Asset-Typs enthält. Gibt `{ submissionId, assetId, status: "draft" }` zurück. 400, wenn weder eine `assetId` noch ein bekannter `assetType` gesendet wird; 404, wenn das Asset fehlt oder entfernt ist |
| PUT | `/:id` | JWT | Submitter or reviewer | Einen Entwurf aktualisieren. Body: `{ payload, note }`; eine gesendete `payload` ersetzt die gespeicherte vollständig. Gibt 204 zurück. 400, wenn die Einreichung kein `draft` ist |
| POST | `/:id/postUrl` | JWT | Submitter or reviewer | Upload-Anweisungen für eine Datei eines Entwurfs abrufen. Body: `{ name, contentType }`; `name` muss ein Dateiname sein, den der Asset-Typ akzeptiert (sonst 400). Gibt `{ url, fields, method: "POST" }` zurück: Bei S3-Speicher ein vorsigniertes Formular-Post, das in 1 Stunde abläuft und auf die Größengrenze dieser Datei begrenzt ist; bei Festplattenspeicher die URL `upload/:name` und `authRequired: true`. 400, wenn die Einreichung kein `draft` ist |
| POST | `/:id/upload/:name` | JWT | Submitter or reviewer | Eine Datei eines Entwurfs über die API hochladen: Multipart-Formulardaten mit einem einzelnen Feld `file`, bis zu 50 MB (darüber 413). Speichert die Datei als ausstehend und erfasst sie, gibt den Dateieintrag zurück. 400, wenn `file` fehlt oder leer ist, `:name` für den Asset-Typ nicht akzeptiert wird oder die Einreichung kein `draft` ist |
| POST | `/:id/files` | JWT | Submitter or reviewer | Eine vorgeschlagene Datei zu einem Entwurf erfassen. Body: `{ name, sizeBytes, contentHash }` nach einem vorsignierten Upload, `{ name, action: "remove" }`, um das Entfernen einer aktiven Datei vorzuschlagen, oder `{ name, contentType, base64 }`, um inline hochzuladen (Grenze 1 MB). Die gespeicherte `action` ist `replace`, wenn bereits eine aktive Datei dieses Namens existiert, sonst `add`. Gibt den Dateieintrag `{ id, assetId, submissionId, name, action, sizeBytes, contentHash, uploadedBy }` zurück. 400 für einen Namen, den der Asset-Typ nicht akzeptiert, ein Entfernen einer Datei, die nicht aktiv ist, oder eine Einreichung, die kein `draft` ist |
| POST | `/:id/submit` | JWT | Submitter or reviewer | Einen Entwurf zur Prüfung senden: `draft` wird zu `pending`. Gibt `{ status: "pending" }` zurück. 400 mit allen Validierungsproblemen in `errors` (Pflichtfelder, Lizenz, Bestätigungen, Dateiregeln, eine erfasste Datei, die nie hochgeladen wurde); 409, wenn eine identische Datei bereits unter einem anderen Asset veröffentlicht ist oder eine andere Einreichung für dasselbe Asset aussteht; 429, wenn der Einreichende bereits 5 ausstehende Einreichungen hat oder das Limit für neue Assets erreicht hat |
| POST | `/:id/withdraw` | JWT | Submitter or reviewer | Eine ausstehende Einreichung zurück auf `draft` setzen, damit sie bearbeitet oder gelöscht werden kann. Gibt `{ status: "draft" }` zurück. 400, wenn sie nicht `pending` ist |
| DELETE | `/:id/files/:name` | JWT | Submitter or reviewer | Eine vorgeschlagene Datei aus einem Entwurf entfernen, sowohl den Eintrag als auch den ausstehenden Upload. Gibt 204 zurück. 400, wenn die Einreichung kein `draft` ist |
| DELETE | `/:id` | JWT | Submitter or reviewer | Einen Entwurf und seine vorgeschlagenen Dateien löschen. Wurde das Asset nie veröffentlicht und hat keine andere offene Einreichung, wird auch das Asset gelöscht. Gibt 204 zurück. 400, wenn die Einreichung kein `draft` ist |

## Meldungen

Basispfad: `/commons/reports`

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| POST | `/` | Public | — | Eine Meldung über Bibliotheksinhalte einreichen. Ein Token ist optional. Body: `{ contentText, details, reason, assetId, name, email, signature, reporterRole }`. `contentText` (was gemeldet wird) und `details` sind erforderlich; `reason` ist `copyright` (Standard), `ai`, `policy`, `quality` oder `other`; eine Urheberrechtsmeldung braucht außerdem `name`, `email`, `signature` und `reporterRole`. Ein angemeldeter Aufrufer, der `reporterRole: "writer"` sendet, reicht stattdessen eine Autorenanfrage ein: nur `assetId` und `details` sind erforderlich, und `reason` ist `copyright`, sofern nicht `other` gesendet wird. Gibt `{ id }` zurück und sendet eine Bestätigung an die Adresse der Meldung. 400, wenn ein Pflichtfeld fehlt; 429 nach 3 Meldungen in einer Stunde von einer IP-Adresse oder einer E-Mail-Adresse (nicht erzwungen, wenn die API in ihrer `dev`-Umgebung läuft) |

Server-Admins listen Meldungen über die folgenden Admin-Routen auf, übernehmen sie und lösen sie auf.

## Admin (Moderation) {#admin-moderation}

Basispfad: `/commons/admin`

Die Moderations-API hinter dem Commons-Tab der Server-Admin-Seite von B1Admin. Die Zeilen sind so gruppiert wie dieser Bildschirm: die Prüfwarteschlange, Meldungen, Assets, dann Wartung. Siehe [Authentifizierung und Zugriff](#authentication-and-access) für die Bedeutung von Prüfer und Server.Admin und dafür, warum einige Routen hier öffentlich sind.

| Methode | Pfad | Auth | Berechtigung | Beschreibung |
|--------|------|------|------------|-------------|
| GET | `/status` | Public | — | Teilt einem Client mit, welche Moderationswerkzeuge er anzeigen soll, ohne ein 401 auszulösen. Gibt `{ admin: false, musicEditor: false }` an anonyme Aufrufer und gewöhnliche Benutzer zurück, und `{ admin, musicEditor, pendingCount }` an einen Server-Admin oder Musikbearbeiter |
| GET | `/types` | Public | — | Das Register der Asset-Typen: `[{ key, label, product, productLabel, hasPreview }]` |
| GET | `/submissions?status=&product=&assetType=&page=` | JWT | Reviewer | Die Prüfwarteschlange über alle Asset-Typen: Einreichungen im Status `status` (Standard `pending`), mit dem höchsten Triage-Wert zuerst und dann den ältesten, 100 pro Seite. Filtern nach `product` oder `assetType`. Zeilen lassen `payload` weg und ergänzen `typeLabel`, `productLabel`, `submittedByName`, `publisherName`, `submitterStats` (`{ total, approved }`), `isNewAsset`, `isThirdParty`, `filesChanged`, `qualityDetail`, `rightsFlag`, `possibleDuplicate` und bei Liedern eine Zusammenfassung `song` |
| GET | `/submissions/:id` | JWT | Reviewer | Prüfdetails für eine Einreichung: die Einreichung mit ihren vorgeschlagenen `files` (signierte URLs), dem aktuellen Asset `live` (`files`, `fileUrls`, `payload`, `contributors`), `diff` (`{ fields, files }` gegenüber der aktiven Version), `qualityDetail`, `submitterStats`, den `detailFields` und `attestations` des Asset-Typs sowie einer `previewUrl`, wenn der Typ eine Produktvorschau hat. 404, wenn die Einreichung oder ihr Asset fehlt |
| POST | `/submissions/:id/approve` | JWT | Reviewer | Eine ausstehende Einreichung genehmigen und veröffentlichen. Optionaler Body: `{ note, declineFiles }`, wobei `declineFiles` eine Liste `[{ name, reason }]` von vorgeschlagenen Dateien ist, die ausgelassen werden. Gibt `{ status: "approved", assetId, declined }` zurück. 400, wenn die Einreichung nicht `pending` ist, das Asset entfernt wurde oder `declineFiles` ungültig ist; 403, wenn ein Musikbearbeiter eine Rechteänderung genehmigt |
| POST | `/submissions/:id/request-changes` | JWT | Reviewer | Eine ausstehende Einreichung mit einer Notiz für den Einreichenden zurück auf `draft` setzen. Body: `{ note }` (erforderlich; die ersten 500 Zeichen werden behalten). Nichts wird veröffentlicht oder verworfen. Gibt `{ status: "draft" }` zurück. 400 ohne Notiz; 404 für eine unbekannte Einreichung; 409, wenn sie nicht `pending` ist |
| POST | `/submissions/:id/reject` | JWT | Reviewer | Eine ausstehende Einreichung ablehnen. Body: `{ reason, note }`, beide erforderlich; `reason` ist `quality`, `duplicate`, `licensing`, `ccli`, `ai`, `offtopic`, `incomplete` oder `other`. Löscht die vorgeschlagenen Dateien und, wenn nie etwas veröffentlicht war, das Asset. Gibt `{ status: "rejected" }` zurück. 400, wenn ein Feld fehlt oder die Einreichung nicht `pending` ist |
| GET | `/pending-files/:submissionId/:name?exp=&sig=` | Public | — | Einen ausstehenden Upload an Prüfungsplayer und Bild-Tags ausliefern, die kein Token senden. Funktioniert nur mit den Werten `exp` und `sig` einer signierten Datei-`url` (ausgegeben, wenn der Server Dateien auf der Festplatte speichert, gültig 2 Stunden) und solange die Einreichung `draft` oder `pending` ist; sonst 404 |
| GET | `/reports?status=&reason=` | JWT | Server.Admin | Meldungen auflisten, älteste zuerst, optional gefiltert nach `status` (`open`, `reviewing`, `resolved`) und `reason`. Jede Zeile ergänzt `assetName` und `assetStatus` des verknüpften Assets |
| POST | `/reports/:id/claim` | JWT | Server.Admin | Eine offene Meldung übernehmen: `open` wird zu `reviewing`, mit dem Aufrufer als `reviewedBy`. Gibt `{ status: "reviewing" }` zurück. 400, wenn die Meldung nicht `open` ist |
| POST | `/reports/:id/resolve` | JWT | Server.Admin | Eine Meldung auflösen. Body: `{ resolution, action, note }`; `resolution` ist `upheld`, `dismissed` oder `duplicate`, und `action` ist `none` (Standard), `unpublish` oder `remove`, angewendet auf das verknüpfte Asset. Sendet dem Melder eine E-Mail und, wenn das Asset entfernt wird, den Veröffentlichern des Assets. Gibt `{ status: "resolved" }` zurück. 400 bei einem unbekannten Wert, einer bereits aufgelösten Meldung oder einer Aktion bei einer Meldung ohne verknüpftes Asset |
| GET | `/assets?q=&status=&assetType=&page=` | JWT | Server.Admin | Assets in jedem Status durchsuchen, zuletzt geänderte zuerst, 100 pro Seite. `q` gleicht einen Teil des Namens oder eine exakte Asset-ID ab. Jede Zeile ergänzt `publishers` (`[{ id, name }]`), `publisherName` und `typeLabel` |
| POST | `/assets/:id/publishers` | JWT | Server.Admin | Die Veröffentlicher eines Assets ersetzen. Body: `{ userIds }`, eine Liste von bis zu 20 Benutzer-IDs; die erste wird der primäre Veröffentlicher, die übrigen Mit-Veröffentlicher. Gibt `{ publishers: [{ id, name }] }` zurück. 400 bei einer fehlerhaften Liste |
| POST | `/assets/:id/unpublish` | JWT | Server.Admin | Ein veröffentlichtes Asset ausblenden: `published` wird zu `unpublished` mit dem Grund `policy`, Dateien und Verlauf bleiben erhalten. Gibt `{ status: "unpublished" }` zurück. 400, wenn es nicht `published` ist |
| POST | `/assets/:id/republish` | JWT | Server.Admin | Ein nicht veröffentlichtes Asset wieder einstellen: `unpublished` wird zu `published`. Gibt `{ status: "published" }` zurück. 400, wenn es nicht `unpublished` ist |
| POST | `/assets/:id/remove` | JWT | Server.Admin | Ein Asset dauerhaft entfernen. Body: `{ reason }`, `copyright` oder `policy`. Löscht seine Dateien, setzt seine offenen Einreichungen auf `withdrawn` und den Status auf `removed`; die ID bleibt erhalten, sodass `GET /commons/assets/:id` mit 410 und dem Grund antwortet. Gibt `{ status: "removed" }` zurück. 400 für jeden anderen Grund oder ein bereits entferntes Asset |
| POST | `/assets/:id/feature` | JWT | Server.Admin | Das Flag `featured` des Assets umschalten. Gibt `{ featured }` mit dem neuen Wert zurück |
| GET | `/authors?q=` | JWT | Server.Admin | Autoren nach Namen suchen: `[{ id, name, userId, userName }]`, wobei `userId` das verknüpfte Konto oder null ist. `q` braucht mindestens 2 Zeichen, sonst `[]` |
| POST | `/authors/link` | JWT | Server.Admin | Ein Konto mit einem Autor verknüpfen, damit diese Person die Autorenseite bearbeiten kann, oder die Verknüpfung aufheben. Body: `{ name, userId }`, mit `userId: null` zum Aufheben. Gibt `{ id, name, userId, userName }` zurück. `400` bei fehlendem Namen oder ungültiger ID, `404`, wenn der Autor oder das Konto nicht gefunden wird, `409`, wenn die Verknüpfung mit einer bestehenden kollidiert |
| POST | `/songs/:id/listen` | JWT | Reviewer | Das Hör-Gate für ein Lied festhalten. Body: `{ keys }`, eine Liste von bis zu 12 Tonartnamen wie `G`, `Bb` oder `F#m`. Das Lied wird `sunday-ready`, wenn die Tonarten alle veröffentlichten Tonarten abdecken und das Lied eine Partitur, Akkorde und Folien bereitstellt; eine leere Liste löscht den Eintrag und stellt die berechnete Stufe wieder her. Gibt die Details des Liedes zurück. 400 bei einer ungültigen Liste; 404, wenn das Lied fehlt oder entfernt ist |
| POST | `/sync-audio` | JWT | Server.Admin | Wartung, ohne Body. Für jedes veröffentlichte Lied, das bereits eine registrierte Audio-Ausgabe hat, listet den Ordner `output/audio` des Liedes im Speicher auf und registriert jede dortige `.zip`- oder `.m4a`-Datei, die noch keinen Dateieintrag hat. Gibt `{ scanned, added }` zurück |
| POST | `/sync-output` | JWT | Server.Admin | Wartung, für den Veröffentlichungsjob der Inhalts-Pipeline, nachdem sie die generierten Dateien eines Liedes hochgeladen hat. Body: `{ ids }`, 1 bis 20 Lied-IDs (sonst 400). Für jedes Lied registriert er die generierten Dateien, die im Ordner `output/` des Pakets gefunden werden, verwirft die Einträge generierter Dateien, die nicht mehr vorhanden sind, und füllt `scoreSource`, `confidence`, `singTimeSeconds` sowie einen leeren `bpm` oder `songKey` aus ihnen. Gibt eine Zuordnung von Lied-ID zu `{ added, removed }` zurück oder `null` für ein Lied ohne lesbares Paket. Wenn die generierten Dateien eines Liedes zum ersten Mal registriert werden, erhält der Einreichende die Genehmigungs-E-Mail, die die Genehmigung zurückgehalten hatte |
| POST | `/score-missing` | JWT | Server.Admin | Wartung, ohne Body. Führt den LLM-Qualitätsbewerter für bis zu 8 Lieder aus, die keine Qualitätsbewertung haben oder nur eine heuristische Vollständigkeitsbewertung, und speichert das Ergebnis als nur für Prüfer sichtbaren Triage-Wert. Gibt `{ scored, remaining }` zurück; `remaining` ist 1, solange weitere Lieder warten, daher den Aufruf wiederholen, bis es 0 ist. 503, wenn auf dem Server kein LLM-API-Schlüssel konfiguriert ist |

Die drei Wartungsrouten reparieren oder füllen Daten nach und gehören nicht zur normalen Moderation. Nur ein Server-Admin kann sie ausführen; ein Musikbearbeiter erhält `403`. Nichts in der API ruft `sync-audio` oder `score-missing` nach einem Zeitplan auf; beide können gefahrlos wiederholt werden. `sync-output` läuft auch ohne Aufruf: Ein Timer wendet denselben Abgleich alle 30 Minuten auf veröffentlichte Lieder an, die in den letzten 7 Tagen genehmigt wurden.

## Verwandte Seiten

- [Content Commons](../../architecture/commons.md) — Das Datenmodell der Assets, der Lebenszyklus der Einreichungen und wo die Moderation liegt
- [Endpoint-Referenz](./index.md) — Basis-URL, Anfrage-Konventionen und der Modul-Index
- [Authentifizierung & Berechtigungen](./authentication.md) — Anmeldeablauf, JWT und das Berechtigungsmodell
- [WorshipCommons-Übersicht](../../../worship-commons/index.md) — Wie die Bibliothek für Gemeinden und Autoren aussieht

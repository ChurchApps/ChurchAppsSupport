---
title: "API-Bereitstellung"
description: "Stellen Sie die ChurchApps-API mit CloudFormation auf AWS Lambda bereit. Behandelt werden die Demo- und Prod-Workflows, Vorschauen von Change-Sets, Rollbacks, Schema-Aktualisierungen der Datenbank und die SSM-Konfiguration."
---

# API-Bereitstellung

<div class="article-intro">

ChurchApps-APIs werden als AWS-Lambda-Funktionen bereitgestellt, und zwar durch eine CloudFormation-Vorlage und ein Bereitstellungsskript im Api-Repository (`deploy/template.json` und `deploy/deploy.mjs`). Diese Seite behandelt die Bereitstellungs-Workflows, Vorschauen und Rollbacks, Infrastrukturänderungen sowie die Konfiguration für die Demo- und Produktivumgebung.

</div>

<div class="prereqs">
<h4>Bevor Sie beginnen</h4>

- Richten Sie die API lokal ein -- siehe [Lokale API-Einrichtung](../api/local-setup.md)
- Sie benötigen die Berechtigung, die Workflows **Deploy Demo**, **Deploy Prod** und **Rollback Prod** im Api-Repository auszuführen. Die Bereitstellungsdaten liegen in den GitHub-Actions-Secrets des Repositorys

</div>

## So läuft eine Bereitstellung ab

Die Api wird ausschließlich durch GitHub Actions bereitgestellt: **Deploy Demo** läuft bei jedem Push auf `main`, und **Deploy Prod** wird manuell gestartet (Workflow-Dispatch). Es gibt keine Staging-Umgebung, und es gibt kein Skript `deploy-demo` oder `deploy-prod` mehr, das Sie auf Ihrem eigenen Rechner ausführen könnten.

Jeder Workflow:

1. Prüft, ob die Version das Datenbankschema oder den Speicher-Code ändert, und aktualisiert zuerst die SQLite-Worker, falls dies der Fall ist (siehe [Datenbank-Schema-Aktualisierungen](#database-migrations)).
2. Erstellt den Code (`yarn build`) und die Lambda-Schicht mit den Laufzeitabhängigkeiten (`yarn build-layer`).
3. Führt `node deploy/deploy.mjs deploy --stage <demo|Prod>` aus. Das aktualisiert den CloudFormation-Stack `api-<Stage>` aus `deploy/template.json` über ein Change-Set. Serverless Framework und `serverless.yml` werden nicht mehr verwendet.
4. Prüft, ob jede Funktion läuft und ob die API meldet, dass sie gesund ist.

Das Change-Set wird vor der Ausführung ausgegeben und geprüft. Alles außer Aktualisierungen des Lambda-Codes und der Konfiguration (sowie die üblichen Rotationen der Lambda-Version, der Schichtversion und der API-Gateway-Bereitstellung) stoppt den Auftrag, bevor irgendetwas geändert wird. Nach der Aktualisierung vergleicht das Skript die Live-Konfiguration jeder Funktion mit der Vorlage.

- **Vorschau** - Führen Sie den Workflow manuell mit aktiviertem `plan` aus, von einem beliebigen Branch. Er erstellt das Change-Set, gibt es aus und löscht es wieder, und zeigt, wie sich die Live-Funktionen vom Build unterscheiden. Es wird nichts geändert.
- **Zurückrollen** - Jede Bereitstellung protokolliert `recorded release <id>`, und die letzten 10 Releases pro Stage werden aufbewahrt. Für die Produktivumgebung führen Sie **Rollback Prod** aus (`releases_back`, Standard 1, oder eine genaue `release_id`; aktivieren Sie `plan`, um es vorab anzusehen). Für die Demo führen Sie **Deploy Demo** mit gesetztem `rollback_release` aus. Ein Rollback stellt die Vorlage, den Code und die Schicht dieses Releases erneut bereit.
- **Paketieren ohne AWS** - `yarn deploy-package` erstellt die Zip-Dateien, die Vorlage und `.deploy/resolved-template.json` (alle Stage-Werte ausgefüllt, SSM-Werte als `<ssm:/path>` dargestellt), ohne AWS zu berühren.

## Infrastruktur ändern

Um eine Funktion, einen Timer, eine REST-Route oder eine SSM-Einstellung hinzuzufügen, bearbeiten Sie `deploy/template.json` direkt und kopieren Sie dabei einen bestehenden Block. Die `README.md` der Api listet die Ressourcen auf, die jede Art von Änderung benötigt.

Da das Change-Set-Gate alles Neue stoppt, testen Sie die Änderung, indem Sie den Workflow der Stage mit aktiviertem `plan` von Ihrem Branch aus ausführen. Der Plan listet die neuen Ressourcen auf. Nach dem Merge stellen Sie mit `allow_changes` bereit, das genau diese Einträge enthält, durch Kommas getrennt, im Format `[Add|Modify|Remove:]<ResourceType>:<LogicalId>` (zum Beispiel `Add:AWS::Lambda::Function:FooLambdaFunction,Add:AWS::Logs::LogGroup:FooLogGroup`). Nur die aufgeführten Änderungen werden durchgelassen, und ein Eintrag, der auf nichts passt, lässt den Lauf fehlschlagen. Demo wird beim Merge bereitgestellt, daher bleibt die erste Demo-Bereitstellung einer solchen Änderung am Gate hängen, ohne etwas zu ändern: Starten Sie **Deploy Demo** manuell von `main` aus mit `allow_changes` neu und führen Sie danach **Deploy Prod** auf die gleiche Weise aus.

## Datenbank-Schemaaktualisierungen {#database-migrations}

Produktions- und Demo-Daten werden in SQLite-Dateien auf privaten Worker-Servern gespeichert (siehe [Datenbank](../api/database.md)). Die Worker aktualisieren die Dateien selbst, daher gibt es beim Deployment keinen separaten Migrationsschritt:

- Der Deploy-Workflow vergleicht den Speicher-Code mit der zuletzt verifizierten Version. Hat er sich geändert, aktualisiert und prüft der Workflow die Worker, bevor er die API deployt. Andere Versionen lassen die Worker unberührt.
- **Deploy Prod** liefert eine Speicheränderung erst aus, nachdem derselbe Commit erfolgreich auf der Demo bereitgestellt wurde.
- Die Datei einer Gemeinde erhält jede erforderliche Aktualisierung, bevor die API diese Gemeinde bedient.

**Rollback Prod** setzt nur den Lambda-Code zurück. Aktualisierte Dateien bleiben aktualisiert; daher sollten Schemaänderungen so gewählt werden, dass die vorherige API-Version weiterhin funktioniert. Ein Workflow mit gesetztem Häkchen bei `plan` ändert den Speicher nie.

Für gehostete Abläufe wie Sicherungen, Prüfungen und Wiederherstellung siehe [Hosted SQLite operations](https://github.com/ChurchApps/Api/blob/main/deploy/sqlite/README.md) im Api-Repository.

## Was erstellt wird

Jede API-Bereitstellung erstellt oder aktualisiert die folgenden AWS-Lambda-Funktionen:

| Funktion | Zweck |
|----------|---------|
| `web` | HTTP-Anfragehandler über API Gateway |
| `mcpAuthorizer` | Token-Vorprüfung für `/mcp`-Anfragen |
| `socket` | WebSocket-Verbindungshandler |
| `timer15Min` | Einzelne E-Mail-Benachrichtigungen, alle 30 Minuten (der Name ist historisch bedingt) |
| `timerMidnight` | Tägliche Übersichts-E-Mails |
| `timerScheduledTasks` | Tägliche geplante Aufgaben |
| `timerWebhooks` | Webhook-Zustellungen und geplante Übertragungen, jede Minute |
| `migrate` | Bestätigt, dass das SQLite-Verzeichnis konfiguriert ist. Das Schema wird nicht mehr verändert |
| `sesFeedback` | SES-Bounce- und Beschwerdemeldungen aus SNS |

## Umgebungskonfiguration

In bereitgestellten Umgebungen stammt die Konfiguration aus dem **AWS Systems Manager Parameter Store (SSM)** und nicht aus `.env`-Dateien. Das Bereitstellungsskript liest die SSM-Werte, die unter `Metadata.SsmParameters` in `deploy/template.json` aufgeführt sind (Pfade wie `/demo/...` und `/prod/...`), und übergibt sie über NoEcho-Stack-Parameter als Umgebungsvariablen an die Funktionen, sodass sie nie ausgegeben werden. Da die Werte zur Bereitstellungszeit gelesen werden, stellen Sie erneut bereit (oder rollen Sie zurück, was die Werte frisch einliest), nachdem Sie einen geändert haben.

:::warning
Speichern Sie niemals Produktionszugangsdaten im Repository. Alle vertraulichen Konfigurationen sollten im AWS Systems Manager Parameter Store gespeichert und zur Laufzeit abgerufen werden.
:::

:::tip
Jeder Merge in `main` wird zuerst in der Demo-Umgebung bereitgestellt. Prüfen Sie Ihre Änderung dort (zum Beispiel auf [demo.b1.church](https://demo.b1.church)), bevor Sie Deploy Prod ausführen.
:::

## Verwandte Artikel

- **[Lokale API-Einrichtung](../api/local-setup.md)** -- Einrichtung der API für die Entwicklung
- **[Modulstruktur](../api/module-structure.md)** -- Die Architektur der Lambda-Funktionen verstehen
- **[Bereitstellung der Web-Apps](./web-apps.md)** -- Bereitstellung der Frontend-Anwendungen

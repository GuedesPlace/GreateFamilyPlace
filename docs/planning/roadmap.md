# Entwicklungs-Roadmap

## Zweck und Status

Dieses Dokument beschreibt den Entwicklungsplan von GreatFamilyPlace in
abhängigen, nachvollziehbaren Phasen.

Die Roadmap beginnt nicht mit produktivem Anwendungscode, sondern beschreibt
den empfohlenen Planungs- und Umsetzungsweg. Zeitliche Dauerangaben werden
nicht festgelegt, da Teamgröße und Azure-Kontingente noch offen sind.

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Entwicklungsgrundsätze

1. Sicherheits- und Tenantgrenzen vor Fachfeatures.
2. Managementebene vor nutzerorientierten Core-Applikationen.
3. Keine Microservices im MVP.
4. Keine Docker-/Kubernetes-Abhängigkeit.
5. Azure Functions und Azure Storage als MVP-Plattform.
6. Je Tenant eigenes Azure-AD-B2C-/Entra-B2C-Directory.
7. Separates Testen von Cross-Tenant-Fällen.
8. MVP-Anwendungen erst nach stabilen Plattformverträgen.
9. Dokumentierte ADRs vor bindenden Technologieentscheidungen.

## Gesamtübersicht

```mermaid
flowchart LR
    P0[Phase 0: Architekturfreigabe] --> P1[Phase 1: Foundation]
    P1 --> P2[Phase 2: Managementebene]
    P2 --> P3[Phase 3: Core-Basis]
    P3 --> P4[Phase 4: MVP-Anwendungen]
    P4 --> P5[Phase 5: Security/DR/Pilot]
    P5 --> P6[Phase 6: Ausbauanwendungen]
```

## Phase 0: Architekturfreigabe

### Ziel

Alle wesentlichen MVP-Grundentscheidungen werden bestätigt und in ADRs
überführt.

### Liefergegenstände

- vollständige Planungsdokumentation
- freigegebenes Datenmodell
- Freigabe des MVP-Umfangs
- Identity/B2C-Entscheidungen
- Azure-Quoten und Regionsmodell
- Sicherheits- und Datenschutzanforderungen

### Exit-Gate

- Architekturreview abgeschlossen
- keine offenen Blocker für Provisionierung oder Autorisierung
- MVP-Entwicklungsumgebung festgelegt
- Repository-/CI-Konventionen bestätigt

## Phase 1: Plattform-Foundation

### Ziel

Eine minimale, wiederholbare Entwicklungs- und Azure-Basis schaffen.

### Umsetzungsbereiche

- Azure Functions Projektstruktur
- React Static Website Projektstruktur
- Azure Storage/Static Website Deployment
- CI/CD ohne Docker
- Infrastructure as Code/Bicep oder Terraform
- Secrets und Managed Identity
- OpenAPI-Basis
- Logging, Correlation und Auditgrundlage
- Testprojektdisziplin
- lokale oder verwaltete Entwicklungsumgebung

### Architekturentscheidungen

- Gateway als Azure Functions
- kein API Gateway als MVP-Zwang
- Azure Tables als Primärspeicher
- Azure Blob Storage für Medien
- Queue/Service Bus Entscheidung für Background Processing

### Exit-Gate

- eine Testtenant-Subscription kann automatisiert erstellt werden
- statisches React-Frontend ist erreichbar
- Azure Function antwortet mit authentifiziertem Testkontext
- Tenant-Storage und Blob Access funktionieren
- Deployment ist wiederholbar
- grundlegende Isolationtests sind vorhanden

## Phase 2: Managementebene

### Ziel

Tenant-Onboarding, Identity, Lifecycle und Administration vor den
Nutzeranwendungen stabilisieren.

### Bestandteile

#### Tenant Provisioning

- Subscription-/Resource-Group-Erstellung
- Storage Account und Core-Tables
- Blob Container
- Azure Functions
- Tenant-B2C-/Entra-Directory
- Subdomain/DNS
- Reconciliation und Fehlerstatus

#### Tenant Administration

- Family Owner
- Tenant-Administratoren
- Member-Einladung
- Mitgliedschaftsstatus
- Aktivierung/Suspendierung/Entfernung
- App-Installation
- Tenant-Einstellungen
- Billing-Grundlagen
- Export und Löschung

#### Kontrollfunktionen

- Provisionierungsstatus
- Azure-Quota-/Limitprüfung
- Kosten- und Budgettags
- tenantbezogener Auditbericht
- Incident-/Supportstatus

### Exit-Gate

- kompletter Tenant-Lifecycle im Test funktioniert
- Provisionierung ist idempotent
- fehlgeschlagene Provisionierung wird erkannt und repariert
- Member-Einladung erzeugt keinen impliziten Tenantzugriff
- Admin-Funktionen trennen sich von Core-Fachzugriffen
- Tenant-Löschung und Export sind testbar

## Phase 3: Identity und gemeinsame Plattformverträge

### Ziel

Eine gemeinsame Authentifizierungs-, Autorisierungs- und Plattformvertragsbasis
für alle Core-Anwendungen herstellen.

### Bestandteile

- OIDC-/Issuer- und Audience-Prüfung
- Tenant-Membership-Prüfung
- RBAC- und Resource-Grant-Interpretation
- Personal/Shared-Container-Policy
- API-Versionierungsstandard
- Application Manifest Basis
- App-Installation und Lifecycle
- standardisierte Fehler- und Auditantwort
- Queue-/Eventgrundlage

### Exit-Gate

- Cross-Tenant-Token werden abgewiesen
- RBAC- und Grant-Negativtests bestehen
- Member hat keinen impliziten Adminzugriff
- Personal Container bleibt unsichtbar
- API-Error- und Auditkonventionen sind etabliert

## Phase 4: Core-Applikationsebene

### Ziel

Die acht MVP-Anwendungen in abhängigen Increments bereitstellen.

### Abhängigkeiten

Die Reihenfolge ist an gemeinsame Plattformfähigkeiten gebunden:

1. Platform Navigation
2. FamilyProfiles
3. FamilyGroups
4. FamilyFeed
5. FamilyChat
6. FamilyCalendar
7. FamilyEvents
8. FamilyAlbums
9. FamilyTodos

## Schritt 4.1: Platform Shell und Profile

### Inhalte

- zentrale Tenant-Navigation
- React-Shell
- FamilyProfiles
- Profil- und Memberanzeige
- App-Installationsstatus

### Exit-Gate

- Member kann nur Tenant-berechtigte Apps sehen
- Navigation trennt Management- und Core-Funktionen
- Profile enthalten keine Cross-Tenant-Synchronisierung

## Schritt 4.2: Gruppen, Feed und Kommunikation

### Inhalte

- FamilyGroups
- FamilyFeed
- FamilyChat
- Notifications-Basis

### Exit-Gate

- Gruppen-Mitgliedschaft erzwingt Sichtbarkeit
- Feed-Posts haben gültige Berechtigungen
- Chat-Nachrichten bleiben tenantlokal
- keine Cross-Tenant-Kommunikation

## Schritt 4.3: Kalender und Events

### Inhalte

- FamilyCalendar
- FamilyEvents
- Einladungen
- Benachrichtigungen

### Exit-Gate

- Ressourcengranits werden für Termine geprüft
- Einladungsannahme benötigt keine fremden Tenantrechte
- Ereignisse erzeugen korrekte Referenz-Events

## Schritt 4.4: Medien und Alben

### Inhalte

- FamilyAlbums
- Azure Blob Upload/Download
- kurzlebige Access Mechanismen
- Album-/Medienfreigaben

### Exit-Gate

- kein permanenter Storage Key im Frontend
- Downloadrechte werden serverseitig geprüft
- Delete/Export funktionieren tenantbezogen

## Schritt 4.5: FamilyTodos

### Inhalte

- Container und Mitgliedschaften
- persönliche/private Container
- Shared Container
- Owner/Administrator/Member/Reader
- Buckets
- Kanban-ähnliche Darstellung
- Tasks, Kommentare, Checklisten, Anhänge
- Wiederholung und Erinnerungen
- Aufgabenansichten

### Exit-Gate

- Personal Container automatisch angelegt
- Personal Container administrativ unsichtbar
- Buckets frei konfigurierbar
- Task-Bucket-Zugehörigkeit bleibt binnen Container
- Zuweisung ohne Berechtigung abgewiesen
- alle Ansichten sind gegen Tenant- und Containerrechte geprüft

## Phase 5: Härten, Sicherheit und Pilot

### Ziel

Security, Backup, Recovery, Compliance und Pilotbetrieb nachweisen.

### Bestandteile

- Penetration/abuse-minded Threat Testing
- Tenant-Isolationstests
- private Container und Admin-Negativtests
- Backup/Export/Restore-Übung
- Tenant-Löschtest
- Incident Runbook
- Observability und Alerting
- Load-/Capacity-Test
- Azure-Quota- und Cost-Test
- Datenresidenzprüfung

### Exit-Gate

- keine kritischen Cross-Tenant-Befunde
- Restore-Test erfolgreich
- Incident-Runbook geprüft
- alle MVP-Akzeptanzkriterien erfüllt
- Pilot-Tenant provisioniert
- Supportprozesse für sensible Daten dokumentiert

## Phase 6: Ausbauanwendungen

### Ziel

Die außerhalb des MVP geplanten Apps schrittweise integrieren.

### Vorgeschlagene Reihenfolge

1. FamilyPolls
2. FamilyRecipes
3. FamilyPasswords
4. FamilyDocuments
5. FamilyTree
6. FamilyMemories
7. FamilyChronicle
8. FamilyHelp
9. FamilyFinances
10. FamilyArchive

Diese Reihenfolge ist ein Vorschlag und keine bestätigte Anforderung.
Sichere, sensible Anwendungen wie Finances oder Passwords benötigen frühere
Berechtigungs-, Audit- und Compliance-Gates.

## Phase 7: Drittanbieter-Erweiterungen

### Ziel

Strategische externe App-Plattform vorbereiten.

### Voraussetzungen

- stabile Platform APIs
- kontrollierte App-Identitäten
- App-Manifest und Registry
- App-Scopes und Consent
- Developer Portal
- Marketplace-Sicherheitsprüfung
- kein direkter Storage-/Azure-Ressourcenzugriff

Dieser Bereich ist nicht Teil des MVP.

## Rollback- und Recovery-Prinzipien

- Provisionierungsfehler werden in Statusmaschinen verfolgt.
- App-Deployments sind kompatibilitätsprüfbar.
- Entitäts- und App-Schema sind additiv oder migrationsgesteuert.
- Tenantdaten dürfen durch App-Updates nicht still gelöscht werden.
- Critical Config Changes verwenden schrittweise Rollouts.

## Abhängigkeitstabelle

| Vorherige Fähigkeit | Benötigt für |
| --- | --- |
| Tenant-Provisionierung | Alle Tenant-Anwendungen |
| Identity | Alle geschützten API-Aufrufe |
| Resource Grant | Core-Apps und FamilyTodos |
| Blob Upload | FamilyAlbums und Anhänge |
| Event-/Notification-Basis | Feed, Chat, Events, Reminder |
| App Manifest | Installation, Versionierung und spätere Drittanbieter |

## Offene Entscheidungen

1. Detaillierte Dauer je Phase.
2. Anzahl paralleler Entwicklungsteams.
3. PWA-Zeitpunkt.
4. Queue Storage versus Service Bus.
5. Datenresidenz und Azure-Region.
6. Finales B2C/Entra-Provisionierungsmodell.
7. RPO/RTO-Ziele.
8. Priorität der Ausbauanwendungen.

## Abgrenzung

- MVP-Umfang: `mvp.md`
- Architekturentscheidungen: `decisions.md`
- offene fachliche Fragen: `open-questions.md`

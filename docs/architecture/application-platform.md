# Anwendungsplattform

## Zweck und Status

Dieses Dokument beschreibt die modulare Anwendungsplattform von
GreatFamilyPlace. Es definiert:

- Grenzen zwischen Core, Tenant und Applications
- Plattformverträge für Anwendungen
- Installation, Versionierung und App-Lebenszyklus
- Kommunikation über APIs und Events
- Berechtigungs- und Sicherheitsmodell
- zukünftige Unterstützung externer Entwickler

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Ziel

Die Plattform muss Core-Anwendungen und spätere Drittanbieter-Anwendungen
über gemeinsame Verträge anbinden, ohne unnötige oder direkte Datenbankkopplung.

Anwendungen dürfen eigene Fachmodelle besitzen. Sie werden nicht gezwungen,
identische Tabellenstrukturen zu verwenden.

## Architekturprinzipien

1. API-first für alle externen Kommunikationswege
2. Keine direkten Fremdzugriffe auf Application Tables
3. Keine unbegrenzten Rechte auf Tenant-Datenbanken oder Azure-Ressourcen
4. Explizite Installation und Aktivierung pro Tenant
5. Explizite App-Berechtigungen
6. Versionierte Schnittstellen
7. Idempotente Event- und Command-Verarbeitung
8. Lösch-, Export- und Auditfähigkeit pro Anwendung
9. Serverlose Azure-Ausführung ohne Docker und Kubernetes
10. Gleiche Plattformverträge für interne und spätere externe Apps

## Architekturübersicht

```mermaid
flowchart LR
    UI[React Client] -->|HTTPS und OIDC| SW[Azure Static Website]
    SW --> GW[Platform Gateway als Azure Functions]
    GW --> CORE[GreatFamilyPlace Core Azure Functions]
    GW --> APPS[Family Application Azure Functions]

    CORE --> REG[Application Registry]
    CORE --> AUTH[Identity und Authorization]
    CORE --> INST[Tenant Installation]
    CORE --> AUDIT[Audit Service]

    APPS --> FC[Family Profiles/Groups/Feed/Chat/Calendar/Events/Albums/Todos]
    FC --> T[(Tenant Azure Tables)]
    FC --> B[Azure Blob Media Storage]

    APPS --> API[Versionierte Platform-APIs]
    API --> EVENT[Event Queue/Service Bus]

    EXT[Zukünftige externe App] -. genehmigte API .-> GW
    EXT -. explizite Grants .-> AUTH
```

## Platform Gateway

**Bestätigt für das MVP:**

- Das React-Frontend wird als statische Website auf Azure Storage gehostet.
- Der Browser kommuniziert über HTTPS mit Azure Functions.
- Das Platform Gateway wird als Azure-Functions-basierter HTTP-Zugriffspunkt
  implementiert.
- Das Gateway erzeugt keinen eigenständigen persistenten Datenbestand.
- Das Gateway validiert Authentication, Tenant-Kontext, Mitgliedschaft,
  Autorisierung und API-Route.
- Das Gateway routet Aufrufe zu den zuständigen Core- oder
  Tenant-Azure-Functions.
- Das Gateway kann in jeder Tenant-Subscription bereitgestellt werden.
- Azure Tables und Azure Blob Storage bilden die Daten- und Medienbasis der
  aufgerufenen Applications.

**Vorgeschlagen:**

- Eine schlanke HTTP-Function bildet den primären Einstiegspunkt.
- Das Routing erfolgt über versionierte API-Pfade statt über separate
  Benutzer-Hostnames.
- CORS wird tenant- und originbezogen restriktiv konfiguriert.
- Tenant-Subdomain und URL-Kontext werden nicht als alleinige
  Berechtigungsquelle verwendet.
- Managed Identity wird für Function-to-Storage-Zugriffe verwendet.
- Das Gateway enthält keine fachlichen Geschäftsregeln.

Das Gateway darf nicht mit einem externen API-Management-Dienst oder Azure
APIM verwechselt werden. APIM kann später ergänzt werden, ist für das MVP aber
nicht erforderlich.

## Application-Klassen

### Core Applications

**Bestätigt im MVP:**

- FamilyProfiles
- FamilyGroups
- FamilyFeed
- FamilyChat
- FamilyCalendar
- FamilyEvents
- FamilyAlbums
- FamilyTodos

**Bestätigt:**

- Jede Core Application besitzt eine eigene Azure Table im Tenant Storage
  Account.
- Azure Functions bilden die serverseitige Ausführungsschicht.
- Die Ressourcen liegen innerhalb der Tenant-Resource-Group.

### Non-Core Applications

**Bestätigt für die Zukunft:**

- Non-Core-Apps erhalten eine eigene Resource Group innerhalb der jeweiligen
  Tenant-Subscription.
- Diese Regel gilt auch für spätere eigene Anwendungen.

**Vorgeschlagen:**

- Die genaue Function-App-, Storage- und Identitätsausprägung wird pro
  Anwendung im Manifest festgelegt.
- Alle Non-Core-Apps bleiben über Platform Gateway und Platform Policies
  erreichbar.

## Modulgrenzen

Eine Anwendung besitzt Verantwortung für:

- eigene Use Cases
- eigene API-Endpunkte
- eigene Azure Table innerhalb des Tenantkontexts
- eigene Berechtigungsdefinitionen
- eigene Datenlebenszyklen
- eigene Tests und Versionen
- publizierte Events
- bereitgestellte UI-Integration

Der Plattformkern besitzt Verantwortung für:

- Tenant-Kontext
- Authentifizierung
- Mitgliedschaften
- Plattform- und Resource-Governance
- App-Registry und Installation
- zentrale Navigation
- Notifications
- Audit- und Correlation-Kontext
- API-Versionierungsregeln

Apps dürfen sich nicht gegenseitig über interne Tabellen, Storage-Strukturen
oder private Implementationstypen koppeln.

## Plattformverträge

Jede Anwendung nutzt mindestens diese Plattformverträge:

| Vertrag | Zweck |
| --- | --- |
| Tenant Context Contract | Eindeutiger, vertrauenswürdiger Tenant-Kontext |
| Identity Contract | Standardisierte Identität und Accountart |
| Membership Contract | Tenant-Mitgliedschaft und Status |
| Authorization Contract | Rollen, Resource Grants und Policy-Entscheidungen |
| Application Manifest | Metadaten, Version, Requirements und Permissions |
| API Contract | Versionierte REST-Schnittstellen und Fehlermodell |
| Event Contract | Versionierte Events und Idempotency Keys |
| Audit Contract | Sicherheits- und Lebenszyklusereignisse |
| Storage Contract | Table-, Blob-, Namens- und Löschkonventionen |
| Notification Contract | Sichere tenantlokale Zustellung |
| Data Lifecycle Contract | Export, Aufbewahrung, Löschung und Restore |

## Application Manifest

**Vorgeschlagen:** Jede App enthält ein versioniertes Manifest. Es definiert
keine unmittelbaren Azure-Berechtigungen, sondern Anforderungen, die vom Core
validiert werden.

Beispielhafte Manifestfelder:

```yaml
appId: family-todos
displayName: FamilyTodos
version: 1.0.0
category: core
entryPoints:
  web: /apps/family-todos
  api: /api/family-todos/v1
storage:
  table: FamilyTodos
  media: true
permissions:
  tenant:
    - membership.read
  resources:
    - todo-container.read
    - todo-container.write
events:
  publishes:
    - family.todos.task.created.v1
  consumes:
    - family.membership.changed.v1
security:
  dataClassification: sensitive
  auditRequired: true
deletion:
  strategy: purge-by-resource
```

Das Manifest ist ein Planungsbeispiel und kein bestätigtes Dateiformat.

## Installation im Tenant

```mermaid
sequenceDiagram
    actor Admin as Tenant-Administrator
    participant Core as Platform Core
    participant Registry as Application Registry
    participant Azure as Tenant-Subscription
    participant App as Application

    Admin->>Core: Installiert/aktiviert App
    Core->>Registry: Liest App-Version und Manifest
    Core->>Core: Prüft Tenant-Plan und Permissions
    Core->>Azure: Provisioniert App-Tabelle oder Resource Group
    Core->>App: Konfiguriert Version und Policies
    Core->>Core: Speichert Installationsstatus und Audit
    Core-->>Admin: App verfügbar
```

### Installationsregeln

**Vorgeschlagen:**

1. Nur autorisierte Tenant-Administratoren installieren Apps.
2. Das Manifest wird auf Version, Schema und Permissions validiert.
3. Berechtigungen werden explizit dargestellt und bestätigt.
4. Provisionierung erfolgt idempotent.
5. Die App wird erst nach erfolgreicher Prüfung aktiviert.
6. Deinstallation unterscheidet Disable, Retention und Hard Delete.

## App-Lebenszyklus

```mermaid
stateDiagram-v2
    [*] --> Registered
    Registered --> Available
    Available --> Installing
    Installing --> Active
    Installing --> Failed
    Failed --> Installing
    Active --> Disabled
    Disabled --> Active
    Disabled --> DeletingData
    DeletingData --> Uninstalled
    Active --> UpgradePending
    UpgradePending --> Active
    UpgradePending --> UpgradeFailed
    UpgradeFailed --> Active
    UpgradeFailed --> UpgradePending
```

Jeder Statuswechsel wird auditiert. Updates dürfen keinen stillen Verlust von
Tenant-Daten oder berechtigten Funktionen verursachen.

## API-first-Architektur

**Bestätigt:** Applikationen kommunizieren über kontrollierte Interfaces.

**Vorgeschlagen:**

- REST-APIs mit OpenAPI für synchrone Vorgänge
- eindeutige API-Version im Pfad oder Header
- standardisierte Fehlerobjekte mit Correlation-ID
- keine vertraulichen Inhalte in Fehlerantworten
- Idempotency Keys für wiederholbare Commands
- Pagination für Listen und Abfragen

Synchrone APIs verwenden:

```text
Authentication -> Tenant Resolution -> Membership -> Authorization ->
Resource Validation -> Domain Operation -> Audit/Event
```

## Event-Architektur

Events unterstützen lose Kopplung, dürfen aber keine wichtige Autorisierung
oder transaktionale Geschäftsentscheidung ersetzen.

**Vorgeschlagen:**

```mermaid
flowchart LR
    C[Command] --> F[Azure Function]
    F --> T[Azure Table Write]
    F --> Q[Outbox/Queue Event]
    Q --> D[Dispatcher]
    D --> NF[Notification]
    D --> APP[Andere App über Vertrag]
    D --> AU[Audit]
```

Event-Konventionen:

- global eindeutige Event-ID
- Source-App und Source-Version
- Tenant-ID
- Creation Time
- Schema-Version
- Correlation-ID
- minimale Payload
- keine privaten Inhalte, sofern nicht zwingend erforderlich
- Consumer müssen wiederholte Events idempotent behandeln

## Cross-App-Kommunikation

Erlaubt:

- Aufruf freigegebener, versionierter Platform APIs
- Veröffentlichen und Konsumieren explizit registrierter Events
- Lesen öffentlicher Manifest-Metadaten
- Verwenden gemeinsamer Identity-, Membership- und Policy-Verträge

Nicht erlaubt:

- direkter Zugriff auf fremde Application Tables
- internes Aufrufen privater Functions
- Kopplung an interne Entitätsmodelle anderer Apps
- Weitergabe von Tenant-Tokens zwischen Apps ohne kontrollierte Delegation
- Übernahme oder Ausgabe fremder App-Berechtigungen

## UI-Integration

**Vorgeschlagen:**

- zentrale Tenant-Navigation
- standardisierte Shell-Komponenten
- Manifest-gesteuerte Navigationseinträge
- einheitliche Accessibility- und Mobile-first-Regeln
- App-spezifische Routes mit Plattform-Authentifizierung
- einheitliche Benachrichtigungs- und Fehlerdarstellung

Die Plattform entscheidet, welche Navigation und Oberfläche eine App einem
Mitglied anzeigen darf.

## Berechtigungen und Consent

**Vorgeschlagen:** Jede App-Berechtigung besteht aus:

- `resourceType`
- `action`
- `scope`
- `sensitivity`
- optionaler Einschränkung auf Membership Type oder Rolle

Die Installation darf keine schleichende Berechtigungs-Ausweitung erzeugen.
Jede Erweiterung der Berechtigungen braucht eine neue Version und erneute
tenantbezogene Zustimmung.

## Developer Portal

**Strategische Langzeitanforderung, nicht Teil des MVP:**

- Registrierung von Entwicklern und Organisationen
- App-Registrierung und Manifestprüfung
- SDK und Test-Tenants
- Sandbox-/Staging-Katalog
- Sicherheitsprüfung
- Versions- und Release-Verwaltung
- App Review und Marketplace
- Telemetrie, Supportkontakt und Deaktivierung
- Rücknahme oder Sperrung unsicherer Apps

## Externe Anwendungs-APIs

**Bestätigt:**

- Drittentwickler erhalten niemals uneingeschränkten Zugriff auf
  Tenant-Datenbanken.

**Vorgeschlagen:**

- Externe Anwendungen nutzen OAuth/OIDC-basierte App-Identitäten.
- Zugriffe erfolgen ausschließlich über versionierte Platform APIs.
- Tenant-Administratoren bestätigen die installierten Scopes.
- App-Tokens sind von Member-Tokens zu trennen.
- Tokens werden auf Tenant, App, Scope und Zeit begrenzt.
- Rate Limits, Quotas und Abuse Detection sind verpflichtend.
- Der Plattformkern kann Apps sofort tenantweit oder global sperren.

## Sicherheitsgrenzen

1. Browser zum Platform Gateway
2. Gateway zur tenantlokalen App
3. App zum Tenant-Membership- und Authorization-Dienst
4. App zur eigenen Azure Table
5. App zur fremden Core-App
6. App zum Audit- und Notification-System
7. Tenant-App zu externer App
8. externes SDK zur Platform API

Die Übergänge 1 bis 8 benötigen explizite Verträge, Authentifizierung,
Berechtigungsprüfung, Telemetrie und Rate Limits.

## Daten- und Versionstrennung

**Vorgeschlagen:**

- App-Daten gehören weiterhin zum Tenant und nicht zum Entwickler.
- App-Deinstallation entfernt erst Funktionen; Datenretention folgt dem
  Tenant-Löschkonzept.
- Datenexport ist unabhängig von der App-Version verfügbar.
- Neue App-Versionen müssen abwärtskompatible Storage-Lesevorgänge unterstützen
  oder eine tenantweise Migration vorsehen.
- Drittanbieter-Apps können niemals verhindern, dass der Tenant Daten exportiert
  oder endgültig löscht.

## Vermeidung unnötiger Komplexität

- Im MVP keine Microservices.
- Keine verteilten Transaktionen zwischen Anwendungen.
- Kein Event Bus zwischen Apps, wenn synchrones Plattformverhalten erforderlich
  ist.
- Keine öffentliche Marketplace-Funktion vor etablierten Verträgen.
- Keine externe Plugin-Ausführung im Tenant-Ressourcenkontext.

## Offene Entscheidungen

1. Queue Storage oder Service Bus als Standard-Transport.
2. Detailliertes Format des Application Manifest.
3. Tenant-Schema für App-Installationen.
4. Genaue Regeln für Versionierung und Breaking Changes.
5. Consent- und Rollout-Prozess für neue Scopes.
6. Zeitpunkt und technische Form des Developer Portals.
7. Ausführung externer Apps als Remote API, Service oder spätere Sandbox.
8. Rate-Limit- und Kostenmodell für Drittanbieter-APIs.

## Abgrenzung

Identität und Berechtigungen sind in `identity-and-access.md` beschrieben,
Tenant-Ressourcen in `multi-tenancy.md` und konkrete Domänenentitäten im
späteren `data-model.md`.

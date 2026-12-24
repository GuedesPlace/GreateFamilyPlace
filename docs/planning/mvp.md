# MVP-Definition

## Zweck und Status

Dieses Dokument definiert den Umfang des ersten nutzbaren GreatFamilyPlace
Produkts. Es trennt:

- **Bestätigte** MVP-Anforderungen
- **Vorgeschlagene** Umsetzungs- und Qualitätsentscheidungen
- **Offene** Entscheidungen

## MVP-Ziel

Das MVP stellt jeder registrierten Familie einen privaten, administrierbaren
Family Tenant bereit. Der Tenant ermöglicht Kommunikation, gemeinsame
Organisation, Medienverwaltung und Aufgabenverwaltung.

Das MVP demonstriert die zentrale Architekturentscheidung:

- Azure Functions als serverlose Gateway- und Anwendungslaufzeit
- Azure Storage Static Website für das React-Frontend
- Azure Tables je Tenant und Core-Anwendung
- Azure Blob Storage für Medien und Anhänge
- eigenes Azure AD B2C / Entra B2C Directory je Tenant
- eigene Azure Subscription und Resource Group je Tenant
- kein Docker und kein Kubernetes

## MVP-In-Scope

### Plattform-Core

**Bestätigt:**

- Tenant registrieren und provisionieren
- Tenant-Subdomain verwalten
- Family Owner registrieren
- Tenant-Administratoren verwalten
- Tenant-Mitglieder verwalten
- tenantlokale Member-Accounts bereitstellen
- Tenant-Rollen und Resource Grants prüfen
- MVP-Anwendungen aktivieren
- Audit für sicherheitsrelevante Vorgänge
- Export und Löschung auf Tenant-Ebene
- Benachrichtigungen
- Abonnementbasis

**Vorgeschlagen:**

- zentraler Flow zur Provisionierung und Reconciliation
- Tenant-Status mit Requested, Provisioning, Active, Suspended,
  DeletionPending und Deleted
- zentrale Billing-Integration als Ersatz- oder Adaptervertrag

### Identität

**Bestätigt:**

- Nur Family Owner und Tenant-Administratoren besitzen zentrale/global
  administrative Accounts.
- Familienmitglieder besitzen tenantlokale Accounts.
- Jede Person kann in mehreren Tenants unterschiedliche Accounts besitzen.
- Das MVP verwendet ein eigenes Azure AD B2C / Entra B2C Directory je Tenant.

**Vorgeschlagen:**

- MFA für Owner und Tenant-Administratoren
- tenantbezogene Richtlinie für Member-MFA
- kurzlebige OIDC-Tokens
- serverseitige Prüfung von Issuer, Audience und Tenant-Mitgliedschaft

### Tenant-Infrastruktur

**Bestätigt:**

```text
Tenant-Subscription
└── Tenant-ResourceGroup
    ├── Tenant-StorageAccount
    │   ├── FamilyProfiles
    │   ├── FamilyGroups
    │   ├── FamilyFeed
    │   ├── FamilyChat
    │   ├── FamilyCalendar
    │   ├── FamilyEvents
    │   ├── FamilyAlbums
    │   └── FamilyTodos
    ├── Azure-Functions für Core-Anwendungen
    └── Media-Blob-Container
```

Das React-Frontend wird als statische Website in Azure Storage bereitgestellt.
Das Platform Gateway und die Anwendungs-HTTP-Endpunkte laufen auf Azure
Functions.

## MVP-Anwendungen

### FamilyProfiles

- Familienmitgliedsstammdaten
- Profil, Status und tenantlokale Rollenbezug
- keine automatische Synchronisierung persönlicher Daten zwischen Tenants

### FamilyGroups

- interne Gruppen innerhalb eines Tenants
- Mitglieder und Ressourcengrants
- keine globale Gruppenverwaltung außerhalb des Tenants

### FamilyFeed

- tenantlokale Familienposts
- Reaktionen und Referenzereignisse
- Berechtigung zur Sichtbarkeit und Publikation

### FamilyChat

- private und gruppenbezogene Kommunikation
- tenantlokale Accounts und Teilnehmer
- keine Cross-Tenant-Kommunikation
- Retention, Löschung und Export als MVP-Anforderungen

### FamilyCalendar

- private und gemeinschaftliche Termine
- Teilnehmer und Einladungen
- Berechtigungen pro Kalender/Ressource

### FamilyEvents

- Familienereignisse
- Teilnehmerverwaltung
- Einladungen und Benachrichtigungen

### FamilyAlbums

- Medienalben
- Upload in Azure Blob Storage
- Metadaten in Azure Tables
- Ressourcengrant statt öffentlicher Freigabe

### FamilyTodos

**Bestätigt:**

- persönlicher Container pro Familienmitglied
- Shared Container durch berechtigte Benutzer
- Owner, Administrator, Member und Reader
- Aufgaben mit Titel, Beschreibung, Status, Priorität, Datum und Assignees
- Kommentare, Checklisten, Anhänge, Wiederholung und Erinnerungen
- Aufgabenansichten
- Mehrfachzuweisung
- Einladungs- und Berechtigungsprozess
- Frei definierbare Buckets innerhalb jedes Containers
- Kanban-ähnliche Darstellung je Container

Aufgaben können niemals in einem Container erscheinen, wenn der Nutzer dort
keine Leseberechtigung besitzt.

Persönliche Container sind besonders geschützt:

- nur der Owner hat regulären Zugriff
- kein regulärer Zugriff durch Tenant-Administratoren
- keine öffentliche oder versehentliche Freigabe
- keine Buckets oder Mitglieder außerhalb des Eigentümers

## MVP-Identitätsabgrenzung

Die Identität des MVP besteht aus zwei Ebenen:

1. **Administrationsidentität**
   - zentrale/global Identities für Family Owner und Tenant-Admins

2. **Tenant-Memberidentität**
   - tenantlokale Accounts in einem eigenen Tenant-Directory

Eine reale Person kann mehrere tenantlokale Accounts besitzen. Eine
Verknüpfung oder Synchronisierung erfolgt nicht implizit.

## MVP-Berechtigungsmodell

**Bestätigt:**

- RBAC für Tenant- und Plattformrollen
- Resource Grants für Container, Alben, Kalender, Dokumente und weitere
  Ressourcen
- serverseitige Autorisierung
- keine Berechtigungsentscheidung ausschließlich im Frontend

**Vorgeschlagen:**

- gemeinsame Policy-Interpretation in Azure Functions
- Resource Grants mit Rolle, Aktionen, Geltungsdauer und Widerrufsstatus
- keine Vererbung ohne expliziten Vererbungspfad
- Audit bei Rollen-, Grant- und Einladungsänderungen

## MVP-Speicherung

### Azure Tables

**Bestätigt:**

- eine Table je MVP-Core-App und Tenant
- keine gemeinsame fachliche Datenbank zwischen Tenants
- keine direkten Browserzugriffe auf Tables

**Vorgeschlagen:**

- appweise, versionierte Entitätsschemas
- denormalisierte Ansichten für „Meine Aufgaben“ und ähnliche Abfragen
- Optimistic Concurrency bei konkurrierenden Änderungen
- idempotente Schreiboperationen

### Azure Blob Storage

**Vorgeschlagen:**

- Fotos, Albummedien und Task-Anhänge als Blob-Objekte
- tenantgebundene Container und Pfade
- kurzlebige SAS-URLs oder alternative serverseitige Download-Endpoints
- serverseitige Dateityp-, Größen- und Malware-Prüfung

## MVP-API

**Vorgeschlagen:**

- REST-APIs mit OpenAPI
- eine Azure-Functions-HTTP-Gateway-Route
- versionierte API-Pfade
- standardisierte Authentifizierungs-, Autorisierungs- und Fehlerantworten
- Idempotency Keys für Mutationen
- Correlation-ID für Audit und Fehleranalyse

Ein standardisierter Request-Pfad ist:

```text
HTTPS
-> OIDC-Validierung
-> Tenant-Kontext
-> Tenant-Mitgliedschaft
-> App-Berechtigung
-> Ressourcenberechtigung
-> Domain Operation
-> Azure Table/Blob
-> Audit
```

## MVP-Benutzeroberfläche

**Bestätigt:**

- Responsive Web Application
- Mobile-first
- barrierearme Bedienung
- React und TypeScript
- statische Bereitstellung über Azure Storage
- zentrale Tenant-Navigation

**Vorgeschlagen:**

- PWA-Fähigkeit nach Abschluss des Kern-MVP
- einheitliche Navigations- und UI-Komponenten
- konsistente Darstellung über alle MVP-Apps
- Native Apps erst nach stabilisierten Plattform-APIs

## MVP-Abgrenzungen

Nicht Teil des MVP:

- Drittanbieter-App-Marketplace
- Developer Portal
- Developer SDK
- uneingeschränkte Drittcode-Ausführung
- direkte Drittanbieterzugriffe auf Azure Tables oder Blobs
- verschachtelte FamilyTodos-Container
- Microservices
- Docker und Kubernetes
- vollständige FamilyHelp-/Finances-/Archive-Funktionen
- großskalige Cross-Tenant-Integrationen

## MVP-spezifische Qualitätsziele

**Vorgeschlagen:**

- keine Cross-Tenant-Datenzugriffe
- keine nicht autorisierten Datenzugriffe
- private Container und Admins getrennt
- keine Secrets im Frontend
- reproduzierbare Tenant-Provisionierung
- tenantbezogene Backup- und Exportfähigkeit
- Wiederholbare Data-Migrations- und Rollback-Vorgänge
- ausreichende Telemetrie für Fehler und sicherheitsrelevante Vorgänge

Keine RPO-/RTO-Werte werden in diesem Dokument als endgültige Verträge
gesetzt. Sie sind noch zu bestimmen.

## MVP-Use-Cases

### Tenant-Onboarding

1. Family Owner registriert sich zentral.
2. Core validiert Registrierung und Abonnement.
3. Tenant-Subscription, Resource Group, Storage, Tables, Functions,
   Directory und Subdomain werden provisioniert.
4. MVP-Anwendungen werden aktiviert.
5. Owner erhält Admin-Zugang.

### Tenant-Mitgliedschaft

1. Admin lädt ein Mitglied ein.
2. Das Mitglied erhält einen tenantlokalen Account.
3. Mitgliedschaft und Rolle werden angelegt.
4. Der persönliche FamilyTodos-Container wird angelegt.
5. Die App-Navigation wird für die Mitgliedschaft aufgebaut.

### Aufgabenbearbeitung

1. Member öffnet einen berechtigten Container.
2. Buckets werden in der tenantbezogenen Containeransicht geladen.
3. Task-Vorgänge prüfen Containerberechtigung.
4. Zuweisungen prüfen Container-Mitgliedschaft.
5. Änderungen werden auditiert und asynchron nachverarbeitet.

## MVP-Akzeptanzkriterien

### Tenant und Identität

- [ ] Family Owner kann einen neuen Tenant registrieren.
- [ ] Tenant-Ressourcen werden vollständig und reproduzierbar provisioniert.
- [ ] Family Member hat einen tenantlokalen Account.
- [ ] Member aus Tenant A erhält keinen impliziten Zugriff auf Tenant B.
- [ ] Tenant-Directory, Storage und Azure Functions sind tenantbezogen.
- [ ] Provisionierungsfehler werden statusgemäß erfasst und reconciliiert.

### MVP-Anwendungen

- [ ] Alle acht Core-Anwendungen sind installiert und aufrufbar.
- [ ] FamilyProfiles verwaltet tenantlokale Profile.
- [ ] FamilyGroups verwaltet Gruppen und Mitgliedschaften.
- [ ] FamilyFeed veröffentlicht berechtigte Beiträge.
- [ ] FamilyChat bietet private Gruppengespräche.
- [ ] FamilyCalendar verwaltet Termine und Einladungen.
- [ ] FamilyEvents verwaltet Familienereignisse.
- [ ] FamilyAlbums speichert Medien in tenantgebundenem Blob Storage.
- [ ] FamilyTodos implementiert Container, Buckets und Aufgaben.

### FamilyTodos

- [ ] Persönlicher Container wird automatisch erstellt.
- [ ] Persönliche Container sind für andere Member unsichtbar.
- [ ] Tenant-Admins erhalten keinen regulären Zugriff.
- [ ] Shared Container unterstützen Owner/Admin/Member/Reader.
- [ ] Buckets sind je Container frei konfigurierbar.
- [ ] Kanban-ähnliche Ansicht zeigt nur berechtigte Tasks.
- [ ] Aufgaben können mehreren berechtigten Assignees zugewiesen werden.
- [ ] Nicht-Member erhalten nur begrenzte Einladungsrechte.
- [ ] Aufgaben- und Containeraktivitäten werden auditiert.

### Sicherheit

- [ ] Keine permanenten Storage-Keys im React-Frontend.
- [ ] Alle API-Aufrufe sind tenantbezogen serverseitig autorisiert.
- [ ] Cross-Tenant-Negativtests bestehen.
- [ ] MFA für Administrationszugänge ist verfügbar.
- [ ] Auditdaten enthalten keine unnötigen privaten Task-/Chat-Inhalte.

### Betrieb

- [ ] Tenant-Export kann fachliche Daten in einem definierten Format exportieren.
- [ ] Account- und Tenant-Löschung folgen dokumentierten Lifecycle-Prozessen.
- [ ] Tenantbezogener Restore-Test ist durchgeführt.
- [ ] Kosten, Quoten und Ressourcennutzung sind pro Tenant sichtbar.
- [ ] Incident-Runbook ist vorhanden.

## MVP-Rollout

**Vorgeschlagen:**

1. Technische Basis
2. Identity und Tenant-Provisionierung
3. Plattformnavigation und Profile
4. Chat/Feed/Kalender/Events
5. Alben
6. FamilyTodos
7. Isolationstests und Recovery-Tests
8. Pilot-Tenant

Die Reihenfolge ist an technische Abhängigkeiten gebunden. Die detaillierte
Roadmap wird in `roadmap.md` beschrieben.

## MVP-Risiken

| Risiko | Auswirkung | Gegenmaßnahme |
| --- | --- | --- |
| Fehlendes Directory-Quota | Kein Tenant-Onboarding | Quotenprüfung und Provisionierungsgrenzen |
| Zu viele individuelle Azure-Ressourcen | Kosten-/Betriebsaufwand | Budgets, Reconciliation, Metriken |
| Azure Table Abfrage-/Integritätsgrenzen | unvollständige oder langsame Ansichten | Query-Profiltests und Denormalisierung |
| Zu breite Berechtigungen | Datenabfluss | Least Privilege, Resource Grants, Negativtests |
| Fehlerhafte Invitation | ungewollter Tenantzugriff | Einmal-Tokens, Ablauf, erneute Identitätsprüfung |
| Fehlender Restore-Nachweis | Datenverlust, Compliance-Risiko | Restore-Tests und dokumentierte Runbooks |

## Offene Entscheidungen

1. Finales B2C/Entra-B2C-Provisionierungsmodell und Directory-Limits.
2. Abonnement-/Billing-Mindestumfang für den MVP.
3. Exakte RPO/RTO-Ziele.
4. PWA-Zeitpunkt und Offlineumfang.
5. Finales Event-/Queue-Transportverfahren.
6. Produktionsregion und Datenresidenz.
7. Malware-Scanning für Medien und Anhänge.
8. Supportprozess für hochsensitive Daten.

## Abgrenzung

- Gesamtarchitektur: `../architecture/overview.md`
- Tenant-Topologie: `../architecture/multi-tenancy.md`
- Identität und Berechtigung: `../architecture/identity-and-access.md`
- Anwendungskatalog: `../applications/application-catalog.md`
- Sicherheitsarchitektur: `../architecture/security.md`

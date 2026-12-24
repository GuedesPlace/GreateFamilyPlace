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

## MVP-Ebenen

Das MVP ist bewusst in zwei fachlich und operativ getrennte Ebenen gegliedert.
Beide Ebenen gehören zum MVP, besitzen aber unterschiedliche Benutzer,
Aufgaben, Identitäten und Berechtigungsgrenzen.

```mermaid
flowchart LR
    OWNER[Family Owner / Plattform-Administrator] --> MGMT[Managementebene]
    MGMT --> CP[Control Plane]
    CP --> AZ[Azure Subscription / Resource Groups]
    CP --> ID[Identity Provisioning]
    CP --> DNS[Subdomain Management]

    MEMBER[Familienmitglied] --> CORE[Core-Applikationsebene]
    CORE --> APP[FamilyProfiles, Groups, Feed, Chat, Calendar, Events, Albums, Todos]
    CORE --> DATA[Tenant Azure Tables / Blobs]
```

### Managementebene

Die Managementebene verwaltet die Plattform- und Tenant-Infrastruktur.
Sie ist nicht selbst eine Familienapplikation und darf nicht implizit als
Fachzugriff auf Familieninhalte interpretiert werden.

**Bestätigt:**

- Tenant registrieren und provisionieren
- Tenant-Subdomain verwalten
- Family Owner registrieren
- Tenant-Administratoren verwalten
- Tenant-Mitglieder verwalten
- tenantlokale Member-Accounts bereitstellen
- MVP-Anwendungen aktivieren
- Export und Löschung auf Tenant-Ebene
- Abonnementbasis
- Kosten-, Quoten- und Ressourcenzustand anzeigen
- Audit für administrative und sicherheitsrelevante Vorgänge

**Vorgeschlagen:**

- zentraler Flow zur Provisionierung und Reconciliation
- Tenant-Status mit Requested, Provisioning, Active, Suspended,
  DeletionPending und Deleted
- zentrale Billing-Integration als Ersatz- oder Adaptervertrag
- separater Azure-Functions-Bereich für Provisionierung und Lifecycle
- kein regulärer fachlicher Zugriff durch Managementprozesse auf Familien-,
  Chat- oder privaten Todo-Daten

Die Managementebene besitzt insbesondere keine Berechtigung zur Bearbeitung
familienspezifischer Inhalte allein aufgrund ihrer administrativen Rolle.

#### Managementidentität

- Family Owner und Tenant-Administratoren nutzen die zentrale/global
  administrative Identität.
- Plattformadministratoren werden über getrennte Betreiberrechte geführt.
- Member-Accounts dienen nicht der Tenant-Provisionierung.
- Administrative Berechtigungen werden nicht an Family Members weitergegeben.

#### Verwaltung von Mitgliedschaften

Die Verwaltung einer Mitgliedschaft umfasst:

- Einladung oder Aktivierung eines Members
- Zuordnung der Tenant-Mitgliedschaft
- Zuordnung tenantbezogener Verwaltungsrollen
- Anlegen des persönlichen FamilyTodos-Containers
- Suspendierung oder Entfernung eines Accounts
- Export- oder Löschprozess

Die tatsächliche Nutzung der Core-Applikationen erfolgt nach der
Mitgliedschaftsprüfung getrennt in der Core-Applikationsebene.

### Core-Applikationsebene

Die Core-Applikationsebene enthält die nutzerorientierten Familienfunktionen.
Sie verwendet tenantlokale Mitglieder, Ressourcenberechtigungen und die
tenantbezogenen Datenhaltungskomponenten.

**Bestätigt:**

- FamilyProfiles
- FamilyGroups
- FamilyFeed
- FamilyChat
- FamilyCalendar
- FamilyEvents
- FamilyAlbums
- FamilyTodos

**Verantwortungsbereiche der Core-Applikationsebene:**

- fachliche Funktionen und Benutzeroberflächen
- Member- und Resource Grants für Inhalte
- tenantlokale Datenoperationen
- App-spezifische Azure Tables
- Medienreferenzen und Azure-Blob-Uploads
- App-spezifische Notifications und Events

Die Core-Applikationsebene verwaltet keine Azure-Subscriptions,
Tenant-Resource-Groups, Directory-Provisionierung oder Abrechnung. Diese
Funktionen gehören ausschließlich zur Managementebene.

### Identität

Die Identität ist nach den beiden MVP-Ebenen zugeordnet.

**Bestätigt für die Managementebene:**

- Nur Family Owner und Tenant-Administratoren besitzen zentrale/global
  administrative Accounts.
- Das MVP verwendet ein eigenes Azure AD B2C / Entra B2C Directory je Tenant.

**Bestätigt für die Core-Applikationsebene:**

- Familienmitglieder besitzen tenantlokale Accounts.
- Jede Person kann in mehreren Tenants unterschiedliche Accounts besitzen.
- Eine tenantlokale Mitgliedschaft berechtigt nicht zur Tenantverwaltung.

**Vorgeschlagen:**

- MFA für Owner und Tenant-Administratoren
- tenantbezogene Richtlinie für Member-MFA
- kurzlebige OIDC-Tokens
- serverseitige Prüfung von Issuer, Audience und Tenant-Mitgliedschaft

### Tenant-Infrastruktur der Managementebene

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

Die Tenant-Infrastruktur ist das Verwaltungsobjekt der Managementebene.
Storage Accounts, Azure Tables und Azure Functions werden durch die
Managementebene provisioniert und lifecycle-gesteuert. Die fachliche Nutzung
dieser Ressourcen erfolgt anschließend über die Core-Applikationsebene.

## MVP-Core-Applikationen

Die folgenden Anwendungen gehören vollständig zur
Core-Applikationsebene. Die Verwaltung ihrer Installation erfolgt durch die
Managementebene, ihre Nutzung durch berechtigte Familienmitglieder.

### FamilyProfiles

- Familienmitgliedsstammdaten
- Profil, Status und tenantlokale Rollenbezug
- keine automatische Synchronisierung persönlicher Daten zwischen Tenants

### FamilyGroups

- interne Gruppen innerhalb eines Tenants
- Mitglieder und Resource Grants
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
- Resource Grant statt öffentlicher Freigabe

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

- Managementrollen und Core-App-Rollen sind getrennt.
- Tenant-Administrationsrechte sind keine impliziten Fachrechte in Core-Anwendungen.
- Fachrechte in Core-Anwendungen sind keine administrativen Azure-Rechte.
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

Die Speicherung wird ebenfalls nach Management- und Core-Verantwortung
abgegrenzt.

### Managementdaten

**Vorgeschlagen:**

- Tenant-Lifecycle und Provisionierungszustand
- Subscription-, Resource-Group- und Storage-Bindings
- Directory-Bindings
- App-Installation und Lifecycle
- administrative Auditdaten

Diese Daten gehören zur Main Platform/Control Plane und nicht zu einer
familienorientierten Core-App.

### Core-App-Daten

**Bestätigt:**

- fachliche Daten bleiben in tenantbezogenen Core-Application-Tables
- Medien und Anhänge bleiben in tenantbezogenen Blob-Containern
- Core-Anwendungen erhalten keine Managementrechte außerhalb ihrer App-Rolle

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
- zentrale Management-Navigation für Tenant-Administration
- zentrale Tenant-Navigation für Core-Applikationen

Die Management-Navigation darf Core-Daten nicht automatisch anzeigen oder
auflisten. Die Core-Navigation darf keine Provisionierungs-, Azure- oder
Subscription-Funktionen außerhalb der ausdrücklichen Adminberechtigung
bereitstellen.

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

### Managementebenen-Use-Cases

#### Tenant-Onboarding

1. Family Owner registriert sich zentral.
2. Das Management-System validiert Registrierung und Abonnement.
3. Tenant-Subscription, Resource Group, Storage, Tables, Functions,
   Directory und Subdomain werden provisioniert.
4. MVP-Anwendungen werden aktiviert.
5. Owner erhält Admin-Zugang.

#### Tenant-Mitgliedschaft verwalten

1. Admin lädt ein Mitglied ein.
2. Das Mitglied erhält einen tenantlokalen Account.
3. Mitgliedschaft und Rolle werden angelegt.
4. Der persönliche FamilyTodos-Container wird angelegt.
5. Die App-Navigation wird für die Mitgliedschaft aufgebaut.

### Core-Applikations-Use-Cases

#### Aufgabenbearbeitung

1. Member öffnet einen berechtigten Container.
2. Buckets werden in der tenantbezogenen Containeransicht geladen.
3. Task-Vorgänge prüfen Containerberechtigung.
4. Zuweisungen prüfen Container-Mitgliedschaft.
5. Änderungen werden auditiert und asynchron nachverarbeitet.

## MVP-Akzeptanzkriterien

### Managementebene

- [ ] Family Owner kann einen neuen Tenant registrieren.
- [ ] Tenant-Ressourcen werden vollständig und reproduzierbar provisioniert.
- [ ] Provisionierungsfehler werden statusgemäß erfasst und reconciliiert.
- [ ] Tenant-Directory, Storage und Azure Functions sind tenantbezogen.
- [ ] Tenant-Administratoren können Mitgliedschaften und administrative Rollen verwalten.
- [ ] Tenant-Administratoren erhalten keine impliziten Leserechte auf private Core-Daten.
- [ ] Tenant-Export, Account-Löschung und Tenant-Löschung sind getrennt steuerbar.

### Identität

- [ ] Family Member hat einen tenantlokalen Account.
- [ ] Member aus Tenant A erhält keinen impliziten Zugriff auf Tenant B.
- [ ] Administrative und tenantlokale Accountarten bleiben technisch getrennt.

### Core-Applikationsebene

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

### Phase A: Managementebene

1. Technische Control-Plane-Basis
2. Tenant-Identity und Tenant-Provisionierung
3. Subscription-/Resource-Group-/Storage-Provisionierung
4. Tenant-Administration und Mitgliedschaftsverwaltung
5. App-Installation und Lifecycle

### Phase B: Core-Applikationsebene

1. Plattformnavigation und FamilyProfiles
2. FamilyGroups
3. Chat/Feed/Kalender/Events
4. FamilyAlbums
5. FamilyTodos

### Phase C: Querschnitt und Pilot

1. Isolationstests
2. Management-/Core-Berechtigungs-Negativtests
3. Recovery- und Restore-Tests
4. Pilot-Tenant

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

# Gesamtarchitektur

## Zweck und Status

Dieses Dokument beschreibt die Gesamtarchitektur von GreatFamilyPlace.
Es ergänzt die [Erstanalyse](../planning/initial-analysis.md) und legt
den Systemkontext, die Hauptkomponenten und die wichtigsten Vertrauensgrenzen
fest.

Der Status jedes Architekturpunkts ist wie folgt gekennzeichnet:

- **Bestätigt:** ausdrücklich durch den Auftrag oder durch bestätigte
  Vorgaben festgelegt.
- **Vorgeschlagen:** sinnvolle Ausgangslösung, die vor der Umsetzung bestätigt
  werden muss.
- **Offen:** noch zu entscheiden.

## Projektvision

GreatFamilyPlace ist eine private, familienzentrierte SaaS-Plattform. Jede
Familie bildet einen eigenständigen Tenant mit eigener Konfiguration,
Mitgliedschaft, Berechtigungen, Applikationen, Daten und Medien.

Die Plattform unterstützt Kommunikation, Organisation, Zusammenarbeit und die
langfristige Bewahrung von Familieninformationen. Sie muss sowohl kleine
Kernfamilien als auch größere, generationenübergreifende Familienumgebungen
unterstützen.

**Leitsatz:** _Your Family. Your Place. Your World._

## Architekturziele

Die Zielarchitektur verfolgt in dieser Priorisierung:

1. strikte Tenant- und Datenschutzgrenzen,
2. Schutz sensibler Familien- und Minderjährigendaten,
3. einfache, serverlose Betriebbarkeit,
4. klare Erweiterbarkeit um weitere Applikationen,
5. geringe Abhängigkeiten und reproduzierbare Provisionierung,
6. kontrollierten Zugriff durch externe Entwickler,
7. kostentransparente Tenant-Administration,
8. Exportierbarkeit und Löschung von Tenant-Daten,
9. wartbare Schnittstellen und Dokumentation.

Microservices, Docker und Kubernetes sind nicht Teil der Zielarchitektur.

## Systemkontext

```mermaid
C4Context
    title GreatFamilyPlace – Systemkontext

    Person(owner, "Family Owner", "Registriert und administriert einen Tenant")
    Person(admin, "Tenant-Administrator", "Verwaltet Mitglieder und Einstellungen")
    Person(member, "Familienmitglied", "Nutzt Anwendungen innerhalb eines Tenant-Accounts")
    Person(developer, "Externer Entwickler", "Entwickelt spätere Applications")

    System(main, "GreatFamilyPlace Main Platform", "Onboarding, Control Plane und zentrale Navigation")
    System(tenant, "Family Tenant", "Tenant-Account, Azure Functions und Tenant-Speicher")
    System(identity, "Identity Provider", "Globale Owner/Admin-Identität beziehungsweise tenantlokaler Zugang")
    System(billing, "Abrechnungsdienst", "Abonnement und Zahlung")
    System(storage, "Azure Storage", "Azure Tables und Azure Blob Storage")
    System(external, "Externe Dienste", "E-Mail, Push und zukünftige Integrationen")

    Rel(owner, main, "Registriert Familie und verwaltet Subscription")
    Rel(owner, tenant, "Administriert Tenant")
    Rel(admin, tenant, "Administriert Mitgliedschaften")
    Rel(member, tenant, "Nutzt tenantlokales Konto")
    Rel(main, identity, "Verwaltet globale oder tenantübergreifende Administration")
    Rel(tenant, identity, "Authentifiziert Benutzer")
    Rel(main, billing, "Verwaltet Abonnements")
    Rel(tenant, storage, "Liest und schreibt tenantgebundene Daten")
    Rel(main, external, "Versendet zentrale Benachrichtigungen")
    Rel(developer, main, "Registriert spätere Anwendungen")
```

Die Main Platform registriert nur Berechtigungen zur Einrichtung und
Administration von Family Tenants. Familienmitglieder werden nicht zwingend
über den zentralen Plattformkontext authentifiziert. Sie besitzen Accounts
innerhalb ihres jeweiligen Family Tenants.

## Drei Architekturebenen

### Ebene 1: GreatFamilyPlace Core

**Bestätigt:**

- Tenant-Onboarding und Tenant-Lebenszyklus
- Subdomain- und DNS-Verwaltung
- Verwaltung von Owner- und Admin-Zugängen
- Familienmitgliedschaften
- Plattform- und Tenant-Berechtigungen
- App-Registrierung und App-Konfiguration
- Benachrichtigungen
- Abonnement- und Billing-Integration
- Plattformadministration
- Auditierung und Sicherheitsdienste

Der Core enthält keine direkte Anwendungsberechtigung, die durch den Benutzer
oder durch eine Subdomain allein umgangen werden kann.

### Ebene 2: Family Tenant

**Bestätigt:**

Jeder Tenant besitzt eine eigene Azure Subscription und eine eigene
Tenant-Resource-Group.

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

Jeder Tenant verwaltet seine eigene Mitgliedschaft, Rollen, Einstellungen,
Applikationsinstallation, Dateien, Medien und Familiendaten.

### Ebene 3: Family Applications

**Bestätigt:**

Die MVP-Anwendungen bilden getrennte fachliche Module:

- FamilyProfiles
- FamilyGroups
- FamilyFeed
- FamilyChat
- FamilyCalendar
- FamilyEvents
- FamilyAlbums
- FamilyTodos

Jede Core-Anwendung besitzt im Tenant-Storage-Account eine eigene Azure Table.
Applikationen kommunizieren über kontrollierte APIs und spätere, explizite
Events mit dem Core. Sie greifen nicht direkt auf fremde Tables oder den
Storage Account eines anderen Tenants zu.

Für eine Applikation außerhalb des Core ist in der Zukunft eine zusätzliche
dedizierte Tenant-Resource-Group vorgesehen.

## Azure-Architektur

```mermaid
flowchart LR
    W[React Frontend] -->|HTTPS und OIDC| G[Platform Gateway]
    G --> CP[GreatFamilyPlace Control Plane]
    G --> AF[Tenant Azure Functions]

    CP --> CPD[Control-Plane-Storage oder Metadata]
    CP --> DNS[DNS und Subdomain-Verwaltung]
    CP --> ID[Identity Provider]

    AF --> ST[Tenant-Storage-Account]
    ST --> T1[FamilyProfiles Table]
    ST --> T2[FamilyGroups Table]
    ST --> T3[FamilyFeed Table]
    ST --> T4[FamilyChat Table]
    ST --> T5[FamilyCalendar Table]
    ST --> T6[FamilyEvents Table]
    ST --> T7[FamilyAlbums Table]
    ST --> T8[FamilyTodos Table]
    ST --> BL[Media Blob Container]

    AF --> EV[Queue Storage oder Service Bus]
    EV --> WR[Azure Function Background Processing]
    WR --> ST
```

## Identitätsmodell

**Bestätigt:**

- Nur Family Owner und Tenant-Administratoren erhalten einen zentralen/globalen
  Account zur Administration des Family Tenants.
- Familienmitglieder erhalten Accounts in ihrem jeweiligen Tenant.
- Für das MVP wird je Family Tenant ein eigenes Azure-AD-B2C-/Entra-B2C-Directory
  verwendet.
- Eine Person kann deshalb mehrere tenantlokale Accounts besitzen.
- Ein Account in einem Tenant darf keine Berechtigung in einem anderen Tenant
  ableiten.
- Die Mitgliedschaft in einem Tenant wird unabhängig von einer globalen
  Identität verwaltet.

**Vorgeschlagen:**

- Owner/Admin-Identitäten werden über einen zentralen, administrierten Identity
  Provider verwaltet.
- Tenantlokale Mitglieder werden innerhalb des zugehörigen Azure-AD-B2C-/Entra-B2C-Directory
  verwaltet.
- Der tenantlokale Zugriff wird mit OIDC und kurzlebigen Access Tokens geprüft.
- Der Tenant-Kontext wird aus der vertrauenswürdigen Session und dem
  zertifizierten Issuer aufgelöst und nicht nur aus der URL.

**Offen:**

- Azure-Quoten, Kosten und Directory-Grenzen je Tenant-Subscription
- Verknüpfung einer realen Person mit mehreren tenantlokalen Accounts
- Umfang von MFA und Passkeys für Mitglieder
- Mindestalter, Einwilligung und Vertretungsmodell für Minderjährige

## Speicherarchitektur

**Bestätigt:**

- Azure Tables sind die primäre Datenhaltung der Core-Anwendungen.
- Eine Azure Table wird je Core-Anwendung und Tenant geführt.
- Azure Blob Storage wird für Dateien und Medien verwendet.
- Jeder Tenant erhält einen eigenen Storage Account.
- Die Subdomain ist keine Speicher- oder Sicherheitsgrenze.
- Kein Frontend greift direkt auf Tables oder Blobs mit permanenten Credentials
  zu.

**Vorgeschlagen:**

- Azure Functions validieren Fachoperationen und Berechtigungen.
- Managed Identity wird für Resource-Zugriffe bevorzugt.
- SAS-Zugriffe werden kurzlebig und ressourcenbezogen vergeben.
- PartitionKeys und RowKeys werden applikationsspezifisch entworfen.
- Queue Storage oder Service Bus wird für nachgelagerte Verarbeitung verwendet.

**Offen:**

- Azure Tables sind für alle MVP-Entitäten geeignet, sofern Abfrageprofile
  und Datenvolumen geprüft wurden.
- Backup-, Export- und Wiederherstellungsverfahren müssen noch detailliert
  festgelegt werden.
- Die konkrete Nutzung von Queue Storage versus Service Bus bleibt offen.

## Bereitstellung eines Tenants

```mermaid
sequenceDiagram
    actor Owner
    participant CP as Control Plane
    participant Azure as Azure Management
    participant DNS as DNS
    participant Tenant as Tenant-Ressourcen

    Owner->>CP: Registriert neue Familie
    CP->>CP: Validiert Owner und Anlagenfreigabe
    CP->>Azure: Erstellt Subscription oder weist Tenant-Ressourcen zu
    CP->>Azure: Erstellt Tenant-Resource-Group
    CP->>Azure: Erstellt Storage Account und Core-Tables
    CP->>Azure: Erstellt Blob Container
    CP->>Azure: Erstellt Azure Functions
    CP->>DNS: Konfiguriert Tenant-Subdomain
    CP->>Tenant: Aktiviert MVP-Applikationen
    CP->>CP: Speichert Provisionierungszustand und Audit
    CP-->>Owner: Meldet erfolgreiche Bereitstellung
```

Die Provisionierung muss idempotent sein. Jeder Step wird persistiert und kann
wiederholt oder kompensiert werden. Eine fehlgeschlagene Bereitstellung darf
keinen teilweise nutzbaren Tenant hinterlassen.

Für die Provisionierung ist eine separate Reconciliation-Funktion vorzusehen,
die unvollständige oder fehlerhafte Tenants erkennt und kontrolliert beendet.

## Laufzeitkontext

Ein Nutzeraufruf durchläuft folgende Vertrauensschichten:

1. HTTPS-Frontend und OIDC-Authentifizierung
2. Auflösung des Tenant-Kontexts anhand vertrauenswürdiger Daten
3. Prüfung der tenantlokalen Mitgliedschaft
4. Prüfung der Anwendungs- und Ressourcenberechtigung
5. Prüfung auf Datenebene durch Storage-/Application-Isolation
6. Ausführung in der tenantgebundenen Azure Function
7. Schreibzugriff auf die für die App vorgesehene Tenant Table
8. Audit- und Telemetrieeintrag ohne unnötige personenbezogene Inhalte

Keine dieser Schichten darf als alleinige Sicherheitsgrenze angenommen werden.
Die serverseitige Autorisierung bleibt verbindlich.

## Applikationsarchitektur

Eigenentwickelte Core-Anwendungen sollen dieselben Plattformverträge verwenden
wie spätere externe Anwendungen, soweit dies sinnvoll ist.

Gemeinsame Verträge umfassen:

- Tenant-Kontext
- Identität und Mitgliedschaft
- Installation und Aktivierung einer App
- Berechtigung und Autorisierung
- API-Versionierung
- Events und Idempotenz
- Audit- und Correlation-ID
- Storage-Konventionen
- Löschung und Datenexport

Drittanbieter erhalten keine uneingeschränkten Azure-Ressourcenrechte,
Access Keys oder direkten Storage-Zugriff. Externe Apps kommunizieren über
kontrollierte APIs mit ausdrücklich freigegebenen Berechtigungen.

**Offen:**

- Zentraler API-Gateway- oder zugriffsorientierte Azure-API-Vertriebsmodell
- Umfang der zukünftigen SDK-, Manifest- und Marketplace-Unterstützung
- Integrationsform für Drittanbieter-Workloads

## Trust Boundaries

Die folgenden Grenzen sind sicherheitskritisch:

1. Internet zum Frontend und zur API
2. Frontend zur Tenant-Identität
3. Tenant zur Control Plane
4. Tenant zur Azure Subscription
5. Azure Function zu Azure Table
6. Azure Function zu Azure Blob
7. Core-App zu einer anderen Core-App
8. Tenant zu einem anderen Tenant
9. Eigene Applikation zu Drittanbieter-Applikation
10. Plattformadministration zu tenantlokalen privaten Daten

Cross-Tenant-Zugriffe sind grundsätzlich nicht zulässig. Eine
Tenant-Subscription, eine Resource Group oder eine Subdomain ersetzt nicht die
fachliche Autorisierung.

## Datenlebenszyklus

Die Architektur muss für jede Entität mindestens definieren:

- Eigentümer und Tenant
- Datenschutzklasse
- Lebenszyklusstatus
- Erstellungs- und Änderungszeitpunkt
- Löschsemantik
- Backup- und Restore-Grenzen
- Exportformat
- Aufbewahrungsfrist
- Auditpflicht

Besonders geschützt sind persönliche FamilyTodos-Container, Kinder- und
Minderjährigendaten, private Chats, Fotos, Beziehungen und
Finanzinformationen.

## Sicherheit auf hoher Ebene

**Bestätigt:**

- HTTPS/TLS für alle Zugänge
- MFA für geeignete Administrations- und Member-Zugänge
- Least Privilege
- Privacy by Design und Privacy by Default
- serverseitige Autorisierung
- tenantisolierte Ressourcen
- Auditierung sicherheitsrelevanter Vorgänge
- Verschlüsselung im Transport und gespeicherte Verschlüsselung
- sichere Einladungsprozesse
- Export und Löschung von Accounts und Tenants

**Vorgeschlagen:**

- Managed Identity statt langfristiger Storage Keys
- Versionierte Policies und zentral nachvollziehbare Autoritätsentscheidungen
- Tenant- und Applikationsattribute in Correlation-Daten
- Secrets ausschließlich über Azure Key Vault
- Redaction sensibler Informationen in Logs und Telemetrie
- regelmäßige Tenant-Isolationstests

## Betriebliche Risiken

| Risiko | Auswirkung | Gegenmaßnahme |
| --- | --- | --- |
| Fehlerhafte Tenant-Auflösung | Cross-Tenant-Zugriff | Tenant-Kontext aus vertrauenswürdigem OIDC-/Session-Kontext ableiten und serverseitig prüfen |
| Fehlgeschlagene Provisionierung | Nicht nutzbarer oder offener Tenant | Idempotente Steps, Statusmaschine, Reconciliation und Rollback |
| Pro-Tenant-Ressourcengrenzen | Azure-Quoten verhindern Wachstum | Quotenmonitoring, Kontingentplanung und Budgets pro Subscription |
| Azure-B2C-/Directory-Limits | Zu viele Tenant-Directories | Aktuelle Quoten prüfen und Identity-Modell oder Directory-Gruppierung bestätigen |
| Zu starke Storage-Nutzung | Kosten- und Leistungsprobleme | Partitionierung, Lifecycle, Monitoring und regelmäßige Datenklassifizierung |
| Denormalisierte Azure Tables | Inkorrekte oder veraltete Duplikate | Idempotente Schreiber, Versionierung und konsistente Update-Prozesse |
| Kein direkter Relational-Constraint-Schutz | Ungültige Zustände | Serverseitige invariantenprüfungen und Transaktions-/Kompensationslogik |
| Drittanbieter-Erweiterung | Unkontrollierte Datenzugriffe | Versionierte APIs, explizite Berechtigungen, kein direkter Storage-Zugriff |
| Fehlerhaftes Backup oder Export | Datenverlust beziehungsweise Compliance-Verstoß | Tenantbezogene Restore-Tests, Exporttests und dokumentierte Löschfristen |

## Dokumentationsbezug

Die Detailplanung erfolgt nach Freigabe dieses Übersichts-Dokuments in
nachfolgenden Dokumenten:

- Tenant-Architektur und Provisionierung
- Identität, Mitgliedschaft und Berechtigungen
- App-Platform und Extension-Modell
- Datenmodell
- Sicherheits- und Datenschutzarchitektur
- FamilyTodos-Spezifikation
- Anwendungskatalog
- MVP, Roadmap, ADRs und offene Fragen

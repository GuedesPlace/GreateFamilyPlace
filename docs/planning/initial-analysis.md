# Erstanalyse und Architekturvorschlag

## Status und Lesart

Dieses Dokument ist das Ergebnis der ersten Planungsphase. Es enthält noch
keinen produktiven Anwendungscode und ersetzt nicht die vollständige
Architekturdokumentation. Die dort vorgesehenen Detailentscheidungen bedürfen
nachgelagert einer expliziten Freigabe oder eines Architecture Decision Record
(ADR).

Die Anforderungen werden mit folgenden Statusangaben gekennzeichnet:

- **Bestätigt:** ausdrücklich in der Projektbeschreibung festgelegt.
- **Vorschlag:** begründeter Standard, der vor der Umsetzung bestätigt werden
  muss.
- **Offen:** fachlich oder technisch noch nicht ausreichend entschieden.

## 1. Strukturierte Anforderungsanalyse

### 1.1 Ziele und Produktgrenzen

| Status | Anforderung |
| --- | --- |
| Bestätigt | Private, familienzentrierte Multi-Tenant-SaaS-Plattform mit Kommunikation, Organisation, gemeinsamer Zusammenarbeit und Familienarchivierung. |
| Bestätigt | Familien sind Tenants mit eigener Konfiguration, Mitgliedschaft, Berechtigungen, Anwendungen, Daten, Medien und Branding. |
| Bestätigt | Strikte Isolation der Tenant-Daten und keine Übertragung persönlicher Informationen zwischen Tenants ohne ausdrückliche fachliche Grundlage. |
| Bestätigt | Die erste Version enthält FamilyProfiles, FamilyGroups, FamilyFeed, FamilyChat, FamilyCalendar, FamilyEvents, FamilyAlbums und FamilyTodos. |
| Bestätigt | Die Plattform muss die spätere Erweiterung um weitere eigene und externe Anwendungen unterstützen, ohne diesen Anwendungen direkten Datenbankzugriff zu erlauben. |
| Bestätigt | Responsive, mobile-first und barrierearme Weboberfläche mit konsistenter Navigation; eine PWA-Eignung ist zu bewerten. |
| Bestätigt | Schweizer Datenschutzrecht und potenziell die DSGVO sind bei der Verarbeitung zu berücksichtigen; eine rechtliche Prüfung bleibt erforderlich. |

### 1.2 Identität, Mitgliedschaft und Zugriff

- **Bestätigt:** Eine Person besitzt eine authentifizierte globale Identität;
  Mitgliedschaft und Berechtigungen werden jedoch je Tenant separat verwaltet.
- **Bestätigt:** Mehrere Mitgliedschaften derselben Identität müssen technisch
  möglich sein, ohne Profildaten automatisch zwischen Tenants zu teilen.
- **Bestätigt:** Mitgliedschaftstypen umfassen Kernfamilie, erweiterte Familie,
  Gäste, Kinder und Tenant-Administratoren. Familien können nicht auf eine
  traditionelle Struktur reduziert werden.
- **Vorschlag:** Rollen werden als tenantbezogene Bündel von Aktionen definiert
  und durch ressourcenbezogene Grants ergänzt. Mitgliedschaftstypen sind daher
  nicht direkt gleichbedeutend mit technischen Rollen.
- **Offen:** Mindestalter, Einwilligungsmodell, Aufbewahrungsfristen und
  Beteiligung gesetzlicher Vertretungen für Kinderkonten.

### 1.3 Fachliche Fähigkeiten

| Bereich | Zentrale Anforderungen | Primäre Risiken und Abhängigkeiten |
| --- | --- | --- |
| Core | Tenant-Lebenszyklus, Subdomains, Identität, Mitgliedschaften, Autorisierung, Anwendungen, Abonnement, Audit und Benachrichtigungen | Atomare Provisionierung, konsistente Tenant-Auflösung, sichere Abrechnungsintegration |
| Anwendungen | Acht MVP-Anwendungen mit gemeinsamen Plattformverträgen und isolierten fachlichen Modulen | Überschneidung von Events, Uploads, Berechtigungen und Suchfällen |
| FamilyTodos | Container, Aufgaben, Zuweisungen, Ansichten, Einladungen und Aktivitätsverlauf | Besonders geschützte persönliche Container, Einladungen ohne automatische Tenant-Rechte |
| Dateien und Medien | Fotos, Anhänge, Exports, Löschung und langfristige Aufbewahrung | Tenant-Präfixe allein reichen nicht; Metadaten, Keys und Signaturen müssen tenantgebunden sein |
| Kommunikation | Chat, Benachrichtigungen und Einladungen | Zustellung, Unwiderruflichkeit, Missbrauchsschutz, Datenschutz und Löschsemantik |

### 1.4 Qualitäts- und Sicherheitsanforderungen

**Bestätigt** sind unter anderem Tenant-Isolation, serverseitige
Autorisierung, TLS, Verschlüsselung at rest, MFA, Auditierung, Backup und
Wiederherstellung, Datenexport, Konto- und Tenant-Löschung, sichere
Einladungsprozesse sowie Schutz vor Cross-Tenant-Angriffen. Die Prinzipien
Privacy by Design, Privacy by Default, Least Privilege und Defense in Depth
gelten durchgängig.

**Vorschlag:** Sensible Zugriffspfade werden durch Policy-Tests,
tenantübergreifende Negativtests, Threat Modeling, Dependency Scanning,
regelmäßige Sicherheitsprüfungen und definierte RPO/RTO-Ziele abgesichert.
Produktivmetadaten müssen personenbezogene Inhalte aus Logs, Traces und
Fehlermeldungen fernhalten.

### 1.5 Wichtige Architekturabhängigkeiten und Risiken

1. **Tenant-Routing:** Hostname, Session und Datenbankroute müssen auf denselben
   Tenant aufgelöst werden.
2. **Datenisolation:** Applikations- und Datenbankzugriff dürfen niemals nur auf
   dem Client oder einer Subdomain beruhen.
3. **Identitätsgrenzen:** Eine globale Identität darf keine globale Autorisierung
   erzeugen.
4. **Berechtigungsmodell:** Plattformrollen, Containerrollen und Anwendungsrollen
   müssen kombinierbar und auditierbar sein.
5. **Medien:** Blob-Namen, Zugriffs-URLs und Verschlüsselungsschlüssel benötigen
   explizite Tenant-Bindung.
6. **Schema-Betrieb:** Separate Datenbanken pro Tenant vervielfachen Migrationen,
   Monitoring und Wiederherstellungsplanung.
7. **Löschen und Export:** Anwendungsdaten, Auditdaten, Backups, Blob-Objekte und
   Benachrichtigungssysteme benötigen abgestimmte Lebenszyklen.
8. **Erweiterungsplattform:** Zu frühe Auslegung für beliebigen Drittcode erhöht
   Komplexität; zu implizite Verträge verhindern spätere Erweiterbarkeit.
9. **Familienauthentifizierung:** Kinderkonten, Einladungen und Verwandtschaft
   sind nicht mit normalen B2C-Profilen gleichzusetzen.
10. **Betriebskosten:** Die Anzahl physisch separater Datenbanken kann je nach
    Hostingmodell und Tenant-Größe zum Kostentreiber werden.

## 2. Vorschlag für die übergeordnete Softwarearchitektur

### 2.1 Zielbild

**Vorschlag:** GreatFamilyPlace startet als modularer Monolith mit getrennten,
internen Fachmodulen, einer gemeinsamen Plattformlaufzeit und kontrollierten
API- sowie Event-Verträgen. Pro Familie wird grundsätzlich eine eigene
PostgreSQL-Datenbank verwendet. Eine kleine Core-/Control-Plane-Datenbank hält
nur plattformweite Metadaten, Tenant-Routing und Provisionierungszustände.
Operative Arbeitslasten wie E-Mail, Push, Medienverarbeitung und wiederkehrende
Aufgaben laufen über Background Jobs.

```mermaid
flowchart LR
    U[Web und PWA] -->|HTTPS, OIDC| E[Web Entry Point]
    E --> G[Platform Gateway]
    G --> A[GreatFamilyPlace Core]
    G --> M[Application Modules]

    A --> C[(Control Plane Database)]
    A --> R[(Redis / Job Queue)]
    M --> T[(Tenant Database je Familie)]
    M --> O[(Tenant-isolierter Object Storage)]
    A --> I[Managed Identity Provider]

    R --> W[Background Workers]
    W --> T
    W --> O

    X[Zukünftige externe Anwendungen] -. kontrollierte APIs .-> G
```

### 2.2 Architekturebenen

1. **GreatFamilyPlace Core:** Identität, Tenant-Lebenszyklus, Routing,
   Mitgliedschaft, Plattformrollen, App-Katalog, Billing, Audit, Benachrichtigung
   und Plattformadministration.
2. **Family Tenant:** Familienspezifische Mitglieder, Einstellungen, Inhalte,
   Berechtigungen, Anwendungen und Daten.
3. **Family Applications:** Fachmodule mit klaren Interfaces. Module dürfen sich
   nicht gegenseitig über interne Datenbankstrukturen aufrufen, sondern nur über
   definierte Plattformdienste und Events.

### 2.3 Multi-Tenancy

**Bestätigt als bevorzugte Ausgangsrichtung:** gemeinsame Infrastruktur mit
separater Datenbank pro Familien-Tenant.

| Strategie | Vorteile | Nachteile | Bewertung |
| --- | --- | --- | --- |
| Gemeinsame Datenbank mit `tenant_id` | Günstig, einfache Migrationen und Betriebswerkzeuge | Cross-Tenant-Risiko bei jeder Query; fehlerhafte RLS/Filterung wirkt weit | Nicht für den Start mit sensiblen Familieninformationen bevorzugt |
| Separate Datenbank pro Tenant | Starke logische Isolation, einfacherer Tenant-Export und gezielte Wiederherstellung | Mehr Migrationen, Verbindungen, Monitoring und Kapazitätsplanung | Bevorzugte Ausgangslösung |
| Hybrid | Kleine Tenants können konsolidiert, große oder besonders sensible isoliert werden | Höhere Routing- und Betriebs-Komplexität, mehrere Betriebsmodelle | Spätere Optimierung, nicht im MVP |

Separate Datenbanken sind keine vollständige Sicherheitsgarantie. Zusätzliche
Kontrollen sind erlaubt: Ein Tenant Resolver ermittelt den Tenant ausschließlich
aus vertrauenswürdigen Host-, Session- und Routingdaten; Datenbankverbindungen
werden mit den minimal erforderlichen Rechten aufgebaut; alle Requests und Jobs
führen den Tenant-Kontext mit; Quersystem-Zugriffe werden getestet und
protokolliert.

**Vorschlag:** Je Tenant wird zunächst eine PostgreSQL-Datenbank mit eigener
Credential beziehungsweise Datenbankrolle provisioniert. Bei struktureller
Tenant-Aggregation wird die Verzeichnisgrenze nicht aufgehoben: Tenant-Metadaten
bleiben in der Control Plane, Fach- und Auditinhalte in der Tenant-Datenbank.
Physische Datenbankinstanzen dürfen später nach Skalierungsbedarf konsolidiert
werden, sofern Isolation, Backup und Wiederherstellung verifizierbar bleiben.

### 2.4 API-first und Events

- **Vorschlag API-first:** Alle serverseitigen Fähigkeiten erhalten versionierte
  API-Verträge und explizite Berechtigungen.
- **Vorschlag Events:** Eine transaktionale Outbox publiziert Ereignisse für
  lose Kopplung, Benachrichtigungen und spätere Integrationen. Kritische
  Geschäftsoperationen bleiben synchron und müssen nicht auf Eventual
  Consistency warten.
- Events sind keine Umgehung des Berechtigungssystems. Payloads enthalten nur
  notwendige IDs und dürfen besonders private Inhalte nicht ungefiltert
  verbreiten.

### 2.5 FamilyTodos als Plattformreferenz

FamilyTodos nutzt einen wiederverwendbaren Platform Service für geschützte
Ressourcenräume, Mitgliedschaften, Rollen und Auditereignisse. Der Plattformkern
definiert die Mechanik, nicht die Bedeutung aller Anwendungsobjekte. Ein
`TodoContainer` kann somit als `Resource` in diesem System eingetragen werden,
während Aufgaben fachlich im FamilyTodos-Modul bleiben.

Persönliche Container sind beim Erzeugen eines Mitglieds atomar anzulegen und
unveröffentlichbar. Mitglieder, Administratoren und Plattformoperatoren erhalten
daraus keinen regulären Datenzugriff. Technische Ausnahmefälle benötigen ein
separat freizugebendes, stark auditiertes Betriebsverfahren; reguläre
Tenant-Administrationsrechte sind dafür nicht ausreichend.

Nicht-Container-Mitglieder können nie allein über eine Aufgaben-ID auf die
Aufgabe zugreifen. Einer Zuweisung geht deshalb entweder eine Containerladung
mit Annahme voraus oder sie wird als ausstehende Einladung gespeichert. Eine
Person außerhalb des Tenants erhält vor der Containeraufnahme nur eine
zeitbegrenzte Einladung; die Annahme bestätigt Identität, Tenant-Mitgliedschaft
im minimal notwendigen Umfang und Containerberechtigung. Tenantweite Rechte
entstehen dadurch nicht automatisch.

## 3. Zehn wichtigste offene Architekturentscheidungen

1. **Tenant-Datenbanktopologie:** Welche Provider- und Instanzstrategie ermöglicht
   zu vertretbaren Kosten pro-Tenant-Datenbanken, und ab welcher Tenant-Größe
   werden dedizierte Instanzen erforderlich?
2. **Identity Provider:** Welche Managed-Lösung wird für OIDC, MFA,
   Passkeys/Wiederherstellung, Kinderkonten und multi-tenant Memberships gewählt?
3. **Berechtigungsmodell:** Bleiben Plattformrollen, App-Rollen und Resource
   Grants im gemeinsamen Core, und welches Standardformat wird für Policies
   festgelegt?
4. **Persönliche Container und Support:** Welche technisch abgesicherten
   Betriebsfälle dürfen auf private Container zugreifen, und wie werden
   genehmigungspflichtiger Supportzugriff und Nachweise gestaltet?
5. **Externe Apps:** Werden Drittanbieter als remote OAuth/OIDC-Anwendungen,
   sandboxed Workloads oder ausschließlich über erlaubte APIs integriert?
6. **Datenresidenz und Hosting:** Welche Regionen, Vertragsverarbeitung und
   Subprozessoren erfüllen die Anforderungen aus Schweizer DSG und DSGVO?
7. **Lösch- und Aufbewahrungsmodell:** Welche Fristen gelten für aktive Daten,
   Auditdaten, Backups, Exports, Chat, Medien und Daten von Minderjährigen?
8. **Echtzeitkommunikation:** Welche Anforderungen an FamilyChat bestimmen die
   Wahl zwischen Managed WebSockets, SignalR-/Hub-Infrastruktur oder späterer
   Messaging-Spezialisierung?
9. **Speicher- und Schlüsselstrategie:** Welche Tenant-Trennung und
   Schlüsselrotation gelten für Object Storage, Datenbank- und Backup-
   Verschlüsselung?
10. **MVP-Betriebsziele:** Welche Verfügbarkeits-, Recovery-, Support-,
    Skalierungs- und Budgetziele müssen die Architektur nachweislich erfüllen?

## 4. Technologieevaluation und Empfehlung

### 4.1 Bewertung

| Bereich | Kandidaten | Vorteil | Nachteil | Empfehlung |
| --- | --- | --- | --- | --- |
| Frontend | React + TypeScript; Next.js | Breites Ökosystem, gute Test- und PWA-Werkzeuge, SSR/Frontend-Schutz | Next.js ergänzt Build-, Rendering- und Hosting-Komplexität | Next.js mit TypeScript als UI-Laufzeit; PWA nach MVP-Validierung |
| Backend | ASP.NET Core; Node.js; NestJS | ASP.NET: ausgereifte Typisierung, Sicherheit, Performance und Background Hosting. NestJS/Node: einheitliche TypeScript-Sprache | ASP.NET erfordert C#-Know-how; NestJS benötigt zusätzliche Framework-Disziplin | ASP.NET Core als modularer Monolith mit klaren internen Modulgrenzen |
| Datenbank | PostgreSQL; Managed SQL Server | PostgreSQL: RLS, JSONB, breite Cloud-Verfügbarkeit, Migrationseignung. SQL Server: starkes .NET-Ökosystem | SQL Server kann bei Scale und Datenbanktrennung teurer sein | Managed PostgreSQL |
| Identität | Managed OIDC/OAuth 2.0 Provider; eigenes Identity-System | OIDC reduziert Passwort-, MFA- und Recovery-Risiken; eigenes System maximiert Kontrolle | Anbieterbindung beziehungsweise erheblicher Betriebs- und Compliance-Aufwand | Managed Provider mit OIDC, MFA und Passkey-Unterstützung |
| Laufzeit | Container; serverless; klassische VMs | Container sind portabel und für Web + Worker geeignet; serverless reduziert kleinen Betrieb | Kubernetes ist früh überdimensioniert; Serverless kann Tenant-Jobs und Datenzugriff erschweren | Docker auf einer verwalteten Container-Plattform; Kubernetes erst bei Bedarf |
| Daten/Jobs | Redis; relationale Outbox/Job-Queue; Object Storage | Redis beschleunigt Cache und Jobs; Object Storage passt zu Medien; eine DB-Outbox sichert Events | Redis ist kein dauerhafter Datenspeicher und vergrößert Betriebsfläche | Object Storage; Redis nur mit klar definiertem Fachnutzen; persistente Outbox |

### 4.2 Empfohlener Ausgangs-Stack

**Vorschlag, nicht beschlossene Entscheidung:**

- Frontend: **Next.js, React und TypeScript**
- Backend: **ASP.NET Core, C# und ein modularer Monolith**
- Plattformverträge: **versionierte REST APIs**, OpenAPI und
  CloudEvents-kompatible interne Events mit transaktionaler Outbox
- Datenhaltung: **Managed PostgreSQL**, separate Tenant-Datenbanken und
  migrationsfähige Control Plane
- Medien: **S3-kompatibler Object Storage** mit tenantgebundenen Objekten und
  kurzlebigen Zugriffstoken
- Authentifizierung: **Managed OIDC Provider** mit OAuth 2.0, MFA und Passkeys;
  tenantbezogene Memberships verbleiben in GreatFamilyPlace
- Betrieb: **Docker**, verwaltete Container Runtime, verwaltete Datenbanken,
  Background Workers sowie Redis nur bei nachgewiesenem Bedarf
- Beobachtbarkeit und Sicherheit: strukturierte Logdaten ohne sensible Inhalte,
  Correlation- und Tenant-IDs, Metrics, Traces, SAST, Dependency Scanning und
  automatisierte Policy-Tests

Diese Auswahl priorisiert Sicherheits- und Betriebsreife gegenüber einer frühen
Microservice-Aufteilung. Microservices werden nur vorgeschlagen, wenn ein Modul
eigenständige Skalierung, Isolation oder Organisationsgrenzen nachweist.

## 5. Vorschlag für die Dokumentationsstruktur

Nach Freigabe werden die folgenden Dokumente jeweils mit Entscheidungen,
Alternativen, Sicherheitsgrenzen, Diagrammen und offenen Punkten ausgearbeitet:

```text
README.md
docs/
├── architecture/
│   ├── overview.md
│   ├── multi-tenancy.md
│   ├── identity-and-access.md
│   ├── application-platform.md
│   ├── data-model.md
│   └── security.md
├── applications/
│   ├── familytodos.md
│   └── application-catalog.md
└── planning/
    ├── initial-analysis.md
    ├── mvp.md
    ├── roadmap.md
    ├── decisions.md
    └── open-questions.md
```

### Dokumentationsauftrag

| Dokument | Zweck |
| --- | --- |
| `overview.md` | Systemkontext, Container-/Komponentensicht, Laufzeit- und Trust Boundaries |
| `multi-tenancy.md` | Vergleich der Isolationsstrategien, Provisionierung, Migrationen, Backup und Disaster Recovery |
| `identity-and-access.md` | Identitäten, Memberships, Rollen, Policies, Einladungen und Kinderkonten |
| `application-platform.md` | Modulverträge, App-Manifeste, Events, APIs, Lebenszyklus und Drittanbietergrenzen |
| `data-model.md` | Konzeptuelle Entitäten, Eigentümerschaften, Tenant-Grenzen und Löschbeziehungen |
| `security.md` | Threat Model, Datenschutz, Schlüssel, Audit, sichere Medien, Incident Response und Compliance |
| `familytodos.md` | Use Cases, Berechtigungen, Einladungs- und Zuweisungsflüsse, Datenmodell und API-Skizze |
| `application-catalog.md` | MVP- und zukünftige Anwendungen, Verantwortlichkeiten und Abhängigkeiten |
| `mvp.md` | In-/Out-of-Scope, Akzeptanzkriterien und Schnitt für die erste nutzbare Version |
| `roadmap.md` | Abhängige Phasen, Qualitäts-Gates und technische Vorarbeiten |
| `decisions.md` | ADR-Register und Status aller wesentlichen Architekturentscheidungen |
| `open-questions.md` | Entscheidungseigner, Auswirkungen, Vorschläge und Fristen |

## Freigabepunkt

Vor Erstellung der vollständigen Architekturdokumentation sind mindestens die
zehn Entscheidungen aus Abschnitt 3 sowie der vorgeschlagene Stack zu
priorisieren. Insbesondere müssen Identity Provider, Datenbanktopologie,
Datenresidenz, Kinderkonten und Löschkonzept fachlich beziehungsweise rechtlich
geklärt werden.

Bis zur Freigabe werden weder produktiver Anwendungscode noch verbindliche ADRs
erstellt.

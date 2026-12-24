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
| Bestätigt | Core-Workloads werden als Azure Functions umgesetzt; Core-Datenhaltung erfolgt über Azure Tables plus Media-Blob-Container in tenantbezogenen Azure-Storage-Ressourcen. |
| Bestätigt | Die erste Version enthält FamilyProfiles, FamilyGroups, FamilyFeed, FamilyChat, FamilyCalendar, FamilyEvents, FamilyAlbums und FamilyTodos. |
| Bestätigt | Die Plattform muss die spätere Erweiterung um weitere eigene und externe Anwendungen unterstützen, ohne diesen Anwendungen direkten Datenbankzugriff zu erlauben. |
| Bestätigt | Responsive, mobile-first und barrierearme Weboberfläche mit konsistenter Navigation; eine PWA-Eignung ist zu bewerten. |
| Bestätigt | Schweizer Datenschutzrecht und potenziell die DSGVO sind bei der Verarbeitung zu berücksichtigen; eine rechtliche Prüfung bleibt erforderlich. |
| Bestätigt | Docker und Kubernetes werden für die Zielarchitektur ausgeschlossen. |

### 1.2 Identität, Mitgliedschaft und Zugriff

- **Bestätigt:** Nur Family Owner und Tenant-Administratoren besitzen einen
  zentralen/globalen Account für die Administration ihres Family Tenants.
- **Bestätigt:** Familienmitglieder besitzen tenant-lokale Accounts innerhalb
  des jeweiligen Family Tenants. Eine Person kann dadurch mehrere separate
  Accounts über verschiedene Tenants hinweg haben.
- **Bestätigt:** Für das MVP wird je Family Tenant ein eigenes
  Azure-AD-B2C-/Entra-B2C-Directory verwendet.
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
3. **Identitätsgrenzen:** Zentrale Owner/Admin-Identitäten und tenant-lokale
   Member-Identitäten dürfen keine tenantübergreifende Autorisierung erzeugen.
4. **Berechtigungsmodell:** Plattformrollen, Containerrollen und Anwendungsrollen
   müssen kombinierbar und auditierbar sein.
5. **Medien:** Blob-Namen, Zugriffs-URLs und Verschlüsselungsschlüssel benötigen
   explizite Tenant-Bindung.
6. **Table-Betrieb:** Viele tabellenspezifische Schemas pro Tenant benötigen
   strikte Namenskonventionen, Provisionierungsautomatisierung und
   Konsistenzprüfungen.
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

**Bestätigt:** GreatFamilyPlace nutzt für Core-Workloads Azure Functions und
Azure Storage. Pro Familie wird eine eigene Tenant-Subscription mit
tenantbezogener Resource Group vorgesehen. Innerhalb dieser Resource Group
werden ein Tenant-Storage-Account mit applikationsspezifischen Azure Tables
sowie ein Media-Blob-Container betrieben.

**Vorschlag:** Eine zentrale Control Plane verwaltet Tenant-Onboarding,
Subdomains, Provisionierungszustand, App-Aktivierung und Audit-Protokollierung.
Operative Arbeitslasten wie E-Mail, Erinnerungen, Medienverarbeitung und
wiederkehrende Aufgaben laufen über serverlose Background-Flows.

```mermaid
flowchart LR
    U[Web und PWA] -->|HTTPS, OIDC| G[Platform Gateway]
    G --> C[GreatFamilyPlace Core Control Plane]
    G --> F[Azure Functions pro Tenant]

    C --> I[Managed Identity Provider]
    C --> D[DNS und Tenant-Provisionierung]

    F --> SA[Tenant Storage Account]
    SA --> TP[FamilyProfiles Table]
    SA --> TG[FamilyGroups Table]
    SA --> TF[FamilyFeed Table]
    SA --> TC[FamilyChat Table]
    SA --> TCA[FamilyCalendar Table]
    SA --> TE[FamilyEvents Table]
    SA --> TAL[FamilyAlbums Table]
    SA --> TT[FamilyTodos Table]
    SA --> MB[Media Blob Container]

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

**Bestätigt:** Die Tenant-Bereitstellung erfolgt mit folgender Struktur:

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
    └── Media-Blob-Container
```

Diese Struktur gilt für Storage, Azure Tables und Azure Functions der
Core-Anwendungen.

**Bestätigt für die Zukunftsarchitektur:** Für Applikationen außerhalb des Core
wird pro Tenant eine dedizierte zusätzliche Resource Group vorgesehen.

**Vorschlag für Sicherheitsgrenzen:** Ein Tenant Resolver ermittelt den Tenant
ausschließlich aus vertrauenswürdigen Host-, Session- und Routingdaten.
Functions dürfen Tabellenzugriffe nur mit expliziter Tenant- und
Anwendungsbindung ausführen. Direkter Clientzugriff auf Tabellen bleibt
ausgeschlossen.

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

1. **Tenant-Storage-Topologie:** Wann reicht ein Storage-Account pro Tenant aus
   und ab welcher Größe oder Compliance-Stufe wird eine weitere physische
   Aufteilung innerhalb des Tenants erforderlich?
2. **Identity-Directory-Betrieb:** Wie werden Azure-AD-B2C-/Entra-B2C-Quoten,
   Kosten, MFA, Passkeys, Wiederherstellung und die Löschung tenantlokaler
   Directories in jeder Tenant-Subscription kontrolliert?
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
   Schlüsselrotation gelten für Azure Tables, Blob Storage und Backup-
   Verschlüsselung?
10. **MVP-Betriebsziele:** Welche Verfügbarkeits-, Recovery-, Support-,
    Skalierungs- und Budgetziele müssen die Architektur nachweislich erfüllen?

## 4. Technologieevaluation und Empfehlung

### 4.1 Bewertung

| Bereich | Kandidaten | Vorteil | Nachteil | Empfehlung |
| --- | --- | --- | --- | --- |
| Frontend | React + TypeScript; Next.js | Breites Ökosystem, gute Test- und PWA-Werkzeuge, SSR/Frontend-Schutz | Next.js ergänzt Build-, Rendering- und Hosting-Komplexität | Next.js mit TypeScript als UI-Laufzeit; PWA nach MVP-Validierung |
| Backend | Azure Functions; ASP.NET Core; NestJS | Azure Functions: serverless Betrieb, gute Azure-Integration, passt zu Tenant-Ressourcengruppen. ASP.NET/NestJS eignen sich für Control-Plane-Dienste | Functions erfordern klare Event- und Zustandsgrenzen; Cold-Start- und Observability-Disziplin nötig | Azure Functions für Core-Anwendungslogik plus schlanke Control Plane |
| Datenhaltung | Azure Tables; PostgreSQL; Azure SQL | Azure Tables: kosteneffizient, elastisch, tabellenweise pro App isolierbar | Kein Join-/Constraint-Modell; höhere Verantwortung im Anwendungsdesign | Azure Tables als bestätigte Core-Datenhaltung |
| Identität | Managed OIDC/OAuth 2.0 Provider; eigenes Identity-System | OIDC reduziert Passwort-, MFA- und Recovery-Risiken; eigenes System maximiert Kontrolle | Anbieterbindung beziehungsweise erheblicher Betriebs- und Compliance-Aufwand | Managed Provider mit OIDC, MFA und Passkey-Unterstützung |
| Laufzeit | Serverless; klassische VMs | Serverless reduziert Betriebsaufwand und passt zum Tenant-Modell | Höhere Anforderungen an Idempotenz, Retry-Strategien und Quotenmanagement | Serverless ohne Docker/Kubernetes |
| Daten/Jobs | Queue Storage/Service Bus; Redis; Object Storage | Queue-gestützte Verarbeitung passt zu Functions und entkoppelten Prozessen | Queue-Design braucht robuste Fehler- und Duplikatbehandlung | Queue-basierte Background-Verarbeitung plus Blob Storage |

### 4.2 Empfohlener Ausgangs-Stack

**Vorschlag, nicht beschlossene Entscheidung:**

- Frontend: **Next.js, React und TypeScript**
- Backend: **Azure Functions** für Core-Anwendungslogik und eine schlanke
  Control Plane für Provisionierung und Tenant-Verwaltung
- Plattformverträge: **versionierte REST APIs**, OpenAPI und
  CloudEvents-kompatible interne Events mit idempotenter Verarbeitung
- Datenhaltung: **Azure Tables** je Tenant-Storage-Account und je Anwendung
- Medien: **Azure Blob Storage** mit tenantgebundenen Objekten und kurzlebigen
  Zugriffstoken
- Authentifizierung: **Managed OIDC Provider** mit OAuth 2.0, MFA und Passkeys;
  tenantbezogene Memberships verbleiben in GreatFamilyPlace
- Betrieb: **Serverless auf Azure ohne Docker und ohne Kubernetes**,
  tenantbezogene Resource Groups und automatisierte Provisionierung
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
priorisieren. Insbesondere müssen Identity Provider, Storage-Topologie,
Datenresidenz, Kinderkonten und Löschkonzept fachlich beziehungsweise rechtlich
geklärt werden.

Bis zur Freigabe werden weder produktiver Anwendungscode noch verbindliche ADRs
erstellt.

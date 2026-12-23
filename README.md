# GreatFamilyPlace

> Your Family. Your Place. Your World.

GreatFamilyPlace wird eine private, familienzentrierte Multi-Tenant-SaaS-Plattform
für Kommunikation, Organisation, Zusammenarbeit und die langfristige Bewahrung
von Familieninformationen. Jede Familie erhält eine eigene, strikt isolierte
digitale Umgebung.

## Projektstatus

Das Projekt befindet sich in der Planungsphase. Die aktuelle Dokumentation ist
eine erste Architektur- und Entscheidungsgrundlage; es wurde noch kein
produktiver Anwendungscode erstellt.

## Bestätigte Architekturprinzipien

- Jede Familie ist ein eigenständiger Tenant.
- Tenant-Isolation ist eine serverseitige Sicherheitsgrenze; eine Subdomain
  allein ist nicht ausreichend.
- Datenschutz, insbesondere der Schutz von Kindern, hat Vorrang.
- Plattform- und Anwendungsfunktionen werden modular statt als eng gekoppeltes
  System geplant.
- Berechtigungen werden nach Least Privilege serverseitig und, wo möglich,
  zusätzlich auf Datenbankebene durchgesetzt.
- Eigene und spätere Drittanbieter-Applikationen nutzen kontrollierte,
  explizite Plattformverträge.
- Die erste Architektur bleibt als modularer Monolith bewusst einfacher als
  eine Microservice-Landschaft.

## Geplante Applikationen

### Erste Version

FamilyProfiles, FamilyGroups, FamilyFeed, FamilyChat, FamilyCalendar,
FamilyEvents, FamilyAlbums und FamilyTodos.

### Spätere Phasen

FamilyTree, FamilyMemories, FamilyChronicle, FamilyDocuments, FamilyRecipes,
FamilyHelp, FamilyFinances, FamilyArchive und FamilyPolls.

## Dokumentation

Die [strukturierte Erstanalyse](docs/planning/initial-analysis.md) enthält die
Anforderungsanalyse, die vorgeschlagene Gesamtarchitektur, die wichtigsten
offenen Architekturentscheidungen, eine Technologieempfehlung und den Plan für
die vollständige Dokumentation.

Nach Freigabe dieser Grundlage sind folgende Dokumente vorgesehen:

### Architektur

- [`docs/architecture/overview.md`](docs/architecture/overview.md)
- [`docs/architecture/multi-tenancy.md`](docs/architecture/multi-tenancy.md)
- [`docs/architecture/identity-and-access.md`](docs/architecture/identity-and-access.md)
- [`docs/architecture/application-platform.md`](docs/architecture/application-platform.md)
- [`docs/architecture/data-model.md`](docs/architecture/data-model.md)
- [`docs/architecture/security.md`](docs/architecture/security.md)

### Applikationen

- [`docs/applications/familytodos.md`](docs/applications/familytodos.md)
- [`docs/applications/application-catalog.md`](docs/applications/application-catalog.md)

### Planung

- [`docs/planning/mvp.md`](docs/planning/mvp.md)
- [`docs/planning/roadmap.md`](docs/planning/roadmap.md)
- [`docs/planning/decisions.md`](docs/planning/decisions.md)
- [`docs/planning/open-questions.md`](docs/planning/open-questions.md)

Die darin aufgeführten Dateien werden erst nach Freigabe der Erstanalyse
ausgearbeitet.

# Anwendungskatalog

## Zweck und Status

Dieses Dokument gibt einen strukturierten Überblick über alle
GreatFamilyPlace-Anwendungen:

- initialer Umfang (MVP)
- spätere Ausbauanwendungen
- Verantwortungsbereiche und Datenklassen
- Integrations- und Betriebsaspekte

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Katalogprinzipien

1. Jede Anwendung ist tenantgebunden.
2. Anwendungen nutzen Plattformverträge statt direkter Fremdtabellenzugriffe.
3. Berechtigungen sind explizit und serverseitig durchgesetzt.
4. App-Daten bleiben im Tenant-Eigentum.
5. Erweiterungen dürfen Core-Sicherheitsgrenzen nicht umgehen.

## Initiale Anwendungen (MVP)

**Bestätigt:**

1. FamilyProfiles
2. FamilyGroups
3. FamilyFeed
4. FamilyChat
5. FamilyCalendar
6. FamilyEvents
7. FamilyAlbums
8. FamilyTodos

### Übersicht MVP

| Anwendung | Hauptzweck | Primäre Daten | Schutzklasse (Tendenz) | Abhängigkeiten |
| --- | --- | --- | --- | --- |
| FamilyProfiles | Familienmitglieder und Profile | Profilstammdaten, Rollennahe Metadaten | Confidential | Identity, Membership, Audit |
| FamilyGroups | Gruppenbildung innerhalb des Tenants | Gruppen, Gruppenmitgliedschaften | Internal/Confidential | Membership, Authorization |
| FamilyFeed | Familienaktivitäten und Updates | Feed-Posts, Reaktionen, Referenzereignisse | Confidential | Membership, Events, Moderation |
| FamilyChat | Private und gruppenbezogene Kommunikation | Threads, Nachrichten, Teilnehmer | Highly Sensitive | Membership, Notifications, Retention |
| FamilyCalendar | Terminplanung | Kalender, Termine, Einladungen | Confidential | Membership, Notifications |
| FamilyEvents | Familienereignisse | Ereignisse, Teilnehmer, Planungsdaten | Confidential | Membership, Calendar, Notifications |
| FamilyAlbums | Medienorganisation | Alben, Medienreferenzen, Freigaben | Confidential/Highly Sensitive | Blob Storage, Grants, Export |
| FamilyTodos | Containerbasierte Aufgabenverwaltung inkl. Buckets | Container, Buckets, Tasks, Kommentare, Anhänge | Highly Sensitive | Grants, Membership, Notifications |

## Geplante Ausbauanwendungen

**Bestätigt als spätere Phasen:**

- FamilyTree
- FamilyMemories
- FamilyChronicle
- FamilyDocuments
- FamilyRecipes
- FamilyHelp
- FamilyFinances
- FamilyArchive
- FamilyPolls
- FamilyPasswords

### Überblick geplante Anwendungen

| Anwendung | Zweck | Sicherheitsfokus | Hinweis |
| --- | --- | --- | --- |
| FamilyTree | Darstellung familiärer Beziehungen | Kinderdaten, Verwandtschaftsmodell | Hohe Datenschutzanforderung |
| FamilyMemories | Sammlung persönlicher Erinnerungen | Medien und private Inhalte | Retention und Löschregeln wichtig |
| FamilyChronicle | Zeitliche Familienchronik | Langfristige Historisierung | Export- und Archivfähigkeit nötig |
| FamilyDocuments | Dokumentverwaltung | Zugriffskontrolle auf Dateien | Strenge Ressourcengrants |
| FamilyRecipes | Gemeinsame Rezeptsammlung | Geringerer Schutzbedarf | gute Einstiegserweiterung |
| FamilyHelp | Unterstützungs- und Hilfskoordination | potenziell sensible Gesundheitsbezüge | restriktive Sichtbarkeit |
| FamilyFinances | Familienbezogene Finanzthemen | hochsensitive Finanzdaten | sehr hohe Sicherheits- und Auditpflicht |
| FamilyArchive | Langzeitarchiv | Unveränderbarkeit und Aufbewahrung | Governance- und Compliance-lastig |
| FamilyPolls | Abstimmungen innerhalb der Familie | Manipulationsschutz, Nachvollziehbarkeit | Integritätsfokus |
| FamilyPasswords | Passwörter die innerhalb der Familie geteitl werden | NeedToKnow, Admin hidden | Integritätsfokus |


## Anwendungstypen

### Core-Anwendungen

**Bestätigt:**

- MVP-Anwendungen sind Core-Anwendungen.
- Betrieb über Azure Functions und tenantbezogene Azure Tables.
- Medienbezogene Anwendungen nutzen zusätzlich Azure Blob Storage.

### Non-Core-Anwendungen

**Bestätigt für später:**

- Non-Core-Anwendungen werden pro Tenant in einer dedizierten Resource Group
  betrieben.
- Non-Core-Anwendungen nutzen dieselben Plattformverträge.

## Einheitliche Plattformintegration

Jede Anwendung integriert folgende Querschnittsthemen:

- Tenant-Kontext
- Identität und Membership
- Rollen und Resource Grants
- Audit und Correlation
- Datenklassifikation und Lebenszyklus
- Export und Löschung
- Benachrichtigungen
- API-Versionierung

## Rollen- und Berechtigungsbezug

Anwendungen sollen nicht auf globale Rechte vertrauen. Zugriffe werden in jeder
App mit tenantlokaler Membership und ressourcenbezogenen Grants geprüft.

Besonders schützenswerte Apps (z. B. FamilyChat, FamilyAlbums, FamilyTodos,
FamilyFinances) benötigen zusätzliche Prüfungen bei:

- Sichtbarkeit
- Sharing
- Export
- Retention
- Supportausnahmen

## Betriebs- und Datenhaltungsmuster

**Bestätigt:**

- Eine Azure Table je Core-App und Tenant.
- Tenantbezogene Blob-Speicherung für Medien und Anhänge.
- Keine direkten Datenzugriffe durch externe Apps.

**Vorgeschlagen:**

- Eventbasierte Entkopplung für Benachrichtigungen und Aktivitäten.
- Idempotente Verarbeitung bei wiederholten Commands und Events.
- App-spezifische Projektionen für performante Ansichten.

## Datenklassifikation auf Anwendungsebene

Grobe Zielklassifikation:

- **Internal:** strukturelle Metadaten (z. B. einfache Gruppendefinitionen)
- **Confidential:** Standard-Familieninhalte (z. B. Profile, Kalender, Events)
- **Highly Sensitive:** private Kommunikation, persönliche Container,
  kindbezogene und finanzbezogene Informationen

Die finale Klassifikation erfolgt pro Entität in der jeweiligen Spezifikation.

## Priorisierung für Umsetzungsphasen

### Phase 1 (MVP-Kern)

- FamilyProfiles
- FamilyGroups
- FamilyFeed
- FamilyChat
- FamilyCalendar
- FamilyEvents
- FamilyAlbums
- FamilyTodos

### Phase 2 (erste Erweiterungen)

**Vorgeschlagen:**

- FamilyPolls
- FamilyRecipes
- FamilyDocuments
- FamilyPasswords

### Phase 3 (sensible und komplexe Domänen)

**Vorgeschlagen:**

- FamilyTree
- FamilyMemories
- FamilyChronicle
- FamilyHelp
- FamilyFinances
- FamilyArchive

## Qualitäts- und Sicherheitsanforderungen je App

Mindestanforderungen für jede Anwendung:

1. serverseitige Autorisierung
2. tenantbezogene Isolation
3. auditierbare sicherheitsrelevante Aktionen
4. dokumentierte Lösch- und Exportpfade
5. keine ungeregelte Weitergabe von Token oder Berechtigungen
6. Fehlerausgaben ohne sensible Inhalte

## Offene Entscheidungen

1. Finale Reihenfolge der Ausbauanwendungen nach Nutzerfeedback.
2. Genaue Scope-Definition je Anwendung im MVP.
3. Freigabekriterien für den Eintritt in Phase 2 und 3.
4. App-spezifische SLO-Ziele (z. B. Chat vs. Archive).
5. Detaillierte Datenklassifikation pro Entität in allen Ausbauapps.
6. Governance für spätere Drittanbieter-Apps pro Anwendungsklasse.

## Abgrenzung

- Detaillierte FamilyTodos-Spezifikation: `familytodos.md`
- Plattformverträge und App-Lebenszyklus: `../architecture/application-platform.md`
- Sicherheitsrahmen: `../architecture/security.md`
- Entitätsmodell: `../architecture/data-model.md`

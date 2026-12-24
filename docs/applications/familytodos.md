# FamilyTodos

## Zweck und Status

FamilyTodos ist die containerbasierte Aufgabenverwaltung von GreatFamilyPlace
und eine obligatorische Applikation der ersten Version.

Das Dokument spezifiziert den fachlichen und technischen Rahmen für:

- persönliche und gemeinsame Container
- Aufgaben und ihre Eigenschaften
- Rollen und Berechtigungen
- Einladungen und Zuweisungen
- Aufgabenansichten
- Azure-Funktionen und Datenhaltung
- Aktivität, Erinnerungen und spätere Erweiterungen

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Ziele

FamilyTodos ermöglicht Familienmitgliedern:

- persönliche Aufgaben ohne Sichtbarkeit für andere Familienmitglieder
- gemeinsame Organisation in eigenen Bereichen
- Aufgaben mehreren Personen zuzuweisen
- Termine, Checklisten, Kommentare und Anhänge zu verwalten
- Aufgaben aus mehreren berechtigten Containern zentral zusammenzuführen

## Begriffe

| Begriff | Bedeutung |
| --- | --- |
| Container | Geschützter Arbeitsbereich, dem jede Aufgabe zugeordnet ist |
| Personal Container | Automatisch angelegter, besonders geschützter Container eines Mitglieds |
| Shared Container | Gemeinsamer, eigentümergeführter Container |
| Task | Eine Aufgabe innerhalb genau eines Containers |
| Bucket | Frei definierbare Spalte beziehungsweise Workflow-Stufe innerhalb eines Containers |
| Grant | Ressourcenbezogene Berechtigung für einen Container |
| Assignee | Berechtigter Nutzer, dem eine Aufgabe zugewiesen ist |

## Bestätigter Umfang

- Jeder Task gehört genau einem Container.
- Für jedes Familienmitglied wird ein persönlicher Container erstellt.
- Gemeinsame Container können berechtigt erstellt und verwaltet werden.
- Aufgaben können mehrere Assignees haben.
- Aufgaben können in frei definierbaren Buckets eines Containers organisiert werden.
- Containerberechtigungen gelten unabhängig.
- Aufgabenvergabe darf Containerberechtigungen nicht umgehen.
- Container-Hierarchien gehören nicht zum MVP.

## Nicht-Ziele des MVP

- verschachtelte Container
- beliebige Projektmanagement-Funktionen
- öffentliche Aufgaben- oder Containerlinks
- Sprint-, Portfolio- oder resourcebasierte Projektverwaltung
- direkte Tenant-Datenbankzugriffe von externen Anwendungen

## Architektur

```mermaid
flowchart LR
    UI[React Client in Azure Static Website] --> GW[Platform Gateway als Azure Function]
    GW --> FT[FamilyTodos Azure Functions]
    FT --> AUTH[Identity und Authorization]
    FT --> TAB[FamilyTodos Azure Table]
    FT --> BLOB[Attachment Blob Container]
    FT --> QUEUE[Reminder Queue]
    QUEUE --> BG[Reminder Azure Function]
    BG --> NOTIFY[Notification Contract]
```

**Bestätigt:**

- FamilyTodos nutzt Azure Functions im Tenant-Ressourcenkontext.
- FamilyTodos besitzt eine eigene Azure Table im Tenant Storage Account.
- Anhänge werden im tenantbezogenen Azure Blob Storage geführt.
- Das React-Frontend erhält keine permanenten Storage-Zugriffsschlüssel.

## Container-Modell

```mermaid
flowchart TB
    FT[FamilyTodos]
    FT --> P1[Personal Container: Christian]
    FT --> P2[Personal Container: Mitglied A]
    FT --> P3[Personal Container: Mitglied B]
    FT --> S1[Familienorganisation]
    FT --> S2[Familienferien]
    FT --> S3[Familientreffen]
```

### Persönlicher Container

**Bestätigt:**

- automatische Erstellung für jedes Familienmitglied
- Zugriff ausschließlich durch den Eigentümer
- unsichtbar für andere Familienmitglieder
- kein regulärer Zugriff durch Tenant-Administratoren
- keine versehentliche öffentliche Freigabe
- Backend- und Datenbankschutz

**Vorgeschlagen:**

- Der Container trägt `containerType = Personal`.
- Der Sichtbarkeitsstatus ist technisch unveränderbar `private_locked`.
- Keine API zum Hinzufügen weiterer Mitglieder oder zur Rollenvergabe.
- Systemjobs dürfen nur notwendige technische Metadaten verarbeiten, nicht
  Aufgabeninhalte regulär lesen.
- Löschung oder Export wird über einen expliziten, auditierten Owner-Flow
  vorgenommen.

### Gemeinsamer Container

Jeder berechtigte Benutzer der Kernfamilie darf Shared Container erstellen.

Konzeptionelle Attribute:

- `containerId`
- `tenantId`
- `containerType`
- `name`
- `description`
- `ownerMembershipId`
- `createdAt`
- `updatedAt`
- `visibility`
- `status`

Der Owner kann ausgewählte Tenant-Mitglieder einladen.

## Container-Hierarchie

**Bestätigt:** Das MVP unterstützt nur eigenständige Container ohne Verschachtelung.

**Vorgeschlagen für spätere Erweiterbarkeit:**

- optionales `parentContainerId` mit aktuell erzwungenem `null`
- spätere Vererbungsregeln dürfen nicht rückwirkend existierende Privatgrenzen
  verändern
- eine Migration von flacher zu hierarchischer Struktur erfolgt nur über eine
  bestätigte Architekturentscheidung

## Containerrollen

| Rolle | Container verwalten | Mitglieder verwalten | Aufgaben verwalten | Aufgaben lesen |
| --- | --- | --- | --- | --- |
| Owner | Ja | Ja | Ja | Ja |
| Administrator | Teilweise | Ja | Ja | Ja |
| Member | Nein | Nein | Nach Policy | Ja |
| Reader | Nein | Nein | Nein | Ja |

Jede Mitgliedschaft gilt nur für genau einen Container.

## Bucket-Modell

**Bestätigt:** FamilyTodos enthält in der ersten Version ein
Kanban-ähnliches Bucket-Modell innerhalb jedes Containers.

Jeder Container besitzt eine eigene, frei definierbare Bucket-Liste.
Beispiele sind Vorschläge und keine fest vorgegebenen Namen:

- Zu erledigen
- In Bearbeitung
- Erledigt
- Warteliste
- Einkaufsplanung
- Ferienvorbereitung

Der Nutzer darf Buckets innerhalb eines Containers:

- erstellen
- umbenennen
- sortieren
- verschieben
- löschen
- als Workflow-Stufen verwenden

Die Buckets sind Teil des Containers. Ihre Namen, Reihenfolge und Anzahl werden
nicht über verschiedene Container oder Tenants hinweg vorausgesetzt.

### Bucket-Datenmodell

Konzeptionelle Attribute:

- `bucketId`
- `tenantId`
- `containerId`
- `name`
- `description`
- `sortOrder`
- `color`
- `createdAt`
- `updatedAt`
- `status`

**Vorgeschlagen:**

- Buckets sind keine zusätzlichen Berechtigungsbereiche.
- Die Berechtigung ergibt sich weiterhin aus dem übergeordneten Container.
- Ein Bucket darf keine Aufgaben außerhalb seines Containers enthalten.
- Ein Task besitzt genau eine aktuelle `bucketId`.
- Ein Task darf nicht ohne Bucket existieren; ein unbenannter Standard-Bucket
  kann als technischer Eingangsbucket dienen.
- Das Löschen eines Buckets erfordert eine Zielbestimmung für vorhandene Tasks
  oder einen bestätigten Löschvorgang.
- Die Bucket-Reihenfolge wird serverseitig validiert und gespeichert.

### Bucket-Berechtigungen

**Vorgeschlagen:**

| Rolle | Buckets erstellen/ändern/löschen | Tasks verschieben |
| --- | --- | --- |
| Owner | Ja | Ja |
| Administrator | Ja | Ja |
| Member | Nein | Ja, wenn Aufgabenverwaltung erlaubt |
| Reader | Nein | Nein |

Das Verschieben einer Aufgabe ist keine Umgehung der Aufgabenberechtigung:
Der Benutzer benötigt weiterhin eine gültige Aktion zum Bearbeiten des Tasks
oder die ausdrückliche Berechtigung durch den Container.

### Bucket und Aufgabenstatus

Bucket und globaler Aufgabenstatus sind getrennt zu verstehen:

- Der Bucket beschreibt die aktuelle Workflow-Gruppe.
- Der Aufgabenstatus beschreibt den fachlichen Lebenszyklus.

Das Verschieben eines Tasks in einen Bucket darf den Status nicht automatisch
ändern, sofern dafür keine ausdrückliche Container-Regel konfiguriert wurde.
Standardmäßig ist deshalb die Statusänderung unabhängig vom Bucket.

**Vorgeschlagen:** Eine spätere Regel- oder Automatisierungsfunktion darf
Buckettypen mit Statusänderungen verknüpfen. Diese Funktion gehört nicht zum
MVP.

## Aufgabenmodell

Konzeptionelle Attribute:

- `taskId`
- `tenantId`
- `containerId`
- `bucketId`
- `title`
- `description`
- `status`
- `priority`
- `dueAt`
- `createdByMembershipId`
- `createdAt`
- `updatedAt`
- `completedAt`
- `assigneeRefs`
- `attachmentRefs`
- `recurrenceRule`
- `schemaVersion`

### Aufgabenstatus

**Vorgeschlagen:**

- `Open`
- `InProgress`
- `Blocked`
- `Done`
- `Cancelled`
- `Archived`

Statusänderungen werden im Aktivitätsverlauf festgehalten.

### Priorität

**Vorgeschlagen:**

- `Low`
- `Normal`
- `High`
- `Critical`

Die Farb- und UI-Darstellung darf nicht das einzige Erkennungsmerkmal sein.

## Task-Funktionen

**Bestätigt:**

- Kommentare
- Anhänge
- Checklisten
- wiederkehrende Aufgaben
- Erinnerungen
- Aktivitätsverlauf
- mehrere zugewiesene Benutzer

**Vorgeschlagen:**

- Kommentare werden als unveränderliche Aktivität oder eindeutig versioniert
  gespeichert.
- Anhänge referenzieren Blob-Objekte; Daten werden nicht direkt in Azure Tables
  eingebettet.
- Wiederkehrende Aufgaben verwenden Vorlagen und erzeugen Instanzen über
  idempotente Worker.
- Erinnerungen werden über Queue-basierten Background Processing zugestellt.

## Berechtigungsprüfung

Bei jedem Task-Vorgang werden in dieser Reihenfolge geprüft:

1. Authentifizierung
2. Tenant-Kontext
3. aktive Tenant-Mitgliedschaft
4. Container-Mitgliedschaft
5. erforderliche Containerrolle/Aktion
6. Ressourcenzustand
7. Datenschutzklasse

Eine gültige Task-ID ersetzt keine Berechtigungsprüfung.

## Aufgabenansichten

**Bestätigt:**

- Meine Aufgaben
- Meine persönlichen Aufgaben
- Von mir zugewiesene Aufgaben
- Aufgaben nach Container
- Aufgaben nach Bucket
- Kanban-/Bucket-Ansicht je Container
- Anstehende Aufgaben
- Überfällige Aufgaben
- Erledigte Aufgaben

### Kanban-/Bucket-Ansicht

Die kanban-ähnliche Ansicht zeigt innerhalb eines Containers die konfigurierten
Buckets in ihrer gespeicherten Reihenfolge. Jeder Bucket enthält ausschließlich
Tasks, auf die der Benutzer eine gültige Leseberechtigung besitzt.

Die Ansicht darf keine privaten Tasks oder Tasks aus nicht berechtigten
Containern laden. Beim Verschieben eines Tasks prüft die API:

1. Berechtigung zum Bearbeiten des Tasks
2. Zugehörigkeit von Source- und Ziel-Bucket zum selben Container
3. Gültigkeit des Ziel-Buckets
4. Optimistic Concurrency zur Vermeidung verlorener Updates

Die Reihenfolge der Tasks innerhalb eines Buckets wird über eine
eindeutige Positions-/Sortierreihenfolge verwaltet.

### Meine Aufgaben

Diese Ansicht aggregiert nur Aufgaben aus Containern, für die der Nutzer
eine gültige Berechtigung besitzt.

Aggregation darf keine private Daten aus nicht sichtbaren Containern laden oder
aus Filtern ableiten.

### Azure-Table-Abfrageprinzip

**Vorgeschlagen:**

- Containeransicht: Partitionierung nach Container.
- Bucket-Ansicht: Bucket-Zugehörigkeit und Sortierposition als Teil der Container-Projektion.
- Meine Aufgaben: separate, autorisierte Zuweisungsprojektion nach Mitglied.
- Überfällig/Anstehend: sekundäre, denormalisierte Projektion nach Assignee und
  Due Date.
- Erledigte Aufgaben: Statusprojektion mit archivbezogener Retention.

Denormalisierte Sichten dürfen nicht als Berechtigungsquelle verwendet werden.

## Aufgaben erstellen und bearbeiten

**Vorgeschlagen:**

1. API validiert Eingabe.
2. Tenant und Container werden aufgelöst.
3. Aktuelle Containerrolle wird geprüft.
4. Zuweisungsziele werden gegen Container-Mitgliedschaften geprüft.
5. Task wird in der `FamilyTodos`-Table geschrieben.
6. Aktivitäts-Event wird erstellt.
7. Benachrichtigungen werden asynchron verarbeitet.

## Aufgaben zuweisen

### Vorhandenes Container-Mitglied

- Assignee wird gegen aktive Container-Mitgliedschaft geprüft.
- Nur berechtigte Assigner-Rollen dürfen zuweisen.
- Mehrere Assignees sind möglich.

### Person ist noch kein Container-Mitglied

1. Einladender Nutzer prüft, dass er Rollen vergeben darf.
2. Eine Container-Einladung wird erstellt.
3. Die Aufgabe wird optional als „pending invitation“ markiert.
4. Eingeladene Person nimmt Container-Rolle an.
5. `TodoTaskAssignee` wird erst danach aktiv.

### Person ist kein Tenant-Mitglied

1. Container-Einladung wird erstellt.
2. Die Person authentifiziert sich im Tenant-B2C-/Entra-Directory oder erstellt
   einen tenantlokalen Account.
3. Nur eine begrenzte Tenant-Mitgliedschaft für die Ressource wird erzeugt.
4. Die Person nimmt die Containerrolle ausdrücklich an.
5. Erst dann wird eine Aufgabenzuweisung aktiv.

Die Einladung erzeugt keine vollständigen Rechte im Tenant.

## Anhänge

**Vorgeschlagen:**

- Blob-Upload erfolgt über kurzlebige, zweckgebundene URLs.
- Task und AttachmentRef werden separat geprüft.
- Dateityp und Dateigröße werden serverseitig validiert.
- Malware-Scanning wird vor Freigabe vorgesehen.
- Löschung des Blobs folgt Task-/Container-Löschregeln.

## Wiederkehrende Aufgaben

**Vorgeschlagen:**

- Wiederholung wird als Recurrence Rule gespeichert.
- Jede Instanz besitzt eigene ID und eigenen Status.
- Serielle Generierung verhindert doppelte Tasks.
- Änderungen wirken entweder auf eine Instanz oder einen ausgewählten
  Serienbereich; das Verhalten ist explizit anzuzeigen.

## Erinnerungen

**Vorgeschlagen:**

- Reminder wird als Queue-Nachricht geplant.
- Ausführung ist idempotent.
- Reminders werden nur für Nutzer mit aktuell gültiger Berechtigung gesendet.
- Berechtigungsentzug verhindert weitere Reminder-Inhalte.

## Aktivitätsverlauf

Auditierbare Aktivitäten:

- Container erstellt/geändert
- Bucket erstellt/umbenannt/verschoben/gelöscht
- Task in einen anderen Bucket verschoben
- Mitglied eingeladen/hinzugefügt/entfernt
- Rolle geändert
- Task erstellt/zugewiesen/geändert/erledigt/archiviert
- Kommentar/Anhang/Checklist hinzugefügt
- Recurrence geändert
- Reminder ausgeführt

Aktivitäten dürfen keine unnötigen persönlichen Inhalte duplizieren.

## Datenschutz und Sicherheit

**Bestätigt:**

- persönliche Container sind besonders geschützte private Bereiche
- Tenant-Administratoren erhalten keinen regulären Zugriff
- serverseitige und datenseitige Prüfung
- keine öffentliche Freigabe persönlicher Container
- Aufgabensichtbarkeit ausschließlich nach gültigem Zugriff

**Vorgeschlagen:**

- `Personal`-Daten werden mit `Highly Sensitive` klassifiziert.
- Operator-Support benötigt einen separaten, genehmigungs- und auditpflichtigen
  Ausnahmeprozess.
- Such- und Aggregat-Indices enthalten keine privaten Task-Inhalte.
- Datenexport einer persönlichen Sicht ist zuerst Owner-gesteuert.

## Fehler- und Konfliktverhalten

- `403` bei authentifizierter, aber nicht berechtigter Anforderung.
- Ressourcenexistenz darf bei nicht berechtigtem Zugriff nicht offengelegt
  werden.
- Azure Table ETags werden für konfliktbehaftete Änderungen genutzt.
- Verlorene Updates werden durch Optimistic Concurrency verhindert.
- Wiederholte Commands sind idempotent.

## Akzeptanzkriterien für MVP

- [ ] Personal Container wird beim Aktivieren einer Mitgliedschaft angelegt.
- [ ] Admins können Personal Container nicht regulär sehen oder bearbeiten.
- [ ] Personal Container kann nicht geteilt oder umgewandelt werden.
- [ ] Shared Container kann mit Owner/Admin/Member/Reader verwaltet werden.
- [ ] Jeder Container besitzt frei definierbare Buckets.
- [ ] Owner und Administrator können Buckets erstellen, umbenennen, sortieren und löschen.
- [ ] Members können Tasks nur innerhalb gültiger Editierberechtigungen verschieben.
- [ ] Eine Kanban-/Bucket-Ansicht zeigt ausschließlich berechtigte Tasks.
- [ ] Ein Task gehört zu genau einem Bucket innerhalb seines Containers.
- [ ] Das Verschieben eines Tasks ändert den Taskstatus nur über eine explizite Regel.
- [ ] Alle Tasks gehören genau einem Container.
- [ ] Task-Zuweisung erfordert gültige Containerberechtigung oder Einladung.
- [ ] Ansichten zeigen nur berechtigte Tasks.
- [ ] Kommentare, Anhänge, Checklist und Aktivitätsverlauf funktionieren.
- [ ] Wiederholung und Reminder sind idempotent.
- [ ] Cross-Tenant-Negativtests sind erfolgreich.

## Offene Entscheidungen

1. Endgültige Azure-Table-Partitionierung nach realen Query-Profilen.
2. Standard-Bucket je Container und Verhalten beim Löschen eines Buckets.
3. Erlaubte Task- und Attachment-Größen.
4. Detaillierte Status-Übergänge.
5. Verhalten beim Verlassen eines Shared Containers.
6. Reminder-Kanal und Zustellgrenzen.
7. Lösch- und Retentionfristen für Tasks und Anhänge.
8. Serverseitige Malware-Scanning-Lösung.
9. Support-Ausnahmeprozess für persönliche Container.

## Abgrenzung

Das Berechtigungsmodell wird in `../architecture/identity-and-access.md`
vertieft. Azure Table Entitäten sind in `../architecture/data-model.md`
beschrieben.

# Datenmodell

## Zweck und Status

Dieses Dokument beschreibt das konzeptionelle Datenmodell von
GreatFamilyPlace, die Beziehungen zwischen Entitäten und die
Tenant-Isolationsgrenzen.

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Modellierungsprinzipien

1. Jede fachliche Entität gehört genau einem Tenant.
2. Cross-Tenant-Referenzen in Fachdaten sind nicht zulässig.
3. Ownership und Berechtigungen sind getrennt modelliert.
4. Mitgliedschaftstypen sind nicht gleich technische Rollen.
5. Private Daten werden als eigene Schutzklasse geführt.
6. Jede Entität hat Lebenszyklus- und Auditattribute.
7. Löschung, Export und Restore sind pro Entität definierbar.
8. Das Modell bleibt mit Azure Tables umsetzbar.

## Tenant-Grenzen

**Bestätigt:**

- Jeder Family Tenant besitzt eine eigene Subscription, Resource Group und
  tenantbezogene Storage-Ressourcen.
- Für das MVP wird je Tenant ein eigenes Azure-AD-B2C-/Entra-B2C-Directory
  verwendet.
- Familienmitglieder haben tenantlokale Accounts.
- Nur Family Owner/Tenant-Admins haben einen zentralen/globalen Plattformzugang.

**Datenmodell-Folge:**

- Jede fachliche Entität enthält `tenantId`.
- Tenantübergreifende Fremdschlüssel werden nicht verwendet.
- Ein Datenexport oder Restore wird tenantweise betrachtet.

## Entitätsdomänen

Das Modell ist in folgende Domänen getrennt:

1. **Control Plane**
2. **Identity & Membership**
3. **Application Registry & Installation**
4. **Family Domain**
5. **Communication & Notification**
6. **FamilyTodos**
7. **Security, Audit & Governance**

## Gesamtübersicht der Kernentitäten

```mermaid
erDiagram
    TENANT ||--o{ TENANT_MEMBERSHIP : hat
    TENANT ||--o{ APP_INSTALLATION : besitzt
    TENANT ||--o{ AUDIT_EVENT : erzeugt

    MEMBER_IDENTITY ||--o{ TENANT_MEMBERSHIP : verwendet
    TENANT_MEMBERSHIP ||--o{ MEMBERSHIP_ROLE : enthaelt
    ROLE ||--o{ MEMBERSHIP_ROLE : wird_zugewiesen

    APP_DEFINITION ||--o{ APP_VERSION : hat
    APP_VERSION ||--o{ APP_INSTALLATION : installiert

    TENANT_MEMBERSHIP ||--o{ TODO_CONTAINER : besitzt
    TODO_CONTAINER ||--o{ TODO_CONTAINER_MEMBER : enthaelt
    TENANT_MEMBERSHIP ||--o{ TODO_CONTAINER_MEMBER : ist
    TODO_CONTAINER ||--o{ TODO_BUCKET : enthaelt
    TODO_BUCKET ||--o{ TODO_TASK : beinhaltet
    TODO_CONTAINER ||--o{ TODO_TASK : beinhaltet
    TODO_TASK ||--o{ TODO_TASK_ASSIGNEE : hat
    TENANT_MEMBERSHIP ||--o{ TODO_TASK_ASSIGNEE : ist

    TODO_TASK ||--o{ TODO_COMMENT : hat
    TODO_TASK ||--o{ TODO_CHECKLIST_ITEM : hat
    TODO_TASK ||--o{ TODO_ACTIVITY_EVENT : erzeugt

    RESOURCE_GRANT }o--|| RESOURCE_REF : zielt_auf
    TENANT_MEMBERSHIP ||--o{ RESOURCE_GRANT : erhaelt
```

## Control Plane

### Entitäten

- `Tenant`
- `TenantSubscriptionBinding`
- `TenantResourceGroupBinding`
- `TenantStorageBinding`
- `TenantDirectoryBinding`
- `TenantLifecycleEvent`
- `TenantProvisioningStep`

### Zweck

Control-Plane-Entitäten halten nur Steuer- und Betriebsdaten, keine privaten
Familieninhalte.

### Mindestattribute (konzeptionell)

- `tenantId`
- `status`
- `createdAt`, `updatedAt`
- `createdBy`
- `subscriptionId`, `resourceGroupName`
- `directoryId`
- `provisioningState`

## Identity & Membership

### Entitäten

- `MemberIdentity` (tenantlokale Identität)
- `TenantMembership`
- `MembershipRole`
- `Role`
- `IdentityLink` (optionale Plattform-Verknüpfung mehrerer Accounts)

### Wichtige Regeln

**Bestätigt:**

- Mitgliedschaften sind tenantlokal.
- Dieselbe Person kann in mehreren Tenants unterschiedliche Accounts haben.
- Ohne Mitgliedschaft kein Tenant-Zugriff.

**Vorgeschlagen:**

- `MemberIdentity` enthält nur tenantrelevante Daten.
- `IdentityLink` darf nur in der Main Platform geführt werden.
- Tenant-Admins sehen keine globale Account-Korrelation.

### Zustände von `TenantMembership`

- `Invited`
- `Active`
- `Suspended`
- `Removed`

## Application Registry & Installation

### Entitäten

- `AppDefinition`
- `AppVersion`
- `AppManifest`
- `AppInstallation`
- `AppPermissionRequest`
- `AppPermissionGrant`

### Regeln

- Installation erfolgt pro Tenant und App-Version.
- Permission-Erweiterungen benötigen explizite Zustimmung.
- Deinstallation trennt Feature-Disable und Datentreatment.

## Family Domain (allgemein)

Konzeptionelle Entitäten für den MVP-Rahmen:

- `FamilyProfile`
- `FamilyGroup`
- `FeedPost`
- `ChatThread`
- `CalendarEntry`
- `FamilyEvent`
- `Album`
- `MediaAsset`

Jede dieser Entitäten:

- ist tenantgebunden,
- hat Ownership,
- besitzt Berechtigungsbezug (direkt oder indirekt),
- ist export- und löschbar nach Lifecycle-Regeln.

## FamilyTodos-Domäne

## Entitäten

- `TodoContainer`
- `TodoContainerMember`
- `TodoBucket`
- `TodoTask`
- `TodoTaskAssignee`
- `TodoComment`
- `TodoChecklistItem`
- `TodoAttachmentRef`
- `TodoReminder`
- `TodoRecurrenceRule`
- `TodoActivityEvent`
- `TodoInvitation`

## ER-Modell FamilyTodos

```mermaid
erDiagram
    TODO_CONTAINER ||--o{ TODO_CONTAINER_MEMBER : enthaelt
    TODO_CONTAINER ||--o{ TODO_BUCKET : enthaelt
    TODO_BUCKET ||--o{ TODO_TASK : beinhaltet
    TODO_CONTAINER ||--o{ TODO_TASK : beinhaltet
    TODO_TASK ||--o{ TODO_TASK_ASSIGNEE : hat
    TODO_TASK ||--o{ TODO_COMMENT : hat
    TODO_TASK ||--o{ TODO_CHECKLIST_ITEM : hat
    TODO_TASK ||--o{ TODO_ATTACHMENT_REF : hat
    TODO_TASK ||--o{ TODO_REMINDER : besitzt
    TODO_TASK ||--o{ TODO_ACTIVITY_EVENT : erzeugt
    TODO_TASK ||--o| TODO_RECURRENCE_RULE : optional
```

### Container-Typen

**Bestätigt:**

- `Personal` (automatisch pro Familienmitglied)
- `Shared` (durch berechtigte Nutzer erstellt)

### Bucket-Modell

**Bestätigt:** Jeder Container besitzt frei definierbare Buckets.

Konzeptionelle Attribute von `TodoBucket`:

- `bucketId`
- `tenantId`
- `containerId`
- `name`
- `sortOrder`
- `status`
- `createdAt`
- `updatedAt`

Jeder `TodoTask` referenziert genau einen Bucket desselben Containers.
Bucket-Reihenfolge und Task-Position sind keine Berechtigungsinformation.

### Privatbereichsregeln für `Personal`

**Bestätigt:**

- Nur Eigentümer hat regulären Zugriff.
- Für andere Mitglieder unsichtbar.
- Kein regulärer Zugriff für Tenant-Administratoren.
- Keine versehentliche öffentliche Freigabe.

**Vorgeschlagen:**

- `TodoContainer.visibility = private_locked`
- Keine API für Rollenzuweisung bei `Personal`.
- Systemvalidierung verhindert Umwandlung in `Shared`.

### Rollen in `TodoContainerMember`

- `Owner`
- `Administrator`
- `Member`
- `Reader`

Rollen gelten nur innerhalb dieses Containers.

### Aufgabenzuweisung

**Bestätigt:**

- Aufgabenzuweisung darf Container-Berechtigungen nicht umgehen.

**Vorgeschlagen:**

- `TodoTaskAssignee` nur bei gültiger Container-Mitgliedschaft oder
  ausstehender, bestätigbarer Einladung.
- Bei Annahme wird die Membership vor Zuweisung atomar hergestellt.
- Zuweisung an externe Person erzeugt nie tenantweite Rechte.

## Resource Grants

Für appübergreifende Konsistenz wird ein generisches Grant-Modell verwendet:

- `resourceType`
- `resourceId`
- `principalMembershipId`
- `role`
- `actions`
- `validFrom`
- `validUntil`
- `grantedBy`
- `status`

Grants ergänzen Tenantrollen, ersetzen sie aber nicht.

## Datenklassifikation

| Klasse | Beispiele | Mindestschutz |
| --- | --- | --- |
| Public Tenant Metadata | Branding-Farben, App-Reihenfolge | Integrität, tenantbezogene Schreibrechte |
| Internal | Gruppenmetadaten, Kalenderstrukturen | tenantbezogene Leserechte |
| Confidential | Familienbeziehungen, Chat, Aufgabeninhalte | Least Privilege, Audit, verschlüsselte Speicherung |
| Highly Sensitive | Kinderdaten, private Container, Finanz- und Gesundheitsbezüge | restriktive Grants, zusätzliche Prüfungen, minimale Sichtbarkeit |

## Lebenszyklusattribute

Jede langlebige Entität enthält konzeptionell:

- `id`
- `tenantId`
- `status`
- `createdAt`
- `createdBy`
- `updatedAt`
- `updatedBy`
- `deletedAt` (soft delete optional)
- `dataClassification`
- `retentionPolicyRef`
- `auditLevel`

## Löschung und Export

### Löschung

**Vorgeschlagen:**

- Soft Delete nur dort, wo fachlich erforderlich.
- Hard Delete nach Ablauf von Retention-Regeln.
- Cascading-Regeln je Domäne explizit dokumentieren.
- Persönliche Container erfordern sichere, nicht-public Löschpfade.

### Export

- Tenant-Export enthält nur tenantzugehörige Entitäten.
- Exportformate pro Domäne versionieren.
- Exporte enthalten Relationship-Metadaten für Reimport/Archivierung.

## Azure-Table-Umsetzung (konzeptionell)

Das logische Modell wird appweise auf Azure Tables abgebildet.

**Vorgeschlagen:**

- Eine Table pro Core-App und Tenant.
- Entitätsfamilien mit appinternem Schema-Tag.
- Row-Versionen für Optimistic Concurrency.
- Denormalisierung kontrolliert und dokumentiert.

Beispielhafte Schlüsselstrategie für `FamilyTodos`:

- `PartitionKey`: `container:{containerId}` oder `member:{membershipId}`
- `RowKey`: entitätsspezifisch (`task:{taskId}`, `comment:{commentId}`)

Diese Schlüssel sind Vorschläge und müssen mit realen Query-Profilen validiert
werden.

## Integritätsregeln

1. `tenantId` von Kindentitäten muss mit der Elternentität übereinstimmen.
2. `TodoTask.containerId` muss auf bestehenden Container zeigen.
3. `TodoTask.bucketId` muss auf einen Bucket desselben Containers zeigen.
4. `TodoTaskAssignee` erfordert gültige Berechtigung.
5. `Personal` Container erlaubt genau einen Owner.
6. `Shared` Container erlaubt mindestens einen Owner.
7. Gelöschte oder gesperrte Mitgliedschaften dürfen keine aktiven Schreibrechte
   besitzen.
8. `ResourceGrant` darf nur für tenantlokale Principals erstellt werden.

## Audit- und Sicherheitsbezug

Auditrelevante Entitätsänderungen:

- Rolle/Grant hinzugefügt, geändert, entfernt
- Container erstellt, geteilt, gelöscht
- private Sichtbarkeit geändert (sollte für `Personal` nie erlaubt sein)
- Aufgabenzuweisung erstellt oder entzogen
- Einladung erzeugt, angenommen, abgelehnt, widerrufen
- Export gestartet und abgeschlossen
- Löschung beantragt und durchgeführt

Jede relevante Änderung muss `actor`, `tenantId`, `resourceRef`,
`timestamp` und `correlationId` enthalten.

## Offene Entscheidungen

1. Endgültiges IdentityLink-Modell zwischen mehreren tenantlokalen Accounts.
2. Konkrete Partitionierungsstrategie pro App nach Lastprofil.
3. Finales Soft-/Hard-Delete-Verhalten je Entität.
4. Retention- und Exportfristen je Datenklasse.
5. Unterstützte Restore-Granularität (Tenant, App, Ressource).
6. Such- und Analysemodell ohne Cross-Tenant-Risiko.
7. Versionierungsstrategie für Ereignis- und Exportschemata.

## Abgrenzung

- Zugriffspolitik und Rollen: `identity-and-access.md`
- Tenant-Ressourcen und Provisionierung: `multi-tenancy.md`
- App-Lebenszyklus und Integrationsverträge: `application-platform.md`
- Sicherheitsmaßnahmen und Compliance: `security.md`

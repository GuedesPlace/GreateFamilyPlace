# Multi-Tenancy-Architektur

## Zweck und Geltungsbereich

Dieses Dokument beschreibt die Multi-Tenancy-Architektur von GreatFamilyPlace
mit Fokus auf:

- Tenant-Isolation
- Tenant-Provisionierung
- Lebenszyklus und Offboarding
- Datenhaltung mit Azure Tables
- Backup, Wiederherstellung und Disaster Recovery
- Kosten- und Betriebssteuerung

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Grundprinzip

**Bestätigt:** Jede Familie ist ein eigenständiger Tenant.

**Bestätigt:** Für Core-Funktionen wird folgende Tenant-Struktur verwendet:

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

**Bestätigt:** Für zukünftige Non-Core-Anwendungen wird pro Tenant eine
zusätzliche dedizierte Resource Group vorgesehen.

## Isolationsziele

Die Architektur muss folgende Ziele erfüllen:

1. Kein Datenzugriff zwischen Tenants.
2. Keine implizite Berechtigungsvererbung über Subdomain, URL oder Clientzustand.
3. Strikte Trennung von Tenant-Konfiguration, Identitäten, Daten und Medien.
4. Nachvollziehbare Tenant-Lebenszyklen mit Audit-Trails.
5. Kontrollierte Provisionierung, Änderung und Löschung.

## Isolationsstrategien im Vergleich

## 1) Gemeinsame Datenbank mit Tenant-Kennzeichnung

**Bewertung im Kontext GreatFamilyPlace (Azure Tables):**

- Für Azure Tables entspricht dies einer gemeinsamen Tabelle oder gemeinsamen
  Datenstruktur mit Tenant-Key in Partition-/Row-Design.
- Kostengünstig und betrieblich einfach.
- Höchstes Risiko bei Implementierungsfehlern in Filterlogik.
- Schwächere Trennung bei Incident-Response und Restore auf Tenant-Ebene.

**Ergebnis:** Für Core nicht bevorzugt.

## 2) Separate Datenhaltung pro Tenant

**Bewertung im Kontext GreatFamilyPlace:**

- Pro Tenant eigener Storage Account und eigene Core-Tabellen.
- Sehr klare Trennung von Daten, Schlüsseln, Quoten und Betriebszuständen.
- Gute Voraussetzung für tenantbezogene Exporte, Restore und Offboarding.
- Höherer Betriebsaufwand bei Provisionierung, Monitoring und Quotensteuerung.

**Ergebnis:** **Bestätigte Zielrichtung für Core.**

## 3) Hybride Architektur

**Bewertung im Kontext GreatFamilyPlace:**

- Mischform für unterschiedliche Tenant-Klassen möglich.
- Erhöht Komplexität in Provisionierung, Routing, Monitoring und Governance.

**Ergebnis:** **Vorgeschlagen für spätere Optimierung**, nicht für MVP.

## Tenant-Grenzen und Sicherheitsgrenzen

**Bestätigt:**

- Subdomain ist keine ausreichende Sicherheitsgrenze.
- Serverseitige Autorisierung ist verpflichtend.
- Cross-Tenant-Zugriffe sind grundsätzlich unzulässig.
- Für das MVP wird je Family Tenant ein eigenes Azure-AD-B2C-/Entra-B2C-Directory
  verwendet.
- Nur Family Owner und Tenant-Administratoren erhalten einen zentralen/globalen
  Account zur Administration ihres Family Tenants.
- Familienmitglieder erhalten tenantlokale Accounts in ihrem jeweiligen
  Directory.

**Vorgeschlagen:**

- Die zentrale Identität für Owner und Tenant-Administratoren wird in einem
  separaten administrativen Directory beziehungsweise über einen separaten
  Identity-Tenant verwaltet.
- Das tenantlokale Directory enthält keine globalen Berechtigungen außerhalb
  des Family Tenants.
- Die Zuordnung von Member-Accounts zu einer natürlichen Person erfolgt
  bewusst und wird nicht implizit über Profilfelder oder E-Mail-Adressen
  abgeleitet.

**Vorgeschlagen:**

- Tenant-Kontext nur aus vertrauenswürdigen Quellen ableiten
  (OIDC-Issuer, signierte Session, serverseitig validierte Tenant-Zuordnung).
- Jede Azure Function prüft Tenant-Kontext und Rollen vor jedem Datenzugriff.
- Keine direkten Table- oder Blob-Schreibrechte aus dem Frontend.
- Storage-Zugriff über Managed Identity und kurzlebige, zweckgebundene Tokens.

## Tenant-Provisionierung

## Ablauf (Soll)

```mermaid
sequenceDiagram
    actor Owner as Family Owner
    participant Core as Control Plane
    participant Azure as Azure Management
    participant DNS as DNS
    participant IdP as Identity

    Owner->>Core: Registrierung und Tenant-Anlage
    Core->>Core: Validierung und Policy-Checks
    Core->>Azure: Tenant-Subscription anlegen/zuweisen
    Core->>Azure: Tenant-ResourceGroup anlegen
    Core->>Azure: Storage Account anlegen
    Core->>Azure: Core-Azure-Tables anlegen
    Core->>Azure: Blob-Container anlegen
    Core->>Azure: Azure Functions deployen
    Core->>IdP: Owner/Admin-Zugang verknüpfen
    Core->>DNS: Subdomain konfigurieren
    Core->>Core: Tenant als aktiv markieren
    Core-->>Owner: Tenant bereit
```

## Provisionierungsprinzipien

**Bestätigt:**

- Provisionierung darf keinen unkontrollierten Zwischenzustand hinterlassen.

**Vorgeschlagen:**

- Idempotente Schritte mit persistiertem Statusmodell.
- Reconciliation-Job zur Reparatur unvollständiger Provisionierungen.
- Kompensationslogik pro Ressourcenart (Storage, Functions, DNS, Identity).
- Technische Trennung zwischen Provisionierungsrechten und Anwendungsrechten.

## Tenant-Lebenszyklus

Phasen:

1. **Requested**
2. **Provisioning**
3. **Active**
4. **Suspended**
5. **DeletionPending**
6. **Deleted**

**Vorgeschlagen:**

- Zustandswechsel nur über serverseitig erlaubte State-Machine.
- Jeder Wechsel erzeugt Audit-Event mit Actor, Tenant, Zeit und Begründung.
- „Suspended“ sperrt schreibende API-Operationen tenantweit, außer
  administrativer Wiederherstellung.

## Datenmodell für Tenant-Verzeichnis (Control Plane)

**Vorgeschlagen (konzeptionell):**

- Tenant
- TenantSubscriptionBinding
- TenantResourceGroupBinding
- TenantStorageBinding
- TenantFunctionAppBinding
- TenantIdentityBinding
- TenantLifecycleEvent
- TenantProvisioningStep
- TenantAuditEntry

Diese Entitäten enthalten keine fachlichen Familieninhalte, sondern nur
Steuerungs- und Nachweisdaten.

## Datenisolation in Azure Tables

**Bestätigt:**

- Eine Azure Table pro Core-Anwendung und Tenant.

**Vorgeschlagen:**

- Konsistentes Namensschema je Tenant und App.
- Tabellenzugriff nur über jeweilige Core-Function-Endpoints.
- Striktes API-Verbot für appfremde Tabellenzugriffe.
- Query-Design ohne Cross-Table-Joins als Sicherheits- oder
  Berechtigungsersatz.

## Datenbankmigrationen / Schemaentwicklung

Azure Tables bieten kein klassisches relationales Migrationsmodell. Daher:

**Vorgeschlagen:**

- Versioniertes Entitätsschema pro Anwendung.
- Additive Schemaänderungen bevorzugen.
- Backfill-/Transformationsjobs idempotent durchführen.
- Rollout per Tenant mit Fortschritts- und Fehlertracking.
- Kompatibilitätsfenster für alte und neue Entitätsversion.

## Backup und Wiederherstellung

**Bestätigt:** Backup und Wiederherstellung sind Pflichtanforderungen.

**Vorgeschlagen:**

- Regelmäßige tenantbezogene Exports für Core-Tabellen und Medien.
- Restore-Testplan je Tenant-Klasse.
- Dokumentierte Restore-Reihenfolge:
  1) Tabellenmetadaten, 2) Fachdaten, 3) Medien, 4) Integritätsprüfungen.
- Klare Trennung von operativem Restore und rechtlicher Wiederherstellung.

**Offen:**

- Exakte RPO-/RTO-Werte je Dienstklasse.
- Aufbewahrungsfristen für Backups je Datenkategorie.
- Auswahl finaler Azure-Backup-/Exportmechanismen.

## Disaster Recovery

**Vorgeschlagen:**

- Regionale Ausfallstrategie pro Tenant-Subscription.
- Wiederanlauf in definierter Reihenfolge:
  Control Plane, Identity-Bindings, Tenant-APIs, Datenzugriffe, Medien.
- DR-Runbooks mit periodischen Übungen.
- „Fail Closed“ bei uneindeutigem Tenant-Kontext.

## Kosten- und Betriebssteuerung

**Bestätigt:**

- Tenant-Subscription ist primärer Kosten- und Isolationsrahmen für Core.

**Vorgeschlagen:**

- Budgets, Alerts und Tags pro Tenant-ResourceGroup.
- Quotenmonitoring für Storage, Functions und Identity.
- Betriebsmetriken pro Tenant:
  - API-Fehlerrate
  - Latenz
  - Queue-Backlog
  - Storage-Wachstum
  - Kostenentwicklung

## Identity- und Directory-Grenzen

**Bestätigt für das MVP:**

- Variante **Azure AD B2C / Entra-B2C Directory je Tenant**.
- Kein gemeinsames Directory als primäres Member-Identity-Modell für MVP.
- Jedes Tenant-Directory wird mit Tenant-Lifecycle, DNS und App-Konfiguration
  provisioniert.

**Betriebliche offene Punkte:**

- Aktuelle Azure-Quota und Kosten je Subscription/Directory.
- Maximal unterstützte Anzahl tenantlokaler Directories pro Subscription.
- Automatisierte Zuordnung einer Directory-Instanz zu einer Tenant-Subscription
  oder zu einer gemeinsamen Verwaltungsebene.
- Provisionierungs-, Sperr-, Wiederherstellungs- und Löschprozess je Directory.

## Risiken und Gegenmaßnahmen

| Risiko | Auswirkung | Gegenmaßnahme |
| --- | --- | --- |
| Fehlerhafte Tenant-Zuordnung | Cross-Tenant-Leak | Serverseitige Tenant-Auflösung, Policy-Checks, Negativtests |
| Teilweise Provisionierung | Inkonsistente Tenants | Statusmaschine, Reconciliation, Kompensationslogik |
| Quoten- oder Limit-Engpass | Kein Onboarding neuer Tenants | Kapazitätsplanung, Kontingentmonitoring, Eskalationspfad |
| Inkonsistente Table-Schemata | Lese-/Schreibfehler | Versionierung, Backfill-Prozesse, Rollout in Wellen |
| Fehlender Restore-Nachweis | Compliance- und Betriebsrisiko | Geplante Restore-Tests und Audit-Nachweise |
| Zu breite Storage-Rechte | Datenabfluss | Managed Identity, Least Privilege, kurze Token-Laufzeiten |

## Offene Entscheidungen

1. Azure-Quoten, Kosten und Directory-Grenzen je Tenant-Subscription.
2. Finales Namensschema für Tabellen und Ressourcen.
3. RPO/RTO-Ziele je Datenklasse.
4. Restore-Automatisierung und Testfrequenz.
5. Kriterien, wann Hybrid-Isolation aktiviert wird.
6. Konkrete DR-Regionen und Umschaltverfahren.

## Abgrenzung zu anderen Dokumenten

- Detaillierte Berechtigungen: `identity-and-access.md`
- App-Verträge und externe Integrationen: `application-platform.md`
- Entitätsbeziehungen: `data-model.md`
- Sicherheitsmaßnahmen und Datenschutz: `security.md`

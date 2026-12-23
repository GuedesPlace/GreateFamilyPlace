# Sicherheits- und Datenschutzarchitektur

## Zweck und Status

Dieses Dokument beschreibt die Sicherheits- und Datenschutzarchitektur für
GreatFamilyPlace mit Fokus auf:

- Schutz sensibler Familien- und Kinderdaten
- Tenant-Isolation
- Identität, Authentifizierung und Autorisierung
- sichere Datenhaltung mit Azure Functions und Azure Storage
- Auditierung, Incident Response, Backup und Wiederherstellung
- Datenschutzgrundsätze und Compliance-Rahmen

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Schutzprinzipien

**Bestätigt:**

- Privacy by Design
- Privacy by Default
- Least Privilege
- Defense in Depth
- Serverseitige Sicherheitsentscheidungen
- Kein Vertrauen in Subdomain oder Clientstatus als alleinige Sicherheitsquelle

## Schutzbedarf

Besonders schützenswert sind:

- Familiendaten und Familienbeziehungen
- Daten von Kindern und Minderjährigen
- persönliche Container und Aufgabeninhalte
- private Chats und Medien
- finanzbezogene Informationen
- Zugangs- und Berechtigungsdaten

## Sicherheitsarchitektur im Überblick

```mermaid
flowchart LR
    U[Browser/React Client] -->|TLS + OIDC| SW[Azure Static Website]
    SW --> GW[Platform Gateway als Azure Function]

    GW --> AUTH[Identity und Authorization Checks]
    GW --> APP[Core/Tenant Azure Functions]
    APP --> TAB[Azure Tables]
    APP --> BLOB[Azure Blob Storage]
    APP --> QUEUE[Queue/Service Bus]

    AUTH --> DIR[Azure AD B2C/Entra-B2C je Tenant]
    APP --> AUDIT[Audit & Security Events]
    APP --> KEY[Managed Identity + Key Vault]
```

## Vertrauens- und Sicherheitsgrenzen

Kritische Grenzen:

1. Internet zum React Client
2. Client zum Azure-Functions-Gateway
3. Gateway zu tenantlokalen Azure Functions
4. Functions zu Azure AD B2C/Entra-B2C
5. Functions zu Azure Tables
6. Functions zu Blob Storage
7. Functions zu Queue/Service Bus
8. Tenant zu anderem Tenant
9. Betreiberrollen zu privaten Daten

**Bestätigt:** Cross-Tenant-Zugriffe sind grundsätzlich unzulässig.

## Identität und Zugriffssicherheit

**Bestätigt:**

- Für das MVP nutzt jeder Tenant ein eigenes Azure-AD-B2C-/Entra-B2C-Directory.
- Nur Family Owner und Tenant-Administratoren haben zentrale/global
  administrative Accounts.
- Member sind tenantlokal.
- MFA ist Sicherheitsanforderung.

**Vorgeschlagen:**

- Pflicht-MFA für Owner/Admin.
- Kurzlebige Access Tokens mit strikter Issuer- und Audience-Prüfung.
- Session-Widerruf bei Rollenentzug für erhöhte Schutzklassen.
- Keine Weitergabe von Member-Tokens zwischen Anwendungen.

## Autorisierung

**Bestätigt:**

- Jede Berechtigungsprüfung erfolgt serverseitig.
- Container-Berechtigungen dürfen nicht durch Aufgabenzuweisungen umgangen
  werden.
- Persönliche FamilyTodos-Container sind privat und nicht administrativ
  einsehbar im Regelbetrieb.

**Vorgeschlagen:**

- Kombination aus Tenant-Rollen, Resource Grants und Policy Checks.
- Berechtigungsentscheidungen werden mit Correlation-ID auditierbar protokolliert.
- Änderungen an Rollen oder Grants erfordern sofort wirksame Re-Validierung.

## Anwendungs- und API-Sicherheit

**Bestätigt:**

- Platform Gateway und Applications laufen auf Azure Functions.
- Frontend wird als Azure Static Website betrieben.
- Datenhaltung erfolgt über Azure Tables und Azure Blob Storage.
- Drittanbieter erhalten keinen direkten Zugriff auf Tenant-Datenbanken.

**Vorgeschlagen:**

- Einheitlicher Request-Pfad:
  Authentication -> Tenant Resolution -> Membership -> Authorization ->
  Resource Checks -> Domain Operation -> Audit.
- Eingabevalidierung für jeden API-Endpoint.
- Idempotency Keys bei mutierenden Befehlen.
- Rate Limits und Abuse Detection auf API-Ebene.
- Keine sensiblen Details in Fehlerantworten.

## Datensicherheit

**Bestätigt:**

- Verschlüsselung im Transport
- Verschlüsselung gespeicherter Daten
- Sicherer Dateispeicher

**Vorgeschlagen:**

- TLS 1.2+ erzwingen.
- Storage-seitige Verschlüsselung mit kontrollierter Schlüsselstrategie.
- Managed Identity statt langfristiger Shared Keys.
- Kurzlebige, zweckgebundene Zugriffe für Upload/Download.
- Objekt- und Tabellenzugriffe werden tenantgebunden validiert.

## Geheimnisverwaltung

**Vorgeschlagen:**

- Secrets ausschließlich über Azure Key Vault.
- Keine Secrets im Frontend, Repository oder statischen Konfigurationen.
- Rotation für kritische Geheimnisse mit dokumentierter Frequenz.
- Notfallrotation im Incident-Runbook.

## Datenschutzarchitektur

**Bestätigt:**

- Persönliche Informationen dürfen nicht automatisch zwischen Tenants geteilt
  werden.
- Datenexport und Konto-/Tenant-Löschung sind Pflichtanforderungen.

**Vorgeschlagen:**

- Datenminimierung je Use Case.
- Zweckbindung und Datenklassifikation je Entität.
- Standardmäßig restriktive Sichtbarkeit.
- Lösch- und Retentionregeln pro Datenklasse.
- Nachvollziehbare Exportformate pro Domäne.

## Kinder- und Minderjährigenschutz

**Bestätigt:** Schutz von Kindern ist Kernanforderung.

**Vorgeschlagen:**

- Eigener Schutzstatus für Kinderkonten.
- Zusätzliche Policy-Prüfungen bei Zugriff auf kindbezogene Daten.
- Vertretungsrechte nur explizit, befristet und auditierbar.
- Keine Profiling- oder Werbeverarbeitung für Kinderkonten.
- Private Bereiche bleiben getrennt von Standard-Vertretungsrechten, sofern
  keine rechtlich bestätigte Ausnahme gilt.

## Bedrohungsmodell (Auszug)

| Bedrohung | Risiko | Gegenmaßnahme |
| --- | --- | --- |
| Token aus fremdem Tenant | Cross-Tenant-Zugriff | Issuer-/Audience-Prüfung, Tenant-Membership-Check |
| Host-Header/Subdomain-Manipulation | Falscher Tenant-Kontext | Tenant-Auflösung aus signierter Session + Directory-Kontext |
| Rechteausweitung Member->Admin | Unbefugte Aktionen | Serverseitige Policy Checks, Audit, Session-Invalidierung |
| Einladungsmissbrauch | Fremdzugriff auf Ressourcen | Kurzlebige Einladungen, Einmal-Token, erneute Identitätsprüfung |
| Datenzugriff durch Operator | Datenschutzverletzung | Kein Regelzugriff, Vier-Augen-Ausnahmeprozess, Vollaudit |
| Dateninkonsistenz in Azure Tables | Falsche Berechtigungswirkung | Integritätsregeln, idempotente Updates, Reconciliation |
| Missbrauch externer API | Datenabfluss/DoS | Scope-Limits, Rate Limits, Quotas, API-Sperrmechanismen |

## Logging und Audit

**Bestätigt:**

- Sicherheitsrelevante Aktionen müssen auditierbar sein.

**Vorgeschlagen:**

Audit-Events enthalten:

- `tenantId`
- `actorId`
- `actorType`
- `action`
- `resourceType`
- `resourceId`
- `result`
- `timestamp`
- `correlationId`

Nicht enthalten:

- unnötige Inhalte aus Chats, Aufgabenbeschreibungen, Medieninhalten
- dauerhaft speichernde Klartext-Secrets

## Sicherheitsüberwachung

**Vorgeschlagen:**

- Alarme für ungewöhnliche Login-Muster.
- Alarme für wiederholte Autorisierungsfehler.
- Alarme für auffällige Export- und Löschvorgänge.
- Alarme für Cross-Tenant-Policy-Verletzungsversuche.
- Quoten- und Kapazitätsmonitoring pro Tenant-Subscription.

## Incident Response

**Vorgeschlagen:**

Phasen:

1. Erkennung
2. Triage
3. Eindämmung
4. Behebung
5. Wiederherstellung
6. Nachbereitung

Mindestmaßnahmen:

- Sofortiges Sperren betroffener Tokens/Apps.
- Temporäres Sperren gefährdeter Tenant-Operationen.
- Integritätsprüfung kritischer Entitäten.
- Dokumentierte Kommunikation und Nachweisführung.
- Ursachenanalyse und Korrekturmaßnahmen mit Verantwortlichen.

## Backup, Restore und Disaster Recovery

**Bestätigt:** Backup und Wiederherstellung sind Pflicht.

**Vorgeschlagen:**

- Tenantbezogene Backup-/Exportprozesse für Tabellen und Medien.
- Regelmäßige Restore-Tests.
- Wiederherstellungsreihenfolge:
  1) Tenant-Metadaten
  2) App-Tabellen
  3) Medien
  4) Integritäts- und Policy-Prüfung.
- DR-Runbooks mit periodischen Übungen.
- Fail-Closed-Verhalten bei uneindeutiger Tenant-Zuordnung.

## Compliance-Rahmen

**Bestätigt:**

- Schweizer Datenschutzrecht ist zu berücksichtigen.
- DSGVO kann anwendbar sein.

**Vorgeschlagen:**

- Datenverzeichnis pro Domäne.
- Lösch- und Aufbewahrungsrichtlinien dokumentiert.
- Auftragsverarbeitung und Subprozessoren dokumentiert.
- Regelmäßige Datenschutz- und Sicherheitsreviews.

## Sicherheitsanforderungen für Erweiterungen

**Bestätigt:**

- Externe Anwendungen erhalten keinen uneingeschränkten Datenbankzugriff.

**Vorgeschlagen:**

- App-Scopes explizit und minimal.
- Versionierte APIs als einziger Datenzugriffsweg.
- Sicherheitsprüfung vor Aktivierung externer Apps.
- Sofortiger Entzug von Scopes und Deaktivierungsmöglichkeit.

## Sicherheits-Checkliste für MVP

- [ ] TLS, OIDC und MFA für kritische Rollen aktiv
- [ ] Tenant-Auflösung serverseitig und getestet
- [ ] Azure-Functions-Gateway mit zentralen Policy Checks
- [ ] Keine direkten Table-/Blob-Schreibrechte aus dem Frontend
- [ ] Audit-Ereignisse vollständig für kritische Flows
- [ ] Einladungs- und Rollenentzugspfad getestet
- [ ] Backup- und Restore-Test je Tenant-Klasse dokumentiert
- [ ] Incident-Runbook vorhanden

## Offene Entscheidungen

1. Konkrete MFA- und Passkey-Policies je Rollenklasse.
2. Finale Key- und Verschlüsselungsstrategie (inkl. Rotation).
3. Retention-Fristen je Datenklasse und Audittyp.
4. Detaillierter Support-Ausnahmeprozess für private Daten.
5. RPO/RTO je Daten- und Dienstklasse.
6. Sicherheits-Gates für spätere Drittanbieter-Apps.
7. Umfang automatisierter Security-Tests in CI/CD.

## Abgrenzung

- Tenant-Topologie und Provisionierung: `multi-tenancy.md`
- Rollen, Mitgliedschaften und Einladungen: `identity-and-access.md`
- App-Verträge und externe Integrationen: `application-platform.md`
- Entitätsbeziehungen und Lebenszyklusattribute: `data-model.md`

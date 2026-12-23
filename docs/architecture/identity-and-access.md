# Identität und Zugriff

## Zweck und Status

Dieses Dokument definiert Authentifizierung, Identitäten, Mitgliedschaften,
Rollen, Berechtigungen und sichere Einladungsprozesse.

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Leitprinzipien

1. Authentifizierung bestätigt eine Identität.
2. Mitgliedschaft begründet Zugang zu einem Tenant.
3. Rollen und Grants erlauben konkrete Aktionen.
4. Tenant-Isolation ist unabhängig von Anmeldung und Rollen.
5. Der Frontend- und Subdomain-Kontext gilt niemals als Autorität.
6. Jede Berechtigungsentscheidung wird serverseitig getroffen.
7. Authentifizierung und Autorisierung werden vollständig auditierbar.
8. Persönliche Daten werden nicht automatisch zwischen Tenants geteilt.

## Bestätigtes Identitätsmodell

```mermaid
flowchart LR
    O[Family Owner oder Tenant-Administrator] --> A[Globaler Administrations-Account]
    A --> M[Main Platform]

    F1[Familienmitglied Tenant A] --> B1[Tenant Account A]
    F2[Dieselbe Person als Mitglied Tenant B] --> B2[Tenant Account B]

    B1 --> D1[Azure B2C/Entra Directory A]
    B2 --> D2[Azure B2C/Entra Directory B]
```

**Bestätigt:**

- Nur Family Owner und Tenant-Administratoren besitzen einen
  zentralen/globalen Account.
- Der zentrale Account dient der Administration des Family Tenants.
- Familienmitglieder besitzen tenantlokale Accounts.
- Für das MVP wird je Family Tenant ein eigenes Azure-AD-B2C-/Entra-B2C-Directory
  verwendet.
- Dieselbe Person kann in mehreren Tenants unterschiedliche Accounts besitzen.
- Tenant-Accounts können beispielsweise abhängig von der familiären oder
  sozialen Beziehung unterschiedliche Rollen und Profildaten besitzen.
- Kein Member-Account erzeugt automatisch Zugang zu einem anderen Tenant.
- Keine persönlichen Tenant-Daten werden automatisch tenantübergreifend
  synchronisiert.

**Vorgeschlagen:**

- Der zentrale Owner/Admin-Account wird mit einer globalen Subject-ID
  geführt.
- Tenantlokale Member-Accounts besitzen eine tenantlokale Subject-ID.
- Eine explizite Person-zu-Account-Verknüpfung darf nur der
  Main Platform bekannt sein und ist nicht für Tenant-Administratoren
  oder Family Members sichtbar.

## Identitätsarten

| Identitätsart | Zweck | Geltungsbereich |
| --- | --- | --- |
| Platform Identity | Registrierung und Tenant-Administration | Main Platform |
| Tenant Member Identity | Anmeldung innerhalb einer Familie | Genau ein Tenant-Directory |
| Service Identity | Zugriff von Azure Functions auf Ressourcen | Azure-Subscription und Resource Group |
| External App Identity | Kontrollierter Drittanbieterzugang | API- und App-Berechtigungen |

## Authentifizierung

**Bestätigt:**

- Authentifizierung basiert auf einem Managed Identity Provider.
- OIDC wird für Webanmeldungen eingesetzt.
- MFA ist Teil der Sicherheitsanforderungen.
- Familienmitglieder werden gegen das Directory ihres Tenants authentifiziert.

**Vorgeschlagen:**

- Family Owner und Tenant-Administratoren verwenden zwingend MFA.
- Tenant-Administratoren können MFA für Mitglieder entsprechend den
  Tenant-Richtlinien vorsehen.
- Passkeys werden, sofern verfügbar, als phishingresistenten Faktor unterstützt.
- Access Tokens bleiben kurzlebig; Refresh-Richtlinien berücksichtigen die
  Schutzklasse des Tenants.
- Recovery-Prozesse verwenden zusätzliche Nachweise und erzeugen Audit-Ereignisse.

## Token-Anforderungen

Bei jedem API-Aufruf werden serverseitig mindestens geprüft:

1. Signatur und Issuer des Tokens
2. Audience
3. Ablaufzeit
4. Tenant-Directory und erwarteter Tenant
5. Tenant-Mitgliedschaft
6. Nicht widerrufener Accountstatus
7. Erforderliche Applikationsberechtigung
8. Ressourcenspezifische Berechtigung

Ein Token eines Tenant-Directory darf nicht für einen anderen Tenant akzeptiert
werden.

## Tenant-Mitgliedschaft

Eine Mitgliedschaft verbindet eine tenantlokale Identität mit dem Family Tenant.

Konzeptionelle Entitäten:

```mermaid
erDiagram
    TENANT ||--o{ MEMBERSHIP : besitzt
    MEMBER_IDENTITY ||--o{ MEMBERSHIP : verwendet
    MEMBERSHIP ||--o{ MEMBERSHIP_ROLE : erhaelt
    ROLE ||--o{ MEMBERSHIP_ROLE : wird_zugewiesen
```

### Mindestdaten einer Mitgliedschaft

- Tenant-ID
- Member-Identity-ID
- Mitgliedschaftstyp
- Status (`Invited`, `Active`, `Suspended`, `Removed`)
- Erstellungszeitpunkt
- Einladung durch
- Aktivierungszeitpunkt
- optionale End-/Sperrfristen
- Mandantenbezogene Rollen

## Mitgliedschaftstypen

**Bestätigt:**

- Mitglied der Kernfamilie
- Mitglied der erweiterten Familie
- Gast
- Kind
- Tenant-Administrator

Diese Typen beschreiben eine familiäre oder organisatorische Zuordnung. Sie
sind nicht automatisch gleichwertig mit technischen Rollen.

Zusätzliche private Kategorien außerhalb der Mitgliedschaft sollen nicht
bestimmte Familienformen voraussetzen. Beispielsweise können Gäste, Freunde,
Haushaltshelfer oder Pflegepersonen über tenantbezogene Grants abgebildet
werden.

## Rollenmodell

### Plattformrollen

| Rolle | Verantwortlichkeit |
| --- | --- |
| Platform Owner | Betreiberweite Governance und Plattformverantwortung |
| Platform Operator | Betrieb, jedoch ohne regulären fachlichen Tenantzugriff |
| Subscription Administrator | Azure- und Provisionierungssteuerung |
| Family Owner | Tenant-Gründung, Abonnement und Owner-Verwaltung |
| Tenant Administrator | Tenant-, Member- und App-Verwaltung |

Platform-Operatoren erhalten keinen regulären Zugriff auf Familieninhalte.
Private Container und private Chat-Inhalte sind davon explizit ausgeschlossen.

### Tenantrollen

**Vorgeschlagen:**

| Rolle | Beispiele erlaubter Aktionen |
| --- | --- |
| Owner | Tenant-Betrieb, Owners/Admins verwalten, Abrechnung |
| Administrator | Mitglieder, Apps, Einstellungen, Inhalte administrieren |
| Member | Nutzung freigegebener Anwendungen |
| Reader | Nur Lesen ausdrücklich freigegebener Ressourcen |
| Guest | Eingeschränkter, zeitlich begrenzter Zugriff |
| Child Member | Alters- und vertretungsgerechter Tenant-Zugriff |

Tenantrollen enthalten keine absolute Datenberechtigung. Die konkrete Ressource
wird zusätzlich geprüft.

## Ressourcenbezogene Autorisierung

**Vorgeschlagen:** Die Plattform verwendet eine Kombination aus:

- **RBAC** für grobe Plattform- und Tenantrollen
- **Resource Grants** für Container, Alben, Kalender, Dokumente und Apps
- **Policy Checks** für Status, Alter, Datenschutzklasse und Tenant-Kontext

Eine Freigabe wird als expliziter Grant modelliert:

```text
principal
resource
resourceType
action
role
grantedBy
validFrom
validUntil
status
```

## FamilyTodos-Berechtigungen

**Bestätigt:**

- Persönliche Container sind ausschließlich für ihren Eigentümer zugänglich.
- Tenant-Administratoren erhalten daraus keinen regulären Zugriff.
- Persönliche Container dürfen nicht öffentlich oder versehentlich freigegeben
  werden.
- Container-Rollen sind pro Container unabhängig.

**Vorgeschlagen:** Container-Rollen:

| Rolle | Container | Mitglieder | Aufgaben |
| --- | --- | --- | --- |
| Owner | Löschen, Einstellungen, Rollen | Verwalten | Alle Aktionen |
| Administrator | Einstellungen | Verwalten | Alle Aufgabenaktionen |
| Member | Lesen | Keine Verwaltung | Aufgaben nach Policy erstellen/bearbeiten |
| Reader | Lesen | Keine | Lesen |

Aufgaben können nur Benutzern mit vorhandener Containerberechtigung zugewiesen
werden.

## Einladungsprozesse

### Einladung bestehender Tenant-Accounts

1. Ein berechtigter Nutzer lädt eine Identität aus dem Tenant ein.
2. Die Ressource und die angebotene Rolle werden eindeutig angezeigt.
3. Die eingeladene Person erhält eine tokenisierte Einladung.
4. Bei Annahme wird die Ressourcenzuordnung geprüft und der Grant erzeugt.

### Einladung einer Person außerhalb des Tenants

```mermaid
sequenceDiagram
    actor Inviter as Einladende Person
    participant App as Tenant Application
    participant Dir as Tenant B2C/Entra Directory
    participant Invitee as Eingeladene Person

    Inviter->>App: Erstellt Einladung für Ressource
    App->>App: Prüft Inviter-Berechtigung und Ressource
    App->>Invitee: Sendet Einmal-Link
    Invitee->>Dir: Erstellt oder meldet tenantlokalen Account an
    Dir-->>App: Bestätigt Identität
    App->>Invitee: Zeigt Tenant- und Ressourcenfreigabe
    Invitee->>App: Nimmt Einladung an
    App->>App: Erzeugt Mitgliedschaft und begrenzten Grant
```

**Bestätigt:** Eine Container-Einladung erzeugt niemals automatisch
tenantweite Rechte.

**Vorgeschlagen:**

- Einladungen sind einmalig, kurzlebig und an Zweck/Ressource gebunden.
- Die Einladung darf keine vollständigen Rechte im Klartext transportieren.
- Annahme erzeugt nur die benötigte Mitgliedschaft und den begrenzten Grant.
- Abgelaufene, widerrufene oder missbrauchte Einladungen werden protokolliert.
- Die Identität muss bei Annahme erneut geprüft werden.

## Entzug von Berechtigungen

Bei Entzug gilt:

1. Grants werden sofort als widerrufen markiert.
2. Neue Tokens berücksichtigen den neuen Zustand.
3. Bei hoher Schutzklasse werden relevante Sessions zusätzlich widerrufen.
4. Geöffnete Downloads und bereits versendete Benachrichtigungen werden je
   Ressourcenklasse bewertet.
5. Der Entzug erzeugt ein Audit-Ereignis.

Zugehörigkeiten werden nicht stillschweigend vererbt, sofern kein explizites,
dokumentiertes Vererbungsmodell vorliegt.

## Kinder und Minderjährige

**Bestätigt:** Der Schutz von Kindern und Minderjährigen ist Bestandteil der
Sicherheits- und Datenschutzanforderungen.

**Vorgeschlagen:**

- Kinderkonten werden als eigener Schutzstatus geführt.
- Alters- oder Altersgruppenangaben werden nur soweit erforderlich verarbeitet.
- Gesetzliche Vertretungen werden nur für freigegebene Funktionen verwendet.
- Vertretungsrechte müssen befristbar, widerrufbar und auditierbar sein.
- Private Unterhaltungen und persönliche Container bleiben von regulären
  Vertretungsrechten getrennt, sofern keine rechtlich bestätigte Ausnahme gilt.
- Profilerkennung, Werbung und nicht notwendige Standortverarbeitung sind
  auszuschließen.

**Offen:**

- Altersgrenzen und Rechtsgrundlagen
- Einwilligungsmodell
- Umfang des Zugriffes gesetzlicher Vertretungen
- Verfahren bei Konflikten innerhalb einer Familie
- Lösch-, Export- und Nachweisfristen

## Auditierung

Auditpflichtig sind unter anderem:

- Anmeldung und Recovery
- MFA-Änderungen
- Rollenänderungen
- Einladung, Annahme und Widerruf
- Zugriff auf private Container
- Auslesen oder Exportieren sensibler Daten
- Administrativer Supportzugriff
- Tenant- oder Account-Löschung

Auditdaten enthalten keine unnötigen Inhalte aus Chats, Aufgabenbeschreibungen
oder Medien.

## Threat-Boundary

Die kritischen Angriffsflächen sind:

- Token eines anderen Tenant-Directory
- Verwechslung von Tenant-ID und Ressourcenzuordnung
- manipulierte Subdomain oder Host Header
- vertikale Rechteausweitung auf Tenant-Owner
- horizontale Rechteausweitung zwischen Members
- Einladungsreplay
- übermäßige Vertretungsrechte bei Minderjährigen
- unzureichender Session-Widerruf nach Rollenentzug

## Offene Entscheidungen

1. Konkrete Azure AD B2C/Entra-B2C-Konfiguration und Policies.
2. MFA-Standard für Member versus Owner/Admin.
3. Passkey-Verfügbarkeit und Recovery.
4. Verknüpfung mehrerer tenantlokaler Accounts mit einer Person.
5. Altersgrenzen und Vertretungsmodell.
6. Standarddauer und Rate Limits für Einladungen.
7. Session-Widerrufsverfahren bei Rollenänderungen.
8. Auditrechte und Supportzugriff auf private Daten.

## Abgrenzung

Tenant-Subscriptions, Storage und Provisionierung werden in
`multi-tenancy.md` beschrieben. Das konzeptionelle Datenmodell und die
Sicherheitsarchitektur folgen in separaten Dokumenten.

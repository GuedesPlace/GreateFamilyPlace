# Offene Fragen und Klärungsbedarf

## Zweck und Status

Dieses Dokument bündelt alle offenen Fragen für GreatFamilyPlace, die für
Architektur, MVP-Freigabe, Umsetzung und Betrieb noch geklärt werden müssen.

Ziele:

- offene Punkte transparent priorisieren
- Entscheidungsverantwortung sichtbar machen
- Auswirkungen auf MVP, Sicherheit und Roadmap dokumentieren

Statuskennzeichnung:

- **Offen**
- **In Klärung**
- **Entschieden**

## Prioritätsmodell

| Priorität | Bedeutung |
| --- | --- |
| P0 | Blockiert Architekturfreigabe oder MVP-Start |
| P1 | Muss vor produktivem Pilot geklärt sein |
| P2 | Kann nach MVP-Start, aber vor Ausbau entschieden werden |

## Offene Fragen nach Themenbereichen

## 1) Tenant-Provisionierung und Betrieb

### Q-001: Subscription- und Directory-Limits im Zielbetrieb

- **Priorität:** P0
- **Status:** Offen
- **Frage:** Welche harten Limits gelten für die Anzahl Tenant-Subscriptions und
  tenantbezogener Azure AD B2C / Entra B2C Directories pro Umgebung?
- **Warum relevant:** Das Zielmodell basiert auf starker Isolation pro Tenant.
- **Auswirkung bei Offenheit:** Risiko für Skalierbarkeit und Onboarding-Takt.
- **Benötigte Entscheidung:** verbindliches Limit- und Skalierungsmodell.
- **Abhängigkeiten:** ADR-001, ADR-007, MVP Managementebene.

### Q-002: Reconciliation-Strategie bei Teilfehlern

- **Priorität:** P0
- **Status:** Offen
- **Frage:** Wie wird Tenant-Provisionierung bei teilweisen Azure-Fehlern robust
  fortgesetzt oder sauber zurückgerollt?
- **Warum relevant:** Provisionierung ist Kern der Managementebene.
- **Auswirkung bei Offenheit:** inkonsistente Tenant-Zustände.
- **Benötigte Entscheidung:** State-Machine plus Retry/Compensation-Logik.
- **Abhängigkeiten:** MVP Managementebene, Roadmap Phase 2.

### Q-003: Governance für Tenant-Lifecycle

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Welche verbindlichen Prozesse gelten für Suspendierung,
  Reaktivierung, Export und endgültige Löschung?
- **Warum relevant:** Rechts- und Supportsicherheit.
- **Auswirkung bei Offenheit:** unklare Betreiber- und Kundenerwartung.
- **Benötigte Entscheidung:** lifecycle-sichere Standardprozesse.
- **Abhängigkeiten:** Security-Dokument, MVP Export/Löschung.

## 2) Identität, Zugriff und Rollen

### Q-004: MFA-Policy für Owner/Admin/Member

- **Priorität:** P0
- **Status:** Offen
- **Frage:** Welche MFA-Pflichten gelten je Rolle und je Risikoereignis?
- **Warum relevant:** Kritische administrative Funktionen benötigen höheren Schutz.
- **Auswirkung bei Offenheit:** erhöhtes Risiko bei Account-Übernahmen.
- **Benötigte Entscheidung:** verbindliche MFA-Matrix.
- **Abhängigkeiten:** Identity-Dokument, MVP Managementidentität.

### Q-005: Support-Ausnahmen auf hochsensitive Daten

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Unter welchen Bedingungen darf Support auf private Inhalte
  (z. B. persönliche Todo-Container) zugreifen?
- **Warum relevant:** Balance zwischen Datenschutz und Betriebsfähigkeit.
- **Auswirkung bei Offenheit:** Konflikte bei Incidents und Datenschutzanfragen.
- **Benötigte Entscheidung:** genehmigungspflichtiger Ausnahmeprozess.
- **Abhängigkeiten:** ADR-009, Security, Audit-Prozesse.

### Q-006: Rollenmodell für App-übergreifende Grants

- **Priorität:** P1
- **Status:** In Klärung
- **Frage:** Welche Rechte sind global pro App standardisiert und welche bleiben
  resource-spezifisch?
- **Warum relevant:** Konsistente Autorisierung über alle Core-Apps.
- **Auswirkung bei Offenheit:** inkonsistente UX und Sicherheitslücken.
- **Benötigte Entscheidung:** verbindlicher RBAC/Grant-Vertrag.
- **Abhängigkeiten:** ADR-008, Application Platform.

## 3) Datenhaltung, Resilienz und Compliance

### Q-007: RPO/RTO je Datenklasse

- **Priorität:** P0
- **Status:** Offen
- **Frage:** Welche Recovery-Ziele gelten für Profildaten, Chat, Medien, Todos
  und Auditdaten?
- **Warum relevant:** Disaster-Recovery muss messbar geplant werden.
- **Auswirkung bei Offenheit:** unzureichende Backup/Restore-Strategie.
- **Benötigte Entscheidung:** verbindliche RPO/RTO-Tabelle.
- **Abhängigkeiten:** Security, Roadmap Phase 5, ADR-Offenblock.

### Q-008: Datenresidenz und Regionenmodell

- **Priorität:** P0
- **Status:** Offen
- **Frage:** In welchen Azure-Regionen werden Tenant-Daten standardmäßig
  gespeichert und repliziert?
- **Warum relevant:** DSG/DSGVO-Anforderungen und Kundenvertrauen.
- **Auswirkung bei Offenheit:** Compliance- und Vertriebsrisiko.
- **Benötigte Entscheidung:** freigegebenes Regionen- und Replikationsmodell.
- **Abhängigkeiten:** initial-analysis offene Entscheidungen.

### Q-009: Retention- und Löschfristen pro Entität

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Welche Aufbewahrungs- und Löschfristen gelten für Chat, Medien,
  Auditdaten, Backups und Exportdateien?
- **Warum relevant:** Gesetzliche Pflichten und Speicherkosten.
- **Auswirkung bei Offenheit:** Rechts- und Kostenrisiken.
- **Benötigte Entscheidung:** Retention-Katalog mit Ausnahmen.
- **Abhängigkeiten:** Security, MVP Export/Löschung.

## 4) Plattformverträge und Integrationsmodell

### Q-010: Queue Storage vs. Service Bus

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Welcher Messaging-Standard wird für asynchrone Prozesse im MVP
  verbindlich?
- **Warum relevant:** Einfluss auf Robustheit, Kosten und Betriebsmodell.
- **Auswirkung bei Offenheit:** inkonsistente Implementierungsmuster.
- **Benötigte Entscheidung:** verbindlicher Messaging-Standard.
- **Abhängigkeiten:** ADR-012, Roadmap Phase 1/3.

### Q-011: API-Versionierungsstrategie

- **Priorität:** P1
- **Status:** In Klärung
- **Frage:** Welche Versionierungsregeln gelten für Core-APIs und spätere
  externe App-APIs?
- **Warum relevant:** Stabile Plattformverträge sind Kern der Erweiterbarkeit.
- **Auswirkung bei Offenheit:** Breaking Changes und Integrationsrisiken.
- **Benötigte Entscheidung:** einheitlicher Versionierungsleitfaden.
- **Abhängigkeiten:** ADR-011, Application Platform.

### Q-012: Drittanbieter-Sicherheitsprüfung

- **Priorität:** P2
- **Status:** Offen
- **Frage:** Welche Mindestanforderungen gelten für App-Manifest, Scopes,
  Sicherheitsreview und Freigabeprozess externer Apps?
- **Warum relevant:** strategisches App-Ökosystem ohne Direktzugriff auf Daten.
- **Auswirkung bei Offenheit:** spätere Freigaben nicht auditfest.
- **Benötigte Entscheidung:** Prüfprozess und Governance-Checkliste.
- **Abhängigkeiten:** ADR-015, Application Platform.

## 5) Fachliche MVP-Grenzen und Ausbau

### Q-013: Pilotumfang FamilyChat

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Welche Chat-Funktionen sind im Pilot verpflichtend
  (1:1, Gruppe, Anhänge, Moderation, Export)?
- **Warum relevant:** hohes Nutzungsrisiko und Datenvolumen.
- **Auswirkung bei Offenheit:** Scope-Drift und Zeitplanrisiko.
- **Benötigte Entscheidung:** klarer Pilot-Funktionsschnitt.
- **Abhängigkeiten:** MVP Core-Applikationsebene.

### Q-014: FamilyPasswords/FamilyFinances Eintrittskriterien

- **Priorität:** P2
- **Status:** Offen
- **Frage:** Welche Sicherheits- und Compliance-Kriterien müssen erfüllt sein,
  bevor diese sensiblen Ausbau-Apps starten dürfen?
- **Warum relevant:** hohe Schutzanforderungen und Vertrauen.
- **Auswirkung bei Offenheit:** ungeplante Sicherheits- und Produktschulden.
- **Benötigte Entscheidung:** verbindliche Go-/No-Go-Kriterien.
- **Abhängigkeiten:** ADR-Offenblock, Application Catalog, Roadmap Phase 6.

### Q-015: Offline-/PWA-Strategie

- **Priorität:** P2
- **Status:** Offen
- **Frage:** Welche Funktionen sollen offline nutzbar sein und in welcher Phase?
- **Warum relevant:** UX-Wert gegenüber Komplexitätsaufwand.
- **Auswirkung bei Offenheit:** unklare technische Prioritäten im Frontend.
- **Benötigte Entscheidung:** PWA-Ausbauplan nach MVP-Pilot.
- **Abhängigkeiten:** Roadmap Phase 6.

## 6) Sicherheit, Monitoring und Incident Response

### Q-016: Mindestumfang Audit-Logging

- **Priorität:** P0
- **Status:** Offen
- **Frage:** Welche Ereignisse müssen mandatorisch in manipulationssicheren
  Audit-Logs landen?
- **Warum relevant:** Nachvollziehbarkeit sicherheitskritischer Vorgänge.
- **Auswirkung bei Offenheit:** erschwerte Incident-Analyse.
- **Benötigte Entscheidung:** verbindlicher Audit-Event-Katalog.
- **Abhängigkeiten:** Security, Managementebene, Core-Applikationsebene.

### Q-017: Security-Incident-Prozess für Tenants

- **Priorität:** P1
- **Status:** Offen
- **Frage:** Wie laufen Erkennung, Eskalation, Kommunikation und Nachbereitung
  von tenantbezogenen Sicherheitsvorfällen ab?
- **Warum relevant:** Betriebsreife und Vertrauen.
- **Auswirkung bei Offenheit:** verzögerte Reaktion und Reputationsrisiko.
- **Benötigte Entscheidung:** Incident-Runbook und Verantwortlichkeiten.
- **Abhängigkeiten:** Security, Roadmap Phase 5.

## Entscheidungsboard und Verantwortungen (Vorschlag)

| Bereich | Vorschlag Verantwortlich |
| --- | --- |
| Tenant Provisioning & Betrieb | Plattformarchitektur + Cloud Operations |
| Identity & Access | Security Architecture + IAM-Verantwortung |
| Daten/Compliance | Security + Datenschutz + Product Owner |
| API/Event-Verträge | Plattformarchitektur + Lead Engineering |
| Fachscope MVP | Product Owner + Architektur |

## Empfohlene Bearbeitungsreihenfolge

1. Q-001, Q-004, Q-007, Q-008, Q-016 (P0-Blocker)
2. Q-002, Q-003, Q-005, Q-010, Q-011, Q-013, Q-017
3. Q-009, Q-012, Q-014, Q-015

## Abgrenzung

- Architekturentscheidungen: `decisions.md`
- MVP-Umfang: `mvp.md`
- Phasenplanung: `roadmap.md`
- Architekturdetails: `../architecture/*.md`

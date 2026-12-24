# Architekturentscheidungen (ADR-Register)

## Zweck und Status

Dieses Dokument hält wesentliche Architekturentscheidungen für
GreatFamilyPlace als ADR-Register fest.

Ziele:

- bestätigte Entscheidungen nachvollziehbar dokumentieren
- vorgeschlagene Entscheidungen mit Begründung sichtbar machen
- offene Entscheidungen und deren Auswirkungen trennen

Statuskennzeichnung:

- **Bestätigt**
- **Vorgeschlagen**
- **Offen**

## Entscheidungsprinzipien

1. Sicherheit und Datenschutz vor Featuregeschwindigkeit.
2. Tenant-Isolation auf mehreren Ebenen, nicht nur per Subdomain.
3. Managementebene und Core-Applikationsebene bleiben getrennt.
4. Erweiterbarkeit ohne frühzeitige Microservice-Komplexität.
5. Jede Entscheidung erhält klaren Status und Konsequenzen.

## ADR-Statusmodell

| Status | Bedeutung |
| --- | --- |
| Proposed | Entscheidung ist empfohlen, aber noch nicht final bestätigt |
| Accepted | Entscheidung ist bestätigt und für Planung verbindlich |
| Deferred | Entscheidung ist vertagt, Abhängigkeit oder Vorbedingung fehlt |
| Superseded | Entscheidung wurde durch neuere ADR ersetzt |
| Rejected | Option wurde bewusst verworfen |

## Bestätigte Kernentscheidungen

Diese Punkte gelten aktuell als für die Planung verbindlich:

1. Jede Familie ist ein eigener Tenant.
2. Tenant-Ressourcen liegen pro Tenant-Subscription und Tenant-Resource-Group.
3. Core-Laufzeit basiert auf Azure Functions.
4. Frontend wird als React Static Website auf Azure Storage betrieben.
5. Datenhaltung für Core-Apps erfolgt in Azure Tables je Tenant und je App.
6. Medien und Anhänge liegen in Azure Blob Storage.
7. Für das MVP wird je Tenant ein eigenes Azure AD B2C / Entra B2C Directory genutzt.
8. Nur Family Owner/Tenant-Admins haben zentrale administrative Accounts.
9. Member-Accounts sind tenantlokal.
10. FamilyTodos ist MVP-Pflicht und enthält frei definierbare Buckets.
11. Docker und Kubernetes sind nicht Teil der Zielarchitektur.

## ADR-Register

## ADR-001 – Tenant als primäre Isolationseinheit

- **Status:** Accepted
- **Kontext:** Familien dürfen keine Daten anderer Familien sehen oder ableiten.
- **Entscheidung:** Jede Familie ist ein eigener Tenant mit getrennten
  Ressourcen und separater Identitätsgrenze.
- **Alternativen:** gemeinsame Datenhaltung mit `tenant_id`; Hybridmodell.
- **Konsequenzen:** Höhere Betriebskomplexität, dafür klare Isolation.

## ADR-002 – Zwei Ebenen im MVP

- **Status:** Accepted
- **Kontext:** Administration und Fachnutzung erfordern unterschiedliche
  Rollen, Daten und Sicherheitsgrenzen.
- **Entscheidung:** Trennung in Managementebene und Core-Applikationsebene.
- **Alternativen:** Eine zusammengeführte Ebene.
- **Konsequenzen:** Klarere Rechtegrenzen; zusätzlicher Designaufwand.

## ADR-003 – Azure Functions als Runtime

- **Status:** Accepted
- **Kontext:** Serverless-Betrieb ohne Docker/Kubernetes ist gewünscht.
- **Entscheidung:** Platform Gateway und Core-App-Endpunkte laufen auf Azure Functions.
- **Alternativen:** Container-Services, VMs, Kubernetes.
- **Konsequenzen:** Geringerer Betriebsaufwand; höhere Anforderungen an
  idempotente Verarbeitung und Observability.

## ADR-004 – Azure Storage Static Website für React

- **Status:** Accepted
- **Kontext:** Frontend soll statisch und einfach ausrollbar sein.
- **Entscheidung:** React-Client wird als statische Website auf Azure Storage betrieben.
- **Alternativen:** App Service, Containerhosting.
- **Konsequenzen:** Einfache Bereitstellung; API/Auth-Regeln müssen sauber
  getrennt umgesetzt werden.

## ADR-005 – Azure Tables als primäre Core-Datenhaltung

- **Status:** Accepted
- **Kontext:** Wunsch nach table-basierter, tenantbezogener Datenspeicherung.
- **Entscheidung:** Eine Azure Table je Core-App und Tenant.
- **Alternativen:** relationale DB je Tenant; gemeinsame DB.
- **Konsequenzen:** Kein Join-/Constraint-Modell; höhere Verantwortung in
  Application-Logik und Projektionen.

## ADR-006 – Azure Blob Storage für Medien

- **Status:** Accepted
- **Kontext:** Fotos und Anhänge müssen getrennt von Metadaten gespeichert werden.
- **Entscheidung:** Blob-Speicherung tenantgebunden, Metadaten in Azure Tables.
- **Alternativen:** Medien als Table-Payload; externer Mediaservice.
- **Konsequenzen:** Zusätzliche Upload-/Download- und Malware-Prüfpfade nötig.

## ADR-007 – Identity je Tenant-Directory

- **Status:** Accepted
- **Kontext:** Starke Isolationsgrenzen und klare Tenant-Verantwortung.
- **Entscheidung:** Je Tenant ein eigenes Azure AD B2C / Entra B2C Directory.
- **Alternativen:** Shared Directory über alle Tenants.
- **Konsequenzen:** Quoten-, Kosten- und Provisionierungsfragen steigen.

## ADR-008 – Rollen- und Grant-Modell

- **Status:** Proposed
- **Kontext:** Unterschiedliche App-Ressourcen benötigen feingranulare Rechte.
- **Entscheidung:** Kombination aus RBAC (grob) und Resource Grants (fein).
- **Alternativen:** reines RBAC oder ausschließlich ABAC.
- **Konsequenzen:** Flexibler, aber höhere Komplexität in Policy-Engine und Audit.

## ADR-009 – FamilyTodos Privatcontainer als gesperrte Zone

- **Status:** Accepted
- **Kontext:** Persönliche Aufgaben sind besonders schützenswert.
- **Entscheidung:** Persönliche Container sind owner-exklusiv und nicht
  administrativ einsehbar im Regelbetrieb.
- **Alternativen:** Admin-Read-Zugriff mit Warnhinweis.
- **Konsequenzen:** Support benötigt separaten Ausnahmeprozess.

## ADR-010 – FamilyTodos Bucket-Modell im MVP

- **Status:** Accepted
- **Kontext:** Wunsch nach kanban-ähnlicher Aufgabensteuerung.
- **Entscheidung:** Frei definierbare Buckets je Container im MVP.
- **Alternativen:** Nur Statusmodell ohne Buckets.
- **Konsequenzen:** Zusätzliche Datenentität (`TodoBucket`) und
  Sortier-/Verschiebelogik nötig.

## ADR-011 – API-first und versionierte Verträge

- **Status:** Proposed
- **Kontext:** Interne und spätere externe Apps sollen gleich integrierbar sein.
- **Entscheidung:** Versionierte REST/OpenAPI-Verträge plus kontrollierte Events.
- **Alternativen:** ungeplante, app-spezifische Endpunkte.
- **Konsequenzen:** Höherer Anfangsaufwand, bessere Langzeitwartung.

## ADR-012 – Eventbasierte Nachverarbeitung

- **Status:** Proposed
- **Kontext:** Benachrichtigungen, Erinnerungen und Aktivitätsverarbeitung sind
  asynchron sinnvoll.
- **Entscheidung:** Queue-/Event-basierte Nachverarbeitung mit idempotenten Workern.
- **Alternativen:** ausschließlich synchrone Verarbeitung.
- **Konsequenzen:** bessere Entkopplung, zusätzliche Betriebs- und Fehlerpfade.

## ADR-013 – Non-Core-Apps in dedizierter Resource Group je Tenant

- **Status:** Accepted (Future Scope)
- **Kontext:** Erweiterungen sollen getrennt von Core betrieben werden.
- **Entscheidung:** Non-Core-Apps erhalten je Tenant eine dedizierte Resource Group.
- **Alternativen:** alles in derselben Resource Group.
- **Konsequenzen:** bessere Trennung; höherer Provisionierungsaufwand.

## ADR-014 – Keine Docker-/Kubernetes-Abhängigkeit im MVP

- **Status:** Accepted
- **Kontext:** Betriebsmodell soll bewusst einfach bleiben.
- **Entscheidung:** Kein Einsatz von Docker/Kubernetes im MVP.
- **Alternativen:** Containerisierte Plattform.
- **Konsequenzen:** schnellerer Start; mögliche spätere Portierungsarbeit.

## ADR-015 – Drittanbieterzugriffe nur über kontrollierte APIs

- **Status:** Accepted
- **Kontext:** Externe Apps sind strategisch vorgesehen, dürfen aber nicht
  unkontrolliert auf Tenant-Daten zugreifen.
- **Entscheidung:** Kein direkter Zugriff auf Azure Tables/Blob; nur über
  autorisierte Plattform-APIs und Scopes.
- **Alternativen:** direkte Datenzugriffe mit technischen Schlüsseln.
- **Konsequenzen:** mehr Plattformlogik, deutlich bessere Sicherheitskontrolle.

## Offene Entscheidungsblöcke (noch ohne finales ADR)

1. Finales Directory-Quota-/Kostenmodell pro Tenant-Subscription
2. Queue Storage vs. Service Bus als Standardtransport
3. konkrete RPO/RTO-Werte je Datenklasse
4. Datenresidenz und Regionenmodell
5. endgültige Support-Ausnahmeprozesse für hochsensitive Daten
6. detaillierte Retentionfristen je Entität
7. PWA-Zeitpunkt und Offlineumfang
8. Priorisierung der Ausbauanwendungen
9. Gate-Kriterien für FamilyPasswords/FamilyFinances
10. Sicherheits-Gates für spätere Drittanbieter-Apps

## ADR-Lebenszyklusprozess

**Vorgeschlagen:**

1. Vorschlag als ADR-Entwurf mit Kontext und Alternativen
2. Review durch Architektur, Security und Produktverantwortung
3. Entscheidung als Accepted/Deferred/Rejected
4. Verlinkung in betroffenen Dokumenten
5. Bei Änderungen neues ADR mit `Superseded`-Verweis

## Änderungslogik

Wenn eine bestätigte Entscheidung geändert wird:

- bestehendes ADR bleibt unverändert nachvollziehbar
- neues ADR dokumentiert den neuen Stand
- betroffene Architektur- und Planungsdokumente werden synchron aktualisiert
- offene Entscheidungen werden bereinigt

## Abgrenzung

- MVP-Umfang: `mvp.md`
- Phasenplanung: `roadmap.md`
- offene Fragenkataloge: `open-questions.md`
- Architekturdetails: `../architecture/*.md`

# Backlog nach der Bachelorarbeit

Seit 2026-12-21 ruht hier alles, was in `docs/TODO.md` offen war: Ab jetzt wird nur
an der Bachelorarbeit gearbeitet ([Phase 7](../../TODO.md#phase-7-bachelorarbeit-tracing-overhead-vs-trace-completeness)).
Die Eintraege sind unveraendert aus dem Todo uebernommen, die Reihenfolge ist
erhalten. Nach der Abgabe (Ende April 2027) kommen sie als neue Phase zurueck
ins Todo; vorher ist zu pruefen, was die Arbeit davon erledigt oder ueberholt hat.

## Aus Phase 5: Cloud Deployment (GCP)

### Wichtige Dokumente

- Lernüberblick → [Der Sprung nach GKE](https://claude.ai/code/artifact/db918407-944b-40a2-b9e7-42f4b1d05de5)
- Selbstlernkurs für Phase 5.1 - 5.7, mit Fahrplan und Entscheidungen → [GKE-Werkstatt](https://claude.ai/artifact/GGFM41gAAGwqe1ELm4i2KB)
- Überblick über die nächsten Phasen [HTS Standortbestimmung](hts-standortbestimmung-2026-08-26.md)

### Phase 5.3 — offene Todos

Nach der Umplanung laufen die Messungen der Arbeit auf den DSG-Servern; ob Baseline G und der Tag `thesis-baseline` noch gebraucht werden, entscheidet Phase 7.

- [ ] **Baseline G:** Split-Lauf (k6 auf dem Ryzen, SUT in kind, 3 API, 1 Worker) mit den drei Profilen von Baseline F, `spike:compare` gegen F. Lauf nur mit Freigabe.
- [ ] **Abschluss:** RUNBOOK-Ablauf fuer den Messlauf gegen den Cluster, Phasennotiz nachziehen, Commit des Baseline-G-Reports als `thesis-baseline` taggen.

### Phase 5.4 — Cloud-Fundament

Kurs Modul 5–7. Fenster: bis Ende November 2026 oder nach Abgabe der Bachelorarbeit, nicht parallel zu deren Messlaeufen.

- [ ] **IaC fuer Netz, DB, Cache, Cluster, Queue, Registry, Secrets;** Manifeste via Kubeconfig. → Entscheidungsmatrix in der Details-Notiz (ADR-003/005/010/031/034)
- [ ] **Smoke:** ein E2E-Kauf in der Cloud, danach vollstaendiger Abbau (REQ-D01).
- [ ] **Images in CI bauen und pushen:** amd64, SHA-Tag statt `latest`, Ziel ist die Artifact Registry aus dem IaC-Todo; Authentifizierung ueber Workload Identity Federation, kein Key im Repository-Secret. → ADR-007, ADR-019

### Phase 5.5 — Cloud-Monitoring

Kurs Modul 8. Zurueckgestellt bis zum Start der Masterarbeit (vorher Tag `master-baseline`).

- [ ] **Entscheidung Monitoring-Quelle:** neuer ADR; ADR-006 bleibt fuer lokal gueltig (Nachtrag). Grafana + Renderer gehoeren zur Evidenz (ADR-030, REQ-O04).
- [ ] **Monitoring ins Cloud-Overlay:** Prometheus, Grafana, Renderer aus 5.3 unveraendert; Redis-Exporter als Pod gegen Memorystore.

### Phase 5.6 — Cloud-Baseline auf Paritaetsniveau

Zurueckgestellt bis zum Start der Masterarbeit. Referenz ist Baseline G aus 5.3; Baseline F bleibt deren Vorgaenger.

- [ ] **Zugriffspfade ohne `docker exec`:** Seed, Reset und Snapshots gegen Cloud SQL und Memorystore (Job oder Auth Proxy); ADR aus 5.3 erweitern. Abnahme mit `smoke-test` in GKE.
- [ ] **`spike:report` in der Cloud gegen Baseline G** (REQ-P01): gleiche Profile und Replica-Zahl, k6-VM per ssh wie der Ryzen, `spike:compare` gegen G, reale Pod-Uhr-Drift messen (REQ-D03, REQ-D05 Stufe 1). Lauf nur mit Freigabe.

### Phase 5.7 — Cloud-Zielprofil

Zurueckgestellt bis zum Start der Masterarbeit, nach dem Paritaetslauf.

- [ ] **Verteilter Generator** inkl. Quantil-Merge der Teil-Summaries; Kapazitaet fuer den 50k-Lauf entscheiden (REQ-P02). Haengt an Phase 4.13. Lauf nur mit Freigabe.

## Vormals Phase 6: Optional & Resilience (Maximum Learning)

Details: [baseline-b-storage-review](baseline-b-storage-review.md)

- [ ] Fuehre danach ein Storage-Review fuer den Order-Flow durch: Redis-/DB-Footprint pro Order messen, TTL-/Key-Strategie bewerten, Optimierungen priorisieren. → [Datenbasis aus Baseline B](baseline-b-storage-review.md#datenbasis-aus-baseline-b-fuer-das-storage-review)
- [ ] Implementiere Dead Letter Queue (DLQ) in Pub/Sub und einen Retry/Replay-Mechanismus im Worker.
- [ ] Implementiere Idempotency Keys für die Ticket-Kauf-Route (API & DB) um doppelte Käufe zu verhindern.
- [ ] Füge Rate Limiting in Fastify (via Redis) als Bot-Protection hinzu.
- [ ] Integriere den k6 Lasttest als Quality Gate in GitHub Actions (Fail bei großer Latenz oder hohen Error-Rates).
- [ ] Simuliere Chaos Engineering (z.B. Redis oder Worker Ausfälle während des Lasttests) um zu testen, ob das System graceful degradiert.
- [ ] Definiere Polling-Strategie fuer Order-Status (Backoff + Jitter, optional Long-Polling) zur Load-Reduktion.
- [ ] Konfiguriere `maxDeliveryAttempts` + Dead-Letter Topic pro Subscription, um Retry-Stuerme zu begrenzen.
- [ ] Definiere klare Poison-Message-Policy (ACK+DLQ vs. NACK) fuer invalides JSON, Schema-Fehler und unbekannte Event-Versionen.
- [x] Implementiere Worker-Graceful-Shutdown mit Drain-Verhalten — erledigt 2026-09-14: `close()` wartet auf laufende Handler statt sofort zu nacken, Timeout als Profil-Variable. → ADR-045
- [ ] Erstelle Replay-Tooling fuer DLQ-Nachrichten (selektiver Replay nach Fehlerklasse, Dry-Run-Modus).
- [ ] Definiere SLOs + Alerting fuer Resilience-Signale (NACK-Rate, Redelivery-Rate, DLQ-Groesse, stuck pending orders).
- [ ] Dokumentiere Incident-Runbook fuer Queue-Backlog, Redis-Ausfall und DB-Partial-Outage (Detection, Mitigation, Recovery).
- [x] Schließe die letzte Ausnahme in `apps/web` (`check-types`) auf `tsgo` — erledigt 2026-08-27 mit dem Vite-Wechsel (ADR-039): kein `next typegen` mehr, `tsgo --noEmit` kompiliert `apps/web` inklusive CSS-Import.
- [ ] Migriere Dev-Watch-Restart-Flow von `tsc-watch` auf einen `tsgo`-basierten Restart-Workflow (API + Worker).

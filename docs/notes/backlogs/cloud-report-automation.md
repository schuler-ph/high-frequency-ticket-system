# Backlog: Report-Automation cloud-fähig machen (Vorbedingung für den GCP-Lasttest)

Detailnotiz für eine cloud-fähige Lasttest- und Report-Automation.
**Phase 4.11 wurde am 2026-08-18 aufgelöst**: die Punkte leben in
[Phase 5.3, 5.5 und 5.7](../phases/phase-5-cloud-deployment.md) weiter; die
Freigabe-Regel aus dem Vorspann (erst nach gemeinsamer GCP-Einarbeitung) gilt
dort für alle Cloud-Sub-Phasen weiter.

### Backlog Report-Automation cloud-fähig: Vorspann

> Beim Abarbeiten des Baseline-B-Nachlaufs (2026-07-26) entdeckt: die Report-Automation ist derzeit **lokal-only** und kann gegen GCP nichts erheben. Das ist der eigentliche Grund, warum `pnpm spike:report` nach dem Deployment nicht einfach gegen GKE läuft. Bewusst als eigener Abschnitt, weil diese Punkte **Terraform/GKE-Kontext** brauchen und laut Absprache erst nach einer gemeinsamen Einarbeitung in GCP angefasst werden.

### State-Snapshots gegen Cloud SQL und Memorystore

> - [ ] **State-Snapshots gegen Cloud SQL / Memorystore:** `scripts/load-test/lib/snapshots.mjs` ist auf `docker exec hfts-postgres psql` bzw. `docker exec hfts-redis redis-cli` **hart verdrahtet** (Konstanten `POSTGRES_CONTAINER`/`REDIS_CONTAINER`). Gegen Cloud SQL und Memorystore gibt es diese Container nicht — `snapshotPostgres`/`snapshotRedis`/`readAvailableTickets` liefern dort gar nichts. Braucht einen austauschbaren Zugriffspfad (echte Verbindung via `@repo/db`-Pool bzw. Redis-Client statt Container-CLI), damit derselbe pure Analyzer beide Umgebungen bedienen kann.

### Preflight umgebungsabhängig machen

> - [ ] **Preflight umgebungsabhängig machen:** `preflight()` in `scripts/load-test/lib/config.mjs` verlangt per Default die laufenden Container `hfts-postgres`/`hfts-redis`/`hfts-pubsub` und bricht in einem Cloud-Lauf sofort ab. Die Signatur nimmt `requiredContainers` bereits als Option — es fehlt ein Cloud-Profil, das stattdessen Erreichbarkeit/Health der echten Endpunkte prüft.

### Seed-Pfad für die Cloud

> - [ ] **Seed-Pfad für die Cloud:** `scripts/local/provision.mjs` provisioniert Topic/Subscription über die **Emulator**-REST-API, `scripts/local/reset.mjs` truncated per Container-CLI. In GCP provisioniert Terraform (ADR-010), und das Zurücksetzen des Test-Events braucht einen anderen Weg. Klären, ob ein Cloud-Lauf überhaupt seeden darf oder gegen einen vorbereiteten Datenstand fährt.

### Verteilten k6-Runner orchestrieren

> - [ ] **Verteilter k6-Runner orchestrieren:** `spawnK6` startet genau **einen lokalen** k6-Prozess und wertet dessen Exit-Code plus eine `--summary-export`-Datei aus. Für das 50k-RPS-Ziel braucht es mehrere Generator-Knoten und ein Zusammenführen der Teil-Summaries, bevor `summarisePhase` sie auswerten kann. Hängt direkt am offenen Phase-4.4-Todo „Generator vom SUT trennen“.

### Monitoring-Quelle für den Cloud-Lauf

> - [ ] **Monitoring-Quelle für den Cloud-Lauf entscheiden:** `report-queries.json` fragt `job="api"`/`job="worker"` gegen einen lokalen Prometheus. In GCP ist zu entscheiden, ob Managed Service for Prometheus, ein selbst betriebener Prometheus im Cluster oder Cloud Monitoring die Quelle ist — und wie `targetUp`/die Range-Queries darauf abbilden. (Der lokale Prometheus ist beim Baseline-B-Lauf am k6-Remote-Write gestorben; das Remote-Write ist inzwischen standardmäßig aus, die Dimensionierungsfrage bleibt für die Cloud offen.)

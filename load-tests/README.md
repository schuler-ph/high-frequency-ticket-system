# Load Tests

k6-Lasttests für das High-Frequency Ticket System.

Die reproduzierbare Erfassung, Auswertung und Markdown-Generierung ist unter
`scripts/load-test/` umgesetzt. Der [Leitfaden](../scripts/load-test/README.md)
trennt Rohdaten, deterministische Analyse und Report-Rendering:

```bash
pnpm spike:report                 # kompletter Lauf: seed -> Last -> Drain -> Report (braucht Live-Stack)
pnpm spike:analyze -- <run-dir>   # rein: Artefakte -> derived.json + report.md (keine Infra noetig)
pnpm spike:compare -- <a> <b>     # zwei Laeufe vergleichen (verweigert inkompatible Kapazitaets-Claims)
pnpm spike:report:test            # reine Unit-/Golden-Tests (laufen auch in CI)
```

Rohartefakte landen unter `artifacts/load-tests/<run-id>/` (gitignored); ein geprüfter Baseline-Report wird per Hand nach `docs/reports/` kopiert.

## Baselines

- **[Baseline A vom 2026-07-14](../docs/reports/baseline-a-2026-07-14/LOAD-TEST-REPORT-2026-07-14.md)** — erster lokaler Spike-Lauf. Messkonfiguration, Befund, Grenzen der Aussagekraft und ein einklappbarer Anhang mit den Grafana-Screenshots. Belegt keine 50k RPS: Der lokale k6-Runner verwarf 68,24 % der geplanten Iterationen.
- **[Baseline B vom 2026-07-26](../docs/reports/baseline-b-2026-07-26/LOAD-TEST-REPORT-2026-07-26.md)** — erster Lauf nach dem Reserve/Pay-Split (ADR-028) und der Hot-Row-Entfernung, und erster End-to-End-Lauf von `pnpm spike:report`. Belegt ebenfalls **keine** 50k RPS (67,66 % dropped iterations, `maxVUs`-Deckel erreicht, Generator co-lokalisiert), zeigt aber fachliche Korrektheit unter ~14 min Dauerlast: 867.575 persistierte Orders, 0 Nachrichtenverlust, exakte Inventar-Erhaltung, 0 Oversell, 0 Drift. E2E-Mittel 406 s → 7,52 s gegenueber Baseline A. Die `system=fail`- und Drain-Timeout-Signale des Laufs sind Defekte der Messkette (siehe Report §4) und als Todos erfasst.
- **[Baseline C vom 2026-07-26 (Abend)](../docs/reports/baseline-c-2026-07-26/LOAD-TEST-REPORT-2026-07-26.md)** — erster Lauf nach den Messketten-Fixes und der erste, der **tatsaechlich ausverkauft** ist (`available = 0`). Belegt weiterhin keine 50k RPS (21,85 % dropped — das k6-VU-Budget reichte nicht, als die Latenz stieg), dafuer 957.053 persistierte Orders in 6,4 min bei 0 Fehlern, E2E-Mittel 0,24 s und sauberem Drain (15 s). Lokalisiert den naechsten Engpass praezise: der **DB-Connection-Pool** (1.070 wartende Acquirer bei Pool 20, 0 Lock-Waits). Zwei neue Defekte: Reconcile erfindet Phantom-Inventar (389 Ansprueche ueber Kapazitaet) und der Drift-Gauge ist dafuer blind.

- **[Baseline F vom 2026-08-26](../docs/reports/baseline-f-2026-08-26/LOAD-TEST-REPORT-2026-08-26.md)** — die lokale Referenz fuer Phase 5.6: drei Profile, Zwei-Maschinen-Setup, alle `system: pass` und `performance: pass` (p95 228 / 392 / 16 ms), exakter Sellout, 0 Fehler. Alle `benchmark: degraded` — die API haengt bei 10k it/s an einem Core (~9k it/s lokale Decke); ein Kontrolllauf mit groesserem Generator-Budget belegt, dass mehr Concurrency nur die Latenz vertieft (p95 1 667 ms).

> Vor dem naechsten Kapazitaetslauf (Baseline D) zuerst den Abschnitt
> „Backlog: Baseline-C-Nachlauf" in [`docs/TODO.md`](../docs/TODO.md) abarbeiten.
> Die P0-Defekte aus dem B-Nachlauf sind erledigt (Baseline C belegt das).
> Phantom-Inventar und blinder Drift-Gauge sind mit Phase 4.9 erledigt: der
> schreibende Reconcile ist entfernt, das Capacity-Delta ist ein signierter Gauge
> und die Invariante ein eigener Verdict-Check (ADR-031). Offen sind der
> DB-Pool als Engpass und der Abschluss-Lasttest selbst.

## Voraussetzungen

```bash
brew install k6
```

Lokale Docker-Container müssen laufen:

```bash
docker compose ps
# falls nicht: docker compose up -d
```

## System unter Test: der lokale Cluster

Gemessen wird nur gegen den kind-Cluster (Phase 5.3, ADR-047): drei API-Pods
und ein Worker-Pod hinter Envoy, Prometheus und Grafana im Cluster, die
Datastores in Compose. k6 erreicht die API über den Gateway-Eingang
`localhost:10000`, die Messkette liest jede Service-Metrik über Prometheus
(`localhost:10007`) — kein Tunnel nötig. Aufbau: [`k8s/README.md`](../k8s/README.md).

Die Pods müssen dasselbe Profil laufen wie der Lauf, sonst bricht der Preflight
ab. Das Profil steuert Dinge, die k6 nie sieht (Checkout-Deadline,
Reaper-Takt, Pool-Größe):

```bash
HFTS_ENV=browse-and-buy-full-speed pnpm k8s:profile   # setzt HFTS_ENV auf API + Worker, wartet auf den Rollout
```

## Ausführen

```bash
# Orchestrierter Lauf (empfohlen): seedet, sperrt den Verkauf fuer 60s,
# faehrt Phase A bis Sold-Out, dann Phase B (Cool-Down)
pnpm spike

# Mit custom Unlock-Delay, Base-URL oder Event-ID
SALE_OPENS_IN_SECONDS=30 BASE_URL=http://localhost:10000 EVENT_ID=freq-2025 pnpm spike
```

## Reaktive Zwei-Phasen-Orchestrierung

`pnpm spike` ruft `scripts/local/run-spike.mjs` auf (siehe ADR-025), das:

1. `scripts/local/reset.mjs` mit dem `SALE_OPENS_IN_SECONDS` des Profils ausführt — verwirft den Pub/Sub-Rückstand, setzt `available` zurück und schreibt den Sale-Unlock-Zeitpunkt (`opensAt`) in Redis. Die Provisionierung (Schema, Topic, Subscription) ist davon getrennt und läuft beim Hochfahren des Stacks.
2. **Phase A** (`spike-phase-a.js`) startet: Warm-Up mit `K6_WARMUP_RATE` flat für `K6_WARMUP_SECONDS` (Verkauf gesperrt, 425-Responses) → Ramp-Up auf `K6_TARGET_RATE` über `K6_RAMP_SECONDS` → Sustain bis zum Sold-out, höchstens `K6_SUSTAIN_SECONDS` als Sicherheitsnetz. Alle Werte stehen im Profil; `spike:report` druckt vor dem Start den Zeitplan auf der k6-Uhr und die Stage, in die `SALE_OPENS_IN_SECONDS` fällt.
3. Der monotone Worker-Counter `orders_completed_total` wird im Scrape-Takt (5 s) aus Prometheus gelesen, summiert über alle Worker-Pods; stagniert die Zahl abgeschlossener Orders für 3 aufeinanderfolgende Polls (Plateau, relativ zum ersten Poll-Wert), wird Phase A per `SIGINT` (graceful k6-Stop) beendet. Der **Auslöser** ist bewusst nicht `available` — das oszilliert seit der Cancel-/Abandonment-Modellierung (Cancel macht `INCR available`) und würde Phase A verfrüht stoppen. `available` wird erst **nach** dem Plateau einmal gelesen, um Ausverkauf von Stall zu unterscheiden (siehe „Sold-Out vs. Stall" unten).
4. **Phase B** (`spike-phase-b.js`) startet: Cool-Down mit `K6_COOLDOWN_RATE` flat für `K6_COOLDOWN_SECONDS`.

Ohne Orchestrator lässt sich jede Phase auch einzeln fahren (z.B. zum Debuggen), dann aber ohne reaktiven Sold-Out-Stop:

```bash
k6 run load-tests/spike-phase-a.js
k6 run load-tests/spike-phase-b.js
```

## Iterations-Flow (Checkout-Funnel)

Seit dem Reserve/Pay/Publish-Split (ADR-028) fuehrt jede Kauf-Iteration den
**vollen Checkout-Funnel** aus `load-tests/lib/scenario-helpers.js` aus — nicht
mehr reserve-only:

1. `POST /api/tickets/:eventId/buy` — reserviert (`202` liefert `orderId`;
   `409` Sold-Out / `425` Too-Early beenden die Iteration, beides erwartet).
2. `POST /api/orders/:orderId/pay` — bestaetigt die (simulierte) Zahlung und
   **published** den `BuyTicketEvent`; erst danach persistiert der Worker.
   Fake-Karten-DTO (Testnummer `4242…`), keine echten Zahlungsdaten.
3. _optional_ `GET /api/orders/:orderId` — pollt bis `completed`/`failed`
   (nur wenn `CHECKOUT_POLL=true`).

Wichtig: Ohne den Pay-Schritt published nichts und der Worker sieht keine Order
(**0 abgeschlossene Orders** trotz sinkender `available`) — genau der Grund,
warum das alte reserve-only-Skript keine Baseline-B-Persistenz messen konnte.
Jede Iteration trägt via `tags: { endpoint: … }` (`buy`/`pay`/`cancel`/
`availability`/`orders`) einen Endpoint-Tag für die per-Endpoint-Auswertung.

### Diagnose-Metriken

Zusätzlich zu den eingebauten k6-Metriken emittiert `scenario-helpers.js` eigene
Counter (`k6/metrics`), damit Funnel und Fehlerbild lastseitig auswertbar sind:

- **Funnel:** `funnel_reserved` (buy 202), `funnel_paid` (pay 200),
  `funnel_cancelled` (cancel 200), `funnel_sold_out` (buy 409),
  `funnel_too_early` (buy 425), `funnel_abandoned` (reserviert, nie
  bezahlt/storniert). Die Abbruchrate ist damit `1 − funnel_paid/funnel_reserved`.
- **`requests_by_status`** — getaggt nach `{ endpoint, status }`: HTTP-Status-
  Verteilung je Stufe.
- **`transport_errors`** — getaggt nach `{ endpoint, error_code }`: Requests, die
  gar keine App-Response bekamen (Status **0** und gesetzter `error_code`) —
  genau die ~0,28 % aus Baseline A, jetzt nach Stufe und Fehlerklasse
  aufschlüsselbar. Fachantworten wie 409 (ausverkauft) oder 425 (Sale noch zu)
  zählen **nicht**, obwohl k6 auch für sie einen `error_code` setzt; bis
  Baseline E fehlte diese Statusbedingung, und ~97 % der gezählten
  „Transportfehler" auf dem Buy-Bein waren Fachstatus.

Die Tags erscheinen als Labels im Prometheus-Remote-Write bzw. als Sub-Metriken
im JSON-/`--summary-mode=full`-Output (die kompakte End-Summary aggregiert sie).

### Abandonment-Verzweigung nach dem Reserve

Nach `buy` verzweigt jede Iteration (env-konfigurierbar):

- **~88 %** (`PAY_RATE`) → `pay` (bezahlt, published, wird persistiert)
- **~8 %** (`CANCEL_RATE`) → `cancel` (gibt die Reservierung frei → `INCR available`)
- **Rest ~4 %** → Abbruch **ohne** Cancel: die Ledger-Reservierung bleibt als
  Phantom-Anspruch stehen (Reaper-Kandidat, Phase 6)

### Lastprofile (`LOAD_PROFILE`)

Da das Backend nach dem Reserve/Pay-Split **keine** kuenstliche Latenz mehr hat,
lebt die Checkout-Denkzeit als explizites `sleep()` im k6-Skript (ADR-028):

Die Namen folgen dem Schema `<Traffic-Mix>-<Tempo>`: was die Last tut
(browsen + kaufen vs. nur kaufen) und wie schnell (Maschinentempo vs.
menschliche Denkzeit). Die frueheren Profile `capacity`/`realism`/`checkout`/
`funnel` sind darin aufgegangen (ADR-035).

- **`browse-and-buy-full-speed`** (Default): 40 % Checkouts, 60 %
  Availability-Reads, keine Denkzeit → misst die rohe Infra-Decke. Die kurze
  Checkout-Deadline (60 s) laesst die Abandon-Kohorte noch im Lauf ablaufen;
  der Reaper verkauft die Ansprueche zurueck, sodass der Lauf bei exakt
  `SEED_CAPACITY` verkauften Tickets endet — Reaper und Wiederverkauf werden
  im selben Lauf mitgetestet.
- **`browse-and-buy-human-pace`** (frueher `funnel`): menschliche Denkzeit als
  truncated Normal (`THINK_TIME_MEAN`/`THINK_TIME_SIGMA`, geklemmt auf
  `THINK_TIME_MIN`/`THINK_TIME_MAX`) gegen ein kurzes Checkout-Fenster, in
  **komprimierter Zeit**: 6 s Denkzeit gegen 12 s Deadline, Reaper alle 6 s
  (Faktor 10 gegenueber der menschlichen Wandzeit 60 s / 120 s, das Verhaeltnis
  und damit der Ablauf-Funnel bleiben erhalten). Uebt Ablauf, Reaper und
  410-Expired aus und beweist exakten Sellout unter realistischem Verhalten.
  Der Checkout-Anteil ist bewusst klein (`CHECKOUT_SHARE=0.05`): gleichzeitige
  Reservierungen sind Checkout-Rate mal Denkzeit und damit VU-teuer, waehrend
  Availability-Reads VU-billig sind — mit 60 s Denkzeit brauchte die Kohorte
  allein ~15.700 VUs (Baseline E), komprimiert ~1.600. Details in
  [`docs/notes/phases/phase-4-10-checkout-expiry.md`](../docs/notes/phases/phase-4-10-checkout-expiry.md)
  und
  [`docs/notes/backlogs/baseline-f-valid-runs.md`](../docs/notes/backlogs/baseline-f-valid-runs.md).
- **`buy-only-full-speed`** (frueher `checkout`): keine Availability-Reads und
  keine Denkzeit — jede Iteration geht direkt `buy`→`pay` und zahlt
  vollstaendig (`PAY_RATE=1`, `CANCEL_RATE=0`). Isoliert den Write-Pfad
  (Reserve + Publish + Worker-Persistenz) ohne die Read-Modelle im Mix.
- **`smoke-test`** (Phase 5): 10.000 Tickets, Verkauf sofort offen,
  100 % Checkout, jeder Checkout zahlt — kein Unlock-Gate, kein Cancel, keine
  Denkzeit, kein Ablauf. In ~3 Minuten durch. Prueft, ob die Messkette
  **richtig zaehlt**: am Ende muessen `reservations_created`, `orders_accepted`,
  `payments_confirmed`, `orders_completed`, `dbOrders`, `dbTickets` und
  `funnel_paid` exakt 10.000 sein, `available`/`activeReservations`/Drift 0,
  Reaper-Freigaben 0. Jede Abweichung ist eine Doppel- oder Fehlzaehlung, kein
  Lastphaenomen. **Kein** Kapazitaetsnachweis, der Name sagt es absichtlich
  (ADR-035 Nachtrag). Erster Kandidat fuer jeden neuen Stack, lokal wie Cloud.

Das Lastprofil steht als `LOAD_PROFILE` in `manifest.json` und damit im Report;
`spike:compare` verweigert den Vergleich zweier Laeufe mit verschiedenen
Profilen.

## Umgebungsvariablen

Alle Werte kommen aus der Profil-Datei, die `HFTS_ENV` auswählt —
`packages/env/profiles/<profil>.env`. Es gibt keine `.env` und keine Defaults mehr
([ADR-034](../docs/decisions/ADR-034-ein-profil-ist-eine-datei-keine-impliziten-defaults.md)).
Precedence: **Shell-inline > Profil-Datei**; ein inline gesetzter Wert wie
`SALE_OPENS_IN_SECONDS=0 HFTS_ENV=browse-and-buy-full-speed pnpm seed`
schlägt die Datei. Fehlt das Profil, startet nichts.

Die Spalte „Default" unten nennt deshalb keinen Fallback, sondern den Wert, den
das `browse-and-buy-full-speed`-Profil setzt; die anderen Profile weichen
bewusst davon ab.

| Variable                         | Wert im Default-Profil                   | Beschreibung                                                                    |
| -------------------------------- | ---------------------------------------- | ------------------------------------------------------------------------------- |
| `BASE_URL`                       | `http://localhost:10000`                 | Gateway-Eingang des Clusters (Envoy, `/api` → API-Pods)                         |
| `EVENT_ID`                       | `00000000-0000-4000-8000-000000000000`   | Event-ID für Ticket-Requests                                                    |
| `CHECKOUT_POLL`                  | `false`                                  | `true` aktiviert den `GET /orders/:orderId`-Poll bis `completed`/`failed`       |
| `CHECKOUT_POLL_MAX_ATTEMPTS`     | `10`                                     | Max. Poll-Versuche pro Order, bevor aufgegeben wird                             |
| `CHECKOUT_POLL_INTERVAL`         | `1`                                      | Sekunden zwischen zwei Poll-Versuchen                                           |
| `LOAD_PROFILE`                   | `browse-and-buy-full-speed`              | Profilname fürs Manifest (siehe oben)                                           |
| `CHECKOUT_SHARE`                 | profilabhängig                           | Anteil der Iterationen, die einen Checkout fahren (Rest: Availability-Read)     |
| `THINK_TIME_MIN`                 | `0` (human-pace: `1`)                    | minimale Denkzeit (Sekunden) nach dem Reserve                                   |
| `THINK_TIME_MAX`                 | `0` (human-pace: `18`)                   | maximale Denkzeit (Sekunden) nach dem Reserve                                   |
| `THINK_TIME_MEAN`                | human-pace: `6`                          | Erwartungswert der truncated-Normal-Denkzeit (komprimierte Zeit, s. o.)         |
| `THINK_TIME_SIGMA`               | human-pace: `3.5`                        | Streuung — der Stellhebel für den Anteil der Zu-spät-Zahler                     |
| `K6_WARMUP_RATE`                 | `1000` (smoke: `170`)                    | Rate (it/s) der 45-s-Warm-up-Stage vor dem Ramp (Sale noch gesperrt, 425)       |
| `K6_TARGET_RATE`                 | `10000` (buy-only: `5000`, smoke: `170`) | Zielrate (it/s) von Ramp-Ziel und Sustain-Stage in Phase A                      |
| `K6_MAX_VUS`                     | `16000` (human-pace/buy-only: `10000`)   | VU-Deckel in Phase A — muss `Rate × Iterationsdauer` decken, sonst dropped      |
| `K6_PREALLOCATED_VUS`            | `200` (smoke: `200`)                     | vor dem Ramp allokierte VUs; mehr Concurrency hilft nur unterhalb der API-Decke |
| `K6_COOLDOWN_RATE`               | `1000`                                   | feste Rate (it/s) der Cool-down-Phase B                                         |
| `K6_COOLDOWN_MAX_VUS`            | `5000`                                   | VU-Deckel der Cool-down-Phase B                                                 |
| `PAY_RATE`                       | `0.88` (buy-only: `1`)                   | Anteil der Reservierungen, die bezahlt werden                                   |
| `CANCEL_RATE`                    | `0.08` (buy-only: `0`)                   | Anteil, der via `cancel` abbricht (Rest = Abbruch ohne Cancel)                  |
| `SALE_OPENS_IN_SECONDS`          | `60`                                     | Sekunden bis zum Sale-Unlock (an `reset.mjs` weitergereicht)                    |
| `SPIKE_POLL_INTERVAL_MS`         | `5000`                                   | Intervall der Completion-Counter-Polls, gleich dem Scrape-Intervall             |
| `SPIKE_SOLDOUT_CONFIRM_POLLS`    | `3`                                      | Anzahl aufeinanderfolgender Polls ohne Fortschritt bis Sold-Out gilt            |
| `K8S_CONTEXT`                    | `kind-hfts`                              | kubectl-Kontext fuer den Preflight (Pods bereit, Profil, Rollout)               |
| `SPIKE_GRACEFUL_STOP_TIMEOUT_MS` | `40000`                                  | Timeout fuer den graceful k6-Stop, bevor SIGKILL erzwungen wird                 |
| `K6_PROMETHEUS_RW`               | `false`                                  | `true` aktiviert k6s Prometheus-Remote-Write (Default **aus**, s. u.)           |
| `K6_PROMETHEUS_RW_SERVER_URL`    | `http://localhost:10007/api/v1/write`    | Prometheus Remote-Write-Endpoint fuer k6-Metriken                               |

## k6-Remote-Write ist standardmaessig aus

`pnpm spike` und `pnpm spike:report` starten k6 **ohne** `--out experimental-prometheus-rw`.
Grund: der Report liest gar keine k6-Serien aus Prometheus — alle Queries in
`load-tests/report-queries.json` gehen gegen `job="api"` bzw. `job="worker"`. Das
Remote-Write diente nur dem Live-Blick in Grafana, trieb aber in Baseline B durch
die `{endpoint,status}`-Tags pro Iteration `hfts-prometheus` auf 5,5 GiB, bis es mit
`503 Service Unavailable` antwortete — und nahm damit genau die Daten mit, die der
Report braucht (`apiUp`/`workerUp` wurden `null`, beide Peak-Throughput-Queries
unauswertbar).

Fuer einen kleinen Debug-Lauf, bei dem man die k6-Metriken live in Grafana sehen
will, explizit aktivieren:

```bash
K6_PROMETHEUS_RW=true pnpm spike
```

## Sold-Out vs. Stall

Ein Plateau des Completion-Counters ist **kein** Beweis fuer einen Ausverkauf. Die
Orchestrierung prueft daher zusaetzlich den Rest-Bestand:

- `available == 0` → echter Ausverkauf (`stopReason: "sold-out"`)
- `available > 0` → **Stall** (`stopReason: "stalled"`), z. B. durch
  Host-Contention unter Generator-Saturation
- Bestand nicht lesbar → bleibt `stalled`, nie ein behaupteter Ausverkauf

Beide Faelle beenden die Sustain-Stage (die restliche Zeit misst nichts), aber der
Grund landet in `k6/phase-a-meta.json` (`stopReason`, `availableAtStop`) und wird
im Log als Warnung ausgegeben. Baseline B stoppte so bei 888 s von 990 s mit
**89.359 noch verfuegbaren Tickets** — und beantwortete damit nicht, wie lange ein
1M-Ausverkauf dauert.

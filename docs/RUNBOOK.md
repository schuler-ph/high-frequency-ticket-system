# Runbook — welcher Befehl, in welcher Reihenfolge

Nachschlagewerk für wiederkehrende Entwicklungs-, Test-, Betriebs- und
Diagnoseabläufe mit kopierbaren Befehlen.

Fast alles hat auch einen VS-Code-Task (`.vscode/tasks.json`) und einen Button in der Statusleiste (`.vscode/settings.json` → `actionButtons`). Task-Namen stehen unter jedem Diagramm.

## Standardports

Der lokale Block `10000`–`10009` wird in `packages/env/src/index.ts`,
`docker-compose.yml`, `k8s/kind.yaml` und den jeweiligen Service-Skripten
konfiguriert. `10000`, `10007` und `10008` sind feste NodePorts des
kind-Clusters, `10004`–`10006` und `10009` kommen aus Compose:

| 10000   | 10001 | 10002 | 10003  | 10004 | 10005   | 10006    | 10007      | 10008   | 10009          |
| ------- | ----- | ----- | ------ | ----- | ------- | -------- | ---------- | ------- | -------------- |
| Gateway | Web   | API   | Worker | Redis | Pub/Sub | Postgres | Prometheus | Grafana | Redis-Exporter |

---

## 1. Überblick: welcher Flow ist gemeint?

```mermaid
flowchart TD
    Start([Was willst du tun?])

    Start --> Dev{Entwickeln<br/>oder messen?}

    Dev -->|Feature entwickeln| F2[/"§2 Dev-Stack"/]
    Dev -->|Lasttest fahren| F3[/"§3 Lasttest-Stack"/]
    Dev -->|Lauf auswerten| F5[/"§5 Auswertung"/]
    Dev -->|Vor dem Commit prüfen| F6[/"§6 Verifikation"/]
    Dev -->|DB-Schema ändern| F7[/"§7 Schema-Änderung"/]
    Dev -->|Etwas ist kaputt| F8[/"§8 Debugging"/]

    F3 --> F4[/"§4 Lauf + Report"/]
    F4 --> F5
```

---

## 2. Dev-Stack (Feature-Entwicklung)

Der Alltagsfall. `pnpm dev` fährt Web, API und Worker parallel mit Hot-Reload.

**Wichtig:** Der Seed muss vor dem Worker laufen — Details in §3, die Falle ist dieselbe.

```mermaid
flowchart TD
    A([Start]) --> B{"Container laufen?<br/>docker compose ps"}
    B -->|nein| C["docker compose up -d"]
    B -->|ja| D
    C --> D["pnpm install<br/><i>nur bei geänderten Deps</i>"]
    D --> E["pnpm seed"]
    E --> F["pnpm dev"]
    F --> G(["Web :10001<br/>API :10002<br/>Worker :10003"])

    style E fill:#4a7,color:#fff
```

```bash
docker compose up -d          # Infrastruktur (postgres, redis, pubsub, prometheus, grafana)
pnpm seed                     # Schema + Test-Event + Redis-Counter + Pub/Sub-Ressourcen
pnpm dev                      # Web + API + Worker parallel (Turbo)
```

> `pnpm dev` fährt `fastify start -P` (pino-pretty) plus `tsc-watch`. Für Lasttests ist das **ungeeignet** — siehe §3.

**Task:** `dev:stack up` · **Button:** `Dev Stack` — fragt zuerst das Env-Profil ab (`dev` / `test`) und reicht es an Seed und Services durch.

---

## 3. Lasttest-Stack hochfahren (gebauter Stand)

> **Seit Phase 5.3 wird nur gegen den Cluster gemessen** ([§4](#messlauf-gegen-den-cluster), ADR-047). `spike:report` liest Service-Metriken über Prometheus im Cluster und prüft Pods per `kubectl`; gegen Host-Prozesse läuft es nicht mehr. Dieser Abschnitt beschreibt den Host-Prozess-Stack für Diagnose außerhalb des Clusters.

Für belastbare Messungen dürfen API und Worker **nicht** im Dev-Modus laufen: `-P` schaltet pino-pretty ein (synchroner, Event-Loop-blockierender Log-Transform), und der `tsc-watch`-Watcher konkurriert um dieselben Cores wie k6, Postgres und Redis. Ein FS-Event mitten im Lauf triggert sogar einen Rebuild.

`start:loadtest` baut einmal und startet `fastify start` ohne `-P`. `NODE_ENV`, `LOG_LEVEL` und `DISABLE_REQUEST_LOGGING` kommen aus dem Profil (in den Lastprofilen `production` / `warn` / `true`), nicht mehr als CLI-Flag: `-o` uebergibt die `options` aus `app.ts` an fastify-cli, und die lesen das Schema.

Das **Web** startet dagegen bewusst im Dev-Modus (`vite`, :10001, ADR-039): es liegt nicht im Lastpfad — k6 spricht ausschließlich die API an — und dient nur zur Beobachtung während des Laufs, wo Hot-Reload nützlicher ist als ein Produktions-Build.

```mermaid
flowchart TD
    A([Start]) --> B{"docker inspect<br/>hfts-postgres hfts-redis hfts-pubsub"}
    B -->|nicht alle true| C["docker compose up -d"]
    B -->|alle true| D
    C --> D["<b>pnpm seed</b><br/><i>legt Topic + Subscription an</i>"]
    D --> E["API + Worker + Web parallel starten<br/><i>je eigenes Terminal, laufen dauerhaft</i>"]
    E --> F(["Stack läuft<br/><i>Terminals offen lassen!</i>"])

    F --> G["stack:wait-ready<br/>curl :10002 + :10003<br/><i>Timeout 240s</i>"]
    G --> H{bereit?}
    H -->|ja| I(["bereit für §4"])
    H -->|nein| J["nennt den Port ohne Listener<br/>Exit 1"]

    style D fill:#4a7,color:#fff
    style G fill:#e8a,color:#fff
    style J fill:#c55,color:#fff
```

```bash
pnpm seed                                   # ZUERST — sonst scheitert der Worker
pnpm --filter api    run start:loadtest     # :10002 — eigenes Terminal, offen lassen
pnpm --filter worker run start:loadtest     # :10003 — eigenes Terminal, offen lassen
pnpm --filter web    run dev                # :10001 — Dev-Modus, nur zur Beobachtung

# in einem weiteren Terminal:
until curl -sf -o /dev/null localhost:10002/metrics \
   && curl -sf -o /dev/null localhost:10003/metrics; do sleep 2; done
```

**Tasks:** `loadtest:stack up`, danach `stack:wait-ready` · **Button:** `LT Stack` — fragt zuerst das Env-Profil ab (`browse-and-buy-full-speed` / `browse-and-buy-human-pace` / `buy-only-full-speed`); dasselbe Profil versorgt Provisionierung **und** Services, sodass Generator und Backend nicht mehr mit verschiedenen Annahmen laufen können. (Für `stack:wait-ready` gibt es keinen eigenen Button — der `Spike Report`-Button prüft die Bereitschaft selbst; einzeln über die Task-Liste aufrufbar.)

> **`LT Stack` setzt den Zustand nicht zurück.** Es provisioniert nur Schema, Topic und Subscription — idempotent und gefahrlos wiederholbar. Der Reset gehört unmittelbar vor die Last und läuft deshalb in `Spike Report` (Begründung in §4). Wer zwischendurch einen sauberen Stand ohne kompletten Lauf will, nimmt den Button `Reset` (Task `stack:reset`).

> **Wenn VS Code das Profil mehrfach abfragt:** `loadtest:services` startet API, Worker und Web parallel, und jeder dieser Tasks referenziert den Input. VS Code löst denselben Input pro Lauf normalerweise einmal auf. Fragt es dennoch mehrfach, überall dasselbe Profil wählen — oder die Services einzeln mit `HFTS_ENV=<profil> pnpm --filter <service> run start:loadtest` starten.

### Warum der Readiness-Check ein eigener Schritt ist (Falle 4)

Die Services **besitzen ihre Terminals** und laufen dauerhaft. Daraus folgt zweierlei:

- `dependsOrder: "sequence"` wartet, bis jeder Task **beendet** ist. Ein Server endet nie, also darf er nur der **letzte** Schritt einer Sequenz sein — sonst startet nichts danach mehr. Symptom eines solchen Fehlers: Port 10002 belegt, 10003 frei.
- `isBackground: true` ändert das **nicht**. VS Code hält einen Hintergrund-Task erst dann für „fertig genug", wenn ein `problemMatcher` mit `background.endsPattern` eine Bereitschafts-Zeile erkennt — und genau die gibt es hier nicht (Falle 2: `LOG_LEVEL=warn` unterdrückt sie).

Deshalb endet `loadtest:stack up` mit den Services, und die Bereitschaft prüft ein separater Schritt. `loadtest:run+report` hat ihn als ersten Schritt eingebaut — ein Klick auf `Spike Report` scheitert damit sofort und verständlich, statt erst die Datenbank zurückzusetzen (§4).

> **Nicht per `nohup` abkoppeln.** Naheliegend wäre, die Services via `( nohup … & )` zu starten, damit die Sequenz weiterläuft. Das funktioniert hier **nicht**: VS Code beendet beim Wiederverwenden des Terminals die **Prozessgruppe** des Task-Shells, und `nohup` schützt nur gegen `SIGHUP`, nicht gegen ein `kill` an die Gruppe. Beobachtet: beide Logdateien blieben 0 Byte — die Prozesse starben, bevor sie das erste pnpm-Banner schreiben konnten.

Wer nur **einen** Service braucht, startet `loadtest:api`, `loadtest:worker` bzw. `loadtest:web` direkt.

#### Das Profil bestimmt alles: `HFTS_ENV`

Seit [ADR-034](decisions/ADR-034-ein-profil-ist-eine-datei-keine-impliziten-defaults.md)
gibt es keine `.env` und keine Defaults mehr. Welche Konfiguration gilt, steht in
genau einer Variable, und die Werte stehen in genau einer Datei:

```bash
HFTS_ENV=browse-and-buy-human-pace pnpm --filter api run start:loadtest
HFTS_ENV=browse-and-buy-human-pace pnpm --filter worker run start:loadtest
HFTS_ENV=browse-and-buy-human-pace pnpm spike:report
```

Verfügbare Profile: `dev`, `test`, `ci`, `browse-and-buy-full-speed`,
`browse-and-buy-human-pace`, `buy-only-full-speed` — je eine Datei unter
`packages/env/profiles/`. Die Lasttest-Namen folgen dem Schema
`<Traffic-Mix>-<Tempo>`: was die Last tut (browsen + kaufen vs. nur kaufen)
und wie schnell (Maschinentempo vs. menschliche Denkzeit); Details in
[load-tests/README.md](../load-tests/README.md#lastprofile-load_profile).
Die frühere Zweiteilung in
„Service-Env" und „Spike-Env" entfällt: dieselbe Datei versorgt beide, weil sie
sowohl `CHECKOUT_PENDING_TIMEOUT_SECONDS` als auch `SEED_CAPACITY` und die
k6-Knöpfe trägt. Damit verschwindet auch die Falle, dass ein Wert im Manifest
steht, den die laufenden Prozesse nie gesehen haben.

Fehlt `HFTS_ENV` oder ist es vertippt, startet nichts und die Meldung
zählt die verfügbaren Profile auf. `pnpm run debug:env` prüft, dass jedes Profil
vollständig ist.

Warum das Human-Pace-Profil (früher `funnel`) Batch 5000 statt 1000 fährt:
[Phasennotiz 4.10](notes/phases/phase-4-10-checkout-expiry.md#reaper-dimensionierung-fuer-das-funnel-profil).

### Vier Fallen, die hier real aufgetreten sind

```mermaid
flowchart LR
    subgraph P1["Falle 1 — Reihenfolge"]
        A1["Worker startet<br/>vor dem Seed"] --> A2["Subscription<br/>does not exist"]
        A2 --> A3["Worker konsumiert nichts:<br/>available sinkt,<br/>0 abgeschlossene Orders"]
    end
    subgraph P2["Falle 2 — Readiness"]
        B1["Warten auf<br/>'Server listening'"] --> B2["Zeile ist Info-Level,<br/>erscheint bei LOG_LEVEL=warn nie"]
        B2 --> B3["Task hängt<br/>für immer"]
    end
    subgraph P3["Falle 3 — Aufräumen"]
        C1["pkill auf<br/>pnpm-Wrapper"] --> C2["node-Prozess lebt weiter"]
        C2 --> C3["Port 10002/10003<br/>bleibt belegt"]
    end
    subgraph P4["Falle 4 — Sequenz"]
        D1["Server-Task in<br/>dependsOrder: sequence"] --> D2["Task endet nie"]
        D2 --> D3["Sequenz bleibt stehen:<br/>10002 belegt, 10003 frei"]
    end

    style A2 fill:#c55,color:#fff
    style B3 fill:#c55,color:#fff
    style C3 fill:#c55,color:#fff
    style D3 fill:#c55,color:#fff
```

1. **Seed vor dem Worker.** Der Pub/Sub-Emulator verliert Topic und Subscription beim Container-Neustart, und die Plugins sind seit #9/ADR-028 reine Runtime-Clients — der Worker scheitert hart mit `Subscription does not exist (resource=buy-ticket-worker)`. Reseed _im Betrieb_ ist inzwischen idempotent (Todo #242), die Boot-Reihenfolge bleibt trotzdem Pflicht.
2. **Readiness per HTTP-Poll, nicht per Log-Pattern.** Ein `problemMatcher.background.endsPattern` auf „Server listening" greift nicht: die Zeile ist Info-Level und erscheint bei `LOG_LEVEL=warn` gar nicht.
3. **Beim Aufräumen den Port killen, nicht das Prozessmuster.** `pkill` auf das pnpm-Wrapper-Pattern beendet nur den Wrapper; der `node`-Prozess hält den Port weiter. Und: **einmal killen genügt nicht** — es können mehrere Listener bzw. ein Wrapper mit Kind auf demselben Port hängen. Deshalb alle PIDs, mit Wiederholung, `SIGKILL`-Eskalation und Endkontrolle.
4. **Kein blockierender Task in einer Sequenz** — siehe Abschnitt oben.

### Zwei-Maschinen-Setup (Generator getrennt vom SUT)

Co-located Läufe messen den Generator mit: im Lauf vom 2026-08-03 nutzte das
SUT ~1,3 von 11 Cores, den Rest fraß k6 — die 57,9 % dropped iterations waren
Generator-Contention, keine Systemgrenze. Für Baseline C (REQ-P01, 5k RPS
sustained) läuft k6 deshalb auf dem Ryzen-PC und das SUT allein auf dem
MacBook ([Hintergrund](notes/backlogs/local-generator-split.md)).

**Topologie:** Das MacBook bleibt SUT **und** Orchestrator — `spike:report`
zieht die Zustands-Snapshots per `docker exec` aus `hfts-postgres`/`hfts-redis`
und muss deshalb dort laufen, wo die Container sind. Der PC ist reiner
Lastgenerator. **Ethernet ist Pflicht** (Direktkabel oder Router-LAN); WLAN
nur als Fallback — die 2,7–4,4 % Transportfehler der co-located Läufe würden
über einen WLAN-Hop eher wachsen.

**SUT auf der LAN-IP starten:** Die Bind-Adresse ist Host-Topologie, keine
Workload-Konfiguration — sie steht deshalb **nicht** im Env-Profil, sondern
inline vor dem Startbefehl. (Technisch ginge es seit ADR-045: der
`--import @repo/env/preload` im Startbefehl lädt das Profil, bevor fastify-cli
seine `FASTIFY_*`-Argumente parst, und `FASTIFY_CLOSE_GRACE_DELAY` nutzt genau
das. Die Bind-Adresse bleibt trotzdem draußen, weil sie zum Host gehört und
nicht zum Profil.) Co-located Läufe bleiben damit unverändert auf localhost.

```bash
ipconfig getifaddr en0                    # die <mac-ip> für BASE_URL auf dem PC
FASTIFY_ADDRESS=0.0.0.0 HFTS_ENV=browse-and-buy-full-speed pnpm --filter api    run start:loadtest
FASTIFY_ADDRESS=0.0.0.0 HFTS_ENV=browse-and-buy-full-speed pnpm --filter worker run start:loadtest
```

Beim ersten Start fragt die macOS-Firewall, ob `node` eingehende Verbindungen
annehmen darf — **Erlauben**, sonst kommt vom PC nichts an. Der Dialog kommt
pro Binary erneut, also nach jedem Node-Wechsel über nvm.

**Fremdcontainer stoppen:** In Baseline B liefen envoy/mysql/redis/
static-server anderer Projekte mit und drückten den Load Average auf 21,95
bei 11 Cores. Vor dem Lauf muss die Liste der Nicht-`hfts-*`-Container leer
sein:

```bash
docker ps --format '{{.Names}}' | grep -v '^hfts-'   # erwartete Ausgabe: nichts
```

**Listen-Backlog anheben (Hygiene, keine Ursache):** macOS deckelt die
Accept-Queue jedes Listeners auf `kern.ipc.somaxconn` (Default 128); Nodes
eigener Backlog-Wunsch (511) wird darauf gekappt, fastify-cli kennt keinen
Backlog-Parameter. Vor dem Lauf setzen (nicht persistent, nach einem Reboot
erneut); der Task `loadtest:split-check` prüft den Wert mit:

```bash
sudo sysctl -w kern.ipc.somaxconn=1024
```

Was das **nicht** löst: die 15-s-Spitzen in `http_req_connecting` und die
Connect-Timeouts auf dem Buy-Bein. Baseline F hat sie mit 128 **und** mit 1024
gesehen (Runde 2: 80 116 `connectex … did not properly respond`, alle in der
Verkaufsphase). Ursache ist der **eine Core des API-Prozesses**: bei 1,02–1,05
Cores kommt die Event-Loop mit `accept()` nicht mehr hinterher, dann ist die
Queue-Länge egal. Die lokale Decke liegt bei ~9k Kauf-Iterationen/s (≈13k RPS
mit Reads); mehr gibt es nur mit mehreren API-Prozessen — Phase 5.2. Ein
Generator, der oberhalb der Decke anbietet, liefert immer `degraded`: entweder
als Drops (kleiner VU-Deckel) oder als Latenz (großer VU-Deckel), siehe
[Baseline F](reports/baseline-f-2026-08-26/LOAD-TEST-REPORT-2026-08-26.md).

**Readiness vom PC prüfen** (Einzelrequests, kein Lasttest):

```bash
curl http://<mac-ip>:10002/metrics   # API
curl http://<mac-ip>:10003/metrics   # Worker
```

**Task/Button:** `loadtest:stack up` (Button `LT Stack`) fragt neben dem Profil
auch die **Topologie** ab — „Zwei-Maschinen-Setup" wählt `FASTIFY_ADDRESS=0.0.0.0`,
„co-located" bleibt localhost.

Die Gegenseite steht im nächsten Abschnitt; der Lauf selbst in
[§4, Zwei-Maschinen-Lauf](#zwei-maschinen-lauf-k6-auf-dem-generator-pc).

### Generator-Host einrichten (Windows-PC)

Einmalige Einrichtung des Ryzen-PC als Lastgenerator — Windows-nativ, kein
WSL. Alle ssh-Kommandos vom Mac laufen auf dem PC durch **cmd.exe**, deshalb
Repo-Pfad ohne Leerzeichen und Pfade mit Forward-Slashes.

1. **k6 installieren**, Version an den Mac gepinnt (v2.x — `k6 version` auf
   beiden Seiten vergleichen; der Preflight des Split-Laufs prüft das):

   ```powershell
   winget install k6 --version <wie am Mac>     # oder: choco install k6 --version=<wie am Mac>
   ```

2. **OpenSSH-Server aktivieren** (PowerShell als Administrator):

   ```powershell
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Start-Service sshd
   Set-Service -Name sshd -StartupType Automatic
   ```

3. **ssh-Key vom Mac hinterlegen:** Public Key (`~/.ssh/id_ed25519.pub`) auf
   dem PC nach `%USERPROFILE%\.ssh\authorized_keys` — bei einem Konto mit
   Admin-Rechten stattdessen `C:\ProgramData\ssh\administrators_authorized_keys`
   (Windows-OpenSSH-Sonderfall). Probe vom Mac, prüft Login **und** PATH:

   ```bash
   ssh <user>@<pc-ip> k6 --version
   ```

4. **Repo klonen — gleicher Commit wie auf dem Mac**, Pfad ohne Leerzeichen:

   ```powershell
   git clone <repo-url> C:/hfts
   git -C C:/hfts checkout <commit-des-laufs>
   ```

5. **Konnektivität zum SUT prüfen** (Einzelrequest, kein Lasttest):

   ```powershell
   curl http://<mac-ip>:10002/metrics
   ```

Danach den Lauf vom Mac starten:
[§4, Zwei-Maschinen-Lauf](#zwei-maschinen-lauf-k6-auf-dem-generator-pc).

#### Manueller Fallback (ohne Orchestrator)

Wenn der ssh-Spawn klemmt, lässt sich die Last von Hand fahren. Auf dem PC
(alle `-e`-Werte aus `packages/env/profiles/<profil>.env`, `BASE_URL` auf die Mac-IP):

```powershell
cd C:/hfts
k6 run --address 0.0.0.0:6565 --summary-export phase-a-summary.json ^
  -e BASE_URL=http://<mac-ip>:10002 -e EVENT_ID=00000000-0000-4000-8000-000000000000 ^
  -e LOAD_PROFILE=browse-and-buy-full-speed -e CHECKOUT_SHARE=0.4 -e PAY_RATE=0.88 -e CANCEL_RATE=0.08 ^
  -e THINK_TIME_KIND=none -e THINK_TIME_MIN=0 -e THINK_TIME_MAX=0 -e THINK_TIME_MEAN=0 ^
  -e THINK_TIME_SIGMA=0 -e CHECKOUT_POLL=false -e CHECKOUT_POLL_MAX_ATTEMPTS=10 ^
  -e CHECKOUT_POLL_INTERVAL=1 -e K6_WARMUP_RATE=1000 -e K6_TARGET_RATE=10000 -e K6_MAX_VUS=16000 ^
  -e K6_PREALLOCATED_VUS=200 -e K6_COOLDOWN_RATE=1000 -e K6_COOLDOWN_MAX_VUS=5000 ^
  load-tests/spike-phase-a.js
```

Stop beim Ausverkauf (vom Mac; auf k6 v2.0.0 endet der Lauf mit Exit 103,
die Summary wird geschrieben) — hängt k6 danach, auf dem PC
`taskkill /F /IM k6.exe`:

```bash
curl -X PATCH -H 'Content-Type: application/json' \
  -d '{"data":{"type":"status","id":"default","attributes":{"stopped":true}}}' \
  http://<pc-ip>:6565/v1/status
```

Summary auf den Mac holen und auswerten:

```bash
scp <user>@<pc-ip>:C:/hfts/phase-a-summary.json artifacts/load-tests/<run-id>/k6/
pnpm spike:analyze -- artifacts/load-tests/<run-id>
```

> **Was dem manuellen Pfad fehlt:** Reset/Seed unmittelbar vor der Last,
> Vorher/Nachher-Snapshots (PostgreSQL, Redis, `/metrics`), Drain-Beleg und
> Manifest — genau die Belege, die die Benchmark-Validität tragen. Ein
> manueller Lauf taugt als Smoke-/Debug-Pfad, nicht als zitierbare Baseline.

### Herunterfahren

```bash
for p in 10001 10002 10003; do
  for attempt in 1 2 3; do
    PIDS=$(lsof -nP -tiTCP:$p -sTCP:LISTEN 2>/dev/null)
    [ -z "$PIDS" ] && break
    kill $PIDS 2>/dev/null; sleep 2
  done
  PIDS=$(lsof -nP -tiTCP:$p -sTCP:LISTEN 2>/dev/null)
  [ -n "$PIDS" ] && kill -9 $PIDS 2>/dev/null      # Eskalation
  lsof -nP -iTCP:$p -sTCP:LISTEN >/dev/null 2>&1 \
    && echo "Port $p NOCH belegt" || echo "Port $p frei"
done
```

**Task:** `loadtest:stack down` · **Button:** `LT Stop`

---

## 4. Lasttest fahren

### Messlauf gegen den Cluster

Jeder Lauf braucht eine ausdrückliche Freigabe. Ablauf mit Prüfpunkten:

```bash
docker compose up -d                                   # Postgres, Redis, Pub/Sub, Redis-Exporter
kubectl --context kind-hfts get pods                   # api 3×, worker, web, prometheus, grafana, renderer: 1/1 Running
HFTS_ENV=<profil> pnpm k8s:profile                     # API + Worker auf das Profil des Laufs, wartet auf den Rollout
curl -s localhost:10000/api/tickets/00000000-0000-4000-8000-000000000000/availability   # Gateway antwortet
HFTS_ENV=<profil> pnpm spike:report                    # co-located; Split: Button `Spike Split`
```

- **Preflight** (vor jedem Reset): Werkzeuge und Compose-Container, dann je
  Deployment `ready == updated == desired`, das Profil im Pod-Template gleich
  `HFTS_ENV`, und Prometheus scrapt genau so viele Pods. Dazu ein Abruf durch
  das Gateway. Direkt nach `k8s:profile` terminieren die alten Pods noch und
  werden weiter gescrapt; der Preflight wartet bis zu 90 s, bis der Cluster
  steht. Fehlt danach ein Pod oder läuft ein anderes Profil, endet der Lauf mit
  Exit 1 und dem Befehl zur Behebung — nichts ist zurückgesetzt.
- **Reset** leert die Prometheus-TSDB über die Admin-API; die Messkette wartet
  danach, bis jeder Pod frisch gescrapt ist, und nimmt erst dann den
  Vorher-Snapshot.
- **Snapshots** sind die Serien aller Pods eines Jobs aus Prometheus
  (`metrics/api-*.prom` zeigen jede Serie mit ihrem Pod als `instance`).
  `health.json` hält die Pod-Namen vor und nach dem Lauf fest; ändern sie sich,
  warnt die Konsole, weil ein neu gestarteter Pod seine Zähler bei 0 beginnt.
- Zurück auf das Entwicklungsprofil: `HFTS_ENV=dev pnpm k8s:profile`.

Zwei Varianten. `spike` fährt nur die Last, `spike:report` sammelt zusätzlich alle Belege und erzeugt den Report — das ist der Standard für jede Messung, die man später zitieren will.

```mermaid
flowchart TD
    A([Stack bereit, §3]) --> B{"Nur Last<br/>oder Belege?"}

    B -->|nur Last| C["pnpm spike"]
    B -->|Belege + Report| D["pnpm spike:report"]

    D --> D0["<b>Preflight</b><br/>Tools + Container,<br/>Pods bereit, gescrapt, Profil?"]
    D0 -->|"nicht bereit"| DX["Exit 1 mit Befehl —<br/><b>nichts</b> zurückgesetzt"]
    D0 -->|ok| D1["<i>ab hier wird State mutiert</i>"]
    D1 --> D2["reset<br/><i>Queue-Purge + TRUNCATE +<br/>opensAt + Prometheus-TSDB-Wipe</i>"]
    D2 --> D3["Snapshots VORHER<br/>Prometheus (alle Pods), DB, Redis"]
    D3 --> D4["Phase A<br/>1k → 10k RPS<br/><i>Stop bei Plateau</i>"]
    D4 --> D5["Phase B<br/>1k RPS Cool-Down"]
    D5 --> D6["Drain<br/><i>published − completed − failed</i>"]
    D6 --> D7["Snapshots NACHHER"]
    D7 --> D8["Analyse + Report"]
    D8 --> E[("artifacts/load-tests/&lt;run-id&gt;/")]

    C --> C1["Phase A → Phase B"]
    C1 --> C2(["keine Artefakte"])

    E --> F{"stopReason?"}
    F -->|sold-out| G["echter Ausverkauf"]
    F -->|stalled| H["<b>KEIN</b> Ausverkauf —<br/>Inventar war noch da"]

    style D fill:#4a7,color:#fff
    style H fill:#c55,color:#fff
    style DX fill:#c55,color:#fff
```

> **`reset` ist destruktiv:** es verwirft den Pub/Sub-Rückstand, macht `TRUNCATE`, setzt die Redis-Counter zurück und löscht die Prometheus-TSDB. Deshalb prüft der Preflight **vorher**, ob jeder Pod bereit und gescrapt ist — laufende Container beweisen das nicht. Ohne diese Prüfung setzte ein Lauf gegen einen nicht bereiten Stack erst alles zurück und brach dann ab.
>
> **Warum der Reset hier steht und nicht beim Stack-Start:** `opensAt` wird als `Date.now() + SALE_OPENS_IN_SECONDS` geschrieben. Läge der Reset im `LT Stack`-Button, wäre das Sale-Unlock-Fenster längst verstrichen, bis die Services gebaut sind und der Lauf startet — k6s Warm-up-Phase erwartet dort aber `425 Too Early`. `LT Stack` provisioniert deshalb nur (Schema, Topic, Subscription), der Lauf resettet selbst.
>
> **Warum der Reset die Queue leert:** unbestätigte Nachrichten eines abgebrochenen Laufs überleben sonst den `TRUNCATE`. Ihre `orderId`s kennt die Datenbank danach nicht mehr, der Worker persistiert sie also als neue Verkäufe ohne zugehörige Reservierung — das verletzt die Capacity-Invariante und setzt den Lauf auf `system=fail`, ohne dass am System etwas falsch wäre. Ein `seek` auf „jetzt" bestätigt den Rückstand, ohne die Subscription zu löschen (das würde einen laufenden Worker abhängen).

```bash
pnpm spike                    # nur Last (kein Report)
pnpm spike:report             # Standard: Last + alle Belege + Report

# Varianten
SALE_OPENS_IN_SECONDS=0 pnpm spike:report    # sofort offen statt 60s Vorlauf
HFTS_ENV=browse-and-buy-human-pace pnpm spike:report   # menschliche Denkzeit + Ablauf/Reaper/410
HFTS_ENV=buy-only-full-speed pnpm spike:report         # nur buy→pay, keine Availability-Reads
HFTS_ENV=smoke-test pnpm spike:report        # 10k Tickets, sofort offen, alles zahlt, ~3 min — zaehlt die Messkette richtig?
K6_PROMETHEUS_RW=true pnpm spike             # k6-Metriken live in Grafana (s. u.)
```

> **k6-Remote-Write ist standardmäßig aus.** Der Report liest keine k6-Serien aus Prometheus — alle Queries gehen gegen `job="api"`/`job="worker"`. Das Remote-Write diente nur dem Live-Blick, trieb Prometheus aber auf 5,5 GiB bis zum `503` und nahm dabei genau die Daten mit, die der Report braucht.

**Task:** `loadtest:run+report` — fragt das Env-Profil ab (`browse-and-buy-full-speed` / `browse-and-buy-human-pace` / `buy-only-full-speed`, s. [load-tests/README.md](../load-tests/README.md#lastprofile-load_profile)) und prüft vorher die Bereitschaft · **Button:** `Spike Report`. Die Auswertung aus §5 läuft am Ende des Laufs automatisch mit.

**Task:** `loadtest:smoke` · **Button:** `Smoke` — derselbe Ablauf mit festem Profil `smoke-test` und ohne Rückfrage (10k Tickets, alles zahlt, ~3 min; prüft nur, ob die Messkette richtig zählt). Das Profil setzt `EXPORT_GRAPHS=false` und `SAVE_ARTIFACTS=false`: keine Panel-PNGs, und die Rohbelege landen im Temp-Verzeichnis statt in `artifacts/load-tests/` — das Urteil auf der Konsole ist das Ergebnis. Gegen den Cluster: **Task** `loadtest:smoke (cluster)` · **Button** `Smoke Cluster` — setzt die Pods per `k8s:profile` auf `smoke-test` und fährt den Lauf über den Gateway-Eingang, ohne Tunnel.

**Messlauf gegen den Cluster per Button:** erst **Task** `k8s:stack up` · **Button** `Cluster Up` — Compose-Datastores, `provision` (dev) und `docker:build`; ohne Cluster dann `kind:up`, sonst eigene Images laden, Overlay anwenden und API/Worker/Web neu starten; wartet auf Gateway und Prometheus, setzt nichts zurück. Danach **Task** `loadtest:run+report (cluster)` · **Button** `Spike Cluster` — fragt das Env-Profil ab, setzt die Pods per `k8s:profile` darauf und fährt `spike:report` co-located über den Gateway-Eingang.

### Zwei-Maschinen-Lauf (k6 auf dem Generator-PC)

Voraussetzungen: der Cluster aus [Messlauf gegen den Cluster](#messlauf-gegen-den-cluster) (kind bildet den Gateway-Eingang auf `0.0.0.0:10000` ab) und der [eingerichtete Generator-Host](#generator-host-einrichten-windows-pc).

**Der bequeme Weg — Button `Spike Split`** (Task `loadtest:run+report (split)`): liest die vier Split-Werte aus `packages/env/profiles/split.local.env`. Die Datei ist gitignoriert (Host-Topologie — IPs, ssh-User, Remote-Pfad — gehört nicht ins Repo) und wird einmalig aus der Vorlage erzeugt:

```bash
cp packages/env/profiles/split.local.env.example packages/env/profiles/split.local.env
# dann die vier Werte eintragen: K6_SSH_HOST, K6_REST_URL, K6_REMOTE_DIR, BASE_URL
```

Der Direktlink ist persistente Konfiguration (Mac: `networksetup -setmanual`;
PC: `New-NetIPAddress` + Firewall-Regeln + `sshd` auf Automatic) — nach dem
Zusammenstecken ist nichts neu einzurichten. Der Task **`loadtest:split-check`**
(über den `Tasks…`-Button) prüft das in einem Rutsch: Ping zum PC, ssh +
Remote-k6, SUT-Erreichbarkeit.

**Der manuelle Weg** — dieselben Werte inline; Node lässt bereits gesetztes Prozess-Env vor `--env-file` gewinnen, sie stechen also das Profil:

```bash
K6_RUNNER=ssh \
K6_SSH_HOST=<user>@<pc-ip> \
K6_REMOTE_DIR=C:/hfts \
K6_REST_URL=http://<pc-ip>:6565 \
BASE_URL=http://<mac-ip>:10000 \
HFTS_ENV=browse-and-buy-full-speed pnpm spike:report
```

Die Lastform — Raten, VU-Deckel und Stage-Dauern (`K6_WARMUP_SECONDS`, `K6_RAMP_SECONDS`, `K6_SUSTAIN_SECONDS`, `K6_COOLDOWN_SECONDS`) — kommt aus dem Profil und lässt sich auf demselben Weg inline übersteuern (z. B. `K6_MAX_VUS=2000 K6_WARMUP_SECONDS=20`); sie steht im Manifest des Laufs. Vor dem Start druckt `spike:report` den Zeitplan auf der k6-Uhr und die Stage, in die die Verkaufsöffnung fällt.

Der Orchestrator bleibt auf dem Mac (Zustand via `docker exec`, Service-Metriken via Prometheus), startet k6 per ssh auf dem PC (Env-Kontrakt fährt als `-e`-Flags mit, ssh reicht das Prozess-Env nicht weiter), stoppt Phase A beim Sold-out-Plateau über die k6-REST-API (`PATCH /v1/status` — auf k6 v2.0.0 endet der Lauf danach mit Exit 103 und vollständigem Summary-Export) und holt die Remote-Summaries per scp an die gewohnten lokalen Pfade; Analyse und Goldens merken vom Split nichts. Die k6-Konsolenausgabe beider Phasen (`Insufficient VUs`, `dial tcp … i/o timeout`, Threshold-Meldungen) liegt zusätzlich zum Terminal als `k6/phase-a.log` und `k6/phase-b.log` im Run-Ordner. Der Preflight prüft lokal `node`/`pnpm`/`ssh` statt `k6` und remote `ssh <host> k6 --version` (Pin auf v2.x, passend zur lokalen Version).

> **Wenn der Stop nicht zustellbar ist** (Netz weg, REST-Port zu): der SIGKILL-Fallback des Orchestrators trifft nur den lokalen ssh-Prozess. Ein weiterlaufendes k6 auf dem PC beenden: `taskkill /F /IM k6.exe`.

---

## 5. Auswertung (braucht keinen laufenden Stack)

Die Pipeline trennt Erhebung und Analyse: `spike:report` schreibt Rohartefakte, `spike:analyze` ist **rein** — kein Netz, keine DB. **Die Artefakte sind die Schnittstelle, nicht der Prozess.** Ein Lauf lässt sich also auch später und von jemand anderem interpretieren, und nach einer Änderung an der Analyse-Logik jederzeit neu auswerten.

```mermaid
flowchart TD
    A[("artifacts/load-tests/&lt;run-id&gt;/")] --> B["pnpm spike:analyze -- &lt;run-dir&gt;"]
    B --> C["derived.json + report.md<br/><i>deterministisch, idempotent</i>"]

    C --> D{"benchmark<br/>validity?"}
    D -->|valid| E["Kapazität zitierbar"]
    D -->|degraded| F["mit Vorbehalt"]
    D -->|invalid| G["<b>keine</b> Kapazitätsaussage<br/>z.B. dropped &gt; 5%"]

    C --> H{"system<br/>result?"}
    H -->|pass| I["Invarianten halten"]
    H -->|fail| J["Invariante verletzt"]
    H -->|inconclusive| K["Drain unvollständig"]

    C --> L["pnpm spike:compare -- &lt;a&gt; &lt;b&gt;"]
    L --> M{"kompatibel?"}
    M -->|nein, Exit 3| N["verweigert den Vergleich<br/><i>z.B. andere Kapazität</i>"]
    M -->|ja| O["Deltas"]

    style B fill:#4a7,color:#fff
    style G fill:#c55,color:#fff
```

```bash
pnpm spike:analyze -- artifacts/load-tests/<run-id>          # rein, offline
pnpm spike:compare -- <baseline-dir> <candidate-dir>         # Exit 3 = unvergleichbar
pnpm spike:report:test                                       # Unit-/Golden-Tests der Pipeline
```

Bestehende Baselines: `docs/reports/baseline-a-2026-07-14/`, `docs/reports/baseline-b-2026-07-26/`

**Tasks:** `loadtest:analyze` und `loadtest:compare` (fragen nach den Verzeichnissen) · **kein Button** — `spike:report` wertet am Ende jedes Laufs selbst aus; diese Tasks sind für nachträgliche Re-Analysen und Vergleiche da

### Grafana-Panels als PNG exportieren (statt Screenshots)

Grafana rendert Panels serverseitig — der Container `hfts-grafana-renderer` liefert `GET /render/d-solo/<uid>/<slug>?panelId=…` als PNG. `spike:report` ruft das am Ende jedes Laufs automatisch auf: **alle** Panels **aller** Dashboards, jeweils mit Titel und Legende, für das Fenster `workloadStartedAt − 60 s … drainEndedAt + 30 s`, nach `artifacts/load-tests/<run-id>/grafana/` plus `index.md` als Galerie (ADR-030).

```bash
pnpm spike:graphs                       # letzter Run, Fenster aus dessen manifest.json
pnpm spike:graphs -- --run <run-id>      # anderer Run, ebenfalls aus dem Manifest
pnpm spike:graphs -- --range '{"from":"2026-07-27 16:19:00","to":"2026-07-27 16:31:00"}'
pnpm spike:graphs -- --from now-30m --to now --out /tmp/graphs
EXPORT_GRAPHS=false pnpm spike:report     # Export im Lauf abschalten
```

- **Zeitangaben ohne Zone** werden in `--tz` gelesen (Default `Europe/Vienna`) — genau das Format, das die Grafana-Zeitauswahl ausgibt. Sie als UTC zu lesen hätte jedes Bild still um den lokalen Offset verschoben.
- **`--range`** nimmt den JSON-Block der Zeitauswahl unverändert; `now-…` und Epoch-Millisekunden gehen ebenfalls.
- Weitere Knöpfe: `--width` (1200), `--height` (500), `--scale` (2), `--theme` (`dark`), `--concurrency` (3), `--url` (`http://localhost:10008`). Gauges bekommen automatisch eine schmalere, flachere Fläche — sie haben keine Zeitachse und keine Legende.
- Der Export im Lauf ist **best effort**: fehlt der Renderer, warnt `spike:report` und der Lauf bleibt gültig — die Zahlen liegen ohnehin als Rohartefakte auf der Platte. Nachholen: `pnpm spike:graphs`.

**Task:** `loadtest:export-graphs` (fragt nach dem Zeitraum)

---

## 6. Verifikation vor dem Commit

```mermaid
flowchart TD
    A([Änderung fertig]) --> B{"Wie tief?"}

    B -->|schnell| C["pnpm verify:quick"]
    B -->|vor Push/PR| D["pnpm verify:all"]

    C --> C1["format:check"] --> C2["debug:all<br/><i>Guardrails</i>"] --> C3["lint"] --> C4["check-types"] --> C5["test"]
    D --> D1["… wie quick …"] --> D2["test:ci<br/><i>Coverage</i>"] --> D3["build"]

    C5 --> E{"grün?"}
    D3 --> E
    E -->|ja| F([commit])
    E -->|nein| G["pnpm format<br/>dann Ursache fixen"]
    G --> B

    style C fill:#4a7,color:#fff
    style D fill:#e8a,color:#fff
```

```bash
pnpm verify:quick   # format:check + debug:all + lint + check-types + test
pnpm verify:all     # + test:ci (Coverage) + build
pnpm format         # Prettier schreiben (bei format:check-Fehlern)
```

> `pnpm test` braucht laufende Container (`hfts-postgres`, `hfts-redis`, `hfts-pubsub`) — der Preflight prüft das und bricht sonst mit klarer Meldung ab.

**Tasks:** `workspace:verify:quick`, `workspace:verify:all` · **Buttons:** `Verify Quick`, `Verify All` (derzeit in `settings.json` auskommentiert)

---

## 7. DB-Schema ändern

**Regel aus `AGENTS.md`:** Bei jeder Schema-Änderung in `packages/db` nicht nur generieren, sondern auch gegen die Ziel-DB anwenden **und** den Effekt in PostgreSQL verifizieren.

```mermaid
flowchart TD
    A["schema.ts ändern"] --> B{"Nur Tabellen/Spalten<br/>oder SQL-Funktion?"}

    B -->|Tabellen/Spalten| C["pnpm --filter @repo/db run db:generate"]
    C --> D["pnpm --filter @repo/db run db:push"]

    B -->|SQL-Funktion| E["Migration in<br/>packages/db/drizzle/ schreiben"]
    E --> F["pnpm db:apply-sql"]
    F --> G["db:push zur Drift-Kontrolle<br/><i>darf keine Änderung zeigen</i>"]

    D --> H["<b>In PostgreSQL verifizieren</b>"]
    G --> H
    H --> I["docker exec hfts-postgres psql …"]
    I --> J["pnpm debug:all<br/><i>Guardrails</i>"]
    J --> K["pnpm verify:quick"]

    style H fill:#e8a,color:#fff
```

```bash
pnpm --filter @repo/db run db:generate    # Migration aus dem Drizzle-Schema
pnpm --filter @repo/db run db:push        # gegen die Ziel-DB anwenden
pnpm db:apply-sql                         # handgeschriebenes SQL (z.B. buy_ticket)

# Verifizieren
docker exec hfts-postgres psql -U postgres -d high_frequency_tickets -c '\d tickets'
docker exec hfts-postgres psql -U postgres -d high_frequency_tickets \
  -tAc "select prosrc from pg_proc where proname='buy_ticket'"
pnpm debug:all
```

**Task:** `db:schema apply` · **Button:** `DB Apply`

---

## 8. Debugging

```mermaid
flowchart TD
    A([Symptom]) --> B{Welches?}

    B -->|"available sinkt,<br/>0 Orders fertig"| C["Worker-Subscription prüfen"]
    C --> C1["pnpm seed<br/>dann Worker neu starten"]

    B -->|"Env/Ports unklar"| D["pnpm debug:runtime"]
    B -->|"Schema-Drift?"| E["pnpm debug:migrations"]
    B -->|"buy_ticket-Contract?"| F["pnpm debug:buy-ticket-contract"]
    B -->|"DB-Hot-Row-Verdacht"| G["pnpm bench:hot-row"]

    B -->|"Metriken/Dashboards"| H["Grafana :10008<br/>Prometheus :10007"]
    H --> H1{"Prometheus<br/>antwortet 503?"}
    H1 -->|ja| H2["OOM durch k6-Remote-Write<br/>→ K6_PROMETHEUS_RW weglassen"]

    B -->|"Effektive Service-Config?"| I["curl :10002/metrics<br/>| grep service_config_info"]

    style C1 fill:#4a7,color:#fff
```

```bash
pnpm debug:all                    # Runtime, Migrationen, Verträge und Doku
pnpm debug:runtime                # aufgelöste Env + Ports
pnpm debug:migrations             # Schema-Drift
pnpm debug:buy-ticket-contract    # Direkt-completed-Insert, kein sold_count-Increment
pnpm bench:hot-row                # Publish-Micro-Bench: Drain-Durchsatz + Lock-Wait
pnpm debug:db:ticket-order-fk     # Live-FK in PostgreSQL prüfen
pnpm debug:db:buy-ticket-function # Live-SQL-Function prüfen

# Effektive Konfiguration der laufenden Services (nicht die des Terminals!)
curl -s localhost:10002/metrics | grep '^service_config_info'
curl -s localhost:10003/metrics | grep '^service_config_info'

# Live-Zustand
docker exec hfts-redis redis-cli GET 'tickets:event:00000000-0000-4000-8000-000000000000:available'
docker exec hfts-redis redis-cli ZCARD 'tickets:event:00000000-0000-4000-8000-000000000000:reservations'
docker exec hfts-postgres psql -U postgres -d high_frequency_tickets \
  -tAc 'select count(*) from orders'
```

Bei Laufzeitmessungen können Turbo-Cache-Hits alte Paketlogs wiedergeben.
Für eine echte Testdauer den Cache umgehen:

```bash
env CI=1 pnpm exec turbo run test --ui=stream --force
/usr/bin/time -p pnpm test
```

Das Repository unterstützt Node 22 und 24; Node 24 ist die primäre Test-Runtime.

**Task:** `debug:all` · **Button:** `Debug All`

---

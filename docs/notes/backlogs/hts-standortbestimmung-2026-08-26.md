# Standortbestimmung: Soll ich neu anfangen?

Geschrieben am 2026-08-26, sechs Monate nach dem ersten Commit (2026-02-24).

---

## Die vier Antworten vorweg

**Soll ich neu anfangen?** Nein.

**Soll ich ein neues, kleineres Projekt mit gleichem Stack machen?** Ja — aber
danach, nicht statt dessen.

**Soll ich dieses Projekt kleiner machen?** Ja, aber durch **Einfrieren**, nicht
durch Löschen.

**Soll ich aufhören, Baseline A–F so ernst zu nehmen, und endlich deployen?**
Ja. Das ist die eigentliche Antwort, und sie ist die einzige, die etwas kostet:
du musst eine selbst gesetzte Anforderung streichen.

Der Rest dieses Dokuments begründet das mit Zahlen aus deinem Repository.

---

## 1. Wie weit über dem Ziel — gemessen, nicht geschätzt

| Bereich                                              |    Zeilen |
| ---------------------------------------------------- | --------: |
| **Produktionscode** (`apps/*/src`, `packages/*/src`) | **4.304** |
| Mess- und Report-Apparat (`scripts/load-test`)       |     5.915 |
| Sonstige Skripte (`scripts/local`, `scripts/debug`)  |     1.766 |
| k6-Lastprofile (`load-tests`)                        |       544 |
| Tests                                                |     7.002 |
| Grafana-Dashboards (JSON)                            |     3.832 |
| Dokumentation (`docs`)                               |     7.477 |

Dazu: **37 ADRs**, **338 Commits**.

Die eine Zahl, die alles sagt:

> **`scripts/load-test/` allein ist mit 5.915 Zeilen größer als das gesamte
> Ticketsystem mit 4.304 Zeilen.**

Das Ding, das Tickets verkauft, macht rund **14 %** des Repositories aus. Die
Apparatur, die misst, ob es Tickets verkauft, macht ein Vielfaches davon.

### Die Zeitachse sagt dasselbe

| Monat       | Commits |
| ----------- | ------: |
| 2026-02     |      21 |
| 2026-03     |      81 |
| 2026-04     |      29 |
| 2026-05     |      17 |
| 2026-06     |       7 |
| **2026-07** | **118** |
| 2026-08     |      65 |

Das System selbst entstand von Februar bis Mai. Im Juni ist das Projekt fast
stehengeblieben — 7 Commits. Dann kommt Juli mit 118 Commits, dem mit Abstand
größten Monat des Projekts, und Juli ist genau der Monat, in dem ADR-023 bis
ADR-031 entstanden: Observability, Report-Automation, Inventory-Integrity-Umbau.

**183 der 338 Commits — 54 % des Projekts — fallen in Juli und August.** In diesen
zwei Monaten ist am verkaufenden System fast nichts dazugekommen. Sie sind fast
vollständig in die Messung geflossen.

### Ehrliche Einordnung

Das System selbst ist **nicht** überbaut. 4.300 Zeilen für Reserve/Pay/Publish
mit atomarem Lua, Ledger, Reaper und idempotentem Worker sind angemessen, eher
schlank. Wer dieses Repository „zu groß" nennt, meint nicht das Produkt.

Überbaut ist die **Beweisführung**. Und zwar nicht ein bisschen, sondern um
etwa den Faktor drei gegenüber dem, was ein Portfolio-Projekt braucht.

---

## 2. Wo genau die Grenze verlief

Feature Creep passiert selten als Kette kleiner Ja-Entscheidungen. Meistens gibt
es **eine** Anforderung, aus der der Rest zwangsläufig folgt. Hier ist es:

> **REQ-P02 — 50.000 Requests pro Sekunde in der Cloud.**

Zieh an diesem Faden und sieh, was alles daran hängt:

- 50k RPS schafft kein einzelner Lastgenerator → **verteilter Generator** (5.7)
- Mehrere Generatoren liefern Teil-Summaries → **Quantil-Merge**, in deiner
  eigenen Notiz „der fachlich harte Teil"
- Eine Zahl wie 50k braucht Beweiskraft → **REQ-P03 Validitäts-Verdicts**
- Verdicts brauchen Regeln → **`report-policy.json`, `report-queries.json`**
- Regeln müssen stabil bleiben → **Golden Tests**
- Läufe müssen vergleichbar sein → **`spike:compare`**, Kompatibilitätsregeln
- Vergleichbarkeit braucht saubere Profile → **ADR-034, ADR-035**
- Der Vergleich braucht eine gültige Referenz → **Baseline A, B, C, D, E, F**
- Evidenz braucht Bilder → **ADR-030, Renderer-Container, 48 PNG-Exporte**
- Ein Generator neben dem SUT verfälscht → **Zwei-Maschinen-Setup mit ssh-Spawn**

Zehn Bauteile, ein Ursprung. Keines davon war eine schlechte Entscheidung _für
sich genommen_ — jedes löst ein echtes Problem, das das vorherige erzeugt hat.
Genau so entsteht Creep: nicht durch dumme Ja's, sondern durch **konsequente
Ja's zu einer Anforderung, die nie geprüft wurde**.

Und die Prüfung fällt eindeutig aus: **Niemand wird deine 50k je verifizieren.**
Wer sich dein Projekt ansieht, liest zehn Minuten README, schaut ein Diagramm an
und klickt vielleicht auf eine Live-URL. Ein Recruiter, ein Lead, ein Kollege —
keiner davon lädt `derived.json` herunter und prüft dein Quantil-Merge.

Was dagegen sofort auffällt: **`terraform/` ist leer.**

---

## 3. Golden Tests — was das ist und woher es kommt

Du hast danach explizit gefragt, also hier die vollständige Antwort.

### Woher der Begriff kommt

Aus der Schallplatten- und Filmproduktion: das **Golden Master** ist die eine
genehmigte Fassung, gegen die alle Kopien geprüft werden. In der Softwaretechnik
kommt der Begriff über zwei Wege:

- **Michael Feathers, „Working Effectively with Legacy Code" (2004)** nennt es
  _Characterization Tests_: Du hast Code, den du nicht verstehst und nicht
  spezifizieren kannst. Also frierst du sein **aktuelles Verhalten** ein — nicht
  weil es richtig ist, sondern damit du merkst, wenn es sich ändert.
- **Approval Testing** (Llewellyn Falco, ApprovalTests) macht daraus ein Muster:
  Der Test schreibt seine Ausgabe in eine Datei, ein Mensch **genehmigt** sie
  einmal, ab dann ist jede Abweichung ein Testfehler.

Der Kern ist immer derselbe: **Du testest nicht auf Korrektheit, sondern auf
Unveränderlichkeit.** Ein normaler Test sagt „das Ergebnis muss 42 sein". Ein
Golden Test sagt „das Ergebnis muss dasselbe sein wie letztes Mal, und wenn nicht,
schau hin und entscheide".

### Warum es sie in _deinem_ Projekt gibt

`scripts/load-test/test/analyze.golden.test.mjs` nimmt eine anonymisierte
Baseline-A-Fixture, lässt die reine Analysepipeline darüberlaufen und vergleicht
`derived.json` und `report.md` gegen genehmigte Dateien.

Der Grund ist konkret und gut: **Dein Report ist Beweismaterial, und du willst
Läufe über Monate hinweg vergleichen.** Wenn du im August den Analyzer änderst und
Baseline A plötzlich anders bewertet wird, weißt du ohne Golden Test nicht, ob
sich das _System_ oder die _Messung_ geändert hat. Das ist die Frage, die eine
Messkette beantworten können muss — sonst ist sie keine.

Man sieht das im Repo auch tatsächlich arbeiten: Beim Drain-Formel-Fix
(`orders_accepted_total` → `payments_confirmed_total`) steht in der Notiz „Goldens
neu genehmigt (nur `paymentsConfirmed`-Zeile + Invarianten-ID, Baseline A bleibt
`system=pass`)". Genau dafür ist das Werkzeug da: Es hat dir gezeigt, **was genau**
sich an der Bewertung geändert hat, und dass die alte Baseline ihr Urteil behält.

### War es gerechtfertigt?

Für eine Messkette, deren Ausgabe du monatelang vergleichst: **ja, das ist das
richtige Werkzeug.** Golden Tests sind hier keine Übertreibung.

Aber — und das ist der Punkt — sie sind nur **notwendig, weil du dich auf formalen
Baseline-Vergleich festgelegt hast**. Streichst du REQ-P02 und den
Kreuzvergleich, brauchst du sie nicht mehr. Sie sind kein eigener Fehler; sie
sind ein Kind desselben Elternteils wie alles andere in der Liste oben.

**Was du daraus mitnehmen solltest:** Golden Tests sind das Standardwerkzeug, wenn
du Code hast, dessen Ausgabe komplex und dessen Korrektheit schwer zu behaupten
ist — Report-Generatoren, Compiler, Serializer, Migrations-Output. Wenn du das
nächste Mal einen Test schreiben willst und merkst „ich kann nicht sagen, was
richtig ist, aber ich will wissen, wenn es sich ändert", dann ist das ein Golden
Test. Das ist die ganze Idee.

---

## 4. Kann man so ein Projekt noch „vollumfänglich" verstehen?

Ehrliche Antwort in zwei Teilen.

**Nein — und das ist kein persönliches Versagen.** Niemand hält 31.000 Zeilen
Code vollständig im Kopf, auch nicht die Leute, die jede Zeile selbst getippt
haben. Professionelle Entwickler verstehen von einer Codebase, in der sie seit
Jahren arbeiten, vielleicht 20–30 % wirklich tief und navigieren den Rest bei
Bedarf. „Ich kenne mich in meiner Codebase nicht aus" ist die Normalerfahrung,
nicht die Ausnahme. Der Unterschied ist nur, dass erfahrene Leute damit
aufgehört haben, sich schlecht zu fühlen.

**Aber** — und hier liegt dein eigentliches Unbehagen — es gibt einen Unterschied
zwischen „ich erinnere mich nicht an die Details" und „ich weiß nicht, warum das
existiert". Das Zweite ist das, was dich stört, und das Zweite ist reparierbar.

### Die Methode: Löschdruck statt Lesen

Lies die Codebase nicht durch. Das funktioniert nicht und du hast es vermutlich
schon versucht. Geh stattdessen Subsystem für Subsystem durch und stelle **eine**
Frage:

> _Wenn ich das lösche — was geht kaputt, und wer würde es merken?_

Drei mögliche Antworten:

- **„Der Kauf funktioniert nicht mehr."** → Das musst du vollständig verstehen.
- **„Ein Report wird hässlicher."** → Behalten, aber du darfst es vergessen.
  Schreib in die Datei, wofür sie da ist, und lass sie in Ruhe.
- **„Nichts."** → Löschen. Ernsthaft.

Das verwandelt ein unerreichbares Ziel („alles verstehen") in ein erreichbares
(„alles **eingeordnet** haben"). Der Unterschied ist emotional riesig und
praktisch entscheidend.

### Was du wirklich beherrschen musst: 1.848 Zeilen

Das ist gemessen, nicht geraten. Der komplette Hot Path inklusive Datenbankschicht:

| Datei                                              |    Zeilen |
| -------------------------------------------------- | --------: |
| `apps/api/src/lib/redis-scripts.ts`                |       211 |
| `apps/api/src/routes/api/tickets/buy.ts`           |       142 |
| `apps/api/src/routes/api/orders/pay.ts`            |       228 |
| `apps/api/src/routes/api/orders/cancel.ts`         |       116 |
| `apps/worker/src/lib/redis-scripts.ts`             |       175 |
| `apps/worker/src/lib/handle-buy-ticket-message.ts` |       207 |
| `apps/worker/src/routes/pubsub-listener.ts`        |       533 |
| `packages/db/src/*.ts`                             |       236 |
| **Summe**                                          | **1.848** |

Das ist ein Wochenende. Zwei konzentrierte Nachmittage, wenn du dir die
Lua-Skripte Zeile für Zeile vornimmst und dir selbst laut erklärst, warum `ZREM`
der Guard ist und was passiert, wenn zwei Pfade gleichzeitig freigeben wollen.

**Das ist auch exakt der Teil, den du in einem Gespräch erklären können musst.**
Niemand fragt dich nach `report-policy.json`. Jeder halbwegs interessierte
Gesprächspartner fragt dich, wie du Overselling verhinderst — und die Antwort
steht in 211 Zeilen, die du selbst entworfen hast.

### Dein Vorteil, den du unterschätzt

Du hast 37 ADRs. Jeder einzelne hält fest, **warum** etwas so ist, welche
Alternativen es gab und was der Preis war. Die meisten Leute in deiner Lage haben
Code ohne Begründung. Du hast Begründung ohne Erinnerung — das ist die deutlich
bessere Ausgangslage, weil Erinnerung wiederherstellbar ist.

`docs/DECISIONS.md` von oben nach unten zu lesen ist eine zweistündige
Rekonstruktion deines eigenen Denkens über sechs Monate. Das ist die wirksamste
einzelne Maßnahme gegen dein Gefühl, und sie kostet einen Abend.

Du hast recht damit, dass das Doku-System das Beste am Projekt ist. Es ist
zusätzlich das Gegenmittel gegen genau das Problem, das du gerade beschreibst.

---

## 5. Warum du nicht neu anfangen solltest

Vier Gründe, in absteigender Wichtigkeit.

### 5.1 Ein Neustart repariert nicht, was kaputt ist

Das Problem ist nicht die Codebase. Das Problem ist die Entscheidungsregel — du
hast es selbst benannt: _„Es war halt zu einfach zu sagen: ja, das machen wir noch
mit."_

Diese Regel reist mit. Ein neues Projekt mit demselben Stack, denselben
Werkzeugen und derselben Regel steht in sechs Monaten an genau derselben Stelle,
nur mit anderen Dateinamen. Du hättest dann **zwei** nicht deployte Projekte.

Wenn du das Verhalten ändern willst, musst du es an einem Projekt üben, das
bereits zu groß ist. Das ist unangenehmer, aber es ist die Übung, die zählt.

### 5.2 Du würdest die 14 % wegwerfen, um den 86 % zu entkommen

Das Interessante an diesem Projekt sind die 4.304 Zeilen — das atomare Lua, das
Deadline-Modell, die Idempotenzschicht, der Reaper. Genau die willst du behalten.

Die Apparatur, vor der du fliehst, tut dir nichts, wenn du aufhörst, sie
anzufassen. Code, den man nicht mehr bearbeitet, verursacht keine Kosten. Du musst
ihn nicht löschen und du musst ihn nicht verstehen. Du musst ihn nur **stehen
lassen**.

### 5.3 Das Fehlende ist genau das, was ein Neustart weiter verschiebt

`terraform/` ist leer. Kein Dockerfile, kein `k8s/`. Das ist die Lücke zwischen
diesem Projekt und dem, was du eigentlich bauen wolltest — und es ist die Lücke,
die ein Neustart um weitere Monate vergrößert.

Du bist von einem deploybaren System **nicht weit weg**. Drei Dockerfiles, ein
Satz Manifeste, ein Terraform-Modul. Das ist Wochen entfernt, nicht Monate — wenn
du aufhörst, vorher noch etwas zu messen.

### 5.4 Sechs Monate mit einem echten verteilten System sind selten

Das ist keine Aufmunterung, sondern eine Einschätzung. Die meisten
Portfolio-Projekte werden nie tief genug, um auf echte Probleme zu stoßen. Deines
schon:

- Der Reconcile las DB vor Ledger, korrigierte in die falsche Richtung und
  **erfand Inventar** — 389 Ansprüche über Kapazität in Baseline C. Du hast es
  gefunden, die Fehlerrichtung umgedreht und mit Regressionstests abgesichert.
- Ein Gauge war durch `Math.max(…, 0)` **blind für genau den Zustand**, den er
  anzeigen sollte.
- `orders_completed_total` zählte idempotent absorbierte Redeliveries als
  Verkäufe — 29.431 Differenz ohne einen einzigen Doppelverkauf.
- Beim Fix hast du bewusst **keine** DB-Migration gewählt, weil `DROP` +
  `CREATE FUNCTION` eine Deploy-Reihenfolge-Abhängigkeit bei künftigen
  GKE-Rolling-Updates erzwungen hätte.

Der letzte Punkt ist bemerkenswert: Du hast eine Implementierungsentscheidung
gegen eine Betriebseigenschaft abgewogen, die es damals noch gar nicht gab. Das
ist kein Anfängerverhalten.

Diese Befunde sind mehr wert als ein sauberes kleines Projekt ohne Narben. Sie
sind der Grund, dieses Repo zu behalten.

---

## 6. Der konkrete Plan

Fünf Schritte. Die ersten beiden kosten zusammen einen Tag.

### Schritt 1 — REQ-P02 streichen oder entschärfen (½ Tag)

Das ist der Schnitt, der alles andere möglich macht. Zwei Varianten:

- **Streichen.** REQ-P02 entfällt, der Kapazitätsnachweis endet bei REQ-P01
  (5k RPS lokal, bereits erreicht). Phase 5.7 fällt komplett weg.
- **Entschärfen.** „Das System skaliert horizontal in der Cloud" ohne Zahl —
  nachgewiesen durch mehrere Replicas unter moderater Last.

Beides tötet den verteilten Generator und den Quantil-Merge. Schreib einen ADR
dazu — nicht als Formalie, sondern weil das Streichen einer Anforderung genauso
eine Entscheidung ist wie ihr Hinzufügen, und weil du in drei Monaten wissen
willst, warum.

### Schritt 2 — Phase 4 für abgeschlossen erklären (½ Tag)

Baseline D vom 2026-08-17 hat `system=pass`, echten Sellout, ~8k Iterationen/s
sustained und exakte Inventar-Erhaltung. **Das ist ein gutes Ergebnis.** Die
3,10 % dropped iterations sind eine Eigenschaft deines Lastgenerators, keine
Eigenschaft deines Systems.

Die zwei offenen 4.12-Todos („Transportfehler auf dem Buy-Bein untersuchen",
„Valid-Baseline nachziehen") und ganz Phase 4.13 sind der Punkt, an dem aus
Ingenieursarbeit Forschung wird. Schließ sie als **bewusst nicht verfolgt** ab,
mit einem Satz warum.

Baseline E und F wird es nicht geben. Das ist in Ordnung.

### Schritt 3 — Kern und Apparatur sichtbar trennen (2 Stunden)

Nicht löschen, nicht verschieben. Nur beschriften. Ein Abschnitt in `DOCS.md`
oder im README:

> **Kern (4.300 Zeilen):** `apps/api`, `apps/worker`, `packages/*` — hier lebt
> das Produkt.
> **Apparatur (12.000 Zeilen):** `scripts/load-test`, `load-tests`, `monitoring`
> — Messkette und Evidenz aus Phase 4. Eingefroren auf Stand Baseline D.

Das nimmt dir den Druck („ich muss das alles verstehen") und hilft jedem, der das
Repo später ansieht, sofort zum interessanten Teil. Es nutzt genau die Stärke, die
du selbst am Projekt siehst.

### Schritt 4 — Phase 5.1 bis 5.4 durchziehen, mit Deckel

Dockerfiles, lokales Kubernetes, N Replicas, Cloud-Fundament, **ein** E2E-Kauf in
der Cloud, vollständiger Abbau. Fertig.

Setz dir vorher eine Zahl — sechs Wochen, acht Wochen, was realistisch ist. Und
eine Regel: **In Phase 5 kommt keine neue Anforderung dazu.** Was auffällt, kommt
in eine Liste für danach. Nicht ins Todo, nicht in einen ADR. In eine Liste.

### Schritt 5 — Erst dann neu bewerten

Wenn ein Kauf in GKE durchläuft und du die Umgebung sauber abbauen kannst, ist
das Projekt **fertig** im Sinne dessen, was du eigentlich wolltest. Ob du danach
5.5–5.7 noch machst, entscheidest du mit einem Kopf, der nicht mehr das Gefühl
hat, etwas nachholen zu müssen.

---

## 7. Das kleine Zweitprojekt — ja, aber danach

Es ist eine gute Idee, und du solltest sie umsetzen. Nur nicht jetzt.

Ein zweites Projekt ist deutlich wertvoller, wenn das erste abgeschlossen ist,
weil du dann eine Fähigkeit übst, die dir aktuell fehlt: **fertig werden.** Baust
du jetzt neu, übst du wieder nur anfangen — und das kannst du bereits sehr gut.

Wenn es soweit ist, nimm mit:

**Das Doku-System.** Vollständig. Router, TODO als Index, ADRs mit Alternativen
und Preis, Notizen getrennt von Entscheidungen, Reports getrennt von
Architektur. Das ist besser als das, was die meisten Teams im Berufsleben haben.

**Diese vier Regeln, die diesmal gefehlt haben:**

1. **Ein Nicht-Ziele-Abschnitt in den Requirements**, von Tag eins. Was das
   Projekt ausdrücklich _nicht_ beweisen will. Der ist wichtiger als die Ziele.
2. **Anforderungsbudget.** Feste Zahl, zum Beispiel fünfzehn. Eine neue
   Anforderung muss eine bestehende **verdrängen**. Das erzwingt die Frage
   „wichtiger als was?", die hier nie gestellt wurde.
3. **Kein ADR für etwas, das du nicht am nächsten Tag unaufgefordert erklären
   kannst.** Das ist die direkte Antwort auf „viel durchgewunken und nicht
   verstanden". Es ist ein Test, den du selbst durchführen kannst, und er ist
   unbestechlich.
4. **Deployment zuerst.** Bau in Woche zwei den dümmstmöglichen Endpunkt, deploye
   ihn, und lass die Pipeline ab da nie wieder kaputtgehen. Alles Weitere wächst
   an einer laufenden Umgebung. Genau umgekehrt zu diesem Projekt — und das ist
   die einzige strukturelle Lehre, die wirklich zählt.

---

## 8. Was du nicht kleinreden solltest

Zum Schluss, weil deine Frage von Enttäuschung getragen ist und Enttäuschung ein
schlechter Gutachter ist.

Du hast in sechs Monaten ein asynchrones System gebaut, das unter echter Last
korrekt bleibt: kein Overselling, exakte Inventar-Erhaltung über eine Million
Tickets, null Nachrichtenverlust, Idempotenz gegen dauerhafte Redeliveries. Du
hast dabei mehrere echte Nebenläufigkeitsfehler **selbst gefunden** — nicht
theoretisch, sondern durch Messung — und sie mit Regressionstests geschlossen.
Du hast 37 Entscheidungen dokumentiert, inklusive der Alternativen und ihres
Preises. Und du hast eine Anforderung eher zu ernst genommen als zu wenig.

Das ist kein gescheitertes Projekt. Es ist ein Projekt mit einem falsch gesetzten
Endpunkt.

Der Fehler war nicht, zu viel zu bauen. Der Fehler war, **nicht zu entscheiden,
wann es genug ist.** Das ist eine Fähigkeit, die man nur an einem Projekt lernt,
das bereits zu groß geworden ist — und du stehst gerade genau an der Stelle, an
der man sie lernt.

Streich REQ-P02. Erklär Phase 4 für beendet. Schreib das Dockerfile.

---

## Nachtrag (gleicher Tag): Korrektur — das Ziel behalten, den Beweisstandard streichen

Die Empfehlung in Abschnitt 1 und 6 („REQ-P02 streichen") war zu grob. Sie
vermischt zwei Dinge:

- **das Ziel** — 50.000 RPS —, das die Motivation des Projekts war, und
- **den Beweisstandard** — REQ-P03, REQ-D03 („dieselbe Evidenzqualität wie
  lokal"), REQ-D05 („erst Parität, dann Zielprofil"), Vergleichbarkeit,
  Golden Tests, sechs Baselines.

Die eigentliche Wurzel des Creeps ist nicht die Zahl, sondern der Satz in
REQ-D03: er zwingt die gesamte Messkette in die Cloud. **P02 allein zu
streichen spart außerdem weniger als gedacht**, weil Report-Pipeline, Goldens
und `spike:compare` für 5.6 (REQ-D05 Stufe 1) weiterleben müssten — der
alte Vorschlag hätte den Apparat behalten und das Ziel gestrichen.

### Wie weit ist das System wirklich entfernt?

Baseline D: **~10.900 HTTP-req/s auf einem MacBook**, auf dem gleichzeitig
API, Worker, Redis, PostgreSQL, Prometheus und Grafana liefen. Echter Sellout,
Capacity-Delta 0. 50k ist Faktor 4,6; die API ist zustandslos. Die Decke ist
Redis (eine Instanz, ~47k `MGET`/s bei 95 % Availability-Anteil). Der
wahrscheinlich nötige Hebel — ein ~100-ms-Availability-Cache pro API-Pod — ist
durch ADR-005 („Eventual Consistency ist akzeptabel für Verfügbarkeitsanzeige")
seit Februar gedeckt. Ob 50k fällt, ist nicht gemessen; plausibel ja, mit
einem Nachmittag Tuning.

### Korrigierte Empfehlung: Weg A

| Weg                                                   | Behält das Ziel | Preis nach Modul 7                           |
| ----------------------------------------------------- | --------------- | -------------------------------------------- |
| **A — Ziel behalten, Beweisstandard senken**          | ✓               | ein Nachmittag, ~10–15 €                     |
| B — P02 streichen, Apparat behalten (alter Vorschlag) | ✗               | Wochen (5.6 + 5.3 voll)                      |
| C — 5.1–5.4, dann fertig ohne Zahl                    | ✗               | 0 — aber nur einen Nachmittag von A entfernt |

**Weg A konkret:**

1. REQ-P02 bleibt als Zahl; „und verteiltem Lastgenerator" entfällt.
2. REQ-D03 und REQ-D05 gelten nur für die lokale Referenzumgebung. Der
   Cloud-Lauf ist eine **Demonstration, keine Baseline** — nicht vergleichbar
   mit lokalen Läufen und behauptet das nicht.
3. Nachweis: k6 auf ein bis zwei großen Cloud-VMs, Metriken per Remote Write
   nach Prometheus (existiert lokal bereits), Quantile per
   `histogram_quantile` über summierte Buckets. **Damit entfällt der
   Quantil-Merge über Teil-Summaries vollständig** — der „fachlich harte Teil"
   von 5.7 war eine Folge der Entscheidung, k6-Summary-JSON als Quelle zu
   nehmen.
4. Evidenz: Grafana-Panels über den Lauf plus eine Seite Report (Aufbau,
   Zahlen, Grenzen). Kein `spike:compare`, keine Verdicts, keine Goldens.
5. Phase 5.6 entfällt. Phase 5.3 reduziert sich auf den Aggregations-Fix
   (REQ-D04); die `docker exec`-Abstraktion entfällt. Phase 5.7 wird eine
   Zeile: ein Lauf, ein Report.
6. Ein neuer ADR hält das fest: „Cloud-Kapazitätsnachweis mit reduziertem
   Evidenzstandard". Die Report-Pipeline bleibt für lokale Läufe gültig und
   wird nicht cloud-fähig gemacht.

Alles andere aus Abschnitt 6 (Phase 4 einfrieren, Kern/Apparat beschriften,
5.1–5.4 mit Deckel, keine neuen Anforderungen in Phase 5) bleibt unverändert.

**Womit man das Ziel ersetzt: gar nicht.** Man befreit es von der Zeremonie.

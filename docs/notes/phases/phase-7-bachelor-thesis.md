# Phase 7: Bachelorarbeit — Tracing-Overhead vs. Trace-Completeness

Detailnotiz zu [Phase 7](../../TODO.md#phase-7-bachelorarbeit-tracing-overhead-vs-trace-completeness).
Die Arbeit wird an der Distributed Systems Group der TU Wien geschrieben, betreut von Boris Sedlak,
mit Abgabe Ende April 2027. Alles andere ruht im
[Backlog nach der Bachelorarbeit](../backlogs/after-thesis.md).

## Forschungsfrage

Wie wägen Head Sampling (1/10/100 %) und Tail Sampling im Collector den
Overhead gegen die Trace-Completeness ab, bei verschiedenen Auslastungen und für
Traces, die über eine asynchrone Message Queue laufen? Mit Overhead sind die
CPU-Zeit pro Request in API, Worker und Collector sowie die p99-Latenz gemeint.

Teilfragen aus dem Betreuer-Feedback vom 2026-12-18:

- Wann und warum gehen Spans unter Last verloren, und welche Config-Werte
  steuern das?
- Ab wann ist der Ressourcenverbrauch des Tracings relativ zu den Services
  überhaupt relevant?
- Ist die Service Time pro Request lastabhängig? Das ist die Annahme des
  Utilization Law, vgl. Pegasus (arXiv 2612.06197), Assumption 3.

## Versuchsdesign

| Rolle      | Größe                                                                                                                                             |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Unabhängig | Sampling-Strategie: keine, Head 1 %, Head 10 %, Head 100 %, Tail im Collector                                                                     |
| Unabhängig | Auslastung: 30 / 60 / 90 % der Kapazität ohne Tracing                                                                                             |
| Abhängig   | CPU ms/Request je Komponente (API, Worker, Collector) und in Summe                                                                                |
| Abhängig   | p99 von `POST /pay`, client-seitig in k6                                                                                                          |
| Abhängig   | Trace-Completeness: Anteil der Ziel-Käufe mit vollständigem Trace                                                                                 |
| Abhängig   | gedroppte Spans je Stelle, Speicher- und CPU-Anteil des Tracings                                                                                  |
| Kontrolle  | Arrival-Rate je Lauf (open-loop), Replica-Zahlen, CPU-Limits, Batch-Konfiguration des SDK, Laufdauer, Warm-up, Hardware, getrennter Lastgenerator |

Ziel-Käufe sind fehlgeschlagene Käufe und solche, deren End-to-End-Latenz
(Publish bis Persist) über einer Schwelle liegt. Die Schwelle ist die p99 dieser
Latenz in einem Baseline-Lauf ohne Tracing. Ein Trace ist vollständig, wenn er
alle erwarteten API- und Worker-Spans enthält.

Umfang: 5 Strategien × 3 Auslastungen × 5 Wiederholungen, in randomisierter
Reihenfolge, dazu ein A/A-Lauf als Rauschgrenze und die Kapazitätsmessung ohne
Tracing.

## Drop-Stellen

| Stelle                    | Was verloren geht                                                 | Stellschraube                                                |
| ------------------------- | ----------------------------------------------------------------- | ------------------------------------------------------------ |
| SDK, Batch Span Processor | Spans, wenn die Queue voll ist, weil der Export nicht nachkommt   | `maxQueueSize`, `maxExportBatchSize`, `scheduledDelayMillis` |
| SDK-Exporter              | Batches bei Timeout oder nicht erreichbarem Collector             | `exportTimeoutMillis`                                        |
| Collector                 | Ablehnung durch `memory_limiter`, volle Exporter-Queue            | `limit_mib`, `sending_queue.queue_size`                      |
| Collector, Tail Sampling  | verdrängte Traces; Worker-Spans, die nach der Entscheidung kommen | `num_traces`, `decision_wait`                                |
| Backend (Tempo)           | Spans über dem Ingestion-Limit                                    | `ingestion_rate_limit_bytes`                                 |

Die zugehörigen Metriken und die beobachteten Bedingungen werden ergänzt,
sobald die Drop-Metriken in Prometheus laufen.

## Infrastruktur

Lokal entwickelt wird im kind-Cluster wie bisher. Die Messläufe laufen auf
Servern der DSG: 200–1000 vCPUs für etwa 10 Tage. Offen sind bei Boris:
Zugang über SSH oder kubeconfig, die Registry, ein getrennter Lastgenerator,
geteilte Knoten und das Zeitfenster.

## Zeitplan

| Wann                  | Was                                                                   |
| --------------------- | --------------------------------------------------------------------- |
| bis 2027-01-12        | Instrumentierung, Collector und Tempo, Drop-Tabelle, Exposé angepasst |
| 2027-01-12            | Treffen mit Boris                                                     |
| Ende Jänner 2027      | stabile Idee (Motivation, Methode, Evaluation) für Dynatrace          |
| Februar–Mitte März    | Messläufe auf den DSG-Servern                                         |
| Mitte März–Ende April | Auswertung, Schreiben, Abgabe                                         |

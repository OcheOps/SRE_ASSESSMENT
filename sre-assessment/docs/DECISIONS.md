# Architecture and Implementation Decisions

## Topology Choice: OTel Collector Gateway + Node Local Agents
We chose the **Agent + Gateway** deployment pattern.
1. **Agent (DaemonSet)**: Provides a localized endpoint per node for application telemetry (offloading connection overhead), simplifying DNS mapping (pods point to `status.hostIP`), and enabling host metric collection.
2. **Gateway (Deployment)**: Responsible for heavier processing such as tail-based sampling, batching, and authentication to the Elastic backend. This isolates processing overhead from applications and centralizes credential management.

## Sampling Strategy
**Tail-based Sampling at Gateway**:
We implement tail-based sampling because it respects trace completeness. Head-based sampling might drop traces before we know if they result in an error or long latency.
The Gateway buffers trace IDs and acts once they're fully flushed:
- **Always Sample Errors**: Catch 100% of anomalies (`STATUS=ERROR`).
- **Always Sample Latency**: Ensure SLA misses (> 1s) are 100% captured.
- **Probabilistic**: Sample 10% of remaining healthy traffic to track general baselines and performance normalities.

## Instrumentations Chosen
- **emailservice (Go)**: Standard manual instrumentations with otel-grpc auto-interceptors. We extract `email.render_template` and `email.send_smtp` to demonstrate manual spanning the functional payload formatting, plus an `emails_sent_total` counter for business insights.
- **recommendationservice (Python)**: Auto-instrumentation via CLI bootstrapper ensures no missed DB/RPC boundaries. We add spans for candidate generation (`fetch_candidates`) and scoring (`rank`), alongside custom counters for recommendation success rates.
- **checkoutservice (Node.js)**: A primary crux of the application. It receives an influx of RPCs and creates the Order output. Custom metrics track `checkouts_started_total`, directly mirroring our business transaction funnel requirements. Context extraction properly captures the user boundary (Cart validity).

## Infrastructure Alerting Thresholds
- **CPU / Memory (90%)**: Gives 10% headroom to react before node panic.
- **PostgreSQL Cache Hit (< 85%)**: Identifies poorly indexed databases/queries impacting response time before catastrophic latency occurs.
- **NGINX 5xx Spikes (> 10 errors / 5m)**: Triggers an incident response workflow upon major API regressions.

## Notes & Gotchas
- Context Propagation across diverse frameworks relies intrinsically on the ubiquitous W3C Headers.
- RUM Agent CORs policies must be explicitly configured in the APM server, otherwise legitimate browser metrics are dropped at the edge.

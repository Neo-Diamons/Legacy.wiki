# Add Prometheus + Grafana observability to the event-driven architecture

**Status.** Validated.

**Context.** New requirement announced at the first intermediate jury defense (2026-09-15): given the mandatory event-driven architecture, an observability solution must be in place by the final jury defense, demonstrable live and backed by its own ADR. A further requirement will be added at the end of the next intermediate defense. Decision: [Prometheus](https://prometheus.io/) for metrics collection/storage and [Grafana](https://grafana.com/) for dashboards, instrumented on the Hono backend via a metrics middleware plugin (e.g. [`hono-prometheus`](https://github.com/honojs/middleware/tree/main/packages/prometheus)) exposing a `/metrics` endpoint that Prometheus scrapes.

**Advantages.**
- Hono middleware makes instrumentation close to drop-in: one middleware registration exposes request counts, latencies and status-code breakdowns without hand-rolled metrics code, consistent with the [[Replace Express with Hono]] choice.
- Prometheus + Grafana is the de-facto standard pairing for this kind of stack: widely documented, easy to containerize alongside the existing `compose.yml` services.
- Pull-based scraping keeps the backend free of an outbound telemetry dependency; the app just exposes `/metrics`.
- Dashboards give a concrete, demoable artifact for the final jury defense (the explicit ask), beyond raw logs.
- Event-driven flows (see [[Replace the REST routes with a WebSocket event channel]]) are otherwise hard to observe from the outside; metrics on event throughput/latency/errors make that architecture's behavior visible.

**Drawbacks.**
- Two more services to run, configure and keep healthy (Prometheus + Grafana), adding operational surface to a student-project-scale stack.
- Metrics-only observability doesn't cover tracing or structured logs; if the jury expects end-to-end request tracing across the event-driven flow, this alone may not suffice.
- Dashboard/alert definitions are extra artifacts to build and maintain, on top of the ADR itself.

**Alternative.** [Grafana Loki](https://grafana.com/oss/loki/) + [OpenTelemetry](https://opentelemetry.io/) for logs and traces instead of pull-based metrics: gives request-level tracing across the event-driven flow, closer to what the jury might expect for "observability", but a heavier stack to stand up and instrument than one Hono metrics middleware and a `/metrics` endpoint.

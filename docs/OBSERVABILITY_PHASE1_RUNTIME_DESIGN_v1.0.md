# Verigence Observability — Phase 1 Runtime Design

**Document ID:** `VOBS-DES-001`  
**Version:** `1.0`  
**Status:** `FROZEN FOR PHASE 1`  
**Decision date:** `2026-08-23`  
**Parent requirement:** `VOBS-REQ-001` — Observability Baseline Requirements v1.0

## 1. Decision

Verigence Phase 1 Observability SHALL use:

- **OpenTelemetry (OTel)** as the application telemetry standard;
- **W3C Trace Context** for distributed trace propagation;
- **`X-Correlation-ID`** as the human/operator transaction reference;
- **structured JSON/OTel logs** for meaningful diagnostic events;
- **Axiom Personal** as the initial managed DEV observability backend;
- **direct OTLP/HTTP export from backend runtimes to Axiom** for Phase 1;
- Railway/Cloudflare runtime logs as platform fallback, not as the primary cross-service transaction view.

This design supersedes only the backend/tool-selection and rollout-order references in the working documents that currently name Grafana Cloud or defer tracing. `VOBS-REQ-001` remains unchanged because vendor selection was explicitly deferred there.

Grafana/Loki/Tempo/Prometheus is **not** introduced in Phase 1. Re-evaluation is permitted after UC03/platform stabilization or when scale/SRE requirements materially change.

---

## 2. Startup/cost baseline

Verified from Axiom official documentation on 2026-08-23, the **Personal** plan is free and currently provides:

- 500 GB/month data loading;
- 25 GB storage;
- 10 GB-hours/month query compute;
- maximum 30-day retention;
- 3 datasets;
- 1 user;
- 3 monitors.

Axiom requires a separate dataset for each OTel signal. Phase 1 therefore uses exactly three datasets:

```text
verigence-logs
verigence-traces
verigence-metrics
```

Environment is a mandatory telemetry attribute (`development`, `test`, `production`) and SHALL NOT be encoded into metric names.

The free Personal plan is suitable while one named operator is sufficient. A move to a paid/multi-user plan is an explicit cost decision, not an automatic implementation dependency.

No self-hosted Loki, Tempo, Prometheus, Grafana, Elasticsearch, or OTel Collector is required for the first implementation.

---

## 3. Transaction identity model

Identifiers have different purposes and MUST NOT be collapsed into one identifier.

| Identifier | Purpose |
|---|---|
| `user_id` / `actor_id` | who initiated/performed an action |
| `journey_id` | long-lived business journey |
| `evidence_id` / `document_id` | one evidence/document operation |
| `correlation_id` | one logical end-to-end business/technical operation |
| `trace_id` | one distributed technical execution |
| `span_id` | one operation inside a trace |

One Journey normally has many correlation IDs:

```text
Journey J100
  C101 -> Start Booking
  C102 -> Upload Booking Form
  C103 -> Upload PAN
  C104 -> Accept proposal
  C105 -> Start Delivery
```

Every relevant span/log SHALL carry the identifiers already known at that point. No identifier is manufactured merely for telemetry.

Minimum transaction context when known:

```text
correlation_id
trace_id
span_id
user_id / actor_id
tenant_id
project_id
journey_id
stage
evidence_id / document_id
job_id
```

High-cardinality business identifiers are allowed in **logs and traces** for search. They MUST NOT become unbounded metric labels.

---

## 4. Synchronous and asynchronous trace model

### Synchronous

```text
Web / Worker
  -> Security
  -> Audit Core
  -> DI API
  -> database / dependency
```

W3C `traceparent` and `X-Correlation-ID` SHALL propagate on internal calls.

### Asynchronous

For queued/delayed DI processing:

- retain the same `correlation_id`;
- retain `journey_id`, `evidence_id` and job identifiers where available;
- start a new trace when the worker execution is a new lifecycle;
- use an OTel **Span Link** to the producer/originating trace when practical.

Do not create artificially long request spans merely to cover delayed worker processing.

---

## 5. Non-blocking performance rule — mandatory

**Observability SHALL never be a required dependency of a Verigence business transaction.**

Application code MUST NOT wait for Axiom acknowledgement before returning a business response or completing a job.

Phase 1 exporters SHALL use:

- OTel batch processors/readers;
- bounded in-memory queues;
- batched asynchronous OTLP export;
- finite exporter timeouts;
- no per-request `flush()`;
- graceful, time-bounded shutdown flush only;
- drop-on-saturation rather than blocking the business path.

If Axiom/OTLP is unavailable:

```text
business transaction -> CONTINUES
telemetry buffer      -> remains bounded
telemetry export      -> retries only within bounded exporter behaviour
buffer exhausted      -> telemetry may be dropped
application memory    -> must not grow without bound
```

A telemetry exporter failure MUST NOT cause an API 5xx, authentication failure, document-processing failure, audit failure, or worker retry.

### Initial acceptance target

Representative load tests SHALL prove:

- zero synchronous network dependency on Axiom in the request/job path;
- bounded memory while Axiom is unavailable;
- representative business transactions still succeed during an observability outage;
- instrumentation does not regress representative p95 application latency by more than **5%** without explicit review.

---

## 6. Logging policy — useful, not noisy

Use the rule:

> **Trace execution. Log decisions, state changes, degradation and failures. Measure health with metrics.**

### Log at INFO

Only meaningful operational milestones, for example:

- booking/delivery processing operation accepted;
- evidence/document accepted for processing;
- DI processing completed;
- important audit/review lifecycle transition;
- controlled configuration/deployment lifecycle event.

Do not include business field values.

### Log at WARNING

- retry scheduled;
- dependency degradation;
- expected operational denial worth investigation;
- telemetry drop/backpressure condition, rate-limited.

### Log at ERROR

- unexpected request failure;
- final worker/job failure;
- unrecovered dependency failure;
- data/persistence failure requiring diagnosis.

One underlying failure SHOULD normally have **one owning ERROR event**. Downstream layers may record state/context without duplicating full stack traces.

### Do not centrally log by default

- function entry/exit;
- every successful DB query;
- request/response bodies;
- raw SQL bind values;
- every extracted field/value;
- raw OCR/AI prompts/responses;
- normal DEBUG logs;
- duplicate HTTP success logs when the same information is already available from trace + metrics instrumentation.

HTTP success flow is primarily represented by **server/client spans + aggregated metrics**, not repeated application INFO logs.

---

## 7. Sensitive-data rule

Never export:

- passwords, OTPs, tokens, secrets or Authorization headers;
- PAN/Aadhaar/passport/account numbers;
- phone numbers, email addresses, postal addresses;
- raw customer names when opaque identifiers are sufficient;
- raw document/image/PDF contents;
- OCR text;
- extracted business field values;
- provider request/response bodies containing customer data.

Allowed diagnostic examples:

```text
field_key=pan_number
field_found=true
confidence_band=HIGH
document_type=pan_card
journey_id=<opaque-id>
evidence_id=<opaque-id>
```

A central redaction/sanitization layer and automated redaction tests remain mandatory before production.

---

## 8. Tracing policy

Phase 1 tracing is **not deferred**.

Instrument, in this order:

1. inbound HTTP server spans;
2. internal HTTP client spans;
3. PostgreSQL spans without sensitive bind values;
4. DI worker/job spans;
5. external provider/storage spans;
6. only a small number of custom domain spans where they materially improve diagnosis.

DEV Phase 1 starts with **100% trace capture** while telemetry volume is low. Sampling is reviewed only after measured usage proves it necessary. Errors and critical processing paths must remain fully observable.

---

## 9. Metrics policy

Metrics are low-cardinality aggregates only.

Initial metrics:

```text
request count
request duration
request errors
active/in-flight requests where useful
DI jobs started/completed/failed/retried
DI processing duration
DI backlog/oldest pending age where available
dependency calls/duration/errors
runtime/process health
telemetry dropped/export failures
```

Never use these as metric labels:

```text
correlation_id
trace_id
user_id
journey_id
evidence_id
document_id
project_id
request_id
filename
email
phone
```

---

## 10. Operator experience

The primary Phase 1 dashboard is **Transaction Explorer**, not an infrastructure wallboard.

An operator SHALL be able to search by:

```text
user_id
journey_id
evidence_id / document_id
correlation_id
trace_id
error_code
```

and move from the business context to the exact failing service/span.

Initial dashboard set is deliberately limited to:

1. **Transaction Explorer** — search/drill-down across user, Journey, evidence, correlation and trace.
2. **Platform Health** — availability, rate, errors, p50/p95/p99 latency and dependencies.
3. **Document Processing** — DI throughput, latency, retries, failures and stuck/backlog work.

Do not create dashboards merely because telemetry exists.

---

## 11. Initial monitors

To stay within the free Personal-plan monitor allowance, start with only three actionable monitors:

1. sustained service readiness/5xx failure;
2. DI processing failure or stuck-work threshold;
3. sustained dependency/error spike across critical services.

Expected 4xx responses and individual business-rule denials do not page operators.

---

## 12. Phase 1 implementation sequence

Keep implementation small:

### Step 1 — shared contract/bootstrap

Create one small shared Verigence OTel bootstrap with:

- resource identity;
- correlation middleware/helpers;
- batch trace/log exporters;
- periodic metrics exporter;
- redaction;
- trace/log context injection;
- safe defaults and environment switch.

### Step 2 — reference path

Instrument the representative transaction path first:

```text
Web/Cloudflare -> Audit Core -> DI API -> DI Worker
```

Prove search by `correlation_id`, `journey_id`, `evidence_id` and `user_id`.

### Step 3 — Security

Add the same contract to Security so authentication/authorization participates in the trace/correlation chain.

### Step 4 — remaining platform services

Roll out only after the reference path is proven useful and low-overhead.

Do not add self-hosted observability infrastructure in Phase 1.

---

## 13. Phase 1 Definition of Done

The implementation is acceptable when all are true:

- one representative Web -> Audit Core -> DI -> Worker transaction is searchable by one `correlation_id`;
- the same Journey can be searched by `journey_id` and shows its multiple operations/correlation IDs;
- a PC/operator can be searched by opaque `user_id` without logging personal data;
- logs link to active traces;
- async DI work preserves correlation and links traces correctly;
- meaningful error code/failure stage identifies the first failing service;
- backend outage of Axiom does not fail the representative business transaction;
- queues/buffers remain bounded during outage testing;
- no prohibited business/PII values are found in telemetry tests;
- three dashboards are sufficient to diagnose the representative scenarios;
- telemetry usage remains within the agreed free-tier envelope or an explicit cost decision is made.

---

## 14. Change control

This is the frozen Phase 1 implementation design.

Do not switch Axiom/Grafana, add a Collector, add a self-hosted stack, change sampling materially, or add high-volume logging because of an isolated incident.

A material change requires:

1. measured problem/evidence;
2. options considered;
3. cost/performance impact;
4. explicit architecture decision;
5. update to this document/version.

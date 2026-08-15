# Verigence Observability — Baseline Requirements

**Document ID:** VOBS-REQ-001  
**Version:** 1.0  
**Status:** BASELINED  
**Baseline date:** 2026-08-15  
**Repository:** `verigence/verigence-observability`  

---

## 1. Purpose

Verigence Observability is the cross-cutting platform capability responsible for giving operators, engineering teams, support teams and authorised business users visibility into the health and behaviour of the Verigence platform and its operational processes.

The baseline scope has three pillars:

1. **Logging** — centralised, structured and searchable application/platform logs.
2. **Monitoring** — health, metrics, traces, service/dependency monitoring, SLOs and alerting.
3. **Analytics** — technical and operational analytics derived from telemetry and authorised business events/facts published by Verigence modules.

Observability is not the source of truth for business transactions or audit decisions. Domain modules remain authoritative for their own business state.

---

## 2. Scope

Observability SHALL support telemetry from all Verigence runtime modules, including as they become available:

- `verigence-security`
- `verigence-di`
- `verigence-audit-core`
- workflow capability/service when implemented
- `verigence-web` and mobile runtime
- future Verigence platform services

The module SHALL provide a common observability contract so each service does not invent its own logging, metric naming, correlation or monitoring conventions.

---

## 3. Architectural principles

### 3.1 Cross-cutting, not domain-owning

Observability SHALL collect and analyse telemetry across modules but SHALL NOT own or mutate domain state.

Examples:

- Audit Core owns an audit finding; Observability may show counts/trends of findings.
- DI owns document processing state; Observability may show processing latency, failures and backlog.
- Security owns authentication/authorisation decisions; Observability may show authentication failure rates and policy-denial trends.

### 3.2 No direct cross-service database dependency

Observability SHALL NOT read another module's private database as its normal integration mechanism.

Telemetry and analytics inputs SHALL be obtained through defined telemetry exporters, service APIs, published events, or other explicitly governed contracts.

### 3.3 Provider-neutral baseline

This requirements baseline does not mandate a specific observability vendor or product.

The implementation SHOULD use open/interoperable telemetry standards where practical so that logging, metrics and tracing backends can be changed without rewriting domain applications.

### 3.4 Observability failure must not stop core business processing

Failure or temporary unavailability of the observability backend MUST NOT normally block Security, DI, Audit Core, Workflow, Web or Mobile business operations.

Applications SHALL use bounded buffering, asynchronous export, dropping/sampling policies or equivalent mechanisms where needed to protect the business path from telemetry failures.

Security/compliance audit records that are part of a domain's authoritative audit trail are not replaced by best-effort observability telemetry.

---

## 4. Common telemetry context

Verigence SHALL use a common context model across logs, metrics, traces and operational events.

### 4.1 Mandatory platform context

Every service-generated telemetry record SHALL include, where applicable:

- `timestamp_utc`
- `service_name`
- `service_version`
- `environment`
- `severity` for logs/events
- `correlation_id`

### 4.2 Distributed tracing context

Where tracing is enabled, telemetry SHALL support:

- `trace_id`
- `span_id`
- parent/child trace relationships
- service-to-service propagation
- asynchronous job/event propagation where technically possible

### 4.3 Domain context

The following identifiers SHALL be attached only when they exist in the current transaction and are permitted for telemetry use:

- `tenant_id`
- `actor_id`
- `booking_id`
- `subject_id`
- `document_id`
- `job_id`
- `workflow_task_id`

No module is required to manufacture a domain identifier merely for observability.

### 4.4 Correlation ID

`correlation_id` is the mandatory Verigence cross-module diagnostic identifier.

It SHALL be propagated through synchronous API calls and retained across asynchronous work where feasible.

A single business interaction should therefore be traceable conceptually as:

```text
Web/Mobile
   -> Security
   -> Audit Core
   -> DI / Workflow / other service
```

without requiring operators to manually correlate unrelated log messages.

---

## 5. Logging requirements

### 5.1 Structured logging

Application logs SHALL be structured and machine-queryable. Production services SHALL NOT rely on free-form console text as the only log format.

Each log record SHOULD include:

- common telemetry context from Section 4
- event/action name
- component/module
- outcome (`SUCCESS`, `FAILURE`, `DENIED`, `RETRY`, etc.) when applicable
- duration where relevant
- error class/code where relevant

### 5.2 Log levels

The platform SHALL define and consistently use at least:

- `DEBUG`
- `INFO`
- `WARNING`
- `ERROR`
- `CRITICAL`

Production defaults SHALL avoid verbose debug logging unless temporarily enabled for controlled diagnosis.

### 5.3 Centralised collection and search

Logs from all deployed Verigence services SHALL be centrally searchable by authorised operators.

Search/filtering SHALL support at minimum:

- time range
- service
- environment
- severity
- correlation ID
- tenant ID where authorised
- relevant domain identifiers when present
- error/event code

### 5.4 Sensitive-data protection

Logs MUST NOT contain:

- passwords
- OTP values
- access/refresh tokens
- private keys
- API secrets
- database credentials
- complete authentication headers
- raw document/image contents

Personally identifiable or sensitive business data SHALL be minimised. Where identifiers are sufficient for diagnosis, the underlying value SHALL NOT be logged.

A redaction/masking standard SHALL be established before production rollout.

### 5.5 Retention

Log retention SHALL be configurable by environment and data class.

Exact retention periods are intentionally deferred until operational, cost, privacy and compliance requirements are finalised.

---

## 6. Monitoring requirements

### 6.1 Service health

Every backend service SHALL expose or publish sufficient health information to distinguish:

- process/liveness health
- readiness to serve traffic
- dependency degradation where appropriate

A service SHOULD NOT report itself ready if a mandatory dependency required for its core operation is unavailable.

### 6.2 Golden signals

Monitoring SHALL capture at minimum the platform equivalents of:

- request/work rate
- error/failure rate
- latency/duration
- saturation/resource pressure

### 6.3 API monitoring

For service APIs, monitoring SHALL support at minimum:

- request count
- response status/error class
- latency percentiles
- timeout rate
- authentication/authorisation rejection rate where applicable
- dependency latency/errors

High-cardinality identifiers such as booking IDs, document IDs and actor IDs SHALL NOT be used as unbounded metric labels.

### 6.4 Worker and asynchronous processing monitoring

For workers, schedulers and queues, monitoring SHALL support as applicable:

- pending work/backlog
- active/running work
- processing duration
- success/failure/retry counts
- stale/stuck work
- oldest pending age
- scheduler execution status
- dead-letter/backout volume where such mechanisms exist

### 6.5 Dependency monitoring

External and platform dependencies SHALL be monitored where relevant, including:

- databases
- object storage
- AI/document-processing providers
- identity/security dependencies
- event/queue infrastructure when introduced
- third-party APIs

Monitoring SHALL distinguish an internal service failure from a dependency failure where possible.

### 6.6 Distributed tracing

The platform SHALL support distributed traces across service boundaries for diagnostically important request paths.

Traces SHOULD allow an operator to determine:

- which services participated
- where latency was spent
- which dependency failed
- which correlation ID and permitted domain context were involved

### 6.7 SLO/SLA monitoring

Observability SHALL support definition and monitoring of service-level objectives for critical services and journeys.

Initial SLO values are not baselined in v1.0; they SHALL be defined when expected traffic, criticality and operating hours are agreed.

### 6.8 Alerting

Alerting SHALL be based on actionable conditions rather than raw noise.

The implementation SHALL support:

- severity levels
- alert ownership
- deduplication/suppression
- routing to responsible support/engineering groups
- recovery notification
- runbook/reference linkage

Exact notification channels and escalation timings are deferred.

---

## 7. Analytics requirements

Observability analytics has two distinct views.

### 7.1 Technical analytics

Technical analytics SHALL support trend and capacity analysis for:

- service availability
- request volume
- latency
- failure/error patterns
- dependency behaviour
- worker/queue performance
- resource consumption
- deployment/version-related changes

### 7.2 Operational/business analytics

Observability SHALL support operational analytics using authorised facts/events provided by domain modules.

Examples of useful future views include:

- volume of bookings entering the platform
- booking/process stage distribution
- evidence/document processing backlog and turnaround
- audit finding volumes and trends
- unresolved exceptions
- EOD operational completion/status
- processing and review bottlenecks

These examples are directional, not the authoritative definition of Audit Core KPIs. Final business metrics, dimensions and formulas SHALL be taken from the baselined Audit Core domain model and event/API contracts.

### 7.3 Source-of-truth boundary

Analytics SHALL NOT redefine business state.

For example, if Audit Core reports a booking finding as `OPEN`, Observability may aggregate or visualise that fact but SHALL NOT independently change it to `CLOSED` or calculate a conflicting authoritative state.

### 7.4 Tenant isolation

Business/operational analytics SHALL preserve Tenant boundaries.

A Tenant user SHALL NOT see another Tenant's data unless a separately authorised platform-level use case explicitly permits it.

### 7.5 Time and dimensional analysis

Analytics SHOULD support filtering/grouping by relevant governed dimensions such as:

- time period
- Tenant
- service/module
- business process/stage
- dealer/outlet or equivalent domain dimension once defined by Audit Core
- outcome/status

The exact business dimensions will be finalised with Audit Core.

### 7.6 Freshness

Analytics SHALL declare its data freshness/latency characteristics so users can distinguish near-real-time operational views from delayed historical reporting.

---

## 8. Dashboards

The implementation SHALL support at least three dashboard classes.

### 8.1 Platform operations dashboard

Provides overall platform health, availability, latency, error rates and major dependency status.

### 8.2 Service dashboards

Each major service SHALL have an operational view appropriate to its runtime behaviour, including Security, DI and Audit Core as those integrations are implemented.

### 8.3 Operational analytics dashboard

Provides authorised operational/process visibility based on governed domain facts/events.

Business dashboard definitions SHALL be aligned to Audit Core rather than invented independently in Observability.

---

## 9. Security and access requirements

Observability interfaces and dashboards SHALL be access-controlled.

The design SHALL support distinct audiences such as:

- platform/engineering operations
- support users
- authorised Tenant/business users

Access SHALL follow Verigence Security identity and authorisation principles wherever the observability interface is exposed through the Verigence application/platform.

Operational tooling credentials, if a third-party product is used, SHALL be separately secured and SHALL NOT be embedded in application source code.

Sensitive telemetry access SHALL be auditable where required.

---

## 10. Reliability and performance requirements

Telemetry generation SHALL have bounded impact on application performance.

The observability design SHALL support:

- asynchronous export where appropriate
- backpressure protection
- bounded queues/buffers
- configurable sampling where required
- graceful handling of telemetry backend outages
- protection against runaway/high-cardinality telemetry

An observability outage SHALL be visible once the system recovers and SHALL NOT silently cause unbounded local resource consumption.

---

## 11. Environment requirements

Observability SHALL distinguish at minimum:

- local/developer
- development/test
- production

Telemetry from different environments MUST NOT be indistinguishably mixed.

Production telemetry SHALL use stricter sensitive-data, retention and access controls than local development where necessary.

---

## 12. Audit trail versus observability telemetry

This distinction is mandatory.

**Authoritative audit trail:** immutable/business-security evidence maintained by the responsible domain service for compliance and forensic history.

**Observability telemetry:** operational diagnostic and analytical data used to understand system/process behaviour.

Observability logs MUST NOT be treated as a substitute for DI, Security, Audit Core or Workflow authoritative audit records.

---

## 13. Initial implementation baseline (MVP)

The first usable Observability implementation SHALL deliver:

1. Common structured logging contract.
2. Correlation-ID propagation standard.
3. Central log collection/search.
4. Service liveness/readiness visibility.
5. API/worker golden-signal metrics.
6. Distributed tracing for selected cross-service journeys.
7. Basic platform and per-service dashboards.
8. Actionable alerting for critical service/dependency failures.
9. Initial operational analytics ingestion pattern from governed domain events/APIs.
10. Tenant-aware analytics/access model.
11. Sensitive-data redaction and secret-leak prevention rules.
12. Documentation/runbooks for common operational failures.

---

## 14. Acceptance criteria for v1 implementation

A v1 implementation cannot be considered complete until all of the following are demonstrated:

- A request can be searched end-to-end using one `correlation_id` across participating services.
- Each integrated backend service emits structured logs with the common context fields.
- Service health and key API/worker metrics are visible centrally.
- Operators can identify service versus dependency failures.
- At least one representative cross-service journey is visible as a distributed trace.
- Alerts exist for agreed critical failure conditions and include enough context to act.
- No production telemetry test reveals secrets, tokens, raw document content or prohibited sensitive fields.
- Failure of the observability backend does not prevent the representative business transaction from completing.
- Tenant-scoped analytics cannot expose another Tenant's operational data.
- Business analytics values can be traced back to the authoritative domain event/API source.
- Observability telemetry is demonstrably separate from authoritative audit records.

---

## 15. Explicitly deferred from Baseline v1.0

The following are intentionally not frozen in this requirements baseline:

- observability vendor/product selection
- exact infrastructure topology
- exact log/metric/trace storage technology
- exact retention periods
- exact SLO numerical targets
- exact alert channels/escalation timings
- final Audit Core KPI catalogue and business formulas
- AI/ML anomaly detection
- long-term data warehouse/lake architecture
- commercial licensing/cost model

These decisions require separate design/technology evaluation and, for business analytics, the Audit Core baseline.

---

## 16. Baseline change control

This document is the **Verigence Observability Requirements Baseline v1.0**.

Any material change to the requirements SHALL:

1. be documented with rationale;
2. identify affected requirement sections/interfaces;
3. preserve backward compatibility where required or explicitly declare a breaking change; and
4. result in an incremented baseline version when approved.

Implementation documents SHALL reference this baseline rather than silently redefining its requirements.

# Verigence Observability — Logging & Telemetry Implementation Template v1.0

**Document ID:** VOBS-STD-001  
**Version:** 1.0  
**Status:** WORKING STANDARD — GOVERNANCE CANDIDATE  
**Date:** 2026-08-21  
**Repository:** `verigence/verigence-observability`  
**Parent requirements:** `docs/OBSERVABILITY_BASELINE_REQUIREMENTS_v1.0.md` (VOBS-REQ-001)  
**Operational companion:** `docs/OBSERVABILITY_TROUBLESHOOTING_STANDARD_v1.0.md` (VOBS-OPS-001)  
**Telemetry foundation:** OpenTelemetry (OTel)  
**Initial managed backend:** Grafana Cloud Free via OTLP, with Railway/runtime logs retained as fallback

---

## 1. Purpose

This document is the canonical implementation template for logging, metrics, tracing and diagnostic telemetry across the Verigence platform.

It exists so that `verigence-web`, `verigence-security`, `verigence-di`, `verigence-audit-core`, Rule Engine and all future Verigence services implement observability consistently rather than inventing per-module conventions.

This template is deliberately written so that it can later become an enforceable governance contract. A future Observability Compliance CI check SHALL be able to validate important parts of this standard automatically and SHALL become a required branch-protection check for Verigence pull requests.

The target outcome is:

```text
one user action
  -> one correlation_id
  -> one distributed trace where technically applicable
  -> structured logs carrying trace/correlation context
  -> low-cardinality metrics
  -> exact deployed revision identity
  -> safe user-visible reference on failure
  -> enough evidence to identify the first failing service/stage quickly
```

Observability telemetry is diagnostic/operational data. It does not replace Security, DI, Audit Core, Rule Engine or other domain-authoritative audit/business records.

---

## 2. Normative language

The terms **MUST**, **MUST NOT**, **SHALL**, **SHALL NOT**, **SHOULD**, **SHOULD NOT** and **MAY** are normative.

- **MUST / SHALL** — required for platform compliance.
- **SHOULD** — expected unless a documented technical reason exists.
- **MAY** — optional.

A service cannot claim compliance with VOBS-STD-001 while knowingly violating a MUST/SHALL requirement without an approved, time-bounded exception recorded through the future governance process.

---

## 3. Scope

This standard applies to:

- HTTP APIs;
- Web/backend-for-frontend/proxy layers;
- background workers;
- schedulers;
- asynchronous jobs;
- database calls;
- inter-service HTTP calls;
- third-party API calls;
- object storage calls;
- AI/document-processing provider calls;
- rule evaluation;
- authentication/authorisation boundaries;
- deployment/runtime diagnostics;
- frontend/browser errors and important user journeys where telemetry is enabled.

Initial repositories:

```text
verigence-web
verigence-security
verigence-di
verigence-audit-core
verigence-rule-engine / Rule Engine repository when finalised
verigence-observability
```

Future Verigence runtime repositories inherit this standard by default.

---

## 4. Architecture standard

### 4.1 Foundation

OpenTelemetry SHALL be the telemetry foundation.

Applications SHOULD use official/community-supported OpenTelemetry SDKs and instrumentation libraries before implementing custom exporters or proprietary telemetry SDKs.

Target architecture:

```text
                 VERIGENCE RUNTIME SERVICES

 Web / BFF -------------------------------+
 Security --------------------------------+
 DI API ----------------------------------+---- structured application events
 DI Worker -------------------------------+---- traces / metrics
 Audit Core ------------------------------+
 Rule Engine -----------------------------+
                                            |
                                            | OTLP
                                            v
                               OpenTelemetry Collector
                               or approved OTLP gateway
                                            |
                                            v
                                     Grafana Cloud
                              logs / traces / metrics

Runtime stdout/stderr --------------------------------> Railway logs
Authoritative domain audit evidence ------------------> owning domain service
```

### 4.2 Backend independence

Application instrumentation SHALL NOT depend on Grafana-specific APIs.

The application contract is OpenTelemetry/OTLP plus the Verigence structured event schema. This permits the telemetry backend to change later without rewriting domain services.

### 4.3 Failure isolation

Observability backend failure MUST NOT normally fail a business request, authentication flow, document-processing job, audit operation or rule evaluation.

Telemetry exporters SHALL use bounded queues/buffers and non-blocking/batched export where supported.

Telemetry backpressure MUST NOT create unbounded application memory or disk growth.

---

## 5. Telemetry signals and responsibilities

Verigence uses four complementary diagnostic concepts.

| Concept | Purpose | Typical cardinality | Retention role |
|---|---|---:|---|
| **Logs/events** | Detailed diagnostic/business-process milestones | Medium/high | Operational troubleshooting |
| **Traces** | Causal request/job path and latency | High | Distributed troubleshooting |
| **Metrics** | Aggregated rates, latency, errors, saturation | Low | Monitoring/alerting/trends |
| **Correlation ID** | Human-friendly cross-module diagnostic lookup | High | Link user/support report to telemetry |

A domain identifier such as `document_id` or `tenant_id` SHALL NOT be used as a replacement for `trace_id` or `correlation_id`.

---

## 6. Identifier model

### 6.1 `trace_id`

`trace_id` is the OpenTelemetry distributed trace identifier.

It identifies one technical distributed execution and SHALL follow OpenTelemetry/W3C Trace Context propagation where supported.

### 6.2 `span_id`

`span_id` identifies one operation inside a trace.

### 6.3 `correlation_id`

`correlation_id` is the mandatory Verigence human/operator diagnostic identifier.

It SHALL:

- be accepted from trusted upstream Verigence calls when valid;
- be generated when absent;
- be forwarded on downstream Verigence calls;
- be returned in API response headers;
- be retained across asynchronous work where feasible;
- be available in structured logs;
- be safe to display to an end user/support operator as a reference.

Canonical HTTP header:

```http
X-Correlation-ID: <value>
```

Recommended validation:

- length: 1–128 characters;
- allowed characters: `A-Z a-z 0-9 . _ : -`;
- invalid values are replaced rather than trusted.

### 6.4 Domain identifiers

Attach domain identifiers only where they naturally exist and are permitted for telemetry use:

```text
tenant_id
actor_id
project_id
booking_id
subject_id
document_id
processing_job_id
processing_run_id
workflow_task_id
ruleset_id / ruleset_version
```

Domain identifiers belong in logs/traces, not unbounded metric labels.

---

## 7. OpenTelemetry resource contract

Every process exporting OTel telemetry MUST identify itself explicitly.

### 7.1 Mandatory resource attributes

Use OpenTelemetry semantic conventions where available.

| Attribute | Requirement | Example |
|---|---|---|
| `service.namespace` | MUST | `verigence` |
| `service.name` | MUST | `verigence-security` |
| `service.version` | MUST | immutable build/release identifier; preferably Git SHA or release+SHA |
| `deployment.environment.name` | MUST | `development`, `staging`, `production` |
| `service.instance.id` | SHOULD | Railway/container/process instance identifier |

### 7.2 Verigence resource attributes

The following Verigence-specific resource attributes SHOULD be present when known:

```text
verigence.git.sha
verigence.build.time
verigence.release
verigence.runtime
verigence.region
```

### 7.3 Environment values

Canonical OTel environment values:

```text
development
staging
production
test
```

Repositories MAY keep internal values such as `dev`, but the OTel resource SHALL map them to the canonical value.

### 7.4 Semantic-convention version discipline

The shared Verigence observability implementation SHALL pin compatible OpenTelemetry SDK/instrumentation versions.

Individual services SHOULD NOT independently opt into incompatible semantic-convention versions.

Upgrades to HTTP/database/messaging semantic conventions SHALL be made centrally and tested across representative services.

---

## 8. Structured log/event contract

### 8.1 Format

Production and shared DEV runtime logs SHALL be machine-readable structured records.

JSON is the preferred stdout representation.

Local developer mode MAY use a readable console renderer if the underlying event fields remain equivalent.

### 8.2 Mandatory fields

Every application-generated structured event MUST include or inherit the following where technically available:

```json
{
  "timestamp_utc": "2026-08-21T18:20:45.123Z",
  "severity": "INFO",
  "event_name": "http_request_completed",
  "service_name": "verigence-security",
  "service_version": "091c573de3f0471d81aa9f8a0388980fea22e04a",
  "environment": "development",
  "git_sha": "091c573de3f0471d81aa9f8a0388980fea22e04a",
  "correlation_id": "8c9720fb-3ed2-47d0-ac5a-309050c4688d",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7"
}
```

`trace_id` and `span_id` are required when the event occurs inside an active trace/span. They MUST NOT be fabricated merely to populate a field.

### 8.3 Conditional common fields

Add where applicable:

```text
request_id
http_method
http_route
http_status_code
duration_ms
outcome
failure_stage
error_code
error_category
retryable
exception_type
dependency_name
dependency_type
actor_type
tenant_id
actor_id
project_id
booking_id
subject_id
document_id
processing_job_id
processing_run_id
worker_id
job_type
attempt_no
```

### 8.4 Event naming

`event_name` SHALL be stable, lowercase `snake_case` and describe an event or completed state, for example:

```text
http_request_completed
authentication_denied
authorization_denied
user_directory_query_failed
document_upload_received
document_storage_completed
processing_job_started
processing_job_failed
rule_evaluation_completed
audit_event_persisted
dependency_request_failed
```

Avoid event names that are full sentences.

### 8.5 Outcome values

Use a small controlled vocabulary where applicable:

```text
SUCCESS
FAILURE
DENIED
RETRY
SKIPPED
DEGRADED
TIMEOUT
CANCELLED
```

### 8.6 Severity

Canonical usage:

- `DEBUG` — low-level diagnostic detail; disabled in production by default.
- `INFO` — normal meaningful lifecycle/business-process milestones.
- `WARNING` — recoverable abnormal condition, retry, degradation or expected failure deserving attention.
- `ERROR` — failed operation/request/job requiring diagnosis.
- `CRITICAL` — process/service cannot safely continue or major control is compromised.

A 4xx response is not automatically `ERROR`. Severity depends on operational meaning.

For example:

- invalid user input: `INFO` or `WARNING`;
- repeated dependency authentication failure: `ERROR`;
- expected permission denial: usually `INFO`/`WARNING` with `outcome=DENIED`;
- unexpected exception: `ERROR`.

---

## 9. Required HTTP request telemetry

Every backend HTTP service SHALL emit request telemetry through common middleware/instrumentation.

### 9.1 Server span

Every inbound request SHOULD create an OTel server span using HTTP semantic conventions.

The span SHOULD contain the route template, not a high-cardinality raw path, when a route template exists.

Example:

```text
GET /security/v1/platform/users
POST /v1/tenants/{tenantId}/subjects/{subjectId}/documents
```

### 9.2 Request completion log

Every request SHALL produce one completion event, even for handled 4xx responses.

Minimum fields:

```json
{
  "event_name": "http_request_completed",
  "http_method": "GET",
  "http_route": "/security/v1/platform/users",
  "http_status_code": 200,
  "duration_ms": 37.4,
  "outcome": "SUCCESS",
  "correlation_id": "...",
  "trace_id": "...",
  "span_id": "..."
}
```

Do not log query parameter values by default. If a query dimension is diagnostically important, add a specific safe field rather than copying the raw query string.

### 9.3 Response correlation

Every backend response SHALL include:

```http
X-Correlation-ID: <same-id>
```

### 9.4 User-safe error response

Unexpected 5xx responses SHALL NOT expose stack traces, SQL, secrets, provider internals or raw exception messages to the browser/client.

A safe pattern is:

```json
{
  "code": "INTERNAL_ERROR",
  "message": "Unexpected server error",
  "correlationId": "8c9720fb-3ed2-47d0-ac5a-309050c4688d"
}
```

Module-specific established API envelopes MAY wrap this information while preserving the correlation/reference ID.

---

## 10. Handled failure telemetry

Handled failures MUST be observable.

A service SHALL NOT rely solely on a returned 401/403/404/409/422 status to explain why a request failed.

### 10.1 Required handled-failure fields

```text
event_name
outcome=DENIED or FAILURE
failure_stage
error_code
error_category
retryable
correlation_id
trace_id/span_id when available
```

Example:

```json
{
  "event_name": "authorization_denied",
  "severity": "WARNING",
  "outcome": "DENIED",
  "failure_stage": "authorization",
  "error_code": "SEC-RBAC-002",
  "error_category": "AUTHORIZATION",
  "retryable": false,
  "required_permission": "security.platform.user.read"
}
```

Do not include raw tokens or full sensitive claim payloads.

---

## 11. Unexpected exception telemetry

Unexpected exceptions MUST be logged exactly once at the owning boundary with:

```text
event_name
failure_stage
error_code (generic internal code if no specific code exists)
exception_type
exception_message (sanitized if necessary)
exception_stacktrace in backend telemetry
correlation_id
trace_id
span_id
service/version/environment
```

OTel span status SHOULD be set to error where applicable and an exception event SHOULD be recorded using OpenTelemetry conventions.

Avoid duplicate full stack traces at every layer. Intermediate layers may add context but should not each re-log the same exception with a full stack unless ownership changes materially.

---

## 12. Failure-stage standard

Important execution boundaries SHALL use named `failure_stage` values.

Initial recommended catalog:

### Security

```text
identity_resolution
credential_verification
authentication
authorization
session_validation
token_issue
user_directory_query
admin_context_resolution
clerk_dependency
database_query
```

### DI

```text
upload_acceptance
mime_detection
quality_validation
document_store
job_claim
classification
provider_classification
provider_extraction
normalization
validation
scoring
result_persist
search_index
retry_backout
scheduler
```

### Audit Core

```text
request_validation
security_context
project_provisioning
readiness_check
project_activation
event_validation
event_persist
event_read
di_proxy
database_query
```

### Rule Engine

```text
ruleset_load
rule_input_validation
rule_evaluation
decision_aggregation
decision_persist
database_query
```

### Web

```text
browser_request
session_resolution
security_proxy
upstream_request
upstream_response
page_data_load
client_render
```

Services MAY extend this list, but new values SHOULD be documented in their error/telemetry catalogue.

---

## 13. Error-code contract

Each service SHALL expose stable internal diagnostic error codes.

Recommended families:

```text
WEB-UPSTREAM-xxx
WEB-SESSION-xxx
WEB-CLIENT-xxx

SEC-AUTH-xxx
SEC-RBAC-xxx
SEC-DB-xxx
SEC-INTEGRATION-xxx
SEC-CONFIG-xxx

DI-INGEST-xxx
DI-QUALITY-xxx
DI-STORE-xxx
DI-OCR-xxx
DI-PROCESS-xxx
DI-DB-xxx

AUD-PROJECT-xxx
AUD-EVENT-xxx
AUD-STORE-xxx
AUD-INTEGRATION-xxx

RULE-LOAD-xxx
RULE-EVAL-xxx
RULE-STORE-xxx
RULE-INTEGRATION-xxx
```

A public API error code may differ from an internal diagnostic error code if required by an established public contract. The internal diagnostic code SHALL remain available in telemetry.

Stable error codes SHALL NOT encode free-form text, user IDs, document IDs or timestamps.

---

## 14. Dependency telemetry

Every important external or cross-service dependency SHOULD be visible as a child span and SHOULD emit a diagnostic failure event on failure.

Dependencies include:

```text
PostgreSQL / database
Clerk / identity provider
Security service
DI service
Audit Core service
Rule Engine
object storage / R2
Gemini or other AI provider
future queue/event infrastructure
external HTTP APIs
```

### 14.1 Required dependency dimensions

```text
dependency_name
dependency_type
operation
duration_ms
outcome
error_code / exception_type on failure
http_status_code where applicable
```

Do not log:

- API keys;
- full connection strings;
- database credentials;
- Authorization headers;
- provider request/response bodies containing business data.

### 14.2 Database telemetry

Use OpenTelemetry SQLAlchemy/driver instrumentation where supported.

Do not export SQL bind values containing business data.

Database spans SHOULD identify database system and operation without turning raw SQL text into a sensitive-data channel.

### 14.3 HTTP client telemetry

Use OpenTelemetry HTTP client instrumentation (`httpx`, fetch or equivalent) where supported.

W3C trace context and `X-Correlation-ID` SHALL be forwarded on Verigence internal service calls.

---

## 15. Asynchronous jobs and worker telemetry

A background job is a first-class observable operation.

### 15.1 Required job context

Where available:

```text
job_id
job_type
worker_id
attempt_no
correlation_id
originating_trace_id or span link context
scheduled_at
started_at
completed_at
duration_ms
outcome
error_code
retryable
```

### 15.2 Trace propagation

When asynchronous work is directly caused by an upstream request and the trace context can be persisted safely, propagate it.

Where the job starts substantially later or represents a new execution lifecycle, use an OTel span link to the originating context where practical rather than forcing an artificially long parent span.

`correlation_id` SHOULD remain stable across the business interaction even when a new technical trace is created for a delayed retry.

### 15.3 Required worker lifecycle events

Examples:

```text
job_claimed
job_started
job_completed
job_retry_scheduled
job_retry_started
job_failed
job_backout_created
stale_job_reclaimed
scheduler_run_completed
```

---

## 16. Tracing standard

### 16.1 Automatic instrumentation first

Use supported automatic/library instrumentation for:

- FastAPI/ASGI;
- HTTPX or equivalent HTTP clients;
- SQLAlchemy/database drivers;
- supported browser/frontend frameworks where practical.

Custom spans SHALL be added only around diagnostically meaningful domain operations.

### 16.2 Span naming

Span names SHALL be stable and low-cardinality.

Good:

```text
security.authenticate
security.resolve_admin_context
di.document_intake
di.process_document
di.provider_extract
audit.project_activate
rule.evaluate
```

Bad:

```text
process document 9d1a...
login john@example.com
GET /users/4c02e1...
```

### 16.3 Span attributes

Use OTel semantic attributes when available.

Custom Verigence span attributes SHOULD use a controlled namespace, for example:

```text
verigence.correlation_id
verigence.tenant.id
verigence.actor.type
verigence.document.id
verigence.job.id
verigence.error.code
verigence.failure.stage
verigence.ruleset.version
```

Do not attach high-volume raw content to spans.

### 16.4 Error recording

Failed spans SHOULD record:

```text
error.type
exception.type
exception.message where safe
exception.stacktrace in backend telemetry
verigence.error.code
verigence.failure.stage
```

---

## 17. Trace/log correlation

Structured application logs SHALL contain active `trace_id` and `span_id` when available.

For non-OTLP JSON logs, use top-level fields:

```text
trace_id
span_id
trace_flags (optional)
```

The shared logging layer SHOULD automatically inject these fields so individual business functions do not manually retrieve OTel span context.

A Grafana operator should be able to move from:

```text
log -> trace
trace -> related logs
correlation_id -> all services
```

without copying multiple unrelated identifiers manually.

---

## 18. Metrics standard

Metrics are aggregated monitoring signals, not a storage mechanism for business identifiers.

### 18.1 Required baseline metric classes

Each backend service SHALL expose/export equivalents of:

```text
request count
request duration
request error count
active/in-flight requests where useful
process/runtime health
```

Worker services SHALL additionally provide:

```text
jobs started
jobs completed
jobs failed
jobs retried
job duration
backlog/pending count where available
oldest pending age where available
```

Dependency metrics SHOULD include:

```text
request/call count
duration
error/timeout count
```

### 18.2 Metric naming

Prefer OTel semantic-convention metrics when auto-instrumentation provides them.

Custom metrics SHOULD use a stable namespace such as:

```text
verigence.di.documents.processed
verigence.di.processing.duration
verigence.security.authentication.attempts
verigence.security.authorization.denials
verigence.audit.project.activation
verigence.rule.evaluations
```

Names SHALL NOT include environment, Tenant, user or deployment revision. Those belong in attributes/resource context where safe.

### 18.3 Metric units

Use explicit standard units:

```text
seconds for durations
bytes for size
1 for counts
```

### 18.4 Cardinality rules — mandatory

The following MUST NOT be metric labels/attributes:

```text
correlation_id
trace_id
span_id
user_id / actor_id
document_id
subject_id
project_id
booking_id
request_id
filename
email
phone number
raw URL
raw exception message
```

Potentially high-cardinality dimensions such as `tenant_id`, `ruleset_id`, `document_type_key` or route variants require explicit review before metric use.

Preferred metric dimensions are bounded values such as:

```text
service
http_method
http_route template
http_status_code / status class
outcome
dependency_name
job_type
error_category
actor_type
```

### 18.5 Exemplars

Where supported, metrics MAY use exemplars to link an abnormal metric sample to a trace without putting trace IDs into normal metric labels.

---

## 19. Initial sampling policy

Sampling SHALL be configurable centrally.

### 19.1 Development

Default recommendation:

```text
traces: 100%
logs: INFO and above; DEBUG only temporarily
errors: 100%
metrics: 100% aggregated measurements
```

### 19.2 Production launch

At initial startup-scale production volumes, the default SHOULD favour diagnostic completeness while monitoring telemetry consumption:

```text
errors/failures: 100%
critical business journeys: 100%
normal successful traces: initially 100% where affordable, then reduce only from measured usage
logs: INFO and above with controlled event volume
DEBUG: disabled
```

Sampling MUST NOT discard all evidence for errors or critical security/processing failures.

If future volume requires tail/head sampling changes, those changes SHALL be owned centrally by Observability governance.

---

## 20. Sensitive-data and privacy standard

This section is mandatory and overrides convenience debugging.

### 20.1 Never log/export

```text
passwords
OTP values
access tokens
refresh tokens
session tokens
Authorization headers
private keys
API secrets
Clerk secrets
Gemini/provider API keys
database URLs containing credentials
complete connection strings
raw uploaded document bytes
raw images/PDFs
full AI prompts containing customer/document data
raw AI provider responses containing extracted customer/document data
cookie contents
```

### 20.2 Do not log raw business/PII field values

Examples that SHOULD NOT appear in logs/traces:

```text
PAN/Aadhaar/passport numbers
bank account numbers
phone numbers
email addresses unless explicitly approved and masked
postal addresses
customer names when an opaque identifier is sufficient
extracted document field values
free-form document text
```

Prefer:

```text
field_key=pan_number
found_status=FOUND
confidence=92
normalization_status=SUCCESS
```

instead of the value itself.

### 20.3 File metadata

Filenames can contain names/account identifiers and SHOULD be treated as potentially sensitive. Prefer document IDs plus MIME/size unless filename is demonstrably required and safely sanitized.

### 20.4 Redaction layer

The shared observability implementation SHALL provide a central redaction/sanitization processor rather than relying only on developer discipline.

At minimum it SHOULD:

- redact known secret field names;
- reject/replace Authorization/cookie/token fields;
- mask configured PII fields;
- truncate unexpectedly large values;
- prevent binary/raw content logging.

### 20.5 Production tests

CI/integration tests SHALL include representative secret/PII markers and assert that emitted telemetry does not contain them.

---

## 21. Frontend/Web telemetry

Web observability SHALL not stop at backend APIs.

### 21.1 Required Web behaviour

Web SHALL:

- create/retain `correlation_id` for relevant user journeys;
- forward correlation ID to backend calls;
- capture sanitized client-side errors;
- identify deployed Web revision;
- capture upstream service failures without exposing backend stack traces;
- display a safe support reference for material failures.

### 21.2 User-visible error reference

Example:

```text
Something went wrong while loading this page.
Reference: 8c9720fb
```

The display MAY shorten the correlation ID, but the application SHALL retain the full value internally/for copying where practical.

### 21.3 Browser privacy

Browser telemetry MUST NOT include form contents, passwords, token values, document bytes or sensitive DOM text.

### 21.4 OTLP export

Browser telemetry SHOULD be sent through an approved collector/proxy pattern rather than embedding privileged backend observability credentials in client JavaScript.

---

## 22. Service health and version contract

Every backend service SHALL expose:

```text
/health/live
/health/ready
/version
```

Equivalent pre-existing paths MAY remain as backward-compatible aliases.

### 22.1 `/health/live`

Confirms the process is alive. It SHOULD NOT perform expensive dependency calls.

### 22.2 `/health/ready`

Confirms the service can perform its mandatory core operation. Mandatory dependencies SHOULD be reflected.

### 22.3 `/version`

Minimum safe response:

```json
{
  "service": "verigence-security",
  "version": "2.0.0",
  "gitSha": "091c573de3f0471d81aa9f8a0388980fea22e04a",
  "buildTime": "2026-08-21T16:40:00Z",
  "environment": "development"
}
```

No secrets/configuration values SHALL be exposed.

---

## 23. Deployment identity contract

CI/CD SHALL inject immutable deployment identity into each runtime.

Recommended variables:

```text
VERIGENCE_SERVICE_NAME
VERIGENCE_GIT_SHA
VERIGENCE_BUILD_TIME
VERIGENCE_RELEASE
VERIGENCE_ENVIRONMENT
```

The observability bootstrap SHALL map these to OTel resource attributes and structured log fields.

A deployment SHALL be diagnosable without asking whether Railway is running the same code as repository HEAD.

---

## 24. Migration/schema diagnostic contract

Database-owning services SHALL expose deployment evidence sufficient to identify the expected migration/schema version.

CI/CD SHALL verify migration compatibility before or during deployment.

At minimum diagnostics should answer:

```text
application Git SHA
expected migration head/version
actual migration head/version
```

Migration version MAY be published through a deployment manifest or safe diagnostics artifact rather than a public endpoint.

---

## 25. Service-specific baseline events and spans

### 25.1 Security

Required visibility should include:

```text
authentication attempt/result
authorization decision/denial
identity resolution
session/token validation
token issuance
admin-context resolution
user-directory query
Clerk dependency
DB dependency
```

Never log credentials or tokens.

### 25.2 DI

Required visibility should include:

```text
document intake
quality validation
storage write/read
processing job lifecycle
classification
extraction provider request/result metadata
normalization/validation summary
confidence scoring
persistence
retry/backout/scheduler
```

Never log raw extracted field values, full AI prompts/responses or document content.

### 25.3 Audit Core

Required visibility should include:

```text
project orchestration
provisioning
readiness checks
activation
evidence/event validation
event persistence/read
Security context validation
DI proxy/integration
```

Observability telemetry remains separate from Audit Core authoritative evidence.

### 25.4 Rule Engine

Required visibility should include:

```text
ruleset load/version
input validation
rule evaluation duration/result summary
decision aggregation
persistence
external dependency failures
```

Do not log full sensitive rule inputs when identifiers/outcome summaries are sufficient.

### 25.5 Web

Required visibility should include:

```text
page journey start/result
backend proxy request/result
client exception
session resolution
page-data loading failure
service/version context
```

---

## 26. Example Python/FastAPI bootstrap contract

The shared Python observability package should eventually expose a small API conceptually similar to:

```python
configure_observability(
    service_name="verigence-security",
    service_version=os.environ["VERIGENCE_GIT_SHA"],
    environment="development",
)
```

The shared bootstrap SHOULD configure:

```text
OpenTelemetry Resource
TracerProvider
MeterProvider
OTLP exporters
batch span processor
metric reader/exporter
FastAPI instrumentation
HTTP client instrumentation
SQLAlchemy instrumentation
structured logging
trace/span injection into logs
correlation middleware
redaction processor
shutdown/flush handling
```

Individual service business code SHOULD NOT need to configure exporters directly.

---

## 27. Example structured events

### 27.1 Successful HTTP request

```json
{
  "timestamp_utc": "2026-08-21T18:20:45.123Z",
  "severity": "INFO",
  "event_name": "http_request_completed",
  "service_name": "verigence-security",
  "environment": "development",
  "git_sha": "091c573",
  "correlation_id": "8c9720fb-3ed2-47d0-ac5a-309050c4688d",
  "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736",
  "span_id": "00f067aa0ba902b7",
  "http_method": "GET",
  "http_route": "/security/v1/platform/users",
  "http_status_code": 200,
  "duration_ms": 37.4,
  "outcome": "SUCCESS"
}
```

### 27.2 Dependency failure

```json
{
  "severity": "ERROR",
  "event_name": "dependency_request_failed",
  "service_name": "verigence-di",
  "correlation_id": "...",
  "trace_id": "...",
  "span_id": "...",
  "failure_stage": "provider_extraction",
  "dependency_name": "gemini",
  "dependency_type": "ai_provider",
  "duration_ms": 5021.7,
  "outcome": "TIMEOUT",
  "error_code": "DI-OCR-003",
  "retryable": true,
  "exception_type": "ReadTimeout"
}
```

### 27.3 Worker completion

```json
{
  "severity": "INFO",
  "event_name": "processing_job_completed",
  "service_name": "verigence-di-worker",
  "correlation_id": "...",
  "trace_id": "...",
  "processing_job_id": "...",
  "document_id": "...",
  "job_type": "INITIAL",
  "attempt_no": 1,
  "duration_ms": 4381.3,
  "outcome": "SUCCESS"
}
```

---

## 28. Required tests for every service

Observability is not complete merely because telemetry code exists.

Every integrated service SHALL have automated tests proving the baseline behaviour.

### 28.1 Correlation tests

At minimum:

```text
missing correlation ID -> service creates one
valid correlation ID -> service echoes/propagates it
invalid correlation ID -> service replaces it safely
response includes X-Correlation-ID
```

### 28.2 Structured log tests

Assert that representative request and error events include mandatory context fields.

### 28.3 Trace tests

Using an in-memory/test exporter where practical, assert:

```text
request produces server span
outbound dependency produces child/client span
error marks span/records error
generated log event contains active trace_id/span_id
```

### 28.4 Redaction tests

Inject markers resembling:

```text
password
Bearer token
API key
OTP
PII/document field value
```

and assert they do not appear unredacted in emitted telemetry.

### 28.5 Version tests

Assert `/version` reports the injected immutable revision/environment.

### 28.6 Health tests

Assert `/health/live` and `/health/ready` semantics.

### 28.7 Error-reference tests

Unexpected errors SHALL return a safe client response containing the correlation/reference ID while backend telemetry contains the diagnostic exception context.

### 28.8 Async-job tests

Worker services SHALL test correlation preservation and job start/success/failure telemetry.

---

## 29. Post-deployment observability smoke tests

Every deployment pipeline SHALL eventually run a small observability-aware smoke suite after readiness.

The suite SHOULD verify:

```text
service health
/version reflects expected SHA
correlation ID echo
representative successful operation
representative handled denial/error
telemetry backend path is operational where practical
critical worker heartbeat/job if applicable
```

A deployment SHALL NOT be marked production-ready if the application is healthy but the required telemetry integration is silently absent.

Observability backend temporary outage itself MUST NOT fail the business transaction; the deployment test should distinguish instrumentation absence from backend unavailability.

---

## 30. Repository compliance manifest — future machine contract

Each runtime repository SHALL eventually contain a machine-readable file, recommended path:

```text
.observability/compliance.yaml
```

Template:

```yaml
schemaVersion: 1
standard: VOBS-STD-001
service:
  name: verigence-security
  language: python
  type: api

signals:
  logs: true
  traces: true
  metrics: true

correlation:
  inbound: true
  outbound: true
  responseHeader: X-Correlation-ID

endpoints:
  liveness: /health/live
  readiness: /health/ready
  version: /version

instrumentation:
  httpServer: true
  httpClient: true
  database: true
  backgroundJobs: false

privacy:
  redactionTests: true
  rawDocumentContentProhibited: true
  credentialsProhibited: true

ci:
  structuredLogTests: true
  traceTests: true
  correlationTests: true
  versionTests: true
  observabilitySmokeTest: true
```

The governance phase SHALL define the schema and validator. Services SHALL NOT self-certify unsupported capabilities as `true`; tests/checks must prove the declaration.

---

## 31. Pull-request governance contract — target state

This section defines the target enforcement model to be implemented after this template is approved.

### 31.1 Required PR check

Every runtime repository SHALL have a required GitHub status check named approximately:

```text
Observability Compliance
```

Branch protection SHALL require this check before merge to protected integration/release branches.

### 31.2 Check responsibilities

The compliance check SHALL eventually verify at minimum:

1. `.observability/compliance.yaml` exists and validates against the approved schema.
2. the repository declares the current VOBS standard version;
3. mandatory service identity/version configuration exists;
4. correlation middleware/propagation tests pass;
5. structured logging tests pass;
6. trace/log correlation tests pass;
7. redaction/secret-leak tests pass;
8. health/version endpoint tests pass for backend services;
9. worker telemetry tests pass where workers exist;
10. prohibited direct secret/raw-content logging patterns are scanned;
11. new externally callable routes/background jobs introduced by a PR are covered by the service observability layer;
12. post-deploy smoke suite includes observability assertions where applicable.

### 31.3 New route rule

A new API route does not require bespoke logging statements merely for compliance if common middleware automatically provides request/trace/correlation telemetry.

However, a route introducing a new important dependency, failure stage or business operation SHALL add the relevant domain/dependency telemetry and tests.

### 31.4 New background job rule

A new worker/job/scheduler MUST declare and test:

```text
correlation/job context
start/completion telemetry
failure telemetry
retry semantics if applicable
trace/span or link behaviour
```

### 31.5 New dependency rule

A new database, HTTP, storage, queue or external-provider integration MUST be instrumented through approved instrumentation or a reviewed custom span/event implementation.

### 31.6 Merge blocking

Once governance is activated, a PR with failing Observability Compliance SHALL NOT merge to a protected branch.

Observability compliance SHALL be treated like tests/security checks, not an optional reviewer preference.

### 31.7 Exceptions

A future governance document MAY define a tightly controlled emergency exception process. Normal feature delivery SHALL NOT bypass the required check.

Any exception must be explicit, time-bounded, owner-approved and create follow-up remediation work. Silent bypass is prohibited.

---

## 32. PR author checklist — future template

Every PR template SHOULD eventually include:

```text
Observability impact
[ ] No new externally observable runtime behaviour
OR
[ ] New/changed route is covered by common HTTP telemetry
[ ] New/changed dependency has spans/failure telemetry
[ ] New/changed worker/job has lifecycle telemetry
[ ] Error codes/failure stages updated where needed
[ ] No secret/PII/raw-document logging introduced
[ ] Correlation propagation preserved
[ ] Tests added/updated
[ ] /version/deployment identity unaffected or updated correctly
```

The checkbox is supportive; automated checks remain authoritative.

---

## 33. Definition of Done for a service

A service is VOBS-STD-001 compliant only when all applicable items are demonstrated:

- OpenTelemetry initialized with explicit service resource identity;
- structured logs use the common event contract;
- correlation ID is generated/validated/propagated/returned;
- logs correlate to active traces;
- HTTP server/client instrumentation is active where applicable;
- database instrumentation is active where applicable;
- important custom domain spans/events exist;
- handled failures emit diagnostic events;
- unexpected failures are safe to clients and detailed internally;
- error codes and failure stages are stable/documented;
- PII/secrets/raw document content are protected;
- required metrics are low-cardinality;
- background jobs are observable where applicable;
- `/health/live`, `/health/ready`, `/version` exist for backend services;
- immutable Git SHA/build identity is present;
- tests prove correlation/log/trace/redaction/version behaviour;
- service appears in central telemetry backend;
- representative post-deploy smoke test passes;
- `.observability/compliance.yaml` exists once governance is activated.

---

## 34. Definition of Done for a new feature/PR

A feature that adds or materially changes runtime behaviour is not complete until observability has been considered.

Examples:

### New API

```text
common HTTP span/log automatically applies
new dependency instrumented
handled errors have stable codes/stages
correlation preserved
safe client failure response tested
```

### New worker

```text
job span/lifecycle events
correlation/job identifiers
retry/failure telemetry
worker metrics
redaction tests
```

### New external provider

```text
client span
provider name/type
latency/outcome
safe provider error classification
no request/response body leakage
```

### New rules

```text
ruleset version in trace/log context
summary outcome metrics
evaluation duration
no raw sensitive inputs in metrics/logs
```

---

## 35. Operational dashboard minimums

Once central Grafana integration is active, each service SHOULD have a dashboard showing at least:

```text
request/work rate
error/failure rate
p50/p95/p99 latency where useful
recent error codes
critical dependency health/latency
running Git/service version where practical
worker backlog/retries for worker services
```

The platform dashboard SHOULD show cross-service health and critical user journeys.

---

## 36. Initial alert minimums

Alerts should be actionable and low-noise.

Initial categories SHOULD include:

```text
service readiness unavailable
sustained 5xx/error-rate increase
dependency outage/timeouts
worker backlog/stuck jobs
repeated authentication infrastructure failures
post-deploy smoke failure
telemetry exporter sustained failure/drop condition
```

A single expected 4xx response SHOULD NOT page operators.

---

## 37. Cost/volume guardrails

The initial target backend is Grafana Cloud Free, so telemetry volume must remain disciplined.

Guardrails:

- never use raw business data as logs for convenience;
- DEBUG disabled in production;
- avoid duplicate request logs from multiple middleware layers;
- avoid raw SQL bind values;
- avoid request/response bodies by default;
- avoid unbounded metric labels;
- use stable route templates;
- measure telemetry usage regularly;
- sample successful traces only when measured usage requires it;
- retain Railway logs as runtime fallback rather than duplicating every log through multiple custom vendor drains.

Telemetry optimization SHALL preserve 100% error visibility for critical failures wherever practical.

---

## 38. Startup rollout plan

Recommended implementation sequence after approval:

### Phase 1 — common package/spec foundation

1. Approve VOBS-STD-001.
2. Create shared Python observability bootstrap in `verigence-observability` or an approved shared package.
3. Create common redaction processor.
4. Create compliance manifest schema.
5. Create test helpers/in-memory exporters.

### Phase 2 — reference implementation

Use one Python service as the first full OTel reference implementation and prove:

```text
request -> trace -> dependency spans -> logs -> Grafana
correlation_id search across logs
safe 5xx reference
version/Git SHA
redaction
metrics
```

DI already has substantial structured domain logging and is a strong candidate for adaptation; Security has broad cross-service importance and is a strong candidate for the canonical middleware/authentication reference. The exact first repository may be chosen based on active branch/PR work so observability does not create unnecessary merge conflicts.

### Phase 3 — platform rollout

Apply the approved shared implementation to:

```text
Security
DI
Audit Core
Rule Engine
Web
```

### Phase 4 — governance

1. Add `.observability/compliance.yaml` to every runtime repository.
2. Add `Observability Compliance` workflow/check.
3. Add PR template section.
4. Add branch-protection required check.
5. Add repository-specific smoke tests.
6. Add central compliance inventory/dashboard.

### Phase 5 — production hardening

1. Verify telemetry volume/cost.
2. Tune sampling if required.
3. Establish initial SLOs/alerts.
4. Run secret/PII telemetry audit.
5. Exercise incident diagnostics from a real correlation ID.

---

## 39. Compatibility with existing DI logging

DI's existing `structlog` domain events SHOULD be retained where useful.

The target is not to replace meaningful events such as:

```text
classification_result
extraction_result
normalization_summary
validation_summary
processing_job_completed
```

Instead, the shared implementation should:

- inject standard service/version/environment context;
- inject OTel `trace_id`/`span_id`;
- enforce redaction;
- standardize stdlib/structlog integration;
- export via OTLP;
- remove unsafe raw field/prompt/response logging;
- add metrics/traces around the existing event model.

Custom Axiom-specific export SHOULD not be expanded as the platform moves to OTel/OTLP.

---

## 40. OpenTelemetry reference conventions

Implementations SHALL prefer current OpenTelemetry semantic conventions for standard concepts rather than inventing equivalents.

Key examples:

```text
service.name
service.namespace
service.version
service.instance.id
deployment.environment.name
http.request.method
http.route
http.response.status_code
error.type
exception.type
exception.message
exception.stacktrace
```

For non-OTLP structured logs, `trace_id` and `span_id` SHALL remain top-level fields to preserve log/trace correlation.

The shared implementation package owns compatibility mapping when OTel semantic conventions evolve.

Official references:

- https://opentelemetry.io/docs/
- https://opentelemetry.io/docs/specs/otel/logs/
- https://opentelemetry.io/docs/specs/semconv/
- https://opentelemetry.io/docs/specs/semconv/resource/service/
- https://opentelemetry.io/docs/concepts/context-propagation/

---

## 41. Governance readiness criteria for this template

Before VOBS-STD-001 becomes a mandatory protected-branch governance rule, Verigence SHALL complete:

1. review/approval of this template;
2. compliance YAML JSON Schema or equivalent;
3. shared language-specific bootstrap/test helpers for supported stacks;
4. at least one fully compliant reference service;
5. CI validator implementation;
6. clear failure messages/remediation guidance;
7. rollout plan for active open PRs/feature branches so existing work is not silently excluded;
8. branch protection activation only after each target repository has the baseline implementation.

Governance SHOULD be activated repository-by-repository after that repository becomes compliant, avoiding a policy that blocks all engineering before the baseline implementation exists.

---

## 42. Change control

VOBS-STD-001 is an implementation standard subordinate to VOBS-REQ-001.

Material changes SHALL:

1. record rationale;
2. identify affected signals/services;
3. evaluate backward compatibility;
4. update compliance schema/checks where applicable;
5. increment the template version when approved.

Individual repositories SHALL NOT silently redefine mandatory platform fields or propagation rules.

---

## 43. Immediate next deliverables after approval

Do not begin broad service-by-service edits until this template is accepted as the common contract.

Once accepted, the next governance/implementation artifacts should be:

```text
1. .observability/compliance.yaml schema
2. shared Python OTel + logging bootstrap
3. common redaction rules/tests
4. observability test helper package
5. Observability Compliance GitHub Action
6. PR template observability section
7. branch-protection rollout plan
8. Grafana Cloud OTLP configuration/runbook
9. first reference-service implementation
10. active-PR/branch convergence plan for Security, DI, Audit Core, Rule Engine and Web
```

The key governance principle is:

> New code should inherit observability by default through shared middleware/instrumentation, while CI proves that the platform contract remains active. Developers should not need to remember to hand-write request logging for every endpoint, but they must add telemetry for new domain stages, dependencies and asynchronous work.

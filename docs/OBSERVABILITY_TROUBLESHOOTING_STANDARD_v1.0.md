# Verigence Observability — Troubleshooting Standard v1.0

**Document ID:** VOBS-OPS-001  
**Version:** 1.0  
**Status:** WORKING STANDARD  
**Date:** 2026-08-21  
**Repository:** `verigence/verigence-observability`  
**Parent baseline:** `docs/OBSERVABILITY_BASELINE_REQUIREMENTS_v1.0.md` (VOBS-REQ-001)

---

## 1. Purpose

This document translates the Verigence Observability baseline into a practical troubleshooting model for a startup-scale, multi-service platform.

The immediate objective is to reduce DEV incident diagnosis from hours to minutes without introducing paid observability tooling.

Current and planned participants include:

- `verigence-web`
- `verigence-security`
- `verigence-di`
- `verigence-audit-core`
- Rule Engine
- future Verigence platform services

A user journey may cross several of these services plus PostgreSQL, Clerk, Railway and other dependencies. Troubleshooting must therefore become a platform capability rather than an implementation detail inside individual modules.

---

## 2. Target troubleshooting experience

For any user-visible failure, engineering should be able to answer quickly:

1. Which service first failed?
2. Which request failed?
3. Which internal stage failed?
4. Which deployed Git revision was running?
5. Which dependency was involved?
6. What stable error code and exception were recorded?
7. Which downstream services were or were not reached?

Target example:

```text
Reference: A7F9C21D

22:41:13.102 Web
GET /platform/users

22:41:13.116 Security
authentication PASS

22:41:13.123 Security
authorization SuperAdmin PASS

22:41:13.131 Security
user_directory_query FAIL
error_code=SEC-DB-001
exception=AmbiguousParameter

Security SHA: 499ce6d
Migration: 0024

First failing owner: Security
```

The platform should make this the normal incident experience rather than requiring manual investigation across repositories and deployment consoles.

---

## 3. Troubleshooting principles

### 3.1 Evidence before change

Do not change code, data, roles, configuration or deployments until the failing path has been identified as far as available evidence allows.

### 3.2 One request, one correlation ID

A single `correlation_id` must flow across all participating Verigence services.

### 3.3 Structured logs over prose-only logs

Logs must be machine-searchable and consistent across modules.

### 3.4 Handled failures must be observable

A controlled `401`, `403`, `404`, `409` or `422` still requires an internal diagnostic event identifying its actual failure stage.

### 3.5 Deployment identity is mandatory

Every service log and version endpoint must identify the running Git SHA/build revision.

### 3.6 Frontend-safe, backend-detailed

The browser should display a safe message and correlation/reference ID. Stack traces and internal dependency details remain in backend logs.

### 3.7 Cheap first

Prefer existing application code, Railway logs, GitHub Actions, PostgreSQL read-only checks and open-source libraries before introducing commercial tooling or a large self-hosted observability stack.

---

## 4. Common structured log contract

Every service-generated request/error record should contain, where applicable:

```json
{
  "timestamp_utc": "2026-08-21T16:45:23.131Z",
  "severity": "ERROR",
  "service_name": "security",
  "environment": "dev",
  "service_version": "2.0",
  "git_sha": "499ce6d",
  "correlation_id": "8c9720fb-3ed2-47d0-ac5a-309050c4688d",
  "request_id": "req-...",
  "method": "GET",
  "route": "/security/v1/platform/users",
  "status_code": 500,
  "duration_ms": 42,
  "actor_type": "USER",
  "failure_stage": "user_directory_query",
  "error_code": "SEC-DB-001",
  "dependency": "postgresql",
  "exception_type": "AmbiguousParameter"
}
```

Mandatory platform fields should remain aligned with VOBS-REQ-001.

Do not log secrets, passwords, OTPs, tokens, private keys, database URLs, raw authentication headers, or sensitive document content.

---

## 5. Correlation ID implementation

### 5.1 Generation

Web should generate a correlation ID when one is not already present. Backend services should accept/propagate the ID and generate one if absent.

### 5.2 Propagation

Every synchronous internal HTTP call should forward:

```http
X-Correlation-ID: <same-id>
```

Conceptual flow:

```text
Browser
  -> Web
      -> Security
          -> Rule Engine
          -> Audit Core
          -> DI
```

### 5.3 Response behavior

Services should return the correlation ID in the response headers.

### 5.4 User-visible reference

Web error screens should show a safe reference:

```text
Something went wrong.
Reference: 8c9720fb
```

This reference should be sufficient for engineering to locate the corresponding backend request.

---

## 6. Failure-stage logging

Services should log important boundaries and decisions, not every code line.

Suggested examples:

### Security

- `identity_resolution`
- `clerk_password_verification`
- `authentication`
- `authorization`
- `user_directory_query`
- `token_issue`

### DI

- `upload_acceptance`
- `document_store`
- `document_parse`
- `ocr`
- `extraction`
- `result_persist`

### Audit Core

- `event_validation`
- `event_write`
- `event_read`

### Rule Engine

- `rule_load`
- `rule_evaluation`
- `decision_persist`

### Web

- `browser_request`
- `security_proxy`
- `upstream_response`
- `page_data_load`

A useful request timeline should make PASS/FAIL boundaries obvious.

---

## 7. Stable error-code families

Each module should maintain stable machine-readable error codes.

Suggested families:

```text
WEB-UPSTREAM-xxx
WEB-SESSION-xxx

SEC-AUTH-xxx
SEC-RBAC-xxx
SEC-DB-xxx
SEC-INTEGRATION-xxx

DI-INGEST-xxx
DI-PARSE-xxx
DI-OCR-xxx
DI-STORE-xxx

AUD-EVENT-xxx
AUD-STORE-xxx

RULE-LOAD-xxx
RULE-EVAL-xxx
RULE-STORE-xxx
```

Every API-boundary failure should be attributable to:

- service;
- error code;
- failure stage;
- correlation ID.

Human-readable messages may change; stable error codes should not change casually.

---

## 8. Standard service endpoints

Every backend service should converge on:

```text
/health/live
/health/ready
/version
```

Suggested `/version` response:

```json
{
  "service": "security",
  "version": "2.0",
  "gitSha": "091c573de3f0471d81aa9f8a0388980fea22e04a",
  "buildTime": "2026-08-21T16:40:00Z",
  "environment": "dev"
}
```

This prevents engineers from debugging repository HEAD while an older build is actually running.

---

## 9. Deployment manifest

DEV should expose or generate one machine-readable manifest describing the platform revisions currently expected/running.

Example:

```json
{
  "environment": "DEV",
  "web": "5675bdf",
  "security": "091c573",
  "di": "4fa93a1",
  "auditCore": "abc9321",
  "ruleEngine": "ee82ad3",
  "securityMigration": "0024"
}
```

The manifest should be generated from deployment evidence rather than manually maintained wherever practical.

---

## 10. Migration integrity

Database migration drift must fail deployment rather than surface later as a runtime incident.

For database-owning services, CI/CD should verify that the current approved repository migration set is represented in the target DEV schema.

Required principle:

```text
application revision
+
expected migration head
+
actual DEV migration/schema state
=
compatible deployment
```

The pipeline must not silently deploy newer application code while applying only an older subset of repository migrations.

---

## 11. Post-deployment smoke tests

Every DEV deployment should run a small deterministic critical-path check after readiness succeeds.

### Security

Examples:

```text
GET /health/ready                       -> 200
GET /.well-known/jwks.json              -> 200
normal human login                      -> 200
SuperAdmin login                        -> 200
GET /platform/users?userStatus=PENDING  -> 200
```

### Web

Examples:

```text
login page loads
human login completes
expected landing page loads
logout completes
```

### DI

Examples:

```text
submit a small deterministic test document
processing completes
result is retrievable
```

### Audit Core

Examples:

```text
write deterministic test audit event
read/verify persisted evidence
```

### Rule Engine

Examples:

```text
load known test ruleset
evaluate deterministic input
verify expected decision
```

Smoke tests must be repeatable, safe and narrow enough to identify ownership when they fail.

---

## 12. Cross-module contract tests

Protect important interfaces with lightweight contract/schema tests.

Initial targets:

- Web <-> Security
- Security <-> Rule Engine
- Security <-> Audit Core where applicable
- DI <-> Security where applicable

A paid or heavy contract-testing platform is not required initially. Plain automated tests are acceptable if they verify request schema, response schema, route, authentication expectations and important error behavior.

---

## 13. DEV diagnostic bundle

Create one reusable GitHub Actions workflow named approximately:

```text
Diagnose DEV incident
```

Suggested inputs:

- correlation ID;
- approximate timestamp;
- optional service hint;
- optional user ID;
- optional tenant ID.

The workflow should be read-only and collect, where available:

- deployed Git SHA/version for Web, Security, DI, Audit Core and Rule Engine;
- health/readiness status;
- Railway logs for a small time window;
- all log records matching the correlation ID;
- migration/schema state;
- relevant dependency failure stages;
- first observed failure in the request chain.

Output should be a sanitized Markdown artifact such as:

```text
diagnostic-bundle-<correlation-id>.md
```

Example:

```text
Incident: 8c9720fb

Web
SHA: 5675bdf
Request: GET /platform/users

Security
SHA: 091c573
Authentication: PASS
Authorization: PASS
Stage: user_directory_query
Result: FAIL
Error: SEC-DB-001
Exception: AmbiguousParameter

Rule Engine
No request observed

Audit Core
No request observed

DI
No request observed

First failing owner: Security
```

This workflow should become the normal first action for cross-service DEV incidents.

---

## 14. Distributed tracing roadmap

After structured logging, correlation propagation, deployment identity, smoke tests and the diagnostic bundle are established, add OpenTelemetry tracing.

Desired trace model:

```text
Web
  -> Security
      -> PostgreSQL
      -> Clerk
      -> Rule Engine
      -> Audit Core
```

OpenTelemetry is preferred because it is open source and vendor-neutral.

Do not make tracing the first implementation step; correlation IDs and structured logs provide greater immediate value for lower effort.

---

## 15. Optional future visualization stack

If centralized visualization later justifies its infrastructure overhead, consider an open-source stack such as:

```text
OpenTelemetry / Grafana Alloy
          |
          +-> Loki        (logs)
          +-> Tempo       (traces)
          +-> Prometheus  (metrics)
                    |
                 Grafana
```

These products may have no license cost, but self-hosting still has compute, storage and engineering cost.

At the current startup stage, avoid adding Elasticsearch/Logstash/Kibana solely for troubleshooting unless there is a demonstrated need, and avoid commercial observability platforms until their cost is justified by scale or operational requirements.

---

## 16. Recommended implementation sequence

| Priority | Capability | Relative effort | Expected benefit |
|---|---|---:|---:|
| P0 | Structured JSON logging standard | Low | Very high |
| P0 | End-to-end correlation ID | Low | Very high |
| P0 | Git SHA/version in every log | Very low | Very high |
| P0 | Handled-error + failure-stage logging | Low | Very high |
| P0 | User-visible correlation/reference ID | Very low | High |
| P1 | `/version` standard | Low | High |
| P1 | Post-deployment smoke tests | Medium | Very high |
| P1 | DEV diagnostic GitHub workflow | Medium | Extremely high |
| P1 | Migration-head verification | Low | Very high |
| P1 | DEV deployment manifest | Low | High |
| P2 | API contract tests | Medium | High |
| P2 | OpenTelemetry tracing | Medium | High |
| P3 | Grafana/Loki/Tempo/Prometheus | Medium/High | Useful later |

---

## 17. Recommended rollout order

1. **Security** — establish the common reference implementation because authentication/authorization sits on many journeys.
2. **Audit Core** — adopt the same middleware, log fields and error standard.
3. **Rule Engine** — add evaluation-stage telemetry and ruleset/version context.
4. **Web** — generate/propagate correlation IDs, show safe error references and expose deployed version evidence.
5. **DI** — align the existing DI logging implementation with this platform standard rather than replacing working diagnostics unnecessarily.
6. **Future modules** — observability compliance becomes part of the service template and definition of done.

---

## 18. Standard incident workflow

For a DEV incident:

1. Capture correlation/reference ID and approximate timestamp.
2. Run the DEV diagnostic bundle.
3. Identify the first failing service and stage.
4. Confirm the exact deployed Git SHA and migration state.
5. Inspect only the relevant service/dependency evidence.
6. Reproduce once if necessary with instrumentation already enabled.
7. Determine root cause before changing code/configuration/data.
8. Add a regression test or deployment smoke test for the discovered failure mode.
9. Update the runbook/error catalogue when the incident introduces a new pattern.

---

## 19. Lightweight troubleshooting map

```text
Cannot login
 -> correlation ID
 -> Security SEC-AUTH-* event
 -> identity / Clerk / token stage

SuperAdmin landing fails
 -> WEB-UPSTREAM-* event
 -> Security /platform/users
 -> authorization / directory-query stage

Document processing fails
 -> DI-* event
 -> upload / store / parser / OCR / extraction stage

Rule result incorrect
 -> RULE-EVAL-* event
 -> ruleset version + sanitized decision context

Audit evidence missing
 -> AUD-* event
 -> producer request / validation / persistence stage
```

Every important resolved incident should improve at least one of:

- regression coverage;
- deployment smoke tests;
- error-code catalogue;
- diagnostic workflow;
- runbook documentation.

---

## 20. Service observability definition of done

A Verigence service should not be considered fully operational in DEV until it demonstrates:

- structured logs;
- correlation-ID propagation;
- service/environment/Git SHA in logs;
- safe handled-error logging;
- named failure stages for important dependencies;
- `/health/live`;
- `/health/ready`;
- `/version`;
- critical-path post-deployment smoke coverage;
- safe redaction of secrets;
- inclusion in the DEV diagnostic workflow;
- documented error-code family.

---

## 21. Startup cost guardrails

For the current stage:

- use Railway logs before purchasing a log platform;
- use GitHub Actions for diagnostic orchestration where practical;
- use safe read-only database diagnostics when state confirmation is necessary;
- use open-source OpenTelemetry libraries for future tracing;
- avoid infrastructure added primarily for dashboard appearance;
- measure debugging-time reduction before increasing operational complexity.

The objective is not to build a monitoring department. The objective is to make failures attributable, searchable and reproducible quickly.

---

## 22. Immediate implementation initiative

Use this document and VOBS-REQ-001 as the baseline for a small **Platform Observability Foundation** initiative.

Recommended first deliverables:

1. Define the common structured log schema and error-code conventions.
2. Implement correlation-ID middleware/propagation across Security and Web.
3. Add handled-error/failure-stage logging in Security.
4. Add Git SHA/version exposure to Security and Web.
5. Add the critical Security post-deployment smoke tests.
6. Build the read-only DEV diagnostic GitHub workflow.
7. Roll the same standard through Audit Core and Rule Engine.
8. Align DI's existing logging with the common platform contract.

This sequence provides the largest troubleshooting-time reduction with the least infrastructure and cost.
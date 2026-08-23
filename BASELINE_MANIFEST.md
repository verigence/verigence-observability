# Verigence Observability — Baseline Manifest

**Requirements baseline:** Observability Requirements v1.0  
**Requirements status:** BASELINED  
**Requirements baseline date:** 2026-08-15  
**Phase 1 runtime design:** VOBS-DES-001 v1.0  
**Runtime design status:** FROZEN FOR PHASE 1  
**Runtime design date:** 2026-08-23  
**Web support-reference contract:** VOBS-WEB-001 v1.0

## Canonical requirement

| Item | Value |
|---|---|
| Document ID | `VOBS-REQ-001` |
| Canonical file | `docs/OBSERVABILITY_BASELINE_REQUIREMENTS_v1.0.md` |
| Version | `1.0` |
| Status | `BASELINED` |
| Git blob SHA | `95a2f0df40469cd44d6a9b08bc70a93e0cc92d5e` |
| Original baseline commit | `b8405092ca3b9be11425d3c14334d6135a5ae382` |

## Active Phase 1 implementation decision

| Item | Value |
|---|---|
| Document ID | `VOBS-DES-001` |
| Canonical file | `docs/OBSERVABILITY_PHASE1_RUNTIME_DESIGN_v1.0.md` |
| Version | `1.0` |
| Status | `FROZEN FOR PHASE 1` |
| Decision date | `2026-08-23` |
| Telemetry standard | OpenTelemetry + W3C Trace Context + `X-Correlation-ID` |
| Initial backend | Axiom Personal via OTLP |
| Runtime rule | bounded, asynchronous, non-blocking telemetry export |

## Active Web support-reference contract

| Item | Value |
|---|---|
| Document ID | `VOBS-WEB-001` |
| Canonical file | `docs/OBSERVABILITY_WEB_SUPPORT_REFERENCE_v1.0.md` |
| Version | `1.0` |
| Status | `FROZEN FOR PHASE 1` |
| Decision date | `2026-08-23` |
| User-facing reference | same `correlation_id` propagated in `X-Correlation-ID` |
| Mapping rule | no separate support-reference mapping layer |

`VOBS-WEB-001` makes the correlation identifier visible and copyable in Web for failures and important transaction confirmations so operators can search the exact same value in Axiom.

`VOBS-DES-001` resolves technology choices that `VOBS-REQ-001` intentionally deferred. It does not alter the baselined requirements.

Where older working documents mention **Grafana Cloud as the initial backend** or **defer OpenTelemetry tracing until later**, `VOBS-DES-001` is authoritative for Phase 1. All compatible logging, privacy, correlation, error-code, health, version and troubleshooting guidance in those documents remains valid.

## Baseline scope

The canonical requirements baseline covers three Observability pillars:

1. Logging
2. Monitoring
3. Analytics

It also freezes the cross-cutting requirements for correlation, telemetry context, tenant isolation, privacy/security, reliability, dashboards, alerting, authoritative-domain boundaries and v1 acceptance criteria.

## Governance

The canonical requirements file remains the source of truth for Observability requirements v1.0.

Material requirement changes must not be made silently. An approved material change must be documented with rationale and result in an incremented requirements baseline version.

Implementation/design decisions may resolve items explicitly deferred by the requirements baseline. Once such a decision is marked `FROZEN`, implementation SHALL follow it until an explicit architecture decision supersedes it.

Items explicitly marked as deferred in the canonical requirement remain **UNDECIDED** unless resolved by a registered implementation/design decision such as `VOBS-DES-001` or `VOBS-WEB-001`.

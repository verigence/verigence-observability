# Verigence Observability

This repository defines the Verigence cross-platform observability requirements, runtime design and troubleshooting standards.

## Active documents

Read in this order:

1. **Requirements baseline — authoritative requirements**  
   `docs/OBSERVABILITY_BASELINE_REQUIREMENTS_v1.0.md` (`VOBS-REQ-001`)

2. **Phase 1 runtime design — authoritative implementation decision**  
   `docs/OBSERVABILITY_PHASE1_RUNTIME_DESIGN_v1.0.md` (`VOBS-DES-001`)

3. **Web Support Reference contract — correlation ID visible to users/operators**  
   `docs/OBSERVABILITY_WEB_SUPPORT_REFERENCE_v1.0.md` (`VOBS-WEB-001`)

4. **Logging/telemetry implementation template — detailed implementation guidance**  
   `docs/OBSERVABILITY_LOGGING_TELEMETRY_TEMPLATE_v1.0.md` (`VOBS-STD-001`)

5. **Troubleshooting standard — operational guidance**  
   `docs/OBSERVABILITY_TROUBLESHOOTING_STANDARD_v1.0.md` (`VOBS-OPS-001`)

`BASELINE_MANIFEST.md` records the current governance state.

## Phase 1 technology baseline

```text
OpenTelemetry
+ W3C Trace Context
+ X-Correlation-ID
+ structured safe logs
+ traces
+ low-cardinality metrics
        |
        | bounded asynchronous OTLP
        v
Axiom Personal (initial DEV backend)
```

### Mandatory runtime principle

Observability is **best-effort operational telemetry** and is never a required dependency for a Verigence business transaction.

- No synchronous Axiom call on a request/job path.
- No per-request telemetry flush.
- Use batch export and bounded queues.
- If telemetry is unavailable or the queue is full, drop telemetry rather than block the transaction.
- Authoritative Security/DI/Audit Core records remain in their owning domain services.

## Web Support Reference

For each material logical user action, Web uses one `correlation_id`, propagates it as `X-Correlation-ID`, and exposes the same value as a user-visible **Reference** on failures and important transaction confirmations.

There is no separate support-ID mapping. The value shown/copyable in Web is the same identifier searched in Axiom.

## Phase 1 operator goal

From one dashboard/search, engineering must be able to start with any available opaque identifier:

```text
user_id
journey_id
evidence_id / document_id
correlation_id
trace_id
error_code
```

and identify the first failing service/stage across the Verigence transaction path.

## Initial implementation order

1. Shared OTel/correlation/redaction bootstrap.
2. Web/Cloudflare -> Audit Core -> DI API -> DI Worker reference transaction.
3. Security integration.
4. Remaining services after the reference path is proven useful and low-overhead.

Do not introduce a self-hosted Grafana/Loki/Tempo/Prometheus stack in Phase 1 unless `VOBS-DES-001` is formally superseded.

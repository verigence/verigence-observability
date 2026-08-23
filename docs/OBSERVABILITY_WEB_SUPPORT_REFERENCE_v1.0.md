# Verigence Observability — Web Support Reference Contract

**Document ID:** `VOBS-WEB-001`  
**Version:** `1.0`  
**Status:** `FROZEN FOR PHASE 1`  
**Decision date:** `2026-08-23`  
**Parent design:** `VOBS-DES-001` — Phase 1 Runtime Design

## 1. Decision

The Verigence Web module SHALL expose a user-visible **Support Reference** that is the same `correlation_id` used in telemetry.

Do not create a second support/ticket identifier that must later be mapped to logs.

```text
User action
   -> correlation_id = C123
   -> Web sends X-Correlation-ID: C123
   -> Security / Audit Core / DI propagate C123
   -> logs/traces carry C123
   -> Web displays Reference: C123
   -> operator searches C123 in Axiom
```

## 2. Correlation scope

A new `correlation_id` SHALL be created for each logical user action, not for the whole login session or whole Journey.

Examples:

```text
Start Booking        -> C101
Upload Booking Form  -> C102
Upload PAN           -> C103
Accept proposal      -> C104
Start Delivery       -> C105
```

All synchronous backend calls that are part of the same logical action SHOULD reuse that correlation ID.

For asynchronous processing started by that action, the same correlation ID SHALL be retained where feasible together with Journey/evidence/job context, even when a new technical trace is created.

## 3. Web behavior

Web SHALL:

1. generate a valid correlation ID before a material backend operation when one is not already scoped to that logical action;
2. send it as `X-Correlation-ID`;
3. capture the `X-Correlation-ID` echoed by the backend;
4. retain it with the client-side operation result/error context;
5. expose it to the user as **Reference**;
6. include it in sanitized Web telemetry;
7. never include tokens, form values, document contents or PII with the reference.

The echoed backend value is authoritative for the completed request. A missing/malformed echo is an observability defect but MUST NOT block the business transaction.

## 4. What the user sees

### Failures — mandatory

Every material failed user operation or page-level failure SHALL display a Support Reference.

Example:

```text
We couldn't upload this document.
Please try again. If the problem continues, contact support.
Reference: 01J6ABCDEF123456789XYZ
```

The reference SHALL be copyable.

### Important business confirmations — required where practical

For important state-changing operations, the confirmation/toast/detail view SHOULD make the reference available without cluttering the primary UI.

Examples:

```text
Booking started successfully        Ref: ...
Document submitted for processing   Ref: ...
Delivery completed                  Ref: ...
```

A compact presentation or expandable "Technical details" / copy action is acceptable.

### Routine reads — do not clutter

Do not display correlation IDs for every page load, polling call, health call or passive read unless an error occurs.

## 5. Display form

The full correlation ID is the searchable identifier and SHALL be retained by Web.

The UI MAY visually abbreviate it for readability only if the user can copy/reveal the full value. Example:

```text
Reference: 01J6ABCD…89XYZ   [Copy]
```

The copy action MUST copy the full correlation ID.

No separate shortened identifier is stored or mapped in the backend.

## 6. Journey relationship

`journey_id` and `correlation_id` remain separate:

- `journey_id` = long-lived business Journey;
- `correlation_id` = one logical transaction/action.

Searching a Journey should reveal its many correlation IDs. Searching a correlation ID should reveal one end-to-end technical/business operation.

## 7. Acceptance criteria

Phase 1 Web observability is not complete until all are demonstrated:

- a material Web action creates/propagates one correlation ID;
- backend services echo/propagate the same ID;
- a failed action displays a copyable Reference;
- searching that exact Reference in Axiom returns the related Web/backend logs and trace context;
- a Journey can be used to find its related correlation IDs;
- observability backend failure does not prevent the Web transaction from completing;
- no sensitive form/document/customer data is included in the support-reference telemetry.

## 8. Implementation constraint

This contract does not require a proprietary Axiom Web SDK.

Use the Verigence correlation/OTel abstraction so the Support Reference remains valid if the telemetry backend changes later.

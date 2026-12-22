# ADR-013: Reconciliation reads payment and ledger data through an internal API

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

The reconciliation service compares Stripe's records with SafePay's
payment and ledger records to identify discrepancies, such as missing
payments, incorrect amounts or inconsistent payment statuses.

The reconciliation service needs access to reliable financial data
without introducing a dependency on the payment service's internal
database schema.

## Options considered

1. **Read the payment database directly** — Simplest and always
   current, but couples reconciliation to the payment service's
   internal schema and breaks database-per-service ownership.

2. **Event-driven projection** — Maintain a local copy of payment and
   ledger data in the reconciliation database using Kafka events.
   This allows reconciliation to run independently of the payment
   service, but delayed or missing events could introduce discrepancies
   in the projection itself.

3. **Internal paginated API** — Retrieve payment and ledger records
   directly from the payment service through dedicated internal
   endpoints. This provides access to authoritative records but
   introduces a runtime dependency on the payment service.

## Decision

The reconciliation service retrieves payment and ledger records through
dedicated internal API endpoints exposed by the payment service.

These endpoints are grouped under `/internal/reconciliation/` and expose
only the data required for reconciliation.

### Pagination

Records are retrieved in batches using keyset pagination with a
deterministic sort order and a cursor identifying the last processed
record.

### Consistent reads

At the start of a run, the reconciliation service records the payment
service's current `journal_seq` and a cut-off time. Every batch reads
journals up to that `journal_seq` and payments last updated before the
cut-off. Changes made during the run are picked up by the next run
instead of being partly read by this one.

### Authentication and authorisation

The reconciliation service authenticates using the OAuth 2.0 Client
Credentials flow through Keycloak, as described in ADR-007.

Access to the reconciliation endpoints is restricted to the
`reconciliation-service` client with the `reconciliation:read` scope.
The endpoints are read-only.

### Data ownership

The payment service remains the source of truth for SafePay's payment
and ledger records.

The reconciliation service owns its reconciliation runs, identified
discrepancies and resolution history.

## Consequences

### Benefits

- Compares Stripe's records directly against SafePay's authoritative
  payment and ledger data.
- Avoids discrepancies caused by a separate projection drifting from
  the source.
- Preserves service boundaries and database ownership.
- Supports efficient processing of large datasets through keyset
  pagination.
- Gives each run a stable snapshot because the ledger is append-only.

### Trade-offs

- The payment service must be available during reconciliation runs.
- Reconciliation queries introduce additional load on the payment
  service and its database.
- Changes made after a run's cut-off are only reconciled in the next
  run.
- Internal API contracts must remain compatible across services.

### Follow-up

- Choose the cut-off lag (for example, 48 hours) to allow for in-flight
  payments and delayed Stripe updates.
- Implement cursor-based checkpointing so interrupted runs can resume
  from the last successfully processed batch.
- Configure batch sizes, request timeouts and retry policies to
  minimise the impact on payment processing.
- Monitor reconciliation duration, failed batches and unresolved
  discrepancies.
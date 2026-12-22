# ADR-010: Durable payment operations and transaction boundaries

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Stripe may successfully process a payment operation while SafePay crashes
before recording the result. Without a persistent record of the attempted
operation, SafePay may lose track of the outcome or repeat the operation,
potentially moving money twice.

Keeping a database transaction open while waiting for a response from
Stripe also introduces unnecessary resource contention. Slow responses
can prolong row locks, block concurrent requests and eventually exhaust
the database connection pool.

## Options considered

1. **Call Stripe inside the database transaction** — Simple, but holds
   locks and connections during network calls, and a rollback after
   Stripe succeeds leaves money moved with no local record.
2. **Call Stripe without a local record and rely on webhooks** — No
   extra table, but a crash before the webhook arrives leaves SafePay
   unaware of the attempt, and retries cannot reuse the same key.
3. **Durable operation record with a stable idempotency key** — Every
   attempt is recorded before the call and can be safely retried or
   resolved after a failure.

## Decision

Create a record in the `payment_operations` table for every operation
that changes state in Stripe, including authorisations, captures,
cancellations and refunds.

Each operation follows three steps:

1. **Record the operation** — Create and commit the operation record
   in a short database transaction, including a stable Stripe idempotency
   key in the format `sp-op-{operationId}`.
2. **Call Stripe** — Execute the operation outside any database
   transaction using the previously generated idempotency key.
3. **Persist the result** — Record the provider response and apply the
   corresponding payment state changes in a second short database
   transaction.

Retries of the same operation always reuse its idempotency key. A new
intended effect, such as a second partial refund, is a new operation
with a new key.

### Handling uncertain outcomes

Timeouts, connection errors and Stripe server errors (5xx) do not
necessarily mean that Stripe failed to process the request. These
outcomes mark the operation as `UNKNOWN` until its result can be
confirmed. Definitive rejections, such as a declined card or an invalid
request, mark the operation as `FAILED` and are not retried.

A recovery worker periodically identifies unfinished operations and
attempts to resolve them by:

- Retrying the original request with the same idempotency key while
  the provider's idempotency guarantee remains valid.
- Querying Stripe for the current state of the operation where possible.
- Flagging unresolved operations for reconciliation when a safe retry
  cannot be guaranteed.

Webhook handlers, the recovery worker and reconciliation jobs use the
same idempotent transition rules to prevent duplicate updates and
conflicting payment states.

## Consequences

### Benefits

- Provides a persistent record of every attempted Stripe operation.
- Allows interrupted operations to be recovered after application
  crashes or network failures.
- Reduces the risk of duplicate charges, captures and refunds.
- Prevents external network latency from unnecessarily extending
  database transactions and row locks.
- Improves financial auditing and reconciliation.

### Trade-offs

- Requires intermediate payment states such as `AUTHORIZING`,
  `CAPTURING` and `CANCELLING`.
- Introduces additional database writes and a background recovery worker.
- Some operations may remain in an uncertain state until their outcome
  is confirmed by Stripe.
- Recovery logic must account for the provider's idempotency key
  retention period.

### Follow-up

- Introduce an ArchUnit rule to prevent direct provider calls from
  classes or methods annotated with `@Transactional`.
- Add integration tests to verify that provider calls execute outside
  active database transactions.
- Validate recovery behaviour through failure experiments F01, F02
  and F14.
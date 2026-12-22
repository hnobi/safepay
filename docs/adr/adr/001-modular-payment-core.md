# ADR-001: Modular payment core first

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Payments, refunds, reviews, the ledger and Stripe operations all affect
financial state. For example, a payment capture and its corresponding
ledger journal must be recorded atomically. If either write fails, both
must be rolled back.

Splitting these responsibilities across independently deployed services
with separate databases would introduce distributed consistency
challenges from the outset.

SafePay needs to maintain financial consistency while keeping the
codebase modular enough to support future service extraction.

## Options considered

1. **Separate services for each business capability**: Implement
   payments, refunds, reviews and the ledger as independently deployable
   services. This allows independent scaling and deployment but requires
   sagas or distributed transactions to keep financial state consistent.

2. **Single service without enforced module boundaries**: Keep all
   payment logic in one service and database with no structural rules.
   This is the simplest to start but tends to become tightly coupled,
   making later extraction difficult.

3. **Modular payment service**: Implement each business capability as
   a separate module within a single service and database. This
   preserves module boundaries while allowing related financial changes
   to be committed within a single database transaction.

## Decision

Build `payment-service` as a modular monolith using Spring Modulith to
define and verify module boundaries.

The service contains the following modules:

| Module     | Responsibility                                  |
| ---------- | ----------------------------------------------- |
| Payment    | Payment lifecycle and state transitions         |
| Refund     | Full and partial refund processing              |
| Review     | Manual review workflow and decisions            |
| Ledger     | Financial journals, entries and balances        |
| Operations | Stripe operations, idempotency and recovery     |
| Outbox     | Reliable publication of domain events           |

Each module owns its business logic and data access, and communicates
with other modules only through explicitly defined interfaces.

### Transaction boundaries

Related financial changes are committed within the same database
transaction.

For example, when Stripe confirms a successful payment capture, SafePay
performs the following operations atomically:

1. Updates the payment status to `CAPTURED`.
2. Records the corresponding ledger journal and entries.
3. Updates the merchant balance projection.
4. Marks the payment operation as succeeded.
5. Writes the `PaymentCaptured` event to the outbox.

If any of these writes fail, the entire database transaction is rolled
back. Calls to Stripe always happen outside database transactions, as
described in ADR-010.

### Separate services

Fraud assessment, notifications and reconciliation are implemented as
separate services because their responsibilities do not require atomic
database writes with the payment core.

| Service                  | Responsibility                              |
| ------------------------ | ------------------------------------------- |
| `fraud-engine`           | Fraud scoring and risk assessment           |
| `notification-service`   | Delivery of payment-related notifications   |
| `reconciliation-service` | Detection and reporting of discrepancies    |

## Consequences

### Benefits

- Maintains atomicity across related financial writes.
- Avoids distributed transactions within the payment core.
- Simplifies integration testing, debugging and failure recovery.
- Establishes clear ownership of business logic within each module.
- Supports future service extraction if scaling or operational
  requirements justify it.

### Trade-offs

- All payment modules are deployed and scaled together.
- A failure within one module can affect the entire payment service.
- A shared database increases the risk of unintended coupling between
  modules.
- Module boundaries require continuous enforcement as the codebase grows.

### Follow-up

- Run `ApplicationModules.of(PaymentServiceApplication.class).verify()`
  as part of the CI pipeline to validate Spring Modulith boundaries.
- Add ArchUnit rules to prevent unauthorised dependencies between
  modules and direct access to another module's repositories.
- Add integration tests to verify that payment state, ledger journals
  and outbox events are committed or rolled back together.
- Reassess service boundaries when there is a measurable need for
  independent scaling or deployment.
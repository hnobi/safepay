# ADR-005: Transactional outbox and consumer inbox

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Publishing directly to Kafka from a service method introduces two failure
scenarios. If the service crashes after committing the database transaction
but before publishing the event, the event is lost. If the event is published
before the transaction commits, consumers may process a change that is
subsequently rolled back.

With at-least-once delivery, consumers may also receive the same event
more than once.

## Options considered

1. **Publish directly after commit** — Simple to implement, but events can
   be lost if the service crashes before publication.
2. **Distributed transactions (XA)** — Introduces operational complexity
   and lacks native Kafka support for coordinating database and broker
   transactions.
3. **Transactional outbox and consumer inbox** — Ensures events are persisted
   alongside state changes and allows consumers to safely handle duplicate
   deliveries.

## Decision

Write each event to an `outbox` table in the same database transaction
as the corresponding state change.

A background relay publishes pending events to Kafka in version order
for each payment and marks them as published once Kafka acknowledges
receipt.

Each consumer records the event ID in a `consumer_inbox` table within
the same transaction as its business changes. A unique constraint on
the consumer name and event ID prevents duplicate processing.

## Consequences

### Benefits

- Committed state changes always have a corresponding persisted event.
- Failed publications can be retried.
- Consumers achieve exactly-once database effects despite at-least-once
  delivery.

### Trade-offs

- Additional database tables, a relay process and cleanup jobs are required.
- Duplicate events may still reach consumers and must be handled.
- Event publication introduces some latency.
- External operations, such as Stripe charges and refunds, still require
  idempotency keys (ADR-010) and reconciliation (ADR-013).

### Follow-up

Event ordering rules are defined in ADR-011.
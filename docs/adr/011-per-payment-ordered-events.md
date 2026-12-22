# ADR-011: Per-payment event ordering for order-dependent consumers

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Some consumers depend on payment events being processed in the order
in which they occurred.

For example, processing a `PaymentCaptured` event before a
`PaymentAuthorized` event could leave a payment projection in an
incorrect state.

Enforcing strict ordering across all consumers introduces unnecessary
availability constraints. A single event that repeatedly fails processing
could block an entire Kafka partition, delaying unrelated payments.

## Options considered

1. **Strict ordering across all consumers** — Preserves processing order
   but allows a single failed event to delay unrelated payments within
   the same partition.
2. **Rely on Kafka partition ordering alone** — Simplifies implementation
   but does not prevent out-of-order publication by concurrent outbox
   workers or out-of-order processing during retries.
3. **Per-payment ordering with selective consumer enforcement** —
   Preserves event order during publication and allows consumers to
   enforce ordering according to their business requirements.

## Decision

Enforce event ordering at the payment level during publication. Consumers
that depend on event sequence must also validate versions before applying
state changes.

### Event versions

Each payment event carries the payment's `aggregate_version`: the
payment's version after the change. Every version increment writes
exactly one outbox event, enforced by a unique constraint on
(`aggregate_id`, `aggregate_version`), so versions form a gap-free
sequence per payment.

### Event publication

The outbox relay must publish events in version order for each payment.
Before claiming an event for publication, the relay checks for earlier
unpublished events belonging to the same payment.

Version `N+1` cannot be published until version `N` has been acknowledged
by Kafka and marked as published.

Events belonging to different payments can be published concurrently.

### Kafka partitioning

Use `payment_id` as the Kafka message key so that events belonging to
the same payment are routed to the same partition within a topic.

This preserves publication order within the partition while allowing
different partitions to be processed concurrently.

### Order-dependent consumers

Consumers such as fraud labelling and payment projections must track
the last successfully processed event version for each payment.

| Incoming version | Action |
| ---------------- | ------ |
| Less than or equal to the last processed version | Skip the event |
| Next expected version | Process the event and update the stored version |
| Greater than the next expected version | Park the event until the gap is resolved |

For example, if a consumer has processed version `3` and receives
version `5`, it temporarily stores version `5` and continues processing
events for other payments.

Once version `4` has been successfully processed, the consumer can
resume processing version `5`.

Order-dependent consumers use blocking retries with backoff, not
non-blocking retry topics, because retry topics allow later events to
overtake a failed one. After retries are exhausted, the event is parked
and later events for the same payment are parked behind it.

### Resynchronisation

If a missing event cannot be recovered, the consumer fetches the current
payment state from `GET /internal/payments/{id}/snapshot`, rebuilds its
local state from it, and replays any parked events with a higher version.

Operators can also re-publish a missing event from the outbox, where
published rows are kept for 7 days.

### Order-independent consumers

Consumers whose business logic does not depend on event sequence,
such as independent notification handlers, can process events as
they arrive and may use non-blocking retry topics.

These consumers still use the consumer inbox described in ADR-005
to prevent duplicate processing.

## Consequences

### Benefits

- Preserves event ordering where business correctness depends on it.
- Prevents a missing event from blocking unrelated payments.
- Allows concurrent publication and processing across different payments.
- Keeps order-independent consumers simple.
- Makes missing and out-of-order events easier to detect.

### Trade-offs

- Reduces relay parallelism for events belonging to the same payment.
- Requires every payment version change to emit exactly one event.
- Requires order-dependent consumers to maintain the last processed
  version for each payment.
- Introduces additional storage and recovery logic for parked events.
- Depends on the snapshot endpoint being available for resynchronisation.

### Follow-up

- Add integration tests covering concurrent outbox publication,
  duplicate delivery and out-of-order event processing.
- Ensure parked events are durably stored before committing Kafka
  offsets.
- Define retry intervals and resynchronisation rules for missing events.
- Monitor parked event counts, unresolved sequence gaps and the age
  of the oldest unpublished outbox event.
- Related: ADR-005 (outbox and inbox).
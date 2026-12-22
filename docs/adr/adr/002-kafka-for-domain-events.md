# ADR-002: Kafka for domain events

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Notifications, fraud feature updates and reconciliation need to react
to payment lifecycle changes without requiring the payment service to
call each downstream service directly.

For example, when a payment is captured, the notification service may
need to send a confirmation, while the fraud service may need to update
its historical payment features.

These operations should happen asynchronously so that a downstream
service failure does not prevent payment processing.

SafePay also needs to support new consumers that require access to
historical events and existing consumers that need to replay events
during failure recovery.

## Options considered

1. **Direct REST calls**: The payment service calls each downstream
   service directly. This is straightforward to implement but introduces
   tight coupling, additional network latency and explicit retry
   requirements when downstream services are unavailable.

2. **RabbitMQ**: Provides flexible message routing, acknowledgements
   and queue-based delivery. Traditional queues remove messages once
   acknowledged, making historical replay less straightforward without
   additional mechanisms such as RabbitMQ Streams.

3. **Apache Kafka**: Provides a durable, replayable event log,
   partition-level ordering and independent consumer groups. Consumers
   can process events at their own pace and replay historical events
   within the configured retention period.

## Decision

Use Apache Kafka as the messaging infrastructure for asynchronous
domain events across SafePay.

### Topic organisation

Group related events into versioned topics based on their business
domain.

| Topic                               | Example events                                  |
| ----------------------------------- | ----------------------------------------------- |
| `safepay.payment.events.v1`         | `PaymentAuthorized`, `PaymentCaptured`, `RefundSucceeded` |
| `safepay.fraud.events.v1`           | `FraudScored`, `FraudAlertRaised`               |
| `safepay.reconciliation.events.v1`  | `ReconciliationRunCompleted`, `DiscrepancyDetected` |

Use the payment ID as the message key for payment-related events so
that events belonging to the same payment are routed to the same
partition within a topic.

Additional publication and consumer ordering rules are defined in
ADR-011.

### Event publication

Domain events are persisted using the transactional outbox pattern
described in ADR-005.

A background relay publishes committed events to Kafka, allowing
payment processing to continue independently of Kafka's immediate
availability.

### Event consumption

Each downstream service uses its own Kafka consumer group so that
services can consume the same events independently and maintain their
own processing offsets.

Consumers use at-least-once delivery semantics and must handle duplicate
events through the consumer inbox pattern described in ADR-005.

### Event replay

Consumers can replay retained events by resetting their offsets or
creating a new consumer group.

Replay supports use cases such as rebuilding projections, recovering
from processing failures and populating historical data for new
consumers.

Consumers that trigger external side effects, such as sending
notifications, must prevent those effects from being repeated during
replay.

## Consequences

### Benefits

- Decouples payment processing from downstream services.
- Allows consumers to process events and scale independently.
- Supports historical event replay and failure recovery.
- Preserves event ordering within Kafka partitions.
- Allows new consumers to be introduced without modifying the
  payment service.
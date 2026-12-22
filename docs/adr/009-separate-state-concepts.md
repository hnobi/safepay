# ADR-009: Separate payment status, fraud decision, review and refund status

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Using a single status field to represent values such as `REVIEW`,
`BLOCKED` or `REFUNDED` combines several distinct business concerns.

A payment can be successfully captured and later partially refunded.
Similarly, a payment flagged for manual review can subsequently be
approved or rejected.

Representing these outcomes in a single field makes it difficult to
determine the current state of a payment, enforce valid transitions
and preserve the outcome of previous decisions.

## Options considered

1. **Single status field** — Simple, but mixes the money lifecycle, risk
   and refunds; earlier outcomes are overwritten.
2. **Single status plus boolean flags** (`is_refunded`, `under_review`) —
   Keeps one main field, but flags multiply and invalid combinations
   are easy to create.
3. **Separate concepts with their own state machines** — More columns,
   but each part is small, explicit and testable.

## Decision

Represent the payment lifecycle, fraud decision, manual review and
refund status separately. Each has its own set of valid values and
transition rules.

### Payment status

`payments.status` represents the financial lifecycle of a payment,
from creation through to capture, cancellation or failure.

- `CREATED` — The payment has been recorded but not yet sent to Stripe.
- `AUTHORIZING` — Authorisation has been requested from Stripe.
- `ACTION_REQUIRED` — The customer must complete authentication (3-D Secure).
- `AUTHORIZED` — Funds are reserved on the card but not yet captured.
- `CAPTURING` — Capture has been requested from Stripe.
- `CAPTURED` — Funds have been taken.
- `CANCELLING` — Cancellation has been requested from Stripe.
- `CANCELLED` — The authorisation was released; no money was taken.
- `FAILED` — The payment could not be completed (for example, card declined).

### Fraud decision

`payments.fraud_decision` represents the outcome of the fraud assessment.

- `PENDING` — The fraud assessment has not been completed.
- `APPROVE` — The payment can proceed.
- `REVIEW` — The payment requires manual review.
- `BLOCK` — The payment must be blocked.

### Review status

`reviews.status` represents the lifecycle of a manual review.

- `OPEN` — The review is awaiting a decision.
- `APPROVED` — The reviewer has approved the payment.
- `REJECTED` — The reviewer has rejected the payment.
- `EXPIRED` — The review deadline has passed without a decision.

### Refund status

`payments.refund_status` represents the extent to which a captured
payment has been refunded. It is derived from successful refunds.

- `NONE` — No amount has been refunded.
- `PARTIAL` — Part of the captured amount has been refunded.
- `FULL` — The entire captured amount has been refunded.

### Cancellation reason

`payments.cancel_reason` explains why a payment was cancelled. It is a
reason, not a status, and is set only when `status = 'CANCELLED'`.

- `FRAUD_BLOCK` — Blocked by a fraud rule or score.
- `REVIEW_REJECTED` — A reviewer rejected the payment.
- `REVIEW_EXPIRED` — The review was not completed in time.
- `AUTH_EXPIRED` — The authorisation was close to its capture deadline.
- `AUTH_ABANDONED` — The customer did not complete authentication.
- `MERCHANT_REQUEST` — The merchant cancelled the payment.
- `PROVIDER_CANCELLED` — Stripe cancelled the payment.

### Enforcing valid combinations

Invalid combinations are rejected both by the state machine in code and
by database CHECK constraints. For example:

- `cancel_reason` is set only when `status = 'CANCELLED'`.
- `refund_status` must match `refunded_amount_minor` and
  `captured_amount_minor`.
- `refunded_amount_minor + refund_reserved_minor` must not exceed
  `captured_amount_minor`.

### Example

A payment that was flagged for manual review, approved by a reviewer,
captured and subsequently partially refunded would have the following
state:

| Field                     | Value      |
| ------------------------- | ---------- |
| `payments.status`         | `CAPTURED` |
| `payments.fraud_decision` | `REVIEW`   |
| `reviews.status`          | `APPROVED` |
| `payments.refund_status`  | `PARTIAL`  |
| `payments.cancel_reason`  | `NULL`     |

## Consequences

### Benefits

- Keeps each state machine small and independently testable.
- Preserves the original fraud decision and subsequent review outcome.
- Allows refunds to be tracked without overwriting the payment lifecycle.
- Makes financial reporting, reconciliation and auditing easier.

### Trade-offs

- Requires additional database columns and slightly more complex queries.
- Business rules must enforce valid combinations across the different
  states.
- Derived refund statuses must remain consistent with successful refund
  records.
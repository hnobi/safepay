# ADR-012: Shared fraud fallback rules across payment and fraud services

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Fraud assessment can fail under three different circumstances:

- The machine learning model fails to produce a score.
- Essential fraud features are unavailable from Redis.
- The fraud service becomes unavailable.

Rejecting every payment during an outage would reduce availability,
while automatically approving payments would expose merchants to
financial risk.

SafePay must ensure that every payment approval has a recorded fraud
decision. It must also continue detecting suspicious activity, including
repeated low-value payment attempts, during an outage.

## Options considered

1. **Fail open**: automatically approve payments when fraud assessment
   is unavailable. Maintains availability but increases exposure to fraud.
2. **Fail closed**: automatically reject payments when fraud assessment
   is unavailable. Minimises fraud exposure but prevents legitimate
   payments from being processed.
3. **Shared fallback rules**: apply deterministic fraud rules based on
   the available data and the nature of the failure, allowing lower-risk
   payments to proceed under stricter conditions.

## Decision

Implement the fallback rules in a shared Java library, `libs/risk-rules`,
used by both the payment and fraud services.

The library contains deterministic business rules and has no direct
dependencies on databases, Redis, external services or machine learning
models. Each service is responsible for supplying the data required
to evaluate the rules.

### Essential features and thresholds

The essential fraud features are:

- `tx_velocity_1h`
- `tx_velocity_24h`
- `failed_attempts_24h`

Without them, a run of small payments cannot be detected, so no decision
made without them may automatically approve a payment, except through the
payment service's database-derived equivalents described below.

Payment attempts are grouped by Stripe card fingerprint, so velocity is
measured per card across all merchants.

Thresholds are configurable (see the specification, Appendix C).
Initial values:

| Setting                          | Initial value |
| -------------------------------- | ------------- |
| High-value payment threshold     | £1,000        |
| Degraded auto-approve amount     | £50           |
| Degraded attempts per hour limit | 3             |

### Model inference failure

If the machine learning model fails but all essential fraud features
remain available, the fraud service evaluates the shared rules using
the complete feature set.

The resulting decision can be `APPROVE`, `REVIEW` or `BLOCK`.

### Missing fraud features

If essential fraud features are unavailable from Redis, the fraud
service returns `REVIEW` by default.

The payment is blocked if either of the following conditions applies:

- The merchant's risk policy is `STRICT`.
- The payment amount exceeds the high-value threshold.

### Fraud service unavailable

If the fraud service is unreachable (timeout, circuit breaker open or
server error), the payment service evaluates the shared rules locally
using stricter approval limits.

Payment velocity and failed attempts are calculated from the payment
service's own database, using the index on `(card_fingerprint, created_at)`,
to detect repeated payment attempts without relying on Redis or the
fraud service.

A payment is eligible for automatic approval only when all conditions
are satisfied:

- No shared rule returns `BLOCK` or `REVIEW`.
- The payment amount is £50 or less.
- The number of payment attempts within the preceding hour, including
  the current attempt, does not exceed three.

A `BLOCK` from the shared rules still blocks the payment. Payments that
exceed either limit are referred for manual review.

If the local velocity query also fails, the payment is referred for
manual review, or blocked when the merchant's risk policy is `STRICT`.

### Concurrent payment attempts

Post-authorisation scoring runs after the payment record has been
committed, so concurrent attempts on the same card are visible to each
other's velocity count.

When the payment service evaluates fallback rules, it takes a
transaction-scoped advisory lock keyed on the card fingerprint
(`pg_advisory_xact_lock`) while counting attempts and recording the
decision. This prevents simultaneous attempts on the same card from
each seeing a count below the limit.

Pre-authorisation checks do not provide this guarantee. This is
acceptable because post-authorisation scoring always runs before capture.

### Fallback behaviour summary

| Failure scenario                  | Responsible service | Decision                            |
| --------------------------------- | ------------------- | ----------------------------------- |
| Model inference fails             | Fraud               | Apply the full rule set             |
| Essential features missing        | Fraud               | `REVIEW` or `BLOCK`                 |
| Fraud service unavailable         | Payment             | Apply stricter local rules          |
|
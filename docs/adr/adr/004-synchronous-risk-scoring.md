# ADR-004: Synchronous risk scoring before payment capture

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Every payment must undergo a fraud assessment before funds are captured.
The assessment determines whether the payment should be approved,
held for manual review or blocked.

Performing fraud assessment after capture would allow potentially
fraudulent payments to be completed, requiring subsequent refunds
and exposing SafePay to financial losses and disputes.

Stripe's manual capture mechanism, described in ADR-003, allows SafePay
to assess payment risk after authorisation and before capturing funds.

## Options considered

1. **Asynchronous scoring after capture**: Removes fraud assessment
   from the payment request path but allows potentially fraudulent
   payments to be captured before a decision is made. Recovering funds
   would require additional refund and reconciliation processes.

2. **Synchronous scoring between authorisation and capture**: Introduces
   additional latency and a runtime dependency on the fraud service,
   but allows SafePay to assess risk and prevent suspicious payments
   from being captured.

## Decision

The payment service calls the fraud service synchronously after Stripe
successfully authorises a payment and before initiating capture.

Before authorisation, the payment service also applies a small set of
inexpensive pre-authorisation rules (for example, a blocked card
fingerprint or extreme velocity) so that obvious fraud is never sent
to Stripe for authorisation.

The fraud service evaluates the payment using deterministic risk rules
and, once introduced in MVP 4, the machine learning model. It returns
a decision that determines the next step in the payment lifecycle.

### Fraud decisions

| Decision  | Payment action                                           |
| --------- | -------------------------------------------------------- |
| `APPROVE` | Proceed with payment capture.                            |
| `REVIEW`  | Hold the authorisation and create a manual review case.  |
| `BLOCK`   | Cancel the authorisation and prevent payment capture.    |

Every fraud decision is persisted before the corresponding payment
action is initiated.

Payments awaiting manual review remain authorised until a reviewer
makes a decision or the review deadline expires. The review deadline
is set to 12 hours before the Stripe capture deadline (`capture_before`),
so an approved payment can still be captured in time. Expired reviews
are cancelled automatically.

### Timeout and circuit breaker

The payment service uses a 150 ms timeout for synchronous fraud
assessment requests.

A Resilience4j circuit breaker monitors failures and temporarily
prevents calls to the fraud service when the configured failure
threshold is exceeded.

This limits the impact of slow responses and repeated service
failures on payment processing.

### Failure handling

If the fraud service times out, becomes unavailable or the circuit
breaker is open, the payment service applies the shared fallback
rules defined in ADR-012.

Failures within the fraud service, including model inference errors
and missing fraud features, are also handled according to ADR-012.

A payment must never proceed to capture without a recorded approval
decision, whether obtained through automated scoring, fallback rules
or manual review.

### Transaction boundaries

The synchronous fraud assessment call executes outside any active
database transaction to avoid holding database connections and row
locks while waiting for a network response (see ADR-010).

The resulting fraud decision and corresponding local state changes
are persisted in a short database transaction before any subsequent
Stripe operation.

## Consequences

### Benefits

- Allows suspected fraudulent payments to be blocked before capture.
- Reduces the need for fraud-related refunds and recovery operations.
- Supports manual review before funds are captured.
- Maintains an audit trail of fraud decisions.
- Keeps fraud assessment separate from payment processing logic.

### Trade-offs

- Introduces additional latency to every authorised payment.
- Creates a runtime dependency on the fraud service.
- Requires timeout, circuit breaker and fallback mechanisms.
- Manual reviews may delay payment completion and risk authorisation
  expiry.
- Fallback decisions may be less accurate than normal fraud scoring.

### Follow-up

- Implement the shared fallback rules defined in ADR-012.
- Configure Resilience4j failure thresholds, sliding windows and
  circuit breaker recovery intervals.
- Validate the 150 ms timeout against production-like workloads and
  the fraud scoring P95 latency target of 50 ms defined in ADR-006.
- Implement the review expiry job and authorisation expiry handling.
- Monitor fraud scoring latency, timeout rates, circuit breaker
  transitions and fallback activation rates.
- Add integration tests to verify that payments cannot be captured
  without a recorded approval decision.
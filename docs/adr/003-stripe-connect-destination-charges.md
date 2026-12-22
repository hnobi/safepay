# ADR-003: Stripe Connect destination charges

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

SafePay processes payments on behalf of multiple merchants and collects
a platform fee on each successful payment.

The Stripe Connect charge model determines how funds are distributed
between SafePay and its merchants, which account pays Stripe processing
fees and which account is debited for refunds and disputes.

This decision directly affects the ledger design, refund processing,
fraud review workflow, reconciliation and financial liability.

SafePay requires centralised control over payment authorisation,
capture and fraud review, with each payment associated with a single
merchant.

## Options considered

1. **Direct charges**: Payments are created on the merchant's connected
   account. The merchant acts as the merchant of record, and refunds
   and disputes are debited from the connected account. SafePay must
   manage payment operations across individual connected accounts.

2. **Destination charges**: Payments are created on the platform
   account, and funds are transferred to a single connected account.
   SafePay manages payment capture, platform fees, refunds and disputes
   centrally.

3. **Separate charges and transfers**: Payments and transfers are
   processed independently, allowing funds to be distributed across
   multiple connected accounts. This provides greater flexibility but
   introduces additional transfer management, failure handling and
   reconciliation complexity.

## Decision

Use Stripe Connect destination charges with Express connected accounts,
manual payment capture and an application fee for each payment.

SafePay assumes the merchant of record role and creates destination
charges without the `on_behalf_of` parameter. This arrangement must
be reflected consistently across checkout, receipts, customer terms
and statement descriptors.

### Payment configuration

| Stripe parameter            | Purpose                                      |
| --------------------------- | -------------------------------------------- |
| `capture_method=manual`     | Separate authorisation from capture          |
| `transfer_data.destination` | Identify the merchant's connected account    |
| `application_fee_amount`    | Specify the platform fee retained by SafePay |

Manual capture allows SafePay to complete fraud assessment and any
required manual review before capturing authorised funds, within the
provider's capture deadline for that authorisation.

### Fund distribution

When a payment is captured, Stripe transfers the payment amount to the
merchant's connected account and then transfers the application fee
back to SafePay, so the merchant receives the amount less the
application fee. Stripe deducts its processing fee from SafePay's
balance.

For example, a £100 payment with a £3 application fee
(280 bps + 20p) and an illustrative Stripe processing fee of £1.70:

| Item                     |  Amount |
| ------------------------ | ------: |
| Customer payment         | £100.00 |
| Merchant's net proceeds  |  £97.00 |
| SafePay application fee  |   £3.00 |
| Stripe processing fee    |   £1.70 |
| SafePay net revenue      |   £1.30 |

Actual Stripe processing fees are obtained from Stripe balance
transactions when recording ledger entries.

### Refund processing

Refunds are initiated from the platform account using the following
parameters:

| Stripe parameter              | Purpose                                     |
| ----------------------------- | ------------------------------------------- |
| `reverse_transfer=true`       | Recover transferred funds from the merchant |
| `refund_application_fee=true` | Return the corresponding platform fee       |

For partial refunds, Stripe reverses the transfer and refunds the
application fee in proportion to the amount refunded. Stripe's
processing fee is treated as not returned unless the balance
transaction shows otherwise.

### Disputes and negative balances

Stripe debits disputed amounts and applicable dispute fees from the
platform account.

SafePay is responsible for managing disputes and recovering funds
from merchants where appropriate. Under the selected Express account
configuration, SafePay also assumes responsibility for unrecoverable
negative connected account balances.

### Ledger accounting

Ledger journals must reflect actual financial movements reported by
Stripe, including charges, transfers, application fees, processing fees,
refunds and transfer reversals.

Stripe balance transactions are the authoritative source for provider
fees and net settlement amounts. Estimated fees must never be used as
final accounting entries.

## Consequences

### Benefits

- Centralises payment authorisation, capture and fraud review.
- Simplifies platform fee collection.
- Maintains a straightforward relationship between each payment and
  its merchant.
- Reduces transfer management complexity.
- Provides a consistent approach to refunds and reconciliation.

### Trade-offs

- SafePay pays Stripe processing fees.
- Refunds, disputes and dispute fees affect the platform balance.
- SafePay assumes financial exposure to unrecoverable merchant balances.
- Manual capture requires monitoring authorisation expiry.
- Payments involving multiple merchants would require reconsidering
  the charge model.

### Follow-up

- Verify charge, transfer and application fee behaviour in Stripe
  test mode before implementing the ledger.
- Test full and partial refunds, including proportional application
  fee refunds and transfer reversals.
- Validate dispute handling and insufficient connected account balances.
- Define merchant fund recovery and negative balance policies
  (see spec section 8.6).
- Confirm that the merchant of record arrangement aligns with the
  business model and customer-facing agreements.
- Verify ledger entries against Stripe balance transactions.
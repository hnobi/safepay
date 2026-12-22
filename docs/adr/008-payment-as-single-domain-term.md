# ADR-008: Payment as the standard domain term

- **Status:** Accepted
- **Date:** 2026-12-20

## Context

Earlier versions of the specification used "payment" and "transaction"
interchangeably to describe the same business concept.

The term "transaction" also refers to a database transaction, creating
ambiguity in the codebase, documentation and technical discussions.

## Decision

Use "payment" consistently across SafePay when referring to the business
concept. Reserve "transaction" for database transactions.

This naming convention applies across all layers of the application,
including database schemas, APIs, domain models and events.

| Component        | Naming convention                     |
| ---------------- | ------------------------------------- |
| Database table   | `payments`                            |
| Reference column | `payment_id`                          |
| Domain model     | `Payment`                             |
| Use case         | `CapturePaymentService`               |
| API endpoint     | `/merchants/{merchantId}/payments`    |
| Domain event     | `PaymentCaptured`                     |

`payment_id` is a foreign key only inside payment-service. Other services
store it as a logical reference, because each service owns its own database.

## Consequences

### Benefits

- Establishes a consistent domain vocabulary across the codebase.
- Eliminates ambiguity between business operations and database
  transactions.
- Makes code reviews, documentation and technical discussions clearer.

### Trade-offs

- Existing references in the original specification must be renamed,
  such as `transaction_id` to `payment_id`.
- External payment providers may use different terminology, requiring
  explicit mapping to SafePay's domain model.
- Provider terms are kept unchanged at the integration boundary. For
  example, Stripe's `balance_transaction` stays as-is inside the Stripe
  adapter and in `provider_*` columns, and is mapped to SafePay terms
  (fees, journals) when it enters the domain.
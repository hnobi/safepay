# Architecture Decision Records

Each file records one important decision: the context, the options, what
we chose and what it costs. Old ADRs are never edited to change a
decision; a new ADR supersedes them.

| ADR | Decision | Status |
|-----|----------|--------|
| [001](001-modular-payment-core.md) | Modular payment core first | Accepted |
| [002](002-kafka-for-domain-events.md) | Kafka for domain events | Accepted |
| [003](003-stripe-connect-destination-charges.md) | Stripe Connect destination charges | Accepted |
| [004](004-synchronous-risk-scoring.md) | Synchronous risk scoring before capture | Accepted |
| [005](005-transactional-outbox-and-inbox.md) | Transactional outbox and consumer inbox | Accepted |
| [006](006-onnx-inference-in-java.md) | ONNX inference inside the Java fraud service | Accepted |
| [007](007-keycloak-identity-provider.md) | Keycloak as the only identity provider | Accepted |
| [008](008-payment-as-single-domain-term.md) | "Payment" is the single domain term | Accepted |
| [009](009-separate-state-concepts.md) | Separate status, fraud decision, review and refund status | Accepted |
| [010](010-durable-operations-no-locks-across-calls.md) | Durable operations; no transaction across network calls | Accepted |
| [011](011-per-payment-ordered-events.md) | Per-payment event ordering, only where it matters | Accepted |
| [012](012-shared-fallback-rules.md) | Shared fallback rules, run by Fraud or by Payment | Accepted |
| [013](013-reconciliation-via-internal-api.md) | Reconciliation via internal API | Accepted |

New decision? Copy `000-template.md`, use the next number, add it here.

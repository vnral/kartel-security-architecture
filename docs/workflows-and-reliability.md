# Workflows and reliability

## From checkout to delivery

Checkout uses Medusa commerce records and Kartel's server-derived checkout context. Merchant acceptance drives custom dispatch work through a backend event subscriber. Dispatch prepares a delivery session, and a separate routing step finds eligible couriers using availability and location data. The persisted assignment then governs pickup and delivery actions. Commerce, dispatch and payment evidence track different parts of the same order, so each transition must satisfy the rules of the domain that owns it.

## Assignment, reconnects and notifications

Courier claims and selected staff interventions check the current assignment state before a write. Transaction-scoped claim handling keeps competing updates from both winning. Socket.IO and mobile push communicate changes across clients and application states. An active courier app refreshes its authorized view after reconnecting, using persisted state to recover from delayed signals or stale local data. [Dispatch consistency case study](dispatch-consistency-case-study.md)

## Payment recovery and reconciliation

Kartel's payment adapter connects the commerce workflow to an independent provider. Selected operations correlate provider evidence with the local checkout commitment and use operation identity to reason about retries. If a timeout leaves the outcome unclear, recovery can check the provider before another financial decision. Scheduled recovery follows up on unresolved work. Reconciliation checks local order and financial records for discrepancies that need review. PostgreSQL holds the business records, and Redis supports coordination such as background event delivery. [Financial integrity case study](financial-integrity-case-study.md)

## Delivery of software changes

The reviewed backend release workflow separates staging from production. Promotion checks that the same build artifact passed staging before deploying it to production. Earlier verified artifacts can be promoted again for recovery. The three mobile apps have separate version tracks, so compatible API evolution matters when installed versions differ. The release workflow and client versioning describe controls present in the implementation. Deployment reliability, concurrency at load and provider failure behavior require separate operational evidence. [Verification scope](testing-and-reliability.md)

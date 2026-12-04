
# Case study: financial integrity across service boundaries

## Problem

A provider may perform a financial effect before a caller sees a timeout. Commerce still needs a durable answer about the order, the amount accepted at checkout and the financial evidence received. A successful screen redirect alone cannot authorize settlement.

## Constraints

The provider and database commit independently. Requests can be retried after connection loss. Checkout conditions can change between confirmation and later processing. Customer experience and support workflows must account for unresolved financial outcomes.

## Security and correctness risks

An ambiguous result can lead to duplicate financial effects or a false success. Accepting client amounts or mutable configuration for a prior commitment can break payment integrity. A mismatch between provider evidence and local expectations needs to remain explicit.

## Alternatives considered

Optimistic success reduces perceived latency but weakens the evidence behind downstream decisions. Retrying every failed response can repeat an effect that completed remotely. A provider-aware workflow retains an unresolved state and makes follow-up decisions using correlated evidence.

## Architectural decision

Separate the order lifecycle from the evidence that supports a financial outcome. Bind relevant checkout context to the transaction. Confirm provider evidence against the expected operation before relying on it in order decisions.

## Implementation principles

Use server-derived checkout context and verify meaningful provider properties. Design retries around operation identity and evaluate whether reconciliation is required before repeating a remote action. Local persistence can preserve a decision and its evidence. Provider effects require their own verification and recovery path.

## Verification

Selected unit suites exercise checkout-context validation and controlled financial-verification decisions. The [test evidence](testing-and-reliability.md) reports bounded coverage. Provider callbacks, failure timing and end-to-end reconciliation call for integration tests against approved environments.

## Trade-offs and limitations

Explicit uncertainty can delay confirmation and raises support costs. Correlation and evidence make recovery auditable. This case study describes design properties at the service boundary and keeps configuration and internal recovery procedures private.

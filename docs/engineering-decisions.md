# Engineering decisions and lessons

The decisions below explain the reviewed architecture at a level appropriate for a public case study. They are an interpretation of implementation and documentation, not verbatim historical ADRs.

## Extend a commerce framework

**Choice:** build on Medusa rather than implement all commerce primitives from scratch.

**Reasoning:** focus custom work on the product's operational requirements while reusing established foundations.

**Cost:** inherited behavior still needs review. Framework reuse transfers neither responsibility for product policy nor assurance that every available capability should be exposed.

## Keep related domains in a modular backend

**Choice:** use a modular monolith rather than immediately divide the platform into independently deployed services.

**Reasoning:** coordinate related changes with manageable development and operational overhead.

**Cost:** shared runtime privileges and release coupling remain significant. A future service split would need a concrete isolation or scaling benefit that justifies additional network and consistency boundaries.

## Treat authorization as a business decision

**Choice:** combine authenticated identity with resource relationships and operation context.

**Reasoning:** the same actor can be authorized for one resource or state and refused for another.

**Cost:** policy becomes more complex than checking a role label. It needs understandable rules and meaningful verification, including legitimate-user behavior.

## Share contracts across independently released clients

The client layer and selected server handlers use common definitions so a contract change can be reviewed centrally. Mobile builds still reach users on separate release schedules. Changing a shared schema therefore requires considering compatibility with installed versions and keeping server-side validation in place. [Application and release boundaries](workflows-and-reliability.md#delivery-of-software-changes)

## Preserve uncertainty across external boundaries

**Choice:** distinguish an external outcome supported by evidence from an outcome that remains unresolved.

**Reasoning:** a failed response does not establish that a remote side effect did not happen.

**Cost:** unresolved work introduces operational complexity. Correctness requires a considered reconciliation policy rather than an optimistic success message or an indiscriminate retry.

## Verify client behavior beyond the happy path

**Choice:** account for disconnection, application lifecycle and different client capabilities.

**Reasoning:** the backend's business meaning must survive interrupted or delayed client interactions.

**Cost:** device and integration verification remain necessary even when shared code and unit tests pass.

## Lessons learned

Architecture descriptions need an evidence boundary. A module is not a microservice, a workflow is not a distributed transaction, and a passing test is not a release certificate. The useful engineering story connects a property, a mechanism and a bounded observation, while keeping assumptions explicit.

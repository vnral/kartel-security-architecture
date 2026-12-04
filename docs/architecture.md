# Architecture overview

This is the public architectural summary. Internal designs are more detailed; they are retained privately to protect client confidentiality and commercial know-how. The diagrams and descriptions here are intentionally conceptual.

## Product responsibilities

Kartel coordinates local commerce and delivery across several actor groups:

| Surface | Responsibility |
|---|---|
| Customer | Browse merchants and products, place an order, follow its progress and request support |
| Partner | Manage store operations and respond to customer orders |
| Courier | Participate in delivery work and report progress |
| Support and administration | Oversee operations, handle exceptions and govern platform configuration |

These are product responsibilities rather than a permission matrix. Access to a screen does not imply unrestricted authority over its underlying resources.

## Backend and client structure

The reviewed backend is a modular monolith built around Medusa commerce capabilities and custom business domains. This supports a coherent development and release process while keeping responsibilities explicit. A module boundary does not provide the process isolation of an independently deployed service.

Web and native clients address different user needs while sharing business interfaces. Shared types and contracts reduce interpretation drift, but runtime validation and authorization remain server responsibilities. Mobile lifecycle and connectivity differences require dedicated verification.

The [context diagram](../diagrams/README.md) deliberately shows only the principal actors, application services, business records and external dependencies. It is not a physical infrastructure map.

## Consistency across boundaries

The central architectural distinction is between a user's request, an authorized business transition and an external effect. They may occur at different times and have different failure modes. Treating every successful screen interaction as a completed business outcome would hide these differences.

Persisted business records support a coherent view across clients. Real-time updates improve responsiveness, but clients must be able to recover after interruption. External providers form separate trust boundaries whose outcomes need interpretation rather than assumption.

## Engineering trade-offs

Reusing commerce primitives reduces foundational implementation work, while creating responsibility for understanding inherited behavior. A modular monolith avoids some early distributed-system costs, while concentrating runtime privileges and coupling parts of the release process.

Stronger server-side checks improve consistency but can introduce dependency and availability costs. The design discussion therefore considers both invalid acceptance and refusal of legitimate work.

Infrastructure layout, service addresses, internal schemas, endpoints, domain transition tables and provider procedures are retained in private engineering documentation. Their omission here does not imply that they are absent from the implementation.

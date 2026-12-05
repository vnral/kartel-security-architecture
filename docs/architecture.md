# Logical architecture

Kartel uses a TypeScript and Node.js backend organized as a modular application. The customer, partner and courier apps use React and Capacitor. Support has a separate web application and platform administration extends the Medusa dashboard.

| Layer | Design and implementation |
|---|---|
| Medusa foundations | Cart, order and payment primitives, workflow and subscriber infrastructure, and the staff dashboard |
| Kartel extensions | Merchant operations, dispatch and delivery state, staff workflows, authorization policy, payment integration and reconciliation |
| External components | PostgreSQL for durable records, Redis for coordination including event delivery, Socket.IO for realtime transport, and external payment and push providers |

A shared TypeScript contract package defines request and event shapes. Selected backend handlers use its schemas for runtime validation, while typed clients reuse contracts for API access. Server-side identity, resource and operation checks still govern each application surface. The shared contracts help keep independently released clients aligned with the backend.

## Containers and responsibilities

~~~mermaid

flowchart TB
  subgraph Clients["Customer and business clients"]
    C["Kartel Customer App"]
    M["Kartel Partner App"]
    R["Kartel Courier App"]
  end
  subgraph Staff["Staff web applications"]
    S["Kartel Support Web Application"]
    H["Central Medusa Admin Panel"]
  end
  subgraph Platform["Kartel application boundary"]
    A["Backend API"]
    I["Authentication and scoped authorization"]
    O["Order workflows over Medusa"]
    D["Delivery and dispatch"]
    W["Payments and recovery"]
    B["Event subscribers and scheduled work"]
    N["Realtime and notification coordination"]
    A --> I
    I --> O & D & W
    O --> D & W
    O & D --> B
    B --> D & W & N
  end
  C & M & R --> A
  S -->|"Operational workflows"| A
  H -->|"Privileged administration"| A
  O & D & W --> P[("PostgreSQL: business state")]
  B --> Q[("Redis: coordination")]
  W <--> E["External payment provider"]
  N --> F["Push and notification services"]
~~~

The diagram shows logical relationships across a shared backend. Request handlers and background work belong to the same application; their boxes represent responsibilities, not separately deployed services. API middleware and domain operations check identity, resource access and the requested action. Customer access follows order ownership, partner access follows store membership and permissions, and courier actions follow offer eligibility and assignment. [All five applications and their users](../README.md#applications-at-a-glance)

## Support and platform administration

**Kartel Support Web Application.** A custom operations console for ticket handling, order and fleet monitoring, manual courier assignment, cash custody and order-related financial cases. The backend validates the support session and current staff authority. Selected delivery interventions check the persisted state before applying a change and record it against the acting operator.

**Central Medusa Admin Panel.** The [Medusa Admin dashboard](https://docs.medusajs.com/learn/fundamentals/admin) supplies standard product, order and customer management views and staff sign-in. Kartel adds pages and widgets for merchant onboarding and lifecycle decisions, staff role management, order investigation, payment recovery, reconciliation and audit review. Kartel's server-side role checks restrict the human Admin surface to privileged platform staff and apply operation-specific guards to selected native and custom actions.

The two staff applications act on shared records with different authority. Support can handle operational issues, while merchant approval and staff role changes require privileged administration. Selected sensitive changes require step-up verification. Selected financial actions separate the requester from the approver. Audit records associate covered operations and customer-data reads with a staff actor. Customer-read audit metadata excludes search values.

| Area | Responsibility |
|---|---|
| Backend API and policy | Resolve authenticated actor, business relationship and requested operation before reading or mutating state |
| Commerce and dispatch | Maintain order and assignment decisions. Reconcile reconnecting clients against persisted state |
| Payment workflows | Preserve accepted checkout context and correlate external evidence with local decisions |
| PostgreSQL | Authoritative business and workflow state, with local transactions for guarded mutations |
| Coordination and background work | Process queued events and scheduled checks, and notify applications of changes |
| External services | Payment operations and push delivery across separately failing boundaries |

## Why a modular application

A single application gives commerce, dispatch and payment policy a common place to coordinate local decisions. Modules express ownership of behavior and help isolate changes. Shared runtime, release cadence and persistence can also couple failures and make it harder to scale one area independently. Separating a workload would require evidence of a bottleneck or an isolation need that justifies additional network and consistency boundaries. This case study includes no capacity or availability measurements.

## Consistency across boundaries

Database transactions protect local changes. External payment effects require evidence and recovery because the provider commits independently. Notification and realtime messages tell clients when to refresh. Persisted state remains authoritative when devices resume, a message arrives late or a request is repeated.

[Workflows and reliability](workflows-and-reliability.md) · [Detailed decisions](engineering-decisions.md) · [Security engineering](security-engineering.md)

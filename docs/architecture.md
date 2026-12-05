# Logical architecture

Kartel uses a TypeScript and Node.js backend organized as a modular application. Medusa supplies commerce primitives such as carts, orders and payment workflows. Custom modules connect those primitives to merchant operations, dispatch, support and financial policy. React-based applications use web or Capacitor runtimes appropriate to their users. A shared client layer offers typed contracts and common application behavior for selected interactions.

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
    O["Medusa commerce and ordering"]
    D["Delivery and dispatch"]
    W["Payment workflows"]
    N["Realtime and notification coordination"]
    A --> I
    I --> O & D & W
    O --> D & W
    O & D --> N
  end
  C & M & R --> A
  S -->|"Operational workflows"| A
  H -->|"Privileged administration"| A
  O & D & W --> P[("PostgreSQL: business state")]
  N --> Q[("Redis: coordination")]
  W <--> E["External payment provider"]
  N --> F["Push and notification services"]
~~~

The diagram shows logical relationships across a shared backend. API middleware verifies identity and current access. Domain operations apply resource and workflow checks before selected reads and changes. Customer access follows order ownership, partner access follows store membership and permissions, and courier actions follow offer eligibility and assignment. [All five applications and their users](../README.md#applications-at-a-glance)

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
| Redis, realtime and notifications | Coordination and delivery of change signals that can be delayed or lost |
| External services | Payment operations and push delivery across separately failing boundaries |

## Why a modular application

A single application gives commerce, dispatch and payment policy a manageable place to coordinate local decisions. Modules express ownership of behavior and help isolate changes. Separate services could give stronger runtime isolation or independent scaling, at the cost of more identity, consistency and operational boundaries. Shared runtime and persistence increase the impact of a failure, so boundaries still need explicit review.

## Consistency across boundaries

Database transactions protect local changes. External payment effects require evidence and recovery because the provider commits independently. Notification and realtime messages tell clients when to refresh. Persisted state remains authoritative when devices resume, a message arrives late or a request is repeated.

[Detailed decisions](engineering-decisions.md) · [Security engineering](security-engineering.md)

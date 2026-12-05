# Kartel — System & Security Architecture

Kartel is a proprietary commerce and local delivery platform that I independently designed and developed and license to an external business operator. I own my implementation and lead its architecture, security design, technical direction and continued development. I use AI-assisted development and take responsibility for review, integration and verification. Medusa and other third-party components remain subject to their own licenses.

Five applications share a modular backend that extends Medusa commerce with merchant operations, courier dispatch, staff tools and payment reconciliation. The design integrates resource-level authorization, guarded state changes and recovery from interrupted workflows.

## Publication scope

**This is an intentionally abridged public case study.** It presents the logical design, engineering decisions and verification evidence. The proprietary implementation, internal configuration, operational controls and detailed commercial rules remain private.

## Applications at a glance

| Application | Intended users | Primary responsibilities | Access boundary |
|---|---|---|---|
| Kartel Customer App | Customers | Browse merchants, place orders and track delivery | Customer account and order ownership |
| Kartel Partner App | Merchant owners and staff | Manage their store and fulfill orders | Store membership and role-based permissions |
| Kartel Courier App | Couriers | Claim eligible offers, collect orders and record delivery progress | Courier identity, offer eligibility and assignment |
| Kartel Support Web Application | Support and dispatch operators | Handle support tickets, monitor orders and manually assign couriers when authorized | Staff session and permission for the operation |
| Central Medusa Admin Panel | Authorized platform administrators | Approve merchant onboarding, manage staff and review financial exceptions | Medusa staff sign-in with Kartel's privileged access checks |

Kartel is focused on the Greek market. Customer, partner and courier apps have public App Store and Google Play listings. Listing visibility and download eligibility can vary by storefront and account region. Merchant onboarding is underway ahead of commercial service launch. [Product status and store listings](docs/project-status.md)

## System context

The five applications use a shared backend. It checks each actor's authority over the requested operation and record. External providers contribute financial evidence and notification delivery.

~~~mermaid
flowchart LR
  C["Kartel Customer App"] --> K["Kartel commerce and delivery platform"]
  M["Kartel Partner App"] --> K
  R["Kartel Courier App"] --> K
  S["Kartel Support Web Application"] --> K
  H["Central Medusa Admin Panel"] --> K
  K <-->|"Financial evidence and operations"| P["External payment provider"]
  K -->|"Notification delivery"| N["Push notification services"]
~~~

[Logical architecture](docs/architecture.md) · [Workflows and reliability](docs/workflows-and-reliability.md) · [Security engineering](docs/security-engineering.md) · [Selected threat model](docs/threat-model.md)

## Engineering case studies

| Decision | Property |
|---|---|
| [State-aware authorization and resource ownership](docs/authorization-case-study.md) | Establish authority over this resource and operation before acting |
| [Financial integrity across service boundaries](docs/financial-integrity-case-study.md) | Preserve checkout intent and verify financial effects under uncertainty |
| [Dispatch consistency when clients disconnect](docs/dispatch-consistency-case-study.md) | Protect persisted assignment when retries, stale views and concurrent actions intersect |

## Verification

Five selected existing unit suites passed **248 tests**. They exercise platform context, merchant policy, customer order ownership, checkout context and controlled financial verification. [Suite breakdown and verification scope](docs/testing-and-reliability.md)

- [Engineering decisions](docs/engineering-decisions.md)
- [Ownership and research](docs/ownership-and-research.md)
- [Diagram sources](diagrams/README.md)

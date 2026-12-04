# Testing and reliability

Five existing TypeScript unit suites passed on 4 December 2026 using Node.js 24.19.0, Jest and SWC. The standalone runner exercised controlled dependencies without starting the application or invoking live providers.

| Suite | Tests passed | Selected scope |
|---|---:|---|
| Platform context | 30 | Resolve the configured context and reject invalid or ambiguous prerequisites |
| Merchant route policy | 171 | Allow and deny selected capabilities for different merchant roles |
| Customer order ownership | 15 | Permit matching ownership and reject unrelated resources or missing context |
| Checkout context | 14 | Validate consistent server-side checkout context and reject invalid input |
| Financial capture verification | 18 | Distinguish evidence supporting an outcome from unresolved or inconsistent evidence |
| **Total** | **248** | **Five selected unit suites** |

## Evidence by test level

- **Unit.** The table records the checks executed for this case study. Negative cases exercise missing context, unrelated ownership and denied capabilities.
- **Integration.** Transaction races, database behavior, provider callbacks and ambiguous outcomes need coordinated integration evidence. The selected unit run covers controlled decisions within those workflows.
- **Functional.** The project owner reports testing the customer, merchant, courier, support and central administration workflows.
- **End to end.** A release assessment needs the exact revision, representative identities and devices, approved integrations and failure cases. Examples include an interrupted checkout and a courier reconnecting after another actor claims a delivery.

Private selection, source hashes and run output substantiate the counts. Public readers can inspect the stated scope without access to the proprietary tests or commercial environment.

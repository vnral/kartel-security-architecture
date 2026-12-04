# Testing and reliability

## Focused verification

On 4 December 2026, **5 selected existing unit suites passed, comprising 248 tests**. The execution used Node.js 24.19.0 and installed Jest/SWC tooling through a separate runner and output/cache directory, without booting the application or invoking live providers.

The selection covered configuration/context resolution, actor policy, customer resource ownership, checkout-context validation and controlled financial-outcome decisions. These are bounded checks with controlled dependencies. They do not establish all-route authorization, provider certification or complete end-to-end behavior.

Exact test selection, source hashes and logs are retained privately. The commercial tests are not redistributed. The published documentation is independently readable, but does not reproduce those private tests.

## Wider project status

The project owner reports that customer, partner, courier, support and central administration workflows have been tested and that iOS/Android applications have been released. This current product status was supplied on 4 December 2026; those journeys and public store listings were not independently rerun or verified during the focused local review.

## Reliability evidence

Unit tests are useful for deterministic decisions, while device behavior, concurrency, process interruption and external integrations require other forms of evidence. A release assessment needs the relevant revision, environment, dependencies and unresolved conditions.

Historical test reports cannot be silently counted as current acceptance. No throughput, uptime, coverage percentage, live transaction figure or complete security-assurance result is published here.

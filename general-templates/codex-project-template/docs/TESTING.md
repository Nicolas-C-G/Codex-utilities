# Testing strategy

<!-- Explain how to verify changes reproducibly. Replace placeholders with actual commands and project-specific standards. -->

## Test levels
- Unit: [Business logic and isolated functions.]
- Integration: [Database, APIs and component interactions.]
- End-to-end: [Critical user workflows.]

## Commands
| Check | Command |
|---|---|
| Unit tests | `[command]` |
| Integration tests | `[command]` |
| Lint | `[command]` |
| Type check/build | `[command]` |

## Test conventions
[File naming, fixtures, mocking rules and deterministic test data.]

## Critical scenarios
[Happy paths, invalid input, permissions, failures, concurrency and edge cases as applicable.]

## Local smoke test

[Follow the README quickstart from a clean checkout. Record dependency readiness, application startup, and the result of a representative user workflow. Give exact commands or browser steps and a pass/fail expectation for each. For database-backed apps, check that the application can connect using its configured role.]

Keep this smoke test distinct from automated integration tests. If those tests need a database or persistent data, document the isolated test environment and its setup.

## Logging and uninstall verification

- From a clean checkout, follow the README quickstart and trigger an application action. Verify that the documented file under `log/app/` contains the event. When Compose applies, verify that a documented file under `log/docker/` contains a service event.
- Trigger a representative startup failure and confirm that the log identifies the stage and failure category without exposing secrets. If log initialization itself fails, verify the diagnostic on stderr.
- Record the commands, verified file paths, and observed event categories in `docs/PLANS.md`. Confirm generated log files are ignored by Git.
- [If the project installs local resources, install, uninstall, and rerun the uninstall. Confirm project-owned runtime resources are removed, unrelated resources are untouched, and retained data is usable after reinstall.]
- [If an optional purge exists, test its confirmation and deletion scope using disposable data.]

## CI quality gates
[Required checks and coverage targets, if justified.]

## Reporting
[Record which checks ran, their actual results and what remains unverified. Never claim tests passed without running them.]

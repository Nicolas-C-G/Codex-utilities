# Agent instructions

<!-- Replace bracketed placeholders with project-specific instructions. Keep this file concise; remove guidance that does not apply. -->

## Project overview
[Describe the project in 1–3 sentences and identify the main technologies.]

## Commands
- Install: `[command]`
- Build: `[command]`
- Test: `[command]`
- View local logs: `[command]`
- Uninstall local installation: `[command]`
- Lint/type-check: `[command]`

## Engineering rules
- Follow existing architecture and naming conventions.
- Keep changes within the requested scope; avoid unrelated refactoring.
- Add or update tests for changed behavior.
- Never hardcode credentials or weaken security controls to pass tests.
- Request approval before destructive operations, deployment, or major architectural changes.

## Local logging

- For runnable projects, make the documented startup workflow create `log/app/` in the project root and write application logs there by default. If local dependencies run in Docker Compose, capture their logs under `log/docker/` during the same workflow. Document when Docker logging is inapplicable.
- Capture startup failures where possible. If the configured destination cannot be used, print an actionable error to stderr. Keep generated logs ignored and exclude secrets and sensitive payloads at every log level.
- Treat file output as part of the local smoke test. Start from a clean checkout, exercise a normal action and a representative startup failure, and record the actual paths and expected events found in the files. Include a Compose service event when applicable.

## Documentation map
Read only the documents relevant to the task:
- `docs/REQUIREMENTS.md`: product requirements and acceptance criteria.
- `docs/ARCHITECTURE.md`: boundaries, components and design constraints.
- `docs/PLANS.md`: active milestones and implementation status.
- `docs/SECURITY.md`: security constraints.
- `docs/TESTING.md`: test strategy and commands.
- `docs/decisions/`: architectural decisions.
- `docs/specs/`: feature-specific specifications.

## Workflow
For complex changes, propose a plan before editing. Inspect existing code, implement the smallest coherent change, run relevant checks, and report actual results, unverified checks and remaining risks.

## Definition of done
[Specify required checks, review requirements, documentation updates and acceptance criteria. For runnable projects, follow the documented quickstart from a clean checkout and verify the expected local response and smoke test. Where dependencies apply, verify their readiness and the connection using the identity and credentials configured for the app. Record unverified steps and their blockers. Verify that startup failures produce actionable, credential-free logs. If the project provisions local resources, verify that normal uninstall is safe to rerun, preserves user data, and allows reinstall.]

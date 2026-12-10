# Architecture

<!-- Describe how the system is structured. Prefer clear boundaries and current facts over speculative detail. -->

## System context
[External users, systems and integrations.]

## Technology stack
[Technology, version and purpose of each major component.]

## Components and boundaries
[Describe each component, its responsibilities and dependencies. Include a diagram if useful.]

## Data model and flow
[Entities, storage, ownership and how data moves through the system.]

## Interfaces
[API contracts, events, protocols and error handling conventions.]

## Deployment and environments
[Local, staging and production topology; configuration and observability.]

### Configuration map

| Setting | Read by | Required or default | When applied |
|---|---|---|---|
| [Variable or configuration key] | [Component or process] | [Requirement or safe example] | [First initialization, every startup, or runtime] |

[Document precedence between files and environment overrides. For database-backed projects, list the host and container ports, the actual databases and roles created during initialization, and the credential variable each connection URL must use. Explain which settings only take effect on first initialization and how to update existing state safely.]

## Logging

[Define how the application emits logs, the default level and output destination for each environment, and how developers view or configure them. For long-running applications, use the stack's standard logging facility and prefer structured events. Specify startup stages, severity, event fields, and request or job correlation when applicable. Distinguish configuration failures, dependency connectivity failures, and authentication or permission failures where the runtime can identify them safely. For local runnable projects, specify how the standard startup workflow writes application logs to `log/app/` and, when Compose is used, captures service logs in `log/docker/`. Define how the directories are created, how capture stops, and how rotation or retention bounds log growth. Set destinations for other environments according to their deployment needs.]

## Installation lifecycle

[Identify project-owned processes, services, containers, files, and data created by setup. Define how uninstall removes project-owned runtime resources and preserves configuration and persistent data by default. Explain any required ordering and optional purge behavior. Scope all removal to this installation and require explicit confirmation before irreversible deletion.]

## Architectural constraints
[Allowed dependency directions, patterns and invariants.]

## Decisions and trade-offs
[Link to relevant records in decisions/.]

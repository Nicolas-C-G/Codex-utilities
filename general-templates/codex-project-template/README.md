# [Project name]

<!-- Write this for a developer who has never seen the repository. Replace placeholders; do not publish secrets. -->

## Overview
[What does the project do, who is it for, and why does it exist?]

## Features
- [Main capability]

## Technology stack
[Languages, frameworks, database and infrastructure.]

## Prerequisites
[Required tools and versions.]

## Local quickstart

1. [Give the exact working directory and commands to check required tool versions.]
2. [Create local configuration from the tracked example, such as .env.example. Identify required values and where to obtain them.]
3. [Start dependencies in order. Give the readiness command and expected output for each.]
4. [Run setup or migrations if needed, then start the app using the exact commands.]
5. [Give the browser URL, health endpoint, or CLI command and its expected result. Link to the local smoke test.]

### Troubleshooting

| Symptom | Diagnostic command | What to check next |
|---|---|---|
| Required setting is missing | `[validate local configuration without printing secrets]` | Check the configuration file location, required variables, and environment overrides. |
| Local port is already in use | `[identify the process listening on the host port]` | Choose an available host port and update every dependent connection setting. |
| Database is ready but rejects the app connection | `[test the connection using the app role without printing credentials]` | Check the published host port, actual database and role names, and whether the credentials match the initialized database. |

## Configuration
[Describe environment variables using names and safe example values only.]

## Logs and troubleshooting

The local startup workflow must create `log/app/` and write application logs there. For projects with Docker Compose services, the workflow must also capture service logs under `log/docker/`. Paths are relative to the project root.

[Give the exact startup and log viewing commands, filenames, verbosity controls, and retention policy. For Compose, explain how capture starts and stops with the documented workflow. Describe what happens to logs on restart and uninstall. Include observed startup errors, a diagnostic command for each, and the next action. Where applicable, cover missing configuration, a port already in use, an unwritable log directory, and a dependency that is running but rejects the application's connection.]

## Uninstall

[From the documented working directory, provide exact commands to stop the project and remove the components its setup installed. List what the default uninstall removes and retains. Document how to reinstall with retained data. If an optional purge is supported, list the data it deletes and give its separate invocation and confirmation requirements.]

## Testing
[Provide commands to run the tests.]

## Documentation
- [Agent instructions](AGENTS.md)
- [Documentation index](docs/README.md)

## License
[Choose the appropriate license or state that the project is private.]

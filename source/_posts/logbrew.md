---
title: LogBrew CLI
date: 2026-12-31 13:30:00
background: bg-[#16a34a]
tags:
  - cli
  - observability
  - logging
  - monitoring
  - mcp
categories:
  - Programming
intro: |
  A quick reference cheat sheet for [LogBrew CLI](https://github.com/LogBrewCo/cli), covering installation, authentication, one-command SDK setup, log search, issue triage, release verification, and MCP server configuration.
plugins:
  - copyCode
---

## Getting Started {.cols-2}

### Installation

Install with npm, Cargo, Homebrew, or run once with npx

```shell script
$ npm install -g logbrew-cli@latest
$ cargo install logbrew-cli
$ brew tap LogBrewCo/tap
$ brew trust --formula LogBrewCo/tap/logbrew
$ brew install LogBrewCo/tap/logbrew
$ npx logbrew-cli@latest --version
```

Update an existing installation

```shell script
$ npm install -g logbrew-cli@latest
$ brew update && brew upgrade LogBrewCo/tap/logbrew
$ cargo install --locked logbrew-cli
```

### Authentication & Setup {.row-span-2}

| Command | Description |
| :--- | :--- |
| `logbrew login` | Sign in via browser OAuth (GitHub by default) |
| `logbrew login --device` | Device-code sign-in for containers, CI, or remote shells |
| `logbrew login --provider gitlab` | Sign in with a specific identity provider |
| `logbrew whoami` | Show the authenticated account identity |
| `logbrew status` | Show auth status, active project, and API endpoint |
| `logbrew logout` | Revoke the stored session and clear local credentials |
| `npx logbrew-cli@latest setup` | Detect framework, install SDK, write `.env`, verify ingest |
| `logbrew setup --yes --json` | Non-interactive project setup with JSON output |
| `logbrew setup --mcp` | Also configure the hosted MCP server for detected agents |

## Projects & Keys {.cols-2}

### Creating Projects & Keys

Create a server project and save its ingest key to an owner-only file

```shell script
$ logbrew projects create "Checkout API" \
  --kind server \
  --runtime python \
  --environment production \
  --ingest-key-file "$HOME/.logbrew/checkout.key" \
  --json
```

Create a read-only or browser key for an existing project

```shell script
$ logbrew projects keys create <project_id> \
  --kind read \
  --label "CI read key" \
  --ingest-key-file "$HOME/.logbrew/ci-read.key" \
  --json
```

### Project Resolution Order

When `--project` is omitted, `logbrew` resolves the project in this order:

1. Explicit `--project` or `--project-id` flag
2. `LOGBREW_PROJECT_ID` or `LOGBREW_PROJECT` environment variable
3. `.env.local` or `.env` searching upward to the Git root

## Reading Telemetry {.cols-2}

### Issues, Logs & Releases

| Command | Description |
| :--- | :--- |
| `logbrew issues open --json` | List open grouped issues |
| `logbrew read issues --severity error --json` | Filter issues by `info`, `warning`, `error`, or `critical` |
| `logbrew explain issue <issue_id>` | Inspect stack frames, breadcrumbs, logs, and traces |
| `logbrew logs --release app@1 --environment production` | Query structured logs for a release and environment |
| `logbrew read logs --project <id> --trace <trace_id>` | Read logs correlated to a specific trace ID |
| `logbrew explain release app@1 --environment production` | Compare errors and traces for a release |
| `logbrew watch --json` | Stream live telemetry events as JSON |
| `logbrew watch --severity error,critical --json` | Stream only error and critical events |

### Recording Deploys

Record a CI deployment for release health tracking

```shell script
$ logbrew deploy ci-run-42 \
  --project <project_id> \
  --release checkout@1 \
  --environment production \
  --service checkout-api \
  --status succeeded \
  --started-at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --finished-at "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --json
```

Run the interactive first-run examples guide

```shell script
$ logbrew examples
```

## MCP & Environment {.cols-2}

### Connecting AI Coding Agents

Configure the hosted MCP server (`https://logbrew.co/mcp`) for detected clients

```shell script
$ logbrew mcp install --dry-run
$ logbrew mcp install
$ logbrew mcp revoke
```

Works with Claude Code, Codex, Cursor, Windsurf, Gemini CLI, OpenCode, and any MCP client.

### Environment Variables

| Variable | Description |
| :--- | :--- |
| `LOGBREW_TOKEN` | Account or project read-only bearer token |
| `LOGBREW_PROJECT_ID` | Default project UUID when `--project` is omitted |
| `LOGBREW_API_URL` | Override default API URL (`https://api.logbrew.co`) |
| `LOGBREW_OUTPUT` | Default output format (`json` or `text`) |

## See Also

- [LogBrew CLI Repository](https://github.com/LogBrewCo/cli)
- [LogBrew CLI Documentation](https://docs.logbrew.co/guides/cli)
- [LogBrew MCP Guide](https://docs.logbrew.co/guides/mcp)
- [LogBrew Website](https://logbrew.co)

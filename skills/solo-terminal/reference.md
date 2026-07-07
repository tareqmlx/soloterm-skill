# Solo CLI Reference

Every command accepts `--json` (machine-readable envelope) and `--app-data-dir <dir>` (or `SOLOTERM_APP_DATA_DIR` env var) for non-default app data directories.

## Diagnostics

```
solo version    # app and API versions
solo status     # readiness snapshot, project/process counts
solo doctor     # step-by-step connection verification
```

## Projects

```
solo projects list [--offset <n>] [--limit <n>] [--json]
solo projects get <id> [--json]
solo projects create <name> <existing-path> [--json]
solo projects rename <id> (<display-name> | --clear) [--json]
solo projects delete <id> [--confirm-stop-running] [--json]
```

`delete` removes the project and associated data; `--confirm-stop-running` stops running processes first.

## Processes

Processes are tabs in a project: configured commands, terminals, or agents.

```
solo processes list [--project-id <id>] [--status <status>] [--offset <n>] [--limit <n>] [--json]
solo processes get <id> [--json]
solo processes spawn --project-id <id> --kind terminal [--name <name>] [--json]
solo processes spawn --project-id <id> --kind agent --agent-tool-id <id> [--name <name>] [--arg <arg> ...] [--json]
solo processes start <id> [--json]
solo processes stop <id> [--json]
solo processes restart <id> [--json]
solo processes rename <id> <new-name> [--json]
solo processes delete <id> [--project-id <id>] [--confirm-stop-running] [--json]
solo processes output <id> [--project-id <id>] [--lines <n>] [--raw] [--json]
```

- Statuses: `stopped`, `starting`, `running`, `stopping`, `exited`, `failed`
- `output` returns the last 50 lines by default; `--raw` gives the unrendered stream.

## Commands (bulk) and Agents

```
solo commands start-all --project-id <id> [--json]     # only trusted commands auto-start
solo commands stop-all --project-id <id> [--json]
solo commands restart-all --project-id <id> [--json]
solo agents list [--json]                              # list configured agent tools
```

## Todos

All todo commands require `--project-id`.

```
solo todos list --project-id <id> [filters...] [--json]
solo todos get <id> --project-id <id> [--json]
solo todos create --project-id <id> --title <title> [--body <body> | --body-file <path|->] [--priority <priority>] [--tag <tag> ...] [--json]
solo todos update <id> --project-id <id> [--title <title>] [--body <body> | --body-file <path|->] [--priority <priority>] [--status <status>] [--tag <tag> ...] [--json]
solo todos complete <id> --project-id <id> [--release-lock true|false] [--json]
solo todos incomplete <id> --project-id <id> [--release-lock true|false] [--json]
solo todos delete <id> --project-id <id> [--json]
```

### Todo filters

| Flag | Values |
|------|--------|
| `--completed` | `true` / `false` |
| `--status` | `open`, `in_progress`, `backlog`, `completed` |
| `--is-blocked` | `true` / `false` |
| `--priority` | `high`, `medium`, `low` |
| `--query` | text search |
| `--tag` | repeatable |
| `--sort` | `priority`, `created-desc/asc`, `updated-desc/asc`, `completed-desc/asc` |
| `--offset`, `--limit` | pagination |

## Scratchpads

All scratchpad commands require `--project-id`. All writes require `--expected-revision` (get the current revision from `--json` output of `list`/`read`).

```
solo scratchpads list --project-id <id> [--tag <tag>] [--query <query>] [--include-archived] [--offset <n>] [--limit <n>] [--json]
solo scratchpads read <id> --project-id <id> [--mode full|content|headings|section] [--section-heading <heading>] [--offset <n>] [--limit <n>] [--json]
solo scratchpads create --project-id <id> --name <name> (--content <text> | --content-file <path|->) [--tag <tag> ...] [--json]
solo scratchpads update <id> --project-id <id> --expected-revision <n> [--name <name>] [--content <text> | --content-file <path|->] [--tag <tag> ...] [--json]
solo scratchpads append <id> --project-id <id> (--content <text> | --content-file <path|->) --expected-revision <n> [--newline] [--json]
solo scratchpads rename <id> --project-id <id> --name <name> --expected-revision <n> [--json]
solo scratchpads archive <id> --project-id <id> [--json]
solo scratchpads unarchive <id> --project-id <id> [--json]
solo scratchpads delete <id> --project-id <id> --expected-revision <n> --confirm [--json]
```

- Read modes: `full` (metadata + content), `content`, `headings` (table of contents), `section` (single section via `--section-heading`)
- `--body-file -` / `--content-file -` read from stdin.
- Tags are normalized to lowercase; update replaces the existing tag set.

## JSON envelope

Success (stdout):

```json
{"ok": true, "command": "projects list", "data": { "...": "..." }}
```

Failure (stderr, non-zero exit):

```json
{"ok": false, "error": {"code": "not_found", "message": "process 99 not found", "command": "processes get"}}
```

List responses include pagination fields: `totalCount`, `offset`, `limit`, `hasMore`, `nextOffset`.

## Exit codes (sysexits)

| Code | Meaning |
|------|---------|
| 0 | success |
| 64 | usage error (bad arguments/flags) |
| 65 | app rejected the request (not found, conflict, revision mismatch, bad request) |
| 66 | input file read failure |
| 69 | app unavailable |
| 70 | protocol/internal error |
| 77 | permission denied |
| 78 | configuration error |

Local error codes: `app_not_running`, `stale_discovery`, `invalid_discovery`, `discovery_unavailable`, `version_mismatch`, `permission_denied`, `input_error`, `protocol_error`, `internal_error`.

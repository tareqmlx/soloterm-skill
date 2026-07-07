---
name: solo-terminal
description: Drive Solo Terminal through the `solo` CLI. Use when the user mentions Solo or soloterm, asks to launch or manage another agent through Solo, wants to control Solo project processes or terminals, or asks to manage Solo todos or scratchpads.
---

# Solo Terminal CLI

`solo` is the companion CLI for the Solo desktop app. It talks to the running app over a local HTTP API — the app must be running with the HTTP API enabled (Settings → MCP tab). It cannot work standalone.

Full command syntax, filters, exit codes, and error codes: [reference.md](reference.md).

## Ground rules

- Always pass `--json` and parse the envelope: success is `{"ok": true, "command": "...", "data": {...}}` on stdout; failure is `{"ok": false, "error": {"code": "...", "message": "..."}}` on stderr with a non-zero exit.
- Todo and scratchpad commands require `--project-id`. Resolve it first (step 2) — never guess an id.
- Scratchpad writes (`update`, `append`, `rename`, `delete`) require `--expected-revision`. Read the current revision immediately before every write; on exit 65 (revision mismatch), re-read and retry once.
- A zero exit is not confirmation the state you wanted exists. After any mutation, verify with a follow-up read (`get`, `list`, `output`).

## Workflow

### 1. Preflight

Run `solo status --json`. If it fails, run `solo doctor` and report the broken link in the chain (app not running, HTTP API disabled, `~/.local/bin` missing from PATH). Done when: `status` returns ok.

### 2. Resolve the project

Run `solo projects list --json` and match by name or path (usually the current working directory). If the directory is not registered, create it: `solo projects create <name> <existing-path> --json`. Done when: you hold the project id.

### 3. Act

**Orchestrate an agent** — list available agent tools with `solo agents list --json`, then spawn:

```
solo processes spawn --project-id <id> --kind agent --agent-tool-id <tool-id> [--name <name>] [--arg <arg> ...] --json
```

Monitor with `solo processes list --project-id <id> --status running --json` and `solo processes output <pid> --lines 100 --json`. Done when: `processes get <pid>` shows the state the user asked for (running, or exited cleanly).

**Control processes and terminals** — `spawn --kind terminal`, `start`, `stop`, `restart`, `rename`, `delete`, `output`. Bulk control of configured commands: `solo commands start-all|stop-all|restart-all --project-id <id>`. Done when: `processes get <pid>` shows the target status.

**Todos** — project work items, also the coordination ledger between agents. Create with `--title`, `--priority`, `--tag`; move through `open`, `in_progress`, `backlog`, `completed` via `update --status` or `complete`/`incomplete`. When multiple agents share a todo, pass `--release-lock true` on complete/incomplete. Done when: `todos get` shows the intended status.

**Scratchpads** — shared notes between agents and sessions. Read modes: `full`, `content`, `headings` (table of contents), `section --section-heading <h>`. Prefer `append` over `update` when adding to existing notes — it doesn't clobber other writers' content. Done when: a re-read shows the new revision and content.

## Multi-agent coordination pattern

When the user asks Solo to run work through another agent:

1. Create a todo describing the task and set it `in_progress`; create a scratchpad for the agent's findings.
2. Spawn the agent process, passing `--arg` values that point it at the todo and scratchpad ids.
3. Poll `processes output` until the process exits, then read the scratchpad for the result.
4. Complete the todo with `--release-lock true` and report the outcome, quoting the scratchpad findings.

Done when: every spawned process is accounted for (exited or deliberately left running) and the todo status reflects reality.

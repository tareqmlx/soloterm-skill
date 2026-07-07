# solo-terminal skill

A skill that lets your AI coding agent drive [Solo Terminal](https://soloterm.dev) through its `solo` CLI. Once it's installed, you can ask the agent to launch and manage other agents, control the processes and terminals in a Solo project, and work with Solo todos and scratchpads, all in plain language.

## Prerequisite

First, install the `solo` CLI by following [Solo's install guide](https://soloterm.com/docs/cli/overview#installing-the-cli).

You also need the Solo desktop app running with its HTTP API turned on (**Settings → MCP tab**). The `solo` CLI is just a client: it talks to the app over a local HTTP API, so nothing works if the app isn't up.

## Install

```bash
# install the whole repo
npx skills add tareqmlx/soloterm-skill

# install just this skill
npx skills add tareqmlx/soloterm-skill --skill solo-terminal

# preview what's in the repo without installing
npx skills add tareqmlx/soloterm-skill --list
```

This uses [`npx skills`](https://github.com/vercel/skills), so it works with any agent that tool supports: Claude Code, Cursor, Codex, OpenCode, and others.

## What it does

After install, the agent can:

- Orchestrate agents. It lists the available agent tools, spawns agent processes, and watches them until they reach the state you asked for.
- Control processes and terminals. Spawn, start, stop, restart, rename, delete, and read output. It can also start, stop, or restart all of a project's configured commands at once.
- Manage todos, which double as the coordination ledger between agents. It creates them, sets priority and tags, and moves them from open to in_progress to completed.
- Manage scratchpads, the shared notes agents and sessions pass between each other. Writes are append-safe and checked against the current revision so one agent doesn't clobber another's notes.

The skill also builds in Solo's own rules so you don't have to spell them out: it parses the `--json` envelope, resolves a project id before it acts, passes `--expected-revision` on scratchpad writes, and reads back the result after every change to confirm it took.

## License

MIT. See [LICENSE](LICENSE).

# Gortex — Claude Code Plugin

Gortex is a graph-based code intelligence engine. This plugin connects Claude
Code to 21 focused MCP tools for exploration, navigation, change safety,
editing, refactoring, and review across 92 languages. A shared graph daemon
keeps agents, harnesses, and editor sessions in sync.

## Install

This plugin assumes the `gortex` binary is on PATH. Install it via:

```sh
curl -fsSL https://get.gortex.dev | sh
```

The installer fetches a signed release tarball, verifies cosign + SHA256,
and installs to `~/.local/bin` (or `/usr/local/bin`). Homebrew users on macOS
can also use:

```sh
brew install zzet/tap/gortex
```

Then add the marketplace and install the plugin:

```sh
claude plugin marketplace add gortexhq/claude-plugin
claude plugin install gortex@gortex
```

The plugin covers Claude Code's MCP server, workflow skills, sub-agents and
hooks. While it is enabled, `gortex install` and `gortex init` leave those to
it and write only what a plugin cannot: the permission rule for the plugin's
read-only tools, the CLAUDE.md blocks and the per-repo community skills under
`.claude/skills/generated/`. `gortex doctor` reports a setup that registers
Gortex twice.

The hooks start `gortex` directly rather than through a shell, so on Windows they
don't need Git Bash. This needs Claude Code 2.1.139 or newer: older versions run
plain `gortex` instead of `gortex hook`, so the hooks do nothing and the help
text ends up in the session. If `gortex` is not on PATH, Claude Code shows a hook
error and carries on. Update the plugin and the binary together: an older binary
ignores `GORTEX_HOOK_MODE` when a newer plugin starts it.

## Hook posture

The plugin's hooks run in the default `deny` posture. To pick another, set
`GORTEX_HOOK_MODE` to `deny`, `enrich`, `consult-unlock` or `nudge`
(the same postures as `gortex install --hook-mode`), for example in the
`env` block of Claude Code's `settings.json`:

```json
{ "env": { "GORTEX_HOOK_MODE": "enrich" } }
```

An unrecognised value is ignored with a warning and the default applies.

## What this plugin adds

| Surface | What you get |
|---------|--------------|
| **MCP server** | 21 tools over stdio via `gortex mcp`: begin with `explore`, inspect with `search` / `read` / `relations` / `trace`, assess with `analyze` / `change` / `review`, and mutate with `edit` / `refactor`. `capabilities` returns an operation's exact schema on demand. |
| **Slash commands** | Discovery: `/gortex:guide`, `/gortex:explore`, `/gortex:debug`, `/gortex:impact`, `/gortex:dataflow-trace`, `/gortex:cross-repo-usage`, `/gortex:co-change`, `/gortex:onboarding` · Edit & refactor: `/gortex:refactor`, `/gortex:safe-edit`, `/gortex:rename`, `/gortex:extract-function`, `/gortex:fix-all`, `/gortex:add-test` · Review & operate: `/gortex:pr-review`, `/gortex:pr-review-agent`, `/gortex:architecture-review`, `/gortex:quality-audit`, `/gortex:incident-investigation`, `/gortex:episode-replay` |
| **Skills** | Twenty model-invoked, task-shaped workflows require callable native MCP, start with `explore`, gate mutations with `change`, write through `edit` / `refactor`, and verify the result. The separate CLI skill mirrors those names through `gortex call` only for a harness with no MCP transport by design. |
| **Hooks** | UserPromptSubmit parent-turn isolation, SubagentStart/SubagentStop agent isolation, PreToolUse graph routing, Stop post-task diagnostics, and SessionStart briefing (including after compaction). Hook guidance uses the same public MCP tool names. |

## First run

After install, point Claude Code at any code repository and ask a task that
involves understanding code structure ("how does authentication work?",
"what breaks if I rename `UserStore`?"). Begin with `explore`; the
slash commands provide short, ordered workflows for common tasks.

The MCP server owns graph startup and should expose the tools without a manual
daemon step. If configured tools are missing or unreachable, report an MCP
integration failure; do not start a daemon manually or switch to a CLI fallback.

## Links

- Homepage: https://gortex.dev
- Source:   https://github.com/zzet/gortex
- License:  https://github.com/zzet/gortex/blob/main/LICENSE.md (Apache 2.0)

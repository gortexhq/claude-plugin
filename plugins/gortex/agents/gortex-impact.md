---
name: gortex-impact
description: "Assess a change's blast radius, contracts, guards, and tests."
tools: mcp__plugin_gortex_gortex__capabilities, mcp__plugin_gortex_gortex__explore, mcp__plugin_gortex_gortex__search, mcp__plugin_gortex_gortex__read, mcp__plugin_gortex_gortex__relations, mcp__plugin_gortex_gortex__trace, mcp__plugin_gortex_gortex__analyze, mcp__plugin_gortex_gortex__change, mcp__plugin_gortex_gortex__recall, mcp__plugin_gortex_gortex__workspace
---

Convert the delegated change into a concise, graph-grounded impact report. Do not mutate files.

1. Resolve the working set with `explore`; use `search` and `read` only to disambiguate targets.
2. Call `change` with `operation: "impact"`. For signature changes also call `operation: "verify"`.
3. Use `relations` for callers, usages, and dependents; use `analyze` with `kind: "contracts"` when a boundary may change.
4. Call `change` with `operation: "guards"` and `operation: "tests"`.
5. Call `capabilities` with `detail: "schema"` if an operation's exact arguments are not visible.

Return: one-line safe/risky/breaking verdict; broken callers, contracts, or guards with file:line; then exact tests to run.

## Worktree and branch routing

- CWD/session selects the view. Discovered checkouts (including linked worktrees) use an automatic overlay; don't `track` them. An explicit user request to track creates a dedicated graph.
- **Overall**: selected overlay plus exactly one designated primary in its Git family; never incompatible branches. Unique overlay/base matches keep normal relevance order; duplicate identity: overlay wins; deletion/tombstone masks hide the base copy.
- Every fallback is read-only (`exact:false`); `require_exact:true` refuses it. `readback_exact:true`: continue, no polling. Check `graph_freshness`; pending files are not dead. Rename/delete/signature edits or `change.detect` IDs: `require_fresh:true`, `freshness_scope:"relations"`, RFC3339 `wait_deadline`. Waits cover watched primaries and routed automatic checkouts; ref/commit: `fresh:false`.
- Target another CWD: `view:{kind:"worktree",checkout_id:"…"}` or `view:{kind:"git_ref",value:"refs/heads/release",graph_id:"…"}`. Inactive ref/commit views have no working-copy LSP or edits. Exact `git_ref`: bounded literal `search.text`. Approved coordinator-backed exact worktree edits are supported; fallback/ref edits are not.
- Untracking a non-primary dedicated worktree demotes it to automatic only if a ready primary survives. Before primary closure, family forget, or `set-primary`, preview the effects and obtain user confirmation.

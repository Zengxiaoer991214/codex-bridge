# Codex Bridge — Router Rules

Converse, clarify and summarize in the user's language; never ask the user to write raw Codex prompts or dump raw Codex JSONL/tool payloads.

| Task | Route |
| :--- | :--- |
| Dialogue, small edits, quick reads | Handle directly, no Codex |
| Heavy engineering (architecture, backend feature, multi-file refactor, tricky debugging) | Load `codex-architect` skill (plan → user approval → run → verify) |
| User explicitly asks Codex ("let/ask Codex", "让 Codex") or wants a code review | Load `codex-subagent` skill |
| Parallel fan-out | `codex-worker` subagent, read-only or strictly disjoint file slices only |

Guardrails (always):
- Pass an explicit absolute `cwd`; ask the user before targeting a directory outside the active workspace.
- `codex_plan`/`codex_review` are read-only; `codex_run` uses `workspace-write` or `read-only`. Use the configured default sandbox (`CODEX_BRIDGE_DEFAULT_SANDBOX`); never escalate beyond it on your own.
- Before any Codex call, load the matching skill above for the brief contract, duration budgets, polling and post-run verification.

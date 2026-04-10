# Context Compression Protocol

## First-stage compression
- Trigger only on explicit user request.
- Append a new dated section to `context/context_append_only.md`.
- Do not delete or rewrite earlier sections.
- Summarize recent dialog windows, decisions, blockers, and next actions.
- Do not redundantly restate the latest plan/log/revision contents; point to their paths.

## Second-stage compression
- Trigger only on an explicit second-stage compression request.
- Create `context/context_secondary_vN.md`.
- Compress higher-level themes, durable decisions, unresolved blockers, and the latest pointers.

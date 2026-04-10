# AGENTS.md example for repositories using the `project-orchestrator` skill

## Working style
- For non-trivial tasks, prefer the `project-orchestrator` skill.
- Read relevant code and tests before editing.
- Use repository-grounded explanations with file paths and line ranges.
- Keep plan, debug plan, logs, and revision history separate.
- Do not claim completion until relevant tests/checks have been run.

## State files
Maintain or reuse the following repository-local state files under `.agents/state/`:
- `project_knowledge.md`
- `project_structure.md`
- `plans/plan_latest.md`
- `logs/change_log.md`
- `revisions/revision_0.md`
- `revisions/revision_i.md`
- `context/context_append_only.md`
- `handoff/new_chat_bootstrap.md`

## Coding policy
- Plan before coding for complex work.
- Wait for an explicit user instruction before implementation if the current step is planning/review only.
- For changed modules, add or update targeted tests when feasible.
- Record bugs and verification results in the change log.

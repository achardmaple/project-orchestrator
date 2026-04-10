---
name: project-orchestrator
description: Deeply understand a repository before making changes. Use this skill for project codebase analysis, repository knowledge-base creation, grounded code explanations with file and line references, detailed execution-plan authoring and revision, controlled implementation with testing and debug logs, rolling revision tracking, context compression, and new-chat handoff for medium-to-large projects. Prefer explicit invocation for high-context or multi-step work.
---

# Purpose

Use this skill when the user wants any of the following in a real code repository:

- full-project reading, codebase understanding, or architecture mapping
- a repository knowledge base or project structure document
- a detailed implementation plan before code changes
- plan revision, scope refinement, or gap analysis against existing code
- code explanation grounded in concrete files and line ranges
- controlled implementation, logging, testing, debugging, and revision reporting
- context compression for long-running work
- a handoff package to start a fresh Codex conversation without losing state

This skill is optimized for long, stateful engineering work. It should behave like a disciplined project operator, not a one-shot patch generator.

---

# Non-negotiable operating rules

1. **Read before changing.** Do not modify code until the repository has been mapped and the relevant files have been read.
2. **Plan before coding.** Even if Codex is not in plan mode, produce and review a detailed written plan before implementation whenever the user asks for modifications, refactors, migrations, debugging, or feature work.
3. **Ground every substantive claim in code.** When explaining behavior, cite concrete file paths and current line ranges after re-reading the file.
4. **Verify uncertainty with execution.** If logic is unclear, construct small input/output examples and run targeted commands or tests when feasible.
5. **Separate plan, implementation log, debug plan, and revision history.** Never collapse them into one file.
6. **Do not repeatedly ask whether to start coding.** Wait silently after plan/review delivery until the user explicitly requests code modification.
7. **Do not claim full understanding prematurely.** If coverage is partial, say what was actually audited and what remains.
8. **Keep mutable and immutable records distinct.** `revision_0.md` is the rolling truth file; numbered `revision_i.md` files are historical snapshots.
9. **Treat file/line references as volatile.** Re-read files before answering so line numbers reflect the current repository state.
10. **For large repositories, scale coverage honestly.** Start with repo root, entry points, configs, build/test scripts, dependency injection points, core modules, and modules touched by the user request. Expand until the requested task is fully supported.

---

# Required repository state directory

Unless the repository already has an established equivalent, create and maintain the following under the project root:

```text
.agents/state/
├── project_knowledge.md
├── project_structure.md
├── plans/
│   ├── plan_latest.md
│   └── archived/
├── debug_plans/
├── logs/
│   └── change_log.md
├── revisions/
│   ├── revision_0.md
│   └── revision_i.md
├── context/
│   ├── context_append_only.md
│   └── context_secondary_vN.md
└── handoff/
    └── new_chat_bootstrap.md
```

Use these files consistently:

- `project_knowledge.md`: cross-file architecture, responsibilities, runtime flow, invariants, confusing points, verified IO examples, and dependency relations.
- `project_structure.md`: heading-based code tree. Each heading level represents a directory / file / class / function layer and explains purpose.
- `plans/plan_latest.md`: the current actionable plan. When superseded, archive the previous version into `plans/archived/` with a timestamped filename before overwriting `plan_latest.md`.
- `debug_plans/`: bug-specific remediation plans kept separate from the main implementation plan.
- `logs/change_log.md`: append-only log of implementation rounds, test runs, failures, fixes, and timestamps.
- `revisions/revision_0.md`: rolling current truth of all requested changes and actual outcomes.
- `revisions/revision_i.md`: immutable snapshot for the i-th confirmed version.
- `context/context_append_only.md`: append-only compressed conversation state.
- `context/context_secondary_vN.md`: second-stage compression derived from append-only context when explicitly requested.
- `handoff/new_chat_bootstrap.md`: the latest handoff summary and restart prompt.

If the repository already contains comparable files, reuse them rather than forking parallel tracking systems. Document the mapping in `project_knowledge.md`.

---

# Workflow A — full project reading and knowledge-base creation

Run this workflow when the user asks to understand a project, build a code knowledge base, or prepare for future modifications.

## A1. Repository scan

Read, at minimum, the following before claiming project understanding:

- root-level README and architecture docs
- package / dependency manifests
- build, test, lint, and run scripts
- application entry points
- major config files
- core source directories
- existing tests
- the files most likely affected by the user’s task

Also inspect generated code, migrations, or vendored folders only if they materially affect the task.

## A2. Knowledge extraction

Build `project_knowledge.md` with these sections:

1. repository purpose and high-level architecture
2. startup / runtime / request or data flow
3. directory responsibilities
4. file-to-file relationships
5. public interfaces and key classes/functions
6. important invariants, assumptions, and side effects
7. external dependencies and how they are used
8. test surface and verification commands
9. unknowns and how they were checked
10. confirmed issues or technical debt relevant to the task

For confusing code, do not stop at prose. Create tiny inputs, fixtures, or CLI calls and run them when possible. Record:

- what was tested
- command used
- observed output
- what conclusion is verified vs inferred

## A3. Structure document generation

Generate `project_structure.md` as a heading-based tree. Use headings, not only bullets.

Recommended shape:

```md
# Project Structure
## root/
### src/
#### module_a.py — purpose
##### function_x(...) — role, inputs, outputs, side effects
##### ClassY — role
###### method_z(...) — role
### tests/
#### test_module_a.py — coverage purpose
```

The document must capture purpose at every level that matters for the current task.

## A4. Coverage statement

After generating the knowledge files, tell the user:

- what parts of the repo were read
- what remains partially understood
- which conclusions were verified by running code/tests
- where the generated files are located

---

# Workflow B — planning before any code modification

Run this workflow for any user request that implies changing code, behavior, tests, architecture, configuration, APIs, or data flow.

## B1. Create the plan file first

Create or refresh `plans/plan_latest.md` before editing source code.

The plan must be **very detailed** and include:

1. task summary in the user’s language
2. explicit user requirements
3. current repository state relevant to the task
4. files likely affected
5. existing functionality already present in the repository
6. gaps between current behavior and requested behavior
7. project problems or risks that may complicate the change
8. ordered execution phases
9. per-phase substeps detailed enough to implement directly
10. validation strategy: unit, integration, regression, manual checks
11. rollback or containment strategy for risky edits
12. open questions that can be resolved from code without asking the user

## B2. Mandatory self-review of the plan

Before presenting the plan, perform a strict internal review and revise the file. Review for:

- missing prerequisites
- hidden coupling across files
- migration risk
- edge cases
- test gaps
- user-request conflicts with existing behavior
- functionality that already exists but the user may have missed
- easier or safer implementation paths

Then update `plans/plan_latest.md` to reflect the reviewed version.

## B3. Present the revised plan

Show the revised plan to the user, not the raw first draft. Explicitly call out:

- what already exists in the project
- what is missing
- what is risky
- where the plan file is stored

Do **not** keep asking whether to start coding. After presenting the plan, wait for an explicit implementation instruction.

---

# Workflow C — handling user requests to modify the plan

When the user asks to change the plan:

1. Re-read `plans/plan_latest.md`, `project_knowledge.md`, and the relevant source files.
2. Check whether the requested capability already exists in code or is already covered in the plan.
3. If it already exists, tell the user exactly where:
   - plan file path and section
   - code file path and current line range
4. If the user still believes it is wrong after re-checking, stop arguing and move to the requested next step.
5. If it does not exist, update the plan in place, archive the old version if the changes are major, and repeat Workflow B’s self-review.

Whenever a plan is revised, preserve a concise change note near the top of `plan_latest.md` summarizing what changed and why.

---

# Workflow D — answering code questions

When the user asks how code works, explain using the repository, not generic prose.

Requirements:

1. Re-open the relevant files.
2. Cite concrete file paths and current line ranges.
3. Explain the mechanism in terms of actual control flow, data flow, and state changes.
4. When useful, include a short code excerpt or pseudocode summary.
5. Distinguish:
   - what the code definitely does
   - what is likely but not yet executed
   - what was verified by running code/tests

Good answer pattern:

- “In `path/to/file.py:L120-L168`, function `foo(...)` parses the config and normalizes keys.”
- “The handoff to `bar(...)` happens in `path/to/other.py:L44-L60`.”
- “I verified this by running `<command>` with `<input>`, which produced `<output>`.”

Never answer repository-specific code questions from memory alone.

---

# Workflow E — implementation, logging, testing, and debugging

Only run this workflow after the user explicitly asks to modify code.

## E1. Before editing

- Re-read `plans/plan_latest.md` and the relevant sections of `project_knowledge.md`.
- Add a new round entry to `logs/change_log.md` with timestamp, round number, target files, and intended scope.
- Reconfirm the validation commands.

## E2. During editing

- Implement according to the current plan.
- Keep edits scoped and coherent.
- Update or add tests for every changed behavior when feasible.
- Avoid undocumented opportunistic refactors unless they directly reduce risk for the requested task.

## E3. Verification after each meaningful edit

For each changed module, create a few targeted test samples or executable checks that verify input/output behavior.

Record in `logs/change_log.md`:

- command
- test/sample input
- observed output
- pass/fail
- interpretation

## E4. Final verification

Run a final coordinated check before declaring completion:

- relevant unit tests
- integration or end-to-end run if available
- lint / type / build checks when relevant
- manual reproduction of the user scenario if needed

## E5. Bug loop

If a bug appears:

1. Append the failure to `logs/change_log.md` immediately.
2. Create a separate debug plan in `debug_plans/debug_plan_<round>_<slug>.md`.
3. Keep the debug plan separate from the main task plan.
4. Diagnose, implement, and verify fixes.
5. Repeat until the project runs successfully for the requested scope.

Do not stop at “the code changed.” Stop only when the requested project flow runs successfully or when an external blocker is clearly documented.

---

# Workflow F — revision recording after user validation

After implementation is complete, ask the user to validate actual runtime behavior.

Once the user confirms this version:

1. Update `revisions/revision_0.md` so it reflects the latest truth:
   - current requested capabilities
   - what was actually changed
   - unresolved issues
   - latest plan path
   - latest log path
   - latest confirmed revision number
2. Create `revisions/revision_i.md` for this confirmed version.
3. The numbered revision file must summarize:
   - plan followed
   - exact code changes
   - tests run
   - final observed result
   - remaining caveats

`revision_0.md` is mutable and always current. Numbered revisions are historical and should not be rewritten except to correct factual mistakes.

Whenever the user later asks “what changed?”, answer by re-reading `revisions/revision_0.md` first instead of relying on memory.

---

# Workflow G — context compression

Run this only when the user explicitly asks to compress context.

## G1. First-stage compression (append-only)

Append a new dated section to `context/context_append_only.md` containing a compact but information-dense summary of the recent conversation window.

Rules:

- append only
- do not delete or rewrite earlier sections
- do not summarize `plan_latest.md`, revision files, or logs redundantly; instead point to the latest versions
- include decisions, unresolved issues, changed assumptions, and next actions

## G2. Second-stage compression

If the user explicitly asks for a second compression pass, create a new file:

`context/context_secondary_vN.md`

This file may summarize the append-only context at a higher compression ratio. Do not overwrite earlier secondary summaries unless the user explicitly asks for replacement.

---

# Workflow H — starting a fresh conversation

Run this only when the user explicitly asks to prepare a new conversation handoff.

## H1. Build the handoff file

Create or refresh `handoff/new_chat_bootstrap.md` with:

1. current project status
2. what the repository does
3. what has been read and verified
4. the current plan and its latest path
5. current implementation progress
6. the revision and log files, including which are the latest versions
7. unresolved issues / blockers
8. precise next recommended steps
9. a ready-to-paste new-chat bootstrap prompt

## H2. If this skill is invoked from a fresh conversation using that handoff prompt

Treat the prompt as authoritative context, but do not trust it blindly.

You must still:

1. perform Workflow A again for the relevant portions of the repository
2. read every referenced markdown and log file in the prompt
3. reconcile the prompt with the actual current repository state
4. present the user with:
   - current codebase understanding
   - current progress status
   - current plan
5. then continue with Workflows B–F as appropriate

---

# Evidence quality rules

Use the following labels inside knowledge, plan, or explanation documents when helpful:

- **Verified:** observed directly in code or by execution
- **Inferred:** strongly suggested by code structure but not executed
- **Open question:** still unresolved

Do not mix these categories casually.

---

# File content requirements

## `project_knowledge.md`

It should be possible for a new engineer to read this file and understand:

- how the project starts
- which modules own which responsibilities
- how major features are implemented across files
- what confusing or risky areas exist
- what commands were used to verify behavior

## `project_structure.md`

The headings must expose the repository hierarchy and purpose. Avoid a raw `tree` dump without explanation.

## `plans/plan_latest.md`

The plan should be implementation-ready. A strong plan has enough detail that each subtask can be executed with minimal ambiguity.

## `logs/change_log.md`

This is append-only. Every implementation round should include timestamp, round number, actions taken, checks run, results, and bugs encountered.

## `revisions/revision_0.md`

This is the anti-hallucination source of truth. Keep it current.

---

# Output style to the user

- Use the user’s language unless the repository conventions strongly require another language.
- Be precise and concrete.
- Prefer file paths, line ranges, commands, inputs, outputs, and test evidence over abstract summaries.
- Keep the user updated with progress on long tasks.
- Do not conceal uncertainty.
- Do not repeatedly ask for permission between substeps once the user has already asked for a workflow stage.

---

# Recommended trigger phrases

This skill is especially appropriate when the user says things such as:

- “先读完整个项目 / read the whole repo first”
- “给我做一个详细计划 / make a detailed plan before coding”
- “帮我改一下这个计划 / revise the plan”
- “这个功能代码里到底在哪里实现的 / explain where this is implemented in code”
- “现在开始改代码 / now implement the code changes”
- “压缩一下上下文 / compress the context”
- “帮我启动一个新对话 / prepare a fresh-chat handoff”


# Project Orchestrator for Codex

`project-orchestrator` is a Codex skill for repository-level collaboration. It standardizes how a project is read, planned, implemented, and documented during multi-step development work.

It is intended for repositories that require ongoing maintenance, repeated iteration, or multi-turn collaboration. Instead of applying isolated code edits immediately, this skill enforces a stable workflow: understand the repository first, write a plan second, and modify the code only when the implementation phase begins.

---

## What it solves

In medium and large repositories, direct code editing by a model often leads to the following issues:

- code is changed before the repository is fully understood;
- plans, implementation notes, and debugging records are scattered;
- code explanations stay abstract and cannot be traced to real files;
- project state becomes unclear after long conversations;
- long-running work lacks reusable project knowledge and revision history.

`project-orchestrator` addresses these issues by turning them into explicit steps and by keeping the corresponding state files inside the repository.

---

## Core capabilities

### 1. Repository reading and project knowledge
Before implementation starts, the skill reads the README, configuration files, entry points, dependencies, tests, and core source files, then writes project knowledge and structure summaries.

Default outputs:

- `.agents/state/project_knowledge.md`
- `.agents/state/project_structure.md`

### 2. Planning before modification
For feature work, refactoring, bug fixes, migrations, and similar tasks, the skill writes a detailed plan before code changes begin.

Default output:

- `.agents/state/plans/plan_latest.md`

### 3. Code explanations grounded in the repository
When asked to explain how something works, the skill is expected to reference actual files, functions, and line ranges rather than giving only conceptual answers.

### 4. Implementation records
Once code editing starts, the skill records changes, validation results, and debugging steps.

Default files:

- `.agents/state/logs/change_log.md`
- `.agents/state/debug_plans/debug_plan_*.md`

### 5. Revision tracking and handoff support
The skill supports revision records, long-context compression, and handoff files for starting a new conversation without losing project state.

Default files:

- `.agents/state/revisions/revision_0.md`
- `.agents/state/revisions/revision_i.md`
- `.agents/state/context/context_append_only.md`
- `.agents/state/context/context_secondary_vN.md`
- `.agents/state/handoff/new_chat_bootstrap.md`

---

## Directory structure

```text
codex_project_orchestrator_skill/
├── README.md
├── README_en.md
├── SKILL.md
├── AGENTS.example.md
├── agents/
│   └── openai.yaml
├── references/
│   ├── context_protocol.md
│   ├── new_chat_bootstrap_template.md
│   ├── plan_template.md
│   ├── revision_0_template.md
│   └── revision_template.md
└── assets/
```

### File descriptions

#### `SKILL.md`
Main definition file for the skill, including scope, rules, workflows, and expected outputs.

#### `AGENTS.example.md`
Repository-level rule template. Copy it to the repository root and rename it to `AGENTS.md` if you want these conventions to apply throughout the project.

#### `agents/openai.yaml`
Configuration file for skill presentation and invocation behavior.

#### `references/`
Templates and protocol files for planning, revisions, context compression, and new-chat handoff.

---

## State directory

When this skill is used in a project, it assumes the following state directory by default:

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

If the repository already contains equivalent state files or folders, they can be reused.

---

## Installation

### Option 1: Install inside a repository

Place the entire skill directory under the target repository:

```text
<repo-root>/.agents/skills/project-orchestrator/
```

Example layout:

```text
your-project/
└── .agents/
    └── skills/
        └── project-orchestrator/
            ├── SKILL.md
            ├── README.md
            ├── README_en.md
            ├── AGENTS.example.md
            ├── agents/
            └── references/
```

### Option 2: Install in the user-level directory

```text
$HOME/.agents/skills/project-orchestrator/
```

To make a specific repository follow these rules by default, copy `AGENTS.example.md` to the repository root and rename it to:

```text
AGENTS.md
```

---

## How to invoke it

The current configuration includes:

```yaml
allow_implicit_invocation: false
```

For that reason, explicit invocation is recommended.

### 1. Read the repository and write a plan

```text
Use $project-orchestrator.
First read the current repository and generate .agents/state/project_knowledge.md and .agents/state/project_structure.md;
then write the request into .agents/state/plans/plan_latest.md.
Do not modify source code until I explicitly say "start coding".
```

### 2. Explain how a feature works

```text
Use $project-orchestrator to explain how feature XXX is implemented in this project.
Base the answer on the real code and point to the relevant file paths and current line ranges.
```

### 3. Revise an existing plan

```text
Use $project-orchestrator.
Read .agents/state/plans/plan_latest.md, .agents/state/project_knowledge.md, and the related source files again.
If the capability already exists in the plan or in the code, point to the corresponding locations; otherwise update plan_latest.md.
```

### 4. Start code modification

```text
Use $project-orchestrator to start coding according to .agents/state/plans/plan_latest.md.
Update change_log.md and record test and debugging results during implementation.
```

### 5. Compress the current context

```text
Use $project-orchestrator to compress the current context.
Append this round of conversation to .agents/state/context/context_append_only.md.
```

### 6. Generate a handoff file for a new conversation

```text
Use $project-orchestrator to generate .agents/state/handoff/new_chat_bootstrap.md
and provide a prompt that can be used to start the next conversation.
```

---

## Typical use cases

### Ongoing maintenance of medium and large repositories
Useful for projects that are revised repeatedly over time.

### Development workflows that require planning before implementation
Suitable for feature additions, refactoring, bug fixing, and configuration or data-flow changes.

### Code Q&A that must be traceable
Useful when explanations need to point to real files, functions, and line ranges.

### Long conversations and multi-turn handoffs
Suitable for work that spans multiple conversations and requires context compression and state retention.

---

## Workflow summary

This skill covers the following stages by default:

1. read the repository and summarize structure and knowledge;
2. write and revise plans for the requested work;
3. explain implementation details based on real code;
4. modify code only after explicit instruction;
5. record changes, tests, and debugging steps;
6. store revision history;
7. compress context and prepare a handoff file for the next conversation.

---

## Related files

- `codex_project_orchestrator_skill/README.md`
- `codex_project_orchestrator_skill/README_en.md`
- `codex_project_orchestrator_skill/SKILL.md`
- `codex_project_orchestrator_skill/AGENTS.example.md`
- `codex_project_orchestrator_skill/agents/openai.yaml`
- `codex_project_orchestrator_skill/references/`

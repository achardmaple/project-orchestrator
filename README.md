# Project Orchestrator for Codex

`project-orchestrator` 是一个面向代码仓库协作的 Codex Skill，用于规范项目阅读、修改计划、代码实现与状态记录的流程。

它适用于需要持续维护、多人协作或多轮迭代的仓库。与直接执行零散修改不同，这个 Skill 将“先理解项目、再制定计划、最后执行实现”的过程固定为统一工作流，便于追踪修改范围、核对实现依据，并在长对话或多次接力时保持项目状态一致。

---

## 它解决什么问题

在中大型项目中，直接让模型修改代码，常见问题包括：

- 未完整理解仓库结构就开始修改；
- 计划、实现、调试记录分散，难以追溯；
- 回答代码问题时停留在概念层面，无法定位到具体文件；
- 多轮对话后上下文漂移，项目状态不清晰；
- 长周期任务缺少可复用的项目知识与版本记录。

`project-orchestrator` 将这些环节拆分为明确步骤，并要求在仓库中保留对应的状态文件，降低重复沟通和误修改的概率。

---

## 主要能力

### 1. 全项目阅读与知识整理
在进入实现前，先阅读 README、配置文件、入口、依赖、测试和核心源码，并输出项目知识与结构说明。

默认生成：

- `.agents/state/project_knowledge.md`
- `.agents/state/project_structure.md`

### 2. 修改前计划
针对功能新增、重构、修复、迁移等任务，先编写详细计划，再进入实现。

默认生成：

- `.agents/state/plans/plan_latest.md`

### 3. 基于真实代码回答问题
解释项目实现时，要求结合实际仓库内容，定位到具体文件、函数和行号区间，而不是只给出抽象描述。

### 4. 实现过程记录
进入代码修改后，同步记录修改内容、验证结果与调试过程。

默认使用：

- `.agents/state/logs/change_log.md`
- `.agents/state/debug_plans/debug_plan_*.md`

### 5. 版本沉淀与上下文接力
支持记录版本修订、压缩长对话上下文，并生成下一轮对话所需的接力文件。

默认使用：

- `.agents/state/revisions/revision_0.md`
- `.agents/state/revisions/revision_i.md`
- `.agents/state/context/context_append_only.md`
- `.agents/state/context/context_secondary_vN.md`
- `.agents/state/handoff/new_chat_bootstrap.md`

---

## 目录结构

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

### 文件说明

#### `SKILL.md`
Skill 的主定义文件，说明使用范围、约束规则、工作流和输出要求。

#### `AGENTS.example.md`
仓库级规则模板。复制到项目根目录并重命名为 `AGENTS.md` 后，可作为长期协作约束使用。

#### `agents/openai.yaml`
Skill 的展示信息与调用配置文件。

#### `references/`
存放计划、修订、上下文压缩和新对话接力的模板与协议文件。

---

## 项目状态目录

在项目中使用该 Skill 时，默认维护如下状态目录：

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

如果仓库中已经存在等价的状态文件或目录，可在不破坏原有组织方式的前提下复用。

---

## 安装

### 方式一：安装到项目目录

将整个 Skill 目录放入目标仓库：

```text
<repo-root>/.agents/skills/project-orchestrator/
```

安装后目录示例：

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

### 方式二：安装到用户目录

```text
$HOME/.agents/skills/project-orchestrator/
```

如需让某个仓库默认采用这套规则，可将 `AGENTS.example.md` 复制到项目根目录，并重命名为：

```text
AGENTS.md
```

---

## 如何调用

当前配置中：

```yaml
allow_implicit_invocation: false
```

因此建议显式调用该 Skill。

### 1. 先阅读项目，再生成计划

```text
使用 $project-orchestrator。
先完整阅读当前项目，生成 .agents/state/project_knowledge.md 和 .agents/state/project_structure.md；
然后针对需求写入 .agents/state/plans/plan_latest.md。
在我明确说“开始改代码”之前，不要修改源码。
```

### 2. 解释某个功能的实现

```text
使用 $project-orchestrator，解释这个项目中 XXX 功能的实现方式。
要求结合真实代码回答，并指出具体文件路径与当前行号区间。
```

### 3. 在现有计划上继续修订

```text
使用 $project-orchestrator。
重新阅读 .agents/state/plans/plan_latest.md、.agents/state/project_knowledge.md 和相关源码。
如果计划或代码中已经存在该能力，指出对应位置；如果不存在，则更新 plan_latest.md。
```

### 4. 开始执行代码修改

```text
使用 $project-orchestrator，按照当前 .agents/state/plans/plan_latest.md 开始改代码。
要求同步更新 change_log.md，并记录测试与调试结果。
```

### 5. 压缩当前上下文

```text
使用 $project-orchestrator，压缩当前上下文。
将本轮内容追加到 .agents/state/context/context_append_only.md。
```

### 6. 生成新对话接力文件

```text
使用 $project-orchestrator，生成 .agents/state/handoff/new_chat_bootstrap.md，
并给出下一轮对话可直接使用的启动提示。
```

---

## 典型使用场景

### 中大型仓库的持续维护
适用于需要长期迭代、反复修改同一套代码的项目。

### 先计划、后实现的研发流程
适用于功能新增、重构、Bug 修复、配置迁移等需要先确认方案再执行的任务。

### 需要可追溯说明的代码问答
适用于要求解释必须落到具体文件、函数和行号的位置说明场景。

### 长对话或多轮接力协作
适用于一个任务跨越多次对话、需要压缩上下文并保留阶段状态的工作方式。

---

## 工作流程概览

该 Skill 默认覆盖以下流程：

1. 阅读项目并整理结构与知识；
2. 为需求编写和修订计划；
3. 基于真实代码解释实现；
4. 在明确指令后执行代码修改；
5. 记录修改、测试和调试过程；
6. 沉淀版本修订信息；
7. 压缩上下文并生成新对话接力文件。

---

## 相关文件

- `codex_project_orchestrator_skill/README.md`
- `codex_project_orchestrator_skill/README_en.md`
- `codex_project_orchestrator_skill/SKILL.md`
- `codex_project_orchestrator_skill/AGENTS.example.md`
- `codex_project_orchestrator_skill/agents/openai.yaml`
- `codex_project_orchestrator_skill/references/`

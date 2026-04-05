[中文说明](README.zh-CN.md)

# codex-SKILL4dl-project

Codex skills for non-trivial deep learning project work. This repo packages a two-step workflow: clarify the real implementation target first, then turn that handoff into an execution-ready plan.

## Included Skills

- `dl-project-interviewer`: Interviews the user before implementing any non-trivial deep learning feature so the real research or engineering intent is clear before planning or coding.
- `dl-implementation-planner`: Turns a completed deep learning interview handoff into an implementation-ready plan with milestones, validation, and explicit assumptions.

## Install

Install these skills with Codex's built-in `skill-installer` instead of cloning and copying files by hand.

In Codex, ask:

```text
Use skill-installer to install `dl-project-interviewer` and `dl-implementation-planner`
from the GitHub repo `Pokerman8/codex-SKILL4dl-project`.
```

For a ready-to-copy installer prompt and the direct helper-script command, see [install.md](install.md).
Restart Codex after installation so the new skills are discovered.

## Quick Start

1. Use `dl-project-interviewer` first when the deep learning change is still underspecified.
2. Use `dl-implementation-planner` only after the target, constraints, and validation goal are clear.
3. Start coding only after the interview handoff and plan are both strong enough.

Example prompt for `dl-project-interviewer`:

```text
Use dl-project-interviewer to help me scope a new auxiliary loss for my video model before we change the repo.
```

Example prompt for `dl-implementation-planner`:

```text
Use dl-implementation-planner to turn this confirmed handoff into a milestone-based implementation plan.
```

## Optional Repo Workflow

If you want Codex to follow this sequence inside a specific deep learning repository, copy [AGENTS.md](/Users/johnny/Documents/codex-skills/codex-SKILL4dl-project/AGENTS.md) into that repo and adapt it as needed. The current workflow is:

1. Clarify the real implementation target with `dl-project-interviewer`.
2. Do not plan or code until the handoff covers objective, pipeline stage, data or supervision reality, I/O contract, training and inference semantics, validation target, and key constraints.
3. Use `dl-implementation-planner` to produce dependency-ordered milestones and validation steps.

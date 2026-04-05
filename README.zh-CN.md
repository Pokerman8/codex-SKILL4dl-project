[English README](README.md)

# codex-SKILL4dl-project

这是一个面向深度学习项目的 Codex skill 仓库。它提供一套两步工作流：先把真实实现目标问清楚，再把确认后的目标整理成可执行的实现计划。

## 包含的 Skills

- `dl-project-interviewer`：在实现任何非平凡深度学习功能前，先通过结构化访谈澄清真实的研究或工程目标，避免一上来就规划或写代码。
- `dl-implementation-planner`：把已经确认完成的深度学习需求交接内容整理成可实施的计划，包括里程碑、验证方式和显式假设。

## 安装

推荐直接使用 Codex 内置的 `skill-installer`，不用再手动 clone 和复制目录。

在 Codex 里发送：

```text
Use skill-installer to install `dl-project-interviewer` and `dl-implementation-planner`
from the GitHub repo `Pokerman8/codex-SKILL4dl-project`.
```

更完整的安装说明和直接脚本命令见 [install.md](install.md)。
安装完成后重启 Codex，让新 skill 被重新发现。

## 快速使用

1. 当你的深度学习改动需求还不够清晰时，先使用 `dl-project-interviewer`。
2. 只有在目标、约束和验证标准都明确后，再使用 `dl-implementation-planner`。
3. 等访谈交接和实现计划都足够扎实后，再进入实际编码。

`dl-project-interviewer` 的示例 prompt：

```text
Use dl-project-interviewer to help me scope a new auxiliary loss for my video model before we change the repo.
```

`dl-implementation-planner` 的示例 prompt：

```text
Use dl-implementation-planner to turn this confirmed handoff into a milestone-based implementation plan.
```

## 可选的仓库工作流

如果你希望 Codex 在某个具体深度学习仓库里遵循这套顺序，可以把 [AGENTS.md](/Users/johnny/Documents/codex-skills/codex-SKILL4dl-project/AGENTS.md) 复制到目标仓库根目录，并按需调整。当前工作流是：

1. 先用 `dl-project-interviewer` 澄清真实实现目标。
2. 在交接内容明确目标、影响的 pipeline 阶段、数据或监督现实、输入输出契约、训练和推理语义、验证目标以及关键约束之前，不要开始规划或编码。
3. 再用 `dl-implementation-planner` 生成按依赖顺序排列的里程碑和验证步骤。

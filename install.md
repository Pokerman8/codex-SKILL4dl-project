[README](README.md) | [中文说明](README.zh-CN.md)

# Install with `skill-installer`

This repository is designed to be installed with Codex's built-in `skill-installer`.

## Recommended: Ask Codex to install it

In Codex, send:

```text
Use skill-installer to install these skills from GitHub repo `Pokerman8/codex-SKILL4dl-project`:
- dl-project-interviewer
- dl-implementation-planner
```

If Codex asks for approval, allow the networked install step. Restart Codex after installation so the new skills are discovered.

## Direct helper script

If you prefer to run the built-in installer script yourself:

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Pokerman8/codex-SKILL4dl-project \
  --path dl-project-interviewer dl-implementation-planner
```

## Install a single skill

```bash
python3 "${CODEX_HOME:-$HOME/.codex}/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo Pokerman8/codex-SKILL4dl-project \
  --path dl-project-interviewer
```

Replace `dl-project-interviewer` with `dl-implementation-planner` if you only want the planner.

## Notes

- The installer places skills in `${CODEX_HOME:-~/.codex}/skills/`.
- The installer aborts if a skill with the same destination name already exists.
- This install flow downloads directly from GitHub, so network access is required.

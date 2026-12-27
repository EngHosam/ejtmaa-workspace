---
trigger: glob
globs: "**/.agents/rules/*.md, **/.agents/skills/**/SKILL.md, **/.agents/agents/*.md, **/AGENTS.md"
description: "Enforce Antigravity workspace rule, skill, and custom subagent locations and format compatibility under .agents/."
---

# Workspace Rules, Skills, and Agents Format

- Project rules must live directly under `.agents/rules/*.md` (flat one-level discovery) with valid YAML frontmatter:
  - `trigger`: one of `always_on`, `glob`, `model_decision`, or `manual` (exact `snake_case`).
  - `globs`: required when `trigger: glob`; one double-quoted comma-separated string with `**/` prefixes and expanded braces (no YAML lists).
  - `description`: required when `trigger: model_decision` and recommended on all rules.
  - Keep each rule file at or below 24,000 bytes (UTF-8 without BOM).
- Project skills must live in:
  - `.agents/skills/<skill-name>/SKILL.md`
- `name` in `SKILL.md` frontmatter must match the parent folder name exactly.
- `SKILL.md` must include:
  - `When to Use`
  - `Instructions`
- Keep `description` explicit about what the skill does and when to use it.
- Keep skill docs concise and reference project documents by path.
- Custom specialist subagents live in `.agents/agents/<agent-name>.md` with `name`, `description`, `subagent`, `mainAgent`, `model`, `tools`, and optional `skills`.
- If root `AGENTS.md` exists, keep it concise and non-duplicative; detailed task contracts belong in `.agents/skills/` or `.agents/rules/`.

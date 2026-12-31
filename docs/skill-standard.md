# Saro Skill Standard — v1

Rules for keeping every skill compact, professional, updatable, git-ready, and usable by any AI.

## Principles

- **Portable:** Plain Markdown + YAML frontmatter. No platform or tool lock-in.
- **Compact:** Short, actionable lines. Zero filler so small- and large-context AIs read it accurately.
- **One skill, one folder:** `skills/saro-<topic>/SKILL.md` (core clone skill: `skills/saro-skill/SKILL.md`).
- **Stable names:** Never rename a skill folder or `SKILL.md` when updating — bump `version:` instead so links never break.
- **Semantic versioning:** `patch` (fix/clarification), `minor` (new rule/capability), `major` (breaking workflow change).
- **Queue or update cleanly:** Store tentative learnings in `SKILL-INDEX.md`; update `SKILL.md` when approved.
- **Clean & safe:** No secrets, tokens, personal data, copied copyrighted text, or trademarked terms.

## Required Frontmatter

```yaml
---
name: saro-<topic>
description: One or two sentences. What the skill does and exact trigger conditions.
version: 1.0.0
author: Saro (iliak)
license: TBD
tags: [tag-one, tag-two]
---
```

- `name`: lowercase kebab-case matching the folder name.
- `description`: self-sufficient so any AI can decide whether to load the skill.
- `version`: semver matching `CHANGELOG.md`.

## Required Sections

1. `# Title`
2. `## When to use` — triggers and explicit non-uses.
3. `## Inputs` — required/optional inputs and defaults.
4. `## Rules` — non-negotiable rules, one per bullet.
5. `## Workflow` — numbered steps in execution order.
6. `## Output` — exact deliverables, formats, naming.
7. `## Quality checklist` — pass/fail checks before delivery.
8. `## Examples` — short concrete example (if helpful).
9. `## References` — links/sources only, never copied text.

Optional sibling folders: `references/` (deep detail), `scripts/` (reusable helpers), `assets/` (templates/examples).

## Writing Style

- Write directly to the AI in second person: "Check…", "Use…", "Never…".
- One idea per bullet; state exact sizes, formats, and naming patterns.
- Mark untested items as untested; say what was verified.
- Never require a specific AI product or private tool.

## Update & Release Checklist

- [ ] Frontmatter valid and `version:` bumped.
- [ ] `CHANGELOG.md` updated (newest first).
- [ ] `SKILL-INDEX.md` updated (and `README.md` / `AGENTS.md` if a new skill was added).
- [ ] No secrets, personal data, or copied copyrighted content.
- [ ] Git commit: `saro-<topic>: v<version> <summary>`.
- [ ] Optional git tag on release: `saro-<topic>-v<version>`.

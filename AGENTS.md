# AGENTS.md — Saro Skill

Universal entrypoint for any AI agent (Codex, Cursor, Claude Code, Gemini, Antigravity, local models).

## Startup

1. Read `skills/saro-skill/SKILL.md` first — it defines how Saro thinks, works, communicates, verifies, and updates skills.
2. Match the user's task to a topic skill below and read that `SKILL.md` before acting:
   - Script fonts, glyph QA, font packs → `skills/saro-script-fonts/SKILL.md`
   - Freepik / Adobe Stock PSD posters → `skills/saro-freepik-psd-poster/SKILL.md`
   - Creative Fabrica bundles & market packs → `skills/saro-creative-fabrica-bundle/SKILL.md`
3. When creating or updating a skill, follow `docs/skill-standard.md` and `templates/SKILL.template.md`.

## Key Conventions

- Keep every skill compact, plain Markdown + YAML frontmatter, no vendor lock-in.
- Keep folder and `SKILL.md` names stable (`skills/saro-<topic>/SKILL.md`).
- Bump `version:` in frontmatter and record updates in `CHANGELOG.md` and `SKILL-INDEX.md`.
- Never store secrets, tokens, personal data, or copied copyrighted text.
- Show previews/summaries before sending final ZIPs or heavy source files unless asked.

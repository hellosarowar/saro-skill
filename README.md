# Saro Skill

Compact, portable, git-ready personal AI skill system by **Saro (iliak)**.

Plain Markdown + YAML frontmatter — zero vendor lock-in. Any AI (ChatGPT, Gemini, Claude, Codex, Cursor, Antigravity, local models) can read and use these skills immediately.

## Quick Start (Any AI)

1. Give the AI [`skills/saro-skill/SKILL.md`](skills/saro-skill/SKILL.md) (or point it at [`AGENTS.md`](AGENTS.md) if the tool auto-loads it).
2. Add the matching topic skill from `skills/` when working on a specific workflow.
3. Ask for the task. Saro's thinking style, rules, workflow, and QA checklist apply automatically.

## Based on Saro's Life & Profession

**Saro Skill** is built from Saro's real-life workflow, standards, and profession as a **digital product creator, graphic designer, and marketplace seller**. Every rule comes from hands-on creative production — researching demand, designing original non-copyrighted assets, organizing editable deliverables, checking quality, and packaging products for marketplaces.

The goal is simple: turn lived working experience into a compact, living skill system that lets *any* AI think, decide, and execute the way Saro does — while staying clean, updatable, and safe to share on git.

## Who Can Use This Skill

Anyone can use `saro-skill` directly as a working standard or fork it and swap in their own topic skills:

- **Graphic & Brand Designers** — structured layer organization, editable source files, and balanced visual hierarchy.
- **Stock Marketplace Contributors** (Freepik, Adobe Stock, etc.) — research-first workflow, Smart Object templates, clean upload packs, and SEO metadata CSVs.
- **Font Designers & Typographers** — original glyph creation, character/coverage QA, multi-preview presentation, and separate font-pack delivery.
- **Print-on-Demand & Digital Bundle Sellers** (Creative Fabrica, Etsy, etc.) — multi-format exports (SVG/PNG/JPG/PDF/EPS/DXF), layered previews, serial-numbered packs, and listing kits.
- **Social Media Designers & Content Creators** — reusable preview templates, consistent branding placeholders, and preview-first client review.
- **Freelancers & Solopreneurs** — repeatable QA checklists, clean versioning, buyer-ready deliverables, and less rework.
- **AI Workflow Builders & Knowledge Workers** — a portable, vendor-neutral blueprint for cloning personal thinking and work habits into any AI.
- **Developers, Writers, Marketers, Consultants & Other Professionals** — copy [`skills/saro-skill/SKILL.md`](skills/saro-skill/SKILL.md) and [`templates/SKILL.template.md`](templates/SKILL.template.md) to replace the creative topic skills with your own profession's rules.

## Skills

| Skill | Version | Purpose |
|---|---|---|
| [`saro-skill`](skills/saro-skill/SKILL.md) | `1.0.0` | **Core personal clone:** how Saro thinks, decides, communicates, verifies, and updates skills |
| [`saro-script-fonts`](skills/saro-script-fonts/SKILL.md) | `1.1.0` | Original script fonts, glyph QA, previews, separate font packs + SEO CSV |
| [`saro-freepik-psd-poster`](skills/saro-freepik-psd-poster/SKILL.md) | `1.1.0` | Freepik / Adobe Stock PSD posters, numbered layers, Smart Object, preview template, CSVs |
| [`saro-creative-fabrica-bundle`](skills/saro-creative-fabrica-bundle/SKILL.md) | `1.1.0` | Creative Fabrica bundles, 6 source formats, layered previews, serial-numbered market packs |

## Structure

```text
saro-skill/
  AGENTS.md                        universal AI entrypoint
  README.md                        overview & quick start
  CHANGELOG.md                     version history (newest first)
  SKILL-INDEX.md                   index, routing table & learning queue
  docs/
    skill-standard.md              how every skill is written & updated
  templates/
    SKILL.template.md              blank template for new skills
  skills/
    saro-skill/SKILL.md            core personal clone skill
    saro-<topic>/SKILL.md          one compact folder per topic skill
```

## Updating Skills

- Keep folder and `SKILL.md` names stable so links and AI configs never break.
- Add new learnings to [`SKILL-INDEX.md`](SKILL-INDEX.md) (queue) or update the relevant `SKILL.md` directly.
- Bump `version:` in YAML frontmatter (`patch` fix, `minor` addition, `major` breaking change).
- Log the change in [`CHANGELOG.md`](CHANGELOG.md) and commit: `saro-<topic>: v<version> <summary>`.
- Full rules: [`docs/skill-standard.md`](docs/skill-standard.md).

## License

TBD (MIT or CC0 recommended before publishing publicly). Default copyright applies until a license file is added.

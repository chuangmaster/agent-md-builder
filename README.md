# agent-md-builder

> A GitHub Copilot Skill that generates best-practice `AGENTS.md` files based on your project's current state.

---

## Overview

`agent-md-builder` analyzes your project structure and produces a complete, actionable `AGENTS.md` — the open-format standard for giving AI Coding Agents clear instructions, boundaries, and context.

It also generates companion files (`CLAUDE.md`, `GEMINI.md`) when they don't exist, ensuring all major AI tools read from a single source of truth.

**Trigger examples:**
- "Help me create an AGENTS.md for this project"
- "Generate an AGENTS.md following best practices"
- "Set up Copilot Coding Agent boundaries"
- "Create CLAUDE.md and GEMINI.md"

---

## File Structure

```
agent-md-builder/
├── README.md              ← This file
├── SKILL.md               ← Skill definition (English, used by GenAI)
├── SKILL.zh-TW.md         ← Traditional Chinese reference for human readers
└── templates/
    ├── AGENTS.md          ← AGENTS.md output template
    ├── CLAUDE.md          ← CLAUDE.md companion template
    └── GEMINI.md          ← GEMINI.md companion template
```

---

## What It Generates

| File | Location | Purpose |
|------|----------|---------|
| `AGENTS.md` | Project root | Primary AI Agent instruction file |
| `CLAUDE.md` | Project root | Claude reference → delegates to AGENTS.md |
| `GEMINI.md` | Project root | Gemini reference → delegates to AGENTS.md |
| `.github/agents/*.md` | `.github/agents/` | Optional Copilot Custom Agent persona files |

---

## Key Principles

- **Reference-first, no-duplication** — if a config file already covers a topic (e.g. `.github/copilot-instructions.md`), AGENTS.md only adds a reference link
- **Six core areas** — Commands, Testing, Project Structure, Code Style, Git Workflow, Boundaries
- **Three-tier boundaries** — Always / Ask first / Never
- **Specific over vague** — real commands and code examples, not prose

---

## Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.2.0 | 2026-05-11 | Add `README.md`; extract templates to `templates/`; convert `SKILL.md` to English; add `SKILL.zh-TW.md` |
| 1.1.0 | 2026-05-11 | Extract output templates to `templates/` directory |
| 1.0.0 | 2026-05-11 | Initial release |

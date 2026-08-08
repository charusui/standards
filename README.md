# 📐 standards

How I build, work with AI, and keep projects from rotting.

This repo is the single source of truth for how I work across every project. Any repo I start
references these docs instead of carrying its own copy. Two copies of a rule drift, and then both
are suspect.

## What this is

A two-layer system:

1. **The standards** (this repo) — the full playbook for building with AI, the session lifecycle,
   the audit runbook, the memory format. The deep docs an AI fetches when the task needs them.
2. **The starter kit** (`starter/`) — a thin set of files you copy into every new project. The
   front door an AI reads first, linking back here for depth.

The idea is simple: each project gets a short `AGENTS.md` with the five rules that must never break
and a link to these standards for the rest. Fix a rule once here, every project inherits it.

## How to start a new project

1. Copy the contents of `starter/` into your new project root:
   ```bash
   cp -r starter/* starter/.gitignore /path/to/new-project/
   ```
2. Open `AGENTS.md` in the new project and fill in every `<...>` placeholder:
   - `<PROJECT NAME>` — the name of the project
   - `<What this project is...>` — one paragraph
   - `<commands>` — how to run, test, and build
3. That's it. Any AI agent opening the project reads `AGENTS.md` first, picks up your five
   non-negotiables, and knows where to find the full playbook.

### When to add more files

As a project matures, promote files from templates here into the project:

| When this happens... | Add this to the project |
|---|---|
| You make a real decision or learn something non-obvious | Start a `MEMORY.md` (copy from [MEMORY-TEMPLATE.md](MEMORY-TEMPLATE.md)) |
| The project has its own rules worth checking | Start an `AUDIT.md` (copy from [AUDIT.md](AUDIT.md) and customize the checks) |
| The project has subsystems with their own conventions | Add per-directory `AGENTS.md` files with local rules |
| Docs grow past a couple of root files | Group them under `docs/` |

## File map

| File | What it does |
|---|---|
| [AI-DEVELOPMENT.md](AI-DEVELOPMENT.md) | The full playbook: working relationship, all 9 standards, pitfalls table, problem-solving loop, quick checklist |
| [SESSION-LOOP.md](SESSION-LOOP.md) | Session lifecycle: orient → build → verify → record → handoff. Memory discipline. |
| [AUDIT.md](AUDIT.md) | Audit runbook template: universal checks + project-specific placeholders |
| [MEMORY-TEMPLATE.md](MEMORY-TEMPLATE.md) | Memory format: one fact per entry, structured types, index for scanning |
| [starter/](starter/) | The thin kit to copy into every new project |
| [starter/AGENTS.md](starter/AGENTS.md) | Front-door template with 5 non-negotiables, sync table, reading order |
| [starter/.gitignore](starter/.gitignore) | Comprehensive multi-language .gitignore |
| [starter/README.md](starter/README.md) | Instructions for using the starter kit |

## How it fits together

```
AI-DEVELOPMENT.md          ← the standards (what good work is)
        ↕
SESSION-LOOP.md            ← the mechanics (how a session moves through it)
        ↕
AUDIT.md                   ← the check (does the repo still obey its own rules)
        ↕
MEMORY-TEMPLATE.md         ← the memory (so the next session doesn't relitigate)
```

The standards own *what* is expected. The session loop owns *how* a session runs against those
standards. The audit checks that the standards held. Memory records what was learned so the next
session inherits it instead of starting from zero.

## Credits

This system is heavily inspired by Tjakoen's published standards,
particularly the idea that AI is a multiplier, not an addend — and ten times zero is still
zero, so make sure you're not zero first. The architecture (thin front-door AGENTS.md,
referenced standards, sync tables, audit runbooks, memory discipline) comes from his work.
Adapted here for my own context and learning journey.

Additional influences:
- *Beyond Vibe Coding* by Addy Osmani — loop engineering and the 70% problem
- *Learning AI-Native Software Engineering* by Alfonso Graziano — context engineering and verification gates
- *GitHub Spec Kit* — spec-driven development

---

*Living document. When how this works changes, update it — the same rule it asks of everything else.*

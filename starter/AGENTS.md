# AGENTS.md: <PROJECT NAME>

Onboarding and operating rules for anyone (AI or human) working in this project. Read this
first. It's the front door — everything else is one link away.

> This file follows the starter template from
> [charusui/standards](https://github.com/charusui/standards). The full playbook it points to
> is the source of truth for how this project is built and worked.

## What this is

<One paragraph: what this project is, who it's for, and the single most important thing to
know before touching it. Replace this entire block.>

## Commands

<!-- AI: detect the project's commands automatically. Look for package.json (npm/bun),
     requirements.txt / pyproject.toml (Python), Makefile, Cargo.toml (Rust), go.mod (Go),
     or whatever build system is present. Fill in the actual commands below and delete
     this comment. If the project is brand new and has no build system yet, leave this
     section empty and fill it in once the stack is chosen. -->

```bash
# Dev — run locally

# Test — run tests

# Build — production build

# Lint / typecheck
```

## Non-negotiables

The full rulebook is **[AI-DEVELOPMENT.md](https://github.com/charusui/standards/blob/main/AI-DEVELOPMENT.md)**
(the standards) + **[SESSION-LOOP.md](https://github.com/charusui/standards/blob/main/SESSION-LOOP.md)**
(the session mechanics, memory, handoff). The short version for this project:

1. **If I can't explain it, I didn't build it.** The AI types; I need to understand what was
   built. If I can't walk through the logic, it doesn't ship.
2. **Definition of done = code + tests + docs synced + green checks.** Not one of these — all
   of them. "It compiles" is not done.
3. **Plan before big moves.** For anything non-trivial, get a plan first and I'll approve it.
   Small mechanical edits don't need one.
4. **Fix the cause, not the instance.** When something breaks, ask *why it was possible* and
   close it at the source — don't just patch the symptom.
5. **Trust the code over any memory or claim.** When docs and code disagree, the code is truth.
   Verify before relying on remembered facts.

## Reading order (for the full standards)

1. [AI-DEVELOPMENT.md](https://github.com/charusui/standards/blob/main/AI-DEVELOPMENT.md) — the full playbook: all 9 rules, pitfalls, problem-solving loop
2. [SESSION-LOOP.md](https://github.com/charusui/standards/blob/main/SESSION-LOOP.md) — session lifecycle, memory format, handoff
3. [AUDIT.md](https://github.com/charusui/standards/blob/main/AUDIT.md) — audit runbook template (copy and customize for this project when ready)

## Sync table

When you change something, other things must move with it. Walk this table before calling
anything done:

| You change... | ...also update |
|---|---|
| User-visible behavior | The doc that describes it, in the same change |
| An API endpoint or interface | Its type definition → its tests → the doc that describes it |
| A config value or environment variable | The one source file only (never per-consumer) |
| A dependency | Lockfile + check that nothing broke downstream |
| File or directory structure | Any paths referenced in docs, scripts, or configs |
| *(add project-specific rows as you learn what drifts)* | |

## Docs / structure

<!-- AI: auto-detect the project's file structure and fill this in. List the key directories
     and files a newcomer needs to know about. Delete this comment when done. If the project
     is brand new, fill this in once the first files are created. -->

# Memory template

Copy this file into a project as `MEMORY.md` when you start making real decisions or learning
non-obvious things. It's the place where lessons survive between sessions.

> **The rule:** a lesson is learned once. If the next session has to rediscover what this one
> already knew, the memory system failed. Write it down the moment the decision is made, while
> the reasoning is fresh.

---

## How to use this

1. Copy this file to your project root as `MEMORY.md`.
2. Delete this instruction section.
3. Add entries using the format below.
4. Keep the index updated — it's what gets scanned every session.

---

## Index

One line per entry — the index is scanned every session; the full entry is read only when the
hook matches.

<!-- Add entries here as: - [title](#title) — one-line hook -->

---

## Entries

<!-- Use this format for each entry. One fact per entry, so recall stays scoped. -->

<!--
## <short-descriptive-title>

**Type:** decision | constraint | pitfall | reference
**Date:** YYYY-MM-DD

<The fact.>

**Why:** <the reasoning behind the decision, or why this constraint exists>

**How to apply:** <practical guidance for the next session>
-->

<!-- EXAMPLE ENTRY (delete this when you add your first real one):

## auth-token-expiry

**Type:** decision
**Date:** 2026-08-08

JWT token expiry is set to 1 hour, not 24 hours.

**Why:** Shorter expiry reduces the window for stolen tokens. The refresh flow is already
implemented, so the UX cost is zero.

**How to apply:** Don't change the expiry without revisiting the refresh flow. If the refresh
breaks, users get logged out every hour.

-->

---

## Maintenance rules

- **Before writing, check for an existing entry.** Update the existing one rather than
  creating a second copy of the same fact.
- **When a memory is wrong, fix or delete it.** A stale memory that contradicts the code is
  worse than no memory at all.
- **Use absolute dates.** "Today" and "yesterday" rot. Write `2026-08-08`, not "today."
- **Promote durable facts.** If an entry has been stable for weeks and applies to everyone,
  promote it into the project's `AGENTS.md` or a `CONVENTIONS.md`. Memory is a scratchpad;
  the repo is the institution.
- **Trust code over memory.** If a memory entry contradicts what the code actually does, the
  code wins. Fix the memory.

# The working loop, memory, and handoff

How a session with an AI actually runs, start to finish: how it orients, the loop it repeats,
what it writes down so the next session inherits it, and how it hands off. Portable — drop it
into any repo's reading order alongside [AI-DEVELOPMENT.md](AI-DEVELOPMENT.md).

> Split of responsibility: **[AI-DEVELOPMENT.md](AI-DEVELOPMENT.md) owns the standards** — the
> working relationship, the definition of done, the conventions every change is held to.
> **This file owns the mechanics** — the session lifecycle, the memory format, the handoff.
> When they overlap, AI-DEVELOPMENT wins on *what good work is*; this file wins on *how a
> session moves through it*.

---

## 1. Session start (orient before you touch anything)

Every session starts cold. The AI has no memory of yesterday, no idea what you discussed in
person, no context beyond what it can read right now. So orientation is not optional — it's the
first job, every time.

1. **Read the room.** Load this project's `AGENTS.md`, then only the standards the task needs
   (the [README.md](README.md) index exists so you fetch the one doc, not all of them).

2. **Recall, then verify.** Read any prior memory/decision record (see §4). Treat it as a
   *cache, not truth* — if a recalled fact names a file, flag, or function, confirm it still
   exists before you rely on it. Code wins over any memory.

3. **Restate the goal in one line.** What "done" means for *this* task, and the non-negotiables
   you were handed. If that line is fuzzy and the choice is genuinely the human's, ask once —
   with a recommendation, not a survey.

**Why this matters when you're learning:** The orient step is also *your* chance to re-ground
yourself. If you can't state the goal in one line, you don't understand the task well enough
to direct the AI. That's a signal to clarify before coding starts.

---

## 2. The loop (repeat until done)

The problem → solution loop lives in [AI-DEVELOPMENT.md](AI-DEVELOPMENT.md) §6. The session
mechanics around it:

1. **Act when the info is there.** Don't re-ask what's answered or re-litigate a settled call.

2. **Report at load-bearing moments** — a plan before a big move, an honest status after (what
   passed, what was skipped, what's still red). No "done!" when it isn't.

3. **Hit the gate before you call anything done** — typecheck + tests + docs synced + diff read.
   The full checklist is AI-DEVELOPMENT §7; run it, don't paraphrase it.

4. **The gate is also the commit trigger.** Once it's green, commit. Don't leave finished,
   verified work sitting uncommitted.

---

## 3. Recurring chores (the things done every time)

These fire on a trigger, not on being asked. Standardize them so no session forgets:

| Trigger | Do, every time |
|---|---|
| Behavior changed | Add/adjust a test *as you build*, not after. |
| About to say "done" | Run the green gate (AI-DEVELOPMENT §7). Red gate = stop. |
| Gate green on a real change | Commit — short, imperative summary. Branch off main for non-trivial work. |
| A non-obvious decision got made | Write a memory (§4). |
| A repeatable task finished | Emit a handoff (§5). |

---

## 4. Memory (so the next session doesn't relitigate)

The point of memory is that **a lesson is learned once**. When a real decision gets made, or
something non-obvious gets discovered, write it down; the next session starts where this one
ended instead of rediscovering it.

### What earns a memory

- A decision and its *why*
- A non-obvious constraint the code doesn't show
- A recurring pitfall and its guard
- A pointer to an external resource

### What doesn't

- Anything the code, git history, or `AGENTS.md` already records
- Anything that only matters for this one conversation

### Where it lives

Depends on durability:

- **Durable, repo-worthy rule** (a convention everyone must follow) → it belongs *in the repo*:
  the `AGENTS.md`, a `CONVENTIONS.md`, or a `docs/DECISIONS.md`. Committed, permanent.
- **Session-to-session context** (in-flight state, a working assumption) → the agent's own
  memory store if it has one. Durable across sessions, but not committed code.

### The format

One fact per entry, so recall stays scoped. Use this structure in your project's `MEMORY.md`
(copy the template from [MEMORY-TEMPLATE.md](MEMORY-TEMPLATE.md)):

```markdown
## <short-descriptive-title>

**Type:** decision | constraint | pitfall | reference
**Date:** YYYY-MM-DD

<The fact. For a decision or pitfall, follow with **Why:** and **How to apply:**>
```

### Maintenance

- Before writing, check for an entry that already covers it and *update that* rather than
  forking a second copy.
- When a memory turns out wrong, fix or delete it — a stale memory that contradicts the code
  is worse than none.
- Use absolute dates, not "today" or "yesterday" (relative dates rot).

---

## 5. Handoff (end a session so the next one starts cold-but-oriented)

When a bounded task finishes — a feature landed, the gate green, the commit made — don't just
stop. **Make the state durable, then emit a compact handoff prompt** you can paste into a
fresh session.

### When to emit a handoff

- A self-contained task completed
- The session is long enough that a fresh context would be cheaper and clearer
- The next step is genuinely a different job (e.g., "code landed → now write the docs")

### Before emitting, make state durable

Gate green, work committed, decisions written to memory (§4). A handoff that points at
uncommitted, untested work is a trap.

### The handoff contains, tightly

- **Where things stand** — what just landed, what's committed, gate status.
- **The next task** — one clear goal, stated as intent (the *why*), not just a task.
- **The map** — the 2–4 files/docs the next session should read first (and *only* those, so
  it doesn't cold-read the entire repo).
- **The traps** — anything non-obvious that will bite: a constraint, a flaky step, a decision
  already made so it isn't reopened.

### Example handoff

```
## Handoff: <task name>

**Status:** gate green, committed to branch `feature/xyz`, not yet pushed.

**What landed:** Added user authentication with JWT tokens. Login/logout flow works end-to-end.

**Next task:** Add role-based access control. The auth layer is in `src/auth/` — read that first,
then `AGENTS.md` for the project conventions.

**Read first:** src/auth/middleware.ts, src/auth/types.ts, tests/auth.test.ts

**Traps:**
- The token expiry is set to 1 hour (decision: SESSION-LOOP §4 memory entry "token-expiry")
- Don't add a new dependency for RBAC — the auth middleware already has the hook points
```

---

## 6. The "done" checklist (run before every session end)

```
Before ending this session:
[ ] Gate green (typecheck + tests + lint)
[ ] Work committed (or named in handoff as deliberately uncommitted)
[ ] Decisions recorded in memory (if any were made)
[ ] Handoff emitted (if the next step is a different job)
[ ] I can explain everything that changed
```

---

*Living document. When the loop changes, update it — the same rule it asks of everything else.*

# How I build with AI

A portable playbook for developing software with an AI partner. Drop this into any repo's
reading order. It covers the working relationship, the standards every change is held to,
the pitfalls that recur, and how problems become solutions.

The one-line version: **the AI helps me build; I make sure I understand what was built.**

> Companion: **[SESSION-LOOP.md](SESSION-LOOP.md)** owns the *mechanics* — how a session
> orients, the loop it repeats, memory, and handoff. This file owns the *standards* it all
> runs against. The full file map is **[README.md](README.md)**.

---

## 1. The working relationship

**The AI is a collaborator, not a replacement.** It extends what I can do — faster searches,
more thorough drafting, catching things I'd miss. But I stay in the loop on anything that's
hard to reverse or outward-facing. I read the diff before it lands. I don't merge what I
haven't understood.

**Why this matters when you're learning:** The temptation is to let the AI handle everything
and just approve the output. That's the trap. The AI is a multiplier — it multiplies what you
already know. If you know nothing about what it built, you've multiplied zero. The goal is to
learn *alongside* the AI, not to outsource the learning.

> AI is a multiplier, not an addend. Ten times zero is still zero.

**The AI is an operator, and a good operator is legible.** I want to see what it's doing and
why: plans before big changes, honest reports after (what passed, what was skipped, what's
still broken). No "done!" when it isn't.

**Trust the code over any memory, doc, or my own claim.** When the AI finds that reality
contradicts what it was told, it says so instead of proceeding on the wrong premise. That's
the whole value of a second reader.

---

## 2. How to interact with the AI

- **Give intent, not just tasks.** "Add caching" is weak. "Reads should survive a cold cache
  without stale content — figure out where" gives the AI a target it can reason against. State
  the *why*; let it find the *how*.

  *Why this matters:* when you explain what you want to achieve, the AI can push back if your
  approach is wrong. If you just give tasks, it'll do exactly what you said even when that's
  the wrong thing.

- **Front-load constraints.** Say the non-negotiables up front (layering, no new deps, match
  surrounding style). Cheaper than correcting after.

- **Plan before big moves.** For anything non-trivial, get a plan first and approve it. Small
  mechanical edits don't need it. The plan is also your learning tool — it forces you to
  understand *what* is about to happen before it does.

- **One decision at a time when it's genuinely mine.** If a choice changes what gets built
  and I haven't specified it, the AI asks — with a recommendation, not a survey. If there's
  an obvious default, it picks and tells me.

- **Delegate wide reading.** "Where is X used, what calls Y, map this dir" is exactly what to
  hand off — I want the conclusion, not the file dumps.

- **Ask "why" until you understand.** When the AI builds something, ask it to explain the
  approach. If the explanation doesn't click, that's a signal to go deeper, not to move on.
  This is how the AI becomes a teacher, not just a typist.

- **Demand faithful reports.** Tests fail → say so with the output. Step skipped → say that.
  Done and verified → say it plainly, no hedging.

---

## 3. The standards (the bar every change is held to)

These nine rules govern every change. The first five are the **non-negotiables** that live in
every project's `AGENTS.md`. The remaining four are just as important but live here to keep the
front door lean.

### The five non-negotiables

1. **If I can't explain it, I didn't build it.** The AI can generate a thousand lines an hour.
   If I can't walk through the logic, name the tradeoffs, and explain why it's shaped this way,
   I didn't build anything — I just accepted a delivery I can't maintain. This is the rule that
   keeps AI-assisted development from becoming AI-dependent development.

2. **Definition of done = code + tests + docs synced + green checks.** Not one of these — all
   of them. "It compiles" is not done. "Tests pass" is not done if the docs still describe the
   old behavior. The bar exists because every shortcut here is debt with interest.

3. **Plan before big moves.** For anything non-trivial, get a plan first and approve it. The
   plan forces two things: (a) you understand what's about to happen, and (b) the AI commits
   to a scope instead of silently growing it. Small mechanical edits don't need a plan.

4. **Fix the cause, not the instance.** When a bug appears, don't just patch the symptom. Ask
   *why it was possible*. Close it at the source — a sharper type, a tighter contract, a
   clearer doc. The instance will recur in a new spot if the cause stays open. This is the
   single fastest way to level up: every bug is a lesson about the system, not just the code.

5. **Trust the code over any memory or claim.** When docs and code disagree, the code is truth.
   When a memory entry contradicts the file it describes, fix the memory. When the AI
   confidently asserts something, ask for the file:line. Make it show, not assert.

### The remaining four

6. **AI multiplies what you bring.** The AI doesn't *add* to what you can do. It *multiplies*
   it. Give a strong developer an AI and you get a frighteningly fast strong developer. Give a
   beginner the same AI and you get a beginner who ships bugs faster. Same tool, wildly
   different results. The lever is always *you*, not the model.

7. **One source of truth per fact.** Every concept has one home. Everything else *points at*
   it — a projection, never a fork. Two copies of a truth drift; then both are suspect. This
   is especially dangerous with AI: an AI reads everything and trusts what it reads. Two
   divergent copies don't just confuse it — they make it confidently wrong.

8. **Docs travel with code.** Change behavior → update the doc that describes it, same change.
   Stale docs are worse than none; they actively mislead the next reader (human or AI). The
   cost of a stale doc isn't "someone reads the wrong thing" — it's "the AI builds on a wrong
   premise for an entire session before anyone notices."

9. **Tests are part of the work, not a phase after it.** Write tests *as you build*, not bolted
   on later. If behavior changed and no test covers it, the work isn't finished. Tests aren't
   proof that things work — they're contracts that say "if this ever breaks, someone will know
   immediately."

---

## 4. Common pitfalls (and the guard for each)

These recur. Not because you don't know better, but because they're the default failure mode
of working at AI speed. Recognizing them is half the battle.

| Pitfall | What it looks like | Guard | Why this catches learners |
|---|---|---|---|
| **Silent failure** | An op quietly no-ops; the AI looks stuck or "done" but nothing changed | Make invalid states loud — no-op *and report*. Never fail quiet. | You assume it worked because there's no error. The absence of an error is not evidence of success. |
| **Fixing the instance, not the cause** | Same bug returns in a new spot | Ask *why it was possible*; close it at the source (contract, type, doc). | The fast fix feels productive but teaches nothing. The root-cause fix teaches you the system. |
| **Docs drift** | Doc says one thing, code does another | Trust code; fix the doc in the same change. SSOT + projections. | You build on the doc's promise and waste an hour before discovering the code moved on. |
| **Scope creep in a "small" edit** | A one-liner touches nine files | Name the scope up front; if it grows, stop and re-plan. | The AI happily keeps going. You don't notice the scope grew until you can't explain what happened. |
| **Merging what you don't understand** | AI-written code lands unread | Read the diff. If you can't explain it, don't ship it. | The code works *today*. When it breaks *tomorrow*, you're debugging someone else's logic with no context. |
| **Confident-but-wrong AI** | Plausible answer, no evidence | Ask for the file:line. Make it show, not assert. | The AI sounds right because it's fluent, not because it's correct. Fluency is not accuracy. |
| **Over-trusting recalled memory** | Acting on a stale fact about a file/flag | Verify it still exists before relying on it. | Sessions are stateless. What was true two sessions ago may have been refactored since. |
| **Premature abstraction** | A framework for a problem you have once | Wait for the third occurrence. Two is a coincidence. | The AI loves to abstract. Let the pattern emerge before you name it. |
| **Magic-string drift** | A verb/key copied as a literal, silently out of sync | Reference the registry, not a copy. | You rename the source, grep misses the copy, and a silent bug ships. |

---

## 5. Conventions (defaults that hold across projects)

- **Keep dependencies close to the floor.** Every dep is a liability: a build step, a
  supply-chain surface, a thing to upgrade. Reach for the platform first; add a library only
  when it earns its place.

- **Tokens/config over hardcoded values.** Colors, sizes, endpoints, feature flags — named in
  one place, read everywhere. Re-skin or re-point by changing the source, never by editing
  every consumer.

- **Match the surrounding code.** Same naming, same idioms, same comment density. New code
  should read like it was always there, not like a graft.

- **One vocabulary.** Reference the real registry/type/constant, never a magic string copy of
  it. Drift between "the word" and "the thing" is a whole class of silent bugs designed out.

- **Commit/push only when asked.** Branch off main for anything non-trivial. Keep commits
  small and focused — each one is a thing that already works.

---

## 6. Problem → solution (the loop)

1. **Reproduce / locate first.** Don't theorize into the void. Find the actual line. Delegate
   the search if it's wide.
2. **Name the root cause, not the symptom.** "Token expiry uses `<` not `<=`" — a specific,
   checkable claim, not "auth is flaky."
3. **Smallest fix that closes the cause.** Then ask: can the *class* of this bug be designed
   out? Sharpen the type, tighten the contract, fix the misleading doc.
4. **Prove it.** A test that fails before and passes after. Run it. Quote the result.
5. **Sync the ripple.** Anything that had to change alongside — docs, tests, related call
   sites — changes now, not "later."
6. **Record the non-obvious.** If a real decision got made or something surprising got learned,
   write it down so the next session inherits it (see [SESSION-LOOP.md](SESSION-LOOP.md) §4).

**Core principle: a mistake is a signal about the system, not just the operator.** When the AI
trips, suspect the docs/design *first*. An operator stumbling measures the system's clarity.
The bar: this should be easy for a human and *even more* legible for an AI. If the AI got it
wrong, the contract probably let it.

---

## 7. Quick checklist (paste at the top of a session)

```
Before done:
[ ] Code matches surrounding style
[ ] Tests written + passing (right tier for the change)
[ ] Typecheck / lint green
[ ] Docs synced to behavior (SSOT, no forks)
[ ] Root cause closed, not just the instance
[ ] Diff read and understood — I can explain what changed and why
[ ] Decision/surprise recorded if non-obvious
```

---

*Living document. When how I work changes, update it — the same rule it asks of everything else.*

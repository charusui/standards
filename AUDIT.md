# Audit runbook

A repeatable procedure to check that a project still obeys its own rules. Every check is a
command plus a pass bar, so any AI or human can run it identically every time.

> The canon defines "aligned"; the audit only references it. This runbook points at
> [AGENTS.md](starter/AGENTS.md) and [AI-DEVELOPMENT.md](AI-DEVELOPMENT.md) — it never restates them.
> If a check and a canon doc disagree, the canon wins and the audit gets fixed.

**When to run:** before a commit, after a big change, and periodically as a full pass with
your strongest model. Fix findings in the same session. Commit the report — it doubles as a
dated snapshot of the repo's health.

---

## How to use this template

1. Copy this file into your project when it's mature enough to need its own checks.
2. Keep the universal checks as-is.
3. Fill in the project-specific checks (the `<placeholder>` sections).
4. Run the checks. Record findings using the template at the bottom.

---

## Universal checks (work in any project)

### 1. No hardcoded secrets or credentials

```bash
# expect zero hits
grep -rnE "(password|secret|api_key|token)\s*[:=]" . --include="*.ts" --include="*.js" --include="*.py" --include="*.env" | grep -v node_modules | grep -v ".example"
```

**Pass bar:** zero hits. Any match is a finding.

### 2. Docs in sync with behavior

Manual check: for each doc that describes behavior (README, API docs, inline comments),
confirm the described behavior matches the actual code.

**Pass bar:** no doc describes behavior the code no longer implements, and no behavior exists
that the docs don't mention.

### 3. No dead or unreachable code

```bash
# look for exported functions/classes with zero imports — expect manual review
# (language-specific; adjust the pattern for your stack)
```

**Pass bar:** every exported symbol is imported somewhere, or explicitly marked as a public API
entry point.

### 4. Tests cover changed behavior

```bash
# list files changed in the last N commits that have no corresponding test change
# adapt this for your test file convention (*.test.ts, *_test.py, etc.)
```

**Pass bar:** every file with behavior changes has a corresponding test change in the same
commit or PR.

### 5. Dependencies are intentional

```bash
# check for unused dependencies (adapt for your package manager)
# npm: npx depcheck
# python: pip-audit or pipreqs --diff
```

**Pass bar:** every dependency is used. No phantom deps.

### 6. No TODO/FIXME/HACK without a tracking issue

```bash
# expect each match to have an issue link or a clear plan
grep -rnE "(TODO|FIXME|HACK|XXX)" . --include="*.ts" --include="*.js" --include="*.py" | grep -v node_modules
```

**Pass bar:** every match either has an issue reference or a clear inline explanation of when
it will be resolved.

---

## Project-specific checks (customize these)

### 7. Layering purity (if the project has layers)

```bash
# <describe your layer structure>
# lower layers should import nothing from upper layers → expect zero hits
# Example:
# grep -rn "import" src/core/ --include="*.ts" | grep -iE "app|ui|routes"
```

**Pass bar:** zero hits. Lower layers know nothing of higher ones.

### 8. Token/config drift (if using design tokens or config)

```bash
# <describe your tokens/config>
# hardcoded values that should be tokens → expect zero hits
# Example:
# grep -rnE "#[0-9a-fA-F]{3,6}|rgb\(" src/ --include="*.css" --include="*.ts"
```

**Pass bar:** zero hits. All values come from the token/config source.

### 9. Capabilities list vs actual code

If the project maintains a capabilities list (what it does):

- Walk the list against the code: a shipped capability missing from the list is a finding
  (buried feature). A listed capability that doesn't exist is a finding (stale claim).

**Pass bar:** 1:1 match between listed and shipped capabilities.

### 10. <Add your own checks here>

```bash
# <your check command>
```

**Pass bar:** <your pass bar>

---

## Findings template

Use this format for every audit run:

```markdown
# Audit report — <date>

## Summary
- Checks run: <N>
- ✅ Passing: <N>
- ⚠️ Findings: <N>
- Deferred: <N>

## Findings

### ⚠️ <finding title>
- **File:line:** `path/to/file.ts:42`
- **What:** <what's wrong>
- **Fix or flag:** <fixed in this session | deferred — reason>

### ✅ <check name>
Passing. <optional note>
```

---

*Living document. When the project's rules change, update the checks. A check that no longer
matches the canon is a stale check, not a safe one.*

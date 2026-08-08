# Starter kit — how to use

This folder is the **thin kit** you copy into every new project. It gives any AI agent (Claude,
Gemini, Copilot, Cursor, etc.) a structured environment from the first session.

## Quick start

1. **Copy everything** from this folder into your new project root:
   ```bash
   cp -r /path/to/standards/starter/* /path/to/standards/starter/.gitignore /path/to/new-project/
   ```
   On Windows:
   ```powershell
   Copy-Item -Path "C:\path\to\standards\starter\*" -Destination "C:\path\to\new-project\" -Recurse
   Copy-Item -Path "C:\path\to\standards\starter\.gitignore" -Destination "C:\path\to\new-project\"
   ```

2. **Delete this README** from the new project (it's instructions, not project docs).

3. **Fill in the placeholders** in `AGENTS.md`. Look for anything in `<angle brackets>`:
   - `<PROJECT NAME>` — the name of your project
   - `<What this project is...>` — one paragraph description
   - `<commands>` — how to run, test, build, and lint
   - `<Docs / structure>` — the key files and directories

4. **Start coding.** Any AI agent that opens the project will read `AGENTS.md` first, pick up
   your non-negotiables, and know where to find the full playbook.

## What's in the kit

| File | What it does | Customize? |
|---|---|---|
| `AGENTS.md` | The front door for any AI agent. 5 non-negotiables, sync table, reading order. | Yes — fill in all `<placeholders>` |
| `.gitignore` | Multi-language gitignore (Node, Python, IDEs, OS files, secrets). | Optional — uncomment lockfile lines for your package manager |

## When to add more files

The starter kit is deliberately thin. Add files as the project matures:

| When... | Add... | Where to get it |
|---|---|---|
| You make a real decision worth remembering | `MEMORY.md` | Copy from [MEMORY-TEMPLATE.md](../MEMORY-TEMPLATE.md) in the standards repo |
| The project needs its own audit checks | `AUDIT.md` | Copy from [AUDIT.md](../AUDIT.md) in the standards repo and customize |
| The project has areas with local rules | Per-directory `AGENTS.md` files | Write them as needed, linking to standards |
| Docs grow past a couple of root files | `docs/` directory | Move deep docs there, keep only `AGENTS.md` and `README.md` at root |

## The two-layer architecture

```
Your project/                   This standards repo
├── AGENTS.md  ──references──→  ├── AI-DEVELOPMENT.md
├── .gitignore                  ├── SESSION-LOOP.md
├── MEMORY.md (when ready)      ├── AUDIT.md
└── src/...                     └── MEMORY-TEMPLATE.md
```

The project carries the thin front door. The standards repo carries the depth. Fix a standard
once, every project inherits it. This is the "reference, don't fork" principle from
Tjakoen's standards (the "reference, don't fork" principle).

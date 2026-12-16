# 0006. AGENTS.md holds the shared instructions; CLAUDE.md imports it

- Status: Accepted
- Date: 2026-12-16

## Context
The project's instructions lived in `CLAUDE.md`, which only Claude Code reads. The owner also uses
other coding agents, such as Codex and opencode, which read `AGENTS.md`. Keeping two copies would
let them drift, and a symlink is fragile across operating systems and tools.

## Options
1. Keep `CLAUDE.md` only. Pro: no change. Con: other agents get no instructions.
2. Symlink `CLAUDE.md` to `AGENTS.md`. Pro: one file. Con: symlinks break on some systems and
   checkouts, and leave no place for Claude Code-only parts.
3. Move the shared instructions to `AGENTS.md`, and have `CLAUDE.md` import it with `@AGENTS.md`.
   Pro: one source for every agent, plain files, room for Claude Code-only parts. Con: two files to
   explain.

## Decision
Option 3. `AGENTS.md` holds the project line, stack, commands and the rules that always apply, and
points to the workflows in `.claude/skills/` and the rules in `.claude/rules/` by path, so agents
that don't load them automatically can read them. `CLAUDE.md` starts with `@AGENTS.md` and adds only
what Claude Code alone uses: skills by slash command, path-scoped rules and the subagents.

## Consequences
- Shared instructions are edited in `AGENTS.md`. Docs and skills that pointed at `CLAUDE.md` for
  commands or rules now point at `AGENTS.md`, and bootstrap fills in its placeholders.
- `scripts/scan_agent_files.py` scans `AGENTS.md` as well, and editing it asks first, like `CLAUDE.md`.
- Other agents follow the skills only by reading them; they get no subagents, hooks or permission
  rules. CI, the ruleset and `scripts/check.sh` still apply to their work.

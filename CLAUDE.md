@AGENTS.md

## Claude Code
`AGENTS.md` (imported above) holds the project, the commands and the rules for every agent. Put
shared instructions there; this file holds only what Claude Code alone uses.
- **Skills** load on demand from `.claude/skills/`; run one with `/<name>` (e.g. `/add-feature`).
- **Rules** in `.claude/rules/` load automatically, by path.
- **Subagents** (`.claude/agents/`): `planner` (read-only plan), `code-reviewer` (read-only review),
  `build-fixer` (smallest fix for a red check).

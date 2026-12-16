# <Project name>

<One line: what this project is and who it's for.>
Stack: <language / framework / test runner>, filled in by the `bootstrap` skill.

These instructions are for any coding agent (Claude Code, Codex, opencode, …). Claude Code loads
this file through `CLAUDE.md`, which adds the parts only Claude Code uses.

- **Design:** `PLAN.md`. **Decisions:** `docs/decisions/`. **Process:** `CONTRIBUTING.md`.
- **Commands.** Keep these current. Agents run them; they don't guess them.
  - Check everything (format, lint, types, tests): `bash scripts/check.sh`
  - Run the app: `<command>`
  - Run one test: `<command>`
- **Workflows** live in `.claude/skills/<name>/SKILL.md`. When a task matches one, read that file and
  follow it. New project or empty repo: `bootstrap`. Any code change: `add-feature`. Logging bugs and
  ideas as issues: `log-issue`. Timed interview or code challenge: `code-challenge`. Switching to
  unrelated work or a long break: `handoff`.
- **Detailed rules** live in `.claude/rules/`: `coding-style.md` and `security.md` always apply, and
  `testing.md` applies when writing or changing tests. Read the one that applies before you edit.

## Rules that always apply
- Before writing code for anything larger than a one-file change, write a plan. If the owner is present, wait for them to approve it.
- Write tests first or with the code. A change is done only when `bash scripts/check.sh` passes.
- Never skip, disable or loosen a test, lint rule or check to get green. Fix the cause. Coverage
  floors only go up and ignore lists only shrink.
- Keep diffs small and on topic. Don't refactor unrelated code. Before adding a dependency, say why.
- Never guess an API, a flag or a fact. Read the code or docs, or ask.
- Tests never call the real network. Use fakes and fixtures.
- Keep secrets out of git (`.env` is ignored; `.env.example` lists the names). Never read `.env`.
- Agents get development or test credentials only, never production ones. Deploying, deleting data
  and destructive migrations are the owner's to run, even when a command for them exists.
- Never edit a released `CHANGELOG.md` section. Tag a release only when the owner asks (`RELEASING.md`).
- Never commit to `main` or force-push. Work on a branch and open a pull request. The owner may waive this for a throwaway or timed project.
- When the owner corrects you and the correction should stick, update the existing text in place
  (this file, a skill, a rule or a decision record) rather than appending a second version.

# Security policy

## Reporting a vulnerability
Please **don't open a public issue**. Use GitHub's private reporting instead: the repository's
**Security** tab → **Report a vulnerability**. You'll get a reply as soon as the maintainer can, and
credit in the fix's release notes if you'd like it.

## What's in place
- **Secrets stay out of git.** `.env` is ignored, and `.env.example` lists the variable names only.
  The Security workflow runs gitleaks on every push and pull request.
- **If a secret is committed,** rotate it first (revoke it with whoever issued it), then remove it.
  Deleting it from the code doesn't remove it from git history.
- **The files agents follow are scanned.** `AGENTS.md`, `CLAUDE.md` and `.claude/` are checked for hidden
  characters, HTML comments, encoded payloads, download-and-run lines and unexpected hooks.
- **Claude Code's Bash sandbox is on** (`sandbox` in `.claude/settings.json`). Commands Claude runs
  can write only inside the project, can't read the `.env` files listed in `denyRead` (at the
  project root), and can't retry outside the sandbox (`allowUnsandboxedCommands` is `false`).
  Hosts on the allowlist (GitHub by default; bootstrap adds the stack's package registries) are
  reached freely; any other host needs your approval. The agent-file scan fails if the sandbox is
  turned off or loosened.
  On Linux and WSL2 it needs `bubblewrap` and `socat`; without them commands run unsandboxed unless
  you set `failIfUnavailable` (`docs/PRACTICES.md`, one-time setup). It covers Bash only: Claude's
  file tools, hooks and MCP servers run outside it, and the docs say it isn't a full security
  boundary. For full isolation, run the agent in a container or VM.
- **Claude Code permissions** deny force-pushes, pushes to `main`, recursive force deletes and reading
  key or `.env` files, and ask before installing dependencies (`.claude/settings.json`). They match
  command patterns, so a differently spelled command can slip past. The OS enforces the sandbox, so
  the permissions are a second layer.
- **No production credentials for agents.** Agents work with development or test credentials only;
  deploys, data deletion and destructive migrations are the owner's to run (`AGENTS.md`).
- **Dependencies:** Dependabot keeps pinned GitHub Actions (and, once added, the project's packages)
  current. Fix a high or critical advisory by upgrading, not by ignoring it.

## Recommended repository settings
Settings → **Code security**: turn on secret scanning, push protection, Dependabot alerts and private
vulnerability reporting.

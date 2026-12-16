# 0007. Claude Code's Bash sandbox is on, and agents get no production credentials

- Status: Accepted
- Date: 2026-12-16

## Context
The template's containment was permission rules (decision 0002): allow, ask and deny patterns on
tool calls. Patterns match command text, so a command they don't foresee, or one reached through a
script, gets past them. Prompt injection through issue text, web pages or dependencies is now a
common way to steer an agent, and incidents where an agent with production access deleted data show
that a careful prompt is no substitute for missing access. Claude Code's Bash sandbox limits what
commands can do at the operating-system level: writes stay in the project, reads can be denied, and
network traffic is limited to listed domains.

## Options
1. Keep permission rules only. Pro: nothing to install. Con: one pattern-based layer.
2. Turn on the Bash sandbox in the committed `.claude/settings.json`, keep the permission rules as a
   second layer, and scan the settings so the sandbox stays on. Pro: an OS-level limit for every
   clone, enforced in CI. Con: Linux and WSL2 need `bubblewrap` and `socat`; it covers Bash only.
3. Ship a dev container. Pro: full isolation. Con: Docker for every user, and more to maintain.

## Decision
Option 2.
- `sandbox.enabled` is `true`. `filesystem.denyRead` lists the common `.env` files at the project
  root, so the "never read `.env`" rule doesn't rest on the agent alone. A leading `**` wildcard
  doesn't work there on Linux, so nested or unusual names (`sub/.env`, `.env.staging`) rely on the
  permission deny rules. `network.allowedDomains` lists `github.com` and `*.github.com`; bootstrap
  adds the stack's package registries.
- Sandboxed commands still go through the regular permission prompts: `autoAllowBashIfSandboxed`
  stays off (its default) and there are no `excludedCommands`. `allowUnsandboxedCommands` defaults
  to `true`, which lets Claude retry a blocked command outside the sandbox, so it is set to `false`.
- A host not on `allowedDomains` isn't refused outright: in the default permission mode Claude Code
  asks, and a yes allows it for the session. `strictAllowlist` would refuse it instead; we keep the
  prompt so one-off needs don't require a settings change.
- The permission rules from decision 0002, including the `deny` list, stay as a second layer: they
  also cover Claude's file tools, which the sandbox doesn't.
- `scripts/scan_agent_files.py` fails if the sandbox is off, `allowUnsandboxedCommands` isn't
  `false`, or `autoAllowBashIfSandboxed` or `excludedCommands` is set.
- `failIfUnavailable` goes in each person's `~/.claude/settings.json`, not the committed file, so a
  machine without the sandbox can still open the project. `docs/PRACTICES.md` says how.
- Agents get development or test credentials only. Deploying, deleting data and destructive
  migrations are the owner's to run.

## Consequences
- Linux and WSL2 users install `bubblewrap` and `socat`; macOS needs nothing; native Windows doesn't
  run the sandbox, so WSL2 is the way to get it.
- Commands that need another host prompt until the domain is added to `allowedDomains`. Adding one
  is a reviewed change to `.claude/settings.json`, which asks first. In auto mode a classifier,
  not a person, answers that prompt.
- The sandbox covers Bash only. File tools, hooks and MCP servers run outside it, and Claude Code's
  docs say it isn't a full security boundary. A container or VM is the next step for full isolation.

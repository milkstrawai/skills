# MilkStraw AI Skills

A public collection of agent skills. Treat every commit, branch name, pull request, and issue as public forever.

## Never commit

- **Secrets:** API keys, tokens, passwords, private keys, connection strings.
- **Customer information:** names, domains, account IDs, resource names, bills, quotes, screenshots.
- **MilkStraw internals:** private repo names, internal URLs, private code, unreleased plans.

Names and emails of MilkStraw staff are fine.

Write examples from scratch with `Acme`, `example.com`, and AWS account `123456789012`. Do not edit real data into an example.

`scripts/check-leaks` runs before every push and catches secrets and AWS account IDs. It cannot recognize customer names or MilkStraw internals, and it cannot read images. Before every commit, read the full diff and the commit message for those yourself. Never skip the script with `--no-verify`.

If something private was already pushed, stop and tell a maintainer. Deleting it in a new commit does not remove it from history.

## Set up a clone

1. Install Betterleaks: `brew install betterleaks` or `mise use -g betterleaks`.
2. Turn on the pre-push check: `git config core.hooksPath .githooks`.

Outside contributors can skip this. CI checks every pull request.

## Add a skill

1. Create `skills/<name>/SKILL.md`. The folder name and `name` must match.

   ```markdown
   ---
   name: my-skill
   description: What it does. Use when the user asks for X or Y.
   license: MIT
   ---

   Instructions for the agent.
   ```

2. Keep everything the skill needs inside its folder, because people can install one skill alone. Keep `SKILL.md` under 500 lines and move long material to `references/`.
3. Add a row to the table in `README.md`.
4. Run `gh skill publish --dry-run` and fix any errors.

Only copy a skill from someone else if its license allows it. Keep their license and credit them.

## Good to know

- Everything merged to `main` ships to users. The manifests in `.claude-plugin/` (also read by Codex) and `.antigravity-plugin/` have no `version` on purpose, so each commit counts as an update.
- Do not create `bin/`, `hooks/`, `commands/`, `agents/`, `rules/`, `hooks.json`, `.mcp.json`, or `mcp_config.json` at the root. Claude Code or Antigravity would load them into every user's session.

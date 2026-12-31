# MilkStraw AI Skills

[Agent skills](https://agentskills.io) we use at [MilkStraw AI](https://milkstraw.ai).

## Install

**Claude Code**

```sh
claude plugin marketplace add milkstrawai/skills
claude plugin install milkstraw@milkstraw
```

**Codex**

```sh
codex plugin marketplace add milkstrawai/skills
codex plugin add milkstraw@milkstraw
```

**Antigravity**

```sh
agy plugin install https://github.com/milkstrawai/skills
```

**Cursor, Copilot, and other agents, or to pick single skills**

```sh
npx skills add milkstrawai/skills
```

## Update

```sh
# Claude Code
claude plugin marketplace update milkstraw
claude plugin update milkstraw@milkstraw

# Codex
codex plugin marketplace upgrade milkstraw

# Antigravity (installs the latest version over the old one)
agy plugin install https://github.com/milkstrawai/skills

# Installed with npx
npx skills update
```

## Skills

| Skill | What it does |
| --- | --- |
| [split-for-review](skills/split-for-review/SKILL.md) | Splits a change into focused PRs and small commits that reviewers can follow in order. |

## Contributing

Read [AGENTS.md](AGENTS.md) first. It covers how to add a skill and what must never be committed.

## License

[MIT](LICENSE)

<p align="center">
  <img src="vault-care/assets/icon.svg" alt="vault-care icon" width="96" height="96">
</p>

<h1 align="center">vault-care</h1>

An [Agent Skill](https://agentskills.io) that turns your **Git-backed Markdown or Obsidian vault into long-term memory** for your AI coding agent.

## Why

AI agents forget everything between sessions. A vault fixes that, but only if the agent reads it before working and keeps it clean afterwards. Without rules you get duplicates, guesses written down as facts, and sooner or later a password in a commit.

## What it does

**Before a task**
- Pulls the latest state, without ever resetting your local changes
- Reads your entry note and follows your conventions
- Searches first, then reads only the sections that matter, which saves tokens

**After a task**
- Writes back only verified, lasting facts, with a date
- Updates existing notes instead of piling up new ones, and keeps `[[links]]` working
- Never writes secrets, never deletes or moves notes unasked
- Stages only its own changes, checks them for secrets, commits
- Pushes only if you allowed it, never force-pushes, and asks you when there is a merge conflict

## Install

```bash
npx skills add julian-dev0/vault-care
```

Or copy the folder by hand:

```bash
git clone https://github.com/julian-dev0/vault-care.git
cp -r vault-care/vault-care ~/.claude/skills/    # Claude Code
cp -r vault-care/vault-care ~/.codex/skills/     # Codex
cp -r vault-care/vault-care ~/.gemini/skills/    # Gemini CLI
```

## Setup

Tell your agent where the vault is, for example in `CLAUDE.md` or `AGENTS.md`:

```markdown
## Vault
- My vault is at `~/notes` (Git repository). Use the vault-care skill.
- Read it before each task and write confirmed results back afterwards.
- You may commit and push the vault without asking.
```

Leave out the last line if you want to be asked before every push. Setting the `VAULT_PATH` environment variable works too.

## Usage

- "Check my vault for what we decided about the database."
- "Write that down in the vault."
- "Document today's result in the project note."

## Requirements

`git` and [ripgrep](https://github.com/BurntSushi/ripgrep) (`rg`). Your vault needs to be a Git repository. Obsidian is optional; any folder of Markdown files works.

## Notes

The skill is a single Markdown file with no scripts, hooks or network calls of its own. The secret check is a simple pattern match and will not catch everything, so keep your vault repository private.

## Contributing

Issues and pull requests are welcome.

## License

[MIT](LICENSE)

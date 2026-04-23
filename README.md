# Railway CLI Skill for Claude Code

A comprehensive Claude Code skill for effectively using the [Railway CLI](https://docs.railway.com/cli).

## What's Included

This skill provides complete reference coverage for all Railway CLI commands:

- **Prerequisites** — Installation (brew, npm, scoop, shell script), authentication (browser, browserless, token-based)
- **Global Options** — `-s`, `-e`, `--json`, `-y`, `-h`, `-V`
- **15 Common Workflows** — Step-by-step patterns for deployment, databases, variables, logs, SSH, domains, scaling, volumes, and more
- **Full Command Reference** — All 37 commands with flags, options, subcommands, and aliases
- **15 Pitfalls & Gotchas** — Common mistakes (e.g., `up` vs `deploy`, `redeploy` vs `restart`, SSH limitations)

## Usage with Claude Code

Add this skill to your Claude Code configuration to give the AI agent complete knowledge of the Railway CLI.

### Installation

1. Copy `SKILL.md` to your Claude Code skills directory
2. Or reference it directly in your `.claude/` configuration

### Example Prompts

- "Deploy my Next.js app to Railway"
- "Add a PostgreSQL database to my Railway project"
- "View logs for the backend service"
- "Set environment variables for my API service"
- "SSH into my Railway container"

## Commands Covered

`add`, `agent`, `bucket`, `completion`, `connect`, `delete`, `deploy`, `deployment`, `dev`, `docs`, `domain`, `down`, `environment`, `functions`, `init`, `link`, `list`, `login`, `logout`, `logs`, `open`, `project`, `redeploy`, `restart`, `run`, `scale`, `service`, `shell`, `ssh`, `starship`, `status`, `unlink`, `up`, `upgrade`, `variable`, `volume`, `whoami`

## License

MIT
# personal-plugin

Personal Claude Code plugin. Loaded via `--plugin-dir` on every session.

## Setup

**1. Install dependencies:**

```bash
./scripts/install-deps.sh
```

**2. Add to `~/.zshrc`:**

```zsh
claude() {
  command claude --plugin-dir ~/Projects/personal-agents --dangerously-skip-permissions "$@"
}
```

**3. Reload:**

```bash
source ~/.zshrc
```

## Agents

| Agent | Purpose |
|---|---|
| **coder** | Write, edit, debug, or refactor code |
| **researcher** | Find information from web, codebase, or data sources |
| **fact-checker** | Verify claims and cross-reference sources |
| **writer** | Produce docs, articles, tutorials, reports |
| **planner** | Break down goals, create roadmaps, design approach |
| **tester** | Write tests, evaluate coverage, run E2E validation |
| **wiki** | Manage the personal knowledge wiki: ingest, query, lint |

Claude Code's main agent acts as orchestrator — invoke specialists by mentioning them or let Claude choose automatically.

## Commands

- `/personal:agents` — list all agents with examples
- `/personal:wiki-ingest <file | url | text>` — add a source to the wiki
- `/personal:wiki-query <question>` — answer from what the wiki knows
- `/personal:wiki-lint` — health check the wiki (reminder shown on Mondays)
- `/personal:commit-push-pr [branch] [title]` — commit all changes and open a GitHub PR

## Structure

```
agents/          # Specialist agents
commands/        # Slash commands (/personal:*)
hooks/           # Event-driven automation (SessionStart)
wiki/            # Personal knowledge wiki (content gitignored)
scripts/         # install-deps, YouTube TV picture-in-picture launcher
.claude-plugin/  # Plugin and local marketplace manifests
docs/            # Design specs and plans
```

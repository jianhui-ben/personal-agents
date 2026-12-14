# Personal Agents Project

Personal Claude Code plugin (`personal`): specialist subagents, slash commands, and hooks, loaded into every session via `--plugin-dir` (see README.md for setup).

## Architecture

Claude Code itself acts as the orchestrator. Specialist subagents in `agents/` are delegated to as needed:

- **researcher**: Information gathering, web search, data analysis, source verification
- **coder**: Code implementation, debugging, and refactoring
- **fact-checker**: Verification and validation
- **writer**: Content creation and documentation
- **planner**: Breaking down goals, roadmaps, and designing an approach before implementation
- **tester**: Writing tests, evaluating coverage, end-to-end validation
- **wiki**: Managing the personal knowledge wiki (ingest, query, lint)

## Layout

- `agents/`: subagent definitions
- `commands/`: slash commands, namespaced as `/personal:*`
- `hooks/`: SessionStart hook (agent list, Monday wiki-lint reminder)
- `wiki/`: personal knowledge wiki; see `wiki/CLAUDE.md`. Its content is gitignored, only the scaffold is tracked
- `scripts/`: dependency installer and the YouTube TV picture-in-picture launcher
- `.claude-plugin/`: plugin manifest and local marketplace manifest
- `docs/superpowers/`: design specs and implementation plans

## Examples

```bash
# Claude coordinates specialists automatically
claude "research FastAPI, write example code, verify best practices, and create docs"

# Invoke specific agents directly
claude "have the researcher look into X"
claude "have the coder write a REST API"
```

# AGENTS.md

Instructions for Codex and any other coding agent in this repository.

**Follow [CLAUDE.md](CLAUDE.md).** Its rules, commands and owner-reserved decisions apply to every agent here, not only Claude. If this file and CLAUDE.md ever disagree, CLAUDE.md wins.

- Before calling anything done, run `pnpm verify` and report the result.
- Work on a feature branch and open a pull request. Never push to `main`.
- Shared workflow skills (verify-before-claim, watch-pr, owner-decisions, model-routing, windows-portability) are in `.agents/skills/`, installed by Agent-OS.

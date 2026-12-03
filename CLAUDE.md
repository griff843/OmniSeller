# CLAUDE.md

Instructions for Claude Code in OmniSeller. Keep this file short: rules that matter every session, not documentation.

## What this is

A monorepo for inventory, listing, order, shipping and fulfillment workflows.

## Commands

```bash
pnpm dev
pnpm build
pnpm lint
pnpm typecheck
pnpm test
pnpm verify
```

## Working rules

- `pnpm verify` must pass before anything is called done.
- Work on a feature branch and open a pull request. Never push to main.
- Owner decisions (production, money, secrets, external messages) are batched and asked once.
- Agent-OS profile: light. Run `node scripts/capabilities.mjs status --target .` from Agent-OS to check the install.

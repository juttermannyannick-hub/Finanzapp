# Finanzapp

Personal fork of [Actual Budget](https://github.com/actualbudget/actual), a local-first budgeting app (TypeScript, React, Yarn 4 monorepo). `AGENTS.md` is upstream's own guide and stays unchanged so that upstream updates merge cleanly. Where it differs from this file, this file is right.

## Working in this fork

- Open pull requests against `master` of this fork, not against `actualbudget/actual`, unless the user asks for that.
- Never push to `master`, force-push, or skip Git hooks (`--no-verify`) unless the user asks for it.
- Never create GitHub issues. Give the user a proposed title and text instead.
- Before a commit, a pull request or any GitHub comment, read `.github/agents/pr-and-commit-rules.md`. "Human Summary" and the checklist stay empty for the user.

## Setup

- Node 22.18 or newer and Yarn 4. In a fresh checkout run `yarn install`, then `yarn prepare` for the commit hooks.
- Run every yarn command from the repository root. For one package: `yarn workspace <name> run <script>`.

## Commands

- Start the app: `yarn start` (port 3001). With the sync server: `yarn start:server-dev`.
- For realistic data, choose "Don't use a server", then "View demo".
- Before a commit: `yarn typecheck` and `yarn lint:fix`.
- All tests: `yarn test`. Single files:
  - Core: `yarn workspace @actual-app/core run test:node <file>`
  - UI: `yarn workspace @actual-app/web run test <file>`
  - Sync server: `yarn workspace @actual-app/sync-server run test <file>`
  - Browser: `yarn workspace @actual-app/web run playwright test <file> --browser=chromium`
- `yarn test` caches results. To run without the cache: `yarn test:debug`.

## Where things are

- `packages/loot-core` (`@actual-app/core`): calculations, database, rules, sync
- `packages/desktop-client` (`@actual-app/web`): React UI for browser and desktop
- `packages/component-library`: shared components and theme. `src/icons` is generated.
- `packages/sync-server`: Express server for sync

## Things that break easily

- Migrations live in `packages/loot-core/migrations/` and are additive only: never drop or rename a table or column. Read the README there first.
- Amounts are integers in cents. Convert them with the existing helpers, never with float math.
- Import within a package through the `#` aliases (`#components/...`), as the surrounding code does.
- In `loot-core`, never import another platform's file directly (`.api`, `.electron`).

## Code conventions the linter does not explain

- User-facing text goes through `Trans` or `t()`.
- Wrap standalone amounts in `FinancialText`.
- React Compiler memoizes components, so leave out `useMemo`, `useCallback` and `React.memo`.
- New files are type-strict: no `@ts-strict-ignore`.
- User-facing changes need a release note in `upcoming-release-notes/`.

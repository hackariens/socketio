# AGENTS.md

Socket.IO demo: Express + Socket.IO in `apps/`, E2E via Cypress,
infra via Task + Docker Swarm (lampy).

## Setup

- Clone with submodules (`taskfiles` is a submodule).
- Node `.nvmrc` = 24 for local tooling; container uses `node:26.8`.
- `cp .env.example .env` then edit. Example sets `STACK=angular`
  (leftover) and omits `SERVERNAME`. Set `STACK=socketio` and
  `SERVERNAME=socketio.traefik.me` for Cypress.
- Install: root `npm install`; then `cd apps && npm install`.
- Git hooks: run `task githooks:install` to set
  `core.hooksPath=.githooks`; pre-commit runs `task lint:all`.

## Run

- Local dev: `cd apps && npm run serve` (nodemon, port 3000).
- Full stack: `task exec` (pulls image, deploys compose,
  waits). Needs Docker Swarm + external `proxylampy` network + lampy.
- Shell in container: `task shell`.

## Lint / test

- All lints: `task lint:all` (yml, md, actionlint, compose config).
  Needs `task`, `go` (actionlint), root node deps.
- Single YAML: `npx yaml-lint <file>`.
- Single MD: `npx markdownlint-cli <file>`.
- E2E: `npx cypress run` (app must answer at `https://$SERVERNAME`).

## Structure

- `apps/src/index.js` - sole server entrypoint (port 3000).
- `apps/package.json` scripts: only `serve`.
- Root `package.json` has no test script; cypress config at root.
- `taskfiles/` is an external submodule; don't edit as project code.

## Gotchas

- `.env` drives Task vars (`STACK_NAME`, `DOCKERCOMPOSEFILE`). Wrong
  `STACK` changes deploy/stack names and breaks CI cleanup.
- Cypress config copies all `process.env` into `config.env`;
  `SERVERNAME` must exist in `.env`.
- Release: `npm run release` is release-it on `main` only; hook runs
  `task lint:all` before init.

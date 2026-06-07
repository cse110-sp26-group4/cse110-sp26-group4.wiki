# Architecture Overview

## Repository Layout

```
cse110-sp26-group4/
├── source/              # All production JavaScript (ESM)
│   ├── cli.js           # Entry point — argument dispatch
│   ├── index.js         # Package entry point (re-exports CLI)
│   ├── util.js          # Shared CLI helpers (flag parsing, output rendering)
│   ├── commands/        # One file per baton <command>
│   │   ├── agents.js
│   │   ├── approve.js
│   │   ├── assign.js
│   │   ├── claim.js
│   │   ├── create.js
│   │   ├── delete.js
│   │   ├── init.js
│   │   ├── list.js
│   │   ├── log.js
│   │   ├── priority.js
│   │   ├── register.js
│   │   ├── reject.js
│   │   ├── search.js
│   │   ├── status.js
│   │   ├── submit.js
│   │   ├── unassign.js
│   │   ├── unclaim.js
│   │   ├── update.js
│   │   ├── view.js
│   │   └── whoami.js
│   ├── services/        # Business logic, no I/O
│   │   ├── agentRestrictions.js
│   │   ├── agentsService.js
│   │   ├── authService.js
│   │   ├── context.js
│   │   └── issuesService.js
│   ├── models/          # Domain classes and Drizzle schema definitions
│   │   ├── activityLog.js
│   │   ├── agents.js
│   │   ├── issue.js
│   │   └── schema.js
│   ├── db/              # Database bootstrap and connection
│   │   └── index.js
│   └── templates/       # Files written to disk by baton init
│       └── BATON_AGENT_RULES.md
├── drizzle/             # Auto-generated SQL migration files
├── tests/               # Unit and integration tests (flat, no subdirectory split)
├── docs/
│   ├── adr/             # Architecture Decision Records
│   ├── assets/          # Images and static assets for docs
│   ├── cli/             # CLI reference markdown
│   ├── jsdoc/           # Generated JSDoc output (do not commit)
│   ├── specs/           # Data model and project requirements
│   ├── templates/       # Doc site templates
│   ├── CONTRIBUTING.md
│   ├── RESEARCH.md
│   ├── USER_GUIDE.md
│   └── index.html
├── admin/               # Team artifacts, meeting notes, branding
├── prototypes/          # Throwaway spikes and explorations
├── .github/workflows/   # CI/CD GitHub Actions (ci.yml, jsdoc.yml, release.yml)
├── .husky/              # Git hooks (commit-msg lint)
├── package.json
├── drizzle.config.js
├── eslint.config.js
├── commitlint.config.js
└── .releaserc.json      # semantic-release configuration
```

---

## Module Responsibilities

### `source/cli.js`
The binary entry point declared in `package.json` `"bin"`. It reads `process.argv`, opens the database, routes to the correct command module, and exits with the appropriate code (0 = success, 1 = user error, 2 = runtime error).

### `source/commands/`
Each file exports a single async function `run(args, db)`. Commands receive a raw `args` array and an injected `db` instance, which makes them testable without touching the filesystem.

Commands that support interactive mode (currently `create` and `update`) use `@inquirer/prompts` when invoked without the relevant flags.

### `source/services/`
Pure business-logic layer. Services accept a `db` parameter and have no side effects other than database reads/writes. This keeps command files thin and service logic reusable.

- **`issuesService.js`** — CRUD for the `issues` table, activity log writes, state-machine validation. Issue status transitions: `Open → In-Progress → In-Review → Closed` (reject sends back to `In-Progress`).
- **`agentsService.js`** — CRUD for the `agents` table and agent lookup logic.
- **`authService.js`** — Runs before every non-exempt command. Reads `BATON_AGENT` env var (or falls back to OS username) and looks up the agent in the DB. Commands exempt from auth: `init`, `register`, `help`.
- **`context.js`** — Holds the active actor identity set after auth; used by service calls that need to know the current agent.
- **`agentRestrictions.js`** — Enforces per-agent permission rules (which commands/operations an agent is allowed to perform).

### `source/models/`
Domain classes and the Drizzle schema that is the single source of truth for column names, types, and enum values.

- **`schema.js`** — Drizzle table definitions for `agents`, `issues`, and `activity`. Also exports `issueSchema` — a field-to-CLI-flag mapping used by `parseArgs()` in `util.js`.
- **`issue.js`** — `Issue` class with `validate()`. `Status` values: `"Open"`, `"In-Progress"`, `"In-Review"`, `"Closed"`. `Priority` values: `"Low"`, `"Medium"`, `"High"` (DB stores title-case).
- **`agents.js`** — Agent model and validation helpers.
- **`activityLog.js`** — ActivityLog model definition.

### `source/db/index.js`
Opens (or creates) the SQLite database at `.baton/baton.db` relative to `process.cwd()`. Applies migrations from `drizzle/` on startup. Migration files are resolved using `import.meta.url` so the path is correct whether the package is run from source or installed globally via npm. Exports `setTestDB()` for injecting an in-memory DB instance in tests.

### `source/util.js`
Shared CLI helpers: `getFlagValue`, `getNumericFlag`, `parseArgs`, `hasFlag`, `renderOutput`, `renderError`, `serializeIssue`. All JSON output goes through `serializeIssue()` which normalizes enum values to lowercase snake_case (e.g. `"In-Progress"` → `"in_progress"`).

### `source/templates/BATON_AGENT_RULES.md`
Template injected into a project's `CLAUDE.md` by `baton init` to instruct AI agents on how to use Baton correctly.

---

## Data Flow

```
User / Agent
     │
     ▼
  cli.js  ──parse args──▶  commands/<cmd>.js
                                  │
                          ┌───────┴────────┐
                          ▼                ▼
                   services/          db/index.js
                 (business logic)    (SQLite conn)
                          │
                          ▼
                    .baton/baton.db
```

---

## Key Design Decisions

### ESM throughout
The project uses `"type": "module"` in `package.json`. All imports use ES module syntax (`import`/`export`). This was chosen for forward compatibility and because Node 22+ has full ESM support.

### Dependency injection for `db`
Rather than importing a module-level singleton `db` object inside service files, `cli.js` opens the DB and passes the instance into each `run(args, db)` call. Tests spin up an in-memory SQLite database and pass it directly to the function under test — no mocking required.

### `import.meta.url` for migration paths
`process.cwd()` returns the caller's working directory, not the package root, which caused migration failures when Baton was installed globally. Migrations are resolved relative to `source/db/index.js` using `import.meta.url`.

### Append-only activity log
The `activity` table is never modified or deleted from; only inserted into. This ensures the audit trail for every issue is always intact, even after the issue itself is deleted.

### `--json` flag
Every command supports `--json`, which suppresses human-readable formatting and emits a consistent JSON envelope (`{ status: 'success', ... }`). This is the stable interface that AI agents should always use.

---

## Architecture Decision Records (ADRs)

ADRs are stored in `docs/adr/`. Each ADR records a significant decision, its context, and its consequences. New maintainers should read these before making structural changes.
